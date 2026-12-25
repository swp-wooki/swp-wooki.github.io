---
layout: post
title: "Probability Theory 19: Brownian Motion and Transition Densities"
date: 2026-12-26 02:19:00 +0900
description: "Wiener 과정의 정의와 전이밀도를 살펴보고 열방정식과의 관계를 계산한다."
tags: probability-theory lecture-notes
categories: probability-theory
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 확률론 강의노트이다. (Lecture 19)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/probability-theory/lecture_19.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/probability-theory/main.pdf' | relative_url }})

{% raw %}

### 6.3 Brownian Motion

The Wiener process, or Brownian motion, is modeled for a particle diffusing in a fluid. We denote the Wiener Process by $$W(t)$$ and its density function is given by

$$
f_{W(t)}(x) = \frac{1}{\sqrt{2 \pi t}} e^{-x^2 / 2t} \quad (x \in \mathbb{R}, t > 0)
$$

which is the solution of the diffusion equation

$$
\frac{\partial f}{\partial t} = \frac{1}{2} \frac{\partial^2 f}{\partial x^2}.
$$

Note that $$f_{W(t)}(x)$$ is $$C^\infty$$ with respect to both $$x$$ and $$t$$.

#### 6.3.1 Definitions and Basic Properties

Let us start with concrete definition of Brownian motion.

<div class="real-analysis-statement" markdown="1">

**Definition (Wiener Process).**

The <strong>Wiener process</strong> or <strong>Brownian motion</strong> is a stochastic process $$W(t)$$ with values in $$\mathbb{R}$$ defined on $$t \in (0, \infty)$$ such that

<ol markdown="1">

<li markdown="1">

<span>$$W(0) = 0$$</span>

</li>

<li markdown="1">

the sample paths $$t \mapsto W(t)$$ are almost surely continuous

</li>

<li markdown="1">

for any finite sequence $$0 < t_1 < \cdots < t_n$$ and Borel sets $$A_1, \cdots, A_n \subset \mathbb{R}$$,

$$
\begin{align*}
&P\{W(t_1) \in A_1, \ldots, W(t_n) \in A_n\} \\
&= \int_{A_1} \cdots \int_{A_n} p(t_1, 0, x_1) p(t_2 - t_1, x_1, x_2) \cdots p(t_n - t_{n-1}, x_{n-1}, x_n) dx_1 \cdots dx_n
\end{align*}
$$

where

$$
p(t, x, y) = \frac{1}{\sqrt{2 \pi t}} e^{-(y - x)^2 / 2t} \quad (x, y \in \mathbb{R}, t > 0)
$$

is the <strong>transition density function</strong> of the Wiener process.

</li>

</ol>

</div>

On the above definition, transition density function denotes the probability density of moving from position $$x$$ to position $$y$$ which was in $$x$$ at time $$t$$.

$$
x \;\xrightarrow[\;\text{transition density }p(t,x,y)\;]
{\text{elapsed time }t}\; y
$$

<div class="real-analysis-statement" markdown="1">

**Remark.**

<ol markdown="1">

<li markdown="1">

We may generalize the Wiener process which do not start from $$0$$, such that

<ol type="i" markdown="1">

<li markdown="1">

<span>$$X_0 = a$$</span>

</li>

<li markdown="1">

<span class="d-inline-block mw-100 overflow-auto align-middle">$$P_D (t, x, y) = \frac{1}{\sqrt{D\pi t}} e^{-(y - x)^2 / Dt}$$</span>

</li>

</ol>

can be transformed to the Wiener process $$W(t)$$ by

$$
(X_t - a) \sqrt{\frac{2}{D}} = W(t) \quad (t \geq 0).
$$

</li>

<li markdown="1">

For two distinct pairs $$(x_1, y_1)$$ and $$(x_2, y_2)$$ with $$\vert x_1 - x_2\vert  = \vert y_1 - y_2\vert  > 0$$,

$$
p(t, x_1, y_1) = \frac{1}{\sqrt{2 \pi t}} e^{-(y_1 - x_1)^2 / 2t} = \frac{1}{\sqrt{2 \pi t}} e^{-(y_2 - x_2)^2 / 2t} = p(t, x_2, y_2) \quad (t > 0)
$$

hence the two distinct particles have the same transition density if they have the same distance between their initial and final positions.

</li>

<li markdown="1">

With fixed time $$t > 0$$, the greater distance of $$x$$ and $$y$$ the lower probability that particle can transfer others.

</li>

<li markdown="1">

With fixed distance $$\vert x - y\vert  = R$$, note that for probability density $$p$$,

$$
\partial_t p = p \frac{R^2 - t}{2t^2} \quad \implies \begin{cases}
p \text{ is increasing on } t < R^2 \\
p \text{ is decreasing on } t > R^2
\end{cases}
$$

that is, the density of smoke increases as time evolves ($$t < R^2$$) and decreases as time evolves ($$t > R^2$$). Furthermore, the maximum density occurs at $$t = R^2$$.

</li>

<li markdown="1">

Let us denote

$$
q(t, x) \coloneq p(t, 0, x) = \frac{1}{\sqrt{2 \pi t}} e^{-x^2 / 2t} \quad (x \in \mathbb{R}, t > 0)
$$

then with simple calculation, we have

$$
\partial_x q = \frac{1}{\sqrt{2 \pi t}} e^{-x^2 / 2t} \left(- \frac{x}{t}\right) = q(t, x) \left(- \frac{x}{t}\right) \implies -t \cdot \partial_x q = x q \quad (x \in \mathbb{R}, t > 0).
$$

Since same will be hold for $$p(t, x, y)$$, we have

$$
-t \cdot \partial_x p = x p
$$

which will be used several times in the future. That is,

</li>

</ol>

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.19.**

Show that

$$
f_{W(t)} = \frac{1}{\sqrt{2 \pi t}} e^{-x^2 / 2t} \quad (x \in \mathbb{R}, t > 0)
$$

is the probability density function and find the expectation and variance of $$W(t)$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

<ol markdown="1">

<li markdown="1">

Recall the definition<sup id="note-ref-1"><a href="#note-1" aria-label="Footnote 1">1</a></sup> of probability density function, for $$t \in [0, \infty)$$ and a Borel set $$A \in \mathbb{R}$$,

$$
P\{W(t) \in A \} = \int_A p(t, 0, x) dx = \int_A \frac{1}{\sqrt{2 \pi t}} e^{-x^2 / 2t} dx
$$

</li>

<li markdown="1">

To compute the expectation for $$t > 0$$, we write

$$
E(W(t)) = \int_{-\infty}^{\infty} x f_{W(t)}(x)\,dx
= \int_{-\infty}^{\infty} x p(t,0,x)\,dx.
$$

Since $$x$$ is an odd function and $$p(t,0,x)$$ is an even function of $$x$$,
our intuition tells us that the integral should be $$0$$.
To conclude that this Cauchy principal value is indeed the expectation,
we need to check that the integral is absolutely convergent.

Thanks to the Gaussian decay factor<sup id="note-ref-2"><a href="#note-2" aria-label="Footnote 2">2</a></sup> in $$p(t,0,x)$$, we have

$$
\int_0^\infty |x|p(t,0,x)\,dx
= \int_0^\infty x p(t,0,x)\,dx < \infty.
$$

Since $$\vert x\vert p(t,0,x)$$ is even, its integral over $$\mathbb{R}$$
is twice this finite value. Hence we can use the oddness of
$$x p(t,0,x)$$ to get

$$
E(W(t)) = \int_{-\infty}^{\infty} x p(t,0,x)\,dx = 0.
$$

</li>

<li markdown="1">

For the variance, again, for $$t > 0$$,

$$
\begin{align*}
Var(W(t))
&= E(W(t)^2) - (E(W(t)))^2 = E(W(t)^2) - 0\\
&= \int_{-\infty}^{\infty} x^2 p(t,0,x)\,dx \\
&= \int_{-\infty}^{\infty} x^2 \frac{1}{\sqrt{2 \pi t}} e^{-x^2 / 2t}\,dx \\
&= \int_{-\infty}^{\infty} -xt \cdot \partial_x p\,dx \\
&= -t \int_{-\infty}^{\infty} x dp \mathrel{=:} I\\
\end{align*}
$$

By integration by parts, we have

$$
\begin{align*}
I
&= -txp \Big|_{-\infty}^{\infty} + t \int_{-\infty}^{\infty} p\,dx \\
&= 0 + t \int_{-\infty}^{\infty} p\,dx = t
\end{align*}
$$

Indeed, we can check that $$\int_{-\infty}^{\infty} p\,dx = 1$$ with couple of ways.

<ol type="i" markdown="1">

<li markdown="1">

By the definition of the probability density function,

$$
\int_{-\infty}^{\infty} p(t,0,x)\,dx = P \{W(t) \in \mathbb{R} \} = 1.
$$

</li>

<li markdown="1">

Using the change of variables formula,

$$
\begin{align*}
\int_{-\infty}^{\infty} p(t,0,x)\,dx
&= \int_{-\infty}^{\infty} \frac{1}{\sqrt{2 \pi t}} e^{-x^2 / 2t}\,dx \\
&= \frac{1}{\sqrt{2 \pi}}\int_{-\infty}^{\infty} e^{-\frac{1}{2} \left(\frac{x}{\sqrt{t}}\right)^2}\,d\frac{x}{\sqrt{t}} \\
&= \frac{1}{\sqrt{2 \pi}} \int_{-\infty}^{\infty}  e^{-z^2 / 2}\,dz = 1
\end{align*}
$$

</li>

</ol>

</li>

</ol>

Hence, we conclude that

$$
W(t) \sim N(0, t) \quad (t > 0)
$$

where $$N(0, t)$$ denotes the normal distribution with mean 0 and variance $$t$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Exercise 6.20.**

Show that

$$
E(W(s)W(t)) = \min\{s, t\} \quad (s, t > 0).
$$

</div>

## Footnotes

<ol markdown="1">

<li id="note-1" markdown="1">

For any Borel set $$B \in \mathbb{R}$$, if there exists a Borel function $$f_\xi : \mathbb{R} \to \mathbb{R}$$ such that

$$
P\{\xi \in B\} = \int_B f_\xi(x) dx
$$

then $$f_\xi$$ is called the probability density function of $$\xi$$.

<a href="#note-ref-1" aria-label="Back to reference 1">↩</a>

</li>

<li id="note-2" markdown="1">

The term $$e^{-x^2/(2t)}$$.

<a href="#note-ref-2" aria-label="Back to reference 2">↩</a>

</li>

</ol>

{% endraw %}

<!-- prettier-ignore-end -->
