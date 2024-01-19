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
It is inverse calculation for the function which is almost DCT-III, but need a multuply by (2/N)
$$x_n = \frac{2}{N}\sum_{k=0}^{N-1}X[k]e_kcos(\frac{2(n+1)k\pi}{2N})$$


where the value

$$
e_k=\left\{
    \begin{aligned}
    \frac{1}{\sqrt{2}}&, k = 0 \\
    1&, otherwise
    \end{aligned}\right.
$$


![where](https://www.oreilly.com/api/v2/epubs/9780471241867/files/images/ch09-eq061.jpg)

---

That's all. We can now write the IDCT functions for decoding now. Since we have 8 * 8 size numbers as samples. 