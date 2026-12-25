---
layout: post
title: "Probability Theory 20: Gaussian Laws and Multidimensional Brownian Motion"
date: 2026-12-26 02:20:00 +0900
description: "특성함수와 4차 적률을 구하고 다차원 Wiener 과정의 분포를 살펴본다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 20)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_20.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

<div class="real-analysis-statement" markdown="1">

**Exercise 6.22.**

Compute the characteristic function of Wiener process $$W(t)$$:

$$
E(e^{i\lambda W(t)}) = \exp\left(-\frac{1}{2}\lambda^2 t\right), \quad \lambda \in \mathbb{R}.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By definition of characteristic function, we have

$$
E(e^{i\lambda W(t)}) = \int_{-\infty}^{\infty} e^{i\lambda x} \frac{1}{\sqrt{2\pi t}} e^{-\frac{x^2}{2t}} dx.
$$

To compute this integral, consider the function

$$
\varphi_t(\lambda) = E(e^{i\lambda W(t)}) = \int_{-\infty}^{\infty} e^{i\lambda x} \frac{1}{\sqrt{2\pi t}} e^{-\frac{x^2}{2t}} dx.
$$

Then, take the derivative with respect to $$\lambda$$:

<div class="overflow-auto" markdown="1">

$$
\begin{align*}
\partial_\lambda \varphi_t(\lambda)
&= i \int_{-\infty}^{\infty} e^{i\lambda x}x p(t, 0, x)dx  \\
&= i \int_{-\infty}^{\infty} e^{i\lambda x} (-tp')dx \tag{$\because xp = -tp'$} \\
&= -it \int_{-\infty}^{\infty} e^{i\lambda x} p' dx \\
&= -it\int_{-\infty}^{\infty} e^{i\lambda x} dp \tag{$\because p' = \frac{dp}{dx}$}\\
&= -it \left[ e^{i\lambda x} p \right]_{-\infty}^{\infty} + it \int_{-\infty}^{\infty} p \, de^{i\lambda x} \tag{integration by parts} \\
&= -t\lambda \int_{-\infty}^{\infty} pe^{i\lambda x} dx \\
&= -t\lambda \varphi_t(\lambda).
\end{align*}
$$

</div>

Hence, we need to solve the differential equation with the initial condition:

$$
\partial_\lambda \varphi_t(\lambda) + t\lambda \varphi_t(\lambda) = 0, \quad \varphi_t(0) = 1
$$

which gives the solution

$$
\varphi_t(\lambda) = \exp\left(-\frac{1}{2}\lambda^2 t\right).
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Remark.**

(Inverse formula)

$$
\begin{align*}
f_{W(t)}(x)
&= \frac{1}{2\pi} \int_{-\infty}^{\infty} \varphi_t(\lambda) e^{-i\lambda x} d\lambda \\
&= \frac{1}{2\pi} \int_{-\infty}^{\infty} E(e^{i\lambda W(t)}) e^{-i\lambda x} d\lambda \\
&= \frac{1}{2\pi} \int_{-\infty}^{\infty} \exp\left(-\frac{1}{2}\lambda^2 t\right) e^{-i\lambda x} d\lambda.
\end{align*}
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.23.**

Find $$E(W^4(t)) \mathrel{=:} I$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

<ol markdown="1">

<li style="list-style: none;" markdown="1">

<strong>Method 1.</strong>  By using the definition directly, we have

$$
I = E(W^4(t)) = \int_{-\infty}^{\infty} x^4 \frac{1}{\sqrt{2\pi t}} e^{-\frac{x^2}{2t}} dx = \cdots
$$

</li>

<li style="list-style: none;" markdown="1">

<strong>Method 2.</strong>  Note that

$$
\begin{align*}
E(W^4(t))
&= E(e^{i\lambda W(t)}W^4(t))\big|_{\lambda = 0} \\
&= \varphi_t^{(4)}(\lambda)\big|_{\lambda = 0} \\
\end{align*}
$$

and cosider the Taylor expansion of $$\varphi_t(\lambda)$$

$$
\varphi_t(\lambda) = 1 - \frac{t\lambda^2}{2} + \frac{(\frac{t\lambda^2}{2})^2}{2!} + \mathcal{O}(\lambda^6), \quad |\lambda| < 1
$$

to compute the following derivative:

$$
\varphi_t^{(4)}(\lambda)\big|_{\lambda = 0} = 3t^2.
$$

Note that $$\vert \lambda\vert  < 1$$ is not radius of convergence for given Taylor expansion.

</li>

</ol>

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Definition ($$n$$-dimensional Wiener process).**

We call

$$
W(t) = (W^1(t), \cdots, W^n(t)), \quad t \ge 0
$$

is a <strong>$$n$$-dimensional Wiener process</strong> if and only if

$$
W^1(t), \cdots, W^n(t) \text{ are independent Wiener processes.}
$$

The density function of $$W(t)$$ is given by

$$
f_{W^1(t), \cdots, W^n(t)}(x_1, \cdots, x_n) = \prod_{i=1}^n f_{W^i(t)}(x_i)
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.24.**

For a two-dimensional Wiener process

$$
W(t) = (W^1(t), W^2(t)), \quad t \ge 0,
$$

find the probability that

$$
|W(t)| \le R
$$

where $$R > 0$$ and $$\vert \cdot\vert$$ denotes the Euclidean norm in $$\mathbb{R}^2$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

By using the density function of two-dimensional Wiener process, we have

$$
\begin{align*}
P(|W(t)| \le R)
&= \int_{|x| \le R} f_{W^1(t), W^2(t)}(x_1, x_2) dx_1 dx_2 \\
&= \int_{|x| \le R} \frac{1}{2\pi t} e^{-\frac{x_1^2 + x_2^2}{2t}} dx_1 dx_2 \\
&= \int_{x_1^2 + x_2^2 \le R} \frac{1}{2\pi t} e^{-\frac{x_1^2 + x_2^2}{2t}} dx_1 dx_2
\end{align*}
$$

To compute the above integral, we need to use the polar coordinates:

$$
\begin{align*}
x_1 &= r\cos\theta, \\
x_2 &= r\sin\theta, \\
dx_1 dx_2 &= r dr d\theta.
\end{align*}
$$

Hence, we have

$$
\begin{align*}
P(|W(t)| \le R)
&= \int_0^{2\pi} \int_0^R \frac{1}{2\pi t} e^{-\frac{r^2}{2t}} r dr d\theta \\
&= \int_0^{2\pi} d\theta \int_0^R \frac{1}{2\pi t} e^{-\frac{r^2}{2t}} r dr \\
&= 2\pi \int_0^R \frac{1}{2\pi t} e^{-\frac{r^2}{2t}} r dr \\
&= \int_0^R \frac{1}{t} e^{-\frac{r^2}{2t}} r dr \\
&= \int_{0}^{R^2} e^{-\frac{r^2}{2t}} \, d\frac{r^2}{2t} \\
&= \int_{0}^{\frac{R^2}{2t}} e^{-\alpha} d\alpha = \left[-e^{-\alpha}\right]_{0}^{\frac{R^2}{2t}}
= 1 - e^{-\frac{R^2}{2t}}.
\end{align*}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Proposition 6.2.**

For any $$0 \leq s \le t$$, the increment

$$
W(t) - W(s)
$$

has the normal distribution with mean $$0$$ and variance $$t - s$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

The joint density function of $$(W(s), W(t))$$ is given by

$$
f_{W(s), W(t)}(x, y) = p(s, 0, x) \cdot p(t-s, x, y) = \frac{1}{\sqrt{2\pi s}} e^{-\frac{x^2}{2s}}  \frac{1}{\sqrt{2\pi (t-s)}} e^{-\frac{(y-x)^2}{2(t-s)}}.
$$

Now, for any Borel set $$A \subset \mathbb{R}$$,

$$
\begin{align*}
P\{W(t) - W(s) \in A\}
&= \iint_{\{(x, y) \in \mathbb{R}^2, \, y-x \in A\}}p(s, 0, x) p(t-s, x, y) dx dy \\
&= \iint_{\{(x, y) \in \mathbb{R}^2, \, y-x \in A\}}p(s, 0, x) p(t-s, 0, y-x) dx dy
\end{align*}
$$

since $$p(t-s, x, y) = p(t-s, 0, y-x)$$ by the translation invariance of the normal distribution. To compute the integral, put $$z = y - x$$:

$$
\begin{align*}
\int_{-\infty}^{\infty} \int_{z \in A} \frac{1}{\sqrt{2\pi (t-s)}} e^{-\frac{z^2}{2(t-s)}} dz dx
&= \int_{-\infty}^{\infty} p(s, 0, x) dx \int_{z \in A} p(t-s, 0, z) dz \\
&= 1 \cdot \int_{z \in A} p(t-s, 0, z) dz \\
&= \int_{A} p(t-s, 0, z) dz.
\end{align*}
$$

Therefore, the density function of $$W(t) - W(s)$$ is given by

$$
f_{W(t) - W(s)}(z) = p(t-s, 0, z) = \frac{1}{\sqrt{2\pi (t-s)}} e^{-\frac{z^2}{2(t-s)}}
$$

hereby we can conclude that

$$
E(W(t) - W(s)) = 0, \quad \text{Var}(W(t) - W(s)) = t - s.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Corollary 6.1.**

$$W(t)$$ has the stationary increments, that is, for all Borel set $$B \in \mathcal{B}(\mathbb{R})$$,

$$
P\{W(t+a) - W(t) \in B\} = P\{P(s+a) - W(s) \in B\}
$$

for all $$s, t \in \mathbb{R}^+$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Proposition 6.3.**

For any $$0 = t_0 < t_1 < \cdots < t_n$$, the increments

$$
W(t_1) - W(t_0), \, W(t_2) - W(t_1), \, \cdots, \, W(t_n) - W(t_{n-1})
$$

are independent.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

<ol markdown="1">

<li style="list-style: none;" markdown="1">

<strong>Method 1.</strong>  Indeed, to prove this proposition, we need to show that each increment

$$
U_i = W(t_i) - W(t_{i-1}), \quad i = 1, \cdots, n
$$

follows jointly normal distribution. If so, it is enough to show that

$$
Cov(U_i, U_j) = 0, \quad i \neq j.
$$

Take $$0 \leq r \leq s \leq t \leq u$$, then we have

$$
\begin{align*}
E((W(u) - W(t))(W(s) - W(r)))
&= E(W(u)W(s)) + E(W(t)W(r)) \\
&- E(W(u)W(r)) - E(W(t)W(s)) \\
&= s + r - r - s = 0.
\end{align*}
$$

</li>

<li style="list-style: none;" markdown="1">

<strong>Method 2.</strong>  To avoid showing the jointly normal distribution of increments, let us consider the joint density function of $$U_1, \cdots, U_n$$, which is given by

$$
f_{U_1, \cdots, U_n}(y_1, \cdots, y_n) = \prod_{i=1}^{n} f_{U_i}^i(y_i).
$$

Take Borel sets $$A_1, \cdots A_n \subset \mathbb{R}$$, and each events $$u_i \in A_i$$, then we get

$$
\begin{align*}
&P(u_i \in A_i) = P(W(t_i) \in A_i + W(t_{i-1})) \\
&= \int_{A_1 + X_0} \cdots \int_{A_n + X_{n-1}} p(t_1 - t_0, x_0, x_1)\cdots p(t_n - t_{n-1}, x_{n-1}, x_n) dx_1 \cdots dx_n \\
&= \int_{A_1} \cdots \int_{A_n} p(t_1 - t_0, 0, y_1)\cdots p(t_n - t_{n-1}, 0, y_n) dy_1 \cdots dy_n
\end{align*}
$$

since by taking $$y_i = x_i - x_{i-1}$$ to get

$$
p(t_i - t_{i-1}, x_{i-1}, x_i) = p(t_i - t_{i-1}, 0, x_i - x_{i-1}) = p(t_i - t_{i-1}, 0, y_i)
$$

and in general, $$y_i = x_i - x_{i-1} \in A_i$$.

</li>

</ol>

∎

</div>

{% endraw %}

<!-- prettier-ignore-end -->
