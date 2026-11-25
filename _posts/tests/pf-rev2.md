Even if $gcd(x,m) \not= 1$ (that is, $x,m$ are not coprime), then Euler's Totient Theorem will still hold! In this case, $gcd(x,m) > 1$ implies that $x,m$ share a common factor. We also have $m =pq$, where $p,q\in\mathbb{N}$ are distinct primes. This means, without loss of generality (WLOG), we have two cases: (1) $p|x$ *and* $q|x$, or (2) $p|x$, but $q\not|x$. (Note: $x|p, q$ since $p,q$ are primes.)

- **Case 1:** If both $p|x$ and $q|x$, then WLOG:

$$x\equiv 0 (\bmod p)$$

So, for any $k, u\in\mathbb{N}$, 

$$x^{ku}\equiv 0^{ku}\equiv 0 \equiv x (\bmod p)$$

Or, in short, 

$$x^{ku}\equiv x (\bmod p)$$

Similarly, $q|x \implies x^{ku}\equiv x (\bmod q)$. Therefore, by the Chinese Remainder Theorem (CRT), $\exist ! 0\leq x< pq$ such that

$$x^{ku} \equiv x (\bmod pq)$$

In other words, there is a **unique** solution to

$$x^{ku} \equiv x (\bmod m)$$

- **Case 2:** WLOG, $p|x$, $q\not|x$. From Case 1, we know

$$x^{ku}\equiv x (\bmod p)$$

We also know $q\not|x \implies gcd(x,q) = 1$. So, Euler's Totient Theorem applies:

$$x^{\phi(q)} \equiv 1(\bmod q)$$

Recall we chose $k$ to be prime. Then, $gcd(k,\phi(q)) = 1$. This implies the existence of Bezout's coefficients such that

$$1 = ku - \phi(q)v$$

$$ku = 1+ \phi(q)v$$

Observe:

$$x^{ku} \equiv x^{1+ \phi(q)v} \equiv x\cdot [x^{\phi(q)}]^v (\bmod q)$$

By Euler's Totient Theorem:

$$x^{ku} \equiv x\cdot [1]^v (\bmod q)$$

$$x^{ku} \equiv x (\bmod q)$$

Therefore, again by the CRT, $\exist ! 0\leq x < pq$ such that

$$x^{ku} \equiv x (\bmod m)$$

(Note: In the case that $p,q\not|x \implies m\not| x$, this result is recoverable without the CRT.)

Therefore, regardless of $gcd(x,m)$, we will *always* have the congruence $x^{ku} \equiv x (\bmod m)$.  

Furthermore, given RSA depends on finding a unique solution to the congruence

$$x^k \equiv b (\bmod m)$$

We know there will exist a unique solution to

$$x^{ku}\equiv b^u \equiv x (\bmod m)$$

as well. 