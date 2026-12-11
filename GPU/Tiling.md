将一个大型计算任务拆分为多个较小的子任务，使每个子任务能够在有限的片上存储资源中完成更多计算。


$$C=A\times B$$ 
每个 Thread Block 负责计算输出矩阵 C 中的一块区域，称为 Output Tile。

## Tiling 的层级
- **Block-level Tiling**：一个 Block 负责 C 的一个输出 Tile。   
- **Warp-level Tiling**：一个 Warp 负责输出 Tile 中的一部分。
- **Thread-level Tiling**：一个 Thread 负责一个或多个输出元素。

## Shared Memory 与数据复用
矩阵乘法中，一个输出元素需要：

$$C[i][j]=\sum_k A[i][k]\times B[k][j]$$

同一行 A 和同一列 B 会被多个输出元素重复使用。
因此，可以先将当前计算需要的 A、B 子块从 Global Memory 加载到 Shared Memory，再由 Block 内的多个线程共享读取。
这样可以减少重复的 Global Memory 访问，提高数据复用率。

## 不同加载方式对比
假设 A、B 都是 4×4 矩阵。

|加载方式|实现思路|特点|
|---|---|---|
|一次性加载|将整个 A、B 加载到 Shared Memory|减少分批加载，但占用大量 Shared Memory|
|分 Tile 加载|每次加载一部分 A、B，计算后加载下一部分|控制资源占用，适合大型矩阵|
|分 Tile + Double Buffering|使用两组缓冲区，交替加载和计算|可以重叠数据加载与计算|

例如，K 维度长度为 4，Tile K 大小为 2，则需要分两轮加载：
- 第一轮：处理 K=0、1。
- 第二轮：处理 K=2、3。
**注意：** 分 Tile 加载不是矩阵乘法的数学要求，而是受 Shared Memory 容量、资源占用和并行度等因素影响的硬件优化策略。

## 完整视频演示
![[Attachments/gemm_tiling_1080p.mp4]] 
