continued from [Lesson16](Lesson16)

### Lesson17: GPU acceleration with simple OpenCL example 用一个简单的OpenCL例子讲GPU加速

In [Lesson16](Lesson16) we used SIMD to work on 8 or 16 values at once on the CPU. A GPU goes much further: thousands of small threads, each with its own registers, running the same program on different data. This lesson moves one decoder kernel, the inverse transform of a 4x4 block, onto the GPU three times: with OpenCL, with Vulkan compute, and with Metal. It also explains why, in a still-image decoder, this is harder to profit from than it sounds.

在[Lesson16](Lesson16)里，我们用SIMD在CPU上一次处理8个或16个数。GPU走得更远：成千上万个小线程，每个线程有自己的寄存器，用同一个程序处理不同的数据。这一课把解码器里的一个核心函数（4x4块的反变换）分别用三种方式搬到GPU上：OpenCL、Vulkan compute 和 Metal。我们也会解释，为什么在静态图像解码器里，用GPU获得收益比听起来难得多。

---

### 1. When does GPU offload pay off? 什么时候把计算交给GPU才划算？

A GPU call is not a function call. Each call goes through these steps:

调用一次GPU并不像调用一个函数。每一次调用都要经过这些步骤：

1. copy the input from CPU memory into a GPU buffer (over PCIe on a discrete card);
2. record and submit a command to a queue, which goes through the driver;
3. the GPU schedules the work and runs it;
4. wait for it to finish (synchronisation);
5. copy the result back.

1. 把输入从CPU内存拷贝到GPU缓冲区（独立显卡要经过PCIe）；
2. 录制命令并提交到队列，要经过驱动；
3. GPU调度并执行这些工作；
4. 等待执行完成（同步）；
5. 把结果拷贝回来。

Only step 3 does useful work. A 4x4 IDCT is 16 coefficients and a few dozen multiply-adds, which the CPU finishes in nanoseconds. Steps 1, 2, 4 and 5 cost microseconds. The numbers in this repo show this clearly. From commit `4b7b397` (Metal backend, on an arm64 Mac):

只有第3步在做有用的事。一个4x4 IDCT只有16个系数、几十次乘加，CPU几纳秒就做完了；而第1、2、4、5步要花微秒级的时间。仓库里的数据把这一点说得很清楚。提交 `4b7b397`（Metal后端，arm64 Mac）：

> for a 1080p 4:2:0 frame (194400 blocks) the batch takes 0.47 ms against 1.76 ms for the scalar C; a single block call costs about 183 us.

So one block per call is about 183 µs, which is thousands of times slower than the CPU. One call for the whole frame (194400 blocks) is 3.7x faster than scalar C. **Batching is everything**: the fixed cost of a call has to be shared by enough blocks.

所以每次调用只处理一个块，大约要183微秒，比CPU慢几千倍；而整帧（194400个块）一次调用，比标量C快3.7倍。**批处理就是一切**：每次调用的固定开销必须分摊到足够多的块上。

There is also a cost you pay just for having a GPU context, even when you never call it. From commit `d2981b2`:

还有一种开销是只要创建了GPU上下文就要付出的，哪怕一次都不调用。提交 `d2981b2`：

> accl_ops_init() also builds an OpenCL context and a Vulkan device. That costs about ten milliseconds and it leaves a driver behind that goes on taking CPU time from the process: on a 2048x2048 JPEG decode the acceleration it enabled was worth far less than the 30-40% those drivers cost on every frame afterwards.

That is why the library calls only `accl_ops_init_cpu()`, and only the apps (`picinfo`, `sdlshow`) call the full `accl_ops_init()`.

这就是为什么库内部只调用 `accl_ops_init_cpu()`，只有应用程序（`picinfo`、`sdlshow`）才调用完整的 `accl_ops_init()`。

Rules of thumb:

经验法则：

- A GPU wins when there is **a lot of independent work per transfer**: whole frames, many blocks, NN convolutions (the NIC design notes say "`g_s` can stay floating point and run on the GPU"; see [Lesson18](Lesson18)).
- It loses on **serial, branchy work**: Huffman, CABAC and rANS decoding, where each symbol depends on the previous one.
- **Unified memory** (Apple Silicon, integrated GPUs) removes the PCIe copy but not the submit and sync cost.
- Design the decoder so that work can be batched. For example, entropy-decode a whole slice first, then transform all its blocks in one dispatch. A decoder that transforms each block right after decoding it can never batch.

- **每次数据传输都伴随大量独立计算**时，GPU才会赢：整帧图像、大量的块、神经网络卷积（NIC的设计文档说"`g_s` 可以保持浮点，在GPU上运行"，见[Lesson18](Lesson18)）。
- 在**串行、分支多**的工作上GPU会输：Huffman、CABAC、rANS解码，每个符号都依赖前一个符号。
- **统一内存**（Apple Silicon、集成显卡）省掉了PCIe拷贝，但提交和同步的开销还在。
- 设计解码器时要让工作可以批量处理。例如先把整个slice熵解码完，再一次dispatch完成所有块的变换。如果解码器每解出一个块就立刻做变换，就永远没法批处理。

---

### 2. The OpenCL model OpenCL的模型

#### understand the kernel, parallel 理解kernel与并行

[opencl-kernel-space](http://thebeardsage.com/opencl-kernel-space/)

![kernel](http://thebeardsage.com/wp-content/uploads/2020/05/opeclmap4.png)

* Work group
* Work item

A **kernel** is a function that runs once per **work item**. You launch it over an **NDRange**, an index space of 1, 2 or 3 dimensions (the *global size*). The index space is cut into **work groups** of *local size*. The work items in one group run on the same compute unit, can share fast **local memory**, and can wait for each other with `barrier()`. Work items in *different* groups cannot synchronise inside one launch.

**kernel** 是一个函数，每个**work item（工作项）**运行一次。启动时指定一个 **NDRange**，即1到3维的索引空间（*global size*，全局大小）。这个索引空间被切分成若干个大小为 *local size* 的**work group（工作组）**。同一个工作组里的工作项在同一个计算单元上运行，可以共享高速的**local memory（局部内存）**，并且可以用 `barrier()` 互相等待。*不同*工作组的工作项在一次启动里无法同步。

Inside a kernel, a work item finds its position with built-ins:

在kernel里，工作项通过内建函数得到自己的位置：

| built-in | meaning |
|:--|:--|
| `get_global_id(d)` | index in the whole NDRange along dimension d |
| `get_local_id(d)` | index inside its work group |
| `get_group_id(d)` | which work group |
| `get_local_size(d)` | work group size |

The host side has a fixed set of objects. Each one exists for a reason:

主机端有一组固定的对象，每一个都有它存在的理由：

| object | what it is | in `opcl.c` |
|:--|:--|:--|
| platform | one vendor's OpenCL implementation (ICD) | `clGetPlatformIDs` |
| device | one GPU/CPU of that platform | `clGetDeviceIDs(..., CL_DEVICE_TYPE_GPU, ...)` |
| context | owns memory and programs for a set of devices | `clCreateContext` |
| command queue | ordered list of work for one device | `clCreateCommandQueue` |
| program | kernel source, compiled for the device at run time | `clCreateProgramWithSource` + `clBuildProgram` |
| kernel | one `__kernel` function from the program, plus its arguments | `clCreateKernel`, `clSetKernelArg` |
| buffer | device memory | `clCreateBuffer` |

Memory spaces in the kernel language: `__global` (device memory, visible to all), `__local` (per work group, fast), `__private` (per work item, registers), `__constant` (read-only, cached).

kernel语言里的内存空间：`__global`（设备内存，所有工作项可见）、`__local`（每个工作组一份，速度快）、`__private`（每个工作项私有，即寄存器）、`__constant`（只读，有缓存）。

---

### 3. Walking through `arch/opencl` 逐行阅读 `arch/opencl`

#### The kernel: [arch/opencl/opcl.cl](https://github.com/junka/ffpic/blob/main/arch/opencl/opcl.cl)

The kernel computes a 4x4 inverse transform as two matrix multiplies (`transMatrix` holds the HEVC DST-VII basis, see `opcl_idct_4x4_amd`). Each work item computes one output sample. The intermediate result goes through local memory:

这个kernel把4x4反变换做成两次矩阵乘法（`transMatrix` 是HEVC DST-VII的基矩阵，见 `opcl_idct_4x4_amd`）。每个工作项计算一个输出采样点，中间结果经过局部内存传递：

```c
__kernel void idct_4x4(__global short *in, __global short *out, __global char *transMatrix, __local short* intern, uint depth)
{
    int bdShift = 20 - depth;
    int x = get_local_id(0);
    int y = get_local_id(1);
    ...
    int val = 0;
    for (int i = 0; i < 4; i++) {
        val += transMatrix[x + i * 4] * in[4 * globaly + i];
    }
    intern[y + 4 * x] = clamp((val+(7-1))>>7, -(1<<15), 1<<14);

    barrier(CLK_LOCAL_MEM_FENCE);

    val = 0;
    for (int i = 0; i < 4; i++) {
        val += transMatrix[i + x * 4] * intern[4 * i + y];
    }
    out[idx] = clamp(((val+(bdShift-1))>>bdShift), -(1<<15), 1<<14);
}
```

The `barrier(CLK_LOCAL_MEM_FENCE)` is the key idea of the whole lesson. The second pass reads `intern[]` values that *other* work items wrote in the first pass. Without the barrier, a work item could read a slot before its neighbour has written it. A barrier only synchronises the work items of **one work group**, and that is why `intern` is `__local`.

`barrier(CLK_LOCAL_MEM_FENCE)` 是整课最关键的概念。第二遍要读取 `intern[]`，而这些值是*其他*工作项在第一遍里写进去的。没有屏障的话，一个工作项可能在邻居写入之前就读了那个位置。屏障只同步**同一个工作组**内的工作项，所以 `intern` 必须是 `__local`。

Read this kernel critically. It makes a good exercise, because it has no test behind it:

用批判的眼光读这个kernel。它是一个很好的练习，因为它背后没有任何测试：

- Compare the rounding terms `(val+(7-1))>>7` and `(val+(bdShift-1))>>bdShift` with the scalar HEVC code, which adds `1 << (shift - 1)` before shifting. Look at the clamp bounds too.
- The host launches with `local_size = {4, 1}`, so `get_local_id(1)` is always 0 and each work group has only four work items. Does the second pass read only `intern[]` slots that were written inside its own group?
- Unlike the Vulkan and Metal backends, `tests/test_dct.c` has no bit-exact test for OpenCL. Since commit `9384924` the backend only runs on AMD devices ("which is what the IDCT kernel was built and tested for").

- 把舍入项 `(val+(7-1))>>7` 和 `(val+(bdShift-1))>>bdShift` 与标量HEVC代码比较：标量代码在移位之前加的是 `1 << (shift - 1)`。也看看clamp的上下界。
- 主机端启动时用的是 `local_size = {4, 1}`，所以 `get_local_id(1)` 永远是0，每个工作组只有4个工作项。第二遍读取的 `intern[]` 位置，是否都由同一个工作组写入？
- 和Vulkan、Metal后端不同，`tests/test_dct.c` 里没有OpenCL的逐比特测试。自提交 `9384924` 起，这个后端只在AMD设备上运行（"IDCT kernel就是为它编写和测试的"）。

#### The host: [arch/opencl/opcl.c](https://github.com/junka/ffpic/blob/main/arch/opencl/opcl.c)

`opcl_amd_init()` does the one-time setup. It enumerates platforms and their GPU devices, picks an AMD one, creates the context and queue, and builds the program from source. If the build fails it logs the build log at debug level and gives up quietly, without registering anything:

`opcl_amd_init()` 做一次性的初始化：枚举平台和它们的GPU设备，选一个AMD设备，创建上下文和队列，从源码编译程序。编译失败时，在debug级别记录编译日志，然后安静地放弃，什么都不注册：

```c
    ret = clBuildProgram(priv.program, 1, &priv.device_id, NULL, NULL, NULL);
    if (ret != CL_SUCCESS) {
        ...
        VWARN(opcl, "OpenCL IDCT disabled: kernel build failed (error %d), "
              "falling back to the CPU path", ret);
        ...
        return;
    }

    priv.kernel4 = clCreateKernel(priv.program, "idct_4x4", &ret);
    ...
    priv.ready = 1;
    accl_ops_register(&opcl_accl);
```

Register only after *every* object exists, and keep a `ready` flag so `uninit` knows what to release. Commit `c451edb` added this after early-exit paths "still called clRelease* on invalid handles".

只有在*所有*对象都创建成功之后才注册，并保留一个 `ready` 标志，这样 `uninit` 才知道要释放什么。提交 `c451edb` 加上了这些，因为之前的提前退出路径"仍然会对无效句柄调用 clRelease*"。

Each call (`opcl_idct_4x4_amd`) creates three buffers, writes the block, sets the five arguments, launches, and reads back:

每次调用（`opcl_idct_4x4_amd`）都会创建三个缓冲区、写入块数据、设置5个参数、启动kernel、再读回结果：

```c
    ret |= clSetKernelArg(priv.kernel4, 3, 16 * 2, NULL); // local memory
    ...
    size_t global_size[2] = {4, 4};
    size_t local_size[2] = {4, 1}; //1d as work group
    ret = clEnqueueNDRangeKernel(priv.queue, priv.kernel4, 2, NULL, global_size,
                                 local_size, 0, NULL, NULL);
    ...
    ret = clEnqueueReadBuffer(priv.queue, block_out, CL_TRUE, 0, size, in, 0,
                              NULL, NULL);
```

Two details are worth noticing. A `__local` argument is set with a size and a `NULL` pointer, because the host cannot touch local memory and only says how much to reserve. `CL_TRUE` makes the read *blocking*, which is the synchronisation point. Also notice what makes this slow, after section 1: one 16-coefficient block per launch, and buffers created and released on every call. Do it the other way round: allocate once, and launch with a global size covering *N* blocks.

有两个细节值得注意。`__local` 参数是用一个大小和 `NULL` 指针来设置的，因为主机碰不到局部内存，只需要告诉它预留多少。`CL_TRUE` 让读取变成*阻塞*的，这就是同步点。再结合第1节想一想这段代码为什么慢：每次启动只处理一个16系数的块，而且每次调用都创建和释放缓冲区。正确的做法相反：缓冲区只分配一次，启动时用覆盖 *N* 个块的全局大小。

#### Embedding the kernel source with `xxd` 用 `xxd` 嵌入kernel源码

OpenCL compiles kernels at run time from a source string. We do not want to ship and locate a `.cl` file, so CMake turns it into a C array at build time:

OpenCL在运行时从源码字符串编译kernel。我们不想随程序发布一个 `.cl` 文件再去找它，所以CMake在编译时把它转换成一个C数组：

```cmake
if(OpenCL_FOUND)
  SET(CLSOURCE_COMPILER xxd)
  ...
      ADD_CUSTOM_COMMAND(
          OUTPUT ${OUTPUT_FILE}
          COMMAND ${CLSOURCE_COMPILER} -i ${INPUT_FILE} | sed 's/[a-z_A-Z0-9]*opcl_cl/srcstr/g' > ${OUTPUT_FILE}
          DEPENDS ${INPUT_FILE}
          COMMENT "Compiling ${INPUT_FILE} to binary")
```

`xxd -i` writes `unsigned char <path_mangled_name>[] = {...}; unsigned int <name>_len = ...;`. The `sed` renames the variable to `srcstr` so the C code does not depend on the build path. `opcl.c` then does `#include "opcl.cl_xx.h"`. There is one trap: the array is **not NUL-terminated**, and "some runtimes still call strlen on the source even when a length is supplied" (commit `c451edb`). So the init copies it into a buffer one byte larger:

`xxd -i` 会输出 `unsigned char <按路径改写的名字>[] = {...}; unsigned int <名字>_len = ...;`。`sed` 把变量名统一改成 `srcstr`，这样C代码就不依赖编译路径了。然后 `opcl.c` 里 `#include "opcl.cl_xx.h"`。有一个陷阱：这个数组**没有以NUL结尾**，而"有些运行时即使给了长度，仍然会对源码调用strlen"（提交 `c451edb`）。所以初始化时把它拷贝到一个多一个字节的缓冲区里：

```c
    static char src_buf[sizeof(srcstr) + 1];
    const char *prog_src = src_buf;
    memcpy(src_buf, srcstr, sizeof(srcstr));
    src_buf[sizeof(srcstr)] = '\0';
```

---

### 4. The same idea in Vulkan compute 用Vulkan compute实现同样的想法

Vulkan is much more explicit than OpenCL. There is no run-time compiler for shaders: you hand the driver **SPIR-V**, a binary intermediate language. The shader [arch/vulkan/vulkan_idct.comp](https://github.com/junka/ffpic/blob/main/arch/vulkan/vulkan_idct.comp) is GLSL. CMake compiles it with `glslc` and then embeds it with `xxd`:

Vulkan比OpenCL显式得多。它没有运行时的着色器编译器，你交给驱动的是 **SPIR-V**，一种二进制中间语言。着色器 [arch/vulkan/vulkan_idct.comp](https://github.com/junka/ffpic/blob/main/arch/vulkan/vulkan_idct.comp) 是用GLSL写的，CMake先用 `glslc` 编译它，再用 `xxd` 嵌入：

```cmake
        COMMAND glslc -c ${SHADER} -fshader-stage=compute -o ${SPIRV_FILE}
        ...
        COMMAND xxd -i ${SPIRV_FILE} | sed "s/[_a-zA-Z0-9]*${SHADER_NAME}/${SHADER_NAME}/g" > ${HEADER_FILE}
```

`vk_idct.c` passes `vulkan_idct_spv` / `vulkan_idct_spv_len` to `vkCreateShaderModule`.

`vk_idct.c` 把 `vulkan_idct_spv` / `vulkan_idct_spv_len` 传给 `vkCreateShaderModule`。

The shader is the VP8 4x4 transform (the same arithmetic as `idct_4x4_16` in `utils/idct.c`), with a 4x4 work group and `shared` memory in place of OpenCL's `__local`:

这个着色器实现的是VP8 4x4变换（和 `utils/idct.c` 里的 `idct_4x4_16` 算法相同），工作组大小是4x4，用 `shared` 内存代替OpenCL的 `__local`：

```glsl
layout(local_size_x = 4, local_size_y = 4) in;
...
layout(push_constant) uniform PushConstants {
    int depth;
};

shared int tmp[16]; // Shared memory for intermediate results
...
    groupMemoryBarrier();
    barrier();
```

Here is how the vocabulary maps:

术语对照：

| OpenCL | Vulkan / GLSL | Metal |
|:--|:--|:--|
| work item | invocation | thread |
| work group | workgroup (`local_size_*`) | threadgroup |
| `__local` | `shared` | `threadgroup` |
| `barrier(CLK_LOCAL_MEM_FENCE)` | `barrier()` (+ memory barrier) | `threadgroup_barrier(...)` |
| `clSetKernelArg` | descriptor set + push constants | `setBuffer` / `setBytes` |
| `clEnqueueNDRangeKernel` | `vkCmdDispatch` | `dispatchThreadgroups` |
| `clFinish` / blocking read | `vkQueueWaitIdle` / fence | `waitUntilCompleted` |

The host side (`vulkan_init` in [arch/vulkan/vk_idct.c](https://github.com/junka/ffpic/blob/main/arch/vulkan/vk_idct.c)) goes like this: `dlopen` the loader → `vkCreateInstance` → choose a physical device → choose a queue family → `vkCreateDevice` with the needed features → command pool → shader module → descriptor set layout (binding 0 uniform input, binding 1 storage output) → pipeline layout with a push-constant range → `vkCreateComputePipelines` → buffers → descriptor pool and set. A call then records a command buffer:

主机端（[arch/vulkan/vk_idct.c](https://github.com/junka/ffpic/blob/main/arch/vulkan/vk_idct.c) 里的 `vulkan_init`）的流程是：`dlopen` 加载器 → `vkCreateInstance` → 选择物理设备 → 选择队列族 → 带上所需特性调用 `vkCreateDevice` → 命令池 → 着色器模块 → 描述符集布局（binding 0 是uniform输入，binding 1 是storage输出）→ 带push constant范围的管线布局 → `vkCreateComputePipelines` → 缓冲区 → 描述符池和描述符集。每次调用时录制一个命令缓冲区：

```c
    priv.vkCmdBindPipeline(priv.cmdbuffer, VK_PIPELINE_BIND_POINT_COMPUTE, priv.pipeline);
    priv.vkCmdBindDescriptorSets(priv.cmdbuffer, VK_PIPELINE_BIND_POINT_COMPUTE, priv.pipelineLayout, 0, 1, &priv.descriptorSet, 0, NULL);
    priv.vkCmdPushConstants(priv.cmdbuffer, priv.pipelineLayout, VK_SHADER_STAGE_COMPUTE_BIT, 0, sizeof(int), &bitdepth);
    priv.vkCmdDispatch(priv.cmdbuffer, 1, 1, 1);
    ...
    priv.vkQueueSubmit(priv.computeQueue, 1, &submitInfo, NULL);
    priv.vkQueueWaitIdle(priv.computeQueue);
```

#### Lessons learned the hard way 吃过亏才学到的教训

Commit `a53f169`, "vulkan: pick a real GPU and a compute queue, invalidate the result", is worth reading in full. It fixed five separate mistakes:

提交 `a53f169`（"vulkan: pick a real GPU and a compute queue, invalidate the result"）值得完整读一遍，它修复了五个不同的错误：

1. **Cache coherency.** The result buffer was `HOST_CACHED` without `HOST_COHERENT`, and it was read back without `vkInvalidateMappedMemoryRanges`, so the CPU could read stale cache lines. The fix keeps the memory type flags and invalidates when needed:

1. **缓存一致性。** 结果缓冲区是 `HOST_CACHED` 但不是 `HOST_COHERENT`，读回时又没有调用 `vkInvalidateMappedMemoryRanges`，CPU可能读到过期的缓存行。修复后保留了内存类型标志，在需要时做失效处理：

```c
    if (!(priv.b[1].flags & VK_MEMORY_PROPERTY_HOST_COHERENT_BIT)) {
        VkMappedMemoryRange range = { ... .size = VK_WHOLE_SIZE, };
        priv.vkInvalidateMappedMemoryRanges(priv.device, 1, &range);
    }
```

2. **Picking the device.** `physicalDevices[0]` could be llvmpipe or lavapipe, which are CPU implementations. The device is now ranked discrete (3) > integrated (2) > virtual (1), and a CPU implementation is never used: "it only runs the software transform slower than the CPU backends do".
3. **Picking the queue.** The test was `COMPUTE | TRANSFER`, and a transfer-only family passes that test. It now requires `VK_QUEUE_COMPUTE_BIT` and prefers a family *without* graphics, which is the dedicated compute engine where one exists.
4. **Validation layers** are now enabled only by `FFPIC_VK_VALIDATION`. Use them during development, because they catch exactly this kind of bug. The earlier commit `807d0b4` was found by them: the shader declares 16-bit storage, but the device had been created without the `StorageBuffer16BitAccess` features.
5. **Dead uploads.** "The shader never read the transform matrix that every call uploaded." The binding and the copy were removed.

2. **选择设备。** `physicalDevices[0]` 可能是 llvmpipe 或 lavapipe，它们都是用CPU实现的。现在设备按 独立显卡（3）> 集成显卡（2）> 虚拟GPU（1）排序，CPU实现永远不用："它只会比CPU后端更慢地跑同样的软件变换"。
3. **选择队列。** 原来的判断条件是 `COMPUTE | TRANSFER`，一个只支持传输的队列族也能通过。现在要求必须有 `VK_QUEUE_COMPUTE_BIT`，并且优先选*没有*图形能力的队列族，有的话那就是专用的计算引擎。
4. **验证层**现在只有设置了 `FFPIC_VK_VALIDATION` 才开启。开发时一定要打开，它专门抓这类bug。更早的提交 `807d0b4` 就是靠它发现的：着色器声明了16位存储，但创建设备时没有开启 `StorageBuffer16BitAccess` 特性。
5. **无用的上传。** "着色器从来没有读过每次调用都上传的变换矩阵。" 这个binding和拷贝都被删掉了。

The same commit also wired the Vulkan test into `test_dct`. It had never been built, because the test never saw `ENABLE_VULKAN`. Now it "compares 256 blocks bit for bit with idct_4x4_16". A GPU kernel follows the same rule as a SIMD kernel: it must equal the scalar reference exactly.

同一个提交还把Vulkan测试接进了 `test_dct`。之前它从来没被编译过，因为测试代码看不到 `ENABLE_VULKAN`。现在它"把256个块与 idct_4x4_16 逐比特比较"。GPU核心函数和SIMD核心函数遵守同一条规则：必须和标量参考实现完全相同。

---

### 5. And in Metal 再用Metal实现

[arch/metal/mtl_idct.metal](https://github.com/junka/ffpic/blob/main/arch/metal/mtl_idct.metal) takes a different and simpler design. **One thread owns one whole block**:

[arch/metal/mtl_idct.metal](https://github.com/junka/ffpic/blob/main/arch/metal/mtl_idct.metal) 采用了另一种更简单的设计：**一个线程负责一整个块**：

```metal
// One thread owns one whole block.  The blocks are independent, so there is
// nothing to share between threads - no threadgroup memory, no barriers - and
// a dispatch of N threads transforms N blocks laid out back to back.

kernel void idct_4x4(device short *blocks [[buffer(0)]],
                     constant uint &nblocks [[buffer(1)]],
                     uint gid [[thread_position_in_grid]])
{
    if (gid >= nblocks) {
        return;
    }
    device short *in = blocks + gid * 16;
```

Compare this with the OpenCL kernel. There, 16 work items cooperate on one block, so they need local memory and a barrier. Here each thread does the whole 4x4 in registers and the parallelism comes from *many blocks*. For small blocks this is usually the better choice. The `gid >= nblocks` guard exists because the dispatch rounds up to whole threadgroups.

和OpenCL kernel比较一下：那里16个工作项合作处理一个块，所以需要局部内存和屏障；这里每个线程在寄存器里完成整个4x4，并行度来自*大量的块*。对小块来说，这通常是更好的选择。`gid >= nblocks` 这个判断是必须的，因为dispatch会向上取整到完整的线程组。

The host side ([arch/metal/mtl_idct.m](https://github.com/junka/ffpic/blob/main/arch/metal/mtl_idct.m)) relies on unified memory. A `MTLResourceStorageModeShared` buffer is "the same pages for the CPU and the GPU", so input and output are plain `memcpy`. The shader is compiled from source at init with `newLibraryWithSource`, "since the command line tools ship no offline metal compiler". Like OpenCL, the source is embedded with `xxd -i`. Most importantly, it offers a **batch API**, `metal_idct_4x4_batch(blocks, nblocks)`, and it deliberately leaves `idct_8x8` empty: "Apple Silicon has no SSE2, so accl_find_idct8x8() would otherwise hand the apps a GPU round trip per block."

主机端（[arch/metal/mtl_idct.m](https://github.com/junka/ffpic/blob/main/arch/metal/mtl_idct.m)）依赖统一内存。`MTLResourceStorageModeShared` 缓冲区"对CPU和GPU来说是同一组内存页"，所以输入输出都只是普通的 `memcpy`。着色器在初始化时用 `newLibraryWithSource` 从源码编译，"因为命令行工具不带离线的metal编译器"；和OpenCL一样，源码也是用 `xxd -i` 嵌入的。最重要的是，它提供了**批处理接口** `metal_idct_4x4_batch(blocks, nblocks)`，并且故意不填 `idct_8x8`："Apple Silicon没有SSE2，否则 accl_find_idct8x8() 会让应用程序每个块都往返GPU一次。"

```objc
        NSUInteger groups = (nblocks + per_group - 1) / per_group;
        [enc dispatchThreadgroups:MTLSizeMake(groups, 1, 1)
            threadsPerThreadgroup:MTLSizeMake(per_group, 1, 1)];
        [enc endEncoding];
        [cb commit];
        [cb waitUntilCompleted];
```

That batch call is where the 0.47 ms vs 1.76 ms in section 1 comes from.

第1节里 0.47 毫秒对 1.76 毫秒的数据，就来自这个批处理调用。

---

### 6. How `arch/accl.c` picks a backend `arch/accl.c` 如何选择后端

Every backend, CPU or GPU, fills the same small table:

每个后端，不管是CPU还是GPU，填写的都是同一张小表：

```c
struct accl_ops {
    void (*idct_4x4)(int16_t *in, int bitdepth);
    void (*idct_8x8)(int16_t *in, int bitdepth);
    enum simd_type type;
    TAILQ_ENTRY(accl_ops) next;
};
```

Selection works like this:

选择过程如下：

- **Registration means availability.** A backend calls `accl_ops_register()` only after its init has fully succeeded, so a failed GPU init leaves nothing behind. Registering the same ops twice is a no-op, because inserting an entry that is already on the list "would link it to itself".
- **Two init levels.** `accl_ops_init_cpu()` (library) registers AVX2 then SSE2. `accl_ops_init()` (apps) adds OpenCL, Vulkan and Metal after them, each under `#ifdef ENABLE_OPENCL` / `ENABLE_VULKAN` / `ENABLE_METAL`, which CMake defines only when it finds the SDK.
- **Ask for a capability.** `accl_find_idct8x8()` returns the first registered backend whose `idct_8x8` is non-NULL. CPU backends are registered first, so they win. `accl_find(type)` gets a specific backend, which is what the tests use.

- **注册即可用。** 后端只有在初始化完全成功之后才调用 `accl_ops_register()`，所以GPU初始化失败不会留下任何东西。重复注册同一个ops不会有任何效果，因为把已在链表里的项再插一次"会让它链接到自己"。
- **两级初始化。** `accl_ops_init_cpu()`（库）依次注册AVX2和SSE2；`accl_ops_init()`（应用程序）在它们之后再加上OpenCL、Vulkan、Metal，分别包在 `#ifdef ENABLE_OPENCL` / `ENABLE_VULKAN` / `ENABLE_METAL` 里，CMake只有在找到对应SDK时才定义这些宏。
- **按能力查询。** `accl_find_idct8x8()` 返回第一个 `idct_8x8` 不为NULL的已注册后端。CPU后端先注册，所以它们优先。`accl_find(type)` 按类型取指定的后端，测试里用的就是它。

| backend | registered by | `idct_4x4` | `idct_8x8` | bit-exact test in `test_dct` |
|:--|:--|:--|:--|:--|
| SSE2 | `accl_ops_init_cpu` | VP8 | JPEG | yes |
| AVX2 (`avx.c`) | `accl_ops_init_cpu` | HEVC-style 4x4 | — | — |
| OpenCL | `accl_ops_init` | HEVC DST-VII | — | no |
| Vulkan | `accl_ops_init` | VP8 | — | yes, 256 blocks |
| Metal | `accl_ops_init` | VP8 (+ batch API) | — | yes, 5000 blocks |

This is a teaching codebase, so the table is honest: the 4x4 slot does not mean the same thing in every backend. Before a decoder can use that slot from a GPU backend, the backends need one agreed contract, as the SSE2 bug in [Lesson16](Lesson16) showed. At the moment the only decoder caller of the 4x4 slot (`format/webp.c`) keeps `ops = NULL`.

这是一个教学代码库，所以这张表如实列出了现状：4x4这个接口在不同后端里含义并不相同。在解码器能从GPU后端使用这个接口之前，各后端必须先统一接口约定，正如[Lesson16](Lesson16)里那个SSE2 bug所示。目前唯一调用4x4接口的解码器（`format/webp.c`）仍然让 `ops = NULL`。

---

### Exercises 练习

1. Add a bit-exact OpenCL test to `tests/test_dct.c`, modelled on the Vulkan one. Fix the kernel until it passes.
2. Change `opcl_idct_4x4_amd` into a batch call: allocate the buffers once in init, and launch `global_size = {4, 4*N}`. Measure 1, 100 and 100000 blocks per call. Where is the break-even point?
3. In `vulkan_idct.comp`, every one of the 16 invocations computes the first pass for its `x`, so each column is computed four times. Rewrite it as one invocation per block (the Metal design) and compare.
4. Why does the SSE2 8x8 beat every GPU backend in the JPEG decoder? Answer using the five steps in section 1.

1. 参照Vulkan的测试，给 `tests/test_dct.c` 加一个OpenCL的逐比特测试，修改kernel直到测试通过。
2. 把 `opcl_idct_4x4_amd` 改成批处理：缓冲区在初始化时只分配一次，启动时用 `global_size = {4, 4*N}`。分别测量每次调用处理1个、100个、100000个块的情况。盈亏平衡点在哪里？
3. 在 `vulkan_idct.comp` 里，16个invocation都会为自己的 `x` 计算第一遍，所以每一列被重复计算了四次。把它改写成每个invocation处理一个块（Metal的设计），再做比较。
4. 为什么在JPEG解码器里SSE2 8x8能胜过所有GPU后端？用第1节的五个步骤来回答。

---

Next: [Lesson18](Lesson18), running the pipeline backwards (encoders) and a decoder whose transform is a neural network.

下一课：[Lesson18](Lesson18)，把流程反过来运行（编码器），以及一个变换是神经网络的解码器。
