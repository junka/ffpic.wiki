continued from [Lesson17](Lesson17)

### Lesson18: encoder, future topics on AI codec 编码器，以及AI编解码器的未来话题

Everything so far has been about decoding: reading bits a spec tells us how to read. This last lesson turns around. Part 1 runs the pipeline *backwards* and looks at the encoders in this repository. Part 2 looks at a codec whose transform is not a DCT but a trained neural network: ffpic's own learned image codec, NIC.

到目前为止，我们讲的都是解码：按照规范的规定去读比特。最后这一课换个方向。第一部分把流程*反过来*运行，看看仓库里的编码器；第二部分看一个编解码器，它的变换不是DCT，而是一个训练出来的神经网络，也就是ffpic自己的学习型图像编解码器NIC。

---

## Part 1: encoders are decoders run backwards 第一部分：编码器就是倒着运行的解码器

In [Lesson1](Lesson1) we listed the JPEG decoding steps as the encoding steps reversed. That symmetry is literally true. For every decoding step there is a forward step, and the decoder only works if the encoder made exactly the bitstream the spec describes. The difference is that **a decoder has no choices, and an encoder has nothing but choices**: which filter, which quantiser, which match, which palette. A decoder is correct or incorrect. An encoder is better or worse.

在[Lesson1](Lesson1)里，我们说JPEG的解码步骤就是编码步骤的逆过程。这种对称是严格成立的：每一个解码步骤都有对应的正向步骤，而且只有编码器生成的码流和规范描述的完全一致，解码器才能工作。区别在于：**解码器没有选择，编码器全是选择**：用哪个滤波器、哪个量化器、哪个匹配、哪个调色板。解码器只有对和错，编码器只有好和更好。

Nine encoders ship (README "Encoding Capability"): BMP, JPEG, PNG, PNM, TGA, TIFF, ICO, PSD and GIF. All of them take the same input, `struct enc_image` (`bgra`, `width`, `height`), and `test_encode` round-trips each one through our own decoders. Try them with `transcode`:

仓库里有九个编码器（见README的"Encoding Capability"）：BMP、JPEG、PNG、PNM、TGA、TIFF、ICO、PSD、GIF。它们的输入都是同一个 `struct enc_image`（`bgra`、`width`、`height`），`test_encode` 会把每个编码器的输出交给我们自己的解码器解一遍来验证。可以用 `transcode` 试一试：

```
./transcode --codec jpg   some_input.png     # -> some_input.png_transcode.JPG
./transcode --codec png   some_input.jpg     # -> some_input.jpg_transcode.PNG
./transcode --codec gif   some_input.png     # -> some_input.png_transcode.GIF
```

BMP, PNM and TGA mostly write headers followed by pixels (TGA adds RLE "when that is smaller"; see [Lesson3](Lesson3)). The three interesting ones are JPEG, PNG and GIF.

BMP、PNM、TGA基本上就是写文件头再写像素（TGA在"更小时"使用RLE，见[Lesson3](Lesson3)）。真正有意思的是JPEG、PNG、GIF这三个。

### 1. JPEG: colour, FDCT, quantise, Huffman JPEG：色彩、FDCT、量化、Huffman

`JPG_encode` in [format/jpg.c](https://github.com/junka/ffpic/blob/main/format/jpg.c) writes baseline 4:2:0. Each MCU is 16x16 pixels and becomes four Y blocks, one Cb block and one Cr block. The loop is the decoder from [Lesson7](Lesson7) turned inside out:

[format/jpg.c](https://github.com/junka/ffpic/blob/main/format/jpg.c) 里的 `JPG_encode` 输出baseline 4:2:0。每个MCU是16x16像素，生成4个Y块、1个Cb块、1个Cr块。主循环就是[Lesson7](Lesson7)里解码器的里外翻转：

```c
            jpg_mcu_420(im->bgra, im->width, im->height, x, y, Y, U, V);
            for (int b = 0; b < 4; b++) {
                dct->fdct_8x8(Y + 64 * b);
                push_and_quant(hdec, d[0], Y + 64 * b);
            }
            dct->fdct_8x8(U);
            push_and_quant(hdec, d[1], U);
            dct->fdct_8x8(V);
            push_and_quant(hdec, d[2], V);
```

1. **Colour + downsample** (`jpg_mcu_420`): RGB→YCbCr with the JFIF weights in 16-bit fixed point (`19595 * r + 38470 * g + 7471 * b`, i.e. 0.299/0.587/0.114 × 65536), level-shifted by −128. Chroma is the rounded average of each 2x2. Pixels past the right or bottom edge repeat the last column or row, so every MCU is complete.
2. **FDCT** (`fdct_8x8`): the forward DCT-II from [Lesson7](Lesson7).
3. **Quantise + zigzag** (`push_and_quant`): divide by the table entry and round. **This is the only lossy step.** Everything else can be inverted exactly.
4. **Entropy code** (`encode_data_unit`): the DC is sent as the *difference* from the previous block's DC. Its size category comes from `encode_vlc` and is Huffman-coded, then the raw bits follow. Each AC coefficient becomes `(run of zeros << 4) | size`. A run longer than 15 emits `0xF0` (ZRL), and the trailing zeros become one `EOB`. Negative values are sent "as value - 1 in aclen bits", the one's complement form that the decoder in Lesson6 undoes.

1. **色彩转换 + 降采样**（`jpg_mcu_420`）：用JFIF系数做RGB→YCbCr，采用16位定点（`19595 * r + 38470 * g + 7471 * b`，即0.299/0.587/0.114乘以65536），再减去128做电平平移。色度取每个2x2的四舍五入平均值。超出右边界或下边界的像素重复最后一列或最后一行，保证每个MCU都是完整的。
2. **FDCT**（`fdct_8x8`）：第7课里的正向DCT-II。
3. **量化 + zigzag**（`push_and_quant`）：除以量化表的值再取整。**这是唯一有损的一步**，其余步骤都可以精确逆转。
4. **熵编码**（`encode_data_unit`）：DC发送的是与前一个块DC的*差值*，它的大小类别由 `encode_vlc` 求出并做Huffman编码，后面跟着原始比特位。每个AC系数变成 `(零游程长度 << 4) | 大小`，游程超过15就输出 `0xF0`（ZRL），末尾的连续0合并成一个 `EOB`。负数"以 value - 1 的形式写入 aclen 位"，也就是第6课解码器还原的那种反码形式。

The Huffman tables are the standard ones from T.81 Annex K (`y_dc_count`/`y_dc_sym`, …), so no statistics pass is needed. The quantisation tables `y_quant` / `uv_quant` are also the Annex K tables, used as they are. `struct enc_image` has no quality field. Adding one (scaling the tables up and down) is the first rate-control knob you would build.

Huffman表用的是T.81附录K的标准表（`y_dc_count`/`y_dc_sym` 等），所以不需要先统计符号频率。量化表 `y_quant` / `uv_quant` 也直接使用附录K的表。`struct enc_image` 里没有质量参数，加上它（按比例放大缩小量化表）就是你要做的第一个码率控制旋钮。

#### Rate vs distortion 码率与失真

That knob is the central trade-off of lossy coding. Bigger quantiser steps make more coefficients round to zero. That gives longer zero runs and fewer bits (lower **rate** *R*), but a larger reconstruction error (higher **distortion** *D*, e.g. MSE, or PSNR = 10·log10(255²/MSE)). Every encoder setting gives one point (R, D). The best points form the **rate-distortion curve**. Picking the point that minimises `D + λ·R` (or equivalently `λ·D + R`) for a chosen λ is how encoders make decisions. Keep this formula in mind, because Part 2 trains a neural network with exactly this loss.

这个旋钮就是有损编码的核心权衡。量化步长越大，越多的系数被取整成0，零游程越长，比特越少（**码率** *R* 越低），但重建误差越大（**失真** *D* 越高，例如MSE，或者 PSNR = 10·log10(255²/MSE)）。每一组编码参数对应一个 (R, D) 点，最好的那些点构成**率失真曲线**。对选定的λ，挑出使 `D + λ·R`（或者等价的 `λ·D + R`）最小的点，编码器就是这样做决策的。记住这个公式，第二部分会用完全相同的损失函数训练一个神经网络。

### 2. PNG: choose a filter, then deflate PNG：选择滤波器，然后deflate

PNG is lossless, so the encoder can only win on rate. `PNG_encode` ([format/png.c](https://github.com/junka/ffpic/blob/main/format/png.c)) makes two kinds of decisions.

PNG是无损的，所以编码器只能在码率上取胜。`PNG_encode`（[format/png.c](https://github.com/junka/ffpic/blob/main/format/png.c)）要做两类决策。

**Per row, which filter.** It tries all five filters (None, Sub, Up, Average, Paeth; see [Lesson4](Lesson4)) and keeps the one with the smallest sum of absolute values, with each residual byte read as signed. The idea is that small residuals near zero compress well. It is a heuristic and not a true bit count, but it is cheap and it is what libpng does by default.

**每一行选哪个滤波器。** 它把5种滤波器（None、Sub、Up、Average、Paeth，见[Lesson4](Lesson4)）都试一遍，选绝对值之和最小的那个（每个残差字节按有符号数解释）。道理是：接近0的小残差压缩效果好。这是一个启发式方法，并不是真正计算比特数，但它很便宜，而且libpng默认就是这么做的。

```c
                int best=0;
                for(int i=1;i<5;i++)if(sums[i]<sums[best])best=i;
                raw[(int64_t)(bpr+1)*y]=(uint8_t)best;
```

**Per block, how to deflate.** `deflate_encode_zlib` ([coding/deflate.c](https://github.com/junka/ffpic/blob/main/coding/deflate.c)) runs LZ77 with a hash chain over 3-byte prefixes (`hash3`, `HASH_BITS 15`, a 32 KiB window, `MAX_CHAIN 64` candidates per position). It keeps the longest match, otherwise emits a literal. Then it codes the tokens with the **fixed** Huffman code from RFC 1951. `emit_block` computes the exact size of both options and picks the smaller one:

**每个块怎么deflate。** `deflate_encode_zlib`（[coding/deflate.c](https://github.com/junka/ffpic/blob/main/coding/deflate.c)）运行LZ77，用哈希链索引3字节前缀（`hash3`、`HASH_BITS 15`、32 KiB窗口、每个位置最多检查 `MAX_CHAIN 64` 个候选）。它保留最长的匹配，找不到匹配就输出字面量，然后用RFC 1951里的**固定**Huffman码给这些记号编码。`emit_block` 精确计算两种方案的大小，选较小的那个：

```c
    int64_t fixed_bits = tok ? lz77_tokens(data, block_len, tok, &ntok) : -1;
    /* a stored block: 3 header bits, padding to the byte, LEN, NLEN, data */
    int64_t stored_bits = 3 + 7 + 32 + (int64_t)block_len * 8;

    if (fixed_bits >= 0 && fixed_bits < stored_bits) {
```

This is a real rate decision on a small scale: measure both options and keep the cheaper one. The missing piece is *dynamic* Huffman, which builds code lengths from the actual symbol counts. The README is open about the cost: large uniform-colour blocks come out "~10× larger than `libpng` output in the worst case". That makes it a good project if you want to continue.

这是一个小规模的真实码率决策：两种方案都量一量，留下便宜的。缺少的是*动态*Huffman，即根据实际的符号统计构造码长。README坦率说明了代价：在最坏情况下，大块的单色区域会"比 `libpng` 的输出大约10倍"。如果你想继续深入，这是一个很好的项目。

### 3. GIF: median cut, Floyd–Steinberg, LZW GIF：中位切分、Floyd–Steinberg抖动、LZW

GIF allows at most 256 colours, so `GIF_encode` ([format/gif.c](https://github.com/junka/ffpic/blob/main/format/gif.c)) first has to decide *which* colours. If the picture has ≤256 distinct colours (255 with transparency), `gif_exact_palette` keeps them and the result is lossless. Otherwise:

GIF最多只能有256种颜色，所以 `GIF_encode`（[format/gif.c](https://github.com/junka/ffpic/blob/main/format/gif.c)）首先要决定用*哪些*颜色。如果图片不同的颜色不超过256种（有透明时为255种），`gif_exact_palette` 会全部保留，结果是无损的。否则：

- **Median cut** (`gif_median_cut`): build a 5:5:5 histogram (32768 cells). Start with one box that holds every colour. Repeatedly take the box with the most pixels, cut it at the pixel median of its longest axis, and continue until there are `max` boxes. Each box's palette entry is the pixel-weighted mean of its cells.
- **Floyd–Steinberg dithering**: map each pixel to the nearest palette colour and push the rounding error onto pixels not yet visited, "7/16 right, 3/16, 5/16, 1/16 below". Locally the average colour is preserved even though each pixel is wrong, and your eye does the averaging.
- **LZW** (`lzw_encode_gif` in `coding/lzw.c`): the dictionary coder from [Lesson5](Lesson5), written out in sub-blocks of at most 255 bytes.

- **中位切分**（`gif_median_cut`）：建立一个5:5:5的直方图（32768个格子）。开始时只有一个包含所有颜色的盒子，每次挑像素最多的盒子，沿它最长的轴在像素中位数处切开，直到有 `max` 个盒子。每个盒子对应的调色板颜色是其中各格子按像素数加权的平均值。
- **Floyd–Steinberg抖动**：把每个像素映射到最近的调色板颜色，再把舍入误差推给还没处理的像素，"右边7/16，下方3/16、5/16、1/16"。每个像素单独看都不对，但局部的平均颜色保持住了，由你的眼睛去做平均。
- **LZW**（`coding/lzw.c` 里的 `lzw_encode_gif`）：第5课的字典编码器，按最多255字节的子块写出。

```c
            /* spread the error: 7/16 right, 3/16, 5/16, 1/16 below */
            ...
            for (int a = 0; a < 3; a++) {
                cur[(x + 2) * 3 + a] += q[a] * 7;
                nxt[x * 3 + a] += q[a] * 3;
                nxt[(x + 1) * 3 + a] += q[a] * 5;
                nxt[(x + 2) * 3 + a] += q[a];
            }
```

Here the lossy step is the *palette*, not a quantised transform. It is the same idea as Section 1: decide what information to throw away, then code the rest losslessly.

这里有损的一步是*调色板*，而不是对变换系数的量化。思想和第1节相同：先决定丢掉哪些信息，再把剩下的无损编码。

### 4. Writing a container: HEIF 写一个容器：HEIF

There is no HEVC encoder in this tree, but there is a HEIF **writer**. `heif_write_still` in [format/heif_write.c](https://github.com/junka/ffpic/blob/main/format/heif_write.c) takes an Annex B HEVC intra picture (from any encoder) and wraps it, which is [Lesson12](Lesson12) run backwards:

这个代码树里没有HEVC编码器，但有一个HEIF**写入器**。[format/heif_write.c](https://github.com/junka/ffpic/blob/main/format/heif_write.c) 里的 `heif_write_still` 接收一个Annex B格式的HEVC帧内图像（任何编码器生成的都可以），把它封装起来，也就是把[Lesson12](Lesson12)倒过来：

```
 *   ftyp  heic (or heix) with mif1, heic/heix compatible
 *   meta  hdlr 'pict', pitm 1, iinf { infe hvc1 }, iloc v0,
 *         iprp { ipco { hvcC, ispe, pixi [, colr nclx] }, ipma }
 *   mdat  the item: length prefixed non parameter set NAL units
```

It splits the start-code stream into NAL units. VPS/SPS/PPS go into `hvcC`, and the other NAL units go into `mdat` with 4-byte length prefixes. It parses just enough of the SPS (`heif_parse_sps`) to fill `ispe` (the size after the conformance crop) and `pixi` (bit depths). The main technique is the size **back-patch**: `box_begin` writes a 0 size and remembers the offset, and `box_end` fills in the real size once the children are written. That is how nested ISOBMFF boxes are written in one pass.

它把带起始码的码流切成NAL单元：VPS/SPS/PPS放进 `hvcC`，其余的NAL单元加上4字节长度前缀放进 `mdat`。它只解析SPS里需要的那部分（`heif_parse_sps`），用来填写 `ispe`（裁剪后的尺寸）和 `pixi`（位深）。主要的技巧是**回填**尺寸：`box_begin` 先写一个0作为尺寸并记住偏移，等子box都写完之后，`box_end` 再填上真正的尺寸。嵌套的ISOBMFF box就是这样一遍写完的。

---

## Part 2: learned image compression — NIC 第二部分：学习型图像压缩 NIC

Every codec so far uses a *fixed* transform (DCT, DST, wavelets) and a hand-designed context model. Learned compression keeps the overall structure (transform → quantise → entropy code) but **trains** the transform and the probability model together on real pictures, using the rate-distortion loss from Part 1.

到目前为止的所有编解码器都使用*固定的*变换（DCT、DST、小波）和人工设计的上下文模型。学习型压缩保留了整体结构（变换 → 量化 → 熵编码），但用第一部分的率失真损失函数，在真实图片上把变换和概率模型一起**训练**出来。

`.nic` is ffpic's own learned codec. A PyTorch model in `python/nic` encodes, and a hand-written C decoder in `coding/nic*.c` decodes. Read [python/nic/README.md](https://github.com/junka/ffpic/blob/main/python/nic/README.md) (usage) and [python/nic/DESIGN.md](https://github.com/junka/ffpic/blob/main/python/nic/DESIGN.md) (design record and references) next to this lesson.

`.nic` 是ffpic自己的学习型编解码器：`python/nic` 里的PyTorch模型负责编码，`coding/nic*.c` 里手写的C解码器负责解码。学这一课时，可以对照阅读 [python/nic/README.md](https://github.com/junka/ffpic/blob/main/python/nic/README.md)（使用说明）和 [python/nic/DESIGN.md](https://github.com/junka/ffpic/blob/main/python/nic/DESIGN.md)（设计记录和参考文献）。

### 5. The structure 结构

```
 pixels ── g_a ──► y ── quantise ── rANS ──► .nic
                      ▲   ▲            │
                 h_a ─┘   │ entropy    │  (fixed, never trained)
              z ─► rANS   │ params     │
                      ▲                ▼
                 h_s ──┘           decode ──► y_hat ── g_s ──► pixels
```

- **g_a / g_s, analysis and synthesis transforms** (Ballé et al., ICLR 2017). `g_a` is a CNN that maps the picture to a latent tensor `y` at 1/16 resolution with M = 192 channels. `g_s` maps the quantised `y_hat` back to pixels. They take the place of FDCT and IDCT, but they are non-linear and learned.
- **Quantisation**: `y_hat = round(y - mean) + mean`. Rounding has zero gradient almost everywhere, so training uses two tricks from `python/nic/entropy.py`. The likelihood (rate) sees `uniform_noise(y)`, i.e. y plus U(−½, ½), which is a smooth stand-in for rounding. The reconstruction sees `ste_round`, a straight-through estimator: round in the forward pass, identity in the backward pass.

- **g_a / g_s，分析变换与合成变换**（Ballé等，ICLR 2017）。`g_a` 是一个CNN，把图片映射成1/16分辨率、M = 192个通道的潜变量张量 `y`；`g_s` 把量化后的 `y_hat` 映射回像素。它们取代了FDCT和IDCT，但是是非线性的、学习得到的。
- **量化**：`y_hat = round(y - mean) + mean`。取整几乎处处梯度为0，所以训练时用了 `python/nic/entropy.py` 里的两个技巧：似然（码率）项用 `uniform_noise(y)`，即y加上U(−½, ½)的噪声，作为取整的平滑替代；重建项用 `ste_round`，即直通估计器（straight-through estimator），前向传播时取整，反向传播时当作恒等函数。

```python
def ste_round(x):
    return x + (torch.round(x) - x).detach()
```

- **Hyperprior** (Ballé et al., ICLR 2018). How many bits a symbol costs depends on how well we predict it. A second, small autoencoder `h_a` compresses `y` into side information `z` (another 4x down). `z` is coded with a fixed factorised model. The decoder decodes `z_hat` first, then `h_s(z_hat)` predicts a **mean and a scale** for every element of `y`. This is the *mean-scale* Gaussian model: the probability of a symbol is the Gaussian mass over its rounding interval.

- **超先验（Hyperprior）**（Ballé等，ICLR 2018）。一个符号要花多少比特，取决于我们对它预测得有多准。第二个小型自编码器 `h_a` 把 `y` 压缩成边信息 `z`（再缩小4倍），`z` 用固定的分解模型（factorised model）编码。解码器先解出 `z_hat`，再由 `h_s(z_hat)` 为 `y` 的每个元素预测一个**均值和一个尺度**。这就是*均值-尺度（mean-scale）*高斯模型：一个符号的概率，就是高斯分布在它的取整区间上的概率质量。

```python
        v = (y - mean).abs()
        return _std_cdf((0.5 - v) / scale) - _std_cdf((-0.5 - v) / scale)
```

The rate is then simply `−log2(likelihood)` summed over all symbols in `y` and `z`, divided by the pixel count, which gives bits per pixel.

码率就是对 `y` 和 `z` 里所有符号求 `−log2(似然)` 之和，再除以像素数，得到每像素比特数（bpp）。

### 6. Rate-distortion loss 率失真损失

`python/nic/train.py` trains one rate point with

`python/nic/train.py` 用下面的损失函数训练一个码率点：

```
L = λ·255²·MSE + bpp            (optionally + w·(1 − MS-SSIM))
```

This is Part 1's `λ·D + R`. A larger λ makes distortion more expensive and gives a higher-quality, higher-rate model, so each λ (0.0018 … 0.0483) is a separate model. MSE corresponds to PSNR. **SSIM** and **MS-SSIM** (Wang et al. 2004 / 2003) instead compare local structure, contrast and luminance, which is closer to what people notice. The README has an honest result worth learning from: at λ = 0.0130, adding `w = 0.05·(1 − MS-SSIM)` "changed nothing on Kodak" (MS-SSIM 0.9774 vs 0.9771), because its gradient "is dwarfed by `λ·255²·MSE`". **Pick loss weights by measurement, not by taste.**

这就是第一部分的 `λ·D + R`。λ越大，失真的代价越高，模型的质量和码率就越高，所以每个λ（0.0018 … 0.0483）都是一个单独的模型。MSE对应PSNR；**SSIM** 和 **MS-SSIM**（Wang等，2004 / 2003）比较的是局部的结构、对比度和亮度，更接近人眼的感受。README里有一个值得学习的如实记录：在λ = 0.0130时，加上 `w = 0.05·(1 − MS-SSIM)` "在Kodak上没有任何变化"（MS-SSIM 0.9774 对 0.9771），因为它的梯度"被 `λ·255²·MSE` 淹没了"。**损失函数的权重要靠测量来选，而不是凭感觉。**

### 7. Arch 1 vs arch 2 两种架构

**Arch 1, `MeanScaleHyperprior`**, is the Ballé 2018 baseline. It uses GDN layers, and `h_s` gives every mean and scale in one pass.

**架构1，`MeanScaleHyperprior`**，是Ballé 2018的基线模型：使用GDN层，`h_s` 一次计算出所有的均值和尺度。

**Arch 2, `GroupedHyperprior`**, gives the entropy model more context, using ideas from ELIC and the checkerboard context model (He et al., CVPR 2021):

**架构2，`GroupedHyperprior`**，给熵模型更多的上下文，借鉴了ELIC和棋盘格上下文模型（He等，CVPR 2021）的思想：

- the 192 channels of `y` are split into **groups** of 16, 16, 32, 64, 64 (small groups first);
- each group is split into a **checkerboard**: *anchors* where (row + col) is even, then the rest;
- each half is predicted by a light 1x1 head from `[trunk = h_s(z_hat), cc_k(earlier groups), sc_k(anchors of this group)]`. That makes 5 × 2 = **10 light steps** per picture instead of one network pass per latent, which is fast but still uses context;
- transforms: residual bottleneck blocks at every resolution, plus two **Swin** window-attention blocks (window 8, the second shifted) only on the 1/16 latent, "where attention is affordable". Upsampling uses sub-pixel convolution instead of transposed conv.

- `y` 的192个通道分成5个**组**：16、16、32、64、64（小组在前）；
- 每组再按**棋盘格**分成两半：先是 (行 + 列) 为偶数的*锚点（anchor）*，然后是其余位置；
- 每一半由一个轻量的1x1头根据 `[trunk = h_s(z_hat), cc_k(前面的组), sc_k(本组的锚点)]` 来预测。每张图片总共 5 × 2 = **10个轻量步骤**，而不是每个潜变量跑一次网络，既快又用上了上下文；
- 变换部分：每个分辨率上都有残差瓶颈块，再加上两个**Swin**窗口注意力块（窗口大小8，第二个带移位），只放在1/16分辨率的潜变量上，"因为在那里注意力的开销可以承受"。上采样用sub-pixel卷积，而不是转置卷积。

The decoder mirrors that order exactly. In `code_group` (`coding/nic_grouped.c`), every symbol's scale picks a CDF table, and rANS decodes against it:

解码器严格按照同样的顺序。在 `code_group`（`coding/nic_grouped.c`）里，每个符号的尺度选出一张CDF表，rANS用这张表解码：

```c
    for (int c = 0; c < gk && !ret; c++)
        for (int i = 0; i < npos; i++) {
            size_t p = (size_t)pos[i];
            int idx = scale_index(m, scale[(size_t)c * plane + p]);
            int32_t q;
            if ((ret = rans_dec_symbol(dec, m->gc.cdf[idx], m->gc.n[idx], &q)))
                break;
            ...
            y_hat_group[(size_t)c * plane + p] =
                (float)((int64_t)q + m->gc.offsets[idx]) + mean[(size_t)c * plane + p];
        }
```

Results on Kodak (from README.md; DIV2K train, 100k steps at λ = 0.0130):

Kodak上的结果（来自README.md；用DIV2K训练，λ = 0.0130，100k步）：

| Model | Architecture | bpp | PSNR | SSIM | MS-SSIM | Params |
|:--|:--|--:|--:|--:|--:|--:|
| arch 2 grouped | grouped checkerboard hyperprior (ResNet + Swin) | **0.4854** | **33.17** | **0.9006** | 0.9771 | 10.2 M |
| arch 1 hyperprior | mean-scale hyperprior (Ballé 2018 baseline) | 0.5147 | 32.62 | 0.8962 | 0.9765 | 6.8 M |

Arch 2 is better on both axes: fewer bits *and* higher PSNR. DESIGN.md §7 names the cost: "+50% parameters, serial coding (10 steps instead of one pass) and a slower decoder".

架构2在两个维度上都更好：比特更少，PSNR也更高。DESIGN.md第7节说明了代价："参数多50%、串行编码（10步而不是一遍）、解码器更慢"。

### 8. Entropy coding with rANS 用rANS做熵编码

The coder is **rANS** ([coding/rans.c](https://github.com/junka/ffpic/blob/main/coding/rans.c)), following Ryg's `ryg_rans` byte variant: a 32-bit state, `RANS_PRECISION` = 16-bit frequencies, byte-wise renormalisation. Like arithmetic coding, it spends about −log2(p) bits per symbol, but it decodes with one table lookup, a multiply and an add. Decoding one symbol means finding which CDF interval the low 16 bits of the state fall into, then advancing the state:

编码器是 **rANS**（[coding/rans.c](https://github.com/junka/ffpic/blob/main/coding/rans.c)），参照Ryg的 `ryg_rans` 字节版本：32位状态，`RANS_PRECISION` = 16位频率，按字节重新归一化。和算术编码一样，每个符号大约花 −log2(p) 比特，但解码只需要一次查表、一次乘法和一次加法。解码一个符号，就是看状态的低16位落在哪个CDF区间里，然后推进状态：

```c
    uint32_t x = freq * (d->x >> RANS_PRECISION) + (d->x & RANS_MASK) - start;

    while (x < RANS_L) {
        ...
        x = x << 8 | d->buf[d->pos++];
    }
```

Symbols outside the table use an escape symbol followed by 4-bit bypass nibbles. The C and Python coders are "validated byte for byte against each other" (`tests/test_rans.c`). The CDF tables are computed once in float64 and **shipped as integers**, so C never evaluates a Gaussian.

超出表格范围的符号先编码一个转义符号，后面跟着4比特的旁路半字节。C和Python的编码器"互相逐字节验证"（`tests/test_rans.c`）。CDF表只用float64计算一次，然后**以整数形式随模型发布**，所以C代码从不计算高斯函数。

### 9. Why the C decoder needs an integer scale path 为什么C解码器需要整数尺度路径

This is the most important engineering lesson in the codec. **An entropy decoder must make exactly the same choices as the encoder, bit for bit.** In NIC the choice is `scale_index`: which of 64 CDF tables to use for a symbol. That scale comes out of a float network (`h_s` and the heads). PyTorch and C sum the convolution in different orders, so they "differ by ~4e-6 relative". From DESIGN.md §6:

这是这个编解码器里最重要的工程经验。**熵解码器必须和编码器做出完全相同的选择，逐比特一致。** 在NIC里，这个选择就是 `scale_index`：一个符号用64张CDF表中的哪一张。这个尺度来自一个浮点网络（`h_s` 和各个头）。PyTorch和C做卷积求和的顺序不同，所以两者"相对误差约4e-6"。DESIGN.md第6节写道：

> on a 768x512 picture crosses a CDF-table boundary for a few of the ~290k symbols and desynchronises the stream. A relative dead band around each boundary only moved the failure to the next near-boundary symbol.

One wrong table and every symbol after it decodes as garbage. The fix, in `intops.py`, `intmodel.py`, `intscale.py` and [coding/nic_int.c](https://github.com/junka/ffpic/blob/main/coding/nic_int.c), runs exactly the networks that produce a scale as **int8 convolutions**: int8 weights and activations, int32 accumulation, and requantisation by a 64-bit multiply with a round-half-to-even shift (`requant`). Integer addition is exact and the order does not matter, so the result is the same on every machine. DESIGN.md reports that "a full real-model stream decodes to the Python integer-reference picture exactly (max pixel diff 0)", at a cost of "about +4% bpp" from post-training quantisation. This is the same discipline as the bit-exact SIMD kernels in [Lesson16](Lesson16), applied across languages instead of instruction sets.

只要选错一张表，后面所有的符号都会解成垃圾。修复方法在 `intops.py`、`intmodel.py`、`intscale.py` 和 [coding/nic_int.c](https://github.com/junka/ffpic/blob/main/coding/nic_int.c) 里：把所有产生尺度的网络都改成 **int8卷积**：int8权重和激活值、int32累加、用64位乘法加"四舍六入五成双"的移位做重新量化（`requant`）。整数加法是精确的，和顺序无关，所以每台机器上的结果都相同。DESIGN.md记录的结果是"用真实模型编码的完整码流解码后与Python整数参考图像完全一致（最大像素差为0）"，代价是训练后量化带来的"约+4% bpp"。这和[Lesson16](Lesson16)里逐比特一致的SIMD核心函数是同一种纪律，只不过这次是跨语言而不是跨指令集。

`g_s` does not need this exactness ("it affects the picture, never the bitstream"). It runs through the same int8 machinery anyway for speed. Those are the AVX2/VNNI kernels from [Lesson16](Lesson16), §7.

`g_s` 不需要这种精确性（"它影响的是图像，而不是码流"），但为了速度，它也走同一套int8机制，用的就是第16课第7节里的AVX2/VNNI核心函数。

### 10. Shrinking the model: int8 weights 缩小模型：int8权重

A `.nic` stream carries only a **model id**, the first 8 bytes of a SHA-256 of the `.bin`. The weights travel separately. DESIGN.md §9 shows how the decoder `.bin` was shrunk:

`.nic` 码流里只带一个**模型ID**，即 `.bin` 文件SHA-256的前8个字节，权重是单独发布的。DESIGN.md第9节展示了解码器 `.bin` 是怎么缩小的：

| export | what it drops | .bin |
|:--|:--|--:|
| default | — | 41.4 MB |
| `decoder=True` | g_a and h_a (encoder-only) | 26.9 MB |
| `decoder=True, quantise=True` | also 4D conv weights as int8 + per-output-channel scale | 7.1 MB |

Together with the 3.55 MB integer scale block, the smallest full decoder is about 10.7 MB. Storing weights as int8 moved Kodak PSNR "by under 0.03 dB". Because the id hashes the exported bytes, a stream and its `.bin` must match. A mismatch is refused (`-EINVAL`) instead of being decoded into garbage.

加上3.55 MB的整数尺度块，最小的完整解码器大约10.7 MB。权重存成int8之后，Kodak上的PSNR变化"不到0.03 dB"。因为ID是对导出字节的哈希，码流和 `.bin` 必须配套；不配套时解码器会拒绝（`-EINVAL`），而不是解出一堆垃圾。

### 11. Try it 动手试试

The trained weights are published on ModelScope at **[junkaX/ffpic-nic](https://www.modelscope.cn/models/junkaX/ffpic-nic)** ([中文说明](https://www.modelscope.cn/models/junkaX/ffpic-nic/file/view/master/README_zh.md)). From the repository root (README.md):

训练好的权重发布在ModelScope上：**[junkaX/ffpic-nic](https://www.modelscope.cn/models/junkaX/ffpic-nic)**（[中文说明](https://www.modelscope.cn/models/junkaX/ffpic-nic/file/view/master/README_zh.md)）。在仓库根目录下执行（来自README.md）：

```bash
# 1. fetch the weights (or: git clone https://www.modelscope.cn/junkaX/ffpic-nic.git)
pip install modelscope
modelscope download junkaX/ffpic-nic --local_dir nic-weights          # 213 MB, everything
modelscope download junkaX/ffpic-nic --local_dir nic-weights \
    --include "exported/*"                                            # 17.6 MB, C decode only

# 2. decode the sample stream that ships with them
NIC_MODEL=nic-weights/exported/arch2_grouped_decoder_int8.bin \
  ./build/picinfo nic-weights/exported/sample_kodim01.nic
```

The decoder looks in `NIC_MODEL` first, then for a `.bin` next to the stream with the same stem (`foo.nic` → `foo.bin`). Encoding is done on the Python side:

解码器先找 `NIC_MODEL`，再找码流旁边同名的 `.bin`（`foo.nic` → `foo.bin`）。编码在Python端完成：

```bash
cd python
python3 -m nic.codec encode ../nic-weights/arch2_grouped/grouped_n128_m192_lambda0.013.pth \
    kodim01.png kodim01.nic
```

Set `NIC_NO_SIMD=1` to time the scalar path against the AVX2 one.

设置 `NIC_NO_SIMD=1` 可以对比标量路径和AVX2路径的耗时。

NIC is not a standard. DESIGN.md says it plainly: "There is no ISO-conformant learned codec here". JPEG AI (ISO/IEC 6048) is the standards-track effort, with a different architecture.

NIC不是标准。DESIGN.md说得很直白："这里没有符合ISO标准的学习型编解码器"。JPEG AI（ISO/IEC 6048）才是走标准化路线的项目，架构也不同。

---

### Where to go next 下一步去哪里

You have now read a whole image stack from the spec: containers, entropy coders, transforms, prediction, filters, colour, SIMD, GPU, encoders, and a neural codec. Some directions to continue:

现在你已经对照规范读完了一整套图像技术栈：容器、熵编码、变换、预测、滤波、色彩、SIMD、GPU、编码器，还有一个神经编解码器。可以继续的方向：

- **Finish an encoder**: dynamic Huffman for PNG, a quality knob and optimised Huffman tables for JPEG, an HEVC intra encoder to feed `heif_write_still`.
- **Inter prediction**: HEVC P/B slices and AV1 inter frames are an explicit `-ENOTSUP` today (README "Known Limitations"). Motion compensation is the next big chapter of video coding.
- **Unify the accelerators** from [Lesson17](Lesson17): one 4x4 contract, a batched decoder path, and `g_s` on the GPU.
- **NIC**: quantisation-aware training to recover the 4% bpp, more rate points, an encoder in C.
- **Read the specs that follow**: JPEG XL, AV1/AVIF in depth, VVC, JPEG AI.

- **完成一个编码器**：给PNG加动态Huffman；给JPEG加质量参数和优化的Huffman表；写一个HEVC帧内编码器，输出交给 `heif_write_still`。
- **帧间预测**：HEVC P/B slice和AV1帧间帧目前直接返回 `-ENOTSUP`（README的"Known Limitations"）。运动补偿是视频编码的下一个大篇章。
- **统一[Lesson17](Lesson17)里的加速器**：统一的4x4接口约定、批处理的解码路径、把 `g_s` 放到GPU上。
- **NIC**：用量化感知训练找回那4%的bpp，增加更多码率点，用C写一个编码器。
- **读后续的规范**：JPEG XL、深入AV1/AVIF、VVC、JPEG AI。

The method is the same everywhere: read a section of the spec, write the C, compare against a reference bit for bit, then measure before you optimise. There is no secret in image compression technology.

无论走哪个方向，方法都一样：读一节规范，写C代码，和参考实现逐比特对比，优化之前先测量。图像压缩技术里没有秘密。

---

Back to [Home](Home) · previous: [Lesson17](Lesson17)

返回[Home](Home) · 上一课：[Lesson17](Lesson17)
