# Dataset
Images come from the ARENA-N1-01_02_ENV_RGB_3 train sequence of the [PETS2017 dataset](https://motchallenge.net/data/PETS2017/) [1].

# Notations
- <a href="http://www.codecogs.com/eqnedit.php?latex=I" target="_blank"><img src="http://latex.codecogs.com/gif.latex?I" title="I" /></a>: an image.
- <a href="http://www.codecogs.com/eqnedit.php?latex=w" target="_blank"><img src="http://latex.codecogs.com/gif.latex?w" title="w" /></a>: the image width.
- <a href="http://www.codecogs.com/eqnedit.php?latex=h" target="_blank"><img src="http://latex.codecogs.com/gif.latex?h" title="h" /></a>: the image height.
- <a href="http://www.codecogs.com/eqnedit.php?latex=I_{train}&space;\in&space;\mathbb{R}^{w&space;\times&space;h&space;\times&space;N}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?I_{train}&space;\in&space;\mathbb{R}^{w&space;\times&space;h&space;\times&space;N}" title="I_{train} \in \mathbb{R}^{w \times h \times N}" /></a>: a set of <a href="http://www.codecogs.com/eqnedit.php?latex=N" target="_blank"><img src="http://latex.codecogs.com/gif.latex?N" title="N" /></a> images to create the background model.
- <a href="http://www.codecogs.com/eqnedit.php?latex=\mu" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\mu" title="\mu" /></a>: the mean.
- <a href="http://www.codecogs.com/eqnedit.php?latex=v" target="_blank"><img src="http://latex.codecogs.com/gif.latex?v" title="v" /></a>: the eigenvector. 

# Background Subtraction with PCA

## Background construction
The background is modeled in an eigenspace with N images. The mean <a href="http://www.codecogs.com/eqnedit.php?latex=\mu" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\mu" title="\mu" /></a> and the eigenvectors <a href="http://www.codecogs.com/eqnedit.php?latex=v" target="_blank"><img src="http://latex.codecogs.com/gif.latex?v" title="v" /></a> are computed over <a href="http://www.codecogs.com/eqnedit.php?latex=I_{train}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?I_{train}" title="I_{train}" /></a>. The eigenvectors are computed with the Signular Value Decomposition (SVD) and only <a href="http://www.codecogs.com/eqnedit.php?latex=m" target="_blank"><img src="http://latex.codecogs.com/gif.latex?m" title="m" /></a> eigenvectors are keeped.

## Background Subtraction
To perform the background subtraction between an image <a href="http://www.codecogs.com/eqnedit.php?latex=I" target="_blank"><img src="http://latex.codecogs.com/gif.latex?I" title="I" /></a> and the background, first the image has to be projected on the background eigenspace:

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=I_{proj}&space;=&space;(I-\mu)&space;*&space;v&space;*&space;v'&space;&plus;&space;\mu" target="_blank"><img src="http://latex.codecogs.com/gif.latex?I_{proj}&space;=&space;(I-\mu)&space;*&space;v&space;*&space;v'&space;&plus;&space;\mu" title="I_{proj} = (I-\mu) * v * v' + \mu" /></a></p>

Then, the image is simply subtracted with its projection <a href="http://www.codecogs.com/eqnedit.php?latex=I_{proj}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?I_{proj}" title="I_{proj}" /></a> and thresholded to detect moving objects:

<p align="center"><a href="http://www.codecogs.com/eqnedit.php?latex=|I_{proj}&space;-&space;I|&space;>&space;threshold" target="_blank"><img src="http://latex.codecogs.com/gif.latex?|I_{proj}&space;-&space;I|&space;>&space;threshold" title="|I_{proj} - I| > threshold" /></a></p>

# References
[1] Patino, L., Cane, T., Vallee, A. & Ferryman, J. PETS 2016: Dataset and Challenge. In The IEEE Conference on Computer Vision and Pattern Recognition (CVPR) Workshops, 2016.

[2] Oliver, N.M., Rosario, B., Pentland, A.: A bayesian computer vision system for modeling human interactions. IEEE Transactions on Pattern Analysis and Machine Intelligence 22(8) (2000) 831–843