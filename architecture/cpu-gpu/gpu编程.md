---
date: 2026-12-06
tags:
  - cpu
  - gpu
  - cuda
  - cpp
  - architecture
---
当我们有很多数据并行性需要利用的时候，由于没有依赖关系，我们可以处理不同的数据片段，这个就是我们使用GPU的核心目的。

nvidia的gpu常常使用cuda进行编程，而amd常常使用opencl进行编程，它们采用类似MIMD的编程模型（多指令多数据流），每个处理器都有独立的控制流，各自执行不同的指令，不同的数据。

和SIMT不一样，MIMD有极大的自由度，但是带来了复杂的同步问题。理解标量线程，是理解nvidia gpu架构最核心的一个视角转换点，标量线程是每个线程只处理一个单独的数据的线程模型，和我们之前学到的WARP和SIMT有着很深的联系。

在SIMT的模型下，我们需要确保有一个称之为活动掩码的东西，指示warp中哪些线程在某一时刻是活跃的。实际上，我们更应该概率在整个warp在同一时间的行为，尽量避免warp中每个线程执行不同的操作，这个现象称之为warp发散。

在nvidia架构与cuda编程里，saxpy是最基础也极其重要的微内核，它是基础线性代数的子程序BLAS库中的第一级核心函数，向量中每一个元素的计算 `y[i] = α·x[i] + y[i]` 彼此完全独立，天然适配 GPU 的海量线程并发执行。由于它的访存与计算模式极其规整，常被用来衡量显存带宽、内存拷贝效率以及不同并行框架（如 CUDA、cuBLAS、OpenACC）的执行性能。

他很简单，但是扩展一下，就是矩阵乘法和卷积运算基础。学懂了它，后面就可以看cuda编程模型和异构计算架构模型。

## BLAS的尝试

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1796488418678-521eybi0.webp)

图中的是C风格的代码，连CPU中的内存都是自己手动分配的，可谓是十分的不先进。

代码的17行那里saxpy是kernel的启动配置，这里的`<<<nblocks, 256>>>` 是 CUDA 定义的TB里有256个线程，nblocks定义了整个网格里有多少个TB。这段代码之所以要算 `nblocks`，就是为了**生成成百上千个 TB**。只有这些 TB 像潮水一样被派发到 GPU 的所有 SM 中，才能真正压榨出 GPU 的并行算力。这就是 TB 在这段代码中扮演的核心角色。

线程块TB会被直接送往GPU内部的流式多处理器SM里，一个TB只能在一个SM里，这是GPU架构的铁律，这就保证了一个 TB 内部的所有线程，可以通过极快的 **共享内存（Shared Memory）** 进行通信和同步（`__syncthreads()`）。当TB送往了SM，会检查寄存器够不够，共享内存够不够，WARP槽位够不够，如果资源够的，TB就会进入SM，接着SM会把TB里面的线程比如256个按照32个一组打包成WARP，然后SM内部的WARP调度器开始吧指令分发给底层的SP流处理器去干活。

有点复杂，如果换成C++，则可以用Thrust库来实现，在高性能计算、科学仿真和实时系统中，这个库很受欢迎。算得上是nv的官方维护的开源项目之一，被包含在CUDA工具包里，它的核心价值在于用**类似 STL 的简洁语法**，提供开箱即用的高性能并行算法（如排序、扫描、归约等），大大降低了 GPU 并行编程的入门门槛。

Thrust 为了易用性牺牲了对底层硬件的精细控制。在需要极致性能调优、或实现 Thrust 不支持的特定算法时，开发者仍需要手写 CUDA Kernel 或使用更底层的库。

在 NVIDIA 的库生态中，Thrust 专注于通用的并行算法。深度学习有 **cuDNN**，线性代数有 **cuBLAS**，它们各自负责更专业的领域。

```cpp
#include <cuda_runtime.h>
#include <cuda/c++/memory.h> // 需要包含这个头文件

int main() {
    int n = 1000;
    size_t bytes = n * sizeof(float);

    // 像智能指针一样管理 GPU 显存（底层依然是 cudaMalloc，但帮你做了 RAII 封装）
    auto d_x = cuda::memory::device::make_unique<float[]>(bytes);
    auto d_y = cuda::memory::device::make_unique<float[]>(bytes);

    // 拷贝数据
    cuda::memcpy(d_x.get(), h_x, bytes, cudaMemcpyHostToDevice);
    
    // 跑你的 Kernel
    saxpy<<<nblocks, 256>>>(n, 2.0f, d_x.get(), d_y.get());
    
    // 不用手动 cudaFree，d_x 和 d_y 离开作用域时会自动释放
}
```








