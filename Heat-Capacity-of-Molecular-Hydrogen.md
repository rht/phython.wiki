It seems like the heat capacity of molecular hydrogen deviates significantly from the theoretical
prediction of just the center mass energy, harmonic vibrational energy and rotational energy.
[[http://oi54.tinypic.com/35iyaua.jpg]]
### Level 0

Maybe the heat capacity deviation can be explained by anharmonicity of the vibrational term.
We'll compute those using just the additional terms.

Suppose our potential terms for vibration looks like:
\[V(r) = k_2 r^2 + k_4 r^4 + ...\]

We note that up to 4th order, the potential energy for the 3rd order does not contribute.

Our partition function will then be:

\[Z(\beta) = \int dr \exp(-\beta(k_2 x^2 + k_4x^4 ...))\]

Integrating this expression leads to:

\[ Z(\beta) = \sqrt{\frac{\pi}{\beta k_2}}(1- \frac34 \frac{\beta k_4}{(\beta k_2)^2}) \]

###Data
[[http://203.185.69.29/sukit/paper/00PROC/2004X-H-vib-mrs/H3_6_preprt.pdf]]
\[k_2 = 0.782 eV/amstrong^2\]
\[k_3 = -34.10 eV/amstrong^3\]
\[k_4 = 34.88 eV/amstrong^3\]

Note: They are calculated by using the pseudopotential (as implemented in the FHI98 code)

### Level 1

Maybe electronic transitions within molecular orbitals are important.

From a two state system heat capacity, we have:

\[E =  \frac{\Delta e^{-\beta \Delta}}{1+ e^{-\beta \Delta}}\]
\[\frac{dE}{dT} = k_B (\frac{\Delta}{kT})^2 \frac{e^{\beta \Delta}}{(1+ e^{\beta \Delta})}\]

### Level 2

What about the polarization?  Polarization of the hydrogen molecule leads to an additional
degree of freedom.