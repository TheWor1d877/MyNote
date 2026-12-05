# PyTorch 与 AI 系统基础设施学习题单

## 阶段一：PyTorch 基础执行模型

- Tensor、Shape、Stride、Dtype、Device
    
- Tensor Storage、View、Contiguous
    
- Tensor 与 GPU Memory 的关系
    
- nn.Module、Parameter、State Dict
    
- Model Loading / Saving
    
- CPU / CUDA Tensor 转换
    
- Eager Execution 执行模式
    
- Train / Eval / Inference 模式
    
- no_grad() 与 inference_mode()
    
- PyTorch 基础执行流程
    

**实践：** 分析模型加载、Tensor 创建、CPU-GPU 转移和推理执行过程。

## 阶段二：PyTorch Tensor 内部结构与显存管理

- TensorImpl / StorageImpl 内部结构
    
- Tensor Storage 与底层内存指针
    
- Tensor 引用计数与内存生命周期
    
- ATen 基础架构
    
- CUDA Caching Allocator
    
- Allocated / Reserved / Active Memory
    
- Memory Pool 与显存复用
    
- 显存碎片与 OOM 诊断
    
- memory_stats() / memory_snapshot()
    
- empty_cache() 的作用与限制
    
- Weight / Activation / Gradient / Optimizer State 显存构成
    
- PyTorch 显存分配与 CUDA Driver 的关系
    

**实践：** 编写显存监控程序，分析模型训练和推理中的显存分配、释放、缓存及 OOM。

## 阶段三：PyTorch Data Pipeline 与训练数据加载

- Dataset / IterableDataset
    
- DataLoader 内部机制
    
- Sampler / BatchSampler / DistributedSampler
    
- num_workers 与多进程数据加载
    
- Worker 生命周期与 persistent_workers
    
- prefetch_factor 与数据预取
    
- collate_fn 与 Batch 构建
    
- Pinned Memory 与 pin_memory
    
- non_blocking 数据传输
    
- CPU 数据预处理与 GPU 计算重叠
    
- DataLoader 与 CUDA Stream
    
- 数据加载瓶颈与 GPU Starvation
    
- 分布式存储数据源接入与 Streaming Dataset
    

**实践：** 构建多进程 DataLoader，结合 Pinned Memory、异步 H2D 和数据预取，打造完整训练数据流水线。

## 阶段四：PyTorch 训练执行与分布式机制

- Autograd 计算图与反向传播机制
    
- grad_fn / Saved Tensors
    
- Gradient Accumulation
    
- AMP / Autocast / FP16 / BF16
    
- GradScaler
    
- Activation Checkpointing
    
- Optimizer State 显存管理
    
- DistributedDataParallel（DDP）
    
- Fully Sharded Data Parallel（FSDP）
    
- Gradient Synchronization
    
- 计算与通信重叠
    
- DistributedSampler 与数据分片
    
- Distributed Checkpoint
    
- 异步 Checkpoint 保存与加载
    

**实践：** 分析分布式训练中的显存占用、梯度通信、数据分配和 Checkpoint I/O。

## 阶段五：PyTorch Dispatcher 与内部执行机制

- ATen Operator
    
- Dispatcher 工作机制
    
- DispatchKey / DispatchKeySet
    
- CPU / CUDA Backend Dispatch
    
- Autograd Dispatch
    
- Redispatch 与算子调用路径
    
- Operator Schema
    
- TORCH_LIBRARY / TORCH_LIBRARY_IMPL
    
- Composite Operator
    
- FakeTensor / Meta Kernel
    
- PyTorch 算子与 CUDA Kernel 的调用关系
    

**实践：** 跟踪一个 Tensor 操作，从 Python API 一直追踪到 ATen、Dispatcher 和 CUDA Kernel。

## 阶段六：torch.compile 与 PyTorch 执行优化

- TorchDynamo
    
- FX Graph
    
- Graph Capture
    
- Graph Break
    
- Guards / Recompilation
    
- Dynamic Shapes
    
- AOT Autograd 基础
    
- TorchInductor
    
- Triton / C++ Code Generation
    
- Operator Fusion
    
- CUDA Graph 与 PyTorch 集成
    
- Eager / Compile 执行差异
    
- 编译开销与推理收益分析
    

**实践：** 使用 torch.compile 优化模型执行，分析 Graph Break、动态 Shape 和 Kernel Launch 开销。

## 阶段七：大模型推理系统与 PyTorch 集成

### 7.1 PyTorch Inference

- 模型权重加载与 GPU 显存分配
    
- eval() / inference_mode()
    
- Inference Batch 与动态输入
    
- AMP 推理
    
- CUDA Stream 与推理执行
    
- CUDA Graph 推理优化
    
- 模型加载与显存初始化
    

### 7.2 vLLM 推理引擎

- vLLM 整体架构
    
- Engine Core / GPU Worker
    
- Prefill / Decode 执行过程
    
- KV Cache 内存管理
    
- PagedAttention / Block Table
    
- KV Cache Block 分配与回收
    
- Prefix Caching
    
- Continuous Batching
    
- Scheduler 调度机制
    
- Request Preemption
    
- Chunked Prefill
    
- CUDA Graph 在 vLLM 中的应用
    
- TTFT / TPOT / Throughput / Concurrency
    

### 7.3 TensorRT 扩展

- PyTorch 模型部署到 TensorRT
    
- TensorRT Engine 与 Runtime
    
- Dynamic Shape / Optimization Profile
    
- FP16 / BF16 / INT8
    
- ModelOpt 与模型精度优化
    
- TensorRT 与 PyTorch 推理性能对比
    

**实践：** 部署 PyTorch 模型和 vLLM 推理服务，分析 KV Cache、并发请求与 GPU 显存使用。

## 阶段八：PyTorch Profiling 与系统性能分析

- torch.profiler
    
- CPU / CUDA Activity 分析
    
- Operator 执行时间分析
    
- Tensor Memory Allocation 分析
    
- DataLoader 性能分析
    
- Nsight Systems 联合分析
    
- Nsight Compute 辅助 Kernel 分析
    
- CPU Bottleneck / GPU Bottleneck
    
- Data Pipeline Bottleneck
    
- Memory Bottleneck
    
- Inference Throughput / Latency
    
- GPU Utilization 与空闲时间分析
    

**实践：** 从 DataLoader、Tensor 分配、CUDA 执行到推理服务进行端到端性能分析。

---

## 最终综合项目

### 项目一：PyTorch Training Data Pipeline

构建从数据集读取、多进程加载、Pinned Memory、异步 H2D 到 GPU 计算的完整流水线。

### 项目二：PyTorch GPU Memory Analyzer

实现显存监控工具，分析 Tensor 生命周期、Allocator 缓存、显存峰值和 OOM。

### 项目三：LLM Inference Performance Analysis

部署 vLLM，研究 KV Cache、请求调度、并发执行和推理性能。

### 项目四：PyTorch Framework Execution Tracer

追踪 Tensor → ATen → Dispatcher → CUDA Kernel 的完整调用链。

**最终目标：** 具备从 PyTorch 框架层分析训练数据通路、GPU 显存管理、分布式执行和大模型推理性能的能力。