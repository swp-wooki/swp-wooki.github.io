---
layout: post
title: "Probability Theory 13: Chapman–Kolmogorov Equations and Random Walks"
date: 2026-12-26 02:13:00 +0900
description: "여러 단계의 전이확률을 계산하고 단순 무작위보행의 최초 귀환 문제에 적용한다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 13)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_13.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

<div class="real-analysis-statement" markdown="1">

**Exercise 5.5.**

For the telephone chain, show that, with $$r=1-p-q$$,

$$
P_n = \begin{pmatrix}
p+pr^n & q-qr^n \\
p-pr^n & q+qr^n
\end{pmatrix}.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Starting from 0, the frist column is $$(x_n, 1-x_n)^t$$. Starting from 1, the second column is $$(1-y_n, y_n)^t$$. Substitute the formulas for $$x_n$$ and $$y_n$$ from Example 5.1 and Exercise 5.1.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.6.**

For this matrix, verify $$P_n = P^n$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Put $$r = 1 - p - q$$ and set

$$
\Pi = \frac{1}{p + q}
\begin{pmatrix}
q & q \\
p & p
\end{pmatrix}.
$$

Then $$\Pi^2 = \Pi$$, $$\Pi(I - \Pi) = (I - \Pi)\Pi = 0$$,
and $$P = \Pi + r(I - \Pi)$$.
Consequently $$P^n = \Pi + r^n(I - \Pi) = P_n$$ for $$n \geq 1$$;
the identity also holds at $$n = 0$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Proposition 5.3 (Chapman–Kolmogorov equations).**

Let $$\xi_n$$ be a time-homogeneous Markov chain.
Then

$$
p_{n+k}(j \mid i)
= \sum_{s \in S} p_n(j \mid s) p_k(s \mid i),
\qquad n, k \geq 0.
$$

In matrix form, $$P_{n+k} = P_n P_k$$;
in particular, $$P_n = P^n$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Condition on the state at time $$k$$.
The Markov property and time homogeneity give

$$
p_{n+k}(j \mid i)
= \sum_{s \in S}
P(\xi_{n+k} = j \mid \xi_k = s, \xi_0 = i) p_k(s \mid i)
= \sum_{s \in S} p_n(j \mid s) p_k(s \mid i).
$$

Thus $$P_{n+k} = P_n P_k$$.
Since $$P_0 = I$$, $$P_1 = P$$, induction gives $$P_n = P^n$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.8 (Random walk).**

Let $$\eta_n$$ be independent with $$P\{\eta_n = 1\} = p$$,
$$P\{\eta_n = -1\} = q = 1 - p$$.
Set $$\xi_0 = i$$ and $$\xi_n = i + \sum_{k=1}^{n} \eta_k$$.
Show that $$\xi_n$$ is a Markov chain with transition probabilities

$$
p(j \mid i) =
\begin{cases}
p, & j = i + 1, \\
q, & j = i - 1, \\
0, & \text{otherwise}.
\end{cases}
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Let $$\mathcal{F}_n = \sigma(\xi_0, \ldots, \xi_n)$$.
Since $$\eta_{n+1}$$ is independent of $$\mathcal{F}_n$$,

$$
P(\eta_{n+1} = 1 \mid \mathcal{F}_n) = p,
\qquad
P(\eta_{n+1} = -1 \mid \mathcal{F}_n) = q.
$$

Thus,

$$
\begin{align*}
P(\xi_{n+1} = j \mid \mathcal{F}_n)
&= P(\xi_n + \eta_{n+1} = j \mid \mathcal{F}_n) \\
&= P(\xi_n = j - 1, \eta_{n+1} = 1 \mid \mathcal{F}_n) \\
&\quad + P(\xi_n = j + 1, \eta_{n+1} = -1 \mid \mathcal{F}_n) \\
&= 1_{\{\xi_n = j - 1\}} P(\eta_{n+1} = 1 \mid \mathcal{F}_n) \\
&\quad + 1_{\{\xi_n = j + 1\}} P(\eta_{n+1} = -1 \mid \mathcal{F}_n) \\
&= p 1_{\{\xi_n = j - 1\}} + q 1_{\{\xi_n = j + 1\}}.
\end{align*}
$$

The right-hand side is $$\sigma(\xi_n)$$-measurable.
Thus, by the tower property,

$$
P(\xi_{n+1} = j \mid \xi_n)
= E\bigl[P(\xi_{n+1} = j \mid \mathcal{F}_n) \mid \xi_n\bigr]
= P(\xi_{n+1} = j \mid \mathcal{F}_n).
$$

Therefore $$(\xi_n)$$ is a Markov chain, with the given transition probabilities.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 5.9.**

Show that

$$
p_n(j \mid i)
= \binom{n}{(n + j - i)/2}
p^{(n+j-i)/2} q^{(n-j+i)/2}
$$

when $$(n + j - i)/2 \in \{0, \ldots, n\}$$, and is zero otherwise.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

If $$k$$ of the $$n$$ steps go right,
then $$\xi_n = i + k - (n - k) = i + 2k - n$$.
To end at $$j$$ requires $$k = (n + j - i)/2$$.
There are $$\binom{n}{k}$$ such paths, each with probability $$p^k q^{n-k}$$;
if $$k$$ is not an integer in $$[0, n]$$, there is no such path.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Proposition 5.4.**

For $$0 < p < 1$$, $$\lim_{n \to \infty} p_n(i \mid i) = 0$$
for the random walk on $$\mathbb{Z}$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

We have

$$
p_{2k+1}(i \mid i) = 0,
\qquad
a_k := p_{2k}(i \mid i) = \frac{(2k)!}{(k!)^2} (pq)^k.
$$

If $$p \neq \frac{1}{2}$$, then

$$
\frac{a_{k+1}}{a_k}
= pq \, \frac{(2k + 1)(2k + 2)}{(k + 1)^2}
\longrightarrow 4pq < 1.
$$

Hence $$a_k \to 0$$.

If $$p = \frac{1}{2}$$, use Stirling's formula:

$$
k! \sim \sqrt{2\pi k} \left(\frac{k}{e}\right)^k.
$$

Then

$$
a_k \sim
\frac{\sqrt{4\pi k} \, (2k/e)^{2k}}{2\pi k \, (k/e)^{2k}}
\left(\frac{1}{4}\right)^k
= \frac{1}{\sqrt{\pi k}} \longrightarrow 0.
$$

Both the odd and even subsequences tend to zero.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Proposition 5.5 (First return for random walk).**

For $$0 < p < 1$$ and $$q = 1 - p$$,

$$
P(\exists n \geq 1 : \xi_n = i \mid \xi_0 = i) = 1 - |p - q|.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

We may assume $$\xi_0 = 0$$.
Put

$$
\tau = \inf\{n \geq 1 : \xi_n = 0\},
\qquad f_k = P(\tau = k),
\qquad p_n = P(\xi_n = 0),
\quad p_0 = 1.
$$

By the Markov property and time homogeneity,

$$
p_n = \sum_{k=1}^{n} P(\tau = k, \xi_n = 0)
= \sum_{k=1}^{n} f_k p_{n-k},
\qquad n \geq 1.
$$

For $$0 \leq x < 1$$, define

$$
Q(x) = \sum_{n=0}^{\infty} p_n x^n,
\qquad
F(x) = \sum_{k=1}^{\infty} f_k x^k.
$$

All terms are nonnegative, so

$$
\begin{align*}
Q(x) - 1
&= \sum_{n=1}^{\infty} p_n x^n \\
&= \sum_{n=1}^{\infty} \sum_{k=1}^{n} f_k p_{n-k} x^n \\
&= \sum_{k=1}^{\infty} f_k x^k \sum_{m=0}^{\infty} p_m x^m \\
&= F(x) Q(x).
\end{align*}
$$

Therefore $$F = 1 - 1/Q$$.
Recall that

$$
p_{2k} = \binom{2k}{k} (pq)^k,
\quad p_{2k+1} = 0.
$$

Thus, by Exercise 5.10
($$\sum_{k \geq 0} \binom{2k}{k} x^k = (1 - 4x)^{-1/2}$$, $$\vert x\vert  < 1/4$$),

$$
Q(x) = \sum_{k=0}^{\infty} \binom{2k}{k} (pqx^2)^k
= \frac{1}{\sqrt{1 - 4pqx^2}},
$$

and hence

$$
F(x) = 1 - \sqrt{1 - 4pqx^2}.
$$

By monotone convergence,

$$
\begin{align*}
P(\tau < \infty)
&= \sum_{k=1}^{\infty} f_k = \lim_{x \uparrow 1} F(x) \\
&= 1 - \sqrt{1 - 4pq} = 1 - |p - q|,
\end{align*}
$$

since $$1 - 4pq = (p + q)^2 - 4pq = (p - q)^2$$.

∎

</div>

{% endraw %}

<!-- prettier-ignore-end -->
