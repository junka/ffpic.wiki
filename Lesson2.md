First we need to parse the BMP format, see [BMP](BMP-format) for format information.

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
            uint8_t px = fgetc(f);
            //when the image have color palette, lookup the color table.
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
That's it, we now have the pixels in the data array. Now we can feed the pixels to some module to display.
In case we have different bmp files with different depth or compression, the code should be modified accordingly.

---
SDL2 is what we can use to easily draw picture.



