# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Hanna's A363561 prime-index coefficient formula

## Original statement

    Let $c=\sqrt{2}$ be the positive real square root viewed in $\mathbb C$. Define $a(m)=[x^m]A(x)$ for $m\in\mathbb N=\{0,1,2,\ldots\}$, where
    $$A(x)=\sum_{j\in\mathbb Z}x^j(c+x^j)^{2j}$$
    is interpreted coefficientwise in $\mathbb C[[x]]$. For $j\ge 0$ use the polynomial term as written, with term $1$ at $j=0$. For $j=-k$ with $k\ge 1$, use
    $$x^{2k^2-k}\big((1+cx^k)^{2k}\big)^{-1}.$$
    The series being inverted has constant coefficient $1$. At degree $m$, sum the coefficients from $0\le j\le m$ and $1\le k\le m$. All other terms have order greater than $m$.
    
    Prove that for every prime $p>3$,
    $$a(p)=p\,2^{(p-1)/2}+2^p.$$

## Source or original work

    Paul D. Hanna added this conjecture to OEIS A363561 in revision 3 on August 1, 2023. The generating function and prime-index formula appear in the NAME and FORMULA fields of revision 17. TrureTuring issue #18664 documents a written proof for the full prime range.

## Definitions and assumptions

    The index $p$ is a natural prime greater than $3$. The coefficients and both sides of the equality lie in $\mathbb C$. The exponent $(p-1)/2$ is an integer since $p$ is odd.
