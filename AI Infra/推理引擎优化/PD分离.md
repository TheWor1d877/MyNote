## 面临的问题
传统 LLM 推理采用 Prefill 和 Decode 在同一 GPU Worker 上执行的方式，但两个阶段的计算特征明显不同：

- Prefill 阶段：处理用户输入的 Prompt，一次性计算所有输入 Token 的 KV Cache。此阶段计算密集，因为需要处理大量 Token 的并行 Attention 计算。
- Decode 阶段：逐个生成输出 Token。此阶段内存密集，因为每次迭代只需计算 1 个 Token，但需要读取整个 KV Cache。

Prefill 需要大量算力来并行计算，而 Decode 需要高带宽来读取 KV Cache。将两者混在同一个批次中会导致资源争抢：Prefill 会占用大量算力，拖慢 Decode 的迭代速度；Decode 会占用显存带宽，限制 Prefill 的计算吞吐。


## PD分类的架构设计
将 Prefill 和 Decode 部署到不同的 GPU Worker 集群，让两个阶段独立调度、独立扩缩容、享有不同的资源配额。

PD 分离引入了传统架构中不明显的网络传输开销，需要KV Cache跨节点传输

|集群|核心职责|资源优化方向|
|---|---|---|
|Prefill Workers|处理 Prompt、计算 Attention、生成 KV Cache|计算吞吐、TTFT|
|Decode Workers|加载 KV Cache、逐 Token 生成|显存带宽、TPOT|
####  Prefill 与 Decode 的资源配置
PD 分离的核心价值之一，是允许两个阶段使用不同的 GPU 资源配置。
Prefill 的主要特点：
- 输入 Prompt 通常一次性处理。
- 大规模矩阵乘法和 Attention 计算。
- 对计算吞吐要求较高。
- 长上下文会显著增加计算量和 KV Cache 占用。

|配置维度|优化方向|
|---|---|
|GPU 算力|高计算吞吐|
|GPU 数量|满足 Prefill 峰值请求量|
|Tensor Parallel|提升大模型计算能力|
|Batch Size|提高计算利用率|
|Chunked Prefill|控制长 Prompt 对其他请求的影响|
|KV 输出|优化 KV 分配与传输|

Decode 的主要特点：
- 每次生成一个或少量 Token。
- 每一步都需要读取历史 KV Cache。
- 对显存带宽和 KV Cache 容量敏感。
- Batch 增大可以提高 GPU 利用率，但会增加单步执行时间。

|配置维度|优化方向|
|---|---|
|GPU 显存带宽|提高 KV 读取效率|
|GPU 显存容量|容纳更多并发请求的 KV|
|Decode Batch|提高 Token 吞吐|
|KV Cache 管理|减少碎片和分配开销|
|Attention Kernel|优化 Decode Attention|
|网络接口|
####  Transfer Protocol
Transfer Protocol 负责协调 Prefill 和 Decode 两个集群之间的 KV Cache 交接。

| 功能          | 作用                   |
| ----------- | -------------------- |
| KV 定位       | 确定 KV Cache 存储位置     |
| Metadata 传输 | 传递层数、Block、Shape 等信息 |
| 数据传输        | 传输实际 K、V Tensor      |
| 同步机制        | 确保 Decode 不读取未完成的数据  |
| 生命周期管理      | 处理 KV 分配、释放和请求取消     |
| 错误处理        | 处理传输失败、超时和 Worker 故障 |

- KV Cache 分块传输
不一定必须等全部 KV Cache 传输完成后，Decode 才能开始工作。可以将 KV Cache 划分为多个 Block，Prefill 先生成部分 KV Block并传输，Decode Worker 接收并确认 Block 就绪，在满足 Attention 所需数据条件后，开始对应的计算。

