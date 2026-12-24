JuiceFS 负责文件系统与数据访问，Fluid 负责数据集管理、缓存编排和调度协同，Kubernetes 负责容器与计算资源管理。三者处于不同层次，组合后形成完整的数据基础设施

## 场景：AI训练集群
- 数据集存储在 S3 或 OSS。
- 多个训练 Pod 分布在不同 Kubernetes 节点。
- 训练任务通过文件系统接口读取数据。
- 希望将热点数据缓存到集群节点，供训练任务使用。

JuiceFS 提供文件系统抽象。它将对象存储中的数据组织成文件和目录，让应用通过 POSIX 接口访问。
Fluid 提供数据集抽象、Runtime 生命周期管理和缓存感知调度能力。
两者组合后，JuiceFS 负责数据访问底座，Fluid 负责 Kubernetes 层的数据编排。

|能力|JuiceFS|Fluid|
|---|---|---|
|文件系统接口|负责|—|
|文件元数据管理|负责|—|
|文件数据读写|负责|—|
|数据集抽象|提供底层存储能力|负责|
|Runtime 生命周期|提供数据服务组件|负责|
|缓存资源编排|提供缓存相关能力|负责|
|Kubernetes 调度协同|提供数据服务所需信息|负责|

#### 二者各自的缓存
JuiceFS 自己具备客户端缓存和缓存组等机制。
Fluid 能够在 Kubernetes 层面管理对应的缓存 Runtime 和数据集资源。

## 对象存储 -> 缓存节点 -> 训练 Pod 的完整数据流
```mermaid
flowchart TB
    subgraph K8S["Kubernetes Cluster"]
        FC["Fluid Controller"] --> DS["Dataset imagenet"]
        FC --> JFR["JuiceFS Runtime<br/>Cache Worker A / B"]
        JFR --> TP["Training Pod<br/>PyTorch → 文件接口 → JuiceFS Client"]
    end
    TP --> ME["Metadata Engine"]
    TP --> OS["Object Storage S3/OSS"]
```
1. **Fluid** 根据 Dataset 创建并管理 JuiceFS Runtime，部署 Worker 和 FUSE Client，准备缓存与数据访问环境。
2. **Kubernetes** 将 Dataset 挂载到训练 Pod，并结合缓存分布辅助调度。
3. **PyTorch** 通过文件接口读取数据，JuiceFS Client 查询 Metadata Engine，获取文件的数据布局。
4. **JuiceFS Client** 从 Worker 缓存或底层对象存储读取数据，返回给训练 Pod。
5. **PyTorch** 对数据进行预处理、组 Batch，最终送入 GPU 训练。

