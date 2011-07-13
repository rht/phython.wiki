```python
import math as m
import matplotlib.pyplot as plt 
import numpy as np
import scipy.linalg as ln
import scipy.sparse as sp
import numpy.linalg as eig


##Pauli spin matrices

sx = np.array([[0, 1],[ 1, 0]])
sy = np.array([[0, -1j],[1j, 0]])
sz = np.array([[1, 0],[0, -1]])

### Parameters:

N = 150  #(mesh length)
pi = m.pi
M = -1.5 #magnetic coupling?
K = list(np.linspace(-pi, pi, num = 20))
Band = []

### Functions

def blockA(ky): #returns the 2by2 block
    A = .5*(sz-sx*1j)
    return A

def blockB(ky): #returns the diagonal 2by2 block
    B = m.sin(ky)*sy +(M+ m.cos(ky))*sz

    return B

def hamiltonian(ky): #Returns a block sparse matrix that is the tight-binding
    #hamiltonian
    F = blockA(ky)
    G = blockB(ky)
    listmatrixA = []
    listmatrixB = []
    for i in range(N):
        listmatrixA.append(F)
    for j in range(N-1):
        listmatrixB.append(G)
    H1 = apply(ln.block_diag, listmatrixA)
    H1 = H1[2:, 0:2*(N-1)]
    H1 = H1 + np.array(np.matrix(H1).getH())
    H2 = apply(ln.block_diag, listmatrixB)

    H = H1 + H2
    
    return H

#### Compute and Plot

##A = hamiltonian(0)
##v = np.sort(np.real(np.linalg.eig(A)[1]))
##
##
##plt.plot(np.arange(len(v)), v)
##plt.ylabel("eigenvalues")
##plt.title("tight binding eqn 15 in xiao liang qi et al: m = 1, ky = .5 pi ")
##plt.show()



### Compute band structure (Vary ky)


def band():
    for j in K:
        A = hamiltonian(j)
        v = np.sort(np.real(np.linalg.eig(A)[0]))
        Band.append(v)
    return np.array(Band)
        

spectrum = band()

for i in range(np.shape(spectrum)[1]):
    plt.plot(K, spectrum[:,i])

plt.ylabel("band energy")
plt.xlabel("k_y")
plt.title("tight binding spectrum (cylindrical boundaries)")
plt.show()

```

