In the Drude modelf metals, Joule heating happens because electrons collide with the stationary
ions in a inelastic way:  The collision transfers all the kinetic energy of the electron to the ion lattice.

Let us model Joule heating from basic principles (this is basically pulled straight from a problem
by Ashcroft and Mermin, Solid State physics). 

Here's the characteristics of the Drude Model of metals:

1- Atoms in a metal have inner electrons being tightly bound, and
outer conduction electrons forming a free electron gas.

2- The probability for a collision to occur in time \(dt\) is \(\frac{dt}{\tau}\)

3- The ions are fixed and form a background lattice.


### Level 0: What's the mean free travel time

Suppose an electron moves undisturbed for \[T\] on average.
Let use calculate T.

If we pick an electron at random in the solid, the probability it collides 
at time t after is:

\[ P(t) dt= \lim_{n \rightarrow \infty} (1- \frac{t}{\tau})^n \frac{dt}{\tau} =dt e^{\frac{-t}{\tau}}/\tau \]

Because the distribution is poisson,
the mean free time until the next collision is therefore \( \tau \).  By time-reversal symmetry, the
mean free time the past to the PREVIOUS collision is also \(\tau\).  So the average time
between 2 collisions: 
\[T = 2 \tau\]

### Level 1: Conductivity

The average current density can be written in the independent electron approximation
as:

\[-ne \langle v \rangle = \langle j \rangle\]

We can calculate this as follows:

\[\langle v \rangle = \frac{eE T}{2m} = \frac{eE \tau}{m}\]

Note the factor of 2 appears due to uniform accelerated motion between collision,
and conveniently cancels the other factor of 2.

So 
\[\sigma = \frac{ne^2 \tau}{m} =\frac{j}{E}\]

#### Level 2: Joule Heating

We can imagine that the collision is completely inelastic.  This means
the loss of energy to the ionic lattice per collision is 
\[ \Delta E = \frac{1}{2} m v^2 = \frac{(eET)^2}{2m}\]