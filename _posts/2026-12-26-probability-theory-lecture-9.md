---
layout: post
title: "Probability Theory 9: Optional Stopping and Doob’s Maximal Inequality"
date: 2026-12-26 02:09:00 +0900
description: "정지시간에 마팅게일의 기댓값이 보존되는 조건과 Doob의 최대부등식을 다룬다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 9)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_9.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

### 3.6 Optional Stopping Theorem

Note that if $$\xi$$ is a martingale, then

$$
E(\xi_n) = E(\xi_1) = E(\xi_n^{\tau})
$$

holds. However, it is still unkown whether $$E(\xi_{\tau}) = E(\xi_1)$$ holds. The following theorem gives some condition for this to hold.

<div class="real-analysis-statement" markdown="1">

**Theorem 3.1 (Optional Stopping Theorem).**

Let $$(\xi_n)$$ be a martingale and $$\tau$$ is a stopping time with respect to same filtration. Suppose that

<ol markdown="1">

<li markdown="1">

$$\tau < \infty$$ almost surely.

</li>

<li markdown="1">

$$\xi_{\tau} \in L^1$$.

</li>

<li markdown="1">

$$E(\xi_n \mathbb{1}_{\tau > n}) \to 0$$ as $$n \to \infty$$.

</li>

</ol>

Then $$E(\xi_{\tau}) = E(\xi_1)$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By Proposition 3.2, $$(\xi_n^{\tau})$$ is a martingale, so its expectation at every fixed time is $$E(\xi_1)$$. Thus,

$$
E(\xi_1) = E(\xi_n^{\tau}) = E(\xi_n \mathbb{1}_{\{\tau \leq n\}}) + E(\xi_{\tau} \mathbb{1}_{\{\tau > n\}}).
$$

Since $$\tau < \infty$$ almost surely, the variables $$\xi_{\tau}\mathbb{1}_{\{\tau \leq n\}}$$ converges almost surely to $$\xi_{\tau}$$ as $$n \to \infty$$.

Morevoer,

$$
|\xi_{\tau}\mathbb{1}_{\{\tau \leq n\}}| \leq |\xi_{\tau}| \in L^1.
$$

The dominated convergence theorem implies that

$$
E(\xi_{\tau}\mathbb{1}_{\{\tau \leq n\}}) \to E(\xi_{\tau}) \quad \text{as } n \to \infty.
$$

The other terms tends to zero by assumption.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Example 3.7.**

For the symmetric random walk starting at 0, fix $$K \in \mathbb{N}$$ and let

$$
\tau = \min\{n : |\xi_n| = K\}.
$$

Then the expected exit time is

$$
E(\tau) = K^2.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By Exercise 3.9,

$$
\xi_n^2 - n \quad \text{is a martingale.}
$$

If it satisfies the conditions of Theorem 3.1, then

$$
E(\xi_{\tau}^2 - \tau) = E(\xi_1^2 - 1) = 0 \implies E(\tau) = E(\xi_{\tau}^2).
$$

<ol markdown="1">

<li markdown="1">

$$\tau < \infty$$ almost surely.

To prove $$P\{\tau = 0\} = 0$$, we estimate $$P\{\tau > 2Kn\}$$. Before exit, the walk is strictly between $$-K$$ and $$K$$. A block of $$2K$$ consecutive right steps therefore forces exit, and such a block has probability

$$
2^{-2K} \mathrel{=:} c
$$

independent of the past. If follows that

$$
P\{\tau > 2K(n+1)\} \leq (1-c)P\{\tau > 2Kn\}
$$

Iteration gives,

$$
P\{\tau > 2Kn\} \leq = (1-c)^n
$$

so $$\tau < \infty$$ almost surely.

</li>

<li markdown="1">

$$\xi_{\tau} \in L^1$$.

Need to show that

$$
\xi_{\tau}^{2} - \tau \in L^1.
$$

Summing the tail probabilities in blocks gives

$$
E(\tau) = \sum_{m=0}^{\infty} P\{\tau > m\} \leq 2K \sum_{n=0}^{\infty} (1-c)^n = \frac{2K}{c} < \infty.
$$

</li>

<li markdown="1">

$$E(\xi_n \mathbb{1}_{\{\tau > n\}}) \to 0$$ as $$n \to \infty$$.

On $$\{\tau > n\}$$, we have $$\vert \xi_n\vert  < K$$, and hence

$$
\begin{align*}
E(|\xi_n - n| \mathbb{1}_{\{\tau > n\}})
&\leq (K^2 + n) P\{\tau > n\} \\
&\leq (K^2 + n) (1-c)^{\lfloor \frac{n}{2K} \rfloor} \to 0 \quad \text{as } n \to \infty.
\end{align*}
$$

</li>

</ol>

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 3.12.**

Let $$\xi_n$$ be a symmetric random walk and let $$\tau = \min\{n : \vert \xi_n\vert  = K\}$$ for some $$K \in \mathbb{N}$$. Prove that

$$
\zeta_n = (-1)^n \cos(\pi(\xi_n + K)) \quad \text{is a martingale.}
$$

</div>

## 4. Martingale Inequalities and Convergence

Motivation of this chapter is, from now on, we have seen that if $$\xi \in L^1$$, then

$$
\xi_n = E(\xi | \mathcal{F}_n)
$$

is a martingale. Our next question is whether $$(\xi_n)$$ was martingale, then does

$$
\xi_n = E(\xi | \mathcal{F}_n) \quad \text{where } \xi = \lim_{n \to \infty} \xi_n
$$

hold and want to find the condition for this to hold. In this chapter, we will see some inequalities and convergence theorem for martingales.

### 4.1 Doob's Martingale Inequalities

<div class="real-analysis-statement" markdown="1">

**Proposition 4.1 (Doob's Maximal Inequality).**

Let $$(\xi_n)$$ be a nonnegative submartingale and

$$
\xi_n^* = \max_{1 \leq k \leq n} \xi_k.
$$

Then, for every $$\lambda > 0$$,

$$
\lambda P\{\xi_n^* \geq \lambda\} \leq E(\xi_n \mathbb{1}_{\{\xi_n^* \geq \lambda\}}).
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Let $$\tau$$ be the first $$k \leq n$$ such that

$$
\xi_k \geq \lambda
$$

and set $$\tau = n$$ if no such $$k$$ exists. Then $$\tau$$ is a stopping time such that

$$
\tau \leq n \quad \text{almost surely}.
$$

Since $$\xi_n$$ is a submartingale, we have

$$
\begin{align*}
E(\xi_n)
= \sum_{k=1}^{n} E(\xi_n \mathbb{1}_{\{\tau = k\}})
&\leq \sum_{k=1}^{n} E(E(\xi_n | \mathcal{F}_k) \mathbb{1}_{\{\tau = k\}}) \\
&= \sum_{k=1}^{n} E(\xi_k \mathbb{1}_{\{\tau = k\}}) = E(\xi_{n}).
\end{align*}
$$

Put $$A = \{\xi_n^* \geq \lambda\}$$. On $$A$$, we have

$$
\xi_{\tau} \geq \lambda
$$

whereas on $$A^C$$, we have $$\tau = n$$ and $$\xi_{\tau} = \xi_n$$. Therefore,

$$
\begin{align*}
E(\xi_n)
\geq E(\xi_{\tau}) &= E(\xi_{\tau} \mathbb{1}_{A}) + E(\xi_{\tau} \mathbb{1}_{A^C}) \\
&\geq E(\lambda \mathbb{1}_{A}) + E(\xi_n \mathbb{1}_{A^C}) = \lambda P(A) + E(\xi_n \mathbb{1}_{A^C}).
\end{align*}
$$

Subtracting $$E(\xi_n \mathbb{1}_{A^C})$$ from both sides yields

$$
\lambda P(A) \leq E(\xi_n) - E(\xi_n \mathbb{1}_{A^C}) = E(\xi_n \mathbb{1}_{A}).
$$

∎

</div>

{% endraw %}

<!-- prettier-ignore-end -->
