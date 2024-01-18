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
|2 bytes | 4 bits| 4 bits| 1 bytes |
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

As a start, we should know the process of a DCT-basted decoder, see itu-t81 Figure6

Explain the key concept about the decoding as a pre- knowledge. 

A [guide](https://www.thewebmaster.com/jpeg-definitive-guide/) on the web. See how it is encoded, and then the data stored.

#### Colorspace
RGB vs YUV / YCrCb



#### MCU
minimum coded units, which is 8 * 8 in jpeg. An image should be divided by the 8 * 8 square into many MCUs.

#### zigzag
Inside a MCU, we got 64 YUV-component/colorspace data, not a pixel.

All data was stored in the sequences with the index in the MCU 8 * 8 array.

see itu-t81 Figure A.6 – Zig-zag sequence of quantized DCT coefficients which would be like 
| | | | | | | | |
|---|---|---|---|---|---|---|---|
| 0 | 1 | 5 | 6 | 14 | 15 | 27 | 28 |
| 2 | 4 | 7 | 13 | 16 | 26 | 29 | 42 |
| 3 | 8 | 12 | 17 | 25 | 30 | 41 |43 |
| 9 | 11 | 18 | 24 | 31 | 40 | 44 | 53 |
| 10 | 19 | 23 | 32 | 39 | 45 | 52 | 54 |
| 20 | 22 | 33 | 38 | 46 | 51 | 55 | 60 |
| 21 | 34 | 37 | 47 | 50 | 56 | 59 | 61 |
| 35 | 36 | 48 | 49 | 57 | 58 | 62 | 63 |


![zigzag](https://people.ece.cornell.edu/land/courses/ece5760/FinalProjects/f2009/jl589_jbw48/jl589_jbw48/zigzag.jpg)

#### dequant

After we got some concept of the process. The next thing we should care about is how the compressed data organised. 

As we should know usually a pixel should have three componets RGB for display. However for storage, usually the colorspace of YUV is used.  ```SOF``` will tell us the number of components it has. If we have one component, it will have Y component only, the picture will be a greyscale image. Usualy we will have 3 components for a colorful image. But we could have 4 components, then the colorspace is CMYK, which is not popular anyway.

With the number of components we also got the `Horizontal sampling factor` and  `Vertical sampling factor`.  These parameters will tell us the how many elements a component will take in. Since we have YUV420, YUV444, YUV422, this differs in the numbers of Y : U : V for each MCU.
And we have YUV as planar format stored. 

So now, we know the keys for decompress
- all data should be diveded in size of MCU
- as the SOF implies, we can know the MCUs we got for which component of YUV and their factor.

At last, convert YUV to RGB for display.

Let's code it in next lesson.



