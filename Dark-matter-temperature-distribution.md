##Smoothed-Particle Hydrodynamics simulation of g15784
[[http://mugs.mcmaster.ca/g15784.html]],
[[http://arxiv.org/pdf/1103.3285]], [[http://mugs.mcmaster.ca/description.html]]

Plots..(from pynbody python package)

[[http://oi54.tinypic.com/296m2yp.jpg]]

##Theoretical calculation
Cold dark matter radial temperature distribution

1. More straightforward [[http://www.sciencedirect.com/science/article/pii/S0960077909001015]]
1. Longer, with simulation and experimental data [[http://arxiv.org/pdf/astro-ph/0106151v2]]
1. Three ways to obtain flat rotation curves: A problem in undergraduate computational physics [[http://ajp.aapt.org/resource/1/ajpias/v78/i7/p708_s1]]
1. Dark matter review from Review of Particle Physics [[http://pdg.lbl.gov/2010/reviews/rpp2010-rev-dark-matter.pdf]]

### Hydrostatic equilibrium
\[
\frac{d \rho \sigma_r^2}{dr} = - \rho \left( \frac{GM}{r^2} \right)
\]
where \(\sigma_r^2\) is the radial velocity dispersion.

### and equation (3) from the first reference
\[
T_{dm} = \left( 1 - \frac23 \beta_{dm} \right) \sigma_r^2
\]

Those two constraints and together with dark matter density distribution will enable us to plot the radial distribution of the dark matter temperature

## Python version of the AJP paper
```python
# todo: more documentation
from numpy import *
import scipy.special as sp
import matplotlib.pyplot as P


G = 4.306e-6
rho0 =  1.144e7 
Sigma0 = 6.594e8
RD = 2.63 #in kpc
rc = 6.414 #in kpc

def gdisk(r):
    y = r / (2 * RD)
    return 4 * pi * G * Sigma0 * (RD / r) * (y ** 2) * (sp.i0(y) * sp.k0(y) - sp.i1(y) * sp.k1(y))

def ghalo(r):
    return 4 * pi * G * rho0 / r * ((rc ** 2) - ((rc ** 3) / r) * arctan(r/rc))

def vc(r):
    return sqrt(r * (gdisk(r) + ghalo(r)))

#todo: add latex support to pycco
radius = range(1,30)
speed = [vc(i) for i in radius]

P.plot(radius,speed)
P.show()

```
[[http://i.imgur.com/ZPRHd.png]]