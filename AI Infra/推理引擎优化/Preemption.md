Preemption：当 GPU 显存不足时，调度器暂停部分正在执行的请求，释放其 KV Cache Block，将资源让给其他请求。

## 抢占方式
vLLM V1 默认抢占模式是 RECOMPUTE 而非 SWAP。被抢占的请求释放全部 KV 块，回到 waiting 队列，之后从头重算 prefill。

swap 把 KV 写到 CPU 再读回，数据搬运的延迟比重算一段 prefill 高得多。 vLLM 的设计讨论和基准显示，重算的开销通常不到 swap 延迟的 20%；块大小较小时，数据搬运成本占比更高，重算优势更明显。

V1 里 swap 基本被移除了，只在一种情况下还用：多序列请求（比如 beam search），因为重算在这种场景下不适用。

## 失败 allocate 时的流程
分配失败靠返回值表达，不靠异常。KV 块管理器在池子装不下时返回 None，调度器用 is not None 判断是否进入抢占分支。这是整个抢占的触发信号。
```text
调度器 RUNNING 阶段
        │
        ▼
allocate_slots(req, num_new_tokens)
        │
        ├── 返回 block_ids  → 正常继续
        │
        └── 返回 None       → 进入抢占分支
```

调度器遍历 RUNNING 队列时，对每个请求包一层循环。分配成功就跳出；返回 None 就选一个 victim、回收其 KV，再回到循环重试分配。
```Python
while True:
    new_blocks = allocate_slots(...)
    if new_blocks is not None:
        break
    victim = running.pop()        # 选牺牲品
    _preempt_request(victim)      # 回收其 KV
```

#### 回滚与恢复
选中 victim 后，把它的已计算 token 数归零、释放全部 KV 块、塞回 waiting 队列。恢复时调度器看到的是一条“从没算过”的请求。

代价是与丢失 token 数成正比的额外 Prefill 计算，加上这段计算期间 victim 无法产出 token 的排队时间。

插回队首是防饥饿。被抢请求已经在跑、被迫中断，若排到队尾，新流量持续插队会使其长期得不到恢复。插到队首保证它优先于全新请求重新调度。