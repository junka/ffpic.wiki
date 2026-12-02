Lesson5: (optional) GIF and LZW

Lesson 5：（选修）GIF 与 LZW

REF
- [GIF89a specification](https://www.w3.org/Graphics/GIF/spec-gif89a.txt) (section numbers below refer to this text)
- [TIFF 6.0 specification](https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.pdf), Section 13: LZW Compression
- Code: [format/gif.c](https://github.com/junka/ffpic/blob/main/format/gif.c), [format/gif.h](https://github.com/junka/ffpic/blob/main/format/gif.h), [coding/lzw.c](https://github.com/junka/ffpic/blob/main/coding/lzw.c), [coding/lzw.h](https://github.com/junka/ffpic/blob/main/coding/lzw.h)

---

In [Lesson3](Lesson3) we met RLE, which only notices a byte repeating itself. In [Lesson4](Lesson4) PNG used deflate, where LZ77 points back into a sliding window ("copy 12 bytes from 300 bytes ago"). GIF uses a third member of the family: **LZW** (Lempel–Ziv–Welch). LZW does not send distances at all. Both sides build the *same* dictionary of strings while they work, and the stream is just a list of dictionary indices.

在 [Lesson3](Lesson3) 中我们见过 RLE，它只能发现一个字节在重复。在 [Lesson4](Lesson4) 中 PNG 使用 deflate，其中的 LZ77 会指回一个滑动窗口（"从 300 字节之前复制 12 个字节"）。GIF 用的是这个家族的第三位成员：**LZW**（Lempel–Ziv–Welch）。LZW 根本不发送距离。编码端和解码端在工作过程中各自构建*同一份*字符串字典，码流只是一串字典编号。

This lesson is marked optional because GIF is a palette format with at most 256 colours per frame, so it is not where modern image compression goes. But LZW is a small, beautiful algorithm with one famous trap (the KwKwK case), and GIF animation teaches frame compositing, which we will meet again with animated WebP, HEIF and AVIF.

这一课标为选修，因为 GIF 是调色板格式，每帧最多 256 种颜色，并不是现代图像压缩的发展方向。但 LZW 是一个小巧漂亮的算法，有一个著名的陷阱（KwKwK 情况）；而 GIF 动画能让我们学会帧的合成，以后在动画 WebP、HEIF、AVIF 中还会遇到。

---

### Block structure 块结构

A GIF file is a sequence of blocks. Except for the header and the logical screen descriptor, every block starts with a one byte label, so a decoder is a loop: read a byte, dispatch on it.

GIF 文件是一串块。除了文件头和逻辑屏幕描述符之外，每个块都以一个字节的标签开头，所以解码器就是一个循环：读一个字节，根据它分派处理。

```
Header              "GIF87a" | "GIF89a"            (17)
Logical Screen Desc 7 bytes                         (18)
[Global Color Table] 3 * 2^(N+1) bytes              (19)
{
   0x21 0xF9  Graphic Control Extension             (23)
   0x2C       Image Descriptor                      (20)
              [Local Color Table]                   (21)
              LZW min code size + data sub-blocks   (22)
   0x21 0xFE  Comment Extension                     (24)
   0x21 0x01  Plain Text Extension                  (25)
   0x21 0xFF  Application Extension                 (26)
}*
0x3B          Trailer                               (27)
```

The numbers in brackets are the section numbers of the GIF89a spec. GIF87a already reserved the extension introducer `0x21` but defined no extension; 89a defined the four extensions above, which is why an animated file must say `GIF89a`.

括号里的数字是 GIF89a 规范的章节号。GIF87a 已经保留了扩展引导符 `0x21`，但没有定义任何扩展；89a 定义了上面这四种扩展，所以动画文件必须标明 `GIF89a`。

ffpic reads the blocks in `read_contents`:

ffpic 在 `read_contents` 中读取这些块：

```c
#define GRAPHIC_PLAINTEXT      0x01
#define GRAPHIC_IMAGE          0x2C
#define GRAPHIC_CONTROL        0xF9

#define EXTENSION_COMMENT      0xFE
#define EXTENSION_APPLICATION  0xFF

#define EXTENSION_INTRODUCER   0x21
#define TRAILER                0x3B
...
void read_contents(GIF* gif, FILE* file) {
    while (!feof(file)) {
        uint8_t block_code = (uint8_t)fgetc(file);
        switch (block_code) {
        case GRAPHIC_IMAGE:
            read_image(gif, file);
            break;
        case EXTENSION_INTRODUCER:
            read_extension(gif, file);
            break;
        case 0:
            break;
        case TRAILER:
            return;
        default:
            VERR(gif, "invalid block code [%x]", block_code);
            return;
        }
    }
}
```

#### Header and Logical Screen Descriptor 文件头与逻辑屏幕描述符

The 6 byte header is the signature `GIF` plus the version `87a` or `89a`; `GIF_probe` accepts exactly those two strings. The Logical Screen Descriptor (section 18) gives the canvas size that all frames are drawn on, and a packed byte describing the global colour table. All GIF integers are little endian, which matches x86 and ARM, so ffpic maps the bytes straight onto a packed struct:

6 字节的文件头是签名 `GIF` 加上版本号 `87a` 或 `89a`；`GIF_probe` 只接受这两个字符串。逻辑屏幕描述符（第 18 节）给出画布的大小，所有帧都画在这块画布上；另有一个压缩字节描述全局调色板。GIF 的所有整数都是小端序，与 x86 和 ARM 一致，因此 ffpic 直接把字节映射到一个紧凑结构体上：

```c
struct logical_screen_descriptor {
    uint16_t screen_witdh;    // unit in pixel
    uint16_t screen_height;
#if BYTE_ORDER == LITTLE_ENDIAN
    uint8_t global_color_table_size : 3;
    uint8_t global_color_sort_flag : 1;
    uint8_t global_color_resolution : 3;
    uint8_t global_color_table_flag : 1;
#endif
    uint8_t background_color_index;
    uint8_t pixel_aspect_ratio; // width:height ratio
};
```

The spec draws the packed byte from bit 7 down (`flag | resolution | sort | size`). Compilers on little endian targets allocate bit-fields from bit 0 up, so the struct lists the fields in reverse. This trick works only because of the `#if BYTE_ORDER == LITTLE_ENDIAN` guard; the same pattern shows up in `image_descriptor` and `graphic_control_extension`.

规范里这个压缩字节是从第 7 位往下画的（`flag | resolution | sort | size`）。小端平台上的编译器从第 0 位开始分配位域，所以结构体里字段的顺序是反过来的。这个技巧只在 `#if BYTE_ORDER == LITTLE_ENDIAN` 保护下才成立；`image_descriptor` 和 `graphic_control_extension` 里也用了同样的写法。

#### Colour tables 调色板

A colour table is a plain array of `r, g, b` bytes. Its size field is 3 bits, `N`, and the table holds `2^(N+1)` entries, from 2 up to 256. The global table (section 19) follows the screen descriptor if its flag is set. Each image can carry a local table (section 21) that overrides the global one for that image only.

调色板就是一个 `r, g, b` 字节数组。大小字段是 3 比特的 `N`，调色板有 `2^(N+1)` 项，从 2 到 256。若标志位为 1，全局调色板（第 19 节）紧跟在屏幕描述符后面。每幅图像还可以带一个局部调色板（第 21 节），只对这幅图像覆盖全局调色板。

```c
static uint32_t color_table_size(uint8_t table_size)
{
    if (table_size >= 7)
        return GIF_MAX_COLOR_TABLE;
    return 2u << table_size;
}
```

A pixel is then just an index into the table, exactly like the palette BMP in [Lesson2](Lesson2). Note one defensive detail in `read_image`: an index can be larger than the table is long (a 4 entry table, but a pixel says 200). The decoder paints such a pixel opaque black instead of reading past the array.

像素就是调色板中的一个编号，与 [Lesson2](Lesson2) 里带调色板的 BMP 完全一样。注意 `read_image` 里一个防御细节：编号可能比调色板还长（调色板只有 4 项，像素却写着 200）。解码器把这样的像素画成不透明黑色，而不是越界读数组。

#### Image Descriptor 图像描述符

Each image (section 20) starts with `0x2C` and then gives its own rectangle inside the canvas: `left, top, width, height`. A frame does not have to cover the whole screen, so an animation can update only the part that changes. The packed byte holds the local colour table flag and size, a sort flag, and the **interlace** flag.

每幅图像（第 20 节）以 `0x2C` 开头，然后给出它在画布中的矩形：`left, top, width, height`。一帧不需要覆盖整个屏幕，所以动画可以只更新变化的部分。压缩字节里有局部调色板标志和大小、排序标志，以及**隔行**标志。

```c
struct image_descriptor {
    // uint8_t seprator; //0x2C
    uint16_t left;
    uint16_t top;
    uint16_t width;
    uint16_t height;
#if BYTE_ORDER == LITTLE_ENDIAN
    uint8_t local_color_table_size : 3;
    uint8_t reserved : 2;
    uint8_t sort_flag : 1;
    uint8_t interlace_flag :1;
    uint8_t local_color_table_flag :1;
#endif
};
```

After the descriptor (and the optional local table) comes the image data (section 22): one byte, the **LZW minimum code size**, then the compressed bytes split into **data sub-blocks** (section 15). A sub-block is a length byte (1..255) followed by that many bytes; a zero length byte is the block terminator (section 16). The sub-block framing knows nothing about LZW codes; a code may well straddle two sub-blocks. So the first job is to glue the sub-blocks back into one buffer, which `read_blocks` does:

描述符（以及可选的局部调色板）之后是图像数据（第 22 节）：先是一个字节的 **LZW 最小码长**，然后是被切成若干**数据子块**（第 15 节）的压缩字节。子块是一个长度字节（1..255）加上相应数量的字节；长度为 0 的字节是块结束符（第 16 节）。子块的分割与 LZW 码字无关，一个码字完全可能跨越两个子块。所以第一步是把所有子块重新拼成一个缓冲区，这由 `read_blocks` 完成：

```c
    for (;;) {
        int c = fgetc(file);
        if (c == EOF)
            break;
        uint8_t block_length = (uint8_t)c;
        if (block_length == 0)
            break;
        /* fgetc told us a sub block is coming but the file may end inside */
        if (total_length > INT_MAX - block_length - 1)
            break;
        uint8_t* block = (uint8_t*)realloc(*data, (size_t)total_length + block_length + 1);
        ...
        size_t got = fread(*data + total_length, 1, block_length, file);
        total_length += (int)got;
        ...
        if (got < block_length)
            break;
    }
```

The same helper reads comment, plain text and application extension payloads, because they use the same sub-block framing.

注释、纯文本和应用扩展的负载也用同样的子块格式，所以它们也通过这个函数读取。

#### Graphic Control Extension 图形控制扩展

The Graphic Control Extension (section 23) is what makes animation possible. It applies to the **next** graphic block only, and carries:

图形控制扩展（第 23 节）是动画得以实现的关键。它只作用于**紧随其后**的那个图形块，内容包括：

| field | bits | meaning |
|---|---|---|
| disposal method | 3 | what to do with this frame's area *after* it has been shown: 0 unspecified, 1 do not dispose, 2 restore to background, 3 restore to previous |
| user input flag | 1 | wait for a key press (ignored by ffpic, as by every browser) |
| transparent colour flag | 1 | if set, pixels with `transparent_color_index` are not drawn |
| delay time | 16 | in 1/100 s |
| transparent colour index | 8 | |

```c
struct graphic_control_extension {
    uint8_t block_size;
#if BYTE_ORDER == LITTLE_ENDIAN
    uint8_t transparent_color_flag : 1;
    uint8_t user_input_flag : 1;
    uint8_t disposal_method : 3;
    uint8_t reserved : 3;
#endif
    uint16_t delay_time;         // in hundreths of a second (0.01)
    uint8_t transparent_color_index;
    uint8_t block_terminator;
};
```

How does ffpic attach the GCE to the image that follows? `read_graphic_control_ext` appends a new `Graphic` with `type = 0` (no data yet). When the image arrives, `read_image` calls `gif_next_dataless_graphic`, which returns that last data-less graphic if there is one, or appends a fresh one. So a GCE and its image end up in the same `Graphic`.

ffpic 怎样把 GCE 关联到后面的图像？`read_graphic_control_ext` 追加一个 `type = 0`（尚无数据）的新 `Graphic`。图像到来时，`read_image` 调用 `gif_next_dataless_graphic`：如果最后一个 graphic 还没有数据就返回它，否则追加一个新的。这样 GCE 和它的图像就落在同一个 `Graphic` 里。

The Application Extension (section 26) is used mainly by the `NETSCAPE2.0` block that holds the loop count. `read_application_ext` stores it in `gif->loop_count` (0 = loop forever), but at the moment the player does not use it: `sdlshow` runs an animation to the end. The Plain Text Extension (section 25) is parsed and kept but never rendered, as in practically every other decoder.

应用扩展（第 26 节）主要用于保存循环次数的 `NETSCAPE2.0` 块。`read_application_ext` 把它存进 `gif->loop_count`（0 表示无限循环），但目前播放器没有使用它：`sdlshow` 把动画播放到结束为止。纯文本扩展（第 25 节）会被解析并保存，但从不渲染，几乎所有其他解码器也是这样。

#### A real file, byte by byte 逐字节看一个真实文件

Here is the start of `tests/data/gif_anim_dispose3.gif` from the repository:

下面是仓库中 `tests/data/gif_anim_dispose3.gif` 的开头：

```
00000000: 4749 4638 3961 0800 0800 8100 00ff 0000  GIF89a..........
00000010: 0000 0000 0000 0000 0021 ff0b 4e45 5453  .........!..NETS
00000020: 4341 5045 322e 3003 0101 0000 21f9 0404  CAPE2.0.....!...
00000030: 3200 0000 2c00 0000 0008 0008 0000 080f  2...,...........
00000040: 0001 081c 48b0 a0c1 8308 132a 4c18 1000  ....H......*L...
```

| bytes | meaning |
|---|---|
| `47 49 46 38 39 61` | `GIF89a` |
| `08 00 08 00` | canvas 8 x 8 |
| `81` | global table present, colour resolution 1 bit, size field 1 → 4 entries |
| `00 00` | background index 0, no aspect ratio |
| `ff 00 00` `00 00 00` x3 | the 4 entry palette: red, black, black, black |
| `21 ff 0b NETSCAPE2.0 03 01 00 00 00` | application extension, loop count 0 (forever) |
| `21 f9 04 04 32 00 00 00` | GCE: packed `0x04` → disposal 1, no transparency; delay 0x32 = 50 → 0.5 s |
| `2c 0000 0000 0800 0800 00` | image at (0,0), 8 x 8, no local table, not interlaced |
| `08` | LZW minimum code size 8 |
| `0f` + 15 bytes + `00` | one sub-block of 15 bytes, then the terminator |

We will decode those 15 bytes by hand in a moment.

稍后我们会手工解码这 15 个字节。

#### Interlace 隔行

With the interlace flag set, rows are stored in four passes (Appendix E), so that a slow download shows a coarse picture first:

隔行标志置位时，行按四遍存储（附录 E），这样在慢速下载时可以先显示一个粗略的图像：

| pass | first row | step |
|---|---|---|
| 1 | 0 | 8 |
| 2 | 4 | 8 |
| 3 | 2 | 4 |
| 4 | 1 | 2 |

LZW does not care; it just produces rows in stored order. `gif_deinterlace` moves them to their real place afterwards:

LZW 不关心这些，它只是按存储顺序输出行。之后由 `gif_deinterlace` 把它们搬回真实位置：

```c
    static const int ps[4] = {0, 4, 2, 1};
    static const int pd[4] = {8, 8, 4, 2};
    ...
    int src = 0;
    for (int pass = 0; pass < 4; pass++) {
        for (int dst_row = ps[pass]; dst_row < height; dst_row += pd[pass]) {
            if (src >= height) break;
            memcpy(tmp + (size_t)dst_row * width, data + (size_t)src * width, width);
            src++;
        }
    }
```

---

### LZW decoding LZW 解码

#### The idea 基本思想

The decoder starts with a dictionary holding every single symbol: with minimum code size `n`, codes `0 .. 2^n - 1` are the palette indices themselves. Two more codes are reserved:

解码器开始时字典里只有所有单个符号：最小码长为 `n` 时，码 `0 .. 2^n - 1` 就是调色板编号本身。另外保留两个码：

- `CLEAR = 2^n`: forget every learned string, go back to the initial code width.
- `EOI = 2^n + 1`: end of information.
- `CLEAR = 2^n`：忘掉所有学到的字符串，回到初始码宽。
- `EOI = 2^n + 1`：数据结束。

New strings get codes from `2^n + 2` upward. Codes are read with a **variable width**: they start at `n + 1` bits (so that CLEAR and EOI fit), and each time the dictionary fills up the current width, the width grows by one bit, up to 12 bits (4096 entries). That is why it is called "variable-length-code LZW" in Appendix F.

新的字符串从 `2^n + 2` 开始编号。码字以**可变宽度**读取：起始宽度为 `n + 1` 比特（这样才能容纳 CLEAR 和 EOI），每当字典填满当前宽度能表示的范围，宽度就增加一位，最多 12 比特（4096 项）。这就是附录 F 中所说的"变长码 LZW"。

The rule that keeps both sides in sync is simple. Let `prev` be the string of the previous code and `cur` the string of the current code. After outputting `cur`, the decoder adds

让两端保持同步的规则很简单。设 `prev` 是上一个码的字符串，`cur` 是当前码的字符串。输出 `cur` 之后，解码器添加：

```
new entry = prev + first_byte(cur)
```

The encoder added exactly that entry one step earlier: it was matching `prev`, saw the next byte did not extend the match, emitted `prev`'s code and stored `prev + that byte`. And "that byte" is the first byte of whatever it encodes next, i.e. `first_byte(cur)`.

编码端在早一步时就添加了完全相同的条目：它在匹配 `prev`，发现下一个字节不能延续匹配，于是输出 `prev` 的码，并存入 `prev + 该字节`。而"该字节"正是它接下来要编码的内容的第一个字节，也就是 `first_byte(cur)`。

#### The KwKwK case KwKwK 情况

Because the decoder learns each entry one step *later* than the encoder, the encoder can use an entry that the decoder has not built yet. That happens when the input looks like `K w K w K` (a string, then the same string again plus its own first byte). The code read equals the next free index. The decoder can still work it out: `cur` must start with `prev`, so `first_byte(cur) = first_byte(prev)`, and

由于解码端学习每个条目要比编码端*晚一步*，编码端可能用到一个解码端还没建好的条目。当输入形如 `K w K w K`（一个字符串，接着又是同一个字符串加上它自己的首字节）时就会发生这种情况：读到的码正好等于下一个空闲编号。解码端仍然能推出来：`cur` 必定以 `prev` 开头，所以 `first_byte(cur) = first_byte(prev)`，于是

```
cur = prev + first_byte(prev)
```

Any code *greater* than the next free index is impossible and means the stream is damaged.

任何*大于*下一个空闲编号的码都是不可能的，说明码流已损坏。

#### Decoding our 15 bytes 解码那 15 个字节

GIF packs codes **LSB first**: the first code occupies the lowest bits of the first byte. With minimum code size 8, CLEAR = 256, EOI = 257, the first new entry is 258 and codes start at 9 bits. Reading `00 01 08 1c 48 b0 ...` nine bits at a time from the low end gives:

GIF 以 **LSB 优先**方式打包码字：第一个码占第一个字节的最低位。最小码长 8，CLEAR = 256，EOI = 257，第一个新条目是 258，码宽从 9 比特开始。从低位开始每次读 9 比特解析 `00 01 08 1c 48 b0 ...` 得到：

| code | in dictionary? | output | new entry |
|---|---|---|---|
| 256 | CLEAR | - | reset, next = 258 |
| 0 | literal | `0` | none (first code after a clear) |
| 258 | no, == next → KwKwK | `0 0` | 258 = `00` |
| 259 | no, == next → KwKwK | `0 0 0` | 259 = `000` |
| 260 ... 266 | KwKwK each time | 4 ... 10 zeros | 260 ... 266 |
| 265 | yes | 9 zeros | 267 = 10 zeros + `0` |
| 257 | EOI | - | - |

1 + 2 + ... + 10 + 9 = 64 = 8 x 8 pixels, all palette index 0 (red). An all-one-colour image is the KwKwK case on every single code, so a decoder that gets it wrong fails on the simplest picture.

1 + 2 + ... + 10 + 9 = 64 = 8 x 8 个像素，全是调色板编号 0（红色）。纯色图像的每一个码都是 KwKwK 情况，所以写错了的解码器在最简单的图片上就会失败。

#### The code: `lzw_decode_gif` 代码：`lzw_decode_gif`

The dictionary is an array of `Entry`: each entry stores only its **last byte**, the code of its prefix, and its length. A string is recovered by walking `prev` links backwards, which is why the output is written from the end:

字典是一个 `Entry` 数组：每个条目只保存**最后一个字节**、前缀的码以及长度。还原字符串要沿 `prev` 链向回走，所以输出是从尾部往前写的：

```c
typedef struct {
    int length;
    int prev;
    uint8_t data;
} Entry;
```

The bit reader. `order == 1` is GIF's LSB-first packing (new bytes go on top of the buffer and codes are taken from the bottom); the other branch is the MSB-first packing that TIFF uses:

位读取器。`order == 1` 是 GIF 的 LSB 优先打包（新字节放在缓冲区高位，码字从低位取）；另一个分支是 TIFF 使用的 MSB 优先打包：

```c
        if (order == 1) {
            buffer |= (compressed[i] << buffer_size);
        } else {
            buffer = ((buffer<<8)|compressed[i]);
        }
        buffer_size += 8;

        while (buffer_size >= code_length) {
            if (order == 1) {
                code = buffer & ((1 << code_length) - 1);
                buffer >>= code_length;
            } else {
                // buffer 
                code = (buffer >> (buffer_size - code_length)) & ((1 << code_length) -1);
                buffer = buffer & ((1 << (buffer_size - code_length)) - 1);
            }
            buffer_size -= code_length;
```

CLEAR, EOI and the first code after a clear:

CLEAR、EOI 以及清除之后的第一个码：

```c
            if (code == code_clear) {
                code_length = reset_code_length;
                dict_capacity = 1 << code_length;
                ...
                dict_index = code_clear + 2;
                prev = code;
                continue;
            }

            if (code == code_eoi) {
                free(dict);
                return pos;
            }
            if (prev == code_clear) {
                /* the code right after a clear has to be a literal, a
                 * dictionary code can not exist yet
                 */
                if (code >= code_clear) {
                    free(dict);
                    return -1;
                }
                ...
                decompressed[pos++] = code;
                prev = code;
                continue;
            }
```

Then the heart of it: reject impossible codes, pick `prev` instead of `code` in the KwKwK case, walk to the first byte, add the entry, and grow the code width when the table reaches `2^width`:

然后是核心部分：拒绝不可能的码，在 KwKwK 情况下用 `prev` 代替 `code`，沿链走到首字节，添加条目，并在表项数达到 `2^width` 时增加码宽：

```c
            if (code > dict_index) {
                /* an entry that was never built, the standard kwkwk case is
                 * code == dict_index which is handled below
                 */
                free(dict);
                return -1;
            }

            if ((dict_index < LZW_GIF_MAX_DICT_ENTRY)) {
                ...
                int ptr = (code == dict_index ? prev : code);
                int len = dict[ptr].length;
                ...
                for (int i = 0; i <= len; i++) {
                    if (dict[ptr].length > 1)
                        ptr = dict[ptr].prev;
                }
                dict[dict_index].prev = prev;
                dict[dict_index].data = dict[ptr].data;
                dict[dict_index].length = dict[prev].length + 1;

                dict_index ++;
                if ((dict_index == dict_capacity) && (code_length < 12)) {
                    code_length ++;
                    dict_capacity <<= 1;
                }
            }
```

Notice the order: the new entry is added *before* the current code is expanded. After `dict_index++`, a KwKwK code is now a normal entry, and the same output loop handles both cases:

注意顺序：新条目在展开当前码*之前*就加进去了。`dict_index++` 之后，KwKwK 的码已经是一个普通条目，同一个输出循环就能处理两种情况：

```c
                for (int ii = 0; ii < match_length; ii++) {
                    decompressed[pos + match_length - ii - 1] = dict[tempcode].data;
                    tempcode = dict[tempcode].prev;
                }
                pos += match_length;
```

Two details are worth a second look.

有两个细节值得再看一眼。

1. **Termination of the walk.** The walk stops at an entry of length 1, a root symbol. An earlier version tested `dict[ptr].prev != 0` instead (commit "lzw: fix GIF back-reference termination on zero-prefix entries"). But 0 is a perfectly valid prefix: palette index 0. An entry like `0 5` has `prev == 0`, so the old loop stopped on it and took `5` as the first byte. The lesson: never use a valid value as a sentinel.
2. **The full table.** When `dict_index` reaches 4096 the decoder stops adding entries and keeps 12-bit codes until the encoder sends CLEAR. The spec allows this ("deferred clear"), and some encoders really do it.

1. **链的终止条件。** 遍历在长度为 1 的条目（根符号）处停止。早期版本用的是 `dict[ptr].prev != 0`（提交 "lzw: fix GIF back-reference termination on zero-prefix entries"）。但 0 是完全合法的前缀：调色板编号 0。像 `0 5` 这样的条目 `prev == 0`，旧循环在它这里就停了，把 `5` 当成了首字节。教训是：永远不要用一个合法值做哨兵。
2. **表满之后。** 当 `dict_index` 达到 4096 时，解码器不再添加条目，保持 12 比特码宽，直到编码端发送 CLEAR。规范允许这样做（"延迟清除"），有些编码器确实这么做。

#### Hardening found by fuzzing 模糊测试带来的加固

Every check in that function is there because damaged input reached it (see the README's "Testing with damaged input"):

这个函数中的每一个检查都是因为损坏的输入曾经走到过那里（参见 README 的 "Testing with damaged input"）：

- the minimum code size must be 2..8, otherwise `1 << codesize` makes the dictionary loops run off the end;
- a code after CLEAR must be a literal;
- `prev` must already be in the dictionary;
- an expansion must fit in what is left of the output (`out_capacity - pos`).

- 最小码长必须为 2..8，否则 `1 << codesize` 会让字典循环越界；
- CLEAR 之后的码必须是字面量；
- `prev` 必须已经在字典中；
- 一次展开必须能放进剩余的输出空间（`out_capacity - pos`）。

And `read_image` insists that the LZW output is exactly `width * height` bytes; a frame that decodes to more or fewer is rejected. The canvas is capped too: `GIF_load` refuses `cw * ch > 1 << 28`, because two 16 bit fields can ask for a 16 GiB canvas. The regression input for that is `tests/data/fuzz/gif_canvas_overflow.gif`.

另外，`read_image` 要求 LZW 输出正好是 `width * height` 字节；解码结果多了或少了的帧都会被拒绝。画布大小也有上限：`GIF_load` 拒绝 `cw * ch > 1 << 28` 的情况，因为两个 16 位字段可以要求一张 16 GiB 的画布。对应的回归输入是 `tests/data/fuzz/gif_canvas_overflow.gif`。

#### TIFF reuses LZW TIFF 复用 LZW

TIFF (Section 13 of TIFF 6.0) uses the same LZW with three differences, all visible in `lzw_decode_tiff`:

TIFF（TIFF 6.0 第 13 节）使用同样的 LZW，但有三点不同，在 `lzw_decode_tiff` 中都能看到：

| | GIF | TIFF |
|---|---|---|
| symbols | palette indices, code size 2..8 | bytes, code size always 8 (CLEAR 256, EOI 257) |
| bit order | LSB first | MSB first |
| width change | when the table reaches `2^width` | **early change**: one entry earlier, at `2^width - 1` |

"Early change" is a historical accident: the reference encoder widened one code too early, and the spec adopted that behaviour. Very old TIFF writers (before 5.0) used the LSB-first, no-early-change variant. ffpic tells them apart by peeking at the first code, which is always CLEAR:

"提前变宽"是一个历史意外：参考编码器提早一个码就增加了宽度，后来规范把这个行为固定了下来。很老的 TIFF 写入器（5.0 之前）使用 LSB 优先、不提前变宽的变体。ffpic 通过查看第一个码（总是 CLEAR）来区分它们：

```c
static bool
big_endian(int codesize, const uint8_t* raw)
{
    int code_clear = 1 << codesize;
    int code_len = codesize + 1;
    uint16_t big = (raw[0] << 8 | raw[1]);
    if (((big >> (16 - code_len)) & ((1 << code_len)-1)) == code_clear) {
        return true;
    }
    return false;
}
...
                if ((dict_index == capacity - ((endian == 1) ? 1 : 0))&&
                    code_len < 12) {
```

Peeking needs two bytes, so an empty strip once made it read past the buffer; now `count < 2` returns 0 early (regression `tiff_lzw_strip_empty.tif`). Be aware that the sniff only switches early change on or off. The bit order comes from the `legacy` argument, and `format/tiff.c` always passes `0` (MSB first), so a true old-style LSB-first strip is not decoded correctly today.

查看需要两个字节，所以空条带曾经导致越界读取；现在 `count < 2` 时直接返回 0（回归用例 `tiff_lzw_strip_empty.tif`）。注意，这个探测只决定是否提前变宽。位序由参数 `legacy` 决定，而 `format/tiff.c` 总是传入 `0`（MSB 优先），所以真正的旧式 LSB 优先条带目前并不能正确解码。

---

### Compositing frames 帧的合成

A GIF frame is a rectangle drawn on a persistent canvas, not a full picture. To produce what the viewer sees at time *t*, the decoder keeps one canvas and, for every frame:

GIF 的一帧是画在一块持久画布上的矩形，而不是一幅完整的图片。为了得到观看者在时刻 *t* 看到的画面，解码器维护一块画布，对每一帧：

```
   apply the PREVIOUS frame's disposal
        |
   save canvas -> prev_before        (for a later "restore to previous")
        |
   draw this frame (skip transparent index)
        |
   copy canvas -> output picture, duration = delay * 10 ms
```

Disposal is "what happens *after* this frame was shown", so it is naturally applied at the start of the *next* frame. That is the main loop of `GIF_load`:

处置方法是"这一帧显示*之后*做什么"，所以很自然地在*下一帧*开始时执行。这就是 `GIF_load` 的主循环：

```c
        /* 1. apply previous frame's disposal
         *    dispose=3 恢复到"prev_before"（即上一帧 compose 前的状态） */
        if (prev_dispose == 3)
            gif_copy_canvas(canvas, pitch, prev_before, pitch, g);
        else if (prev_dispose == 2 && prev_img)
            gif_dispose_clear_prev(canvas, pitch, prev_img, g);
        /* dispose 0/1 = leave alone (default) */

        /* 2. snapshot canvas *after* dispose applied but *before* compose
         *    — this is what next frame's dispose=3 must restore to */
        gif_copy_canvas(prev_before, pitch, canvas, pitch, g);

        /* 3. compose this frame tile onto the persistent canvas */
        gif_compose_frame(canvas, pitch, gr, g);
```

- **Disposal 0/1**: leave the frame in place; the next frame draws on top. This is how most "only the changed rectangle" animations work.
- **Disposal 2**: clear *only the previous frame's rectangle* to the background, not the whole canvas (`gif_dispose_clear_prev`). A common bug in toy decoders is to clear everything.
- **Disposal 3**: put back what was there before the previous frame was drawn. One snapshot, `prev_before`, is enough, because only the state just before the previous frame is ever needed.

- **处置 0/1**：保留这一帧，下一帧画在它上面。大多数"只更新变化矩形"的动画都是这样工作的。
- **处置 2**：只把*上一帧的矩形*清成背景，而不是整张画布（`gif_dispose_clear_prev`）。简易解码器常见的错误是把整张都清掉。
- **处置 3**：恢复上一帧绘制之前的内容。一份快照 `prev_before` 就够了，因为只会用到上一帧绘制之前的那个状态。

What is "the background"? The spec says the background colour index of the screen descriptor, but browsers ignore it and use transparency. ffpic follows ffmpeg, which its reference frames come from: transparent when the frame has a transparent index or there is no global palette, otherwise the opaque background colour (`gif_background_pixel`).

"背景"是什么？规范说是屏幕描述符中的背景色编号，但浏览器忽略它，用的是透明。ffpic 遵循 ffmpeg 的做法（测试的参考帧就来自 ffmpeg）：如果该帧有透明编号或者没有全局调色板，就用透明；否则用不透明的背景色（`gif_background_pixel`）。

Drawing a frame (`gif_compose_frame`) is a palette lookup with two guards: pixels equal to the transparent index are skipped, so the canvas below shows through, and any pixel outside the canvas (`left + width > screen width`) is clipped instead of written out of bounds:

绘制一帧（`gif_compose_frame`）就是查调色板，外加两个保护：等于透明编号的像素被跳过，让下面的画布内容透出来；画布以外的像素（`left + width > screen width`）被裁剪掉，而不是越界写入：

```c
        for (int x = 0; x < W; x++) {
            int cx = L + x;
            if (cx < 0 || cx >= cw) continue;
            uint8_t idx = sr[x];
            if (have_transp && idx == transp_idx) continue;
            ...
            c = ct[idx];
            dr[cx*4+0] = c.b; dr[cx*4+1] = c.g;
            dr[cx*4+2] = c.r; dr[cx*4+3] = 0xFF;
        }
```

Each finished canvas is copied into a new `pic` and pushed with `file_enqueue_pic`. The delay becomes `delay_time * 10` milliseconds through `pic_set_duration`, and a frame without a GCE gets 100 ms. A delay of 0 is passed through as it is. If the bounded ring queue (64 frames) is full, the remaining frames are dropped with a message on stderr. A file with a single image takes a shortcut and is returned directly without the queue.

每张完成的画布被复制到一个新的 `pic` 中，用 `file_enqueue_pic` 入队。延迟通过 `pic_set_duration` 变成 `delay_time * 10` 毫秒，没有 GCE 的帧为 100 毫秒。延迟为 0 时原样传递。如果有界环形队列（64 帧）已满，剩下的帧会被丢弃，并在 stderr 上打印一条消息。只有一幅图像的文件走捷径，直接返回，不经过队列。

---

### Aside: the encoder side 题外话：编码端

ffpic can also write GIF (`./transcode --codec gif`). `GIF_encode` writes one GIF89a image:

ffpic 也能写 GIF（`./transcode --codec gif`）。`GIF_encode` 写出单幅图像的 GIF89a：

1. **Palette.** If the opaque pixels use at most 256 colours (255 when some pixel is transparent), `gif_exact_palette` keeps them exactly. Otherwise `gif_median_cut` builds a 5:5:5 histogram and repeatedly splits the most populated box at the pixel median of its longest axis. Each box then becomes one palette colour, and the pixels are Floyd–Steinberg dithered (7/16, 3/16, 5/16, 1/16 of the error to the neighbours).
2. **Transparency.** A pixel with alpha below 128 (`GIF_ALPHA_CUT`) gets the extra index `tindex`, declared in a Graphic Control Extension. GIF transparency is all or nothing.
3. **LZW.** `lzw_encode_gif` uses an open addressed hash of `(prefix code << 8) | byte` to find the longest match, and writes LSB first. The subtle part is the code width. The *decoder* adds its entries one code later than the encoder, and widens after an addition fills `1 << nbits`. So the encoder keeps a mirror of the decoder's table counter (`dnext`, `fresh`) and widens exactly when the decoder will. When its own table reaches 4095 it sends CLEAR and starts over.
4. **Framing.** The output is cut into sub-blocks of at most 255 bytes, followed by `00` and the trailer `3B`.

1. **调色板。** 如果不透明像素最多用到 256 种颜色（有透明像素时为 255），`gif_exact_palette` 原样保留。否则 `gif_median_cut` 建立一个 5:5:5 直方图，反复把像素最多的盒子沿最长轴在像素中位数处切开。每个盒子成为一种调色板颜色，然后对像素做 Floyd–Steinberg 抖动（误差按 7/16、3/16、5/16、1/16 分给相邻像素）。
2. **透明。** alpha 小于 128（`GIF_ALPHA_CUT`）的像素得到额外的编号 `tindex`，并在图形控制扩展中声明。GIF 的透明只有全有或全无。
3. **LZW。** `lzw_encode_gif` 用一个以 `(前缀码 << 8) | 字节` 为键的开放寻址哈希表查找最长匹配，并以 LSB 优先写出。微妙之处在于码宽。*解码端*比编码端晚一个码添加条目，并在一次添加填满 `1 << nbits` 后增宽。所以编码端维护一份解码端表计数的镜像（`dnext`、`fresh`），在解码端增宽的同一时刻增宽。当自己的表达到 4095 时，发送 CLEAR 重新开始。
4. **分块。** 输出被切成最多 255 字节的子块，后接 `00` 和结束符 `3B`。

`test_encode` round-trips the encoder through `lzw_decode_gif`, which is the cheapest way to catch an off-by-one in the width change: the two sides disagree on the very next code.

`test_encode` 用 `lzw_decode_gif` 对编码器做往返测试，这是发现码宽变化中差一错误最省力的办法：两端会在紧接着的下一个码上产生分歧。

---

### Summary 小结

- GIF is a list of labelled blocks; a GCE modifies only the next image.
- LZW sends dictionary indices; the dictionary is rebuilt by the decoder, one step behind the encoder, hence KwKwK.
- Code width grows from `n + 1` to 12 bits; GIF is LSB first, TIFF is MSB first with early change.
- Animation is composition on a persistent canvas, with the previous frame's disposal applied first.

- GIF 是一串带标签的块；GCE 只修饰紧随其后的图像。
- LZW 传送字典编号；字典由解码端重建，比编码端慢一步，因此会出现 KwKwK。
- 码宽从 `n + 1` 增长到 12 比特；GIF 是 LSB 优先，TIFF 是 MSB 优先并提前变宽。
- 动画是在一块持久画布上合成，每帧先执行上一帧的处置方法。

Next 下一课: [Lesson6](Lesson6), JPEG, the real start of image compression. JPEG，真正的图像压缩从这里开始。
