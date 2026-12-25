---
layout: post
title: "Probability Theory 21: Brownian Increments and Sample Paths"
date: 2026-12-26 02:21:00 +0900
description: "Brownian motion의 독립증분으로 마팅게일 성질을 보이고 표본경로의 변동과 미분가능성을 살펴본다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 21)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_21.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

#### 6.3.2 Increments of Brownian Motion

For $$0 \leq s < t$$, write $$V = W(t) - W(s)$$. Recall the following two properties of the increments of a Wiener process.

<ol type="i" markdown="1">

<li markdown="1">

$$V \sim N(0, t-s)$$. The distribution of $$V$$ depends only on the length $$t-s$$ of the interval. Thus, $$W$$ has <strong>stationary increments</strong>.

</li>

<li markdown="1">

For $$0 = t_0 < t_1 < \cdots < t_n$$, the increments

$$
W(t_1) - W(t_0), \ \ldots, \ W(t_n) - W(t_{n-1})
$$

are independent. In particular, the increment after time $$s$$ is independent of the information available up to time $$s$$.

</li>

</ol>

<div class="real-analysis-statement" markdown="1">

**Corollary 6.2.**

For any $$0 \leq s < t$$, the increment $$W(t) - W(s)$$ is independent of the $$\sigma$$-field

$$
\mathcal{F}_s = \sigma\{W(r) : 0 \leq r \leq s\}.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

For $$r \leq s$$, we can write $$W(r) = W(r) - W(0)$$ a.s. More generally, fix any finite collection $$0 = r_0 < r_1 < \cdots < r_m \leq s$$. By Proposition 6.3, $$V$$ is independent of the vector of increments

$$
\bigl(W(r_1) - W(r_0), \ldots, W(r_m) - W(r_{m-1})\bigr).
$$

Taking partial sums and using $$W(0)=0$$ a.s., we see that $$V$$ is independent of the entire vector $$(W(r_0),\ldots,W(r_m))$$. The events

$$
\{W(r_0) \in A_0, \ldots, W(r_m) \in A_m\}, \qquad A_i \in \mathcal{B}(\mathbb{R}),
$$

form a family closed under finite intersections and generate $$\mathcal{F}_s$$. Hence the independence extends to $$\mathcal{F}_s$$.

∎

</div>

In summary, we distinguish the following three cases.

<ol markdown="1">

<li markdown="1">

$$W(t) - W(s)$$ and $$W(\bar{t}) - W(\bar{s})$$ are independent whenever

$$
(s,t] \cap (\bar{s},\bar{t}] = \varnothing.
$$

In particular, the intervals may share an endpoint.

</li>

<li markdown="1">

$$W(t) - W(s)$$ and $$W(r)$$ are independent for $$0 \leq r \leq s < t$$.

</li>

<li markdown="1">

$$W(t)$$ and $$W(s)$$ are dependent for $$0 < s < t$$, since

$$
E(W(t)W(s)) = s \neq 0 = E(W(t))E(W(s)).
$$

</li>

</ol>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.25.**

Show that $$W(t)$$ is a martingale with respect to its natural filtration $$(\mathcal{F}_t)$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

The process is adapted by definition. By the Cauchy–Schwarz inequality,

$$
E(|W(t)|) \leq \bigl(E(W^2(t))\bigr)^{1/2} = \sqrt{t} < \infty.
$$

For $$0 \leq s < t$$, put $$V = W(t) - W(s)$$. Since $$W(s)$$ is $$\mathcal{F}_s$$-measurable and $$V$$ is independent of $$\mathcal{F}_s$$ by Corollary 6.2,

$$
\begin{align*}
E(W(t) \mid \mathcal{F}_s)
&= E(W(s) + V \mid \mathcal{F}_s) \\
&= E(W(s) \mid \mathcal{F}_s) + E(V \mid \mathcal{F}_s) \\
&= W(s) + E(V) = W(s).
\end{align*}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.26.**

Show that $$\vert W(t)\vert ^2 - t$$ is a martingale with respect to $$(\mathcal{F}_t)$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

The process is adapted and integrable, since

$$
E\bigl(\bigl|W^2(t) - t\bigr|\bigr) \leq E(W^2(t)) + t = 2t.
$$

Again, write $$V = W(t) - W(s)$$. Both $$V$$ and $$V^2$$ are independent of $$\mathcal{F}_s$$, and $$E(V) = 0$$, $$E(V^2) = t-s$$. Hence

$$
\begin{align*}
E(|W(t)|^2 - t \mid \mathcal{F}_s)
&= E(|W(s) + V|^2 - t \mid \mathcal{F}_s) \\
&= E(W^2(s) \mid \mathcal{F}_s) + 2E(W(s)V \mid \mathcal{F}_s) \\
&\qquad + E(V^2 \mid \mathcal{F}_s) - t \\
&= W^2(s) + 2W(s)E(V) + E(V^2) - t \\
&= W^2(s) + 2W(s) \cdot 0 + (t-s) - t \\
&= |W(s)|^2 - s.
\end{align*}
$$

∎

</div>

Conversely, how can we tell whether a given stochastic process is a Wiener process?

<div class="real-analysis-statement" markdown="1">

**Theorem 6.3 (Characterization by Increments).**

A stochastic process $$W(t)$$, $$t \geq 0$$, is a Wiener process if and only if the following conditions hold.

<ol type="i" markdown="1">

<li markdown="1">

$$W(0) = 0$$ a.s.

</li>

<li markdown="1">

The sample paths $$t \mapsto W(t)$$ are continuous a.s.

</li>

<li markdown="1">

$$W$$ has stationary independent increments.

</li>

<li markdown="1">

$$W(t) - W(s) \sim N(0,t-s)$$ for every $$0 \leq s < t$$.

</li>

</ol>

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

The necessity follows from the definition and Propositions 6.2 and 6.3. For the converse, we recover the transition density and then the joint distributions in the definition of the Wiener process.

<img src="/assets/img/2026-fall/probability-theory/lecture_21.png" alt="Brownian motion visiting the sets A₁, A₂ and A₃ at successive times, with the transition density marked on the last interval." width="430" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

Let $$A \in \mathcal{B}(\mathbb{R})$$ and $$A-x = \{y-x : y \in A\}$$. Given $$W(s) = x$$, the event $$W(t) \in A$$ means that the next increment lies in $$A-x$$. By independence, a version of the conditional probability is

$$
\begin{align*}
P\{W(t) \in A \mid W(s) = x\}
&= P\{W(t) - W(s) \in A-x \mid W(s) = x\} \\
&= P\{W(t) - W(s) \in A-x\} \\
&= \int_{A-x} \frac{1}{\sqrt{2\pi(t-s)}} e^{-\frac{z^2}{2(t-s)}} dz \\
&= \int_A \frac{1}{\sqrt{2\pi(t-s)}} e^{-\frac{(y-x)^2}{2(t-s)}} dy \\
&= \int_A p(t-s,x,y) \, dy,
\end{align*}
$$

where we put $$y = z+x$$. This is the transition density of the Wiener process.

The same argument applies when all the previous observations are given, since each new increment is independent of all the preceding increments. Thus, for $$0 = t_0 < t_1 < \cdots < t_n$$, $$x_0 = 0$$ and $$A_i \in \mathcal{B}(\mathbb{R})$$,

$$
\begin{align*}
&P\{W(t_1) \in A_1, \ldots, W(t_n) \in A_n\} \\
&\qquad = \int_{A_1} \cdots \int_{A_n}
\prod_{i=1}^n p(t_i-t_{i-1},x_{i-1},x_i) \, dx_n \cdots dx_1.
\end{align*}
$$

This gives the remaining condition in the definition.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem 6.4 (Lévy's Martingale Characterization).**

Let $$W(t)$$, $$t \geq 0$$, be a stochastic process and let

$$
\mathcal{F}_t = \sigma\{W(s) : 0 \leq s \leq t\}
$$

be its natural filtration. Then $$W$$ is a Wiener process if and only if

<ol type="i" markdown="1">

<li markdown="1">

$$W(0) = 0$$ a.s.,

</li>

<li markdown="1">

the sample paths of $$W$$ are continuous a.s.,

</li>

<li markdown="1">

$$W(t)$$ is a martingale with respect to $$(\mathcal{F}_t)$$,

</li>

<li markdown="1">

$$\vert W(t)\vert ^2 - t$$ is a martingale with respect to $$(\mathcal{F}_t)$$.

</li>

</ol>

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Exercises 6.25 and 6.26 give the martingale properties of a Wiener process. Conversely, suppose that (i)–(iv) hold. We want to recover the distribution of $$W(t)-W(s)$$ and its independence of $$\mathcal{F}_s$$.

<strong>Step 1. Conditional moments.</strong>
For $$0 \leq s < t$$, (iii) gives

$$
E(W(t) - W(s) \mid \mathcal{F}_s) = 0.
$$

From (iv), $$E(W^2(t) \mid \mathcal{F}_s) = W^2(s) + t-s$$. Consequently,

$$
\begin{align*}
E((W(t)-W(s))^2 \mid \mathcal{F}_s)
&= E(W^2(t) \mid \mathcal{F}_s) - 2W(s)E(W(t) \mid \mathcal{F}_s) + W^2(s) \\
&= t-s.
\end{align*}
$$

<strong>Step 2. An exponential martingale.</strong>
For each $$\lambda \in \mathbb{R}$$, we claim that

$$
M(t) = \exp\left(i\lambda W(t) + \frac{\lambda^2 t}{2}\right)
$$

is a martingale. The positive term $$\lambda^2 t/2$$ compensates for the second-order term in the expansion of $$e^{i\lambda W(t)}$$.

To see this, divide $$[s,t]$$ into $$n=2^m$$ equal parts of length $$h=(t-s)/n$$. Put $$u_j=s+jh$$, $$D_j=W(u_{j+1})-W(u_j)$$ and $$a=\lambda^2/2$$. Taylor's formula gives

$$
e^{i\lambda x}=1+i\lambda x-ax^2+R(x),
\qquad |R(x)|\leq C_\lambda x^2\min\{|x|,1\}.
$$

Since $$M(u_{j+1})=M(u_j)e^{ah}e^{i\lambda D_j}$$, Step 1 yields

$$
E(M(u_{j+1})-M(u_j)\mid\mathcal{F}_{u_j})
= M(u_j)\bigl(e^{ah}(1-ah)-1+e^{ah}E(R(D_j)\mid\mathcal{F}_{u_j})\bigr).
$$

Here $$e^{ah}(1-ah)-1=O(h^2)$$. It remains to show that the remainders tend to zero when summed over the partition.

Let $$B_n=\max_{j<n}\vert D_j\vert$$. By continuity, $$B_n\to 0$$ a.s. Also, Doob's maximal $$L^2$$ inequality (Theorem 4.1) applied to $$\vert W(u_j)\vert$$ gives

$$
E\left(\max_{0\leq j\leq n}|W(u_j)|^2\right)\leq 4E(W^2(t))=4t.
$$

The dyadic grids are nested, so the maxima increase to $$\sup_{s\leq r\leq t}\vert W(r)\vert ^2$$ a.s. By monotone convergence this supremum is integrable. Since $$B_n^2$$ is bounded by four times this supremum, $$E(B_n^2)\to 0$$ by dominated convergence.

Fix $$0<\varepsilon<1$$. For $$\vert D_j\vert \leq\varepsilon$$, the sum of the expected absolute remainders is at most <span class="d-inline-block mw-100 overflow-auto align-middle">$$C_\lambda\varepsilon\sum_j E(D_j^2)=C_\lambda\varepsilon(t-s)$$</span>. For the other increments, let $$J$$ be the first index with $$\vert D_J\vert >\varepsilon$$, taking $$J=n$$ if there is none. The first such increment contributes at most $$B_n^2$$ to the sum of squares. For each later increment, $$\{J<j\}\in\mathcal{F}_{u_j}$$, so Step 1 gives

$$
\begin{align*}
E\left(\sum_{j=0}^{n-1}D_j^2\mathbb{1}_{\{|D_j|>\varepsilon\}}\right)
&\leq E(B_n^2)+\sum_{j=0}^{n-1} E(D_j^2\mathbb{1}_{\{J<j\}}) \\
&= E(B_n^2)+h\sum_{j=0}^{n-1} P(J<j) \\
&\leq E(B_n^2)+(t-s)P(B_n>\varepsilon)\longrightarrow 0.
\end{align*}
$$

Letting $$\varepsilon\downarrow 0$$ now gives $$\sum_j E(\vert R(D_j)\vert )\to 0$$. Since $$\vert M(u_j)\vert \leq e^{at}$$, summing the conditional expectations and using the tower property gives

$$
E\bigl(\bigl|E(M(t)-M(s)\mid\mathcal{F}_s)\bigr|\bigr)
\leq C_{\lambda,t}\left(nh^2+\sum_{j=0}^{n-1}E(|R(D_j)|)\right)\longrightarrow 0.
$$

The left-hand side is independent of $$n$$. Thus $$E(M(t)\mid\mathcal{F}_s)=M(s)$$ a.s.

<strong>Step 3. Conditional characteristic function.</strong>
Dividing the martingale identity by $$M(s)$$, we obtain

$$
\begin{align*}
E\left(e^{i\lambda(W(t)-W(s))}\mid\mathcal{F}_s\right)
&= e^{-i\lambda W(s)-\lambda^2t/2} E(M(t)\mid\mathcal{F}_s) \\
&= e^{-\lambda^2(t-s)/2}.
\end{align*}
$$

This is the characteristic function of $$N(0,t-s)$$. For every $$A\in\mathcal{F}_s$$, multiplying by $$\mathbb{1}_A$$ and taking expectations gives

$$
E\left(\mathbb{1}_A e^{i\lambda(W(t)-W(s))}\right)
= P(A)e^{-\lambda^2(t-s)/2}.
$$

By uniqueness of characteristic functions, the increment has distribution $$N(0,t-s)$$ and is independent of $$\mathcal{F}_s$$. Applying this successively to the increments gives their joint independence. Theorem 6.3 completes the proof.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.28 (Brownian Scaling).**

Let $$c>0$$. Show that

$$
V_c(t) = \frac{1}{c} W(c^2t)
$$

is a Wiener process if $$W$$ is a Wiener process.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

We use Theorem 6.4. Clearly $$V_c(0)=0$$ a.s., and the sample paths of $$V_c$$ are continuous a.s. Which filtration should we use? The natural filtration of $$V_c$$ is

$$
\begin{align*}
\mathcal{G}_t
&= \sigma\{V_c(s) : 0 \leq s \leq t\} \\
&= \sigma\left\{\frac{1}{c} W(c^2s) : 0 \leq s \leq t\right\} \\
&= \sigma\{W(u) : 0 \leq u \leq c^2t\} = \mathcal{F}_{c^2t},
\end{align*}
$$

where $$u=c^2s$$. Multiplication by a nonzero constant does not change the generated $$\sigma$$-field.

For (iii), since $$c^2s<c^2t$$ whenever $$s<t$$,

$$
\begin{align*}
E(V_c(t)\mid\mathcal{G}_s)
&= E\left(\frac{1}{c} W(c^2t) \,\middle|\, \mathcal{F}_{c^2s}\right) \\
&= \frac{1}{c} E(W(c^2t)\mid\mathcal{F}_{c^2s}) \\
&= \frac{1}{c} W(c^2s) = V_c(s).
\end{align*}
$$

For (iv), factor out $$1/c^2$$ to obtain

$$
\begin{align*}
E(V_c^2(t)-t\mid\mathcal{G}_s)
&= \frac{1}{c^2} E(W^2(c^2t)-c^2t\mid\mathcal{F}_{c^2s}) \\
&= \frac{1}{c^2} (W^2(c^2s)-c^2s) = V_c^2(s)-s.
\end{align*}
$$

Thus $$V_c$$ is a Wiener process. In particular, for $$t>0$$ its density is

$$
p(t,0,x) = \frac{1}{\sqrt{2\pi t}}e^{-\frac{x^2}{2t}}.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Remark.**

More generally, if $$X_t$$ is a martingale with respect to $$(\mathcal{F}_t)$$, then $$bX_{at}$$ is a martingale with respect to $$(\mathcal{F}_{at})$$ for constants $$a>0$$ and $$b\in\mathbb{R}$$.

</div>

#### 6.3.3 Sample Paths

Fix $$T>0$$. Divide $$[0,T]$$ into $$n$$ equal parts,

$$
0=t_0^n<t_1^n<\cdots<t_n^n=T, \qquad
t_i^n=\frac{iT}{n}=ih, \qquad h=\frac{T}{n}.
$$

Denote the corresponding increments by

$$
\Delta_i^n W = W(t_{i+1}^n)-W(t_i^n), \qquad i=0,\ldots,n-1.
$$

<div class="real-analysis-statement" markdown="1">

**Exercise 6.29 ($$L^2$$-Convergence of Squared Increments).**

Show that

$$
\sum_{i=0}^{n-1}(\Delta_i^n W)^2 \longrightarrow T
\quad \text{in } L^2 \quad \text{as } n\to\infty.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By the definition of $$L^2$$-convergence, we need to show that

$$
I_n := E\left[\left(\sum_{i=0}^{n-1}(\Delta_i^n W)^2-T\right)^2\right]
\longrightarrow 0.
$$

Since $$T=nh$$ and $$\Delta_i^n W\sim N(0,h)$$, we can subtract the expectation of each squared increment separately. Put $$Z_i=(\Delta_i^n W)^2-h$$. Then

$$
\sum_{i=0}^{n-1}(\Delta_i^n W)^2-nh
= \sum_{i=0}^{n-1}\bigl((\Delta_i^n W)^2-h\bigr)
= \sum_{i=0}^{n-1} Z_i.
$$

Expanding the square, we have

$$
I_n = E\left[\left(\sum_{i=0}^{n-1} Z_i\right)^2\right]
= \sum_{i=0}^{n-1} E(Z_i^2) + 2\sum_{0\leq i<j\leq n-1} E(Z_i Z_j).
$$

For $$i\neq j$$, independence of the increments gives

$$
\begin{align*}
E(Z_i Z_j)
&= E(Z_i)E(Z_j) \\
&= \bigl(E((\Delta_i^n W)^2)-h\bigr)
\bigl(E((\Delta_j^n W)^2)-h\bigr) = 0.
\end{align*}
$$

By Exercise 6.23, the fourth moment of a $$N(0,h)$$ random variable is $$3h^2$$. Hence

$$
\begin{align*}
E(Z_i^2)
&= E\left[\bigl((\Delta_i^n W)^2-h\bigr)^2\right] \\
&= E((\Delta_i^n W)^4)-2hE((\Delta_i^n W)^2)+h^2 \\
&= 3h^2-2h\cdot h+h^2 = 2h^2.
\end{align*}
$$

It follows that

$$
I_n = 2h^2 n = 2\left(\frac{T}{n}\right)^2 n
= \frac{2T^2}{n} \longrightarrow 0.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Definition 6.11 (Variation).**

Let $$\pi=(t_0,\ldots,t_n)$$ be a partition of $$[0,T]$$, where $$0=t_0<t_1<\cdots<t_n=T$$. Write

$$
\Delta\pi = \max_{0\leq i\leq n-1}|t_{i+1}-t_i|.
$$

The <strong>variation</strong> of a function $$f:[0,T]\to\mathbb{R}$$ is defined by

$$
V_{[0,T]}(f) = \limsup_{\Delta\pi\to 0}
\sum_{i=0}^{n-1}|f(t_{i+1})-f(t_i)|.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Remark.**

To make the meaning of the limit superior precise, we may write

$$
V_{[0,T]}(f)
= \lim_{\delta\downarrow 0}\
\sup_{\pi:\,\Delta\pi<\delta}
\sum_{i=0}^{n-1}|f(t_{i+1})-f(t_i)|.
$$

Here we take the supremum over all partitions of mesh less than $$\delta$$. To prove that the variation is infinite, it suffices to find one sequence of partitions for which the mesh tends to zero and the sum tends to infinity.

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem 6.5.**

The sample paths of a Wiener process have infinite variation on $$[0,T]$$ a.s. for every $$T>0$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Consider the equal partitions $$\pi_n=(t_0^n,\ldots,t_n^n)$$ used in Exercise 6.29. Compare the sum of squared increments with the sum of absolute increments:

$$
\sum_{i=0}^{n-1} |\Delta_i^n W|^2
\leq \left(\max_{0\leq i\leq n-1}|\Delta_i^n W|\right)
\sum_{i=0}^{n-1} |\Delta_i^n W|.
$$

Almost every path is continuous on the compact interval $$[0,T]$$, hence uniformly continuous. As $$\Delta\pi_n=T/n\to 0$$,

$$
\max_{0\leq i\leq n-1}|\Delta_i^n W| \longrightarrow 0 \quad \text{a.s.}
$$

On the other hand, Exercise 6.29 gives convergence of the left-hand side to $$T$$ in $$L^2$$. Every sequence converging in $$L^2$$ has a subsequence converging a.s. to the same limit. Thus, for some $$n_k\to\infty$$,

$$
\sum_{i=0}^{n_k-1}|\Delta_i^{n_k} W|^2 \longrightarrow T \quad \text{a.s.}
$$

On the event where both limits hold, the left-hand side of the inequality is eventually at least $$T/2>0$$, while the first factor on the right tends to zero. Therefore,

$$
\sum_{i=0}^{n_k-1}|\Delta_i^{n_k} W|
\geq \frac{T/2}{\max_{0\leq i<n_k}|\Delta_i^{n_k} W|}
\longrightarrow \infty.
$$

Since $$\Delta\pi_{n_k}\to 0$$, the variation is infinite a.s.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Remark.**

What does this tell us about the integral

$$
\int_0^T f(t)\,dW(t)?
$$

Recall the criterion for Riemann integrability of a bounded function $$f$$. For $$I_i=[t_i,t_{i+1}]$$, the difference between the upper and lower sums is

$$
\sum_i \left(\sup_{u\in I_i} f(u)-\inf_{u\in I_i} f(u)\right)|I_i|.
$$

For a Riemann integrable function this tends to zero as $$\Delta\pi\to 0$$. If $$f$$ is continuous, the largest oscillation tends to zero and $$\sum_i \vert I_i\vert =T$$.

Now replace $$\vert I_i\vert$$ by $$\vert W(t_{i+1})-W(t_i)\vert$$ in the estimate for the difference between two choices of sample points. By Theorem 6.5 the sum of these absolute increments is unbounded as we vary the partition. Thus the usual bounded variation argument for the Riemann–Stieltjes integral cannot justify a pathwise integral for general continuous $$f$$.

A function of finite variation is differentiable almost everywhere with respect to time. What can we say when the variation is infinite? This alone does not settle differentiability. Let us first examine the difference quotient at $$t=0$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.30.**

Show that the Wiener process $$W$$ is a.s. non-differentiable at $$t=0$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Since $$W(0)=0$$ a.s., the right difference quotient at $$0$$ is $$W(t)/t$$ for $$t>0$$. Fix $$M>0$$. For each $$c>0$$, put

$$
A_c(M)=\left\{\omega:\frac{|W(t,\omega)|}{t}>cM
\text{ for some } 0<t\leq \frac{1}{c^2}\right\},
\qquad I_c=P(A_c(M)).
$$

We work with continuous paths, discarding a null set if necessary. By continuity for $$t>0$$, the strict inequality holds at some such $$t$$ if and only if it holds at some rational time in the same interval. Thus we can express the event as a countable union of measurable events.

The point of choosing the interval $$(0,1/c^2]$$ is that the change of variables $$u=c^2t$$ takes it to $$(0,1]$$. By Exercise 6.28, $$V_c(t)=W(c^2t)/c$$ is also a Wiener process. Consequently,

$$
\begin{align*}
I_c
&= P\left\{\frac{|V_c(t)|}{t}>cM
\text{ for some }0<t\leq \frac{1}{c^2}\right\} \\
&= P\left\{\frac{|W(c^2t)|}{c^2t}>M
\text{ for some }0<t\leq \frac{1}{c^2}\right\} \\
&= P\left\{\frac{|W(u)|}{u}>M
\text{ for some }0<u\leq 1\right\} =: \delta_M.
\end{align*}
$$

Thus $$I_c$$ has the same value for every $$c>0$$.

<strong>(i) Take $$0<c<1$$.</strong>
Since $$1\in(0,1/c^2]$$, we may take $$t=1$$. Hence

$$
\{|W(1)|>cM\}\subseteq A_c(M), \qquad
\delta_M\geq P\{|W(1)|>cM\}.
$$

As $$c\downarrow 0$$, the right-hand side tends to $$P\{\vert W(1)\vert >0\}=1$$, since $$W(1)\sim N(0,1)$$. Thus $$\delta_M=1$$.

<strong>(ii) Take $$c=n$$, $$n=1,2,\ldots$$.</strong>
We have $$P(A_n(M))=1$$ for every $$n$$, so

$$
P\left(\bigcap_{n=1}^{\infty} A_n(M)\right)=1.
$$

For each $$\omega$$ in this intersection, choose $$t_n=t_n(\omega)$$ such that

$$
0<t_n\leq \frac{1}{n^2}, \qquad
\frac{|W(t_n,\omega)|}{t_n}>nM.
$$

Then $$t_n\to 0$$ and the absolute difference quotients tend to infinity. Thus the right derivative at $$0$$ cannot exist as a finite number. If $$A$$ denotes the event that the path is non-differentiable at $$0$$, we have

$$
1=P\left(\bigcap_{n=1}^{\infty} A_n(M)\right)\leq P(A)\leq 1.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.31.**

For fixed $$t\geq 0$$, show that $$W$$ is a.s. non-differentiable at $$t$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Fix $$t\geq 0$$ and put

$$
V_t(s)=W(s+t)-W(t), \qquad s\geq 0.
$$

As in Exercise 6.27, $$V_t$$ starts at zero and has continuous paths a.s. For $$0\leq r<s$$,

$$
V_t(s)-V_t(r)=W(t+s)-W(t+r)\sim N(0,s-r).
$$

Disjoint intervals remain disjoint under translation by $$t$$, so the increments are independent. By Theorem 6.3, $$V_t$$ is a Wiener process. Applying Exercise 6.30 to $$V_t$$ at $$0$$, we see that

$$
\frac{V_t(s)-V_t(0)}{s}
=\frac{W(t+s)-W(t)}{s}
$$

has no finite limit as $$s\downarrow 0$$ a.s. This proves the assertion.

∎

</div>

Let $$D_t$$ be the event that the path is non-differentiable at $$t$$. Exercise 6.31 gives $$P(D_t)=1$$ for each fixed $$t$$. Can we take the intersection as in Exercise 6.30? The set of times $$t\geq 0$$ is uncountable, so that argument does not apply. The following theorem gives a single event of probability one on which the assertion holds at every time.

<div class="real-analysis-statement" markdown="1">

**Theorem 6.6.**

With probability one, the sample path $$t\mapsto W(t)$$ is nowhere differentiable on $$[0,\infty)$$.

</div>

{% endraw %}

<!-- prettier-ignore-end -->
