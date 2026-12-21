## CUDA 软件栈
调用Kernel Launch之后到GPU执行代码，中间经过多个软件组件
- CUDA Runtime：提供高级 CUDA 编程接口。
- CUDA Driver：负责与 NVIDIA GPU 驱动交互。
- NVIDIA Kernel Driver：负责操作系统层面的 GPU 管理。
- GPU Hardware：真正执行 Kernel。
```mermaid
flowchart TD
    A["CUDA Application"] --> B["CUDA Runtime API<br/>(libcudart)"]
    B --> C["CUDA Driver API<br/>(libcuda)"]
    C --> D["NVIDIA Kernel Driver"]
    D --> E["GPU Hardware"]
```

## CUDA Context
GPU 上下文是 CUDA Driver 管理 GPU 执行环境和相关资源的基本单位

Context 涉及的资源和状态包括：
- GPU 虚拟地址空间及相关内存映射。
- CUDA Module 和 Kernel 等执行相关对象。
- Stream 和 Event 等执行管理对象。
- 设备执行所需的其他状态和资源。

#### Primary Context
**每个进程对每个CUDA Device**都有一个 Primary Context。
它由 CUDA Driver 为该设备提供，并且可以被多个使用 CUDA Runtime 的 Host Thread 或进程使用。
当程序使用 Runtime API 访问某个设备时，Runtime 会使用该设备对应的 Primary Context。
```text
		  GPU 0
			|
	  Primary Context
		 /       \
		/         \
 Runtime Thread 1  Runtime Thread 2
```

#### User Context
CUDA Driver API 不仅可以使用 Primary Context，还可以创建独立的 User Context。
```C++
CUcontext ctx;
cuCtxCreate(&ctx, 0, device);
```

|对比|Primary Context|User Context|
|---|---|---|
|创建方式|Driver 管理|显式创建|
|Runtime 使用|默认使用|不能直接当作 Runtime 默认 Context|
|多线程共享|可以|可以通过 Context 管理机制实现|
|独立执行环境|是|是|
|典型用途|Runtime 应用|Driver API 高级管理|

不要在没有明确需求的情况下随意创建额外的 User Context，因为多个 Context 会带来额外的资源管理和调度复杂度。

## Kernel Launch：CPU向GPU提交任务
Host Thread在CPU侧准备参数，发起Kernel Launch，通过Runtime API或者Driver API提交任务，任务交给GPU执行队列等待调度与执行，执行过程中实际由GPU的SM执行Grid/Block/Thread这些概念

两种kernel launch语法：

|Runtime|Driver|
|---|---|
|`kernel<<<...>>>()`|`cuLaunchKernel()`|
|自动处理部分底层管理|显式管理 Driver 资源|
|使用方便|控制粒度更细|

注意这个命令只是提交了kernel并不是完成了，**API 异步返回 ≠ GPU 已经执行完成**，这是 Host / Device 异步执行模型。


