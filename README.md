# Advanced Analysis

**[Read the Notes (PDF)](./Advanced_Analysis.pdf)** · Wang Yuyao · 13 Chapters · 166 Pages

## Overview

These notes present a systematic introduction to Lebesgue measure theory, integration, and functional analysis.

Beginning with the extension of length from intervals to measurable sets, the notes develop Lebesgue integration on $\mathbb{R}$ and $\mathbb{R}^n$, explore the relationship between differentiation and integration, and progress toward the theory of Banach and Hilbert spaces.

Particular emphasis is placed on mathematical intuition, rigorous proofs, counterexamples, and the connections between measure theory and functional analysis.

## Contents

### Part I — Lebesgue Theory in $\mathbb{R}$

| Chapter | Topics | PDF Pages |
| :--- | :--- | :---: |
| 1. Lebesgue Measure | Outer measure, measurability, approximation of measurable sets, Borel–Cantelli lemma, Vitali sets, Cantor sets and functions | 6–28 |
| 2. Measurable Functions | Simple function approximation, Littlewood’s principles, Egoroff’s theorem, Lusin’s theorem | 29–42 |
| 3. Lebesgue Integration | Fatou’s lemma, monotone convergence, dominated convergence, equi-integrability, Vitali convergence theorem, convergence in measure | 43–71 |
| 4. Differentiation and the Fundamental Theorem of Calculus | Monotone functions, bounded variation, absolute continuity, Lebesgue decomposition, convexity, Jensen’s inequality | 72–89 |

### Part II — Lebesgue Theory in $\mathbb{R}^n$

| Chapter | Topics | PDF Pages |
| :--- | :--- | :---: |
| 5. Lebesgue Measure on $\mathbb{R}^n$ | Higher-dimensional measure and integration, measurable sections, Tonelli’s theorem, Fubini’s theorem | 91–101 |
| 6. Change of Variables | Linear transformations, Jacobians, polar coordinates, radial integration, Gaussian integrals | 102–108 |
| 7. Distribution Functions and Equi-integrability | Layer cake representation, Chebyshev’s inequality, weak $L^p$ spaces, equi-integrability and tightness | 109–112 |
| 8. Differentiation of Integrals | Hardy–Littlewood maximal function, weak and strong type estimates, approximation by continuous functions, Lebesgue differentiation theorem | 113–118 |

### Part III — Prospect of Functional Analysis

| Chapter | Topics | PDF Pages |
| :--- | :--- | :---: |
| 9. $L^p$ Spaces on $\mathbb{R}$ | Hölder’s and Minkowski’s inequalities, completeness, separability, duality, weak convergence and weak sequential compactness | 120–140 |
| 10. Convolution | Continuity of translation, standard mollifiers, smooth approximation, cutoff functions, density theorems, Young’s convolution inequality | 141–148 |
| 11. Fundamental Theorems of Functional Analysis | Hahn–Banach theorem, Baire category theorem, uniform boundedness principle, open mapping theorem, bounded inverse theorem, closed graph theorem | 149–154 |
| 12. Hilbert Spaces | Projection theorem, orthogonal decomposition, Riesz representation theorem, orthogonal series, Bessel’s inequality, Parseval’s identity | 155–159 |
| 13. $L^p$ Revisited | Radon–Nikodym theorem, representation theorem, weak and weak-star convergence, reflexivity, Helly’s theorem, Mazur’s lemma in Hilbert spaces | 160–166 |

*Page numbers refer to the PDF, counting the cover as page 1.*

## Selected Highlights

### 1. Different Modes of Convergence

A recurring theme throughout these notes is the relationship between different notions of convergence.

- Pointwise almost everywhere convergence
- Convergence in measure
- Strong convergence in $L^p$
- Weak convergence
- Weak-star convergence

Particular attention is given to the existence of convergent subsequences and the roles of finite measure, separability, and reflexivity.

Chapter 9 concludes with comparison tables and counterexamples illustrating the relationships between different modes of convergence. Chapter 13 revisits these questions from a more abstract functional-analytic perspective.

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

The construction of cutoff functions further leads to the density theorem

$$
\overline{C_c^\infty(\Omega)}^{\|\cdot\|_{L^p(\Omega)}}
=L^p(\Omega),
\qquad 1\leq p<\infty,
$$

for every open set $\Omega\subseteq\mathbb{R}^n$.

### 4. Duality and Representation Theorems

One of the central themes of Part III is the representation of continuous linear functionals.

The notes develop the connections between:

- The Hahn–Banach theorem
- The Riesz representation theorem for Hilbert spaces
- The Radon–Nikodym theorem
- The duality of $L^p$ spaces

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

as well as the relationship between weak convergence and strong approximation through convex combinations in Mazur’s lemma.

## Prerequisites

Readers are expected to be familiar with:

- Undergraduate mathematical analysis
- Sequences and series of functions
- Riemann integration
- Elementary topology of Euclidean spaces
- Multivariable calculus
- Basic linear algebra

## About These Notes

These notes are part of my ongoing study of real analysis and functional analysis.

They aim to develop a deeper understanding of the subject through detailed proofs, motivating questions, carefully selected counterexamples, and connections between classical analysis and abstract functional analysis.

## Feedback

Corrections, suggestions, and mathematical discussions are always welcome.

If you encounter any errors, typos, or gaps in the proofs, please feel free to open an issue with the corresponding page number and theorem number.

---

**Author:** Wang Yuyao  
**Language:** English  
**Typeset with:** LaTeX
