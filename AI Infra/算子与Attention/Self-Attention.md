Attention，中文通常称为注意力机制。
它是深度学习中的一种机制，核心思想是：
让模型在处理当前信息时，能够根据当前任务的需要，有选择地关注其他相关信息

Attention 的核心可以分成三个步骤：
- 计算当前位置与其他位置之间的相关程度。
- 根据相关程度，为不同位置分配权重。
- 根据这些权重，对其他位置的信息进行加权汇总。

## Q、K、V 的生成
Query（查询向量 Q）：代表"当前 Token 想找什么信息"，是主动的查询方。
Key（键向量 K）：代表"其他 Token 能提供什么信息"，是被动的被检索方。
Value（值向量 V）：代表"其他 Token 实际携带的内容"，是最终被加权聚合的信息

## Q、K、V的计算逻辑
输入序列X分别乘三个可以学习的权重矩阵得到QKV:
$Q = XW_Q,    K = XW_K,    V = XW_V$

这三个矩阵的作用是将同一个输入投影到三个不同的语义子空间，使每个 Token 能以不同的"身份"参与交互

同一个词在作为查询方和作为被检索方时，呈现的特征可以完全不同。

$$ \boxed{ \text{Attention}(Q,K,V) = \text{softmax}\left( \frac{QK^T}{\sqrt{d_k}}+M \right)V } $$
其中：
$$ M_{ij}= \begin{cases} 0,&j\leq i\\ -\infty,&j>i \end{cases} $$

1. $QK^T$ （点积相似度）：计算每个 Query 与所有 Key 的余弦相似度（未归一化），得到一个 $n \times n$ 的注意力分数矩阵，表征序列中任意两个 Token 之间的相关性。
    
2. $\div \sqrt{d_k}$ （缩放）：当 $d_k$ 较大时，点积结果的方差会膨胀，导致 Softmax 后反向传播时梯度变得很小。除以 $\sqrt{d_k}$ 将方差拉回到 1 附近，保持梯度稳定。
    
3. Softmax（归一化）：将每行的分数转换为和为 1 的概率分布，即注意力权重。
    
4. $\times V$ （加权聚合）：用注意力权重对 Value 进行加权求和，每个位置的输出是所有 Token 内容的“注意力加权平均”。


每一层 Attention 都有自己的W所以每一层算出来的 Q、K、V 都是独立的
下一个Token的生成使用的KV可以使用以前的KV做基础，从KV Cache中得到，但是每一个Q都用不到历史Q

## 数据形状
单头注意力下：

|符号 / 表达式|数据形状|说明|
|:--|:--|:--|
|X|(n, d_model)|输入 token 表示序列|
|W_Q|(d_model, d_k)|Query 投影矩阵|
|W_K|(d_model, d_k)|Key 投影矩阵|
|W_V|(d_model, d_v)|Value 投影矩阵|
|Q = X·W_Q|(n, d_k)|Query 矩阵|
|K = X·W_K|(n, d_k)|Key 矩阵|
|V = X·W_V|(n, d_v)|Value 矩阵|
|Kᵀ|(d_k, n)|Key 转置|
|Q·Kᵀ|(n, n)|原始注意力分数矩阵|
|√d_k|标量|缩放因子|
|Q·Kᵀ / √d_k|(n, n)|缩放后的注意力分数|
|M（Causal Mask）|(n, n)|因果掩码，通常在 Softmax 前加到分数上|
|A = Softmax(Q·Kᵀ / √d_k + M)|(n, n)|注意力权重矩阵，每行和为 1|
|A·V|(n, d_v)|注意力输出，加权聚合 Value|
|W_O|(d_v, d_model) 或 (d_model, d_model)|输出投影矩阵，视实现和维度设定而定|
|A·V·W_O|(n, d_model)|投影回模型维度后的输出|

多头注意力与单头注意力相比，仅仅将d_v d_k分配给了不同的Head

计算公式：
$$
\boxed{d_{\text{head}}=\frac{d_{\text{model}}}{h}} 
$$

## Transformer 中 Attention 位置
Attention 是 Transformer 的核心模块，负责建模不同 Token 之间的关系。

在 Transformer 中，Attention 通常位于每个 Block 的前半部分，后面接 Feed Forward Network（FFN）。

```mermaid
flowchart TD
    A["输入 X"] --> B["Multi-Head Attention"]
    B --> C["Add & LayerNorm"]
    C --> D["Feed Forward Network"]
    D --> E["Add & LayerNorm"]
    E --> F["输出"]
```

一个 Transformer Block 通常包含：
- **Attention**：负责 Token 之间的信息交互。
- **FFN**：负责对每个 Token 的特征进行非线性变换。
- **Residual Connection**：保留原始信息，辅助训练。
- **LayerNorm**：稳定网络训练。

