## KVCache占用计算
$$ KV = 2 \times L \times H_{kv} \times D \times S \times B $$

- 2：分别存储 Key 和 Value。
- L：Transformer 层数。
- $H_{kv}$：KV Head 数量。
- D：每个 Head 的维度。
- S：上下文 Token 数。
- B：每个元素占用字节数。

####  常见误区
- **70B 模型的 KV Cache 就是 70B 参数对应的显存**：错误，KV Cache 取决于层数、KV Heads、Head Dimension 和上下文长度。
- **KV Cache 一定按照模型参数量计算**：错误，GQA/MQA 会显著减少 KV Cache。
- **80 GB 显存全部都能分配给 KV Cache**：错误，还要存模型权重和运行时数据。

KV Cache 与上下文长度、并发数近似线性增长；GQA/MQA 可以显著降低 KV Cache 占用。

#### 上下文与KVCache之间的关系
KV Cache 与上下文 Token 数近似线性关系。KV Cache 会随着上下文增长而逐渐增加，整体呈近似线性上升曲线。

KVCache需要按照上下文的峰值准备，而不是平均值

