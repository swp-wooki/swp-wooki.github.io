---
layout: post
title: "Probability Theory 14: Recurrence and Transience"
date: 2026-12-26 02:14:00 +0900
description: "최초 방문 시각과 귀환확률을 이용해 상태의 재귀성과 일시성을 판별한다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 14)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_14.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

### 5.2  Classification of States

<div class="real-analysis-statement" markdown="1">

**Definition 5.5.**

A state $$i$$ is recurrent if
<span class="d-inline-block mw-100 overflow-auto align-middle">$$P(\xi_n = i \text{ for some } n \geq 1 \mid \xi_0 = i) = 1$$</span>;
otherwise it is transient.

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem 5.1.**

For the random walk on $$\mathbb{Z}$$, $$0 < p < 1$$,
every state is recurrent if $$p = 1/2$$,
and every state is transient otherwise.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By Proposition 5.5, for every $$i \in \mathbb{Z}$$,

$$
i \text{ is recurrent}
\iff 1 - |p - q| = 1
\iff p = q = \frac{1}{2}.
$$

∎

</div>

Throughout, $$(\xi_n)$$ is a time-homogeneous Markov chain
on a finite or countable state space $$S$$.

<div class="real-analysis-statement" markdown="1">

**Definition 5.6.**

We say that a state $$i$$ <em>communicates</em> with a state $$j$$,
and write $$i \to j$$, if

$$
P(\xi_n = j \text{ for some } n \geq 0 \mid \xi_0 = i) > 0.
$$

States $$i, j$$ intercommunicate, written $$i \leftrightarrow j$$,
if $$i \to j$$ and $$j \to i$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.15.**

Show that

$$
i \to j
\iff p_k(j \mid i) > 0 \text{ for some } k \geq 0.
$$

For $$i \neq j$$, necessarily $$k \geq 1$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

For every $$k \geq 0$$, it follows from the monotonicity
and countably subadditivity that

$$
p_k(j \mid i)
\leq P\left(
\bigcup_{n \geq 0} \{\xi_n = j\}
\,\middle|\, \xi_0 = i
\right)
\leq \sum_{n \geq 0} p_n(j \mid i).
$$

Thus the middle term is positive iff some $$p_k(j \mid i) > 0$$.
For $$i \neq j$$, $$p_0(j \mid i) = 0$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.16.**

Show that $$\leftrightarrow$$ is an equivalence relation.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Reflexivity follows from $$p_0(i \mid i) = 1$$; symmetry is immediate.
If $$i \to j$$ and $$j \to k$$,
choose $$n, m \geq 0$$ with $$p_n(j \mid i) p_m(k \mid j) > 0$$.
Then

$$
p_{n+m}(k \mid i)
= \sum_{s \in S} p_m(k \mid s) p_n(s \mid i)
\geq p_m(k \mid j) p_n(j \mid i) > 0.
$$

Apply this in both directions to obtain transitivity of $$\leftrightarrow$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.17 (First-visit generating functions).**

For $$n \geq 1$$, define

$$
f_n(j \mid i)
= P(\xi_n = j,\ \xi_k \neq j \ (1 \leq k < n) \mid \xi_0 = i).
$$

Put

$$
P_{ji}(x) = \sum_{n \geq 0} p_n(j \mid i) x^n,
\qquad
F_{ji}(x) = \sum_{n \geq 1} f_n(j \mid i) x^n.
$$

Show absolute convergence for $$\vert x\vert  < 1$$ and

$$
P_{ji}(x) = F_{ji}(x) P_{jj}(x) \quad (i \neq j),
\qquad
P_{ii}(x) = 1 + F_{ii}(x) P_{ii}(x).
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

All coefficients lie in $$[0, 1]$$,
so both series converge absolutely for $$\vert x\vert  < 1$$.

For $$n \geq 1$$, the first-visit decomposition gives

$$
\begin{align*}
p_n(j \mid i)
&= \sum_{k=1}^{n}
P(\xi_n = j, \xi_k = j, \xi_\ell \neq j
\ (1 \leq \ell < k) \mid \xi_0 = i) \\
&= \sum_{k=1}^{n} f_k(j \mid i)\,
P(\xi_n = j \mid \xi_k = j, \xi_\ell \neq j
\ (1 \leq \ell < k), \xi_0 = i) \\
&\overset{\text{Markov, homogeneity}}{=}
\sum_{k=1}^{n} f_k(j \mid i) p_{n-k}(j \mid j).
\end{align*}
$$

Hence, by absolute convergence,

$$
\begin{align*}
P_{ji}(x)
&= p_0(j \mid i) + \sum_{n=1}^{\infty} p_n(j \mid i) x^n \\
&= 1_{\{i=j\}}
+ \sum_{n=1}^{\infty} \sum_{k=1}^{n}
f_k(j \mid i) p_{n-k}(j \mid j) x^n \\
&= 1_{\{i=j\}}
+ \left( \sum_{k=1}^{\infty} f_k(j \mid i) x^k \right)
\left( \sum_{m=0}^{\infty} p_m(j \mid j) x^m \right) \\
&= 1_{\{i=j\}} + F_{ji}(x) P_{jj}(x).
\end{align*}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.18.**

Show that

$$
\lim_{x \uparrow 1} P_{jj}(x) = \sum_{n \geq 0} p_n(j \mid j),
\qquad
\lim_{x \uparrow 1} F_{jj}(x) = \sum_{n \geq 1} f_n(j \mid j).
$$

The first sum may be infinite.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Apply Abel's lemma to both series.
The second sum is the probability of a positive-time return,
hence at most $$1$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.19 (Recurrence criterion).**

Show that

$$
j \text{ is recurrent}
\iff \sum_{n \geq 0} p_n(j \mid j) = \infty.
$$

If $$j$$ is transient, show that

$$
\sum_{n \geq 0} p_n(j \mid i) < \infty
\qquad \text{for every } i \in S.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By Exercises 5.17–5.18,

$$
P_{jj}(x) = \frac{1}{1 - F_{jj}(x)},
\qquad 0 \leq x < 1,
$$

and

$$
\begin{align*}
j \text{ is recurrent}
&\iff \sum_{n \geq 1} f_n(j \mid j) = 1 \\
&\iff \lim_{x \uparrow 1} P_{jj}(x) = \infty \\
&\iff \sum_{n \geq 0} p_n(j \mid j) = \infty.
\end{align*}
$$

If $$j$$ is transient and $$i \neq j$$, let $$x \uparrow 1$$
in $$P_{ji}(x) = F_{ji}(x) P_{jj}(x)$$.
By monotone convergence,

$$
\begin{align*}
\sum_{n \geq 0} p_n(j \mid i)
&= \left( \sum_{k \geq 1} f_k(j \mid i) \right)
\left( \sum_{m \geq 0} p_m(j \mid j) \right) \\
&\leq \sum_{m \geq 0} p_m(j \mid j) < \infty,
\end{align*}
$$

where $$\sum_{k \geq 1} f_k(j \mid i)$$ is the probability of ever
visiting $$j$$ from $$i$$, hence at most $$1$$.
The final sum is finite because $$j$$ is transient.
The case $$i = j$$ is already covered.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.20.**

Show that both states of the telephone chain are recurrent.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By Exercise 5.5,

$$
p_n(0 \mid 0) \to \frac{q}{p + q} > 0,
\qquad
p_n(1 \mid 1) \to \frac{p}{p + q} > 0.
$$

Both return-probability series diverge.
Apply Exercise 5.19.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.21.**

Show that a finite state space contains a recurrent state.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

If every state were transient, then for any fixed $$i \in S$$,

$$
\infty
= \sum_{n \geq 0} \sum_{j \in S} p_n(j \mid i)
= \sum_{j \in S} \sum_{n \geq 0} p_n(j \mid i)
< \infty
$$

by Exercise 5.19 and finiteness of $$S$$, a contradiction.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem 5.2.**

For every $$j \in S$$,

$$
P(\xi_n = j \text{ infinitely often} \mid \xi_0 = j) =
\begin{cases}
1, & j \text{ is recurrent}, \\
0, & j \text{ is transient}.
\end{cases}
$$

</div>

Proof omitted, as in the textbook.

<div class="real-analysis-statement" markdown="1">

**Definition 5.7.**

For a recurrent state $$i$$, define its mean recurrence time by

$$
m_i = \sum_{n \geq 1} n f_n(i \mid i).
$$

It is positive-recurrent if $$m_i < \infty$$,
and null-recurrent if $$m_i = \infty$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Remark 5.4.**

A recurrent state $$i$$ is null-recurrent iff $$p_n(i \mid i) \to 0$$.
(A proof is omitted.)

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.22.**

Show that every state of the symmetric random walk on $$\mathbb{Z}$$
is null-recurrent.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Theorem 5.1 gives recurrence,
and Proposition 5.4 gives $$p_n(i \mid i) \to 0$$.
Apply the preceding null-recurrence criterion.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.23.**

Show that both telephone states are positive-recurrent,
and compute their mean recurrence times.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

A first return to $$0$$ occurs immediately, or after moving to $$1$$,
staying there, and moving back:

$$
f_1(0 \mid 0) = 1 - p,
\qquad
f_n(0 \mid 0) = pq(1 - q)^{n-2} \quad (n \geq 2).
$$

Thus

$$
\begin{align*}
m_0 &= 1 - p + pq \sum_{n \geq 2} n(1 - q)^{n-2} \\
&= 1 - p + pq \sum_{k \geq 0} (k + 2)(1 - q)^k \\
&= 1 - p + pq \left( \frac{1 - q}{q^2} + \frac{2}{q} \right)
= \frac{p + q}{q} < \infty.
\end{align*}
$$

Interchanging $$p, q$$ gives $$m_1 = (p + q)/p < \infty$$.

∎

</div>

{% endraw %}

<!-- prettier-ignore-end -->
