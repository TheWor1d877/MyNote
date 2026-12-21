cuFile 是 NVIDIA GPUDirect Storage（GDS）提供的用户态文件 I/O API，允许应用程序直接在文件与 GPU Device Memory 之间进行数据传输，尽可能避免数据经过 CPU 内存的传统路径

## API设计
cuFile 的 API 设计其实很接近 POSIX 文件 I/O。
例如 Linux 中，数据读入 Host Memory。：
```C++
int fd = open("data.bin", O_RDONLY);

void* buffer = malloc(size);

pread(fd, buffer, size, offset);
```


而 cuFile 的思路是：
```C++
int fd = open("data.bin", O_RDONLY | O_DIRECT);

// GPU buffer
void* gpu_buffer;
cudaMalloc(&gpu_buffer, size);

// Read directly into GPU buffer
cuFileRead(handle, gpu_buffer, size, file_offset, 0);
```
`gpu_buffer` 是 GPU Device Memory 的地址，不是 CPU 的普通内存地址。
cuFile 能识别这个 GPU Buffer，并尝试利用 GDS 支持的数据通路。

注意：`O_DIRECT` 是常见配置之一，但现代 cuFile 也支持非 `O_DIRECT` 文件描述符。实际是否使用直接 GDS 路径，取决于系统条件和配置。

## cuFile 与 CUDA Stream 的关系
cuFile还可以和 CUDA Stream 的执行依赖进行集成

```mermaid

sequenceDiagram
    participant CPU
    participant SSD
    participant GPU as GPU Stream
    CPU->>SSD: Submit cuFileReadAsync
    SSD->>GPU: DMA 数据进入 GPU Memory
    GPU->>GPU: Kernel 计算
    GPU->>SSD: cuFileWriteAsync 写回

```
实际的 Stream API 可以将 I/O 操作排入 CUDA Stream，使它与同一 Stream 中的计算操作具有顺序关系。