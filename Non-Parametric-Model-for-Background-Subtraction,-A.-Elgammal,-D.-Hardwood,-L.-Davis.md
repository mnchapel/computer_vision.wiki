# Basic Background Model
## Density Estimation

The probability of the pixel <a href="http://www.codecogs.com/eqnedit.php?latex=x_t" target="_blank"><img src="http://latex.codecogs.com/gif.latex?x_t" title="x_t" /></a> at time <a href="http://www.codecogs.com/eqnedit.php?latex=t" target="_blank"><img src="http://latex.codecogs.com/gif.latex?t" title="t" /></a> can be estimated with the Kernel Density Estimation (KDE):

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=P(x_t)&space;=&space;\frac{1}{N}&space;\sum^N_{i=1}&space;K(x_t&space;-&space;x_i)" target="_blank"><img src="http://latex.codecogs.com/gif.latex?P(x_t)&space;=&space;\frac{1}{N}&space;\sum^N_{i=1}&space;K(x_t&space;-&space;x_i)" title="P(x_t) = \frac{1}{N} \sum^N_{i=1} K(x_t - x_i)" /></a></p>

* <a href="http://www.codecogs.com/eqnedit.php?latex=K" target="_blank"><img src="http://latex.codecogs.com/gif.latex?K" title="K" /></a> is the kernel function
* <a href="http://www.codecogs.com/eqnedit.php?latex=N" target="_blank"><img src="http://latex.codecogs.com/gif.latex?N" title="N" /></a> the number of sample.

The authors choose <a href="http://www.codecogs.com/eqnedit.php?latex=K" target="_blank"><img src="http://latex.codecogs.com/gif.latex?K" title="K" /></a> to be the normal function <a href="http://www.codecogs.com/eqnedit.php?latex=\mathcal{N}(0,\Sigma)" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\mathcal{N}(0,\Sigma)" title="\mathcal{N}(0,\Sigma)" /></a>. Hence:

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=P(x_t)&space;=&space;\frac{1}{N}&space;\sum^N_{i=1}&space;\frac{1}{(2\pi)^{d/2}&space;|\Sigma|^{1/2}}&space;e^{-\frac{1}{2}&space;(x_t-x_i)^\top&space;\Sigma^{-1}&space;(x_t-x_i)}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?P(x_t)&space;=&space;\frac{1}{N}&space;\sum^N_{i=1}&space;\frac{1}{(2\pi)^{d/2}&space;|\Sigma|^{1/2}}&space;e^{-\frac{1}{2}&space;(x_t-x_i)^\top&space;\Sigma^{-1}&space;(x_t-x_i)}" title="P(x_t) = \frac{1}{N} \sum^N_{i=1} \frac{1}{(2\pi)^{d/2} |\Sigma|^{1/2}} e^{-\frac{1}{2} (x_t-x_i)^\top \Sigma^{-1} (x_t-x_i)}" /></a></p>

* <a href="http://www.codecogs.com/eqnedit.php?latex=\Sigma" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\Sigma" title="\Sigma" /></a> is the kernel function bandwidth.

The authors assume that the different color channels are independent and with different bandwidths:

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=\Sigma&space;=&space;diag(\sigma^2_1,&space;\sigma^2_2,&space;\sigma^2_3)&space;=&space;\begin{pmatrix}&space;\sigma^2_1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;\sigma^2_2&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;\sigma^2_3&space;\end{pmatrix}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\Sigma&space;=&space;diag(\sigma^2_1,&space;\sigma^2_2,&space;\sigma^2_3)&space;=&space;\begin{pmatrix}&space;\sigma^2_1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;\sigma^2_2&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;\sigma^2_3&space;\end{pmatrix}" title="\Sigma = diag(\sigma^2_1, \sigma^2_2, \sigma^2_3) = \begin{pmatrix} \sigma^2_1 & 0 & 0 \\ 0 & \sigma^2_2 & 0 \\ 0 & 0 & \sigma^2_3 \end{pmatrix}" /></a></p>

As a reminder:
<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=|\Sigma|&space;=&space;\prod^d_{j=1}&space;\sigma^2_j" target="_blank"><img src="http://latex.codecogs.com/gif.latex?|\Sigma|&space;=&space;\prod^d_{j=1}&space;\sigma^2_j" title="|\Sigma| = \prod^d_{j=1} \sigma^2_j" /></a></p>
<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=\Sigma^{-1}&space;=&space;diag(1/\sigma^2_1,&space;1/\sigma^2_2,&space;1/\sigma^2_3)" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\Sigma^{-1}&space;=&space;diag(1/\sigma^2_1,&space;1/\sigma^2_2,&space;1/\sigma^2_3)" title="\Sigma^{-1} = diag(1/\sigma^2_1, 1/\sigma^2_2, 1/\sigma^2_3)" /></a></p>

With this assumption, the density estimation can be reduced to:

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=P(x_t)&space;=&space;\frac{1}{N}&space;\sum^N_{i=1}&space;\prod^d_{j=1}&space;\frac{1}{\sqrt{2&space;\pi&space;\sigma^2_j}}&space;e^{-\frac{(x_t_j&space;-&space;x_i_j)^2}{2\sigma^2_j}}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?P(x_t)&space;=&space;\frac{1}{N}&space;\sum^N_{i=1}&space;\prod^d_{j=1}&space;\frac{1}{\sqrt{2&space;\pi&space;\sigma^2_j}}&space;e^{-\frac{(x_t_j&space;-&space;x_i_j)^2}{2\sigma^2_j}}" title="P(x_t) = \frac{1}{N} \sum^N_{i=1} \prod^d_{j=1} \frac{1}{\sqrt{2 \pi \sigma^2_j}} e^{-\frac{(x_t_j - x_i_j)^2}{2\sigma^2_j}}" /></a></p>

## Kernel Width Estimation

Estimation of the bandwidth <a href="http://www.codecogs.com/eqnedit.php?latex=\sigma^2_j" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\sigma^2_j" title="\sigma^2_j" /></a> for the jth color channel with the **Median Absolute Deviation** (MAD):

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=\sigma&space;=&space;k&space;.&space;\text{MAD}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\sigma&space;=&space;k&space;.&space;\text{MAD}" title="\sigma = k . \text{MAD}" /></a></p>

* <a href="http://www.codecogs.com/eqnedit.php?latex=k" target="_blank"><img src="http://latex.codecogs.com/gif.latex?k" title="k" /></a> is a constant scale, which depends on the distribution.

For a normally distributed data k is taken to be:

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=k&space;=&space;1/(\Phi^{-1}(3/4))" target="_blank"><img src="http://latex.codecogs.com/gif.latex?k&space;=&space;1/(\Phi^{-1}(3/4))" title="k = 1/(\Phi^{-1}(3/4))" /></a></p>

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=\Phi^{-1}(3/4)&space;\approx&space;0.67449" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\Phi^{-1}(3/4)&space;\approx&space;0.67449" title="\Phi^{-1}(3/4) \approx 0.67449" /></a></p>

Here, the authors assume that it is a local-in-time distribution is a normal distribution <a href="http://www.codecogs.com/eqnedit.php?latex=N(\mu,\sigma^2)" target="_blank"><img src="http://latex.codecogs.com/gif.latex?N(\mu,\sigma^2)" title="N(\mu,\sigma^2)" /></a>. The deviation <a href="http://www.codecogs.com/eqnedit.php?latex=|x_i&space;-&space;x_{i&plus;1}|" target="_blank"><img src="http://latex.codecogs.com/gif.latex?|x_i&space;-&space;x_{i&plus;1}|" title="|x_i - x_{i+1}|" /></a> is then a normal distribution  <a href="http://www.codecogs.com/eqnedit.php?latex=N(0,2\sigma^2)" target="_blank"><img src="http://latex.codecogs.com/gif.latex?N(0,2\sigma^2)" title="N(0,2\sigma^2)" /></a> (cf. [2]):

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=2\sigma^2_j&space;=&space;(k&space;.&space;\text{MAD}_j)^2" target="_blank"><img src="http://latex.codecogs.com/gif.latex?2\sigma^2_j&space;=&space;(k&space;.&space;\text{MAD}_j)^2" title="2\sigma^2_j = (k . \text{MAD}_j)^2" /></a></p>

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=\sigma_j&space;=&space;\frac{k&space;.&space;\text{MAD}_j}{\sqrt2}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\sigma_j&space;=&space;\frac{k&space;.&space;\text{MAD}_j}{\sqrt2}" title="\sigma_j = \frac{k . \text{MAD}_j}{\sqrt2}" /></a></p>

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=\sigma_j&space;=&space;\frac{\text{MAD}_j}{0.68&space;\sqrt2}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\sigma_j&space;=&space;\frac{\text{MAD}_j}{0.68&space;\sqrt2}" title="\sigma_j = \frac{\text{MAD}_j}{0.68 \sqrt2}" /></a></p>

Since the median of the normal distribution is 0, MAD can be reduced to:

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=\text{MAD}&space;=&space;median(|x_i&space;-&space;x_{i&plus;1}|)" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\text{MAD}&space;=&space;median(|x_i&space;-&space;x_{i&plus;1}|)" title="\text{MAD} = median(|x_i - x_{i+1}|)" /></a></p>

Sources:
* [1] https://en.wikipedia.org/wiki/Median_absolute_deviation
* [2] http://mathworld.wolfram.com/NormalDifferenceDistribution.html