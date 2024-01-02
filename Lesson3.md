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

see the last part of [BMP](https://github.com/junka/ffpic/wiki/BMP-format). encode mode needs two bytes.

decode it like below
```

int RLE8_decode(uint8_t *data)
{
    static int buffer_len = 0;
    static uint8_t buffer[256];
    static int n = 0;
    if (data)
        buffer[buffer_len++] = *data;

    if (buffer_len < 2) {
        return -1; /* buffering*/
    }
    uint8_t first = buffer[0];
    uint8_t second = buffer[1];
    if (first == 0) {
        if (second > 2 && buffer_len < second + 4 - second % 4 + 2) {
            return -1; /* buffering */
        } else if (second == 2 && buffer_len < 4) {
            return -1;
        }
    }

    if (first > 0) {
        /* Encoded Mode */
        if (n == 0) {
            n = first;
        }
        n --;
        if (n == 0) {
            buffer_len = 0;
        }
        return second;
    }

    /* Absolute Mode */
    if (second > 2) {
        if (n == 0) {
            n = second;
        }
        n --;
        if (n == 0) {
            buffer_len = 0;
        }
        return buffer[1 + second - n];
    }

    /* escape */
    switch (second) {
        case 0:
            /* end of line */
            buffer_len = 0;
            return -257;
        case 1:
            /* end of bitmap */
            buffer_len = 0;
            return -258;
        case 2:
            if (n == 0)
                n = 2;
            /*  delta */
            n --;
            if (n == 0) {
                buffer_len = 0;
            }
            return - buffer[1+ 2 - n];
        default:
            break;
    }
    return -1;
}


int RLE4_decode(uint8_t *data)
{
    static int buffer_len = 0;
    static uint8_t buffer[256];
    static int n = 0;
    if (data)
        buffer[buffer_len++] = *data;

    if (buffer_len < 2) {
        return -1; /* buffering*/
    }

    uint8_t first = buffer[0];
    uint8_t second = buffer[1];
    uint8_t second_h = buffer[1] >> 4;
    uint8_t second_l = buffer[1] & 0xf;

    if (first == 0) {
        if (second > 2 && buffer_len < second/2 + 4 - (second/2) % 4 + 2) {
            return -1; /* buffering */
        } else if (second == 2 && buffer_len < 4) {
            return -1;
        }
    }

    if (first > 0) {
        /* Encoded Mode */
        if (n == 0) {
            n = first;
        }
        n --;
        if (n == 0) {
            buffer_len = 0;
        }
        return (first - n) % 2 ? second_h : second_l;
    }

    /* Absolute Mode */
    if (second > 2) {
        if (n == 0) {
            n = second;
        }
        n --;
        if (n == 0) {
            buffer_len = 0;
        }
        return (buffer[1 + (second - n)/2 + (second - n) % 2] >> 4 * ((second - n) % 2))& 0xF;
    }

    /* escape */
    switch (second) {
        case 0:
            /* end of line */
            buffer_len = 0;
            return -257;
        case 1:
            /* end of bitmap */
            buffer_len = 0;
            return -258;
        case 2:
            if (n == 0)
                n = 2;
            /*  delta */
            n --;
            if (n == 0) {
                buffer_len = 0;
            }
            return - buffer[1+ 2 - n];
        default:
            break;
    }

    return -1;
}

```


Then feed the decoded data to SDL for display.

This lesson shows that BMP could use RLE for compression. It is a start in image compression.

