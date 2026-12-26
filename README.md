<summary><strong>中文导读 · 高等分析笔记</strong></summary>

这份英文笔记从区间的长度出发，逐步建立实直线上的勒贝格测度与积分，再推广到高维空间，最后讨论 $L^p$ 空间的完备性、对偶性与弱收敛。

如果想从具体问题读起，可以先看下面三处。页码按 PDF 阅读器的顺序计算，封面为第 1 页。

- **导数几乎处处为零，函数一定是常数吗？** 第 21–25 页构造了康托集和康托函数。翻到第 76 页，你会看到这个函数从 0 增长到 1，导数的积分却等于 0。
- **交换积分次序会改变结果吗？** 第 101 页的例 5.5.8 中，两个累次积分分别等于 $\pi/4$ 和 $-\pi/4$。这个例子解释了富比尼定理中绝对可积条件的作用。
- **取子列能得到更强的收敛性吗？** 第 130–131 页用三个反例和两张表，比较强收敛、弱收敛、几乎处处收敛与依测度收敛，并说明 $p=1$ 时哪些结论会失效。

</details>

## One sequence, two counterexamples

Can a sequence of functions tend to zero at every point while its integrals stay equal to one? Consider these functions on $[0,1]$.

$$
f_n(x) = n\mathbf{1}_{(0,1/n)}(x).
$$

Each graph has a spike of height $n$ and width $1/n$. The spike eventually misses every fixed point, but its area stays equal to one.

- **Chapter 3, PDF p. 54.** The integral of the limit is zero. The limit of the integrals is one. This is a case of strict inequality in Fatou’s lemma.
- **Chapter 8, PDF p. 131.** The same sequence is bounded in $L^1$ and has no weakly convergent subsequence. Any weak limit would have to integrate to one over every interval $(0,1/k)$. For an integrable function, those integrals must tend to zero as $k$ grows.

## Chapter guide

Page numbers count the cover as PDF page 1.

| Chapter | A question from the notes | PDF pages |
| --- | --- | ---: |
| 1. Lebesgue measure | Can an uncountable set have measure zero? | 6–28 |
| 2. Measurable functions | When does pointwise convergence become uniform after removing a set of arbitrarily small measure? | 29–42 |
| 3. Lebesgue integration | When can we pass a limit through an integral? | 43–71 |
| 4. Differentiation and absolute continuity | When can we recover a function’s increments by integrating its derivative? | 72–89 |
| 5. Lebesgue measure on $\mathbb{R}^n$ | When can we reverse the order of integration? | 91–101 |
| 6. Change of variables | How do polar coordinates help evaluate the Gaussian integral? | 102–108 |
| 7. Distribution functions | Can the measures of a nonnegative function’s superlevel sets determine its integral? | 109 |
| 8. $L^p$ spaces | For which values of $p$ does every bounded sequence have a weakly convergent subsequence? | 111–131 |

If you spot an error, please open an issue with the page number and the relevant statement or proof.
