---
layout: post
title: "Probability Theory 10: Upcrossings and Martingale Convergence"
date: 2026-12-26 02:10:00 +0900
description: "구간을 위로 가로지르는 횟수를 거래 전략과 연결해 마팅게일의 거의 확실한 수렴을 보인다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 10)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_10.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

Now, our goal is to show that if $$(\xi_n)$$ is a martingale, then we want to express the $$\xi_n$$ as a form of the conditional expectation of some limit $$\xi$$ given $$\mathcal{F}_n$$, that is, we want to show that

$$
\xi = E(\xi | \mathcal{F}_n)
$$

where $$\xi = \lim_{n \to \infty} \xi_n$$.

<div class="real-analysis-statement" markdown="1">

**Theorem 4.1 (Doob's Maximal $$L^2$$ Inequality).**

Every nonnegative square integrable submartingale satisfies

$$
E((\xi_n^*)^2) \leq 4 E(\xi_n^2).
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

<ol markdown="1">

<li markdown="1">

To show that $$\xi_n^* \in L^2$$, we have

$$
(\xi_n^*)^2 \leq \sum_{k \leq n} \xi_k^2
$$

and since each $$\xi_k^2 \in L^1$$, the sum is in $$L^1$$, so $$\xi_n^* \in L^2$$.

</li>

<li markdown="1">

Use Exercise 1.9, Proposition 4.1, Tonelli's theorem, and Cauchy-Schwarz inequality,

<div class="overflow-auto" markdown="1">

$$
\begin{align*}
E|\xi_n^*|^2
&= 2\int_0^{\infty} t P\{\xi_n^* > t\}dt \tag{Ex. 1.9}\\
&\leq 2 \int_0^{\infty} E(\xi_n \mathbb{1}_{\{\xi_n^* > t\}}) dt \tag{Prop. 4.1}\\
&= 2 \int_0^{\infty} \int_{\{\xi_n^* > t\}} \xi_n dP dt \tag{Tonelli}\\
&= 2 \int_{\Omega} \int_0^{\xi_n^*} dtdP \\
&= 2 E(\xi_n \xi_n^*) \leq 2 ||\xi_n||_2 ||\xi_n^*||_2 \tag{Cauchy-Schwarz}
\end{align*}
$$

</div>

Dividing by <sup id="note-ref-1"><a href="#note-1" aria-label="Footnote 1">1</a></sup> $$\Vert \xi_n^*\Vert _2$$ and taking square gives the result.

</li>

</ol>

∎

</div>

Recall that one of the main purpose of this chapter is to study the convergence of martingales. In Section 4.2, we will show that

$$
\xi_n \to \xi \text{ a.s. }
$$

and in Section 4.3, we will show that

$$
\xi_n \to \xi \text{ in } L^1.
$$

One of our strategy to show the convergence is, we will show that

$$
\liminf \xi_n < \limsup \xi_n
$$

is rarely happens, which means its probability is zero. In other words, $$\liminf \xi_n = \limsup \xi_n$$ almost surely, that is, it converge to limit almost surely.

To model such a situation, we might consider that $$\xi_n$$ oscillates between $$a < b$$ infinitely many times:

$$
\liminf \xi_n < a < b < \limsup \xi_n.
$$

This lead us to the following definition.

<div class="real-analysis-statement" markdown="1">

**Definition.**

Fix $$a < b$$ and let $$\xi_n$$ be an adapted sequence.

<ol markdown="1">

<li markdown="1">

We define a gambling strategy $$(\alpha_n)$$ by

$$
\alpha_1 = 0 \quad \text{and} \quad \alpha_{n+1} = \begin{cases}
1 & \text{if }\alpha_n = 0\text{ and }\xi_n < a \\
1 & \text{if }\alpha_n = 0\text{ and }\xi_n \leq b \\
0 & \text{otherwise}
\end{cases}
$$

</li>

<li markdown="1">

$$(\alpha_n)$$ is called the <strong>upcrossing strategy</strong>.

</li>

<li markdown="1">

Each $$k$$ such that

$$
\alpha_k = 1 \quad \text{and} \quad \alpha_{k+1} = 0
$$

is called the <strong>upcrossing time</strong> of the interval $$[a, b]$$.

</li>

<li markdown="1">

$$U_n[a, b]$$ counts the times $$k \leq n$$ with $$\alpha_k = 1$$ and $$\alpha_{k+1} = 0$$.

</li>

</ol>

</div>

To check well-definedness of the upcrossing strategy, we need to show that it is previsible.

<div class="real-analysis-statement" markdown="1">

**Exercise 4.5.**

Show that the upcrossing strategy $$(\alpha_n)$$ is previsible.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Initially, $$\alpha_1 = 0$$, so it is $$\mathcal{F}_0$$-measurable. If $$\alpha_n$$ is $$\mathcal{F}_{n-1}$$-measurable, then

$$
\{\alpha_{n+1} = 1\} = \{\alpha_n = 0 \text{ and } \xi_n > a\} \cup \{\alpha_n = 0 \text{ and } \xi_n \leq b\}
$$

is $$\mathcal{F}_n$$-measurable. Use induction to prove the previsibility.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Lemma 4.1 (Upcrossing Inequality).**

If $$\xi_n$$ is a supermartingale, then its upcrossing count satisfies

$$
(b-a) E(U_n[a, b]) \leq E((\xi_n - a)^-)
$$

</div>

Note that we define

$$
x^- = \max(-x, 0)
$$

which denotes the negative part of $$x$$. Recall that during the analysis courses, we frequently use the technique of splitting a function into its positive and negative parts,

$$
f = f^+ - f^-.
$$

and we will use the similar argument.

<div class="real-analysis-proof" markdown="1">

**Proof.**

Let

$$
\zeta_n = \sum_{k = 1}^n \alpha_k (\xi_{k+1} - \xi_k) \quad \text{and} \quad \zeta_0 = 0
$$

be cumulative gain. The upcrossings form an increasing sequence

$$
0 < u_1 < u_2 < \cdots < u_k \leq n
$$

where k = $$U_n[a, b]$$. Each upcrossing increase the total winnings by at least $$b-a$$. Hence,

$$
\zeta_i - \zeta_{i-1} \geq b - a \quad \text{for } i = 1, 2, \ldots, k.
$$

There is at most one unfinished purchase. If its buying price is $$x < a$$, its current gain is<sup id="note-ref-2"><a href="#note-2" aria-label="Footnote 2">2</a></sup>

$$
\xi_n - x \geq \xi_n - a \geq -(\xi_n - a)^-.
$$

Therefore,

$$
\zeta_n \geq (b-a) U_n[a, b] - (\xi_n - a)^-.
$$

The strategy is bounded, nonnegative, and previsible, so $$\zeta_n$$ is a supermartingale with

$$
E(\zeta_n) \leq E(\zeta_0) = 0.
$$

Taking expectation proves the lemma.

∎

</div>

### 4.2 Doob's Martingale Convergence Theorem

<div class="real-analysis-statement" markdown="1">

**Theorem 4.2.**

If $$\xi_n$$ is a supermartingale, and

$$
\sup_n E(|\xi_n|) < \infty,
$$

then there exists $$\xi \in L^1$$ such that

$$
\xi_n \to \xi \text{ a.s. }
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Put $$M = \sup_n E(\vert \xi_n\vert ) < \infty$$. For fixed $$a < b$$, we have

$$
U_n[a, b] \nearrow U_{\infty}[a, b]
$$

and monotone convergence theorem and upcrossing inequality gives

$$
\begin{align*}
E(U_{\infty}[a, b])
&= \lim_{n \to \infty} E(U_n[a, b]) \\
&\leq \frac{M + |a|}{b-a} < \infty.
\end{align*}
$$

Thus $$U_{\infty}[a, b] < \infty$$ almost surely, for any rationals $$a < b$$. Consequently, the event

$$
A = \bigcap_{a < b \: : \:\text{rationals}}\{\lim_{n \to \infty} U_n[a, b] < \infty\}
$$

has probability 1.

Define

$$
B = \{w : \liminf_n \xi_n < \limsup_n \xi_n\} \subset \Omega.
$$

Then for any $$w \in B$$, there exist $$a, b \in \mathbb{Q}$$ such that

$$
\liminf_n \xi_n (w) < a < b < \limsup_n \xi_n (w)
$$

which implies that

$$
\lim_n U_n[a, b](w) = \infty.
$$

Thus, $$A \cap B = \emptyset$$ and hence $$P(B) = 0$$, that is, $$\xi_n$$ converges to an extended real-value limit $$\xi$$ almost surely.

It remains to show that $$\xi \in L^1$$. By Fatou's lemma, we have

$$
E(|\xi|) \leq \liminf_n E(|\xi_n|) \leq M < \infty
$$

the limit $$\xi$$ is finite almost surely and $$\xi \in L^1$$.

∎

</div>

## Footnotes

<ol markdown="1">

<li id="note-1" markdown="1">

Since $$\sqrt{\Vert \xi_n^*\Vert _2} = E\vert \xi_n^*\vert ^2$$, we have $$\vert \xi_n^*\vert  = (E\vert \xi_n^*\vert ^2)^2$$

<a href="#note-ref-1" aria-label="Back to reference 1">↩</a>

</li>

<li id="note-2" markdown="1">

Note : $$f = f_+ - f_- \geq - f_-$$ if $$f_+, f_- \geq 0$$

<a href="#note-ref-2" aria-label="Back to reference 2">↩</a>

</li>

</ol>

{% endraw %}

<!-- prettier-ignore-end -->
