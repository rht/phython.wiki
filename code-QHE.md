```python
import matplotlib.pyplot as plt 
from numpy import *
import scipy.linalg as ln
import scipy.sparse as sp


##Pauli spin matrices

sx = matrix([[0, 1],[ 1, 0]])
sy = matrix([[0, -1j],[1j, 0]])
sz = matrix([[1, 0],[0, -1]])


### Parameters:

N = 101  #(mesh length)
M = -1.5 #magnetic coupling?
K = linspace(-pi, pi, num = 20)

### Functions
def hamiltonian(ky): #Returns a block sparse matrix that is the tight-binding
    #hamiltonian
    blockA = .5*(sz-sx*1j)#returns the 2by2 block
    blockB = sin(ky)*sy +(M + cos(ky))*sz #returns the diagonal 2by2 block
    diagmatrixA = diag(ones(N-1),1)
    diagmatrixB = diag(ones(N))
    H1 = matrix(ln.kron(diagmatrixA,blockA))
    H2 = ln.kron(diagmatrixB,blockB)
    return H1 + H1.getH() + H2

#### Compute and Plot

### Compute band structure (Vary ky)
spectrum = array([ sort(real(ln.eigvals(hamiltonian(i)))) for i in K])

for i in range(shape(spectrum)[1]):
    plt.plot(K, spectrum[:,i])

plt.ylabel("band energy")
plt.xlabel("k_y")
plt.title("tight binding spectrum (cylindrical boundaries)")
##plt.title("tight binding eqn 15 in xiao liang qi et al: m = 1, ky = .5 pi ")
plt.show()


```

