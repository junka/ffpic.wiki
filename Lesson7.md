contined from lession6

We already know the process of decoding in previous lession. Repeat it here.
```
entropy decoding -> dequantation -> IDCT -> data merging/ up sample -> YUV to RGB 
```

## Fourier series
That man from France proved, any peridic function can be expanded to a sum of trigonometric functions, usually as a sum of sines and cosines.
$$f(t)= a_0 + \sum_{n=1}^{\infty}{(a_n{cos(2\pi \frac{n}{T}t)}+{b_n{sin(2\pi\frac{n}{T}t)}})}$$
or in the exponential form
$$f(t)=\sum_{n=-\infty}^{\infty}{x_n{e^{jk\frac{2\pi}{T}t}}}$$

## DFT
Most signals are discrete time samples and only have limit N samples. If we take it as a periodic but just one cycle signal.
Then we got DFT, which is **Discrete** Fourier Transform for short, it is
$$X[k]=\sum_{n=0}^{N-1}{x_ne^{-j(2\pi/N)kn}} ;   (0\leq k \leq N-1)$$

The most common way we see it as a transform from a sequence of discrete time samples into a sequence of frequency samples which is a complex-valued function of frequency. They have the **same number of samples**.
If we put it in the form of sum of sines and cosines, then DFT will be like:
$$X\left\lbrack k \right\rbrack = \sum_{n = 0}^{N - 1}{x\left\lbrack n \right\rbrack}\left( \cos\left( \frac{2\text{πkn}}{N} \right) - \text{jsin}\left( \frac{2\text{πkn}}{N} \right) \right)\ $$

## DCT
From DFT, we could express a sequence of time samples into a sequence of frequency samples. But complexd value is not convinient for us.
We should know that any sines and cosines would be fit for the equation. So we can use only the real numbers by make the sines values to 0.
Put it this way, which is usually called DCT-II:
$$X[k] = e_k \sum_{n=0}^{N-1}{x_ncos(\frac{2(n+1)k\pi}{2N})}$$

 

#### IDCT
It is inverse calculation for the DCT which is almost DCT-III, but need a multuply by sqrt(2/N)
$$x_n = \sqrt{\frac{2}{N}}\sum_{k=0}^{N-1}X[k]e_kcos(\frac{2(n+1)k\pi}{2N})$$


where the value

$$
e_k=\begin{cases}
    \frac{1}{\sqrt{2}}&, k = 0 \\
    1&, otherwise
    \end{cases}
$$


---

That's all. We can now write the IDCT functions for decoding now. Since we have 8 * 8 size numbers as samples. 

For a 2-D N * N IDCT/DCT operation, it is a combination N * 1-D N IDCT/DCT operation. Consider a 1-D N=8 IDCT.

So 
$$x0 = \sqrt{\frac{2}{8}}(cos(0) * \frac{1}{\sqrt{2}}X0 + cos(\frac{2\pi}{16}) * X1 + cos(\frac{4\pi}{16}) * X2 + cos(\frac{6\pi}{16}) * X3 + cos(\frac{8\pi}{16}) * X4 + cos(\frac{10\pi}{16}) * X5 + cos(\frac{12\pi}{16}) * X6 + cos(\frac{14\pi}{16}) * X7)$$

$$ x0= \frac{1}{2}(\frac{1}{\sqrt{2}}X0 + cos(\frac{\pi}{8}) * X1 + cos(\frac{\pi}{4}) * X2 + cos(\frac{3\pi}{8}) * X3 + cos(\frac{\pi}{2}) * X4 + cos(\frac{5\pi}{8}) * X5 + cos(\frac{3\pi}{4}) * X6 + cos(\frac{7\pi}{8}) * X7 )$$


Then calculate the x1:

$$ x1 = \frac{1}{2}(\frac{1}{\sqrt{2}}X0 + cos(\frac{\pi}{4}) * X1 + cos(\frac{\pi}{2}) * X2 + cos(\frac{3\pi}{4}) * X3 + cos(\pi) * X4 + cos(5\frac{\pi}{4}) * X5 + cos(\frac{3\pi}{2}) * X6 + cos(\frac{7\pi}{4}) * X7)$$


$$ x1 = \frac{1}{2}(\frac{1}{\sqrt{2}}X0 + cos(\frac{\pi}{4}) * X1 + 0 + cos(\frac{3\pi}{4}) * X3 - X4 + cos(\frac{5\pi}{4}) * X5 + 0 + cos(\frac{7\pi}{4}) * X7)$$

Then calculate the x2...x7:

$$ x2= \frac{1}{2}(\frac{1}{\sqrt{2}}X0 + cos(\frac{3\pi}{8}) * X1 + cos(\frac{3\pi}{4}) * X2 + cos(\frac{9\pi}{8}) * X3 + cos(\frac{3\pi}{2}) * X4 + cos(\frac{15\pi}{8}) * X5 + cos(\frac{9\pi}{4}) * X6 + cos(\frac{21\pi}{8}) * X7 )$$


$$ x3= \frac{1}{2}(\frac{1}{\sqrt{2}}X0 + cos(\frac{\pi}{2}) * X1 + cos(\pi) * X2 + cos(\frac{3\pi}{2}) * X3 + cos(2\pi) * X4 + cos(\frac{5\pi}{2}) * X5 + cos(3\pi) * X6 + cos(\frac{7\pi}{2}) * X7 )$$


$$ x4= \frac{1}{2}(\frac{1}{\sqrt{2}}X0 + cos(\frac{5\pi}{8}) * X1 + cos(\frac{5\pi}{4}) * X2 + cos(\frac{15\pi}{8}) * X3 + cos(\frac{5\pi}{2}) * X4 + cos(\frac{25\pi}{8}) * X5 + cos(\frac{15\pi}{4}) * X6 + cos(\frac{35\pi}{8}) * X7 )$$


$$ x5= \frac{1}{2}(\frac{1}{\sqrt{2}}X0 + cos(\frac{3\pi}{4}) * X1 + cos(\frac{3\pi}{2}) * X2 + cos(\frac{9\pi}{4}) * X3 + cos(3\pi) * X4 + cos(\frac{15\pi}{4}) * X5 + cos(\frac{9\pi}{2}) * X6 + cos(\frac{21\pi}{4}) * X7 )$$


$$ x6= \frac{1}{2}(\frac{1}{\sqrt{2}}X0 + cos(\frac{7\pi}{8}) * X1 + cos(\frac{7\pi}{4}) * X2 + cos(\frac{21\pi}{8}) * X3 + cos(\frac{7\pi}{2}) * X4 + cos(\frac{35\pi}{8}) * X5 + cos(\frac{21\pi}{4}) * X6 + cos(\frac{49\pi}{8}) * X7 )$$


$$ x7= \frac{1}{2}(\frac{1}{\sqrt{2}}X0 + cos(\pi) * X1 + cos(2\pi) * X2 + cos(3\pi) * X3 + cos(4\pi) * X4 + cos(5\pi) * X5 + cos(6\pi) * X6 + cos(7\pi) * X7 )$$

we can precompute the cos value for accerlating IDCT functions

$$x0 = 0.35355339 * X0 + 0.46193976 * X1 + 0.35355339 * X2 + 0.19134171 * X3 + 0 − 0.19134171 * X5 − 0.35355339 * X6 − 0.46193976 * X7$$

$$x1 = 0.35355339 * X0 + 0.35355339 * X1 + 0 − 0.35355339 * X3 - 0.5 * X4 − 0.35355339 * X5 + 0 + 0.35355339 * X7$$

$$x2 = 0.35355339 * X0 + 0.19134171 * X1 - 0.35355339 * X2 − 0.46193976 * X3 + 0 + 0.46193976 * X5 + 0.35355339 * X6 − 0.19134171 * X7$$

$$x3 = 0.35355339 * X0 + 0 - 0.5 * X2 + 0 + 0.5 * X4 + 0 - 0.5 * X6 + 0$$

$$x4 = 0.35355339 * X0 − 0.19134171 * X1 − 0.35355339 * X2 + 0.46193976 * X3 + 0 − 0.46193976 * X5 + 0.35355339 * X6 + 0.19134171 * X7$$

$$x5 = 0.35355339 * X0 − 0.35355339 * X1 + 0 + 0.35355339 * X3 - 0.5 * X4 + 0.35355339 * X5 + 0 − 0.35355339 * X7 $$

$$x6 = 0.35355339 * X0 − 0.46193976 * X1 + 0.35355339 * X2 − 0.19134171 * X3 + 0 + 0.19134171 * X5 − 0.35355339 * X6 + 0.46193976 * X7$$

$$x7 = 0.35355339 * X0 - 0.5 * X1 + 0.5 * X2 - 0.5 * X3 + 0.5 * X4 - 0.5 * X5 + 0.5 * X6 - 0.5 * X7$$

...

the code
```

double T = {
    0.35355339, 0.46193976, 0.35355339,  0.19134171, 0, −0.19134171, −0.35355339, −0.46193976,
    0.35355339, 0.35355339, 0, −0.35355339, -0.5, −0.35355339, 0, 0.35355339,
    0.35355339, 0.19134171, -0.35355339, -0.46193976, 0, 0.46193976, 0.35355339, -0.19134171,
    0.35355339, 0, -0.5, 0, 0.5, 0, -0.5, 0,
    0.35355339, -0.19134171, −0.35355339, 0.46193976, 0, −0.46193976, 0.35355339, 0.19134171,
    0.35355339, -0.35355339, 0, 0.35355339, -0.5, 0.35355339, 0, 0.35355339,
    0.35355339, -0.46193976, 0.35355339, −0.19134171, 0, 0.19134171, −0.35355339, 0.46193976,
    0.35355339, -0.5, 0.5, -0.5, 0.5, -0.5, 0.5, -0.5,
};



```

As we should notice, we are doing 2d IDCT, it can be implemented by 1d IDCT by
```
intermedia buff[64]
//for each column
for (int x = 0; x < 8; ++x) {
    do_1d_idct(in+x, buff);
}

//for each row
for (int x = 0; x < 8; ++x) {
    do_id_idct(buff[8*x], out);
}

A simple method for acceralating is that we could use interger type instead of float or double. To make sure the precision can be kept while doing the multiplications, we should scale it up for intergers.


```

Now after we do IDCT for each component in the MCUs, we will get Y U V data seperately.

## Colorspace

convert YUV to RGB

see JFIF page 2, Conversion to and from RGB.

According to the spec, we are using CCIR Recommendation 601.
So you may see different conversion algrithm in other tutorial, it depends on which CCIR standard it uses. Here jpeg use the 601.
```
R = Y + 1.402 (Cr-128)
G = Y - 0.34414 (Cb-128) - 0.71414 (Cr-128)
B = Y + 1.772 (Cb-128) 
```
