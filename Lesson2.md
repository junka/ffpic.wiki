First we need to parse the BMP format, see [BMP](BMP-format)
Header 14 bytes

```
#pragma pack(push, 2)
struct bmp_file_header {
    uint16_t magic; // "BM"
    uint32_t size;
    uint32_t reserved;
    uint32_t offset;
};
#pragma pack(pop)
```

InfoHeader 40 bytes

```
struct bmp_info_header {
    uint32_t size;                  // Size of this header (in bytes)
    int32_t width;                  // width of bitmap in pixels
    int32_t height;                 // width of bitmap in pixels
                                    //   (if positive, bottom-up, with origin in lower left corner)
                                    //   (if negative, top-down, with origin in upper left corner)
    uint16_t planes;                // No. of planes for the target device, this is always 1
    uint16_t bit_count;             // No. of bits per pixel
    uint32_t compression;           // 0 or 3 - uncompressed. 
    uint32_t size_image;
    int32_t x_pixels_per_meter;
    int32_t y_pixels_per_meter;
    uint32_t colors_used;
    uint32_t colors_important;
};
```

Well, for now it is good enough to parse the data from sample.bmp
```
    FILE *f = fopen(filename, "rb");
    fread(&b->file_header, sizeof(struct bmp_file_header ), 1, f);
    fread(&b->dib, sizeof(struct bmp_info_header), 1, f);

    for (int i = upper; i >= bottom; i += delta) {
        for(int j = 0; j < p->width; j ++) {
            uint8_t px, pxlo;
            if (b->dib.bit_count == 8) {
                px = fgetc(f);
            } else if (b->dib.bit_count == 4) {
                px = fgetc(f);
                pxlo = px & 0xF;
                px = (px >> 4) & 0xF;
            }
            struct bmp_color_entry *clr = b->palette + px;
            b->data[p->pitch * i + j * p->depth / 8] = clr->blue;
            b->data[p->pitch * i + j * p->depth / 8 + 1] = clr->green;
            b->data[p->pitch * i + j * p->depth / 8 + 2] = clr->red;
            if (p->depth == 32) {
                b->data[p->pitch * i + j * p->depth / 8 + 3] = clr->alpha;
            }
        }
    }
```


SDL2 is what we can use to easily draw picture.