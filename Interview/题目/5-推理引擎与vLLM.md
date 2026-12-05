## 模块一：LLM 推理执行流程与性能指标
- [ ] 
    **1.1 推理生命周期**
    
    - [ ] Prefill 与 Decode 的执行差异
    - [ ] Prompt Processing 与 Token Generation
    - [ ] Autoregressive Decoding
    - [ ] KV Cache 的创建、更新、读取与释放
    - [ ] 首 Token 延迟与后续 Token 生成延迟
    - [ ] Continuous Batching 下请求生命周期
    - [ ] 请求进入、排队、执行、抢占与完成
- [ ] 
    
    **1.2 推理性能指标**
    
    - [ ] TTFT（Time To First Token）
    - [ ] TPOT（Time Per Output Token）
    - [ ] ITL（Inter-Token Latency）
    - [ ] End-to-End Latency
    - [ ] Throughput（Tokens/s）
    - [ ] Request Throughput（Requests/s）
    - [ ] Goodput 与 SLO 达成率
    - [ ] P50 / P90 / P99 延迟
    - [ ] 吞吐量与延迟之间的权衡
- [ ] 
    
    **1.3 推理瓶颈分析**
    
    - [ ] Prefill Compute-Bound 特征
    - [ ] Decode Memory-Bound 特征
    - [ ] KV Cache 读取瓶颈
    - [ ] Batch Size 与并发请求数的影响
    - [ ] 模型权重、KV Cache、激活值的显存占用
    - [ ] GPU 利用率与实际 Token/s 的关系
    - [ ] 推理引擎端到端性能分析

## 模块二：KV Cache 管理与优化

- [ ] 
    
    **2.1 KV Cache 工作机制**
    
    - [ ] Attention 中 K/V 的计算与缓存
    - [ ] KV Cache 的显存占用计算
    - [ ] Batch Size、Sequence Length、Layer 数对显存的影响
    - [ ] MHA、MQA、GQA 的 KV Cache 差异
    - [ ] 长上下文下 KV Cache 增长问题
    - [ ] KV Cache 生命周期与请求隔离
- [ ] 
    
    **2.2 PagedAttention**
    
    - [ ] 连续显存分配的碎片问题
    - [ ] Block-based KV Cache 管理
    - [ ] Logical Block 与 Physical Block 映射
    - [ ] Block Table 设计
    - [ ] KV Cache 动态分配与释放
    - [ ] 内部碎片与外部碎片
    - [ ] PagedAttention 的访存开销与收益
    - [ ] 不同请求共享 KV Block 的实现条件
- [ ] 
    
    **2.3 KV Cache 内存管理**
    
    - [ ] KV Cache Block Pool
    - [ ] Free Block 管理
    - [ ] Prefix Cache 与 Block Refcount
    - [ ] Cache Eviction 策略
    - [ ] LRU 等缓存淘汰机制
    - [ ] KV Cache Swap 与 CPU Offload
    - [ ] GPU / CPU / SSD 多级 KV Cache
    - [ ] 显存压力下的请求抢占与恢复
- [ ] 
    
    **2.4 KV Cache 量化**
    
    - [ ] FP16 / BF16 KV Cache
    - [ ] FP8 KV Cache
    - [ ] INT8 / INT4 KV Cache
    - [ ] Per-Tensor / Per-Channel / Per-Head Scaling
    - [ ] KV Cache 量化误差
    - [ ] 量化对显存占用和 Decode 带宽的影响
    - [ ] 量化收益与精度退化评估
- [ ] 
    
    **2.5 Prefix Caching**
    
    - [ ] 相同 Prompt 前缀识别
    - [ ] Prefix Hash 与 Block Hash
    - [ ] 跨请求 KV Cache 复用
    - [ ] 多轮对话 Prefix Cache
    - [ ] Cache Hit Rate 与实际 Token 节省量
    - [ ] Prefix Cache 淘汰策略
    - [ ] 多租户场景下的 Cache 隔离
    - [ ] Prefix Cache 对 TTFT 的影响

## 模块三：推理调度与 Batch 优化

- [ ] 
    
    **3.1 Continuous Batching**
    
    - [ ] Static Batching 的局限
    - [ ] Continuous Batching 执行机制
    - [ ] 请求动态加入与退出
    - [ ] Prefill / Decode 请求混合调度
    - [ ] Batch 重组与调度开销
    - [ ] 不同长度请求的执行不均衡
    - [ ] Continuous Batching 对吞吐量和延迟的影响
- [ ] 
    
    **3.2 Chunked Prefill**
    
    - [ ] 长 Prompt 对 Decode 的阻塞问题
    - [ ] Prefill 分块执行
    - [ ] Chunk Size 对调度的影响
    - [ ] Prefill 与 Decode 交错执行
    - [ ] Chunked Prefill 对 TTFT / ITL 的影响
    - [ ] 长短请求混合负载优化
- [ ] 
    
    **3.3 推理请求调度策略**
    
    - [ ] FCFS 调度
    - [ ] Priority Scheduling
    - [ ] Shortest Job First 类策略
    - [ ] 长请求与短请求的公平性
    - [ ] Waiting Queue 管理
    - [ ] Request Admission Control
    - [ ] 最大并发数与最大 Batch Token 数
    - [ ] SLO-aware Scheduling
- [ ] 
    
    **3.4 Preemption 与请求抢占**
    
    - [ ] KV Cache Preemption
    - [ ] Request Swapping
    - [ ] Recomputation
    - [ ] GPU 显存不足时的请求处理
    - [ ] 抢占与恢复开销
    - [ ] 不同抢占策略对 TTFT / TPOT 的影响
- [ ] 
    
    **3.5 Speculative Decoding**
    
    - [ ] Draft Model 与 Target Model
    - [ ] Draft Token 生成
    - [ ] Target Model 并行验证
    - [ ] Acceptance Rate
    - [ ] Bonus Token
    - [ ] 推测解码加速比
    - [ ] Draft Model 大小与推理成本
    - [ ] 不同任务下的加速效果
    - [ ] EAGLE 等推测解码方法
    - [ ] 推测解码与 Batch Scheduling 的协同

## 模块四：推理算子与 Attention 优化

- [ ] 
    
    **4.1 Attention 推理优化**
    
    - [ ] MHA、MQA、GQA 的推理计算差异
    - [ ] KV Cache 读取与 Attention 计算
    - [ ] 长上下文 Attention 性能瓶颈
    - [ ] FlashAttention 与推理阶段 Attention
    - [ ] FlashDecoding
    - [ ] Split-KV Attention
    - [ ] Attention 并行化与归并
    - [ ] 不同 Batch / Sequence Length 下的性能变化
- [ ] 
    
    **4.2 长上下文推理**
    
    - [ ] 长上下文下 KV Cache 显存增长
    - [ ] Long Context Attention
    - [ ] Context Parallelism
    - [ ] Ring Attention
    - [ ] KV Cache 分块与分页访问
    - [ ] 长上下文下的带宽瓶颈
    - [ ] 长上下文推理的延迟与吞吐权衡
- [ ] 
    
    **4.3 算子融合与推理优化**
    
    - [ ] RMSNorm Fusion
    - [ ] RoPE Fusion
    - [ ] QKV Projection Fusion
    - [ ] Attention 与 KV Cache Update 融合
    - [ ] MLP Fusion
    - [ ] Bias、Activation 与 Linear Fusion
    - [ ] 减少中间 Tensor 和显存读写
    - [ ] 融合算子的适用条件与性能收益
- [ ] 
    
    **4.4 推理 Kernel 选择**
    
    - [ ] 不同 Shape 对 Kernel 选择的影响
    - [ ] 不同 Batch Size 的 Kernel 性能
    - [ ] Prefill Kernel 与 Decode Kernel 的区别
    - [ ] Attention Backend 选择
    - [ ] Kernel Dispatch 与 Shape Specialization
    - [ ] Kernel Launch 开销与小算子优化

## 模块五：模型量化与低精度推理

- [ ] 
    
    **5.1 权重量化**
    
    - [ ] PTQ 与 QAT
    - [ ] Weight-only Quantization
    - [ ] W8A8、W4A16、W4A8
    - [ ] INT8 / INT4 权重量化
    - [ ] Group-wise Quantization
    - [ ] Per-Channel / Per-Group Scaling
    - [ ] Zero Point 与 Scale
    - [ ] 量化误差与模型精度评估
- [ ] 
    
    **5.2 主流量化方法**
    
    - [ ] GPTQ
    - [ ] AWQ
    - [ ] SmoothQuant
    - [ ] Marlin
    - [ ] bitsandbytes
    - [ ] 不同量化方法的算法思想和适用场景
    - [ ] 权重量化与激活量化的差异
    - [ ] 量化格式与推理 Kernel 的适配
- [ ] 
    
    **5.3 FP8 / FP4 推理**
    
    - [ ] FP8 E4M3 / E5M2
    - [ ] FP8 Scaling
    - [ ] Block-wise Quantization
    - [ ] MXFP8
    - [ ] MXFP4 / MXFP6
    - [ ] Blackwell 低精度推理能力
    - [ ] 低精度 Tensor Core 路径
    - [ ] 精度、显存与吞吐量权衡
- [ ] 
    
    **5.4 量化推理性能评估**
    
    - [ ] 模型权重显存占用
    - [ ] KV Cache 显存占用
    - [ ] Decode 阶段带宽收益
    - [ ] Prefill 阶段计算收益
    - [ ] 量化反量化开销
    - [ ] 端到端吞吐量和延迟
    - [ ] Perplexity 与任务精度评估

## 模块六：推理引擎架构与核心实现

- [ ] 
    
    **6.1 vLLM**
    
    - [ ] vLLM 整体架构
    - [ ] Engine、Scheduler、Worker 之间的职责
    - [ ] PagedAttention 实现
    - [ ] Block Manager
    - [ ] Continuous Batching
    - [ ] Prefix Caching
    - [ ] Chunked Prefill
    - [ ] Speculative Decoding
    - [ ] 多 GPU 推理
    - [ ] vLLM 性能指标与调优参数
    - [ ] 阅读核心调度和 KV Cache 管理代码
- [ ] 
    
    **6.2 SGLang**
    
    - [ ] SGLang 整体架构
    - [ ] Runtime 与 Scheduler
    - [ ] RadixAttention
    - [ ] Radix Tree 与 Prefix Cache
    - [ ] 多轮对话 KV Cache 复用
    - [ ] Structured Generation
    - [ ] Grammar / JSON Constrained Decoding
    - [ ] 与 vLLM 的架构和性能对比
- [ ] 
    
    **6.3 TensorRT-LLM**
    
    - [ ] TensorRT-LLM 整体架构
    - [ ] Model Optimization
    - [ ] In-flight Batching
    - [ ] KV Cache Manager
    - [ ] Tensor Parallelism
    - [ ] Pipeline Parallelism
    - [ ] Quantization
    - [ ] Attention Backend
    - [ ] CUDA Graph 在推理中的应用
    - [ ] TensorRT-LLM 与 vLLM 的差异
- [ ] 
    
    **6.4 推理引擎架构对比**
    
    - [ ] vLLM、SGLang、TensorRT-LLM 的核心设计差异
    - [ ] KV Cache 管理方式对比
    - [ ] 请求调度策略对比
    - [ ] Prefix Cache 实现对比
    - [ ] Attention Kernel 选择对比
    - [ ] 量化支持对比
    - [ ] 多 GPU 部署能力对比
    - [ ] 不同工作负载下的引擎选型

## 模块七：多 GPU 推理与分布式部署

- [ ] 
    
    **7.1 Tensor Parallelism 推理**
    
    - [ ] Attention 与 MLP 权重切分
    - [ ] Column Parallel / Row Parallel
    - [ ] AllReduce 与 AllGather
    - [ ] TP 通信开销
    - [ ] TP Degree 与 GPU 数量选择
    - [ ] NVLink / NVSwitch 拓扑适配
    - [ ] TP 对 Decode 延迟的影响
- [ ] 
    
    **7.2 Pipeline Parallelism 推理**
    
    - [ ] 模型按 Layer 切分
    - [ ] Stage 间激活传输
    - [ ] Pipeline Bubble
    - [ ] Micro-batch 调度
    - [ ] PP 与 TP 组合
    - [ ] PP 对 TTFT / TPOT 的影响
- [ ] 
    
    **7.3 Expert Parallelism**
    
    - [ ] MoE 推理架构
    - [ ] Router 与 Top-K Expert
    - [ ] Token Dispatch / Combine
    - [ ] All-to-All 通信
    - [ ] Expert Load Balancing
    - [ ] Expert Parallelism 与 Tensor Parallelism 组合
    - [ ] MoE 推理中的通信瓶颈
- [ ] 
    
    **7.4 Prefill-Decode Disaggregation**
    
    - [ ] Prefill 与 Decode 分离的动机
    - [ ] Prefill 节点与 Decode 节点资源配置
    - [ ] KV Cache 跨节点传输
    - [ ] KV Cache Transfer Protocol
    - [ ] RDMA 与高速互联
    - [ ] PD 分离对 TTFT / TPOT 的影响
    - [ ] 负载不均衡与资源利用率
    - [ ] PD 分离的适用场景和额外成本
- [ ] 
    
    **7.5 分布式 KV Cache**
    
    - [ ] KV Cache 跨 GPU 分布
    - [ ] KV Cache 跨节点传输
    - [ ] Remote KV Cache
    - [ ] KV Cache Offloading
    - [ ] KV Cache 共享与复用
    - [ ] KV Cache 传输带宽与延迟
    - [ ] 分布式缓存一致性与生命周期管理

## 模块八：推理服务与系统优化

- [ ] 
    
    **8.1 推理服务架构**
    
    - [ ] API Gateway
    - [ ] Request Router
    - [ ] Load Balancer
    - [ ] Inference Engine
    - [ ] Worker Pool
    - [ ] 请求排队与流式输出
    - [ ] 并发控制与背压
    - [ ] 超时、取消与异常恢复
- [ ] 
    
    **8.2 多模型与多租户服务**
    
    - [ ] 多模型实例管理
    - [ ] Model Loading / Unloading
    - [ ] GPU 显存隔离与资源配额
    - [ ] MIG / MPS 在推理服务中的应用
    - [ ] 多租户请求调度
    - [ ] 模型热切换与冷启动
    - [ ] Prefix Cache 多租户隔离
    - [ ] SLO-aware Admission Control
- [ ] 
    
    **8.3 推理服务扩缩容**
    
    - [ ] GPU Worker 水平扩缩容
    - [ ] 基于队列长度的扩缩容
    - [ ] 基于 TTFT / TPOT 的扩缩容
    - [ ] 冷启动与模型加载时间
    - [ ] 负载均衡与请求迁移
    - [ ] GPU 资源碎片与调度
    - [ ] 弹性扩缩容对吞吐和延迟的影响
- [ ] 
    
    **8.4 推理服务可观测性**
    
    - [ ] Request Queue Length
    - [ ] Running / Waiting Requests
    - [ ] KV Cache Usage
    - [ ] KV Cache Hit Rate
    - [ ] GPU Memory Usage
    - [ ] Token Throughput
    - [ ] TTFT / TPOT / ITL
    - [ ] P50 / P90 / P99
    - [ ] 错误率、超时率和请求取消率
    - [ ] 多维度性能监控与告警

## 模块九：综合实践与性能优化项目

- [ ] 
    
    **9.1 vLLM 推理引擎实践**
    
    - [ ] 部署开源 LLM
    - [ ] 分析 vLLM 请求执行流程
    - [ ] 调整最大并发请求数
    - [ ] 调整最大 Batch Token 数
    - [ ] 测试 Continuous Batching
    - [ ] 测试 Prefix Caching
    - [ ] 测试 Chunked Prefill
    - [ ] 分析 TTFT、TPOT 和吞吐量
- [ ] 
    
    **9.2 KV Cache 优化实验**
    
    - [ ] 测量不同上下文长度的 KV Cache 显存占用
    - [ ] 对比 MHA、GQA 的 KV Cache 占用
    - [ ] 对比 FP16 / FP8 KV Cache
    - [ ] 测试 Prefix Cache 命中率
    - [ ] 分析 PagedAttention 显存碎片
    - [ ] 测试 KV Cache Offload
- [ ] 
    
    **9.3 推理量化实验**
    
    - [ ] FP16 / BF16 基线测试
    - [ ] INT8 / INT4 量化测试
    - [ ] AWQ / GPTQ 对比
    - [ ] FP8 推理测试
    - [ ] 对比模型精度、显存占用和吞吐量
    - [ ] 分析 Prefill 与 Decode 的不同收益
- [ ] 
    
    **9.4 推理引擎对比实验**
    
    - [ ] vLLM 与 SGLang 对比
    - [ ] vLLM 与 TensorRT-LLM 对比
    - [ ] 固定模型、数据集和硬件环境
    - [ ] 对比 TTFT、TPOT、吞吐量
    - [ ] 对比并发能力和显存利用率
    - [ ] 分析不同请求长度分布下的性能差异
- [ ] 
    
    **9.5 生产级推理优化项目**
    
    - [ ] 构建完整 LLM 推理服务
    - [ ] 实现请求队列和动态 Batch
    - [ ] 配置 KV Cache 管理
    - [ ] 实现性能指标监控
    - [ ] 设计负载测试与压力测试
    - [ ] 分析 P99 延迟和吞吐瓶颈
    - [ ] 优化 GPU 资源利用率
    - [ ] 输出推理架构图、性能报告和优化记录