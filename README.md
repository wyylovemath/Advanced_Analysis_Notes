# Advanced Analysis

**[Read the Notes (PDF)](./Advanced_Analysis.pdf)** · Wang Yuyao · 15 Chapters · 201 Pages

## Overview

These notes present a systematic introduction to Lebesgue measure theory, integration, functional analysis, and Sobolev spaces.

Beginning with the extension of length from intervals to measurable sets, the notes develop Lebesgue integration on $\mathbb{R}$ and $\mathbb{R}^n$, explore the relationship between differentiation and integration, and progress toward the abstract theory of Banach and Hilbert spaces.

The final chapters introduce distributions, weak derivatives, Sobolev spaces, embedding theorems, and compactness, laying the analytical foundations for the study of partial differential equations.

Particular emphasis is placed on mathematical intuition, rigorous proofs, motivating questions, counterexamples, and the connections between different areas of analysis.

## Contents

### Part I — Lebesgue Theory in $\mathbb{R}$

| Chapter | Topics | PDF Pages |
| :--- | :--- | :---: |
| 1. Lebesgue Measure | Outer measure, measurability, approximation of measurable sets, Borel–Cantelli lemma, Vitali sets, Cantor sets and functions | 8–30 |
| 2. Measurable Functions | Simple function approximation, Littlewood’s principles, Egoroff’s theorem, Lusin’s theorem | 31–44 |
| 3. Lebesgue Integration | Fatou’s lemma, monotone convergence, dominated convergence, equi-integrability, Vitali convergence theorem, convergence in measure | 45–73 |
| 4. Differentiation and the Fundamental Theorem of Calculus | Monotone functions, bounded variation, absolute continuity, Lebesgue decomposition, convexity, Jensen’s inequality | 74–91 |

### Part II — Lebesgue Theory in $\mathbb{R}^n$

| Chapter | Topics | PDF Pages |
| :--- | :--- | :---: |
| 5. Lebesgue Measure on $\mathbb{R}^n$ | Higher-dimensional measure and integration, measurable sections, Tonelli’s theorem, Fubini’s theorem | 93–103 |
| 6. Change of Variables | Linear transformations, Jacobians, polar coordinates, radial integration, Gaussian integrals | 104–110 |
| 7. Distribution Functions and Equi-integrability | Layer cake representation, Chebyshev’s inequality, weak $L^p$ spaces, equi-integrability and tightness | 111–114 |
| 8. Differentiation of Integrals | Hardy–Littlewood maximal function, weak and strong type estimates, approximation by continuous functions, Lebesgue differentiation theorem | 115–120 |

### Part III — Prospect of Functional Analysis

| Chapter | Topics | PDF Pages |
| :--- | :--- | :---: |
| 9. $L^p$ Spaces on $\mathbb{R}$ | Hölder’s and Minkowski’s inequalities, completeness, separability, duality, weak convergence and weak sequential compactness | 122–142 |
| 10. Convolution | Continuity of translation, standard mollifiers, smooth approximation, cutoff functions, density theorems, Young’s convolution inequality | 143–150 |
| 11. Fundamental Theorems of Functional Analysis | Hahn–Banach theorem, Baire category theorem, uniform boundedness principle, open mapping theorem, bounded inverse theorem, closed graph theorem | 151–156 |
| 12. Hilbert Spaces | Projection theorem, orthogonal decomposition, Riesz representation theorem, orthogonal series, Bessel’s inequality, Parseval’s identity | 157–161 |
| 13. $L^p$ Revisited | Radon–Nikodym theorem, representation theorem, weak and weak-star convergence, reflexivity, Helly’s theorem, Mazur’s lemma in Hilbert spaces | 162–168 |
| 14. Weak Derivatives | Integration by parts, weak derivatives, test functions, distributions, Dirac distributions, jump formulas, distributional product rule | 169–174 |
| 15. Sobolev Spaces | Chain rule, bounded variation, smooth approximation, difference quotients, traces, Poincaré inequalities, Sobolev embeddings and compactness | 175–201 |

*Page numbers refer to the PDF, counting the cover as page 1.*

## Selected Highlights

### 1. Different Modes of Convergence

A recurring theme throughout these notes is the relationship between different notions of convergence.

- Pointwise almost everywhere convergence
- Convergence in measure
- Strong convergence in $L^p$
- Weak convergence
- Weak-star convergence

Particular attention is given to the existence of convergent subsequences and the roles of finite measure, separability, reflexivity, and compactness.

Chapter 9 concludes with comparison tables and counterexamples illustrating the relationships between different modes of convergence. Chapter 13 revisits these questions from a more abstract functional-analytic perspective, while Chapter 15 explores the additional compactness provided by Sobolev regularity.

### 2. The Role of Counterexamples

Consider the following sequence of functions on $[0,1]$:

$$
f_n(x)=n\mathbf{1}_{(0,1/n)}(x).
$$

Although

$$
f_n(x)\to 0 \quad \text{for every } x\in[0,1],
$$

we have

$$
\int_0^1 f_n(x)\,dx=1
$$

for every $n$.

This simple example connects several fundamental concepts throughout the notes.

- **Chapter 3:** Strict inequality in Fatou’s lemma and the failure of interchanging limits and integrals.
- **Chapter 7:** Concentration of mass and the necessity of uniform control over small measurable sets.
- **Chapter 9:** Failure of weak sequential compactness for bounded sequences in $L^1$.
- **Chapter 15:** Related concentration phenomena and the failure of compactness at the critical Sobolev exponent.

### 3. From Lebesgue Differentiation to Smooth Approximation

The Lebesgue differentiation theorem establishes that, for every $f\in L^1_{\mathrm{loc}}(\mathbb{R}^n)$,

$$
\lim_{r\to0^+}
\frac{1}{m(B_r(x))}
\int_{B_r(x)}|f(y)-f(x)|\,dy=0
$$

for almost every $x\in\mathbb{R}^n$.

This result provides a natural foundation for understanding approximation by standard mollifiers.

For $1\leq p<\infty$ and $f\in L^p(\mathbb{R}^n)$,

$$
\rho_\varepsilon*f\longrightarrow f
\quad\text{in }L^p(\mathbb{R}^n)
$$

as $\varepsilon\to0^+$, with pointwise convergence at every Lebesgue point of $f$.

The theory extends naturally to Sobolev spaces through the commutation of mollification and weak differentiation,

$$
D^\alpha(\rho_\varepsilon*u)
=\rho_\varepsilon*D^\alpha u,
$$

wherever the convolution is defined.

This leads to smooth approximation in Sobolev spaces and the Meyers–Serrin density theorem.

### 4. Duality and Representation Theorems

One of the central themes of Part III is the representation of continuous linear functionals.

The notes develop the connections between:

- The Hahn–Banach theorem
- The Riesz representation theorem for Hilbert spaces
- The Radon–Nikodym theorem
- The duality of $L^p$ spaces
- Reflexivity and weak compactness

In particular, for $1\leq p<\infty$ and its conjugate exponent $q$ satisfying

$$
\frac{1}{p}+\frac{1}{q}=1,
$$

the dual space admits the isometric identification

$$
(L^p(E))^*\cong L^q(E).
$$

Every bounded linear functional $T\in(L^p(E))^*$ can therefore be represented uniquely, up to almost everywhere equality, by

$$
T(f)=\int_E fg\,dm,
\qquad g\in L^q(E),
$$

with

$$
\|T\|=\|g\|_q.
$$

### 5. Weak Convergence and the Geometry of Hilbert Spaces

Consider an orthonormal sequence $\{e_n\}$ in a Hilbert space $H$.

By Bessel’s inequality,

$$
\sum_{n=1}^{\infty}
|\langle x,e_n\rangle|^2
\leq\|x\|^2,
\qquad x\in H.
$$

Consequently,

$$
e_n\rightharpoonup 0,
$$

while

$$
\|e_n\|=1
$$

for every $n$.

This example illustrates the distinction between weak and strong convergence.

The notes further explore the Radon–Riesz property of Hilbert spaces,

$$
x_n\rightharpoonup x
\quad\text{and}\quad
\|x_n\|\to\|x\|
\quad\Longrightarrow\quad
x_n\to x,
$$

as well as strong approximation through convex combinations in Mazur’s lemma.

### 6. From Classical Derivatives to Distributions

Classical differentiation encounters difficulties when functions have discontinuities or insufficient regularity.

The notion of a weak derivative arises naturally from integration by parts.

For $u,g_i\in L^1_{\mathrm{loc}}(\Omega)$, we say that $g_i$ is the $i$-th weak partial derivative of $u$ if

$$
\int_\Omega u\,\partial_i\varphi\,dx
=
-\int_\Omega g_i\varphi\,dx
$$

for every $\varphi\in C_c^\infty(\Omega)$.

Allowing derivatives to take values in the space of distributions provides a broader framework.

For example, on $(-1,1)$,

$$
D\mathbf{1}_{(0,1)}=\delta_0,
$$

and

$$
D|x|=\operatorname{sgn}(x),
\qquad
D^2|x|=2\delta_0.
$$

These examples illustrate how distributional derivatives capture singularities that ordinary almost everywhere derivatives fail to detect.

### 7. Sobolev Spaces and Embedding Theorems

For an open set $\Omega\subseteq\mathbb{R}^n$, the Sobolev space $W^{k,p}(\Omega)$ is defined by

$$
W^{k,p}(\Omega)
=
\left\{
u\in L^p(\Omega):
D^\alpha u\in L^p(\Omega)
\text{ for all }|\alpha|\leq k
\right\}.
$$

Chapter 15 develops the fundamental properties of Sobolev spaces, including:

- Completeness and weak sequential compactness
- Chain rules and functions of bounded variation
- Smooth approximation and density theorems
- Translations and difference quotients
- Trace operators and boundary values
- Poincaré inequalities
- Sobolev and Morrey inequalities
- Compact embedding theorems

For $1\leq p<n$, the Sobolev conjugate exponent is

$$
p^*=\frac{np}{n-p}.
$$

The Sobolev inequality gives the continuous embedding

$$
W^{1,p}(\mathbb{R}^n)
\hookrightarrow
L^{p^*}(\mathbb{R}^n).
$$

The notes examine the three fundamental regimes of Sobolev embeddings.

| Regime | Condition | Main Phenomenon |
| :--- | :---: | :--- |
| Subcritical | $1\leq p<n$ | Improved integrability |
| Critical | $p=n$ | Embeddings into finite-exponent Lebesgue spaces under suitable domain and boundary assumptions |
| Supercritical | $n<p<\infty$ | Hölder regularity through Morrey’s inequality |

### 8. Compactness and Its Limitations

The Rellich compactness theorem establishes that, for a bounded open set $\Omega\subseteq\mathbb{R}^n$ and $1\leq p<n$,

$$
W_0^{1,p}(\Omega)
\hookrightarrow\hookrightarrow
L^r(\Omega),
\qquad
1\leq r<p^*.
$$

The notes investigate three fundamental mechanisms responsible for the loss of compactness.

| Mechanism | Example | Phenomenon |
| :--- | :--- | :--- |
| Concentration | $u_k(x)=k^{n/p-1}\eta(kx)$ | Loss of compactness at the critical exponent |
| Oscillation | $u_k(x)=k^{-1}\sin(kx)$ | Failure of strong convergence of derivatives |
| Translation | $u_k(x)=\eta(x-3ke_1)$ | Escape of mass to infinity |

The final section develops the Fréchet–Kolmogorov compactness criterion, connecting relative compactness in $L^p(\mathbb{R}^n)$ with uniform control of tails and uniform continuity under translations.

## Prerequisites

Readers are expected to be familiar with:

- Undergraduate mathematical analysis
- Sequences and series of functions
- Riemann integration
- Elementary topology of Euclidean spaces
- Multivariable calculus
- Basic linear algebra

## About These Notes

These notes are part of my study of real analysis and functional analysis.

They aim to develop a deeper understanding of mathematical analysis through detailed proofs, motivating questions, carefully selected counterexamples, and connections between classical analysis, abstract functional analysis, and the analytical foundations of partial differential equations.

## Feedback

Corrections, suggestions, and mathematical discussions are always welcome.

If you encounter any errors, typos, or gaps in the proofs, please feel free to open an issue with the corresponding page number and theorem number.

---

**Author:** Wang Yuyao  
**Language:** English  
**Typeset with:** LaTeX
