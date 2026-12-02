continued from [Lesson15](Lesson15)

### Lesson16: simple SIMD acceleration for decoding and performance debug 简单的SIMD解码加速与性能调试

In Lessons 6 to 15 we wrote decoders that are correct: JPEG, VP8 and HEVC give the same pixels as the reference decoders. Now we want them to be fast. This lesson covers two skills. First, finding where the time actually goes. Second, rewriting those few hot functions with SIMD (Single Instruction, Multiple Data) while keeping every output bit the same.

在第6到第15课里，我们写出了正确的解码器：JPEG、VP8、HEVC都能解出和参考解码器一样的像素。现在我们希望它们更快。这一课讲两件事：第一，找到时间到底花在哪里；第二，用SIMD（单指令多数据）重写那几个热点函数，同时保证输出的每一个比特都不变。

---

### 1. Measure first 先测量，再优化

Never guess where a decoder is slow. A profiler interrupts the program many times per second and records which function is running at that moment. A function that shows up in 30% of the samples used about 30% of the CPU time. This is called sample-based profiling. It costs almost nothing at run time and needs no changes to the code. A build with `-g` (and `-fno-omit-frame-pointer` for good call stacks) is enough.

不要去猜解码器慢在哪里。性能分析器（profiler）每秒会多次打断程序，记录当时正在运行的函数。如果一个函数出现在30%的采样里，它大约就占了30%的CPU时间。这叫做基于采样的分析。它几乎没有运行时开销，也不需要改代码，只要用 `-g` 编译（再加上 `-fno-omit-frame-pointer` 可以得到完整的调用栈）就行。

On Linux use `perf`; on macOS use Instruments (its Time Profiler), or its command line form `xctrace`:

Linux 上用 `perf`；macOS 上用 Instruments 里的 Time Profiler，或者它的命令行版本 `xctrace`：

```bash
# Linux
perf record -g ./build/picinfo tests/data/some.heic
perf report                     # sorted by self time; press Enter to expand callers

# macOS
xctrace record --template 'Time Profiler' --launch -- ./build/picinfo tests/data/some.heic
open *.trace                    # opens in Instruments
```

The author has done exactly this here. Commit `716058a` ("hevc: parse coding unit with stack variable according to xctrace result to speedup") came from an `xctrace` profile of the HEVC decoder.

作者在这个项目里就是这么做的。提交 `716058a`（"hevc: parse coding unit with stack variable according to xctrace result to speedup"）就是根据 `xctrace` 对HEVC解码器的分析结果做的优化。

Two columns matter in a report. **Self** time is spent in the function's own instructions. **Total** (inclusive) time also counts the functions it calls. Optimise functions with high self time. A function with high total time only tells you which part of the call tree is expensive.

报告里有两列很重要。**Self**（自身）时间是函数自己的指令花的时间。**Total**（包含）时间还算上它调用的子函数。要优化的是自身时间高的函数；总时间高的函数只是告诉你，调用树里哪一支开销大。

#### Why the same few kernels always win 为什么总是那几个核心函数

A rough cost model helps here. Entropy decoding (Huffman, CABAC, boolean decoder, rANS) runs once per *symbol*. Most coefficients are zero and are never coded, so there are few symbols. The stages after it run once per *pixel* or per *coefficient*, for every pixel, whether or not anything was coded:

一个粗略的成本模型就能解释。熵解码（Huffman、CABAC、布尔解码、rANS）是每个*符号*执行一次。大部分系数是0，根本没有被编码，所以符号数量不多。熵解码之后的步骤是每个*像素*或每个*系数*都要执行，不管那里有没有编码数据：

- **dequantisation**: one multiply per coefficient;
- **inverse transform (IDCT/DST)**: an 8x8 block done as two passes of eight 8-tap dot products, 1024 multiply-adds for 64 pixels if done naively;
- **intra prediction**: fill every block from its neighbours;
- **colour conversion**: YUV to RGB, about 4 multiply-adds per pixel;
- **NN convolution** (the neural codec in [Lesson18](Lesson18)): `cin × k × k` multiply-adds per output value, millions of them.

- **反量化**：每个系数一次乘法；
- **反变换（IDCT/DST）**：一个8x8块要做两遍，每遍是8个8抽头的点积，直接实现的话64个像素要1024次乘加；
- **帧内预测**：每个块都要从邻居填充；
- **色彩转换**：YUV转RGB，每个像素大约4次乘加；
- **神经网络卷积**（[Lesson18](Lesson18)里的神经编解码器）：每个输出值要 `cin × k × k` 次乘加，总数是百万级的。

These stages are regular: the same arithmetic on independent data with no branches. That is exactly the kind of code SIMD makes fast. The commit messages in this repository give real numbers. The scalar `idct_8x8_16` was "around 13% of a JPEG decode" (commit `33c9273`). In the neural codec, "profiling put g_s at 11.7 s of a 12 s decode" (commit `34d9616`). Later, the residual blocks were "3.1 s of the 4.2 s subpel+res total" (commit `84f25df`).

这些步骤非常规整：对相互独立的数据做相同的运算，没有分支。这正是SIMD最擅长加速的代码。仓库的提交信息里有真实数据：标量 `idct_8x8_16` 占"JPEG解码约13%"（提交 `33c9273`）；在神经编解码器中，"profiling put g_s at 11.7 s of a 12 s decode"（提交 `34d9616`）；后来残差块占了"subpel+res 总共4.2秒中的3.1秒"（提交 `84f25df`）。

Notice the 13%. Even if you made the JPEG IDCT infinitely fast, the decode would only get 13% faster. This is Amdahl's law. After the SSE2 8x8 IDCT landed, the JPEG decode was only "1.04x on a busy photo … 1.08x on flat images" faster end to end, even though "the transform on its own is 2.1x faster". Always report both numbers: the kernel speed-up and the end-to-end speed-up.

注意这个13%。就算把JPEG的IDCT优化到无限快，整体解码也只能快13%，这就是Amdahl定律。SSE2 8x8 IDCT合入之后，JPEG整体解码只快了"繁杂照片1.04倍……平坦图像1.08倍"，尽管"变换本身快了2.1倍"。所以两个数字都要报告：核心函数的加速比，和端到端的加速比。

#### Timing honestly 诚实地计时

The machine is noisy: turbo boost, thermal throttling, other processes. The NIC commits use *interleaved A/B runs*: old, new, old, new on the same input, with each run reported. For example `913afc9`: "old 3.95 / 3.93 / 3.99 s, new 3.32 / 3.34 / 3.37 s". If the ranges overlap, you have not measured a speed-up.

机器的状态会抖动：睿频、过热降频、其他进程。NIC 的提交都用*交替A/B测试*：同一个输入，旧、新、旧、新地轮流运行，每次结果都列出来。例如 `913afc9`："old 3.95 / 3.93 / 3.99 s, new 3.32 / 3.34 / 3.37 s"。如果两组数值的范围重叠，那你并没有测出加速。

---

### 2. SIMD in one page 一页讲清SIMD

An x86 CPU has wide registers. SSE2 has sixteen 128-bit `xmm` registers and AVX2 has sixteen 256-bit `ymm` registers. One register can hold several numbers, called **lanes**. A single instruction then works on all lanes at once:

x86 CPU 有宽寄存器：SSE2 有16个128位的 `xmm` 寄存器，AVX2 有16个256位的 `ymm` 寄存器。一个寄存器可以放好几个数，每个数叫一个**通道（lane）**，一条指令就能同时处理所有通道：

| register | int8 | int16 | int32 / float | int64 / double |
|:--|--:|--:|--:|--:|
| `__m128i` / `__m128` (SSE2) | 16 | 8 | 4 | 2 |
| `__m256i` / `__m256` (AVX2) | 32 | 16 | 8 | 4 |

In C we do not write assembly. We call **intrinsics** from `<immintrin.h>`. Their names follow a pattern: `_mm_` is 128-bit and `_mm256_` is 256-bit, followed by the operation, then the lane type (`epi16` = packed signed 16-bit, `epi32`, `ps` = packed float, `si128`/`si256` = the whole register as bits). So `_mm256_add_epi32(a, b)` adds eight int32 pairs. The compiler takes care of register allocation.

在C里我们不写汇编，而是调用 `<immintrin.h>` 里的**内建函数（intrinsics）**。命名是有规律的：`_mm_` 表示128位，`_mm256_` 表示256位，然后是操作名，最后是通道类型（`epi16` 表示打包的有符号16位整数，`epi32` 同理，`ps` 表示打包的float，`si128`/`si256` 表示把整个寄存器当作一串比特）。所以 `_mm256_add_epi32(a, b)` 就是把8对int32相加。寄存器分配由编译器负责。

Rules of thumb that matter for codecs:

对编解码器来说最重要的几条经验：

- **Vertical operations are cheap and horizontal ones are not.** Adding lane *i* of `a` to lane *i* of `b` takes one instruction. Summing all lanes of one register takes a chain of shuffles and adds. Arrange the data so the work is vertical, and do the horizontal reduction once at the end.
- **Loads: aligned vs unaligned.** `_mm256_load_si256` requires a 32-byte-aligned address and faults otherwise. `_mm256_loadu_si256` accepts any address and costs about the same on modern CPUs. Use `loadu` unless you control the allocation.
- **Widening multiplies are rare.** SSE2 has `_mm_madd_epi16`: multiply eight int16 pairs to int32, then add adjacent pairs, giving four int32. As the SSE2 IDCT comment says, it is "the only 16x16 -> 32 multiply SSE2 has". Many kernels are designed around it.
- **AVX2 is two 128-bit halves.** Most shuffles (`_mm256_shuffle_epi32`, `unpacklo/hi`) work inside each 128-bit half separately. Crossing the halves needs `permute4x64` / `permutevar8x32`.

- **纵向运算便宜，横向运算昂贵。** 把 `a` 的第 *i* 通道和 `b` 的第 *i* 通道相加只要一条指令；而把一个寄存器里所有通道加起来要一串shuffle和add。安排好数据，让计算都是纵向的，横向归约只在最后做一次。
- **对齐和非对齐加载。** `_mm256_load_si256` 要求地址32字节对齐，否则程序会崩溃；`_mm256_loadu_si256` 接受任意地址，在现代CPU上开销几乎一样。除非内存分配由你控制，否则都用 `loadu`。
- **扩宽乘法很少。** SSE2 有 `_mm_madd_epi16`：8对int16相乘得到int32，再把相邻两个相加，得到4个int32。正如SSE2 IDCT的注释所说，这是"SSE2唯一的16x16 -> 32乘法"。很多核心函数都是围绕它设计的。
- **AVX2是两个128位的半边。** 大部分shuffle（`_mm256_shuffle_epi32`、`unpacklo/hi`）只在各自的128位半边内部工作，要跨半边就得用 `permute4x64` / `permutevar8x32`。

---

### 3. Real kernels in this repo 仓库里真实的核心函数

The SIMD code lives in `arch/x86/`:

SIMD 代码都在 `arch/x86/` 下：

| file | what | used by |
|:--|:--|:--|
| [arch/x86/sse2.c](https://github.com/junka/ffpic/blob/main/arch/x86/sse2.c) | SSE2 8x8 IDCT (JPEG), SSE2 4x4 VP8 transform | JPEG via `accl_find_idct8x8()` |
| [arch/x86/avx.c](https://github.com/junka/ffpic/blob/main/arch/x86/avx.c) | AVX2 4x4 transform via `madd_epi16` | `accl_ops` registry |
| [arch/x86/idct.c](https://github.com/junka/ffpic/blob/main/arch/x86/idct.c) | HEVC DST-VII 4x4, DCT-II 4x4 / 8x8 | `utils/idct.c`, `coding/hevc_recon.c` |
| [arch/x86/predict.c](https://github.com/junka/ffpic/blob/main/arch/x86/predict.c) | HEVC intra DC and planar | `coding/predict.c` |
| [arch/x86/quant.c](https://github.com/junka/ffpic/blob/main/arch/x86/quant.c) | HEVC plain-scaling dequant (8.6.3) | `coding/hevc_recon.c` |
| [arch/x86/colorspace.c](https://github.com/junka/ffpic/blob/main/arch/x86/colorspace.c) | YUV→BGRA, 8/16-bit, 4:2:0/4:2:2/4:4:4 | `utils/colorspace.c` |

#### 3.1 SSE2 8x8 IDCT for JPEG

Recall [Lesson7](Lesson7). The scalar IDCT multiplies the block by the 13-bit matrix `idct_transform_p13`, first by columns and then by rows. The SSE2 version puts **the eight columns in the eight 16-bit lanes**. One pass then becomes "scalar matrix entry × vector of eight columns", and nothing has to be transposed. `madd_epi16` handles two taps at a time once two input rows are interleaved:

回忆一下[Lesson7](Lesson7)：标量IDCT用13位精度的矩阵 `idct_transform_p13` 先乘列、再乘行。SSE2版本把**8个列放进8个16位通道**，于是一遍计算就变成了"矩阵的一个标量元素 × 8列组成的向量"，不需要任何转置。把两行输入交错排列以后，`madd_epi16` 一次就能处理两个抽头：

```c
for (int p = 0; p < 4; p++) {
    lo[p] = _mm_unpacklo_epi16(in[2 * p], in[2 * p + 1]);
    hi[p] = _mm_unpackhi_epi16(in[2 * p], in[2 * p + 1]);
}
for (int y = 0; y < 8; y++) {
    __m128i a = _mm_setzero_si128();
    __m128i b = _mm_setzero_si128();

    for (int p = 0; p < 4; p++) {
        a = _mm_add_epi32(a, _mm_madd_epi16(lo[p], idct8_mat[y * 4 + p]));
        b = _mm_add_epi32(b, _mm_madd_epi16(hi[p], idct8_mat[y * 4 + p]));
    }
```

`idct8_mat[y*4+p]` holds the pair `(M[y][2p], M[y][2p+1])` broadcast to every lane. It is built once from the *same* `idct_transform_p13` table the scalar code uses, so the two paths cannot use different constants.

`idct8_mat[y*4+p]` 存的是矩阵元素对 `(M[y][2p], M[y][2p+1])`，广播到了所有通道。它是从标量代码使用的*同一张* `idct_transform_p13` 表构造出来的，所以两条路径不可能用了不同的常数。

Two details make the result exact rather than approximately right. (1) The scalar stores the intermediate in an `int16` array, so the SSE2 code also truncates to 16 bits between the passes (`_mm_slli_epi32(a, 16)` then `_mm_srai_epi32(..., 16)`). (2) The scalar has a shortcut for blocks whose AC terms are all zero. The SIMD version needs the same shortcut, because otherwise "the 'optimised' path would be slower than the one it replaces on flat images".

有两个细节让结果完全一致，而不只是近似。(1) 标量代码把中间结果存在 `int16` 数组里，所以SSE2代码在两遍之间也截断到16位（先 `_mm_slli_epi32(a, 16)` 再 `_mm_srai_epi32(..., 16)`）。(2) 标量代码对AC全为0的块有一个快捷路径，SIMD版本也要有同样的快捷路径，否则"在平坦图像上，'优化过的'路径反而比它替代的路径更慢"。

#### 3.2 The SSE2 4x4 VP8 transform: a contract bug 一个接口约定的bug

`x86_idct_4x4_sse2_16bit` is a port of libwebp's SSE2 code. Commit `035735e` found that it still ended like libwebp's `TransformOne`: it loaded the block again and *added* the transform result to it. That is "prediction plus residual". But the `accl_ops` slot promises a bare inverse transform, so "every block had its own coefficients added back into its residual". The bug survived because nothing tested the SSE2 slot. The lesson: write down what a kernel's interface promises, and test the kernel against the scalar function behind the same interface.

`x86_idct_4x4_sse2_16bit` 移植自 libwebp 的SSE2代码。提交 `035735e` 发现它的结尾仍然是 libwebp 的 `TransformOne`：把块重新读进来，再把变换结果*加*上去，也就是"预测加残差"。但 `accl_ops` 这个接口承诺的是单纯的反变换，结果"每个块都把自己的系数加回到了残差里"。这个bug能存活下来，是因为没有任何测试覆盖SSE2这个接口。教训是：把一个核心函数的接口约定写清楚，并且通过同一个接口去和标量函数做对比测试。

#### 3.3 AVX2 HEVC inverse transform 

HEVC transforms use int32 intermediates, so `arch/x86/idct.c` works in eight int32 lanes. For the 8x8 DCT-II, one column fills one `ymm` register. Each input coefficient is broadcast and multiplied by one basis row:

HEVC变换的中间结果是int32，所以 `arch/x86/idct.c` 使用8个int32通道。对于8x8 DCT-II，一列正好填满一个 `ymm` 寄存器。每个输入系数被广播出去，再乘以一行基向量：

```c
    for (int j = 0; j < 8; j++) {
        __m256i bj = _mm256_set1_epi32(x[j]);
        __m256i cf = _mm256_loadu_si256((const __m256i *)coef[j]);
        acc = _mm256_add_epi32(acc, _mm256_mullo_epi32(bj, cf));
    }
```

The header comment checks the range before relying on int32: "the worst-case intermediate is sum = 8 * 90 * 2^20 ≈ 755M << 2^31". Do this check for every SIMD kernel, because narrower lanes are usually where the speed comes from, and overflow is usually where the bugs come from.

文件头的注释在使用int32之前先检查了数值范围："最坏情况的中间值是 8 * 90 * 2^20 ≈ 755M，远小于 2^31"。每个SIMD核心函数都要做这种检查：更窄的通道往往是速度的来源，而溢出往往是bug的来源。

#### 3.4 Dequant: when an instruction does not exist 反量化：当指令不存在时

HEVC dequant computes `coeff * C`, which can reach about 9.7e9, so it needs int64. AVX2 has `_mm256_mul_epi32`, which multiplies the even int32 lanes into int64. The kernel calls it twice, the second time on the input shifted down by 32 bits. Then it needs an *arithmetic* (sign-filling) right shift on int64, and AVX2 has none: `srai_epi64` only arrived with AVX-512. So `arch/x86/quant.c` builds one:

HEVC反量化要计算 `coeff * C`，结果可达约9.7e9，所以需要int64。AVX2 有 `_mm256_mul_epi32`，它把偶数号int32通道相乘得到int64。核心函数调用了它两次，第二次是对右移32位之后的输入。接下来需要对int64做*算术*右移（高位补符号位），但AVX2没有这条指令，`srai_epi64` 要到AVX-512才有。所以 `arch/x86/quant.c` 自己拼了一个：

```c
/* Signed 64-bit right shift, n in [1, 63].  AVX2 only offers srli_epi64,
 * which fills with zeros, so the sign bits have to be put back by hand:
 * arithmetic == logical | (sign_mask << (64 - n)). */
static inline __m256i srai_epi64_avx2(__m256i v, int n)
{
    __m256i sign = _mm256_cmpgt_epi64(_mm256_setzero_si256(), v);
    __m256i srl  = _mm256_srli_epi64(v, n);
    __m256i fill = _mm256_slli_epi64(sign, 64 - n);
    return _mm256_or_si256(srl, fill);
}
```

`cmpgt(0, v)` gives all ones in the negative lanes. Shifted left by `64-n`, those ones fill exactly the top `n` bits that the logical shift cleared. Look up the instruction set before you design a kernel. The Intel Intrinsics Guide is the reference.

`cmpgt(0, v)` 在负数通道里得到全1，左移 `64-n` 位之后，正好填上逻辑右移清零的那高 `n` 位。设计核心函数之前，先查清楚指令集里有什么。Intel Intrinsics Guide 是标准参考资料。

#### 3.5 Colour conversion and FMA contraction 色彩转换与FMA融合

`cs_yuv_to_bgra_avx2` computes in float, like the scalar code. There is a trap here. The project builds with `-march=native`, and on a CPU with FMA, GCC *contracts* the scalar `a*b + c` into one fused multiply-add, which rounds only once. Intrinsics are not contracted. So a SIMD kernel written as `_mm256_add_ps(_mm256_mul_ps(...))` rounds twice and can differ in the last bit. The kernel therefore follows whatever the compiler does to the scalar code:

`cs_yuv_to_bgra_avx2` 和标量代码一样用float计算。这里有一个陷阱：项目用 `-march=native` 编译，在支持FMA的CPU上，GCC会把标量的 `a*b + c` *融合*成一条乘加指令，只舍入一次。而内建函数不会被融合。所以如果SIMD代码写成 `_mm256_add_ps(_mm256_mul_ps(...))`，就会舍入两次，最后一位可能不同。因此这个核心函数跟着编译器对标量代码的处理方式走：

```c
#ifdef __FMA__
    __m256 yy = _mm256_fmadd_ps(yf, yscale, yoff);
    ...
    *R = _mm256_fmadd_ps(rv, vv, yy);
#else
    __m256 yy = _mm256_add_ps(_mm256_mul_ps(yf, yscale), yoff);
    ...
    *R = _mm256_add_ps(yy, _mm256_mul_ps(rv, vv));
#endif
```

The rounding also copies the scalar `(T)(v + 0.5f)` step by step: add 0.5, clamp with min/max, then truncate with `cvttps`. "Bit-exact" means the same operations in the same order with the same rounding.

舍入也一步步照搬标量的 `(T)(v + 0.5f)`：先加0.5，用min/max截断范围，再用 `cvttps` 向零取整。"逐比特一致"意味着：相同的运算、相同的顺序、相同的舍入。

---

### 4. Dispatch: compile time and run time 分派：编译期与运行期

There are two gates. At **compile time**, `-march=native` defines `__AVX2__`, `__SSE2__`, `__FMA__`, `__AVXVNNI__` according to the build machine. Every kernel source is wrapped in `#ifdef __AVX2__ … #endif`, so on other targets it compiles to nothing. At **run time**, a binary built on a new CPU might run on an older one, so the call site also asks the CPU:

有两道关卡。**编译期**：`-march=native` 根据编译机器定义 `__AVX2__`、`__SSE2__`、`__FMA__`、`__AVXVNNI__` 等宏，每个核心函数的源文件都包在 `#ifdef __AVX2__ … #endif` 里，在其他平台上编译出来就是空的。**运行期**：在新CPU上编译的程序可能会在旧CPU上运行，所以调用点还要再问一次CPU：

```c
/* utils/idct.c */
void idct_4x4_hevc(const int32_t *in, int32_t *out, int bitdepth, bool epp)
{
#ifdef __AVX2__
    if (__builtin_cpu_supports("avx2")) {
        idct_4x4_hevc_avx2(in, out, bitdepth, epp);
        return;
    }
#endif
    int bdShift = MAX(20 - bitdepth, (epp ? 11 : 0));
    ...
```

The scalar body stays right below the dispatch. It is the fallback and also the reference implementation. The same pattern appears in `utils/colorspace.c`, `coding/predict.c` and `coding/hevc_recon.c`.

标量代码就留在分派代码的下面，它既是后备路径，也是参考实现。同样的写法出现在 `utils/colorspace.c`、`coding/predict.c` 和 `coding/hevc_recon.c` 里。

The older JPEG/VP8 transforms use a registry instead, in [arch/accl.c](https://github.com/junka/ffpic/blob/main/arch/accl.c). Each backend fills a `struct accl_ops` (`idct_4x4`, `idct_8x8`, `type`) and calls `accl_ops_register()`. The library calls `accl_ops_init_cpu()`, which registers only SSE2/AVX2. A decoder then asks for a capability rather than for a backend by name:

较早的 JPEG/VP8 变换用的是注册表，见 [arch/accl.c](https://github.com/junka/ffpic/blob/main/arch/accl.c)。每个后端填好一个 `struct accl_ops`（`idct_4x4`、`idct_8x8`、`type`），然后调用 `accl_ops_register()`。库内部调用的是 `accl_ops_init_cpu()`，只注册 SSE2/AVX2。解码器要的是某种能力，而不是按名字指定某个后端：

```c
/* format/jpg.c */
    struct accl_ops *acc = accl_find_idct8x8();
    ...
                            acc->idct_8x8(&blk[k][64 * (vi * h + hi)], 8);
```

[Lesson17](Lesson17) explains why the GPU backends are registered only by `accl_ops_init()` in the applications.

为什么GPU后端只由应用程序通过 `accl_ops_init()` 注册，见[Lesson17](Lesson17)。

---

### 5. Bit-exactness discipline 逐比特一致的纪律

A decoder has a correct answer, so "it looks the same" is not good enough. The rule in this repo is that **every SIMD kernel must equal its scalar reference bit for bit**. Commit `a89c699` (the AVX2 HEVC kernels) describes how this was checked:

解码器有唯一正确的答案，"看起来一样"是不够的。这个仓库的规则是：**每个SIMD核心函数都必须和它的标量参考实现逐比特相同**。提交 `a89c699`（AVX2 HEVC核心函数）描述了验证方法：

> Four targeted SIMD kernels, each bit-exact with its scalar reference (verified on all 54 HEVC/BPG samples in tests/data by comparing a -march=native build against a -mno-avx2 build, plus per-kernel randomised bit-exactness harnesses) and clean under -Werror -Wall -Wextra -pedantic

The recipe, which you can reuse:

可以照搬的做法：

1. **Two builds, same input.** One with `-march=native` and one with `-mno-avx2` (the scalar path). Decode every sample with both and compare the output byte for byte. Use a fresh build directory for each.
2. **A randomised harness per kernel.** Random inputs, scalar vs SIMD, zero tolerance. Include the edge cases: DC-only blocks, full-range values, sizes that are not a multiple of the vector width. `tests/test_dct.c` does this for the SSE2 slots; commit `33c9273` reports for the 8x8 that "no value differs over 8192 random coefficient blocks".
3. **A switch to force the scalar path** at run time. The NIC code reads `NIC_NO_SIMD`, so A/B checks need no rebuild.
4. **Cross-compile for a non-x86 target** (aarch64) to prove the guards hide everything.

1. **两次编译，同一份输入。** 一次用 `-march=native`，一次用 `-mno-avx2`（走标量路径）。用两个版本解码所有样本，逐字节比较输出。每个版本用一个全新的编译目录。
2. **每个核心函数一个随机测试。** 随机输入，标量对比SIMD，零容差。要包括边界情况：只有DC的块、满量程的值、不是向量宽度整数倍的尺寸。`tests/test_dct.c` 对SSE2的两个接口就是这样测的；提交 `33c9273` 对8x8报告说"8192个随机系数块中没有一个值不同"。
3. **运行时强制走标量路径的开关。** NIC代码读取 `NIC_NO_SIMD`，做A/B检查不用重新编译。
4. **交叉编译到非x86平台**（aarch64），证明宏保护把所有相关代码都挡住了。

---

### 6. Pitfalls actually hit here 在这里真实踩过的坑

These all happened in this repository. Each one is a short lesson.

下面这些都在这个仓库里真实发生过，每一个都是一堂小课。

**(1) `#include <immintrin.h>` outside the guard.** The four AVX2 files first included the header *before* `#ifdef __AVX2__`. On arm64 (macOS CI) the header itself fails with "This header is only meant to be used on x86 and x64 architecture". Commit `958c579` moved the include inside the guard. `arch/x86/x86.h` had already been fixed the same way earlier (`382cd94`) with `#if defined(__i386__) || defined(__x86_64__)`.

**(1) `#include <immintrin.h>` 写在了宏保护外面。** 四个AVX2文件一开始把这个头文件写在 `#ifdef __AVX2__` *之前*。在arm64（macOS CI）上，头文件本身就会报错："This header is only meant to be used on x86 and x64 architecture"。提交 `958c579` 把它移到了宏保护里面。更早之前 `arch/x86/x86.h` 也用同样的方式修过（`382cd94`），用的是 `#if defined(__i386__) || defined(__x86_64__)`。

**(2) Helpers guarded by the wrong macro.** The VNNI GEMM helpers were compiled whenever `__AVX2__` was defined, but only *called* under `__AVXVNNI__`. On an AVX2 machine without VNNI, `-Werror` turned "unused function" into a build failure. The fix (also in `958c579`) wraps the helpers in `#if defined(__AVXVNNI__)`. The rule: guard a helper with the same macro as its callers.

**(2) 辅助函数用错了宏。** VNNI GEMM辅助函数只要定义了 `__AVX2__` 就会编译，但只在 `__AVXVNNI__` 下才被*调用*。在有AVX2但没有VNNI的机器上，`-Werror` 把"未使用的函数"变成了编译失败。修复（同样在 `958c579`）是用 `#if defined(__AVXVNNI__)` 把它们包起来。规则：辅助函数的宏保护要和调用者一致。

**(3) Misaligned `int16_t*` from a packed struct.** `TransCoeffLevel` lives in a `#pragma pack(1)` struct, so the coefficient block can start at an odd address. Reading it through `int16_t *` is undefined behaviour in C even if x86 hardware tolerates it. A UBSan build (`-DFFPIC_ENABLE_SANITIZERS=ON`) "aborted test_fuzz_regress and every BPG sample on it". Commit `f0d2f4d` changed the kernel to take a byte pointer and `memcpy` each value:

**(3) 来自packed结构体的未对齐 `int16_t*`。** `TransCoeffLevel` 位于一个 `#pragma pack(1)` 结构体里，所以系数块的起始地址可能是奇数。在C语言里通过 `int16_t *` 读它是未定义行为，哪怕x86硬件能容忍。UBSan构建（`-DFFPIC_ENABLE_SANITIZERS=ON`）"在 test_fuzz_regress 和所有BPG样本上都中止了"。提交 `f0d2f4d` 把核心函数改成接收字节指针，用 `memcpy` 读取每个值：

```c
/* TransCoeffLevel lives in a #pragma pack(1) struct, so the coefficients
 * need not be 2-byte aligned: read them through memcpy, not an int16_t *. */
static inline int32_t coeff_at(const uint8_t *base, int i)
{
    int16_t c;
    memcpy(&c, base + (size_t)i * sizeof(c), sizeof(c));
    return c;
}
```

"the compiler still emits a plain 16 bit load", so the fix costs nothing. `memcpy` is the portable way to say "load these bytes as this type".

"编译器仍然生成一条普通的16位加载指令"，所以这个修复没有代价。`memcpy` 是表达"把这些字节当作某个类型读出来"的可移植写法。

**(4) A missing instruction** (`srai_epi64`, section 3.4) and **(5) FMA contraction** (section 3.5) are the two arithmetic traps. (An early AVX2 4x4 also segfaulted on an aligned load of unaligned data, `8437110`; today `avx.c` uses aligned loads only on its own `aligned(32)` constants.)

**(4) 缺失的指令**（`srai_epi64`，见3.4节）和 **(5) FMA融合**（见3.5节）是两个算术陷阱。（早期的AVX2 4x4还曾因为对未对齐数据使用对齐加载而段错误，见 `8437110`；现在 `avx.c` 只对自己声明为 `aligned(32)` 的常量使用对齐加载。）

---

### 7. Advanced: int8 convolutions for the neural codec 进阶：神经编解码器的int8卷积

The NIC decoder ([Lesson18](Lesson18)) spends nearly all its time in convolutions. Its history in `git log --format='%h %s' -- arch/x86 coding/nic_int.c` is a small optimisation course of its own:

NIC 解码器（[Lesson18](Lesson18)）几乎所有时间都花在卷积上。`git log --format='%h %s' -- arch/x86 coding/nic_int.c` 里的历史本身就是一门小型优化课：

| commit | change | kodim01 decode (from the commit message) |
|:--|:--|:--|
| `34d9616` | AVX2 FMA float conv, 8 pixels per FMA | 14.0 s → 5.7 s |
| `84f25df` | g_s in int8, NHWC, `cvtepi8_epi16` + `madd_epi16` | 5.57 s → 3.54 s |
| `913afc9` | reduce the dot product once, not per chunk | ~3.95 s → ~3.33 s |
| `036ecb7` | AVX-VNNI `dpbusd` + tiled planar→NHWC transpose | 3.34 s → 2.36 s |
| `5fe5926` | GEMM layout for 1x1 convs | "a wash (~2.5 s either way)" |

(Each commit was measured on its own machine and build, so read each row as before → after for that commit only. Do not chain the rows into one total.)

（每个提交都是在各自的机器和构建上测的，所以每一行只能看作该提交本身的前后对比，不要把各行串起来算总数。）

**Layout matters more than instructions.** With planar data (`C×H×W`), the input channels for one output pixel are `H*W` bytes apart. **NHWC** stores the channels of a pixel next to each other, so one 16-byte load gets 16 channels. `nhwc_dot` widens them to int16 and uses `madd_epi16`. The products are at most `127*127`, so "no saturation". Commit `913afc9` moved the horizontal sum out of the inner loop: "reducing after every 16-channel chunk costs four shuffle/add steps per chunk and was the profile's hot spot". That is the "horizontal ops are slow" rule again.

**数据布局比指令更重要。** 在平面布局（`C×H×W`）下，同一个输出像素需要的各输入通道相隔 `H*W` 字节。**NHWC** 把一个像素的各通道紧挨着存放，一次16字节加载就能拿到16个通道。`nhwc_dot` 把它们扩宽到int16，再用 `madd_epi16`，乘积最大是 `127*127`，所以"不会饱和"。提交 `913afc9` 把横向求和移出了内层循环："每16个通道就归约一次，每块要多付4步shuffle/add，这正是性能分析里的热点"。这又是"横向运算慢"这条规则。

**AVX-VNNI `dpbusd`** multiplies *unsigned* bytes by *signed* bytes and accumulates straight into int32, 32 MACs per instruction. The activations are signed int8, though. The trick is to store `a + 128` (unsigned) and cancel the offset in the bias: Σ(a+128)·w = Σa·w + 128·Σw, so the accumulator starts at `bq - 128*wsum`:

**AVX-VNNI 的 `dpbusd`** 把*无符号*字节和*有符号*字节相乘，直接累加到int32，每条指令32次乘加。但激活值是有符号int8。技巧是存 `a + 128`（无符号），再在偏置里抵消这个偏移：Σ(a+128)·w = Σa·w + 128·Σw，所以累加器的初值是 `bq - 128*wsum`：

```c
            int32_t b = L->bq[o0 + j] - 128 * L->wsum[o0 + j];
            ...
                                vacc[j] = _mm256_dpbusd_avx_epi32(
                                    vacc[j], va,
                                    _mm256_loadu_si256(
                                        (const __m256i *)(wb + kpos +
                                                          (size_t)j * cin + c)));
```

The padding is stored as 128 too (the int8 zero), so the borders need no special case.

填充值也存成128（也就是int8的0），所以边界不需要特殊处理。

**Choose the vector dimension.** A 1x1 conv in the per-pixel kernel ends each pixel with a horizontal sum. `conv_int_gemm_vnni` flips the layout so "one 256-bit register holds eight pixels with four channels each". Each lane is then one pixel's sum, and the result is stored "with no horizontal sum at all". It was a big win per layer (17.4 → 20.1 GMAC/s on 64→128) but only about 3% end to end, because 1x1s are 11% of the decode. That is Amdahl again.

**选择向量化的维度。** 在逐像素的核心函数里，1x1卷积每个像素都要以一次横向求和结束。`conv_int_gemm_vnni` 把布局翻转过来，"一个256位寄存器装8个像素，每个像素4个通道"，于是每个通道就是一个像素的和，结果"完全不需要横向求和"就能直接存储。对单层来说提升很大（64→128 这一层从17.4提升到20.1 GMAC/s），但端到端只有约3%，因为1x1卷积只占解码的11%。又是Amdahl定律。

Integer accumulation is exact and does not depend on order, so all of these variants give the *same* int32 sums. Every commit above was checked against the Python integer reference ("every build decodes to the same bytes").

整数累加是精确的，和顺序无关，所以上面所有这些版本得到的int32和都*完全相同*。上面每个提交都和Python整数参考实现做了对比（"每个构建都解码出相同的字节"）。

---

### Exercises 练习

1. Profile `picinfo` on a HEIF sample in two builds: one with `-mno-avx2` and one native (use a fresh build dir under `/tmp`). Which functions drop out of the top 10?
2. Write a randomised harness for `hevc_dequant_avx2_plain` vs the scalar loop in `coding/hevc_recon.c`, including negative coefficients and odd start addresses.

1. 用两种构建（`-mno-avx2` 和 native，在 `/tmp` 下用全新的编译目录）分别对 `picinfo` 解码一个HEIF样本做性能分析。哪些函数从前十名里消失了？
2. 为 `hevc_dequant_avx2_plain` 和 `coding/hevc_recon.c` 里的标量循环写一个随机对比测试，要包括负系数和奇数起始地址。

---

Next: [Lesson17](Lesson17), moving the transform onto a GPU with OpenCL, Vulkan and Metal, and why that is harder to win than it looks.

下一课：[Lesson17](Lesson17)，用OpenCL、Vulkan和Metal把变换搬到GPU上，以及为什么这比看起来更难获得收益。
