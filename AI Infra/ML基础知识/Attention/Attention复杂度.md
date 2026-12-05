#### 计算复杂度
标准 Self-Attention 的计算主要由两个矩阵乘法构成：

1. 计算 Attention Score
$$S=QK^T$$
计算复杂度：$O(N^2d)$

2. 计算 Weighted Sum
$$O=AV$$


计算复杂度：$O(N^2d)$

#### 显存复杂度
Attention Score 矩阵：

$$ S=QK^T\in\mathbb{R}^{N\times N} $$

需要存储 \(N^2\) 个元素。

因此：

$$ \boxed{O(N^2)} $$

FP16 下，显存计算公式：

$$ M=B\times H\times N^2\times 2 $$

其中 \(B\) 为 Batch Size，\(H\) 为 Head 数量，2 表示每个 FP16 元素占 2 Bytes。
