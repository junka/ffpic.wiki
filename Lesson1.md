### Let's start with questions.

- Q: What is there in a image data? 
- Q: How to represent a pixel? 
- Q: How to display the pixel data?

---
In the real world, when we draw some stuff with a pencil. What is it like when we put it under a magnifying glass.

![王原祁艺菊图像](http://5b0988e595225.cdn.sohucs.com/images/20200104/d274d9eb607c4ca78dd5f6bc448dff52.jpeg)

see it closer

![放大图](http://5b0988e595225.cdn.sohucs.com/images/20200104/24284e5601a0483c99569389c6e18e13.jpeg)

The quality of image is good enough. All the texture and pixel blocks are actually the paper and the ink. There is no real smooth or continuous painting line in the microscope.

---
In the digital world. We store images using bytes or bits. They are ranged values. Also the display unit will affect the quality of what we see. A pixel is a unit could be range 0-255 or several bytes consisting of RGB.

![](https://upload-images.jianshu.io/upload_images/26067915-43cf73fdba3a0edb.png?imageMogr2/auto-orient/strip|imageView2/2/w/375/format/webp)

magnify it

![](https://upload-images.jianshu.io/upload_images/26067915-d240c28570c4d442.png?imageMogr2/auto-orient/strip|imageView2/2/w/556/format/webp)

The blocks in fact are the image data pixels. Each block is a minimum data we will compress and store in the image file.
If we want see it clearly when magnify it. We should make sure the original image has more data which means it has larger width and larger height in size.

---
We should treat what is displayed and stored separately. Our goal is get the data for storage very small but the data for display big. In other words, The target is a high compression rate but can be restored to detailed original data for display.

We can see dozens of image types, name some famous ones here. .bmp, .png, .gif, .jpg, .webp, .heif, .avif
Some people may know .tga, .tiff, .pnm, .icon, .svg.

Usually a format would contain two parts. Uncompressed metadata and compressed pixel data. Metadata will tell us some basic information about the image, like height, width, color palette. Compressed pixels are the real data we should decompress and display.

The most important part for image format is the **compression**. 

Modern images formats follow what jpeg starts. 

As for encoding, the process is 
- color space transform
- downsampling
- divide into blocks 8*8
- DCT
- quantization
- huffman encoding (entropy encoding)

As for decoding, the process is reverted
- huffman decoding
- de-quantization
- IDCT
- merge and up sampling
- color space transform

We will follow the process to decode one jpg image file.

Both WebP, Heif are almost doing the same thing but using different technique in some parts here and there. They could differ in block size, transform or split size, more predication algorithm and filter algorithm. But the process for decoding and encoding is the same.

---

Let's start coding.




