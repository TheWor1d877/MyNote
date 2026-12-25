vLLM V1 把引擎拆成两段进程：前端处理 HTTP、分词与输出聚合，EngineCore 持有调度器与执行器，两段之间用 ZMQ 传消息、用共享内存传批数据。多卡部署里，一次请求要跨两次进程边界才拿得到第一个 token。进程边界划在哪里、每段持有什么对象，决定了 vLLM 的扩展方式：前端按并发连接扩，EngineCore 按数据并行副本扩，Worker 进程按 TP 与 PP 的 rank 数扩。

## 从 V0 到 V1 的拆分

V0 的引擎把分词、调度、执行、采样、反分词放进一个进程，由 `AsyncLLMEngine` 的 asyncio 循环串起来。请求量上来后，CPU 侧的分词与输出处理同 GPU 递交争同一个 GIL，GPU 在两次 forward 之间空转。

V1 按职责重划了边界：

| 维度 | V0 | V1 |
|:--|:--|:--|
| 进程 | 单进程，前端与引擎在一起 | 前端进程、EngineCore 进程、Worker 进程 |
| 入口类 | `AsyncLLMEngine` | `AsyncLLM` + `EngineCore` |
| 请求表示 | 字符串与 `SequenceGroup` 混在一起 | `EngineCoreRequest` 只带 token id |
| 调度输出 | 每次 step 重建 batch | `SchedulerOutput` 携带新请求与已有请求的增量 token |
| 输出 | `RequestOutput` 经前端组装 | `EngineCoreOutputs` 只带 token id、logprob、结束原因 |
| KV 分配 | Scheduler 与 Worker 各管一段 | `KVCacheManager` 在 EngineCore 集中分配 |

字符串处理全部留在前端。EngineCore 收到的请求已经切成 token id，返回的输出也是 token id，跨进程传的数据量按 token 数增长，不按文本长度增长。

## 四层组件

```mermaid
flowchart TD
    subgraph FE["前端进程"]
        U["OpenAI 兼容接口"]
        A["AsyncLLM<br/>EngineClient 实现"]
        P["InputProcessor<br/>OutputProcessor<br/>IncrementalDetokenizer"]
    end
    subgraph CE["EngineCore 进程"]
        B["EngineCore<br/>step 循环"]
        S["Scheduler<br/>waiting / running 队列"]
        X["Executor<br/>UniProcExecutor 或 MultiprocExecutor"]
        K["KVCacheManager<br/>BlockPool"]
    end
    subgraph WK["Worker 进程"]
        W["Worker<br/>显存、KV Cache 张量、CUDA Graph"]
        R["GPUModelRunner<br/>输入拼装、forward、采样"]
    end
    U --> A
    A --> P
    P -->|"EngineCoreRequest"| B
    B --> S
    S --> K
    B -->|"SchedulerOutput"| X
    X -->|"collective_rpc"| W
    W --> R
    R -->|"ModelRunnerOutput"| X
    X --> B
    B -->|"EngineCoreOutputs"| P
```

| 层 | 组件 | 职责 | 运行位置 |
|:--|:--|:--|:--|
| 接口层 | `AsyncLLM`、`LLM` | 参数校验、请求编号、流式输出 | 前端进程 |
| 请求处理层 | `InputProcessor`、`OutputProcessor` | 分词、多模态预处理、增量反分词 | 前端进程 |
| 引擎层 | `EngineCore`、`Scheduler` | 排队、抢占、KV 块分配、输出记账 | EngineCore 进程 |
| 执行层 | `Executor`、`Worker`、`GPUModelRunner` | RPC 分发、显存管理、前向与采样 | Worker 进程 |

`AsyncLLM` 继承 `EngineClient`，不直接持有调度器。它通过 `EngineCoreClient` 的四个实现访问引擎：单进程调试用 `InprocClient`，常规部署用 `AsyncMPClient`，数据并行用 `DPAsyncMPClient` 或带内部负载均衡的 `DPLBAsyncMPClient`。

## 对象持有关系

| 对象 | 持有 | 被谁创建 | 所在进程 |
|:--|:--|:--|:--|
| `AsyncLLM` | `EngineCoreClient`、`InputProcessor`、`OutputProcessor` | API Server 启动代码 | 前端 |
| `EngineCoreProc` | 继承 `EngineCore`，另持 ZMQ 套接字与输入输出队列 | `EngineCoreClient` 拉起子进程 | EngineCore |
| `EngineCore` | `Scheduler`、`model_executor`、`StructuredOutputManager` | `EngineCoreProc.__init__` | EngineCore |
| `Scheduler` | waiting 与 running 队列、`KVCacheManager`、KV connector | `EngineCore.__init__` | EngineCore |
| `Executor` | 各 rank 的 RPC 通道、`response_mqs` | `EngineCore.__init__` 传入的类 | EngineCore |
| `Worker` | `GPUModelRunner`、显存中的 KV Cache、CUDA Graph | `Executor` 构造 | Worker |
| `GPUModelRunner` | 模型、`InputBatch`、`BlockTable`、采样器 | `Worker.init_device` | Worker |

请求状态分两处存放。调度状态（等待队列、运行队列、已分配块表）在 `Scheduler` 里，跟着 EngineCore 进程走。输出累积状态（已生成 token、停止标志、反分词缓冲）在前端的 `OutputProcessor` 里。两处用 request id 关联，跨进程只传增量。

## 进程模型

单卡单实例有 2 个进程：API Server 与 EngineCore。`Executor.get_class` 在 world_size 为 1 时返回 `UniProcExecutor`，`Worker` 直接在 EngineCore 进程内构造，节省一次 RPC。

TP 或 PP 大于 1 时换成 `MultiprocExecutor`，rank 数等于 TP × PP × PCP。每个 rank 一个 `WorkerProc` 子进程，由 EngineCore 拉起，进程间用 `MessageQueue` 广播 `SchedulerOutput`，用各自的 response 队列回传 `ModelRunnerOutput`。

```mermaid
flowchart LR
    subgraph A["API Server 进程"]
        L["AsyncLLM"]
    end
    subgraph B["EngineCore 进程，DP rank 0"]
        C0["EngineCoreProc"]
    end
    subgraph C["EngineCore 进程，DP rank 1"]
        C1["EngineCoreProc"]
    end
    subgraph D["Worker 进程"]
        W0["Worker rank 0"]
        W1["Worker rank 1"]
    end
    subgraph E["DPCoordinator 进程"]
        K["DPCoordinator"]
    end
    L -->|"DEALER 连 ROUTER"| C0
    L -->|"DEALER 连 ROUTER"| C1
    C0 -->|"PUSH 连 PULL"| L
    C1 -->|"PUSH 连 PULL"| L
    C0 -->|"共享内存广播"| W0
    C0 -->|"共享内存广播"| W1
    C0 -->|"PUSH 队列统计"| K
    C1 -->|"PUSH 队列统计"| K
    K -->|"PUB 汇总统计"| L
```

ZMQ 套接字的方向容易记反。前端绑定 ROUTER 收请求、绑定 PULL 收输出；每个 `EngineCoreProc` 连接 DEALER 发请求、连接 PUSH 发输出。前端是绑定方，引擎是连接方，引擎重启不用改前端地址。

共享内存走 `MessageQueue`，一次写入、多 rank 读取，TP 组内不需要每 rank 单独序列化。多模态张量另走 `tensor_queue`，由 `TensorIpcReceiver` 在 EngineCore 侧接收，避免把大张量塞进 ZMQ 帧。

数据并行多一个 `DPCoordinator` 进程。各 EngineCore 把 waiting 与 running 的请求数写到 `SchedulerStats`，经 PUSH 送到协调器；协调器发布汇总结果，前端订阅后按队列长度选 DP rank。前端不用 `DPLBAsyncMPClient` 时，选 rank 交给外部网关，协调器只发统计。

| 部署形态 | 进程数 | 说明 |
|:--|:--|:--|
| 单卡 | 2 | API Server、EngineCore |
| TP=8 | 10 | 加 8 个 WorkerProc |
| TP=8, DP=4 | 38 | 4 个 EngineCore、32 个 WorkerProc、1 个 DPCoordinator |
| TP=8, DP=4, 外部负载均衡 | 37 | 前端自行选 rank，不起协调器 |

## 一次 step 的执行

`EngineCore.run_busy_loop` 每轮做三件事：清空输入队列、执行一次 `step`、把输出放进输出队列。输入输出各有独立线程收发包，`step` 只跟内存队列打交道。

```mermaid
sequenceDiagram
    participant F as AsyncLLM 前端
    participant C as EngineCoreProc
    participant S as Scheduler
    participant X as Executor
    participant W as GPUModelRunner
    F->>C: EngineCoreRequest，token id 与采样参数
    C->>S: add_request
    C->>S: schedule
    S-->>C: SchedulerOutput，新请求与增量 token
    C->>X: execute_model，non_block=True
    X->>W: collective_rpc 广播批数据
    W->>W: 准备输入、执行 forward、采样
    W-->>X: ModelRunnerOutput，token id 与 logprob
    X-->>C: future 完成
    C->>S: update_from_output
    S-->>C: EngineCoreOutputs
    C->>F: PUSH 输出帧
    F->>F: 增量反分词、组装流式响应
```

| 阶段 | 执行者 | 触发条件 | 动作与消息字段 | 判断条件 | 返回与后续动作 |
|:--|:--|:--|:--|:--|:--|
| 接入 | `AsyncLLM` | 收到 HTTP 请求 | 分词，构造 `EngineCoreRequest`，含 request id、prompt token ids、采样参数 | 参数校验通过 | 交给 `EngineCoreClient` |
| 排队 | `Scheduler` | 请求进入 waiting 队列 | 按 FCFS 或优先级获取请求 | KV 块够不够、显存水位 | 够则进 running，不够则等待或抢占 |
| 调度 | `Scheduler` | 每次 step 开始 | 生成 `SchedulerOutput`，含 `NewRequestData` 与 `CachedRequestData` | 本轮 token 预算 | 交给 Executor |
| 执行 | `Executor` | 收到 `SchedulerOutput` | 广播批数据，各 rank 执行 forward | 是否有可执行 token | 返回 `ModelRunnerOutput` |
| 记账 | `EngineCore` | 模型输出返回 | 调用 `update_from_output`，追加 token、判断停止 | 命中 EOS 或长度上限 | 生成 `EngineCoreOutputs` |
| 输出 | 前端 `OutputProcessor` | 收到输出帧 | 增量反分词，写流式响应 | 请求是否结束 | 结束则释放前端状态 |

`execute_model` 带 `non_block=True`，EngineCore 拿到 future 后可以先去处理别的事：获取结构化输出的 bitmask、处理已到达的中止请求、投递新请求。等 future 完成再读取 `ModelRunnerOutput`。异步调度开启时本轮不出采样结果，EngineCore 调用 `Executor.sample_tokens` 补一次 RPC。

## 调度器的输入与输出

`Scheduler.schedule` 返回的 `SchedulerOutput` 只描述增量：这一轮每个请求要跑几个 token。新请求带完整的 prompt token id 与块表，已有请求只带新增位置。

| 字段 | 内容 | 消费方 |
|:--|:--|:--|
| `num_scheduled_tokens` | 每个请求本轮的 token 数 | Worker 决定输入长度 |
| `total_num_scheduled_tokens` | 本轮总 token 数 | 判断是否空转 |
| `scheduled_new_reqs` | `NewRequestData`，含 prompt、块表、采样参数 | Worker 首次创建请求状态 |
| `scheduled_cached_reqs` | `CachedRequestData`，含新增 token、块表变化 | Worker 复用已有状态 |
| `finished_req_ids` | 本轮结束的请求 | Worker 回收请求状态 |

块表也在 `SchedulerOutput` 里，Worker 按块表索引显存中的 KV。`KVCacheManager` 在 EngineCore 进程分配块号，Worker 只读块号，不参与分配决策。

## 源码导航

| 路径 | 内容 |
|:--|:--|
| `vllm/entrypoints/` | OpenAI 兼容接口、HTTP 服务 |
| `vllm/v1/engine/async_llm.py` | `AsyncLLM`，前端主类 |
| `vllm/v1/engine/core_client.py` | `InprocClient`、`MPClient`、`DPAsyncMPClient` |
| `vllm/v1/engine/core.py` | `EngineCore`、`EngineCoreProc`、`DPEngineCoreProc` |
| `vllm/v1/engine/coordinator.py` | `DPCoordinator`、`DPCoordinatorProc` |
| `vllm/v1/core/sched/scheduler.py` | `Scheduler.schedule`、`update_from_output` |
| `vllm/v1/core/sched/output.py` | `SchedulerOutput`、`NewRequestData`、`CachedRequestData` |
| `vllm/v1/core/kv_cache_manager.py` | `KVCacheManager`、块分配 |
| `vllm/v1/executor/abstract.py` | `Executor.get_class`、RPC 接口 |
| `vllm/v1/executor/multiproc_executor.py` | `MultiprocExecutor`、`WorkerProc` |
| `vllm/v1/worker/gpu_worker.py` | `Worker`，显存与 KV Cache 初始化 |
| `vllm/v1/worker/gpu/model_runner.py` | `GPUModelRunner`，输入拼装与前向 |

调用链从 `AsyncLLM.add_request` 开始，依次经过 `EngineCoreClient.add_request`、`EngineCoreProc.process_input_sockets`、`EngineCore.step`、`MultiprocExecutor.collective_rpc`、`Worker.execute_model`、`GPUModelRunner.execute_model`。

## 这套划分的代价

跨进程传批数据要序列化，TP 组内用共享内存避免重复拷贝，跨节点时仍要走一次网络。请求状态分成两处，中止请求需要前端发 `ABORT` 帧、EngineCore 在下一个 step 处理，两者之间有一步延迟。

单卡小模型上，进程拆分带来的收益有限。`InprocClient` 保留下来就是给这种场景用的：EngineCore 与前端同进程，节省 ZMQ 往返，调试时栈也连得起来。
