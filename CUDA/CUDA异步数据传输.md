## CUDA 数据传输的基本方向
|类型|全称|传输方向|
|---|---|---|
|H2D|Host to Device|CPU 内存 → GPU 显存|
|D2H|Device to Host|GPU 显存 → CPU 内存|
|D2D|Device to Device|GPU 显存 → GPU 显存|
```C++
// H2D
cudaMemcpy(d_data, h_data, size, cudaMemcpyHostToDevice);

// D2H
cudaMemcpy(h_data, d_data, size, cudaMemcpyDeviceToHost);

// D2D
cudaMemcpy(d_dst, d_src, size, cudaMemcpyDeviceToDevice);
```
H2D 和 D2H 通常经过 PCIe 或 NVLink 等互连，D2D 则通常在 GPU 内部完成，具体路径取决于内存位置和平台

## cudaMemcpy 与 cudaMemcpyAsync
```C++
cudaMemcpy(
    d_data,
    h_data,
    size,
    cudaMemcpyHostToDevice
);
```
它不接受 Stream 参数。对于典型的同步 H2D 复制，调用者可以在函数返回后依赖复制已经完成。
`cudaMemcpy` 的同步行为会受到传输方向和内存类型影响，不能把所有复制方向都理解为完全相同的 Host 阻塞行为。

```C++
cudaMemcpyAsync(
    d_data,
    h_data,
    size,
    cudaMemcpyHostToDevice,
    stream
);
```
与 `cudaMemcpy` 相比:
- 可以指定 Stream。
- 复制操作进入指定 Stream 的执行序列。
- Host 通常可以在复制完成之前继续执行其他工作。
- 可以与其他符合条件的 GPU 工作形成并发或重叠。
    

如果此时 CPU 立即读取尚未完成的 D2H 目标数据，或者修改仍在被 H2D 读取的 Host 源数据，就可能产生数据竞争。必须通过适当的同步机制确保数据使用时机正确。

## CUDA Stream
Stream 可以理解为 GPU 工作的有序提交队列，同一个 Stream 中，后续操作不会越过前面的操作而破坏其执行顺序。

```C++
cudaMemcpyAsync(
    d_data, h_data, size,
    cudaMemcpyHostToDevice, stream
);

kernel<<<grid, block, 0, stream>>>(d_data);

cudaMemcpyAsync(
    h_result, d_result, size,
    cudaMemcpyDeviceToHost, stream
);
```
三个操作都提交到同一个 Stream他们之间的执行顺序严格按照代码写的顺序执行

#### 多Stream并发
创建的多个Stream之间没有显式依赖，GPU可以根据当前硬件资源情况来调度多个Kernel

GPU 要允许两个 Kernel 同时执行，通常需要满足：
1. GPU 硬件支持并发 Kernel 执行。
2. Kernel 之间没有阻止并发的依赖关系。
3. SM 上有足够资源容纳两个 Kernel 的 Block。
4. 其他硬件资源没有形成严重瓶颈。

#### Default Stream 
没有显式指定 Stream 时，通常就是提交到 Default Stream。、

Default Stream中有两种：
###### Legacy Default Stream
传统 Default Stream 具有特殊的隐式同步语义。
在同一个 Context 中，Legacy Default Stream 与普通 Blocking Stream 之间存在隐式同步关系。
在 Legacy Default Stream 语义下，Default Stream 操作会与相关 Blocking Stream 操作形成隐式同步边界。

###### Per-thread Default Stream
- 每个 Host Thread 拥有自己的 Default Stream。
- 这个 Default Stream 按普通 Stream 的方式处理。
- 不具有 Legacy Default Stream 那种全局隐式同步行为。

它可以通过编译选项 `--default-stream per-thread` 等方式启用。

#### Non-blocking Stream 
```C++
cudaStreamCreateWithFlags(
    &stream,
    cudaStreamNonBlocking
);
```
它的核心作用是：
**让该 Stream 不参与 Legacy Default Stream 的隐式同步关系。**
也就是说，它可以避免传统 Default Stream 同步语义带来的一部分不必要等待。

#### 多Stream竞争
假设现在有多个 Kernel：
- 每个 Kernel 单独运行时，都能充分利用 GPU。
- 同时运行时，它们争用 SM、寄存器和显存带宽。
可能出现四个Kernel执行的总时间比四个串行时间还长

可能出现SM竞争，内存带宽竞争，以及调度多个Kernel本身的开销

## CUDA Event：建立跨Stream的执行依赖
```C++
cudaMemcpyAsync(
    d_data, h_data, size,
    cudaMemcpyHostToDevice, stream1
);

cudaEventRecord(copy_done, stream1);

cudaStreamWaitEvent(stream2, copy_done, 0);

kernel<<<grid, block, 0, stream2>>>(d_data);
```

`cudaStreamWaitEvent` 不会让 CPU 阻塞等待。
它是在 GPU 工作调度中建立依赖，让指定 Stream 的后续工作等待 Event 完成。
这与 `cudaEventSynchronize` 完全不同。

Event 不仅用于建立依赖，也可以用于测量 GPU 工作耗时。
```C++
cudaEventRecord(start, stream);

kernel<<<grid, block, 0, stream>>>();

cudaEventRecord(stop, stream);

cudaEventSynchronize(stop);

float ms = 0;
cudaEventElapsedTime(&ms, start, stop);
```

