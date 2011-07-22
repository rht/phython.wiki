In a typical quantum mechanics class, we claim that defects in a solid can lead to "bound states".
Can we make a toy model for such "bound state" with springs and masses?

### Some intuition

In 1 dimension, the "free" Schrodinger's time independent  equation is:

\[ - {\hbar^2 \over 2m} \nabla^2 \psi = E \psi \]
which leads to plane waves.

However, putting a "defect" is equivalent to putting a localized potential term
\[ V(x) = V_0 e^{(x-x_0)^2} \]

If we discretize Schrodinger's equation, we obtain the following matrix:
\[- (-2 \delta_{i j} + \delta_{i+1 j} + \delta_{i,j+1}) \approx - \nabla^2\]

Adding a localized potential is equivalent discretely to putting 

\[- (-2 \delta_{i j} + \delta_{i+1 j} + \delta_{i,j+1}) + V_{kk}\]
where k is the discrete label of the position of the potential.

It turns out that this matrix equation can be obtained classically by a 1D chain
 of masses with a "defect"!

### Construction