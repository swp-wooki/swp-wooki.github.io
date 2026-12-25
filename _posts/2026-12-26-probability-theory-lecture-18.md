---
layout: post
title: "Probability Theory 18: Independent and Stationary Increments of the Poisson Process"
date: 2026-12-26 02:18:00 +0900
description: "고정된 시점 이후의 대기시간을 이용해 Poisson 과정의 독립증분과 정상증분을 설명한다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 18)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_18.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

#### 6.2.3 Poisson Process Starts from Scratch at Time $$t$$

Fix $$t \geq 0$$ and define the restarted process

$$
N_t(s) \coloneq N(t + s) - N(t) \quad (s \geq 0).
$$

<div class="real-analysis-statement" markdown="1">

**Theorem 6.1.**

$$N_t(s)$$ is a Poisson process, independent of $$N(t)$$, with the same law as $$N(s)$$.

</div>

To prove this theorem, we need the following four exercises with defining following random variables:

$$
\eta_1^t = \xi_{N(t) + 1} - t, \: \eta_n^t = \eta_{N(t) + n} \quad (n \geq 2) \quad \text{and} \quad \xi_0^t = 0, \: \xi_n^t = \sum_{k=1}^{n} \eta_k^t \quad (n \geq 1).
$$

<div class="real-analysis-statement" markdown="1">

**Exercise 6.8.**

Show that

$$
\xi_n^t = \xi_{N(t) + n} - t \quad (n \geq 1) \quad \text{and} \quad N_t(s) = \max\{n : \xi_n^t \leq s\}.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

<ol markdown="1">

<li markdown="1">

For $$n \geq 1$$,

$$
\xi_n^t = \xi_{N(t) + 1} - t + \sum_{k=2}^{n} \eta_{N(t) + k} = \xi_{N(t) + n} - t.
$$

</li>

<li markdown="1">

Hence,

$$
\begin{align*}
\xi_n^t \leq s
&\iff \xi_{N(t) + n} - t \leq s \\
&\iff \xi_{N(t) + n} \leq t + s \\
&\iff N(t) + n \leq N(t + s)
\end{align*}
$$

We thus obtain

$$
\max\{n : \xi_n^t \leq s\} = N(t + s) - N(t) = N_t(s).
$$

</li>

</ol>

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.9.**

Show

$$
P(\eta_1^t > s \mid N(t)) = e^{-\lambda s}.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Note that

$$
\{N(t) = n\} = \{\xi_{n+1} > t, \xi_n \leq t\} \quad \text{and} \quad \xi_{n+1} > t \iff \eta_{n+1} > t - \xi_n.
$$

Also, we have

$$
\eta_1^t > s \iff \xi_{n+1} > t + s \iff \eta_{n+1} > t + s - \xi_n
$$

on $$\{N(t) = n\}$$. Since $$\xi_n$$ and $$\eta_{n+1}$$ are independent, and $$\eta_{n+1}$$ satisfies the lack of memory property, we have

$$
\begin{align*}
P\{\eta_1^t > s, N(t) = n\}
&= P\{\eta_{n+1} > s + t - \xi_n, \xi_n \leq t\} \\
&= \int_{-\infty}^{t} P\{\eta_{n+1} > s + t - u\} \, P_{\xi_n}(du) \\
&= P\{\eta_{n+1} > s\} \int_{-\infty}^{t}P\{\eta_{n+1} > t - u\}P_{\xi_n}(du) \\
&= P\{\eta_1 > s\}P\{N(t) = n\}
\end{align*}
$$

For every $$n$$ with $$P\{N(t) = n\} > 0$$, dividing gives

$$
P\{\eta_1^t > s \mid N(t) = n\} = P\{\eta_1 > s\} = e^{-\lambda s}.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.10.**

Show that

$$
P(\eta_1^t > s_1, \cdots, \eta_k^t > s_k \mid N(t)) = \prod_{j=1}^{k} e^{-\lambda s_j}.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

On $$\{N(t) = n\}$$,

$$
\eta_j^t = \eta_{n+j} \quad (j = 2, \cdots, k).
$$

Moreover, the event

$$
\{\eta_1^s > s_1, N(t) = n\}
$$

depends only on $$\eta_1, \cdots, \eta_{n+1}$$, and is therefore independence of $$\eta_{n+2}, \cdots, \eta_{n+k}$$. Hence,

$$
\begin{align*}
P\{\eta_1^t > s_1, \cdots, \eta_k^t > s_k, N(t) = n\}
&= P\{\eta_1^t > s_1, N(t) = n\} \prod_{j=2}^{k} P\{\eta_{n+j} > s_j\} \\
&= P\{N(t) = n\} e^{-\lambda s_1} \prod_{j=2}^{k} e^{-\lambda s_j} \\
&= P\{N(t) = n\} \prod_{j=1}^{k} e^{-\lambda s_j}
\end{align*}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.11.**

Deduce that the $$\eta_n^t$$ are independent, exponential variables of rate $$\lambda$$, and that their entire sequence is independent of $$N(t)$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Let $$A = \{\eta_1^t > s_1, \cdots, \eta_k^t > s_k\}$$. Taking expectations in the indentity from Exercise 6.10, and using tower property, we have

$$
P(A) = E[P(A \mid N(t))] = E\left[\prod_{j=1}^{k} e^{-\lambda s_j}\right] = \prod_{j=1}^{k} e^{-\lambda s_j}.
$$

Thus, the $$\eta_j^t$$ are independent, exponential random variables with rate $$\lambda$$.

To prove independence from $$N(t)$$, we observe that

$$
P(A \mid N(t)) = P(A).
$$

Integrating this identity over $$\{N(t) = n\}$$,

$$
P(A \cap \{N(t) = n\}) = P(A) P\{N(t) = n\}.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem 6.2.**

For $$0 = t_0 \leq t_1 \leq \cdots \leq t_n$$, the increments

$$
N(t_i) - N(t_{i-1})
$$

are independent, and have poisson laws with parameters $$\lambda (t_i - t_{i-1})$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By Theorem 6.1,

$$
N(t_i) - N(T_{i-1})
$$

has the distributions as $$N(t_i - t_{i-1})$$.

We prove independence by induction on $$n \geq 2$$. The case $$n = 2$$ is covered by Theorem 6.1. Suppose that the independence holds for $$n \geq 2$$. Take $$t_{n+1} \geq t_n$$. Then

$$
N(t_{n+1}) - N(t_n), \cdots , N(t_2) - N(t_1)
$$

are independent, since they can be regarded as increments of $$N_{t_1}(s)$$, which is a poisson process. Also, they are independent of $$N(t_1)$$ by theorem 6.1.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

A process $$\xi(t)$$ has <strong>independent increments</strong>, if

$$
\xi(t_1) - \xi(t_0), \cdots, \xi(t_n) - \xi(t_{n-1})
$$

are independent for any $$0 = t_0 \leq t_1 \leq \cdots \leq t_n$$ such that $$t_0, \cdots, t_n \in T$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

A process $$\xi(t)$$ has <strong>stationary increments</strong>, if
the law of

$$
\xi(t + h) - \xi(s + h)
$$

does not depend on $$h$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.12.**

$$N(t) - \lambda t$$ is a martingale for

$$
\mathcal{F}_t = \sigma(N(s) : 0 \leq s \leq t).
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

The process is adapted and integrable by Exercise 6.6. For $$s < t$$, the increment $$N(t) - N(s)$$ is independent of $$\mathcal{F}_s$$ and has mean $$\lambda (t - s)$$. Therefore,

$$
\begin{align*}
E(N(t) - \lambda t \mid \mathcal{F}_s)
&= E(N(t) - N(s) + N(s) - \lambda t \mid \mathcal{F}_s) \\
&= N(s) + \lambda(t - s) - \lambda t \\
&= N(s) - \lambda s.
\end{align*}
$$

∎

</div>

{% endraw %}

<!-- prettier-ignore-end -->
