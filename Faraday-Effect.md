Here is a description of the faraday effect as given by wikipedia:

"In physics, the Faraday effect or Faraday rotation is a Magneto-optical phenomenon, that is, an interaction between light and a magnetic field in a medium. The Faraday effect causes a rotation of the plane of polarization which is linearly proportional to the component of the magnetic field in the direction of propagation."

We will here try to build an classical E&M calculation of the faraday effect, then continue with a quantum mechanical model.

[[http://upload.wikimedia.org/wikipedia/commons/c/cb/Faraday-effect.svg]]

##Level 0: Sloppy E&M derivation

The medium is modelled as a free electron gas with a net charge density of $n$.   We will use classical electrodynamics.
We will work in SI units.

##Level 1: slightly less sloppy derivation.

The equation of motion for a single electron is once again:

\[ m \ddot{x} = q (E+ v \times B) \]

We know birefringence is caused by different index of refraction for different polarizations, and also rotates the polariation 
of a plane wave.  We therefore will guess the same effect as birefringence must be responsible.
Make the ansatz:

\[ E_{+/-} = (a_x \pm i a_y) E_0 \]
Where
\[a_x = \hat{x} e^{i(kz-\omega t)}\]
and 
\[a_y = \hat{y} e^{i(kz- \omega t)}\]

If we make the assumption \( x = \alpha E \), we can plug into the equations of motion for the free electron.
Solving for alpha gives:

\[\alpha = \frac{q}{q \omega B \mp m \omega^2} \]
\[ x= \frac{qE}{ m\omega (\omega \mp \frac{q B_0}{m})} \]

call \( \omega_B = \frac{qB_0}{m}\)
The average dipole moment is proportional to the number of charge per volume (N):

\[ Qx = N q x = \kappa E = \chi \epsilon_0\]

where \( \kappa\) is the polarizability, \(\chi\) the susceptibility. The index of refraction is just the square root of \( (1+ \chi) \epsilon_0 \),
giving:

\[n \pm (\omega) = \sqrt{(1+ \frac{q^2 N}{ \epsilon_0 m \omega (\omega \mp \omega_B)})}\]  

Now, here comes the birefringence part:
The difference \( \Delta n\) between n+ and n- leads to a rotation of polarization per unit length of :

\[\frac{d\theta}{dz} = \frac{\Delta n}{ \pi}\]

We can approximate \(\Delta n\) as:

\[ \Delta n = \frac{q^2 N}{m \omega^2  \epsilon_0} \omega_B \]
and which yield the correct faraday rotation:

\[ \frac{d \theta}{dz} = \frac{q^3 B N \mu_0}{m^2 4 c^3 \pi^2} \lambda^2 \]
see [[http://en.wikipedia.org/wiki/Optical_rotation]]

##Level 2

Suppose we have now a bound electron, by a harmonic potential, with some damping force.  It is not hard to extend the equations of motion:

\[ m \ddot{x} = q (E + v\times B) - m \omega_0^2 x - \gamma \dot{x} \]
We note the analysis  is exactly the same, with the extra \( \omega_0, \gamma \) terms popping up.

Here is the expression for the polarization:

\[ \epsilon_0 \chi = N \frac{q^2}{m( \omega^2 - \omega_0^2 \mp \omega \omega_B - i \omega \frac{\gamma}{m}} ) \]

The new 
\[
\Delta n = \frac{1}{2 \epsilon_0} \frac{N q^2}{m}(\frac{1}{ \omega^2 - \omega_0^2 - \omega \omega_B - i \omega \frac{\gamma}{m}}

-\frac1{  \omega^2 - \omega_0^2 + \omega \omega_B - i \omega \frac{\gamma}{m}}) \]

We can express the angle rotation rate in terms of the **average** index of refraction:

\[ \frac{d \theta}{dz} = n \frac{\omega \omega_B}{\omega^2 - \omega_0^2 - i \omega \frac{\gamma}{m}} \frac{\pi}{\lambda}\]

##Level 3: Time Dependent Perturbation Theory

Suppose we model the medium as a solid. Suppose the solid is modelled as an infinite lattice of dirac comb.
Can we obtain the faraday rotation via time-dependent perturbation theory?