## Device Memory与Host Memory
Host Memory 就是 CPU 所使用的系统内存。这块内存通常由操作系统管理，CPU 可以通过虚拟地址访问。

Device Memory 是 GPU 的设备内存，通常就是我们说的显存。它代表 GPU 地址空间中的内存地址，可以用于 GPU Kernel 的数据访问。

Device Memory的特点：
- 由CUDA Runtime/Driver 管理分配
- GPU可以直接访问
- 普通独立 GPU 的 Device Memory 与 CPU 系统内存物理分离。

## Pageable Memory 与 Pinned Memory
Pageable Memory 就是普通的可分页系统内存，可以被换页、迁移或重新映射。物理页面不保证在整个传输期间保持固定。
Pageable Memory不是 CUDA DMA 传输最直接的 Host Memory 来源
DMA 通常需要稳定的物理内存页面和相应的 DMA 地址映射。

Pinned Memory 的核心特征：
相关物理页面在锁定期间不会被操作系统正常换出或迁移，从而可以建立适合 DMA 使用的映射。
可以支持真正有意义的异步 Host / Device 数据传输。
可以减少 Pageable Memory 传输时的内部暂存需求。通常具有更好的大块数据传输性能。

## UVA：统一虚拟地址空间
UVA（Unified Virtual Addressing，统一虚拟寻址）让 CPU 和 GPU 的相关内存地址处于统一的虚拟地址体系中。

它带来的主要好处是：
- CUDA 可以根据指针地址识别它属于哪类内存。
- Host 与 Device 指针的地址管理更加统一。
- 简化部分 Host/Device 内存交互和指针传递。

## Unified Memory：统一内存
Unified Memory（统一内存）提供了一种不同的内存管理模型：CPU 和 GPU 可以通过同一个 Managed Pointer 访问一块由 CUDA 管理的内存。
```C++
int* data = nullptr;

cudaMallocManaged(&data, size);
```

```mermaid
flowchart TD
    subgraph Box ["<b>Unified Memory 的逻辑视图</b>"]
        direction TB
        CPU["<b>CPU</b><br/>通过 Managed Pointer 访问"]
        MM["<b>Managed Memory</b><br/>CUDA 管理数据位置、迁移与访问"]
        GPU["<b>GPU</b><br/>Kernel 通过同一个指针访问"]

        CPU <-->|"⇅ 同一个逻辑内存分配"| MM
        MM <-->|"⇅"| GPU
    end

    %% 样式设置（还原原图深色配色）
    style Box fill:#0a0a0a,stroke:#333,stroke-width:1px,color:#fff
    style CPU fill:#0f192b,stroke:#1e293b,color:#fff
    style MM fill:#0b291a,stroke:#143d27,color:#fff
    style GPU fill:#1b112b,stroke:#2d1b45,color:#fff
```
####  Page Migration
在支持按需迁移的系统上，Unified Memory 可以根据 CPU/GPU 的访问情况迁移内存页
```C++
cudaMallocManaged(&data, size);
// CPU 写入
data[0] = 100;
// GPU Kernel 访问 data
kernel<<<grid, block>>>(data);
// 等待 GPU 完成
cudaDeviceSynchronize();
// CPU 再次读取
int x = data[0];
```

## cudaMemPrefetchAsync：提前预取
如果已经知道 GPU 接下来要访问某块 Managed Memory，可以提前请求迁移，减少运行时才发生缺页和迁移的开销
```C++
cudaMallocManaged(&data, size);

// 提前将数据预取到 GPU 0
cudaMemPrefetchAsync(
    data,
    size,
    0, //GPU,但是也可以将Managed Memory预取到CPU中
    stream
);

kernel<<<grid, block, 0, stream>>>(data);
```
由于预取和 Kernel Launch 在同一个 Stream 中，Stream 内的顺序保证 Kernel 在预取操作之后执行

## 异步显存分配
传统 `cudaMalloc` 和 `cudaFree` 不只是简单地修改一个指针。
它们涉及 CUDA 内存管理器、设备虚拟地址空间和显存资源管理。
在传统模型中，分配和释放可能带来较强的同步开销，尤其是 `cudaFree`：为了确保待释放的内存不再被 GPU 工作使用，运行时可能需要等待相关 GPU 工作完成。
```mermaid
sequenceDiagram
    participant CPU
    participant GPU

    CPU->>GPU: Kernel
    Note right of GPU: 执行中
    CPU->>GPU: cudaFree
    GPU-->>CPU: 等待完成
    CPU->>GPU: 释放显存
```

CUDA 提供了 Stream-Ordered Memory Allocator：
```C++
cudaMallocAsync(&d_data, size, stream);

kernel<<<grid, block, 0, stream>>>(d_data);

cudaFreeAsync(d_data, stream);
```
它将分配与释放操作纳入了Stream的执行顺序，利用Stream自身的机制实现：
- 显存分配优先后续Kernel
- kernel使用完成成之后才释放显存

#### 跨Stream的显存分配
使用CUDA Event来建立依赖:
```C++
cudaMallocAsync(&p, size, streamA);

cudaEventRecord(ready, streamA);
cudaStreamWaitEvent(streamB, ready, 0);

kernel<<<grid, block, 0, streamB>>>(p);

cudaEventRecord(done, streamB);
cudaStreamWaitEvent(streamA, done, 0);

cudaFreeAsync(p, streamA);
```
这样就明确建立了执行顺序：
1. Stream A 分配完成。
2. Stream B 才能使用。
3. Stream B 使用完成。
4. Stream A 才能释放

```mermaid
sequenceDiagram
    autonumber
    participant A as Stream A
    participant E1 as Event: ready
    participant E2 as Event: done
    participant B as Stream B

    Note over A: cudaMallocAsync(&p, size)
    A->>E1: cudaEventRecord(ready)
    E1-->>B: cudaStreamWaitEvent(B, ready)

    Note over B: 显存就绪，可安全使用
    B->>B: kernel<<<..., streamB>>>(p)

    B->>E2: cudaEventRecord(done)
    E2-->>A: cudaStreamWaitEvent(A, done)

    Note over A: 等待 B 用完，安全释放
    A->>A: cudaFreeAsync(p)
```


## Memory Pool：显存池
即使使用 `cudaMallocAsync`，也不意味着每次分配都要向底层显存管理系统重新申请一块物理显存。
CUDA Memory Pool 可以缓存和复用已经释放的内存。

CUDA 提供：
- `cudaMemPool_t`：Memory Pool 类型。
- `cudaDeviceGetDefaultMemPool`：获取设备默认 Pool。
- `cudaMemPoolCreate`：创建 Pool。
- `cudaMemPoolDestroy`：销毁 Pool。
- `cudaMemPoolTrimTo`：尝试将 Pool 保留的内存缩减到指定规模。
`cudaMallocAsync` 默认使用当前设备的默认 Memory Pool，也可以指定其他 Pool。

## CUDA IPC
不同进程通常有各自的 CUDA Context 和 GPU 虚拟地址空间。
普通的 GPU 指针不能直接拿到另一个进程中使用。

CUDA IPC（Inter-Process Communication）提供了跨进程共享 CUDA 资源的机制（Event事件也能通过相关句柄实现共享）

CUDA IPC只提供共享机制，具体的同步操作 与 资源在跨进程时候的生命周期需要自己实现与管理
