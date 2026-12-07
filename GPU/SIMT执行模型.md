GPU有两套独立的层级
硬件层级：GPU → GPC → TPC → SM → Partition
执行层级：Grid → Block → Warp → Thread

```mermaid
flowchart LR
    G["Grid"] --> B["Block"] --> W["Warp"] --> T["Thread"]

    G ==> H1["整个 GPU<br/>（Block 分发到各 SM）"]
    B ==> H2["一个 SM<br/>（Block 不跨 SM）"]
    W ==> H3["SM 内的一个 Partition<br/>（由该分区的 Scheduler 管理）"]
    T ==> H4["执行单元上的一个 lane"]

    subgraph EXEC["执行层级"]
        direction LR
        G
        B
        W
        T
    end

    subgraph HW["硬件层级"]
        direction LR
        H1
        H2
        H3
        H4
    end

    EXEC ~~~ HW
```

Block 是资源分配和驻留管理单位：一个 Block 被分配到某个 SM 后，才能开始执行。
Warp 是调度单位：Block 内的线程被划分成 Warp，由 Warp Scheduler 调度执行

## 一次kernel启动
#### 一次kernel启动的层级
一次 kernel 启动对应一个 Grid，Grid 由多个 Block 组成，GPU 的全局工作分发单元把 Grid 中的 Block 逐个分配给 SM。
一个 SM 能同时放多少个 Block，不取决于 Block 总数，而取决于每个 Block 占用的资源数量，比如寄存器、共享内存、线程数等，资源够就多放几个，不够就少放。
这里有两个关键约束：一个 Block 只能落在一个 SM 上，不能跨 SM 分布；但一个 SM 可以同时承载多个 Block，只要资源允许。

#### 一次kernel启动的调度
Block 落到 SM 后会被拆成若干 Warp，每个 Warp 固定 32 个线程，Warp 是 SM 调度的最小单位
Warp 被分配到 SM 的某一个 Partition，由该 Partition 的 Warp Scheduler 管理，一个 Warp 一旦分配到某个 Partition，就不会在两个 Scheduler 之间迁移
Scheduler 每个时钟周期从自己管理的就绪 Warp 中选一个，发射一条指令

Occupancy 本质上就是这个 Warp 池里有多少 Warp 可供 Scheduler 挑选：池子越大，某个 Warp 等内存而停住时，Scheduler 越有可能从池子里挑别的就绪 Warp 来填上空隙
Warp 池越大，Scheduler 可挑选的就绪 Warp 越多，单个 Warp 的等待越容易被其他 Warp 掩盖，指令发射空隙越少，延迟隐藏能力越强。

## Thread Block Cluster
如果两个 Block 被分配到不同的 SM，它们能否直接进行高效的数据交换和协作？答案是否定的。两个 SM 各自拥有独立的 Shared Memory，一个 Block 无法直接把另一个 Block 的 Shared Memory 当作本地 Shared Memory 使用，这会显著增加跨 Block 数据交换的复杂性。

为解决这一问题，Thread Block Cluster 将多个 Block 组织成一个协作组，并引入 Distributed Shared Memory（DSM），使 Cluster 内的 Block 能够访问彼此的 Shared Memory，从而在硬件层面支持跨 SM 的协作。

需要强调的是，DSM 并不是新开辟的一块独立物理内存，而是 Cluster 内多个 SM 的 Shared Memory 通过硬件互连形成的分布式访问机制。
```mermaid
flowchart TD
    subgraph Cluster [Thread Block Cluster]
        direction TB
        
        subgraph Block0 [Block 0]
            SM0[SM 0] --> Mem0[(Local Shared Memory)]
        end
        
        subgraph Block1 [Block 1]
            SM1[SM 1] --> Mem1[(Local Shared Memory)]
        end
        
        subgraph Block2 [Block 2]
            SM2[SM 2] --> Mem2[(Local Shared Memory)]
        end
        
        subgraph Block3 [Block 3]
            SM3[SM 3] --> Mem3[(Local Shared Memory)]
        end
    end

    %% DSM 抽象层
    DSM(((Distributed Shared Memory\n硬件互连形成分布式访问))) 
    
    %% 将各个本地内存连接到 DSM 抽象层
    Mem0 <--> DSM
    Mem1 <--> DSM
    Mem2 <--> DSM
    Mem3 <--> DSM

    classDef default fill:#1e1e1e,stroke:#555,color:#fff;
    classDef dsm fill:#0d2412,stroke:#20a84b,stroke-width:2px,color:#25c259;
    class DSM dsm;
```

但它不一定比 Global Memory 快多少，实际性能取决于访问路径、访问模式、同步开销和竞争情况

## Warp Divergence
正常情况下一个warp下的所有thread都执行同一条指令
但是如果指令流中有一个条件分支，但是warp中的thread对条件的判断结果不同，就会出现Divergence
```c
int a = data[tid];   // tid 是线程编号，每个线程不同
if (a > 0) {
    out[tid] = a * 2;
} else {
    out[tid] = 0;
}
```

#### 举例
假设Warp内16个线程满足条件，16个不满足。硬件不会让两条路径并行执行。它先让走路径A的16个线程执行，另外16个被屏蔽；路径A执行完后，再让走路径B的16个线程执行，前16个被屏蔽。有效吞吐在这个分支段降为一半。
```text
Warp 内 32 个线程：
Thread 0-15: 条件为真  ──→ 执行路径 A（Thread 16-31 屏蔽）
Thread 16-31: 条件为假 ──→ 执行路径 B（Thread 0-15 屏蔽）

时间轴：
[==== 路径 A 执行 ====][==== 路径 B 执行 ====]
← 只有 16 个线程活跃 →← 只有 16 个线程活跃 →
```

- 最坏情况
32个线程各走各的分支，Warp被串行执行32次。但实际中这种极端情况很少见，大多数分支发散的粒度小于32

## Independent Thread Scheduling
从 Volta（SM 7.0）开始，NVIDIA 引入独立线程调度机制。
主要变化：
- 每个 Thread 拥有独立的执行状态，包括程序计数器（PC）。
- 硬件可以更灵活地管理不同 Thread 的执行进度。
- 不再要求 Warp 内所有 Thread 始终保持严格锁步
能够独立跟踪每个 Thread 的执行进度，并更灵活地组织 SIMT 执行。

但是不能再随意假设 Warp 内所有 Thread 都会隐式同步。
CUDA 中需要正确使用：
__syncwarp()：Warp 级同步。
__syncthreads()：Block 级同步。

## Warp Stall 与 Scoreboard
Warp可能因为 RAW（Read After Write）数据相关导致warp stall
```C++
float a = x * y;
float b = a + z;
float c = b * w;
```

GPU 使用 Scoreboard 等依赖跟踪机制管理指令执行状态。
ScoreBoard检查寄存器的数据是否就绪，只有就绪了才能继续接下来的相关寄存器计算操作
Scoreboard 不负责计算数据，也不负责选择执行哪个 Warp。它主要参与依赖和操作数就绪状态管理。

- Warp Stall 的常见原因

|Stall 类型|含义|
|---|---|
|Long Scoreboard|等待较长延迟的访存操作|
|Short Scoreboard|等待其他较短延迟的操作数|
|Wait|等待前序指令或同步条件|
|Barrier|等待线程组同步|
|Math Pipe Throttle|计算管线资源受限|