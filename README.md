# A complete resolution of the Saff–Varga width conjecture

**Xuecuibao Xu**  
School of Mathematics, Shandong University, Jinan, China

[Read the preprint (PDF, 14 pages)](width_conjecture.pdf) · [Guide to the proof](proof-guide.md) · [BibTeX](citation.bib)

Can an entire function of order greater than two have **every Taylor polynomial free of zeros in the same half-strip**?

In this preprint I construct an entire function of order $\frac{301}{150}>2$ and minimal type for which

```math
s_n(f;z)=\sum_{j=0}^{n}a_jz^j\ne 0
\qquad\text{whenever }\quad
\mathrm{Re}\,z>0,\quad |\mathrm{Im}\,z|\le 1,\quad n\ge 0.
```

The same example answers three versions of the width problem. It also separates two conclusions in Hayman and Lingham's Problem 2.59. The common zero-free region forces the power series to converge everywhere, but the proposed bound on its order fails.

## Why the width matters

A fixed zero-free sector forces order zero. As the sector narrows with distance from the origin, functions of positive order become possible. The classical example is the exponential function. Saff and Varga proved that all its Taylor sections avoid the interior of a parabola whose width grows like the square root of the distance along the positive real axis.

Their question asks whether this relation can be reversed. For a width proportional to $x^{1-\frac{\tau}{2}}$, must the order be at most $\tau$? At $\tau=2$ the width is constant. The half-strip above shows exactly where the proposed implication fails.

## Main theorem

For $\beta,C>0$, define

```math
E_{\beta,C}=\lbrace 0 \rbrace\cup
\left\lbrace z\ne0: |z|^\beta |\mathrm{Arg}\,z|\le C\right\rbrace,
\qquad -\pi<\mathrm{Arg}\,z\le\pi .
```

**Theorem 2.1.** For every $\beta,C>0$ and every order in the interval

```math
2\beta<\lambda<\frac{181}{90}\beta,
```

there is an entire function $f$ of order $\lambda$ and minimal type with $f(0)=1$ such that both $f$ and every section $s_n(f;\cdot)$ are zero-free throughout $E_{\beta,C}$. Minimal type means that $\log M_f(r)=o(r^\lambda)$, where $M_f(r)=\max_{|z|=r}|f(z)|$.

**Corollary 2.2.** For any $K>0$, $0<\tau\le 2$ and $\tau<\lambda<\frac{181}{180}\tau$, one function of order $\lambda$ gives all three counterexamples below.

| Formulation | What the construction shows |
| --- | --- |
| **A. Hayman–Lingham, Problem 2.59** | Every section avoids the open region about the positive real axis, yet the order exceeds the proposed bound. Proposition 7.1 separately proves that the radius of convergence must be infinite. |
| **B. Saff–Varga width conjecture** | Even after imposing any positive cutoff on the real part and including the two boundary curves, the positive direction contains no section zero. No choice of an infinite subsequence can cover every direction. |
| **C. Modified conjecture of Edrei, Saff and Varga** | Along the positive ray the predicted zero counts are eventually zero for a suitable positive exponent. This holds for every admissible choice of radii, including every allowed exceptional-direction scale. |

The [proof guide](proof-guide.md) gives the disk estimate behind C, explains how the construction controls partial blocks, and lists the parameter ranges proved in Section 7.

## How to read the paper

- **Pages 1–3.** The three statements, the main theorem, and the common counterexample.
- **Pages 4–7.** A sparse polynomial constructed from Schur polynomials and rounded Chebyshev nodes. The full polynomial and its proper sections have very different sizes near the ray.
- **Pages 7–10.** Two cubic contacts control the relative phase where adjacent terms have comparable magnitude.
- **Pages 10–12.** Finite extensions preserve every section. The coefficient estimates give the exact order and minimal type.
- **Pages 13–14.** The radius of convergence, the sectorial endpoint, and the effect of removing the cutoff.

## Historical context

The [1976 paper of Saff and Varga, p. 533](https://msp.org/pjm/1976/62-2/pjm-v62-n2-p20-p.pdf#page=12) proposed a lower bound on the width for a restricted class with nonnegative coefficients and perfectly regular growth. **That separate lower-bound problem lies outside the claims of this preprint.** The question allowing complex coefficients appears in [their 1977 Problem 3, p. 484](https://www.math.kent.edu/~varga/pub/paper_103.pdf#page=2).

Edrei, Saff and Varga formulated the stronger zero-counting problem in [*Zeros of Sections of Power Series* (1983)](https://doi.org/10.1007/BFb0070472). Related work includes [Norfolk's 1991 study](https://doi.org/10.1216/rmjm/1181073021) and [his 1996 paper on zero-free regions](https://doi.org/10.1524/anly.1996.16.1.51). [Vargas (2019)](https://doi.org/10.1007/s00365-018-9422-x) obtained partial results under specific asymptotic assumptions. The power-series formulation is [Problem 2.59 in Hayman and Lingham](https://arxiv.org/pdf/1809.07200#page=46).

## Citation

Xuecuibao Xu (2026). *A complete resolution of the Saff–Varga width conjecture*. Preprint, 14 pages. [Citation file](citation.bib).
