1. Token Embedding 是将离散 Token ID 转换为连续向量的技术。
2. Embedding 本质上是一个可训练的矩阵。
3. Embedding Lookup 根据 Token ID，从矩阵中读取对应行。
4. Embedding 矩阵形状：
$$ E\in\mathbb{R}^{V\times d} $$

5. 单个 Token 的 Embedding：
$$x=E[t]$$

6. 对于批量输入，Embedding 输出通常具有三个维度：
$$ [Batch,Sequence,EmbeddingDim] $$

7. Embedding 参数通过模型训练不断更新，使向量能够学习语言中的特征信息。