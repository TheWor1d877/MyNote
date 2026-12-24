GPU 侧 BlockPool 容量受显存限制。块被重新分配并覆写后，其哈希条目被删除，对应前缀的 KV 数据在 GPU 侧永久丢失，后续同前缀请求需要重算 Prefill。淘汰策略解决的是“淘汰谁”，解决不了“淘汰掉之后还想用”的问题。

BlockPool 管理 GPU 侧的物理块，块数量由显存决定，有硬上限。缓存满时只能淘汰，没有别的空间可用。块被淘汰、重新分配并覆写后，旧内容的哈希条目随之删除。GPU 侧不再有任何记录指向这段前缀，后续同前缀请求无法命中，只能走 Prefill 重算。

## Offload的逻辑
Offload 只改变未命中时的回退路径，原来回退到 Prefill 重算，现在回退到从 CPU 拷贝回显存。
1. 驱逐前复制
GPU 侧 BlockPool 容量受显存限制。块被重新分配并覆写后，其哈希条目被删除，对应前缀的 KV 数据在 GPU 侧永久丢失，后续同前缀请求需要重算 Prefill。淘汰策略解决的是“踢谁”，解决不了“踢掉之后还想用”的问题。
2. 命中时取回
后续同前缀请求到来时，GPU 侧不命中，但 CPU 侧有记账。执行路径从“重算 Prefill”变为“从 CPU 拷贝回显存”，拷贝完成后请求直接 forward。

```mermaid
flowchart LR
    A[GPU 块将被驱逐] --> B[复制到 CPU pinned 内存]
    B --> C[用同一块哈希记账]
    D[后续同前缀请求] --> E{GPU 命中?}
    E -->|是| F[直接复用]
    E -->|否| G{CPU 命中?}
    G -->|是| H[从 CPU 拷回显存]
    G -->|否| I[重算 Prefill]
```
## 控制面与数据面
调度器进程管账本和决策，Worker 进程管数据本体和实际拷贝

Scheduler 进程内的 KVCacheManager 下有两个管理器。BlockPool 管 GPU 块，维护块哈希到 GPU 块号的映射。OffloadingManager 管 CPU 块，维护块哈希到 CPU 块号的映射，以及每个 CPU 块的状态。
两套账本独立，仅通过块哈希对齐，不共享 `ref_cnt` 、`cached_block_hash_to_block`这些语义


Worker 进程持有 `gpu_kv_cache` 数据本体和 `block_table` / `slot_mapping`。OffloadingHandler 管 pinned CPU 池，并在独立 CUDA stream 上执行拷贝。控制面只发 LoadSpec / StoreSpec，实际搬运由数据面异步完成。

```mermaid
flowchart LR
    subgraph Scheduler["Scheduler 进程（控制面）"]
        direction TB
        KVCacheManager
        KVCacheManager --> BlockPool
        BlockPool --> A["cached_block_hash_to_block:<br/>BlockHash → gpu_block_id"]
        KVCacheManager --> OffloadingManager
        OffloadingManager --> B["_key_to_cpu_block_id:<br/>OffloadKey(hash + group) → cpu_block_id"]
        OffloadingManager --> C["_cpu_block_id_to_key:<br/>cpu_block_id → OffloadKey"]
        OffloadingManager --> D["_cpu_block_states:<br/>cpu_block_id → {FREE | STORED | LOAD_IN_FLIGHT | ...}"]
        OffloadingManager --> E["lookup / prepare_load / prepare_store"]
    end

    subgraph Worker["Worker 进程（数据面）"]
        direction TB
        G["gpu_kv_cache（KVCache 数据本体）"]
        H["block_table / slot_mapping"]
    end

    E -->|"LoadSpec / StoreSpec"| I["OffloadingHandler<br/>pinned CPU 池 + 独立 CUDA stream"]
```

## vllm中Offload的三个并发原语
三个原语都在控制面，负责决策和登记；实际拷贝交给数据面异步执行。
####  lookup
输入是当前请求按顺序排列的前缀块哈希列表，输出是从第一个块开始连续命中 CPU 侧的块数。它告诉调度器这段前缀不用重算，但需要从 CPU 搬回来。lookup 只做统计，不改变块状态。

#### prepare_store
触发时机：某个 GPU 块要被重新分配、其哈希条目即将删除时。触发条件是驱逐，不是请求到达。

动作：在 CPU 侧分配一个空闲块号，生成 StoreSpec 交给 Worker 异步执行 D2H 拷贝；拷贝完成后登记 CPU 块哈希，并把该块状态置为 STORED。

#### prepare_load
触发时机：lookup 命中了 CPU 侧的块，且调度器已为新请求分配了新的 GPU 块。

动作：先把该 CPU 块状态置为 LOAD_IN_FLIGHT，淘汰策略暂时跳过它；再生成 LoadSpec 交给 Worker 异步执行 H2D 拷贝。拷贝完成后 `block_table` 指向新的 GPU 块，请求可以 forward。

```mermaid
sequenceDiagram
    participant S as 调度器
    participant M as OffloadingManager
    participant W as Worker
    S->>M: lookup(前缀块哈希列表)
    M-->>S: 连续命中 CPU 块数
    S->>M: prepare_load(命中块, 新 GPU 块)
    M->>M: 状态置 LOAD_IN_FLIGHT
    M->>W: LoadSpec
    W-->>M: H2D 完成
    M->>S: block_table 指向新 GPU 块
    Note over S,M: 驱逐时走另一条路径
    S->>M: prepare_store(被驱逐 GPU 块)
    M->>W: StoreSpec
    W-->>M: D2H 完成
    M->>M: 登记哈希, 状态置 STORED
```
