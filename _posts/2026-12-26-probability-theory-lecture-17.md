---
layout: post
title: "Probability Theory 17: Ergodicity and the Poisson Process"
date: 2026-12-26 02:17:00 +0900
description: "Markov 연쇄의 장기 거동을 정리하고 지수분포의 무기억성을 이용해 Poisson 과정을 구성한다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 17)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_17.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

<div class="real-analysis-statement" markdown="1">

**Definition.**

A Markov chain is called <strong>ergodic</strong> if every state is positive-recurrent and aperiodic.

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.34.**

For an irreducible ergodic chain prove

$$
p_n(j \mid i) \to \pi_j = \frac{1}{m_j} \quad \text{as } n \to \infty.
$$

where $$\pi_j$$ is the unique invariant measure.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Use irreducibility and recurrence to show that $$F_{ji}(1) = 1$$. Then apply Theorem 5.5 and Theorem 5.4.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.35.**

Does the random walk on $$\mathbb{Z}$$ with $$0 < p < 1$$, have an invariant measure?

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

No. If $$p \neq \frac{1}{2}$$, all states are transient, so Exercise 5.32 rules out an invariant measure. If $$p = \frac{1}{2}$$, the chain is irreducible and null-recurrent by Exercise 5.22; Theorem 5.4 again rules out one out.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem 5.6.**

An irreducible, aperiodic chain is ergodic if and only if it has an invariant measure: that measure is unique.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

<ul markdown="1">

<li style="list-style: none;" markdown="1">

<strong>$$(\Leftarrow)$$</strong>
Exercise 5.34.

</li>

<li style="list-style: none;" markdown="1">

<strong>$$(\Rightarrow)$$</strong>
Suppose $$\pi$$ is invariant. Then there exists $$j \in S$$ such that $$\pi_j > 0$$. Exercise 5.32 implies that $$j$$ is recurrent, and irreducibility makes all states recurrent.

If $$j$$ is non-recurrent, then aperiodicity and Theorem 5.5 shows that

$$
p_n (j \mid i) \to 0 \quad \text{as } n \to \infty \quad \text{for all } i.
$$

Thus, by dominant convergence theorem,

$$
\pi_j = \lim_{n \to \infty} \sum_i p_n(j \mid i) \pi_i = 0,
$$

a contradiction.

</li>

</ul>

∎

</div>

## 6. Stochastic Processes in Continuous Time

### 6.1 General Notions

To start, we introduce sevral definitions which we have already learn before. Those are nothing new, but for clearity, we need to define them again in the sense of continuous time.

<div class="real-analysis-statement" markdown="1">

**Definition.**

A <strong>stochastic process</strong> is a family

$$
\xi(t), \quad t \in T \subset \mathbb{R}
$$

of random variables.<sup id="note-ref-1"><a href="#note-1" aria-label="Footnote 1">1</a></sup>

For fixed $$w$$,

$$
w \mapsto \xi(t, w)
$$

is a <strong>sample path</strong> of the process.

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

A filtration is a family of $$\sigma$$-algebras $$(\mathcal{F}_t)_{t \in T}$$ such that

$$
\mathcal{F}_s \subset \mathcal{F}_t \quad \text{whenever } s \leq t.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

An <strong>adapted process</strong>

$$
\xi(t) \in L^1
$$

is a <strong>martingale</strong> if for every $$s \leq t$$,

$$
E(\xi(t) \mid \mathcal{F}_s) = \xi(s) \quad \text{a.s.}
$$

</div>

### 6.2 Poisson Process

#### 6.2.1 Exponential Distributions and Lack of Memory

<div class="real-analysis-statement" markdown="1">

**Definition.**

A random variable $$\eta$$ has <strong>exponential distribution</strong> of rate $$\lambda > 0$$ if

$$
P\{\eta > t\} = e^{-\lambda t} \quad \text{for all } t \geq 0.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.1.**

$$
F_{\eta}(t) = \begin{cases}
0 & \text{if }t < 0 \\
1 - e^{-\lambda t} & \text{if }t \geq 0
\end{cases} \quad \text{and} \quad
f_\eta(t) = \lambda e^{-\lambda t} \mathbb{1}_{(0, \infty)}(t).
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Since $$\eta > 0$$ almost surely,

$$
F_{\eta}(t) = 0 \quad \text{for } t < 0.
$$

For $$t \geq 0$$,

$$
F_{\eta}(t) = 1 - P\{\eta > t\} = 1 - e^{-\lambda t}.
$$

Differentiation gives

$$
f_\eta(t) = \lambda e^{-\lambda t} \mathbb{1}_{(0, \infty)}(t).
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.2.**

Show that

$$
E(\eta) = \frac{1}{\lambda} \quad \text{and} \quad Var(\eta) = \frac{1}{\lambda^2}.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By definition,

$$
E(\eta) = \int_0^\infty t \lambda e^{-\lambda t} dt = \frac{1}{\lambda}
$$

and we can compute $$E(\eta^2)$$ similarly to get

$$
E(\eta^2) = \int_0^\infty t^2 \lambda e^{-\lambda t} dt = \frac{2}{\lambda^2}.
$$

Hence we have

$$
Var(\eta) = E(\eta^2) - (E(\eta))^2 = \frac{2}{\lambda^2} - \frac{1}{\lambda^2} = \frac{1}{\lambda^2}.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.3.**

Show that for $$s, t \geq 0$$,

$$
P \{\eta > s + t \} = P\{\eta > s\} P\{\eta > t\}.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

$$
\begin{align*}
P\{\eta > s + t\}
&= e^{-\lambda (s + t)} \\
&= e^{-\lambda s} e^{-\lambda t} \\
&= P\{\eta > s\} P\{\eta > t\}.
\end{align*}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.4 (Lack of Memory).**

$$
P\{\eta > s + t \} = P\{\eta > s\} P\{\eta > t\} \iff P\{\eta > s + t \mid \eta > s\} = P\{\eta > t\}.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Since

$$
\{\eta > s + t\} \subset \{\eta > s\} \quad \text{and} \quad P\{\eta > s\} > 0,
$$

we have

$$
P\{\eta > s + t\ \mid \eta > s\}  = \frac{P\{\eta > s + t\}}{P\{\eta > s\}} = P\{\eta > t\}.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.5.**

The exponential distribution is the only probability distribution satisfying the lack of memory property.

</div>

#### 6.2.2 Construction of the Poisson Process

Let $$\eta_1, \eta_2, \cdots$$ be independent random variable with the same exponential distribution of rate $$\lambda$$, and put

$$
\xi_0 = 0, \quad \xi_n = \eta_1 + \cdots + \eta_n \quad (n \geq 1).
$$

<div class="real-analysis-statement" markdown="1">

**Definition.**

The <strong>poisson process</strong> of rate $$\lambda$$ is

$$
N(t) = \max\{n : \xi_n \leq t\} \quad (t \geq 0).
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

A random variable $$\nu$$ has the <strong>poisson distribution</strong> with parameter $$\alpha > 0$$ if

$$
P\{\nu = n\} = e^{-\alpha} \frac{\alpha^n}{n!} \quad (n = 0, 1, 2, \ldots).
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Proposition 6.1.**

$$N(t)$$ has the poisson distribution with $$\lambda t$$ :

$$
P\{N(t) = n\} = e^{-\lambda t} \frac{(\lambda t)^n}{n!} \quad (n = 0, 1, 2, \ldots).
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Observe

$$
\{N(t) < n\} = \{\xi_n > t\}.
$$

Then it is enough to show that

<div class="overflow-auto" markdown="1">

$$
P\{\xi_n > t\} = e^{-\lambda t}  \sum_{k=0}^{n-1} \frac{(\lambda t)^k}{k!}. \tag{$\ast$}
$$

</div>

Once we have proved this, we conclude

$$
\begin{align*}
P\{N(t) = n\}
&= P\{N(t) < n + 1\} - P\{N(t) < n\} \\
&= P\{\xi_{n+1} > t\} - P\{\xi_n > t\} \\
&= e^{-\lambda t} \sum_{k=0}^{n} \frac{(\lambda t)^k}{k!} - e^{-\lambda t} \sum_{k=0}^{n-1} \frac{(\lambda t)^k}{k!} \\
&= e^{-\lambda t}\frac{(\lambda t)^n}{n!} .
\end{align*}
$$

We use induction on $$n$$.

<ol markdown="1">

<li markdown="1">

For $$n = 1$$, we have

$$
P\{\xi_1 > t\} = P\{\eta_1 > t\} = e^{-\lambda t}
$$

</li>

<li markdown="1">

Suppose that ($$\ast$$) holds for $$n$$. Since $$\xi_n$$ and $$\xi_{n+1}$$ are independent, we have

$$
\begin{align*}
P\{\xi_{n+1} > t\}
&= P\{\xi_n + \eta_{n+1} > t\} \\
&= P\{\eta_{n+1} > t\} + P\{\xi_n > t - \eta_{n+1}, \; 0 \leq \eta_{n+1} \leq t\} \\
&= e^{-\lambda t} + \int_{0}^{t} P\{\xi_n > t - s \mid \eta_{n+1} = s \} \lambda e^{-\lambda s} ds \\
&= e^{-\lambda t} + \int_{0}^{t} P\{\xi_n > t - s\} \lambda e^{-\lambda s} ds \\
&= e^{-\lambda t} + e^{-\lambda t}\left(
1 + \sum_{k = 0}^{n-1} \frac{(\lambda t)^k}{k!}\int_{0}^{t} (t-s)^k ds
\right) \\
&= e^{-\lambda t} \sum_{k=0}^{n} \frac{(\lambda t)^k}{k!}
\end{align*}
$$

</li>

</ol>

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.6.**

Show that $$E(N(t)) = \lambda t$$.

</div>

## Footnotes

<ol markdown="1">

<li id="note-1" markdown="1">

Typically, $$T = [0, \infty)$$

<a href="#note-ref-1" aria-label="Back to reference 1">↩</a>

</li>

</ol>

{% endraw %}

<!-- prettier-ignore-end -->
