让 GPU 的计算单元专心计算，把数据搬运交给专门的硬件

## 传统数据搬运方式
```c++
__shared__ float smem[256];

int tid = threadIdx.x;
smem[tid] = global_data[tid];
```
1. Thread 从 Global Memory 加载数据。
2. 数据经过寄存器。
3. Thread 再将数据写入 Shared Memory。


## Double Buffering：双缓冲
![[Attachments/Pasted image 20261207150030.png]]

双缓冲实际上就是生产者-消费者模型：
- Producer：Copy Engine，负责准备数据。
- Consumer：计算单元，负责消费数据。
    
两者需要协调：
1. Producer 写入 Buffer。
2. Producer 通知 Consumer 数据已经准备好。
3. Consumer 开始计算。
4. Consumer 计算结束，通知 Producer 可以复用 Buffer。

## Async Copy：异步数据搬运
发起 Global Memory → Shared Memory 的搬运后，线程可以继续做其他工作，不必立即等待数据完成。

例如，CUDA 中可以使用异步拷贝机制，让搬运与其他计算重叠。

但要注意：异步不代表数据立即可用。消费者仍然需要等待搬运完成。

##  GPU 同步
假设有两个 Buffer：
- Buffer A：正在被 GPU 计算。
- Buffer B：Copy Engine 正在写入。

如果 GPU 提前读取 Buffer B，就可能读到尚未搬运完成的数据。
反过来，如果 Copy Engine 提前覆盖 Buffer A，也可能破坏 GPU 正在使用的数据。
所以必须建立明确的执行顺序。

#### Barrier：屏障同步
Barrier 可以理解为一个同步点。
```text
Producer（数据搬运）
       |
       v
   写入 Buffer
       |
       v
  Signal Barrier
       |
       v
Consumer（GPU 计算）
       |
       v
   Wait Barrier
       |
       v
   开始计算
```

## Hopper TMA：更进一步的硬件搬运
TMA（Tensor Memory Accelerator）是 NVIDIA Hopper 架构引入的硬件数据搬运机制。
![[Attachments/Pasted image 20261207151809.png]]矩阵乘法中，需要从 Global Memory 搬运一个矩阵 Tile 到 Shared Memory。
传统方式需要多个线程计算地址、加载和存储。
TMA 可以根据预先配置的 Tensor Map Descriptor，描述数据维度、步长和布局，由硬件完成相应搬运。
