---
layout: post
title: "PDEs and Applications 15: Angular Momentum, Electromagnetism, and Fluids"
date: 2026-12-26 02:15:00 +0900
description: "각운동량 연산자와 Maxwell 방정식을 살펴보고 유체의 보존법칙에서 음파 방정식을 유도한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 15)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_15.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

### 10.7 Angular Momentum in Quantum Mechanics

Consider the Schrödinger equation

$$
iu_t=-\frac12\Delta u+V(r)u,
\qquad x\in\mathbb R^3,\qquad
r=|x|^2=x^2+y^2+z^2,
$$

with the boundary condition

$$
\iiint|u(x,t)|^2\,dx<\infty.
$$

Separation of variables,

$$
u(x,t)=v(x)e^{-i\lambda t/2},
$$

gives

$$
-\Delta v+2V(r)v=\lambda v.
$$

Writing $$v=R(r)Y(\theta,\phi)$$, we obtain

$$
\lambda r^2-2r^2V(r)
+\frac{r^2R_{rr}+2rR_r}{R}
+\frac{\Delta_{\mathbb S^2}Y}{Y}=0.
$$

The angular term is

$$
\frac{\Delta_{\mathbb S^2}Y}{Y}
=-\gamma=-\ell(\ell+1),
\qquad \ell\in\mathbb N.
$$

Hence,

$$
R_{rr}+\frac2rR_r
+\left[\lambda-2V(r)-\frac{\gamma}{r^2}\right]R=0,
$$

and the angular functions are

$$
Y=Y_\ell^m(\theta,\phi)
=P_\ell^{|m|}(\cos\theta)e^{im\phi},
\qquad |m|\leq\ell.
$$

For the hydrogen atom, $$V(r)=-1/r$$, so

$$
R_{rr}+\frac2rR_r
+\left[\lambda+\frac2r-\frac{\gamma}{r^2}\right]R=0.
$$

Consider only $$\lambda<0$$ and set

$$
w(r)=e^{\sqrt{-\lambda}\,r}R(r).
$$

Then

$$
w_{rr}+2\left(\frac1r-\beta\right)w_r
+\left[\frac{2(1-\beta)}r
-\frac{\ell(\ell+1)}{r^2}\right]w=0.
$$

Here $$\beta=\sqrt{-\lambda}$$.

By introducing the power series

$$
w(r)=\sum_{k=0}^{\infty}a_kr^k,
$$

one gets

$$
\begin{align*}
\ell(\ell+1)a_0&=0,\\
[2-\ell(\ell+1)]a_1&=-2(1-\beta)a_0,\\
&\ \vdots\\
[k(k+1)-\ell(\ell+1)]a_k
&=-2(1-k\beta)a_{k-1},\qquad k\geq1.
\end{align*}
$$

Suppose $$\ell\ne0$$, since the case $$\ell=0$$ is already known. Then

$$
a_0=0,\qquad\text{and hence}\qquad a_1=\cdots=a_{\ell-1}=0,
$$

while $$a_\ell$$ remains a free parameter.

If $$\beta=1/n$$ with $$\ell<n\in\mathbb N$$, then

$$
a_n=a_{n+1}=\cdots=0.
$$

Thus $$w$$ becomes a polynomial,

$$
w(r)=a_\ell r^\ell+\cdots+a_{n-1}r^{n-1},
\qquad \lambda=-\frac1{n^2}.
$$

These give

$$
v_{n\ell m}(r,\theta,\phi)
=e^{-r/n}L_n^\ell(r)Y_\ell^m(\theta,\phi).
$$

The polynomials $$L_n^\ell(r)/r^\ell$$ are called the
<strong>associated Laguerre polynomials</strong>.
Each corresponding separated solution of the Schrödinger equation for the
hydrogen atom is

$$
e^{it/(2n^2)}e^{-r/n}L_n^\ell(r)Y_\ell^m(\theta,\phi).
$$

## Chapter 13. PDE Problems from Physics

### 13.1 Electromagnetism

Let $$E=E(x,t)$$ be the electric field created by charged particles $$(\ominus,\oplus)$$, and let
$$B=B(x,t)$$ be the magnetic field created by moving charged particles.
In the absence of interference, they satisfy the homogeneous Maxwell equations:

<div class="overflow-auto" markdown="1">

$$
\begin{align*}
\frac{\partial E}{\partial t}&=c\nabla\times B, \tag{1}\\
\frac{\partial B}{\partial t}&=-c\nabla\times E, \tag{2}\\
\nabla\cdot E&=0, \tag{3}\\
\nabla\cdot B&=0. \tag{4}
\end{align*}
$$

</div>

Recall that

$$
\begin{align*}
\nabla\times F
&=\begin{vmatrix}
\mathbf i&\mathbf j&\mathbf k\\
\partial_x&\partial_y&\partial_z\\
F_1&F_2&F_3
\end{vmatrix}\\
&=(\partial_yF_3-\partial_zF_2,
-(\partial_xF_3-\partial_zF_1),
\partial_yF_2-\partial_yF_1),
\end{align*}
$$

Here, one obtains

$$
\begin{align*}
\frac{\partial^2 E}{\partial t^2}
&=c\nabla\times\frac{\partial B}{\partial t}
=-c^2\nabla\times(\nabla\times E)=c^2\Delta E,
\end{align*}
$$

using

$$
\nabla\times(\nabla\times F)
=-\Delta F+\nabla(\nabla\cdot F).
$$

Also,

$$
\begin{align*}
\frac{\partial^2 B}{\partial t^2}
&=-c\nabla\times\frac{\partial E}{\partial t}
=-c^2\nabla\times(\nabla\times B)=c^2\Delta B.
\end{align*}
$$

If the initial fields $$E^0$$ and $$B^0$$ are given, the equations imply

$$
\frac{\partial E}{\partial t}(x,0)=c\nabla\times B^0,
\qquad
\frac{\partial B}{\partial t}(x,0)=-c\nabla\times E^0.
$$

By Kirchhoff's formula,

$$
\begin{align*}
E(x_0,t_0)
&=\frac1{4\pi c^2t_0}
\iint_{\partial B(x_0,t_0)}c(\nabla\times B^0)\,dS\\
&\quad+\frac{\partial}{\partial t_0}
\left(\frac1{4\pi c^2t_0}
\iint_{\partial B(x_0,t_0)}E^0\,dS\right),
\end{align*}
$$

and similarly for $$B$$.

In the presence of interference, the inhomogeneous Maxwell equations are

<div class="overflow-auto" markdown="1">

$$
\begin{align*}
\frac{\partial E}{\partial t}&=c\nabla\times B-4\pi J, \tag{1}\\
\frac{\partial B}{\partial t}&=-c\nabla\times E, \tag{2}\\
\nabla\cdot E&=4\pi\rho, \tag{3}\\
\nabla\cdot B&=0, \tag{4}
\end{align*}
$$

</div>

where $$J$$ is the current density and $$\rho$$ is the charge density.
Then $$(E,B)$$ satisfies an inhomogeneous wave equation. Indeed,

$$
\begin{align*}
\frac{\partial^2 E}{\partial t^2}
&=c\nabla\times\frac{\partial B}{\partial t}
-4\pi\frac{\partial J}{\partial t}\\
&=-c^2\nabla\times(\nabla\times E)
-4\pi\frac{\partial J}{\partial t}\\
&=c^2\Delta E-4\pi\nabla\rho
-4\pi\frac{\partial J}{\partial t},
\end{align*}
$$

and similarly for $$B$$.

### 13.2 Fluids and Acoustics

Consider a fluid, either a gas or a liquid. Let

$$
\begin{align*}
v=v(x,t)&:\ \text{the velocity of the fluid at the point }x\text{ and time }t,\\
\rho=\rho(x,t)&:\ \text{the mass density at the point }x\text{ and time }t.
\end{align*}
$$

We ignore evaporation and chemical reactions.
To find the equations for $$(\rho,v)$$, take any region $$D$$.
The amount of mass within $$D$$ at time $$t$$ is

$$
M(t)=\iiint_D\rho(x,t)\,dx.
$$

The derivative $$dM/dt$$ measures the amount going inward or outward through
$$\partial D$$. Here $$n$$ is the outward unit normal, $$dS$$ is the surface area,
and the amount going outward is $$\rho v\cdot n\,dS$$.

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-15-outward-flux.png" alt="Outward flux of a fluid across a surface element with unit normal n." width="425" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

Consequently, the divergence theorem gives

$$
\begin{align*}
\frac{d}{dt}M(t)
&=\frac{d}{dt}\iiint_D\rho(x,t)\,dx
=\iiint_D\frac{\partial\rho}{\partial t}(x,t)\,dx\\
&=-\iint_{\partial D}\rho v\cdot n\,dS
=-\iiint_D\nabla\cdot(\rho v)\,dx.
\end{align*}
$$

Thus,

$$
\iiint_D\left[\frac{\partial\rho}{\partial t}
+\nabla\cdot(\rho v)\right]dx=0.
$$

Taking $$D=B(x,\epsilon)$$ and letting $$\epsilon\to0$$, one obtains

$$
\frac{\partial\rho}{\partial t}+\nabla\cdot(\rho v)=0,
$$

which is called the <strong>continuity equation</strong>.

<div class="real-analysis-statement" markdown="1">

**Reynolds transport theorem.**

Suppose we track the fluid particles initially in the region $$D(0)$$.
After time $$t$$, they occupy $$D(t)=D$$. Then

$$
\frac{d}{dt}\iiint_{D(t)}\rho v_i\,dx
=-\iint_{\partial D}p n_i\,dS+\iiint_D\rho F_i\,dx.
$$

</div>

For smooth $$(\rho,v)$$ that decays sufficiently fast as $$\vert x\vert \to\infty$$,

$$
\frac{d}{dt}\int_{\mathbb R^3}\rho\,dx
=\int_{\mathbb R^3}-\nabla\cdot(\rho v)\,dx=0.
$$

That is, the total mass is preserved in time.

By Newton's law of motion,

$$
\iiint_D\frac{\partial(\rho v_i)}{\partial t}\,dx
+\iint_{\partial D}\rho v_i v\cdot n\,dS
=-\iint_{\partial D}p n_i\,dS+\iiint_D\rho F_i\,dx,
$$

where $$p=p(x,t)$$ is the pressure and $$F=F(x,t)$$ is the external force.
Applying the divergence theorem again yields

$$
\iiint_D\frac{\partial(\rho v_i)}{\partial t}\,dx
+\iiint_D\nabla\cdot(\rho v_i v)\,dx
=-\iiint_D\frac{\partial p}{\partial x_i}\,dx
+\iiint_D\rho F_i\,dx.
$$

By the same argument,

$$
\frac{\partial(\rho v_i)}{\partial t}
+\nabla\cdot(\rho v_i v)+\frac{\partial p}{\partial x_i}
=\rho F_i.
$$

In vector form,

$$
\frac{\partial(\rho v)}{\partial t}
+\nabla\cdot(\rho v\otimes v)+\nabla p=\rho F.
$$

Here,

$$
(v\otimes v)_{ij}=v_iv_j,\qquad v=(v_1,v_2,v_3),
\qquad
(\nabla\cdot A)_i=\sum_{j=1}^3\frac{\partial A_{ij}}{\partial x_j}.
$$

Or, in the form of the <strong>momentum equation</strong>

$$
\rho\left[\frac{\partial v}{\partial t}+(v\cdot\nabla)v\right]
+\nabla p=\rho F,
\qquad
(v\cdot\nabla)v=
\begin{pmatrix}v\cdot\nabla v_1\\v\cdot\nabla v_2\\v\cdot\nabla v_3\end{pmatrix}.
$$

The system is still not closed because of $$p$$.
One popular choice is

$$
p=c\rho^\gamma,\qquad \gamma\geq1,
$$

where $$\gamma$$ is the adiabatic constant. The case $$\gamma=1$$ is
<strong>isothermal</strong>, and $$\gamma>1$$ is <strong>isentropic</strong>.
The system

$$
\begin{cases}
\displaystyle\frac{\partial\rho}{\partial t}
+\nabla\cdot(\rho v)=0,\\[0.7em]
\displaystyle\rho\left[\frac{\partial v_i}{\partial t}
+v\cdot\nabla v_i\right]
+\frac{\partial p}{\partial x_i}=\rho F_i,
\end{cases}
\qquad p=c\rho^\gamma,
$$

is called the isothermal or isentropic <strong>Euler equations</strong>.

<div class="real-analysis-statement" markdown="1">

**Remark.**

<ol markdown="1">

<li markdown="1">

When a viscosity term, such as $$\rho\Delta v$$, enters the equations,
they are called the <strong>Navier–Stokes equations</strong>.

</li>

<li markdown="1">

The condition $$\nabla\cdot v=0$$ means that the flow is
<strong>incompressible</strong>.

</li>

</ol>

</div>

#### Acoustics

Acoustics concerns the propagation of sound in a gas.
Suppose $$F=0$$, so there is no external force, and the gas is quiet:

$$
\rho\approx\rho_0,\qquad
\rho=\rho_0+O(\epsilon),\qquad v=O(\epsilon),
$$

where $$\rho_0$$ is a constant. Then

$$
\underbrace{\frac{\partial\rho}{\partial t}}_{O(\epsilon)}
=-\nabla\cdot(\rho v)
=\underbrace{-\rho_0\nabla\cdot v}_{O(\epsilon)}
\underbrace{-\nabla\cdot((\rho_0-\rho)v)}_{O(\epsilon^2)}.
$$

Regarding $$p$$ as a function of $$\rho$$, the momentum equation gives

$$
\begin{align*}
\underbrace{\frac{\partial v}{\partial t}}_{O(\epsilon)}
+\underbrace{v\cdot\nabla v}_{O(\epsilon^2)}
&=-\frac1\rho\nabla p\\
&=-\left[\frac1{\rho_0}-\frac{\rho-\rho_0}{\rho_0^2}
+O((\rho-\rho_0)^2)\right]\\
&\quad\cdot\left[p'(\rho_0)+\frac{p''(\rho_0)}2(\rho-\rho_0)
+O((\rho-\rho_0)^2)\right]\nabla(\rho-\rho_0)\\
&=-\underbrace{\frac{p'(\rho_0)}{\rho_0}\nabla\rho}_{O(\epsilon)}
+O(\epsilon^2).
\end{align*}
$$

Gathering only the $$O(\epsilon)$$ terms gives the linearized equations

$$
\frac{\partial\widetilde\rho}{\partial t}
+\rho_0\nabla\cdot\widetilde v=0,
\qquad
\frac{\partial\widetilde v}{\partial t}
+\frac{p'(\rho_0)}{\rho_0}\nabla\widetilde\rho=0.
$$

We expect $$(\rho,v)\approx(\widetilde\rho,\widetilde v)$$.
It follows that

$$
\begin{align*}
\frac{\partial^2\widetilde\rho}{\partial t^2}
&=-\rho_0\nabla\cdot\frac{\partial\widetilde v}{\partial t}\\
&=\rho_0\nabla\cdot
\left(\frac{p'(\rho_0)}{\rho_0}\nabla\widetilde\rho\right)
=p'(\rho_0)\Delta\widetilde\rho.
\end{align*}
$$

Thus $$\widetilde\rho$$ solves the wave equation with wave speed

$$
c=\sqrt{p'(\rho_0)}.
$$

For the velocity,

$$
\begin{align*}
\frac{\partial^2\widetilde v}{\partial t^2}
&=-\frac{p'(\rho_0)}{\rho_0}
\nabla\frac{\partial\widetilde\rho}{\partial t}\\
&=-\frac{p'(\rho_0)}{\rho_0}
\nabla(-\rho_0\nabla\cdot\widetilde v)
=p'(\rho_0)\nabla(\nabla\cdot\widetilde v).
\end{align*}
$$

Here,

$$
\frac{\partial}{\partial t}(\nabla\times\widetilde v)
=\nabla\times\frac{\partial v}{\partial t}
=-\frac{f'(\rho_0)}{\rho_0}
\nabla\times(\nabla\rho)=0.
$$

Therefore, if $$\nabla\times\widetilde v=0$$ at $$t=0$$, the same holds for all $$t>0$$.
Then $$\widetilde v$$ is conservative:
$$\widetilde v=\nabla\varphi$$ for some $$\varphi$$. Consequently,

$$
\nabla(\nabla\cdot\widetilde v)
=\nabla(\Delta\widetilde\varphi)=\Delta\nabla\widetilde\varphi=\Delta\widetilde v,
$$

and hence

$$
\frac{\partial^2\widetilde v}{\partial t^2}
=p'(\rho_0)\Delta\widetilde v
\qquad\text{if }\nabla\times\widetilde v=0\text{ at }t=0.
$$

{% endraw %}

<!-- prettier-ignore-end -->
