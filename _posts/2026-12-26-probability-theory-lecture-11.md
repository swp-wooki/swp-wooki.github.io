---
layout: post
title: "Probability Theory 11: Uniform Integrability and L¹ Convergence"
date: 2026-12-26 02:11:00 +0900
description: "균등적분가능성을 꼬리 기댓값으로 판별하고 마팅게일이 L¹에서 수렴하는 조건을 살펴본다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 11)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_11.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

### 4.3 Uniform Integrability and $$L^1$$ Convergence of Martingales

The goals of this section are as follows:

<ol markdown="1">

<li markdown="1">

$$L^1$$ convergence

</li>

<li markdown="1">

<span>$$\xi_n = E(\xi \vert  \mathcal{F}_n)$$</span>

</li>

<li markdown="1">

Kolmogorov's 0-1 law

</li>

</ol>

<div class="real-analysis-statement" markdown="1">

**Exercise 4.3.**

$$\xi \in L^1$$ if and only if
<span class="d-inline-block mw-100 overflow-auto align-middle">$$E\bigl(\vert \xi\vert  \mathbb{1}_{\{\vert \xi\vert  > M\}}\bigr) \to 0$$</span>
as $$M \to \infty$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

<ul markdown="1">

<li style="list-style: none;" markdown="1">

<strong>$$(\Rightarrow)$$</strong>
If $$\xi \in L^1$$, the dominated convergence theorem gives the tail limit.

</li>

<li style="list-style: none;" markdown="1">

<strong>$$(\Leftarrow)$$</strong>
Conversely, choose $$M$$ with

$$
E\bigl(|\xi| \mathbb{1}_{\{|\xi| > M\}}\bigr) < 1.
$$

Then

$$
\begin{align*}
E(|\xi|)
&= E\bigl(|\xi| \mathbb{1}_{\{|\xi| \leq M\}}\bigr)
+ E\bigl(|\xi| \mathbb{1}_{\{|\xi| > M\}}\bigr) \\
&< M + 1 < \infty.
\end{align*}
$$

</li>

</ul>

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

A sequence $$(\xi_n)$$ is uniformly integrable if

$$
\lim_{M \to \infty} \sup_n E(|\xi_n| \mathbb{1}_{\{|\xi_n| > M\}}) = 0.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 4.4.**

On $$[0, 1]$$ with the probability measure $$P = m(\cdot)$$, show that

$$
\xi_n = n \mathbb{1}_{(0, 1/n)} \quad \text{is not uniformly integrable.}
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

For every $$M$$, choose an integer $$n > M$$. Then

$$
E(|\xi_n| \mathbb{1}_{\{|\xi_n| > M\}}) = n \cdot m((0, 1/n)) = 1.
$$

The supremum of the tails therefore cannot tend to zero as $$M \to \infty$$.

∎

</div>

To prove following proposition 4.2, we need the following lemma.

<div class="real-analysis-statement" markdown="1">

**Lemma 4.2.**

If $$\xi \in L^1$$, then for every $$\epsilon > 0$$, there exists a $$\delta > 0$$ such that

$$
E(|\xi| \mathbb{1}_A) < \epsilon \quad  \text{whenever } P(A) < \delta.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Fix $$\epsilon > 0$$. Since $$\xi \in L^1$$, choose $$M > 0$$ such that

$$
E(|\xi| \mathbb{1}_{\{|\xi| > M\}}) < \frac{\epsilon}{2}.
$$

Split the integral on any event $$A$$

$$
E(|\xi| \mathbb{1}_A) \leq MP(A) + \frac{\epsilon}{2}.
$$

Taking $$\delta = \epsilon/(2M)$$ makes the first term less than $$\epsilon/2$$ whenever $$P(A) < \delta$$, proving the lemma.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Proposition 4.2.**

$$L^1$$ convergence implies uniform integrability.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Suppose $$\xi_n \to \xi$$ in $$L^1$$ and observe that

$$
\int_{\{|\xi_n| > M\}} |\xi_n| \, dP = \int_{\{|\xi| > M\}} (|\xi| + |\xi_n - \xi|) \, dP.
$$

Given $$\epsilon > 0$$, there exists $$N$$ such that

$$
E(|\xi_n - \xi|) < \frac{\epsilon}{2} \quad \text{for all } n \geq N.
$$

Moreover, by Lemma 4.2, there exists $$\delta > 0$$ such that

$$
P(A) < \delta \implies \int_A |\xi| \, dP < \frac{\epsilon}{2}.
$$

Also, again by Lemma 4.2, we may take smaller $$\delta > 0$$ such that

$$
P(A) < \delta \implies \int_A |\xi_n| \, dP < \epsilon \quad \text{for } n = 1, 2, \ldots, N.
$$

We claim that there exists $$M > 0$$ such that

$$
P(\{|\xi_n| > M\}) < \delta.
$$

Indeed, since

$$
\sup_n E(|\xi_n|) \geq \int_{\{|\xi_n| > M\}} |\xi_n| \, dP \geq M P(\{|\xi_n| > M\}),
$$

we take

$$
M = \frac{1}{\delta} \sup_n E(|\xi_n|) < \infty.
$$

Thus, by using $$A = \{\vert \xi_n\vert  > M\}$$, we obtain for $$n > M$$

$$
\int_{\{|\xi_n| > M\}} |\xi_n| \, dP \leq \int_{\{|\xi_n| > M\}} |\xi_n| \, dP  + E(|\xi_n - \xi|) < \frac{\epsilon}{2} + \frac{\epsilon}{2} = \epsilon
$$

and for $$n = 1, 2, \ldots, N$$,

$$
\int_{\{|\xi_n| > M\}} |\xi_n| \, dP < \epsilon.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 4.5.**

For $$\xi \in L^1$$, $$E(\xi \vert  \mathcal{F}_n)$$ is a uniformly integrable martingale.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By Exercise 3.4,

$$
\xi_n \coloneq E(\xi | \mathcal{F}_n)
$$

is a martingale. Let $$\epsilon > 0$$, then there exists $$\delta > 0$$ such that

$$
P(A) < \delta \implies \int_{A} |\xi| \, dP < \epsilon.
$$

By conditional Jensen's inequality, we have

$$
|\xi_n| = |E(\xi | \mathcal{F}_n)| \leq E(|\xi| | \mathcal{F}_n) \quad \text{a.s.}
$$

hence, we get

$$
E(|\xi|) \geq E(|\xi_n|) \geq MP\{|\xi_n| > M\} \quad \text{for any } M > 0.
$$

If we take

$$
M = \frac{1}{\delta} E(|\xi|) < \infty,
$$

then $$P\{\vert \xi_n\vert   > M\} < \delta$$, and hence

$$
\begin{align*}
\int_{\{|\xi_n| > M\}} |\xi_n| \, dP
&\leq \int_{\{|\xi_n| > M\}} E(|\xi| | \mathcal{F}_n) \, dP \\
&= \int_{\{|\xi_n| > M\}} |\xi| \, dP < \epsilon.
\end{align*}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 4.6.**

Uniform integrability implies tha

$$
\sup_n E(|\xi_n|) < \infty.
$$

</div>

Now we proceed to one of the main theorem for this section. This theorem is related to the goal number 1, which is $$L^1$$ convergence.

<div class="real-analysis-statement" markdown="1">

**Theorem 4.3.**

Every uniformly integrable supermartingale, or submartingale, converges almost surely and in $$L^1$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By Doob's Martingale Convergence Theorem, there exists $$\xi \in L^1$$ such that

$$
\xi_n \to \xi \text{ a.s. }
$$

We may assume WLOG that $$\xi = 0$$. By Fatou's lemma, we have

$$
\begin{align*}
\limsup_n P\{|\xi_n| > \epsilon\}
&\leq P\{\limsup_n \{|\xi_n| > \epsilon\}\} \\
&\leq P\{\Omega \setminus \{\lim_n \xi_n = 0\}\} = 0.
\end{align*}
$$

Thus, $$\xi_n \to 0$$ in probability, that is, for given $$\epsilon > 0$$,

$$
P\{|\xi_n| > \epsilon\} \to 0 \quad \text{as } n \to \infty.
$$

By uniform integrability, there exists $$M > 0$$ such that

$$
\int_{\{|\xi_n| > M\}} |\xi_n| \, dP \leq \frac{\epsilon}{3}.
$$

Since $$\xi_n \to 0$$ in probability, there exists $$N$$ such that for all $$n > N$$,

$$
P\{|\xi_n| > \epsilon/3\} < \frac{\epsilon}{3M}.
$$

We can assume WLOG that $$M > \epsilon/3$$. Then

$$
\begin{align*}
E(|\xi_n|)
&= \int_{\{|\xi_n| > M\}} |\xi_n| \, dP + \int_{\{M \geq |\xi_n| > \frac{\epsilon}{3}\}} |\xi_n| \, dP + \int_{\{\frac{\epsilon}{3} \geq |\xi_n|\}} |\xi_n| \, dP \\
&\leq \frac{\epsilon}{3} + M P\{|\xi_n| > \frac{\epsilon}{3}\} + \frac{\epsilon}{3} < \epsilon.
\end{align*}
$$

∎

</div>

{% endraw %}

<!-- prettier-ignore-end -->
