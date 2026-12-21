PyTorch 是一个面向张量计算的深度学习框架，同时也是一套连接 Python、C++、CPU 和 GPU 的计算执行系统。

内部架构分层：
```mermaid
flowchart TD
    %% 定义样式
    classDef layerBlue fill:#0b1528,stroke:#1e293b,stroke-width:1px,color:#e2e8f0,rx:6px,ry:6px;
    classDef layerGreen fill:#061a14,stroke:#1e293b,stroke-width:1px,color:#e2e8f0,rx:6px,ry:6px;
    classDef layerBrown fill:#1c1408,stroke:#1e293b,stroke-width:1px,color:#e2e8f0,rx:6px,ry:6px;
    classDef layerPurple fill:#140b24,stroke:#1e293b,stroke-width:1px,color:#e2e8f0,rx:6px,ry:6px;
    classDef backendBox fill:#2d2d2d,stroke:#4a4a4a,stroke-width:1px,color:#ffffff,rx:6px,ry:6px;

    subgraph S1 ["① Python Frontend: 用户接口层"]
        A1["torch • torch.nn • torch.optim • torch.autograd<br/>提供 Tensor 操作、模型定义、优化器和自动微分接口。"]
    end

    subgraph S2 ["② Tensor: 数据抽象层"]
        A2["Tensor • TensorImpl • Storage<br/>表示张量的数据、元信息和底层存储。"]
    end

    subgraph S3 ["③ ATen: 算子基础层"]
        A3["ATen Operator • Tensor Operations<br/>提供加法、矩阵乘法、卷积等基础张量运算。"]
    end

    subgraph S4 ["④ & ⑤ 分发与自动微分层"]
        direction LR
        subgraph S4_1 ["④ Dispatcher"]
            A4["DispatchKey • DispatchKeySet<br/>决定算子具体进入哪条执行路径。"]
        end
        subgraph S4_2 ["⑤ Autograd"]
            A5["Graph • Node • Backward<br/>记录计算历史，组织梯度计算。"]
        end
    end

    subgraph S5 ["⑥ Backend: 底层执行层"]
        direction LR
        B1["<b>CPU Backend</b><br/>CPU Kernel"]
        B2["<b>CUDA Backend</b><br/>CUDA Kernel / GPU Libraries"]
    end

    subgraph S6 ["硬件与运行环境"]
        A6["CUDA Runtime • GPU Driver • NVIDIA GPU"]
    end

    %% 连接关系
    S1 --> S2
    S2 --> S3
    S3 --> S4_1
    S3 --> S4_2
    S4_1 --> S5
    S4_2 --> S5
    S5 --> S6

    %% 应用样式
    class S1 layerBlue;
    class S2,S3,S6 layerGreen;
    class S4_1,S4_2 layerBrown;
    class S5 layerPurple;
    class B1,B2 backendBox;
```

## Tensor 数据模型与内存布局
- **逻辑维度（Logical View）**：Shape、Stride、Dtype、Device。
- **物理维度（Physical Representation）**：Storage、内存布局、数据地址

PyTorch Tensor 是一个多维数组抽象，由底层数据存储和描述数据的元信息共同构成。
从数学角度看，是一个矩阵。
从系统角度看，包含以下信息：

| 属性      | 含义           |
| ------- | ------------ |
| Shape   | 每个维度的长度      |
| Stride  | 相邻维度元素的地址步长  |
| Dtype   | 元素的数据类型      |
| Device  | 数据所在的计算设备    |
| Storage | 底层数据存储       |
| Layout  | Tensor 的布局类型 |

#### View、Transpose、Contiguous 的关系

| 操作           | Shape  | Storage  | 典型内存表现     |
| ------------ | ------ | -------- | ---------- |
| 原始 Tensor    | 原始形状   | 原始存储     | 连续         |
| view()       | 改变     | 共享       | 依赖原始布局与新形状 |
| transpose()  | 交换维度   | 共享       | 通常产生非连续布局  |
| contiguous() | 保持逻辑形状 | 视情况复用或新建 | 符合目标连续格式   |

## Eager Execution
Eager Execution 是 PyTorch 的即时执行模式：当 Python 程序调用 Tensor 运算时，PyTorch 直接执行对应的算子调用，并根据运行条件进行调度。

```python
x = torch.randn(1024, 1024, device="cuda")
y = torch.randn(1024, 1024, device="cuda")

z = x @ y
```
在 Eager 模式下：
1. Python 执行创建 Tensor 的语句。
2. Python 执行矩阵乘法调用。
3. PyTorch 进入底层算子执行路径。
4. CUDA Backend 提交 GPU 工作。
5. 后续 Python 代码继续执行。

与静态计算图的区别：
![[Attachments/Pasted image 20261221104028.png]]

