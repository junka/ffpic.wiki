### JPEG is the real start of the image compression.

REF
- [JFIF](https://www.w3.org/Graphics/JPEG/jfif3.pdf)
- [ITU.81](https://www.w3.org/Graphics/JPEG/itu-t81.pdf)

Here we only talk about the **classic JPEG**, so progressive JPEG or JPEG2000 will not be covered.

### Markers

The jpeg file consists of a set of markers. List some here, see more in itu-t81 `B.1.1.3 Marker assignments`

|Marker|value|playoad|Meaning|Comments|
| -------- | ------- |-------- | ------- |-------- |
|SOI	|0xFF, 0xD8|	none	| Start Of Image||
|SOF0	|0xFF, 0xC0|	variable|	Start Of Frame |(baseline DCT)	Indicates that this is a baseline DCT-based JPEG, and specifies the width, height, number of components, and component subsampling (e.g., 4:2:0).|
|SOF2|	0xFF, 0xC2|	variable |	Start Of Frame |(progressive DCT)	Indicates that this is a progressive DCT-based JPEG, and specifies the width, height, number of components, and component subsampling (e.g., 4:2:0).|
|DHT|	0xFF, 0xC4|	variable|	Define Huffman Table(s)|	Specifies one or more Huffman tables.|
|DQT|	0xFF, 0xDB|	variable |	Define Quantization Table(s)|	Specifies one or more quantization tables.|
|DRI|	0xFF, 0xDD|	4 bytes|	Define Restart Interval|	Specifies the interval between RSTn markers, in Minimum Coded Units (MCUs). This marker is followed by two bytes indicating the fixed size so it can be treated like any other variable size segment.|
|SOS|	0xFF, 0xDA|	variable|	Start Of Scan|	Begins a top-to-bottom scan of the image. In baseline DCT JPEG images, there is generally a single scan. Progressive DCT JPEG images usually contain multiple scans. This marker specifies which slice of data it will contain, and is immediately followed by entropy-coded data.|
|RSTn|	0xFF, 0xDn (n=0..7)|	none|	Restart	|Inserted every r macroblocks, where r is the restart interval set by a DRI marker. Not used if there was no DRI marker. The low three bits of the marker code cycle in value from 0 to 7.
|APPn|	0xFF, 0xEn|	variable|	Application-specific	|For example, an Exif JPEG file uses an APP1 marker to store metadata, laid out in a structure based closely on TIFF.|
|COM|	0xFF, 0xFE|	variable|	Comment	|Contains a text comment.|
|EOI|	0xFF, 0xD9|	none	|End Of Image|	|


The markers follow the TLV (tag - length - value) structure. the Tag and Length themselves are two byte long.
Except for `SOI`, `EOI`, `RST`, `TEM`, they will only contain the two tag bytes.

You may notice that the Tag start with `0xFF` and the second the byte should not be `0x00` or `0xFF`, see requirements in `B.1.1.2`.

If we do see a 0xFF00 or 0xFFFF, then it is not a valid marker, we can skip all those as null marker.

itu-t81 give the payload of these markers from `B.2.2` to `B.2.5`

List some of them below here.

#### B.2.2 SOFn

|2 bytes | 2 bytes|1 byte| 2 bytes | 2 bytes | 1 byte| n * 3 bytes |
| -------| ------ |------ |-------| ------ |------ | ------ |
| SOFn  | Length | depth| height | width | number of components | componets |

componets have the struct
|1 bytes | 4 bits| 4 bits| 1 bytes |
| -------| ------ |------ |-------|
|component identifier| Horizontal sampling factor | Vertical sampling factor | Quantization table destination selector |

#### B.2.3 SOS

|2 bytes| 2 bytes | 1 byte| 2 * num_of_componets bytes | 1 bytes | 1 byte | 4 bits | 4 bits|
| ------ | ------ |------ |------ | ------ |------ |------ |------ |
|SOS| length | num of componets | componets | spectral start | spectral end |  Successive approximation bit position high  |  Successive approximation bit position low |

#### B.2.4.1 DQT

|2 bytes | 2 bytes|4 bits| 4 bits | n * 2 bytes or n bytes |
| -------| ------ |------ |-------| ------ |
| DQT  | Length | DQT element precision(0 or 1) | DQT id (0 - 3)| componets |


#### B.2.4.2 DHT

|2 bytes | 2 bytes|4 bits| 4 bits | 1* 16 bytes | symbols accumulated bytes |
| -------| ------ |------ |-------| ------ | ------ |
| DHT  | Length | table class(0/DC or 1/AC) | DHT id (0 - 3)| num of codecs for each codec length | codecs symbols for each codec length |

#### B.2.4.6 APPn

|2 bytes | 2 bytes| Length bytes|
| -------- | -------- |-------- |
| APPn  | Length | for APP0,see jfif3 page 5,6|

So APP0 could have the following in the payload
|5 bytes| 2 bytes | 1 byte| 2 bytes | 2 bytes | 1 byte | 1 byte | 3n bytes|
| -------- | -------- |-------- |-------- | -------- |-------- |-------- |-------- |
|identifier("JFIF")| version(0x0102) | units | Xdensity | Y density | Xthumbnail | Ythumbnail | RGBn |

And immediately following the JFIF APP0 marker segment may be a JFIF extension APP0 marker. 
|5 bytes| 1 byte | varible byte| 
| -------- | -------- |-------- |
|identifier("JFXX")| extension_code | extension_data |



Now we know the structures of all the markers. The code for parsing should be very easy, just read and handle the markers in the order you met them. But we should take care in case we have null bytes 0xFFFF/0xFF00.

See B.2.1 Figure B.2 we will know that all the compressed/encoded data are put just after the SOS. Accoding to the spec, we may have several DNL segments dividing the frame to several scans. However in baseline DCT JPEG images, there is generally a single scan.

So for a baseline JPEG image, the markers would be like
```
SOI(0xFFD8)
APP0(0xFFE0)
[APPn(0xFFEn)]optional
DQT(0xFFDB)
SOF0(0xFFC0)
DHT(0xFFC4)
SOS(0xFFDA)
compressed data
EOI(0xFFD9)
```

---
### Decode/Decompress
Just like what we do for png, here we have already got the compressed data into one contiguous memory buffer. Now the decoder should take the job from now.

As a start, we should know the process of a DCT-basded decoder, see itu-t81 Figure6, it is a inverted process of a encoder process.

```
entropy decoding -> dequantation -> IDCT -> data merging/ up sample -> YUV to RGB 
```

So the first step is that we have to do huffman decoding for the data.

See DHT structure and we can get the the table class/id, and symbol number and symbols for each component.

For example, YUV each has one AC huffman table and one DC huffman table. And U V will share the same huffman table. Then we will get four DHT.
```
DC DHT 0: 00 02 02 03 01 01 01 00 00 00 00 00 00 00 00 00 
1: 
2: 3 4 
3: 2 5 
4: 1 6 7 
5: 0 
6: 8 
7: 9 
8: 
9: 
10: 
11: 
12: 
13: 
14: 
15: 
16: 

DC DHT 1: 00 02 03 01 01 01 00 00 00 00 00 00 00 00 00 00 
1: 
2: 1 2 
3: 0 3 4 
4: 5 
5: 6 
6: 7 
7: 
8: 
9: 
10: 
11: 
12: 
13: 
14: 
15: 
16: 

AC DHT 0: 00 02 02 01 03 03 03 02 04 03 07 02 06 02 00 07 
1: 
2: 1 2 
3: 3 11 
4: 4 
5: 0 5 21 
6: 12 31 41 
7: 6 51 61 
8: 13 22 
9: 14 71 81 91 
10: 7 32 a1 
11: 15 23 42 b1 c1 d1 f0 
12: 52 e1 
13: 8 16 24 33 62 f1 
14: 43 72 
15: 
16: 17 82 25 34 73 74 b2 

AC DHT 1: 00 02 02 01 03 02 04 04 05 04 03 00 02 03 00 00 
1: 
2: 0 1 
3: 2 11 
4: 3 
5: 4 12 21 
6: 5 31 
7: 13 22 41 51 
8: 61 71 81 f0 
9: 6 32 91 a1 c1 
10: 14 23 b1 d1 
11: 15 e1 f1 
12: 
13: 33 42 
14: 16 52 62 
15: 
16: 
```
The DHT will store the huffman codec in the order of codec symbol length.


