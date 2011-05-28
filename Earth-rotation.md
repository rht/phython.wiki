## Annual Earth Rotation Rate

## Notations

* \(R_{cm}\): the radial vector from the center of the sun to the center of the earth
* ${\bf r'}$: the vector from the center of mass of the earth to element of mass under consideration
* $\alpha '$: the angle between the previous 2 vectors
* $v$: the orientation of the earth about a certain axis relative to the earth/sun plane.

## Numerical Facts

1. Best data source: International Earth Rotations and Reference Systems Service [[IERS|http://www.iers.org/nn_10964/sid_64234FCF908C6F766CBC4823E8D8633C/nsc_true/IERS/EN/DataProducts/data__cont.html?__nnn=true]] [[http://www.iers.org/SharedDocs/Bilder/EN/Variations__in__the__duration__of__the__day,property=default.png]]
1. From [[http://hypertextbook.com/facts/2002/JasonAtkins.shtml]] (suspicious)
[[http://hypertextbook.com/facts/2002/JasonAtkins.gif]] we see that the change in the period of rotation of the earth is about \(0.12s / 86367.82s \approx 1.4\times10^{-6}\). Even though the current trend in the rate of rotation is speeding up, the rate is actually decreasing for a longer period of time.

1. The earth's orbital eccentricity: 0.0167 and oblateness [[http://www.sciencemag.org/content/297/5582/831.abstract]]
1. Equatorial radius: 6378136.6 m , polar radius: 6356751.9 m
1. perihelion: January 3-5, aphelion: July 3-7

# Possible explanations

1. Spin-orbit coupling (irrelevant)
1. Systematic error in the definition of "1 day": solar day (\(10^{-4}\)) vs sidereal day vs stellar day
1. Atmospheric and Oceanic circulation (\(10^{-8}\)) [[http://onlinelibrary.wiley.com/doi/10.1111/j.2153-3490.1950.tb00318.x/pdf]], [[http://onlinelibrary.wiley.com/doi/10.1111/j.2153-3490.1951.tb00787.x/pdf]]
1. [[Tidal bulge|http://en.wikipedia.org/wiki/Earth_tide]]:
    * moon (27.555 days): 21.33 mm
    * semi-diurnal sun (0.5 yr): 18.79 mm (\(\approx 10^{-11}\))
    * diurnal sun (1.0 yr): 2.97 mm
1. ""Note that every year, the rate of rotation slows for (the greater) part of the year and speeds up for a lesser part of the year. Why do you think this is? It is due to differential behaviour of the north and south poles during the year, as they alternatively enter winter and summer and the (more rigid) mass of sea ice replaces the surface of Arctic or Antarctic oceans. There is a differential torque between the poles, and differently behaving ocean tides. Winds and polar jet streams move north and south and encounter different mountain ranges at different velocities during different seasons, and the angular momentum of the atmosphere is transferred to the solid earth. Weather and climate patterns shift, creating fears of global warming or cooling, and the earth responds by minutely changing it's rate of rotation. Even the thickness of the denser parts of the polar atmosphere draws in to lower altitudes, bringing the stratosphere closer to the surface at some times.""


## 1. Spin-orbit coupling (irrelevant)
###1.1 Ansatz by using conservation of energy and angular momentum

We will consider conservation of angular momentum in the direction perpendicular to the motion, call it z.  Call $L_s$ the spin angular momentum magnitude, equal to $I_2 \dot{\theta}$.  The orbital angular momentum, on the other hand, can be $ MR^2 \dot{\phi}$.  We apply conservation of energy and momentum, ignoring the sun's contribution (E, L are constants of motion):

\[
    \frac{1}{2}(M\dot{R}^2 + MR^2 \dot{\phi}^2)+ \frac{(I_2 \dot{\theta})^2}{2 M R^2}  - GM_s M \frac{1}{R}= E
\]

\[
    I_2 \dot{\theta} \cos(\gamma) + MR^2 \dot{\phi} = L
\]

Assume that the repetition of \(\omega_s\) will repeat annually at the epogee of the elliptical orbit.  
Then \(\dot{R}\) will be 0 at those points.

If we plug the second equation into the first for $\dot{\phi}$ we have:

\[
    \left(\dot{R}^2 + R^2 (\frac{L- I_2 \dot{\theta} \cos{\gamma}}{MR^2})^2+ \frac{(I_2 \dot{\theta})^2}{M^2 R^2}  - \frac{2GM_S}{R}\right) = \frac{2E}{M}
\]

Because E and L does not tell anything about the physics of spin orbit coupling, we do not expect to be able to extract \(\omega_s\) maximum and minimum from just assuming ideal elliptical orbital parameters and solving for \(\omega\) at \(R_{max}\) and \(R_{min}\). 

However, we can approach the problem as follows.  

\[
    L_1 + S_1|_{apoapsis} = L_2 + S_2|_{periapsis}
\]

\[
    \frac{L_1^2}{2mr_1^2}+ \frac{S_1^2}{2I}- \frac{\alpha}{r_1}= \frac{L_2^2}{2mr_2^2} + \frac{S_2^2}{2I}- \frac{\alpha}{r_2}
\]

We have 6 variables: $L_1, L_2, S_1, S_2, r_1, r_2$, where S is the spin angular momentum, L is
the orbital angular momentum.  Note $\alpha $ is a constant corresponding to the gravitational energy. We can make the following assumptions:

* The orbit-coupling is annually periodic
* The times of maximum and minimum spin occur at the apoapsis and periapsis, where $\dot{R}= 0$
* The spin is larger when it is at the apoapsis (experimental data), i. e. at 1
* $S_1 = S_0 + \Delta S$, $S_2 = S_0 - \Delta S$ and trivially: $L_1 = L_0 + \Delta S$, $L_2 = L_0 - \Delta S$, where $S_0$ and $L_0$ denote the average spin and orbital angular momenta respectively


Because the original orbital motion satisfies the conservation of energy (note: \(\dot{r}\) is zero at apo/perigee):

\[
    \frac{L_0^2}{2mr_1^2} - \frac{\alpha}{r_1} = \frac{L_0^2}{2m r_2^2}- \frac{\alpha}{r_2}
\]

because \(L_0\) corresponds to the orbital angular momentum before any spin-coupling was applied.  We plug in our ansatz about the spin coupling term, and obtain the following equations:

\[
 0   = \frac{L_0}{m}  \left(\frac{1}{r_1^2}+ \frac{1}{r_2^2} \right) + \frac{\Delta S}{2m} (\frac{1}{r_2^2}- \frac{1}{r_1^2}) - 2 \frac{S_0}{I}
\]
approximately
\[
0 = \frac{L_0}{m r^2} + \frac{\Delta S }{2m r^3}\delta r - \omega_0
\]

This method does not lead to a sensible answer!!  Our approach does not endogenize $\Delta I$, the seasonal change in moment of inertia.

We have an unknown variable, R.  If we approximate that the radial coordinate is not very different even when coupling is applied, we can substitute the normal values of R obtained from solving point particle central force motion into the equations. 




###1.2 Lagrangian approach
The potential energy can be written as:
\[
    V(R_{cm}, v) = \int dV' \rho({\bf r'}) \frac{-GM}{\sqrt{R_{cm}^2 + r'^2 - 2r'R_{cm} \cos(\alpha')}}
\]
This form of the integral makes it easy to taylor expand the integrand, according to the famous multipole expansion.
\[
    V(R_{cm}, v) =- \int dV' \rho({\bf r'}) \frac{GM}{R_{cm}} \sum_l (\frac{r'}{R_{cm}})^l P_l (\cos(\alpha'))
\]

Where $P_l$ denotes orthonormalized legendre polynomials. We note the integral vanishes for all $l>0$, for a spherical distribution.  Hence, this expansion allows us to put increasing accuracy to corrections from a spherical matter distribution.

Let's extract information by examining successive values of l.

1. For l = 1, we have an integral over \(\rho({\bf r'})\frac{r'}{R} \cos(\alpha')\) which vanishes if we choose the center of mass to be our origin (we can make dipole moment of any charge distribution of single polarity to vanish).
2. For l = 2
\[
    P_2(x) = \frac{1}{2} (3 x^2 -1) = \frac{1}{2}(2- 3\sin(\alpha')^2)
\]
\[
    \int \rho({\bf r'})dV' r'^2 \frac{1}{2}(2-3\sin(\alpha')^2) = \frac{1}{2}(I_1 + I_2 + I_3 - 3I)
\]

Where $I_i$ represent moments about orthogonal axis and I represent the moment about the axis going through $R_{cm}$.  We can arbitrarily pick the 3 moments to be along principle axis.

For our purposes, expanding along l = 2 is enough.

###Application to Earth's rotation

Let us now see why the spin of the earth changes.  We can model the earth as an oblate ellipsoid 
of constant density $\rho_0$ that rotates initially rotates along the principle axis defining rotational symmetry 
(Call the moment about that one $I_2$).  
This sets our initial conditions. The 2 other principle axis are equal and called $I_1$.  
Let the angle between the plane of rotation and the ellipsoid be approximately $\theta = 23$ degrees.  
The precession time for the earth's axis is 23000 years (see Kleppner), hence we will ignore precession as its time scale is much larger than the time scale of the evolution we are interested in.

Let us break in terms of the free parameters the system can have.  The free parameters are:$R_{cm} = R$ because the distance to the sun varies, $\phi$ because the angular variable about the sun of the earth's CM varies, $\gamma$ because the axis of spin of the earth varies, and $\gamma$ because the spin rotation angle also varies.  Note we have reduced the number of free parameters of the rigid body of 6 to 4.

###Lagrangian:

\[
    L = T- V = \frac{1}{2} \left(MR^2  \dot{\phi}^2 + M \dot{R}^2 + I_2 \dot{\theta}^2 + I_1 \dot{\gamma}^2 \right)+ \frac{GM_sM}{R}+ GM_s \frac{1}{R^3} \left(2I_1 + I_2 - 3I \right)
\]

For an ellipsoid of constant density, \( I_1 = M \frac{R_1^2 + R_2^2}{5}\), \( I_2 = M \frac{2R_1^2}{5}\)  where $R_1$ denotes the radial distance to the equator, $R_2$ denotes the radial distance to  the north pole.

## References

1. [[http://en.wikipedia.org/wiki/Earth%27s_rotation]]
1. [[http://en.wikipedia.org/wiki/Figure_of_the_Earth]]
1. [[http://hypertextbook.com/facts/2002/JasonAtkins.shtml]]
1. [[http://www.physicsforums.com/showthread.php?t=343608]]
1. [[http://www.iers.org/nn_10964/sid_64234FCF908C6F766CBC4823E8D8633C/nsc_true/IERS/EN/DataProducts/data__cont.html?__nnn=true]]
