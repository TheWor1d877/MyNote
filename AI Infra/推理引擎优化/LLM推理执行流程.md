## Prefill and Decode 介绍
LLM 推理采用 Autoregressive Decoding（自回归生成）机制，模型根据已有 Token 序列逐步预测下一个 Token。
- **Prefill（提示词处理）**：处理完整输入序列，计算各层 Attention 的 Key、Value，并写入 KV Cache。
- **Decode（逐 Token 生成）**：基于已有 KV Cache 处理当前生成位置，产生下一个 Token，并更新 KV Cache

|维度|Prefill|Decode|
|---|---|---|
|输入 Token 数|整段 Prompt|当前生成位置|
|Query 长度|\(S\)|\(1\)|
|Key/Value 长度|\(S\)|\(t\)|
|主要计算形态|大规模矩阵运算|小规模矩阵运算|
|序列并行度|高|低|
|生成依赖|输入序列已知|依赖前一轮生成结果|
#### GPU资源特征
**Prefill：**
- 大规模 GEMM 提供较高 Tensor Core 利用率。
- Attention 计算量随输入序列长度增长。
- 计算密集度较高，通常表现为 Compute-Bound。
- FlashAttention 通过分块计算与 IO 优化降低 HBM 访问开销。

**Decode：**
- 每轮只处理少量 Query。
- 每轮 Attention 需要读取历史 KV Cache。
- 模型权重在每轮计算中持续参与运算。
- 小 Batch 下矩阵规模较小，计算单元利用率受限。
- 权重与 KV Cache 的显存读取带宽成为核心性能约束，通常表现
- 为 Memory-Bound。

![Prefill 与 Decode 整体节奏对比](../../Attachments/prefill-decode-overview.svg)

## Prefill and Decode 工作机制
假设：
- 隐藏维度 `d`，词表大小 `V`
- 每层有独立的 `Wq/Wk/Wv`，形状都是 `d x d`；LM Head 是 `d x V`
- 用户输入 **10 个 token**，模型要生成 **5 个输出 token**
- 每层的 KV Cache 独立存一份

#### Prefill：把 10 个输入 token 一次性“铺开”算完
1. Embedding。 10 个 token id 变成 `10 x d` 的向量。

2. 每层一次性投影出 Q/K/V。进入某一层，用本层的 `Wq/Wk/Wv` 对全部 10 个位置同时做矩阵乘法，得到三份 `10 x d`。注意这里是**批量并行**，10 个位置一起算，不是一个个来。

3. 层内 Attention。Q 乘 K 转置，得到 `10 x 10` 的分数矩阵；加 causal mask 后 softmax 得到 `10 x 10` 的权重；权重乘 V，得到本层输出 `10 x d`。
这里 causal mask 的直觉是：**第 i 个 token 只能从位置 ≤ i 的 token 取信息，不能偷看后面的**。分数矩阵里的每一行，就是“这个位置该从哪些历史位置取多少信息”。

4. K/V 入 Cache，Q 丢弃。这一层算出的 K/V（`10 x d`）存进本层 KV Cache；Q 用完就扔，不保留。每层都重复这套动作，Prefill 结束时，**每层 Cache 都是 `10 x d`**。

5. 采样第 1 个输出 token。** 走完所有层后，只取**最后一层第 10 个位置**的输出（`1 x d`），过 LM Head 得到 `1 x V` 的 logits，softmax 后采样出第 1 个输出 token——也就是总序列的第 11 个 token。

#### Decode：每步只喂 1 个 token，查历史、追加自己
Decode 的节奏和 Prefill 完全不同：**每一步只输入最新 1 个 token，形状 `1 x 1`，Embedding 后是 `1 x d`**。

以“生成第 2 个输出 token”这一步为例：
1. 输入第 1 个输出 token，投影出 q/k/v，都是 `1 x d`

2. 当前的 k/v **追加**进本层 Cache，Cache 从 `10 x d` 变成 `11 x d`

3. 当前 q（`1 x d`）去查 Cache 里全部历史 K（`11 x d` 转置成 `d x 11`），得分数 `1 x 11`

4. softmax 得权重 `1 x 11`，权重乘 V_cache（`11 x d`），得本层输出 `1 x d`

5. 走完所有层，最后一层输出过 LM Head，采样出第 2 个输出 token
后面每一步都是同一个模式，只是 Cache 长度每次 +1

![单层数据流对照：Prefill 批量 vs Decode 单步](../../Attachments/prefill-decode-layer-dataflow.svg)

生成结束。最终 Cache 长度是 14，不是 15——因为第 5 个输出 token 从没被喂回模型，它的 K/V 根本没算过。如果还要生成第 6 个，才会把第 5 个喂回去，Cache 变 15。

#### Prefill 和 Decode 对比

| 表格           | Prefill（无缓存）           | Decode                   |
| ------------ | ---------------------- | ------------------------ |
| 输入           | 全部 `L` 个 prompt token  | 最新 1 个 token             |
| 输入形状         | `L x d`                | `1 x d`                  |
| Q/K/V 算哪些位置  | 全部 `L` 个               | 只算当前 1 个                 |
| Attention 看谁 | 输入内部做 causal attention | 当前 q 查 Cache 里**所有历史 K** |
| Cache 写入     | 写入全部 `L` 个位置的 K/V      | 追加当前 1 个位置的 K/V          |
| Cache 长度     | 0 → `L`                | `T` → `T+1`              |
| 并行性          | `L` 个位置并行              | 1 个位置                    |

关键对照点：**历史 token 的 K/V 在 Decode 里从不重算，直接从 Cache 读**；而 Prefill 里没有“历史”可读，历史就是它自己内部刚算出来的。

#### Prefill 命中前缀缓存时
现实里新请求常常和已有缓存共享一段前缀。这时 Prefill 不再是“从零铺开”，而是只铺未命中的那一段
举个例子：`B = 16`，prompt 长度 `L = 40`，已有缓存覆盖前 `M = 32` 个 token（2 个完整块）。那么：
- 前 32 个 token **命中**：不输入模型、不重算 Q/K/V，直接复用已有物理块
- 只把后 8 个 token 送进模型，输入形状 `8 x d`
- 这 8 个 token 的 Q 要查 **前 32 个命中块的 K + 这 8 个内部位置 ≤ i 的 K**
- 这 8 个 token 的 K/V 追加进 Cache，Cache 从 32 变成 40
- 产出仍然是采样第 1 个输出 token
和“无缓存 Prefill”对照，只有三处变化：**输入变短（`L-M`）、只算未命中位置的 Q/K/V、Attention 多查了一段命中前缀的 K**。Cache 写入只追加未命中部分，命中块不重算、不重写。

![KV Cache 增长时间线与前缀缓存命中示意](../../Attachments/kv-cache-growth-and-prefix-hit.svg)