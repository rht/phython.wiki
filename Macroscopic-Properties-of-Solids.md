There are several interesting quantities for solids that seems to be derivable with little machinery.  Among them are:  thermal expansion factor, bulk modulus,
speed of sound, phonon dispersion properties.  Let us consider some simple examples.  Instead of doing "levels", we will instead separate into mini topics.
You are welcome to refine the analysis, or add calculations.

References I found useful for these calculations:
1. Ashcroft & Mermin Solid State Physics.
2. Grosso Solid State Physics.

###Topic 1:
What is the linear thermal expansion coefficient for a solid modeled by a lennard-jones-shaped interaction potential?

Suppose you have a interaction potential of the form:
\[V(r) = - \frac{\alpha}{r} + \frac{\beta}{r^n}\]

We observe a minimum in the potential at 
\[r_0 = (\frac{\beta}{\alpha})^{\frac{1}{n-1}}\]

This distance can be said to be the average distance between the atoms, at 
0 temperature.   When we turn on a temperature, the atoms will have thermal excitations
of order \(\frac{kT}{2}\) (by equipartition).  There will be an \(r_{min} =r_0+ r_- \) and \(r_{max}=r_0+ r_+\) to the motion.

The third derivative the potential does not vanish.  Up to third order, there is an asymmetry in the potential.
This implies that the average separation between atoms is no longer \(r_0\).

One way to compute the new "average" separation is to average \(\frac{r_+ +r_-}{2} \)
Unfortunately, this leads to polynomials that are not solvable analytically in general.
Instead, we'll use the 3rd order approximation.  (what follows is highly approximate and therefore
erroneous, but will be continued for sake of analytical answers)

This means the potential, centered about the bottom of the well has the form:

\[V(r) = k_1 r^2 + k_2 r^3\]

The third order term breaks parity symmetry: one side of the potential is 
steeper than the other.

To find the "edges" that bound the motion of the atom, we set:

\[k_1 r^2 + k_2 r^3 = \frac{kT}{2}\]
or 
\[d(k_1 r^2 + k_2 r^3) = 0\]