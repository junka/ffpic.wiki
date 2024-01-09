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

Bit depth is a single-byte integer giving the number of bits per sample or per palette index (not per pixel).

All png integers are in network byte orders. [byteorder](https://www.w3.org/TR/2003/REC-PNG-20031110/#7Integers-and-byte-order)


Won't list all. parse the structure like
```

    fread(&length, 1, sizeof(uint32_t), f);
    fread(&chunk_type, 1, sizeof(uint32_t), f);
    length = ntohl(length);

    while(length && chunk_type != CHARS2UINT("IEND")) {
        switch (chunk_type) {
            case CHARS2UINT("IHDR"):
                fread(&b->ihdr, 1, sizeof(struct png_ihdr), f);
                b->ihdr.width = ntohl(b->ihdr.width);
                b->ihdr.height = ntohl(b->ihdr.height);
                break;
            case CHARS2UINT("PLTE"):
                b->palette = malloc(length);
                fread(b->palette, sizeof(struct color), length/sizeof(struct color), f);
                break;
            case CHARS2UINT("IDAT"):

            ...
        }
        
        fread(&crc, 1, sizeof(uint32_t), f);
        fread(&length, 1, sizeof(uint32_t), f);
        fread(&chunk_type, 1, sizeof(uint32_t), f);
        length = ntohl(length);
    }
    fread(&crc, 1, sizeof(uint32_t), f);

```

In a PNG file, the concatenation of the contents of all the IDAT chunks makes up a zlib datastream.


# decompress
PNG compression method 0 is deflate/inflate compression with a sliding window (which is an upper bound on the distances appearing in the deflate stream) of at most 32768 bytes. Deflate compression is an LZ77 derivative.

We can use libz to uncompress the iDAT segments. Or we should write a simple lz77 decoder.

For lz77 algorithm， the paper is _A Universal Algorithm for Sequential Data Compression_

LZ77 maintains a sliding window during compression. A quick reference from [wiki](https://en.wikipedia.org/wiki/LZ77_and_LZ78)

LZ77 preseudo code
```
while input is not empty do
    match := longest repeated occurrence of input that begins in window
    
    if match exists then
        d := distance to start of match
        l := length of match
        c := char following match in input
    else
        d := 0
        l := 0
        c := first char of input
    end if
    
    output (d, l, c)
    
    discard l + 1 chars from front of window
    s := pop l + 1 chars from front of input
    append s to back of window
repeat
```

PNG will use a LZ77 derivative. see [deflate](https://www.w3.org/TR/PNG-Compression.html)

### see [ZLIB Compressed Data Format Specification](https://www.ietf.org/rfc/rfc1950.txt)

```
	  0   1
         +---+---+
         |CMF|FLG|   (more-->)
         +---+---+
(if FLG.FDICT set)

           0   1   2   3
         +---+---+---+---+
         |     DICTID    |   (more-->)
         +---+---+---+---+

         +=====================+---+---+---+---+
         |...compressed data...|    ADLER32    |
         +=====================+---+---+---+---+
```
CMF (Compression Method and flags):

  * bits 0 to 3  CM     Compression method(CM = 8 denotes the "deflate" compression method with a window size up to 32K. )
  * bits 4 to 7  CINFO  Compression info (For CM = 8, CINFO is the base-2 logarithm of the LZ77 window size, minus eight (CINFO=7 indicates a 32K window size). 

FLG (FLaGs)

  - bits 0 to 4  FCHECK  check bits for CMF and FLG (must be (CMF * 256 + FLG))
  - bit  5       FDICT   preset dictionary (tell us if DICTID in other words preset dictionary exists, PNG did not require)
  - bits 6 to 7  FLEVEL  compression level (not needed for decompression; it is there to indicate if recompression might be worthwhile.)


So we will have to read 2 bytes header and 4 tailer for PNG iDAT stream. The rest data is in deflate compressed data.

### see [DEFLATE Compressed Data Format Specification](https://www.ietf.org/rfc/rfc1951.txt)

```
Each block of compressed data begins with 3 header bits containing the following data:
    first bit       BFINAL  (set if and only if this is the last block of the data set)
    next 2 bits     BTYPE   (specifies how the data are compressed)
            00 - no compression
            01 - compressed with fixed Huffman codes
            10 - compressed with dynamic Huffman codes
            11 - reserved (error)
    
```

```
    do
        read block header from input stream.
        if stored with no compression
            skip any remaining bits in current partially processed byte
            read LEN and NLEN (see next section)
            copy LEN bytes of data to output
        otherwise
            if compressed with dynamic Huffman codes
                read representation of code trees
            loop (until end of block code recognized)
                decode literal/length value from input stream
                if value < 256
                    copy value (literal byte) to output stream
                otherwise
                    if value = end of block (256)
                        break from loop
                    otherwise (value = 257..285)
                        decode distance from input stream

                        move backwards distance bytes in the output
                        stream, and copy length bytes from this
                        position to the output stream.
            end loop
    while not last block
```


So here we have one more step left to display the data.

# [Filter](https://www.w3.org/TR/2003/REC-PNG-20031110/#9FtIntro)

This needs a little more work to understand the PNG scan lines.

PNG allows for a number of filter methods. Only filter method 0 is defined by this International Standard.
Filter method 0 provides a set of five filter types, and individual scanlines in each reduced image may use different filter types.


Type | Name | Filter Function | Reconstruction Function
-- | -- | -- | --
0 | None | Filt(x) = Orig(x) | Recon(x) = Filt(x)
1 | Sub | Filt(x) = Orig(x) - Orig(a) | Recon(x) = Filt(x) + Recon(a)
2 | Up | Filt(x) = Orig(x) - Orig(b) | Recon(x) = Filt(x) + Recon(b)
3 | Average | Filt(x) = Orig(x) - floor((Orig(a) + Orig(b)) / 2) | Recon(x) = Filt(x) + floor((Recon(a) + Recon(b)) / 2)
4 | Paeth | Filt(x) = Orig(x) - PaethPredictor(Orig(a), Orig(b), Orig(c)) | Recon(x) = Filt(x) + PaethPredictor(Recon(a), Recon(b), Recon(c))

* a	the byte corresponding to x in the pixel immediately before the pixel containing x (or the byte immediately before x, when the bit depth is less than 8);
* b	the byte corresponding to x in the previous scanline;
* c	the byte corresponding to b in the pixel immediately before the pixel containing b (or the byte immediately before b, when the bit depth is less than 8).

For all filters, the bytes "to the left of" the first pixel in a scanline shall be treated as being zero. For filters that refer to the prior scanline, the entire prior scanline and bytes "to the left of" the first pixel in the prior scanline shall be treated as being zeroes for the first scanline of a reduced image.

```

```

