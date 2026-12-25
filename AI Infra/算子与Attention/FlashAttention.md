## FlashAttention原理
改变数据的搬运方式，不改变Attention的数学公式
标准 Attention 实现会将 `N` * `N` 的注意力矩阵完整写入 HBM，导致显存复杂度为 
O(n^2)
显存相对于SRAM来说速度很慢
FlashAttention 通过三个关键技术避免这一瓶颈：
#### 分块计算
不让中间结果落地到HBM上面，而是都在SRAM中完成

传统Attention：
```text
第1步：从 HBM 读 Q、K → 算 S = QK^T → 把 S 写回 HBM
第2步：从 HBM 读 S → 算 P = softmax(S) → 把 P 写回 HBM
第3步：从 HBM 读 P、V → 算 O = PV → 把 O 写回 HBM
```
瓶颈在于`S`与`P`的反复读写，时间复杂度O(n^2)

FlashAttention的做法：
将`QKV`都切开
```text
Q: [Q₁, Q₂, Q₃, ..., Q_{T_r}]
K: [K₁, K₂, K₃, ..., K_{T_c}]
V: [V₁, V₂, V₃, ..., V_{T_c}]
```
```mermaid
flowchart TD
    A["输入 Q、K、V"] --> B["划分为多个 Block"]
    B --> C["加载 Q Block"]
    C --> D["加载 K、V Block"]
    D --> E["计算局部 Attention Score"]
    E --> F["Online Softmax"]
    F --> G["更新局部输出"]
    G --> H{"是否处理完所有 K、V Block？"}
    H -->|否| D
    H -->|是| I["输出 O"]
```


#### 代码
```Cpp
for i in Q_blocks:                        // 外层循环：每次处理一个 Q 块（大小 B）
    m, l, O = -inf, 0, 0                  // m=已见分数最大值, l=指数和, O=输出累加器
    for j in KV_blocks:                   // 内层循环：遍历所有 K/V 块
        S = Q_i · K_j^T                   // 算当前 Q 块与这个 K 块的分数矩阵（B×B，只在快速缓存里）
        mNew = max(m, rowmax(S))          // 把本块行最大值并入全局最大值，得到新的全局最大值
        alpha = exp(m - mNew)             // 旧累积量基于旧最大值 m，现在换成 mNew，要乘这个修正因子
        P = exp(S - mNew)                 // 本块分数减新最大值后取指数，得到本块的 softmax 分子
        l = alpha * l + rowsum(P)         // 更新归一化分母：旧的先修正，再加上本块的指数和
        O = alpha * O + P · V_j           // 更新输出：旧的先修正，再加上本块 P 对 V 的加权和
        m = mNew                          // 最大值更新为本轮的新值，供下一块用
    O = O / l                             // 所有 K/V 块遍历完，l 是完整分母，统一归一化
    write O to HBM                        // 只把最终结果写回慢速显存
```
###### 优点：
- 从 HBM 只读取 `Q`、`K`、`V`（一次），只写入最终结果 `O`（一次）。
- 中间的 `S`（分数矩阵）和 `P`（指数化分数矩阵）只在 SRAM 里以小块形式产生和用完，从不写回 HBM。
- 因此 HBM 的读写量大幅下降，瓶颈从内存带宽转回计算本身。

###### 时间复杂度：
- 前向的时间复杂度为 O(N² · d / √M)，其中 `N` 是序列长度，`d` 是头维度，`M` 是 SRAM 容量（以元素个数计）。
- 直观理解：把块大小取到 `√M`，使每块 `S`/`P` 能塞进 SRAM，这样 HBM 访问次数被压到最低；总计算量仍是 O(N²·d)，但慢速内存的搬运量降到 O(N²·d / √M) 量级。
- 当 SRAM 足够大（`M` 随硬件增大）时，这个因子变小，实际加速越明显；这也是为什么分块大小 `B` 通常取和 `√M` 同量级的值。

#### 在线Softmax
分块计算的时候，每个块只能看到部分Key
为了保证最后的Softmax结果正确,使用在线Softmax
```text
对每个块 j，计算局部最大值 m_j 和局部指数和 l_j：
  m_j = max(S_j)          // 当前块的行最大值
  l_j = sum(exp(S_j - m_j))  // 当前块的归一化分母

全局 Softmax 通过递推更新：
  m_new = max(m_old, m_j)
  l_new = l_old · exp(m_old - m_new) + l_j · exp(m_j - m_new)
  O_new = (l_old · O_old · exp(m_old - m_new) + P_j · V_j · exp(m_j - m_new)) / l_new
```
这样只需一次前向遍历，无需存储完整的 `n`×`n` 矩阵

#### 重计算
反向传播计算梯度时，需要用到前向里的指数化分数矩阵 `P`（即 `exp(S - mNew)`，`N`×`N` 大小）。FlashAttention 选择不在前向时把这个矩阵存下来，而是在反向时用 `Q`、`K` 和保存的少量统计量（`m`、`l`、`O`）重新算一遍 `P`。因为重算发生在访问极快的 SRAM 里，多算一遍的代价远小于把 `N`×`N` 矩阵写进再读出慢速 HBM 的代价。这就是用额外计算换内存带宽的典型做法。

## FlashAttention-2
FlashAttention-2是FlashAttention的改进版本
保留了分块计算与在线SoftMax这些减少HBM读写的优化

进一步优化了 GPU 并行计算方式，提高 GPU 计算资源利用率 

#### 减少非矩阵乘法运算
GPU 的 Tensor Core 擅长矩阵乘法，而普通计算单元执行部分非矩阵乘法操作的效率相对较低。
FlashAttention-2 减少 Softmax 更新等过程中的冗余操作，让更多时间用于高效矩阵乘法。

在FlashAttention中，每处理一个新的 K、V Block，都需要更新三个统计量：
m：当前最大值。
l：当前指数和。
o：当前加权输出累积值
这里的核心问题是：每处理一个 Block，都需要执行最大值计算、指数运算和归一化统计量更新。

FlashAttention-2 不必在每次迭代时都对输出进行归一化，可以先维护未归一化的累积结果，最终所有 Block 处理完成后，再统一归一化

#### 增加 Sequence Length 维度的并行
GPU 要获得较高的利用率，就需要有足够多的 Thread Block 分配到不同 SM 上执行。

FlashAttention-1 主要按照 Batch 和 Head 分配 Thread Block。
假设：$B=1,\quad H=8$，那么总共有：$B\times H=8$ 个 Thread Block。
假设 GPU 有 108 个 SM，那么最多只有 8 个 SM 能够同时获得这些 Block 的工作，其余 SM 暂时没有对应任务。

FlashAttention-2 增加了沿 Sequence Length 维度的并行
假设：
N=8192，将 Q 的序列维度划分为 16 个 Block。每个 Block 负责一部分 Query：$Q_1,Q_2,\ldots,Q_{16}$每个 Query Block 都需要与完整的 K、V 序列进行 Attention 计算。
因此，任务数量从:$B\times H=8$，增加到：$B\times H\times16=128$ 这样就能为更多 SM 提供计算任务。

```mermaid
flowchart TB
    subgraph FA1["FlashAttention-1"]
        A["Batch × Head"]
        A --> B1["Head 1"]
        A --> B2["Head 2"]
        A --> B3["..."]
        B1 --> C1["一个 Thread Block"]
        B2 --> C2["一个 Thread Block"]
    end
    subgraph FA2["FlashAttention-2"]
        D["Batch × Head"]
        D --> E["Head 1"]
        E --> F1["Q Block 1"]
        E --> F2["Q Block 2"]
        E --> F3["Q Block 3"]
        E --> F4["..."]
    end
```

#### 优化 Warp 之间的任务分配
一个 Thread Block 内的 Warp 可以协同完成矩阵计算，但 Warp 之间的数据交换可能需要使用 Shared Memory，并进行同步

FlashAttention-1是Sliced-K的，Q 则由各个 Warp 共同使用。
每个 Warp 只能得到部分 K、V 对应的 Attention 计算结果。最终需要将各个 Warp 的中间结果汇总，才能得到完整输出。这会增加 Shared Memory 读写和同步开销

 FlashAttention-2是Sliced-Q的，所有 Warp 都可以访问相同的 K、V 数据。每个 Warp 独立完成自己负责的 Query 对应的 Attention 计算
 
![[Attachments/Pasted image 20261204175629.png]]

## FlashAttention-3
FlashAttention-3 是 FlashAttention 系列的第三代优化算法，主要针对 NVIDIA Hopper 架构 GPU（例如 H100）进行优化。

FlashAttention-3 则进一步利用 Hopper GPU 的新硬件特性，重点解决：
- 数据搬运和计算无法充分重叠的问题。
- 矩阵乘法和 Softmax 之间的等待问题。
- FP8 低精度计算带来的数值精度问题。

```mermaid
flowchart TD
    A["加载 Q、K、V 数据"] --> B["TMA 异步数据搬运"]
    B --> C["WGMMA 执行矩阵乘法"]
    C --> D["Softmax 更新"]
    D --> E["计算 Attention 输出"]
    E --> F["输出 O"]

    B -.-> G["优化一：数据搬运与计算重叠"]
    C -.-> H["优化二：矩阵乘法与 Softmax 重叠"]
    E -.-> I["优化三：FP8 低精度计算"]
```


#### Warp Specialization + TMA
FlashAttention 的分块计算需要从HBM中加载一部分QKV到SRAM，然后执行矩阵乘法。
加载数据时，计算单元可能在等待；执行计算时，负责数据搬运的资源可能没有充分利用。
如果数据搬运和计算能够同时进行，就可以减少这些等待时间


TMA 全称：Tensor Memory Accelerator。它是 Hopper GPU 引入的专用数据搬运硬件。
负责异步将数据从HBM搬运到SRAM/Shared Memory
传统方式通常需要线程参与数据加载、地址计算和边界处理。
TMA 可以将这些工作交给专用硬件完成，减少线程负担。

Warp Specialization：专门化分工
让不同的 Warp Group 承担不同职责，而不是所有 Warp 都执行相同类型的任务。
主要是两类任务：
Producer：使用 TMA 加载 Q、K、V
Consumer：使用 WGMMA 执行矩阵乘法
这里的 Producer 和 Consumer 并不是两个独立 GPU，而是同一个 GPU 内不同 Warp Group 的分工。

#### 异步矩阵乘法与 Softmax 流水线
传统执行方式中，三个阶段之间存在依赖关系
```mermaid
flowchart TD
    A["GEMM 1：QKᵀ"] --> B["Softmax"]
    B --> C["GEMM 2：PV"]
```

矩阵乘法和 Softmax 使用的 GPU 硬件计算资源不同，但传统执行方式存在等待，无法充分利用两者的并行能力。
即使矩阵乘法执行得很快，Softmax 仍然可能成为性能瓶颈

利用Hopper GPU的异步WGMMA，将不同迭代中的矩阵乘法与SoftMax重叠执行
WGMMA 发出指令后，矩阵计算可以在 Tensor Core 后台执行，而 Warp Group 可以继续发出其他指令。
因此，不必每次发出矩阵乘法后立即等待它完成

###### Ping-Pong Scheduling
Ping-Pong 可以理解为两个 Warp Group 交替工作。

|时间|Warp Group A|Warp Group B|
|---|---|---|
|T1|执行 GEMM|等待|
|T2|执行下一次 GEMM|执行 Softmax|
|T3|执行 GEMM|执行 Softmax|
|T4|执行下一次 GEMM|执行 Softmax|

当 A 执行矩阵乘法时，B 可以利用其他计算单元执行 Softmax。

###### Intra-Warpgroup Pipelining
即使只有一个计算 Warp Group，也可以通过指令重排实现 GEMM 和 Softmax 的部分重叠。

关键：**不必等待当前 Block 的所有操作完全结束，就可以提前启动下一轮的矩阵乘法。**

|时间|Tensor Core|Softmax 计算单元|
|---|---|---|
|T1|计算 \(S_j\)|空闲|
|T2|启动 \(S_{j+1}\)|计算 \(P_j\)|
|T3|计算 \(P_jV_j\)|处理其他工作|
|T4|启动 \(S_{j+2}\)|计算 \(P_{j+1}\)|

#### FP8 Block Quantization
FP8 的数值表示范围和精度有限，直接使用可能造成较大的数值误差。
假设一个矩阵：

$$X= \begin{bmatrix} 0.1 & 0.2\\ 10 & 100 \end{bmatrix}$$
如果整个矩阵共用一个缩放因子，那么为了适应最大值 100，较小的数值可能损失较多有效精度。

Block Quantization 的做法是,将矩阵划分为多个 Block，每个 Block 独立计算 Scale。
```mermaid
flowchart TD
    A["原始矩阵 X"] --> B["划分多个 Block"]
    B --> C["Block 1"]
    B --> D["Block 2"]
    B --> E["Block 3"]
    C --> F["计算 Scale 1"]
    D --> G["计算 Scale 2"]
    E --> H["计算 Scale 3"]
    F --> I["FP8 量化"]
    G --> I
    H --> I
```
核心目的：在尽可能控制精度损失的前提下，提高矩阵乘法吞吐量。

## Flash Decoding
Decode 阶段的 GPU 并行度不足，单个请求的单个Attention Head的Query长度为1，Query Block 维度基本无法提供足够的并行任务
即使 KV Cache 非常长，传统实现也可能只有有限数量的 Attention Head 级别任务。

#### 沿着KV Sequence维度并行
FlashDecoding 不再让一个 CTA 负责一个 Query Head 的全部 KV 序列，而是将 KV 序列切分成多个块。
```mermaid
flowchart TD
    A["<b>输入 Q、K、V</b><br/>单个 Decode Query + 历史 KV Cache"]
    B["<b>KV Sequence 分块</b><br/>Split KV into multiple chunks"]
    
    subgraph Blocks [" "]
        direction LR
        C0["<b>KV Block 0</b><br/>局部 QKᵀ<br/>局部 Softmax<br/>局部 PV"]
        C1["<b>KV Block 1</b><br/>局部 QKᵀ<br/>局部 Softmax<br/>局部 PV"]
        C2["<b>KV Block 2</b><br/>局部 QKᵀ<br/>局部 Softmax<br/>局部 PV"]
    end
    
    D["<b>Partial Attention Results</b><br/>每个分块输出局部统计量和局部结果"]
    E["<b>Merge / Reduction</b><br/>归并所有分块结果"]
    F["<b>最终 Attention Output</b>"]

    A --> B
    B --> C0 & C1 & C2
    C0 & C1 & C2 --> D
    D --> E
    E --> F
```
