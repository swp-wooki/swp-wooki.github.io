---
layout: post
title: "Probability Theory 23: Properties of the Itô Integral and Itô’s Formula"
date: 2026-12-26 02:23:00 +0900
description: "확률적분의 계산 예제와 마팅게일 성질을 살펴보고 확률미분과 Itô 공식을 정리한다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 23)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_23.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

<div class="real-analysis-statement" markdown="1">

**Theorem 7.1.**

Let $$f$$ be an adapted process with continuous path almost surely. Then, the following hold:

<ol markdown="1">

<li markdown="1">

If $$E \int_0^{\infty} \vert f(t)\vert ^2 dt < \infty$$, then $$f \in M^2$$.

</li>

<li markdown="1">

If $$E \int_0^T \vert f(t)\vert ^2 dt < \infty$$, then $$f \in M^2$$.

</li>

</ol>

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.6.**

$$W \in M_T^2$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

The Brownian motion is adapted and contunuous. By Tonelli and Exercise 6.19,

$$
\begin{align*}
E \int_0^T |W(t)|^2 dt
&= \int_0^T E(|W(t)|^2) dt \\
&= \int_0^T t dt \\
&= \frac{T^2}{2} < \infty.
\end{align*}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.7.**

$$W^2 \in M_T^2$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By Tonelli and Exercise 6.23,

$$
\begin{align*}
E \int_0^T |W(t)|^4 dt
&= \int_0^T E(|W(t)|^4) dt \\
&= \int_0^T 3t^2 dt \\
&= T^3 < \infty.
\end{align*}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

A process $$f$$ is <strong>progressibly measurable</strong> if for every $$t \ge 0$$,

$$
(s, \omega) \mapsto f(s, \omega) \quad \text{on } [0, t] \times \Omega
$$

is $$\mathcal{B}([0, t])\otimes \mathcal{F}_t$$-measurable.<sup id="note-ref-1"><a href="#note-1" aria-label="Footnote 1">1</a></sup>

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem 7.2.**

Up to equality, $$dtdp$$-almost everywhere, $$M^2$$ consists of progressibly measurable processes with

$$
E \int_0^{\infty} |f(t)|^2 dt < \infty
$$

and same holds for $$M_T^2$$.

</div>

### 7.2 Examples

<div class="real-analysis-statement" markdown="1">

**Exercise 7.8.**

$$
\int_{0}^{T} W(t)dW(t) = \frac{1}{2} (W(T)^2 - T)
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

For $$t_j = \frac{jT}{n}$$, put

$$
f_n(t) = W(t_j) \quad \text{on } [t_j, t_{j+1}].
$$

These are adapted step processes, approximate $$W(t)$$ in $$M_T^2$$ since

$$
\begin{align*}
E \int_0^T |f_n(t) - W(t)|^2 dt
&= \sum_j \int_{t_j}^{t_{j+1}} E(|W(t_j) - W(t)|^2) dt \\
&= \sum_j \int_{t_j}^{t_{j+1}} (t_j - t) dt = \frac{T^2}{2n} \to 0.
\end{align*}
$$

By definition, $$\int_0^T WdW$$ is the $$L^2$$-limit of $$\sum_j W(t_j) \Delta_j W$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.9.**

$$
\int_0^T t \, dW(t) = TW(T) - \int_0^T W(t) dt
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

For $$t_j = \frac{jT}{n}$$, the step approximation

$$
f_n(t) = t_j \quad \text{on } [t_j, t_{j+1})
$$

satisfies

$$
\int_0^T |f_n(t) - t|^2 dt = \frac{T^2}{3n^2} \to 0.
$$

Summation by parts gives

$$
\sum_j t_j (W(t_{j+1}) - W(t_j)) = TW(T) - \sum_j W(t_j) (t_{j+1} - t_j).
$$

For the left-hand side,

$$
\sum_j t_j (W(t_{j+1}) - W(t_j)) \to \int_0^T t \, dW(t) \quad \text{in } L^2.
$$

By path continuity of $$W$$, the Riemann sum on the right-hand side can be computed as

$$
TW(T) - \sum_j W(t_j) (t_{j+1} - t_j) \to \int_{0}^{T} W(t) dt \quad \text{a.s.}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.10.**

$$
\int_0^T W^2 dW(t) = \frac{1}{3} W(T)^3 - \int_0^T W(t) dt
$$

</div>

### 7.3 Properties of the Stochastic Integral

<div class="real-analysis-statement" markdown="1">

**Theorem 7.3.**

Let $$f, g \in M_T^2$$, $$\alpha, \beta \in \mathbb{R}$$, and $$0 \le s \le t \le T$$. Then,

<ol markdown="1">

<li markdown="1">

(Linearity)

$$
I_t(\alpha f + \beta g) = \alpha I_t(f) + \beta I_t(g)
$$

</li>

<li markdown="1">

(Isometry)

$$
E(|I_t(f)|^2) = E\left(\int_0^t |f(r)|^2 dr\right)
$$

</li>

<li markdown="1">

(Martingale property)

$$
E[I_t(f) | \mathcal{F}_s] = I_s(f)
$$

</li>

</ol>

</div>

<div class="real-analysis-statement" markdown="1">

**Lemma 7.1.**

Conditional expectation is a contraction in $$L^2$$: for any $$\xi, \eta \in L^2$$ and any $$\mathcal{G} \in \mathcal{F}$$,

$$
|| E(\xi \mid \mathcal{G}) - E(\eta \mid \mathcal{G}) ||_2
\le || \xi - \eta ||_2.
$$

Thus,

$$
\xi_n \to \xi \quad \text{in } L^2
$$

implies

$$
E(\xi_n \mid \mathcal{G}) \to E(\xi \mid \mathcal{G}) \quad \text{in } L^2.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Conditional Jensen gives

$$
|E(\xi - \eta \mid \mathcal{G})|^2 \leq E(|\xi - \eta|^2 \mid \mathcal{G}.)
$$

Taking expectation proves the contraction.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

Processes $$\xi(t)$$ and $$\zeta(t)$$ are <strong>modifications</strong> (or, <strong>versions</strong>) of one another if

$$
P\{\xi(t) = \zeta(t)\} = 1
$$

for each fixed $$t$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem 7.4.**

If $$f \in M_T^2$$ for every $$T > 0$$, then

$$
t \mapsto I_t (f)
$$

has an adapted modification with almost surely continuous path. It is unique up to equality almost surely.

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.11.**

Show

$$
\xi(t) = \int_0^t W(s) dW(s)
$$

belongs to $$M_T^2$$ for every $$T > 0$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By Theorem 7.4, $$\xi$$ is adapted and continuous. The isometry and Tonelli give

$$
\begin{align*}
E(|\xi(t)|^2)
&= E \int_{0}^{t} |W(s)|^2 ds \\
&= \int_{0}^{t} s \, ds = \frac{t^2}{2}.
\end{align*}
$$

Thus,

$$
E \int_0^T |\xi(t)|^2 dt
= \int_0^T E(|\xi(t)|^2) dt
= \int_0^T \frac{t^2}{2} dt
= \frac{T^3}{6} < \infty.
$$

∎

</div>

### 7.4 Stochastic Differential and Ito Formula

We denote by $$\mathcal{L}_T^1$$ the class of processes $$a(t)$$ adapted to $$\mathcal{F}_t$$ such that

$$
\int_{0}^{T} |a(t)|^2 dt < \infty \quad \text{a.s.}
$$

<div class="real-analysis-statement" markdown="1">

**Definition.**

An <strong>Ito process</strong> has continuous paths almost surely and a representation

$$
\xi(T) = \xi(0) + \int_0^T a(t) dt + \int_0^T b(t) dW(t)
$$

where $$a \in \mathcal{L}_T^1$$ and $$b \in M_T^2$$ for every $$T > 0$$. We write

$$
d\xi(t) = a(t) dt + b(t) dW(t).
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Example 7.1.**

Since

$$
W(T) = \int_0^T 1 dW(t),
$$

Brownian motion is an Ito process with drift $$a(t) = 0$$ and stochastic coefficient $$b(t) = 1$$

</div>

<div class="real-analysis-statement" markdown="1">

**Example 7.2.**

If $$a \in \mathcal{L}_T^1$$ for any $$T \geq 0$$, the process

$$
\xi(T) = \xi(0) + \int_0^T a(t) dt
$$

is an Ito process.

</div>

<div class="real-analysis-statement" markdown="1">

**Example 7.3.**

By Exercise 7.8, the process $$W^2$$ has representation

$$
W^2(T) = T + 2 \int_0^T W(t) dW(t).
$$

Equivalently,

$$
d(W^2(t)) = 1 dt + 2 W(t) dW(t).
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.12.**

Show that

$$
d(W^3(t)) = 3 W(t) dt + 3 W^2(t) dW(t)
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

We have from Exercise 7.10,

$$
W^3(T) = 3 \int_0^T W(t) dt + 3 \int_0^T W^2(t) dW(t).
$$

<ol markdown="1">

<li markdown="1">

Continuity follows from understanding $$W^3(t)$$ as composition of two continuous functions $$W(t)$$ and $$x^3$$.

</li>

<li markdown="1">

The drift term $$W(t)$$ is pathwise integrable by almost sure continuity of $$W(t)$$.

</li>

<li markdown="1">

$$W^2 \in M_T^2$$ by Exercise 7.7.

</li>

</ol>

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.13.**

Show that

$$
d(t \, W(t)) = W(t) dt + t dW(t).
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem (Simplified Version of Ito Formula).**

Let $$F, F_t', F_x', F_{xx}''$$ be continuous on $$[0, \infty] \times \mathbb{R}$$, and suppose that $$F_x'(t, W(t)) \in M_T^2$$ for every $$T > 0$$. Then,

$$
d(F(t, W(t))) = (F_t'(t, W(t)) + \frac{1}{2} F_{xx}''(t, W(t)))dt + F_x'(t, W(t)) dW(t)
$$

that is,

$$
F(T, W(T)) - F(0, W(0)) = \int_0^T (F_t' + \frac{1}{2} F_{xx}'') dt + \int_0^T F_x'dW(t) \quad \text{a.s.}
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Idea of proof.**

Consider a partition $$t_i = \frac{iT}{n}$$ and write

$$
W_i = W(t_i), \quad \Delta_i W = W_{i+1} - W_i, \quad \Delta_i t = t_{i+1} - t_i.
$$

By Taylor expansion, there exsits $$\tilde{t_i}, \tilde{W_i}$$ such that

$$
\begin{align*}
\text{(LHS)}
&= \sum_{i=0}^{n-1} (F(t_{i+1}, W_{i+1}) - F(t_i, W_i)) \\
&= \sum_{i=0}^{n-1} (F(t_{i+1}, W_{i+1}) - F(t_i, W_{i+1})) + \sum_{i=0}^{n-1} (F(t_i, W_{i+1}) - F(t_i, W_i)) \\
&= \sum_{i=0}^{n-1} F_t'(\tilde{t_i}, W_{i+1}) \Delta_i t + \sum_{i=0}^{n-1} F_x'(t_i, W_i) \Delta_i W + \frac{1}{2} F_{xx}''(t_i, \tilde{W_i}) (\Delta_i W)^2 \\
&= \sum_{i=0}^{n-1} F_t'(\tilde{t_i}, W_{i+1}) \Delta_i t + \sum_{i=0}^{n-1} F_x'(t_i, W_i) \Delta_i W + \frac{1}{2} F_{xx}''(t_i, W_i) \Delta_i t + \text{error terms}
\end{align*}
$$

Then, it is enough to show that the error terms goes to 0 in $$L^2$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Example 7.4.**

Applying Ito's formula to

$$
F(t, x) =x^2
$$

gives

$$
d(W^2(t)) = 1 dt + 2 W(t) dW(t).
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Example 7.5.**

Applying Ito's formula to

$$
F(t, x) = x^3
$$

gives

$$
d(W^3(t)) = 3 W(t) dt + 3 W^2(t) dW(t).
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.15.**

For $$n \geq 2$$, we have

$$
dW^n = \frac{n(n-1)}{2} W^{n-2} dt + n W^{n-1} dW(t).
$$

($$F_x'(t, W(t)) = n W^{n-1} \in M_T^2$$ need to be checked.)

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.14.**

For

$$
X(t) = e^{W(t) - \frac{1}{2}t},
$$

show

$$
dX(t) = X(t) dW(t).
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Take $$F(t, x) = e^{x - \frac{1}{2}t}$$, then

$$
F_t' = -\frac{1}{2} e^{x - \frac{1}{2}t}, \quad
F_x' = F_{xx}'' = e^{x - \frac{1}{2}t}.
$$

Moreover, $$X(t)$$ is adapted and contunuous, and by Exercise 6.35,

$$
\begin{align*}
E \int_0^T X^2(t) dt
&= \int_0^T e^{-T} E(e^{2W(t)}) dt \\
&= \int_0^T e^{-t} dt < \infty.
\end{align*}
$$

Thus, $$F_x'(t, W(t)) \in M_T^2$$ and Ito's formula gives

$$
dX = XdW.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem (General case of Ito formula).**

Let $$\xi(t)$$ be an Ito process, that is

$$
d\xi(t) = a(t) dt + b(t) dW(t)
$$

with $$a \in \mathcal{L}_T^1$$ and $$b \in M_T^2$$ for every $$T > 0$$. Let $$F, F_t', F_x', F_{xx}''$$ be continuous and suppose

$$
b(t) F_x'(t, \xi(t)) \in M_T^2
$$

fot every $$T > 0$$. Then,

$$
dF(t, \xi(t)) = (F_t' + aF_x' + \frac{1}{2} b^2 F_{xx}'') dt + b F_x' dW
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Remark.**

$$dtdt = 0$$, $$dtdW = dWdt = 0$$, $$dWdW = dt$$. For $$d\xi = a dt + b dW$$, we have

$$
(d\xi)^2 = b^2 dt.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.16 (Ornstein-Uhlenbeck process).**

For $$\alpha > 0$$, $$\sigma \in \mathbb{R}$$,

$$
Y(t) = \sigma e^{-\alpha t} \int_0^t e^{\alpha s} dW(s).
$$

Show that

$$
dY(t) = -\alpha Y(t) dt + \sigma dW(t).
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Set

$$
\xi(t) = \sigma \int_0^t e^{\alpha s} dW(s), \quad \text{so that} \quad d\xi(t) = \sigma e^{\alpha t} dW(t).
$$

For $$F(t, x) = e^{-\alpha t} x$$, one has

$$
F_t' = -\alpha F, \quad F_x' = e^{-\alpha t}, \quad F_{xx}'' = 0.
$$

By general Ito formula,

$$
dY = -\alpha Y dt + \sigma dW.
$$

∎

</div>

## Footnotes

<ol markdown="1">

<li id="note-1" markdown="1">

Here, $$\otimes$$ denotes the tensor product.

<a href="#note-ref-1" aria-label="Back to reference 1">↩</a>

</li>

</ol>

{% endraw %}

<!-- prettier-ignore-end -->
