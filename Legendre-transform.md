[[http://arxiv.org/abs/0806.1147]]

## Introduction
We are often asked how to connect quantum mechanics to classical mechanics. One way is by making the analogy of poisson brackets and commutators especially in the Heisenberg picture.  The other is the analogy between the Hamilton-Jacobi Equation and Schrodinger's equation.  We consider instead the use of the principle of least action in both quantum and classical mechanics.  It turns out that what connects the two pictures is the same thing that connects the fourier-laplace transform to the legendre transform, which also connects statistical physics to thermodynamics.

In the lagrangian formulation of quantum mechanics, the amplitude that a state starts at \(\ket{\psi_0}\) and ends at \(\ket{\psi_f}\) is:

![](https://chart.apis.google.com/chart?cht=tx&chl=\int%20dx_1%20dx_2%20\int%20D(X)%20\psi_0(x_1)%20\psi_f(x_2)%20e^{-%20\frac{iS}{\hbar}})

Where $D(X)$ denotes the measure on the path, S denotes the classical action on the path.  The connection to classical mechanics is then manifest. Suppose $\bar{h} \rightarrow 0$.  In that limit, if the classical action term $S(X)$ is not stationary along the given path, varying a little bit the path will cause the phase to switch and exactly cancel our initial path contribution. Therefore, the paths that contribute the most are the ones who have stationary actions.  This approximation,(defined as the saddle point method of method of steepest descent) is a common trick used to evaluate integrals of the form:

![](https://chart.apis.google.com/chart?cht=tx&chl=\int%20e^{-f(x)}dx%20=%20\int%20e^{-f(x_0)-%20\frac{1}{2}%20f%27(x_0)x^2-...}%20dx)

This integral turns out to be a gaussian integral if we keep only the second order term.
In the same spirit, we evaluate the path integral by finding the stationary path (instead of just finding $x_0$). Require $\delta S = 0$ reproduces the well know Euler Lagrange equation of Classical Mechanics:

$$
\frac{d}{dt} \frac{\partial L}{\partial \dot{q}} = \frac{\partial L}{\partial q}
$$

### Mathy version

The connection between legendre and fourier transforms is a fairly general fact, and can be generalized as follows. 
A ring is a abelian group (a set with a law of composition blahblah blah..) with respect to 2 operations + and *.   A semiring, is a ring which does not have to have additive inverse.  For example, the positive reals form a semiring \(R^+\).
Suppose we have the following semirings \(R^+\) characterized by the operations $x+y= max(x,y)$ and $x \cdot y = x+y$.  We can create such a ring from the following semiring R, which is endowed with the "usual" arithmetic rules of + and  *  :

Let u,v $\in$ R.

Then map u, v to x, y as follows:
$$
u = h \log (x)
$$

$$
v = h \log(y)
$$

Then, the analog of multiplication in the new semiring (the max plus algebra, as mathematicans call it), is addition in the R ring.

$$
u+ v = h \log (xy)
$$

What is the analog of addition of x, y? Consider:

$$
h \log(exp(u/h)+ exp(v/h))= h\log(x +y)
$$

In the limit where h goes to 0, this new operation is equivalent to taking $\max(u,v)$. This operation, which yields $a + a = max(a, a)=a$ is what characterizes idempotent semirings

But we are not limited to transferring operations like adding.  In general, the operation of integrating

$$
\int \phi(X) D(X)
$$

over a certain space of function X becomes

$$
\sup (\phi '(X))
$$

by analogy to the addition rule.  We see that the inherently linear operation of integration becomes nonlinear in the new semiring (hint, Hamilton's equaitons are coupled an in general nonlinear)
What does the laplace-fourier transform then looks like in the new max plus algebra?

Suppose we have space \(R^n\) where define the fourier transform as

\[
\psi'=\int_{R^n} e^{-ik\cdot x} \psi (x) dx^n
\]
We note \(e^{ik \cdot x}\) is defined by the following functional equation,

$$
f(x)f(y)= f(x+y)
$$

By analogy, we turn this equation into its idempotent analog:
$$
f(x)+f(y)= f(x+y)
$$

In other words, exponentiation becomes addition.

Then the fourier transform's integral becomes a supremum, it's multiplication becomes addition.  In the new ring, the fourier transform becomes a legendre transform:

$$
\psi'= \sup(-k\cdot x + \psi(x))
$$

Suprisingly, to derive the path integral formulation, we make a fourier transform over momentum space (in fact, we make infinitely may fourier transforms).  In the limit of h goes to 0, the analog in the classical mechanics ring is to make the legendre transform, which reformulates the Hamiltonian into the Lagrangian.

The analogies to physics a far beyond quantum mechanics.  We can also idempotent mathematics arise in statistical mechanics, in the formulation of the Partition function.

We define

$$
\omega(E)= \int \delta (E- H(r_i,p_i)) \prod dr_i \prod dp_i
$$

In statistical mechanics, the partition function is defined as:

\[
Z(\beta) = \int e^{-\beta E} \omega (E)dE
\]

But this integral can be approximated using the method of steepest descent!  It turns out that the situation can once again be analyzed with idempotent methods.
