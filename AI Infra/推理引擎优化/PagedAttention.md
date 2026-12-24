## 传统连续分配
大模型推理的显存占用主要分为模型权重与KV Cache两部分：模型权重是静态只读的，KV Cache则是动态持续增长的。其生命周期和长度完全不可预测，不同请求的长度差异极大。

在传统连续分配方式中，一个请求的 KV Cache 通常需要占用一段连续的 GPU 显存空间。需要预留最大容量,并且动态拓展困难

还面临显存碎片的问题：
- External Fragmentation（外部碎片）：空闲显存分散在不同位置，无法形成满足分配需求的连续区域。
- Internal Fragmentation（内部碎片）：已经分配的显存块内部存在未使用空间。

```text
GPU Memory
┌──────────────────────────────────────┐
│ Request A: KV Cache                  │
│ [T0][T1][T2][T3][T4][T5]             │
├──────────────────────────────────────┤
│ Request B: KV Cache                  │
│ [T0][T1][T2]                         │
├──────────────────────────────────────┤
│ Request C: KV Cache                  │
│ [T0][T1][T2][T3]                     │
└──────────────────────────────────────┘
```

## PagedAttention
PagedAttention 将 KV Cache 切分为固定大小的物理块（Physical Block），默认每个块存储 16 个 token 的 KV 向量。 每个请求维护一张 Block Table，逻辑上连续，物理上可以不连续。 
这就是虚拟内存分页思想的核心迁移。

- 按需分配（Lazy Allocation）
初始只分配 1 个物理 KV block，每生成 1 个 token 就查表——若当前 block 已满（16/16），则从全局显存池中分配一个新物理块并更新 Block Table。请求完成时，所有物理块立即放回 block pool，下一个新请求可立即复用。

-  写时复制（Copy-on-Write）
PagedAttention 的 Block Table 天然支持内存共享——不同序列可以将它们的逻辑块映射到同一个物理块，就像操作系统中多个进程共享同一物理页一样。
Copy-on-Write（CoW）：仅在某个序列需要写入新 token（即发生"分叉"）时，才复制该物理块并更新 Block Table，其他序列继续共享原块。

####  Block 的物理存储内容
从逻辑上，一个 Block 包含固定数量 Token 对应的 KV Cache。
如果模型包含多个 Transformer Layer，那么每个 Token 对应的 K/V 都需要在各层保存。
在 vLLM 的典型实现中，KV Cache 按 Layer 分别管理，物理 Block ID 在各层对应相同的逻辑块位置。
因此，**一个 Block ID 实际对应跨 Layer 的一组 KV 存储区域，而不是只有某一层的 K/V。**

#### Block的生命周期
PagedAttention 使用固定大小的 Physical Block Pool 管理 KV Cache。
Block Manager 维护全局物理 Block 的使用状态。请求到来时，根据其 KV Cache 需求分配 Block，而不是一次性分配最大上下文容量。

核心数据结构通常包括：

|数据结构|作用|
|---|---|
|Free Block List / Queue|管理尚未使用的 Physical Block|
|Block Table|维护请求的逻辑块到物理块映射|
|Request Block Mapping|记录请求持有的 Block|
|Refcount|记录 Block 被多少个引用持有，尤其用于共享场景|

请求完成、取消或者被抢占时，可以释放其持有的 Block。
对于没有共享关系的 Block，释放请求持有的 Block 后即可归还 Free Block Pool。
对于共享 Block，只有当引用计数归零时，才能真正回收物理存储。

#### PagedAttention 主要访存开销
1. Block Table 查询开销
2. 非连续访存开销
3. 地址计算开销

## CUDA Kernel对PagedAttention的优化：
#### 块级遍历
朴素写法是每个 token 单独发一次全局内存读，16 个 token 就是 16 次零散访存，地址不连续，warp 内线程拿到的数据分散在不同 cache line，带宽利用率低、延迟高。

优化后，一个线程块（或一组 warp）一次把 16 个 token 的 KV 作为一整段连续内存读进来，再在 shared memory / 寄存器里分给各线程用。本质是把"随机小粒度访存"变成"连续大粒度访存"，减少事务数、提高合并访问（coalescing）比例。

#### 页表间接寻址
KV Cache 按页（block）分配，逻辑上连续的第 `logical_idx` 个块，物理上不一定挨着。kernel 在发起 load 之前，先用 `block_table[logical_idx]` 把逻辑块号翻译成物理块号，再用物理块号算真实地址去读。

## vllm中BlockTable的实现
#### BlockTable(v0)
每个Sequence自己有一张 block table，这张表记录逻辑块号与物理块的对应关系
```text
BlockTable（每个 SequenceGroup 一个）
┌─────────────────────────────────────┐
│ req_A: [ 7,  3, 12,  ... ]          │  逻辑块 0 → 物理 7
│ req_B: [ 2,  9,  1,  ... ]          │  逻辑块 1 → 物理 3
│ req_C: [ 7,  3, 15,  ... ]          │  逻辑块 2 → 物理 12
└─────────────────────────────────────┘
```
同一个 SequenceGroup 内，可以在未满块内做写时复制（COW）。
这意味着 block table 的条目在请求生命周期内可能被改写，不是 append-only 的
当请求结束，这个block_table跟着sequence一起消失，但是物理块可以活下来(除非没有开prefix cache)
表本身不管理块的生命周期，每个块自己维护引用计数，到0就可以删除了

#### BlockPool + Index(v1)
将 BlockTable 的结构拆成两层：

```mermaid
flowchart TB
    subgraph L1["第一层：CPU 侧（控制面，权威）"]
        MGR["KVCacheManager"]
        REQ["req_to_blocks<br/>{req_A: [7,3,12], req_B: [2,9,1]}"]
        POOL["BlockPool（全局块池）<br/>ref_cnt / hash<br/>不感知请求"]
        OFF["OffloadingManager + CPU pinned 张量池<br/>（仅开启 offloading 时存在）"]

        MGR --> REQ
        MGR --> POOL
        MGR -.可选.-> OFF
        POOL -.引用计数/哈希.-> OFF
    end

    subgraph L2["第二层：GPU 侧（数据面 + 索引副本）"]
        BT["block_table[max_reqs, max_blocks]<br/>每 step 把当前 batch 的映射同步给 GPU"]
        KV["gpu_kv_cache<br/>KV 数值本体"]
        BT --> KV
    end

    MGR ==>|"每 step 同步当前 batch 映射"| BT
    POOL ==>|"物理块号引用"| BT
```

这里的"两层"是控制面 / 数据面的划分，不是 KV 数据的两级缓存。 KV 字节只有一份，在显存里；开了 offload 才会有 CPU 侧副本。

CPU与GPU之间是生产者与消费者的关系，Scheduler 的 BlockPool 负责"生成block_id 并管理它的生命周期"，Worker 的 BlockTable 负责"把 block_id维护成kernel 能查询的二维表"

###### 层1: CPU侧（控制面，权威）
BlockPool 是全局扁平的物理块池，不感知请求。 它管理的是 GPU 显存块的分配与复用，自身在 CPU 进程内。 每个块都带有一些元数据：引用计数、哈希值等，KVCacheBlock 只有这些字段，不含 KV 字节。

```mermaid
flowchart TB
    subgraph BP["BlockPool"]
        BLOCKS["blocks: [KVCacheBlock(0), KVCacheBlock(1), KVCacheBlock(2), ...]<br/>↑ 只有 block_id / ref_cnt / hash"]
        FREE["free_block_queue<br/>空闲块的双向链表"]
        HASH["cached_block_hash_to_block<br/>hash → block"]

        FREE -.空闲块来源.-> BLOCKS
        HASH -.前缀复用查找.-> BLOCKS
    end
```
调度器不直接碰 BlockPool，而是通过 KVCacheManager 来分配和查询。 KVCacheManager 是引擎级别的单例组件，内部持有 req_to_blocks 字典来记录每个请求分到了哪些块。 req_to_blocks 本质上还是"请求 → 物理块列表"的映射，但它不再是 V0 那种内嵌在调度器里的 BlockTable，而是作为 Manager 的内部状态存在。

请求侧的索引变成了 req_to_blocks，由 KVCacheManager 持有。


###### 层2: GPU侧（数据面 + 索引副本）

有一个 BlockTable 类
```mermaid
flowchart TB
    subgraph BT["BlockTable"]
        BTMAP["block_table<br/>[max_num_reqs, max_num_blocks_per_req]<br/>int32，CPU 权威 + GPU 副本"]
        NBLK["num_blocks_per_row<br/>[max_num_reqs]<br/>每行实际用了几个块"]
        SLOT["slot_mapping<br/>[max_num_batched_tokens]<br/>int64，compute_slot_mapping 产出"]

        NBLK -.有效长度约束.-> BTMAP
        BTMAP -.经 compute_slot_mapping 生成.-> SLOT
    end
```

这个类在 vllm/v1/worker/block_table.py 它维护一张 `[max_num_reqs, max_num_blocks_per_req]` 的 int32 张量，加一个 `num_blocks_per_row` 记录每行实际用了几个块，再加一个 slot_mapping 的 int64 buffer

调度器在 CPU 侧决定好当前 batch 的块分配，通过 append_row / add_row 写进这张表的 numpy 视图，然后同步到显存。attention kernel 下一步直接从显存里读这张表

###### KVCache本体位置
上面两个结构都是元数据，真正装 K/V 数值的是显存里的大张量：

```text
gpu_kv_cache（通常每层一个）
shape ≈ [num_gpu_blocks, block_size, num_kv_heads, head_dim]
```

KVCacheBlock 的 block_id 就是这张表的下标，靠它和 BlockPool 对齐。 所以 block_table 的"CPU 权威 + GPU 副本"是索引的副本，不是 KV 数据的副本。

#### 只缓存满块：命中率与重算成本的取舍

一个块写满之后，才根据它里面的完整 token 内容算哈希，存进 cached_block_hash_to_block，供后来的请求命中复用。

没写满的块，内容还会变，哈希不稳定，所以不往里放。每次都要重新算，牺牲少量命中长度，换取哈希表、块管理和缓存一致性的大幅简化

这就直接引出了 append-only：既然未满块不进哈希表、不参与跨请求共享，那就不存在"两个请求共享一个未满块、某个要写时得复制"的场景。

代价: 每个请求的末尾最多有 block_size 个 token 无法被前缀缓存覆盖。而且命中还有一个额外的截断——即使满块全部命中，命中上限是 num_tokens - 1，最后一个 token 必须重新跑一遍 forward 来产生 logits，所以实际可命中的 token 数还要再减 1。

#### solt计算链路
 
```mermaid
flowchart TD
    A["token 的绝对位置 pos"] --> B["pos // block_size"]
    B --> C["逻辑块号 logical_block_idx"]
    C --> D["查 block_table[req_id][logical_block_idx]"]
    D --> E["物理块号 physical_block_id"]
    A --> F["pos % block_size"]
    F --> G["块内偏移 offset_in_block"]
    E --> H["拼接"]
    G --> H
    H --> I["全局 slot = physical_block_id * block_size + offset_in_block"]
```