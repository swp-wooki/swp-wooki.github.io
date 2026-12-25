---
layout: post
title: "PDEs and Applications 20: Burgers’ Equation and the Lax Entropy Condition"
date: 2026-12-26 02:20:00 +0900
description: "Burgers 방정식에서 충격파와 희박파를 비교하고 Lax 엔트로피 조건으로 물리적인 해를 판별한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 20)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_20.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

## Burgers' Equation

<div class="real-analysis-statement" markdown="1">

**Observation.**

For the jump from $$0$$ to $$1$$ shown on the left, there are two solutions in
the sense of distributions: a rarefaction wave and a non-physical shock.

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-20-burgers-waves.png" alt="Rarefaction wave and nonphysical shock for the same jump from zero to one." width="568" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

</div>

### Lax Entropy Condition

Consider

$$
u_t+\underbrace{a(u)u_x}_{=(A(u))_x}=0.
$$

For a physical solution, at a jump discontinuity we have

$$
a(u_L)>s>a(u_R).
$$

For the non-physical shock, $$a(u_L)=0$$, $$s=\tfrac12$$, and $$a(u_R)=1$$,
which violates the Lax entropy condition.

<div class="real-analysis-statement" markdown="1">

**Remark.**

Consider a convex function $$\eta$$ and a function $$\zeta$$ satisfying

$$
\zeta'(u)=\eta'(u)a(u)
\qquad\left(A(u)=\int^u a(s)\,ds,\quad u_t+(A(u))_x=0\right).
$$

Then $$\eta$$ and $$\zeta$$ are called the entropy and the entropy flux,
respectively. We call $$(\eta,\zeta)$$ an entropy pair.

</div>

<strong>Known facts.</strong>

<ol markdown="1">

<li markdown="1">

If a smooth function $$u$$ solves $$u_t+(A(u))_x=0$$, then

$$
(\eta(u))_t+[\zeta(u)]_x=0.
$$

</li>

<li markdown="1">

We say that $$u$$ is an entropy solution to $$u_t+(A(u))_x=0$$ if
$$u$$ solves the equation in the sense of distributions and, for any
entropy pair $$(\eta,\zeta)$$,

$$
\eta(u)_t+\zeta(u)_x\le0
\qquad\text{in the sense of distributions}.
$$

This is the Kružkov entropy condition. Equivalently,

$$
-\int_0^\infty\!\int_{\mathbb R}
\bigl[\eta(u)\psi_t+\zeta(u)\psi_x\bigr]\le0
$$

for every nonnegative test function
$$\psi\in\mathcal D(\mathbb R\times[0,\infty))$$.

</li>

<li markdown="1">

Suppose that

<ol markdown="1">

<li markdown="1">

$$u$$ solves $$u_t+(A(u))_x=0$$ in the sense of distributions,

</li>

<li markdown="1">

$$u$$ is bounded,

</li>

<li markdown="1">

$$u$$ is locally of bounded variation in both $$t$$ and $$x$$, and

</li>

<li markdown="1">

$$u$$ satisfies the Kružkov entropy condition.

</li>

</ol>

Then $$u$$ is a unique solution.

</li>

</ol>

<div class="real-analysis-statement" markdown="1">

**Observation (Cole–Hopf transformation).**

Consider the viscous Burgers equation

$$
u_t+uu_x=ku_{xx},\qquad k>0.
$$

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-20-viscous-burgers.png" alt="Board notes on the viscous Burgers equation." width="658" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

Let

$$
h=\int_0^x u(t,y)\,dy,\qquad
\phi:=\exp\left(-\frac{1}{2k}h\right).
$$

Then $$\phi$$ solves $$\phi_t=k\phi_{xx}$$.
Conversely, for $$\phi$$ solving $$\phi_t=k\phi_{xx}$$,

$$
u:=-2k\,\partial_x\log\phi
$$

solves the viscous Burgers equation.

</div>

### Extension to Multi-D (Global Existence)

Consider

$$
u_t+(u\cdot\nabla)u=0,\qquad
u(x,0)=\phi(x),\qquad x\in\mathbb R^d,
$$

where $$u:\mathbb R^d\times[0,\infty)\to\mathbb R^d$$. In components,

$$
\frac{\partial u_j}{\partial t}+u\cdot\nabla u_j=0
\qquad(j=1,\ldots,d).
$$

Suppose that

<ul markdown="1">

<li markdown="1">

$$\phi$$ is $$C^1$$ and $$\nabla\phi$$ is bounded, i.e.,
<span class="d-inline-block mw-100 overflow-auto align-middle">$$\displaystyle\sup_x\vert \partial_j\phi_i(x)\vert <\infty$$</span>.

</li>

<li markdown="1">

There exists $$\delta>0$$ such that

$$
\inf_x\operatorname{dist}\bigl(\operatorname{sp}(\nabla\phi(x)),
\mathbb C^-\bigr)\ge\delta.
$$

Here $$\operatorname{sp}(\nabla\phi(x))$$ is the collection of eigenvalues
of $$\nabla\phi(x)$$, and $$\mathbb C^-$$ denotes the complex numbers with
negative real parts.

</li>

</ul>

Then there exists a unique $$C^1$$ solution to the multi-dimensional
inviscid Burgers equation. The spectrum condition says that, for any $$x$$,
the real parts of the eigenvalues of $$\nabla\phi(x)$$ are at least $$\delta$$.

<div class="real-analysis-proof" markdown="1">

**Sketch.**

Define

$$
\frac{dX}{dt}=u(X(t),t),\qquad X(t)=x_0\in\mathbb R^d.
$$

Then

$$
\frac{d}{dt}u(X(t),t)=0,\qquad\text{i.e.,}\quad
u(X(t),t)=\phi(x_0).
$$

Hence

$$
\frac{dX}{dt}=\phi(x_0),\qquad\text{i.e.,}\quad
\underbrace{X(t)}_{X(x_0,t)}=x_0+t\phi(x_0).
$$

It follows that

$$
\nabla_{x_0}X(x_0,t)=\mathbb I+t\nabla\phi(x_0).
$$

Suppose $$(\mathbb I+t\nabla\phi(x_0))v=0$$. Then

$$
\nabla\phi(x_0)v=-\frac1t v.
$$

If $$v\ne0$$, then $$v$$ is an eigenvector of $$\nabla\phi(x_0)$$ corresponding
to the eigenvalue $$-1/t$$, which contradicts the spectrum condition.
Thus for fixed $$t>0$$, $$\mathbb I+t\nabla\phi(x_0)$$ is invertible for every $$x_0$$.
Now

$$
\begin{align*}
\nabla_{x_0}\bigl(u(X(x_0,t),t)\bigr)
&=\nabla_{x_0}X(x_0,t)\,(\nabla_x u)(X(x_0,t),t)
=\nabla\phi(x_0),\\
(\nabla_x u)(X(x_0,t),t)
&=\bigl(\mathbb I+t\nabla\phi(x_0)\bigr)^{-1}\nabla\phi(x_0).
\end{align*}
$$

By the Hadamard global inversion theorem, $$x_0\mapsto X(x_0,t)$$ is
invertible, and

$$
\nabla u(x,t)
=\bigl(\mathbb I+t\nabla\phi(X^{-1}(x_0))\bigr)^{-1}
\nabla\phi(X^{-1}(x_0)).
$$

Thus $$u$$ is $$C^1$$, and

$$
\sup_x\|\nabla u(x,t)\|_2\lesssim(1+t)^{-1}.
$$

∎

</div>

{% endraw %}

<!-- prettier-ignore-end -->
