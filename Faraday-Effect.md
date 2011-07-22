### Introduction
<div>
\[ \chi =
\left(\begin{matrix}
\chi_{+} & 0 & 0 \\\\
0 & \chi_{-} & 0 \\\\
0 & 0 & F \end{matrix} \right)
\]
</div>


Suppose you are a plasma scientist.  You are faced with a turbulent flow of electron and ions embedded in a HUGE magnetic field ***.
You can't touch the plasma, you can't probe it ((citation needed)), and yet, you want to know its density, its electromagnetic properties.  How do you it?

**The huge magnetic field is created by the flow of the plasma itself.  You can't have a static plasma that is confined by itself by static fields.

One way you can probe the behavior of the plasma is to shoot light at it.  But what does that tell you about the plasma?  Well, suppose 
that a photon going through an electron gas embedded in a magnetic field suffers polarization rotations, or deflection,
based on the composition of the medium.  This is exactly the effect you need.  This effect is coined "Faraday Rotation".


Here is a description of the faraday effect as given by wikipedia:


"In physics, the Faraday effect or Faraday rotation is a Magneto-optical phenomenon, that is, an interaction between light and a magnetic field in a medium. The Faraday effect causes a rotation of the plane of polarization which is linearly proportional to the component of the magnetic field in the direction of propagation."

We will here try to build an classical E&M calculation of the faraday effect, then continue with a quantum mechanical model.

[[http://upload.wikimedia.org/wikipedia/commons/c/cb/Faraday-effect.svg]]


## Some preliminary questions

1. How is the rate of rotation affected depending on whether your medium is a solid or a free electron gas/plasma?
2. Does it matter how your magnetic field is oriented?  hint, hint, can you deflect a photon with a UNIFORM magnetic field?
3. Is faraday rotation a second, third etc... order effect? (where 0th order denotes the actual field created by the incident radiation)
4. Do you think quantum effects matter?  As in spontaneous emission and absorption, will that affect the frequency dependence
of the dispersion relation?  By how much?

References I found useful while working with this:

1. Jackson Classical Electrodynamics (Chapter on Waves Propagation), ed. 2
2. Landau Lifshitz Electrodynamics in Continuous Media (Vol.8)

##Level 0: Sloppy E&M derivation

The medium is modelled as a free electron gas with a net charge density of $n$.   We will use classical electrodynamics.
We will work in SI units.

Let's consider one special case where the B field is parallel to the direction of the light (z axis, with the polarization in the y direction).

\[
e\dot{y}B=m\ddot{x}
\]
\[
m\ddot{y} + m\omega_0^2 y = e E
\]
which has the solution
\[
y = \frac{eE}{m(\omega_0^2 -\omega^2)}
\]

and field radiated by a sheet of thickness \(\Delta x\):
\[
\delta E_x = - \frac{ne}{2\epsilon_0c} \dot{x} \delta z
\]

from (1) and (2)
\[
\frac{\delta E}{\delta z} = -\frac{ne^2}{2\epsilon_0 c m} B y = - \frac{ne^3E B}{2\epsilon_0 cm^2}\frac1{\omega_0^2 -\omega^2}
\]
well in free space \(\omega_0 \rightarrow 0\)
\[
\frac{d\theta}{dz} = \frac{ne^3 B}{8\pi^2m^2\epsilon_0c^3}\lambda^2
\]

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

\[ Qx = N q x = \kappa E = \chi \epsilon_0 E\]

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

##Level 3: Arbitrary direction of Magnetic field

We will now consider the classical electrodynamics of a r"cold" plasma with several ionic species fixed in a harmonic
lattice, in a strong background Magnetic field.

Here are the equations we will use:
This equation says that the susceptibility for a free ionized is additive across different species (subscript s)
\[ \epsilon (\omega, k) = 1 + \sum_s \chi_s(\omega, k) \]


This equation describes Newton's law for a particular species s.  \(N_s, \Phi_s \) stands for the number density, and stress
tensor respectively.  The first equality follows from using the definition of the convective derivative, and the second,
from newton's law

\[N_s m_s \frac{dv_s}{dt} = N_s m_s \left( \frac{\partial v_s}{\partial t} + v_s \cdot \nabla v_s \right) =
 N_s q_s (E + v \times B) - \nabla \cdot \Phi_s - m_s N_s \omega_0^2 x_s \] 

Finally, we write maxwell's equations, using the relations \( D = \epsilon E\)
where \(D \) is the displacement vector, and \( \epsilon \) is the polarization tensor.

\[\nabla \times B =  u_0 \frac{\partial D}{\partial t} \]
\[ \nabla \times E = -\frac{\partial B}{\partial t} \]

The two maxwell equations can be solved in frequency & time fourier basis to yield:

\[ k \times k \times E + \frac{\omega^2}{c^2} D = 0 \]
We now must solve for the polarization tensor \(\epsilon \)

As always, we solve Newton's laws in frequency space, using left & right circular polarization
ansatz as before:

\[E_{\pm} = \frac{1}{2} \left(E_x \pm i E_y \right)\]
\[r_{\pm} = \frac{1}{2} \left(x \pm iy \right) \]
\[r_z = z \]
\[E_z = E_z\]

\({\bf Approximations}\)

For a "cold" plasma , the stress tensor vanishes.  This is heuristically true, if we consider the pressure components
in the limit T goes to 0 for an ideal gas.

With the approximation, and the new basis of circularly polarized waves, we solve Newton's equations:

\[r_{\pm} = \frac{N_s q_s E_{\pm}}{N_s m_s (\omega_0^2 -\omega^2 \pm \frac{q_s \omega B_0}{m_s})}  = 
\frac{q_s E_{\pm}}{m_s (\omega_0^2- \omega^2 \pm \omega \omega_B)} \]

This value of r can then let us deduce the susceptibility:

\[\chi_{\pm} = \frac{N_s q_s^2}{\epsilon_0 m_s (\omega_0^2 - \omega^2 \pm \omega \omega_B)}\]

The susceptibility tensor made of the $\chi$ we just calculated is a tensor in frequency space for circular polarized light.
In this basis ( the +, - and z basis, where + and - represent different directions of polarizations), 
\[
 \chi =
\left(\begin{matrix}
\chi_{+}  0  0 \\\\
0  \chi_{-}  0 \\\\
0  0  F \end{matrix} \right)
\]

To obtain the corresponding susceptibility tensor for linearly polarized light, we need to 
make a change of basis, applied to the + - subspace.  We note that we made the unitary
transformation:

$$ U=
\left(\begin{matrix}
1& i \\\\
1& -i  \end{matrix} \right)
$$

to change our basis from linear to circular polarized light.

Hence we will rotate the susceptibility tensor with the following unitary transformation,
applied to the $\pm$ subspace only:

$$ \chi_{x,y,z} U \chi_{\pm, z} U^-1$$

We therefore obtain the following susceptibility tensor (for x, y only):

$$ \chi_{x, y} =
\left(\begin{matrix}
\frac{\chi_+ + \chi_-}{2}& i \frac{\chi_+- \chi_-}{2} \\\\
-i \frac{\chi_+ - \chi_-}{2}& \frac{\chi_+ + \chi_-}{2}\end{matrix} \right)
$$

From the definition of the polarizability as
\[\epsilon = 1 + \epsilon_0 \chi \]
we finally obtain a polarizability tensor that is hermitian.

$$ \epsilon=
\left(\begin{matrix}
A&-iC&0 \\\\
iC&A&0 \\\\
0&0&F \end{matrix} \right)
$$
in the x, y, z basis.

We make a few comments:

1.  The polarization matrix is diagonal in the \(\pm \) basis, but isn't diagonal in the x y z basis. 
2.  The off diagonal components reflect the \(v \times B \) coupling between x and y components.
3.  The z component is the normal plasma dielectric without a magnetic field.
4.  The process of substituting variables show above (\(E_{\pm} = \frac12 (E_x \pm i E_y) \)) is extremely
similar to the process of changing operators \(v \pm = (v_x \pm i v_y )\) when solving for landau
levels.
5. we can add another term to the equations of motion, which we can call damping, in the form of 
\( F_f = -\gamma \dot{x_s} \).  In the case of plasmas or electron gas, we can make the solutions interesting
by adding a viscosity factor \(F_v = - \eta \nabla^2 v_s \)

F is the normal polarization tensor without a magnetic field.  While A and C are:

\[A = 1 + \epsilon_0\frac{\chi_+ + \chi_-}{2}\]
\[C = \epsilon_0 \frac{\chi_+- \chi_-}{2}\]

We make the following conclusions:

1. Based on the above calculation, we can plug in the dielectric tensor into the wave equation.
2.  Since the index of refraction can be defined as \(\frac{c|k|}{\omega}\), we can rewrite the equation in terms of:

\[\hat{n} \times \hat{n} \times E + \epsilon \cdot E = 0 \]

This in turns implies that the dielectric tensor is only a function of $\hat n \cdot B$ and $\omega$, which in turn implies 
light wave should not deflect, in the eikonal approximation (in geometrical optics, the light ray should deflect only if
$\nabla n \neq 0$).

This calculation disagrees with the experimental data below:

lpmmc.grenoble.cnrs.fr/UserFiles/File/Tiggelen-Rikken%20.pdf

Now, that doesn't mean you can't deflect light in a magnetic field. The field we considered was uniform.  With a 
non-uniform field, it is easy how to create gradients in the index of refraction.

Uhm.... It seems the phenomena is not simple as we thought.

##References

### The Tiggelen saga
This is the various arguments and counterarguments about how you can or cannot deflect light
with a uniforma magnetic field. 


* tiggelen 2 [[http://prl.aps.org/pdf/PRL/v78/i5/p847_1]]
* 't hooft 2 [[http://prl.aps.org/pdf/PRL/v80/i5/p1114_1]]
* tiggelen 3 [[http://prl.aps.org/pdf/PRL/v80/i5/p1115_1]]
* Yimin [[http://prl.aps.org/pdf/PRL/v90/i9/e099401]]
* tiggelen 4 [[http://prl.aps.org/pdf/PRL/v90/i9/e099402]]
* theoretical justification [[http://pre.aps.org/abstract/PRE/v74/i6/e066610]]

