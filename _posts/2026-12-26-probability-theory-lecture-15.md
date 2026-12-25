---
layout: post
title: "Probability Theory 15: Periodicity and State-Space Decomposition"
date: 2026-12-26 02:15:00 +0900
description: "상태의 주기와 소통 관계를 정의하고 상태공간을 일시 상태와 닫힌 재귀류로 분해한다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 15)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_15.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

<div class="real-analysis-statement" markdown="1">

**Definition 5.8.**

If a positive-time return to $$i$$ is possible, define its period by

$$
d(i) = \gcd\{n \geq 1 : p_n(i \mid i) > 0\}.
$$

State $$i$$ is aperiodic if $$d(i) = 1$$, and periodic if $$d(i) \geq 2$$.
A positive-recurrent aperiodic state is ergodic.

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.24.**

Must $$p_{d(i)}(i \mid i) > 0$$?

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

No.
Consider a Markov chain (in Exercise 5.25) on $$S = \{1, 2\}$$ with

$$
P =
\begin{pmatrix}
0 & 1/2 \\
1 & 1/2
\end{pmatrix}.
$$

<img src="/assets/img/2026-fall/probability-theory/lecture_15.png" alt="From state 1 the chain moves to state 2 with probability 1. From state 2 it is equally likely to return to 1 or stay at 2." width="360" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

Then

$$
p_1(1 \mid 1) = 0,
\qquad p_2(1 \mid 1) = \frac{1}{2},
\qquad p_3(1 \mid 1) = \frac{1}{4}.
$$

Thus $$d(1) = 1$$ but $$p_{d(1)}(1 \mid 1) = 0$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Proposition 5.7.**

If $$i \leftrightarrow j$$, then

<ol markdown="1">

<li markdown="1">

$$i$$ is transient if and only if $$j$$ is;

</li>

<li markdown="1">

$$i$$ is recurrent if and only if $$j$$ is;

</li>

<li markdown="1">

$$i$$ is null-recurrent if and only if $$j$$ is;

</li>

<li markdown="1">

$$i$$ is positive-recurrent if and only if $$j$$ is;

</li>

<li markdown="1">

$$i$$ is periodic if and only if $$j$$ is,
in which case $$d(i) = d(j)$$;

</li>

<li markdown="1">

$$i$$ is ergodic if and only if $$j$$ is.

</li>

</ol>

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

It is enough to show properties 1), 4) and 5).
Since $$i \leftrightarrow j$$, $$\exists\, n, m \in \mathbb{N}$$ s.t.

$$
\varepsilon := p_m(j \mid i) p_n(i \mid j) > 0.
$$

Let us take $$k \in \mathbb{N}$$.
Then by the Chapman–Kolmogorov equations

$$
\begin{align*}
p_{m+k+n}(j \mid j)
&= \sum_{r,s \in S} p_m(j \mid s) p_k(s \mid r) p_n(r \mid j) \\
&\geq p_m(j \mid i) p_k(i \mid i) p_n(i \mid j)
= \varepsilon p_k(i \mid i).
\end{align*}
$$

Similarly,

$$
p_{n+k+m}(i \mid i) \geq \varepsilon p_k(j \mid j).
$$

Hence, the series $$\sum_k p_k(i \mid i)$$ and $$\sum_k p_k(j \mid j)$$
are simultaneously convergent or divergent.
Hence 1) follows in view of Exercise 5.19.

To prove 5) it is enough to show that

$$
d(i) \leq d(j).
$$

Suppose that $$p_k(j \mid j) > 0$$.
Then

$$
\begin{align*}
p_{n+k+m}(i \mid i)
&\geq \varepsilon p_k(j \mid j) > 0
&&\implies d(i) \mid n + k + m, \\
p_{n+m}(i \mid i)
&\geq \varepsilon p_0(j \mid j) = \varepsilon
&&\implies d(i) \mid n + m.
\end{align*}
$$

Thus, $$d(i) \mid k$$, which implies that $$d(i) \leq d(j)$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.26.**

If $$i$$ is recurrent and $$i \to j$$, show that $$j \to i$$
and hence that $$j$$ is recurrent.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Suppose that $$\xi_0 = i$$ and $$i \neq j$$.
Denote by

$$
\tau_k = \min\{n \geq 1 : \xi_n = k\}
$$

the first hitting time of state $$k$$.
Then $$P\{\tau_j < \tau_i\} =: \varepsilon > 0$$.
Indeed, since $$i \to j$$ and $$i \neq j$$, there exists a shortest
positive-probability path from $$i$$ to $$j$$.
Such a path has no intermediate visit to $$i$$,
so following it gives $$\tau_j < \tau_i$$.

Suppose that $$j \not\to i$$.
Then

$$
P(\tau_i < \infty,\ \tau_j < \tau_i) = 0.
$$

Since $$i$$ is recurrent, it follows that

$$
\begin{align*}
1 = P(\tau_i < \infty)
&= P(\tau_i < \infty,\ \tau_j < \tau_i)
+ P(\tau_i < \infty,\ \tau_j \geq \tau_i) \\
&= P(\tau_i < \infty,\ \tau_j \geq \tau_i) \\
&\leq P(\tau_j \geq \tau_i) = 1 - \varepsilon < 1,
\end{align*}
$$

a contradiction.
Thus $$j \to i$$, and hence $$i \leftrightarrow j$$.
By Proposition 5.7, $$j$$ is recurrent.

∎

</div>

Recall that $$S$$ is an at most countable set.
(In the textbook, it says countable, which means at most countable.)

<div class="real-analysis-statement" markdown="1">

**Definition 5.9.**

<ol markdown="1">

<li markdown="1">

A set $$C \subset S$$ is called <em>closed</em> if,
once the chain enters $$C$$, it remains in $$C$$ almost surely, i.e.

<div class="overflow-auto" markdown="1">

$$
\begin{equation}
P(\xi_k \in S \setminus C \text{ for some } k \geq n
\mid \xi_n \in C) = 0.
\tag{5.45}
\end{equation}
$$

</div>

</li>

<li markdown="1">

A set $$C \subset S$$ is called <em>irreducible</em> if any two
elements $$i, j$$ of $$C$$ intercommunicate, i.e. for all $$i, j \in C$$
there exists an $$n \in \mathbb{N}$$ such that $$p_n(j \mid i) > 0$$.

</li>

</ol>

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem 5.3 (State-space decomposition).**

The state space decomposes as

$$
S = T \mathbin{\dot{\cup}} \bigcup_{\ell} C_\ell,
$$

where $$T$$ is the set of transient states and the $$C_\ell$$ are disjoint
closed irreducible classes of recurrent states.
There are at most countably many $$C_\ell$$, possibly none.

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.27.**

Show that $$C$$ is closed iff $$p(j \mid i) = 0$$
for all $$i \in C$$ and $$j \notin C$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

If $$C$$ is closed, every one-step exit has probability zero.

Conversely, the stated condition gives

$$
\sum_{j \in C} p(j \mid i) = 1
\qquad (i \in C).
$$

Induction yields

$$
P(\xi_n \in C \mid \xi_0 = i) = 1
\qquad (n \geq 0,\ i \in C).
$$

Hence, for $$i \in C$$,

$$
P(\exists n \geq 1 : \xi_n \notin C \mid \xi_0 = i)
\leq \sum_{n \geq 1} P(\xi_n \notin C \mid \xi_0 = i) = 0.
$$

Thus $$C$$ is closed.

∎

</div>

<div class="real-analysis-proof" markdown="1">

**Proof of Theorem 5.3.**

By Exercise 5.16 and Proposition 5.7, the recurrent states split into
disjoint communicating classes $$C_\ell$$.

If $$i \in C_\ell$$ and $$p(j \mid i) > 0$$, then $$i \to j$$.
Exercise 5.26 gives $$i \leftrightarrow j$$, hence $$j \in C_\ell$$.
Thus $$C_\ell$$ is closed by Exercise 5.27.

The remaining states are transient.
Countability of $$S$$ gives at most countably many classes.

∎

</div>

{% endraw %}

<!-- prettier-ignore-end -->
