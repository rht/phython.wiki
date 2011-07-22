[[http://disinfo.s3.amazonaws.com/wp-content/uploads/2010/01/DropWaterLeaf.jpg]]
misleading picture lol

## Dimensional Analysis
We can obtain dimensions of length by combining surface tension \( \gamma \), density \( \rho \), and gravitational acceleration \( g\)
\[ R = \sqrt{\frac{\gamma}{g \rho}}
\]
## Statics approach
The bubble is in static equilibrium.  This implies that there is a pressure gradient across the bubble of the form, 
\[ - \nabla p = g \rho \]
If we the maximum internal pressure for the stable bubble  is \( \frac{2 \gamma}{R}\).  This can be seen from the following equations:
\[p dV + \gamma dA = 0 \]

where the bubble is taken to be spherical (V = \(\frac{4}{3} \pi R^3 \))

To obtain the largest radius, we set the largest pressure (at the bottom of the bubble, the pressure is \(2g \rho R \) )
to be \( \frac{2 \gamma}{R}\):

we obtain the same  result
\[ R_{max} = \sqrt{\frac{\gamma}{gR}}
\]

## Non-spherical droplet
In the previous model we assumed the bubble to be spherical.  We will now derive the shape of the bubble.
By symmetry, the bubble has cylindrical symmetry around the gravitational axis.

Consider a small infinitely thin volume element on the surface of the bubble.  Set the y coordinate to be vertical, 
and be 0 at the top of the bubble.  The forces acting on the bubble is the radial pressure force from the inside
minus the radial pressure force from the outside (net is \(\rho g y ds\) where ds is a line element length), and 
the surface tension.

\[\gamma (\sin(\theta- d \theta/2)- \sin(\theta + d \theta/2))= \rho g y ds \cos(\theta) = \rho g y R d\theta  \cos(\theta) \]

\[ \rho g y = \sigma/R \]

The fomula for the radius of curvature is:

\[R = \frac{\left(1+ y'^2 \right)^{\frac32}}{|\frac{d^2 y}{dr^2}|}\]

We obtain the following shape by numerically integrating the droplet:

[[http://www4a.wolframalpha.com/Calculate/MSP/MSP190919fi32e66d5he0gh000052g5i8dfdb5a3b16?MSPStoreType=image/gif&s=30&w=332&h=224]]

.
## Variational approach


##Extra stuff

Cool paper on the relation between the surface tension and bulk modulus
[[http://jcp.aip.org/resource/1/jcpsa6/v68/i4/p1999_s1]]

[[http://en.wikipedia.org/wiki/Cahn%E2%80%93Hilliard_equation]]

A quick dimensional analysis gives us one order of magnitude off (not bad):

1. surface tension of water at melting point: 0.076 N/m
2. Dimensional analysis: bulk * characteristic length = 2.2e9Pa * 3.1e-10 m = 0.66 N/m