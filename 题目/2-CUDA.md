**学习定位：** 面向云原生与 AI 系统基础设施，掌握 GPU 资源管理、CUDA Runtime、显存管理、异步数据传输、并发执行和系统级性能分析。

## 阶段一：CUDA Runtime 与执行机制

- CUDA Runtime API 与 Driver API
    
- CUDA 初始化、Device 选择与设备属性查询
    
- CUDA Context、Primary Context 与生命周期
    
- CUDA API 调用与 Kernel Launch 全流程
    
- Host / Device 执行与异步调用语义
    
- CUDA 错误处理及同步机制
    
- Kernel Launch Overhead 与 Host Submission Overhead
    
- CUDA Runtime 与底层驱动的关系
    

**实践：** 分析 CUDA 程序初始化、设备选择、Context 创建、Kernel 提交及退出过程。

## 阶段二：GPU 显存管理与内存体系

- Device Memory 分配与释放：cudaMalloc / cudaFree
    
- Pageable Memory 与 Pinned Memory
    
- Host / Device 内存拷贝
    
- Unified Virtual Addressing（UVA）
    
- Unified Memory 与 cudaMallocManaged
    
- Unified Memory Page Migration 与 Prefetch
    
- cudaMallocAsync / cudaFreeAsync
    
- CUDA Memory Pool 与 Stream-ordered Allocator
    
- 显存分配、复用、碎片化与生命周期管理
    
- CUDA Virtual Memory Management（进阶）
    
- CUDA IPC 与跨进程 GPU 内存共享
    

**实践：** 实现显存分配复用实验，比较不同内存类型的分配、访问及传输性能。

## 阶段三：CUDA 异步数据传输与 I/O Pipeline

- cudaMemcpy 与 cudaMemcpyAsync
    
- H2D / D2H / D2D 数据传输
    
- Pageable 与 Pinned Memory 的异步行为差异
    
- DMA 数据搬运机制
    
- Copy Engine 与 Compute Engine 并发
    
- Stream-based Data Transfer
    
- Event-based Dependencies
    
- H2D / Kernel / D2H 重叠执行
    
- Double Buffering / Multi-buffering
    
- Chunked Transfer 与数据分块
    
- 数据预取与 Pipeline
    
- 传输延迟、吞吐量与带宽利用率分析
    

**实践：** 构建 Host Buffer → Pinned Buffer → GPU Memory 的异步数据流水线，分析 GPU 等待数据的原因。

## 阶段四：CUDA Stream 与并发执行

- Stream 创建、销毁与管理
    
- Default Stream 与 Non-blocking Stream
    
- 同一 Stream 的执行顺序
    
- 多 Stream 并发与依赖关系
    
- cudaStreamSynchronize / cudaDeviceSynchronize
    
- CUDA Event 与 Stream 间同步
    
- Stream Priority
    
- 异步 Kernel 与数据传输重叠
    
- CUDA 多任务并发执行
    
- Host 端线程与 CUDA Stream 的关系
    

**实践：** 实现多 Stream 任务调度，分析并发执行、同步等待及资源竞争。

## 阶段五：CUDA 多进程与多 GPU 管理

- CUDA Context 与多进程执行
    
- 多进程 GPU 资源使用
    
- Context 切换及其开销
    
- NVIDIA Multi-Process Service（MPS）
    
- CUDA IPC：跨进程显存共享与 Event 共享
    
- Unified Virtual Addressing
    
- Peer-to-Peer Access
    
- cudaDeviceEnablePeerAccess
    
- 多 GPU 数据传输
    
- NVLink / PCIe 数据通路基础
    
- GPU 资源隔离与共享的基本机制
    

**实践：** 比较单进程、多进程和 MPS 场景下的 GPU 使用及并发行为。

## 阶段六：CUDA Graph 与重复任务执行

- Stream Capture
    
- CUDA Graph Node 与依赖关系
    
- cudaGraphInstantiate / cudaGraphLaunch
    
- Graph Exec 参数更新
    
- Graph Topology 与更新限制
    
- 动态 Shape 与 Graph 管理
    
- Graph 与 Memory Pool
    
- 小任务、高频 Kernel 场景的 Launch 优化
    
- CUDA Graph 对推理执行路径的优化价值
    

**实践：** 比较普通 Kernel Launch 与 CUDA Graph 的执行开销，研究重复推理任务的 Graph 管理方式。

## 阶段七：CUDA 基础 Kernel 编程与底层执行理解

本阶段不以开发复杂算子为目标，而是具备阅读 CUDA 代码、理解数据处理 Kernel 和定位执行瓶颈的能力。

- Grid / Block / Thread 与 Kernel 索引
    
- Global Memory 与 Shared Memory 基础使用
    
- Memory Coalescing 与数据布局
    
- Register / Shared Memory 使用情况
    
- Warp Execution 与 Divergence
    
- Occupancy 与资源约束
    
- __syncthreads / __syncwarp
    
- Atomic Operations
    
- 基础 Copy / Transform / Gather / Scatter Kernel
    
- 简单数据预处理与数据格式转换 Kernel
    

**实践：** 编写数据复制、格式转换和数据重排 Kernel，分析其执行时间及访存瓶颈。

## 阶段八：CUDA Profiling 与系统性能分析

- CUDA Event 性能测量
    
- Nsight Systems 时间线分析
    
- Nsight Compute 基础 Kernel 分析
    
- CPU Submission Bound
    
- GPU Execution Bound
    
- Data Transfer Bound
    
- H2D / D2H 数据传输性能
    
- GPU Memory Throughput
    
- Kernel Launch Overhead
    
- Stream 并发和执行重叠分析
    
- Context / Memory Allocation 开销
    
- CUDA API 调用追踪
    
- CUPTI 基础与性能数据采集（进阶）
    

**实践：** 对完整 CUDA 数据流水线进行 Profiling，找出 CPU、存储、传输和 GPU 执行之间的瓶颈。

## 扩展专题：CUDA 与 GPU 数据通路的系统集成

- GPUDirect Storage（GDS）
    
- cuFile API 与存储到 GPU 的数据通路
    
- GPUDirect RDMA
    
- GPU 与网络设备之间的数据交换
    
- NVMe / RDMA / GPU Memory 数据传输路径
    
- 分布式存储与 CUDA 异步传输的协同
    
- 数据预取与 GPU 计算流水线设计
    

说明：GDS、GPUDirect RDMA 属于 NVIDIA GPU 数据通路生态，不等同于 CUDA Runtime API，应作为跨层系统集成专题学习。

## 最终综合项目

### 项目一：GPU Training Data Pipeline

- 模拟训练数据读取
    
- Host Buffer 与 Pinned Memory 管理
    
- CUDA 异步 H2D 传输
    
- 多 Stream 数据传输
    
- Double Buffering
    
- 数据预取与计算重叠
    
- Nsight Systems 性能分析
    
- 找出 GPU 等待数据的瓶颈
    

### 项目二：GPU Inference Execution Pipeline

- CUDA Context 与 Stream 管理
    
- GPU Buffer 生命周期管理
    
- CUDA Memory Pool
    
- Event 依赖与多任务并发
    
- CUDA Graph Capture
    
- Graph 重复执行及参数更新
    
- 测量请求执行延迟与 GPU 利用情况
    

### 项目三：GPU Multi-process Resource Experiment

- 多进程 GPU 使用实验
    
- CUDA Context 行为分析
    
- CUDA IPC 显存共享
    
- MPS 并发实验
    
- GPU 资源共享与性能隔离分析
    

**核心学习方法：** 从真实系统问题出发，理解 API 背后的执行机制，通过 Benchmark 和 Profiling 验证结论。优先掌握 GPU 资源管理、数据传输与并发执行，而非追求大量手写数学算子。