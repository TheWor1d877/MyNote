## Ampere：A100
A100把现代数据中心 GPU 的几个重要设计方向集中体现了出来：矩阵计算专用化、片上存储扩展、结构化稀疏计算，以及 GPU 资源虚拟化。

- GA100：Ampere 数据中心 GPU 芯片的完整实现。
- A100：基于 GA100 的实际产品，启用了其中一部分资源。

|硬件资源|GA100 完整实现|A100 产品实现|
|---|---|---|
|GPC|8|7|
|TPC|64|约 56–57|
|SM|128|108|
|FP32 CUDA Core|8192|6912|
|Tensor Core|512|432|
|HBM2/HBM2e 堆栈|6|5|

#### A100上TensorCore的核心变化
Ampere 对 Tensor Core 做了一个重要的架构调整：
减少单个 SM 内 Tensor Core 的数量，但显著提高单个 Tensor Core 的计算能力
以 FP16/FP32 混合乘加为例：

|架构|每 SM Tensor Core 数量|单个 Tensor Core 每时钟 FMA 数|
|---|---|---|
|Volta / Turing|8|64|
|Ampere GA100|4|256|
相比 Volta/Turing，单 SM 的 Tensor Core 计算能力提高了 2 倍

Ampere 的 Tensor Core 支持**一个 Warp（32个线程）内的所有线程直接共享数据**，而 Volta 时代只能由 8 个线程共享。这种更深度的协作减少了对寄存器文件的重复读写压力，让每个 Tensor Core 在运算时能更快、更顺畅地获取所需数据，从而提升整体效率。

体现了硬件设计方向：
- 提高专用矩阵计算单元的吞吐能力。
- 优化矩阵操作中的操作数共享。
- 扩展更多计算精度。
- 让 Tensor Core 覆盖更多 AI 和 HPC 工作负载。

#### TF32
在 Ampere 之前，典型的 FP32 矩阵计算主要使用普通 FP32 CUDA Core 执行，Tensor Core 不支持用完整的 FP32 精度做矩阵乘法
Tensor Core 从 Volta 架构诞生之初，就是为混合精度设计的。第一代和第二代 Tensor Core 的核心能力是：接收 FP16（半精度） 的输入矩阵，进行乘加运算，然后可以用 FP32 来累加结果。

AI 训练有一个特点：很多矩阵计算并不一定需要完整 FP32 的尾数精度，却希望保留 FP32 的动态范围。
于是 NVIDIA 引入了 TF32（TensorFloat-32）：
**保留 FP32 的指数范围，降低尾数精度，让 FP32 数据能够通过 Tensor Core 加速。**

###### Tensor Core TF32 计算流程
```mermaid
flowchart TD
    A["FP32 输入矩阵 A、B<br/>仍以 FP32 格式保存在内存/寄存器中"]
    B["Tensor Core TF32 输入处理<br/>尾数精度：23 位 → 10 位<br/>指数范围：保留 FP32 的 8 位指数"]
    C["Tensor Core 矩阵乘加<br/>TF32 输入相乘<br/>FP32 累加"]
    D["FP32 输出矩阵<br/>结果以 FP32 格式输出"]

    A --> B --> C --> D
```


###### PyTorch 中使用TF32
```python
import torch

torch.backends.cuda.matmul.allow_tf32 = True

a = torch.randn(4096, 4096, device="cuda")
b = torch.randn(4096, 4096, device="cuda")

c = torch.matmul(a, b)
```
在支持 TF32 的 GPU 上，允许 TF32 后，符合条件的 FP32 矩阵乘法可以使用 Tensor Core。
实际是否使用以及具体采用什么算法，还取决于 PyTorch、cuBLAS、算子形状和运行时配置。

当你分析 PyTorch GEMM 性能时，必须确认实际使用的计算精度，否则对比不同 Kernel 的性能可能没有意义。

#### Structured Sparsity(结构化稀疏计算)
每连续 4 个元素中，至少有 2 个必须为零。就是稀疏的向量
**2:4 Structured Sparsity 是对参与计算的输入数据施加的结构约束，不是对计算结果 C 的要求。**
可以对矩阵进行结构化稀疏计算来跳过无意义的与0值的计算过程

```mermaid
flowchart TD
    classDef input fill:#1e3a5f,stroke:#4a90d9,stroke-width:2px,color:#fff
    classDef process fill:#2d4a2d,stroke:#5cb85c,stroke-width:2px,color:#fff
    classDef sparse fill:#5c3d1e,stroke:#e8a838,stroke-width:2px,color:#fff
    classDef hardware fill:#4a1e4a,stroke:#b86bd9,stroke-width:2px,color:#fff
    classDef output fill:#1e3a5f,stroke:#4a90d9,stroke-width:2px,color:#fff

    A["原始权重 W<br/>FP16 / BF16 / 其他支持格式"]:::input

    B["Structured Pruning<br/>按 2:4 模式选择并置零权重<br/>每组 4 个权重中保留 2 个非零"]:::process

    C["Sparse Representation<br/>压缩非零权重 + 元数据<br/>仅存储 2 个有效值及位置索引"]:::sparse

    D["Sparse Tensor Core<br/>利用稀疏模式跳过零值乘法<br/>2:4 结构化稀疏加速"]:::hardware

    E["输出 Y<br/>正常矩阵计算结果<br/>不要求 Y 也是稀疏的"]:::output

    A --> B --> C --> D --> E
```

#### MIG
一张物理 GPU 能不能被切分成多个具有硬件资源隔离能力的 GPU 实例，让多个不同任务同时使用？
传统情况下，多个容器可以共享同一张 GPU，但这种共享并不意味着它们拥有独立的 SM、显存容量和缓存资源。
MIG 则进一步从硬件资源层面实现分区。

![[Attachments/Pasted image 20261210134826.png]]

A100 最多可以划分为 7 个 GPU Instances（GI）。
每个 GI 可以拥有独立分配的：
- SM 计算资源。
- L2 Cache 资源切片。
- HBM 显存容量。
- 对应的显存控制器资源。
每个 GPU Instance 还可以进一步创建 Compute Instance（CI），用于划分计算资源。

| 名称                   | 作用                          |
| -------------------- | --------------------------- |
| GPU Instance（GI）     | 划分 GPU 的主要硬件资源，包括计算、缓存和显存资源 |
| Compute Instance（CI） | 在 GI 内进一步划分计算资源             |

#### 数据搬运
`cp.async` 是 Ampere（Compute Capability 8.0）引入的重要机制。
它属于 GPU 内部数据搬运，不是 CPU 到 GPU 的 PCIe DMA。

Global Memory不经过iregister，而是直接异步搬运到Shared Memory

## Hopper：H100
A100 的 SM 已经具备成熟的 Tensor Core 和异步数据搬运机制。
H100 并不是简单增加 CUDA Core 和 Tensor Core 数量，而是进一步改变了 SM 的执行组织。

|维度|A100（Ampere）|H100（Hopper）|
|---|---|---|
|Tensor Core|第三代|第四代|
|低精度计算|FP16、BF16、TF32、INT8 等|增加 FP8|
|矩阵计算接口|MMA|WGMMA 等|
|数据搬运|`cp.async`|TMA|
|协作范围|Thread Block|Thread Block Cluster|
|跨 SM 存储协作|传统全局存储机制|Distributed Shared Memory|
|同步机制|常规同步及异步机制|新增更丰富的异步同步机制|

#### 第四代 Tensor Core：
A100 的第三代 Tensor Core 已经支持 TF32、FP16、BF16 等矩阵计算模式。
H100 的第四代 Tensor Core 在这些能力之上增加了 **FP8** 支持。

H100 的 FP8 Tensor Core 峰值吞吐量约为 FP16/BF16 的两倍（相同产品规格、相应计算条件下）。

#### Transformer Engine
Transformer 模型的计算瓶颈通常在于Linear Layer中的矩阵乘法。现代 GPU的 FP8 Tensor Core 在进行 FP8 矩阵运算时，吞吐量是 FP16 的两倍
但是FP8 的问题是：数值表示范围和精度都比 FP16/BF16 更有限。
如果直接把所有数据转成 FP8，可能造成数值溢出或精度损失。

因此 Hopper 引入了 **Transformer Engine**，用于管理数字的精度转换与缩放过程，尽量在性能与数值稳定性之间取得平衡。

它的核心工作可以理解为：
1. 根据张量的数值分布与范围来选择FP8格式
2. 选择 scaling 方式，并使用 scaling factor（缩放因子）调整数据范围。让数据变成适合下一层计算的格式。
3. 在需要时使用反量化恢复成 FP16/BF16 等更高精度进行计算

#### TMA
在 A100 中，Kernel 可以通过 `cp.async` 将 Global Memory 的数据异步搬运到 Shared Memory。
A100需要线程执行 Load，再将数据写入 Shared Memory；`cp.async` 让数据搬运与其他计算重叠。

H100 引入 **Tensor Memory Accelerator（TMA）**，进一步降低了数据搬运对 CUDA Thread 的占用。
它支持 1D 到 5D Tensor 的搬运，能够根据预先准备的 Copy Descriptor 描述数据形状、Stride 和搬运区域。

TMA，可以由一个线程发起基于 Descriptor 的搬运任务，后续的数据地址生成与搬运交由 TMA 硬件处理，其他线程可以继续做独立计算。

用途：
- Global Memory → Shared Memory。
- Shared Memory → Global Memory。
- 多维 Tensor 数据传输。
- 特定的 Tensor 布局转换和数据处理。

注意：TMA 不是 DMA 的替代品，而是面向 GPU 内部 Tensor 数据搬运的专用硬件机制。DMA 仍然存在，负责 GPU 与 CPU、GPU 与其他设备之间的数据传输等任务。
![[Attachments/Pasted image 20261210164439.png]]

|比较维度|Ampere cp.async|Hopper TMA|
|---|---|---|
|硬件|异步拷贝机制|专用 Tensor 搬运引擎|
|发起方式|线程发起|线程提交描述符和搬运请求|
|地址计算|软件参与较多|支持硬件处理多维地址|
|数据维度|主要是连续数据块|支持多维 Tensor|
|目标|Shared Memory|Shared Memory / Global Memory|
|同步|Async Copy Group 等|mbarrier 等机制|
###### Tensor Descriptor
描述一个 Tensor 在 Global Memory 中如何组织，以及如何进行多维数据访问的元数据。

Tensor Descriptor 需要描述：
- Tensor 的基地址。
- 各维度大小。
- 各维度的内存步长（Stride）。
- 数据元素格式。
- Tile 的布局信息。
- 对齐及相关访问属性。

当我们需要从大矩阵中提取一个Tile，A100上需要软件组织各个数据元素的地址，但是在H100的TMA上，只需要预先准备好多Tensor Descriptor与本次传输需要的坐标信息，就可以执行整个Tile的搬运
$$
A_{tile}=A[m_0:m_0+B_M,\ n_0:n_0+B_N]
$$

#### Thread Block Cluster
Thread Block Cluster允许多个 Thread Block 被组织成一个 Cluster，并保证这些 Block 能够并发调度到同一个 GPC 内的一组 SM 上。

A100 上，一个 Thread Block 在一个 SM 上执行。不同 Block 之间通常需要通过 Global Memory 等机制交换数据。对于一些需要多个 Block 协同处理的大型矩阵计算，这种限制会增加数据交换成本。

H100 引入了 **Thread Block Cluster**。
它允许多个 Thread Block 被组织成一个 Cluster，并保证这些 Block 能够并发调度到同一个 GPC 内的某一组 SM 上。
```text
             Thread Block Cluster
       ┌────────────────────────────┐
       │                            │
       │  ┌────────┐  ┌────────┐    │
       │  │Block 0 │  │Block 1 │    │
       │  │ SM 0   │  │ SM 1   │    │
       │  └────────┘  └────────┘    │
       │                            │
       │  ┌────────┐  ┌────────┐    │
       │  │Block 2 │  │Block 3 │    │
       │  │ SM 2   │  │ SM 3   │    │
       │  └────────┘  └────────┘    │
       │                            │
       └────────────────────────────┘
```

###### Distributed Shared Memory
而是将 Cluster 内各个 SM 的 Shared Memory 组织成一个逻辑上可跨 Block 访问的分布式共享地址空间。
```text
             Cluster
                │
      ┌─────────┼─────────┐
      │         │         │
    SM 0      SM 1      SM 2
      │         │         │
     SMEM      SMEM      SMEM
      │         │         │
      └─────────┼─────────┘
                │
          Distributed
          Shared Memory
```
DSM 不意味着不同 SM 的 Shared Memory 具有与本地 Shared Memory 完全相同的访问延迟。
远程访问涉及跨 SM 通信，通常比本地 Shared Memory 访问成本更高。
因此，DSM 的目标是提供跨 SM 协作能力，而不是让远程访问变得和本地访问一样便宜。

###### TMA Multicast：TMA 与 Cluster 的结合
一个矩阵乘法，假设多个 Block 需要读取同一块 A Tile，但各自使用不同的 B Tile。
传统方式：多个bolck可能请求到相同的数据
```text
              Global Memory
                    │
          ┌─────────┼─────────┐
          ▼         ▼         ▼
        SM 0       SM 1      SM 2
        Load A     Load A    Load A
```

TMA Multicas在满足条件的时候，将一次Tensor数据搬运分发到Cluster中多个Block的shared memory中
```text
             Global Memory
                   │
                   ▼
                TMA
                   │
             Multicast
          ┌────────┼────────┐
          ▼        ▼        ▼
        SM 0      SM 1     SM 2
        SMEM      SMEM     SMEM
```

#### WGMMA与Warp Group
Hopper 引入 Warp Group 作为矩阵计算的重要协作单位。
$$1\ WarpGroup=4\ Warps=128\ Threads$$

大型矩阵乘法需要大量线程共同准备数据、组织矩阵操作，并管理结果。Warp Group 提供了比单个 Warp 更大的协作粒度。

Ampere 的 Tensor Core 编程路径主要围绕 Warp 组织矩阵计算，例如通过 mma.sync 指令执行矩阵乘法。

WGMMA 全称：**Warp Group Matrix Multiply-Accumulate**
Hopper 引入了新的指令：`wgmma.mma_async`
`wgmma.mma_async` 由一个 Warpgroup（4 个 Warp，共 128 线程）协作完成一次矩阵运算。这能更充分地利用 Hopper 上强大的 Tensor Core 算力。
指令发出后，Tensor Core 会在后台独立进行计算，Warpgroup 可以继续去执行其他任务（比如加载下一块数据），等需要结果时再通过 `wgmma.wait_group` 来等待。

后续的 Blackwell 架构（如 B200）虽然算力更强，但已经**弃用**了 WGMMA，改用新的 `tcgen05.mma` 指令。

CUDA 的组织层级因此扩展为：Grid→Cluster→Block→Warp Group→Warp→Thread

###### Warp Specialization
这是 Hopper 高性能 Kernel 设计中非常重要的**编程思想**。
让不同 Warp Group 承担不同职责。
以 GEMM 为例：
$$C_{M\times N}=A_{M\times K}B_{K\times N}$$

先将矩阵按照Tile的维度搬运到SHared Memory中
然后通过WGMMA发起矩阵运算，在计算过程中准备后续的Tile
所有的Tile计算完成之后累加结果

这意味着 Kernel 设计不再只是考虑如何让 Warp 高效执行 MMA，而是要考虑整个 Warp Group 的计算流水线。

#### Barrier
传统的 `__syncthreads()` 主要用于 Thread Block 内线程同步。
对于 TMA、WGMMA 以及跨 Block 的异步任务，仅靠普通线程屏障并不足以完整管理所有异步操作。Hopper 因此提供了更丰富的异步同步机制。

###### mbarrier：Memory Barrier
`mbarrier` 是 Hopper 异步数据搬运和同步机制中的关键组成部分。
它可以用于：
- Producer 和 Consumer 之间同步。
- TMA 数据搬运完成通知。
- 管理异步操作的完成状态。
- 控制 Shared Memory Buffer 的使用时机。
其中一个重要特征是：
**mbarrier 可以跟踪异步事务的完成，而不只是统计有多少线程到达屏障**

```mermaid
flowchart LR
    subgraph L[ ]
        direction TB
        A[Producer] --> B[发起 TMA]
        B --> C[设置预期<br/>Transaction Bytes]
        C --> D[TMA 搬运数据]
    end

    subgraph R[ ]
        direction TB
        E[完成 Transaction] --> F[mbarrier<br/>完成通知]
        F --> G[Consumer 开始使用<br/>Shared Memory]
    end

    D --> E

    style L fill:none,stroke:none
    style R fill:none,stroke:none
```

在 Hopper 的 CUDA 编程中，可以接触到：
- `mbarrier.init`
- `mbarrier.arrive`
- `mbarrier.expect_tx`
- `mbarrier.try_wait`
- `mbarrier.test_wait`

这些属于 PTX 层面的屏障操作。
在 CUDA C++ 中，也可以使用 `cuda::barrier` 等更高层抽象。

## Blackwell：B200

```mermaid
graph TD
    %% 统一样式定义
    classDef systemNode fill:#1a202c,stroke:#3b82f6,stroke-width:2px,color:#fff,rx:8px,ry:8px;
    classDef superchipNode fill:#2d3748,stroke:#10b981,stroke-width:2px,color:#fff,rx:8px,ry:8px;
    classDef gpuContainer fill:#0d1117,stroke:#3b82f6,stroke-width:2px,color:#fff,rx:10px,ry:10px;
    classDef dieNode fill:#1e293b,stroke:#475569,stroke-width:1px,color:#fff,rx:6px,ry:6px;
    classDef nvhbiNode fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff,rx:6px,ry:6px;
    classDef smNode fill:#1e1b4b,stroke:#6366f1,stroke-width:2px,color:#fff,rx:8px,ry:8px;
    classDef hidden fill:none,stroke:none,color:none;

    %% ================= 1. 最顶层：机架级系统 =================
    Sys["<b>GB200 NVL72</b><br/><span style='font-size:12px;color:#cbd5e1'>机架级计算系统</span><br/><br/><div style='display:flex; justify-content:space-between; gap:15px;'><div style='flex:1; background-color:#1e293b; border:1px solid #475569; border-radius:6px; padding:10px; text-align:center;'><b>36 × Grace CPU</b></div><div style='flex:1; background-color:#064e3b; border:1px solid #10b981; border-radius:6px; padding:10px; text-align:center;'><b>72 × B200 GPU</b></div></div><br/><span style='font-size:12px;color:#cbd5e1'>通过第五代 NVLink 和 NVLink Switch 构建 72-GPU 互联域。</span>"]:::systemNode

    %% ================= 2. 超级芯片层 =================
    Superchip["<b>GB200 Grace Blackwell Superchip</b><br/><span style='font-size:12px;color:#cbd5e1'>CPU + GPU 超级芯片</span><br/><br/><div style='display:flex; justify-content:space-between; gap:15px;'><div style='flex:1; background-color:#1e293b; border:1px solid #475569; border-radius:6px; padding:10px; text-align:center;'><b>Grace CPU</b></div><div style='flex:1; background-color:#064e3b; border:1px solid #10b981; border-radius:6px; padding:10px; text-align:center;'><b>B200 GPU × 2</b></div></div><br/><span style='font-size:12px;color:#cbd5e1'>Grace CPU 与两颗 B200 GPU 通过 NVLink-C2C 等高速互联组成超级芯片。</span>"]:::superchipNode

    Sys -->|"包含 / 互联"| Superchip

    %% ================= 3. 单颗 GPU 内部构造层 =================
    subgraph GPU ["Blackwell B200 GPU 内部架构"]
        direction TB
        
        %% 使用连线连接两个 Die，配合隐形节点居中
        Die0["<div style='padding:10px;text-align:center;'><b>Blackwell Die 0</b><br/><span style='font-size:12px;color:#cbd5e1'>多个 GPC / SM</span></div>"]:::dieNode
        NVHBI["<b>NV-HBI</b><br/><span style='font-size:12px;color:#cbd5e1'>高速片间互联</span>"]:::nvhbiNode
        Die1["<div style='padding:10px;text-align:center;'><b>Blackwell Die 1</b><br/><span style='font-size:12px;color:#cbd5e1'>多个 GPC / SM</span></div>"]:::dieNode

        %% 这里使用实线或者粗线直观连接两个 Die (符合您的需求)
        Die0 ---|高速互联| NVHBI
        NVHBI ---|高速互联| Die1
        
        %% 辅助排版：强制将 Die0 和 Die1 横向排列
        Die0 ~~~ Die1
    end
    class GPU gpuContainer;

    Superchip -->|"单颗 B200 拆解"| GPU

    %% ================= 4. 最底层：执行资源 =================
    SM["<b>SM (流式多处理器)</b><br/><span style='font-size:12px;color:#cbd5e1'>CUDA Core / Tensor Core / Warp Scheduler / Register File</span><br/><br/><span style='font-size:12px;color:#94a3b8'>具体计算与执行资源</span>"]:::smNode

    GPU -->|"内部包含海量"| SM

    %% 连线样式
    linkStyle default stroke:#4a5568,stroke-width:2px;
```

#### 双Die设计
随着 Die 面积增大，制造过程中出现缺陷的概率会上升，大面积芯片的良率控制也更加困难。因此，采用双 Die 架构成为一种应对方案。

Blackwell 的双 Die 设计并不意味着 CUDA 程序需要把一张 B200 当作两张 GPU 来使用。从 GPU 编程模型来看，B200 仍然是一个 GPU 设备；从芯片物理实现来看，它由两个计算 Die 组成，并通过片间互联协同工作。

以 H200 的物理结构为例：
- Die 0：拥有自己的一组 SM、计算资源和片上资源。
- Die 1：拥有另一组 SM、计算资源和片上资源。
- NV-HBI：负责两个 Die 之间的高速通信。
- 两个 Die：共同组成一个统一的 GPU 计算与内存访问域。

程序看到的是一个 GPU 设备，而不是把一颗 B200 的两个 Die 分别枚举成两张 GPU。这意味着：
- Kernel 可以在 GPU 的 SM 资源上执行。
- GPU 内部的 Die 间通信由硬件架构处理。
- 程序不需要像跨 GPU 通信那样，显式使用 NCCL 在两个 Die 之间传输数据。

但这并不代表两个 Die 之间的通信没有成本。物理上的数据访问路径、互联带宽和访问位置仍然会影响性能。

- NV-HBI
NVIDIA 为 Blackwell 双 Die 设计的高速芯片间互联技术。带宽能达到10TB/s的速率
PCIe 是一种通用的设备互联总线，而 NV-HBI 是专门针对 Blackwell 双 Die 集成设计的片间互联。二者在设计目标上都不同


#### 第五代 Tensor Core
Tensor Core 的核心工作仍然是矩阵乘加，但是每一代都在改善三个方面：
1. 支持更多数值格式。
2. 提高单位时间内的矩阵计算吞吐量。
3. 改善矩阵数据的存储、搬运和累加方式
Blackwell 的重要方向是：在尽可能控制模型精度损失的情况下，使用更低位宽的数据完成更多计算

Blackwell支持**FP4、FP6**精度计算
FP4、FP6 并不是简单地把 FP8 的存储位数砍掉。它们需要配套的 Scaling 机制，才能尽量维持数值精度。

NVFP4 的核心思想是两级缩放：
$$x \approx x_{\mathrm{FP4}}\times s_{\mathrm{block}}\times s_{\mathrm{global}}$$

其中：
- $x_{\mathrm{FP4}}$：4 bit 的实际数值。
- $s_{\mathrm{block}}$：局部 Block Scaling Factor，使用 FP8 E4M3 表示。
- $s_{\mathrm{global}}$：整个 Tensor 的全局 FP32 缩放因子。

```mermaid
graph TD
    classDef container fill:#1e1e2e,stroke:#45475a,stroke-width:2px,color:#cdd6f4;
    classDef data fill:#313244,stroke:#89b4fa,stroke-width:1px,color:#cdd6f4;
    classDef globalScale fill:#f38ba8,stroke:#eba0ac,stroke-width:2px,color:#11111b,font-weight:bold;
    classDef localScale fill:#a6e3a1,stroke:#94e2d5,stroke-width:2px,color:#11111b,font-weight:bold;
    classDef math fill:none,stroke:none,color:#a6adc8;

    %% 全局层级
    Tensor["<b> 整个 Tensor (大矩阵)</b><br/>全局共享 1 个标量"]:::container
    
    GlobalS["<b>全局缩放因子 (Global Scale)</b><br/>FP32 精度"]:::globalScale
    Tensor -.->|"作用于整个 Tensor"| GlobalS

    %% 局部层级 (以 Block 0 为例)
    Tensor --> Block0["<b> Block 0 (数据块)</b><br/>包含 16 个 FP4 数值"]:::container
    Tensor --> BlockN["<b> Block 1 ~ N ...</b>"]:::container

    Block0 --> LS0["<b>局部缩放因子 (Local Scale)</b><br/>FP8 (E4M3) 精度"]:::localScale
    Block0 --> RawData["<b>原始数据</b><br/>16 个 FP4 数值"]:::data


    style Tensor stroke:#f38ba8,stroke-width:3px
    style Block0 stroke:#a6e3a1,stroke-width:3px
```

位宽越低，代表存储与带宽的开销越小，但是量化的误差就越来越难以控制

###### 不同数据类型的作用
- **BF16**：相对稳健，常作为训练和高精度路径。
- **FP8**：在精度与性能之间取得较好平衡。
- **FP6**：进一步降低数据量，适合经过验证的低精度计算路径。
- **FP4**：压缩最激进，适合量化策略和模型精度经过验证的场景。

#### Transformer Engine
Blackwell 延续Hopper的Transformer Engine这一设计，并将它升级为 Second-Generation Transformer Engine。
最核心的变化是： 从 Tensor-wise Scaling 转向更细粒度的 Microscaling
```text
======================================================================
Hopper: Tensor-wise Scaling
======================================================================
 Tensor
 ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
 │   Block 1    │ │   Block 2    │ │   Block 3    │ │   Block 4    │
 └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘
 └──────────────────────────────┬───────────────────────────────┘
                                │
                     所有 Block 共用一个 Scaling Factor
                                │
                                ▼
                               [ S ]

======================================================================
Blackwell: Microscaling
======================================================================
 Tensor(全局有一个)
 ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
 │   Block 1    │ │   Block 2    │ │   Block 3    │ │   Block 4    │
 │     (S1)     │ │     (S2)     │ │     (S3)     │ │     (S4)     │
 └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘
        │                │                │                │
        ▼                ▼                ▼                ▼
   每个 Block 独立使用 Block Scaling Factor (S1, S2, S3, S4)
```
###### 由此衍生出不同的数据类型的不同Scaling方案
**MX 和 NV 是不同的缩放方案。** 例如 MXFP4 和 NVFP4 的数据本体都是 E2M1，但 Scale 的粒度和格式不同。

| 名称          | 真正的数据       | Scale 方式                                                  |
| ----------- | ----------- | --------------------------------------------------------- |
| 普通 FP8      | E4M3 或 E5M2 | 常见是整个 Tensor 一个 FP32 Scale                                |
| MXFP8       | FP8，通常 E4M3 | 每 32 个元素一个 E8M0 Scale                                     |
| MXFP6       | FP6         | 每 32 个元素一个 E8M0 Scale                                     |
| MXFP4       | FP4 E2M1    | 每 32 个元素一个 E8M0 Scale                                     |
| NVFP4       | FP4 E2M1    | 每 16 个元素一个 FP8 E4M3 Scale，另有整个 Tensor 的 FP32 Global Scale |
| BF16 / FP16 | BF16 / FP16 | 通常直接用该格式表示，不需要上述 microscaling 方案                          |

#### TCGen05 MMA
Hopper架构以WaitGroup作为执行组织单位
多个线程协作发起矩阵计算，通常使用 Shared Memory 提供矩阵输入，并通过异步提交和等待机制管理计算。
Blackwell引入：`tcgen05.mma`,它属于第五代 Tensor Core 的 MMA 指令体系。
改变了指令发起与计算组织的形式

在典型的`tcgen05.mma` 路径中：
1. CTA 线程准备 Shared Memory 数据。
2. 线程发起 TCGen05 MMA。
3. Tensor Core 执行矩阵运算。
4. 结果写入 TMEM。
5. CTA 通过屏障同步计算完成。
6. 后续指令消费 TMEM 中的结果。

| 度      | Hopper WGMMA         | Blackwell TCGen05 MMA |
| ------ | -------------------- | --------------------- |
| 架构     | SM90                 | SM100                 |
| 矩阵计算单元 | 第四代 Tensor Core      | 第五代 Tensor Core       |
| 指令体系   | `wgmma.mma_async`    | `tcgen05.mma`         |
| 发起方式   | Warp Group 协作        | 单线程发起指令               |
| 累加数据   | 传统寄存器组织              | 引入 TMEM               |
| CTA 协作 | Warp Group / Cluster | 支持 CTA-pair 协作        |

###### Tensor Memory
Blackwell SM 除了Hopper中已有的计算与执行单元，还增加了Tensor Memory
在传统矩阵计算中，将矩阵拆成多个Tile计算，每次MMA都会产生新的部分累加结果，Hopper 的 WGMMA 路径通常需要将累加结果分配到参与计算的线程寄存器中，但是大型累加矩阵会占用大量宝贵的Register File 资源。

TMEM是 Blackwell 为 Tensor Core 计算引入的重要片上存储资源，用于保存矩阵计算过程中的中间数据，减轻传统寄存器在部分矩阵计算场景中的压力
Tensor Memory把大型矩阵累加结果从传统的线程寄存器组织中分离出来，放到专门的 Tensor Memory 中。
$$\boxed{ A,B\in Shared\ Memory \quad\longrightarrow\quad C\in TMEM }$$


这意味着 Blackwell 不只是增加 Tensor Core 的计算能力，也在调整 Tensor Core 周围的数据存储和计算协作方式。

###### CTA-pair MMA
CTA（Cooperative Thread Array）在 CUDA 编程模型中通常可以理解为 Thread Block。

在一些 Blackwell 矩阵计算路径中，相邻的两个 CTA 可以协同完成一个 MMA 操作
这意味着：不再考虑只有一个CTA如何 完成矩阵Tile，两个 CTA 可以共同参与更大的矩阵计算任务。

CTA-pair MMA 的价值在于：在适合的矩阵形状和布局下，可以扩展矩阵计算的协作范围，提高硬件利用率。
#### TMA
B200 延续了 TMA 机制，让 TMA 搬来的数据更直接地服务于新一代 Tensor Core的 TCGen05 计算路径 

最重要的差异：
- H100：WGMMA 的累加结果通常由参与计算的线程保存在寄存器中。
- B200：`tcgen05.mma` 把累加结果放在 TMEM 中

###### Block Scaling 带来的额外数据搬运
矩阵计算不止续呀两个矩阵的数据还需要他们对应的Scale Factors

因此，数据搬运不再只是搬运矩阵元素，还要搬运和准备量化元数据。

Blackwell 的相关 Block-Scaled MMA 路径中，Scale Factor 可以通过专门的 `tcgen05.cp` 路径从 Shared Memory 搬运到 TMEM。

####  B200 的多级流水线
一个典型的多级 Pipeline 可以这样组织：
![[Attachments/Pasted image 20261211104207.png]]

## Ampere（A100）→ Hopper（H100）→ Blackwell（B200）架构总结
#### 1. Ampere：A100
- GA100 采用单 Die 架构。
- 以多个 GPC 组织 SM 计算资源。
- 搭载第三代 Tensor Core。
- 支持 TF32、FP16、BF16、结构化稀疏等计算能力。
- 重点是大规模并行计算，以及 MIG 等资源隔离能力。

#### 2. Hopper：H100
- GH100 仍然采用单 Die 组织。
- 延续 GPC、TPC、SM 的层次结构。
- 搭载第四代 Tensor Core。
- 引入 TMA、WGMMA 等重要机制，改变了数据搬运和矩阵计算的协作方式。
- 重点是通过异步数据搬运、矩阵计算与多 SM 协作，提高 AI 计算效率。

#### 3. Blackwell：B200
- 采用双 Die 设计。
- 两个 GPU Die 通过 NV-HBI 高带宽片间互联。
- 搭载第五代 Tensor Core。
- 支持 FP4、FP6、FP8、BF16 等计算格式。
- 引入 TCGen05 MMA、TMEM 等新机制。
- 重点是优化低精度矩阵计算与大规模 AI 工作负载。

#### 对比

|维度|A100|H100|B200|
|---|---|---|---|
|架构|Ampere|Hopper|Blackwell|
|Die 组织|单 Die|单 Die|双 Die|
|Tensor Core|第三代|第四代|第五代|
|代表性机制|MIG、`cp.async`|TMA、WGMMA|TCGen05、TMEM|
|低精度能力|TF32、FP16、BF16|FP8|FP4、FP6、FP8|
|核心方向|并行计算|异步协同|大规模 AI 计算|
