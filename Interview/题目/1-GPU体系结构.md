#### 阶段一：GPU 微架构与硬件执行模型
**目标：** 理解计算资源组织、调度机制及执行模型。
- **1.1 微架构基础**
    - **设计差异：** Latency-Oriented (CPU) vs Throughput-Oriented (GPU)；控制逻辑、Cache 与并行度的取舍。
    - **SM 内部组织：** CUDA Core、Tensor Core、Load/Store Unit、SFU；Register File、Shared Memory、L1 Cache 的物理组织。
    - **执行流水线：** Warp Scheduler、Dispatch、指令发射与执行；计算、存储与调度单元的协作。
    - **资源与吞吐：** SM 数量、资源容量与整体吞吐的关系。
- **1.2 并行执行模型**
    - **层级映射：** Grid/Block/Thread SM/Warp；Block 驻留规则；Thread Block Cluster 跨 SM 协作。
    - **SIMT 机制：** SIMT vs SIMD；Warp 执行、调度、指令发射与延迟隐藏。
    - **执行细节：** Warp Divergence、Active Mask、Predicate；Volta 前后 Independent Thread Scheduling 差异。
    - **并行度与依赖：** ILP vs TLP；Warp Stall、指令依赖与访存延迟。
- **1.3 跨架构对比**
    - **NVIDIA vs 昇腾：** SM vs AI Core；Da Vinci 架构 (Cube/Vector/Scalar)；计算单元与片上存储关系。
    - **Hopper 特性：** Warp Specialization (Producer/Consumer 分工)。
    - **实践 [E]：** 绘制 A100/H100/昇腾资源结构图，对比计算、调度与数据流。

#### 阶段二：GPU 存储层次与内存系统
**目标：** 理解数据分布、访问机制及存储对效率的影响。
- **2.1 存储层次与组织**
    - **层级特性：** Register → Shared/L1 → L2 → Global/HBM → Host；容量、延迟、带宽与粒度。
    - **寄存器管理：** 物理组织、Allocation、Pressure、Spill 及 Local Memory 访问路径。
    - **片上存储：** Shared Memory 与 L1 的物理组织/配置；Block 生命周期与回收；L2 跨 SM 共享与复用。
    - **缓存策略：** L2 Access Policy Window、Cache Residency、Eviction。
- **2.2 显存与主机内存**
    - **HBM 架构：** 3D TSV 堆叠、Memory Channel、带宽机制；HBM vs GDDR (成本/功耗/应用)。
    - **内存管理：** Memory Controller、DRAM Partition；Host/Device Memory、NUMA。
    - **数据交换：** PCIe 地址空间、DMA、Pinned vs Pageable；H2D/D2H 传输与 GPU Direct。
- **2.3 访存事务与布局**
    - **全局访存：** Coalescing、Transaction、Sector；地址对齐、访问宽度、连续 vs 跨步。
    - **向量化：** float/float2/float4 访问及适用条件。
    - **Shared Memory：** 32 Bank × 4B 映射；Bank Conflict、Broadcast、Padding；XOR Swizzle 与布局差异。
    - **实践 [E]：** 编写 Benchmark 测试连续/跨步、对齐、向量化、Bank Conflict 及 Padding，记录带宽与事务。

#### 阶段三：数据搬运、异步执行与流水线

**目标：** 掌握数据搬运与计算并行的机制。

- **DMA 与传输：** 基本原理与路径；Pinned/Pageable 对异步传输的影响；Copy-Compute Overlap。
- **流水线技术：** Software Pipelining、Double Buffering、多级流水线；Producer-Consumer 模型与异步完成机制。
- **同步机制：** Barrier、数据依赖与同步关系。
- **硬件加速搬运：** NVIDIA Async Copy vs Hopper TMA (Tensor Map Descriptor, 多维搬运)。
- **TMA 细节：** Hardware Swizzle vs Software XOR Swizzle；Async Barrier 与 Transaction Completion。
- **昇腾架构：** MTE1/MTE2/MTE3、Local Memory、Unified Buffer；搬运单元与计算单元协作。
- **实践 [E]：** 对比普通加载、异步加载、Double Buffering、TMA 效率（无硬件则研究官方资料）。

#### 阶段四：资源分配与并行执行效率

**目标：** 从资源约束角度分析 Occupancy 与执行效率。

- **Occupancy 分析：** Active/Eligible Warp；Theoretical vs Achieved Occupancy；SM 线程/Warp/Block 限制。
- **资源限制：** Register/Shared Memory 对 Block Residency 的影响及分配粒度；Spill、Launch Bounds。
- **性能关系：** Occupancy 与 Latency Hiding；ILP/TLP 互补；为何高 Occupancy ≠ 高性能。
- **调度效应：** Wave Quantization、完整 Wave、Tail Effect；SM 数量与尾部空闲。
- **高级调度：** Persistent Kernel (思想/条件/代价)；多 Stream 并发影响。
- **实践 [E]：** 调整 Block Size/Register/Shared Memory/Grid，分析 Occupancy、Stall、Tail 与时间。

#### 阶段五：计算性能模型与 Roofline

**目标：** 建立从理论峰值到实际性能的分析模型。

- **5.1 计算与带宽**
    - **指标：** FLOP/FLOPS、理论峰值 vs 持续吞吐；显存位宽/频率/Channel 与带宽。
    - **实际效率：** 有效带宽、DRAM Throughput；Arithmetic Intensity (FLOPs/Bytes)；数据复用率。
- **5.2 Roofline 模型**
    - **核心要素：** Compute Roof、Memory Roof、Ridge Point；Memory Bound vs Compute Bound。
    - **进阶分析：** 多级存储 Roofline；不同精度 Roofline；理论上限 vs 实测差距。
- **5.3 典型负载分析**
    - **基础算子：** Vector Add、Reduction、Transpose、GEMM/GEMV 特征。
    - **Transformer 场景：** Softmax/Attention 数据流；Prefill vs Decode；Batch/Seq Length 对算术强度影响。
    - **推理优化：** Decode 权重/KV 读取压力；KV Cache、PagedAttention；FlashAttention (IO-aware, Online Softmax, Tiling)。
    - **量化影响：** 数据流量与算术强度变化；每 Token 读取字节数。
    - **实践 [E]：** 为 GEMM/Reduction/Softmax 建立 Roofline，记录 FLOPs、字节、带宽与算力。

#### 阶段六：Tensor Core 与低精度计算

**目标：** 理解矩阵计算单元与低精度数值格式。

- **6.1 专用计算单元**
    - **分工与机制：** CUDA Core vs Tensor Core；MMA (Matrix Multiply Accumulate)。
    - **数据布局：** Matrix Tile/Shape、Operand Layout；输入/累积/输出流程；Shape/类型/对齐要求。
    - **流水线：** 矩阵计算与数据搬运的配合。
- **6.2 数值格式**
    - **基础格式：** FP32/TF32/FP16/BF16/INT8；Exponent/Mantissa/Range。
    - **精度处理：** Rounding、Quantization Error、Accumulation Precision；吞吐与精度权衡。
    - **FP8 与微缩放：** E4M3/E5M2；Per-Tensor/Channel/Block-wise Scaling；MXFP8/E8M0；Blackwell MXFP4/FP6。
- **6.3 架构演进与对比**
    - **NVIDIA：** Ampere/Hopper/Blackwell Tensor Core 演进。
    - **昇腾：** Cube 机制；Cube/Vector/Scalar 协同；L0A/L0B/L0C、Unified Buffer、FixPipe。
    - **实践 [E]：** 对比不同精度矩阵乘的时间、吞吐、流量与误差。

#### 阶段七：主流 GPU / NPU 架构研究

**目标：** 结合真实产品理解架构演进。

- **NVIDIA 演进：**
    - **Ampere (A100)：** SM 结构、3rd Gen TC、TF32、MIG。
    - **Hopper (H100/H200)：** TMA、WGMMA、Warp Specialization。
    - **Blackwell (B200/GB200)：** 5th Gen TC、NVLink、存储与互联变化。
- **华为昇腾体系：**
    - **核心架构：** Da Vinci、AI Core (Cube/Vector/Scalar)。
    - **产品系列：** Ascend 910/950 系列；Local Memory、MTE、Unified Buffer。
    - **系统与软件：** HCCS、灵衢、多 NPU 系统；CANN 硬件抽象。
- **横向对比：** 计算单元、存储层次、调度同步、低精度能力、多芯片互联。
- **实践 [E]：** 选取 3 款不同代际/厂商产品，完成微架构与性能对比报告。

#### 阶段八：多 GPU 互联与集群系统

**目标：** 掌握多卡/多节点异构系统原理。

- **互联技术：** PCIe (P2P, Root Complex, ACS)；NVLink/NVSwitch；InfiniBand/Ethernet/RDMA/GPUDirect RDMA。
- **通信算法：** AllReduce/AllGather/ReduceScatter；NCCL (Ring/Tree)；NVLS/SHARP 硬件加速；算法与消息大小/拓扑关系。
- **并行策略：** Data/Tensor/Pipeline/Expert Parallel；计算与通信重叠；扩展效率。
- **虚拟化与监控：** MIG (物理切分) vs MPS (资源共享)；DCGM 监控。
- **可靠性与运维：** XID/ECC/Link Down/掉卡处理；节点隔离；容器设备透传与 NCCL 回退。
- **实践 [E]：** 测试不同 GPU 数/消息大小下的 P2P/AllReduce 性能，分析瓶颈。

#### 阶段九：GPU Profiling 与系统性能诊断

**目标：** 利用工具独立定位性能瓶颈。

- **9.1 关键指标**
    - **计算：** SM Utilization/Throughput、Tensor Core Utilization。
    - **访存：** DRAM Throughput、L1/L2 Cache、Shared Memory Throughput。
    - **调度与资源：** Active/Eligible Warps、Warp Stall、Register/Shared Memory Usage。
    - **硬件状态：** Clock、Power、Temperature、Throttling。
- **9.2 工具链**
    - **Nsight Systems：** Timeline、Kernel Launch、数据传输、并发分析。
    - **Nsight Compute：** LaunchStats、Occupancy、MemoryWorkload、InstructionStats、Source Correlation。
    - **其他：** nvidia-smi、DCGM、torch.profiler (仅作交叉参考)。
- **9.3 诊断实战**
    - **瓶颈分类：** CPU Submission vs GPU Execution vs Data Transfer Bound；Launch Bound。
    - **异常分析：** GPU-Util 高但吞吐低；Occupancy 异常；Register Spill、Wave Tail、Warp Stall。
    - **统计与干扰：** 采样误差 (Decode 短 Kernel)；均值/方差/P99；Profiling Replay 开销；降频影响。
    - **实践 [E]：** 选取 Kernel 完成 Baseline → Profile → 瓶颈判断 → 优化 → 验证全流程报告。

#### 最终综合项目

1. **项目 A (微架构)：** NVIDIA vs 昇腾硬件结构、存储层次与数据流对比分析。
2. **项目 B (性能工程)：** GEMM/Reduction/Transpose/Softmax 性能建模与 Profiling 瓶颈分析。
3. **项目 C (系统分析)：** 多卡拓扑、通信带宽、集合通信与系统健康管理报告。