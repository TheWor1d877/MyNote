Fluid 的核心定位是：**面向 Kubernetes 的数据集管理与缓存编排框架。**

它将底层的各种存储使用CRD抽象成标准的Dataset资源，让 Kubernetes 调度器能感知节点的缓存数据情况，从而将计算Pod调度到有缓存的地方

![[Attachments/fluid-architecture.svg]]

1. K8s 要创建 Pod，但不知道放哪个节点。
2. Fluid 的 Webhook 拦截这个 Pod，给它注入一条“数据亲和性”规则（preferredDuringSchedulingIgnoredDuringExecution）
3. 规则内容：优先调度到“有该 Dataset 缓存 Worker Pod 的节点”。
4. K8s 调度器读到这条规则后，就把 Pod 放到有缓存的节点上。

所以 Fluid 告诉 K8s 的是 “哪些节点有缓存 Worker”，而不是“哪个数据块在哪个节点”。数据块的具体位置，是 JuiceFS 客户端在运行时自己通过一致性哈希去找的。

## 整体架构：Dataset、Runtime、Controller
Dataset：描述需要管理的数据集。
Runtime：提供数据访问和缓存能力的底层运行环境。
Controller：负责协调 Dataset、Runtime 与 Kubernetes 集群资源。

#### dataset
Dataset 描述的是数据集资源及其管理状态，它本身承担数据集的声明和管理职责。实际的数据访问由关联的 Runtime 提供。

在传统 Kubernetes 中，Pod、Deployment、Service 等资源描述计算工作负载及其运行环境。
Fluid 引入 Dataset，将数据集也纳入 Kubernetes 的资源管理体系。

```text
Dataset: imagenet
数据来源：
  Object Storage
数据访问：
  /datasets/imagenet
缓存需求：
  由对应 Runtime 提供
```

#### runtime
Runtime 是 Fluid 最重要的架构扩展点之一。它负责提供实际的数据访问和缓存能力，Fluid 负责统一管理这些 Runtime 对应的数据集和 Kubernetes 资源。

Fluid 可以对接不同的底层数据系统，例如：
- Alluxio Runtime
- JuiceFS Runtime

 ![[Attachments/fluid-runtime-cache-mechanism.svg]]


#### controller
Controller 是 Fluid 的控制协调核心。

它采用 Kubernetes Controller 的典型工作模式：
**观察当前状态 → 对比期望状态 → 执行协调操作 → 持续观察。**

## DataSet的声明周期
假设我们要使用一个 ImageNet 训练数据集，数据存储在对象存储中，希望通过 Fluid 提供缓存服务。

整个生命周期可以分为几个阶段：

1. **创建 Dataset**
    用户向 Kubernetes 提交 Dataset，描述数据来源和相关配置。
2. **Controller 识别并协调**
    Fluid Controller 观察到 Dataset，确定关联的 Runtime，将Runtime 对应的 Master、Worker 等组件在 Kubernetes 集群中运行
3. **数据准备**
    根据Dataset，Runtime 准备好相应缓存资源。
4. **工作负载使用 Dataset**
    训练 Pod 挂载或使用 Dataset 提供的数据访问路径，开始读取训练数据。
5. **生命周期管理**
    Controller 持续协调 Dataset 和 Runtime 状态，处理工作负载变化、缓存资源变化及数据集删除等操作。

## Fluid缓存管理
Fluid 能够通过 Runtime 管理缓存节点及其缓存容量。
- 多个 Worker 分布在不同节点上，共同提供数据缓存能力
- Fluid 将 Dataset 与 Runtime 关联起来，使缓存资源能够对应到具体的数据集。
- 不同的Runtime可以采用不同的数据加载策略
	- 缓存预热（Data Warm-up）：在计算任务启动前，提前将指定数据加载到缓存。
	- 按需加载（Lazy Loading）：计算任务访问数据时，再从底层存储读取并缓存。
	- 缓存复用：多个计算任务可以复用已有缓存数据。

#### Cache-aware Scheduling(缓存感知调度)
传统 Kubernetes 调度器主要考虑：
- CPU 是否充足。
- 内存是否充足。
- Pod 的资源请求与节点约束。
- 节点是否满足其他调度条件。

Fluid 在此基础上引入数据位置感知能力，当训练 Pod 需要使用 ImageNet 时，Fluid 可以将缓存分布信息提供给 Kubernetes 调度体系，使调度过程优先考虑缓存数据较丰富的节点。

![[Attachments/Pasted image 20261223110612.png]]