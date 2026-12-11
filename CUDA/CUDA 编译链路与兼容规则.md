CUDA C++ 源码要经过两层翻译才变成 GPU 执行的指令：

```
CUDA C++ (.cu)
    ↓  nvcc 前端
PTX (.ptx)                虚拟指令集，文本形式，跨架构
    ↓  ptxas
SASS (.cubin)             真实硬件指令，二进制，绑定具体架构
    ↓
GPU 硬件执行
```

| 层级 | 例子 | 特点 |
|---|---|---|
| CUDA C++ | `c[i] = a[i] + b[i];`、`wmma::mma_sync(acc, a, b, acc);` | 高级语言，可读，可移植 |
| PTX | `add.f32 %f1, %f2, %f3;`、`wgmma.mma_async...` | 虚拟指令集，NVIDIA 保证向后兼容 |
| SASS | `FFMA R1, R2, R3, R4;`、`HGMMA.64x128x16.F32` | 真实硬件指令，每代架构不同，NVIDIA 不公开完整文档 |
| cubin | 二进制文件 | SASS 汇编后的产物 |

与 CPU 工具链的对照：

| GPU | CPU |
|---|---|
| CUDA C++ | C 代码 |
| PTX | LLVM IR（虚拟中间表示） |
| SASS | x86 汇编 |
| cubin | .o 目标文件 |
| sm_89 / sm_90 | x86 / ARM 架构 |

## PTX与SASS
同一条 PTX 指令在不同架构上编译成不同的 SASS 序列。
PTX 是虚拟的中间层，SASS 才绑定硬件；SASS 与 cubin 之间才是一一对应。

整数乘法 `mul.lo.u32` 在 Kepler 上编译为 IMAD，在 Maxwell 上编译为 3 条 XMAD 指令组合，在 Turing 上又变回 IMAD。加法 `add.f32` 在 sm_80 与 sm_89 上的 SASS 助记符接近但编码不同。

#### 分层设计的原因
GPU 架构迭代快，Kepler、Maxwell、Pascal、Volta、Ampere、Hopper、Blackwell 每一代的 SASS 指令集、寄存器数量、指令编码都不同。有 PTX 这层抽象，旧程序的 PTX 可以在新卡上由驱动 JIT 编译成新 SASS，十年前编译的程序仍能在 Blackwell 上运行。

## compute_90 与 sm_90 的关系

compute_90 是虚拟架构（Virtual Architecture），sm_90 是真实架构（Real Architecture），编号相同但处于编译流程的不同阶段。

| | compute_90 | sm_90 |
|---|---|---|
| 产物 | PTX | SASS / cubin |
| 作用阶段 | 编译第一阶段 | 编译第二阶段或运行期 |
| 对应硬件 | 不对应真实 GPU | H100 等真实硬件 |
| 兼容性 | 可被 JIT 编译到更高架构 | 只能在同主版本、次版本不低于它的 GPU 上运行 |

`compute_90` 声明代码需要 CC 9.0 级别的 PTX 指令集，`sm_90` 指定生成 CC 9.0 硬件的 SASS。命令 `-arch=sm_90` 是 `-arch=compute_90 -code=sm_90` 的简写，同时生成 PTX 与 SASS。

## 架构对照表

| CC | __CUDA_ARCH__ | 架构 | 代表显卡 | 发布 |
|---|---|---|---|---|
| 5.0 | 500 | Maxwell | GTX 750、GTX 980 | 2014 |
| 6.0/6.1 | 600/610 | Pascal | P100、GTX 1080 | 2016 |
| 7.0 | 700 | Volta | V100（第一代 Tensor Core） | 2017 |
| 7.5 | 750 | Turing | RTX 2080、T4 | 2018 |
| 8.0 | 800 | Ampere | A100 | 2020 |
| 8.6 | 860 | Ampere | RTX 3090 / 3080 / 3060 | 2020-21 |
| 8.9 | 890 | Ada Lovelace | RTX 4090 / 4060 / L40 | 2022-23 |
| 9.0 | 900 | Hopper | H100 / H200 | 2022-23 |
| 10.0/10.3 | 1000/1030 | Blackwell | B200 / GB200 | 2024-25 |
| 12.0 | 1200 | Blackwell（消费级） | RTX 5090 / 5080 | 2025 |

数据中心的卡与消费级的卡次版本号独立编号：Ampere 数据中心是 8.0（A100），消费级是 8.6（RTX 30 系）；Blackwell 数据中心是 10.0（B200），消费级是 12.0（RTX 50 系）。判断「谁新谁强」时不能只比数字大小。

## 二进制兼容规则
兼容性分两种形式，规则不同（NVIDIA 官方文档原文见 CUDA C++ Programming Guide）：

| 代码形式 | 兼容范围 |
|---|---|
| SASS（cubin） | 同主版本内次版本向上：sm_80 的 SASS 能在 8.6、8.9 上运行，不能在 9.0 上运行 |
| PTX | 跨主版本向上：compute_80 的 PTX 能在 8.x、9.x、10.x、12.x 上运行（驱动 JIT 编译） |

方向只有向上：为高版本编译的代码不能在低版本硬件上运行。

#### 编译策略
```shell
# fatbinary：打包多套 SASS + 一份 PTX 兜底
nvcc -gencode arch=compute_80,code=sm_80 \
     -gencode arch=compute_89,code=sm_89 \
     -gencode arch=compute_90,code=sm_90 \
     -gencode arch=compute_90,code=compute_90 \
```

## 跨架构代码与架构分支
不同层级的代码，架构分支的责任归属不同：

| 写法 | 分支位置 | 说明 |
|---|---|---|
| 纯 CUDA C++ | SASS 层（ptxas 编译时） | 源码不改，编译器按架构生成不同机器码 |
| wmma、cuda::memcpy_async 等头文件 API | CUDA C++ 层（__CUDA_ARCH__ 宏） | NVIDIA 在头文件内分支 |
| 内联 PTX | 程序员自己负责 | 编译器不降级，写错直接编译失败 |
| 库调用（cuBLAS / CUTLASS） | 运行时 dispatch | 库内预编译多套 SASS，运行时按架构选择 |

手写跨架构代码的标准结构：

```cpp
__global__ void gemm(...) {
#if __CUDA_ARCH__ >= 900
    gemm_hopper(...);      // TMA + wgmma
#elif __CUDA_ARCH__ >= 800
    gemm_ampere(...);      // cp.async + mma.sync，4060（890）走这里
#else
    gemm_naive(...);
#endif
}
```

CUTLASS 同时使用三层机制：模板参数按 Arch 标签特化（编译期）、__CUDA_ARCH__ 宏在最内层兜底（预处理期）、运行时按 device 属性 dispatch。

## a / f 后缀与兼容性断裂
NVIDIA 从 Hopper 开始把 target 分为三档：

| Target | 含义 | 兼容性 |
|---|---|---|
| sm_90 | 通用基线 | 向前兼容，但用不了高级特性 |
| sm_90f | 家族专属（CUDA 12.9 引入） | 同家族内兼容 |
| sm_90a | 架构专属 | 性能拉满，无跨代兼容 |

wgmma 需要 sm_90a，tcgen05 需要 sm_100a。打到峰值吞吐所需的指令被限定在 sm_XXa target 上，这些指令明确不承诺跨代兼容。兼容性与性能从 Hopper 一代开始对立。