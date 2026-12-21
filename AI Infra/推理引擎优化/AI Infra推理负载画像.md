

## 一、 物理瓶颈：Prefill 与 Decode 的资源消耗特征
Prefill 阶段处理输入 Prompt，属于计算密集型任务，Attention 机制的时间复杂度为 O(N²)，主要消耗 GPU 算力。Decode 阶段逐字生成输出，属于访存密集型任务，每步生成需读取全量模型权重和历史 KV Cache，主要受限于 HBM 显存带宽。推理系统的优化目标在于分别针对这两种资源消耗特征进行调度，并降低两者混合执行时的相互干扰。

## 二、 三类业务画像与系统压力点
**多轮对话** 该业务特征为高并发、短增量，请求包含 System Prompt 与历史轮次，每次新增的 token 数量较少。系统压力主要集中在网关排队和 Decode 阶段的显存带宽，高并发会导致 Go 网关 Goroutine 堆积，历史上下文会增加 Decode 阶段的访存开销。核心优化方案为 Prefix Cache，即基于 PagedAttention 的 Block 级哈希机制，命中历史 KV Cache 以跳过重复的 Prefill 计算。

**RAG** 该业务特征为输入长、输出短，单次请求计算量大。输入长度通常在数千至数万 token，输出较短。系统压力集中在 Prefill 阶段的算力限制和 KV Cache 的瞬时容量分配，长 Prompt 会导致 TTFT 增加，并占用大量显存空间，可能触发抢占机制驱逐其他请求。核心优化方案为 Chunked Prefill，将长 Prompt 分块与 Decode 任务混合调度，避免长请求阻塞短请求，同时依赖 FlashAttention 利用 GPU SRAM 的局部性原理。

**Agent 长上下文** 该业务特征为上下文随工具调用不断累积，单次请求生命周期长，服务时间方差大。系统压力集中在 KV Cache 的容量限制和 Offload 阶段的 I/O 带宽，HBM 容量不足时需将数据卸载至 CPU 内存或 SSD，瓶颈转移至 PCIe 或 RDMA 网络 I/O；服务时间的高方差会导致排队延迟增加。核心优化方案为 KV Cache Offload 与数据压缩，跨节点传输依赖 GPUDirect RDMA，数据落盘需绕过 Page Cache 使用 Direct I/O。

## 三、 工程实现要点
**Go 网关层**：针对多轮对话业务，采用基于 Prompt 前缀哈希的一致性路由策略，以提高缓存命中率；针对 Agent 业务的长连接特性，需配置严格的 Context 超时控制与背压机制，在队列满载时执行 Fail-fast 策略，防止内存泄漏。

**Linux 与网络**：高并发场景需调优 `somaxconn` 等内核参数，防止连接被内核丢弃；针对 RAG 业务的长 TTFT，需配置 Nginx 的 `proxy_read_timeout` 参数，防止网关主动断开连接；KV Cache 数据落盘 SSD 时需使用 `O_DIRECT` 标志，避免污染系统文件缓存并减少内核态与用户态之间的数据拷贝。

## 四、 常见技术误区
1. **模型支持 1M 上下文窗口不代表系统能够运行 1M 长度的 Agent 任务**。1M 上下文的 KV Cache 在 FP16 精度下需要数百 GB 显存，若未采用 FP8/FP4 量化或 Offload 机制，会导致系统内存溢出（OOM）。
2. **RAG 场景下增大 Batch Size 不会使吞吐量呈线性增长**。在 Decode 阶段增大 Batch Size 有效，但在 Prefill 阶段，O(N²) 的复杂度会导致算力资源耗尽、TTFT 非线性增加，必须通过 Chunked Prefill 机制解耦调度。
3. **Agent 任务执行缓慢通常并非 GPU 算力不足**。长上下文 Decode 阶段的模型 FLOPs 利用率（MFU）通常低于 10%，主要耗时在于 KV Cache 的数据搬运，属于 I/O 瓶颈。应优先优化显存容量、PCIe 带宽或缓存压缩算法，单纯增加计算资源无法解决问题。

---

笔记已重构完成。需要我出几道模拟题，帮你巩固这些知识点吗？