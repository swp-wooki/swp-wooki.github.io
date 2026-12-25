---
layout: post
title: "PDEs and Applications 16: Scattering and Shock Waves"
date: 2026-12-26 02:16:00 +0900
description: "서로 다른 매질의 경계에서 파동이 반사·투과하는 과정과 비선형 방정식에서 충격파가 생기는 과정을 다룬다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 16)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_16.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

Recall that the compressible isentropic Euler equations read

$$
\begin{cases}
\partial_t\rho+\nabla\cdot(\rho v)=0,\\
\partial_t(\rho v)+\nabla\cdot(\rho v\otimes v)
+\nabla p(\rho)=\rho F,
\end{cases}
\qquad p(\rho)=\rho^\gamma.
$$

Suppose $$F=0$$. Introduce

$$
\eta=\frac{2\sqrt\gamma}{\gamma-1}\sqrt{p'(\rho)}
=\frac{2\sqrt\gamma}{\gamma-1}\rho^{(\gamma-1)/2}.
$$

Then

$$
\begin{align*}
\partial_t\eta
&=\frac{2}{\gamma-1}
\partial_t\bigl(\rho^{(\gamma-1)/2}\bigr)\\
&=\sqrt\gamma\rho^{(\gamma-3)/2}\partial_t\rho
=-\sqrt\gamma\rho^{(\gamma-3)/2}\nabla\cdot(\rho v)\\
&=-\sqrt\gamma\rho^{(\gamma-3)/2}\nabla\rho\cdot v
-\rho^{(\gamma-1)/2}\nabla\cdot v\\
&=-\nabla\eta\cdot v
-\frac{\gamma-1}{2\sqrt\gamma}\eta\nabla\cdot v.
\end{align*}
$$

Since

$$
\rho\partial_t v+\rho(v\cdot\nabla)v
+\gamma\rho^{\gamma-1}\nabla\rho=0,
$$

we also have

$$
\begin{align*}
\partial_t v+(v\cdot\nabla)v
&=-\gamma\rho^{\gamma-2}\nabla\rho
=-\frac{\gamma}{\gamma-1}\nabla(\rho^{\gamma-1})\\
&=-\frac{\gamma-1}{4\sqrt\gamma}\nabla(\eta^2)
=-\frac{\gamma-1}{2\sqrt\gamma}\eta\nabla\eta.
\end{align*}
$$

Thus, with $$\widetilde\gamma=(\gamma-1)/(2\sqrt\gamma)$$,

$$
\begin{cases}
\displaystyle\partial_t\eta
+\sum_{j=1}^3v_j\partial_j\eta
+\widetilde\gamma\eta\nabla\cdot v=0,\\[0.5em]
\displaystyle\partial_t v_i
+\sum_{j=1}^nv_j\partial_jv_i
+\widetilde\gamma\eta\partial_i\eta=0.
\end{cases}
$$

Let

$$
U=\begin{pmatrix}\eta\\v_1\\v_2\\v_3\end{pmatrix}.
$$

The equations take the symmetric form

$$
\partial_tU+\sum_{j=1}^3A_j(U)\partial_jU=0,
\qquad
A_j(U)=\begin{pmatrix}
v_j&\widetilde\gamma\eta e_j^{\mathsf T}\\
\widetilde\gamma\eta e_j&v_jI
\end{pmatrix},
$$

Set

$$
\|U\|_k^2
=\iiint_{\mathbb R^3}
\left(|U|^2+\sum_{|\alpha|=k}|\partial^\alpha U|^2\right)dx.
$$

Here $$k\geq3$$, but actually $$k>5/2$$.
The notation $$\partial^\alpha$$ denotes a partial derivative of order
$$\vert \alpha\vert =k$$, with <span class="d-inline-block mw-100 overflow-auto align-middle">$$\alpha=(\alpha_1,\alpha_2,\alpha_3) \in(\mathbb N\cup\{0\})^3$$</span>.
One has the estimate

$$
\frac{d}{dt}\|U\|_k\leq C\|U\|_k^2,
$$

where $$C$$ depends only on $$k$$ and $$\gamma$$.
Consequently,

$$
\frac1{\|U\|_k^2}\frac{d}{dt}\|U\|_k
=-\frac{d}{dt}\bigl(\|U\|_k^{-1}\bigr)\leq C,
$$

and hence

$$
\|U(t)\|_k^{-1}-\|U(0)\|_k^{-1}\geq-Ct.
$$

Therefore,

$$
\|U(t)\|_k
\leq\frac1{\|U(0)\|_k^{-1}-Ct}
$$

The theory guarantees only local-in-time existence for merely smooth solutions.
For a possible scenario of global-in-time existence, see [Serre–Grassin, '97];
for blow-up, see [Sideris, '85].

### 13.3 Scattering

$$
\text{incoming wave}\longrightarrow\text{interaction}
\longrightarrow\text{outgoing wave}.
$$

#### An inhomogeneous string

Take an infinite vibrating string made of two different materials, with density

$$
\rho(x)=\begin{cases}
\rho_1,&x<0,\\
\rho_2,&x\geq0.
\end{cases}
$$

Then

$$
u_{tt}=c^2(x)u_{xx},\qquad
c^2=\frac{T}{\rho}=\begin{cases}c_1,&x<0,\\c_2,&x\geq0.\end{cases}
$$

Let a wave

$$
u_i(x,t)=f(x-c_1t),\qquad f(s)=0\quad(s>0),
$$

come in from the left.

The general wave form on each side is

$$
u(x,t)=\begin{cases}
F_1(x-c_1t)+F_2(x+c_1t),&x<0,\\
G_1(x-c_2t)+G_2(x+c_2t),&x>0.
\end{cases}
$$

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-16-string-interface.png" alt="Interface between the two parts of an inhomogeneous string." width="224" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

From the observation, we require both $$u(x,t)$$ and $$u_x(x,t)$$ to be
continuous everywhere.
The incoming wave tells us that the initial condition is

$$
u(x,0)=f(x),\qquad u_t(x,0)=-c_1f'(x).
$$

Combining these initial data with the above form gives

$$
u(x,t)=f(x-c_1t)
+\frac{c_2-c_1}{c_2+c_1}f(-c_1t-x),\qquad x<0.
$$

The first term is the incoming wave and the second is the reflected wave.
For $$x>0$$, the transmitted wave is

$$
u(x,t)=\frac{2c_2}{c_2+c_1}
f\left(\frac{c_1}{c_2}(x-c_2t)\right).
$$

## Chapter 14. Nonlinear PDEs

### 14.1 Shock Waves

Shock waves are modeled by nonlinear hyperbolic equations.
A toy example in several dimensions is

$$
\partial_tu+\nabla\cdot F(u)=0.
$$

In one dimension, take

$$
\partial_tu+\partial_xF(u)=0,\qquad F(u)=\frac{u^2}{2}.
$$

This is the <strong>inviscid Burgers equation</strong>,

$$
\partial_tu+uu_x=0.
$$

<div class="real-analysis-statement" markdown="1">

**Remark.**

The velocity equation in the Euler system reads

$$
\partial_t v_i+v\cdot\nabla v_i
+\gamma\rho^{\gamma-2}\nabla\rho=0.
$$

If $$\rho=c$$ and we reduce it to one dimension,

$$
\partial_t v+vv_x=0.
$$

</div>

Recall the linear transport equation

$$
u_t+a(x,t)u_x=0.
$$

Set

$$
\frac{dX}{dt}=a(X(t),t),\qquad X(0)=x_0.
$$

Then

$$
\frac{d}{dt}u(X(t),t)=0,
\qquad u(X(t),t)=u(X(0),0)=u(x_0,0).
$$

Thus, if there is $$h$$ such that $$x_0=h(X(t),t)$$, then

$$
u(x,t)=u(h(x,t),0).
$$

<div class="real-analysis-statement" markdown="1">

**Observation.**

For $$u_t+uu_x=0$$, motivated by the linear transport equation, consider

$$
\frac{dX}{dt}=u(X(t),t),\qquad X(0)=x_0,
$$

assuming that a smooth solution $$u$$ exists.
It does not seem to be solvable, but the chain rule gives

$$
\frac{d}{dt}u(X(t),t)=u_t+uu_x=0.
$$

Hence,

$$
u(X(t),t)=u(x_0,0).
$$

Putting this into the characteristic equation,

$$
\frac{dX}{dt}=u(X(t),t)=u(x_0,0),
\qquad X(t)=x_0+tu(x_0,0).
$$

Writing $$u(x,0)=\phi(x)$$, one obtains

$$
X(t)=x_0+t\phi(x_0).
$$

If we can find $$h$$ such that $$x_0=h(X(t),t)$$, then

$$
u(x,t)=\phi(h(x,t)).
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Example.**

Consider

$$
u_t+uu_x=0,\qquad u(x,0)=\phi(x)=x.
$$

By the characteristic equation,

$$
X(t)=x_0+t\phi(x_0)=(1+t)x_0,
\qquad x_0=\frac{X(t)}{1+t}.
$$

Therefore,

$$
u(x,t)=\phi\left(\frac{x}{1+t}\right)=\frac{x}{1+t}.
$$

Note that it needs more justification.

</div>

{% endraw %}

<!-- prettier-ignore-end -->
