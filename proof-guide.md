# How one construction gives three counterexamples

[Overview](README.md) · [Full proof (PDF)](width_conjecture.pdf)

The equation and proposition numbers refer to the preprint. Write $s_n$ for the Taylor polynomial of degree at most $n$ at the origin. A section can end after any coefficient, even in the middle of one of the blocks used in the proof.

## 1. From an angular bound to a half-strip

Set $\beta=\frac{\tau}{2}$ with $0<\tau\le 2$. Let $z=x+iy$, $x>0$, $r=|z|$. Since $|\mathrm{Arg}\,z|\le\frac{\pi}{2}\frac{|y|}{r}$, the width bound gives

```math
|y|\le Kx^{1-\beta}
\quad\Longrightarrow\quad
r^\beta |\mathrm{Arg}\,z|
\le \frac{\pi K}{2}\left(\frac{x}{r}\right)^{1-\beta}
\le \frac{\pi K}{2}.
```

Take $C=\frac{\pi K}{2}$ in Theorem 2.1. The resulting function has order strictly above $\tau$, and the entire region, including both boundary curves for $x>0$, lies in $E_{\beta,C}$. This disproves the order bound in A. The same inclusion holds for every cutoff $x\ge x_0>0$. In B, *all* sections miss the region at angle zero, so thinning the sequence of indices cannot restore the asserted property.

For the concrete example use $\tau=2$, $K=1$, and $\lambda=\frac{301}{150}$. Then $\beta=1$ and $2<\frac{301}{150}<\frac{181}{90}$. The two boundary curves are simply the horizontal lines $y=1$ and $y=-1$ in the right half-plane.

## 2. Why an exceptional direction cannot rescue the zero count

In C, take the positive real axis. Let $k=1$ if this is an ordinary direction. If it is exceptional, allow **any** integer $k\ge2$. For fixed $k$, the conjecture requires a choice of positive centers $\rho_m\to\infty$ with

```math
\rho_m=O\left(m^{\frac{2}{\lambda k}}\right)
```

for which the number of zeros in the closed disk of radius $\rho_m m^{-\frac1k+\varepsilon}$ tends to infinity along the chosen subsequence for **every** $\varepsilon>0$.

For the half-strip example choose $\varepsilon=\frac{1}{602k}$. For any admissible centers the radius satisfies

```math
\rho_m m^{-\frac1k+\varepsilon}
=O\left(m^{\frac{300}{301k}-\frac1k+\frac{1}{602k}}\right)
=O\left(m^{-\frac{1}{602k}}\right)\longrightarrow 0.
```

The centers escape to the right while the radii shrink to zero. Eventually every disk lies inside the half-strip. The zero count is therefore exactly zero.

For general $\beta$, the same argument uses angular width. Put

```math
\varepsilon=\frac{1}{2k}\left(1-\frac{2\beta}{\lambda}\right)>0,
\qquad h_m=m^{-\frac1k+\varepsilon}.
```

Inside the disk $|z-\rho_m|\le\rho_m h_m$, for large $m$ one has $|z|\le 2\rho_m$ and $|\mathrm{Arg}\,z|\le 2h_m$. Thus

```math
|z|^\beta |\mathrm{Arg}\,z|
\le 2^{\beta+1}\rho_m^\beta h_m
=O(m^{-\varepsilon}).
```

This is the estimate in (2.2). It works for every candidate subsequence, and the choice of $\varepsilon$ is independent of the centers. Taking $\beta=\frac{150}{301}\lambda$ gives a counterexample to C at every prescribed positive finite order.

## 3. Why every truncation matters

The construction adds blocks $c_jz^{n_j}Q(e^{-T_j}z)$ with disjoint degree ranges. A Taylor section consists of the old polynomial, several complete blocks, and possibly a partial block. Three features let the proof treat all truncations at once.

**Two sizes.** In Section 3 a Schur polynomial identity encodes conjugate pairs of roots with high multiplicity. Rounding the Chebyshev extrema gives sparse exponents. Near the transition, the complete polynomial $Q$ is exponentially small, while its proper sections satisfy $Q_\ell=\frac{(-1)^\ell}{2}+o(1)$ in the range of (3.10). The two cases therefore require different transition points.

**Two cubic contacts.** Lemma 4.1 arranges for each of two real profiles to satisfy

```math
G(x_{\ast})=G'(x_{\ast})=G''(x_{\ast})=0,\qquad G'''(x_{\ast})>0.
```

At distance $O(H^{-\frac13})$ from a contact, the angular perturbation in logarithmic coordinates is $O(H^{-\alpha})$ with $\alpha>\frac13$. The resulting change in phase is $O(H^{\frac13-\alpha})=o(1)$. A relative factor of $i$ keeps adjacent terms from cancelling for either sign of a proper section.

**One uniform bound.** In a transition interval, Proposition 5.1 gives $|U+V|\ge\frac13(|U|+|V|)$ for the adjacent pair. The intervals are disjoint. The other terms form geometrically decreasing tails, so the lower bound survives regardless of how many blocks have been added. Proposition 6.1 then permits another finite extension without changing any earlier coefficient.

## 4. Where the range of orders comes from

The construction uses $\frac13<\alpha<\frac12$ and $A=\frac{30}{\beta}\log H$. At one stage, the largest block starts at degree $n_J$ and every new nonzero coefficient obeys

```math
n_J\asymp \frac{H^{61-2\alpha}}{\log H},
\qquad -\log |a_n|=n(A+O(1)).
```

It follows that

```math
\lambda=\beta\left(2+\frac{1-2\alpha}{30}\right),
\qquad 2\beta<\lambda<\frac{181}{90}\beta.
```

The logarithmic divisor in the degree estimate yields $n^{\frac1\lambda}|a_n|^{\frac1n}\to0$, which gives minimal type. The coefficients at the degrees $n_J$ yield the matching lower bound on the order. No optimality of the constant $\frac{181}{90}$ is claimed.

## 5. Which cases are covered?

- **Convergence in A.** Proposition 7.1 proves infinite radius for every $\tau\ge0$. Jentzsch's theorem excludes a finite positive radius. Rescaling at record coefficients and applying harmonic compactness excludes radius zero.
- **The endpoint.** At $\tau=0$ a fixed sector is involved. The order-zero conclusion holds.
- **With the cutoff in B.** For every $\tau>0$, Section 7.3 gives counterexamples for $\tau<\lambda<\frac{181}{180}\tau$.
- **Without the cutoff in A.** For $\tau>2$ the region can extend along both imaginary half-axes. Composition with $z^4$ puts these rays and the positive real axis in the same direction. This extends the counterexamples to $2<\tau<\frac{361}{90}$. The argument leaves $\tau\ge\frac{361}{90}$ undecided in this untruncated setting.

A single counterexample suffices to refute each universal assertion. Determining the sharp range of possible orders is a further question.
