阶段一：CUDA Runtime 与执行机制
目标：理解 CUDA 程序如何初始化 GPU、管理执行环境和提交计算任务。

CUDA Runtime API 与 Driver API
CUDA 初始化、Device 选择与设备属性查询
CUDA Context、Primary Context 与生命周期
CUDA API 调用与 Kernel Launch 流程
Host / Device 执行模型与异步调用语义
CUDA 错误处理及同步机制
Kernel Launch Overhead 与 Runtime / Driver 关系
阶段二：GPU 显存管理
目标：掌握 GPU 显存分配、Host Memory 管理和内存复用机制。

Device Memory：cudaMalloc / cudaFree
Pageable Memory 与 Pinned Memory
Host / Device 内存拷贝
Unified Virtual Addressing（UVA）
Unified Memory 与 cudaMallocManaged
Unified Memory Page Migration 与 Prefetch
cudaMallocAsync / cudaFreeAsync
CUDA Memory Pool 与显存复用
CUDA IPC：跨进程显存共享基础
阶段三：CUDA 异步数据传输
目标：理解数据如何从 CPU 内存进入 GPU，以及如何实现传输与计算重叠。

cudaMemcpy 与 cudaMemcpyAsync
H2D / D2H / D2D 数据传输
Pageable / Pinned Memory 的异步行为差异
DMA 与 Copy Engine 基础
CUDA Stream 数据传输
CUDA Event 依赖与同步
H2D / Kernel / D2H 重叠执行
Double Buffering 与 Chunked Transfer
数据预取与传输吞吐量分析
阶段四：CUDA Stream 与并发执行
目标：掌握 CUDA 异步执行、任务调度和多 Stream 并发机制。

Stream 创建、销毁与管理
Default Stream 与 Non-blocking Stream
Stream 内部执行顺序
多 Stream 并发执行
CUDA Event 与跨 Stream 依赖
cudaStreamSynchronize / cudaDeviceSynchronize
Stream Priority
Host Thread 与 CUDA Stream 的关系
Compute / Copy Overlap
阶段五：CUDA 多进程与多 GPU 管理
目标：理解 GPU 如何被多个进程和多个设备共享。

CUDA Context 与多进程执行
多进程 GPU 资源使用
Context 切换及资源开销
NVIDIA MPS 基础
CUDA IPC：显存与 Event 共享
Peer-to-Peer（P2P）访问
NVLink / PCIe 数据通路
GPU 资源共享与隔离
阶段六：CUDA Graph 与执行开销优化
目标：理解 CUDA Graph 如何降低重复任务的 Host 提交开销。

CUDA Graph 基本原理
Stream Capture
Graph Node 与依赖关系
Graph Instantiate 与 Launch
Graph Exec 参数更新
Graph Topology 与更新限制
Graph 与 Memory Pool
CUDA Graph 在 AI 推理中的应用
阶段七：CUDA Kernel 基础与执行理解
目标：能够阅读 CUDA Kernel，理解 GPU 执行和数据访问行为，不以复杂算子优化为目标。

Grid / Block / Thread 与 Kernel 索引
Global Memory 与 Shared Memory
Memory Coalescing
Register 与 Shared Memory 资源使用
Warp Execution 与 Divergence
Occupancy 基础
__syncthreads / __syncwarp
Atomic Operations
Copy / Transform / Gather / Scatter 基础 Kernel
阶段八：CUDA Profiling 与系统性能分析
目标：具备独立分析 GPU 数据通路和执行瓶颈的能力。

CUDA Event 性能测量
Nsight Systems 时间线分析
Nsight Compute 基础使用
CPU Submission Bound
GPU Execution Bound
Data Transfer Bound
H2D / D2H 传输性能
Kernel Launch Overhead
Stream 并发与执行重叠分析
CUDA API 调用追踪
CUPTI 基础（进阶）
扩展专题：GPU 高速数据通路与系统集成
目标：理解 CUDA 如何与存储、网络及分布式系统协同工作。

GPUDirect Storage（GDS）与 cuFile
GPUDirect RDMA
NVMe / RDMA / GPU Memory 数据通路
分布式存储与 GPU 数据传输协同
GPU 数据预取与 Pipeline 设计
说明：GDS 和 GPUDirect RDMA 不属于 CUDA Runtime API，应作为跨层系统集成专题学习，并关注 GPU 架构、驱动和硬件支持条件。

