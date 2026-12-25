---
layout: post
title: "Probability Theory 22: Construction of the Itô Integral"
date: 2026-12-26 02:22:00 +0900
description: "단순과정에 대한 확률적분을 먼저 정의하고 평균제곱 수렴을 통해 적분의 범위를 넓힌다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 22)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_22.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

## 7. Ito Stochastic Calculus

The motivation of this chapter is, we wish to solve the following stochastic differential equation:

<div class="overflow-auto" markdown="1">

$$
dX(t) = X(t)dW(t) \tag{$\ast$}
$$

</div>

Imagine that $$X(t)$$ represents the price of a asset at time $$t$$, and $$W(t)$$ is the Wiener process which gives the randomness to the price. If the equation has the form

$$
dy(t) = y(t)dW(t)
$$

where $$W(t)$$ is some smooth function, then it is easy to solve the equation since it is nothing but simple ODE. However, the major difficulty when we attempt solve ($$\ast$$) cosists two reasons:

<ol markdown="1">

<li markdown="1">

$$X(t)$$ is function of two variables with time $$t$$ and event $$w \in \Omega$$. For given event $$w \in \Omega$$, then it provides infinitely many ODEs, and we need to solve all of them simultaneously.

</li>

<li markdown="1">

For fixed $$w \in \Omega$$, the sample path $$W(t)(w)$$ is not differentiable, which yields the difficulty to define the integral $$\int X(t)dW(t)$$.

</li>

</ol>

To overcome these difficulties, the japanese mathematician Kiyosi Ito (1915-2008) developed the theory of calculus for stochastic processes, which is now called Ito stochastic calculus or simply Ito calculus. In the classical calculus, there was so called Fundamental Theorem of Calculus. Ito's work gives someting similar and can be well adopted to the stochastic processes.

### 7.1 Ito Stochastic Integral: Definition

In this section, we first define the stochastic integral for stochastic processes. Recall that for the real-valued function $$f(t)$$, the Riemann sum is well defined and choice of sample points were independent, so that the integral can be computed with any partition. However, it is not the case for stochastic processes; next exercise shows that the choice of sample points are matter for stochastic processes.

<div class="real-analysis-statement" markdown="1">

**Exercise 7.1.**

For $$t_j^n = \frac{T}{n}j$$ and $$\Delta_j^n W = W(t_{j+1}^n) - W(t_j^n)$$, find the $$L^2$$ limits of

$$
\sum_{j=0}^{n-1} W(t_j^n)\Delta_j^n W \quad \text{and} \quad \sum_{j=0}^{n-1} W(t_{j+1}^n)\Delta_j^n W
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Write $$W_j = W(t_j^n)$$ and $$\Delta_j W = W_{j+1} - W_j$$. The identities

$$
\begin{align*}
W_{j+1}^2 - W_j^2
&= 2W_j\Delta_j W + (\Delta_j W)^2 = \Delta_j W(2 W_j + \Delta_j W)\\
W_{j+1}\Delta_j W
&= W_j\Delta_j W + (\Delta_j W)^2
\end{align*}
$$

gives the following:

$$
\begin{align*}
\sum_j W_j\Delta_j W
&= \frac{1}{2}W(T)^2 - \frac{1}{2}\sum_j (\Delta_j W)^2 \\
\sum_j W_{j+1}\Delta_j W
&= \frac{1}{2}W(T)^2 + \frac{1}{2}\sum_j (\Delta_j W)^2
\end{align*}
$$

By exercise 6.29, they converges in $$L^2$$ to

$$
\frac{1}{2}(W(T)^2 - T) \quad \text{and} \quad \frac{1}{2}(W(T)^2 + T)
$$

∎

</div>

Hereby we observe that we cannot take sample point arbitrarily for stochastic process. To make a choice, one may pick $$t_j^n$$, which can be regarded as left-end point, since $$W(t_j^n)$$ represents the information of the past up to current time $$t_j^n$$.

As we did for defining the Lebesgue integral, we will start with defining the stochastic integral for step processes, and then extend it to more general stochastic processes.

<div class="real-analysis-statement" markdown="1">

**Definition.**

A <strong>random step process</strong> has the form

$$
\sum_j \eta_j \mathbb{1}_{[t_j, t_{j+1})}(t) \quad 0 = t_0 < t_1 < \cdots < t_n
$$

where $$\eta_j \in L^2$$ is $$\mathcal{F}_{t_j}$$-measurable. The space of these process is $$M_{step}^2$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

The Ito integral of $$f \in M_{step}^2$$ is defined by

$$
I(f) = \sum_{j=0}^{n-1} \eta_j (W(t_{j+1}) - W(t_j))
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Proposition 7.1 (Isometry for step process).**

If $$f \in M_{step}^2$$, then $$I(f) \in L^2$$ and

$$
E(|I(f)|^2) = E\left(\int_0^{\infty} |f(t)|^2 dt\right)
$$

Moreover, $$E(I(f)) = 0$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Write $$\Delta_j W = W(t_{j+1}) - W(t_j)$$, $$\Delta_j t = t_{j+1} - t_j$$. Then

$$
\begin{align*}
|I(f)|^2
&= \sum_j \sum_k \eta_j \eta_k \Delta_j W \Delta_k W \\
&= \sum_j \eta_j^2 (\Delta_j W)^2 + \sum_{j < k} \eta_j \eta_k \Delta_j W \Delta_k W
\end{align*}
$$

Since $$\eta_j$$ and $$\Delta_j W$$ are independent,

$$
\begin{align*}
E(\eta_j^2 \Delta_j^2 W)
&= E(\eta_j^2)E(\Delta_j^2 W) \\
&= E(\eta_j^2) \Delta_j t
\end{align*}
$$

If $$k < j$$, then $$\eta_j\eta_j \Delta_k W$$ and $$\Delta_j W$$ are independent, so that

$$
E(\cdots) = E(\eta_j \eta_k \Delta_k W)E(\Delta_j W) = 0.
$$

Therefore,

$$
E(|I(f)|^2) = \sum_j E(\eta_j^2) \Delta_j t = E\left(\int_0^{\infty} |f(t)|^2 dt\right)
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.2.**

For $$f, g \in M_{step}^2$$, prove

$$
E(I(f)I(g)) = E\left(\int_0^{\infty} f(t)g(t) dt\right)
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Homework.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.3.**

Prove $$I(\alpha f + \beta g) = \alpha I(f) + \beta I(g)$$ for $$\alpha, \beta \in \mathbb{R}$$ and $$f, g \in M_{step}^2$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Homework.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

The space $$M^2$$ consists of processes $$f$$ with

$$
E(\int_0^{\infty} |f(t)| dt) < \infty
$$

that admit a sequence of $$f_n \in M_{step}^2$$ satisfying

$$
|| f - f_n ||_{M^2}^2 \coloneq E\left(\int_0^{\infty} |f(t) - f_n(t)|^2 dt\right) \to 0
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

We call $$I(f) \in L^2$$ the <strong>Ito stochastic integral</strong> of $$f \in M^2$$ if

$$
\lim_{n \to \infty} E(|I(f) - I(f_n)|^2) = 0
$$

for any approximating sequence $$\{f_n\} \subset M_{step}^2$$ satisfying

$$
|| f - f_n ||_{M^2}^2 \coloneq E\left(\int_0^{\infty} |f(t) - f_n(t)|^2 dt\right) \to 0
$$

We also write

$$
I(f) = \int_0^{\infty} f(t) dW(t)
$$

</div>

As we always do, we need to check that the definition is well-defined. In other words, we need to show that the limit does not depend on the choice of approximating sequence $$\{f_n\} \subset M_{step}^2$$.

<div class="real-analysis-statement" markdown="1">

**Proposition 7.2.**

$$I(f)$$ exists, is independent of the approximating sequence and satisfies

$$
|| I(f) ||_2 = || f ||_{M^2}
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Let $$f_n \to f$$ in $$M^2$$. The seqeuence $$f_n$$ is Cauchy and the isometry gives

$$
|| I(f_n) - I(f_m) ||_{L^2} = || f_n - f_m ||_{M^2} \to 0
$$

The existence of the limit of $$I(f_n)$$ follows from the completeness of $$L^2$$.

If $$g_n$$ is another approximation,

$$
|| I(f_n) - I(g_n) ||_{L^2} \leq || f_n - f ||_{M^2} + || g_n - f ||_{M^2}
$$

so both sequences have the same limit. Finally, passing to the limit in

$$
|| I(f_n) ||_{L^2} = || f_n ||_{M^2}
$$

gives the isometry.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

For $$T > 0$$, let $$M_T^2$$ consists of proccesses $$f$$ such that

$$
\mathbb{1}_{[0, T]}f \in M^2
$$

Their integral over $$[0, T)$$ is defined by

$$
I_T(f) = I(\mathbb{1}_{[0, T]}f) = \int_0^T f(t) dW(t)
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 7.5.**

For $$f \in M_{step}^2$$, show that $$f \in M_t^2$$ for every $$t > 0$$ and that $$I_t(f)$$ is a martingale.

</div>

{% endraw %}

<!-- prettier-ignore-end -->
