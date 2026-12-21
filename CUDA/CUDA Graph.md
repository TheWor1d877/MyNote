**CUDA Graph 将一组 GPU 操作及其依赖关系封装成可重复执行的工作流，减少 CPU 逐个提交 Kernel 的开销。**
它优化的是 GPU 工作的提交路径，而不是 Kernel 本身的计算效率。

CUDA Graph 的构建和执行分为三个核心阶段：
1. Capture/Build：记录 Kernel、Memcpy 等操作和依赖关系，构建 Graph。
2.  Instantiate：将 Graph 转换为可执行 Graph 实例 Graph Exec。
3. Launch：CPU 提交一次 Graph Launch，GPU 执行图中的工作流。

CUDA Graph适用场景：

|场景|Graph 优化价值|
|---|---|
|大量短 Kernel|高，提交开销占比大|
|重复执行同一计算流程|高，可复用 Graph Exec|
|AI 推理 Decode|高，计算流程重复且 Kernel 较多|
|单个大型计算 Kernel|通常较低，GPU 计算占主导|
|每次工作流结构变化很大|Graph 复用成本增加|

## Stream Capture
CUDA 提供两种 Graph 构建方式：
- **Stream Capture：** 将已有的 Stream 工作流捕获为 Graph。
- **Explicit Graph Construction：** 通过 Graph API 显式创建 Node 和依赖。

```C++
cudaStreamBeginCapture(stream, mode);

// 提交 CUDA 工作
cudaStreamEndCapture(stream, &graph);
```

核心过程：
```mermaid
flowchart TD
    A["<b>cudaStreamBeginCapture</b><br/>启动捕获"] --> B["<b>捕获 CUDA 操作</b><br/>Kernel / Memcpy / Memset 等"]
    B --> C["<b>构建 Node 与 Dependency</b><br/>记录操作及先后关系"]
    C --> D["<b>cudaStreamEndCapture</b><br/>输出 cudaGraph_t"]

    %% 样式设置（还原图中的深色主题配色）
    classDef blue fill:#0d1b3a,stroke:#1f3a68,stroke-width:1px,color:#ffffff
    classDef green fill:#102a1a,stroke:#1f5233,stroke-width:1px,color:#ffffff

    class A,D blue
    class B,C green
```

关键理解：Capture 记录的是提交的 CUDA 工作及其依赖关系，而不是 GPU 已经计算完成的结果。Launch才是已经计算完成的结果

普通Stream提交任务的过程：
假设一个 GPU 工作流包含三个 Kernel，CUDA Graph 将多个 GPU 操作组织成一张 DAG（有向无环图）。：
```C++
kernel_A<<<grid, block, 0, stream>>>();
kernel_B<<<grid, block, 0, stream>>>();
kernel_C<<<grid, block, 0, stream>>>();
```

```C++
cudaStream_t stream;
cudaStreamCreate(&stream);

cudaGraph_t graph;

// 开始捕获
cudaStreamBeginCapture(
    stream,
    cudaStreamCaptureModeGlobal
);

// 提交操作
kernel_A<<<grid, block, 0, stream>>>();
kernel_B<<<grid, block, 0, stream>>>();
kernel_C<<<grid, block, 0, stream>>>();

// 结束捕获，生成 Graph
cudaStreamEndCapture(stream, &graph);
```

#### 多Stream Capture
要把多个 Stream 纳入同一个 Capture Graph，核心是用 Event 建立跨 Stream 的依赖关系。具体流程如下：
1. **启动主 Stream 的 Capture**：在主 Stream（记为 S0）上开始捕获，S0 先提交一些工作。
2. **主 Stream 记录 Event**：S0 在某个位置执行 `record(E)`，表示"到此为止的工作完成后发出信号 E"。
3. **其他 Stream 等待该 Event**：其他 Stream（记为 S1）执行 `wait(E)`，表示"S1 后续工作必须等 E 到达后才能开始"。工具据此知道 S1 的工作排在 S0 的 E 之后。
4. **其他 Stream 提交工作**：S1 在 `wait(E)` 之后提交自己的实际工作。
5. **把其他 Stream 的工作接回主 Stream**：S1 完成工作后执行 `record(E2)`，S0 再执行 `wait(E2)`，使依赖关系重新指回主 Stream，形成闭环。
6. **结束 Capture，得到统一 Graph**：工具根据这些 record/wait 配对，把各 Stream 的工作画成带依赖边的统一 Capture Graph。

## Graph Node：Graph 中的执行节点
Graph 是由多个 Node 组成的有向无环图（DAG）
常见node类型：

|Node 类型|作用|
|---|---|
|Kernel Node|执行 CUDA Kernel|
|Memcpy Node|执行数据复制|
|Memset Node|执行内存填充|
|Host Node|执行 Host 回调|
|Event Record Node|记录 Event|
|Event Wait Node|等待 Event|
|Child Graph Node|嵌入另一张 Graph|
|Empty Node|表示依赖关系，不执行实际计算|
其中最重要的是 Kernel Node 和 Memcpy Node。二者通常就能表达一个完整的数据处理流程

```C++
cudaMemcpyAsync(
    device_ptr,
    host_ptr,
    size,
    cudaMemcpyHostToDevice,
    stream
);

kernel<<<grid, block, 0, stream>>>();

cudaMemcpyAsync(
    host_ptr,
    device_ptr,
    size,
    cudaMemcpyDeviceToHost,
    stream
);
```

## Graph Instantiate
- `cudaGraph_t`：描述执行工作流的 Graph。
- `cudaGraphExec_t`：经过实例化、可以重复启动的可执行 Graph。

Graph Exec 描述“如何执行这份已构建的Graph”
将Graph是实例化后，就可以重复Launch

实例化的价值是将 Graph 的准备工作与反复执行分开。这样重复执行时，CPU 不必每次重新分析整张图。

```C++
cudaError_t cudaGraphInstantiate(
    cudaGraphExec_t* pGraphExec,
    cudaGraph_t graph,
    cudaGraphNode_t* pErrorNode,
    char* pLogBuffer,
    size_t bufferSize
);
```

## Graph Launch
```C++
cudaError_t cudaGraphLaunch(
    cudaGraphExec_t graphExec,
    cudaStream_t stream
);
```

它将整个Graph Exec提交到指定的Stream

同一个 Graph Exec 可以重复 Launch。

同一 Stream 中连续提交的 Graph Launch 按 Stream 顺序执行；不同 Stream 上的 Graph Launch 可以根据依赖关系和 GPU 资源情况并发。

## Graph Exec 的参数更新
现实中的推理任务虽然计算流程相似，但输入数据每次都不同。
因此 CUDA 提供了参数更新机制。

```C++
cudaError_t cudaGraphExecKernelNodeSetParams(
    cudaGraphExec_t graphExec,
    cudaGraphNode_t node,
    const cudaKernelNodeParams* pNodeParams
);
```
用途：更新已经实例化的 Graph Exec 中某个 Kernel Node 的参数。

**如果 Graph 的计算结构稳定，更新参数并复用 Graph Exec；如果执行结构发生根本变化，则构建新的 Graph Exec。**

|参数|能否更新|说明|
|---|---|---|
|Kernel 函数|可以|更新为另一个兼容的 Kernel 函数|
|Grid Dim|可以|改变 Grid 大小|
|Block Dim|可以|改变 Block 大小|
|Dynamic Shared Memory|可以|改变动态共享内存大小|
|Kernel 参数值|可以|例如 batch size、offset、指针值|
|Node 数量|不能靠此 API 更新|需要拓扑更新或重新构建|
|Node 依赖关系|不能靠此 API 更新|需要拓扑更新或重新构建|
|Kernel 执行顺序|不能靠此 API 更新|由 Graph DAG 决定|
|Kernel 内部逻辑|不能直接修改|改 Kernel 代码，需要重新编译相应代码|
可以”的是说该 API 的更新机制允许修改这些参数；新参数仍然要满足 Kernel 的合法性和资源限制。

#### Chunk Prefill中为不同的Batch设置不同的Graph
原因：
- **Kernel 数量改变**：Batch 8 走一个执行流程，Batch 16 走另一个流程，拓扑不同。
- **Kernel 算法改变**：小 Batch 用一种 Kernel，大 Batch 用另一种 Kernel。若 Kernel 函数或执行结构不同，需要更新节点参数或拓扑。
- **Buffer 规格改变**：新 Batch 所需的内存容量超过原 Buffer，需要重新分配或调整内存节点。
- **框架使用静态 Shape**：框架为不同 Batch Size 分别捕获 Graph，以减少动态参数更新和适配成本。

## CUDA Graph 显存管理
Graph 中 Kernel Node 的参数可能保存 Device Pointer：
```C++
void* ptr;
cudaMalloc(&ptr, size);

kernel<<<grid, block, 0, stream>>>(ptr);
```
如果捕获这个 Kernel，Graph 会记录 Kernel 参数中的指针值。
Graph Replay 时会继续使用这个指针。

因此必须满足：
- 指针指向的内存仍然有效。
- 内存容量满足当前参数。
- Graph 执行期间，内存不能被提前释放。
- 如果更新了指针参数，新指针也必须有效。

Graph 中 Kernel 如果使用的外部 Device Pointer，外部代码负责内存生命周期

#### Graph Memory Nodes
CUDA 提供 Graph 内存节点：
- `cudaGraphAddMemAllocNode`
- `cudaGraphAddMemFreeNode`
分配节点产生设备指针，后续 Kernel 使用该指针，释放节点结束其生命周期。

这样内存生命周期就能与 Graph 执行依赖关联起来。

|机制|作用|
|---|---|
|CUDA Memory Pool|管理显存分配与回收，减少反复分配的开销|
|Graph Memory Nodes|把显存分配、释放变成 Graph 中的节点|
|Graph DAG|决定分配、使用、释放之间的依赖顺序|
两者不是同一个东西。

内存释放：MemFree 必须等待所有使用该内存的 Kernel 完成。
