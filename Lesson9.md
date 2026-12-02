continued from [Lesson8](Lesson8) (and the JPEG lessons [Lesson6](Lesson6), [Lesson7](Lesson7))

接上一课 [Lesson8](Lesson8)（以及 JPEG 的两课 [Lesson6](Lesson6)、[Lesson7](Lesson7)）

### Lesson9: WebP spec, parse the format 解析 WebP 格式

REF
- [RFC 9649 WebP Image Format](https://www.rfc-editor.org/rfc/rfc9649.html), §2 is the container, §3 the lossless (VP8L) bitstream
- [RFC 6386 VP8 Data Format and Decoding Guide](https://www.rfc-editor.org/rfc/rfc6386.html), the lossy (VP8) bitstream
- code: [format/webp.c](https://github.com/junka/ffpic/blob/main/format/webp.c), [format/webp.h](https://github.com/junka/ffpic/blob/main/format/webp.h)

WebP is what Google built after asking "what if a still image were just one key frame of a video?". The lossy part is a single intra frame of the VP8 video codec, the lossless part (VP8L) is a completely separate codec, and both live in a RIFF container. So a WebP file is two layers: a container that we parse in this lesson, and a codec payload that we decode in [Lesson10](Lesson10) and [Lesson11](Lesson11).

WebP 是 Google 提出的一个想法：如果一张静态图片就是视频里的一个关键帧会怎样？它的有损部分就是 VP8 视频编码里的一个帧内（intra）帧，无损部分（VP8L）则是一个完全独立的编码，两者都装在 RIFF 容器里。所以 WebP 文件有两层：本课要解析的容器，以及 [Lesson10](Lesson10) 和 [Lesson11](Lesson11) 要解码的编码数据。

Compared with JPEG in [Lesson6](Lesson6), the container is much simpler: no `0xFF` markers, no byte stuffing, every piece of data is a chunk that tells you its own length up front.

和 [Lesson6](Lesson6) 的 JPEG 相比，这个容器要简单得多：没有 `0xFF` 标记，没有字节填充，每块数据都是一个 chunk，开头就告诉你它自己的长度。

---
### RIFF, the container RIFF 容器

RIFF (Resource Interchange File Format) is the same container as `.wav` and `.avi`. Everything is little-endian. See RFC 9649 §2.3 and §2.4.

RIFF（资源交换文件格式）和 `.wav`、`.avi` 用的是同一种容器。所有数值都是小端序。参见 RFC 9649 §2.3 和 §2.4。

```
offset  size  content
0       4     'R' 'I' 'F' 'F'
4       4     file size - 8      (uint32 little-endian)
8       4     'W' 'E' 'B' 'P'
12      ...   chunks

each chunk:
        4     FourCC, e.g. 'V' 'P' '8' ' '   (note the space!)
        4     payload size, not counting these 8 bytes
        n     payload
        0/1   one padding byte if n is odd
```

A chunk is a TLV, just like a JPEG marker segment, but the tag is four ASCII letters and the length is 32 bits. The padding byte is the classic trap: the size field says 13, but the next chunk starts 14 bytes later.

一个 chunk 就是一个 TLV，和 JPEG 的标记段一样，只不过标签是四个 ASCII 字母，长度是 32 位。填充字节是一个经典陷阱：size 字段写的是 13，但下一个 chunk 在 14 个字节之后才开始。

ffpic compares FourCCs as one `uint32_t`, built from the four characters in little-endian order, so it can test a chunk with a single integer compare:

ffpic 把 FourCC 当成一个 `uint32_t` 来比较，用四个字符按小端序拼出来，这样一个整数比较就能判断 chunk 类型：

```c
#define CHUNCK_HEADER(c) (uint32_t)(c[3]<<24|c[2]<<16|c[1]<<8|c[0])
#define READ_UINT24(a)  (a[2]<<16 | a[1]<<8 | a[0])

struct webp_header {
    uint32_t riff;  /* RIFF ascii code */
    uint32_t file_size;
    uint32_t webp;  /* WEBP ascii code */
};
```

The probe function that `file_probe()` calls for every registered format only checks these 12 bytes:

注册到 `file_probe()` 的探测函数只检查这 12 个字节：

```c
    if (!memcmp(&h.riff, "RIFF", 4) && !memcmp(&h.webp, "WEBP", 4)) {
        return 0;
    }
```

---
### Three file layouts 三种文件布局

RFC 9649 defines three layouts. Which one you have is decided by the first chunk.

RFC 9649 定义了三种布局，用第一个 chunk 来区分。

```
Simple lossy (§2.5)        Simple lossless (§2.6)      Extended (§2.7)
RIFF/WEBP                  RIFF/WEBP                   RIFF/WEBP
└─ 'VP8 '  key frame       └─ 'VP8L' lossless image    ├─ 'VP8X' canvas + flags
                                                       ├─ 'ICCP' (optional)
                                                       ├─ 'ANIM' (animation only)
                                                       ├─ 'ANMF'... (animation frames)
                                                       │    or
                                                       ├─ 'ALPH' (lossy + alpha)
                                                       ├─ 'VP8 ' / 'VP8L'
                                                       ├─ 'EXIF' (optional)
                                                       └─ 'XMP ' (optional)
```

| FourCC | RFC 9649 | payload | what ffpic does |
|---|---|---|---|
| `VP8 ` | §2.5, §2.7.1.3 | one VP8 key frame | decoded ([Lesson10](Lesson10), [Lesson11](Lesson11)) |
| `VP8L` | §2.6, §3 | lossless bitstream | decoded, except meta prefix codes |
| `VP8X` | §2.7 | flags + canvas size | read, canvas used as picture size |
| `ALPH` | §2.7.1.2 | alpha plane for a `VP8 ` frame | decoded (raw or VP8L, all 4 filters) |
| `ANIM` | §2.7.1.1 | background colour, loop count | skipped |
| `ANMF` | §2.7.1.1 | one animation frame (holds its own `ALPH`/`VP8 `/`VP8L`) | skipped, so animation is not decoded |
| `ICCP` | §2.7.1.4 | ICC profile | skipped, not applied |
| `EXIF`, `XMP ` | §2.7.1.5 | metadata | skipped |
| anything else | §2.7.1.6 | unknown chunk | skipped |

Note the last row: the spec says a reader MUST ignore chunks it does not know. That is what makes the format extensible, and it is why a chunk walker always needs a "skip by size" default branch.

注意最后一行：规范要求读取器必须忽略不认识的 chunk。这让格式可以扩展，也是为什么 chunk 遍历总要有一个“按 size 跳过”的默认分支。

---
### The chunk walk 遍历 chunk

Here is the loop in `WEBP_load` (trimmed). Read four bytes, compare, dispatch:

下面是 `WEBP_load` 里的循环（有删减）。读四个字节，比较，分派：

```c
    while (fread(&chead, 4, 1, f) == 1) {
        if (chead == CHUNCK_HEADER("VP8X")) {
            fseek(f, -4, SEEK_CUR);
            if (fread(&w->vp8x, sizeof(struct webp_vp8x), 1, f) != 1 ||
                w->vp8x.size != sizeof(struct webp_vp8x) - 8) {
                return WEBP_load_fail(p, f);
            }
            p->height = READ_UINT24(w->vp8x.canvas_height) + 1;
            p->width = READ_UINT24(w->vp8x.canvas_width) + 1;
        } else if (chead == CHUNCK_HEADER("ALPH")) {
            if (WEBP_read_alpha(w, f) < 0) {
                return WEBP_load_fail(p, f);
            }
        } else if (chead == CHUNCK_HEADER("VP8 ")) {
            fseek(f, -4, SEEK_CUR);
            FFREAD_IGNORE(&w->vp8, sizeof(struct webp_vp8), 1, f);
            if (WEBP_read_frame(w, f) < 0) {
                return WEBP_load_fail(p, f);
            }
            break;
        } else if (chead == CHUNCK_HEADER("VP8L")) {
            ...
            if (WEBP_read_lossless(w, f) < 0) {
                return WEBP_load_fail(p, f);
            }
            lossless = 1;
            break;
        } else {
            // skip other chuck as optional; RIFF pads odd sized chunks
            if (fread(&chunk_size, 4, 1, f) != 1) {
                break;
            }
            fseek(f, (long)chunk_size + (chunk_size & 1), SEEK_CUR);
        }
    }
```

Three things to learn from it:

从中可以学到三点：

1. `(chunk_size & 1)` is the RIFF padding byte. Before commit `6d2682f` the skip ignored it, so any odd-sized `EXIF` or `ICCP` chunk threw the walker off by one byte and the next FourCC was garbage.
2. The loop `break`s at the first image chunk. A still WebP has exactly one, and whatever comes after it (`EXIF`, `XMP `) is metadata we do not use.
3. `ALPH` comes *before* `VP8 `, but it can only be applied after the frame is decoded, so `WEBP_read_alpha` just stores the payload in `w->alpha_data` for later.

1. `(chunk_size & 1)` 就是 RIFF 的填充字节。在提交 `6d2682f` 之前跳过时没有考虑它，所以任何奇数长度的 `EXIF` 或 `ICCP` chunk 都会让遍历偏移一个字节，下一个 FourCC 就成了乱码。
2. 循环在遇到第一个图像 chunk 时就 `break`。静态 WebP 只有一个图像 chunk，之后的（`EXIF`、`XMP `）是我们不用的元数据。
3. `ALPH` 出现在 `VP8 ` *之前*，但只有帧解码完才能应用，所以 `WEBP_read_alpha` 只是把数据存到 `w->alpha_data` 里留着后用。

What about animation? An animated file has `VP8X`, `ANIM`, then `ANMF` chunks. The walker skips `ANIM` and every `ANMF` (the frame bitstreams are *inside* the `ANMF` payload), so it reaches end of file without any image. That file is then refused by the canvas check below, not decoded. That matches README "Known Limitations": animation (`ANIM`/`ANMF`) is not decoded.

那动画呢？动画文件是 `VP8X`、`ANIM`，然后是若干 `ANMF`。遍历会跳过 `ANIM` 和每一个 `ANMF`（帧的码流在 `ANMF` 的负载*里面*），于是一直走到文件末尾也没有遇到图像。这个文件随后会被下面的画布检查拒绝，而不是被解码。这与 README 中“Known Limitations”一致：不解码动画（`ANIM`/`ANMF`）。

---
### VP8X: canvas and flags 画布和标志位

`VP8X` (RFC 9649 §2.7) is always 10 bytes of payload:

`VP8X`（RFC 9649 §2.7）的负载固定是 10 字节：

```
 bit  7   6   5   4   3   2   1   0
    | Rsv   | I | L | E | X | A | R |     I = ICC, L = alpha, E = Exif,
    +-------------------------------+     X = XMP, A = animation, R = reserved
    | 24 bits reserved              |
    | 24 bits canvas width  - 1     |
    | 24 bits canvas height - 1     |
```

As flag masks (the values libwebp uses): animation `0x02`, XMP `0x04`, Exif `0x08`, alpha `0x10`, ICC `0x20`.

写成掩码（libwebp 用的值）：动画 `0x02`、XMP `0x04`、Exif `0x08`、alpha `0x10`、ICC `0x20`。

Two lessons from history here:

这里有两个来自历史的教训：

- The width and height are stored **minus one**, so a 24-bit field can describe 1..16777216. The `+ 1` was missing before commit `6d2682f`, and every extended file came out a pixel short in each direction.
- The canvas size is just a claim. Commit `5ac1399` found that a file can say "64x64 canvas" over a 24x16 VP8L image. Since `p->width`/`p->height` come from the canvas, every consumer that walks `p->height` rows of `p->pitch` bytes would read past the decoded buffer. So after decoding, `WEBP_load` checks that the geometry it is about to report fits what was really decoded:

- 宽高存的是**减一**后的值，所以 24 位字段能表示 1..16777216。提交 `6d2682f` 之前漏了 `+ 1`，每个扩展格式文件的宽高都少了一个像素。
- 画布大小只是文件的“声明”。提交 `5ac1399` 发现文件可以在一个 24x16 的 VP8L 图像外面声称“64x64 画布”。由于 `p->width`/`p->height` 取自画布，任何按 `p->pitch` 字节走 `p->height` 行的使用者都会读出解码缓冲区的边界。所以解码之后，`WEBP_load` 会检查即将报告的几何尺寸是否装得进真正解码出来的数据：

```c
    if ((size_t)p->pitch * (size_t)p->height > w->data_len) {
        VERR(webp, "canvas %dx%d does not fit the %zu decoded bytes\n",
             p->width, p->height, w->data_len);
        return WEBP_load_fail(p, NULL);
    }
```

The same check also refuses a container that carries no image at all (`data_len` is 0), which is exactly the animated-file case above.

同一个检查也会拒绝根本没有图像的容器（`data_len` 为 0），也就是上面说的动画文件。

**An exercise in reading bit fields.** `format/webp.h` declares the flags as C bit fields:

**一个读位域的练习。** `format/webp.h` 用 C 位域来声明这些标志：

```c
struct webp_vp8x {
    uint32_t vp8x; /* VP8X ascii code */
    uint32_t size;
    uint32_t resv:2;
    uint32_t icc:1;
    uint32_t alpha:1;
    uint32_t exif_metadata:1;
    uint32_t xmp_metadata:1;
    uint32_t animation:1;
    uint32_t reserved:25;
    ...
```

Compilers on little-endian targets allocate bit fields from the least significant bit, so here `icc` is bit 2 and `alpha` is bit 3, while the spec puts alpha at bit 4 (`0x10`). The order was copied from the spec diagram, which is drawn most significant bit first. A quick test with a flags byte of `0x10` (alpha only, like `tests/data/webp_alpha_raw_f0.webp`) gives `exif_metadata = 1, alpha = 0`. In ffpic these flags are only printed by `WEBP_info`, the decoder decides alpha from the presence of an `ALPH` chunk, so pixels are not affected, but the info output is. Lesson: when a spec draws a bit diagram, check which end is bit 0 before you write a bit field, or use masks and shifts.

在小端平台上，编译器从最低位开始分配位域，所以这里 `icc` 是第 2 位、`alpha` 是第 3 位，而规范中 alpha 在第 4 位（`0x10`）。这里的顺序是照着规范的图抄的，而那张图是从最高位往下画的。用一个标志字节 `0x10`（只有 alpha，比如 `tests/data/webp_alpha_raw_f0.webp`）测试，得到的是 `exif_metadata = 1, alpha = 0`。在 ffpic 中这些标志只在 `WEBP_info` 里打印，解码器是根据有没有 `ALPH` chunk 来判断 alpha 的，所以像素不受影响，但信息输出是错的。教训：规范画位图时，写位域之前先确认哪一端是第 0 位，或者干脆用掩码和移位。

---
### The VP8 frame header (uncompressed part) VP8 帧头（未压缩部分）

Inside the `VP8 ` chunk is a raw VP8 frame. Its first 10 bytes (for a key frame) are not entropy coded, see RFC 6386 §9.1 and §19.1:

`VP8 ` chunk 里面是一个原始的 VP8 帧。关键帧的前 10 个字节没有熵编码，见 RFC 6386 §9.1 和 §19.1：

```
3-byte frame tag, read as a 24-bit little-endian number:
  bit 0      frame_type     0 = key frame, 1 = inter frame
  bits 1-3   version        0..3, reconstruction / loop filter variant
  bit 4      show_frame
  bits 5-23  first_part_size   size of the first partition in bytes (19 bits)

key frames only, 7 more bytes:
  3 bytes    start code 0x9d 0x01 0x2a
  2 bytes    width  : 14 bits, horizontal scale : 2 bits
  2 bytes    height : 14 bits, vertical scale   : 2 bits
```

ffpic maps this straight onto bit fields (this time in the right order, frame_type is bit 0):

ffpic 直接用位域来对应它（这次顺序是对的，frame_type 在第 0 位）：

```c
struct vp8_frame_tag {
    uint8_t frame_type : 1;
    uint8_t version : 3;
    uint8_t show_frame : 1;
    uint8_t size_h : 3;
    uint16_t size;
};
struct vp8_key_frame_extra {
    uint8_t start1;
    uint8_t start2;
    uint8_t start3;
    uint16_t width : 14;
    uint16_t horizontal : 2; /* see enum scale_type */
    uint16_t height : 14;
    uint16_t vertical : 2; /* see enum scale_type */
};
```

(The real header has an `#if BYTE_ORDER` branch for big-endian machines.) The 19-bit size is split into 3 bits in the first byte and 16 bits after it, so `WEBP_read_frame` reassembles it:

（真实的头文件里还有一个给大端机器用的 `#if BYTE_ORDER` 分支。）19 位的大小被拆成第一个字节里的 3 位和后面的 16 位，所以 `WEBP_read_frame` 要把它拼回来：

```c
    if (w->fh.frame_type != KEY_FRAME) {
        VERR(webp, "not a key frame for vp8\n");
        return -1;
    }
    FFREAD(&w->fi, 7, 1, f);
    if (w->fi.start1 != 0x9d || w->fi.start2 != 0x01 || w->fi.start3 != 0x2a) {
        VERR(webp, "not a valid start code for vp8\n");
        return -1;
    }
    int partition0_size = ((int)w->fh.size_h | w->fh.size << 3);
    if (partition0_size <= 0 ||
        (uint32_t)partition0_size + 10 > w->vp8.size) {
        VERR(webp, "bad first partition size %d\n", partition0_size);
        return -1;
    }
```

Notes:

说明：

- WebP only ever stores a key frame, so an inter frame is refused. Golden/altref frames, motion vectors (RFC 6386 §16-18) never appear.
- The start code is a sanity check, like JPEG's `SOI`: three bytes that are unlikely to appear by accident.
- `partition0_size` does not include the 10 header bytes, so `+ 10` must still fit inside the chunk. A fuzzed file that lies here would otherwise make us `malloc` and `fread` far past the chunk.
- The scale bits ask the application to upscale the picture after decoding (5/4, 5/3, 2). ffpic reads them and prints them in `WEBP_info`, but does not apply them. Encoders for WebP write 0.
- `version` would choose bilinear prediction and the simple filter for video; ffpic prints it but takes the filter type from the frame header bit instead (see [Lesson11](Lesson11)).

- WebP 只存关键帧，所以帧间帧会被拒绝。黄金帧/替代参考帧、运动矢量（RFC 6386 §16-18）都不会出现。
- 起始码是一个合法性检查，就像 JPEG 的 `SOI`：三个不太可能偶然出现的字节。
- `partition0_size` 不包括那 10 个头字节，所以 `+ 10` 之后仍然必须装得进 chunk。否则一个在这里撒谎的模糊测试文件会让我们 `malloc` 和 `fread` 远远超出 chunk。
- 缩放位要求应用在解码后放大图像（5/4、5/3、2）。ffpic 读出它们并在 `WEBP_info` 里打印，但不执行缩放。WebP 编码器写的都是 0。
- `version` 在视频里用来选择双线性预测和简单滤波器；ffpic 只打印它，滤波器类型取自帧头里的那一位（见 [Lesson11](Lesson11)）。

After these 10 bytes, everything is boolean-coded: the rest of the frame header (segmentation, filter, quantizers, probabilities) and the per-macroblock modes form **partition 1** of `first_part_size` bytes, followed by 1, 2, 4 or 8 **token partitions** with the coefficients. Unpacking those needs the boolean decoder, which is the first topic of [Lesson10](Lesson10).

这 10 个字节之后的所有内容都是布尔编码的：帧头的其余部分（分段、滤波器、量化参数、概率）以及每个宏块的模式组成了长度为 `first_part_size` 的**第一个分区**，后面跟着 1、2、4 或 8 个装着系数的 **token 分区**。解开它们需要布尔解码器，这是 [Lesson10](Lesson10) 的第一个主题。

```
'VP8 ' chunk payload
+----------+---------------------------+--------------+-----+--------------+
| 10 bytes | partition 1               | sizes of     | ... | token        |
| tag+key  | (first_part_size bytes)   | partitions   |     | partitions   |
| header   | header + MB modes         | 3 bytes each |     | coefficients |
+----------+---------------------------+--------------+-----+--------------+
   raw         bool coded                 raw                  bool coded
```

---
### The VP8L header VP8L 头

The lossless chunk starts with a 5-byte header, read LSB first (RFC 9649 §3.4):

无损 chunk 以 5 字节的头开始，按最低位优先读取（RFC 9649 §3.4）：

```
8 bits   signature 0x2f
14 bits  image_width  - 1
14 bits  image_height - 1
1 bit    alpha_is_used   (a hint only, the alpha channel is always coded)
3 bits   version_number  must be 0
```

Notice the bit order is the opposite of VP8's boolean coder and of JPEG: VP8L reads bits from the least significant end of each byte, like deflate in [Lesson4](Lesson4). ffpic uses its generic bit reader with `BITS_LSB`:

注意它的位序和 VP8 布尔编码以及 JPEG 相反：VP8L 从每个字节的最低位开始读，和 [Lesson4](Lesson4) 的 deflate 一样。ffpic 用通用的位读取器加 `BITS_LSB` 参数：

```c
    unsigned char b; // magic byte 0x2f
    FFREAD_IGNORE(&b, 1, 1, f);
    if (b != 0x2f) {
        VERR(webp, "invalid magic value %x", b);
        return -1;
    }
    uint32_t image_data_len = w->vp8l.size - 1;
    ...
    struct bits_vec *v = bits_vec_alloc(buf, image_data_len, BITS_LSB);
    int width = READ_BITS(v, 14) + 1;
    int height = READ_BITS(v, 14) + 1;
    int is_alpha_used = READ_BIT(v);
    int version_num = READ_BITS(v, 3);
    if (version_num != 0) {
        VERR(webp, "unsupported VP8L version %d", version_num);
        ...
    }
```

Then `vp8l_decode_image` (in [coding/vp8l.c](https://github.com/junka/ffpic/blob/main/coding/vp8l.c)) takes over the same bit reader. One known gap: VP8L images that use **meta prefix codes** (RFC 9649 §3.7.2.2, different Huffman groups for different tiles of the image) are refused. Encoders reach for them on larger or more complex images, so not every lossless WebP in the wild decodes. Details in [Lesson10](Lesson10).

然后 `vp8l_decode_image`（在 [coding/vp8l.c](https://github.com/junka/ffpic/blob/main/coding/vp8l.c) 中）接管同一个位读取器。已知的一个缺口：使用**元前缀码**（RFC 9649 §3.7.2.2，图像的不同区块用不同的 Huffman 组）的 VP8L 图像会被拒绝。编码器在较大或较复杂的图像上会用到它，所以并不是所有现实中的无损 WebP 都能解码。细节见 [Lesson10](Lesson10)。

---
### Pitch: two payloads, two layouts 行距：两种负载，两种内存布局

One more container-level decision: how many bytes per row. VP8 works on 16x16 macroblocks, so ffpic decodes into a buffer whose rows are a whole number of macroblocks wide and crops by reporting the real `p->width`. VP8L has no blocks, so its rows are packed tight:

再一个容器层面的决定：每行多少字节。VP8 按 16x16 宏块工作，所以 ffpic 解码到一个每行都是整数个宏块宽的缓冲区里，通过报告真实的 `p->width` 来裁剪。VP8L 没有块，所以行是紧密排列的：

```c
    if (lossless) {
        p->pitch = pic_pitch(p->width, 32, 1);
    } else {
        p->pitch = pic_pitch(p->width, p->depth, 16);
    }
```

Commit `62c1af6` fixed exactly this: for an 8-pixel-wide VP8L image the lossy formula gave a pitch of 64 bytes for 32-byte rows, so a reader walked twice the allocation and the picture changed from run to run (it was reading heap garbage). Widths that are a multiple of 16 hide the bug, which is why test images should have odd sizes like 13x7.

提交 `62c1af6` 修的正是这个：对于一个 8 像素宽的 VP8L 图像，有损的公式给出 64 字节的行距，而实际每行只有 32 字节，于是读取者读了两倍的分配空间，每次运行结果都不一样（读到的是堆上的垃圾）。宽度是 16 的倍数时这个 bug 会被掩盖，所以测试图像要用 13x7 这种奇怪的尺寸。

---
### Summary 小结

```
WEBP_load
 ├─ RIFF/WEBP header
 ├─ chunk loop
 │   ├─ VP8X  → canvas size (+1), flags
 │   ├─ ALPH  → keep payload for later
 │   ├─ VP8   → WEBP_read_frame     (Lesson10, Lesson11)
 │   ├─ VP8L  → WEBP_read_lossless  (Lesson10)
 │   └─ other → skip size + pad
 ├─ pitch: tight for VP8L, macroblock for VP8
 ├─ canvas must fit decoded bytes, else refuse
 └─ ALPH plane → byte 3 of every BGRA pixel (Lesson11)
```

The container is the easy part. In the next lesson we open the `VP8 ` payload: the boolean decoder, the frame header fields, and how coefficients are coded.

容器是简单的部分。下一课我们打开 `VP8 ` 负载：布尔解码器、帧头字段，以及系数是如何编码的。

Next: [Lesson10](Lesson10)

下一课：[Lesson10](Lesson10)
