continued from [Lesson14](Lesson14)

### Lesson15: hevc spec, put all stuff together to make it work

### Lesson15：HEVC 规范，把所有东西组合起来让它跑起来

[Lesson14](Lesson14) went down the syntax tree one function at a time. Now we step back and follow one file all the way from disk to the screen: container, NAL units, the CTU loop with tiles and wavefronts, the in-loop filters, cropping and colour conversion, alpha. In the second half we look at how to debug a decoder, using real bugs from ffpic's history.

[Lesson14](Lesson14) 沿着语法树一个函数一个函数地往下走。现在我们退后一步，跟着一个文件从磁盘一路走到屏幕：容器、NAL 单元、带 tile 和波前的 CTU 循环、环路滤波、裁剪和颜色转换、alpha。后半部分看看怎样调试一个解码器，例子都来自 ffpic 历史上真实的 bug。

---

### The whole chain 整条链路

```
 .heic (ISOBMFF, Lesson12)                 .bpg
   | format/heif.c                           | format/bpg.c
   | hvcC: VPS/SPS/PPS -> parse_nalu(pixels=NULL)
   | item data: [len][NAL][len][NAL]...       | Annex B: 00 00 01 NAL 00 00 01 NAL ...
   | decode_hvc1()                            | layer 0 -> hps, layer 1 (alpha) -> ahps
   +--------------------+---------------------+
                        v
        parse_nalu_ex()                coding/hevc.c   7.3.1 NAL header, 03 removal
          IDR_W_RADL / IDR_N_LP ->
          parse_slice_segment_layer()                  allocate the picture
            parse_slice_segment_header()               (Lesson13)
            parse_slice_segment_data()   7.3.8.1       CTU loop, tiles, WPP (Lesson14)
            hevc_inloop_filter()         8.7           deblock, then SAO  (hevc_filter.c)
            hevc_conformance_crop()      7.4.3.2.1     crop window
            cs_yuv_to_bgra()             utils/colorspace.c  YUV -> BGRA / BGRA64
                        v
   heif_apply_alpha() / cs_attach_alpha()       auxl alpha item, BPG alpha1/alpha2
```

#### Containers 容器

**HEIF** ([format/heif.c](https://github.com/junka/ffpic/blob/main/format/heif.c)): the parameter sets live in the item's `hvcC` property. `read_hvcc_box` feeds every VPS/SPS/PPS to `parse_nalu` with `pixels == NULL`, and they land in a `struct hevc_param_set` that belongs to that `hvcC`. The item data is a sequence of NAL units, each prefixed with a big-endian length of `lengthSizeMinusOne + 1` bytes; `decode_hvc1` walks it and calls `parse_nalu_ex` for each. Every item has its own `hvcC`, so an alpha item can use different parameter sets from the colour item (that was a real bug once, commit `add90b7`).

**HEIF**（[format/heif.c](https://github.com/junka/ffpic/blob/main/format/heif.c)）：参数集在 item 的 `hvcC` 属性里。`read_hvcc_box` 把每个 VPS/SPS/PPS 以 `pixels == NULL` 交给 `parse_nalu`，它们被存进属于这个 `hvcC` 的 `struct hevc_param_set`。item 数据是一串 NAL 单元，每个前面有 `lengthSizeMinusOne + 1` 字节的大端长度；`decode_hvc1` 遍历它们并对每个调用 `parse_nalu_ex`。每个 item 有自己的 `hvcC`，所以 alpha item 可以使用与彩色 item 不同的参数集（这曾经是一个真实的 bug，提交 `add90b7`）。

**BPG** ([format/bpg.c](https://github.com/junka/ffpic/blob/main/format/bpg.c)): after a small header, the HEVC data is an Annex B stream with the first start code removed. The loader puts it back, splits on start codes, and sends NALs with `nuh_layer_id == 1` (the alpha plane) to a second parameter set `ahps`, after clearing the layer bits the way libbpg does. Files written by `bpgenc` move a modified SPS into the BPG header instead of the stream; ffpic does not parse that, so they are refused (README, format table).

**BPG**（[format/bpg.c](https://github.com/junka/ffpic/blob/main/format/bpg.c)）：在一个小文件头之后，HEVC 数据是去掉了第一个起始码的 Annex B 流。加载器把起始码补回来，按起始码切分，把 `nuh_layer_id == 1` 的 NAL（alpha 平面）在像 libbpg 那样清掉 layer 位之后送给第二个参数集 `ahps`。`bpgenc` 生成的文件把一个修改过的 SPS 放在 BPG 头里而不是码流里；ffpic 不解析它，所以这类文件被拒绝（见 README 的格式表）。

#### parse_nalu_ex

`parse_nalu_ex` reads the 2-byte NAL header ([Lesson13](Lesson13)), removes the emulation prevention bytes (`00 00 03` becomes `00 00`, 7.3.1.1) into an RBSP buffer, and switches on `nal_unit_type`. Only `IDR_W_RADL` and `IDR_N_LP` slices are decoded. Every other VCL type (TRAIL, CRA, BLA, ...) returns `-ENOTSUP`, because those pictures may reference others and this decoder keeps no reference pictures (intra only, README Known Limitations).

`parse_nalu_ex` 读取 2 字节的 NAL 头（[Lesson13](Lesson13)），把防竞争字节去掉（`00 00 03` 变成 `00 00`，7.3.1.1）放进 RBSP 缓冲区，再按 `nal_unit_type` 分派。只有 `IDR_W_RADL` 和 `IDR_N_LP` 两种 slice 会被解码。其他所有 VCL 类型（TRAIL、CRA、BLA……）都返回 `-ENOTSUP`，因为这些图像可能参考别的图像，而本解码器不保存参考图像（只支持帧内，见 README 的 Known Limitations）。

While removing the `03` bytes it also fills `skip_count[]`, the number of bytes removed before each raw position. You will see why in the tiles section.

去掉 `03` 字节的同时，它还填写 `skip_count[]`，即每个原始位置之前被删掉的字节数。原因在 tile 一节里会看到。

#### parse_slice_segment_layer

This function owns one picture. It parses the slice header, then allocates the sample planes and the per-picture side maps the parser needs (`IntraPredModeY/C` per minimum PU, `info` per minimum CB for depth, pred mode, QP, PCM, bypass, `split_transform_flag` per minimum TB, and one `struct ctu *` per CTB holding the SAO parameters):

这个函数负责一幅图像。它解析 slice header，然后分配样本平面，以及解析器需要的各种逐图像辅助表（每个最小 PU 的 `IntraPredModeY/C`；每个最小 CB 的 `info`，记录深度、预测模式、QP、PCM、bypass；每个最小 TB 的 `split_transform_flag`；以及每个 CTB 一个 `struct ctu *`，里面放 SAO 参数）：

```c
    int y_stride = ((width + 3) >> 2) << 2;
    int uv_stride = (sps->chroma_format_idc == CHROMA_444) ? y_stride : (y_stride >> 1);
    int pixel_multiplier = (sps->chroma_format_idc == CHROMA_444) ? 3 : 2;
    struct picture p = {
        .size = height * y_stride,
        .pixel = calloc((size_t)height * y_stride * pixel_multiplier, sizeof(int16_t)),
        ...
```

One buffer of `int16_t` holds Y, then U at `u_offset`, then V at `v_offset`, so 8, 10 and 12 bit streams share every code path. Then `parse_slice_segment_data` (the CTU loop), the RBSP trailing bits, the in-loop filters, the crop and the colour conversion run, and everything is freed. Note what this implies: `struct picture p` is local to one slice NAL. A picture coded as **several slices** is not assembled; each slice is filtered and converted on its own. x265 with `slices=2` produces such a picture, and ffpic decodes it wrongly (the first slice's half is lost). Encoders writing still images normally use one slice, but it is a limit to keep in mind.

一个 `int16_t` 缓冲区依次放 Y、位于 `u_offset` 的 U、位于 `v_offset` 的 V，这样 8、10、12 比特的码流共用所有代码路径。之后依次运行 `parse_slice_segment_data`（CTU 循环）、RBSP 尾部比特、环路滤波、裁剪和颜色转换，最后释放所有内存。注意这意味着什么：`struct picture p` 属于单个 slice NAL。由**多个 slice** 编码的图像不会被拼起来，每个 slice 被单独滤波和转换。x265 用 `slices=2` 就能生成这样的图像，ffpic 会解错（第一个 slice 的那一半丢了）。编码静态图像的编码器通常只用一个 slice，但这是需要记住的一个限制。

---

### The CTU loop: tiles and wavefronts CTU 循环：tile 与波前

In [Lesson14](Lesson14) we treated `parse_slice_segment_data` as "call `coding_tree_unit` until `end_of_slice_segment_flag`". The interesting part is the **order** of the CTUs and what happens at the borders.

在 [Lesson14](Lesson14) 中，我们把 `parse_slice_segment_data` 看成"不停调用 `coding_tree_unit` 直到 `end_of_slice_segment_flag`"。有意思的是 CTU 的**顺序**以及在边界上发生的事。

#### Tiles and CtbAddrRsToTs (6.5.1)

A PPS can split the picture into a grid of rectangular **tiles**. CTUs are coded tile by tile, raster order inside each tile. So there are two addresses for every CTB: `CtbAddrInRs` (raster scan over the picture) and `CtbAddrInTs` (tile scan, the order in the bitstream). `hevc_calc_pps_params` ([coding/hevc_ps.c](https://github.com/junka/ffpic/blob/main/coding/hevc_ps.c)) builds `CtbAddrRsToTs`, `CtbAddrTsToRs` and `TileId` once per PPS. A 4x4 CTB picture with 2x2 tiles:

PPS 可以把图像分成矩形的 **tile** 网格。CTU 按 tile 依次编码，每个 tile 内部按光栅顺序。所以每个 CTB 有两个地址：`CtbAddrInRs`（整幅图像的光栅扫描）和 `CtbAddrInTs`（tile 扫描，即码流中的顺序）。`hevc_calc_pps_params`（[coding/hevc_ps.c](https://github.com/junka/ffpic/blob/main/coding/hevc_ps.c)）每个 PPS 构建一次 `CtbAddrRsToTs`、`CtbAddrTsToRs` 和 `TileId`。一个 4x4 CTB、2x2 tile 的图像：

```
 CtbAddrInRs            CtbAddrRsToTs[]         TileId (by Ts)
  0  1 |  2  3           0  1 |  4  5           0 0 | 1 1
  4  5 |  6  7           2  3 |  6  7           0 0 | 1 1
 ------+------          ------+------           ----+----
  8  9 | 10 11           8  9 | 12 13           2 2 | 3 3
 12 13 | 14 15          10 11 | 14 15           2 2 | 3 3
```

The loop runs over `CtbAddrInTs` and converts back with `CtbAddrTsToRs` to get the position ([Lesson13](Lesson13) shows how the tables are built). The z-scan array `MinTbAddrZs` (6.5.2) is built on top of tile scan, so "decoded before me" in the availability test (6.4.1) is automatically right across tiles, and `TileId` makes neighbours in another tile unavailable. This is exactly what `test_tile_map` checks without decoding anything.

循环按 `CtbAddrInTs` 进行，再用 `CtbAddrTsToRs` 换算回位置（[Lesson13](Lesson13) 讲了这些表是怎样构建的）。z 扫描数组 `MinTbAddrZs`（6.5.2）建立在 tile 扫描之上，所以可用性检查（6.4.1）中的"在我之前解码"在跨 tile 时自然是对的，而 `TileId` 使其他 tile 中的邻居不可用。`test_tile_map` 不解码任何东西，检查的正是这些。

Each tile starts with fresh CABAC contexts and a fresh arithmetic decoder, so tiles can be decoded in parallel. The slice header lists where each tile's substream starts (`entry_point_offset_minus1[]`). In the syntax (7.3.8.1), after the last CTU of a tile comes `end_of_subset_one_bit` and `byte_alignment()`. ffpic does not decode that bit; it jumps directly to the next entry point, re-initializes the contexts (`cabac_init_models`) and restarts the decoder (`cabac_dec_reset`, 9.3.2.5), which ends in the same state.

每个 tile 都从全新的 CABAC 上下文和全新的算术解码器开始，所以 tile 可以并行解码。slice header 列出了每个 tile 子流的起点（`entry_point_offset_minus1[]`）。在语法（7.3.8.1）中，一个 tile 的最后一个 CTU 之后是 `end_of_subset_one_bit` 和 `byte_alignment()`。ffpic 不解这个比特，而是直接跳到下一个入口点，重新初始化上下文（`cabac_init_models`）并重启解码器（`cabac_dec_reset`，9.3.2.5），结果是同样的状态。

The catch, and a real bug (commit `4a2a6e3`, found on `tests/data/hevc_tiles_real.265`, 4096x1714 with 16 tiles): entry point offsets count bytes in the NAL payload **including** the emulation prevention bytes, but the decoder reads the RBSP where they are removed. Every `00 00 03` before the entry point shifts it by one byte. The fix is the `skip_count[]` array built in `parse_nalu_ex`:

陷阱在于，这也是一个真实的 bug（提交 `4a2a6e3`，在 `tests/data/hevc_tiles_real.265` 上发现，4096x1714、16 个 tile）：入口点偏移计算的是 NAL 负载中**包含**防竞争字节的字节数，而解码器读的是去掉了这些字节的 RBSP。入口点之前的每个 `00 00 03` 都会使它偏移一个字节。修复方法就是 `parse_nalu_ex` 里构建的 `skip_count[]` 数组：

```c
                        int sc_entry = g_nal_skip_count[raw_entry];
                        int sc_start = g_nal_skip_count[g_slice_data_offset];
                        int rbsp_offset = (int)cumul - (sc_entry - sc_start);
                        v->ptr = (uint8_t *)slice_data_start + rbsp_offset;
```

The symptom was a crash, not a wrong picture: the CABAC started in the middle of a byte stream that was not its own, decoded nonsense split flags and coefficients, and eventually indexed out of bounds.

症状是崩溃，而不是图像错误：CABAC 从一个不属于它的字节位置开始，解出毫无意义的分割标志和系数，最终越界访问。

#### Wavefront parallel processing (WPP) 波前并行处理

With `entropy_coding_sync_enabled_flag` each CTU row is its own substream, and row N may start as soon as row N-1 has finished **two** CTUs. The first CTU of a row does not start from the initial contexts; it inherits the contexts saved after the second CTU of the row above (the storage and synchronization processes of 9.3.1/9.3.2). In ffpic these are `storage_process_for_cabac_context` (copies all `ctx_table` states and `StatCoeff`) and `sync_process_for_cabac_context`:

开启 `entropy_coding_sync_enabled_flag` 后，每一行 CTU 是自己的子流，第 N 行只要等第 N-1 行完成**两个** CTU 就可以开始。一行的第一个 CTU 不从初始上下文开始，而是继承上一行第二个 CTU 之后保存的上下文（9.3.1/9.3.2 中的存储与同步过程）。ffpic 中对应的是 `storage_process_for_cabac_context`（复制所有 `ctx_table` 状态和 `StatCoeff`）和 `sync_process_for_cabac_context`：

```
 row 0:  [0][1]*[2][3][4][5]       * = contexts stored after CTU 1
 row 1:        [0][1]*[2][3]...    row 1 CTU 0 starts from row 0's stored contexts
 row 2:              [0][1]*...    and so on: a diagonal "wavefront"
```

ffpic decodes on one thread, so it gains nothing from WPP, but it must follow the same context rules or the bins would be decoded with the wrong probabilities. A 512x256 x265 stream with `wpp=1` (entropy_coding_sync_enabled_flag = 1, three entry points) decodes to within the colour-conversion floor of ffmpeg's output (max difference 3).

ffpic 单线程解码，从 WPP 中得不到任何好处，但必须遵守同样的上下文规则，否则 bin 会用错误的概率解码。一个用 x265 `wpp=1` 编码的 512x256 码流（entropy_coding_sync_enabled_flag = 1，三个入口点）解码结果与 ffmpeg 的差别在颜色转换的底线之内（最大差 3）。

---

### In-loop filters (8.7) 环路滤波

After all CTUs are reconstructed, `hevc_inloop_filter` runs deblocking and then SAO, in the order 8.7 requires. In a video decoder this filtered picture would also be the reference for the next frames, hence "in-loop"; for us it is simply the output.

所有 CTU 重建完成后，`hevc_inloop_filter` 按 8.7 要求的顺序先做去块滤波再做 SAO。在视频解码器中，滤波后的图像也会作为后续帧的参考，所以叫"环路"滤波；对我们来说它就是输出。

#### Deblocking (8.7.2) 去块滤波

Block transforms quantize each block independently, so neighbouring blocks disagree at their border: blocking artefacts. The spec filters edges that lie on an 8x8 grid **and** are a transform or prediction block boundary. Per 4-sample edge segment:

块变换独立地量化每个块，于是相邻块在边界上不一致：块效应。规范对位于 8x8 网格上**并且**是变换块或预测块边界的边进行滤波。对每段 4 个样本的边：

1. Boundary strength bS (8.7.2.4): 2 if either side is intra, 1 for some inter cases, 0 = no filtering. In an all-intra picture every such edge has bS = 2.
2. Thresholds: from the average QP of the two sides, `QpL = (QpQ + QpP + 1) >> 1`, look up β′ with `QpL + (slice_beta_offset_div2 << 1)` and tC′ with `QpL + 2 * (bS - 1) + (slice_tc_offset_div2 << 1)`, then scale both by `1 << (BitDepth - 8)`.
3. Decide on lines 0 and 3 of the segment (8.7.2.5.3): the second differences `|p2 - 2p1 + p0| + |q2 - 2q1 + q0|` measure texture. If their sum is ≥ β the edge is real image content and is left alone. Otherwise choose the **strong** filter (both sides very flat and the step small, modifies 3 samples each side) or the **normal** one (`Δ = (9(q0 - p0) - 3(q1 - p1) + 8) >> 4`, applied only if `|Δ| < 10 tC`, clipped to ±tC, modifies 1 or 2 samples each side).
4. Chroma (8.7.2.5.5): only bS = 2 edges, on an 8-sample grid in chroma units, with `Δ = Clip3(-tC, tC, ((((q0 - p0) << 2) + p1 - q1 + 4) >> 3))` on p0/q0 only.

1. 边界强度 bS（8.7.2.4）：任一侧是帧内则为 2，某些帧间情况为 1，0 表示不滤波。在全帧内图像中，这样的边全都是 bS = 2。
2. 阈值：由两侧的平均 QP `QpL = (QpQ + QpP + 1) >> 1`，用 `QpL + (slice_beta_offset_div2 << 1)` 查 β′，用 `QpL + 2 * (bS - 1) + (slice_tc_offset_div2 << 1)` 查 tC′，再都乘以 `1 << (BitDepth - 8)`。
3. 用这一段的第 0 行和第 3 行做判决（8.7.2.5.3）：二阶差分 `|p2 - 2p1 + p0| + |q2 - 2q1 + q0|` 衡量纹理。若其和 ≥ β，说明这条边是真实的图像内容，不动它。否则选择**强**滤波（两侧都非常平坦且台阶很小，每侧修改 3 个样本）或**普通**滤波（`Δ = (9(q0 - p0) - 3(q1 - p1) + 8) >> 4`，仅当 `|Δ| < 10 tC` 时应用，截断到 ±tC，每侧修改 1 或 2 个样本）。
4. 色度（8.7.2.5.5）：只处理 bS = 2 的边，在以色度样本为单位的 8 样本网格上，只修改 p0/q0：`Δ = Clip3(-tC, tC, ((((q0 - p0) << 2) + p1 - q1 + 4) >> 3))`。

```
 vertical edge, one row:   p3 p2 p1 p0 | q0 q1 q2 q3
                                       ^ block boundary on the 8x8 grid
 strong: p2..q2 change   normal: p1,p0 | q0,q1 change   chroma: p0 | q0 change
```

`deblock_filter` in [coding/hevc_filter.c](https://github.com/junka/ffpic/blob/main/coding/hevc_filter.c) is a **simplified** version, and the README says so (bS is always 2, chroma uses one path). Reading it against the steps above, the differences are larger than that:

[coding/hevc_filter.c](https://github.com/junka/ffpic/blob/main/coding/hevc_filter.c) 里的 `deblock_filter` 是一个**简化**版本，README 里也这样说明了（bS 总是 2，色度只走一条路径）。对照上面的步骤阅读，差异比这还要大：

| Step | H.265 | ffpic `deblock_filter` |
|---|---|---|
| which edges | 8x8 grid ∩ TU/PU boundaries | every 8x8 grid line, even inside a 32x32 TU |
| QP | average of P and Q blocks | slice QP for the whole picture |
| offsets | `div2 << 1`, plus `2 * (bS - 1)` for tC | `div2` added directly, no bS term |
| β/tC scaling | `<< (BitDepth - 8)` | not scaled |
| decision | per 4 lines from lines 0 and 3, strong vs normal | per line, `ap + aq < β` and `\|p0 - q0\| < 2tC` |
| luma filter | strong (3 samples) or normal (1-2 samples) | one custom filter on p1, p0, q0, q1 |
| chroma | 4-tap formula above, chroma 8-sample grid | the luma normal `9, -3` formula, `\|p0 - q0\| < 2tC` check |

The `hevc_tctable` values also differ from the spec's tC′ table (the spec's last entry, Q = 53, is 24). The effect can be measured: on an x265 test picture at QP 40, ffpic's output is *closer* to ffmpeg's with `deblock_filter` skipped (mean error 1.12) than with it (1.18). That is why the test tolerances in `tests/test_hevc.c` are as large as 16. If you want a bit exact decoder, this table is your to-do list.

`hevc_tctable` 的数值也与规范的 tC′ 表不同（规范最后一项 Q = 53 时为 24）。效果可以量化：在一张 QP 40 的 x265 测试图上，跳过 `deblock_filter` 时 ffpic 的输出反而*更接近* ffmpeg（平均误差 1.12），执行它时为 1.18。这就是 `tests/test_hevc.c` 中容差大到 16 的原因。如果你想要一个逐比特精确的解码器，这张表就是你的待办清单。

#### SAO, sample adaptive offset (8.7.3) 样点自适应偏移

Deblocking only touches block borders. SAO corrects the remaining bias *inside* blocks, such as ringing around edges, by adding a small offset per sample, chosen per CTB and per component. Parameters come from `parse_sao` (7.3.8.3, semantics 7.4.9.3): a CTB may copy its left or upper neighbour's parameters (`sao_merge_left_flag`/`sao_merge_up_flag`), otherwise it sends `SaoTypeIdx` (0 off, 1 band, 2 edge) and four offsets.

去块滤波只处理块的边界。SAO 修正块*内部*残留的偏差，比如边缘附近的振铃，方法是给每个样本加一个小偏移，按 CTB、按分量选择。参数来自 `parse_sao`（7.3.8.3，语义见 7.4.9.3）：一个 CTB 可以复制左边或上边邻居的参数（`sao_merge_left_flag`/`sao_merge_up_flag`），否则发送 `SaoTypeIdx`（0 关闭，1 带偏移，2 边缘偏移）和四个偏移值。

**Band offset**: the sample range is cut into 32 equal bands (`bandShift = bitDepth - 5`). Four consecutive bands starting at `sao_band_position` get the four offsets, everything else is untouched. Good for flat areas whose level drifted.

**带偏移**：样本取值范围被等分成 32 个带（`bandShift = bitDepth - 5`）。从 `sao_band_position` 开始的连续四个带分别加上四个偏移，其他不变。适合电平漂移了的平坦区域。

**Edge offset**: each sample is compared with two neighbours along one of four directions, `SaoEoClass`, and classified:

**边缘偏移**：每个样本沿四个方向之一（`SaoEoClass`）与两个邻居比较，然后分类：

```
 class 0 (horizontal)  class 1 (vertical)  class 2 (135 deg)  class 3 (45 deg)
   . . .                 . a .               a . .              . . a
   a c b                 . c .               . c .              . c .
   . . .                 . b .               . . b              b . .

 edgeIdx = 2 + Sign(c - a) + Sign(c - b), then remapped:
   c < a and c < b    -> 1  local minimum        offset >= 0
   c < one, == other  -> 2  concave corner       offset >= 0
   c > one, == other  -> 3  convex corner        offset <= 0
   c > a and c > b    -> 4  local maximum        offset <= 0
   otherwise          -> 0  no change
```

The signs of edge offsets are not transmitted: categories 1 and 2 are always positive, 3 and 4 always negative (7.4.9.3). EO can only *smooth* peaks and valleys, never sharpen them. In the code, `hPosTable`/`vPosTable` are Table 8-13 (the `(a, b)` positions above), and `sao_ctb_modification_process` reads every neighbour from a copy of the deblocked picture (`deblocked`) while writing into `p->pixel`, because 8.7.3 defines SAO on the deblocked samples, not on samples SAO has already changed. Neighbours outside the picture, or across a slice or tile border where filtering across is disabled, switch the sample off.

边缘偏移的符号不传输：类别 1 和 2 总是正的，3 和 4 总是负的（7.4.9.3）。EO 只能*平滑*峰和谷，永远不会锐化它们。代码中 `hPosTable`/`vPosTable` 就是 Table 8-13（上图中 `(a, b)` 的位置），`sao_ctb_modification_process` 从去块后图像的副本（`deblocked`）中读取所有邻居，结果写入 `p->pixel`，因为 8.7.3 规定 SAO 作用于去块后的样本，而不是已经被 SAO 改过的样本。邻居在图像外，或跨越了禁止跨边界滤波的 slice/tile 边界时，该样本不做处理。

---

### Picture output 图像输出

**Cropping.** The coded size is a multiple of the minimum CB (8 or more). The real size is given by the SPS conformance window (7.4.3.2.1), in chroma units, so it is multiplied by `SubWidthC`/`SubHeightC`:

**裁剪。** 编码尺寸是最小 CB（8 或更大）的整数倍。真实尺寸由 SPS 的一致性窗口（7.4.3.2.1）给出，单位是色度样本，所以要乘以 `SubWidthC`/`SubHeightC`：

```c
    int left = sps->SubWidthC * (int)sps->conf_win_left_offset;
    int right = sps->SubWidthC * (int)sps->conf_win_right_offset;
    ...
    *width = (int)sps->pic_width_in_luma_samples - left - right;
```

`hevc_odd.heic` (100x62) exists to test this path. The crop is applied by moving the plane pointers to `(crop_x, crop_y)`, no copy.

`hevc_odd.heic`（100x62）就是为了测试这条路径。裁剪通过把平面指针移到 `(crop_x, crop_y)` 实现，不需要拷贝。

**Bit depth and chroma format.** `cs_yuv_to_bgra` in [utils/colorspace.c](https://github.com/junka/ffpic/blob/main/utils/colorspace.c) takes the three `int16_t` planes, `ss_x`/`ss_y` for 4:2:0 / 4:2:2 / 4:4:4, and separate luma and chroma bit depths. HEIF asks for BGRA64 (16 bits per channel) when `hvcC` says the stream is deeper than 8 bit (`heif_output_bits`), otherwise 8-bit BGRA. 4:0:0 (monochrome, also used for alpha planes) only stretches luma to the output range and writes it into B, G and R.

**位深与色度格式。** [utils/colorspace.c](https://github.com/junka/ffpic/blob/main/utils/colorspace.c) 中的 `cs_yuv_to_bgra` 接收三个 `int16_t` 平面、表示 4:2:0 / 4:2:2 / 4:4:4 的 `ss_x`/`ss_y`，以及各自的亮度、色度位深。当 `hvcC` 表明码流超过 8 比特时，HEIF 请求 BGRA64（每通道 16 比特，见 `heif_output_bits`），否则用 8 比特 BGRA。4:0:0（单色，alpha 平面也用它）只是把亮度拉伸到输出范围，写进 B、G、R。

**YUV to RGB.** The matrix comes from the SPS VUI (`matrix_coeffs`, `video_full_range_flag`), or from the container (HEIF `colr`/`nclx`, BPG `color_space`) through `struct hevc_color_override`; `only_if_missing` makes the container a fallback. For limited range, luma spans 219 and chroma 224 steps (scaled by bit depth) around 16 and 128. With Kr/Kb from the matrix (`yuv_coefficients`: BT.601 by default, 709, 2020, ...):

**YUV 转 RGB。** 矩阵来自 SPS 的 VUI（`matrix_coeffs`、`video_full_range_flag`），或者通过 `struct hevc_color_override` 来自容器（HEIF 的 `colr`/`nclx`，BPG 的 `color_space`）；`only_if_missing` 表示容器信息只作为后备。有限范围时亮度在 16 附近跨 219 级、色度在 128 附近跨 224 级（按位深缩放）。Kr/Kb 由矩阵决定（`yuv_coefficients`：默认 BT.601，以及 709、2020 等）：

```
 R = Y + 2(1-Kr) V
 B = Y + 2(1-Kb) U
 G = Y - 2Kb(1-Kb)/(1-Kr-Kb) U - 2Kr(1-Kr)/(1-Kr-Kb) V      (U, V centred on 0)
```

Chroma is upsampled by repetition (`U[x >> in->ss_x]`), while ffmpeg's swscale interpolates. So even a perfectly decoded 4:2:0 picture differs from ffmpeg's BGRA by about 0.6 on average with a maximum of 3. Remember that floor when you compare.

色度通过重复来上采样（`U[x >> in->ss_x]`），而 ffmpeg 的 swscale 做插值。所以即使 4:2:0 图像解得完全正确，它的 BGRA 与 ffmpeg 相比平均也有约 0.6 的差、最大为 3。比较时要记住这个底线。

**Alpha.** In HEIF, alpha is a separate monochrome HEVC item linked to the colour item by an `auxl` reference, with an `auxC` property whose type URN says "alpha" (`media_aux_is_alpha`). `HEIF_load_one` decodes it with its own `hvcC`, and `heif_apply_alpha` takes its B channel as alpha through `cs_attach_alpha`. A `prem` reference or property means the colour was premultiplied and is divided back. In BPG, `alpha1_flag` means the alpha plane is layer 1 of the same stream; `alpha1` plus `alpha2` means premultiplied, and the division follows libbpg's arithmetic (`CS_UNPREMUL_LIBBPG`) so the numbers match the reference decoder.

**Alpha。** 在 HEIF 中，alpha 是一个单独的单色 HEVC item，通过 `auxl` 引用与彩色 item 关联，并带有 `auxC` 属性，其类型 URN 表示 "alpha"（`media_aux_is_alpha`）。`HEIF_load_one` 用它自己的 `hvcC` 解码，`heif_apply_alpha` 通过 `cs_attach_alpha` 取它的 B 通道作为 alpha。`prem` 引用或属性表示颜色是预乘过的，要除回去。在 BPG 中，`alpha1_flag` 表示 alpha 平面是同一码流的 layer 1；`alpha1` 加 `alpha2` 表示预乘，除法按 libbpg 的算法（`CS_UNPREMUL_LIBBPG`）进行，以便数值与参考解码器一致。

---

### Debugging a decoder 调试解码器

A video decoder fails in two ways. Either it crashes or desynchronizes (a parsing bug: one wrong bin and everything after it is garbage), or it produces a picture that is *almost* right (a reconstruction bug: parsing is fine, some arithmetic is off). The tools are different.

视频解码器的失败有两种。要么崩溃或失步（解析 bug：错一个 bin，之后全是垃圾），要么产生一张*几乎*正确的图像（重建 bug：解析没问题，某处计算有偏差）。两者用的工具不同。

**A reference decoder.** `tests/gen_hevc_samples.py` encodes small pictures with x265 through ffmpeg and stores ffmpeg's own decode as a raw BGRA `.ref` next to each `.heic`; `test_real_samples` in `tests/test_hevc.c` compares every pixel with a per-file tolerance. To isolate a problem, encode your own stream with ffmpeg/x265 and switch tools off with `-x265-params` (`sao=0`, `no-deblock=1`, `tskip=1`, `slices=2`, `wpp=1`, `qp=40` ...; x265 cannot write tiles). With SAO and deblocking off, ffpic should match ffmpeg up to the chroma-upsampling floor above; anything more is a bug in what you left on.

**参考解码器。** `tests/gen_hevc_samples.py` 通过 ffmpeg 用 x265 编码小图，并把 ffmpeg 自己的解码结果存成原始 BGRA 的 `.ref` 放在每个 `.heic` 旁边；`tests/test_hevc.c` 中的 `test_real_samples` 按每个文件的容差逐像素比较。要定位问题，可以用 ffmpeg/x265 编码自己的码流，通过 `-x265-params` 关掉各个工具（`sao=0`、`no-deblock=1`、`tskip=1`、`slices=2`、`wpp=1`、`qp=40` 等；x265 不能生成 tile）。关掉 SAO 和去块后，ffpic 应该和 ffmpeg 一致，只差上面说的色度上采样底线；多出来的就是你开着的那个工具里的 bug。

**Logging.** Every module registers a log type with a default level, `VLOG_REGISTER(hevc, DEBUG)` in `coding/hevc.c` and `VLOG_REGISTER(cabac, INFO)` in `coding/cabac.c`. `VDBG(hevc, ...)` prints only in a Debug build (without `NDEBUG`), where `picinfo` writes everything to `picinfo.log`. The decoder already logs each CTU address, each `split_transform_flag`, cbf, QP, the prediction samples and the reconstructed block. For a CABAC desync, change `VLOG_REGISTER(cabac, INFO)` to `DEBUG` and you get every decision with state, range and value; diff that against a trace from another decoder and the first differing line is your bug.

**日志。** 每个模块注册一个带默认级别的日志类型，`coding/hevc.c` 中是 `VLOG_REGISTER(hevc, DEBUG)`，`coding/cabac.c` 中是 `VLOG_REGISTER(cabac, INFO)`。`VDBG(hevc, ...)` 只在 Debug 构建（没有 `NDEBUG`）中输出，此时 `picinfo` 把所有日志写进 `picinfo.log`。解码器已经记录了每个 CTU 地址、每个 `split_transform_flag`、cbf、QP、预测样本和重建块。遇到 CABAC 失步时，把 `VLOG_REGISTER(cabac, INFO)` 改成 `DEBUG`，就能得到每次判决的 state、range 和 value；与另一个解码器的跟踪结果做 diff，第一处不同就是 bug 所在。

**Test data.** `tests/data/*.heic` cover SAO on/off (`hevc_noise`, `hevc_nosao`), CTB 16, odd sizes, high QP, lossless, 4:0:0, 10/12 bit, alpha and premultiplied alpha. Check what a fixture really contains before trusting its name: `ffmpeg -i f.heic -c copy -bsf:v trace_headers -f null -` prints every header field, and it shows that `hevc_tiles.heic` and `hevc_wpp.heic` have `tiles_enabled_flag = 0` and `entropy_coding_sync_enabled_flag = 0` (x265 has no tiles, and did not signal WPP for that two-CTU-row picture). Tiles are really exercised by `hevc_tiles_real.265`, a raw 16-tile 4096x1714 stream that `test_hevc_tiles_real` checks against an MD5 of ffmpeg's output. `tests/data/*.bpg` cover 4:2:0, 4:4:4, 10 bit and alpha. `tests/fuzz_decode.py` feeds damaged copies of all of them to `picinfo` under the sanitizers.

**测试数据。** `tests/data/*.heic` 覆盖了 SAO 开/关（`hevc_noise`、`hevc_nosao`）、CTB 16、奇数尺寸、高 QP、无损、4:0:0、10/12 比特、alpha 和预乘 alpha。相信样本的名字之前，先看看它到底包含什么：`ffmpeg -i f.heic -c copy -bsf:v trace_headers -f null -` 会打印每个头部字段，从中可以看到 `hevc_tiles.heic` 和 `hevc_wpp.heic` 的 `tiles_enabled_flag = 0`、`entropy_coding_sync_enabled_flag = 0`（x265 不支持 tile，对这张只有两行 CTU 的图也没有启用 WPP）。真正用到 tile 的是 `hevc_tiles_real.265`，一个 4096x1714、16 个 tile 的原始码流，由 `test_hevc_tiles_real` 与 ffmpeg 输出的 MD5 比较。`tests/data/*.bpg` 覆盖 4:2:0、4:4:4、10 比特和 alpha。`tests/fuzz_decode.py` 在 sanitizer 下把它们的损坏副本喂给 `picinfo`。

#### How bugs look in pictures 各种 bug 在图像上的样子

Real fixes from `git log -- coding/hevc*.c`, and what they looked like:

来自 `git log -- coding/hevc*.c` 的真实修复，以及它们当时的样子：

- **A rounding term, spreading** (`b884baf`). The 4x4 DST used `(tmp + (bdShift - 1)) >> bdShift` instead of `(tmp + (1 << (bdShift - 1))) >> bdShift`. Every 4x4 luma block came out about one level too dark, and because the next blocks predict from these pixels, the error accumulated towards the bottom right. Luma mean error against ffmpeg went from 35.6 to 0.05. Lesson: in an intra codec a small bias never stays local.
- **舍入项错误，并且扩散**（`b884baf`）。4x4 DST 用了 `(tmp + (bdShift - 1)) >> bdShift` 而不是 `(tmp + (1 << (bdShift - 1))) >> bdShift`。每个 4x4 亮度块都暗了大约一级，而后续块从这些像素做预测，误差就向右下方累积。与 ffmpeg 相比亮度平均误差从 35.6 降到 0.05。教训：在帧内编码中，一个小偏差永远不会只停留在局部。

- **A copy-paste table** (`291bbb2`). In SAO the neighbour's y offset was read from `hPosTable` instead of `vPosTable`. In the commit's words, "for class 1 the luma sample was compared against itself and, on the top CTB row, the guard that should have skipped the out of picture neighbour let the rec[] read land 32 samples before the plane". The visible result was small: 766 of 16384 pixels off by at most 7. Lesson: SAO bugs are subtle; measure the error, do not eyeball it.
- **复制粘贴的表**（`291bbb2`）。SAO 中邻居的 y 偏移从 `hPosTable` 而不是 `vPosTable` 读取。按提交说明的说法，对于类别 1，亮度样本是在和*它自己*比较；而在最上面一行 CTB，本应跳过图像外邻居的判断失效，`rec[]` 的读取落到了平面之前 32 个样本处。可见的结果很小：16384 个像素中有 766 个最多差 7。教训：SAO 的 bug 很隐蔽，要测量误差而不是用眼睛看。

- **In place vs. from a copy** (`12778ba`). SAO wrote into the picture it was reading from, so later samples were classified against already-offset neighbours; the chroma planes were also filtered with the luma parameters. Mean error dropped from 1.578 to 1.407 on `hevc_noise`. Lesson: when the spec says "the deblocked picture", keep it.
- **原地修改还是从副本读取**（`12778ba`）。SAO 写入的正是它读取的图像，于是后面的样本是根据已经加过偏移的邻居来分类的；色度平面还用了亮度的参数。`hevc_noise` 上的平均误差从 1.578 降到 1.407。教训：规范说"去块后的图像"时，就要保留那份图像。

- **Read the sign twice** (`d5d62d6`). The band offset formula read the sign where it should read `sao_offset_abs`, so every signed band offset collapsed to -1, whatever the encoder sent.
- **符号读了两次**（`d5d62d6`）。带偏移公式在应该读 `sao_offset_abs` 的地方读了符号，于是无论编码器发送什么，所有带符号的带偏移都变成了 -1。

- **QP keyed on the wrong block** (`3a095b2`). 8.6.1 was invoked per transform block. A 64x64 CU with four 32x32 TUs stamped its QP over the neighbouring area, and at the picture edge off the end of the QP map. The QP prediction of the following quantization groups (8.6.1 reads its left and above neighbours) then started from wrong values.
- **QP 用错了块**（`3a095b2`）。8.6.1 按变换块调用。一个含四个 32x32 TU 的 64x64 CU 把它的 QP 写到了相邻区域，在图像边缘还写出了 QP 表的末尾。后续量化组的 QP 预测（8.6.1 读取左边和上边的邻居）于是从错误的值开始。

- **The `#pragma pack(1)` pitfall** (`f0d2f4d`). [coding/hevc.h](https://github.com/junka/ffpic/blob/main/coding/hevc.h) puts its structs inside `#pragma pack(push, 1)`, including `struct trans_tree` with `int16_t TransCoeffLevel[3][64][64]`. With packing 1 that array may start at an odd address, so the `int16_t *` the AVX2 dequantizer received was misaligned, which is undefined behaviour. x86 forgave it, UBSan did not, and `test_fuzz_regress` plus every BPG sample aborted under the sanitizer. The fix reads each coefficient with `memcpy` through a byte pointer; the compiler still emits one 16-bit load. Lesson: run the sanitizers ([Lesson16](Lesson16) has more on SIMD and alignment).
- **`#pragma pack(1)` 陷阱**（`f0d2f4d`）。[coding/hevc.h](https://github.com/junka/ffpic/blob/main/coding/hevc.h) 把它的结构体都放在 `#pragma pack(push, 1)` 里，包括含有 `int16_t TransCoeffLevel[3][64][64]` 的 `struct trans_tree`。按 1 字节打包时这个数组可能从奇数地址开始，于是 AVX2 反量化函数收到的 `int16_t *` 是未对齐的，这是未定义行为。x86 容忍了它，UBSan 没有，`test_fuzz_regress` 和所有 BPG 样本都在 sanitizer 下中止。修复方法是通过字节指针用 `memcpy` 读每个系数；编译器仍然只生成一条 16 位加载指令。教训：要跑 sanitizer（[Lesson16](Lesson16) 中有更多关于 SIMD 和对齐的内容）。

#### Exercises: two bugs that are still there 练习：两个仍然存在的 bug

While writing these lessons, comparing against ffmpeg with x265 streams found two more. Both are good practice; find the line before reading the hint.

在写这几课的时候，用 x265 码流与 ffmpeg 对比又发现了两个。两个都是很好的练习；先自己找到那一行，再看提示。

1. **SAO edge offsets with the wrong sign.** Encode `testsrc2` at QP 32 with `sao=1`. ffpic's error against ffmpeg is *larger* with SAO (mean 0.957, max 24) than with SAO skipped (0.946). Hint: look at how `parse_sao` sets `sao_offset_sign` for `SaoTypeIdx == 2`, and count the braces. With categories 1 and 2 positive as 7.4.9.3 requires, the error falls to 0.812, max 19. Why did no test catch it? The `.ref`-checked HEIF fixtures happen to use only category 3; the samples that hit categories 1 and 2 (BPG, the animations) are checked against hashes of ffpic's own output or only for frame count and timing.
2. **Transform skip without the final shift.** Encode with `tskip=1`: mean error 42, max 255, garbage blocks wherever a 4x4 TB was transform-skipped. Hint: [Lesson14](Lesson14), `scale_and_transform`, and the commented-out "step 3".

1. **SAO 边缘偏移符号错误。** 用 QP 32、`sao=1` 编码 `testsrc2`。ffpic 与 ffmpeg 的误差在开 SAO 时（平均 0.957，最大 24）反而*大于*跳过 SAO 时（0.946）。提示：看 `parse_sao` 在 `SaoTypeIdx == 2` 时怎样设置 `sao_offset_sign`，数一数大括号。按 7.4.9.3 要求让类别 1、2 为正之后，误差降到 0.812，最大 19。为什么没有测试发现它？用 `.ref` 检查的 HEIF 样本恰好只用到了类别 3；用到类别 1、2 的样本（BPG、动画）检查的是 ffpic 自己输出的哈希，或者只检查帧数和时长。
2. **transform skip 缺少最后的移位。** 用 `tskip=1` 编码：平均误差 42，最大 255，凡是 4x4 TB 用了 transform skip 的地方都是乱码块。提示：[Lesson14](Lesson14)，`scale_and_transform`，以及被注释掉的 "step 3"。

The general rule: a test that compares against your own earlier output only proves nothing changed. Compare against an independent decoder, and make the test stream exercise the tool you are testing.

一般规律：与自己以前的输出比较的测试，只能证明什么都没变。要与独立的解码器比较，并且让测试码流真正用到你要测试的那个工具。

---

### Summary 小结

From file to pixels: the container hands NAL units to `parse_nalu_ex`; parameter sets are stored, an IDR slice allocates a picture; the CTU loop decodes in tile-scan order, restarting CABAC at tiles and inheriting contexts in WPP; deblocking and SAO clean up the reconstruction; the conformance window crops it, `cs_yuv_to_bgra` converts it, and an auxiliary picture supplies alpha. The decoder is intra only, one slice per picture, with a simplified deblocking filter, and a reference decoder plus switchable encoder tools is the fastest way to find what is still wrong.

从文件到像素：容器把 NAL 单元交给 `parse_nalu_ex`；参数集被保存，IDR slice 分配一幅图像；CTU 循环按 tile 扫描顺序解码，在 tile 处重启 CABAC，在 WPP 中继承上下文；去块滤波和 SAO 清理重建结果；一致性窗口裁剪，`cs_yuv_to_bgra` 转换颜色，辅助图像提供 alpha。这个解码器只支持帧内，每幅图像一个 slice，去块滤波是简化版；参考解码器加上可开关的编码工具，是找出剩余错误的最快方法。

Next: [Lesson16](Lesson16), simple SIMD acceleration for decoding and performance debugging.

下一课：[Lesson16](Lesson16)，简单的 SIMD 解码加速与性能调试。
