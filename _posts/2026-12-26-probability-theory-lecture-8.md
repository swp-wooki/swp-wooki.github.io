---
layout: post
title: "Probability Theory 8: Stopping Times and Stopped Martingales"
date: 2026-12-26 02:08:00 +0900
description: "정지시간의 두 가지 정의가 동치임을 보이고, 게임에서 멈추는 시점이 기댓값에 어떤 영향을 주는지 살펴본다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 8)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_8.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

### 3.5 Stopping Times

<div class="real-analysis-statement" markdown="1">

**Definition.**

A map $$\tau : \Omega \to \{1, 2, \cdots\} \cup \{\infty\}$$ is a <strong>stopping time</strong><sup id="note-ref-1"><a href="#note-1" aria-label="Footnote 1">1</a></sup> with respect to a filtration $$(\mathcal{F}_n)$$ if $$\{\tau = n\} \in \mathcal{F}_n$$ for all $$n \geq 1$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 3.8.**

For a map

$$
\tau : \Omega \to \{1, 2, \cdots\} \cup \{\infty\},
$$

show that the following conditions are equivalent:

<ol markdown="1">

<li markdown="1">

$$\{\tau \leq n\} \in \mathcal{F}_n$$ for all $$n \geq 1$$

</li>

<li markdown="1">

$$\{\tau = n\} \in \mathcal{F}_n$$ for all $$n \geq 1$$

</li>

</ol>

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

<ol markdown="1">

<li style="list-style: none;" markdown="1">

<strong>$$(1) \Rightarrow (2)$$</strong>  Since $$\mathcal{F}_k \subset \mathcal{F}_n$$ for $$k \leq n$$,

$$
\{\tau \leq n\} = \bigcup_{k=1}^{n} \{\tau = k\} \in \mathcal{F}_n
$$

and

$$
\{\tau \leq n-1\} \in \mathcal{F}_{n-1} \subset \mathcal{F}_n
$$

so that

$$
\{\tau = n\} = \{\tau \leq n\} \setminus \{\tau \leq n-1\} \in \mathcal{F}_n.
$$

</li>

<li style="list-style: none;" markdown="1">

<strong>$$(2) \Rightarrow (1)$$</strong>  Since

$$
\{\tau = k\} \in \mathcal{F}_k \subset \mathcal{F}_n
$$

for each $$k = 1, \ldots, n$$, therefore

$$
\{\tau \leq n\} = \{\tau  = 1\} \cup \cdots \cup \{\tau = n\} \in \mathcal{F}_n.
$$

</li>

</ol>

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Example 3.5.**

Start with USD 5, and win or lose USD 1 on each fair coin toss. Let $$\xi_n$$ be the amount you have after $$n$$ tosses. If you decide to play until you have USD 10 or USD 0, then you stop the game at time

$$
\tau = \min\{n : \xi_n \in \{0, 10\}\}.
$$

Since

$$
\{\tau  = n\} = \{0 < \xi_1 < 10\} \cap \cdots \cap \{0 < \xi_{n-1} < 10\} \cap \{\xi_n \in \{0, 10\}\} \in \mathcal{F}_n,
$$

$$\tau$$ is a stopping time.

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 3.9.**

Let $$(\xi_n)$$ be adapted to $$(\mathcal{F}_n)$$ and let $$B \in mathcal{B}(\mathbb{R})$$ be Borel. Show that the first entry time

$$
\tau = \min\{n : \xi_n \in B\}
$$

is a hitting time, with the convention that $$\min \emptyset = \infty$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

We have

$$
\{\tau = n\} = \left(\bigcup_{k=1}^{n-1} (\xi_k \notin B)\right) \cap \{\xi_n \in B\}
$$

By adaptedness,

$$
\{\xi_k \in B\} \in \mathcal{F}_k \subset \mathcal{F}_n \quad \text{for all } k \leq n
$$

Thus $$\{\tau = n\} \in \mathcal{F}_n$$ and $$\tau$$ is a stopping time.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 3.10.**

If $$\{\xi_n\}$$ is adapted to $$\{\mathcal{F}_n\}$$ and $$\tau$$ is a stopping time for this filtration, show that $$\{\xi_{n}^{\tau}\}$$ is adapted to $$\{\mathcal{F}_n\}$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

We write time n:

$$
\xi_{\tau \wedge n} = \sum_{k = 1}^{n-1} \xi_{k} \mathbb{1}_{\{\tau = k\}} + \xi_n \mathbb{1}_{\{\tau \geq n\}}.
$$

For $$k < n$$, both $$\xi_k$$ and $$\mathbb{1}_{\tau = k}$$ are $$\mathcal{F}_k$$-measurable, hence $$\mathcal{F}_n$$-measurable. Also,

$$
\{\tau \geq n\} = \{\tau \leq n-1\}^C
$$

belongs to $$\mathcal{F}_n$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Proposition 3.2.**

Let $$\tau$$ be a stopping time with respect to a filtration $$(\mathcal{F}_n)$$. If $$\{\xi_n\}$$ is a martingale, then $$\{\xi_n^{\tau}\}$$ is a martingale with the same filtration.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

For $$k \geq 2$$, set $$\alpha_k = \mathbb{1}_{\{\tau \geq k\}}$$. Then

$$
\xi_n^{\tau} = \xi_1 + \sum_{k=2}^{n} \alpha_k (\xi_k - \xi_{k-1}).
$$

By Proposition 3.1, it is enough to show that $$\alpha_k$$ is previsible, that is, $$\alpha_k \in \mathcal{F}_{k-1}$$. However, by Exercise 3.8, we have

$$
\{\tau \geq k\} = \{ \tau \leq k - 1\}^C \in \mathcal{F}_{k-1}.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Example 3.6 (Doubling strategy).**

Let $$(\eta_n)$$ be independent fair tosses with values 1 or -1, and let

$$
\mathcal{F}_n = \sigma(\eta_1, \ldots, \eta_n).
$$

Set

$$
\zeta_0 = 0 \quad \text{and} \quad \zeta_n = \sum_{k=1}^{n} 2^{k-1}\eta_k.
$$

Since each

$$
\alpha_k = 2^{k-1} \quad \text{is bounded}
$$

and $$\mathcal{F}_{k-1}$$-measurable, Proposition 3.1 implies that $$\{\zeta_n\}$$ is a martingale. Let $$\tau$$ be the first winning time:

$$
\tau = \min\{n : \eta_n = 1\}.
$$

By Proposition 3.2, $$\{\zeta_n^{\tau}\}$$ is a martingale. Hence

$$
E(\zeta_n) = 0 = E(\zeta_n^{\tau}) \quad \text{for all } n \geq 1.
$$

However,

$$
P\{\tau > n\} = 2^{-n}
$$

so $$\tau < \infty$$ almost surely. At the first win, the winnings cover all previous losses, and leave a profit of 1. That is,

$$
\zeta_{\tau} = \sum_{k=1}^{\tau-1} (-2^{k-1}) + 2^{\tau-1} = 1 \quad \text{almost surely}.
$$

Thus $$E(\zeta_{\tau}) = 1$$, although

$$
E(\zeta_n^{\tau}) = 0 \quad \text{for all } n \geq 1.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 3.11.**

Show that $$E(\zeta_{\tau - 1}) = -\infty$$.

</div>

## Footnotes

<ol markdown="1">

<li id="note-1" markdown="1">

In context, it is also called a <strong>hitting time</strong> or <strong>stopping rule</strong>.

<a href="#note-ref-1" aria-label="Back to reference 1">↩</a>

</li>

</ol>

{% endraw %}

<!-- prettier-ignore-end -->
