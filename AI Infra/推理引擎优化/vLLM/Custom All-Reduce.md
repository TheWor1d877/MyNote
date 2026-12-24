
Custom All-Reduce是推理框架（vLLM、SGLang 等）自己写的 CUDA Kernel。  

场景限定：单机、NVLink/P2P 全互联、Decode 阶段的小消息

目的：绕过 NCCL，直接用 GPU P2P 访存做 All-Reduce，降延迟。  

它不是 NCCL 内部算法，是和 NCCL 平行的快速路径。

Decode 每生成一个 token，每层都要 All-Reduce。  
消息很小，典型 16–256 KB。  
NCCL 的 Ring/Tree 偏通用和大消息，小消息下同步、多轮通信等协议开销比数据搬运还贵。

## 使用场景
必须同时满足，否则回退 NCCL：
- 同节点
- GPU 数为 2 / 4 / 6 / 8
- GPU 间全 NVLink/P2P 互联；部分 PCIe 也有优化实现，但限制更严
- 消息不超过阈值，vLLM 默认 8 MiB
- 通信组后端不能是 NCCL，代码里有断言
- vLLM 开启 `VLLM_BATCH_INVARIANT` 时强制禁用

## 分层
```mermaid
flowchart TB
    subgraph L4["L4 调度层 cuda_communicator.py"]
        A["每次调用判断：disabled？输入满足条件？"]
        B{"满足？"}
        C["走 Custom"]
        D["回退 NCCL"]
        A --> B
        B -- 是 --> C
        B -- 否 --> D
    end

    subgraph L3["L3 通信引擎层 CustomAllreduce"]
        E["初始化：检查能力，不行则 disabled=True"]
        F["should_custom_ar() 返回 True/False"]
        G["运行时：接收张量，调 CUDA 内核"]
    end

    subgraph L2["L2 CUDA Kernel 层"]
        H["One-shot：单内核读所有对端 → 归约 → 写回"]
        I["Two-shot：Reduce-Scatter + All-Gather"]
        J["Signal 原子计数器轮询同步"]
    end

    subgraph L1["L1 硬件层"]
        K["CUDA IPC + P2P 直接访存"]
        L["无 NCCL Transport / Proxy"]
    end

    L4 -->|查询 should_custom_ar| L3
    L4 -->|走 Custom 时调用| L3
    L3 -->|调 CUDA 内核| L2
    L2 --> L1
```

- L4：唯一决定“这次用不用 Custom”，每次调用都重新判断。
- L3：只回答“我能不能用”“这次输入符不符合”，不决定用不用自己。
- L2：真正做数据搬运、归约、同步。
- L1：CUDA IPC + P2P，不走 NCCL transport/proxy。

## Kernel 两种实现方式
- One-shot：全互联 + 小消息。单内核读所有对端，归约后写回。
- Two-shot：非全互联或消息较大。把输入按 `world_size` 等分成 N 个 chunk，GPU i 负责归约 chunk i，直接通过 NVLink 读对端对应 chunk，本地累加。

## 同步与通信面
- 控制面：Gloo 交换 CUDA IPC 显存句柄。
- 数据面：CUDA Kernel 通过 IPC 指针直接读写对端显存，本地归约。
- 同步：GPU 内 Signal 原子计数器轮询，无 CPU、无 proxy 线程参与。