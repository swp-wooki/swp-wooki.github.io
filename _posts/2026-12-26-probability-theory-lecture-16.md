---
layout: post
title: "Probability Theory 16: Long-Time Behavior and Invariant Distributions"
date: 2026-12-26 02:16:00 +0900
description: "전이확률의 극한과 불변분포 사이의 관계를 살펴보고 평균 귀환시간으로 불변확률을 구한다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 16)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_16.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

### 5.3 Long-Time Behavior of Markov Chains

The motivation of this section is to study the limiting behavior of Markov chains. Suppose that

$$
p_{n+1}(j | k) \to \pi_j \quad \text{as } n \to \infty \quad \text{and} \quad p_n (i | k) \to \pi_i \quad \text{as } n \to \infty
$$

then we want to investigate whether law of total probability for $$p_{n+1}(j \vert  k)$$ holds:

$$
p_{n+1}(j | k) = \sum_{i \in S} p_n (i | k) p(j | i) \implies \pi_j = \sum_{i \in S} \pi_i p(j | i) \quad \text{as } n \to \infty.
$$

Under the assumption that $$p_{n+1}(j \vert  k) \to \pi_j$$ as $$n \to \infty$$, the matter is appearing when we change the order of limit and summation. For finite state space, that is totally fine, but the problem occurs when the state space is countable. Therefore, the main goal of this section is as follows:

<ol markdown="1">

<li markdown="1">

Existence of such a limiting distribution $$\pi = (\pi_i)_{i \in S}$$.

</li>

<li markdown="1">

Properties of the limiting distribution $$\pi$$.

</li>

</ol>

<div class="real-analysis-statement" markdown="1">

**Proposition 5.8.**

Suppose $$p_n(j \mid i) \to \pi_j$$ for every $$i, j$$ independently of $$i$$. Then,

$$
\sum_j \pi_j \leq 1 \quad \text{and} \quad \sum_i p(j \mid i) \pi_i = \pi_j.
$$

and either

$$
\sum_j \pi_j = 1 \quad \text{or} \quad \pi_j = 0 \text{ for all } j.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Fix $$k \in S$$. Fatou's lemma gives <sup id="note-ref-1"><a href="#note-1" aria-label="Footnote 1">1</a></sup>

$$
\sum_j \pi_j \leq \liminf_{n \to \infty} \sum_j p_n(j \mid k) = \liminf_{n \to \infty} 1 = 1.
$$

which proves the first part directly. Hence the first part is result of Fatou's lemma. For the second part, we use Tonelli's theorem to change the order:

<div class="overflow-auto" markdown="1">

$$
\begin{align*}
\sum_j \left( \pi_j - \sum_i p(j \mid i) \pi_i \right)
&= \sum_j \pi_j - \sum_i \sum_j \pi_i  p(j \mid i) \tag{Tonelli's theorem}\\
&= \sum_j \pi_j - \sum_i \pi_i \sum_j p(j \mid i) = 0
\end{align*}
$$

</div>

Since the difference on the LHS are nonnegative, we can conclude that

$$
\pi_j - \sum_i p(j \mid i) \pi_i = 0 \implies \sum_i p(j \mid i) \pi_i = \pi_j.
$$

To prove the last part, first we need to show the following identity:

$$
\sum_i p_n(j \mid i) \pi_i = \pi_j \quad \text{for all } n \in \mathbb{N}.
$$

which is iterated result of the second part. We use the induction on $$n$$. Indeed, the identity holds for $$n = 1$$. If this identity holds for $$n$$, then by Chapman-Kolmogorov equation and Tonelli's theorem, we have

<div class="overflow-auto" markdown="1">

$$
\begin{align*}
\sum_i p_{n+1}(j \mid i) \pi_i
&= \sum_i \sum_s p(j \mid s) p_n(s \mid i) \pi_i \tag{Chapman-Kolmogorov equation}\\
&= \sum_s \sum_i p(j \mid s) p_n(s \mid i) \pi_i \tag{Tonelli's theorem}\\
&= \sum_s p(j \mid s) \sum_i p_n(s \mid i) \pi_i \\
&= \sum_s p(j \mid s) \pi_s = \pi_j.
\end{align*}
$$

</div>

Thus, the identity holds for every $$n \geq 1$$ by induction.

Since

$$
0 \leq p_n (j \mid i) \pi_i \leq \pi_i \quad \text{and} \quad \sum_i \pi_i \leq 1,
$$

dominated convergence theorem gives

<div class="overflow-auto" markdown="1">

$$
\begin{align*}
\pi_j
&= \lim_{n \to \infty} \sum_i p_n(j \mid i) \pi_i \\
&= \sum_i \lim_{n \to \infty} p_n(j \mid i) \pi_i \tag{DCT} \\
&= \sum_i \pi_j \pi_i \\
&= \pi_j \sum_i \pi_i.
\end{align*}
$$

</div>

If some $$\pi_j > 0$$, then

$$
\pi_j = \pi_j \sum_i \pi_i \implies \sum_i \pi_i = 1.
$$

Otherwise, $$\pi_j = 0$$ for all $$j$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

A probability measure

$$
\mu = \sum_{i \in S} \mu_i \delta_i
$$

where $$\mu_i = \mu(\{i\}) = \mathbb{P}\{\xi_n = 1\}$$ is called <strong>invariant</strong> if

$$
P \mu = \mu \quad \text{ i.e. } \quad \sum_i p(j \mid i) \mu_i = \mu_j.
$$

Here, we denote $$\mathbb{P}$$ for the probability measure and $$P$$ for the transition matrix of the Markov chain. Equivalently,

$$
P_n \mu = \mu \quad \text{for all } n \in \mathbb{N} \quad \text{ i.e. } \quad \sum_i p_n(j \mid i) \mu_i = \mu_j.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.28.**

Under the assumption of Prorposition 5.8, if $$\sum_j \pi_j = 1$$, show that

$$
\pi \coloneq \sum_j \pi_j \delta_j
$$

is the unique invariant measure.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Since Proposition 5.8 gives existence,

ETS : Uniqueness of invariant measure.

For any invariant measure $$\mu$$, we have

$$
\mu = P_n \mu.
$$

Since

$$
p_n (j \mid i) \mu_i \leq \mu_i \quad \text{and} \quad \sum_i \mu_i = 1,
$$

dominated convergence theorem gives

<div class="overflow-auto" markdown="1">

$$
\begin{align*}
\mu_j
&= \lim_{n \to \infty} \sum_i p_n(j \mid i) \mu_i \\
&= \sum_i \lim_{n \to \infty} p_n(j \mid i) \mu_i \tag{DCT} \\
&= \sum_i \pi_j \mu_i = \pi_j.
\end{align*}
$$

</div>

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.29.**

Under the assumption of Proposition 5.8, if all $$\pi_j = 0$$, no invariant measure exists.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Assume for contradiction that let $$\mu$$ be an invariant measure. Then, the dominated convergence theorem gives

<div class="overflow-auto" markdown="1">

$$
\begin{align*}
\mu_j
&= \lim_{n \to \infty} \sum_i p_n(j \mid i) \mu_i \\
&= \sum_i \lim_{n \to \infty} p_n(j \mid i) \mu_i \tag{DCT} \\
&= \sum_i \pi_j \mu_i = 0 \quad \text{for all } j.
\end{align*}
$$

</div>

This contradicts the fact that $$\sum_j \mu_j = 1$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.30.**

Find the all invariant measures for

$$
P = \begin{pmatrix}
0 & 1 \\
1 & 0
\end{pmatrix}.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

The equation $$P \mu = \mu$$ shows that $$\mu_1 = \mu_2$$. Since $$\mu_1 + \mu_2 = 1$$, we have $$\mu_1 = \mu_2 = 1/2$$. Therefore, the unique invariant measure is

$$
\mu = \begin{pmatrix}
1/2 \\
1/2
\end{pmatrix}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.31.**

Convex combination of invariant measures are invariant.

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.32.**

An invariant measure assigns mass zero to all transient states.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

For transient $$j$$, Exercise 5.19 gives

$$
\sum_n p_n(j \mid j) < \infty,
$$

so $$p_n (j \mid j) \to 0$$ for every $$i$$, as $$n \to \infty$$. If $$\mu$$ is an invariant, domination by $$\mu_i$$ yields

$$
\mu_j = \lim_{n \to \infty} \sum_i p_n(j \mid i) \mu_i = 0.
$$

∎

</div>

Now here comes the main theorems of this section.

<div class="real-analysis-statement" markdown="1">

**Theorem 5.4.**

Suppose $$S = T \mathbin{\dot{\cup}} C$$, where $$T$$ is transient and $$C$$ is one closed irreducible recurrent class. An invariant measure exists if and only if $$C$$ is positive recurrent. It is then unique, with

$$
\mu_i = \begin{cases}
\frac{1}{m_i} & \text{if }i \in C\text{,} \\
0 & \text{if }i \in T\text{.}
\end{cases}
$$

where $$\frac{1}{m_i}$$ is the mean recurrence time to state $$i$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem 5.5.**

Let $$j$$ be recurrent with the convention

$$
\frac{1}{m_j} = 0 \quad \text{when } m_j = \infty.
$$

<ol markdown="1">

<li markdown="1">

If $$j$$ is aperiodic, then

$$
p_n (j \mid j) \to \frac{1}{m_j} \quad \text{and} \quad p_n (j \mid i) \to \frac{F_{j_{i}}(1)}{m_j} \quad \text{as } n \to \infty
$$

where $$F_{j_{i}}$$ is the probability that the chain will ever visit state $$j$$ if it starts at $$i$$.

</li>

<li markdown="1">

If $$j$$ has period $$d \geq 2$$, then

$$
p_{nd} (j \mid j) \to \frac{d}{m_j} \quad \text{as } n \to \infty.
$$

</li>

</ol>

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.33.**

For transient $$j$$, show that

$$
p_n(j \mid i) \to 0 \quad \text{for all } i.
$$

</div>

## Footnotes

<ol markdown="1">

<li id="note-1" markdown="1">

We have learned integral version of Fatou's lemma in real analysis, but actually, it is also holds for series. The statement is as follows:

<div class="real-analysis-statement" markdown="1">

**Fatou's lemma (Series version).**

Let $$\{f_k\}_{k=1}^\infty$$ be a sequence of nonnegative functions on $$\mathbb{N}$$. Then,

$$
\sum_j \liminf_{k \to \infty} f_k(j) \leq \liminf_{k \to \infty} \sum_j f_k(j).
$$

</div>

Note that we do not need measurability of $$f_k$$ for series version of Fatou's lemma.

<a href="#note-ref-1" aria-label="Back to reference 1">↩</a>

</li>

</ol>

{% endraw %}

<!-- prettier-ignore-end -->
