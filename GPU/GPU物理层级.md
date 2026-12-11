GPU芯片内部是一个固定的物理分区树。
从大到小是：GPU芯片 → GPC → TPC → SM → SM内部执行单元与存储资源。
GPC和TPC只是物理组织单元，真正的计算发生在SM内部。
## GPU芯片
```mermaid
flowchart TB
    subgraph GPU["GPU 芯片"]
        direction TB
        GPC["GPC 0 | GPC 1 | ... | GPC 6"]
        L2["L2 缓存（全GPU共享，80 slice）"]
        MC["显存控制器 ×N"]
        GMMU["GMMU"]
        HBM["HBM 显存（5 堆栈）"]

        GPC --> L2
        L2 --> MC
        L2 --> GMMU
        MC --> HBM
        GMMU --> HBM
    end
```
芯片级有三类部件：计算分区（GPC）、共享缓存（L2）、访存后端（显存控制器、GMMU、HBM）

## GPC、TPC
```mermaid
flowchart LR
    GPC["GPC<br/>图形处理集群"]

    subgraph TPC0["TPC 0"]
        direction TB
        SM0["SM 0"]
        SM1["SM 1"]
        SM0 --- SM1
    end

    subgraph TPC1["TPC 1"]
        direction TB
        SM2["SM 2"]
        SM3["SM 3"]
        SM2 --- SM3
    end

    subgraph TPCN["TPC n"]
        direction TB
        SM2N["SM 2n"]
        SM2N1["SM 2n+1"]
        SM2N --- SM2N1
    end

    DOTS["..."]

    GPC --> TPC0
    GPC --> TPC1
    GPC --> DOTS
    GPC --> TPCN
```
GPC（Graphics Processing Cluster）是GPU芯片内最大的物理分区。
一个GPC下面挂若干TPC（Texture Processing Cluster），每个TPC固定包含两个SM（Streaming Multiprocessor）。

GPC和TPC本身不执行指令，它们的作用是物理分组和片上互连的组织。写kernel的人不需要直接操作GPC或TPC

芯片的伸缩规模本质上就是屏蔽几个TPC

## SM
**CUDA Kernel 最终需要被分配到 SM 上执行，而 SM 的资源限制直接影响 Kernel 的并发能力。**
```mermaid
flowchart TB
    subgraph SM["SM"]
        direction TB

        subgraph P0["Partition0"]
            direction TB
            P0A["Warp Scheduler"]
            P0B["Dispatch Unit"]
            P0C["L0 指令缓存"]
            P0D["16K 寄存器文件分区<br/>64 KB"]
            P0A --> P0B --> P0C
            P0B --> P0D
        end

        subgraph P1["Partition1"]
            direction TB
            P1A["Warp Scheduler"]
            P1B["Dispatch Unit"]
            P1C["L0 指令缓存"]
            P1D["16K 寄存器文件分区<br/>64 KB"]
            P1A --> P1B --> P1C
            P1B --> P1D
        end

        subgraph P2["Partition2"]
            direction TB
            P2A["Warp Scheduler"]
            P2B["Dispatch Unit"]
            P2C["L0 指令缓存"]
            P2D["16K 寄存器文件分区<br/>64 KB"]
            P2A --> P2B --> P2C
            P2B --> P2D
        end

        subgraph P3["Partition3"]
            direction TB
            P3A["Warp Scheduler"]
            P3B["Dispatch Unit"]
            P3C["L0 指令缓存"]
            P3D["16K 寄存器文件分区<br/>64 KB"]
            P3A --> P3B --> P3C
            P3B --> P3D
        end

        RF["SM 级寄存器文件总容量<br/>256 KB<br/>4 × 16K 个 32 位寄存器分区"]
        SH["Shared Memory / L1 共享物理池<br/>192 KB<br/>可配置划分给 Shared Memory 与 L1"]
        LIM["驻留上限<br/>64 warp / SM<br/>32 block / SM"]

        P0D --> RF
        P1D --> RF
        P2D --> RF
        P3D --> RF
        RF --> SH
        SH --> LIM
        
    end
```
#### SM分区
一个SM内部被划分成四个个物理分区，每个分区有自己的：
- Warp Scheduler（选择可发射的 Warp 指令）
- Dispatch Unit（）
- L0指令缓存
- 16K寄存器文件分区(四个分区合起来就是64K个32位寄存器，共256KB)
- 具体的执行单元
四个分区共享SM级别的L1缓存与Shared Memory，但是调度是按照分区独立进行的
某一个warp只能属于某一个分区，warp并行度也不是整体数字，每个分区都是并行的

#### SM级别资源
寄存器文件：上文说的256KB寄存器文件。每个线程最多使用255个寄存器，但实际分配的时候每个warp都按照256的倍数分配

Shared Memory与L1：A100的SM内部，Shared Memory和L1缓存共享一块192 KB的物理存储，可以通过配置划分给两者的容量。Shared Memory是程序员可控制的片上存储，L1是自动缓存，两者在物理上是同一块存储的不同用途。

驻留容量：A100和H100的每个SM最多同时驻留64个warp和32个block。64个warp就是SM调度器能同时管理的warp上限。
## SM分区内执行单元
```mermaid
flowchart LR
    P["Partition<br/>A100 / CC 8.0"]

    P --> FP32["16 × FP32 Core"]
    P --> INT32["16 × INT32 Core"]
    P --> FP64["8 × FP64 Core"]
    P --> LDST["8 × LD/ST 单元"]
    P --> TC["1 × Tensor Core<br/>（第三代）"]
```
FP32/INT32/FP64 Core执行算术指令，LD/ST单元是访存指令的执行端口，Tensor Core执行矩阵指令
warp的load/store指令由SM内部的LD/ST单元发出，经片上互连到L1、L2、显存。

## CUDA Core 与 Tensor Core
CUDA Core 是 NVIDIA 对其 GPU 中通用算术执行资源的称呼。它主要承担普通线程指令中的算术运算，例如：
- FP32 浮点加法、乘法、FMA。
- INT32 整数运算。
- 其他由相应执行管线支持的操作。
```c
float a = 1.0f;
float b = 2.0f;
float c = a * b + 3.0f;
```
编译器可以将其中的运算映射为普通浮点运算指令，由 SM 内的相应执行管线处理

不再把每一个乘法和加法都作为独立的普通线程算术操作，而是提供专用的矩阵乘累加计算能力。
CUDA Core 主要执行通用标量/向量算术指令，而 Tensor Core 提供专用矩阵乘累加执行能力。

## Register Fragment
普通 CUDA 线程：
```c++
float x = a + b;
```
变量 `x` 通常对应线程自己的寄存器状态。

Tensor Core 的矩阵操作数在逻辑上是矩阵，但实际执行时，数据需要分布在多个线程的寄存器中。这种由多个线程共同持有的矩阵操作数表示，通常称为 Fragment。
一个 Fragment 并不是某个线程中的连续数组，而是分散在多个 Lane 的寄存器中。每个 Lane 可以持有多个矩阵元素。具体元素如何分配，取决于 MMA 指令的 Shape、数据类型和架构实现

