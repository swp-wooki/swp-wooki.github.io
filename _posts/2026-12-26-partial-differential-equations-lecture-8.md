---
layout: post
title: "PDEs and Applications 8: The Schrödinger Equation and the Harmonic Oscillator"
date: 2026-12-26 02:08:00 +0900
description: "공간에서의 확산과 자유입자의 운동을 살펴보고, 조화진동자의 에너지 준위와 고유함수를 구한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 8)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_8.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

<div class="real-analysis-statement" markdown="1">

**Remark (Inhomogeneous Wave Equation).**

Consider the following:

$$
\begin{align*}
u_{tt} &= c^2 \Delta u + f(x, t), \quad (x \in \mathbb{R}^3, t > 0) \\
u(x, 0) &= \phi(x), \quad u_t(x, 0) = \psi(x)
\end{align*}
$$

Once we write

$$
\left(\mathcal{S}(t)g\right)(x_0) \coloneq \frac{1}{4 \pi c^2 t} \int\int_{\partial B(x_0, ct)} g(x) dS,
$$

we can get

$$
u(x_0, t_0) = \mathcal{S}(t_0)\phi + \frac{\partial}{\partial t} \left(\mathcal{S}(t)\phi\right) \Big|_{t = t_0} + \int_{0}^{t} \mathcal{S}(t - s) f(x, s) ds
$$

and using the method of sperical means, set

$$
\overline{f}(r, t) = \frac{1}{4 \pi r^2} \int\int f(x, t) dS
$$

we have

$$
(\overline{u})_{tt} = c^2 (\overline{u})_{rr} + 2c^2 \frac{1}{r} (\overline{u})_r + \overline{f}
$$

which implies that

$$
v_{tt} = c^2 v_{rr} + r\overline{f}.
$$

Therefore, we can get

<div class="overflow-auto" markdown="1">

$$
\begin{align*}
u(x_0, t_0)
&= \mathcal{S}(t_0)\phi + \frac{\partial}{\partial t} \left(\mathcal{S}(t)\phi\right) \Big|_{t = t_0} + \int_{0}^{t} \mathcal{S}(t - s) f(x, s) ds \\
&= \text{initial data} + \int_{0}^{t} \frac{1}{4 \pi c^2 (t - s)} \int\int_{\{|\xi - x_0| = c(t-s)\}} f(\xi, s) dS_{\xi} ds \tag{$\ast$} \\
&= \text{initial data} + \frac{1}{4\pi c}\int_{0}^{t} \int\int_{\{|\xi - x_0| = c(t-s)\}} \frac{f(\xi, t - \frac{|\xi - x_0|}{c})}{|\xi - x_0|} dS_{\xi} ds \tag{$\ast\ast$}\\
&= \text{initial data} + \frac{1}{4\pi} \int\int\int_{\{|\xi-x_0 \leq ct\}} \frac{f(\xi, t - \frac{|\xi - x_0|}{c})}{|\xi - x_0|} d\xi \tag{$\ast\ast\ast$}.
\end{align*}
$$

</div>

Note the followings during the calculation:

<ul markdown="1">

<li style="list-style: none;" markdown="1">

<strong>($$\ast$$)</strong>  $$s = t - \frac{\vert \xi - x_0\vert }{c}$$

</li>

<li style="list-style: none;" markdown="1">

<strong>($$\ast\ast$$)</strong>  For here, $$dS_{\xi}$$ is the surface integral.

</li>

<li style="list-style: none;" markdown="1">

<strong>($$\ast\ast\ast$$)</strong>  For here, $$d\xi$$ is the 3-dimensional volume integral.

</li>

</ul>

</div>

### 9.4 The Diffusion and Schrödinger Equations

Consdier the following diffusion equation:

$$
\begin{align*}
u_t &= k \Delta u, \quad (x \in \mathbb{R}^3, t > 0) \\
u(x, 0) &= \phi(x)
\end{align*}
$$

<div class="real-analysis-statement" markdown="1">

**Theorem.**

For any bounded, continuous function $$\phi$$ which vanishes at infinity, the solution of the diffusion equation is given by

$$
u(x, t) = \frac{1}{(4\pi kt)^{3/2}} \int\int\int_{\mathbb{R}^3} e^{-\frac{|x - x'|^2}{4kt}} \phi(x') dx' \quad (\mathrel{=:} S *_x \phi)
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Wirte

$$
S(p, t) \coloneq \frac{1}{4\pi kt}^{1/2}e^{-\frac{p^2}{4kt}}.
$$

Let

$$
S_{3}(x, y, z, t) \coloneq S(x, t)S(y, t)S(z, t),
$$

then we can check

$$
\frac{\partial S_3}{\partial t} = k \Delta S_3 \quad \text{for } t > 0.
$$

Here, to check

$$
S *_x \phi \to \phi \quad \text{as } t \searrow 0,
$$

we see that

$$
\int\int\int S_3(x, t)dx = 1.
$$

For $$\phi$$ of the form

$$
\phi(x, y, z) = \phi_1(x)\phi_2(y)\phi_3(z),
$$

which $$\phi_i$$'s being continuous and bounded function, then

$$
\begin{align*}
&\lim_{t \to 0} \int\int\int S_3(x-x', t) \phi(x')dx' \\
&= \lim_{t \to 0} \left( \int S(x - x', t) \phi_1(x') dx' \cdot \int S(y - y', t) \phi_2(y') dy' \cdot \int S(z - z', t) \phi_3(z') dz' \right) \\
&= \phi_1(x) \phi_2(y) \phi_3(z) = \phi(x, y, z).
\end{align*}
$$

Since any continuous and bounded function in $$\mathbb{R}^d$$ can be approximated by a polynomial in $$(x_1, x_2, \cdots, x_d)$$ uniformly on each compact set $$K$$, (Stone-Weierstrass theorem), choose $$R > 0$$ so that

$$
\sup_{x \in \mathbb{R}^3 \setminus K} |\phi(x)| < \epsilon \quad \text{for } K = [-R, R]^3.
$$

Then for any $$\epsilon > 0$$, there exists $$\phi_{\epsilon}$$ such that

$$
\sup_{x \in K} = |\phi_{\epsilon}(x) - \phi(x)| < \epsilon
$$

where $$\phi_{\epsilon}$$ is a polynomial in $$(x_1, x_2, \cdots, x_d)$$.

Now we have

$$
\begin{align*}
S * \phi - \phi
&= S * (\phi_{\epsilon}\Big|_{K}) + S*\left((\phi_{\epsilon} - \phi)\Big|_{K}\right) + S*(\phi\Big|_{\mathbb{R}^3 \setminus K}) - \phi_{\epsilon}\Big|_{K} + (\phi_{\epsilon} - \phi)\Big|_{K} - \phi\Big|_{\mathbb{R}^3 \setminus K}
\end{align*}
$$

and note that

$$
S * (\phi_{\epsilon}\Big|_{K}) \to 0 \quad \text{and} \quad \phi_{\epsilon}\Big|_{K} \to 0
$$

Therefore,

$$
\limsup_{t \to 0} |(S * \phi - \phi)(x)| \leq 4\epsilon \implies S*\phi \to \phi \quad \text{as } t \searrow 0.
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Remark.**

If $$\phi$$ is integrable, that is, <span class="d-inline-block mw-100 overflow-auto align-middle">$$\int\int\int_{\mathbb{R}^3} \vert \phi(x)\vert  dx < \infty$$</span>, then

$$
\sup_{x}|u(x, t)| \leq Ct^{-3/2}
$$

where $$C$$ is independent of $$t$$.

</div>

### 9.2 Free Schrödinger Equation

Consider the following free Schrödinger equation:

$$
\begin{align*}
-i h u_t &= \frac{h^2}{2m} \Delta u, \quad (x \in \mathbb{R}^3, t > 0) \\
u(x, 0) &= \phi(x)
\end{align*}
$$

usually, we set $$m = h = 1$$ for simplicity, thence we have

$$
u(x, t) = \frac{1}{(2\pi i t)^{3/2}} \int\int\int e^{-\frac{|x - x'|^2}{2 i t}} \phi(x') dx'
$$

One may use principal branch cut,

$$
\log i = \frac{\pi}{2} i \implies i^{\frac{3}{2}} = e^{\frac{3}{2} \log i} = e^{\frac{3}{4}\pi i} = (-\frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2} i)
$$

For the actual rigorous derivation, one needs Fourier transform. Here, if one requires

$$
u(x, t) \to 0 \quad \text{as } |x| \to \infty,
$$

separtion of variables do not give a satisfactory answer.

### 9.3 Harmonic Oscillator

Consider the following harmonic oscillator:

$$
-i u_t = u_{xx} - x^2 u \quad (x \in \mathbb{R})
$$

Note first that we requre $$u \to 0$$ as $$x \to \pm \infty$$.

Here, we separte the variables; $$u(x, t) = T(t)v(x)$$ which yields

$$
-i \frac{T'}{T} = \frac{v'' - x^2 v}{v} = \lambda
$$

hence we have

$$
v'' + (\lambda - x^2)v = 0.
$$

The substitution

$$
v(x) = w(x) e^{-\frac{x^2}{2}} \implies w'' - 2x w' + (\lambda - 1)w = 0
$$

which is called the <strong>Hermite's differential equation</strong>. We solve it by the method of power series; set

$$
w(x) = \sum_{k=0}^{\infty} a_k x^k = a_0 \sum_{k=0}^{\infty} \frac{a_2k}{a_0} x^{2k} + a_1 \sum_{k=0}^{\infty} \frac{a_{2k+1}}{a_1} x^{2k+1}
$$

we can get

$$
\sum_{k=2}^{\infty} k(k-1)a_k x^{k-2} - \sum_{k=1}^{\infty} (2k - \lambda + 1)a_{k}x^k = 0.
$$

Since

$$
\sum_{k=2}^{\infty} k(k-1)a_k x^{k-2} = \sum_{k=0}^{\infty} (k+2)(k+1)a_{k+2} x^k,
$$

we have

$$
(k+2)(k+1)a_{k+2} - (2k - \lambda + 1)a_k = 0 \quad (k = 0, 1, 2, \cdots)
$$

Thus, if we fix $$a_0$$ and $$a_1$$, all the coefficients $$a_k$$ will be determined.

The special case is $$\lambda = 2m + 1$$ for some $$m \in \mathbb{N}\cup\{0\}$$. Indeed,

$$
(m+2)(m+1)a_{m+2} = (2m+1 - \lambda)a_m = 0 \quad \text{and} \quad (m+4)(m+3)a_{m+4} = (2m+3 - \lambda)a_{m+2} = 0
$$

implies that

$$
a_{m+2} = a_{m+4} = a_{m+6} = \cdots = 0.
$$

For such choice of $$\lambda$$, with one of $$a_0$$ or $$a_1$$ being zero, we obtain a sequence of polynomials, <sup id="note-ref-1"><a href="#note-1" aria-label="Footnote 1">1</a></sup> called <strong>Hermite polynomials</strong>.

$$
\begin{align*}
H_0(x) &= 1, \quad (\lambda = 2\cdot0, \: a_1 = 0) \\
H_1(x) &= x, \quad (\lambda = 3 = 2\cdot1 + 1, \: a_0 = 0) \\
H_2(x) &= 4x^2 - 2, \quad (\lambda = 5 = 2\cdot2 + 1, \: a_1 = 0)\\
\cdots
\end{align*}
$$

Here,

$$
\int_{-\infty}^{\infty} H_m(x)H_n(x)e^{-x^2} dx = 0 \quad (m \neq n)
$$

These are possible options for $$\lambda = 2m+1$$'s, and hence, set

$$
v_k(x) = H_k(x)e^{-\frac{x^2}{2}} \quad (k = 0, 1, 2, \cdots)
$$

It solves

$$
\frac{v_{k}'' - x^2 v_k}{v_k} = -(2k + 1)
$$

and vanishes at infinity, that is, $$v_k \to 0$$ as $$x \to \pm \infty$$.

Thus, corresponding solution is

$$
u_k = e^{-i(2k + 1)t}H_k(x)e^{-\frac{x^2}{2}} \quad (k = 0, 1, 2, \cdots)
$$

However, if $$\lambda \notin \{2k + 1 : k \in \mathbb{N} \cup \{0\}\}$$, then corresponding solutions $$v_\lambda$$ do not vanish at infinity, indeed, the corresponding solution behave almost like $$e^{x^2}$$ as $$x \to \infty$$.

## Footnotes

<ol markdown="1">

<li id="note-1" markdown="1">

When $$m$$ is even, we set $$a_1 = 0$$ and when $$m$$ is odd, we set $$a_0 = 0$$ to get Hermite polynomials.

<a href="#note-ref-1" aria-label="Back to reference 1">↩</a>

</li>

</ol>

{% endraw %}

<!-- prettier-ignore-end -->
