## device视角下访存路径
```mermaid
flowchart TD
    REG["<b>Register（寄存器）</b><br/>线程私有 · 容量小 · 延迟低"]
    SM["<b>Shared Memory</b><br/>Block 内共享"]
    L1["<b>L1 Cache</b><br/>SM 附近的缓存"]
    L2["<b>L2 Cache</b><br/>通常由多个 SM 共享"]
    GM["<b>Global Memory（HBM / GDDR）</b><br/>容量大 · 显存带宽高 · 延迟较高"]
    HM["<b>Host Memory（CPU 内存）</b><br/>通常通过 PCIe / NVLink 等互连访问"]

    REG --> SM
    REG --> L1
    SM --> L2
    L1 --> L2
    L2 --> GM
    GM --> HM

    classDef regCls fill:#2f6bf0,stroke:#2f6bf0,color:#fff;
    classDef smCls fill:#12a594,stroke:#12a594,color:#fff;
    classDef l2Cls fill:#8b3df0,stroke:#8b3df0,color:#fff;
    classDef gmCls fill:#c2620a,stroke:#c2620a,color:#fff;
    classDef hmCls fill:#2b2b2b,stroke:#444,color:#fff;

    class REG regCls;
    class SM,L1 smCls;
    class L2 l2Cls;
    class GM gmCls;
    class HM hmCls;
```
#### 层级表与跳变

| 层级            | 作用域       | A100 容量                     | 延迟量级        | 带宽量级        |
| ------------- | --------- | --------------------------- | ----------- | ----------- |
| 寄存器           | 线程私有      | 256 KB / SM（65536 × 32-bit） | ~1 周期       | 最高，不经过片上网络  |
| Shared Memory | Block 内共享 | 最多 164 KB / SM              | ~20 周期      | ~19 TB/s    |
| L1            | SM 私有缓存   | 与 Shared 共享 192 KB 池        | ~30 周期      | ~19 TB/s    |
| L2            | 全 GPU 共享  | 40 MB                       | ~150–200 周期 | ~4–5 TB/s   |
| HBM           | 全 GPU 共享  | 40–80 GB                    | ~400–600 周期 | ~1.5–2 TB/s |

HBM延迟是寄存器延迟的几百倍。如果CUDA Core每次访存都直接等HBM，算力利用率会低到个位数。
GPU在SM上驻留足够多的warp，让某个warp等HBM时调度器能切换到其他就绪warp。这就把存储层级和资源约束连在了一起。

## 寄存器管理
寄存器使用量越大，可能同时驻留在 SM 上的 Block 越少。这就是 Register Pressure（寄存器压力） 对 Occupancy 的影响。

```C++
__global__ void kernel(float* A, float* B) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;

    float x = A[idx];
    float y = x * 2.0f;
    float z = y + 1.0f;

    B[idx] = z;
}
```
编译器可能将 idx、x、y、z 分配到寄存器中。
但注意：并不是每个变量都必然对应一个独立寄存器。编译器可以进行寄存器复用、常量折叠和死代码消除

#### Spill
当编译器无法将所有需要长期存活的变量放进可用寄存器时，可能发生 Register Spill（寄存器溢出）。

部分数据会被放到 Local Memory(HBM显存空间中)。


## Shared Memory 和 L1 Cache 
GPU 的片上 SRAM 资源有限。设计者需要在以下两种用途之间分配资源：
- Shared Memory：程序员显式管理，适合Block内线程间数据共享。
- L1 Cache：硬件自动管理，缓存 Global Memory 的数据。

Global Memory 容量大，但访问延迟较高。Shared Memory 位于 SM 内，能够让同一个 Block 中的线程共享数据，适合暂存即将参与矩阵计算的操作数。