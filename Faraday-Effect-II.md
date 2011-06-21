Faraday effect is so much fun we decided to create a second installment.  This second installment is mainly concerned with the
quantum mechanical derivation of the faraday effect.

### Zeeman Splitting

Basically, our idea is to find a nice gauge to work with to get an explicit Zeeman Splitting term
inside our Hamiltonian.  We claim this is the symmetric gauge, 
where \[A = \frac12 B \times r \]

In that gauge,  the Hamiltonian for a charge is:

\[H = \frac{1}{2m}(p - eA/c)^2 = \frac{p^2}{2m} - \frac{e}{4mc} \left(-(p \times r) \cdot B + B \cdot (r \times p) \right)+ \frac{e^2}{8mc^2}(B \times r)^2 \]

Noting that 
\[B \cdot (p \times r) = B_i \epsilon_{ijk} p_j r_k = \epsilon_{ijk} B_i ([p_j, r_k] + r_k p_j)\]

We can simplify our Hamiltonian

\[H = \frac{p^2}{2m} + \frac{e}{2mc} B \cdot L + \frac{e^2}{8 mc^2}(B \times r)^2\]

If we ignore the 3rd term which is \(O((e/c)^2)\), we have an explicit \( \mu \cdot B\)

### Electron in harmonic potential

If you put an electron in a harmonic potential, your Hamiltonian looks like:

\[H = \frac{p^2}{2m} + \frac12 m \omega_0^2 r^2 + \frac{e}{2mc} B \cdot L\]

### Incorrect Derivation
We argue that under a weak pertubative field, only the ground state and the first excited states matter.
The first excited state is triply degenerate for a spherical oscillator.  If we label the states by 
the total and z angular momentum \(\mid l, m \rangle\)

Then there are 2 kinds of transitions of importance, by the selection rules
for spherically symmetric potential \( \Delta l = \pm 1\) and \(\Delta m = \pm 1, 0\)

\[\mid 0 0\rangle \rightarrow \mid 1 1 \rangle; \omega_+ = \omega_0+ \Delta\]
\[\mid 0 0 \rangle \rightarrow \mid 1 -1 \rangle ; \omega_0 \] 
\[\mid 0 0 \rangle \rightarrow \mid 1 0 \rangle; \omega_- = \omega_0 - \Delta \]

We note the second transition, where \(\Delta m = 0\) is impossible:  since the 
polar axis of photon is along the z direction, either a +1 or a -1 transition in m must occur.

Because of Zeeman splitting, the two other transitions do not have the same energies of transition,
which leads to the differing frequency of transition \(\omega_{\pm}\).
The amount of splitting of energy is determined from strong field zeeman splitting
of orbital angular momentum:
\[\omega_{\pm} = \omega_0  \pm \frac{eB}{2m} \]
which leads to an erroneous

\[ \Delta n = \frac{\rho e^3 B_0}{n m_o \epsilon_0 (\omega_0^2 -omega^2)^2} \]

1st order perturbation theory gives us the appreciable probability of transition from the ground state 
(l = 0 , m = 0) only to the first excited states:


We claim (NOTE: this is where it goes awry) that + photons only drive transitions of \(\Delta m = +1\),
and the - photons only drive transitions of \(\Delta m = -1\)

This implies that a circularly polarized light "sees" harmonic oscillators with a differing
spring constant , i. e., the index of refraction are computed with \(\omega_{\pm} \rightarrow n_{\pm}\)

This leads to 
\[n_{\pm} = \sqrt{1+ } \] 
