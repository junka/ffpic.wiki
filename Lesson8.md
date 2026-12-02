Lesson8: Recap the whole process of JPEG and successor formats

Lesson 8：回顾 JPEG 的完整流程，以及它的后继格式

REF
- [ITU-T T.81](https://www.w3.org/Graphics/JPEG/itu-t81.pdf) (JPEG), [JFIF](https://www.w3.org/Graphics/JPEG/jfif3.pdf)
- ITU-T T.800 | ISO/IEC 15444-1 (JPEG 2000 core coding system)
- Code: [format/jpg.c](https://github.com/junka/ffpic/blob/main/format/jpg.c), [format/jpg.h](https://github.com/junka/ffpic/blob/main/format/jpg.h), [utils/idct.c](https://github.com/junka/ffpic/blob/main/utils/idct.c), [utils/colorspace.c](https://github.com/junka/ffpic/blob/main/utils/colorspace.c), [arch/x86/sse2.c](https://github.com/junka/ffpic/blob/main/arch/x86/sse2.c), [format/jp2.c](https://github.com/junka/ffpic/blob/main/format/jp2.c), [format/jp2_dec.c](https://github.com/junka/ffpic/blob/main/format/jp2_dec.c), [coding/mq.c](https://github.com/junka/ffpic/blob/main/coding/mq.c)

---

[Lesson6](Lesson6) parsed the markers and built the Huffman tables. [Lesson7](Lesson7) explained zigzag, dequantization, the DCT and the colour transform. Each piece was shown on its own. In this lesson we follow one file through `format/jpg.c` from the first byte to the last pixel, then fill in what Lesson6 skipped on purpose: restart markers, progressive JPEG, chroma upsampling and the fast IDCT. We also run the pipeline backwards (the encoder). Finally we look at what came after JPEG.

[Lesson6](Lesson6) 解析了标记并建立了哈夫曼表。[Lesson7](Lesson7) 讲解了 zigzag、反量化、DCT 和色彩变换。每一块都是单独讲的。这一课我们跟着一个文件走完 `format/jpg.c`，从第一个字节到最后一个像素，然后补上 Lesson6 有意跳过的内容：重启标记、渐进式 JPEG、色度上采样和快速 IDCT。我们还会把流程倒过来走一遍（编码器）。最后看看 JPEG 之后出现了什么。

---

### 1. The real call chain 真实的调用链

```
JPG_load(filename)
 └─ JPG_load_one(f)                       one SOI..EOI image
     ├─ read_marker_skip_null()           loop over markers
     ├─ SOF0/1/2 → read_sof()             size, components, sampling
     │             allocate coefficient planes yuv[0..2] + BGRA buffer
     ├─ DQT  → read_dqt()                 stored in natural order via zigzag[]
     ├─ DHT  → read_dht()                 may be redefined between scans
     ├─ DRI  → j->dri.interval
     ├─ SOS  → read_sos()
     │          ├─ read_compressed_scan() un-stuff 0xFF00, drop RSTn
     │          └─ JPG_decode_scan()      Huffman → coefficients (per scan)
     │               └─ decode_data_unit()
     └─ EOI  → JPG_flush_image()          once, after the last scan
                ├─ dequant_data_unit()
                ├─ idct_8x8  (SSE2 if available, else scalar)
                └─ YUV_to_BGRA32()        upsample chroma + JFIF colour
```

The most important design decision is visible in this picture: **entropy decoding and pixel reconstruction are separated**. `JPG_decode_scan` writes only quantized coefficients into three planes of 8x8 blocks, `j->yuv[0..2]`. Dequantization, IDCT and colour conversion happen once, in `JPG_flush_image`, after EOI. A baseline file would not need this; it could turn each MCU into pixels at once. A progressive file does need it, because a block is not complete until the last scan has touched it. One code path serves both.

这张图里能看出最重要的设计决策：**熵解码和像素重建是分开的**。`JPG_decode_scan` 只把量化后的系数写进三个由 8x8 块组成的平面 `j->yuv[0..2]`。反量化、IDCT 和色彩转换只在 EOI 之后由 `JPG_flush_image` 做一次。基线文件不需要这样，它可以把每个 MCU 立即转成像素。渐进式文件则必须这样，因为一个块要等最后一次扫描处理完才算完整。一条代码路径同时服务两种情况。

The planes cover the *padded* MCU grid. `read_sof` computes it from the largest sampling factors:

这些平面覆盖的是*补齐后的* MCU 网格。`read_sof` 之后的代码根据最大采样因子计算它：

```c
                uint64_t mcu_cols = (uint64_t)(j->sof.width + 8 * j->hmax - 1)
                                    / (8 * j->hmax);
                uint64_t mcu_rows = (uint64_t)(j->sof.height + 8 * j->vmax - 1)
                                    / (8 * j->vmax);
                uint64_t bg_w = mcu_cols * j->hmax;
                uint64_t bg_h = mcu_rows * j->vmax;
```

Every component gets a `bg_w x bg_h` block grid, even a chroma plane that only uses a quarter of it. That wastes some memory, but the block at MCU `(mx, my)`, sub-block `(hx, hy)` is always at `(my * vmax + hy) * bg_w + mx * hmax + hx`, whichever scan writes it.

每个分量都分配一个 `bg_w x bg_h` 的块网格，即使色度平面只用到其中四分之一。这浪费了一些内存，但无论哪次扫描写入，MCU `(mx, my)` 的子块 `(hx, hy)` 总是在 `(my * vmax + hy) * bg_w + mx * hmax + hx`。

`JPG_load` itself loops: if the file still has bytes after EOI, it calls `JPG_load_one` again and queues each picture. That is how a Motion-JPEG stream (JPEGs concatenated back to back) plays as an animation.

`JPG_load` 本身是一个循环：如果 EOI 之后文件还有数据，就再次调用 `JPG_load_one`，并把每幅图入队。Motion-JPEG 流（一个接一个拼接的 JPEG）就是这样作为动画播放的。

#### What the parser refuses 解析器拒绝什么

Lesson6 said "just read and handle the markers in the order you met them". That is true for valid files. Fuzzing (see README, "Testing with damaged input") showed which fields a hostile file uses to break the decoder, and each one now has a check and a regression file in `tests/data/fuzz`:

Lesson6 说"按遇到的顺序读取并处理标记即可"。对合法文件确实如此。模糊测试（见 README 的 "Testing with damaged input"）揭示了恶意文件会利用哪些字段来破坏解码器，现在每一个都有检查和 `tests/data/fuzz` 中的回归文件：

| field | check | regression input |
|---|---|---|
| DQT `Tq`, `Pq` (B.2.4.1) | id ≤ 3, precision 0 or 1, else drop the segment | `jpg_dqt_bad_table_id.jpg` |
| DHT `Tc`, `Th` (B.2.4.2) | class ≤ 1, id < 16, the symbol count fits the segment | |
| SOF sampling `Hi`, `Vi` | only 1 or 2 are decoded (the MCU buffer holds 4 blocks per component) | `jpg_sampling_7x4.jpg` |
| SOS `Ns` | 1..4, and every selector must name a SOF component | `jpg_sos_five_components.jpg` |
| COM length | the text gets its own NUL terminator | `jpg_com_unterminated.jpg` |
| image size | block grid `bg_w * bg_h` capped at 2^24 | |

One more limit: `ncomp` is clamped to 3, and the component lookup table only covers those three, so a four component (CMYK) JPEG is not turned into pixels.

还有一个限制：`ncomp` 被限制为 3，分量查找表也只覆盖这三个分量，所以四分量（CMYK）的 JPEG 不会被转成像素。

---

### 2. Restart markers 重启标记

An entropy-coded segment is one long bit string. One flipped bit makes the Huffman decoder lose sync, and every block after it is garbage. The DC predictor makes this worse: each DC is coded as a difference from the previous one, so an error carries on forever. **Restart intervals** (T.81 B.2.4.4 DRI, E.2.4) limit the damage. DRI says "every *Ri* MCUs", and the encoder then:

熵编码段是一条长长的比特串。翻转一个比特就会让哈夫曼解码器失去同步，之后的每个块都是垃圾。DC 预测让情况更糟：每个 DC 都编码为与前一个的差值，所以错误会一直传递下去。**重启间隔**（T.81 B.2.4.4 DRI、E.2.4）限制了损害范围。DRI 指定"每 *Ri* 个 MCU"，编码器于是：

1. pads the bit stream to a byte boundary with 1 bits,
2. writes `RSTm` (`FF D0`..`FF D7`, m counting 0..7 cyclically),
3. resets every DC predictor to 0 (and, in progressive scans, the EOB run).

1. 用 1 比特把比特流补齐到字节边界，
2. 写入 `RSTm`（`FF D0`..`FF D7`，m 在 0..7 之间循环），
3. 把每个 DC 预测值重置为 0（在渐进式扫描中还要重置 EOB 游程）。

Because the segments between RST markers are independent, a decoder can also decode them in parallel.

由于 RST 标记之间的各段相互独立，解码器也可以并行解码它们。

ffpic handles this in two places. `read_compressed_scan` copies the scan data out of the file, turns the stuffed `FF 00` back into `FF`, and drops the RST markers entirely, because they carry no data:

ffpic 在两个地方处理它。`read_compressed_scan` 把扫描数据从文件中拷出来，把填充的 `FF 00` 还原成 `FF`，并完全丢弃 RST 标记，因为它们不携带数据：

```c
        int n = fgetc(f);
        i++;
        if (n == 0x00) {
            // stuffed 0xff
            compressed[l++] = 0xFF;
        } else if (n != EOF && !(n >= 0xD0 && n <= 0xD7)) {
            VERR(jpg, "invalid marker %x in scan data", n);
            compressed[l++] = 0xFF;
            compressed[l++] = (uint8_t)n;
        }
        // restart markers are dropped, they only align the stream
```

Then `JPG_decode_scan` counts MCUs. When the count reaches zero, `scan_restart` does the decoder half of the three steps above:

然后 `JPG_decode_scan` 对 MCU 计数。计数到零时，`scan_restart` 完成上述三步中属于解码端的部分：

```c
static void
scan_restart(JPG *j, struct jpg_decoder dec[4], bool used[4],
             struct huffman_codec *hdec, int *eobrun, int *restarts)
{
    *restarts = j->dri.interval;
    for (int i = 0; i < 4; i++) {
        if (used[i]) {
            reset_decoder(&dec[i]);
        }
    }
    huffman_reset_stream(hdec);
    *eobrun = 0;
}
```

`huffman_reset_stream` skips the rest of the current byte, which is exactly the padding the encoder added. In a non-interleaved scan each *block* is one MCU, so the counter runs per block there (A.2.2).

`huffman_reset_stream` 跳过当前字节剩余的位，正好是编码器加的填充。在非交织扫描中每个*块*就是一个 MCU，所以那里按块计数（A.2.2）。

Be honest about what this does *not* do: since the markers are thrown away before decoding, ffpic does not check that RST numbers come in order, and it cannot resynchronise on a damaged interval. (`jpg_decoder` has a `last_rst_marker_seen` field, but nothing reads it.) For valid files the result is exact; `tests/data/jpg_restart.jpg` (DRI = 2) is checked against a reference.

需要如实说明它*没有*做什么：因为标记在解码前就被扔掉了，ffpic 不检查 RST 编号是否按顺序出现，也无法在损坏的间隔上重新同步。（`jpg_decoder` 有一个 `last_rst_marker_seen` 字段，但没有任何代码读取它。）对合法文件结果是精确的；`tests/data/jpg_restart.jpg`（DRI = 2）会与参考结果比对。

---

### 3. Progressive JPEG 渐进式 JPEG

A baseline scan sends each block completely (DC and all 63 ACs) before the next. A progressive file (`SOF2`, T.81 Annex G) sends the image several times, each scan adding detail, so a browser can show a blurry preview early. It uses two independent tools, and the four SOS fields that Lesson6 listed in its table finally get a meaning:

基线扫描在发送下一个块之前把当前块完整发完（DC 和全部 63 个 AC）。渐进式文件（`SOF2`，T.81 附录 G）则把图像发送好几遍，每次扫描增加一些细节，这样浏览器可以很早显示一个模糊的预览。它使用两种相互独立的工具，Lesson6 表格里列出的四个 SOS 字段终于有了意义：

- **Spectral selection** `Ss..Se`: this scan carries only the zigzag coefficients `Ss` to `Se`. DC (`Ss = Se = 0`) is always a scan of its own.
- **Successive approximation** `Ah, Al`: this scan carries the coefficients shifted right by `Al` bits. `Ah = 0` means the first visit; `Ah != 0` means a refinement that adds the single bit `Al`.

- **频谱选择** `Ss..Se`：这次扫描只携带 zigzag 序号从 `Ss` 到 `Se` 的系数。DC（`Ss = Se = 0`）总是单独一次扫描。
- **逐次逼近** `Ah, Al`：这次扫描携带右移了 `Al` 位的系数。`Ah = 0` 表示首次访问；`Ah != 0` 表示一次精化，只补充第 `Al` 位。

The repository's `tests/data/jpg_prog_420.jpg` uses the classic libjpeg script. Dumping its SOS headers gives:

仓库中的 `tests/data/jpg_prog_420.jpg` 使用经典的 libjpeg 扫描脚本。把它的 SOS 头打印出来：

| # | components | Ss..Se | Ah | Al | kind |
|---|---|---|---|---|---|
| 1 | Y Cb Cr | 0..0 | 0 | 1 | DC first, interleaved |
| 2 | Y | 1..5 | 0 | 2 | AC first, low band |
| 3 | Cr | 1..63 | 0 | 1 | AC first |
| 4 | Cb | 1..63 | 0 | 1 | AC first |
| 5 | Y | 6..63 | 0 | 2 | AC first, high band |
| 6 | Y | 1..63 | 2 | 1 | AC refine |
| 7 | Y Cb Cr | 0..0 | 1 | 0 | DC refine |
| 8 | Cr | 1..63 | 1 | 0 | AC refine |
| 9 | Cb | 1..63 | 1 | 0 | AC refine |
| 10 | Y | 1..63 | 1 | 0 | AC refine |

Between scans there are new DHT segments, because each band has its own symbol statistics. That is why `read_dht` frees and replaces a table instead of assuming each id is defined once, and why `init_decoder` only builds the tables a scan will actually use (`need_dc`, `need_ac`).

扫描之间夹着新的 DHT 段，因为每个频带有自己的符号统计。这就是为什么 `read_dht` 会释放并替换已有的表，而不是假设每个 id 只定义一次；也是为什么 `init_decoder` 只建立这次扫描真正用到的表（`need_dc`、`need_ac`）。

`decode_data_unit` handles all four kinds with the same signature. A baseline block is just `start = 0, end = 63, high = 0, low = 0`. Let `positive = 1 << Al`.

`decode_data_unit` 用同一个函数签名处理全部四种扫描。基线块只是 `start = 0, end = 63, high = 0, low = 0` 的特例。令 `positive = 1 << Al`。

#### DC first and DC refine (G.1.2.1) DC 首次与 DC 精化

```c
    if (start == 0) {
        if (high == 0) {
            int dc = huffman_decode_symbol(hdec, d->dc);
            ...
            if (dc) {
                d->prev_dc += get_vlc(READ_BITS(hdec->v, dc), dc);
            }
            buf[0] = d->prev_dc * positive;
        } else {
            if (READ_BIT(hdec->v)) {
                buf[0] |= positive;
            }
        }
```

The first DC scan is the baseline DC decoding, with the value scaled up by `Al`. A DC refinement is a raw bit, not even Huffman coded.

首次 DC 扫描就是基线的 DC 解码，只是数值按 `Al` 放大。DC 精化是一个原始比特，连哈夫曼编码都没有。

#### AC first: the EOB run (G.1.2.2) AC 首次：EOB 游程

In a baseline block, symbol `0x00` is EOB: "the rest of this block is zero". In a progressive AC scan, a band is often zero in hundreds of blocks in a row, so the symbol `R/0` with `R < 15` becomes **EOBn**: the rest of this block *and* the next `2^R - 1 + (R extra bits)` blocks are zero (Table G.1). The run must survive across calls, so it lives in `eobrun`, owned by the scan:

在基线块里，符号 `0x00` 是 EOB："这个块剩下的都是零"。在渐进式 AC 扫描中，一个频带常常在连续几百个块里都是零，所以符号 `R/0`（`R < 15`）变成了 **EOBn**：这个块剩下的部分*以及*接下来 `2^R - 1 + (R 个附加比特)` 个块都是零（表 G.1）。这个游程必须跨调用保留，所以它存放在由扫描持有的 `eobrun` 中：

```c
        if (*eobrun > 0) {
            (*eobrun)--;
            return true;
        }
        while (i <= end) {
            int ac = huffman_decode_symbol(hdec, d->ac);
            ...
            if (bits == 0) {
                if (lead_zero == 15) {
                    // ZRL, sixteen zeros
                    i += 16;
                    continue;
                }
                // the run covers this block and the eobrun blocks after it
                *eobrun = (1 << lead_zero) - 1;
                if (lead_zero) {
                    *eobrun += READ_BITS(hdec->v, lead_zero);
                }
                return true;
            }
            i += lead_zero;
            if (i > end) {
                VERR(jpg, "ac run %d past the band end %d", lead_zero, end);
                return false;
            }
            buf[zigzag[i]] = get_vlc(READ_BITS(hdec->v, bits), bits) * positive;
            i++;
        }
```

Note the `i > end` check: a damaged run length must not write outside the band, or outside the 64 entry block.

注意 `i > end` 的检查：损坏的游程长度不能写到频带之外，更不能写出 64 项的块。

#### AC refine (G.1.2.3) AC 精化

This is the tricky one, and most hand-written decoders get it wrong the first time. A refinement scan mixes two kinds of information while walking the band:

这是最棘手的部分，大多数手写解码器第一次都会写错。精化扫描在遍历频带时混合了两类信息：

- a coefficient that is **already non-zero** gets one correction bit, read raw: if 1, add `±positive` in the direction of its sign (`refine_coefficient`);
- a coefficient that is **still zero** may become `±positive` (`fresh`). The Huffman symbol says how many *still-zero* coefficients to skip first; the already non-zero ones it passes over do not count toward the run, but each of them consumes a correction bit.

- **已经非零**的系数得到一个修正比特（原始比特）：若为 1，就沿其符号方向加上 `±positive`（`refine_coefficient`）；
- **仍为零**的系数可能变成 `±positive`（`fresh`）。哈夫曼符号指出要先跳过多少个*仍为零*的系数；途经的非零系数不计入游程，但每个都要消耗一个修正比特。

```c
        while (i <= end) {
            int16_t *coef = &buf[zigzag[i]];
            if (*coef) {
                refine_coefficient(hdec, coef, positive, negative);
            } else {
                if (lead_zero == 0) {
                    break;
                }
                lead_zero--;
            }
            i++;
        }
        if (fresh) {
            ...
            buf[zigzag[i]] = fresh;
        }
```

An EOB run in a refinement scan still has to pass over the rest of the band and refine the non-zero coefficients. "End of band" only means "no new coefficients", not "nothing to read".

精化扫描中的 EOB 游程仍然要走完频带剩余部分，并精化其中的非零系数。"频带结束"只意味着"没有新系数"，而不是"没有东西可读"。

#### Interleaved and non-interleaved scans 交织与非交织扫描

A scan with several components is **interleaved** (A.2.3): it walks MCUs, and each MCU holds `H x V` blocks of each component. A scan with one component is **non-interleaved** (A.2.2): it walks that component's own block grid, one block at a time, and that grid covers only the real image, not the padded MCU grid. Mixing these up is a classic bug for 4:2:0 images whose width is not a multiple of 16. `JPG_decode_scan` computes the component's real size first:

包含多个分量的扫描是**交织**的（A.2.3）：按 MCU 遍历，每个 MCU 包含每个分量的 `H x V` 个块。只有一个分量的扫描是**非交织**的（A.2.2）：在该分量自己的块网格上逐块遍历，这个网格只覆盖真实图像，而不是补齐后的 MCU 网格。宽度不是 16 倍数的 4:2:0 图像上，把两者搞混是经典错误。`JPG_decode_scan` 先计算分量的真实尺寸：

```c
        int comp_w = (j->sof.width * h + j->hmax - 1) / j->hmax;
        int comp_h = (j->sof.height * v + j->vmax - 1) / j->vmax;
        int bx_n = (comp_w + 7) >> 3;
        int by_n = (comp_h + 7) >> 3;
        for (int by = 0; by < by_n; by++) {
            for (int bx = 0; bx < bx_n; bx++) {
                int idx = (by / v * j->vmax + by % v) * j->bg_w +
                          bx / h * j->hmax + bx % h;
```

Baseline JPEG is simply "one interleaved scan with `0..63`, `Ah = Al = 0`", so it takes exactly the same path.

基线 JPEG 就是"一次交织扫描，`0..63`，`Ah = Al = 0`"，所以走的是完全相同的路径。

---

### 4. Chroma upsampling 色度上采样

With 4:2:0 sampling, one Cb and one Cr block cover the same 16x16 area as four Y blocks. `YUV_to_BGRA32_16bit` in `utils/colorspace.c` produces a 16x16 BGRA tile from them. Upsampling is **replication**: output column `k` uses chroma column `k / h`, output row `i` uses chroma row `i / v`.

采用 4:2:0 采样时，一个 Cb 块和一个 Cr 块覆盖与四个 Y 块相同的 16x16 区域。`utils/colorspace.c` 中的 `YUV_to_BGRA32_16bit` 由它们生成一块 16x16 的 BGRA。上采样采用**复制**：输出第 `k` 列使用色度第 `k / h` 列，输出第 `i` 行使用色度第 `i / v` 行。

```c
    for (int k = 0; k < 8 * h; k++) {
        cidx[k] = k / h;
    }

    for (int i = 0; i < 8 * v; i++) {
        /* the Y plane holds h * v separate 8x8 blocks, not one 16x16 array */
        const int16_t *yrow = sY + ((i >> 3) * h) * 64 + (i & 7) * 8;
        const int16_t *urow = sU + (i / v) * 8;
        const int16_t *vrow = sV + (i / v) * 8;
        ...
            rd[k] = (CS_FIX(1.40200) * vv + CS_ONE_HALF) >> CS_SCALEBITS;
            gd[k] = (-CS_FIX(0.34414) * uu - CS_FIX(0.71414) * vv +
                     CS_ONE_HALF) >> CS_SCALEBITS;
            bd[k] = (CS_FIX(1.77200) * uu + CS_ONE_HALF) >> CS_SCALEBITS;
```

These are the JFIF equations from Lesson7, now in 16-bit fixed point (`CS_FIX`) instead of double. A chroma delta depends only on the chroma sample, so it is computed once per row and each pixel costs three adds and three clamps. A grey image (one component) passes a block of constant 128 as both chroma planes, which makes all deltas zero.

这就是 Lesson7 中的 JFIF 公式，只是改用 16 位定点（`CS_FIX`）而不是 double。色度差值只取决于色度样本，所以每行只算一次，每个像素只需三次加法和三次截断。灰度图（单分量）把一个全为 128 的块同时作为两个色度平面传入，使所有差值为零。

Replication is the simplest correct upsampler, and its cost is listed in the README's Known Limitations: colour edges are a little softer than libjpeg's output, which uses "fancy" (triangle-filter) upsampling. The mean error on a 4:2:0 test picture is about 0.9 higher. Replacing `cidx` with a 3:1 weighted average of the two nearest chroma samples would be a good exercise.

复制是最简单的正确上采样方法，其代价写在 README 的 Known Limitations 中：颜色边缘比 libjpeg 的输出稍软，因为 libjpeg 使用"fancy"（三角滤波）上采样。在一张 4:2:0 测试图上平均误差大约多 0.9。把 `cidx` 换成两个最近色度样本按 3:1 加权的平均，是一个很好的练习。

---

### 5. The fast IDCT 快速 IDCT

Lesson7 derived the 13-bit integer matrix and the "1-D on columns, then 1-D on rows" structure. `utils/idct.c` keeps that matrix (`idct_transform_p13`, with a few entries off by ±1 to match libjpeg) and adds three cheap speed-ups that do not change a single output bit.

Lesson7 推导了 13 位整数矩阵以及"先对列做一维、再对行做一维"的结构。`utils/idct.c` 保留了这个矩阵（`idct_transform_p13`，个别项有 ±1 的偏差以匹配 libjpeg），并增加了三个不改变任何输出比特的廉价加速。

**1. Even/odd symmetry.** The cosine matrix has mirrored rows: `M[7-x][u] = (-1)^u * M[x][u]`. So the even taps (u = 0, 2, 4, 6) and the odd taps can be summed once and shared by outputs `x` and `7 - x`. That halves the multiplies, 32 instead of 64 per 8-point pass:

**1. 奇偶对称。** 余弦矩阵的行是镜像的：`M[7-x][u] = (-1)^u * M[x][u]`。所以偶数项（u = 0, 2, 4, 6）和奇数项可以各求一次和，由输出 `x` 和 `7 - x` 共享。乘法次数减半，每次 8 点变换 32 次而不是 64 次：

```c
    for (int x = 0; x < 4; ++x) {
        const int *m = &idct_transform_p13[8 * x];
        const int even = m[0] * v[0] + m[2] * v[2] + m[4] * v[4] + m[6] * v[6];
        const int odd  = m[1] * v[1] + m[3] * v[3] + m[5] * v[5] + m[7] * v[7];
        out[x] = even + odd;
        out[7 - x] = even - odd;
    }
```

**2. Zero shortcuts.** After quantization most blocks are almost empty. `idct_1d_8_16bit` returns early if a column is all zero or has only its DC term, and `idct_8x8_16` checks the whole block first: if all 63 ACs are zero, every pixel has the same value, computed once.

**2. 零值捷径。** 量化之后大多数块几乎是空的。`idct_1d_8_16bit` 在一列全为零或只有 DC 项时提前返回；`idct_8x8_16` 先检查整个块：如果 63 个 AC 全为零，每个像素的值都相同，只算一次。

**3. Folded level shift.** The decoder must add 128 after the IDCT (A.3.1). Instead of a separate pass, the row pass rounding constant includes it: `kRowRound = 257 << 17` equals `(128 << 18) + (1 << 17)`, i.e. "+128" plus "+0.5" in the final `>> 18`.

**3. 合并电平偏移。** 解码器必须在 IDCT 之后加 128（A.3.1）。行变换的舍入常数已经包含了它，不必单独再做一遍：`kRowRound = 257 << 17` 等于 `(128 << 18) + (1 << 17)`，也就是在最后的 `>> 18` 中同时完成"+128"和"+0.5"。

```c
    const int kColScale = 11;
    const int kColRound = 1 << (kColScale - 1);
    const int kRowScale = 18;
    const int kRowRound = 257 << (kRowScale - 1);
```

`JPG_flush_image` asks the accelerator registry first:

`JPG_flush_image` 首先查询加速器注册表：

```c
    /* the SSE2 8x8 produces exactly what the scalar does, at about twice the
     * speed, so take it when the registry has one */
    struct accl_ops *acc = accl_find_idct8x8();
```

`x86_idct_8x8_sse2_16bit` in `arch/x86/sse2.c` multiplies the same matrix with `_mm_madd_epi16`, eight columns at a time, and rounds at the same two places, so its output is bit-exact with the scalar code. How that works, and how to measure it, is [Lesson16](Lesson16).

`arch/x86/sse2.c` 中的 `x86_idct_8x8_sse2_16bit` 用 `_mm_madd_epi16` 一次处理八列，乘的是同一个矩阵，并在相同的两处舍入，所以输出与标量代码逐比特一致。它的原理以及怎样测量性能，留给 [Lesson16](Lesson16)。

---

### 6. Running it backwards: the encoder 倒着走一遍：编码器

`JPG_encode` is the decoder read from bottom to top. It writes baseline `SOF0`, three components at 4:2:0, with the example tables of Annex K:

`JPG_encode` 就是把解码器从下往上读一遍。它写出基线 `SOF0`、三个 4:2:0 分量，并使用附录 K 中的示例表：

```
BGRA pixels
  └─ jpg_mcu_420()        RGB→YCbCr (JFIF), -128 level shift, 2x2 average for chroma,
                          edge pixels repeated to fill the last MCU
  └─ fdct_8x8()           13-bit integer forward DCT (dct_transform_p13)
  └─ push_and_quant()     zigzag + divide by the table (Annex K.1: y_quant, uv_quant)
  └─ encode_data_unit()   DC difference + category, AC (run, size) symbols, ZRL, EOB
                          with Annex K.3 tables (y_dc_count/y_dc_sym, ... uv_ac_sym)
  └─ pad last byte with 1 bits (F.1.2.3), FF→FF 00 stuffing in the bit writer
  └─ SOI APP0 DQT DQT SOF0 DHT x4 SOS <data> EOI
```

`encode_data_unit` is the mirror of Lesson6's DC/AC decoding. The value is sent as a size category, a Huffman symbol, followed by the low bits, with negative numbers in the "value − 1" one's complement form that `get_vlc` undoes on the decoding side:

`encode_data_unit` 是 Lesson6 中 DC/AC 解码的镜像。数值以尺寸类别（哈夫曼符号）加低位比特的形式发送，负数用"值 − 1"的反码形式，解码端由 `get_vlc` 还原：

```c
    int diff = buf[0] - d->prev_dc;
    ...
    d->prev_dc = buf[0];

    // F.1.4.1, Figure F.4
    int bitlen = encode_vlc(diff);
    huffman_encode_symbol(hdec, d->dc, bitlen);
    if (diff < 0) {
        diff = (1 << bitlen) + diff - 1;
    }
    if (bitlen) {
        ...
        WRITE_BITS(hdec->v, diff, bitlen);
    }
```

For the AC part, runs of 16 zeros become `0xF0` (ZRL), and the run/size byte is `lead_zero << 4 | aclen`. A block that does not end on a non-zero coefficient 63 gets `EOB`.

AC 部分中，16 个零的游程变成 `0xF0`（ZRL），游程/尺寸字节为 `lead_zero << 4 | aclen`。不以第 63 个非零系数结束的块会写出 `EOB`。

Two details to notice in `push_and_quant`. The table is applied in zigzag order, and `write_dqt` also writes it in zigzag order, so the decoder's `read_dqt` (which stores to `tdata[zigzag[i]]`) gets the natural order back. The divisor is computed as `(quant * 100 + 50) / 100` in float, which looks like libjpeg's quality-50 scaling formula. In integer arithmetic that would equal `quant`; in float it is `quant + 0.5`. So the encoder divides by a slightly larger step than the one it writes in DQT, while the decoder multiplies by the DQT value.

`push_and_quant` 中有两个细节值得注意。量化表按 zigzag 顺序使用，`write_dqt` 也按 zigzag 顺序写出，所以解码端 `read_dqt`（存入 `tdata[zigzag[i]]`）能还原出自然顺序。除数按 `(quant * 100 + 50) / 100` 以浮点计算，看起来像 libjpeg 质量 50 的缩放公式。在整数运算中它等于 `quant`；在浮点中却是 `quant + 0.5`。所以编码器除以的步长比它写进 DQT 的稍大，而解码器乘的是 DQT 中的值。

Limits, as stated in the README: 4:2:0 only, fixed tables (no quality setting), no restart markers, no progressive, no arithmetic coding. `test_encode` round-trips the output through our own decoder.

README 中写明的限制：只支持 4:2:0，固定量化表（没有质量参数），没有重启标记，没有渐进式，没有算术编码。`test_encode` 用我们自己的解码器对输出做往返测试。

---

### 7. Successor formats 后继格式

JPEG's weak points are easy to name once you have written it:

自己写过一遍 JPEG 之后，它的弱点就很容易说出来：

- **blocking**: each 8x8 block is quantized on its own, so at low rates the block edges show;
- **no prediction**: only DC is predicted, and only from the previous block; a smooth gradient or a repeated texture is paid for in full in every block;
- **Huffman coding** needs at least one bit per symbol and cannot adapt to local statistics.

- **块效应**：每个 8x8 块独立量化，低码率时块边界清晰可见；
- **没有预测**：只有 DC 被预测，而且只从前一个块预测；平滑渐变或重复纹理在每个块里都要全额付费；
- **哈夫曼编码**每个符号至少一比特，也无法适应局部统计。

Every later codec attacks some of these.

后来的每一种编解码器都针对其中的某几点。

#### JPEG 2000 (T.800)

JPEG 2000 replaces almost every stage:

JPEG 2000 几乎替换了每一个阶段：

| stage | JPEG (T.81) | JPEG 2000 (T.800) | ffpic code |
|---|---|---|---|
| container | markers | JP2 boxes (`jP  `, `ftyp`, `jp2h`, `jp2c`) around a marker codestream (SIZ, COD, QCD, SOT, SOD) | `format/jp2.c` |
| colour | YCbCr | RCT (reversible, integer) or ICT (= YCbCr) (Annex G) | `jp2_decode` |
| transform | 8x8 DCT | multi-level 2-D **wavelet** over a whole tile: 5/3 reversible or 9/7 irreversible (Annex F) | `idwt53_1d`, `idwt97_1d` |
| quantization | 64-entry table | one step size per subband (Annex E) | `band_dequant` |
| entropy coding | Huffman | bit-plane coding of **code blocks** (Annex D) driven by the **MQ** adaptive binary arithmetic coder (Annex C) | `t1_decode_cblk`, `coding/mq.c` |
| bitstream organisation | scans | packets, layers, precincts, tag trees (Annex B) | `packet_parse`, `tt_decode` |

**The wavelet.** A 1-D wavelet step splits a signal into a half-length low-pass and a half-length high-pass part. Repeating it on the low-pass part of rows and columns gives the familiar LL/HL/LH/HH pyramid. There are no blocks, so there are no block edges, and every resolution level is a ready-made thumbnail. The 5/3 filter is written as integer **lifting** steps, so it is exactly invertible, which is lossless JPEG 2000:

**小波。** 一维小波的一步把信号分成长度减半的低通部分和长度减半的高通部分。对行和列的低通部分反复进行，就得到熟悉的 LL/HL/LH/HH 金字塔。没有块，也就没有块边界，而且每一级分辨率都是现成的缩略图。5/3 滤波器写成整数**提升**步骤，因此可以精确求逆，这就是无损 JPEG 2000：

```c
        for (i = 0; i < sn; i++) {
            low[2 * i] -= (high[2 * IDX_CLIP(i - 1, dn)] +
                           high[2 * IDX_CLIP(i, dn)] + 2) >> 2;
        }
        for (i = 0; i < dn; i++) {
            high[2 * i] += (low[2 * i] +
                            low[2 * IDX_CLIP(i + 1, sn)]) >> 1;
        }
```

The 9/7 filter uses four float lifting steps (`JP2_97_ALPHA` .. `JP2_97_DELTA`) plus a scaling by `K`, and is lossy. `IDX_CLIP` implements the symmetric extension at the tile edges: there is no neighbour beyond the edge, so the nearest one is reused.

9/7 滤波器使用四个浮点提升步骤（`JP2_97_ALPHA` .. `JP2_97_DELTA`）加上一个 `K` 缩放，是有损的。`IDX_CLIP` 实现了瓦片边缘的对称延拓：边缘之外没有邻居，就重复使用最近的那个。

**Tier-1: code blocks and MQ.** Each subband is cut into code blocks (typically 64x64), and each block is coded independently, one **bit-plane** at a time from the most significant down. Each bit-plane has three passes (significance, refinement, cleanup). `t1_decode_cblk` starts with a cleanup pass, then cycles sig → ref → cleanup per lower plane. Each bit is coded with the MQ coder in one of 19 contexts chosen from the neighbours' state. The MQ coder is a binary arithmetic coder with a 47-state probability table (Table C.2 in `mq_states`), so a very predictable bit costs much less than one bit. `mq_dec_decode` is one interval subtraction, one comparison and sometimes a renormalisation:

**Tier-1：码块与 MQ。** 每个子带被切成码块（通常 64x64），每个码块独立编码，从最高有效位开始一次一个**比特平面**。每个比特平面有三遍（显著性、精化、清理）。`t1_decode_cblk` 先做一遍清理，之后每个更低的平面按 sig → ref → cleanup 循环。每个比特都用 MQ 编码器在 19 个上下文之一中编码，上下文由邻居的状态决定。MQ 编码器是一个二元算术编码器，带有 47 个状态的概率表（`mq_states` 中的表 C.2），所以一个非常容易预测的比特花费远小于一比特。`mq_dec_decode` 就是一次区间减法、一次比较，有时再加一次重归一化：

```c
    qe = st->qeval;
    m->a -= qe;
    if ((m->c >> 16) < qe) {
        /* LPS exchange */
        ...
        mq_dec_renorm(m);
    } else {
        m->c -= qe << 16;
        if ((m->a & 0x8000) == 0) {
            /* MPS exchange */
            ...
            mq_dec_renorm(m);
        } else {
            d = st->mps;
        }
    }
```

Because code blocks are independent and bit-planes are ordered, the stream can be truncated anywhere (quality layers) or reordered by resolution, so one file serves every bit rate. That flexibility is also why JPEG 2000 is much harder to implement than JPEG, and why it never displaced JPEG on the web.

由于码块相互独立、比特平面有序，码流可以在任意位置截断（质量层），也可以按分辨率重排，一个文件就能适应各种码率。正是这种灵活性使 JPEG 2000 比 JPEG 难实现得多，也是它始终没能在 Web 上取代 JPEG 的原因。

**What ffpic implements.** The decoder in `format/jp2_dec.c` covers a deliberately small subset, and says so at the top of the file. It handles 5/3 and 9/7, one tile part per tile, LRCP progression, a single quality layer, no SOP/EPH, no code-block style flags, 8-bit samples, no subsampling, one or three components, and `pclr`/`cmap` palettes. Anything else returns `-ENOTSUP` from `jp2_decode`, and `picinfo` still prints the header metadata. The file must start with the JP2 signature box; `JP2_load` checks it. The tests compare `jp2_lossless.jp2`, `jp2_lossy.jp2`, `jp2_tiles.jp2` and others against reference PPM/PGM files.

**ffpic 实现了什么。** `format/jp2_dec.c` 中的解码器有意只覆盖一个很小的子集，并在文件开头写明了这一点。它支持 5/3 和 9/7、每个瓦片一个瓦片部分、LRCP 顺序、单一质量层、无 SOP/EPH、无码块样式标志、8 位样本、无子采样、一个或三个分量，以及 `pclr`/`cmap` 调色板。其他情况由 `jp2_decode` 返回 `-ENOTSUP`，`picinfo` 仍会打印头部元数据。文件必须以 JP2 签名盒开头，`JP2_load` 会检查它。测试把 `jp2_lossless.jp2`、`jp2_lossy.jp2`、`jp2_tiles.jp2` 等文件与参考 PPM/PGM 比对。

#### Towards WebP, HEIF and AVIF 走向 WebP、HEIF 和 AVIF

The winning direction did not come from JPEG 2000. It came from **video coding**, where intra frames already had to be small. VP8 (inside WebP), HEVC (inside HEIF) and AV1 (inside AVIF) all keep JPEG's block + transform idea, but change three things:

胜出的方向并不来自 JPEG 2000，而是来自**视频编码**，因为视频的帧内图像本来就必须很小。VP8（WebP 内部）、HEVC（HEIF 内部）和 AV1（AVIF 内部）都保留了 JPEG"分块 + 变换"的思路，但改了三件事：

1. **Intra prediction.** Before transforming a block, predict it from the already decoded pixels above and to the left (DC, horizontal, vertical, angular modes) and code only the *residual*. A smooth sky becomes almost all zeros.
2. **Flexible transforms.** Integer DCT approximations in several sizes (4x4 up to 32x32 or 64x64), chosen per block, plus a deblocking **loop filter** that hides the remaining edges.
3. **Adaptive arithmetic coding.** VP8's boolean coder (`coding/booldec.c`), HEVC's CABAC (`coding/cabac.c`) and AV1's multi-symbol coder follow the same idea as MQ: context-modelled probabilities instead of fixed Huffman tables.

1. **帧内预测。** 变换一个块之前，先用上方和左侧已解码的像素预测它（DC、水平、垂直、角度模式），只编码*残差*。平滑的天空几乎全变成零。
2. **灵活的变换。** 多种尺寸（从 4x4 到 32x32 或 64x64）的整数 DCT 近似，按块选择，再加上去块效应的**环路滤波**来掩盖剩下的边界。
3. **自适应算术编码。** VP8 的布尔编码器（`coding/booldec.c`）、HEVC 的 CABAC（`coding/cabac.c`）和 AV1 的多符号编码器与 MQ 思路相同：用基于上下文建模的概率代替固定的哈夫曼表。

```
JPEG :            8x8 DCT → quant → Huffman
WebP : predict →  4x4 DCT/WHT → quant → boolean arithmetic → loop filter
HEVC : predict →  4..32 DCT/DST → quant → CABAC → deblock + SAO
```

The pipeline from [Lesson1](Lesson1) is still there. Each stage just got smarter.

[Lesson1](Lesson1) 中的流程依然在那里，只是每个阶段都变得更聪明了。

---

### Summary 小结

- `format/jpg.c` decodes every scan into coefficient planes and builds pixels once at EOI; that is what makes progressive decoding fit.
- Restart markers are removed in `read_compressed_scan`; `scan_restart` resets the DC predictors, the EOB run and the bit position every *Ri* MCUs.
- Progressive JPEG = spectral selection × successive approximation; the AC refinement pass is the subtle one.
- Chroma is upsampled by replication; the IDCT is the Lesson7 matrix with symmetry, zero shortcuts and a folded level shift, with an optional bit-exact SSE2 version.
- The encoder is the same pipeline reversed, with Annex K tables.
- JPEG 2000 replaced the DCT with wavelets and Huffman with MQ; WebP/HEIF/AVIF kept the blocks but added prediction and arithmetic coding.

- `format/jpg.c` 把每次扫描解码进系数平面，在 EOI 时一次性生成像素；正是这一点让渐进式解码能够融入。
- 重启标记在 `read_compressed_scan` 中去掉；`scan_restart` 每 *Ri* 个 MCU 重置 DC 预测值、EOB 游程和比特位置。
- 渐进式 JPEG = 频谱选择 × 逐次逼近；其中 AC 精化最为微妙。
- 色度用复制方式上采样；IDCT 就是 Lesson7 的矩阵，加上对称性、零值捷径和合并的电平偏移，另有一个逐比特一致的可选 SSE2 版本。
- 编码器就是把同一流程反过来，使用附录 K 的表。
- JPEG 2000 用小波替换了 DCT，用 MQ 替换了哈夫曼；WebP/HEIF/AVIF 保留了分块，但加入了预测和算术编码。

Next 下一课: [Lesson9](Lesson9), the WebP spec and parsing the format. WebP 规范，解析格式。
