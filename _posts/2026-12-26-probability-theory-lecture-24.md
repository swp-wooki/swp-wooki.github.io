---
layout: post
title: "Probability Theory 24: Stochastic Differential Equations"
date: 2026-12-26 02:24:00 +0900
description: "Itô 공식을 이용해 확률미분방정식을 풀고 해가 정의되는 시간 구간을 살펴본다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 24)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_24.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

### 7.5 Stochastic Differential Equations (SDE)

<div class="real-analysis-statement" markdown="1">

**Example 7.6.**

$$X(t) = e^{W(t) - t/2}$$ solves $$dX = X dW$$ with $$X(0) = 1$$.

$$
f(x) = 0, \quad g(x) = x.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Example 7.7.**

$$Y(t) = \sigma e^{-\alpha t} \int_0^t e^{\alpha s} dW(s)$$ solves

$$
dY = -\alpha Y dt + \sigma dW(t), \quad Y(0) = 0.
$$

$$
f(x) = -\alpha x, \quad g(x) = \sigma.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

A <strong>solution</strong> of

$$
d\xi(t) = f(\xi(t)) dt + g(\xi(t)) dW(t), \quad \xi(0) = 0
$$

is adapted to Itô process satisfying, for all $$T \geq 0$$,

$$
\xi(T) = \xi_0 + \int_0^T f(\xi(t)) dt + \int_0^T g(\xi(t)) dW(t) \quad \text{a.s.}
$$

where $$\xi_0$$ is $$\mathcal{F}_0$$-measurable, $$f(\xi) \in \mathcal{L}_T^1$$ and $$g(\xi) \in M_T^2$$ for every $$T > 0$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem 7.7.**

Suppose $$f, g : \mathbb{R} \to \mathbb{R}$$ are globally Lipschitz:

$$
|f(x) - f(y)| \leq C |x - y|, \quad |g(x) - g(y)| \leq C |x - y|.
$$

Then the initial value problem has a solution. For any other solution $$\eta(t)$$ with the same initial value, then

$$
P\{\xi(t) = \eta(t) \text{ for all } t \geq 0\} = 1.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.17.**

Solve

$$
dX(t) = -\alpha X(t) dt + \sigma dW(t) \quad \text{with} \quad X(0) = x_0.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

The general Itô formula with

$$
F(x, t) = e^{\alpha t} x
$$

yields

$$
\begin{align*}
d(e^{\alpha t} X(t))
&= \left(F_t' - \alpha X F_x' + \frac{1}{2} \sigma^2 F_{xx}''\right) dt + \sigma F_x' dW \\
&= (\alpha e^{\alpha t} X - \alpha e^{\alpha t} X + 0) dt + \sigma e^{\alpha t} dW.
\end{align*}
$$

It follows that

$$
e^{\alpha t} X(t) = x_0 + \sigma \int_0^t e^{\alpha s} dW(s),
$$

or

$$
X(t) = e^{-\alpha t} x_0 + \sigma e^{-\alpha t} \int_0^t e^{\alpha s} dW(s).
$$

∎

</div>

$$
dX(t) = -\alpha X(t) dt + \sigma X(t) dW(t) \quad \text{with} \quad X(0) = x_0.
$$

<div class="real-analysis-statement" markdown="1">

**Exercise 7.18.**

For $$w \in C^1$$, $$w(0) = 0$$, solve

$$
dx = ax dt + bx dw, \quad x(0) = x_0.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

The equation is

$$
x' = ax + bxw' = (a + bw')x.
$$

So,

$$
\frac{d}{dt} \left(e^{-at - bw(t)} x(t)\right)
= e^{-at - bw(t)} \bigl(x'(t) - (a + bw'(t))x(t)\bigr) = 0.
$$

Thus, since $$w(0) = 0$$ and $$x(0) = x_0$$,

$$
x(t) = x_0 e^{at + bw(t)}.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.19.**

$$X(t) = x_0 e^{at + bW(t)}$$ solves

$$
dX = \left(a + \frac{b^2}{2}\right) X dt + bX dW.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

For $$F(t, x) = x_0 e^{at + bx}$$,

$$
F_t' = aF, \quad F_x' = bF, \quad F_{xx}'' = b^2 F.
$$

The stochastic coefficient is adapted and continuous, and

$$
\begin{align*}
E \int_0^T b^2 X^2(t) dt
&= b^2 x_0^2 \int_0^T E\left(e^{2at + 2bW(t)}\right) dt \\
&= b^2 x_0^2 \int_0^T e^{2at} \cdot e^{2b^2 t} dt < \infty.
\end{align*}
$$

It follows from Itô's formula that

$$
dX = \left(a + \frac{b^2}{2}\right) X dt + bX dW.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.20.**

Solve

$$
dX = aX dt + bX dW, \quad X(0) = x_0.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Replace $$a$$ by $$a - b^2/2$$ in Exercise 7.19:

$$
X(t) = x_0 e^{(a - \frac{b^2}{2})t + bW(t)}
$$

satisfies the required equation, with

$$
E(X^2(t)) = x_0^2 e^{(2a + b^2)t}.
$$

Thus, the stochastic coefficients belongs to $$M_T^2$$ $$\forall\, T > 0$$.

Since the coefficients

$$
f(x) = ax, \quad g(x) = bx
$$

are globally Lipschitz, the uniqueness also follows.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.21.**

For $$w \in C^1$$, $$w(0) = 0$$, solve

$$
dx(t) = (1 + x^2(t))^{1/2} dt + (1 + x^2(t))^{1/2} dw(t), \quad x(0) = x_0.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

We have

$$
\frac{d}{dt} \left(\sinh^{-1}(x(t))\right)
= \frac{x'(t)}{(1 + x^2(t))^{1/2}} = 1 + w'(t).
$$

Integrating in $$t$$ gives

$$
\sinh^{-1}(x(t)) = C + t + w(t), \quad C = \sinh^{-1} x_0.
$$

Therefore,

$$
x(t) = \sinh(C + t + w(t)).
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.22.**

Show that

$$
X(t) = \sinh(C + t + W(t)), \quad C = \sinh^{-1} x_0
$$

solves

$$
dX = \left((1 + X^2)^{1/2} + \frac{1}{2} X\right) dt
+ (1 + X^2)^{1/2} dW, \quad X(0) = x_0.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

For $$F(t, x) = \sinh(C + t + x)$$,

$$
F_t' = F_x' = \cosh(C + t + x), \quad F_{xx}'' = F.
$$

The process $$F_x'(t, W(t))$$ is adapted and continuous. Since $$E(e^{\pm 2W(t)}) = e^{2t}$$,

$$
E\left(\cosh^2(C + t + W(t))\right)
= \frac{1}{2} \left(1 + e^{2t} \cosh(2C + 2t)\right),
$$

which is integrable on every finite time interval. Itô's formula and

$$
\cosh(C + t + W(t)) = (1 + X^2(t))^{1/2}
$$

give the the required equation.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Example 7.8.**

The equation

$$
dX = X^3 dt + X^2 dW, \quad X(0) = 1
$$

has the local solution<sup id="note-ref-1"><a href="#note-1" aria-label="Footnote 1">1</a></sup>

$$
X(t) = \frac{1}{1 - W(t)}, \quad 0 \leq t < \tau
$$

$$
\tau = \inf\{t \geq 0, \ W(t) = 1\}.
$$

On $$\{\tau < \infty\}$$, the solution satisfies

$$
X(t) \to \infty \quad \text{as } t \nearrow \tau.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Solution.**

Let $$F(t, x) = \frac{1}{1 - x}$$ for $$x < 1$$. Then,

$$
F_x' = (1 - x)^{-2}, \quad F_{xx}'' = 2(1 - x)^{-3}.
$$

Before $$\tau$$, Itô formula gives

$$
dF(W(t)) = \frac{dt}{(1 - W(t))^3} + \frac{dW(t)}{(1 - W(t))^2}.
$$

Thus, $$X(t) = F(W(t))$$ satisfies

$$
dX = X^3 dt + x^2 dW \quad \text{and} \quad X(0) = 1.
$$

On $$\{\tau < \infty\}$$, continuity and $$W(t) < 1$$ for $$t < \tau$$ imply that

$$
1 - W(t) \to 0 \quad \text{as } t \nearrow \tau.
$$

∎

</div>

## Footnotes

<ol markdown="1">

<li id="note-1" markdown="1">

BM이 0을 touch 할 수도

<a href="#note-ref-1" aria-label="Back to reference 1">↩</a>

</li>

</ol>

{% endraw %}

<!-- prettier-ignore-end -->
