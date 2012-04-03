It seems like the heat capacity of molecular hydrogen deviates significantly from the theoretical
prediction of just the center mass energy, harmonic vibrational energy and rotational energy.
We will try to explain this disparity in the following document.

*bold*
Important facts: characteristic temperature for rotation (85 K), vibration (6215 K)
[[http://oi54.tinypic.com/35iyaua.jpg]]
There are many things that could "go wrong".

## 1. Anharmonic potential

Maybe the heat capacity deviation can be explained by anharmonicity of the vibrational term.
Based on our previous experience with QM rotational correction, it seems that anharmonic is a good candidate for the 'bump' in our data.

We'll compute those using just the additional terms. Suppose our potential terms for vibration looks like:
\[V(r) = k_2 r^2 + k_3 r^3 + k_4 r^4 + ...\]

You may say that the extra terms will give us the required extra degree of freedom, but things might not be that simple because both the harmonic and the anharmonic potentials share a single parameter. The relevant part of the partition function will then be:

\[Z(\beta) = \int dr \exp(-\beta(k_2 r^2 + k_3 r^3 + k_4r^4 + ...))\]
\(Z(\beta)\) can't be solved analytically (lies. actually you can, up to \(r^4\)), so we will expand it around the quadratic term to get

\[ e^{-\beta k_2 r^2} (1 - \beta k_3 r^3 - \beta k_4 r^4 - \frac{(\beta k_3)^2}2 r^6 - . . .) \]

Only the terms with even power can survive the integration, so 

After hours of algebra, we get
\[ \langle E \rangle = \frac12 \left( \frac1\beta - \frac2{\beta^2}(\frac34 \frac{k_4}{k_2^2}+ \frac{15}{16}\frac{k_3^2}{k_2^3}) - . . . \right)\]

We are not surprised that the anharmonicity causes the heat capacity to go down.  It makes the spring stiffer (the gap between energy levels widen), so there are less quantum excitations caused by thermal fluctuation. I have calculated the order of magnitude of the anharmonic term, and they are not that significant in our temperature range (300K - 6000K). Maybe we just need more set of harmonic oscillators, which means...

## 2. We can store heat in molecular orbital transition

It may be that electronic transitions within molecular orbitals are important.
Reproducing the energy for a two state system (bonding to anti-bonding) heat capacity, we obtain:
\[E =  \frac{\Delta e^{-\beta \Delta}}{1+ e^{-\beta \Delta}}\]
\[\frac{dE}{dT} = k_B (\frac{\Delta}{kT})^2 \frac{e^{\beta \Delta}}{(1+ e^{\beta \Delta})}\]

Sorry, I was kidding. Actually, the hydrogen molecule will dissociate when it reaches anti-bonding state. Therefore, the previous
calculation is erroneous.

Let us now consider orbital distortion (aka, electron motion), which may be caused by the background photon gas
or collisional processes.
The easiest way to consider this effect is to notice that the motion of the electron can be represented as dipole polarization. We have yet another harmonic oscillator, so without further ado (note: \(\hbar \omega_{dipole} / k_B \approx 26000 K\)).

From the relation
\[\mathbf{p} = e\mathbf{r} = \epsilon_0 \alpha \mathbf{E}\]

\[ \text{(dipole energy)} = \frac12 \epsilon_0 \alpha E^2 = \frac12 k r^2 \]

[[http://oi52.tinypic.com/ff5vee.jpg]]
Now we finally have our first noticeable improvement to our model. We didn't expect it at first, because the characteristic temperature of this harmonic oscillator is too high.


However, we have several concerns about this  polarizability model:

1. **We have two electrons in a Hydrogen molecule. Does that mean two vibration degree of freedom?** It is likely that they only differ by spin sign, and hence share the same spatial orbital.
1. **If we want a better model, why don't we just throw all the electron orbital states ("n states system" as usual) into the partition function altogether? If we only consider polarizability, we are restricting our orbital transition to be allowed only by interaction with light (dipole transition). Other than direct interaction with thermal photon, our molecules sometimes collide with each others, too.**
Actually, the reason why we start with dipole transition is because it will make the perturbation hamiltonian look like a harmonic oscillator term -- it's the lowest order approximation to our electronic motion. Furthermore, the lowest order perturbation term in collision process is a harmonic oscillator, too. Which means, the rest of the terms (anharmonic) will only reduce the contribution of electron orbital to Hydrogen specific heat.
*(One more point to note: light could excite terms other than dipole, if we allow higher order terms.)*

TODO:

1. change the unit of the plot (use something like \(k_B /2\))
1. 'detour' : implement path integral monte carlo (not sure if it's appropriate) algorithm to calculate the partition function.

## 3. Dissociation (not that relevant, this is just a detour)

Hydrogen molecules can dissociate, as previously mentioned, which makes us think
that we might have to consider the thermodynamic of a hydrogen atom and molecule mixture
instead.
(this is an excuse to think about the derivation of Saha equation, which you should check on wikipedia).
At equilibrium, the rate of change of H2 number density (m) is zero (and so does H number density, n).
There are two contributions to the change in m:

1. Dissociation of H2, which has a characteristic frequency = (velocity of vibration) / (distance between H)
1. Recombination of 2 H atoms, characteristic frequency = (velocity of H atom) / (mean free path)

Mathematically (due to laziness, I opted to equate both velocities),
\[  \frac{dm}{dt} = 0 = -\frac{v m}l e^{-\Delta E / kT} + \sigma v n^2/2  \]
now we arrive at Saha equation
\[\frac{n^2}{2m} = \frac1{l\sigma}e^{-\Delta E / kT}  \]
Now we can use this technology to find the fraction of H atoms. Our modified equation for specific heat is
\[C_{total} = C_{H2}(1-f) + C_H f\]
But wait, we know that \(C_H \lt C_{H2}\), so it will only make the plot 'worse'.
I should have looked at this plot before I even started to consider dissociation..

[[http://csep10.phys.utk.edu/astr162/lect/stars/H-ionization.gif]]

TODO: if you want another detour, we can try to calculate the cross section for the to H atom to form H2

## 4. Stretching of the hydrogen bond length
The H2 molecule stretches because of the centrifugal force of its rotation, which is then balanced by the spring between the two proton
\[
\frac{L^2}{2I} \frac2r= K \delta r
\]
This elongation will modify the specific temperature for molecular vibration and dipole polarization (the moment of inertia too, but we don't need to account for this because at high temperature it will contribute \(k_B T\) regardless of the value of I).
### polarizability
Here is the classical estimate of the 'spring constant' of the electron polarizability
\[
k = 2 e^2 / (r/2)^3 = k_0 (\frac{r_0}{r})^3
\]
Hence the specific

[[http://oi53.tinypic.com/qosx2d.jpg]]

## Appendix
### Code
As final souvenir, here is the code to compute hydrogen's spring constant
```python
from PyQuante.Molecule import Molecule as mol
from PyQuante.hartree_fock import rhf
from pylab import *
def bondpotential(x):
    return rhf(mol('H2', [ (1, (0,0,0)), (1,(x,0,0)) ]))[0]
plot(*zip(*[ (i,bondpotential(i)) for i in arange(0.3,8,0.1)]))
```
### H2 potential energy vs distance between Hydrogen atom
[[http://oi51.tinypic.com/16ixox2.jpg]]
```python
#http://webbook.nist.gov/cgi/cbook.cgi?ID=C1333740&Units=SI&Mask=1#Thermo-Gas

#selected properties on hydrogen
#http://www.boulder.nist.gov/div838/Hydrogen/PDFs/McCarty.Hord.Weber.1981.monograph168.pdf
#selected topics on hydrogen fuel
#http://www.boulder.nist.gov/div838/Hydrogen/PDFs/Hord(ed.)1975.NBSIR%2075-803.pdf
#polarizability of the hydrogen molecule
#http://jcp.aip.org/resource/1/jcpsa6/v46/i4/p1426_s1

#low temperature specific heat (ortho vs para)
#http://ocw.tudelft.nl/fileadmin/ocw/courses/AdvancedStatisticalMechanics/res00030/!486973746f7279206f6620746865206465736372697074696f6e206f662074686520687964726f67656e20676173.pdf
#ionization of hydrogen
#http://csep10.phys.utk.edu/astr162/lect/stars/spectra.html

#less useful links
#http://www.wag.caltech.edu/home/jsu/Thesis/node31.html

from pylab import *
from scipy.constants import *
from scipy.misc import derivative as deriv
from scipy.integrate import quad
#from PyQuante.Molecule import Molecule
#from PyQuante.hartree_fock import rhf

#brute force anharmonic specific heat calculation with partition function
def anharmoniccvib(T):
    k2 = 0.782
    k3 = -34.1
    k4 = 34.88
    def logZ(T):
        foo = lambda x: exp(( -k2*x*x -k3*x*x*x - k4*(x**4) ) /  T )
        return log(quad(foo,-Inf,Inf)[0])
    energy = lambda x: x**2 * deriv(logZ,x,dx=1e-6)
    #return R*( 1/2. + deriv(energy,T,dx=1e-6 )) # 1/2 from kinetic energy
    #from perturbation theory
    return R * (1 - (k*T/1.6e-19) * 9. / 4 * k4 / (k2**2))

#def bondpotential(x):
    #h2 = Molecule('h2',[(1,(0,0,0)),(1,(x,0,0))])
    #return rhf(h2)[0]

def NISTcp(T):
    param = []
    if 298 < T < 1001:
        param += [33.066178, -11.363417, 11.432816, -2.772874, -0.158558]
    elif 1000 < T < 2501:
        param += [ 18.563083, 12.257357, -2.859786, 0.268238, 1.977990  ]
    elif 2500 < T < 6000:
        param += [ 43.413560, -4.293079, 1.272428, -0.096876, -20.533862 ]
    t = T/1000.
    return param[0] + param[1]*t + param[2]*t*t + param[3]*t*t*t + param[4]/(t*t)

def atomfraction(T):
    l = 1.47 * 5e-11
    sigma = l * l
    coeff = .5 * 1e5 /(k*298) * l * sigma
    if T > 950:
        b = coeff * exp( 52452.3639093575 /T) #4.52eV/k_B
        return (sqrt(4*b + 1) -1)/(2*b)
    else: return 0

cHO = lambda x: R * (x**2) * exp(x)/((exp(x)-1)**2)

def theorycpatom(T):
    # angular frequency from polarizability 6.9e16 Hz
    ratiovibatom = 527037/T #hbar * 6.9e16 / k
    return 5.*R/2 #+ cHO(ratiovibatom)

def crot(ratiorot):
    A = sum([(2*l+1)* ((l*(l+1))**2) * exp(-l*(l+1)*ratiorot) for l in range(30) ])
    B = sum([(2*l+1)* (l*(l+1)) * exp(-l*(l+1)*ratiorot) for l in range(30) ])
    Z = sum([(2*l+1)*  exp(-l*(l+1)*ratiorot) for l in range(30) ])
    return (A/Z- (B/Z)**2) * ratiorot * ratiorot * R

def theorycpmolecule(T):
    ratiorot = 85./T
    ratiorotelectron = 1000./T
    ratiovib = 6215. /T
    ratiodipole = 26000. /T
    cvib = cHO(ratiovib)
    cdipole = cHO(ratiodipole)
    return R + 1.5*R + crot(ratiorot) + 2* cdipole + cvib  #+ anharmoniccp(T)  #+cvib

def theorycp(T):
    f = atomfraction(T)
    return (1-f)*theorycpmolecule(T) + f*theorycpatom(T)

xaxis = range(300,6000,20)
p1= plot(xaxis, [NISTcp(i) for i in xaxis])
#p2= plot(xaxis, [theorycp(i) for i in xaxis])
p2 = plot(xaxis,[theorycpmolecule(i) for i in xaxis])
xlabel("Temperature (K)")
ylabel("Specific heat (J/(kg mol))")
title("Hydrogen molecule specific heat with Ctrans,Crot,Cvib,Cdip")
#legend([p1, p2], ["exp", "theory"], loc = "lower right")
show()

```

## Behind the scene
([[wolfram alpha stuff for the partition function|http://www.wolframalpha.com/input/?i=integral%28-infinity%2Cinfinity%29+e^%28-a+x*x%29+x^6]])
anharmonic partition function
\[ Z(\beta) = \sqrt{\frac{\pi}{\beta k_2}}(1- \frac34 \frac{\beta k_4}{(\beta k_2)^2} - \frac12 \frac{15}8 \frac{(\beta k_3)^2}{(\beta k_2)^3}  - . . . )\]

####Data
[[http://203.185.69.29/sukit/paper/00PROC/2004X-H-vib-mrs/H3_6_preprt.pdf]]
\[k_2 = 0.782 eV/\mathring{A}^2 ; k_3 = -34.10 eV/\mathring{A}^3 ; k_4 = 34.88 eV/\mathring{A}^4\]

Note: They are calculated by using the pseudopotential (as implemented in the FHI98 code)