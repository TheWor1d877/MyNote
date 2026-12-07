## 资源约束如何限制驻留warp数
SM能同时驻留多少warp，不是由warp数量本身决定的，而是由每个warp和每个Block消耗的资源决定的。
A100的SM有三个硬上限：64个warp、32个Block、65536个寄存器。实际驻留数要同时满足这三个硬上限

- 寄存器约束：每个线程使用的寄存器数按warp以256个为单位向上取整分配。
- Shared Memory约束：每个Block声明的Shared Memory大小直接限制了SM上能放几个Block。
- Block数约束：即使寄存器和Shared都很宽裕，SM最多也只能同时驻留32个Block

## Occupancy
一个 SM 上驻留了很多 Warp，但是它们不一定都能立即执行

warp的三个状态：

| 概念            | 含义                              |
| ------------- | ------------------------------- |
| Active Warp   | 已经驻留在 SM 上的 Warp                |
| Eligible Warp | 当前满足执行条件、可以被 Scheduler 选择的 Warp |
| Issued Warp   | 已经被 Scheduler 选中并发射指令的 Warp     |

- **Theoretical Occupancy（理论占用率）**：根据线程、寄存器、Shared Memory 等资源限制，计算最多能驻留多少 Warp。
- **Achieved Occupancy（实际占用率）**：Kernel 执行期间，实际驻留 Warp 数量相对于 SM 最大 Warp 数量的比例。

