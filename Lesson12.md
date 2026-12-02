continued from [Lesson11](Lesson11)

### Lesson12: HEIF spec, parse the format, encounter the standard

### Lesson12: HEIF 规范，解析格式，初遇国际标准

So far every format we met was described by one document of a few dozen pages: BMP, PNG, JPEG, WebP. HEIF is different. A `.heic` file from a phone is the meeting point of at least three ISO standards and one ITU recommendation, and none of them on its own tells you how to get a picture out. This lesson is about the container half: how the bytes are organised into boxes, how the boxes describe *items*, and how ffpic finds the HEVC bitstream it will hand to the decoder in [Lesson13](Lesson13).

到目前为止我们遇到的格式都由一份几十页的文档描述：BMP、PNG、JPEG、WebP。HEIF 不一样。手机拍出来的一个 `.heic` 文件，是至少三份 ISO 标准加一份 ITU 建议书的交汇点，其中任何一份单独拿出来都不能告诉你怎么得到一张图片。本课讲容器这一半：字节如何组织成 box，box 如何描述 *item*（项），以及 ffpic 如何找到将在 [Lesson13](Lesson13) 交给解码器的 HEVC 码流。

---

### Encounter the standard 初遇标准

The documents you need, and what each one owns:

你需要的文档，以及每份文档负责的部分：

| Document | Owns | ffpic code |
|---|---|---|
| ISO/IEC 14496-12 (ISOBMFF) | the box model, `ftyp`, `meta`, `iloc`, `iinf`, `iref`, `moov`/`stbl` | [format/basemedia.c](https://github.com/junka/ffpic/blob/main/format/basemedia.c) |
| ISO/IEC 23008-12 (HEIF) | image items, `iprp`/`ipco`/`ipma`, `ispe`, `pixi`, `irot`, `imir`, `auxC`, derived items `grid`/`iden`/`iovl`, brands `mif1`/`heic` | [format/mediaitem.c](https://github.com/junka/ffpic/blob/main/format/mediaitem.c), [format/heif.c](https://github.com/junka/ffpic/blob/main/format/heif.c) |
| ISO/IEC 14496-15 | how HEVC is stored: `hvcC` (8.3.3.1), length-prefixed NAL units | `read_hvcc_box` in heif.c |
| ITU-T H.265 | the HEVC bitstream itself | [Lesson13](Lesson13) - [Lesson15](Lesson15) |

An ISO standard reads differently from a tutorial. Expect the first pages to be Scope, Normative references and Terms; skip them on the first pass, but come back to the terms when a word like "item" or "entity" is used in a precise sense. Every box is then described in the same three parts: **Definition** (box type, container, mandatory or not, quantity), **Syntax** and **Semantics**. The syntax is written in a C-like "syntax description language", for example:

ISO 标准的读法和教程不同。开头几页是适用范围、规范性引用文件和术语定义；第一遍可以跳过，但当 "item"、"entity" 这样的词以精确含义出现时要回来查术语。之后每个 box 都按同样的三段描述：**Definition**（box 类型、所在容器、是否必需、数量）、**Syntax**（语法）和 **Semantics**（语义）。语法用一种类 C 的"语法描述语言"写成，例如：

```
aligned(8) class PrimaryItemBox extends FullBox('pitm', version, 0) {
    if (version == 0) { unsigned int(16) item_ID; }
    else              { unsigned int(32) item_ID; }
}
```

Read it as a recipe for a parser: `extends FullBox` means "first read the 12-byte full box header", `unsigned int(16)` means "read 16 bits big-endian", and the `if` on `version` is exactly the `if` you will write. The ffpic code is almost a transliteration:

把它当成解析器的配方来读：`extends FullBox` 表示"先读 12 字节的 full box 头"，`unsigned int(16)` 表示"读 16 位大端整数"，基于 `version` 的 `if` 正是你要写的那个 `if`。ffpic 的代码几乎就是逐字翻译：

```c
int
read_pitm_box(FILE *f, struct pitm_box *b)
{
    FFREAD_BOX_FULL(b, f, FOURCC2UINT('p', 'i', 't', 'm'));
    b->item_id = b->version ? read_u32(f) : read_u16(f);
    ...
}
```

Two practical warnings. First, clause numbers move between editions: comments in `basemedia.h` still say "see 8.44.3" for `iloc` (the 2005 numbering) while the current edition has it at 8.11.3, so always note which edition you are quoting. Second, the words matter: "shall" is a requirement a conforming file must meet, "should" is advice. A decoder may refuse a file that breaks a "shall", but it must never crash on one, because real files (and fuzzers) break them all the time.

两点实际提醒。第一，条款编号会随版本变化：`basemedia.h` 的注释里 `iloc` 仍写着 "see 8.44.3"（2005 版编号），而现行版本中它在 8.11.3，所以引用时要注明版本。第二，措辞很重要："shall" 是合规文件必须满足的要求，"should" 只是建议。解码器可以拒绝违反 "shall" 的文件，但绝不能因此崩溃，因为真实文件（以及模糊测试）经常违反它们。

---

### The box 盒子(box)

Everything in the file is a box (ISO/IEC 14496-12 4.2). A box is a size, a four character type, and a payload. Boxes nest, so the file is a tree.

文件里的一切都是 box（ISO/IEC 14496-12 4.2）。一个 box 由大小、四字符类型和负载组成。box 可以嵌套，所以整个文件是一棵树。

```
 Box                                     FullBox = Box + 4 bytes
+----------+----------+------------...   +----------+----------+-----+--------+-----...
| size u32 | type 4cc | payload           | size u32 | type 4cc | ver | flags  | payload
+----------+----------+------------...   +----------+----------+-----+--------+-----...
  size == 1 : a u64 largesize follows type     ver u8, flags u24
  size == 0 : box runs to the end of file
  type == 'uuid' : a 16 byte usertype follows
```

`size` counts the whole box including its header, which is what lets a parser skip a box it does not understand: seek `size` bytes from the start and you are at the next sibling. ffpic reads the header like this:

`size` 计算的是包括头部在内的整个 box，这正是解析器能跳过不认识的 box 的原因：从 box 起点向后移动 `size` 字节，就到了下一个兄弟 box。ffpic 这样读取头部：

```c
uint32_t
read_box(FILE *f, void * d)
{
    struct box* b = (struct box*)d;
    b->size = read_u32(f);
    FFREAD(&b->type, 4, 1, f);
    if (b->size == 1) {
        //large size
        b->size = read_u64(f);
    } else if (b->size == 0) {
        // last box, read to end of file
        ...
        b->size = end - cur + 8;
    }
    return b->type;
}
```

`read_full_box` adds one byte of version and 24 bits of flags. `probe_box` reads a header and seeks back, so a container loop can peek at the next child, `switch` on its type and call the matching reader; unknown types (including `uuid`, whose usertype ffpic never reads) fall into `default:` and are skipped by size.

`read_full_box` 额外读 1 字节 version 和 24 位 flags。`probe_box` 读完头部再退回去，这样容器循环可以先偷看下一个子 box，按类型 `switch` 调用对应的读取函数；不认识的类型（包括 ffpic 从不读取其 usertype 的 `uuid`）落入 `default:`，按大小跳过。

---

### ftyp and brands 文件类型与品牌

The first box is `ftyp`: a major brand, a minor version and a list of compatible brands. Brands are promises: `mif1` says "this file follows the HEIF image rules", `msf1` "image sequence rules", `heic` "the image is HEVC Main/Main Still Picture", `avif` "the image is AV1". `HEIF_probe` accepts the file when the major brand is one of `heic heix heis heim hevc hevx`, or when it is `mif1`/`msf1` and one of those appears among the compatible brands. `AVIF_probe` in [format/avif.c](https://github.com/junka/ffpic/blob/main/format/avif.c) does the same with `avif`/`avis`. That is all that separates the two formats at the container level. (One trap: `read_ftyp` reads 12 bytes into `struct ftyp_box`, so its `major_brand` field holds the type `'ftyp'` and `minor_version` holds the real major brand; `media_image_has_brand` says so in a comment.)

第一个 box 是 `ftyp`：主品牌、次版本号和兼容品牌列表。品牌是一种承诺：`mif1` 表示"本文件遵循 HEIF 图像规则"，`msf1` 表示"图像序列规则"，`heic` 表示"图像是 HEVC Main/Main Still Picture"，`avif` 表示"图像是 AV1"。当主品牌是 `heic heix heis heim hevc hevx` 之一，或者是 `mif1`/`msf1` 且兼容品牌里有上述之一时，`HEIF_probe` 就接受该文件。[format/avif.c](https://github.com/junka/ffpic/blob/main/format/avif.c) 中的 `AVIF_probe` 用 `avif`/`avis` 做同样的判断。在容器层面，两种格式的区别仅此而已。（一个陷阱：`read_ftyp` 把 12 字节读进 `struct ftyp_box`，所以其 `major_brand` 字段存的是类型 `'ftyp'`，`minor_version` 存的才是真正的主品牌；`media_image_has_brand` 的注释说明了这一点。）

---

### A real file 一个真实的文件

`picinfo` prints the tree. Here is `tests/data/quad_grid.heic`, a 64x64 picture made of four 32x32 HEVC tiles (output trimmed):

`picinfo` 会打印这棵树。下面是 `tests/data/quad_grid.heic`，一张由四个 32x32 HEVC 图块组成的 64x64 图片（输出有删减）：

```
ftyp  heic, compatible mif1
meta
 ├─ hdlr  handler_type = "pict"
 ├─ pitm  item_id = 5                      <- the primary item
 ├─ iloc  item 1..4: offset 663, length 55 <- where each item's bytes are
 │        item 5   : offset 718, length 8
 ├─ iinf  infe 1..4 type hvc1, infe 5 type grid
 ├─ iprp
 │   ├─ ipco  [1]colr [2]clli [3]ispe 32x32 [4]irot [5]pixi [6]hvcC [7]ispe 64x64
 │   └─ ipma  item 1..4 -> 1*,2,3,4*,5,6*   item 5 -> 7*   (* = essential)
 └─ iref  dimg: from 5 to 1,2,3,4
mdat  (the coded bytes)
```

Read it bottom-up as a decoder does. The primary item is 5. `iinf` says item 5 is a `grid`. `iref` says grid 5 is derived from items 1-4 (`dimg`). Each of 1-4 is an `hvc1` item whose properties include an `hvcC` (decoder configuration) and an `ispe` of 32x32. `iloc` says where in the file each item's bytes live. (All four tiles point at the same 55 bytes here: the test file reuses one coded tile.)

像解码器那样自底向上读：主 item 是 5。`iinf` 说 item 5 是 `grid`。`iref` 说 grid 5 由 item 1-4 派生（`dimg`）。1-4 每个都是 `hvc1` item，其属性包括 `hvcC`（解码器配置）和 32x32 的 `ispe`。`iloc` 指出每个 item 的字节在文件中的位置。（这里四个图块都指向同一段 55 字节：测试文件复用了同一个编码图块。）

The top level walk is `media_image_parse` in [format/mediaitem.c](https://github.com/junka/ffpic/blob/main/format/mediaitem.c). It reads `ftyp`, then loops: `meta` goes to `read_meta_box`, each `moov` to `read_moov_box`, everything else (including `mdat`) is skipped, because item bytes are reached later through `iloc` offsets. Finally `media_build_items` joins `iloc` entries with `iinf` entries by `item_id` into a flat `struct media_item` table.

顶层遍历在 [format/mediaitem.c](https://github.com/junka/ffpic/blob/main/format/mediaitem.c) 的 `media_image_parse` 里。它先读 `ftyp`，然后循环：`meta` 交给 `read_meta_box`，每个 `moov` 交给 `read_moov_box`，其他（包括 `mdat`）都跳过，因为 item 的字节稍后会通过 `iloc` 偏移去读。最后 `media_build_items` 按 `item_id` 把 `iloc` 条目和 `iinf` 条目合并成一张扁平的 `struct media_item` 表。

---

### Inside meta 深入 meta

`meta` (14496-12 8.11.1) is a FullBox. Its `hdlr` (8.4.3) must say `pict` for an image file. `pitm` (8.11.4) names the primary item: the picture to show by default. `iinf`/`infe` (8.11.6) list items: version 2 and 3 `infe` carry an `item_type` four-cc (`hvc1`, `av01`, `grid`, `iden`, `iovl`, `Exif`, `mime`) and an `item_protection_index`; ffpic treats a non-zero protection index as encrypted (`media_item_protected`) and will not decode it.

`meta`（14496-12 8.11.1）是一个 FullBox。其中的 `hdlr`（8.4.3）对图像文件必须是 `pict`。`pitm`（8.11.4）指定主 item：默认显示的那张图。`iinf`/`infe`（8.11.6）列出所有 item：版本 2 和 3 的 `infe` 带有一个四字符的 `item_type`（`hvc1`、`av01`、`grid`、`iden`、`iovl`、`Exif`、`mime`）和 `item_protection_index`；ffpic 把非零的保护索引视为加密（`media_item_protected`），不会解码它。

#### iloc: where the bytes are  iloc：字节在哪里

`iloc` (8.11.3) is the most "binary" box. Its field widths are themselves fields:

`iloc`（8.11.3）是最"二进制"的一个 box。它的字段宽度本身就是字段：

```
FullBox('iloc', version, 0)
 byte 0: offset_size(4) | length_size(4)          each 0, 4 or 8 bytes
 byte 1: base_offset_size(4) | index_size(4)       index_size only for v1/v2
 item_count               u16 (v0, v1) / u32 (v2)
 for each item:
   item_ID                u16 (v0, v1) / u32 (v2)
   reserved(12) construction_method(4)            only v1/v2
   data_reference_index   u16
   base_offset            base_offset_size bytes
   extent_count           u16
   for each extent:
     extent_index         index_size bytes        only v1/v2
     extent_offset        offset_size bytes
     extent_length        length_size bytes
```

An item may be split into several extents; its payload is the concatenation. The `construction_method` says what the offsets are relative to: 0 = the file, 1 = the `idat` box inside `meta`, 2 = other items. `media_item_read` implements 0 and 1 and refuses 2 with `-ENOTSUP` (there is a test sample, `hevc_method2.heic`, for exactly that). Note how it checks every extent against the size of the file or `idat` *before* allocating:

一个 item 可以分成多个 extent，其负载是它们的拼接。`construction_method` 指明偏移相对于什么：0 = 文件，1 = `meta` 内的 `idat` box，2 = 其他 item。`media_item_read` 实现了 0 和 1，对 2 返回 `-ENOTSUP`（有个测试样本 `hevc_method2.heic` 专门测这个）。注意它在分配内存*之前*就把每个 extent 与文件或 `idat` 的大小做了比对：

```c
    uint64_t limit = loc->construct_method == 0 ? file_size : idat_len;
    for (int i = 0; i < loc->extent_count; i++) {
        uint64_t at = loc->base_offset + loc->extents[i].extent_offset;
        uint64_t len = loc->extents[i].extent_length;

        if (at < loc->base_offset || at > limit || len > limit - at) {
            VERR(mediaitem, "item %u extent %d runs past the %s", ...);
            return -EINVAL;
        }
        ...
```

`at < loc->base_offset` catches unsigned wrap-around, and `len > limit - at` is the overflow-safe form of `at + len > limit`. Write bounds checks this way and they cannot be fooled by huge numbers.

`at < loc->base_offset` 用来捕获无符号回绕，`len > limit - at` 是 `at + len > limit` 不会溢出的写法。这样写边界检查，就不会被巨大的数值骗过。

---

### Properties: ipco and ipma 属性：ipco 与 ipma

HEIF (23008-12 9.3) separates *what* a property is from *who* has it. `iprp` holds `ipco`, an ordered list of property boxes, and `ipma`, which associates items with properties by **1-based** index into that list. Each association also has an `essential` bit: if a reader does not understand an essential property it must not show the item.

HEIF（23008-12 9.3）把属性*是什么*和*谁拥有它*分开。`iprp` 包含 `ipco`（一个有序的属性 box 列表）和 `ipma`（用指向该列表的**从 1 开始**的索引把 item 与属性关联起来）。每个关联还有一个 `essential` 位：如果读取器不理解某个 essential 属性，就不能显示该 item。

```
ipma entry:  item_ID  association_count  { essential(1) | property_index(7 or 15) } ...
             flags & 1 == 0 -> 1 byte per association, 7 bit index
             flags & 1 == 1 -> 2 bytes per association, 15 bit index
```

`read_ipma_box` normalises both widths to a 16-bit value with the essential bit at bit 15, and `media_item_property` turns "the `hvcC` of item 3" into a lookup:

`read_ipma_box` 把两种宽度统一成 16 位值，essential 位放在第 15 位；`media_item_property` 把"item 3 的 `hvcC`"变成一次查找：

```c
        for (int j = 0; j < ipma->entries[i].association_count; j++) {
            int idx = ipma->entries[i].property_index[j] & 0x7fff;
            ...
            if (idx < 1 || idx > ipco->n_property) {
                continue;
            }
            prop = ipco->property[idx - 1];
            if (prop && prop->type == fourcc) {
                return prop;
            }
        }
```

Because indices refer to positions, `read_ipco_box` must keep a slot even for properties it does not decode (like `clli` above); its `default:` branch stores a bare `struct box` for that reason. The properties ffpic understands:

由于索引指的是位置，`read_ipco_box` 即使遇到不解码的属性（比如上面的 `clli`）也必须为它保留一个槽位；它的 `default:` 分支正是为此存了一个只有头部的 `struct box`。ffpic 能理解的属性有：

| Property | Spec | Meaning | Used by |
|---|---|---|---|
| `hvcC` | 14496-15 8.3.3.1 | HEVC decoder configuration: profile, chroma format, bit depth, `lengthSizeMinusOne`, and arrays of VPS/SPS/PPS NAL units | `read_hvcc_box`, `decode_hvc1` |
| `ispe` | 23008-12 6.5.3 | image width/height | picture allocation |
| `pixi` | 23008-12 6.5.6 | channels and bits per channel | printed |
| `colr` | 14496-12 12.1.5 | `nclx` (primaries, transfer, matrix, full range) or an ICC profile (`prof`/`rICC`) | `heif_apply_color`, `heif_colr_override` |
| `auxC` | 23008-12 6.5.8 | auxiliary type URN, e.g. alpha or depth | `media_aux_is_alpha` |
| `irot`/`imir`/`clap` | 23008-12 6.5.10, 6.5.12; 14496-12 12.1.4 | rotate by 90° steps, mirror, crop to a clean aperture | `packed_apply_transforms` |
| `pasp` | 14496-12 12.1.4 | pixel aspect ratio | parsed, does not move pixels |

`hvcC` deserves a closer look because it is the bridge to [Lesson13](Lesson13). After a 23-byte fixed header it holds arrays of parameter set NAL units, each prefixed by a 16-bit length. `read_hvcc_box` hands every one of them to the HEVC parser at container-read time, so by the time an item is decoded its `struct hevc_param_set hps` already holds parsed VPS/SPS/PPS. `lengthSizeMinusOne + 1` tells how many bytes prefix each NAL unit inside the item payload (usually 4).

`hvcC` 值得细看，因为它是通往 [Lesson13](Lesson13) 的桥梁。在 23 字节的固定头之后，它存放若干参数集 NAL 单元数组，每个 NAL 前有一个 16 位长度。`read_hvcc_box` 在读取容器时就把它们逐个交给 HEVC 解析器，因此等到解码 item 时，它的 `struct hevc_param_set hps` 里已经有解析好的 VPS/SPS/PPS。`lengthSizeMinusOne + 1` 指出 item 负载中每个 NAL 单元前缀的字节数（通常是 4）。

Transformative properties are applied in `ipma` order, as the spec requires (rotate-then-mirror is not mirror-then-rotate). `packed_apply_transforms` in basemedia.c walks the item's associations and applies `irot`, `imir` and `clap` to the decoded BGRA picture one by one.

变换类属性按 `ipma` 中的顺序应用，这是规范的要求（先旋转再镜像不等于先镜像再旋转）。basemedia.c 中的 `packed_apply_transforms` 遍历该 item 的关联，对解码后的 BGRA 图像逐个应用 `irot`、`imir` 和 `clap`。

---

### iref: how items relate  iref：item 之间的关系

`iref` (14496-12 8.11.12) is a list of typed edges `from_item_ID -> to_item_ID[]`. The edge types that matter for pictures:

`iref`（14496-12 8.11.12）是一组带类型的边 `from_item_ID -> to_item_ID[]`。与图像有关的边类型有：

```
thmb  thumbnail  --thmb-->  master picture        (skip the thumbnail when listing pictures)
auxl  alpha item --auxl-->  colour picture        (auxC says urn:...:alpha)
prem  colour     --prem-->  alpha                 (colour samples are premultiplied)
cdsc  Exif/XMP   --cdsc-->  picture               (metadata describes the picture)
dimg  derived    --dimg-->  inputs                (grid tiles, iden source, iovl layers)
```

The direction is easy to get wrong: for `auxl` and `thmb` the edge starts at the *helper* item and points at the main picture, while for `dimg` it starts at the *derived* item and points at its inputs. That is why `is_aux_item` and `is_thumbnail` test `from_item_id == id`, while `is_grid_tile` tests the `to_item_ids`.

方向很容易搞错：对 `auxl` 和 `thmb`，边从*辅助* item 出发指向主图；而对 `dimg`，边从*派生* item 出发指向其输入。因此 `is_aux_item` 和 `is_thumbnail` 判断的是 `from_item_id == id`，而 `is_grid_tile` 判断的是 `to_item_ids`。

For alpha, `heif_apply_item_alpha` follows the `auxl` edge, checks the `auxC` URN, decodes the alpha item as an ordinary monochrome HEVC picture and merges it into the alpha channel.

对于 alpha，`heif_apply_item_alpha` 沿着 `auxl` 边找到 alpha item，检查 `auxC` 的 URN，把它当作普通的单色 HEVC 图像解码，然后合并到 alpha 通道。

#### Derived items: grid, iden, iovl  派生 item

Derived items (23008-12 6.6.2) have no coded data of their own; their payload is a tiny description. A `grid` payload is:

派生 item（23008-12 6.6.2）没有自己的编码数据，它的负载只是一小段描述。`grid` 的负载是：

```
version u8 | flags u8 | rows_minus_one u8 | columns_minus_one u8 |
output_width, output_height : u16 each if (flags & 1) == 0, else u32 each
```

`decode_grid_items` finds the `dimg` reference whose `ref_count` equals `rows * cols`, decodes tile `j`, and copies it to `((j % cols) * tile_w, (j / cols) * tile_h)`, clipping the right and bottom edges to the output size. An `iden` item is "the same picture, with different properties" (typically an extra `irot` or `clap`); an `iovl` places several inputs on a canvas filled with a background colour, each at a signed offset (`media_iovl_parse`, `media_canvas_blit`). Since derived items can reference other derived items, `heif_decode_item` recurses, and `MEDIA_MAX_DERIVED_DEPTH` (8) stops a file that makes an item reference itself.

`decode_grid_items` 找到 `ref_count` 等于 `rows * cols` 的那条 `dimg` 引用，解码第 `j` 个图块，复制到 `((j % cols) * tile_w, (j / cols) * tile_h)`，右边和下边按输出尺寸裁剪。`iden` item 是"同一张图，但属性不同"（通常多了 `irot` 或 `clap`）；`iovl` 把多个输入放到一块用背景色填充的画布上，每个输入有一个带符号的偏移（`media_iovl_parse`、`media_canvas_blit`）。由于派生 item 可以引用其他派生 item，`heif_decode_item` 是递归的，`MEDIA_MAX_DERIVED_DEPTH`（8）防止文件让某个 item 引用自身导致无限递归。

The whole still-image path, from file to pixels:

从文件到像素，整个静态图像路径：

```
HEIF_load
 ├─ media_image_parse      ftyp, meta (hdlr pitm iloc iinf iprp iref idat), moov
 │    └─ read_hvcc_box     VPS/SPS/PPS parsed into hvcC.hps            -> Lesson13
 ├─ media_image_collect_metadata   Exif / XMP / thumbnail of the primary
 └─ decode_items
      ├─ media_item_read   join extents into items[i].data
      └─ decode_primary_item
           ├─ hvc1 : decode_hvc1(data, len, ..., &conf->hps, lengthSizeMinusOne+1)
           ├─ grid : decode_grid_items -> HEIF_load_one per tile
           └─ iden/iovl : heif_decode_item (recursive)
         then colour (colr), alpha (auxl), transforms (irot/imir/clap)
```

---

### Image sequences: moov 图像序列：moov

A HEIF file with brand `msf1` may also carry a track, exactly like an MP4 video. The path is `moov / trak / mdia / minf / stbl`, and the sample tables in `stbl` (14496-12 8.5-8.7) answer "where is sample *n* and how long does it last":

品牌为 `msf1` 的 HEIF 文件还可以带一个轨道，和 MP4 视频完全一样。路径是 `moov / trak / mdia / minf / stbl`，`stbl` 中的样本表（14496-12 8.5-8.7）回答"第 *n* 个样本在哪里、持续多久"：

```
stsd  sample entry 'hvc1'/'hev1' containing its own hvcC (+ optional colr, clap)
stsz  size of every sample
stsc  samples per chunk, as runs: (first_chunk, samples_per_chunk)
stco  file offset of every chunk   (co64: 64 bit version)
stts  durations, as runs: (sample_count, sample_delta) in mdhd timescale units
```

`media_collect_samples` turns these run-length tables into a flat array of `{offset, size, duration_ms}`: walk the chunks, ask `stsc` how many samples the chunk holds, and lay the samples back to back from the chunk offset using `stsz`. `decode_moov` then decodes each sample with the track's `hvcC`, composites an alpha track (handler `auxv`) with the same sample count if there is one, and applies `clap` and the `tkhd` matrix.

`media_collect_samples` 把这些游程表展开成 `{offset, size, duration_ms}` 的扁平数组：遍历 chunk，向 `stsc` 询问该 chunk 有几个样本，然后从 chunk 偏移开始按 `stsz` 依次排列样本。`decode_moov` 再用轨道的 `hvcC` 解码每个样本，若存在样本数相同的 alpha 轨道（handler 为 `auxv`）则合成进去，并应用 `clap` 和 `tkhd` 矩阵。

Limits, from README "Known Limitations": only all-intra sequences decode (an inter-coded sample fails the whole track, as the comment "an inter-coded sample poisons the whole sequence" says), and `edts` edit lists, `sdtp` and multi-track grids are ignored.

限制（见 README 的 "Known Limitations"）：只有全帧内编码的序列能解码（任一帧间编码样本会使整个轨道失败，正如注释 "an inter-coded sample poisons the whole sequence" 所说），`edts` 编辑列表、`sdtp` 和多轨道 grid 都被忽略。

---

### AVIF shares the container  AVIF 共用容器

Everything above, except `hvcC` and the call into the HEVC decoder, is codec agnostic, and lives in `mediaitem.c`/`basemedia.c`. AVIF uses the same `media_image_parse`, the same `iloc`/`ipma`/`iref` lookups and the same transform code; it just asks for `av1C` instead of `hvcC` and hands the payload to the AV1 decoder. That is the real lesson of ISOBMFF: learn the container once and you can read HEIF, AVIF, MP4 and 3GP.

上面的一切，除了 `hvcC` 和调用 HEVC 解码器之外，都与编解码器无关，位于 `mediaitem.c`/`basemedia.c` 中。AVIF 使用同一个 `media_image_parse`、同样的 `iloc`/`ipma`/`iref` 查找和同样的变换代码，只是查找的是 `av1C` 而不是 `hvcC`，并把负载交给 AV1 解码器。这才是 ISOBMFF 真正的意义：学会一次容器，就能读 HEIF、AVIF、MP4 和 3GP。

Aside: [format/heif_write.c](https://github.com/junka/ffpic/blob/main/format/heif_write.c) does the reverse, wrapping one HEVC still into the smallest valid file. Nested sizes are handled by writing a zero size in `box_begin`, and patching it in `box_end` once the box is complete; the `iloc` extent offset is patched the same way when `mdat` begins.

旁注：[format/heif_write.c](https://github.com/junka/ffpic/blob/main/format/heif_write.c) 做反向工作，把一个 HEVC 静态图包装成最小的合法文件。嵌套大小的处理方法是：在 `box_begin` 里先写 0 作为大小，等 box 写完后在 `box_end` 中回填；`iloc` 的 extent 偏移也在 `mdat` 开始时用同样方式回填。

---

### Defensive parsing: what the fuzzer taught  防御式解析：模糊测试教会我们的

A box parser trusts sizes and counts that come from the file. `tests/fuzz_decode.py` mutates every sample and fails on a crash, sanitizer report or hang; each input that found a bug is kept in `tests/data/fuzz/` and replayed by `test_fuzz_regress`. The container ones read like a list of mistakes every ISOBMFF parser makes once:

box 解析器信任来自文件的大小和计数。`tests/fuzz_decode.py` 对每个样本做变异，遇到崩溃、sanitizer 报告或卡死就判定失败；每个触发过 bug 的输入都保存在 `tests/data/fuzz/` 中，由 `test_fuzz_regress` 重放。其中与容器相关的那些，读起来就像每个 ISOBMFF 解析器都会犯一次的错误清单：

| Fuzz input | What went wrong | Fix |
|---|---|---|
| `heif_toplevel_bad_box_size.heic` | `probe_box` returned size 0 for a bad box; `left -= 0` looped forever | stop when `b.size < 8 \|\| b.size > left` |
| `heif_iloc_huge_counts.heic` | `item_count`/`extent_count` from the file drove gigabyte allocations | `fit_count` clamps a count to what the rest of the file can hold |
| `heic_ipma_count_past_box.heic` | `ipma` entries read past the box into the next one (a hang with 2.3M log lines) | bound both counts by the box, then seek to the box end |
| `avif_iinf_entry_not_infe.avif` | a non-`infe` child parsed as `infe` | `probe_box` first, stop at the first non-`infe` |
| `avif_iref_child_overruns.avif` | an `iref` child larger than its parent | walk children by declared size, stop on overrun |
| `heif_mdhd_wrong_box.heic` | a type mismatch hit `assert()` (abort, or silent misparse in release) | `FFREAD_BOX_ST`/`FFREAD_BOX_FULL` return `-EINVAL` |
| `heif_ispe_huge_width.heic`, `heif_item_ispe_huge.heic` | `ispe` of 4 billion pixels | cap width/height at 65536 and area at 2^28 |

The pattern behind all of them: **every number read from the file is an upper bound claimed by an attacker, never a fact.** Clamp counts by the bytes actually left (`fit_count`), compute a child's end from its parent and never step past it, subtract only after comparing, and turn "impossible" cases into `-EINVAL` instead of `assert`. The commit messages of `ca4d6f7` ("format: bound every count and size the ISOBMFF parsers read") and `4482c4c` ("basemedia: keep ipma reads inside the box") are worth reading in full.

所有这些背后的规律是：**从文件读出的每个数字都只是攻击者声称的上限，而不是事实。** 用实际剩余的字节数来限制计数（`fit_count`），用父 box 计算子 box 的结束位置且绝不越过，先比较再做减法，把"不可能"的情况变成 `-EINVAL` 而不是 `assert`。提交 `ca4d6f7`（"format: bound every count and size the ISOBMFF parsers read"）和 `4482c4c`（"basemedia: keep ipma reads inside the box"）的提交说明值得完整读一遍。

---

We now have, for the primary item, a byte buffer of length-prefixed NAL units and a set of parameter sets from `hvcC`. What those bytes mean is the subject of the next standard: ITU-T H.265.

现在，对于主 item，我们已经拿到一段由带长度前缀的 NAL 单元组成的字节缓冲区，以及来自 `hvcC` 的一组参数集。这些字节的含义，是下一份标准 ITU-T H.265 的主题。

Next: [Lesson13](Lesson13)

下一课：[Lesson13](Lesson13)
