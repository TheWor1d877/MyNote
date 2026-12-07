### 模块一：微架构深度解析与对比

**目标：** 掌握 NVIDIA 与华为昇腾的核心硬件设计哲学，理解“计算”与“存储”的物理形态。

#### 1. NVIDIA 架构演进 (Ampere $\rightarrow$ Hopper $\rightarrow$ Blackwell)

- **SM 结构演进：**
    - **Ampere (A100)：** 学习 3rd Gen Tensor Core 架构，理解 TF32 精度与 MIG (Multi-Instance GPU) 技术。
    - **Hopper (H100/H200)：** 重点掌握 **Warp Specialization**（生产者/消费者模型）与 **TMA** (Tensor Memory Accelerator) 硬件加速机制。
    - **Blackwell (B200)：** 关注 5th Gen Tensor Core 对低精度（FP4/FP6）的支持及双 Die 封装带来的互联变化。
- **关键特性：**
    - **WGMMA (Warp Group Matrix Multiply-Accumulate)：** 理解 Hopper 架构下异步矩阵乘指令如何提升吞吐。
    - **Transformer Engine：** 研究动态混合精度（FP8/FP16）如何自动平衡性能与数值稳定性。

#### 2. 华为昇腾 Da Vinci 架构

- **AI Core 内部拆解：**
    - **计算单元三驾马车：** **Cube** (矩阵计算，核心算力来源)、**Vector** (向量计算，激活函数等)、**Scalar** (标量计算，控制流与地址计算)。
    - **存储层次：** 深入理解 **Unified Buffer** (片上统一缓存)、L0A/L0B/L0C (Cube 专用缓存) 与 L1/L2 Buffer 的关系。
- **数据搬运机制：**
    - **MTE (Memory Transfer Engine)：** 学习 MTE1/MTE2/MTE3 在不同层级（Global Memory $\leftrightarrow$ L1 $\leftrightarrow$ L0）的数据搬运职责。
    - **FixPipe：** 理解数据格式转换与后处理（如 Bias 加、激活函数）的流水线机制。

#### 3. 跨架构横向对比

- **计算模型：** NVIDIA SIMT (单指令多线程) vs 昇腾 DSA (领域专用架构) + SIMD。
- **存储策略：** NVIDIA Shared Memory (显式管理) vs 昇腾 Unified Buffer (硬件管理/软件辅助)。
- **同步机制：** NVIDIA Barrier/Async Copy vs 昇腾 Pipe Barrier (流水线同步)。


### 模块三：内存层级与数据流优化

**目标：** 掌握“数据搬运”的艺术，解决“算力空转”问题。

#### 1. 数据搬运效率对比

- **加载模式演进：**
    - **普通加载：** 同步阻塞，效率低。
    - **异步加载 (Async Copy)：** 计算与搬运重叠。
    - **Double Buffering (双缓冲)：** 隐藏内存延迟的关键技术。
    - **TMA (Hopper 特性)：** 硬件描述符驱动的 Tensor 搬运，释放寄存器压力。
- **昇腾搬运机制：** 研究 Data Mover 指令集与 Local Memory 的交互。

#### 2. 访存优化实战

- **内存访问模式：** 连续访问 (Coalesced) vs 跨步访问 (Strided)。
- **Bank Conflict：** 共享内存冲突原理及 **Padding** (填充) 消除策略。
- **向量化：** 利用 Vector Load/Store 指令提升带宽利用率。

---

### 模块四：实战项目清单 (Practice)

**目标：** 通过动手实践验证理论，形成可展示的工程能力。

#### 实践 E1：微架构资源图谱绘制

- **任务：** 绘制 A100 (SM)、H100 (SM with TMA) 与 昇腾 910 (AI Core) 的资源结构图。
- **产出：** 一张对比图，清晰标注计算单元、缓存层级（L1/L2/Shared/Unified Buffer）及数据流向。

#### 实践 E2：GEMM 性能调优全流程

- **任务：** 编写一个 Matrix Multiplication Kernel。
- **步骤：**
    1. **Baseline：** 朴素实现。
    2. **优化：** 引入 Tiling、Shared Memory 缓存、向量化加载。
    3. **进阶：** 尝试 Double Buffering 或 Tensor Core (WMMA/MMA) 指令。
    4. **昇腾版：** 使用 CANN/Ascend C 编写 Cube 算子。
- **产出：** 性能报告，包含不同 Block Size、数据类型 (FP16/FP32/INT8) 下的 TFLOPS 对比。

#### 实践 E3：访存带宽 Benchmark

- **任务：** 测试不同访存模式下的有效带宽。
- **测试项：**
    - 连续 vs 跨步 (Stride=2, 4, 16...)。
    - 有无 Bank Conflict 的对比。
    - 对齐 vs 非对齐内存访问。
- **产出：** 带宽-延迟曲线图，量化“坏”访存模式的性能惩罚。

