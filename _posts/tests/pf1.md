Even if $gcd(x,m) \not= 1$ (that is, $x,m$ are not coprime), then Euler's Totient Theorem will still hold! In this case, because $p,q$ are prime in the definition of $m:= pq$ we know $gcd(x,p) = gcd(x,q) = 1$. Then, Euler's Totient Theorem can be applied, resulting in:

$$x^{\phi(p)}\equiv 1 (\bmod p)$$

$$x^{\phi(q)}\equiv 1 (\bmod q)$$

Let $L = lcm(\phi(p),\phi(q))$. Then, $\exists c,d \in \mathbb{N}$ such that

$$c\phi(p) = L$$
$$d\phi(q) = L$$

Therefore, substituting these expressions into the Euler's Totient Theorems:

$$x^{c\phi(p)}\equiv x^L \equiv 1^L \equiv 1(\bmod p)$$

$$x^{d\phi(q)}\equiv x^L \equiv 1^L \equiv 1(\bmod q)$$

Therefore, the Chinese Remainder Theorem (CRT):

$$x^L \equiv 1 (\bmod pq)$$

Or 

$$x^L \equiv 1 (\bmod m)$$

We also know that $\phi(m) = \phi(p)\phi(q)$. Therefore, $\phi(m)$ is some multiple of $L$. Therefore, $\exists w \in \mathbb{N}$ such that $\phi(m) = wL$. So, 

$$(x^L)^w \equiv 1^w (\bmod m)$$

And finally, we have shown that regardless of whether $x,m$ are coprime:

$$x^\phi(m) \equiv 1 (\bmod m)$$