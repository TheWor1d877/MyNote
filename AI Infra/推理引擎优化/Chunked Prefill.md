## 问题：长 Prompt 阻塞 Decode
单实例部署下，Prefill 和 Decode 混在同一张 GPU 上，所有请求进同一个调度器，共享同一个 max_num_batched_tokens 预算。

调度器优先把 Prefill 塞进 batch，一个长 Prefill 会连续占用 GPU 多个调度步。
传统做法下长 Prompt 的 Prefill 一次性整批处理，单步计算量巨大，同批次里的 Decode 请求被挤到后面，token 间延迟出现尖峰。

## 分块 + 与Decode混批
Chunked Prefill 把长 Prompt 的 Prefill 拆成多个小 Chunk，每个 Chunk 不再单独霸占整个批次。

每个 Chunk 与 Decode 请求混合组成一个 batch 一起执行，既避免单个长 Prefill 阻塞批次，又让 Decode 请求每步持续获得调度机会。

```text
Chunked Prefill（示意）：
Batch 1: [Prompt Chunk 1] + [Decode 请求]
Batch 2: [Prompt Chunk 2] + [Decode 请求]
Batch 3: [Prompt Chunk 3] + [Decode 请求]
Decode 请求：每步都能被调度，延迟稳定
```

#### 调度规则
nano-vllm 与 vLLM 的调度规则相反。“先取 waiting 里的 Prefill，再取 running 里的 Decode”是 nano-vllm / V0 的语义。

vLLM V1 在 PD 不分离时先给 running 里的 Decode 每条 1 个 Token，剩余预算再给 waiting 里的 Prefill，不够就切 Chunk。PD 分离之后这个问题不存在。

#### 关键参数 max_num_batched_tokens
每一批次的 Token 预算，默认 2048。调小，Decode 被 Prefill 打断的次数少，ITL 好，但 TTFT 变差，因为 Prefill 推进慢；调大，TTFT 好，吞吐高，但 Decode 等待被拉长。

$$
\text{Chunk 数} = \left\lceil \frac{\text{Prompt Token 数}}{\text{max\_num\_batched\_tokens} - \text{Decode 占用}} \right\rceil
$$



## PD分离/不分离形态下的作用差异
单实例、PD 不分离时，Chunked Prefill 的核心作用是防止长 Prefill 阻塞 Decode，把长 Prefill 切成不超过预算的片段，每步只算一小段。

PD 分离时，有独立的 Prefill 池和 Decode 池，请求先到 Prefill 实例算完 KV Cache，再传给 Decode 实例。
Decode 实例上没有长 Prefill 抢占 GPU 时间，token 间延迟天然稳定，Prefill 池怎么调度不影响 Decode 池节奏。此时 Chunked Prefill 的作用转为控制单个 Prefill 占用的显存峰值，让多个 Prefill 请求更细粒度地共享 Prefill 实例算力。
```mermaid
flowchart TD
    A[部署形态] --> B[单实例 PD 不分离]
    A --> C[PD 分离]
    B --> D[防止长 Prefill 阻塞 Decode]
    C --> E[控制显存峰值 + 细粒度共享 Prefill 算力]
```

