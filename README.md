# Advanced Analysis

**[Read the Notes (PDF)](./Advanced_Analysis.pdf)** · Wang Yuyao · 10 Chapters · 145 Pages

## Overview

These notes present a systematic introduction to Lebesgue measure theory, integration, and the foundations of functional analysis.

Beginning with the extension of length from intervals to measurable sets, the notes develop Lebesgue integration on $\mathbb{R}$ and $\mathbb{R}^n$, explore the relationship between differentiation and integration, and conclude with $L^p$ spaces, weak convergence, and convolution.

Particular emphasis is placed on mathematical intuition, rigorous proofs, counterexamples, and the connections between different modes of convergence.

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
| 10. Convolution | Continuity of translation, convolution inequalities, standard mollifiers and smooth approximation | 141–145 |

*Page numbers refer to the PDF, counting the cover as page 1.*

## Selected Highlights

### 1. Different Modes of Convergence

A recurring theme throughout these notes is the relationship between different notions of convergence.

- Pointwise almost everywhere convergence
- Convergence in measure
- Strong convergence in $L^p$
- Weak convergence in $L^p$

Particular attention is given to the existence of convergent subsequences and the role of the assumptions $m(E)<\infty$ and $1<p<\infty$.

Chapter 9 concludes with a collection of counterexamples and comparison tables illustrating these relationships.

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

## Prerequisites

Readers are expected to be familiar with:

- Undergraduate mathematical analysis
- Sequences and series of functions
- Riemann integration
- Elementary topology of Euclidean spaces
- Basic linear algebra

## About These Notes

These notes are part of my ongoing study of real analysis and functional analysis. They aim to develop a deeper understanding of the subject through detailed proofs, motivating questions, and carefully selected examples.

The notes will continue to be revised and expanded as my studies progress.

## Feedback

Corrections, suggestions, and mathematical discussions are always welcome.

If you encounter any errors, typos, or gaps in the proofs, please feel free to open an issue.

---

**Author:** Wang Yuyao  
**Language:** English  
**Typeset with:** LaTeX
