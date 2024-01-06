Lesson3: RLE compression for BMP

[RLE](https://en.wikipedia.org/wiki/Run-length_encoding)

put it in few words 

for original data like 
```WWWWWWWWWWWWBWWWWWWWWWWWWBBBWWWWWWWWWWWWWWWWWWWWWWWWBWWWWWWWWWWWWWW```

count the repeated words and save data as
```12W1B12W3B24W1B14W```

---

In the last lesson, we treat BMP as non-compressed RGB data, just read the data and feed it to SDL api for display.

However for a bmp, it could use RLE for compression. 

For a bmp with palette, especially when it is a greyscale picture. The pixels data is the index number of color table entries.

For RLE in bmp format, see the last part of [BMP](https://github.com/junka/ffpic/wiki/BMP-format). 

For 8 bit RLE pseudo code is like:
```
read first byte as n
if n > 0:
    read 1 byte and repeat it as pixels
else if n == 0:
    read 1 byte as c
    if c == 0:
        end of line
    else if c == 1:
        end of image
    else if c == 2:
        read 1 byte as right shift in image
        read 1 byte as down shift in image
    else:
        absolute mode, read c bytes and each as one pixel
        read (4 - c % 4) % 4 bytes so aligned to 4 bytes
```

decode it like below

```

void RLE8_decode(uint8_t *com, int len, uint8_t *data, int pitch, int height,
                 struct color_table_entry *ct) {
    int p = 0;
    int y = height ? height -1 : 0;
    int x = 0;
    int delta = height ? -1: 1;
    while (p < len) {
        uint8_t n = com[p++];
        if (n > 0) {
            uint8_t px = com[p++];
            for (int i = 0; i < n; i++) {
                data[y * pitch + x * 4] = ct[px].blue;
                data[y * pitch + x * 4 + 1] = ct[px].green;
                data[y * pitch + x * 4 + 2] = ct[px].red;
                data[y * pitch + x * 4 + 3] = 0xFF;
                printf("%02x ", px);
                x ++;
                if (x * 4 >= pitch) {
                    x = 0;
                    y+= delta;
                }
            }
        } else {
            uint8_t c = com[p++];
            if (c == 0) {
                printf("\n");
                y+= delta;
                x = 0;
            } else if (c == 1) {
                return;
            } else if (c == 2) {
                x += com[p++];
                y += com[p++]* delta;
            } else {
                for (int i = 0; i < c; i++) {
                    uint8_t px = com[p++];
                    data[y * pitch + x * 4] = ct[px].blue;
                    data[y * pitch + x * 4 + 1] = ct[px].green;
                    data[y * pitch + x * 4 + 2] = ct[px].red;
                    data[y * pitch + x * 4 + 3] = 0xFF;
                    printf("%02x ", px);
                    x++;
                    if (4 *x >= pitch) {
                        x = 0;
                        y+= delta;
                    }
                }
                for (int i = 0; i < (4 - c % 4) % 4; i++) {
                    p++;
                }
            }
        }
    }
}
```
---
For RLE 4bit compression, it also uses encoded and absolute modes. 

In **encoded mode**, the first byte of the pair contains the number of pixels to be drawn using the color indexes in the second byte. **The second byte contains two color indexes**, one in its high-order nibble (that is, its low-order four bits) and one in its low-order nibble. The first of the pixels is drawn using the color specified by the high-order nibble, the second is drawn using the color in the low-order nibble, the third is drawn with the color in the high-order nibble, and so on, until all the pixels specified by the first byte have been drawn.

In **absolute mode**, the first byte contains zero, the second byte contains the number of color indexes that follow, and subsequent bytes contain color indexes in their high- and low-order nibbles, one color index for each pixel. In absolute mode, each run must be aligned on a word boundary. The end-of-line, end-of-bitmap, and delta escapes also apply to BI_RLE4.


An example is  ```03 04 05 06 00 06 45 56 67 00 04 78 00 02 05 01 04 78 00 00 09 1E 00 01```
This bitmap is interpreted as follows:

- 03 04: Encoded mode, specifying 3 pixels with the value in 0x04, the pixels are 0, 4, 0.
- 05 06: Encoded mode, specifying 5 pixels with the value in 0x06, the pixels are 0, 6, 0, 6, 0
- 00 06 45 56 67 00: Absolute mode, specifying 6 pixels with the values 4, 5, 5, 6, 6, 7 padded to a word boundary.
- 04 78: Encoded mode, specifying 4 pixels with the value in 0x78. the pixels are 7, 8, 7, 8
- 00 02 05 01: Encoded mode, specifying a new relative position 5 pixels to the right and 1 line down.
- 04 78: Encoded mode, specifying 4 pixels with the value in 0x78, the pixels are 7, 8, 7, 8
- 00 00: Encoded mode, specifying the end of a line.
- 09 1E: Encoded mode, specifying 9 pixels with the value in 0x1E, the pixels are 1 E 1 E 1 E 1 E 1
- 00 01: Encoded mode, specifying the end of the bitmap.



For 4 bit RLE pseudo code is like:

```
read first byte as n
if n > 0:
    read 1 byte split to and hi and lo, and repeat it as pixels in turn
else if n == 0:
    read 1 byte as c
    if c == 0:
        end of line
    else if c == 1:
        end of image
    else if c == 2:
        read 1 byte as right shift in image
        read 1 byte as down shift in image
    else:
        absolute mode, read (c+1)/2 bytes and split each to hi and lo as pixels
        read (4 - ((c+1)/2) % 4) % 4 bytes so aligned to 4 bytes

```


Then feed the decoded data to SDL for display.

This lesson shows that BMP could use RLE for compression. It is a start in image compression.

