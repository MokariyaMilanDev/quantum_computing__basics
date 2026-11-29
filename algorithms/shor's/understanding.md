> ! This my basic understanding of algorithm

### Basic Info

Mathematician: Peter Shor
In: 1994
Purpose: To find the prime factors of large integers in polynomial time.

### How It Works

> Shor's algorithm combines classical math with quantum computing:

##### Classical reduction:

- Factoring a large number $N$ is converted into finding the period $r$ (or order) of a function $f(x) = a^x \bmod N$ for a chosen number a coprime to $N$.

##### Quantum period-finding:

- A quantum computer evaluates states in superposition, uses a quantum Fourier transform to reveal the repeating cycle's frequency, and measures the output.

##### Classical post-processing:

- Algorithms like continued fractions and Euclidean GCD extract the period $r$ and compute non-trivial factors of $N$ from \(a^{r/2} \pm 1\) (restarting if $r$ is odd or gives a trivial factor).

### Why It Matters

##### Cryptography impact:

- Factoring large numbers and solving discrete logarithms efficiently would break public-key systems such as RSA and elliptic-curve cryptography (ECC), driving the shift toward post-quantum cryptography.

##### Hardware hurdle:

- Breaking large cryptographic keys in practice still requires fault-tolerant quantum computers with millions of physical qubits due to error-correction overhead.

---

Source: https://www.youtube.com/watch?v=YtzqPxetE8k
Where from I learn following

$f(x) = a^xmodN$

$N$ - It is the composite number to be factored
$a$ - It is randome integer co-prime to $N$

```
If the total number of states is 2048
The period is 11
The result will be close to multiples of
2048/11=186

Knowing the period (R = 11)
# Lets you find the factors of the number.

Continued Fraction
372/2048~0.1816
```
