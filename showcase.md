(See the raw version of this page)

**bold**, _italic_, `int code = 42;`

1. numbered list
2. numbered list

Equation:

\[\psi({\skew0\vec r}) = \psi_0({\skew0\vec r}) - \frac{m}{2\pi\hbar^2} \int_{{\rm all\ }{\skew0\vec r}^{\,\prime}}
    \frac{e^{{\rm i}k |{\skew0\vec r}-{\skew0\vec r}^{\,\prime}|}}{|{\skew0\vec r}-{\skew0\vec r}^{\,\prime}|} V({\skew0\vec r}^{\,\prime}) \psi({\skew0\vec r}^{\,\prime}) {\,\rm d}^3{\skew0\vec r}^{\,\prime}\]

```latex
\psi({\skew0\vec r}) = \psi_0({\skew0\vec r}) - \frac{m}{2\pi\hbar^2} \int_{{\rm all\ }{\skew0\vec r}^{\,\prime}} \frac{e^{{\rm i}k |{\skew0\vec r}-{\skew0\vec r}^{\,\prime}|}}{|{\skew0\vec r}-{\skew0\vec r}^{\,\prime}|} V({\skew0\vec r}^{\,\prime}) \psi({\skew0\vec r}^{\,\prime}) {\,\rm d}^3{\skew0\vec r}^{\,\prime}
```

Latex environment:
\[
\begin{equation}
    i\hbar d_t | \psi \rangle = \hat{H} |\psi \rangle
\end{equation}
\]
\[
\begin{enumerate}
\item a
\item b
\end{enumerate}
\]
Code:

```python
from numpy import *
import scipy.special as sp
import matplotlib.pyplot as P


G = 4.306e-6
rho0 =  1.144e7 
Sigma0 = 6.594e8
RD = 2.63 #in kpc
rc = 6.414 #in kpc

def gdisk(r):
    y = r / (2 * RD)
    return 4 * pi * G * Sigma0 * (RD / r) * (y ** 2) * \\
           (sp.i0(y) * sp.k0(y) - sp.i1(y) * sp.k1(y))
```

![xkcd](http://imgs.xkcd.com/comics/headache.png)

# Section

this is a paragraph

- item1
- item2
- item3

<table>
<tr>
<td>cell1</td>
<td>cell2</td>
</tr>
</table>

Further reading: [[http://github.github.com/github-flavored-markdown/]]


