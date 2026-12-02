continued from [Lesson13](Lesson13)

### Lesson14: hevc spec, one by one function for decoding

### Lesson14：HEVC 规范，逐个函数地解码

[Lesson13](Lesson13) parsed the NAL units, the parameter sets and the slice header. What follows the slice header is `slice_segment_data()`, and that is where the pixels are. Here we walk down that syntax tree one function at a time, each H.265 clause next to the code in [coding/hevc.c](https://github.com/junka/ffpic/blob/main/coding/hevc.c) that implements it.

[Lesson13](Lesson13) 解析了 NAL 单元、参数集和 slice header。slice header 之后是 `slice_segment_data()`，像素就在这里。本课沿这棵语法树一个函数一个函数往下走，每个 H.265 条款都对照 [coding/hevc.c](https://github.com/junka/ffpic/blob/main/coding/hevc.c) 中实现它的代码。

HEVC in ffpic is **intra only** (README, Known Limitations). Syntax that only P/B slices use (`cu_skip_flag`, `prediction_unit()`, `mvd_coding()`, `rqt_root_cbf`) is in the code but never reached, so we skip it.

ffpic 的 HEVC **只支持帧内**（README 的 Known Limitations）。只有 P/B slice 用到的语法（`cu_skip_flag`、`prediction_unit()`、`mvd_coding()`、`rqt_root_cbf`）代码里有，但永远走不到，这里跳过。

---

### The map 地图

| Syntax / process | H.265 | ffpic |
|---|---|---|
| slice_segment_data | 7.3.8.1 | `parse_slice_segment_data` |
| coding_tree_unit / sao | 7.3.8.2 / 7.3.8.3 | `coding_tree_unit` / `parse_sao` |
| coding_quadtree | 7.3.8.4 | `coding_quadtree` |
| coding_unit | 7.3.8.5 | `parse_coding_unit` |
| transform_tree / transform_unit | 7.3.8.8 / 7.3.8.10 | `parse_transform_tree` / `parse_transform_unit` |
| residual_coding | 7.3.8.11 | `parse_residual_coding` |
| CABAC | 9.3 | [coding/cabac.c](https://github.com/junka/ffpic/blob/main/coding/cabac.c) |
| intra mode derivation | 8.4.2 / 8.4.3 | `hevc_process_luma_intra_prediction_mode` / `..._chroma_...` |
| intra sample prediction | 8.4.4.2 | `intra_sample_prediction`, `hevc_intra_planar/DC/angular` ([coding/predict.c](https://github.com/junka/ffpic/blob/main/coding/predict.c)) |
| QP / scaling / transform | 8.6.1 / 8.6.3 / 8.6.4 | `quatization_parameters` / `scale_transform_coefficients` / `transform_scaled_coeffients` |
| reconstruction | 8.6.7 | `construct_pic_pior_to_filtering` |

The decoding side lives in [coding/hevc_recon.c](https://github.com/junka/ffpic/blob/main/coding/hevc_recon.c); the misspelled names are real, grep them as written. One design choice to keep in mind: ffpic **parses a whole coding unit, then reconstructs it**. `parse_transform_tree` stores all coefficients of the CU in `cu->tt.TransCoeffLevel`, and when the recursion is back at `trafoDepth == 0` it calls `hevc_decode_cu_coded_intra_prediction_mode` (8.4.1), which predicts, dequantizes, transforms and adds TU by TU. Parsing never needs pixels, so this is legal.

解码部分在 [coding/hevc_recon.c](https://github.com/junka/ffpic/blob/main/coding/hevc_recon.c) 中；拼错的函数名是真实的，grep 时照原样搜。要记住一个设计选择：ffpic **先解析完整个编码单元，再重建它**。`parse_transform_tree` 把 CU 的全部系数存进 `cu->tt.TransCoeffLevel`，递归回到 `trafoDepth == 0` 时调用 `hevc_decode_cu_coded_intra_prediction_mode`（8.4.1），逐个 TU 做预测、反量化、反变换、相加。解析从来不需要像素，所以这样做是合法的。

---

### Part 1: CABAC (9.3)

JPEG's Huffman codes ([Lesson6](Lesson6)) spend a whole number of bits per symbol. CABAC first turns each syntax element into **bins** (binarization), then decodes each bin arithmetically with a probability that **adapts** as bins are decoded; a bin that is 0 with probability 0.95 costs about 0.07 bit. So HEVC has no code tables, only tables of *initial probabilities*.

JPEG 的 Huffman 码（[Lesson6](Lesson6)）每个符号花整数个比特。CABAC 先把语法元素变成若干 **bin**（二值化），再用一个随解码不断**自适应**的概率对每个 bin 做算术解码；一个 0.95 概率为 0 的 bin 只花约 0.07 比特。所以 HEVC 没有码表，只有*初始概率*表。

#### Context initialization (9.3.2.2) 上下文初始化

A context is (`state`, `mpsbit`): a 6-bit index of the probability of the least probable symbol, and which value is most probable. Each context has an 8-bit `initValue`, and the start state depends on the slice QP:

一个上下文是 (`state`, `mpsbit`)：最小概率符号概率的 6 比特索引，以及哪个值是最大概率符号。每个上下文有一个 8 比特的 `initValue`，起始状态取决于 slice QP：

```c
static void init_model_ctx(struct ctx_model *ctx, int qpy, int initValue) {
    int slopeIdx = initValue >> 4;
    int offsetIdx = initValue & 15;
    int m = slopeIdx * 5 - 45;
    int n = (offsetIdx << 3) - 16;
    int preCtxState = clip3(1, 126, ((m * clip3(0, 51, qpy))>>4)+n);
    ctx->mpsbit = (preCtxState <= 63) ? 0 : 1;
    ctx->state = ctx->mpsbit ? (preCtxState - 64) : (63 - preCtxState);
}
```

By hand, `split_cu_flag` at QP 26 with initValues `{139, 141, 157}`: 139 gives preCtxState 63, so mps 0, state 0, a coin toss. 157 gives m = 0, n = 88, so mps 1, state 24: "split" is likely. Context 2 is the one used when both neighbours are split deeper than us, so the encoder's statistics are there before the first bit. `parse_slice_segment_data` calls `cabac_init_models(slice_qpy, 0)` per slice and per tile; `initType` is always 0 because only I slices are decoded.

手算一下 QP 26 时的 `split_cu_flag`，initValue 为 `{139, 141, 157}`：139 得到 preCtxState 63，所以 mps 0、state 0，相当于抛硬币。157 得到 m = 0、n = 88，所以 mps 1、state 24："要分割"的可能性很大。上下文 2 正是左邻和上邻都比当前分割更深时使用的，于是读第一个比特之前，编码器的统计规律就已经在里面了。`parse_slice_segment_data` 每个 slice、每个 tile 调用一次 `cabac_init_models(slice_qpy, 0)`；`initType` 永远是 0，因为只解 I slice。

#### Arithmetic decoding engine (9.3.4.3) 算术解码引擎

The decoder keeps an interval `range` (256..510) and an offset from the stream. The spec reads 9 bits at init (9.3.2.5); ffpic reads 16 and keeps `value` scaled by 2^7, compares with `range << 7`, and refills 8 bits at a time. `cabac_dec_decision` (9.3.4.3.2) gives the LPS a sub-interval from `LPSTable[state][(range >> 6) & 3]` and the MPS the rest:

解码器维护区间 `range`（256..510）和码流中的偏移。规范初始化时读 9 比特（9.3.2.5）；ffpic 读 16 比特，`value` 放大了 2^7 倍，比较时用 `range << 7`，一次补 8 比特。`cabac_dec_decision`（9.3.4.3.2）按 `LPSTable[state][(range >> 6) & 3]` 给 LPS 一个子区间，其余给 MPS：

```c
    uint32_t rangelps = LPSTable[state][(dec->range >> 6) & 3];
    dec->range -= rangelps;
    uint32_t scaledRange = dec->range << 7;
    if (dec->value < scaledRange) {          // MPS: more confident next time
        binVal = m->mpsbit;
        m->state = NextStateMPS[state];
    } else {                                 // LPS: less confident, maybe flip
        binVal = 1 - m->mpsbit;
        m->state = NextStateLPS[state];
        dec->value = dec->value - scaledRange;
        dec->range = rangelps;
        if (state == 0) m->mpsbit = 1 - m->mpsbit;
    }
    renormD(dec);                            // 9.3.4.3.3: double range until >= 256
```

```
 |<------------- MPS: range - rLPS ------------>|<-- rLPS -->|
   offset here -> MPS                             offset here -> LPS
```

`cabac_dec_bypass` (9.3.4.3.4) is for near 50/50 bins (signs, suffixes): no context, the interval is halved, so "shift in a bit and compare". `cabac_dec_terminate` (9.3.4.3.5) takes 2 off `range`; it codes `end_of_slice_segment_flag` and `pcm_flag`.

`cabac_dec_bypass`（9.3.4.3.4）用于接近 50/50 的 bin（符号、后缀）：没有上下文，区间对半，就是"移入一个比特再比较"。`cabac_dec_terminate`（9.3.4.3.5）从 `range` 减去 2，用于 `end_of_slice_segment_flag` 和 `pcm_flag`。

#### Binarizations (9.3.3) 二值化

| Binarization | Clause | ffpic | Examples |
|---|---|---|---|
| FL fixed length | 9.3.3.5 | `cabac_dec_bypass_fl` (`CABAC_FL`) | `rem_intra_luma_pred_mode`, `sao_band_position` |
| TR truncated Rice | 9.3.3.2 | `cabac_dec_tr` (`CABAC_TR`) | `last_sig_coeff_x_prefix`, `cu_qp_delta_abs`, `sao_offset_abs` |
| EGk Exp-Golomb | 9.3.3.3/9.3.3.4 | `cabac_dec_egk` | suffix of `cu_qp_delta_abs` |
| TB truncated binary | 9.3.3.6 | `cabac_dec_bypass_tb` | palette (SCC) |
| special | 9.3.3.11 | inline in `parse_residual_coding` | `coeff_abs_level_remaining` |

TR with `cRiceParam = 0` is truncated unary: count 1s until a 0 or `cMax`. Each bin of a prefix may use a different context, so `cabac_dec_tr` takes a callback `(ctx_idx, binIdx) -> context`. `cu_qp_delta_abs`, for instance, is a TR prefix with cMax 5 (context 0 for bin 0, context 1 after, `qp_delta_abs_ctxInc_from_binIdx`) followed by an EG0 suffix when the prefix is saturated (`parse_delta_qp`).

`cRiceParam = 0` 的 TR 就是截断一元码：数 1 直到遇到 0 或达到 `cMax`。前缀的每个 bin 可能用不同上下文，所以 `cabac_dec_tr` 接收一个回调 `(ctx_idx, binIdx) -> context`。例如 `cu_qp_delta_abs` 是 cMax 为 5 的 TR 前缀（bin 0 用上下文 0，之后用上下文 1，`qp_delta_abs_ctxInc_from_binIdx`），前缀饱和时再跟一个 EG0 后缀（`parse_delta_qp`）。

#### Context index derivation (9.3.4.2) 上下文索引推导

All contexts sit in one table `ctx_table[CTX_TYPE_MAX_NUM]`. `enum ctx_index_type` in [coding/cabac.h](https://github.com/junka/ffpic/blob/main/coding/cabac.h) gives each element's first slot, and the parser adds a `ctxInc`. For `split_cu_flag` (9.3.4.2.2, `get_split_cu_flag_ctxInc`) it counts the available left/above neighbours whose depth is greater than ours. "Available" (6.4.1, `hevc_process_zscan_order_block_availablity`) means: inside the picture, earlier in z-scan order (`MinTbAddrZs[nb] <= MinTbAddrZs[cur]`), and in the same tile. That test is everywhere below.

所有上下文在一张表 `ctx_table[CTX_TYPE_MAX_NUM]` 里。[coding/cabac.h](https://github.com/junka/ffpic/blob/main/coding/cabac.h) 中的 `enum ctx_index_type` 给出每个语法元素的起始位置，解析器再加上 `ctxInc`。对 `split_cu_flag`（9.3.4.2.2，`get_split_cu_flag_ctxInc`），它数一数左边、上边可用且深度比当前大的邻居。"可用"（6.4.1，`hevc_process_zscan_order_block_availablity`）是指：在图像内、z 扫描顺序更早（`MinTbAddrZs[nb] <= MinTbAddrZs[cur]`）、在同一个 tile。下文到处都用这个检查。

---

### Part 2: down the syntax tree 沿语法树向下

#### coding_tree_unit (7.3.8.2) and coding_quadtree (7.3.8.4)

`coding_tree_unit` turns the raster address into `(xCtb, yCtb)`, parses SAO parameters (used in [Lesson15](Lesson15)) and calls `coding_quadtree` at depth 0. The quadtree splits into four while `split_cu_flag` is 1. The flag is only coded if the block is entirely inside the picture and larger than the minimum CB; otherwise it is inferred (7.4.9.4). A block that crosses the right or bottom edge must split, and children that start outside are not visited. That is how sizes that are not a multiple of the CTU are handled.

`coding_tree_unit` 把光栅地址换成 `(xCtb, yCtb)`，解析 SAO 参数（在 [Lesson15](Lesson15) 中使用），然后在深度 0 调用 `coding_quadtree`。只要 `split_cu_flag` 为 1，四叉树就一分为四。只有当块完全在图像内且大于最小 CB 时这个标志才被编码，否则就推断（7.4.9.4）：跨过右边或下边界的块必须分割，起点在图像外的子块不访问。不是 CTU 整数倍的尺寸就是这样处理的。

```
 64x64 CTU, children in z-order         at the picture edge
 +---+---+-------+                      +-------+--|----+
 | 0 | 1 |       |                      |   0   |  | 1  |  1 and 3 start inside:
 +---+---+   1   |                      +-------+--|----+  visited, split again
 | 2 | 3 |       |                      |   2   |  | 3  |
 +---+---+-------+                      +-------+--|----+
 |   2   |   3   |                                 ^ picture width
 +-------+-------+
```

```c
    if (split_cu_flag) {
        int x1 = x0 + (1 << (log2CbSize - 1 ));
        int y1 = y0 + (1 << (log2CbSize - 1 ));
        coding_quadtree(d, ctu, hslice, hps, x0, y0, log2CbSize - 1, cqtDepth + 1, p);
        if (x1 < (int)sps->pic_width_in_luma_samples)
            coding_quadtree(d, ctu, hslice, hps, x1, y0, log2CbSize - 1, cqtDepth + 1, p);
        ...
    } else {
        parse_coding_unit(d, hslice, hps, x0, y0, log2CbSize, cqtDepth, p);
    }
```

The 0-1-2-3 order applied recursively is the **z-scan**. `MinTbAddrZs` (6.5.2) numbers every minimum TB in that order. The quadtree is also where a *quantization group* begins: for `log2CbSize >= Log2MinCuQpDeltaSize`, `IsCuQpDeltaCoded` and `CuQpDeltaVal` are reset, so at most one `cu_qp_delta` is sent per group.

0-1-2-3 的顺序递归下去就是 **z 扫描**。`MinTbAddrZs`（6.5.2）按这个顺序给每个最小 TB 编号。四叉树也是*量化组*开始的地方：当 `log2CbSize >= Log2MinCuQpDeltaSize` 时，`IsCuQpDeltaCoded` 和 `CuQpDeltaVal` 被清零，所以每组最多发送一个 `cu_qp_delta`。

#### coding_unit (7.3.8.5)

In an I slice `parse_coding_unit` reads `cu_transquant_bypass_flag` (if the PPS enables it), `part_mode` (only at the minimum CB size, one bin: `PART_2Nx2N` or `PART_NxN`), `pcm_flag` (with *terminate*, then raw samples), and the intra modes. `PART_NxN` gives four luma prediction blocks and `IntraSplitFlag = 1`, which forces one transform split.

在 I slice 中，`parse_coding_unit` 读取 `cu_transquant_bypass_flag`（PPS 启用时）、`part_mode`（只在最小 CB 尺寸时出现，一个 bin：`PART_2Nx2N` 或 `PART_NxN`）、`pcm_flag`（用 *terminate* 解，之后是原始样本），以及帧内模式。`PART_NxN` 产生四个亮度预测块，并且 `IntraSplitFlag = 1`，强制变换树分割一次。

The luma mode is coded against a list of three **most probable modes**. First come all `prev_intra_luma_pred_flag`s (context coded), then for each block `mpm_idx` (TR, bypass) or `rem_intra_luma_pred_mode` (5-bit FL): context bins first, bypass bins after, which is cheaper for hardware. `hevc_process_luma_intra_prediction_mode` (8.4.2) builds the list from the left (A) and above (B) neighbours. Unavailable, non-intra or PCM neighbours count as DC, and so does B if it is in the CTU row above, so a decoder only keeps modes for one CTU row.

亮度模式参照三个**最可能模式**（MPM）的列表来编码。先是所有块的 `prev_intra_luma_pred_flag`（上下文编码），然后每个块是 `mpm_idx`（TR，bypass）或 `rem_intra_luma_pred_mode`（5 比特 FL）：上下文 bin 在前，bypass bin 在后，对硬件更省事。`hevc_process_luma_intra_prediction_mode`（8.4.2）根据左邻（A）和上邻（B）构造列表。不可用、非帧内或 PCM 的邻居当作 DC；B 若在上一行 CTU 中也当作 DC，这样解码器只需保存一行 CTU 的模式。

```
 A == B, A < 2   : {PLANAR(0), DC(1), 26}
 A == B, A >= 2  : {A, 2 + ((A + 29) % 32), 2 + ((A - 2 + 1) % 32)}   A = 26 -> {26, 25, 27}
 A != B          : {A, B, first of PLANAR, DC, 26 not yet in the list}
```

With `prev_intra_luma_pred_flag = 1` the mode is `candModeList[mpm_idx]`. Otherwise the list is sorted and `rem_intra_luma_pred_mode` (0..31) is increased by one for each candidate ≤ it: 3 + 32 = 35 modes. Chroma (8.4.3) has five choices: 4 means "same as luma", 0..3 mean planar, 26, 10, DC, with 34 replacing a duplicate of the luma mode.

若 `prev_intra_luma_pred_flag = 1`，模式就是 `candModeList[mpm_idx]`。否则先把列表排序，`rem_intra_luma_pred_mode`（0..31）每遇到一个不大于它的候选就加 1：3 + 32 = 35 种模式。色度（8.4.3）有五种选择：4 表示"与亮度相同"，0..3 依次为 planar、26、10、DC，若与亮度模式重复则换成 34。

#### transform_tree (7.3.8.8) and transform_unit (7.3.8.10)

The transform tree is a second quadtree inside the CU. `split_transform_flag` is coded (context `5 - log2TrafoSize`) only if the size is between `MinTbLog2SizeY` and `MaxTbLog2SizeY`, the depth is below `MaxTrafoDepth`, and it is not the forced split of an NxN CU. Otherwise it is inferred: 1 if the TB is larger than the maximum (a 64x64 CU becomes four 32x32 TBs) or if `IntraSplitFlag` forces it.

变换树是 CU 内部的第二棵四叉树。只有当尺寸在 `MinTbLog2SizeY` 和 `MaxTbLog2SizeY` 之间、深度小于 `MaxTrafoDepth`、且不是 NxN CU 的强制分割时，`split_transform_flag` 才被编码（上下文 `5 - log2TrafoSize`）。否则就推断：TB 大于最大尺寸（64x64 的 CU 变成四个 32x32 TB）或 `IntraSplitFlag` 强制时为 1。

Coded block flags say whether a TB has non-zero coefficients: `cbf_cb`/`cbf_cr` top-down (a child sends one only if its parent's was 1), `cbf_luma` at the leaf. In 4:2:0 a 4x4 luma TB would need 2x2 chroma, which does not exist; so when an 8x8 node splits into four 4x4 luma TBs, the 4x4 chroma is coded once, with the fourth child (`blkIdx == 3`), at the parent position `(xBase, yBase)`. That is the `else if (blkIdx == 3)` branch in `parse_transform_unit`. That function also reads `cu_qp_delta` (`parse_delta_qp`, once per quantization group, only if some cbf is set) and the chroma QP offset, then calls `parse_residual_coding` for Y, Cb and Cr (`cIdx` 0, 1, 2).

编码块标志（cbf）表示 TB 是否有非零系数：`cbf_cb`/`cbf_cr` 自上而下发送（父节点为 1 子节点才发送），`cbf_luma` 在叶子上。在 4:2:0 中 4x4 亮度 TB 需要 2x2 色度，而这并不存在；所以 8x8 节点分成四个 4x4 亮度 TB 时，4x4 色度只在第四个子块（`blkIdx == 3`）处、按父块位置 `(xBase, yBase)` 编码一次，即 `parse_transform_unit` 中的 `else if (blkIdx == 3)` 分支。这个函数还读取 `cu_qp_delta`（`parse_delta_qp`，每个量化组一次，且只在有 cbf 为 1 时出现）和色度 QP 偏移，然后对 Y、Cb、Cr（`cIdx` 0、1、2）调用 `parse_residual_coding`。

---

### Part 3: residual_coding (7.3.8.11) 残差编码

A TB of 4x4 to 32x32 is coded in 4x4 **sub-blocks**, in reverse scan order from the last non-zero coefficient back to DC. After quantization most high frequencies are zero, and starting from the end skips them all at once.

4x4 到 32x32 的 TB 以 4x4 **子块**为单位编码，按逆扫描顺序从最后一个非零系数回到 DC。量化后大多数高频为零，从末尾开始可以一次跳过它们。

#### Scan order 扫描顺序

`scanIdx` (7.4.9.11): for intra 4x4 TBs, 8x8 luma TBs (and 8x8 chroma in 4:4:4), a near-horizontal mode 6..14 selects the **vertical** scan (2) and a near-vertical mode 22..30 the **horizontal** scan (1); everything else uses the up-right diagonal (0). Horizontal prediction leaves residual that varies vertically, its energy is in the first column, and a vertical scan reaches it first. The tables are built once per slice as `slice->ScanOrder[log2BlockSize][scanIdx][pos]` (`hevc_init_up_right_scan_order` etc. in [coding/hevc_ps.c](https://github.com/junka/ffpic/blob/main/coding/hevc_ps.c), 6.5.3-6.5.5).

`scanIdx`（7.4.9.11）：对帧内 4x4 TB、8x8 亮度 TB（以及 4:4:4 下的 8x8 色度），接近水平的模式 6..14 选**垂直**扫描（2），接近垂直的模式 22..30 选**水平**扫描（1），其余用右上对角扫描（0）。水平预测留下的残差沿垂直方向变化，能量在第一列，垂直扫描最先到达那里。这些表每个 slice 构建一次，存为 `slice->ScanOrder[log2BlockSize][scanIdx][pos]`（[coding/hevc_ps.c](https://github.com/junka/ffpic/blob/main/coding/hevc_ps.c) 中的 `hevc_init_up_right_scan_order` 等，6.5.3-6.5.5）。

```
 up-right diagonal 4x4, number = scan position (decoded 15 -> 0)
        x=0 x=1 x=2 x=3
  y=0    0   2   5   9
  y=1    1   4   8  12
  y=2    3   7  11  14
  y=3    6  10  13  15
```

#### Last significant position 最后一个有效系数

First comes the position of the last non-zero coefficient, X and Y each as a context-coded TR prefix plus a bypass FL suffix for large values: prefix 7, for example, means 12 plus a 2-bit suffix, X in 12..15. The prefix contexts (9.3.4.2.3) use `ctxOffset = 3 * (log2TrafoSize - 2) + ((log2TrafoSize - 1) >> 2)` and `ctxShift = (log2TrafoSize + 1) >> 2` for luma, 15 and `log2TrafoSize - 2` for chroma. Because the TR callback only receives `(ctx_idx, binIdx)`, ffpic keeps `ctxOffset`/`ctxShift` in file-scope variables set just before the call. For the vertical scan X and Y are swapped (7-78). Then the decoder walks the scan backwards to that position to find `lastSubBlock` and `lastScanPos`.

首先给出最后一个非零系数的位置，X 和 Y 各由一个上下文编码的 TR 前缀，加上大值时的 bypass FL 后缀组成：例如前缀 7 表示 12 加 2 比特后缀，X 在 12..15。前缀上下文（9.3.4.2.3）对亮度用 `ctxOffset = 3 * (log2TrafoSize - 2) + ((log2TrafoSize - 1) >> 2)`、`ctxShift = (log2TrafoSize + 1) >> 2`，色度用 15 和 `log2TrafoSize - 2`。由于 TR 回调只接收 `(ctx_idx, binIdx)`，ffpic 把 `ctxOffset`/`ctxShift` 放在文件级变量里，调用前设置。垂直扫描时交换 X 和 Y（7-78）。然后解码器沿扫描倒着走到这个位置，得到 `lastSubBlock` 和 `lastScanPos`。

#### Per sub-block passes 子块内的几遍

For each sub-block from `lastSubBlock` down to 0, all context-coded bins come before all bypass bins:

对从 `lastSubBlock` 到 0 的每个子块，所有上下文编码的 bin 都在 bypass bin 之前：

1. `coded_sub_block_flag`: anything non-zero in this 4x4? Coded only between the first and the last sub-block; those two are inferred as 1. Context (9.3.4.2.4): is the right or lower sub-block coded?
2. `sig_coeff_flag` per position. Its context (9.3.4.2.5, `ctx_for_sig_coeff_flag`) uses a fixed map `ctxIdMap` for 4x4 TBs; for larger ones, the position in the sub-block plus `prevCsbf` (right neighbour coded = bit 0, lower = bit 1) guess where the energy is. If a coded sub-block has no other significant flag, its DC is inferred significant (`inferSbDcSigCoeffFlag`).
3. `coeff_abs_level_greater1_flag` for the first **8** significant coefficients (9.3.4.2.6).
4. `coeff_abs_level_greater2_flag` for the first coefficient > 1 only (9.3.4.2.7).
5. Signs (bypass), then `coeff_abs_level_remaining` (bypass) where the level is not yet complete.

1. `coded_sub_block_flag`：这个 4x4 里有非零值吗？只在第一个和最后一个子块之间编码，这两个推断为 1。上下文（9.3.4.2.4）：右边或下边的子块是否被编码？
2. 每个位置的 `sig_coeff_flag`。其上下文（9.3.4.2.5，`ctx_for_sig_coeff_flag`）对 4x4 TB 用固定映射 `ctxIdMap`；更大的 TB 用子块内位置加上 `prevCsbf`（右邻被编码为 bit 0，下邻为 bit 1）来猜测能量所在。若一个被编码的子块没有其他有效标志，它的 DC 推断为有效（`inferSbDcSigCoeffFlag`）。
3. 前 **8** 个有效系数的 `coeff_abs_level_greater1_flag`（9.3.4.2.6）。
4. 只有第一个大于 1 的系数有 `coeff_abs_level_greater2_flag`（9.3.4.2.7）。
5. 符号（bypass），然后在幅值还不完整处解 `coeff_abs_level_remaining`（bypass）。

```
 sigCtx in a sub-block when prevCsbf == 0 (energy expected top-left)
      2 1 1 0
      1 1 0 0
      1 0 0 0
      0 0 0 0
```

`ctx_for_coeff_abs_level_greater1` keeps `prev_ctxSet` and `prev_greater1Ctx` in `static` variables, because the context set depends on the *previous* sub-block. Fine for one stream at a time, and the reason this function is not thread safe.

`ctx_for_coeff_abs_level_greater1` 把 `prev_ctxSet` 和 `prev_greater1Ctx` 放在 `static` 变量中，因为上下文集合取决于*上一个*子块。一次解一个码流没有问题，但这也是这个函数不是线程安全的原因。

#### Rice parameter (9.3.3.11) Rice 参数

`coeff_abs_level_remaining` is a unary `prefix` and a suffix. With rice parameter k: prefix ≤ 3 gives `(prefix << k) + k bits`, otherwise an Exp-Golomb style escape `(((1 << (prefix - 3)) + 2) << k) + (prefix - 3 + k) bits`. k starts at 0 per sub-block and grows (up to 4) whenever a level exceeds `3 << k`: big coefficients come in groups, so after a big one we spend fewer prefix bins on the next. The level is `baseLevel + coeff_abs_level_remaining` with `baseLevel = 1 + greater1 + greater2`. (The `StatCoeff` lines nearby belong to the range extension's persistent rice adaptation and do not affect Main profile.)

`coeff_abs_level_remaining` 由一元的 `prefix` 和后缀组成。rice 参数为 k 时：prefix ≤ 3 得到 `(prefix << k) + k 比特`，否则是 Exp-Golomb 式转义 `(((1 << (prefix - 3)) + 2) << k) + (prefix - 3 + k) 比特`。k 每个子块从 0 开始，某个幅值超过 `3 << k` 时增大（最大 4）：大系数成群出现，遇到一个大的后，下一个就少花一些前缀 bin。幅值为 `baseLevel + coeff_abs_level_remaining`，其中 `baseLevel = 1 + greater1 + greater2`。（旁边的 `StatCoeff` 代码属于范围扩展的持久 rice 自适应，不影响 Main profile。）

#### Sign data hiding 符号隐藏

With `sign_data_hiding_enabled_flag`, if a sub-block's first and last significant positions are more than 3 apart (`signHidden = lastSigScanPos - firstSigScanPos > 3`), the sign of the first coefficient in scan order is not sent: it is the parity of the sum of absolute levels, odd meaning negative. The encoder nudges one level by ±1 when the parity is wrong, which costs less than the bit saved.

打开 `sign_data_hiding_enabled_flag` 时，若子块第一个和最后一个有效位置相距大于 3（`signHidden = lastSigScanPos - firstSigScanPos > 3`），扫描顺序中第一个系数的符号不发送：它由绝对幅值之和的奇偶决定，奇数为负。奇偶不对时编码器把某个幅值调整 ±1，代价比省下的比特还小。

Levels are stored in `TransCoeffLevel[cIdx][x][y]`, **x first**, relative to the CU origin.

幅值存放在 `TransCoeffLevel[cIdx][x][y]` 中，**x 在前**，坐标相对于 CU 原点。

---

### Part 4: intra prediction (8.4.4.2) 帧内预测

`decode_intra_block` (8.4.4.1) walks the transform tree again with the saved `split_transform_flag`s, and for each leaf TB predicts (`intra_sample_prediction`), computes the residual (`scale_and_transform`) and adds them (`construct_pic_pior_to_filtering`, 8.6.7). Prediction is per **TB**: an NxN-split CU in mode 26 predicts each TB from its own, already reconstructed, neighbours.

`decode_intra_block`（8.4.4.1）用保存的 `split_transform_flag` 再走一遍变换树，对每个叶子 TB 做预测（`intra_sample_prediction`）、计算残差（`scale_and_transform`）、相加（`construct_pic_pior_to_filtering`，8.6.7）。预测按 **TB** 进行：一个模式 26 的 NxN 分割 CU，每个 TB 都用自己已经重建好的邻居来预测。

#### Reference samples 参考样本

An N×N block needs 4N+1 neighbours: 2N left (with bottom-left), 2N above (with above-right) and the corner. ffpic uses two arrays, `top` pointing one past the start of its buffer (`int16_t *top = top_default + 1`) so `top[-1]` is the corner:

N×N 的块需要 4N+1 个邻居：左边 2N 个（含左下），上面 2N 个（含右上），再加角点。ffpic 用两个数组，`top` 指向缓冲区起点后一位（`int16_t *top = top_default + 1`），这样 `top[-1]` 就是角点：

```
   top[-1] top[0] ...... top[N-1] top[N] ..... top[2N-1]
          +--------------------+
 left[0]  |                    |
   ...    |     N x N block    |
 left[N-1]|                    |
          +--------------------+
 left[N] ... left[2N-1]   (bottom-left: often not decoded yet)
```

Each sample is checked with the 6.4.1 availability test. Because of z-scan order the above-right and bottom-left are often missing: block 1 of a split has no decoded bottom-left, block 3 no decoded above-right.

每个样本都用 6.4.1 的可用性检查。由于 z 扫描顺序，右上和左下经常缺失：分割后的块 1 没有已解码的左下，块 3 没有已解码的右上。

**Substitution** (8.4.4.2.2, `reference_sample_substitution`): if nothing is available, all samples are `1 << (bitDepth - 1)`. Otherwise, start at the bottom of the left column (copying the first available sample found going up the left column, through the corner and along the top if it is missing), then walk the same path filling every gap from the previous sample. After this the predictors never check availability.

**替换**（8.4.4.2.2，`reference_sample_substitution`）：如果全都不可用，所有样本取 `1 << (bitDepth - 1)`。否则从左列最底部开始（若它缺失，就把沿左列向上、经过角点、再沿上方找到的第一个可用样本复制过来），然后沿同一路径走一遍，每个空缺用前一个样本填充。此后预测函数再也不用检查可用性。

**Filtering** (8.4.4.2.3, `filtering_neighbouring_samples`): a [1 2 1]/4 smoothing, never for DC or 4x4, and otherwise only when the mode is far enough from pure horizontal (10) or vertical (26): `minDistVerHor > intraHorVerDistThres[]`, thresholds 7, 1, 0 for 8, 16, 32. For 32x32 luma with `strong_intra_smoothing_enabled_flag`, if both edges are nearly linear they are replaced by a straight line between the corners (`biIntFlag`), which removes banding on smooth gradients.

**滤波**（8.4.4.2.3，`filtering_neighbouring_samples`）：[1 2 1]/4 平滑，DC 和 4x4 从不滤波，其余只有当模式离纯水平（10）或纯垂直（26）足够远时才滤：`minDistVerHor > intraHorVerDistThres[]`，8、16、32 的阈值为 7、1、0。对 32x32 亮度，若开启 `strong_intra_smoothing_enabled_flag` 且两条边都近似线性，就用两个角点之间的直线代替（`biIntFlag`），以消除平滑渐变上的条带。

#### Planar, DC, angular (8.4.4.2.4 - 8.4.4.2.6)

**Planar** (mode 0) averages a horizontal and a vertical linear interpolation towards `top[nTbS]` and `left[nTbS]`:

**Planar**（模式 0）是分别朝 `top[nTbS]` 和 `left[nTbS]` 的水平、垂直线性插值的平均：

```c
            DST(y, x) = ((nTbS - 1 - x) * left[y] + (x+1) * top[nTbS] +
                         (nTbS -1 - y) * top[x] + (y+1) * left[nTbS] + nTbS) >> (log2v+1);
```

**DC** (mode 1) fills the block with the rounded mean of `left[0..N-1]` and `top[0..N-1]`; for luma below 32x32 the first row and column are blended with their neighbours, `(top[x] + 3 * dc + 2) >> 2`, to hide the edge.

**DC**（模式 1）用 `left[0..N-1]` 和 `top[0..N-1]` 的均值填满块；对小于 32x32 的亮度块，第一行和第一列再与邻居混合，`(top[x] + 3 * dc + 2) >> 2`，以隐藏边缘。

**Angular** (modes 2..34) projects each pixel along a direction onto a 1-D reference and interpolates at 1/32 sample. Modes ≥ 18 use `top` as reference; modes < 18 use `left` with x and y exchanged.

**角度模式**（模式 2..34）把每个像素沿某个方向投影到一维参考上，以 1/32 样本精度插值。模式 ≥ 18 以 `top` 为参考；模式 < 18 以 `left` 为参考，x、y 互换。

```
 intraPredAngle (1/32 sample per row):  mode 2 .. 10 .. 18 .. 26 .. 34
                                       angle 32 ..  0 .. -32 ..  0 .. 32
```

```c
        for (int y = 0; y < nTbS; y++) {
            int iIdx = (y + 1) * angle >> 5;
            int iFact = ((y + 1) * angle) & 31;
            for (int x = 0; x < nTbS; x++) {
                if (iFact != 0) {
                    DST(y, x) = ((32-iFact)*ref[x+iIdx+1] + iFact*ref[x+iIdx+2] + 16)>>5;
                } else {
                    DST(y, x) = ref[x+iIdx + 1];
                }
```

For negative angles (modes 11..25) the projection lands left of the corner, so `ref[]` is extended to negative indices by projecting samples from the other edge with `invAngle`; that is why `ref` points into the middle of `ref_arr[137]`. For modes 26 and 10 in luma below 32x32, the first column (row) is corrected by half the gradient along the other edge.

对于负角度（模式 11..25），投影落在角点左侧，所以要用 `invAngle` 把另一条边上的样本投影过来，把 `ref[]` 扩展到负下标；这就是 `ref` 指向 `ref_arr[137]` 中间的原因。对于小于 32x32 的亮度块，模式 26 和 10 的第一列（行）还要用另一条边上梯度的一半修正。

---

### Part 5: QP, scaling, transform 量化参数、反量化与反变换

#### QP derivation (8.6.1) 量化参数推导

`quatization_parameters` predicts the luma QP of a quantization group as `(qPY_A + qPY_B + 1) >> 1` from its left and above neighbours; a neighbour outside the current CTU or unavailable is replaced by `qPY_PREV`, the previous group's QP (the slice QP at the start of a slice, a tile, or a WPP row). Then `CuQpDeltaVal` is added. Chroma starts from luma plus the PPS and slice offsets and, for 4:2:0, goes through `qpc_from_qpi` (Table 8-10), which grows slower than luma above 29 so chroma is not over-quantized at low rates.

`quatization_parameters` 用左邻和上邻把量化组的亮度 QP 预测为 `(qPY_A + qPY_B + 1) >> 1`；邻居在当前 CTU 外或不可用时用 `qPY_PREV` 代替，即前一个量化组的 QP（slice、tile 或 WPP 行开头时为 slice QP）。再加上 `CuQpDeltaVal`。色度从亮度加 PPS 和 slice 偏移出发，4:2:0 时再查 `qpc_from_qpi`（Table 8-10），该表在 29 以上比亮度增长得慢，以免低码率时色度被过度量化。

The process is keyed on the **coding block** (`cu->x0, cu->y0`). Keying it on the TB was a real bug (commit `3a095b2`): a 64x64 CU's four 32x32 TBs wrote its QP over neighbouring areas.

这个过程以**编码块**（`cu->x0, cu->y0`）为键。以 TB 为键曾是真实的 bug（提交 `3a095b2`）：64x64 CU 的四个 32x32 TB 把它的 QP 写到了相邻区域。

#### Scaling (8.6.3) 反量化

Six QP steps double the step size, so the scale is `levelScale[qP % 6] << (qP / 6)`, `levelScale = {40, 45, 51, 57, 64, 72}`, times `m` (16 for flat, else a scaling-list entry). `bdShift = BitDepth + log2(nTbS) + 10 - 15` brings the result into the transform's input range:

QP 每加 6 步长翻倍，所以缩放因子是 `levelScale[qP % 6] << (qP / 6)`，`levelScale = {40, 45, 51, 57, 64, 72}`，再乘以 `m`（平坦时为 16，否则取缩放列表项）。`bdShift = BitDepth + log2(nTbS) + 10 - 15` 把结果带回变换的输入范围：

```c
        const int C = m * levelScale[qP % 6] * (1 << (qP / 6));
        ...
                int64_t scaled = (int64_t)tt->TransCoeffLevel[cIdx][xTbY + x - tt->xT0][yTbY + y - tt->yT0] * C;
                d[x + y * nTbS] = (int32_t)((scaled + (1 << (bdShift - 1))) >> bdShift);
```

The spec does not clip here, and with 10-bit video at high QP the values exceed 16 bits; commit `929d088` removed an `int16_t` and a clip the spec does not have. It is the JPEG dequantization of [Lesson7](Lesson7), with the step computed from QP instead of read from a DQT.

规范在这里不截断，10 比特视频在高 QP 时数值超出 16 位；提交 `929d088` 去掉了一个 `int16_t` 和规范中没有的截断。这就是 [Lesson7](Lesson7) 中 JPEG 的反量化，只不过步长由 QP 算出，而不是从 DQT 读出。

#### Transform (8.6.4) 反变换

HEVC uses an **integer approximation** of DCT-II ([Lesson7](Lesson7)) for 4, 8, 16, 32, defined by one 32x32 matrix of 8-bit integers (64, 90, 90, 90, 89, ...); the N-point matrix is every (32/N)-th row, which is how `transformation` indexes it: `transMatrixCol[j * (1 << (5 - log2floor(nTbS)))][i]`. **4x4 intra luma** uses DST-VII `{29, 55, 74, 84}, ...` instead (`trType = 1`): intra residual grows with distance from the references, which a sine basis fits better. The 2-D inverse is columns first (`(e + 64) >> 7`), then rows (`bdShift = 20 - bitDepth`):

HEVC 对 4、8、16、32 使用 DCT-II（[Lesson7](Lesson7)）的**整数近似**，由一个 8 位整数的 32x32 矩阵（64, 90, 90, 90, 89, ...）定义；N 点矩阵取每隔 32/N 行的一行，`transformation` 正是这样取下标的：`transMatrixCol[j * (1 << (5 - log2floor(nTbS)))][i]`。**4x4 帧内亮度**改用 DST-VII `{29, 55, 74, 84}, ...`（`trType = 1`）：帧内残差随离参考样本的距离增大，正弦基更贴合。二维逆变换先做列（`(e + 64) >> 7`），再做行（`bdShift = 20 - bitDepth`）：

```c
    for (int x = 0; x < nTbS; x++) {              // columns
        ...
        transformation(nTbS, trType, tmp, e);
        for (int y = 0; y < nTbS; y++) g[x][y] = (e[y]+64)>>7;
    }
    for (int y = 0; y < nTbS; y++) {              // rows
        ...
        transformation(nTbS, trType, tmp, out);
        for (int x = 0; x < nTbS; x++)
            r[x + y * nTbS] = (int32_t)((out[x] + (1 << (bdShift - 1))) >> bdShift);
    }
```

This is a plain matrix multiply (skipping the zero tail, `last_nz`), not the partial butterflies of the HM reference software: slower, but it is the spec's equations written out. The 4x4 DST is `idct_4x4_hevc` in [utils/idct.c](https://github.com/junka/ffpic/blob/main/utils/idct.c); 4x4/8x8 have AVX2 versions, see [Lesson16](Lesson16).

这是普通的矩阵乘法（跳过尾部零，`last_nz`），而不是 HM 参考软件的部分蝶形：更慢，但就是规范公式的原样展开。4x4 DST 是 [utils/idct.c](https://github.com/junka/ffpic/blob/main/utils/idct.c) 中的 `idct_4x4_hevc`；4x4/8x8 有 AVX2 版本，见 [Lesson16](Lesson16)。

`scale_and_transform` (8.6.2) has two shortcuts. With `cu_transquant_bypass_flag` the levels *are* the residual (lossless). With `transform_skip_flag` the scaled values are shifted, `d * (1 << tsShift)` with `tsShift = 5 + log2(nTbS)`, and 8.6.2 step 3 then rounds them by the same `bdShift` as the transform output. ffpic moved that step 3 *into* `transform_scaled_coeffients` (see the commented-out "step 3"), so the transform-skip branch must do it itself, and at the time of writing it does not: an x265 stream with `tskip=1` decodes with a mean error of 42 against ffmpeg. [Lesson15](Lesson15) returns to this. If `numSigCoeff` is 0, `decode_intra_block` skips the whole step.

`scale_and_transform`（8.6.2）有两条捷径。`cu_transquant_bypass_flag` 为 1 时，幅值*就是*残差（无损）。`transform_skip_flag` 为 1 时，缩放值只做移位：`d * (1 << tsShift)`，`tsShift = 5 + log2(nTbS)`，然后 8.6.2 第 3 步像变换输出一样按 `bdShift` 舍入。ffpic 把第 3 步挪进了 `transform_scaled_coeffients`（见被注释掉的 "step 3"），所以 transform skip 分支必须自己做，而撰写本文时它没有做：x265 用 `tskip=1` 编码的码流，解码结果与 ffmpeg 的平均误差为 42。[Lesson15](Lesson15) 会再回到这里。如果 `numSigCoeff` 为 0，`decode_intra_block` 跳过整个步骤。

#### Reconstruction (8.6.7) 重建

`construct_pic_pior_to_filtering` adds prediction and residual, clips to the bit depth (`Clip1Y`/`Clip1C`) and writes into the `int16_t` picture planes, which is what the next TB reads as references. Deblocking and SAO run after the whole picture, in [Lesson15](Lesson15).

`construct_pic_pior_to_filtering` 把预测和残差相加，按位深截断（`Clip1Y`/`Clip1C`），写入 `int16_t` 图像平面，下一个 TB 就从这里读参考样本。去块滤波和 SAO 在整幅图像完成后运行，见 [Lesson15](Lesson15)。

---

### Summary 小结

```
parse_slice_segment_data              7.3.8.1   cabac_init_models (9.3.2.2)
 └ coding_tree_unit                   7.3.8.2   parse_sao (7.3.8.3)
    └ coding_quadtree                 7.3.8.4   split_cu_flag, quantization group
       └ parse_coding_unit            7.3.8.5   part_mode, pcm, MPM (8.4.2 / 8.4.3)
          └ parse_transform_tree      7.3.8.8   split_transform_flag, cbf
             ├ parse_transform_unit   7.3.8.10  cu_qp_delta
             │  └ parse_residual_coding 7.3.8.11 last pos, sig / gt1 / gt2 / sign / remaining
             └ hevc_decode_cu_coded_intra_prediction_mode   8.4.1 (at trafoDepth 0)
                └ decode_intra_block  8.4.4.1
                   ├ intra_sample_prediction  8.4.4.2  substitute, filter, planar / DC / angular
                   ├ scale_and_transform      8.6.2    QP 8.6.1, scale 8.6.3, transform 8.6.4
                   └ construct_pic_pior_to_filtering  8.6.7
```

If you write this yourself, decode one bin at a time and log it. Almost every parsing bug shows up as "CABAC out of sync": one wrong context index and every later bin is garbage. [Lesson15](Lesson15) shows how to find such bugs.

自己实现时，一次解一个 bin 并记录下来。几乎所有解析 bug 都表现为"CABAC 失步"：错一个上下文索引，后面所有 bin 都是垃圾。[Lesson15](Lesson15) 讲怎样找到这类 bug。

Next: [Lesson15](Lesson15), putting it all together from a `.heic` file to pixels on the screen.

下一课：[Lesson15](Lesson15)，把所有东西组合起来，从 `.heic` 文件一直到屏幕上的像素。
