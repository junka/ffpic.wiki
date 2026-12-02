continued from [Lesson10](Lesson10)

接上一课 [Lesson10](Lesson10)

### Lesson11: WebP prediction, display, and then loop filter WebP 预测、显示与环路滤波

REF
- [RFC 6386](https://www.rfc-editor.org/rfc/rfc6386.html) §12 (intra prediction), §14.5 (summation), §15 (loop filter)
- [RFC 9649](https://www.rfc-editor.org/rfc/rfc9649.html) §2.7.1.2 (alpha)
- code: [format/webp.c](https://github.com/junka/ffpic/blob/main/format/webp.c), [coding/predict.c](https://github.com/junka/ffpic/blob/main/coding/predict.c), [utils/colorspace.c](https://github.com/junka/ffpic/blob/main/utils/colorspace.c)

At the end of [Lesson10](Lesson10) every 4x4 block had become a block of *residuals*: small signed numbers, not pixels. In JPEG ([Lesson7](Lesson7)) the IDCT output plus 128 already is the pixel. In VP8 it is only a correction. The pixel is

在 [Lesson10](Lesson10) 的结尾，每个 4x4 块都变成了一个*残差*块：小的有符号数，而不是像素。在 JPEG（[Lesson7](Lesson7)）中，IDCT 的输出加 128 就是像素。而在 VP8 中，它只是一个修正量。像素是

```
pixel = clamp255( prediction + residual )        RFC 6386 §14.5
```

where the prediction is guessed from pixels already decoded above and to the left. A good guess leaves a residual near zero, which costs almost nothing to code. This is the single biggest idea VP8 adds over JPEG, and it comes from video coding (H.264 has the same intra modes).

其中预测值是根据上方和左方已经解码的像素猜出来的。猜得好，残差就接近零，编码几乎不花代价。这是 VP8 相对 JPEG 增加的最重要的思想，它来自视频编码（H.264 有相同的帧内模式）。

---
### Reconstruction order 重建顺序

Because a macroblock is predicted from its neighbours, the order is strict. `vp8_decode` in [format/webp.c](https://github.com/junka/ffpic/blob/main/format/webp.c) does:

因为宏块是从邻居预测的，所以顺序是严格的。[format/webp.c](https://github.com/junka/ffpic/blob/main/format/webp.c) 中的 `vp8_decode` 这样做：

```c
    for (int y = 0; y < mbrows; y++) {
        bool_dec *bt = btree[y & (w->k.nbr_partitions - 1)];
        struct context left = { .ctx = {0,}};
        for (int x = 0; x < mbcols; x++) {
            block = blocks + y * mbcols + x;
            vp8_decode_mb_header(w, br, block, y, x);                  // modes  (Lesson10)
            vp8_decode_residual_data(w, block, coeffs, bt, &left, top); // residual (Lesson10)
            uint8_t *yout = Y + y_stride * y * 16 + x * 16;
            uint8_t *uout = U + 8 * uv_stride * y + x * 8;
            uint8_t *vout = V + 8 * uv_stride * y + x * 8;
            vp8_prerdict_mb(block, coeffs, y, yout, uout, vout, y_stride, uv_stride);
        }
    }
    /* then, for every macro block again */
                loopfilter(w, block, filter_type, y, yout, uout, vout, y_stride, uv_stride);
    /* then */
    YUV420_to_BGRA32(w->data, pitch, Y, U, V, y_stride, uv_stride, mbrows, mbcols);
```

Per macroblock, the full order is:

每个宏块完整的顺序是：

```
1. MB header from partition 1         segment, skip, y mode (+16 sub modes), uv mode
2. coefficients from token partition  -> dequant -> WHT -> IDCT -> residuals[384]
3. luma:   16x16 mode: predict whole 16x16, add 16 residual blocks
           B_PRED:     for each 4x4 sub-block n = 0..15 in raster order
                           predict n from its neighbours, add residual n
4. chroma: predict U 8x8, add 4 blocks; predict V 8x8, add 4 blocks
--- after ALL macroblocks ---
5. loop filter, macroblock by macroblock in raster order
6. YUV 4:2:0 -> BGRA
7. ALPH plane -> byte 3 of each pixel (in WEBP_load)
```

Two points about this order:

关于这个顺序有两点：

- In B_PRED, sub-block 5 is predicted from the *reconstructed* sub-blocks 1 and 4, so residual 4 must be added before predicting 5. That is why `pred_luma` adds each residual right after its prediction, inside the loop.
- The loop filter runs after the whole frame. RFC 6386 §15.1 says intra prediction uses pixels that are "not yet filtered", so filtering a macroblock before its right and lower neighbours are predicted would be wrong. A real-time decoder filters with a delay of one row and keeps an unfiltered copy of the row above; ffpic keeps the whole frame, which is simpler.

- 在 B_PRED 中，子块 5 是从*已重建*的子块 1 和 4 预测出来的，所以必须先加上残差 4，再预测 5。这就是为什么 `pred_luma` 在循环里每次预测完马上加上残差。
- 环路滤波在整帧之后进行。RFC 6386 §15.1 说帧内预测使用的是“尚未滤波”的像素，所以在右边和下面的邻居预测之前就对一个宏块滤波是错的。实时解码器会延迟一行再滤波，并保存上一行未滤波的副本；ffpic 保留整帧，更简单。

---
### Planes with borders 带边框的平面

Prediction reads the row above and the column to the left. What is above the first row? RFC 6386 §12: **127** for pixels above the top row (including the corner), **129** for pixels left of the left column. Odd-looking values, but deliberate: they are close to mid-grey and differ, so a TM prediction (below) of the corner does not cancel out.

预测要读取上方一行和左边一列。第一行的上面是什么？RFC 6386 §12：顶行以上的像素（包括角上那个）取 **127**，左列以左的像素取 **129**。看起来奇怪，但这是有意的：它们接近中灰，又彼此不同，这样角上的 TM 预测（见下）不会抵消掉。

ffpic allocates each plane with one extra row on top and one extra byte in front of *every* row, and fills them with those values:

ffpic 给每个平面多分配顶部的一行，以及*每一行*前面的一个字节，并填入这些值：

```c
    int y_stride = mb_width + 1;
    ...
    memset(Y_buf, 127, y_size);
    ...
    uint8_t *Y = Y_buf + y_stride + 1;
    for (int r = 0; r < mbrows * 16; r++) {
        Y[r * y_stride - 1] = 129;
    }
```

```
       -1   0   1   2  ...  W-1
  -1 [127 127 127 127 ... 127]    <- border row
   0 [129  y   y   y  ...  y ]
   1 [129  y   y   y  ...  y ]    <- every row has its own left border byte
```

Before commit `2c23e9c` the stride had no extra byte, so "left of column 0 in row r" was the last pixel of row r-1, and the last luma column came out two levels too bright. A one-byte layout mistake, visible only in a pixel-exact comparison against `dwebp`.

在提交 `2c23e9c` 之前，行距没有这个额外字节，于是“第 r 行第 0 列的左边”就成了第 r-1 行的最后一个像素，亮度的最后一列亮了两个灰度级。一个单字节的布局错误，只有在和 `dwebp` 逐像素比较时才能看出来。

---
### 16x16 luma and 8x8 chroma modes 16x16 亮度与 8x8 色度模式

RFC 6386 §12.2, §12.3. Four modes, the same for luma 16x16 and each 8x8 chroma plane. With `A` = row above, `L` = column left, `P` = the corner above-left:

RFC 6386 §12.2、§12.3。四种模式，16x16 亮度和每个 8x8 色度平面都一样。设 `A` = 上方一行，`L` = 左边一列，`P` = 左上角：

```
DC_PRED   every pixel = average of A and L
V_PRED    every row   = A                    (copy down)
H_PRED    every column = L                   (copy right)
TM_PRED   pixel(r,c)  = clamp(L[r] + A[c] - P)   "TrueMotion"
```

TM is a 2-D gradient: it assumes the change along the row above continues in every row. The code is short:

TM 是一个二维梯度：它假设上方那一行的变化在每一行中继续。代码很短：

```c
static inline void pred_TM(uint8_t *dst, uint8_t *top, uint8_t *left, int size, int stride) {
    for (int i = 0; i < size; ++i) {
        for (j = 0; j < size; ++j) {
            DST(i, j) = clamp(left[i] + top[j] - top[-1], 255);
        }
    }
}
```

DC is the only mode that treats the frame edge specially: it averages only the neighbours that exist, and uses 128 at the top-left macroblock. `pred_DC_16`:

DC 是唯一对帧边缘做特殊处理的模式：它只对存在的邻居求平均，左上角的宏块用 128。`pred_DC_16`：

```c
    if (x == 0 && y == 0) {
      dc = 0x80;
    } else if (y == 0 || x == 0) {
      dc = DC_ROUND(dc, 4);     // 16 samples
    } else {
      dc = DC_ROUND(dc, 5);     // 32 samples
    }
```

`pred_DC_UV` is the same with 8 and 16 samples (shift 3 and 4). V, H and TM simply use the 127/129 border values.

`pred_DC_UV` 一样，只是用 8 个和 16 个样本（移位 3 和 4）。V、H 和 TM 直接使用 127/129 的边框值。

A bug from history in `pred_HE_16`: it used to read `dst[-1]` as the left column. Without the border byte that aliased the previous row (commit `6eb8abc`), so the code now takes the left column from the `left[]` array that `pred_luma` fills:

`pred_HE_16` 中的一个历史 bug：它曾经把 `dst[-1]` 当作左边一列来读。在没有边框字节时，这会指向上一行（提交 `6eb8abc`），所以现在代码从 `pred_luma` 填好的 `left[]` 数组中读取左边一列：

```c
        memset(dst, left[j], 16);
```

---
### B_PRED: sixteen 4x4 predictions B_PRED：十六个 4x4 预测

RFC 6386 §12.3. When the luma mode is `B_PRED`, each 4x4 sub-block picks one of ten modes. They use the 4 pixels above (`A..D`), 4 above-right (`E..H`), 4 left (`I..L`) and the corner `P`:

RFC 6386 §12.3。当亮度模式是 `B_PRED` 时，每个 4x4 子块从十种模式中选一种。它们使用上方 4 个像素（`A..D`）、右上方 4 个（`E..H`）、左边 4 个（`I..L`）以及角点 `P`：

```
 P | A B C D | E F G H
 --+---------+
 I | . . . . |
 J | . . . . |
 K | . . . . |
 L | . . . . |
```

| mode | direction | function in coding/predict.c |
|---|---|---|
| B_DC_PRED | average of A..D and I..L | `pred_B_DC` |
| B_TM_PRED | TrueMotion | `pred_B_TM` |
| B_VE_PRED | vertical, smoothed | `pred_B_VE` |
| B_HE_PRED | horizontal, smoothed | `pred_B_HE` |
| B_LD_PRED | down-left 45° (uses E..H) | `pred_B_LD` |
| B_RD_PRED | down-right 45° | `pred_B_RD` |
| B_VR_PRED | vertical-right (~26°) | `pred_B_VR` |
| B_VL_PRED | vertical-left (uses E..H) | `pred_B_VL` |
| B_HD_PRED | horizontal-down | `pred_B_HD` |
| B_HU_PRED | horizontal-up | `pred_B_HU` |

The diagonal modes interpolate between edge pixels with two small filters:

斜向模式用两个小滤波器在边缘像素之间插值：

```c
#define AVG3(a, b, c)  ((uint8_t)(((uint32_t)(a) + ((uint32_t)(b) * 2) + (c) + 2) >> 2))
#define AVG2(a, b) (((a) + (b) + 1) >> 1)
```

Two differences from the 16x16 modes surprise most people. First, `B_VE_PRED` is not a plain copy, it smooths the row above with `AVG3`:

有两点和 16x16 模式的差别会让大多数人意外。第一，`B_VE_PRED` 不是简单复制，它用 `AVG3` 对上方一行做了平滑：

```c
    const uint8_t vals[4] = {
        AVG3P(top),
        AVG3P(top + 1),
        AVG3P(top + 2),
        AVG3P(top + 3),
    };
```

Second, `B_DC_PRED` has no edge case: it always averages 8 values, and at the frame edge those are the 127/129 border values. Then the down-left diagonal, where each anti-diagonal gets one value:

第二，`B_DC_PRED` 没有边缘特例：它总是对 8 个值求平均，在帧边缘就用 127/129 的边框值。再看左下斜向模式，每条反对角线取同一个值：

```c
    DST(0, 0) = AVG3P(top + 1);
    DST(1, 0) = DST(0, 1) = AVG3P(top + 2);
    DST(2, 0) = DST(1, 1) = DST(0, 2) = AVG3P(top + 3);
    DST(3, 0) = DST(2, 1) = DST(1, 2) = DST(0, 3) = AVG3P(top + 4);
    DST(3, 1) = DST(2, 2) = DST(1, 3) = AVG3P(top + 5);
    DST(3, 2) = DST(2, 3) = AVG3P(top + 6);
    DST(3, 3) = AVG3(top[6], top[7], top[7]);
```

(The macro is `#define DST(y, x) dst[x + y*stride]`, so the first argument is the row.)

（宏定义是 `#define DST(y, x) dst[x + y*stride]`，所以第一个参数是行。）

#### The above-right pixels 右上方的像素

`E..H` is the tricky part. For sub-block 3 (top-right of the macroblock), `E..H` belong to the macroblock above and to the right, already decoded. But for sub-blocks 7, 11 and 15 the pixels to the upper right are in the *current* macroblock's right neighbour, which does not exist yet. RFC 6386 §12.3 says: sub-blocks 3, 7, 11 and 15 all use the same pixels, row -1 columns 16..19 of the macroblock (from the row above). On the rightmost macroblock those use the value of pixel (-1, 15), and on the top macroblock row they are 127.

`E..H` 是最棘手的部分。对子块 3（宏块右上角），`E..H` 属于右上方那个已经解码的宏块。但对子块 7、11、15，右上方的像素在*当前*宏块的右邻居里，而它还没解码。RFC 6386 §12.3 规定：子块 3、7、11、15 都使用同一组像素，即宏块上方第 -1 行的第 16..19 列。在最右侧的宏块中这些像素取像素 (-1, 15) 的值，在顶部的宏块行中取 127。

`pred_luma` builds `top[-1..7]` for every sub-block. Reading it against the RFC is a good exercise, because ffpic differs in two places:

`pred_luma` 为每个子块构建 `top[-1..7]`。对照 RFC 阅读它是很好的练习，因为 ffpic 有两处不同：

```c
            } else if (y > 0 && ys == 0) {
                memcpy(top, dst + xs * 4 - stride, 8);
                ...
                if (x == ((stride / 16) - 1) && xs == 3) {
                    memset(topright, 127, 4);          // <- added note: RFC uses pixel (-1,15)
                }
            } else {
                memcpy(top, dst + (ys * 4)* stride + xs * 4 - stride, 4);
                if (xs == 3) {
                    memset(topright, 127, 4);          // <- added note: RFC reuses sub-block 3's pixels
                }
                ...
```

So for sub-blocks 7, 11, 15, and for sub-block 3 of the rightmost macroblock, ffpic predicts with 127 where the RFC uses real pixels. Only `B_LD_PRED` and `B_VL_PRED` read `E..H`, so the difference shows only when an encoder picks those modes in those positions; the small test images compared against `dwebp` evidently do not hit it. Fixing it would mean saving row -1 columns 16..19 once per macroblock and reusing it for all four right-column sub-blocks.

所以对于子块 7、11、15，以及最右侧宏块的子块 3，ffpic 用 127 去预测，而 RFC 用的是真实像素。只有 `B_LD_PRED` 和 `B_VL_PRED` 会读 `E..H`，所以只有当编码器在这些位置选择了这两种模式时才会出现差异；和 `dwebp` 对比的小测试图像显然没有遇到。要修复它，需要每个宏块保存一次第 -1 行的第 16..19 列，并在右侧一列的四个子块中复用。

#### Adding the residual 加上残差

After each prediction, the residual block from [Lesson10](Lesson10) is added and clamped to 0..255 (RFC 6386 §14.5):

每次预测之后，加上 [Lesson10](Lesson10) 得到的残差块，并截断到 0..255（RFC 6386 §14.5）：

```c
static void add_residue_subblock(int16_t *coff, uint8_t *dst, int stride)
{
    int16_t *c = coff;
    uint8_t *d = dst;
    for (int l = 0; l < 16; l++) {
        d[l % 4] = clamp((*c++) + d[l % 4], 255);
        if (l % 4 == 3) {
          d += stride;
        }
    }
}
```

`coeffs[0..255]` are the 16 luma blocks in raster order, `coeffs[256..319]` U and `coeffs[320..383]` V, which is why `vp8_prerdict_mb` passes `coeffs+256` to `pred_chrome` and `pred_chrome` passes `coff+64` for V.

`coeffs[0..255]` 是按光栅顺序排列的 16 个亮度块，`coeffs[256..319]` 是 U，`coeffs[320..383]` 是 V，所以 `vp8_prerdict_mb` 把 `coeffs+256` 传给 `pred_chrome`，`pred_chrome` 又为 V 传入 `coff+64`。

---
### The loop filter 环路滤波

RFC 6386 §15. Quantizing 4x4 blocks independently leaves visible steps at block edges ("blocking"). The loop filter smooths across edges, but only where the step is small enough to be a coding artefact, not a real edge in the picture. It is called *loop* filter because in video the filtered frame is what later frames predict from, so it sits inside the decoding loop. For a still WebP it is simply the last pixel-changing step.

RFC 6386 §15。独立量化 4x4 块会在块边界留下可见的台阶（“块效应”）。环路滤波在边界两侧做平滑，但只在台阶小到可以认为是编码造成的、而不是图像中真实边缘的地方。之所以叫*环路*滤波，是因为在视频中，后续帧要从滤波后的帧做预测，所以它位于解码环路之内。对静态 WebP 来说，它就是最后一个改变像素的步骤。

#### Control parameters 控制参数

From the header ([Lesson10](Lesson10)): `filter_type` (1 = simple, 0 = normal), `loop_filter_level` 0..63 (0 = off), `sharpness_level` 0..7, plus per-segment and per-mode adjustments. `calculate_filter_control_parameter` turns them into three numbers per segment and per "is B_PRED" (RFC 6386 §15.4):

来自帧头（[Lesson10](Lesson10)）：`filter_type`（1 = 简单，0 = 普通）、`loop_filter_level` 0..63（0 = 关闭）、`sharpness_level` 0..7，以及按分段和按模式的调整。`calculate_filter_control_parameter` 把它们转换成每个分段、每种“是否 B_PRED”下的三个数（RFC 6386 §15.4）：

```c
            uint8_t ilevel = level;
            if (w->k.sharpness_level > 0) {
                ilevel >>= ((w->k.sharpness_level > 4) ? 2 : 1);
                if (ilevel > 9 - w->k.sharpness_level) {
                    ilevel = 9 - w->k.sharpness_level;
                }
            }
            if (ilevel < 1) {
                ilevel = 1;
            }

            filter->sub_limit = (level << 1) + ilevel;
            filter->inter_limit = ilevel;
            filter->hev_thresh = (level >= 40) ? 2 : (level >= 15) ? 1 : 0;
```

| name in ffpic | RFC name | role |
|---|---|---|
| `inter_limit` | interior_limit | max difference allowed *inside* each side of the edge; higher sharpness lowers it, so fewer edges are touched |
| `sub_limit` | sub_bedge_limit = level*2 + interior | max step across an inner 4x4 edge |
| `sub_limit + 4` (`mb_limit`) | mbedge_limit = (level+2)*2 + interior | max step across a macroblock edge, a little more permissive |
| `hev_thresh` | hev_threshold | "high edge variance": above it, only touch the 2 pixels at the edge |

`level` here already includes the segment value and `mode_ref_lf_delta_update[0]` (the intra delta), plus `mb_mode_delta_update[0]` for B_PRED macroblocks. Commit `6eb8abc` fixed this to be computed per segment; it used to be per token partition, which has nothing to do with filtering.

这里的 `level` 已经包含了分段的值和 `mode_ref_lf_delta_update[0]`（帧内增量），B_PRED 宏块还要加上 `mb_mode_delta_update[0]`。提交 `6eb8abc` 把它改成按分段计算；之前是按系数分区计算的，而那与滤波毫无关系。

#### Which edges, in which order 哪些边、什么顺序

RFC 6386 §15.1, and the order "must be respected by any implementation", because each step reads pixels the previous one wrote:

RFC 6386 §15.1，而且这个顺序“任何实现都必须遵守”，因为每一步都会读取上一步写过的像素：

```
1. left macroblock edge        (if x > 0)              HFilter16 / SimpleHFilter16
2. 3 inner vertical edges      (if filter_inner)       HFilter16i
3. top macroblock edge         (if y > 0)              VFilter16 / SimpleVFilter16
4. 3 inner horizontal edges    (if filter_inner)       VFilter16i

    ┆   ┆   ┆   ┆                 ═══════════════  <- 3
    1   2   2   2                 ---------------  <- 4
    ┆   ┆   ┆   ┆                 ---------------  <- 4
    ┆   ┆   ┆   ┆                 ---------------  <- 4
```

Inner edges are skipped for a macroblock that is not B_PRED and has no coefficients: such a block is one smooth prediction, it has no internal 4x4 seams to hide. In ffpic:

对于不是 B_PRED 且没有系数的宏块，内部边会被跳过：这样的块是一整块平滑的预测，没有需要掩盖的 4x4 接缝。在 ffpic 中：

```c
    bool filter_inner =
        (block->intra_y_mode == B_PRED) || !block->mb_skip_coeff;
```

#### Simple filter 简单滤波

Luma only. For each of the 16 pixel positions along an edge, look at `p1 p0 | q0 q1`. RFC 6386 §15.2 filters when `|p0-q0|*2 + |p1-q1|/2 <= edge_limit`. ffpic (like libwebp) multiplies both sides by 2 to stay in integers without losing the `/2`:

只处理亮度。对沿着边的 16 个像素位置中的每一个，看 `p1 p0 | q0 q1`。RFC 6386 §15.2 在 `|p0-q0|*2 + |p1-q1|/2 <= edge_limit` 时滤波。ffpic（和 libwebp 一样）把两边都乘以 2，用整数运算又不丢掉 `/2`：

```c
static inline int
NeedsFilter_C(const uint8_t* p, int step, int t)
{
    const int p1 = p[-2 * step], p0 = p[-step], q0 = p[0], q1 = p[step];
    return ((4 * VP8kabs0[p0 - q0] + VP8kabs0[p1 - q1]) <= t);
}
    /* caller: */
    const int thresh2 = 2 * thresh + 1;
```

and then moves `p0` and `q0` towards each other:

然后把 `p0` 和 `q0` 往彼此靠拢：

```c
static inline void DoFilter2_C(uint8_t* p, int step) {
  const int p1 = p[-2*step], p0 = p[-step], q0 = p[0], q1 = p[step];
  const int a = 3 * (q0 - p0) + VP8ksclip1[p1 - q1];  // in [-893,892]
  const int a1 = VP8ksclip2[(a + 4) >> 3];            // in [-16,15]
  const int a2 = VP8ksclip2[(a + 3) >> 3];
  p[-step] = VP8kclip1[p0 + a2];
  p[    0] = VP8kclip1[q0 - a1];
}
```

`step` is the distance between the pixels across the edge: `stride` for a horizontal edge, `1` for a vertical one, so one function handles both directions. `VP8ksclip1`, `VP8ksclip2`, `VP8kclip1` and `VP8kabs0` are lookup tables at the top of `webp.c` that replace the RFC's clamp-to-int8 / clamp-to-uint8 / abs helpers with one memory read each; they point into the middle of their arrays so negative indices work.

`step` 是跨边两侧像素之间的距离：水平边是 `stride`，垂直边是 `1`，所以一个函数就能处理两个方向。`VP8ksclip1`、`VP8ksclip2`、`VP8kclip1` 和 `VP8kabs0` 是 `webp.c` 开头的查找表，把 RFC 中截断到 int8 / 截断到 uint8 / 取绝对值的辅助函数都换成一次内存读取；它们指向数组的中间，所以可以用负下标。

#### Normal filter 普通滤波

Luma and chroma. Looks at 4 pixels on each side, `p3 p2 p1 p0 | q0 q1 q2 q3`. First the same edge test plus an *interior* test: all six neighbouring differences on each side must be `<= interior_limit`. A real edge in the image usually fails this, a block artefact (flat on both sides, step in the middle) passes:

亮度和色度都处理。每边看 4 个像素，`p3 p2 p1 p0 | q0 q1 q2 q3`。先做同样的边缘测试，再加上*内部*测试：每边相邻像素的六个差值都必须 `<= interior_limit`。图像中真实的边缘通常过不了这个测试，而块效应（两边平坦、中间一个台阶）可以通过：

```c
    if ((4 * VP8kabs0[p0 - q0] + VP8kabs0[p1 - q1]) > t) return 0;
    return VP8kabs0[p3 - p2] <= it && VP8kabs0[p2 - p1] <= it &&
            VP8kabs0[p1 - p0] <= it && VP8kabs0[q3 - q2] <= it &&
            VP8kabs0[q2 - q1] <= it && VP8kabs0[q1 - q0] <= it;
```

Then it chooses how hard to filter:

然后选择滤波的强度：

```c
            if (Hev(p, hstride, hev_thresh)) {
                DoFilter2_C(p, hstride);      // high edge variance: only p0, q0
            } else {
                DoFilter6_C(p, hstride);      // macroblock edge: p2..q2
            }                                 // (DoFilter4_C, p1..q1, on inner edges)
```

`Hev` is true when `|p1-p0|` or `|q1-q0|` exceeds `hev_thresh`, meaning there is detail right next to the edge that a wide filter would smear. Otherwise, macroblock edges (`FilterLoop26_C`) adjust 3 pixels on each side with weights 27, 18, 9 (out of 128), and inner edges (`FilterLoop24_C`) adjust 2. Macroblock edges get the wider filter because blocking is strongest there.

当 `|p1-p0|` 或 `|q1-q0|` 超过 `hev_thresh` 时 `Hev` 为真，表示紧挨着边缘有细节，宽滤波器会把它抹掉。否则，宏块边（`FilterLoop26_C`）以 27、18、9（满分 128）的权重调整每边 3 个像素，内部边（`FilterLoop24_C`）调整 2 个。宏块边用更宽的滤波器，因为块效应在那里最强。

Chroma uses the same functions on 8-pixel edges (`HFilter8_C`, `VFilter8_C`, ...), with only one inner edge at offset 4.

色度在 8 像素长的边上使用同样的函数（`HFilter8_C`、`VFilter8_C` 等），内部只有一条位于偏移 4 处的边。

---
### Display: YUV 4:2:0 to BGRA 显示：YUV 4:2:0 转 BGRA

VP8 is always 4:2:0: one U and one V sample per 2x2 luma pixels. `YUV420_to_BGRA32` in [utils/colorspace.c](https://github.com/junka/ffpic/blob/main/utils/colorspace.c) uses BT.601 *limited range* (Y in 16..235), with the same 14-bit fixed-point constants as libwebp:

VP8 总是 4:2:0：每 2x2 个亮度像素对应一个 U 和一个 V 样本。[utils/colorspace.c](https://github.com/junka/ffpic/blob/main/utils/colorspace.c) 中的 `YUV420_to_BGRA32` 使用 BT.601 *有限范围*（Y 在 16..235），常数与 libwebp 相同，是 14 位定点数：

```c
/* ITU-R BT.601 constants in 14 bit fixed point, same as libwebp:
 *   R = (19077 * y             + 26149 * v - 14234) >> 6
 *   G = (19077 * y -  6419 * u - 13320 * v +  8708) >> 6
 *   B = (19077 * y + 33050 * u             - 17685) >> 6
 * y, u and v are the raw 0..255 samples. */
                    const int u = U[(i >> 1) * uv_stride + (j >> 1)];
                    const int v = V[(i >> 1) * uv_stride + (j >> 1)];
                    const int yv = yuv_mult_hi(yy, 19077);
                    p[4 * j] = yuv_to_rgb_clip(yv + yuv_mult_hi(u, 33050) - 17685);
                    p[4 * j + 1] = yuv_to_rgb_clip(yv - yuv_mult_hi(u, 6419) -
                                                   yuv_mult_hi(v, 13320) + 8708);
                    p[4 * j + 2] = yuv_to_rgb_clip(yv + yuv_mult_hi(v, 26149) - 14234);
                    p[4 * j + 3] = 0xFF;
```

Compare with JPEG in [Lesson7](Lesson7): JFIF uses *full range* (`R = Y + 1.402 (Cr-128)`), VP8 uses the video convention where 19077/16384 ≈ 255/219 stretches Y from 16..235 to 0..255. Use the JPEG formula on WebP and the picture looks washed out.

和 [Lesson7](Lesson7) 中的 JPEG 比较：JFIF 用的是*全范围*（`R = Y + 1.402 (Cr-128)`），VP8 用的是视频的惯例，19077/16384 ≈ 255/219 把 Y 从 16..235 拉伸到 0..255。把 JPEG 的公式用在 WebP 上，图像会发灰。

Chroma upsampling here is "nearest": `(i >> 1, j >> 1)` repeats each U/V sample over its 2x2 block. libwebp's default ("fancy") upsampling interpolates between chroma samples; ffpic's output matches `dwebp -nofancy`, which is what the tests in `tests/test_decode_more.c` compare against.

这里的色度上采样是“最近邻”：`(i >> 1, j >> 1)` 把每个 U/V 样本重复到它的 2x2 块上。libwebp 默认的（“fancy”）上采样会在色度样本之间插值；ffpic 的输出与 `dwebp -nofancy` 一致，`tests/test_decode_more.c` 中的测试也是和它比较的。

The converter writes whole macroblocks, so the output buffer has `mbrows * 16` rows of a macroblock-aligned `pitch`. `WEBP_load` then reports the true `p->width`/`p->height` from the frame header (or `VP8X`), and the padding is simply never shown ([Lesson9](Lesson9)).

转换函数按整个宏块写入，所以输出缓冲区有 `mbrows * 16` 行，`pitch` 按宏块对齐。随后 `WEBP_load` 报告帧头（或 `VP8X`）中真实的 `p->width`/`p->height`，填充部分只是不显示而已（[Lesson9](Lesson9)）。

---
### Alpha 透明度

#### Undoing the ALPH filter 撤销 ALPH 滤波

[Lesson10](Lesson10) decoded the `ALPH` payload into a plane of bytes. Before compressing, the encoder may have run one of three spatial filters on it (RFC 9649 §2.7.1.2), so the plane holds differences. `WEBP_apply_alpha` undoes them, in raster order so every predictor is already final:

[Lesson10](Lesson10) 把 `ALPH` 负载解码成了一个字节平面。编码器在压缩之前可能对它做过三种空间滤波之一（RFC 9649 §2.7.1.2），所以平面里存的是差值。`WEBP_apply_alpha` 按光栅顺序撤销它们，这样每个预测值都已经是最终值：

```c
            if (x == 0 && y == 0) {
                pred = 0;
            } else if (y == 0) {
                pred = row[x - 1];
            } else if (x == 0) {
                pred = up[0];
            } else if (filter == 1) {          /* horizontal */
                pred = row[x - 1];
            } else if (filter == 2) {          /* vertical */
                pred = up[x];
            } else {                           /* gradient */
                pred = row[x - 1] + up[x] - up[x - 1];
                pred = pred < 0 ? 0 : (pred > 255 ? 255 : pred);
            }
            row[x] = (uint8_t)(row[x] + pred);
```

Note the edges: whatever the filter, the top row predicts from the left and the left column from above. The gradient filter is the same idea as TM_PRED, clamped. The addition wraps modulo 256, exactly as the encoder's subtraction did.

注意边缘：无论哪种滤波，顶行都从左边预测，左列都从上方预测。梯度滤波和 TM_PRED 是同一个思路，只是加了截断。加法按模 256 回绕，正好对应编码器做的减法。

The one-byte `ALPH` header also has 2 `preprocess` bits (the encoder may have reduced the number of alpha levels). They are informational, a decoder may dither but need not, and ffpic ignores them.

`ALPH` 的一字节头里还有 2 位 `preprocess`（编码器可能减少了 alpha 的级数）。它们只是提示信息，解码器可以做抖动但不是必须的，ffpic 忽略了它们。

#### Composition 合成

Finally the plane goes into byte 3 of every BGRA pixel, and `WEBP_load` labels the picture accordingly:

最后，平面被写入每个 BGRA 像素的第 3 个字节，`WEBP_load` 也据此标记图像格式：

```c
    for (int y = 0; y < height; y++) {
        uint8_t *dst = pixels + (size_t)y * pitch + 3;
        const uint8_t *src = plane + (size_t)y * width;
        for (int x = 0; x < width; x++) {
            dst[4 * x] = src[x];
        }
    }
    ...
    p->format = w->has_alpha ? CS_PIXELFORMAT_BGRA_BYTES : CS_PIXELFORMAT_RGB888;
```

WebP colour is not premultiplied by alpha, so nothing else in the pixel changes. ffpic stops here: it hands out straight BGRA, and blending over a background is left to whoever displays it. For a VP8L image, alpha already came out of the lossless decoder as part of ARGB, and `is_alpha_used` from the VP8L header sets `has_alpha`.

WebP 的颜色没有按 alpha 预乘，所以像素的其他部分不需要改变。ffpic 做到这里为止：它交出非预乘的 BGRA，叠加到背景上的工作留给显示它的程序。对于 VP8L 图像，alpha 已经作为 ARGB 的一部分从无损解码器中出来了，VP8L 头中的 `is_alpha_used` 决定 `has_alpha`。

What is not done: animation compositing (`ANMF` frame offsets, blending and disposal methods, RFC 9649 §2.7.2) and the `ICCP` colour profile.

没有实现的部分：动画合成（`ANMF` 的帧偏移、混合与处置方式，RFC 9649 §2.7.2）以及 `ICCP` 色彩配置文件。

---
### The whole WebP lossy decoder in one picture 一张图看完 WebP 有损解码

```
RIFF chunks (Lesson9)
  └─ VP8 frame
       ├─ partition 1  ─ bool decoder ─ header, per-MB modes          (Lesson10)
       └─ token parts ─ bool decoder ─ tokens → dequant → WHT/IDCT    (Lesson10)
                                                     │ residual
            for each MB:  prediction (16x16 | 16 x 4x4, 8x8 uv) + residual   (this lesson)
            after all MBs: loop filter, 4 edge steps per MB
            YUV420 (BT.601 limited) → BGRA, nearest chroma
  └─ ALPH → VP8L or raw → unfilter → byte 3
```

With JPEG and WebP done, we have seen the two families of still-image coding: transform-only (JPEG) and predict-then-transform (VP8). HEVC, the codec inside HEIF, is VP8's ideas grown up: bigger and variable block sizes, 35 intra modes (33 angles plus planar and DC), CABAC instead of a fixed-probability bool coder, and two in-loop filters.

学完 JPEG 和 WebP，我们已经看到了静态图像编码的两大类：只做变换的（JPEG）和先预测再变换的（VP8）。HEVC，也就是 HEIF 里的编码，是 VP8 这些思想的成长版：更大且可变的块尺寸、35 种帧内模式（33 个角度加上 planar 和 DC）、用 CABAC 代替固定概率的布尔编码器，以及两种环路滤波器。

Next: [Lesson12](Lesson12)

下一课：[Lesson12](Lesson12)
