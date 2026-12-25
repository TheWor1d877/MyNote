SGLang 的运行时叫 SRT（SGLang Runtime）。它按处理文本的位置划进程：分词与反分词在主进程和独立的反分词进程里，调度与模型执行在每张卡一个的 Scheduler 子进程里。请求在进程之间是 token id 与批元数据，文本只在进入和离开系统时出现。这条边界决定了 SGLang 的扩展方式，也决定了它和 vLLM 在进程组织上的差别。

## 三个进程角色

| 角色 | 所在进程 | 持有 | 职责 |
|:--|:--|:--|:--|
| `TokenizerManager` | 主进程 | 分词器、请求状态表、ZMQ 套接字 | 收 HTTP 请求、分词、把 token 发给 Scheduler、聚合流式输出 |
| `Scheduler` | 每 TP rank 一个子进程 | `waiting_queue`、`running_batch`、`RadixCache`、`TpModelWorker` | 排队、组装批次、调用模型、采样、发 token |
| `DetokenizerManager` | 独立子进程 | 反分词器、增量解码缓冲 | 把 token id 还原成文本片段 |

主进程还运行 HTTP Server。`http_server.py` 用 FastAPI 起 uvicorn，路由函数直接调用主进程里的 `TokenizerManager`。离线场景调用 `Engine.generate`，走的是同一个 `TokenizerManager`，少一层 HTTP。

`Scheduler` 进程里有 `TpModelWorker`，模型分片、KV 池、CUDA Graph 都在这个进程的显存里。TP 大于 1 时，每个 rank 一个 `Scheduler` 进程，各自持有一份模型分片。

反分词单独成进程，原因是它按 token 增量做字符串拼接与编码转换，CPU 开销随输出长度增长。放进 Scheduler 进程会占掉调度循环的时间片。

## 消息拓扑

三个进程用 ZMQ 的 PUSH/PULL 配对连接，方向固定：

| 发送方 | 套接字 | 接收方 | 消息 |
|:--|:--|:--|:--|
| `TokenizerManager` | PUSH `send_to_scheduler` | Scheduler rank 0 的 PULL | `TokenizedGenerateReqInput`、`AbortReq`、`FlushCacheReqInput` |
| `Scheduler` | PUSH `send_to_tokenizer` | `TokenizerManager` 的 PULL | 批结束、错误、权重更新回执 |
| `Scheduler` | PUSH `send_to_detokenizer` | `DetokenizerManager` 的 PULL | `BatchTokenIDOutput` |
| `DetokenizerManager` | PUSH `send_to_tokenizer` | `TokenizerManager` 的 PULL | 增量文本 |

```mermaid
flowchart LR
    subgraph MAIN["主进程"]
        H["HTTP Server<br/>FastAPI + uvicorn"]
        T["TokenizerManager"]
    end
    subgraph R0["Scheduler 子进程，TP rank 0"]
        S0["Scheduler"]
        B0["ScheduleBatch"]
        C0["RadixCache"]
    end
    subgraph R1["Scheduler 子进程，TP rank 1..N"]
        S1["Scheduler"]
    end
    subgraph DT["Detokenizer 子进程"]
        D["DetokenizerManager"]
    end
    H --> T
    T -->|"PUSH 请求"| S0
    S0 -->|"PUSH 批输出"| D
    D -->|"PUSH 文本片段"| T
    S0 -->|"PUSH 控制消息"| T
    S0 --> B0
    S0 --> C0
    S0 -->|"批数据广播"| S1
```

只有 rank 0 的 Scheduler 收得到 `TokenizerManager` 的请求。其他 rank 靠 `attn_cp_tp_broadcast_pyobj` 从 rank 0 拿到同一份批数据，保证各 rank 在同一轮执行同样的 token。这条广播走 NCCL 通信组，不走 ZMQ。

PUSH/PULL 不带请求确认。上游发完即返回，队列积压时消息排在 ZMQ 缓冲区里。`TokenizerManager` 侧按 `rid` 维护状态表，输出回来时按 id 找回对应请求，不依赖消息顺序。

## 请求链路

```mermaid
sequenceDiagram
    participant H as HTTP Server
    participant T as TokenizerManager
    participant S as Scheduler rank 0
    participant W as TpModelWorker
    participant D as DetokenizerManager
    H->>T: GenerateReqInput，文本与采样参数
    T->>T: 分词，创建 ReqState，分配 rid
    T->>S: PUSH TokenizedGenerateReqInput
    S->>S: 创建 Req，进 waiting_queue
    S->>S: get_next_batch_to_run，组装 ScheduleBatch
    S->>W: forward_batch_generation
    W-->>S: GenerationBatchResult，next_token_ids
    S->>S: process_batch_result，追加 token
    S->>D: PUSH BatchTokenIDOutput
    D->>D: 增量反分词
    D->>T: PUSH 文本片段
    T->>H: 流式返回
```

| 阶段 | 执行者 | 触发条件 | 动作与消息字段 | 判断条件 | 返回与后续动作 |
|:--|:--|:--|:--|:--|:--|
| 接入 | `TokenizerManager` | HTTP 请求到达 | 分词，生成 `rid`，创建 `ReqState` | 参数与长度校验 | 发 `TokenizedGenerateReqInput` |
| 入队 | `Scheduler` | 收到 token 化请求 | 创建 `Req`，写入 `waiting_queue` | 显存与队列上限 | 超限则拒绝或排队 |
| 组装批次 | `Scheduler` | 每轮循环 | 在 `RadixCache` 中匹配前缀，拼装 `ScheduleBatch` | token 预算、KV 池余量 | 生成批或空转等待 |
| 执行 | `TpModelWorker` | 批就绪 | 准备输入、forward、采样 | 是否需要 CUDA Graph 重放 | 返回 `GenerationBatchResult` |
| 记账 | `Scheduler` | 拿到生成结果 | 追加 token、更新 KV 长度、判断停止 | EOS、长度上限、中止标记 | 结束的请求移出批 |
| 输出 | `Scheduler` 与 `DetokenizerManager` | 批内有新 token | 发 `BatchTokenIDOutput`，增量反分词 | 是否构成完整 UTF-8 字符 | 文本片段聚合到 `ReqState` |

`Scheduler` 的主循环由三块组成：`recv_requests` 收新请求与中止，`get_next_batch_to_run` 组装下一批，`run_batch` 执行并处理结果。开了 overlap 调度时，`run_batch` 的 GPU 执行与下一轮的 CPU 组装批次重叠，靠 `FutureMap` 关联两轮。

## 关键对象

| 对象 | 定义位置 | 生命周期 | 携带状态 |
|:--|:--|:--|:--|
| `Req` | `managers/req.py` | 从入队到结束 | `rid`、输入输出 token、KV 索引、采样参数、grammar 状态 |
| `ScheduleBatch` | `managers/schedule_batch.py` | 一轮 | 本批 `Req` 列表、前缀共享信息、KV 池索引、采样配置 |
| `GenerationBatchResult` | `managers/utils.py` | 一轮 | logits、`next_token_ids`、缓存命中统计 |
| `BatchTokenIDOutput` | `managers/io_struct.py` | 一次发送 | 批内各请求的新 token、结束标记、`rid` 列表 |

请求状态分两层。调度相关的状态在 `Req` 里，随批一起进入 `TpModelWorker`，只在 Scheduler 进程内可见。对外的状态在 `TokenizerManager` 的 `ReqState` 里，保存已收文本、流式游标与结束标志，供 HTTP 层读取。两层靠 `rid` 对齐。

`Req` 在请求结束后由 Scheduler 释放，KV 槽位归还池子。前端 `ReqState` 要等最后一段文本发完才删除，删除晚于 Scheduler 侧的释放。

## 生成控制的位置

结构化生成挂在 `Req` 上。`TokenizerManager` 把 `response_format`、`regex`、`ebnf` 这类参数原样透传，`Scheduler` 在请求入队时为它创建约束状态，后端由 `sglang/srt/constrained/` 下的 xgrammar、outlines、llguidance 提供。

每轮采样前，`Scheduler` 调用 grammar backend 计算 token bitmask，把不允许的 token 的 logits 置为负无穷。语法允许唯一续写时，`Req.jump_forward` 直接跳过若干步 forward，把确定的 token 一次补进输出。跳过的步数由 grammar 状态计算得出，仍要写进 KV 长度与输出记账。

约束编译发生在 Scheduler 进程内，编译结果跟着 `Req` 走。同一份 grammar 被多个请求复用时，缓存挂在 grammar backend 上，进程内共享。

## RadixCache 的位置

`RadixCache` 由 `Scheduler` 持有，实现在 `sglang/srt/mem_cache/radix_cache.py`。它的输入是 token 序列，输出是可复用的 KV 槽位。`ScheduleBatch` 构造时用请求的 prompt 前缀在树上匹配，命中的槽位直接挂到批上，不再重新计算。

块的分配与回收由 Scheduler 调用 `alloc_for_extend` 与 `alloc_for_decode` 完成，`Req` 只记录自己的槽位索引。请求结束后槽位不一定立刻释放，要等树的引用计数降到零。这条延迟释放的规则让前缀缓存能跨请求复用。

显存不够时，Scheduler 先按 `RetractAction` 收回低优先级请求的槽位，再考虑把整棵子树从树上移除。移除的块回到空闲池，树上对应的节点一并删除。

## 分布式与 PD

| 形态 | 组织方式 | 进程与通信 |
|:--|:--|:--|
| TP | 每 rank 一个 Scheduler 子进程，各自持有模型分片 | rank 0 收请求，批数据经 NCCL 广播 |
| DP | `DataParallelController` 进程分发请求，各 DP 副本独立运行 | 副本之间不通信，控制器按负载选副本 |
| DP attention | attention 各 rank 独立，MoE 层做 all-gather | 每 rank 的 batch 可以不同，MoE 前对齐 |
| EP | 专家按 rank 切分，token 走 all-to-all | 与 TP 共用通信组 |
| PD 分离 | Prefill 与 Decode 各自是完整 SRT 实例 | KV 经 `disaggregation/` 下的传输后端交接 |

PD 分离下，两边的 Scheduler 各有一个队列。Prefill 侧用 `PrefillBootstrapQueue` 暂存请求，Decode 侧用 `DecodePreallocQueue` 预分配槽位并把 KV 接收地址报到 Prefill，Prefill 收到地址后开始传输。传输后端按 `mooncake`、`nixl` 等名字选择，实现在 `sglang/srt/disaggregation/` 下按后端分目录。

```mermaid
flowchart TD
    G["Router<br/>cache-aware 路由"] --> P["Prefill 实例<br/>TokenizerManager + Scheduler"]
    G --> D["Decode 实例<br/>TokenizerManager + Scheduler"]
    P -->|"KV Cache 传输<br/>RDMA 或共享存储"| D
    G --> M["普通实例<br/>Prefill 与 Decode 同机"]
```

Router 是独立部署的组件，不在 SRT 进程里运行。它按请求的 prompt 前缀做 cache-aware 选路，尽量把同一前缀的请求送到已缓存该前缀的实例。PD 模式下 Router 维护两组实例，先选 Prefill 再选 Decode，选完把 Decode 的接收地址交给 Prefill 实例。

## 源码导航

| 路径 | 内容 |
|:--|:--|
| `python/sglang/srt/entrypoints/http_server.py` | HTTP 服务入口 |
| `python/sglang/srt/entrypoints/engine.py` | `Engine`，拉起子进程 |
| `python/sglang/srt/managers/tokenizer_manager.py` | `TokenizerManager`，分词与状态表 |
| `python/sglang/srt/managers/scheduler.py` | `Scheduler` 主循环 |
| `python/sglang/srt/managers/schedule_batch.py` | `ScheduleBatch`、组装批次逻辑 |
| `python/sglang/srt/managers/req.py` | `Req`，单请求状态 |
| `python/sglang/srt/managers/io_struct.py` | 进程间消息结构 |
| `python/sglang/srt/managers/detokenizer_manager.py` | `DetokenizerManager` |
| `python/sglang/srt/managers/scheduler_components/ipc_channels.py` | ZMQ 套接字组装 |
| `python/sglang/srt/mem_cache/radix_cache.py` | `RadixCache` |
| `python/sglang/srt/disaggregation/` | PD 传输后端 |
| `python/sglang/srt/server_args.py` | `ServerArgs`、`PortArgs` |

启动顺序是 `Engine.__init__` 调用 `_launch_subprocesses`，先由 `PortArgs.init_new` 定下三个 IPC 地址与 NCCL 端口，再拉起 Scheduler 子进程与 Detokenizer 子进程，最后在主进程构造 `TokenizerManager` 并连上这些地址。

## 与 vLLM 进程模型的差别

vLLM 把调度与执行收在一个 EngineCore 进程里，Worker 是它的子进程，前端通过 ROUTER/DEALER 连进来。SGLang 把调度分到每张卡一个进程，rank 0 兼做请求入口，进程之间是单向的 PUSH/PULL。

反分词的位置也不同。vLLM 在前端进程内用 `IncrementalDetokenizer` 做，SGLang 单独起一个进程，Scheduler 发的是 token id 批。请求量大、输出长时，SGLang 多一个进程换来了 Scheduler 循环不被字符串处理打断。
