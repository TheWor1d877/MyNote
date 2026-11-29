## 传统 I/O 的开销

#### 传统IO缺点
通过网络发送一个文件:
DMA先将数据从磁盘读入内核缓冲区（Page Cache）
CPU将数据从内核缓冲区放到用户空间缓冲区（read系统调用）
CPU 将数据从用户空间缓冲区拷贝到内核的 Socket 缓冲区 (write() 系统调用)。
DMA 引擎将数据从Socket 缓冲区拷贝到网络接口卡 (NIC)。

这样就需要四次拷贝数据与四次上下文切换，但是2,3次完全是多余的
这两次 CPU 拷贝不仅浪费了 CPU 资源，还占用了内存带宽，并且引发了两次昂贵的上下文切换（用户态 <-> 内核态）。

#### 传统IO的特点
4次拷贝 + 4次上下文切换:
磁盘 通过DMA 进入内核Page Cache 通过CPU 进入用户缓冲区
用户缓冲区 通过CPU进入 Socket缓冲区 通过DMA 进入网卡进行发送

read 与Write 进入/退出内核态都需要切换上下文
在高并发场景下，这些"搬运工作"可能占用超过 30% 的 CPU 资源，而 CPU 真正该做的是业务逻辑计算

所以核心问题是：如何减少数据本身的搬运。

## 零拷贝

零拷贝是一个设计目标/技术统称，不是某个具体 API。它的目标就是解决传统读写数据在内核态和用户态之间来回搬的次数，通过绕过用户空间，让数据直接在内核空间内部完成流转，让数据在传输过程中尽量少拷贝、少经过 CPU。

最经典的场景：把文件发送到网络（比如 Web 服务器发静态文件）。

#### sendfile

使用 sendFile 系统调用完成零拷贝，专门用于两个 fd 之间互相传递数据，比如文件描述符到 socket buf 的 fd 间数据传输。

应用程序调用 `ssize_t sendfile(int out_fd, int in_fd, off_t *offset, size_t count);`

1. 内核通过 DMA 将文件数据读入 Page Cache（如果尚未缓存）。
2. 内核将 Page Cache 中文件描述符直接传递给 Socket 缓冲区。
3. DMA 引擎根据文件描述符直接从 Page Cache 读取数据并发送到 NIC

```text
磁盘 → 页缓存 → 网卡
     (DMA)   (DMA，配合 SG-DMA)
```

数据根本不进用户空间，2 次拷贝且都由 DMA 完成，CPU 不参与搬运。

sendfile 全程都在内核态，用户拿不到指向文件的指针，所以不能修改。

#### mmap

原理：内存映射文件。核心思想映射，直接将文件映射到进程用户态下面的内存中，省略读写到用户态的步骤（步骤 2），直接将数据从内核缓冲区到 socket 缓冲区。让内核 Page Cache 和用户空间共享同一块物理内存，消除内核用户的 CPU 拷贝，减少从内核 Page Cache 到用户缓冲区的拷贝。

```text
磁盘 → [DMA] → 内核 Page Cache ←[mmap 映射]→ 用户虚拟地址
用户虚拟地址 → [CPU] → Socket 缓冲区 → [DMA] → 网卡
```

mmap 相对于 read 没有拷贝，拿到的是指向内核空间 page Cache 的指针，修改完成之后，内核之后再帮你刷回磁盘。

read 是拷贝，不是映射。用户态拿到的是一份数据的复制品，不是"指向内核数据的指针"。

注意：文件不管怎么操作都是内核态下面的概念，从来没有真正搬运到用户态下面。

mmap 触发的是缺页异常（Page Fault）机制——首次访问映射地址时，内核才真正从磁盘加载数据到 Page Cache。这意味着 mmap 是懒加载的，不会一次性把整个文件读入内存。

典型用途：

- 多个进程共享同一文件内容（共享内存式读写）
- 大文件随机访问、数据库的 Buffer Pool 实现
- 加载动态库、可执行文件

#### Direct I/O

核心思想：彻底绕过 Page Cache，用户缓冲区直接和磁盘/网卡通过 DMA 通信。

打开文件时带 O_DIRECT 标志，读写时数据不经过内核页缓存，直接在用户缓冲区和磁盘之间走 DMA。彻底绕过 Page Cache，用户缓冲区直接和磁盘/网卡通过 DMA 通信。

```text
磁盘 → [DMA] → 用户缓冲区（直接，不经过 Page Cache）
```

- O_DIRECT 不等于同步落盘。它只保证数据不从 page cache 过，不保证 write 返回时数据已经在物理介质上。数据可能还在设备的 DMA buffer 或者控制器缓存里排队。要持久化保证，仍然得靠 fsync
- 用户缓冲区必须内存对齐
- 一个 read/write 对应一个 IO 请求，不做写合并
- 应用程序需要自己管理缓存

典型用途：

- 数据库（MySQL InnoDB、Oracle 等）自己管理缓存，不想让 OS 再缓存一遍
- 训练读取数据的时候，数据集远远大于可用内存，或者已经拥有自己的用户态缓存

###### Direct I/O 与 PageCache 之间的交互

现在 PageCache 还在，内核必须处理有人走缓存、有人绕过缓存的冲突。

O_DIRECT 写之前，内核会先把目标范围内的脏页刷下去，写完之后让对应的 page cache 页失效。这样后续如果有人走普通 read，不会从缓存里读到旧数据。

O_DIRECT 读之前，内核会先让目标范围在 page cache 把脏页写回，保证读到的不是缓存里的陈旧副本。

#### io_uring

一个接口，来统一文件，Socket，管道等各种 IO。整个 I/O 提交和完成都做成异步环形队列，用户态使用 mmap 与内核态共享这些队列。大部分 IO 不需要系统调用就能直接提交与得到结果，适合高并发网络服务。

io_uring 是完成通知模式，直接将读写请求丢进队列，做完后内核将结果放到完成队列，而不是 epoll 那种就绪通知模式。而且 io_uring 不像 epoll 只管 socket，它文件和网络 I/O 统一了，一套接口全搞定。对于短连接高并发还是 epoll 更强，数量多但是每个 io 都很小的，io_uring 更适合。

与 AIO 相比，io_uring 能走 Direct IO 与 buffered IO 都支持，AIO 缓存 I/O 用不了，而且对网络 socket 有支持。

###### io_uring 与传统异步 IO

传统异步 I/O（如 epoll）每轮事件循环仍需 epoll_wait 等系统调用，高并发下累积显著。io_uring 用用户态与内核共享的环形缓冲区（ring buffer）提交和收割 I/O，热路径上可做到零系统调用；同时支持批量提交，一个系统调用可携带数十个 I/O 操作，进一步摊薄开销。

###### AI Infra 场景下的使用

最直接的场景是推理服务的数据加载与 KV Cache 的换入换出。对于推理阶段的小的随机 IO，io_uring 相比于 SPDK，GDS 更适合；而预训练和微调阶段是大块顺序传输，GDS 也就是 GPUDirect Storage 优势更明显。

Go runtime 目前没有原生 io_uring 支持，需要走 cgo 或者第三方库。

## 对比与选型

| 维度 | mmap | Direct I/O | 零拷贝（sendfile+SG-DMA） |
|------|------|-----------|------------------------|
| Page Cache | 依赖 | 绕过 | 依赖 |
| CPU 拷贝次数 | 1 次 | 0 次 | 0 次 |
| 上下文切换 | 4 次 | 2 次 | 2 次 |
| 内存对齐要求 | 否 | 是（512B/4KB） | 否 |
| 数据可修改 | 是 | 是 | 否（内核空间流转） |
| 适用文件大小 | 大文件更优 | 大文件更优 | 大文件更优 |
| 典型应用 | 数据库、消息队列索引 | 数据库、分布式存储 | Nginx、Kafka 数据文件 |

mmap 解决的是访问方式的问题，Direct IO 解决的是缓存策略的问题。

mmap：数据需要被反复访问、且能接受内核 page cache 的调度策略。但 mmap 有个坑：page cache 会留驻。你映射一个比物理内存还大的 checkpoint，加载过程中 page cache 被填满，可能把其他进程甚至 vLLM 自己的 worker 挤到 swap 里。

Direct IO：一次性大块顺序读写，且你不想污染 page cache 或者你能比内核更好地管理缓存和 I/O 调度的场景。

## Go 语言中的应用

Go 的 http.FileServer 在底层就尝试使用 sendfile 来高效地提供静态文件服务。

- 如果响应需要被中间件修改（例如加 gzip 压缩头、鉴权头），那么 sendfile 的优化路径就会被绕过，退化为普通的 read/write。
- 主动控制：在某些极端场景下，你可能需要通过 `syscall.Sendfile` 来手动调用，以获得最大的控制。

#### 关键条件

源：必须是 `*os.File`，并且以 只读模式 (`os.O_RDONLY`) 打开。
目标：必须是 未被包装的 `*net.TCPConn`。如果你使用的是 `http.ResponseWriter`，它内部已经被多层封装（chunked, gzip, headers 等），无法触发零拷贝。

```go
package main

import (
    "net"
    "os"
)

func handleConn(conn net.Conn) {
    // 1. 打开文件 (必须是 os.O_RDONLY)
    file, err := os.Open("/path/to/large_file.bin")
    if err != nil {
        return
    }
    defer file.Close()

    // 2. 断言 conn 为 *net.TCPConn
    if tcpConn, ok := conn.(*net.TCPConn); ok {
        // 3. 调用 WriteTo
        // 在 Linux 上，这会自动尝试 syscall.Sendfile
        _, err = file.WriteTo(tcpConn)
        if err != nil {
            // 处理错误
        }
    }
}
```

## 面试题目

- O_DIRECT 的三重对齐（缓冲区地址、长度、偏移）为什么必须满足？overlayfs 上 O_DIRECT 报 EINVAL 的根因是什么？

O_DIRECT 不走页缓存，数据直接在用户内存和块设备之间传输。块设备的物理操作单位是逻辑块，通常 4K。DMA 传输要求内存地址按块大小对齐，传输长度必须是块大小整数倍，文件偏移也必须落在块边界上。三个条件任意一个不满足，内核在 `iomap_dio_rw` 里校验不通过，直接返回 `EINVAL`。

overlayfs 是联合文件系统，写操作会触发 copy-up，把文件从 lower 层复制到 upper 层。但 overlayfs 本身不直接对应块设备，它下面还有 ext4 或 xfs。O_DIRECT 要求底层文件系统支持直接 I/O 语义，overlayfs 的 copy-up 路径和文件语义无法保证这一点，所以内核拒绝。

验证时把写目录挂载到宿主机的真实文件系统上，用 `df -T` 确认文件系统类型。

- 4MiB 大块经 HTTP 抓取时，瓶颈为什么在网络带宽上？io_uring 省下的 syscall 对吞吐的预期为什么是中性的？

4MiB 大块抓取时，单次传输数据量大，主要耗时在网络传输。假设带宽 1Gbps，理论上限约 125MB/s，4MiB 一个文件，每秒最多处理三十多个。此时本地磁盘写入速度不是限制因素。io_uring 减少的是系统调用次数和上下文切换开销。但大块场景下，网络传输时间远大于系统调用时间，省掉几次 syscall 对整体吞吐影响很小。所以预期是 syscall 数下降，但吞吐和基线持平。这说明瓶颈在网络带宽，不在本地 I/O 路径。
