## Mamba-1
Mamba-1 是一种基于 Selective State Space Model（选择性状态空间模型，Selective SSM）的序列建模架构
它的目标和 Transformer 类似：处理一串 Token，理解前后文，并根据已有上下文生成下一个 Token。

但两者处理序列的方式不同：

Transformer：主要通过 Self-Attention，让当前位置与其他位置建立联系，推理时通常需要维护历史 Token 的 Key/Value（KV Cache）。
Mamba-1：通过状态空间模型（SSM）维护一个随序列不断更新的状态，让过去的信息影响当前计算，推理时主要维护 SSM State 和卷积状态（Conv State）。

![[Attachments/Mamba-1 Block 完整数据流.svg|775]]

#### 整体流程
`in_proj` 将输入 $h_3$ 投影成 $u_3$ 和 $z_3$。

- X 分支负责提取特征并交给 SSM 处理。
- Z 分支生成门控信号，控制 SSM 输出。

假设卷积核大小为 3，处理「很好」时，Conv 使用：
```text
「今天」→ u₁ ─┐
「天气」→ u₂ ─┼→ Conv → v₃ → SiLU → x₃
「很好」→ u₃ ─┘
```
其中 u1、u2 是直接缓存的，不是通过 $H_1$、$H_2$ 反推出来的。

因此，当前输入 $x_3$ 已经融合了最近三个位置的局部特征。

SSM 接收当前输入 $x_3$ 和历史状态 $H_2$，更新得到 $H_3$，再读取出 $y_3$。
它让过去的信息能够持续影响当前 Token 的计算。

把 SSM 输出 $y_3$ 与 Z 分支产生的 $G_3$ 逐元素相乘，得到 $q_3$。这相当于对 SSM 输出进行动态调节。

`out_proj` 得到 $m_3$ 后，还要与原始输入 $h_3$ 相加：$h_3^{out} = h_3 + m_3$

#### Token Block Size
Token Block Size = 64，表示缓存系统每 64 个 Token 划分为一个 Block。

对于 Mamba，假设卷积核大小 $K=3$，在 Block 0 末尾保存状态检查点时，概念上保存：
- 1 个 S：$H_{64}$，即处理完 Token 64 后的 SSM 状态。
- 2 个 u：$u_{63}, u_{64}$，供下一个 Token 继续卷积。

因此，一个 64-token Block 不是存 64 个 S，也不是存 64 个 u，而是以 64 个 Token 为单位，在边界保存一个 S 状态和卷积所需的历史 u。

其中，64 决定分块长度；卷积核大小 $K$ 决定需要缓存多少个历史 u。二者没有直接关系。

## Mamba-2