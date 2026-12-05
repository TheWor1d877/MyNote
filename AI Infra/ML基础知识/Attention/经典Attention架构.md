## Single-Head Attention
Single-Head Attention（单头注意力） 是指在一次 Attention 计算中，只使用一组 Query、Key、Value 矩阵进行注意力计算。

Head可以理解成，可以理解为一套独立的注意力计算单元。
```mermaid
flowchart TD
    A["输入 Embedding X<br/>N × d_model"]

    A --> B["线性投影"]

    B --> C["Query Q = XWq<br/>N × dk"]
    B --> D["Key K = XWk<br/>N × dk"]
    B --> E["Value V = XWv<br/>N × dv"]

    C --> F["计算 Q × Kᵀ"]
    D --> F

    F --> G["Scaled Dot-Product<br/>除以 √dk"]

    G --> H["Softmax<br/>得到 Attention 权重"]

    H --> I["Weighted Sum<br/>Attention 权重 × V"]
    E --> I

    I --> J["输出 Z<br/>N × dv"]

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style C fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style D fill:#dcfce7,stroke:#16a34a,color:#14532d
    style E fill:#fef3c7,stroke:#d97706,color:#78350f
    style J fill:#dcfce7,stroke:#16a34a,color:#14532d
```

## Multi-Head Attention
头注意力只有一组 Q、K、V，通过一次 Attention 计算来建立 Token 之间的关联。
但是，这种方式存在一个局限：
模型只有一套注意力投影，学习 Token 之间关联的表示空间相对单一。

因此，Transformer 引入了 Multi-Head Attention。
核心思想：让模型同时使用多个独立的 Attention Head，从不同的投影空间学习 Token 之间的关系。

```mermaid
flowchart TD
    A["输入 Embedding X"]

    A --> B["线性投影：生成多组 Q、K、V"]

    B --> C1["Head 1"]
    B --> C2["Head 2"]
    B --> C3["Head 3"]
    B --> C4["Head 4"]

    C1 --> D1["Attention 1"]
    C2 --> D2["Attention 2"]
    C3 --> D3["Attention 3"]
    C4 --> D4["Attention 4"]

    D1 --> E["Concat 拼接"]
    D2 --> E
    D3 --> E
    D4 --> E

    E --> F["Linear 输出投影 W_O"]

    F --> G["最终输出 Z"]

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style E fill:#fef3c7,stroke:#d97706,color:#78350f
    style F fill:#ede9fe,stroke:#7c3aed,color:#5b21b6
    style G fill:#dcfce7,stroke:#16a34a,color:#14532d
```

#### 特点
**1. 多个 Head 独立学习**
每个 Head 有自己独立的 Q、K、V 投影参数。

**2. 多个 Head 可以并行计算**
不同 Head 的 Attention 计算彼此独立，可以利用 GPU 并行执行。

**3. 拼接后需要输出投影**
通过 \(W_O\) 将多个 Head 的结果融合起来。

**4. 输出维度通常与输入维度相同**
在标准 Transformer 配置中：
$$ d_{model}=h\times d_{head} $$

因此拼接后可以得到 \(d_{model}\) 维输出。

## Encoder Self-Attention
Encoder Self-Attention 是指 Encoder 中的每个 Token 都可以关注输入序列中的所有 Token，包括自己。

Encoder 将输入经过线性投影，生成 Q、K、V
然后计算：
$$ Attention(Q,K,V)= Softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V $$


重点：Encoder Self-Attention 不使用 Causal Mask。

## Decoder Self-Attention
Decoder Self-Attention 是 Decoder 内部的自注意力机制。

与 Encoder 不同，Decoder 通常使用 Causal Mask（因果掩码），限制 Token 只能关注自己和之前的 Token。

目的：防止模型在生成当前 Token 时看到未来 Token。

Decoder Self-Attention 的核心是 因果约束：当前位置只能利用当前位置及之前的信息。

## Multi-Query Attention
多个 Query Head 共享同一组 Key Head 和 Value Head。
```mermaid
flowchart TB
    subgraph MHA["MHA"]
        direction TB
        Q1["Q1"] --> K1["K1"]
        Q2["Q2"] --> K2["K2"]
        Q3["Q3"] --> K3["K3"]
        Q4["Q4"] --> K4["K4"]
        Q5["Q5"] --> K5["K5"]
        Q6["Q6"] --> K6["K6"]
        Q7["Q7"] --> K7["K7"]
        Q8["Q8"] --> K8["K8"]
    end

    subgraph MQA["MQA"]
        direction TB
        KV["共享 K、V"]
        KV --> A1["Q1"]
        KV --> A2["Q2"]
        KV --> A3["Q3"]
        KV --> A4["Q4"]
        KV --> A5["Q5"]
        KV --> A6["Q6"]
        KV --> A7["Q7"]
        KV --> A8["Q8"]
    end
```
主要目的是减少 KV Cache 显存占用和推理时的内存带宽压力。

## Grouped-Query Attention
GQA（分组查询注意力）是 MHA 和 MQA 之间的一种折中方案。
多个 Query Head 分组，每组共享一组 K、V。
例如：8 个 Query Head，分成 2 组，每组共享一组 KV Head。

```mermaid
flowchart TB
    subgraph G1["第 1 组"]
        Q1["Q1"] --> KV1["KV Head 1"]
        Q2["Q2"] --> KV1
        Q3["Q3"] --> KV1
        Q4["Q4"] --> KV1
    end

    subgraph G2["第 2 组"]
        Q5["Q5"] --> KV2["KV Head 2"]
        Q6["Q6"] --> KV2
        Q7["Q7"] --> KV2
        Q8["Q8"] --> KV2
    end
```

## Multi-Head Latent Attention
MLA（多头潜在注意力）是 DeepSeek 提出的一种 Attention 架构。

核心思想：
不直接缓存完整的 K、V，而是将它们压缩成低维 Latent 向量进行缓存。
通过低秩投影，在 Attention 计算中恢复所需的信息

- 传统 MHA / GQA：
直接生成 K、V，并缓存：
$$K,V\rightarrow KV\ Cache $$

- MLA：
先压缩，再缓存：
$$ K,V\rightarrow C_{KV} $$

```mermaid
flowchart TD
    A["输入 Hidden States"] --> B["KV 压缩投影"]
    B --> C["低维 KV Latent"]
    C --> D["KV Cache"]
    C --> E["解压 / 投影"]
    E --> F["生成 K、V"]
    F --> G["Attention 计算"]
    H["Query 投影"] --> G
```


#### 具体压缩方式
$$K=cW_K
$$$$
 V=cW_V $$
 - $c$：压缩后的 KV Latent。
- $W_K$：将 Latent 映射为 K 的矩阵。
- $W_V$：将 Latent 映射为 V 的矩阵。

自回归 Decode 阶段。
假设已经生成了 10,000 个 Token：
传统方式：需要读取 10,000 份完整 K。
MLA：只需要读取 10,000 份压缩 Latent c。
每个历史 Token 的缓存维度从d_k 降到 len(c)

## MHA、MQA、GQA、MLA 结构对比

|对比项目|MHA|MQA|GQA|MLA|
|---|---|---|---|---|
|全称|Multi-Head Attention|Multi-Query Attention|Grouped-Query Attention|Multi-Head Latent Attention|
|Q Head|多个|多个|多个|多个|
|KV Head|多个|1 个|多个（少于 Q）|低维 Latent 压缩表示|
|KV 存储方式|完整 K、V|共享 K、V|分组共享 K、V|压缩 KV Latent|
|KV Cache|大|最小|较小|通常很小|
|Decode 带宽压力|大|小|较小|小|
|额外计算|少|少|少|有额外投影计算|
|核心优势|表达能力强|显存节省明显|平衡性能与显存|降低 KV 存储开销|
|主要代价|KV Cache 大|可能损失表达能力|需要选择分组数量|结构更复杂|

#### MHA、MQA、GQA下面的KVCache显存差异
以 **SHA 的 KV Cache = 1** 为基准，并假设四种架构的总 $d_v$ 相同：

|架构|KV Cache 比例|
|---|---|
|SHA|**1**|
|MHA|**1**|
|GQA|**$1/G$**|
|MQA|**$1/H$**|

其中：
- $H$：Query Head 数量（MHA 的 Head 数量）。
- $G$：每组共享 K、V 的 Query Head 数量（GQA 的分组大小）。

## Sliding Window Attention
标准 Self-Attention 中，每个 Token 都可以关注序列中的所有 Token
当序列很长时，计算和显存开销都很大。

Sliding Window Attention 的核心思想：每个 Token 只关注自己附近一定范围内的 Token，而不是整个序列。

对于每个 Token，只允许关注自己以及附近的 Token。
```text
      T1 T2 T3 T4 T5 T6 T7 T8
T1     ✓  ✓  ·  ·  ·  ·  ·  ·
T2     ✓  ✓  ✓  ·  ·  ·  ·  ·
T3     ·  ✓  ✓  ✓  ·  ·  ·  ·
T4     ·  ·  ✓  ✓  ✓  ·  ·  ·
T5     ·  ·  ·  ✓  ✓  ✓  ·  ·
T6     ·  ·  ·  ·  ✓  ✓  ✓  ·
T7     ·  ·  ·  ·  ·  ✓  ✓  ✓
T8     ·  ·  ·  ·  ·  ·  ✓  ✓
```

## Sparse Attention
标准 Attention 中，每个 Token 都会与所有 Token 计算注意力分数
若序列长度为N，Score 矩阵大小为 $N\times N$，计算复杂度为：$O(N^2d)$ 
但实际任务中，**并不是每个 Token 都需要关注所有 Token**。

|模式|核心特点|
|---|---|
|Local Sparse|只关注附近 Token|
|Global Sparse|少量 Token 负责全局信息交互|
|Block Sparse|以矩阵块为单位跳过计算|

Sparse Attention 的核心价值是：**减少不必要的注意力连接，在降低计算量的同时，尽量保留重要的信息交互。**