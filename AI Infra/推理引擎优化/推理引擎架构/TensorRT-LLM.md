TensorRT-LLM 当前的执行后端只有 PyTorch，早期的 TensorRT Engine 后端已经从主线移除。运行时的核心是 `PyExecutor`：每个 rank 一个，循环里依次做获取请求、调度、准备资源、执行 forward、采样、记账。C++ 出现在调度器与 KV 管理的热点路径上，模型计算与图捕获留在 Python 侧。

## 两代执行后端

| 维度 | TensorRT Engine 后端 | PyTorch 后端 |
|:--|:--|:--|
| 模型表示 | 编译成 TensorRT engine 计划文件 | PyTorch `nn.Module`，按权重直接加载 |
| 图优化 | TensorRT 编译期融合 | `torch.compile` 与自定义算子 |
| 新增模型 | 需要写 TensorRT 插件并重新编译 | 写 PyTorch 模块即可 |
| 部署产物 | engine 文件与版本绑定 | 权重目录，启动时构建 |
| 当前状态 | 已移除 | 唯一后端 |

编译期优化把融合结果固定在 engine 文件里，新增模型要写插件再编译。PyTorch 后端把优化点挪到运行期：算子融合交给 `torch.compile`，矩阵乘与 attention 交给自带 kernel 或 FlashInfer，图启动开销交给 CUDA Graph。

## NVIDIA 软件栈里的位置

```mermaid
flowchart TD
    S["Serving 层<br/>trtllm-serve、Triton Backend、Executor API"]
    R["运行时层<br/>LLM、PyExecutor、Scheduler、ResourceManager"]
    P["模型执行层<br/>ModelEngine、ModelRunner、Sampler"]
    O["算子层<br/>PyTorch op、自定义 CUDA kernel、Triton kernel、FlashInfer"]
    L["通信与数学库<br/>NCCL、cuBLAS、cuDNN"]
    C["CUDA Runtime 与驱动"]
    G["GPU 硬件"]
    S --> R
    R --> P
    P --> O
    O --> L
    L --> C
    C --> G
```

| 层 | 组件 | 在推理链路里的作用 |
|:--|:--|:--|
| 服务层 | `trtllm-serve`、Triton Backend | HTTP 或 gRPC 入口，多实例与多模型管理 |
| 运行时层 | `LLM`、`PyExecutor` | 请求生命周期、批调度、迭代循环 |
| 执行层 | `ModelEngine`、`ModelRunner` | 输入拼装、前向、采样 |
| 算子层 | 自定义 kernel、Triton kernel、FlashInfer | attention、MoE、量化矩阵乘 |
| 库层 | NCCL、cuBLAS、cuDNN | 集合通信与基础矩阵运算 |

`TensorRT` 仍在依赖里，LLM 主执行路径不再经过它。LLM 相关的融合与 kernel 选择由 TensorRT-LLM 自己的算子库负责。

## PyExecutor 及其持有对象

```mermaid
flowchart TD
    L["LLM<br/>llmapi"]
    E["Executor<br/>llmapi，每 rank 一个"]
    P["PyExecutor"]
    Q["ExecutorRequestQueue<br/>请求队列"]
    S["Scheduler<br/>CapacityScheduler + MicroBatchScheduler"]
    RM["ResourceManager<br/>KVCacheManager 等"]
    M["ModelEngine"]
    R["ScheduledModelRunner"]
    D["Sampler<br/>logits 处理与采样"]
    L --> E
    E --> P
    P --> Q
    P --> S
    P --> RM
    P --> M
    M --> R
    P --> D
```

| 对象 | 持有 | 职责 |
|:--|:--|:--|
| `LLM` | `Executor`、分词器、反分词器 | 对外 API，字符串与 token 的转换 |
| `Executor` | `MpiPoolSession`、各 rank 的通信句柄 | 把请求送到所有 rank，汇总响应 |
| `PyExecutor` | 请求队列、`Scheduler`、`ResourceManager`、`ModelEngine`、`Sampler` | 单 rank 的迭代循环 |
| `Scheduler` | `CapacityScheduler`、`MicroBatchScheduler` | 判断能否容纳请求、选出本轮执行的请求 |
| `ResourceManager` | 一组 `BaseResourceManager` | 每步准备与回收资源，KV 是其中之一 |
| `ModelEngine` | `ScheduledModelRunner` | 加载模型、构造 runner、执行 forward |
| `Sampler` | 采样状态、logits 处理 | 从模型输出选下一个 token |

`LLM` 不直接持有调度器。它把请求交给 `Executor`，`Executor` 通过 MPI 会话把请求广播到每个 rank，各 rank 的 `PyExecutor` 各自入队。这样每个 rank 看到的请求序列一致，调度决策也一致，不需要在 rank 之间同步调度结果。

## 进程与 rank 组织

```mermaid
flowchart LR
    subgraph MAIN["启动进程"]
        L["LLM<br/>分词、反分词、请求路由"]
    end
    subgraph R0["rank 0 进程"]
        P0["PyExecutor"]
        M0["ModelEngine 分片 0"]
    end
    subgraph R1["rank 1 进程"]
        P1["PyExecutor"]
        M1["ModelEngine 分片 1"]
    end
    subgraph RN["rank N-1 进程"]
        PN["PyExecutor"]
        MN["ModelEngine 分片 N-1"]
    end
    L -->|"MPI 广播请求"| P0
    L -->|"MPI 广播请求"| P1
    L -->|"MPI 广播请求"| PN
    P0 -->|"NCCL 集合通信"| P1
    P1 -->|"NCCL 集合通信"| PN
```

rank 数等于 TP × PP × DP 的乘积。每个 rank 进程里有一个 `PyExecutor` 和一个 `ModelEngine`，后者只加载自己那份分片。张量并行层在 forward 中做 all-reduce，流水并行在 rank 之间传激活。

请求进入只在 rank 0 发生。`RequestBroadcaster` 把请求复制给每个 TP/PP rank，保证各 rank 的 `PyExecutor` 队列内容一致。rank 0 额外负责把响应写回客户端、统计迭代指标。

attention 数据并行（ADP）是例外。每个 rank 维护自己的 batch，attention 段不通信，进入 MoE 或 MLP 前用 all-gather 对齐 token。这种模式下各 rank 的调度结果允许不同。

## 一次 step 的循环

```mermaid
sequenceDiagram
    participant Q as ExecutorRequestQueue
    participant P as PyExecutor
    participant S as Scheduler
    participant RM as ResourceManager
    participant M as ModelEngine
    participant D as Sampler
    P->>Q: 获取新请求
    P->>S: 调度本轮请求
    S-->>P: ScheduledRequests
    P->>RM: prepare_resources
    P->>M: forward，ScheduledInputs
    M->>M: ModelRunner 拼装输入、执行计算图
    M-->>P: logits 与元数据
    P->>D: 采样
    D-->>P: next token ids
    P->>RM: update_resources
    P->>P: 追加 token、处理结束请求
```

| 阶段 | 执行者 | 触发条件 | 动作与字段 | 判断条件 | 返回与后续动作 |
|:--|:--|:--|:--|:--|:--|
| 获取请求 | `PyExecutor` | 循环开始 | 从 `ExecutorRequestQueue` 获取新请求，转成 `LlmRequest` | 队列是否为空 | 空则跳过本轮调度 |
| 调度 | `Scheduler` | 有新请求或活跃请求 | `CapacityScheduler` 判断资源，`MicroBatchScheduler` 选择请求 | KV 块与槽位是否够 | 生成 `ScheduledRequests` |
| 准备资源 | `ResourceManager` | 本轮有请求 | 调用各管理器的 `prepare_resources` | 分配是否成功 | 失败则请求退回等待 |
| 前向 | `ModelEngine` | 资源就绪 | 构造 `ScheduledInputs`，交给 `ScheduledModelRunner` | 是否命中 CUDA Graph | 返回 logits 或直接返回采样结果 |
| 采样 | `Sampler` | 前向完成 | 按采样参数选 token | 是否投机解码 | 输出 token id |
| 记账 | `PyExecutor` | 采样完成 | 追加 token、判断停止、调用 `update_resources` | EOS、长度上限、中止 | 结束请求调用 `free_resources` |

`_executor_loop` 是串行版本：调度完立刻前向，前向完立刻采样。`_executor_loop_overlap` 在当前轮 forward 尚未结束时做上一轮的采样与下一轮的调度，用 `torch.cuda.Event` 卡住依赖。流水并行另有一套 `_executor_loop_pp`，按 micro-batch 在 rank 之间推进。

## 调度器与资源管理

`CapacityScheduler` 回答能否容纳：这个请求要的 KV 块、输入长度、beam 宽度在剩余预算里放不放得下。`MicroBatchScheduler` 回答选哪些：在容量内按优先级获取请求，拼装本轮的批。

两个调度器的接口定义在 Python 侧，默认实现是 C++ binding。常见路径的调度开销落在 C++，自定义策略改 Python 接口。

`ResourceManager` 是容器，每个 `BaseResourceManager` 管一类资源。三个接口对应三个时点：

| 接口 | 调用时点 | 典型动作 |
|:--|:--|:--|
| `prepare_resources` | 每步 forward 前 | 分配 KV 块、预留槽位、准备位置编码 |
| `update_resources` | 每步结束后 | 推进 KV 长度、更新块引用 |
| `free_resources` | 请求结束时 | 归还块、释放槽位、清理调度状态 |

`KVCacheManager` 是其中最重要的一个，底层同样是 C++ binding。它按块分配 KV，块表交给 `ModelRunner` 索引显存。Python 侧只拿块号，不碰显存指针。

## GPU 执行与图捕获

`ModelEngine.forward` 接收调度结果、运行时资源与投机解码状态，构造 `ScheduledInputs`，再交给 `ScheduledModelRunner`。runner 负责输入拼装、位置编码、attention metadata、CUDA Graph 重放与输出处理。

CUDA Graph 按批形状分档捕获。decode 阶段的批形状相对固定，捕获后每步只做一次图启动；prefill 的 token 数变化大，按桶捕获，桶外回落到普通执行。捕获发生在 warmup 阶段，`ModelRunner` 用构造好的输入执行一遍再捕获计算图。

开了 overlap 时，CPU 侧的准备与 GPU 侧的计算重叠。`ModelRunner` 先把下一轮的输入搬到显存，再启动当前轮的图。采样结果要等图执行完才可用，`PyExecutor` 用事件同步等待。

## Python 与 C++ 的边界

| 逻辑 | 位置 | 原因 |
|:--|:--|:--|
| 请求队列、循环控制 | Python | 需要频繁改动，调试成本低 |
| 调度策略接口 | Python，热点实现走 C++ | 默认可扩展，常见路径要低延迟 |
| KV 块分配与回收 | C++ | 每步调用，Python 开销占比高 |
| 模型前向 | Python 模块 + 编译后的 kernel | 复用 PyTorch 生态与 `torch.compile` |
| attention 与 MoE kernel | CUDA 或 Triton | 需要按硬件特性调优 |
| 集合通信 | NCCL，经 PyTorch 封装 | 与 torch.distributed 共用通信组 |

混合实现的分界在调用频率。每步都要走的分配与调度放在 C++，一轮走一次的循环与状态机留在 Python。

## Serving 与 PD 分离

对外服务有三条路：`trtllm-serve` 起 OpenAI 兼容接口，Triton Inference Server 通过 TensorRT-LLM Backend 接入，或直接用 `Executor` API 写自己的服务层。三条路底下都是同一个 `PyExecutor`。

PD 分离由 `disagg_adapter.py` 与 `connectors/` 下的传输后端对接。Prefill 实例算完 KV 后，经 NIXL 或 Mooncake 把块传到 Decode 实例，Decode 侧按收到的块表继续生成。路由由外部网关负责，TensorRT-LLM 只暴露两套实例接口。

## 源码导航

| 路径 | 内容 |
|:--|:--|
| `tensorrt_llm/llmapi/llm.py` | `LLM` 高层 API |
| `tensorrt_llm/executor/` | `Executor`、MPI 会话 |
| `tensorrt_llm/_torch/pyexecutor/py_executor.py` | `PyExecutor` 与三种循环 |
| `tensorrt_llm/_torch/pyexecutor/py_executor_creator.py` | 组装 PyExecutor 的工厂 |
| `tensorrt_llm/_torch/pyexecutor/scheduler/` | `CapacityScheduler`、`MicroBatchScheduler` |
| `tensorrt_llm/_torch/pyexecutor/resource_manager.py` | `ResourceManager`、`BaseResourceManager` |
| `tensorrt_llm/_torch/pyexecutor/model_engine.py` | `ModelEngine` |
| `tensorrt_llm/_torch/pyexecutor/engine/runners/` | `ModelRunner`、`ScheduledModelRunner` |
| `tensorrt_llm/_torch/pyexecutor/llm_request.py` | `LlmRequest` |
| `tensorrt_llm/_torch/pyexecutor/sampler/` | `Sampler`、采样状态 |
| `tensorrt_llm/_torch/pyexecutor/cuda_graph_runner.py` | CUDA Graph 捕获与重放 |
| `tensorrt_llm/_torch/pyexecutor/connectors/` | PD 传输后端 |
| `tensorrt_llm/_torch/auto_deploy/` | 把 HuggingFace 模型转成可部署形态 |

`auto_deploy` 是独立工具链，负责把外部模型转成 TensorRT-LLM 可加载的结构，与运行时循环无关。
