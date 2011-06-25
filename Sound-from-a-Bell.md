This calculation stems from a simple question:  can you estimate the pitch of a elastic bell?

By that I mean, suppose you have a bell, made of approximately linear elastic material. Pluck it.
What is the pitch you hear?  Of course, there are higher modes that are excited, and hopefully,
we'll progress far enough to even estimate the spectrum distribution..

Here are some references I found useful while working on this:

1. Landau Lifshitz volume 7, Theory of Elasticity.
2. MIT ocw, 2.001 lecture notes (Mechanics of Materials)
3. Timoshenko, Theory of Elasticity

### Level 0: Dimensional Analysis

Model the bell as a _Thin_  isotrophic elastic shell, with the following parameters/information:

\[
t \lt R_0
\]

1. Thickness t is much less than average radius \( R_0\) at equilibrium.

2. Hook's law: \[ E \epsilon =  \sigma\]
where \(\epsilon, \sigma\) are the strain and stress tensor respectively
3. Newton's law is valid

4. The lowest frequency mode is the radial tensile & compressive 
stress that is spherically symmetric.

5. The pressure variation effect of the gas is negligible relative
to the stress of the bell.

6. Density \( \rho \)

Common sense tells us that higher E, t means larger frequency, larger
\(\rho, R \) means lower frequency.

Some possible dimensionally correct answer is:

\[f_1 \approx \sqrt{\frac{Et}{\rho R^3}}\]
\[f_2 \approx \sqrt{\frac{Et^2}{\rho R^4}}\]
\[f_n \approx \sqrt{\frac{Et^n}{\rho R^{n+2}}}\]


Now let us calculate this number.
Here is data about the pitches of several bells:

[[http://www.hibberts.co.uk/nominals.htm]]

The big ben is 2.2 by 2.9 meters large, and weighs 13.76 tonnes

### Level 1: very thin bell

Those assumptions lead to the following consequences:

a. Because the shell is thin, we approximate the stress as being uniform across the section of
of the shell.

b. We can describe the stress state of the shell by specifying the coordinate R(t), the average radius.

c. We do not have to consider the reaction dynamical pressure force on the bell.

d. The pressure difference between inside and outside is obtained by cutting the sphere in half, 
obtaining:

\[\sigma_{\theta \theta} = \frac{\Delta p R}{2t}\]
\[\sigma_{rr} = O(\Delta p)  \approx 0\] for \[\frac{R}{t} \gt \gt 1\]
\[\sigma_{\tau} = 0\]
where \[\sigma_{\tau}\] represents shear stress.

We can formulate the problem as a potential energy problem.
What is the elastic potential energy, when the bell is deformed by
\[R(t) = R_0 + \Delta R\]

The general formula for the potential energy/volume of an elastic material is:
\[U = \frac{1}{2} \epsilon_{ij} \sigma_{ij}\]
For our case, we have \[\sigma_{\theta \theta} = \sigma_{\phi \phi}  = \frac{pR}{2t}, \sigma_{rr} = 0\]
and \[\epsilon_{\theta \theta} = \frac{1}{E} ( \sigma_{\theta \theta} - \nu (\sigma_{rr} + \sigma_{\phi \phi})) \]
where \(\nu \) is the poisson ratio.

This leads to a simplified:
\[U = \frac{E \epsilon_{\theta \theta}^2}{1 - \nu}\]

The strain due to an expansion by \(\Delta R\) is \(\frac{\Delta R}{R}\)
Which leads to the total elastic energy:

\[U_t = \int dV \frac{E (\Delta R)^2}{R^2(1 - \nu)} \]

The total kinetic and potential energy is:

\[U_T = U_t + KE = (4 \pi R_0^2 t)(\frac12 \rho \dot{R}^2+ \frac{E (\Delta R)^2}{R_0^2(1 - \nu)})\]
Where we applied the condition of uniform stress and small thickness.

We obtain an oscillation frequency INDEPENDENT of the thickness:

\[ \omega = \sqrt{\frac{2E}{\rho R_0^2(1- \nu)}} \]

Our analysis says that for low thickness, the bell fundamental pitch should not matter.

Some remarks:
1. This corresponds to our dimensional analysis result with \(n = 0\)
2. We see the small thickness condition leads to the thickness being factored out of energy equation
3. Hence, thickness should enter only as 2nd order parameter.

### Level 2:  How does thickness enter the picture?

Suppose we now have a THICK bell, with inner radius \(R_1\) and outer radius \(R_2\)