## **ImageStat (alpha)**

**Image analysis**

The image is first analyzed by a consecutive application of elliptical masks of increasing area. When the second moments' derivatives are minimized, the code will determine optimal mask sizes and perform a final calculation. The method proved to be effective even on noisy images (without background subtraction), however, the user will have to adjust the step and mask sizes. The main signal has to be close to uniform or Gaussian; when significant segmentation is present, one has to adjust the initial mask size. Default parameters fit mostly clean Gaussian images with minor noise and segmentation. 

**Usage**<p>
`python image.py`
<p>
If need, adjust the parameters in parameters.py

**Method**

Let our image be defined as (a contribution of a "clean" function plus a noise term):<p>
<a href="https://www.codecogs.com/eqnedit.php?latex=Im(x,y)&space;=&space;f(x,y)&space;&plus;&space;\zeta(x,y)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Im(x,y)&space;=&space;f(x,y)&space;&plus;&space;\zeta(x,y)" title="Im(x,y) = f(x,y) + \zeta(x,y)" /></a>,<p> 
where f(x,y) is a Gaussian function: <p>
<a href="https://www.codecogs.com/eqnedit.php?latex=f(x,y)&space;=&space;Ae^{-r^2/2\sigma^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f(x,y)&space;=&space;Ae^{-r^2/2\sigma^2}" title="f(x,y) = Ae^{-r^2/2\sigma^2}" /></a>

Then, the second order statistical moment in x is calculated as:<p>
<a href="https://www.codecogs.com/eqnedit.php?latex=\langle&space;xx&space;\rangle&space;=&space;\iint_{-a}^{a}x^2[f(x,y)&plus;\zeta(x,y)]dxdy" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\langle&space;xx&space;\rangle&space;=&space;\iint_{-a}^{a}x^2[f(x,y)&plus;\zeta(x,y)]dxdy" title="\langle xx \rangle = \iint_{-a}^{a}x^2[f(x,y)+\zeta(x,y)]dxdy" /></a>.<p>

Now consider a derivative: <p>
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{d}{da}\langle&space;xx&space;\rangle&space;=&space;\frac{d}{da}\langle&space;xx&space;\rangle_0&space;&plus;&space;\frac{d}{da}\langle&space;xx&space;\rangle_\zeta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{d}{da}\langle&space;xx&space;\rangle&space;=&space;\frac{d}{da}\langle&space;xx&space;\rangle_0&space;&plus;&space;\frac{d}{da}\langle&space;xx&space;\rangle_\zeta" title="\frac{d}{da}\langle xx \rangle = \frac{d}{da}\langle xx \rangle_0 + \frac{d}{da}\langle xx \rangle_\zeta" /></a><p>

When a is large enough,<p> <a href="https://www.codecogs.com/eqnedit.php?latex=\frac{d}{da}\langle&space;xx&space;\rangle_0&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{d}{da}\langle&space;xx&space;\rangle_0&space;=&space;0" title="\frac{d}{da}\langle xx \rangle_0 = 0" /></a>, therefore the condition<p> <a href="https://www.codecogs.com/eqnedit.php?latex=\frac{d}{da}\langle&space;xx&space;\rangle&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{d}{da}\langle&space;xx&space;\rangle&space;=&space;0" title="\frac{d}{da}\langle xx \rangle = 0" /></a> minimizes the noise contribution <a href="https://www.codecogs.com/eqnedit.php?latex=\langle&space;xx&space;\rangle_\zeta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\langle&space;xx&space;\rangle_\zeta" title="\langle xx \rangle_\zeta" /></a>
<p>
