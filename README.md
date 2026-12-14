# A note on Problems 18 and 20 of Sárközy’s list

**Yuchen Ding and Honghu Liu** · [Read the paper (PDF)](Ding-Liu-Sarkozy18.pdf)

For $A\subseteq\mathbb N$, let $s(A,n)$ count the ordered pairs $(a,b)\in A^2$ with $ab=n$. We study two questions from [Sárközy’s 2001 problem list](https://doi.org/10.1023/A:1015236305093).

## Problem 18 · Strict local minima

Sárközy asked whether every asymptotic multiplicative basis $A$ of order two has infinitely many integers $n$ for which

$$
s(A,n)<\min\{s(A,n-1),s(A,n+1)\}.
$$

We prove this when $A$ has upper logarithmic density greater than $1/2$. Along a sequence of such minima, the number of divisors of $n$ stays bounded while both neighbouring representation counts tend to infinity.

We also study bases formed by colouring the primes red and blue and taking all integers whose prime factors have a single colour. For independent fair coin flips, the number of strict local minima up to $x$ is almost surely of order $x/\log x$. The paper leaves the question for general bases unresolved.

## Problem 20 · Prescribed orderings

If $A$ has upper logarithmic density one, then for every fixed $k\ge 2$, all $k!$ strict orderings of

$$
s(A,n+1),\ldots,s(A,n+k)
$$

occur infinitely often. The density threshold is sharp. Even among multiplicative bases, densities arbitrarily close to one do not guarantee arbitrarily long blocks of pairwise distinct values.
