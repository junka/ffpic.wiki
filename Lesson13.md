continued from [Lesson12](Lesson12)

### Lesson13: hevc spec, how to read and how to parse

### Lesson13: HEVC 规范，怎么读，怎么解析

At the end of [Lesson12](Lesson12) the container gave us two things: the parameter set NAL units from `hvcC`, and an item payload of length-prefixed NAL units. This lesson reads ITU-T H.265 (the same text is published as ISO/IEC 23008-2) far enough to parse every header in front of the picture data: NAL unit header, VPS, SPS, PPS and the slice segment header. The picture data itself, the CTUs, starts in [Lesson14](Lesson14).

在 [Lesson12](Lesson12) 结尾，容器给了我们两样东西：来自 `hvcC` 的参数集 NAL 单元，以及由带长度前缀的 NAL 单元组成的 item 负载。本课阅读 ITU-T H.265（同一文本也以 ISO/IEC 23008-2 发布），读到足以解析图像数据之前的所有头部：NAL 单元头、VPS、SPS、PPS 和条带片段头。图像数据本身，也就是 CTU，从 [Lesson14](Lesson14) 开始。

---

### How the spec is organised  规范的组织结构

H.265 is over 700 pages, and you will read perhaps a fifth of it for an intra-only decoder. The map:

H.265 有七百多页，做一个只支持帧内的解码器大概只需要读其中五分之一。地图如下：

| Clause | Content | Read it when |
|---|---|---|
| 3, 4, 5 | definitions, abbreviations, **conventions**: `Ceil`, `Log2`, `Clip3`, `>>`, `x ? y : z` | always keep 5 open |
| 6 | source format, partitioning of pictures into slices/tiles/CTBs, **scan orders** (6.5) | deriving address tables |
| 7.2 | syntax functions and **descriptors** (`u(n)`, `ue(v)`, `more_rbsp_data()`, `byte_aligned()`) | before reading any table |
| 7.3 | **syntax tables**: NAL unit (7.3.1), VPS/SPS/PPS (7.3.2), slice segment header (7.3.6), slice data and CTU (7.3.8) | writing the parser |
| 7.4 | **semantics** of every syntax element: ranges, inferred values, derived variables | validating, deriving |
| 8 | decoding process: intra prediction (8.4), scaling and transform (8.6), in-loop filters (8.7) | [Lesson14](Lesson14), [Lesson15](Lesson15) |
| 9 | parsing process: Exp-Golomb (9.2), CABAC (9.3) | 9.2 now, 9.3 in Lesson14 |
| Annex A | profiles, tiers, levels | checking what a stream needs |
| Annex B | byte stream format (start codes) | raw `.265` files |
| Annex E | VUI (colour description, timing) | colour conversion |
| Annex F-I | multi-layer, scalable, multiview, 3D extensions | mostly skip |

The reading loop is always the same three steps. Find the element in a **7.3 table** (how many bits, under which condition), look it up in **7.4** (legal range, what it means, what to infer when it is absent), and if 7.4 defines a variable from it (written in CamelCase like `CtbSizeY`) find the numbered equation. Syntax elements are lower_case_with_underscores and come from the bitstream; CamelCase variables are computed. Keep that distinction in your head and in your struct field names, as ffpic does.

阅读的循环总是同样的三步。在 **7.3 的语法表**里找到元素（多少位、在什么条件下出现），在 **7.4** 中查它（合法范围、含义、缺省时推断为何值），如果 7.4 由它定义了一个变量（用 CamelCase 写，比如 `CtbSizeY`），就去找那个带编号的公式。语法元素用小写加下划线命名，来自码流；CamelCase 变量是计算出来的。在脑子里和结构体字段名里都保持这种区分，ffpic 就是这样做的。

---

### Descriptors and the bit reader  描述符与比特读取器

Every row of a syntax table ends with a descriptor (H.265 7.2):

语法表的每一行都以一个描述符结尾（H.265 7.2）：

| Descriptor | Meaning | ffpic |
|---|---|---|
| `u(n)` | unsigned integer, n bits, MSB first | `READ_BITS(v, n)`, `READ_BIT(v)` |
| `f(n)` | fixed-pattern bits, e.g. `forbidden_zero_bit` | read and check |
| `ue(v)` | unsigned Exp-Golomb, variable length | `GOL_UE(v)` |
| `se(v)` | signed Exp-Golomb | `GOL_SE(v)` |
| `ae(v)` | CABAC (arithmetic) coded, only in slice data | [Lesson14](Lesson14) |

The reader is `struct bits_vec` in [utils/bitstream.h](https://github.com/junka/ffpic/blob/main/utils/bitstream.h), created with `bits_vec_alloc(rbsp, nrbsp, BITS_MSB)`: MSB-first order, the same one JPEG Huffman used in [Lesson6](Lesson6). With these macros a syntax table becomes code almost line for line. Compare the start of 7.3.2.3.1 "Picture parameter set RBSP syntax" with `hevc_parse_pps` in [coding/hevc_ps.c](https://github.com/junka/ffpic/blob/main/coding/hevc_ps.c):

读取器是 [utils/bitstream.h](https://github.com/junka/ffpic/blob/main/utils/bitstream.h) 中的 `struct bits_vec`，用 `bits_vec_alloc(rbsp, nrbsp, BITS_MSB)` 创建：高位在前，和 [Lesson6](Lesson6) 中 JPEG 哈夫曼用的顺序相同。有了这些宏，语法表几乎可以逐行变成代码。对比 7.3.2.3.1 "Picture parameter set RBSP syntax" 的开头和 [coding/hevc_ps.c](https://github.com/junka/ffpic/blob/main/coding/hevc_ps.c) 中的 `hevc_parse_pps`：

```
pic_parameter_set_rbsp( ) {                         Descriptor
  pps_pic_parameter_set_id                          ue(v)
  pps_seq_parameter_set_id                          ue(v)
  dependent_slice_segments_enabled_flag             u(1)
  output_flag_present_flag                          u(1)
  num_extra_slice_header_bits                       u(3)
  ...
  cu_qp_delta_enabled_flag                          u(1)
  if( cu_qp_delta_enabled_flag )
    diff_cu_qp_delta_depth                          ue(v)
```

```c
    pps->pps_pic_parameter_set_id = GOL_UE(v);
    pps->pps_seq_parameter_set_id = GOL_UE(v);
    ...
    pps->dependent_slice_segments_enabled_flag = READ_BIT(v);
    pps->output_flag_present_flag = READ_BIT(v);
    pps->num_extra_slice_header_bits = READ_BITS(v, 3);
    ...
    pps->cu_qp_delta_enabled_flag = READ_BIT(v);
    if (pps->cu_qp_delta_enabled_flag) {
        pps->diff_cu_qp_delta_depth = GOL_UE(v);
    }
```

Keeping the spec's names exactly is not pedantry: when a picture comes out wrong you will grep the spec for the field name, and you want the same grep to hit the code.

严格沿用规范的命名不是吹毛求疵：当图像解错时，你会拿字段名去搜规范，你希望同样的搜索也能命中代码。

#### Exp-Golomb  指数哥伦布码

Values with a wide range but usually small (ids, sizes, deltas) are coded as 0-th order Exp-Golomb (H.265 9.2): `N` leading zeros, a `1`, then `N` info bits; the value is `2^N - 1 + info`.

取值范围大但通常很小的值（id、尺寸、差值）用 0 阶指数哥伦布码编码（H.265 9.2）：`N` 个前导零，一个 `1`，然后 `N` 个信息位；值为 `2^N - 1 + info`。

```
bits        codeNum   se(v)
1             0         0
010           1        +1
011           2        -1
00100         3        +2
00101         4        -2
0001000       7        +4
```

For `se(v)` (9.2.2), odd codeNums are positive: `k -> (-1)^(k+1) * Ceil(k / 2)`. [coding/golomb.c](https://github.com/junka/ffpic/blob/main/coding/golomb.c) implements the general k-th order form; `GOL_UE(v)` is `golomb_decode_unsigned_value(v, 0)`:

对 `se(v)`（9.2.2），奇数 codeNum 为正：`k -> (-1)^(k+1) * Ceil(k / 2)`。[coding/golomb.c](https://github.com/junka/ffpic/blob/main/coding/golomb.c) 实现了一般的 k 阶形式；`GOL_UE(v)` 就是 `golomb_decode_unsigned_value(v, 0)`：

```c
    /* count leading zero bits */
    while (bit == 0 && zero_count < 32) {
        bit = READ_BIT(v);
        zero_count ++;
    }
    bit_count = zero_count + kexp;
    if (kexp < 0 || kexp >= 32 || bit_count >= 32) {
        VERR(golomb, "exp-golomb code width exceeds 32 bits");
        return UINT32_MAX;
    }
    code = (uint32_t)(((uint64_t)1 << bit_count) - ((uint64_t)1 << kexp)
        + (uint32_t)READ_BITS(v, bit_count));
```

Note the guard: a run of 32 or more zeros (common in damaged data, or past the end of a NAL) cannot be a valid code; it returns `UINT32_MAX`, which then fails the range check of whatever element was being read. This is why every `ue(v)` that indexes a table must be range-checked, as we will see.

注意这个保护：32 个或更多连续的零（在损坏数据中或越过 NAL 末尾时很常见）不可能是合法码字；函数返回 `UINT32_MAX`，随后在被读取元素的范围检查中失败。这就是为什么每个用来索引表的 `ue(v)` 都必须做范围检查，后面会看到。

---

### From bytes to NAL units  从字节到 NAL 单元

An HEVC stream is a sequence of NAL units (Network Abstraction Layer). There are two ways to delimit them:

HEVC 码流是 NAL 单元（网络抽象层单元）的序列。有两种方式来分隔它们：

```
Annex B byte stream (.265, BPG):
  00 00 00 01 | NAL | 00 00 01 | NAL | 00 00 01 | NAL ...
  start code prefix 0x000001 (optionally preceded by zero_byte)

ISO/IEC 14496-15 (HEIF item, MP4 sample):
  [len, lengthSizeMinusOne+1 bytes] | NAL | [len] | NAL ...
  parameter sets live in hvcC, not in the sample
```

HEIF uses the second form, and `decode_hvc1` in [format/heif.c](https://github.com/junka/ffpic/blob/main/format/heif.c) is the whole demuxer: read a big-endian length, check it does not run past the item, hand the NAL to `parse_nalu_ex`. Other parts of ffpic convert between the two forms: [format/bpg.c](https://github.com/junka/ffpic/blob/main/format/bpg.c) prepends a start code to BPG's HEVC data and splits on 3- or 4-byte start codes, and `split_annexb` in [format/heif_write.c](https://github.com/junka/ffpic/blob/main/format/heif_write.c) turns an Annex B stream into length-prefixed NALs (dropping the `trailing_zero_8bits` that belong to the next start code).

HEIF 使用第二种形式，[format/heif.c](https://github.com/junka/ffpic/blob/main/format/heif.c) 中的 `decode_hvc1` 就是全部的解复用器：读一个大端长度，检查它没有超出 item，把 NAL 交给 `parse_nalu_ex`。ffpic 的其他部分负责两种形式之间的转换：[format/bpg.c](https://github.com/junka/ffpic/blob/main/format/bpg.c) 给 BPG 的 HEVC 数据前面补上起始码，再按 3 或 4 字节起始码切分；[format/heif_write.c](https://github.com/junka/ffpic/blob/main/format/heif_write.c) 中的 `split_annexb` 把 Annex B 码流转换成带长度前缀的 NAL（并去掉属于下一个起始码的 `trailing_zero_8bits`）。

#### Emulation prevention  防竞争字节

If the payload itself contained `00 00 01`, an Annex B parser would see a false start code. So the encoder inserts an `emulation_prevention_three_byte` (0x03) whenever two zero bytes would be followed by a byte `<= 03` (H.265 7.3.1.1, 7.4.2). The decoder removes every `03` that follows `00 00`, turning the NAL payload into the **RBSP** (raw byte sequence payload) that the syntax tables actually describe. This happens in both container forms, because the NAL unit itself is defined with emulation prevention. From `parse_nalu_ex` in [coding/hevc.c](https://github.com/junka/ffpic/blob/main/coding/hevc.c):

如果负载本身包含 `00 00 01`，Annex B 解析器就会看到一个假的起始码。所以编码器在两个零字节后面将要出现 `<= 03` 的字节时，插入一个 `emulation_prevention_three_byte`（0x03）（H.265 7.3.1.1、7.4.2）。解码器删除每个跟在 `00 00` 后的 `03`，把 NAL 负载还原成语法表真正描述的 **RBSP**（原始字节序列负载）。两种容器形式都要做这一步，因为防竞争是 NAL 单元本身定义的一部分。摘自 [coding/hevc.c](https://github.com/junka/ffpic/blob/main/coding/hevc.c) 的 `parse_nalu_ex`：

```c
    // See 7.3.1.1
    for (int l = 2; l < len; l ++) {
        if ((l + 2 < len) && ((p[0]<<16| p[1]<<8| p[2]) == 0x3)) {
            rbsp[nrbsp++] = p[0];
            rbsp[nrbsp++] = p[1];
            l += 2;
            /* skip third byte */
            ...
            p += 3;
        } else {
            rbsp[nrbsp++] = *p;
            p++;
        }
    }
```

A real SPS from `tests/data/hevc_gradient.heic` shows why you cannot skip this. Its profile_tier_level contains long runs of zero flags, so the encoder had to break them:

来自 `tests/data/hevc_gradient.heic` 的一个真实 SPS 说明了为什么不能省略这一步。它的 profile_tier_level 里有很长的零标志序列，编码器必须把它们打断：

```
NAL : 42 01 01 04 08 00 00 03 00 9f a8 00 00 03 00 00 1e a0 30 81 85 ...
RBSP:       01 04 08 00 00    00 9f a8 00 00    00 00 1e a0 30 81 85 ...
```

Forget to remove the two `03`s and every field after them is shifted by 8 or 16 bits. One subtlety: slice headers signal `entry_point_offset` (byte positions of tiles / WPP rows) counted in the *original* NAL bytes, including the `03`s. That is why `parse_nalu_ex` also records a `skip_count` per raw byte for slice NALs, so the slice data reader can map entry points back into the RBSP.

忘了去掉这两个 `03`，后面的每个字段都会错位 8 或 16 位。一个细节：条带头中的 `entry_point_offset`（tile / WPP 行的字节位置）是按*原始* NAL 字节计数的，包含那些 `03`。所以 `parse_nalu_ex` 还会为条带 NAL 的每个原始字节记录一个 `skip_count`，让条带数据读取器能把入口点映射回 RBSP。

#### The NAL unit header  NAL 单元头

Every NAL starts with two bytes (7.3.1.2):

每个 NAL 都以两个字节开头（7.3.1.2）：

```
 byte 0                          byte 1
+---+-------------+------------+------------------+---------+
| F | nal_unit_type (6) | nuh_layer_id (6)        | tid+1 (3)|
+---+-------------+------------+------------------+---------+
 F = forbidden_zero_bit, must be 0

 42 01 = 0 100001 000000 001  -> type 33 (SPS_NUT), layer 0, TemporalId 0
```

```c
    h.forbidden_zero_bit = (data[0] & 0x80) >> 7;
    h.nal_unit_type = (data[0] & 0x7E) >> 1;
    h.nuh_layer_id = (((data[0] & 1) << 5) | ((data[1] & 0xF8) >> 3));
    h.nuh_temporal_id = (data[1] & 0x7) - 1;
```

Table 7-1 lists the types. For a still picture the interesting ones are 19/20 (`IDR_W_RADL`, `IDR_N_LP`: an intra picture that starts a new sequence), 32/33/34 (`VPS_NUT`, `SPS_NUT`, `PPS_NUT`) and 39/40 (SEI). `parse_nalu_ex` switches on the type: parameter sets are parsed and stored in `struct hevc_param_set` (slots `vps[16]`, `sps[16]`, `pps[64]`, replacing any older set with the same id), SEI is parsed and discarded, IDR slices are decoded. Any other VCL type (1..31, e.g. TRAIL, CRA) returns `-ENOTSUP`, because those pictures may need reference pictures this decoder does not keep (README: HEVC is intra only, P/B slices are never entered).

表 7-1 列出了所有类型。对静态图像来说，有意义的是 19/20（`IDR_W_RADL`、`IDR_N_LP`：开始新序列的帧内图像）、32/33/34（`VPS_NUT`、`SPS_NUT`、`PPS_NUT`）和 39/40（SEI）。`parse_nalu_ex` 按类型分派：参数集被解析后存入 `struct hevc_param_set`（槽位 `vps[16]`、`sps[16]`、`pps[64]`，同 id 的旧参数集会被替换），SEI 解析后丢弃，IDR 条带被解码。其他 VCL 类型（1..31，如 TRAIL、CRA）返回 `-ENOTSUP`，因为这些图像可能需要本解码器不保存的参考图像（README：HEVC 只支持帧内，从不进入 P/B 条带）。

---

### Parameter sets  参数集

Why three? They change at different rates. The **VPS** (7.3.2.1) describes layers and sub-layers of the whole stream; the **SPS** (7.3.2.2) one coded video sequence: picture size, chroma format, bit depth, CTB and transform block sizes, tools enabled; the **PPS** (7.3.2.3) things that may change per picture: initial QP, tiles, deblocking defaults. A slice names its PPS, the PPS names its SPS, the SPS names its VPS:

为什么要三个？因为它们变化的频率不同。**VPS**（7.3.2.1）描述整个码流的层和子层；**SPS**（7.3.2.2）描述一个编码视频序列：图像尺寸、色度格式、位深、CTB 与变换块大小、启用了哪些工具；**PPS**（7.3.2.3）描述可能逐图像变化的内容：初始 QP、tile、去块滤波默认值。条带指向它的 PPS，PPS 指向它的 SPS，SPS 指向它的 VPS：

```
slice_pic_parameter_set_id --> pps[ ]  pps_seq_parameter_set_id --> sps[ ]  sps_video_parameter_set_id --> vps[ ]
         ue(v), 0..63                    ue(v), 0..15                         u(4), 0..15
```

#### Worked example: a whole PPS  完整示例：一个 PPS

The PPS of the same sample is seven bytes, `44 01 c1 72 b0 22 40`. The header `44 01` gives type 34. Following 7.3.2.3.1 bit by bit through the RBSP `c1 72 b0 22 40`:

同一个样本的 PPS 只有七个字节：`44 01 c1 72 b0 22 40`。头部 `44 01` 给出类型 34。按照 7.3.2.3.1 对 RBSP `c1 72 b0 22 40` 逐位解析：

```
c1 = 1 1 0 0 000 1
     | | | |  |  sign_data_hiding_enabled_flag = 1
     | | | |  num_extra_slice_header_bits     = 0   u(3)
     | | | output_flag_present_flag           = 0
     | | dependent_slice_segments_enabled    = 0
     | pps_seq_parameter_set_id "1"           = 0   ue(v)
     pps_pic_parameter_set_id "1"            = 0   ue(v)
72 = 0 1 1 1 0 0 1 0
     cabac_init_present_flag 0, num_ref_idx_l0/l1_default_active_minus1 "1","1" = 0,0,
     init_qp_minus26 se "1" = 0, constrained_intra_pred 0, transform_skip 0,
     cu_qp_delta_enabled_flag 1, then diff_cu_qp_delta_depth starts: "0"
b0 = 1 0 1 1 0 0 0 0
     ..."1 0" -> "010" = 1 (diff_cu_qp_delta_depth), cb/cr_qp_offset "1","1" = 0,0,
     slice_chroma_qp_offsets_present 0, weighted_pred 0, weighted_bipred 0, transquant_bypass 0
22 = 0 0 1 0 0 0 1 0
     tiles_enabled 0, entropy_coding_sync 0, loop_filter_across_slices 1,
     deblocking_filter_control_present 0, scaling_list_data_present 0,
     lists_modification_present 0, log2_parallel_merge_level_minus2 "1" = 0,
     slice_segment_header_extension_present 0
40 = 0 1 0 0 0 0 0 0
     pps_extension_present_flag 0, rbsp_stop_one_bit 1, alignment zeros
```

Landing exactly on the `rbsp_stop_one_bit` (7.3.2.11) is the best check that you read the table right. Do this once by hand with a hex dump next to the spec, and the rest of the parameter sets stop being scary. The SPS reads the same way; its `pic_width_in_luma_samples` here is the 13-bit code `0000001100001`: six zeros, a one, then `100001` = 33, so `2^6 - 1 + 33 = 96`.

恰好落在 `rbsp_stop_one_bit`（7.3.2.11）上，是检验你读对了语法表的最好方法。对着规范和十六进制转储手工做一遍，其余的参数集就不再可怕了。SPS 也是同样的读法；这里它的 `pic_width_in_luma_samples` 是 13 位的码字 `0000001100001`：六个零，一个一，然后 `100001` = 33，所以 `2^6 - 1 + 33 = 96`。

#### Validate before you index  先校验，再索引

The ids are used as array indices, so 7.4 semantics turn into bounds checks. An `u(4)` id cannot exceed 15 by construction, but an `ue(v)` can be anything up to `UINT32_MAX`:

id 会被用作数组下标，所以 7.4 的语义要变成边界检查。`u(4)` 的 id 天生不会超过 15，但 `ue(v)` 可以是直到 `UINT32_MAX` 的任何值：

```c
    /* 7.4.3.3.1: ids 0..63 and 0..15, the sizes of hps->pps[] / sps[] */
    if (pps->pps_pic_parameter_set_id > 63 || pps->pps_seq_parameter_set_id > 15) {
        ...
        return NULL;
    }
```

`hevc_parse_sps` checks `sps_seq_parameter_set_id > 15` (7.4.3.2.1) the same way, and then the limits that every later table is sized by: CTB size 16..64 (`CtbLog2SizeY` 4..6), minimum transform block smaller than the minimum coding block, maximum transform block at most 32 and at most the CTB, bit depths up to 16, and a picture size that is a whole number of minimum CBs. `hevc_parse_pps` refuses more than 1024 tile columns or rows; `hevc_pps_tiles_fit` later checks the tiles really fit the picture's CTBs. The VPS bounds `vps_max_layer_id` and `vps_num_layer_sets_minus1`, and its multi-layer and 3D extensions (Annex F, I) are not parsed at all: a single-layer decoder may ignore them (7.4.3.1).

`hevc_parse_sps` 用同样的方式检查 `sps_seq_parameter_set_id > 15`（7.4.3.2.1），然后检查后续所有表的大小所依赖的限制：CTB 大小 16..64（`CtbLog2SizeY` 4..6），最小变换块小于最小编码块，最大变换块不超过 32 且不超过 CTB，位深最多 16，图像尺寸是最小 CB 的整数倍。`hevc_parse_pps` 拒绝超过 1024 的 tile 列数或行数；之后 `hevc_pps_tiles_fit` 再检查 tile 是否真的能放进图像的 CTB。VPS 限制了 `vps_max_layer_id` 和 `vps_num_layer_sets_minus1`，而它的多层和 3D 扩展（附录 F、I）根本不解析：单层解码器可以忽略它们（7.4.3.1）。

These were not written from the spec in one go. Most were found by the fuzzer and kept in `tests/data/fuzz/`: `heif_pps_id_out_of_range.heic`, `heif_vps_hrd_count.heic`, `bpg_pps_tile_count.bpg`, `bpg_vps_max_layer_id_63.bpg`, `bpg_vps_layer_list_64.bpg`, `bpg_st_rps_too_many_pics.bpg`, `bpg_qp_delta_depth.bpg`. Each is one missing sentence of 7.4 turned into a crash, an out-of-bounds access or a hang.

这些检查并不是一次性照着规范写出来的。大多数是模糊测试发现的，保存在 `tests/data/fuzz/` 中：`heif_pps_id_out_of_range.heic`、`heif_vps_hrd_count.heic`、`bpg_pps_tile_count.bpg`、`bpg_vps_max_layer_id_63.bpg`、`bpg_vps_layer_list_64.bpg`、`bpg_st_rps_too_many_pics.bpg`、`bpg_qp_delta_depth.bpg`。每一个都是 7.4 中漏掉的一句话变成了一次崩溃、越界访问或卡死。

---

### Derived variables  派生变量

The syntax gives logarithms and "minus" values; the decoding process uses derived variables. `hevc_calc_sps_params` computes them, each tagged with its equation number (condensed below; the numbers are the code's own `//see 7-xx` comments and follow the edition it was written against, so check yours):

语法给出的是对数和"minus"值，解码过程使用的是派生变量。`hevc_calc_sps_params` 负责计算，每个都标注了公式编号（下面是压缩后的摘录；编号取自代码自己的 `//see 7-xx` 注释，对应代码所依据的版本，请核对你手上的版本）：

```c
    sps->MinCbLog2SizeY = sps->log2_min_luma_coding_block_size_minus3 + 3;          // 7-10
    sps->CtbLog2SizeY = sps->MinCbLog2SizeY + sps->log2_diff_max_min_luma_coding_block_size; // 7-11
    sps->CtbSizeY = 1 << sps->CtbLog2SizeY;                                          // 7-13
    sps->PicWidthInCtbsY = divceil(sps->pic_width_in_luma_samples, sps->CtbSizeY);    // 7-15
    sps->PicHeightInCtbsY = divceil(sps->pic_height_in_luma_samples, sps->CtbSizeY);  // 7-17
    sps->PicSizeInCtbsY = sps->PicWidthInCtbsY * sps->PicHeightInCtbsY;              // 7-19
```

plus `SubWidthC`/`SubHeightC` from Table 6-1 (4:2:0 is 2,2), `MinTbLog2SizeY`, `MaxTbLog2SizeY` and `ChromaArrayType`.

还有来自表 6-1 的 `SubWidthC`/`SubHeightC`（4:2:0 为 2,2）、`MinTbLog2SizeY`、`MaxTbLog2SizeY` 和 `ChromaArrayType`。

`hevc_calc_pps_params` builds the address tables of clause 6.5, which [Lesson14](Lesson14) leans on constantly. CTBs are coded in **tile scan** order, but stored in **raster** order. With tiles, the two differ; `CtbAddrRsToTs` (6-7) and `CtbAddrTsToRs` (6-8) convert between them, and `TileId` (6-9) says which tile a CTB belongs to. A 6x2 CTB picture with two uniform tile columns:

`hevc_calc_pps_params` 建立第 6.5 节的地址表，Lesson14 会不断用到它们。CTB 按 **tile 扫描**顺序编码，但按**光栅**顺序存放。有 tile 时两者不同；`CtbAddrRsToTs`（6-7）和 `CtbAddrTsToRs`（6-8）在它们之间转换，`TileId`（6-9）表示 CTB 属于哪个 tile。一个 6x2 CTB、两个均匀 tile 列的图像：

```
raster address (CtbAddrRs)      tile scan address (CtbAddrRsToTs[rs])
  0  1  2 |  3  4  5              0  1  2 |  6  7  8
  6  7  8 |  9 10 11              3  4  5 |  9 10 11
     tile 0    tile 1
```

Inside a CTB, blocks are visited in **z-scan** order. `MinTbAddrZs[x][y]` (6.5.2, 6-10) gives the z-order address of every minimum transform block in the picture, which is how the decoder later answers "is the neighbour to the left already decoded?" for intra prediction. For a 16x16 CTB with 4x4 minimum blocks, the inner part interleaves the bits of x and y:

在一个 CTB 内部，块按 **z 扫描**顺序访问。`MinTbAddrZs[x][y]`（6.5.2，6-10）给出图像中每个最小变换块的 z 序地址，解码器之后就靠它回答帧内预测时"左边的邻居是否已经解码"的问题。对于 16x16 的 CTB 和 4x4 的最小块，内部部分就是把 x 和 y 的比特交错：

```
 0  1  4  5          p += (m & x ? m*m : 0) + (m & y ? 2*m*m : 0)
 2  3  6  7          for m = 1, 2, ... ; then add CtbAddrRsToTs[ctb] << 2*(CtbLog2SizeY - MinTbLog2SizeY)
 8  9 12 13
10 11 14 15
```

Both functions are called from the slice header, after the PPS is known, because only then do we know which SPS and PPS are active. README notes that these tables are exercised by `tests/test_tile_map.c` and a real multi-tile x265 stream, `tests/data/hevc_tiles_real.265`.

这两个函数都在条带头中、确定 PPS 之后调用，因为只有那时才知道哪个 SPS 和 PPS 是活动的。README 提到这些表由 `tests/test_tile_map.c` 和一个真实的 x265 多 tile 码流 `tests/data/hevc_tiles_real.265` 测试。

---

### The slice segment header  条带片段头

The last header before picture data is the slice segment header (7.3.6.1), parsed by `parse_slice_segment_header` in hevc.c. It is the longest table so far, but for an intra-only decoder most of it is behind conditions that are false. Its comment says `//see I.7.3.6.1`: ffpic follows the Annex I version of the table, a superset that also covers the multi-layer and 3D branches, which is why you see `vps->vps_ext` and `DepthFlag` in it. The path an IDR slice takes:

图像数据之前的最后一个头是条带片段头（7.3.6.1），由 hevc.c 中的 `parse_slice_segment_header` 解析。这是到目前为止最长的表，但对只支持帧内的解码器，大部分都在为假的条件之后。它的注释写着 `//see I.7.3.6.1`：ffpic 按照附录 I 版本的语法表实现，这是一个也覆盖多层和 3D 分支的超集，所以你会在里面看到 `vps->vps_ext` 和 `DepthFlag`。一个 IDR 条带走过的路径：

```
first_slice_segment_in_pic_flag          u(1)
no_output_of_prior_pics_flag             u(1)   IRAP types 16..23 only
slice_pic_parameter_set_id               ue(v)  -> check <= 63, look up pps -> sps -> vps
   hevc_calc_sps_params, hevc_pps_tiles_fit, hevc_calc_pps_params
dependent_slice_segment_flag, slice_segment_address   (not the first slice)
slice_reserved_flag[num_extra_slice_header_bits]      skipped
slice_type                               ue(v)  must be 2 (I), else refused
pic_output_flag, colour_plane_id         if signalled
  (POC lsb, reference picture sets: only for non-IDR)
slice_sao_luma_flag, slice_sao_chroma_flag            if SAO enabled
  (ref idx, weighted prediction, merge candidates: only for P/B)
slice_qp_delta                           se(v)  SliceQpY = 26 + init_qp_minus26 + slice_qp_delta
slice_cb_qp_offset, slice_cr_qp_offset   se(v)  if signalled
deblocking overrides, slice_loop_filter_across_slices_enabled_flag
num_entry_point_offsets, entry_point_offset_minus1[]  if tiles or WPP
slice_segment_header_extension
byte_alignment()
```

The most recent fuzz fix in ffpic is in the third line. `slice_pic_parameter_set_id` is a `ue(v)` read straight from the slice and was used to index `hps->pps[64]` without a check; a BPG file from the scheduled fuzz run named a PPS id past the table, a stack buffer overflow. The fix (commit `db53eb9`, input `tests/data/fuzz/bpg_slice_pps_id_out_of_range.bpg`) is exactly the sentence from 7.4.7.1:

ffpic 最近的一个模糊测试修复就在第三行。`slice_pic_parameter_set_id` 是直接从条带读出的 `ue(v)`，之前未经检查就用来索引 `hps->pps[64]`；定时模糊测试产生的一个 BPG 文件给出了超出表范围的 PPS id，造成栈缓冲区溢出。修复（提交 `db53eb9`，输入文件 `tests/data/fuzz/bpg_slice_pps_id_out_of_range.bpg`）正是 7.4.7.1 中的那句话：

```c
    slice->slice_pic_parameter_set_id = GOL_UE(v);
    /* 7.4.7.1: in the range 0..63, and it indexes hps->pps[64] */
    if (slice->slice_pic_parameter_set_id > 63) {
        VERR(hevc, "slice pps id %u out of range", slice->slice_pic_parameter_set_id);
        hevc_free_slice_segment_header(slice);
        return NULL;
    }

    struct pps *pps = hps->pps[slice->slice_pic_parameter_set_id];
    if (!pps) {
        VERR(hevc, "no pps for slice %d", slice->slice_pic_parameter_set_id);
        ...
```

Two different failures are handled here: an id out of range is a broken stream, and an id in range whose slot is empty is a missing parameter set (for example when `read_hvcc_box` could not parse one; it leaves the slot empty on purpose so that this lookup fails cleanly). The same check is repeated down the chain for the SPS and VPS. Likewise `slice_segment_address` is checked against `PicSizeInCtbsY` and `diff_cu_qp_delta_depth` against the CTB depth before they are used.

这里处理了两种不同的失败：id 超出范围是码流损坏；id 在范围内但槽位为空是缺少参数集（比如 `read_hvcc_box` 解析某个参数集失败时，会特意让槽位保持为空，以便这里的查找干净地失败）。同样的检查沿着链条对 SPS 和 VPS 重复一遍。同理，`slice_segment_address` 在使用前要和 `PicSizeInCtbsY` 比较，`diff_cu_qp_delta_depth` 要和 CTB 深度比较。

After `byte_alignment()` the header is done. `parse_slice_segment_layer` allocates the picture planes and per-block tables sized from the derived variables above, and calls `parse_slice_segment_data`: from here on every element is `ae(v)`, decoded by CABAC.

`byte_alignment()` 之后条带头就结束了。`parse_slice_segment_layer` 按上面的派生变量分配图像平面和各种按块的表，然后调用 `parse_slice_segment_data`：从这里开始，每个元素都是 `ae(v)`，由 CABAC 解码。

---

### Summary  小结

- Read H.265 as 7.3 (syntax) -> 7.4 (semantics) -> numbered equations; keep clause 5 open.
- Strip emulation prevention bytes to get the RBSP, whatever the container.
- Parse the 2-byte NAL header, dispatch on `nal_unit_type`, store parameter sets by id.
- Every `ue(v)` that becomes an index or a size gets the range from 7.4 as a check.
- Derived variables and address tables are computed once the slice names its PPS.

- 按 7.3（语法）-> 7.4（语义）-> 编号公式的顺序读 H.265；第 5 节常备手边。
- 无论什么容器，都先去掉防竞争字节得到 RBSP。
- 解析 2 字节 NAL 头，按 `nal_unit_type` 分派，按 id 保存参数集。
- 每个会变成下标或尺寸的 `ue(v)`，都要用 7.4 中的范围做检查。
- 当条带指定了 PPS 后，计算派生变量和地址表。

We have a bit reader positioned at the first bit of slice data, a fully parsed SPS/PPS, and the CTB address tables. Next we start the arithmetic decoder and walk the coding quadtree, one CTU at a time.

我们现在有一个停在条带数据第一个比特上的比特读取器、完整解析的 SPS/PPS，以及 CTB 地址表。下一步，我们启动算术解码器，一次一个 CTU 地遍历编码四叉树。

Next: [Lesson14](Lesson14)

下一课：[Lesson14](Lesson14)
