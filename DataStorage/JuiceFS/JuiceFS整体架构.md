JuiceFS 的核心架构可以概括为三层：
- **Client（客户端）**：向应用提供文件系统接口，处理文件操作，并协调元数据与文件数据的访问。
- **Metadata Engine（元数据引擎）**：管理文件系统的命名空间、文件属性以及文件数据的组织信息。
- **Object Storage（对象存储）**：持久化保存文件的实际内容。

## Client
Client 是 JuiceFS 的核心组件，负责实现文件系统语义。
应用调用 `open()`、`read()`、`write()` 等文件操作时，Client 接收这些请求并执行对应逻辑。

#### Client提供文件系统接口
```text
应用程序
    |
    | open("/mnt/jfs/train/data.bin")
    v
Linux VFS
    |
    v
FUSE
    |
    v
JuiceFS Client
```

#### Client处理元数据操作
例如：
- 查询目录内容。
- 根据文件路径查找文件。
- 创建文件。
- 修改文件属性。
- 重命名文件。

这些操作需要 Client 与 Metadata Engine 协作。

#### Client协调文件读写
例如读取一个文件时，Client 首先通过元数据获取文件的数据组织信息，再根据这些信息读取对应的文件内容。
写入时，Client 负责组织写入过程，并协调元数据更新与数据持久化。
因此，Client 可以理解为 JuiceFS 的文件系统实现层，也是连接应用、元数据引擎和对象存储的桥梁

## Metadata Engine
Metadata Engine 负责维护 JuiceFS 文件系统的逻辑结构。

|元数据|作用|
|---|---|
|inode|标识文件或目录|
|文件名与目录关系|组织文件系统命名空间|
|文件属性|记录权限、大小、时间戳等|
|文件数据布局|记录文件内容对应的数据组织信息|
JuiceFS 支持使用不同的元数据存储后端，例如 Redis、MySQL、TiKV 等。具体使用哪一种，取决于部署方案和版本支持。

Metadata Engine 管理的是文件系统的逻辑视图。
它记录文件在哪里、属于哪个目录、具有什么属性，以及文件内容如何组织。

## Object Storage
Object Storage 负责存储文件的实际数据。对象存储中保存的是 JuiceFS 组织后的数据对象。
对于应用来说，它看到的是一个完整文件；对于底层对象存储来说，保存的是 JuiceFS 管理的数据对象。

## 技术方案与架构选型
|方案|架构定位|应用如何访问数据|
|---|---|---|
|对象存储直读|数据存储服务|通过 S3 API 等接口访问 Object|
|JuiceFS|分布式文件系统|通过 POSIX 文件接口访问文件|
|Alluxio|分布式数据访问与缓存层|通过 Alluxio Client 访问数据|