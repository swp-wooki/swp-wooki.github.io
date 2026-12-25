---
layout: post
title: "PDEs and Applications 7: Waves in Space and Kirchhoff’s Formula"
date: 2026-12-26 02:07:00 +0900
description: "구면 평균을 이용해 3차원 파동방정식의 Kirchhoff 공식을 유도하고 2차원 해와 비교한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 7)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_7.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

## Chapter 9. Waves in Space

### 9.1 Waves in Space-Time

Consider the following wave equation in space:

$$
\begin{align*}
u_{tt} - c^2 \Delta u &= 0, \quad (x \in \mathbb{R}^3, t \in \mathbb{R}) \\
u(x, 0) &= \phi(x), \quad u_t(x, 0) = \psi(x)
\end{align*}
$$

where the Laplacian operator $$\Delta = \partial_{xx} + \partial_{yy} + \partial_{zz}$$ or simply $$\Delta F = \text{div}(\nabla F)$$.

The ways to construct the solution formula are

<ol markdown="1">

<li markdown="1">

Method of spherical means

</li>

<li markdown="1">

Fourier transform method

</li>

</ol>

<div class="real-analysis-statement" markdown="1">

**Theorem (Kirchhoff's formula).**

$$
u(x_0, t_0) = \frac{1}{4 \pi c^2 t_0} \int\int_{\partial B(x_0, ct_0)} \psi(x) dS + \frac{\partial}{\partial t} \left( \frac{1}{4 \pi c^2 t_0} \int\int_{\partial B(x_0, ct_0)} \phi(x) dS \right)
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Write $$\overline{u}(r, t)$$ as the average of $$u(x, t)$$ on the sphere $$\partial B(0, r)$$. <sup id="note-ref-1"><a href="#note-1" aria-label="Footnote 1">1</a></sup>:

$$
\begin{align*}
\overline{u}(r, t)
&= \frac{1}{4 \pi r^2} \int\int_{|x| = r} u(x, t) dS \\
&= \frac{1}{4 \pi r^2} \int_{0}^{2\pi} \int_{0}^{\pi} u(r \cos\phi \sin\theta, r \sin\phi \sin\theta, r \cos\theta) r^2 \sin\theta d\theta d\phi \\
&= \frac{1}{4 \pi} \int_{0}^{2\pi} \int_{0}^{\pi} u(r \cos\phi \sin\theta, r \sin\phi \sin\theta, r \cos\theta) \sin\theta d\theta d\phi
\end{align*}
$$

Here, we can get

$$
(\overline{u})_{tt} = c^2 (\overline{u})_{rr} + \frac{2c^2}{r} (\overline{u})_r = 0.
$$

Indeed,

<div class="overflow-auto" markdown="1">

$$
\begin{align*}
(\overline{u})_{r}
&= \frac{1}{4 \pi r^2} \int_{0}^{2\pi} \int_{0}^{\pi} \left( u_x \cos\phi \sin\theta + u_y \sin\phi \sin\theta + u_z \cos\theta \right) r^2\sin\theta d\theta d\phi \\
&= \frac{1}{4 \pi r^2} \int_{0}^{2\pi} \int_{0}^{\pi} \nabla u \cdot \frac{x}{r} \Big|_{x = (r \cos\phi \sin\theta, r \sin\phi \sin\theta, r \cos\theta)} r^2 \sin\theta d\theta d\phi \tag{$\ast$}\\
&= \frac{1}{4 \pi r^2} \int\int_{\partial B(0, r)} \nabla u \cdot dS \\
&= \frac{1}{4 \pi r^2} \int\int\int_{\partial B(0, r)} \Delta u dV \tag{$\ast\ast$} \\
&= \frac{1}{4 \pi r^2} \int\int\int_{\partial B(0, r)} \frac{1}{c^2} u_{tt} dV \\
&= \frac{\partial}{\partial r} \left( \frac{1}{4\pi} \int_{0}^{r}\int_{0}^{2\pi}\int_{0}^{\pi} u_{tt}(\rho \cos\phi \sin\theta, \rho \sin\phi \sin\theta, \rho \cos\theta) \rho^2 \sin\theta d\theta d\phi d\rho \right) \\
&= \frac{\partial}{\partial r} \left(\int_{0}^{r} F(\rho)d\rho \right), \quad F(\rho) = \int\int_{\partial B(0, \rho)} \partial_{tt}u dS \\
&= F(r) = r^2 \partial_{tt}(\overline{u}) \tag{$\ast\ast\ast$}
\end{align*}
$$

</div>

note that during the calculation, we used

<ul markdown="1">

<li style="list-style: none;" markdown="1">

<strong>($$\ast$$)</strong>  $$x$$ denote the outward unit normal vector of the sphere.

</li>

<li style="list-style: none;" markdown="1">

<strong>($$\ast\ast$$)</strong>  Divergence theorem.

</li>

<li style="list-style: none;" markdown="1">

<strong>($$\ast\ast\ast$$)</strong>  <span class="d-inline-block mw-100 overflow-auto align-middle">$$\left(c^2r^2(\overline{u}_r)\right)_r = 2c^2r(\overline{u})_r + c^2r^2(\overline{u})_{rr}$$</span>

</li>

</ul>

Now, we write

$$
v(r, t) \coloneq r \overline{u}(r, t)
$$

which implies that

$$
v_{r} = r\overline{u}_r + \overline{u} \quad \text{and} \quad v_{rr} = r\overline{u}_{rr} + 2\overline{u}_r
$$

hence we get

$$
v_{tt} = c^2 v_{rr}
$$

which is valid only for $$0 \leq r < \infty$$.

Here, $$v = r\overline{u}$$ vanishes at $$r = 0$$;

$$
v(0, t) = 0 \quad v(r, 0) = r\overline{\phi}(r), \quad \text{and} \quad  v_t(r, 0) = r\overline{\psi}(r)
$$

Thus,

$$
v(r, t) = \frac{1}{2c} \int_{ct-r}^{ct+r} s\overline{\psi}(s)ds + \frac{\partial}{\partial t} \left( \frac{1}{2c} \int_{ct-r}^{ct+r} s\overline{\phi}(s) ds \right)
$$

for $$0 \leq r \leq ct$$. <sup id="note-ref-2"><a href="#note-2" aria-label="Footnote 2">2</a></sup>

Then, since we look for solution which is at least continuous,

$$
\begin{align*}
u(0, t)
&= \lim_{r \to 0} \overline{u}(r, t) \\
&= \lim_{r \to 0} \frac{1}{r} v(r, t) \\
&= \lim_{r \to 0} \frac{v(r, t) - v(0, t)}{r - 0} = \frac{\partial v}{\partial r}(0, t)
\end{align*}
$$

Since

$$
\frac{\partial v}{\partial r} = \frac{1}{2c} \left( (ct + r) \overline{\psi}(ct + r) + (ct - r) \overline{\psi}(ct - r) \right) + \frac{\partial}{\partial t} \left(\phi\text{-terms}\right)
$$

when $$r \leq ct$$. Hence, one gets

$$
\begin{align*}
u(0, t)
&= \frac{\partial v}{\partial r}(0, t) \\
&= t\overline{\psi}(ct) + \frac{\partial}{\partial t} \left(t \overline{\phi}(ct) \right) \\
&= \frac{1}{4 \pi c^2 t} \int\int_{\partial B(0, ct)} \psi(x) dS + \frac{\partial}{\partial t} \left( \frac{1}{4 \pi c^2 t} \int\int_{\partial B(0, ct)} \phi(x) dS \right)
\end{align*}
$$

Now, for any $$x_o \in \mathbb{R}^3$$, write

$$
w(x, t) \coloneq u(x + x_0, t)
$$

which implies that

$$
w(x, 0) = \phi(x + x_0), \quad w_t(x, 0) = \psi(x + x_0)
$$

By repeating the same procedure,

$$
\begin{align*}
u(x_0, t)
&= w(0, t) \\
&= \frac{1}{4 \pi c^2 t} \int\int_{\partial B(0, ct)} \psi(x + x_0) dS + \frac{\partial}{\partial t} \left( \frac{1}{4 \pi c^2 t} \int\int_{\partial B(0, ct)} \phi(x + x_0) dS \right) \\
&= \frac{1}{4 \pi c^2 t} \int\int_{\partial B(x_0, ct)} \psi(x) dS + \frac{\partial}{\partial t} \left( \frac{1}{4 \pi c^2 t} \int\int_{\partial B(x_0, ct)} \phi(x) dS \right)
\end{align*}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Remark.**

<ol markdown="1">

<li markdown="1">

The value of the solution at $$(x_0, t_0)$$ is determined by the initial data on the region

$$
\{x : |x - x_0| = ct_0\}
$$

</li>

<li markdown="1">

Conversely, the values of initial data at $$x_1$$ influences the solution at time $$t$$ only on the sphere

$$
\{x : |x - x_1| = ct\},
$$

that is, sound wave touches a specific region only once.

</li>

</ol>

</div>

#### Solution in 2D

Now we consider the wave equation in 2D:

$$
\begin{align*}
u_{tt} &= c^2 (u_{xx} + u_{yy}) \\
u(x, y, 0) &= \phi(x, y), \quad u_t(x, y, 0) = \psi(x, y)
\end{align*}
$$

Regard $$u$$ as a function of $$(x, y, z. t)$$; define

$$
v(x, y, z, t) \coloneq u(x, y, t)
$$

then $$v$$ satisfies the 3D wave equation. Therefore,

$$
u(0, 0, t) = \frac{1}{4 \pi^2 c^2 t} \int\int_{\{x^2 + y^2 + z^2 = c^2 t^2\}}\psi(x, y) dS + \frac{\partial}{\partial t} \left( \frac{1}{4 \pi^2 c^2 t} \int\int_{\{x^2 + y^2 + z^2 = c^2 t^2\}} \phi(x, y) dS \right).
$$

We parametrize the sphere using

$$
z = \pm \sqrt{c^2 t^2 - x^2 - y^2}
$$

Due to $$z$$-independence of $$\psi$$,

$$
\begin{align*}
u(0, 0, t)
&= \frac{1}{2\pi^2 c^2t} \int\int_{x^2 + y^2 \leq c^2 t^2} \psi(x, y) \left(1 + \left(\frac{\partial z}{\partial x}^2 + \frac{\partial z}{\partial y}^2\right)\right)^{\frac{1}{2}} dx dy + \frac{\partial}{\partial t} \left(\phi\text{-term}\right) \\
&= \frac{1}{2\pi c} \int\int_{x^2 + y^2 \leq c^2 t^2} \frac{\psi(x, y)}{\sqrt{c^2 t^2 - x^2 - y^2}} dx dy + \frac{\partial}{\partial t} \left(\phi\text{-term}\right)
\end{align*}
$$

Using translation invariance, one gets

$$
u(x_0, y_0, t) = \frac{1}{2\pi c}\int\int_{D}\frac{\psi(x, y)}{\sqrt{c^2 t^2 - (x - x_0)^2 - (y - y_0)^2}} dx dy + \frac{\partial}{\partial t} \left(\phi\text{-term}\right)
$$

where <span class="d-inline-block mw-100 overflow-auto align-middle">$$D = \{(x, y) : (x - x_0)^2 + (y - y_0)^2 \leq c^2 t^2\}$$</span>.

## Footnotes

<ol markdown="1">

<li id="note-1" markdown="1">

Note that $$\partial B(0, r) = \{\vert x\vert  = r\}$$

<a href="#note-ref-1" aria-label="Back to reference 1">↩</a>

</li>

<li id="note-2" markdown="1">

Different formula for $$r > ct$$, but not interested.

<a href="#note-ref-2" aria-label="Back to reference 2">↩</a>

</li>

</ol>

{% endraw %}

<!-- prettier-ignore-end -->
