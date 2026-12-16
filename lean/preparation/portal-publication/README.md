# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Divergence of the maximum number of new prime factors from each fixed offset

## Original statement

    For every fixed $\ell\ge 0$, does $v_\ell(n)\to+\infty$ as $n\to\infty$?

## Source or original work

    Paul Erdős and John L. Selfridge, Some problems on the prime factors of consecutive integers, Illinois Journal of Mathematics 11 (1967), no. 3, pp. 428–430. DOI 10.1215/ijm/1256054564. Printed p. 428, the displayed limit following the definition of the maximum from a fixed offset, including the words “for every” after the display.

## Definitions and assumptions

    Let $n$ be a positive integer and $k$ a nonnegative integer. Let $v(n,k)$ count the distinct prime divisors of $n+k$ that divide none of the $n+i$ with $0\le i<k$. Equivalently, they are the prime divisors $p$ of $n+k$ with $p>k$. For a nonnegative integer $\ell$, put $v_\ell(n)=\max_{k\ge \ell}v(n,k)$.
