FSDP（Fully Sharded Data Parallel）是 PyTorch 提供的分布式训练方案，将模型参数、梯度和优化器状态分片到多个 GPU，并在计算需要时临时重建参数。

FSDP 的一次训练迭代主要经历以下过程。

**Forward：参数重建**
1. 每张 GPU 保存本地参数分片。
2. 执行 All-Gather，临时收集完整参数。
3. 执行当前模块的 Forward。
4. 根据配置释放完整参数，保留本地分片。

**Backward：梯度规约与分片**
1. 获取反向计算需要的参数。
2. 执行 Backward。
3. 对梯度执行 Reduce-Scatter。
4. 每张 GPU 得到自己负责的梯度分片。
    
**Optimizer Step：本地更新**
每张 GPU 使用本地梯度分片和优化器状态，更新对应的参数分片。
这里的关键是：参数完整形态只在计算需要时存在，不需要长期驻留在每张 GPU 上。

#### FSDP 与 ZeRO-3 的关系

|对比|ZeRO-3|FSDP|
|---|---|---|
|核心思想|全状态分片|全状态分片|
|参数重建|All-Gather|All-Gather|
|梯度处理|Reduce-Scatter|Reduce-Scatter|
|参数生命周期|按参数单元管理|按 FSDP 模块管理|
|运行时调度|DeepSpeed 管理|PyTorch FSDP 管理|
两者解决的是相近的问题，但具体配置、通信调度、参数生命周期管理和检查点机制存在实现差异。