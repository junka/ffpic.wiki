see [PNG spec](https://www.w3.org/TR/2003/REC-PNG-20031110/)

Try not to repeat the PNG spec here.

# format structure

The PNG data stream consists of a PNG signature (see 5.2: [PNG signature](https://www.w3.org/TR/2003/REC-PNG-20031110/#5PNG-file-signature)) followed by a sequence of chunks (see clause 11: [Chunk specifications](https://www.w3.org/TR/2003/REC-PNG-20031110/#11Chunks)). Each chunk has a chunk type which specifies its function.

The first eight bytes of a PNG datastream always contain the following (decimal) values:

   137 80 78 71 13 10 26 10

There are 18 chunk types defined in this International Standard. Chunk types are four-byte sequences.
The first four are termed critical chunks, which shall be understood and correctly interpreted according to the provisions of this International Standard. These are:

- [IHDR](https://www.w3.org/TR/2003/REC-PNG-20031110/#11IHDR): image header, which is the first chunk in a PNG datastream.
- [PLTE](https://www.w3.org/TR/2003/REC-PNG-20031110/#11PLTE): palette table associated with indexed PNG images.
- [IDAT](https://www.w3.org/TR/2003/REC-PNG-20031110/#11IDAT): image data chunks.
- [IEND](https://www.w3.org/TR/2003/REC-PNG-20031110/#11IEND): image trailer, which is the last chunk in a PNG datastream.

The `IHDR` chunk shall be the first chunk in the PNG datastream. It contains:
field| length
-- | --
Width | 4 bytes
Height | 4 bytes
Bit depth | 1 byte
Colour type | 1 byte
Compression method | 1 byte
Filter method | 1 byte
Interlace method | 1 byte


All png integers are in network byte orders. [byteorder](https://www.w3.org/TR/2003/REC-PNG-20031110/#7Integers-and-byte-order)


Won't list all. parse the structure like
```

    fread(&length, 1, sizeof(uint32_t), f);
    fread(&chunk_type, 1, sizeof(uint32_t), f);
    length = ntohl(length);

    while(length && chunk_type != CHARS2UINT("IEND")) {
        crc32 = init_crc32((uint8_t*)&chunk_type, sizeof(uint32_t));
        switch (chunk_type) {
            case CHARS2UINT("IHDR"):
                fread(&b->ihdr, 1, sizeof(struct png_ihdr), f);
                crc32 = update_crc(crc32, (uint8_t *)&b->ihdr, sizeof(struct png_ihdr));
                b->ihdr.width = ntohl(b->ihdr.width);
                b->ihdr.height = ntohl(b->ihdr.height);
                break;
            case CHARS2UINT("PLTE"):
                b->palette = malloc(length);
                fread(b->palette, sizeof(struct color), length/sizeof(struct color), f);
                crc32 = update_crc(crc32, (uint8_t *)b->palette, length);
                break;
            case CHARS2UINT("IDAT"):

```

# decompress
PNG compression method 0 is deflate/inflate compression with a sliding window (which is an upper bound on the distances appearing in the deflate stream) of at most 32768 bytes. Deflate compression is an LZ77 derivative.

We can use libz to uncompress the iDAT segments. Or we should write a simple lz77 decoder.

# Filtering

This needs a little more work to understand the PNG scan lines.

PNG allows for a number of filter methods. All the reduced images in an interlaced image shall use a single filter method. Only filter method 0 is defined by this International Standard.


