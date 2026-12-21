## 问题背景
传统路径下，SSD 数据先读入主机内存的 page cache，再由 CPU 拷贝到 GPU 显存。数据量大、并发高时，CPU 和主机内存带宽被搬运占满，GPU 反而等数据。

## GDS
GDS（GPUDirect Storage）的目标是：让存储设备通过 DMA 经 PCIe P2P 直接把数据写入 GPU 显存，绕过 CPU 和主机内存。

核心思想是控制与数据分离：
- **控制路径**：CPU 仍负责打开文件、发起 I/O 请求。
- **数据路径**：由 DMA 完成，不经过系统内存。

## 实现原理
地址暴露：GPU直接将显存的物理地址映射到PCle总线的BAR空间，让其他PCle设备都能看到这块显存

DMA重定向： nvidia-fs.ko内核驱动拦截I/O请求，把NVMe DMA请求的目标地址修改为GU在BAR空间中的物理地址

执行： MVme控制器的DMA引擎通过PCle P2P链路，直接将数据写入GPU显存，全程不经过CPU与内存

额外补充： 
O_DIRECT模式：文件必须以直接I/O方式打开，绕过操作系统的Page Cache，确保数据路径不经过系统内存

## 生效前提
- GPU支持：Ampere架构及以上的专业卡（A100、H100、RTX A6000、L40等）。RTX 4090/5090等消费级显卡官方不支持GDS——GeForce驱动未包含GDS所需的内核接口和DMA地址注册能力，即使硬件架构具备潜力，软件栈也被主动禁用
- 硬盘以及驱动支持：本地NVMe SSD或支持GDS的分布式存储（NVMe-oF、WekaFS、VAST等）
- 文件系统支持
- PCIe拓扑满足：GPU与NVMe最好位于同一PCIe Switch或Root Port下，跨Root Port或跨CPU Socket时性能会下降，直接路径也可能不可用

如果没有满足，GDS会静默降级，所以开 GDS 一定要验证，不能假设它生效

## 收益与边界
吞吐和延迟：大文件顺序读、checkpoint 读写等带宽敏感场景，有效吞吐提升，减少 GPU 等数据。

释放 CPU 和内存带宽：搬运负载从 CPU 卸下，CPU 可专注数据预处理、调度等。

GDS 只优化“存储→GPU”的搬运，不碰解码、变换、shuffle。如果瓶颈在 JPEG 解码或 CPU 预处理，GDS没有用

## 其他补充
- **GDS vs GPUDirect RDMA**：GDS 管本机存储到显存，走 PCIe P2P；GPUDirect RDMA 管网卡到显存，走网络。两者都绕开主机内存，但路径不同，且会争抢 PCIe 资源。
    
- **GDS vs 内存缓存**：GDS 优化搬运；内存缓存优化重复读取，适合数据集能装进内存、多 epoch 场景。
    
- **GDS vs 预取+流水线**：预取流水线优化“等待”，让数据准备与 GPU 计算重叠；DALI 等进一步把解码变换搬到 GPU。

#### 选择方法
如果瓶颈在：
- 读取搬运：数据量打，读盘慢，CPU被拷贝占慢 -> GDS
- 重复读取：数据集可入内存、多 epoch → 内存缓存。
- 瓶颈在“解码/变换”：JPEG 解码跟不上 → DALI/GPU 预处理/并行流水线。
- 瓶颈在“GPU 等数据”：I/O 与计算不重叠 → 预取+流水线。