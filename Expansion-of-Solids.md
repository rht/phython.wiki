It seems we can estimate the linear expansion coefficient of a solid with some simple assumptions
about the potential energy that keeps the atom in equilibrium.  You are welcome to refine the analysis
or add possible ideas to extend this calculation

References that could be useful for these calculations:
1. Ashcroft & Mermin Solid State Physics.
2. Grosso Solid State Physics.

###Level 0

 Quick and sloppy calculation:
\[
\epsilon = \frac{c_p}{v_s^2}
\]


###Level 1
What is the linear thermal expansion coefficient for a solid modeled by a lennard-jones-shaped interaction potential?

[[http://www.doitpoms.ac.uk/tlplib/stiffness-of-rubber/images/image01.gif]]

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

If we treat $k_2$ as the first order perturbation (the symmetry-breaking arises from \(k_2\) deviating from 0), 
and we keep \(k_1\) fixed, we can approximate up to 3rd order:

\[2 k_1 r dr + r^3 d(k_2) = 0 \]
or in other words:
\[ dr/r = - \frac{r dk_2}{2k_1} = - \frac{r k_2}{2k_1}\]

What we just evaluated is the change in r necessary to keep the potential fixed, and needs
to be evaluated at the "equilibrium" value of r, which satisfies the equality before the symmetry-breaking
term was turnt on.  The "equilibrium" r
is the point that satisfies 
\[k_1 r^2 = kT/2 \] 
\[\rightarrow r_{eq} = \sqrt{\frac{kT}{2k_1}}\]

We obtain: 
\[dr = \frac{k k_2 T}{4 {k_1}^2} \] which we claim is the 
deviation from equilibrium separation between atoms,
and causes the 3rd order thermal expansion.

Quick unit check:  dr has units of length since kT has units of energy, \(k_1, k_2\) have
units of \( V/r^2, V/r^3 \) respectively

The volumetric expansion coefficient is defined as:
\[ \epsilon = \frac{dV}{VdT} \]

Up to linear order in expansion \(dr\), 
\[ \epsilon = 3 \frac{dr}{rdT} = \frac32 \frac{k_2}{k_1} \sqrt{\frac{k}{2k_1 T}} \]

Where:

\[ k_1 = \frac12 \frac{d^2 V}{dr^2}|_{r_0} = \frac12 \left( -\alpha (\alpha/ \beta)^{3/n-1} + n(n+1) \beta (\alpha/\beta)^{n+2/n+1} \right) \]
\[k_2 = \frac16 \frac{d^3 V}{dr^3}|_{r_0} =\frac16 \left( 6 \alpha (\frac{\alpha}{\beta})^{4/n-1} - n(n+1)(n+2) \beta (\alpha/ \beta)^{n+3/n+1} \right)\]