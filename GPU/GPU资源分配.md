## 资源约束如何限制驻留warp数
SM能同时驻留多少warp，不是由warp数量本身决定的，而是由每个warp和每个Block消耗的资源决定的。
A100的SM有三个硬上限：64个warp、32个Block、65536个寄存器。实际驻留数要同时满足这三个硬上限

- 寄存器约束：每个线程使用的寄存器数按warp以256个为单位向上取整分配。
- Shared Memory约束：每个Block声明的Shared Memory大小直接限制了SM上能放几个Block。
- Block数约束：即使寄存器和Shared都很宽裕，SM最多也只能同时驻留32个Block

## Occupancy
定义：**一个 SM 上实际驻留的 Warp 数量，占该 SM 最大支持驻留 Warp 数量的比例。**

一个 SM 上驻留了很多 Warp，但是它们不一定都能立即执行
warp的三个状态：

| 概念            | 含义                              |
| ------------- | ------------------------------- |
| Active Warp   | 已经驻留在 SM 上的 Warp                |
| Eligible Warp | 当前满足执行条件、可以被 Scheduler 选择的 Warp |
| Issued Warp   | 已经被 Scheduler 选中并发射指令的 Warp     |

- **Theoretical Occupancy（理论占用率）**：根据线程、寄存器、Shared Memory 等资源限制，计算最多能驻留多少 Warp。
- **Achieved Occupancy（实际占用率）**：Kernel 执行期间，实际驻留 Warp 数量相对于 SM 最大 Warp 数量的比例。


**Occupancy 不等于计算单元利用率，也不等于 Warp 的实际执行效率。**
高 Occupancy 不代表计算单元一定高效工作，低 Occupancy 也不代表 Kernel 一定慢。
Occupancy 只是描述 SM 上并发驻留 Warp 的资源情况。

Occupancy 主要受到以下因素影响：
1. 每个 Thread 使用的寄存器数量。
2. 每个 Block 使用的 Shared Memory 数量。
3. 每个 Block 的线程数量。
4. SM 支持的最大 Thread 数量。
5. SM 支持的最大 Warp 数量。
6. SM 支持的最大 Block 数量。
其中，寄存器和 Shared Memory 是非常重要的资源约束。

## Latency Hiding
当一个 Warp 因为数据依赖或其他原因无法继续执行时，GPU 调度器可以切换到其他就绪 Warp 执行，从而让计算资源尽可能保持工作状态。
GPU 并不是消除了内存访问延迟，而是通过执行其他独立工作，让等待时间尽量不暴露在整体执行时间中。

