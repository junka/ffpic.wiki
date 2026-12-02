continued from [Lesson9](Lesson9)

接上一课 [Lesson9](Lesson9)

### Lesson10: WebP codec, vp8 decoding WebP 编解码：VP8 解码

REF
- [RFC 6386 VP8 Data Format and Decoding Guide](https://www.rfc-editor.org/rfc/rfc6386.html), §7-§9, §11, §13, §14
- [RFC 9649 WebP Image Format](https://www.rfc-editor.org/rfc/rfc9649.html), §3 (lossless), §2.7.1.2 (alpha)
- code: [coding/booldec.c](https://github.com/junka/ffpic/blob/main/coding/booldec.c), [format/webp.c](https://github.com/junka/ffpic/blob/main/format/webp.c), [utils/idct.c](https://github.com/junka/ffpic/blob/main/utils/idct.c), [coding/vp8l.c](https://github.com/junka/ffpic/blob/main/coding/vp8l.c)

Remember the JPEG pipeline from [Lesson7](Lesson7):

还记得 [Lesson7](Lesson7) 里 JPEG 的流程：

```
entropy decoding -> dequantization -> IDCT -> up sample -> YUV to RGB
```

VP8 keeps the same skeleton, but changes almost every box:

VP8 保留了同样的骨架，但几乎每个环节都换了：

```
JPEG                              VP8 (lossy WebP)
Huffman, 8x8 blocks               boolean (binary arithmetic) coder, 4x4 blocks
one quant table per component     6 factors from 2 lookup tables, per segment
8x8 float-ish DCT                 bit-exact integer 4x4 DCT + 4x4 WHT for DC
nothing                           intra prediction + residual   (Lesson11)
nothing                           in-loop deblocking filter     (Lesson11)
```

This lesson covers entropy decoding, dequantization and the inverse transforms. [Lesson11](Lesson11) covers prediction, the loop filter and the final pixels. At the end of this page there is also the lossless codec, VP8L, which shares nothing with VP8 except the container.

这一课讲熵解码、反量化和反变换。[Lesson11](Lesson11) 讲预测、环路滤波和最终像素。本页最后还会讲无损编码 VP8L，它和 VP8 除了容器之外毫无共同之处。

---
### The boolean decoder 布尔解码器

#### Why not Huffman? 为什么不用 Huffman？

A Huffman code from [Lesson6](Lesson6) gives every symbol a whole number of bits. For a yes/no question that is a disaster: the answer costs at least 1 bit, even when it is "no" 99.6% of the time.

[Lesson6](Lesson6) 中的 Huffman 码给每个符号分配整数个比特。对于“是/否”问题这很糟糕：即使答案 99.6% 的时候都是“否”，也至少要花 1 比特。

The ideal cost of an event with probability p is -log2(p) bits. Arithmetic coding gets very close to that. A concrete example from VP8: the frame header has 4 x 8 x 3 x 11 = 1056 flags saying "is this coefficient probability updated?". Most of them are coded with probability 255/256 of "no". With Huffman that is 1056 bits. With a boolean coder each "no" costs -log2(255/256) ≈ 0.0056 bits, so all of them together cost about 6 bits.

概率为 p 的事件的理想代价是 -log2(p) 比特，算术编码可以非常接近这个值。举个 VP8 里的具体例子：帧头里有 4 x 8 x 3 x 11 = 1056 个标志，表示“这个系数概率是否更新？”。它们大多数以 255/256 的概率编码为“否”。用 Huffman 要 1056 比特；用布尔编码器每个“否”只要 -log2(255/256) ≈ 0.0056 比特，加起来大约 6 比特。

So VP8 turns *everything* into a sequence of binary decisions, each with its own 8-bit probability `prob` (the chance, out of 256, that the bit is 0). Multi-valued symbols become walks down a binary tree, with one probability per tree node.

所以 VP8 把*所有东西*都变成一串二元判断，每个判断带一个 8 位概率 `prob`（该位为 0 的概率，满分 256）。多值符号则变成在二叉树上的行走，每个树节点一个概率。

#### How it works 工作原理

RFC 6386 §7. Think of the interval [0, range). The encoder splits it in two at

RFC 6386 §7。设想一个区间 [0, range)。编码器在下面的位置把它分成两段：

```
split = 1 + (((range - 1) * prob) >> 8)

0                  split                       range
|------ bit 0 -------|--------- bit 1 -----------|
     (size ~ prob)         (size ~ 256 - prob)
```

The decoder holds `value`, the next bits of the stream seen as a number in that interval. If `value < split` the bit is 0 and the interval becomes [0, split); otherwise the bit is 1, the interval becomes [split, range), and we subtract `split` from both. Then the interval is **renormalized**: while `range < 128`, double `range` and shift one more stream bit into `value`. A likely bit shrinks `range` only a little and needs few or no shifts, which means it consumed almost no input. That is where the fractional bits come from.

解码器持有 `value`，即码流接下来的若干位，看作这个区间里的一个数。如果 `value < split`，这一位是 0，区间变成 [0, split)；否则是 1，区间变成 [split, range)，并且两者都减去 `split`。然后对区间做**重归一化**：只要 `range < 128`，就把 `range` 翻倍，并把码流的下一位移入 `value`。一个大概率的位只让 `range` 缩小一点，几乎不需要移位，也就几乎没消耗输入。这就是“小数比特”的来源。

Here is ffpic's version:

下面是 ffpic 的实现：

```c
uint32_t
bool_dec_bit(bool_dec *br, int prob)
{
    if (br->count < 0) {
        bool_load_bytes(br);
    }

    uint32_t range = br->range - 1;
    int pos = br->count;
    uint32_t split = (range * prob) >> 8;
    uint32_t value = br->value >> pos;
    int bit = (value > split);
    if (bit) {
        range -= split;
        br->value -= (uint64_t)(split + 1) << pos;
    } else {
        range = split + 1;
    }

    const int shift = 7 ^ log2floor(range);
    range <<= shift;
    br->count -= shift;
    br->range = range;
    return bit;
}
```

Map it to the RFC:

和 RFC 对照：

- Here `split` is the RFC split minus one, so `value > split` is the RFC's `value >= split`. Bit 1 leaves `range - 1 - split` = (true range) - (RFC split), bit 0 leaves `split + 1`.
- `value` is a 64-bit window. `count` says how many bits below the current 8-bit window are already loaded, so `value >> pos` is the window. Renormalizing does not shift `value` at all, it just lowers `count`. When `count` goes negative, `bool_load_bytes` appends one more byte.
- `7 ^ log2floor(range)` is the number of doublings that bring `range` back to [128, 255] in one step (for range in 1..255, `7 ^ k` equals `7 - k`), instead of the RFC's `while (range < 128)` loop.

- 这里的 `split` 是 RFC 中的 split 减一，所以 `value > split` 就是 RFC 的 `value >= split`。位为 1 时剩下 `range - 1 - split` =（真实 range）-（RFC split），位为 0 时剩下 `split + 1`。
- `value` 是一个 64 位的窗口。`count` 表示当前 8 位窗口下方已经装载了多少位，所以 `value >> pos` 就是窗口。重归一化根本不移动 `value`，只是减小 `count`。当 `count` 变成负数时，`bool_load_bytes` 再追加一个字节。
- `7 ^ log2floor(range)` 是把 `range` 一步拉回 [128, 255] 所需的翻倍次数（range 在 1..255 时 `7 ^ k` 等于 `7 - k`），代替 RFC 中的 `while (range < 128)` 循环。

There is no encoder in ffpic to round-trip against, so [tests/test_booldec.c](https://github.com/junka/ffpic/blob/main/tests/test_booldec.c) carries a tiny independent libvpx-style encoder and checks the decoder bit for bit at probabilities 1, 25, 128, 200, 230, 255.

ffpic 里没有编码器可以来回验证，所以 [tests/test_booldec.c](https://github.com/junka/ffpic/blob/main/tests/test_booldec.c) 自带了一个很小的、独立的 libvpx 风格编码器，在概率 1、25、128、200、230、255 下逐位检查解码器。

Helpers built on top (in [coding/booldec.h](https://github.com/junka/ffpic/blob/main/coding/booldec.h)):

在它之上的辅助宏：

```c
#define BOOL_BIT(br)  bool_dec_bit(br, 0x80)       // a "plain" bit, p = 1/2
#define BOOL_BITS(br, n) bool_dec_bits(br, n)      // n plain bits, MSB first
#define BOOL_SBITS(br, n) bool_dec_signed_bits(br, n) // magnitude, then sign bit
#define BOOL_DECODE(br, p) bool_dec_bit(br, p)
#define BOOL_TREE(br, t, p) bool_dec_tree(br, t, p, 0)
```

The frame header uses mostly `BOOL_BIT`/`BOOL_BITS` (probability 128 = 1 bit each). The real gain is in the macroblock data, where probabilities are skewed.

帧头大多用 `BOOL_BIT`/`BOOL_BITS`（概率 128，每个就是 1 比特）。真正的收益在宏块数据里，那里的概率很偏。

#### Trees 树

RFC 6386 §8.1. A tree is an `int8_t` array. Positive entries are the index of the next pair, entries `<= 0` are leaves holding `-symbol`. Node `i` uses probability `p[i >> 1]`:

RFC 6386 §8.1。一棵树就是一个 `int8_t` 数组。正数是下一对节点的下标，`<= 0` 的是叶子，存的是 `-symbol`。节点 `i` 使用概率 `p[i >> 1]`：

```c
int
bool_dec_tree(struct bool_dec *br, const int8_t *t, const uint8_t *p, int start)
{
    int index = start;
    while ((index = t[index + BOOL_DECODE(br, p[index >> 1])]) > 0);
    return -index;
}
```

For example the key frame luma mode tree (RFC §11.2):

例如关键帧亮度模式树（RFC §11.2）：

```c
    static const int8_t kf_ymode_tree[8] = {
        -B_PRED, 2,         /* root: B_PRED = "0", "1" subtree */
        4, 6,               /* "1" subtree has 2 descendant subtrees */
        -DC_PRED, -V_PRED,  /* "10" subtree: DC_PRED = "100",
                                                    V_PRED = "101" */
        -H_PRED, -TM_PRED   /* "11" subtree: H_PRED = "110",
                                                   TM_PRED = "111" */
    };
    static const uint8_t kf_ymode_prob[4] = {145, 156, 163, 128};
```

This is a Huffman tree in disguise, except each branch costs a fraction of a bit decided by its probability. Note that a leaf with symbol 0 is stored as `-0 = 0`, which also stops the loop. The `start` argument lets a caller begin below the root; we will need it for coefficients.

这其实就是一棵伪装的 Huffman 树，只不过每个分支的代价由它的概率决定，是小数个比特。注意符号 0 的叶子存为 `-0 = 0`，同样会让循环停止。`start` 参数允许从根以下的某个节点开始；解系数时会用到。

---
### Partition 1: the frame header 第一分区：帧头

After the 10 raw bytes from [Lesson9](Lesson9), `WEBP_read_frame` reads `partition0_size` bytes and starts a bool decoder on them. `read_vp8_ctl_partition` then reads the header in the order of RFC 6386 §9.2-§9.11 (syntax table in §19.2):

在 [Lesson9](Lesson9) 的 10 个原始字节之后，`WEBP_read_frame` 读入 `partition0_size` 个字节并在上面启动一个布尔解码器。然后 `read_vp8_ctl_partition` 按 RFC 6386 §9.2-§9.11 的顺序读取帧头（语法表见 §19.2）：

```c
    w->k.cs_and_clamp.color_space = BOOL_BIT(br);
    w->k.cs_and_clamp.clamp = BOOL_BIT(br);
    read_vp8_segmentation_adjust(&w->k.segmentation, br);   /* 9.3 */
    w->k.filter_type = BOOL_BIT(br);                         /* 9.4 */
    w->k.loop_filter_level = BOOL_BITS(br, 6);
    w->k.sharpness_level = BOOL_BITS(br, 3);
    read_mb_lf_adjustments(&w->k.mb_lf_adjustments, br);
    read_token_partition(w, br, f);                          /* 9.5 */
    read_dequantization(w, &w->k, br);                       /* 9.6 */
    read_token_proba_update(&w->k ,br);                      /* 9.9 */
    w->k.mb_no_skip_coeff = BOOL_BIT(br);                    /* 9.11 */
    if (w->k.mb_no_skip_coeff) {
        w->k.prob_skip_false = BOOL_BITS(br, 8);
    }
```

| field | RFC | meaning |
|---|---|---|
| color_space, clamping_type | §9.2 | read and printed; WebP encoders write 0 (YUV, clamping required) |
| segmentation | §9.3, §10 | up to 4 segments, each with its own quantizer / filter level |
| filter_type, level, sharpness | §9.4, §15 | loop filter setup, see [Lesson11](Lesson11) |
| mode_ref_lf_delta | §9.4 | filter level deltas per reference frame / mode |
| log2_nbr_of_dct_partitions | §9.5 | 1, 2, 4 or 8 token partitions |
| quant_indices | §9.6 | `y_ac_qi` (7 bits) + 5 optional signed deltas |
| refresh_entropy_probs | §19.2 | only matters for video; the golden/altref fields of §9.7 are absent on key frames |
| coefficient prob updates | §9.9, §13.4 | 1056 flags, each may replace one probability |
| mb_no_skip_coeff, prob_skip_false | §9.11 | enables a per-macroblock "no coefficients" flag |

#### Segmentation 分段

Segmentation lets the encoder give, say, the sky a coarser quantizer than a face. Each segment carries a quantizer and a filter level, either absolute or as a delta to the frame value, chosen by `segment_feature_mode`. The macroblock's segment id is coded with a 2-level tree and 3 probabilities. Commit `2c23e9c` fixed two bugs here worth remembering:

分段让编码器可以给天空用比人脸更粗的量化。每个分段携带一个量化值和一个滤波强度，是绝对值还是相对帧级值的增量，由 `segment_feature_mode` 决定。宏块的分段号用一棵两层树和 3 个概率编码。提交 `2c23e9c` 在这里修了两个值得记住的 bug：

```c
        if (s->update_mb_segmentation_map) {
            for (int i = 0; i < 3; i ++) {
                /* an absent update keeps the default probability, which is 255
                 * (a zeroed one would force the first branch and misread the
                 * segment id) */
                s->segment_prob[i] =
                    BOOL_BIT(br) ? BOOL_BITS(br, 8) : 255;
            }
        }
```

and absolute-vs-delta must be keyed on `segment_feature_mode`, not on `update_mb_segmentation_map` (see `read_dequantization` below). A probability of 0 is a strong statement in a bool coder: it says "this bit is never 0", so a wrong default silently routes every macroblock down one branch.

另一个是：绝对值还是增量必须看 `segment_feature_mode`，而不是 `update_mb_segmentation_map`（见下面的 `read_dequantization`）。在布尔编码器中，概率 0 是很强的断言：它说“这一位永远不是 0”，所以一个错误的默认值会悄无声息地让所有宏块都走同一个分支。

#### Token partitions 系数分区

The coefficients are not in partition 1. They are split into N = 1, 2, 4 or 8 partitions so that a multi-threaded decoder can work on several macroblock rows at once: row `y` uses partition `y % N`. Right after partition 1 come N-1 3-byte sizes; the last partition takes the rest. `read_token_partition` clips every size to the file, because a fuzzer found one claiming more bytes than exist (commit `e9b40c1`, which also raised `MAX_PARTI_NUM` from 4 to 8, since 8 partitions overran the arrays):

系数不在第一分区里。它们被分成 N = 1、2、4 或 8 个分区，这样多线程解码器可以同时处理几行宏块：第 `y` 行使用第 `y % N` 个分区。紧跟在第一分区之后的是 N-1 个 3 字节的大小，最后一个分区占用剩余部分。`read_token_partition` 把每个大小都裁剪到文件范围内，因为模糊测试发现有文件声称的字节数比实际多（提交 `e9b40c1`，它还把 `MAX_PARTI_NUM` 从 4 提高到 8，因为 8 个分区会越界）：

```c
        uint32_t partsize = size[i*3] | size[i*3 + 1] << 8 | (uint32_t)size[i*3 + 2] << 16;
        if (partsize > (uint32_t)end - next_part) {
            partsize = (uint32_t)end - next_part;
        }
```

and in `vp8_decode`:

在 `vp8_decode` 中：

```c
        bool_dec *bt = btree[y & (w->k.nbr_partitions - 1)];
```

Each partition gets its own `bool_dec`. Partition 1 keeps going too: after the header it holds the per-macroblock modes, so ffpic decodes one macroblock header from partition 1, then that macroblock's coefficients from its row's token partition, alternating between two independent decoders.

每个分区都有自己的 `bool_dec`。第一分区也继续使用：帧头之后是每个宏块的模式，所以 ffpic 从第一分区读一个宏块头，再从这一行的系数分区读这个宏块的系数，在两个独立的解码器之间交替。

---
### Dequantization 反量化

RFC 6386 §9.6 and §14.1. Instead of shipping a quant table like JPEG's `DQT`, VP8 sends one 7-bit index `y_ac_qi` and small deltas, and looks factors up in two fixed 128-entry tables (`dc_qlookup`, `ac_qlookup` in `read_dequantization`). Six factors come out, DC and AC for each of three block kinds:

RFC 6386 §9.6 和 §14.1。VP8 不像 JPEG 的 `DQT` 那样传送量化表，而是发送一个 7 位的索引 `y_ac_qi` 和几个小的增量，再到两张固定的 128 项表（`read_dequantization` 中的 `dc_qlookup`、`ac_qlookup`）里查出因子。得到 6 个因子：三类块各有 DC 和 AC：

```c
    for (int i = 0; i < (w->k.segmentation.segmentation_enabled ? 4 : 1); i++) {
        int quant = kh->quant_indice.y_ac_qi;
        if (w->k.segmentation.segmentation_enabled) {
            if (w->k.segmentation.segment_feature_mode) {
                quant = w->k.segmentation.quant[i].quantizer_update_value;
            } else {
                quant += w->k.segmentation.quant[i].quantizer_update_value;
            }
        }
        w->d[i].y1_dc = dc_qlookup[clamp(quant + kh->quant_indice.y_dc_delta, 127)];
        w->d[i].y1_ac = ac_qlookup[clamp(quant, 127)];
        w->d[i].y2_dc =
            dc_qlookup[clamp(quant + kh->quant_indice.y2_dc_delta, 127)] * 2;
        w->d[i].y2_ac =
            ac_qlookup[clamp(quant + kh->quant_indice.y2_ac_delta, 127)] * 155 /
            100;
        w->d[i].uv_dc =
            dc_qlookup[clamp(quant + kh->quant_indice.uv_dc_delta, 127)];
        w->d[i].uv_ac =
            ac_qlookup[clamp(quant + kh->quant_indice.uv_ac_delta, 127)];

        if (w->d[i].y2_dc > 132) {
            w->d[i].y2_dc = 132;
        }
        if (w->d[i].y2_ac < 8) {
            w->d[i].y2_ac = 8;
        }
        ...
```

So the table is indexed by segment (`w->d[segment_id]`), not by component as in JPEG. Why are Y2 factors scaled? Y2 holds the 16 DC values of the luma blocks after another transform (below); the WHT gain is different, so the RFC scales DC by 2 and AC by 155/100.

所以这张表按分段索引（`w->d[segment_id]`），而不是像 JPEG 那样按分量。为什么 Y2 的因子要缩放？Y2 存的是亮度块 16 个 DC 值再做一次变换（见下文）的结果，WHT 的增益不同，所以 RFC 把 DC 乘 2、AC 乘 155/100。

**Read it against the spec.** RFC 6386's reference decoder (`dixie.c` in §20.4) clamps a different factor: it raises Y2 AC to at least 8 (as here), but it caps **UV DC** at 132, not Y2 DC. ffpic caps `y2_dc` and leaves `uv_dc` uncapped. The two differ only at high quantizer indices (UV `dc_qlookup` exceeds 132 from index 118; doubled Y2 DC exceeds 132 from index 72), which the small test images, encoded at q 65-80, may well not reach. A good exercise: write a test at a low quality setting and compare against `dwebp`.

**对照规范阅读。** RFC 6386 的参考解码器（§20.4 中的 `dixie.c`）限制的是另一个因子：它把 Y2 AC 提高到至少 8（和这里一样），但把上限 132 加在 **UV DC** 上，而不是 Y2 DC。ffpic 限制了 `y2_dc`，而 `uv_dc` 没有上限。两者只在较高的量化索引下才有差别（UV 的 `dc_qlookup` 从索引 118 开始超过 132；翻倍后的 Y2 DC 从索引 72 开始超过 132），用 q 65-80 编码的小测试图像很可能达不到。一个好练习：用低质量参数编码一张测试图，与 `dwebp` 对比。

Unlike JPEG, where dequantization is a separate pass over the zigzag array, ffpic multiplies each coefficient by its factor the moment it is decoded (see `vp8_get_coefficients` below).

与 JPEG 中反量化是对 zigzag 数组单独走一遍不同，ffpic 在每个系数刚解码出来时就乘上它的因子（见下面的 `vp8_get_coefficients`）。

---
### Per-macroblock header 宏块头

RFC 6386 §10, §11, §19.3. For each 16x16 macroblock, `vp8_decode_mb_header` reads from partition 1:

RFC 6386 §10、§11、§19.3。对每个 16x16 宏块，`vp8_decode_mb_header` 从第一分区读出：

```c
    if (w->k.segmentation.update_mb_segmentation_map) {
        mb->segment_id = !BOOL_DECODE(bt, w->k.segmentation.segment_prob[0]) ?
            BOOL_DECODE(bt, w->k.segmentation.segment_prob[1]) :
            BOOL_DECODE(bt, w->k.segmentation.segment_prob[2]) + 2;
    }
    mb->mb_skip_coeff =
        (w->k.mb_no_skip_coeff) ? BOOL_DECODE(bt, w->k.prob_skip_false) : 0;
    int intra_y_mode = BOOL_TREE(bt, kf_ymode_tree, kf_ymode_prob);
    if (intra_y_mode == B_PRED) {
        for (int i = 0; i < 16; i++) {
            int a = above_block_mode(mb, (y > 0) ? mb - cols : &fake_top, i);
            int l = left_block_mode(mb, (x > 0) ? (mb - 1 ) : &fake_left, i);
            int intra_b_mode = BOOL_TREE(bt, bmode_tree, kf_bmode_prob[a][l]);
            mb->imodes[i] = intra_b_mode;
        }
    }
    mb->intra_uv_mode = BOOL_TREE(bt, uv_mode_tree, kf_uv_mode_prob);
```

The interesting part is `kf_bmode_prob[a][l]`: the probabilities for a 4x4 sub-block mode depend on the modes of the sub-block above and to the left (RFC §11.3). Neighbours outside the frame count as `B_DC_PRED` (the `fake_top`/`fake_left` blocks with mode 0), and a 16x16 neighbour is translated to its 4x4 equivalent (`V_PRED` → `B_VE_PRED`, ...). This is *context modelling*: the same symbol gets cheaper when it is predictable from its neighbours. What the modes mean is [Lesson11](Lesson11).

有意思的是 `kf_bmode_prob[a][l]`：4x4 子块模式的概率取决于上方和左方子块的模式（RFC §11.3）。帧外的邻居按 `B_DC_PRED` 处理（模式为 0 的 `fake_top`/`fake_left`），16x16 的邻居会被转换成对应的 4x4 模式（`V_PRED` → `B_VE_PRED` 等）。这就是*上下文建模*：同一个符号在能从邻居预测时就更便宜。这些模式的含义在 [Lesson11](Lesson11) 中讲。

One detail: ffpic numbers the modes like libwebp does (`B_DC_PRED = 0, B_TM_PRED = 1, B_VE_PRED = 2, B_HE_PRED = 3, ...` in [coding/predict.h](https://github.com/junka/ffpic/blob/main/coding/predict.h)), not in the order the RFC lists them. Trees return the enum value, and probability tables are indexed by it, so every table must be laid out in the same order as the enum.

一个细节：ffpic 按 libwebp 的方式给模式编号（[coding/predict.h](https://github.com/junka/ffpic/blob/main/coding/predict.h) 中 `B_DC_PRED = 0, B_TM_PRED = 1, B_VE_PRED = 2, B_HE_PRED = 3, ...`），而不是按 RFC 列出的顺序。树返回枚举值，概率表又用它做下标，所以每张表都必须和枚举的顺序一致。

---
### Coefficients 系数

RFC 6386 §13. A macroblock carries up to 25 4x4 blocks of coefficients, in this order:

RFC 6386 §13。一个宏块最多有 25 个 4x4 的系数块，顺序如下：

```
[Y2]  only when the luma mode is not B_PRED: the 16 luma DCs, type 1
Y0  Y1  Y2  Y3        16 luma blocks, raster order
Y4  Y5  Y6  Y7        type 0 (start at coefficient 1, DC is in Y2)
Y8  Y9  Y10 Y11       or type 3 (all 16, when B_PRED)
Y12 Y13 Y14 Y15
U0 U1 / U2 U3         4 + 4 chroma blocks, type 2
V0 V1 / V2 V3
```

So 384 = 24 x 16 coefficients land in `int16_t coeffs[384]`. If `mb_skip_coeff` is set, there are none, and the buffer still has to be cleared (commit `6eb8abc`: a skipped macroblock used to keep the coefficients of the one before it).

所以 384 = 24 x 16 个系数存到 `int16_t coeffs[384]` 中。如果 `mb_skip_coeff` 置位，就没有系数，但缓冲区仍然要清零（提交 `6eb8abc`：跳过的宏块曾经沿用了前一个宏块的系数）。

#### The token tree 系数 token 树

Each coefficient is one of 12 tokens:

每个系数是 12 种 token 之一：

```
token      value          extra bits
DCT_0      0
DCT_1..4   1..4
dct_cat1   5-6            1
dct_cat2   7-10           2
dct_cat3   11-18          3
dct_cat4   19-34          4
dct_cat5   35-66          5
dct_cat6   67-2048        11
dct_eob    end of block
```

then a sign bit (probability 128). The probabilities for the tree come from `coeff_prob[type][band][ctx][11]`: 4 types x 8 bands x 3 contexts x 11 tree nodes, the 1056 numbers from the header.

然后是一个符号位（概率 128）。这棵树的概率取自 `coeff_prob[type][band][ctx][11]`：4 种类型 x 8 个频带 x 3 个上下文 x 11 个树节点，就是帧头里那 1056 个数。

- **band**: position `n` in zigzag order maps to `coeff_bands[n] = {0,1,2,3,6,4,5,6,6,6,6,6,6,6,6,7}`. Low frequencies get their own statistics, high ones share.
- **ctx** for the first coefficient: how many of the block above and the block to the left had any non-zero coefficient (0, 1 or 2). ffpic keeps one `struct context` per macroblock column for "above" and one for "left", 9 flags each (Y2, 4 Y, 2 U, 2 V).
- **ctx** for later coefficients: 0 if the previous one was 0, 1 if it was ±1, 2 if larger.

- **频带（band）**：zigzag 顺序中的位置 `n` 映射为 `coeff_bands[n] = {0,1,2,3,6,4,5,6,6,6,6,6,6,6,6,7}`。低频各自有统计，高频共享。
- 第一个系数的 **ctx**：上方块和左方块中有几个含有非零系数（0、1 或 2）。ffpic 为“上方”每个宏块列保存一个 `struct context`，“左方”保存一个，各有 9 个标志（Y2、4 个 Y、2 个 U、2 个 V）。
- 后续系数的 **ctx**：前一个是 0 则为 0，是 ±1 则为 1，更大则为 2。

The heart of it, trimmed from `vp8_get_coefficients`:

核心代码，节选自 `vp8_get_coefficients`：

```c
    for (int n = first; n < 16; ++n) {
        const uint8_t *p = bands[n]->probas[ctx];

        token = bool_dec_tree(bt, coeff_tree, p, prevCoeffWasZero ? 2 : 0);
        if (token == dct_eob) {
            return n - first;
        } else if (token == DCT_0) {
            prevCoeffWasZero = true;
            absValue = 0;
        } else if (token > DCT_4) {
            int extraBits = DCTextra(bt, pCat[token - dct_cat1]);
            absValue = categoryBase[token - dct_cat1] + extraBits;
            prevCoeffWasZero = false;
        } else {
            absValue = token;
            prevCoeffWasZero = false;
        }

        ctx = absValue == 0 ? 0 : (absValue == 1 ? 1 : 2);

        if (absValue != 0) {
            if (BOOL_DECODE(bt, 128)) {
                absValue = -absValue;
            }
        }
        /* 4X4 block zigzag values */
        out[kZigzag[n]] = absValue * (n > 0 ? quant_ac : quant_dc);
    }
```

Things to notice, compared with JPEG's run/size Huffman symbols in [Lesson6](Lesson6):

和 [Lesson6](Lesson6) 中 JPEG 的 run/size Huffman 符号相比，需要注意：

- `prevCoeffWasZero ? 2 : 0`: the root of the tree is "EOB or not". Right after a zero, EOB is impossible (the encoder would have sent EOB instead of the zero), so decoding starts at node 2 and skips that question. This is what the `start` argument of `bool_dec_tree` is for.
- Zero runs are not coded as a run length; each zero is a cheap `DCT_0` token in context 0.
- The extra bits of the categories are not plain bits either: `DCTextra` reads them with fixed, skewed probabilities (`pCat1 = {159, 0}`, ...).
- `kZigzag` is the 4x4 zigzag `{0, 1, 4, 8, 5, 2, 3, 6, 9, 12, 13, 10, 7, 11, 14, 15}`, the small brother of JPEG's 8x8 table in [Lesson7](Lesson7).
- The return value (how many positions were read before EOB) feeds the next block's context as "non-zero or not".

- `prevCoeffWasZero ? 2 : 0`：树根的问题是“是不是 EOB”。紧跟在一个 0 之后不可能是 EOB（否则编码器就直接发 EOB 而不是这个 0 了），所以解码从节点 2 开始，跳过这个问题。这就是 `bool_dec_tree` 的 `start` 参数的用途。
- 连续的零不是以游程长度编码的；每个零是上下文 0 中一个很便宜的 `DCT_0` token。
- 各类别的附加位也不是普通的位：`DCTextra` 用固定的、偏斜的概率来读（`pCat1 = {159, 0}` 等）。
- `kZigzag` 是 4x4 的 zigzag `{0, 1, 4, 8, 5, 2, 3, 6, 9, 12, 13, 10, 7, 11, 14, 15}`，是 [Lesson7](Lesson7) 中 JPEG 8x8 表的小兄弟。
- 返回值（遇到 EOB 之前读了多少个位置）作为“是否非零”传给下一个块的上下文。

---
### Inverse transforms 反变换

RFC 6386 §14.2-§14.4. Two transforms, both 4x4, both integer and bit-exact.

RFC 6386 §14.2-§14.4。两个变换，都是 4x4，都是整数运算并且逐位精确。

#### Why bit-exact matters 为什么必须逐位精确

In JPEG ([Lesson7](Lesson7)) a decoder may use any reasonable IDCT, a ±1 error stays in its 8x8 block. In VP8 every block is *predicted from already decoded neighbours* ([Lesson11](Lesson11)), so a ±1 error becomes part of the prediction of the next block, then the next, and drifts across the picture. That is why the RFC specifies the exact integer arithmetic, and why ffpic deliberately keeps the scalar path in `vp8_decode_residual_block`:

在 JPEG（[Lesson7](Lesson7)）中，解码器可以用任何合理的 IDCT，±1 的误差只留在它自己的 8x8 块里。而在 VP8 中，每个块都是*从已经解码的邻居预测出来的*（[Lesson11](Lesson11)），所以 ±1 的误差会成为下一个块预测的一部分，再传到下一个，在整张图上漂移。这就是 RFC 规定精确整数运算的原因，也是 ffpic 在 `vp8_decode_residual_block` 里有意保留标量路径的原因：

```c
    /* The SSE2 4x4 backend is not wired in: its output tracks the scalar
     * transform within one but drifts further from libwebp through VP8's
     * prediction than the scalar path does. */
    struct accl_ops* ops = NULL;
    const struct dct_ops *dct = get_dct_ops(16);
```

#### Y2 and the Walsh-Hadamard transform Y2 与 WHT

When the luma mode is a 16x16 mode, the 16 DC coefficients of the luma blocks are pulled out into their own 4x4 block, Y2, and transformed again with the Walsh-Hadamard transform (only additions and subtractions). The DC of a flat area is then nearly constant across the 16 blocks and compresses into one or two Y2 values. The output is scattered back as coefficient 0 of each luma block, which is why the output index steps by 16:

当亮度模式是 16x16 模式时，16 个亮度块的 DC 系数被单独提出来组成一个 4x4 块 Y2，再用 Walsh-Hadamard 变换（只有加减法）变换一次。平坦区域的 DC 在 16 个块之间几乎不变，就会被压缩成一两个 Y2 值。输出被分散回每个亮度块的第 0 个系数，所以输出下标以 16 为步长：

```c
static void IWHT_long(const int16_t* in, int16_t* out)
{
    int tmp[16];
    for (i = 0; i < 4; ++i) {           // columns
        const int a0 = in[0 + i] + in[12 + i];
        const int a1 = in[4 + i] + in[ 8 + i];
        const int a2 = in[4 + i] - in[ 8 + i];
        const int a3 = in[0 + i] - in[12 + i];
        tmp[0  + i] = a0 + a1;
        tmp[8  + i] = a0 - a1;
        tmp[4  + i] = a3 + a2;
        tmp[12 + i] = a3 - a2;
    }
    for (i = 0; i < 4; ++i) {           // rows
        const int a0 = tmp[0 + i * 4] + tmp[3 + i * 4];
        ...
        out[64 * i ] = (a0 + a1 + 3) >> 3;
        out[64 * i + 16] = (a3 + a2 + 3) >> 3;
        out[64 * i + 32] = (a0 - a1 + 3) >> 3;
        out[64 * i + 48] = (a3 - a2 + 3) >> 3;
    }
}
```

When only the Y2 DC is non-zero, `IWHT_fast` writes `(input[0] + 3) >> 3` into all 16 slots.

当只有 Y2 的 DC 非零时，`IWHT_fast` 把 `(input[0] + 3) >> 3` 写到全部 16 个位置。

#### The 4x4 inverse DCT 4x4 反 DCT

[Lesson7](Lesson7) derived the 8x8 IDCT from cosines. VP8's 4x4 version needs only two constants, both in 16-bit fixed point:

[Lesson7](Lesson7) 从余弦推导了 8x8 的 IDCT。VP8 的 4x4 版本只需要两个常数，都是 16 位定点数：

```
c1 = 20091  ≈ (sqrt(2) * cos(pi/8) - 1) * 65536     (so x * sqrt2*cos(pi/8) = x + (x*c1 >> 16))
c2 = 35468  ≈  sqrt(2) * sin(pi/8)      * 65536
```

`idct_4x4_16` in [utils/idct.c](https://github.com/junka/ffpic/blob/main/utils/idct.c) runs the vertical pass, then the horizontal pass, and rounds with `(x + 4) >> 3` at the end (RFC §14.4):

[utils/idct.c](https://github.com/junka/ffpic/blob/main/utils/idct.c) 中的 `idct_4x4_16` 先做垂直方向，再做水平方向，最后用 `(x + 4) >> 3` 取整（RFC §14.4）：

```c
    for (i = 0; i < 4; ++i) {
        const int a0 = in[0 + i] + in[8 + i];
        const int a1 = in[0 + i] - in[8 + i];
        const int a2 =
            ((in[4 + i] * c2) >> 16) - in[12 + i] - ((in[12 + i] * c1) >> 16);
        const int a3 =
            in[4 + i] + ((in[4 + i] * c1) >> 16) + ((in[12 + i] * c2) >> 16);
        tmp[0 + i] = a0 + a3;
        tmp[12 + i] = a0 - a3;
        tmp[4 + i] = a1 + a2;
        tmp[8 + i] = a1 - a2;
    }
    /* second pass on rows, same butterflies */
        out[4 * i + 0] = (a0 + a3 + 4) >> 3;
        out[4 * i + 3] = (a0 - a3 + 4) >> 3;
        out[4 * i + 1] = (a1 + a2 + 4) >> 3;
        out[4 * i + 2] = (a1 - a2 + 4) >> 3;
```

Why `c1` is stored as "minus 1": sqrt(2)·cos(pi/8) ≈ 1.307 does not fit a 16-bit fraction, so the code multiplies by 0.307 and adds `x` back. The transform works in place on each 16-coefficient block, and `vp8_decode_residual_block` skips it when a block is all zero (`nz > 1 || dst[0] != 0`). The result is a block of residuals, added to the prediction in [Lesson11](Lesson11).

为什么 `c1` 存的是“减 1”后的值：sqrt(2)·cos(pi/8) ≈ 1.307 放不进 16 位小数，所以代码乘以 0.307 再把 `x` 加回去。变换在每个 16 系数块上原地进行，当一个块全为零时 `vp8_decode_residual_block` 会跳过它（`nz > 1 || dst[0] != 0`）。结果是一个残差块，在 [Lesson11](Lesson11) 中加到预测值上。

---
### VP8L: the lossless codec VP8L：无损编码

RFC 9649 §3. VP8L has nothing to do with VP8. It is closer to PNG ([Lesson4](Lesson4)): reversible transforms to make the data more predictable, then LZ77 + Huffman. But it is designed for images, not byte streams: it works on whole ARGB pixels, and its back references know about 2-D.

RFC 9649 §3。VP8L 和 VP8 毫无关系。它更接近 PNG（[Lesson4](Lesson4)）：先用可逆变换让数据更可预测，再用 LZ77 + Huffman。但它是为图像而不是字节流设计的：以整个 ARGB 像素为单位，反向引用也懂二维。

The overall structure (RFC 9649 §3.8), and what `vp8l_decode_image` does with each part:

整体结构（RFC 9649 §3.8），以及 `vp8l_decode_image` 如何处理每个部分：

```
header (Lesson9)
while (1 bit) transform           -> vp8l_read_transform_simple, up to 4, each type once
1 bit + 4 bits color cache size   -> vp8l_cc_init
1 bit meta prefix codes           -> refused if set ("meta huffman not supported")
5 prefix codes                    -> vp8l_read_huffman_group
entropy-coded pixels              -> vp8l_decode_pixels
inverse transforms, last first    -> vp8l_apply_inverse_transforms
```

#### Prefix codes 前缀码

RFC 9649 §3.7. Every pixel is coded with a group of five canonical Huffman codes:

RFC 9649 §3.7。每个像素用一组五个规范 Huffman 码编码：

| # | alphabet | size |
|---|---|---|
| 0 | green, or LZ77 length prefix, or colour cache index | 256 + 24 + cache size |
| 1 | red | 256 |
| 2 | blue | 256 |
| 3 | alpha | 256 |
| 4 | LZ77 distance prefix | 40 |

The trick is code 0: the decoder reads one green-alphabet symbol first, and its *range* says what follows. Below 256 it is a literal (then read red, blue, alpha); 256..279 a back reference; above that a cache hit.

技巧在 0 号码上：解码器先读一个绿色字母表的符号，它的*取值范围*决定后面是什么。小于 256 是字面量（再读红、蓝、alpha）；256..279 是反向引用；再往上是颜色缓存命中。

A code is sent either as a "simple code" (just 1 or 2 symbols listed directly) or as code lengths, which are themselves Huffman coded with a 19-symbol code-length code sent in the order `kCodeLengthCodeOrder` (17, 18, 0, 1, 2, ...) with repeat symbols 16, 17, 18 — the same idea as deflate. Decoding uses an 8-bit root table plus second-level tables, like the fast lookup table in [Lesson6](Lesson6), but bits are read LSB first. A subtle bug lived here (commit `54f792d`): a second-level table groups codes of several lengths, and after a match only the entry's *own* length may be consumed:

码要么作为“简单码”发送（直接列出 1 或 2 个符号），要么发送码长，而码长本身又用一个 19 符号的码长码进行 Huffman 编码，按 `kCodeLengthCodeOrder`（17、18、0、1、2……）的顺序发送，带有重复符号 16、17、18——和 deflate 的思路一样。解码使用 8 位的根表加二级表，类似 [Lesson6](Lesson6) 中的快速查找表，但是按最低位优先读取。这里曾有一个隐蔽的 bug（提交 `54f792d`）：二级表把几种长度的码放在一起，匹配后只能消耗该项*自己*的长度：

```c
        if ((int)t->table[idx].bits < nbits) {
            STEP_BACK(v, nbits - (int)t->table[idx].bits);
        }
        return t->table[idx].value;
```

Without the step back about 2% of pixels came out wrong, and since the stream stayed in sync, it looked like a transform bug.

没有这个回退时大约 2% 的像素是错的，而且由于码流仍然保持同步，看起来像是变换的 bug。

#### LZ77 with 2-D distances 带二维距离的 LZ77

RFC 9649 §3.6.2.2. A length symbol (256..279) and a distance symbol are both "prefix + extra bits" (`vp8l_decode_prefix`). Then the distance goes through a mapping: codes 1..120 are not distances but *neighbourhood* positions — (dx, dy) pairs close to the current pixel, ordered by how often they occur. Code 1 is the pixel straight above, 2 the pixel to the left, and so on. Larger codes are plain linear distances minus 120:

RFC 9649 §3.6.2.2。长度符号（256..279）和距离符号都是“前缀 + 附加位”（`vp8l_decode_prefix`）。然后距离还要经过一个映射：1..120 的码不是距离，而是*邻域*位置——当前像素附近的 (dx, dy) 对，按出现频率排序。码 1 是正上方的像素，码 2 是左边的像素，依此类推。更大的码是普通的线性距离减 120：

```c
static int vp8l_plane_code_to_distance(int xsize, int plane_code) {
    if (plane_code > 120) return plane_code - 120;
    int dist_code = kCodeToPlane[plane_code - 1];
    int yoffset = dist_code >> 4;
    int xoffset = 8 - (dist_code & 0xf);
    int dist = yoffset * xsize + xoffset;
    return dist >= 1 ? dist : 1;
}
```

So "copy the row above" costs a tiny code whatever the image width. The copy loop goes forward one pixel at a time, so a distance shorter than the length repeats a pattern, as in deflate. The range check before it is what stops a corrupt file from reading before the buffer.

所以“复制上一行”无论图像多宽都只需要一个很短的码。复制循环每次向前复制一个像素，所以当距离小于长度时会重复一个模式，和 deflate 一样。之前的范围检查防止损坏的文件读到缓冲区之前。

#### Colour cache 颜色缓存

RFC 9649 §3.6.2.3. A small hash table of recently seen colours. A cache hit costs one symbol instead of four:

RFC 9649 §3.6.2.3。一个保存最近出现颜色的小哈希表。命中缓存只需一个符号，而不是四个：

```c
    return (int)((pixel * 0x1e35a7bdu) >> (32 - cc->hash_bits));
```

The encoder and decoder must agree exactly on this hash, because the slot number *is* the code. And every pixel produced (literals and copies alike) must be inserted in output order before a lookup; `vp8l_decode_pixels` does it lazily with a `cached` index. Both were wrong before commit `54f792d`.

编码器和解码器必须在这个哈希上完全一致，因为槽号*就是*码。而且每个产生的像素（字面量和复制的都算）在查找之前都必须按输出顺序插入；`vp8l_decode_pixels` 用一个 `cached` 下标延迟完成这件事。在提交 `54f792d` 之前这两点都是错的。

#### Transforms 变换

RFC 9649 §3.5. Read in stream order, undone in reverse order. Predictor and colour transforms carry a small sub-image (one value per 2^bits x 2^bits tile), itself coded as an entropy-coded image (`vp8l_decode_substream`).

RFC 9649 §3.5。按码流顺序读取，按相反顺序撤销。预测变换和颜色变换带有一个小的子图像（每个 2^bits x 2^bits 的块一个值），它本身也是熵编码的图像（`vp8l_decode_substream`）。

| transform | RFC | idea | inverse in ffpic |
|---|---|---|---|
| predictor | §3.5.1 | each tile picks one of 14 predictors (left, top, average, select, clamped gradient, ...); the stream holds residuals | `vp8l_predictor_inverse` |
| colour | §3.5.2 | decorrelate red/blue from green with signed multipliers, `delta = (m * c) >> 5` | `vp8l_color_transform_inverse` |
| subtract green | §3.5.3 | red -= green, blue -= green | `vp8l_subtract_green_inverse` |
| colour indexing | §3.5.4 | palette of up to 256 colours; with ≤16 colours several indices are packed into one pixel, so the coded image is narrower | `vp8l_color_indexing_inverse` |

Residuals are added per channel, modulo 256. A neat trick from libwebp: add alpha+green and red+blue as two masked 32-bit additions, the carry falls into the empty byte between channels:

残差按通道相加，模 256。一个来自 libwebp 的巧妙技巧：把 alpha+green 和 red+blue 分成两个带掩码的 32 位加法，进位会落到通道之间的空字节里：

```c
static uint32_t vp8l_add_pixels(uint32_t a, uint32_t b) {
    const uint32_t alpha_and_green = (a & 0xff00ff00u) + (b & 0xff00ff00u);
    const uint32_t red_and_blue = (a & 0x00ff00ffu) + (b & 0x00ff00ffu);
    return (alpha_and_green & 0xff00ff00u) | (red_and_blue & 0x00ff00ffu);
}
```

Commit `54f792d` lists the traps found while testing against libwebp: an older version shifted before adding and lost alpha; predictor 13 was a stub; predictor 12 clamped the packed pixel instead of each channel; the colour transform must read the red that feeds blue as a *signed* byte. Test images that make the encoder actually use each tool (`tests/data/webp_lossless_pred.webp`, `..._cross.webp`, `..._cache.webp`) are what exposed them.

提交 `54f792d` 列出了与 libwebp 对比测试时发现的陷阱：旧版本先移位再相加，丢失了 alpha；预测器 13 只是个空壳；预测器 12 对整个打包像素而不是每个通道做了截断；颜色变换中用来修正蓝色的红色必须按*有符号*字节读取。真正让编码器用上每种工具的测试图像（`tests/data/webp_lossless_pred.webp`、`..._cross.webp`、`..._cache.webp`）暴露了这些问题。

The decoded pixel is a `uint32_t` `0xAARRGGBB`. On a little-endian machine its bytes in memory are B, G, R, A, which is exactly the BGRA layout ffpic hands to the display, so no swizzle is needed.

解码出的像素是 `uint32_t` 的 `0xAARRGGBB`。在小端机器上它在内存中的字节顺序是 B、G、R、A，正好是 ffpic 交给显示的 BGRA 布局，所以不需要重排。

#### What VP8L does not do here 尚未实现的部分

- **Meta prefix codes** (RFC 9649 §3.7.2.2): a large image can carry an "entropy image" that selects a different group of five codes for each tile. `vp8l_decode_image` reads that bit and refuses the file. ffpic always uses exactly one group.
- A sub-image (predictor modes, colour multipliers, palette) may declare its own colour cache. `vp8l_decode_substream` reads the cache size and sizes the green alphabet for it, but does not create the cache, so a cache symbol there fails with "bad huff code".

- **元前缀码**（RFC 9649 §3.7.2.2）：大图像可以带一个“熵图像”，为每个块选择不同的五码组。`vp8l_decode_image` 读到这一位就拒绝该文件。ffpic 始终只用一组码。
- 子图像（预测模式、颜色乘数、调色板）可以声明自己的颜色缓存。`vp8l_decode_substream` 读取缓存大小并据此确定绿色字母表的大小，但并不创建缓存，所以那里出现缓存符号时会以 “bad huff code” 失败。

#### The ALPH plane reuses VP8L ALPH 平面复用 VP8L

A lossy VP8 frame has no alpha, so WebP stores it in the `ALPH` chunk (RFC 9649 §2.7.1.2). Its first byte says `compression` (0 raw, 1 lossless) and `filter`. With compression 1, the payload is a VP8L image stream *without* the 5-byte header (the size is the frame's), and alpha is carried in the **green** channel. Red, blue and alpha then each get a one-symbol code, which costs zero bits per pixel, and green is the channel whose alphabet also holds the back-reference and cache symbols:

有损的 VP8 帧没有 alpha，所以 WebP 把它存在 `ALPH` chunk 中（RFC 9649 §2.7.1.2）。第一个字节表示 `compression`（0 原始，1 无损）和 `filter`。compression 为 1 时，负载是一个*没有* 5 字节头的 VP8L 图像流（尺寸取自帧），alpha 放在**绿色**通道里。这样红、蓝、alpha 各自只有一个符号的码，每个像素花费 0 比特，而绿色通道的字母表同时包含反向引用和缓存符号：

```c
        int ret = vp8l_decode_image(v, width, height, 0, argb);
        ...
        for (size_t i = 0; i < n; i++) {
            plane[i] = (argb[i] >> 8) & 0xff;
        }
```

Undoing the `filter` and writing alpha into the pixels is part of the display stage in [Lesson11](Lesson11).

撤销 `filter` 并把 alpha 写入像素属于 [Lesson11](Lesson11) 中的显示阶段。

---
### Summary 小结

```
VP8 chunk
 ├─ 10 raw bytes                         (Lesson9)
 ├─ partition 1 ── bool_dec ── frame header: segments, filter, partitions,
 │                             quant indices -> w->d[segment], coeff probs
 │                └─ per MB: segment id, skip, y mode (+16 sub modes), uv mode
 └─ token partitions ── bool_dec (row y uses y % N)
        per MB: [Y2] 16 Y 4 U 4 V blocks
          token tree (type, band, ctx) -> value * quant -> zigzag position
          Y2: inverse WHT -> DC of each Y block
          each block: 4x4 integer IDCT -> residual   ── to Lesson11
```

Next: [Lesson11](Lesson11), where the residuals meet the prediction.

下一课：[Lesson11](Lesson11)，残差将与预测相遇。
