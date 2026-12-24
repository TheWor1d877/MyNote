## Speculative Decoding介绍
Speculative Decoding（推测解码）的核心是：**用小模型快速预测，让大模型批量验证，减少大模型逐 Token 自回归执行的次数。**

#### Draft Model 与 Target Model
- **Draft Model**：小型、推理速度快的模型，负责生成候选 Token。
- **Target Model**：目标大模型，负责验证候选 Token，并保证最终输出符合目标模型的分布。

#### 流程
```
投机流程：
  Step 1: Draft Model (8B) 快速自回归并行生成多个候选 Token (~50ms)
  Step 2: Target Model (70B) 一次性并行验证这 5 个 Token (~300ms)
  Step 3: 接受前缀，拒绝后缀，从拒绝位置继续
```
一旦某个位置被拒，后面所有位置作废（因为它们是建立在被拒 token 的前提上的）。然后从拒绝位置，用 target 的输出直接采样一个正确的 token，继续。

###### Bonus Token
当 Draft 生成的所有 $K$ 个 Token 都被接受时，Target Model 可以额外生成一个 Token，称为 Bonus Token。
它避免了候选全部接受后还需要额外执行一次 Target Model 才能获得下一个 Token。

#### Draft Model 选型策略

| 类型              | 代表方案             | 特点              | 接受率     | 加速比      |
| --------------- | ---------------- | --------------- | ------- | -------- |
| 独立小模型           | Llama-3-8B 配 70B | 需加载两个模型，显存翻倍    | 60%~80% | 2.0~2.5× |
| 自投机（Early Exit） | 目标模型前 N 层        | 零额外显存，分布一致性高    | 40%~60% | 1.3~1.8× |
| Medusa（多头）      | 附加预测头            | 无需额外模型，微调头即可    | 70%~85% | 2.5~3.0× |
| EAGLE（特征级）      | 预测隐藏状态           | 接受率最高，参数仅 2%~5% | 75%~90% | 3.0~4.0× |

## Speculative Decoding 与 Batch 调度协同
Speculative Decoding 改变了每个请求一次调度迭代所消耗的 GPU 计算量、KV Cache 空间和输出 Token 数量，因此必须重新设计 Continuous Batching 的调度与资源管理

普通 Continuous Batching 的 Decode 调度可以近似理解为：
$$每轮计算量 \propto RunningRequests$$

而 Speculative Decoding 下：
$$计算量 \propto DraftTokens + VerificationTokens$$
#### 不同请求的 Acceptance Rate 不同
```text
Request A：接受 4 个
Request B：接受 2 个
Request C：接受 1 个
```
因此可以根据历史 Acceptance Rate 动态调整 Draft Length：
- 接受率高：适当增加 Draft 长度。
- 接受率低：减少 Draft 长度，避免浪费计算。

## 不同任务下的加速效果
Speculative Decoding 的收益主要取决于 Draft Token 的可预测性，即 Acceptance Rate。

|任务类型|典型表现|原因|
|---|---|---|
|代码补全|通常较好|语法和局部结构具有规律性|
|结构化输出|通常较好|JSON、固定格式具有较强约束|
|简单问答|可能较好|常见表达具有较强可预测性|
|开放式创作|不稳定|后续 Token 分布更复杂|
|高随机性生成|通常较差|候选 Token 更难被接受|

## 新型加速架构的Speculative Decoding
#### Medusa：多头并行预测
Medusa 在目标模型的主干网络上增加多个 Medusa Heads
，每个 Head 负责预测不同未来位置的 Token：
```text
	 Target Model
		  │
	 Hidden State
		  │
┌─────────┼─────────┐
│         │         │
Head 1    Head 2    Head 3
│         │         │
t+1       t+2       t+3
│         │         │
└─────────┼─────────┘
		  │
	 Candidate Tree
		  │
  Target Model 验证
```

###### Candidate Tree
不能简单把三个 Head 的输出拼接成一条序列，因为每个位置可能存在多个候选，且不同位置的候选需要形成合理的上下文依赖。

Medusa 会根据各个 Head 的 Top-K 预测构造候选树：
```text
              Root
             /    \
            A      B
           / \    / \
          C   D  C   D
         / \ / \ ...
```

然后使用 Tree Attention：
- 一次 Target Model Forward 处理多个候选节点。
- 使用树形 Attention Mask 限制节点只能关注自身路径上的祖先节点。
- 并行计算不同分支的结果。
- 按照验证规则接受有效的候选路径。

这里的关键是：**计算可以并行，但最终接受的 Token 仍然必须形成一条合法的自回归序列。**

#### EAGLE：基于隐藏特征的推测解码
未来隐藏特征需要未来 Token 作为输入才能预测，但未来 Token 又只能从预测出的未来隐藏特征中采样得到——草稿模型被迫用自己的预测结果喂养自己，形成循环依赖。

目标模型在位置 i 上产生两个东西：
- **Token ti**：这个位置的输入 Token（或者是采样出来的 Token）。
- **特征 fi**：目标模型在这个位置算出的隐藏状态。

负责在特征空间做自回归、提出候选 Token 的轻量草稿器，就是 Feature Drafter。

- 普通自回归：
```text
特征 f₁ → 采样 Token t₂ → 特征 f₂ → 采样 Token t₃ → ...
```
- EAGLE 把输入改成这样：
```text
输入：[f₁ , t₂]  →  预测 f₂
输入：[f₂ , t₃]  →  预测 f₃
输入：[f₃ , t₄]  →  预测 f₄
```

**Token 序列比特征序列提前一步**。t₂ 已经采样出来了，拿它和 f₁ 配对，去预测 f₂。这样草稿模型在预测 f₂ 时，**知道上一轮到底抽中了哪个 Token**，而不是只知道一个概率分布

#### DFlash：基于 Block Diffusion 的并行草稿生成
EAGLE 虽然使用 Feature Drafter，但草稿生成仍然具有自回归依赖，生成多个 Token 仍然需要多次串行计算。
```text
Predict Token 1
      ↓
Predict Token 2
      ↓
Predict Token 3
      ↓
Predict Token 4
```

DFlash 的改进方向：**不再逐 Token 生成草稿，而是一次预测整个 Token Block。**

与传统自回归 Draft 不同，DFlash 不要求先预测第一个 Token，再把它输入模型预测第二个 Token。
假设需要生成 4 个候选 Token，DFlash 使用目标模型提取的上下文特征作为条件，输入轻量级 Block Diffusion Drafter。
```mermaid
graph TD
    A[Target Model] --> B[Context Hidden Features]
    B --> C[Block Diffusion Drafter]
    C --> D[Token 1]
    C --> E[Token 2]
    C --> F[Token 3]
    C --> G[Token 4]
    D --> H[Target Verification]
    E --> H
    F --> H
    G --> H
    H --> I[Accept Prefix]
```

###### 并行预测的原因
关键在于 **Non-causal Attention（非因果注意力）**，传统自回归 Attention 有因果约束，而 DFlash 的草稿块内部采用双向注意力：
```text
MASK 1 ←→ MASK 2
   ↕          ↕
MASK 3 ←→ MASK 4
```

###### DFlash 需要 Target Model 的隐藏状态
如果只有一个轻量级 Diffusion Drafter，它并不了解 Target Model 对当前上下文的深层理解。DFlash 直接利用 Target Model 已经计算过的隐藏状态。
具体策略如下：

 - Target Context Features：
 Target Model 在执行 Prefill 或后续验证时，会产生多个 Transformer Layer 的隐藏状态。将这些隐藏状态融合，得到统一的 Target Context Feature。融合后，Drafter 能够获得更丰富的上下文条件。
$$H_{context}=Projection(Concat(H_1,H_9,\ldots,H_{33}))$$

- KV Injection
问题：如果只在 Drafter 的输入层注入 Target Feature，随着网络层数增加，目标模型提供的信息可能逐渐被稀释。

DFlash 进一步将融合后的 Target Context Feature 投影为 Key 和 Value，注入 Drafter 的每一层 Attention。每个 Draft Layer 都能够直接访问 Target Model 提供的上下文信息。

```mermaid
flowchart LR
    TCF["Target Context Feature"] --> K["Key"]
    TCF --> V["Value"]

    K --> BUS((" "))
    V --> BUS

    BUS --> L1["Draft Layer 1<br/>Attention → MLP"]
    BUS --> L2["Draft Layer 2<br/>Attention → MLP"]
    BUS --> Ln["...<br/>Attention → MLP"]
```
