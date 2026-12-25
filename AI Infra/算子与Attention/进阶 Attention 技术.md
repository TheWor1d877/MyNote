## RoPE
RoPE 是一种将位置信息注入 Attention 的位置编码方法。

与传统绝对位置编码不同，RoPE 不直接将位置向量加到 Token Embedding 上，而是通过旋转 Query 和 Key 向量，使 Attention 分数能够体现 Token 之间的相对位置关系。

核心思想：
- 每个 Token 的位置对应一个旋转角度。
- 位置越不同，旋转角度越不同。
- Query 和 Key 经过旋转后，其点积包含相对位置信息。
- Value 不需要进行旋转。

```mermaid
flowchart TD
    A[输入 Embedding] --> B[Linear Projection]
    B --> C[生成 Q K V]
    C --> D[Q 进行 RoPE]
    C --> E[K 进行 RoPE]
    C --> F[V 保持不变]
    D --> G[计算 QK 转置]
    E --> G
    G --> H[Softmax]
    H --> I[与 V 相乘]
    F --> I
    I --> J[Attention 输出]
```

## ALiBi
Attention with Linear Biases，线性偏置注意力
ALiBi 是一种将位置信息直接融入 Attention Score 的位置编码方法。
它不向 Embedding 添加位置向量，也不旋转 Q、K，而是在计算 Attention 分数时，直接添加一个与 Token 相对距离成正比的负偏置。
核心思想：距离越远，Attention 分数受到的惩罚越大。

标准 Scaled Dot-Product Attention：

$$Attention(Q,K,V)= Softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V $$

ALiBi 在 Softmax 之前加入位置偏置矩阵B：

$$ \boxed{ Attention(Q,K,V)= Softmax\left( \frac{QK^T}{\sqrt{d_k}}+B \right)V }$$
对于第 \(i\) 个 Query 和第 \(j\) 个 Key：

$$\boxed{B_{ij}=-m_h|i-j|}$$
其中：
- i：Query 的位置。
- j：Key 的位置。
- $m_h$：第h个 Attention Head 对应的斜率。
- $|i-j|$：两个 Token 的相对距离。
    
对于因果注意力，还需要使用 Causal Mask，屏蔽未来 Token。

## Linear Attention
**传统 Attention：计算量随序列长度平方增长。**

|序列长度|标准 Attention 计算量趋势|
|---|---|
|1K|1 倍|
|2K|4 倍|
|4K|16 倍|
|8K|64 倍|
|16K|256 倍|



**Linear Attention：在特征维度固定时，计算量随序列长度线性增长。**
```
Q、K、V
   ↓
对 Q、K 进行特征映射
   ↓
先计算 K转置 × V
   ↓
得到压缩的中间状态
   ↓
再与 Q 相乘
   ↓
输出
```

最重要的区别：
- 传统 Attention：先计算所有 Token 两两之间的关系。
- Linear Attention：先汇总 Key 和 Value 的信息，再让 Query 查询汇总结果。

## Ring Attention
Ring Attention（环形注意力）是一种用于分布式长序列处理的 Attention 技术。
传统做法是将模型或数据分配到多张 GPU 上，但 Attention 计算需要访问完整的 Key 和 Value，设备之间的数据通信可能成为瓶颈。

Ring Attention将输入序列切分成多个块，分配给不同 GPU，通过环形通信不断交换 Key、Value 块，让每张 GPU 分批完成 Attention 计算。
它主要解决的问题是：**单张 GPU 显存有限，无法独立处理特别长的输入序列。**

工作流程：
1. 每张 GPU 保存自己的 Query 块。
2. 每张 GPU 使用本地 Q 和当前 K、V 块计算 Attention。
3. 将 K、V 块发送给环形通信中的下一张 GPU。
4. 接收上一张 GPU 传来的 K、V。
5. 重复计算，直到所有 K、V 块都处理完成。
6. 合并分块计算结果，得到最终 Attention 输出。

#### 举例
假设用户发送了一条很长的请求：
> 请阅读这份包含 16K Token 的文档，并总结其中关于 Transformer 的内容。

现在有 4 张 GPU，需要共同处理这 16K Token。首先将输入序列切成 4 块，每张 GPU 负责自己那部分 Token 的计算。
注意：每张 GPU 都有自己的 Q，但它最终需要关注整个序列的 K、V，而不仅仅是自己的 K、V。

|GPU|输入 Token|对应 Q、K、V|
|---|---|---|
|GPU 0|0～4095|Q0、K0、V0|
|GPU 1|4096～8191|Q1、K1、V1|
|GPU 2|8192～12287|Q2、K2、V2|
|GPU 3|12288～16383|Q3、K3、V3|
GPU之间并不需要知道如何寻找KV的位置，系统提前建立了一种确定性的GPU拓扑
每张 GPU 都知道：
- 自己保存哪一块 Q。
- 自己当前保存哪一块 KV。
- 应该把 KV 发送给哪张 GPU。
- 应该从哪张 GPU 接收 KV。
![[Attachments/Pasted image 20261205140213.png]]

## 