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

Suppose you have masses m connected by springs k, with a mass M
localized at x = 0.

Newton's laws give for the mass at 0:

\[M \ddot{x_0} = - 2 k x_0 + k(x_-1 + x_1)\]

For \(x_n \neq 0\):

\[m \ddot{x_n} = - 2k x_n + k(x_{n-1}+ x_{n+1})\]

If this were QM, we would be looking for "bound states" to a dirac delta
function potential \(e^{- \kappa |x|}\).

Inspired by this guess, we make the ansatz, for the classical analog of bound states:

\[x_n = e^{- \kappa(\omega)|n| + i \omega t} \]