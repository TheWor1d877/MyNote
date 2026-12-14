阶段一：PyTorch 基础执行模型
目标：理解 PyTorch 的基本执行方式，以及 Tensor、模型和 GPU 之间的关系。
- Tensor：Shape / Stride / Dtype / Device
- Tensor Storage、View 与 Contiguous
- Tensor 与 GPU Memory 的关系
- nn.Module、Parameter 与 State Dict
- 模型加载与保存
- CPU / CUDA Tensor 转换
- Eager Execution 执行模式
- Train / Eval / Inference 模式
- no_grad() 与 inference_mode()
阶段二：PyTorch Tensor 内部结构与显存管理
目标：理解 PyTorch 如何管理 GPU 显存，以及显存分配、缓存和复用机制。
- TensorImpl / StorageImpl 基础结构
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
- PyTorch 显存管理与 CUDA Driver 的关系
阶段三：PyTorch Data Pipeline 与训练数据加载
目标：掌握训练数据加载、多进程预取及 CPU-GPU 数据传输机制。
- Dataset / IterableDataset
- DataLoader 内部机制
- Sampler / DistributedSampler
- num_workers 与多进程数据加载
- Worker 生命周期与 persistent_workers
- prefetch_factor 与 collate_fn
- Pinned Memory 与 pin_memory
- non_blocking 数据传输
- CPU 数据预处理与 GPU 计算重叠
- DataLoader 与 CUDA Stream
- GPU Starvation 与数据加载瓶颈
- 分布式存储与 Streaming Dataset 基础
阶段四：PyTorch 训练执行与分布式机制
目标：理解训练过程中的计算、显存占用、梯度同步和分布式数据管理。
- Autograd 计算图与反向传播
- grad_fn 与 Saved Tensors
- Gradient Accumulation
- AMP / Autocast / FP16 / BF16
- GradScaler
- Activation Checkpointing
- Optimizer State 显存管理
- DistributedDataParallel（DDP）
- Fully Sharded Data Parallel（FSDP）基础
- Gradient Synchronization
- 计算与通信重叠
- DistributedSampler 与数据分片
- Distributed Checkpoint 基础
阶段五：PyTorch Dispatcher 与内部执行机制
目标：理解 Python Tensor 操作如何经过 PyTorch 内部调度，最终执行 CPU 或 CUDA Kernel。
- ATen Operator
- PyTorch Dispatcher 工作机制
- DispatchKey / DispatchKeySet
- CPU / CUDA Backend Dispatch
- Autograd Dispatch
- Redispatch 与算子调用路径
- Operator Schema
- TORCH_LIBRARY / TORCH_LIBRARY_IMPL 基础
- FakeTensor / Meta Kernel 基础
- PyTorch Operator 与 CUDA Kernel 的调用关系
阶段六：torch.compile 与执行优化
目标：理解 PyTorch 图编译机制，以及编译优化如何影响 GPU 执行效率。
- TorchDynamo 与 FX Graph
- Graph Capture 与 Graph Break
- Guards / Recompilation
- Dynamic Shapes
- AOT Autograd 基础
- TorchInductor
- Triton / C++ Code Generation
- Operator Fusion
- CUDA Graph 与 PyTorch 集成
- Eager / Compile 执行差异
- 编译开销与推理收益分析
阶段七：大模型推理系统与 PyTorch 集成
目标：理解大模型推理执行、GPU 显存管理、请求调度和推理引擎架构。
7.1 PyTorch Inference
- 模型权重加载与 GPU 显存分配
- eval() / inference_mode()
- Inference Batch 与动态输入
- AMP 推理
- CUDA Stream 与推理执行
- CUDA Graph 推理优化
7.2 vLLM 推理引擎
- vLLM 整体架构与 Engine Core / GPU Worker
- Prefill / Decode 执行过程
- KV Cache 显存管理
- PagedAttention 与 Block Table
- KV Cache Block 分配与回收
- Prefix Caching
- Continuous Batching
- Scheduler 调度机制
- Request Preemption
- Chunked Prefill
- CUDA Graph 在 vLLM 中的应用
- TTFT / TPOT / Throughput / Concurrency
7.3 TensorRT 扩展
- PyTorch 模型部署到 TensorRT
- TensorRT Engine 与 Runtime
- Dynamic Shape / Optimization Profile
- FP16 / BF16 / INT8
- TensorRT 与 PyTorch 推理性能对比
阶段八：PyTorch Profiling 与系统性能分析
目标：具备从 Python 执行、数据加载、显存分配到 GPU Kernel 的端到端性能分析能力。
- torch.profiler 基础使用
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

扩展专题：AI 系统基础设施与框架集成
这一部分不作为 PyTorch 主线的前置要求，完成核心阶段后按需学习。
- PyTorch 与 CUDA Runtime 的交互机制
- PyTorch 与 NVIDIA GPU Driver 的关系
- PyTorch 与 NCCL 通信机制
- PyTorch Distributed 与 GPU 多节点通信
- PyTorch 与对象存储、分布式文件系统的数据接入
- PyTorch、vLLM 与 Kubernetes 的部署协同
- GPU Operator 与容器 GPU 资源管理
- PyTorch 与 ROCm / AMD GPU 生态对比
- PyTorch 与 CANN / 华为昇腾生态对比