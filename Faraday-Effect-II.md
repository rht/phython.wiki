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

\[ \Delta n = \frac{\rho e^3 B_0}{n m_o \epsilon_0 (\omega_0^2 -\omega^2)^2} \]

### Correct derivation (Heisenberg Picture)

In the heisenberg picture, the derivation is trivial:
the QM equations of motion for the operators x and p
are similar to their classical counterpart.

### Correct derivation (Schrodinger Picture)

We write the hamiltonian as a sum of both the perturbating field (\(A_E = (\hat{x} \pm i \hat{y}) e^{i(kz-\omega t)}\))
and a background uniform magnetic field \(A_B = \frac{B_0}{2} \left(x \hat{y} - y \hat{x} \right)\)
The vector potential satisfies the coulomb gauge.  Furthermore, we can arbitrarily choose
\(\phi = 0\) thanks to gauge freedom.

\[H = \frac{(p- eA)^2}{2m} = \frac{p^2}{2m} + \frac{e}{2m} \{ p , (A_E+ A_B)\} + \frac{e^2}{4m^2} (A_E^2 + A_B^2 + \{A_E, A_B\}) \]

To first order in the perturbation:

\[H = \frac{p^2}{2m} + \frac{e}{2m} + \frac{e^2}{4m^2} A_B^2+ \frac12 m \omega_0^2 r^2
+ \frac{e}{2m} \{p, A_E\} + \frac{e^2}{4m^2} \{A_E, A_B\}\]
We recognize the first 4 terms as present in the normal field without perturbation,
and identify the perturbation as the last two terms.

We identify the time dependent perturbation as:

\[V'(t) = \frac{e}{2m} (2 A_E \cdot p - i \hbar \nabla \cdot A_E) + \frac{e^2}{2m^2} A_E \cdot A_B\]

note that \(\nabla \cdot A_E = 0\)

Suppose the initial state was the ground state.

The coefficient of the n'th state:

\[c_n = \frac{1}{i \hbar} \int_0^t \sum_i V_{ni} e^{i \omega_{ni}t'} dt' \]

For our case, we only have to worry about transitions from ground to l =1  states:
\[ c_n = \frac{1}{i \hbar} \int V_{n0} e^{i \omega_{n0} t'} dt' \]

We need to evaluate:

\[\langle n \mid V' 0 \rangle \]

Note that 
\[p - eA = \frac{1}{i\hbar} [x,H_0 + V'] =  \frac{1}{i \hbar} [x, H_0] \]
which allows us to write
\[V' = \frac{e}{m} i \hbar [x, H_0]+ \frac{e^2}{2m^2} A_E \cdot A_B\]

where \(H_0\) is the unperturbed hamiltonian.