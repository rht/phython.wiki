[[http://star.tau.ac.il/QUIZ/96/Q11.96.html]] -> wrong.

Also discussed in [[Color and Light in Nature|http://www.amazon.com/Color-Light-Nature-David-Lynch/dp/0521775043]]. 

From a reviewer: "But be warned: this book will inspire you to go to Antarctica, chase solar eclipses, buy a telescope, and demand a window seat on every plane you fly for the rest of your life. "

Todo:

* find camera-based spectrometer
* random scattering matrix 

```python
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import numpy as np

img = mpimg.imread('stuffstuff.png')
lum_img = img[:,:,0]

# thermal map
#imgplot = plt.imshow(lum_img)
#imgplot.set_cmap('hot')

wetdrycontour = plt.contour(lum_img,6)
#plt.clabel(wetdrycontour, inline=1, fontsize=10)

plt.colorbar()

input()

```