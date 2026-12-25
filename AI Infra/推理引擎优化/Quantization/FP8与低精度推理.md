INT8 与 INT4 把实数换成整数格点，scale 与 zero point 要单独存。FP8 用浮点本身表示低精度：指数管范围，尾数管精度，scale 只用来把张量对齐到 FP8 的量程。Hopper 的 Tensor Core 直接支持 FP8 乘加，峰值吞吐是 FP16 的两倍；Blackwell 增加 FP6 与 FP4。位布局与取值范围见 `GPU/基础数值格式与精度.md`，推理侧要回答的是 scale 怎么定、格式落在哪些算子、收益和代价各多少。

## 推理侧的 scale 定法

- 静态 per-tensor：校准集统计每层的 amax，$S = \mathrm{amax} / 448$（E4M3 的最大值）。推理时恒定，实现最简单；输入分布漂移时误差变大。
- 动态 per-token：每个 token 现算 amax，激活量化用这一种。多一次 reduction，开销可以忽略。
- 延迟缩放：用上一步的 amax 给当前步定 scale。训练里常用；推理里用于 attention 的 score 矩阵这类在线张量。
- 常见组合是权重 per-channel 静态、激活 per-token 动态。E4M3 用于权重与激活；E5M2 范围大、精度低，推理里很少用于权重。

## block scaling

per-tensor 的 FP8 遇到激活 outlier 时误差大。DeepSeek-V3 的做法是权重按 128×128 分块、激活按 1×128 分块，每块一个 FP32 scale，把 outlier 的影响限制在块内。

MX 规范把这一思路标准化：32 个元素共享一个 E8M0 scale（2 的整数次幂），scale 占 8 bit，元数据开销 0.25 bit/元素。元素本身可以是 FP8、FP6 或 FP4，对应 MXFP8、MXFP6、MXFP4。

NVFP4 在 Blackwell 上用两级缩放：16 个元素一块，块 scale 用 E4M3，再加一个 per-tensor 的 FP32 二级 scale，元数据约 0.5 bit/元素。块更小、scale 更细，FP4 的精度损失比 MXFP4 小。

块越小，kernel 里乘 scale 的次数越多，吞吐会下降。选型在精度与 kernel 开销之间取平衡，128 与 32 是两种主流块大小。

## 硬件与 kernel 支持

| GPU | 架构 | 支持的低精度格式 | 推理路径 |
|:--|:--|:--|:--|
| A100 | Ampere | INT8、BF16 | 无 FP8，W8A8 走 INT8 Tensor Core |
| H100 | Hopper | FP8（E4M3/E5M2）、INT8 | FP8 GEMM 吞吐为 FP16 的两倍 |
| B200 | Blackwell | FP8、FP6、FP4（NVFP4） | FP4 需要配套 scale 与 kernel |

Tensor Core 的 mma 指令决定 kernel 的数据排布。FP8 的 mma 一次读 16 bit 寄存器里的两个 8 bit 值，权重要先打包；NVFP4 的 mma 要求按 16 元素一组带上块 scale。

软件栈分两层：cuBLASLt 提供 FP8 GEMM；vLLM 用 cutlass 的 scaled_mm，scale 在 epilogue 里乘回。KV cache 有单独的开关，`--kv-cache-dtype fp8` 让 KV 按 E4M3 存储，scale 用 per-tensor 或 per-head，显存减半，长上下文收益最大。

## 低精度在推理链路里的位置

```mermaid
flowchart LR
    X["输入激活 BF16"] --> QX["per-token 量化<br/>得到 FP8 激活与 scale_x"]
    W["FP8 权重<br/>per-channel scale"] --> G["FP8 GEMM<br/>Tensor Core"]
    QX --> G
    G --> AC["FP32 累加<br/>epilogue 乘回 scale"]
    AC --> O["输出 BF16"]
    O --> K["KV cache 以 FP8 写入"]
    K --> AT["attention<br/>QKᵀ 与 PV 用 FP8，softmax 用 FP32"]
```

权重预先量化成 FP8，加载后不再转换。激活在 GEMM 前按 token 量化，FP32 累加，出结果时乘回 scale。KV cache 写入时量化、读取时反量化，长上下文场景省下的显存最直接。

attention 的 QKᵀ 与 PV 可以在 Hopper 上用 FP8 算，softmax 留在 FP32：指数运算会放大低精度的相对误差，放进 FP8 掉点明显。

## 精度、显存与吞吐

| 格式 | 7B 权重显存 | 相对 FP16 的读取量 | 典型精度代价 |
|:--|:--|:--|:--|
| FP16/BF16 | 14GB | 1× | 基线 |
| FP8 | 7GB | 1/2 | 多数任务 1 个点以内 |
| INT4 配 group 128 | 3.5GB | 1/4 | 1 到 3 个点 |
| NVFP4 | 3.5GB | 1/4 | 比 INT4 略小，需要 Blackwell |

decode 受 HBM 带宽限制：权重读取量减半，token 间隔接近减半。公开基准里 FP8 的端到端吞吐比 FP16 高 1.5 到 1.8 倍，差距来自 kernel 效率与 KV cache 是否一起量化。

prefill 受算力限制：FP8 Tensor Core 的峰值是 FP16 的两倍，长 prompt 的 TTFT 下降明显。INT4 权重在 prefill 阶段要还原成 FP16 再乘，算力不变，收益接近零。

显存省下来留给 KV Cache，同样显存下能跑的并发数随上下文长度按比例上升。精度方面，FP8 的误差在长上下文与多步推理任务上会累积，评估要覆盖这两类；FP4 目前只有 Blackwell 有可用 kernel，生态还在完善。
