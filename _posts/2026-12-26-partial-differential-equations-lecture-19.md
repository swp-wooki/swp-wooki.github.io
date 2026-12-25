---
layout: post
title: "PDEs and Applications 19: Fourier Transforms and Source Functions"
date: 2026-12-26 02:19:00 +0900
description: "Green 함수를 다시 살펴보고 Fourier 변환의 성질과 기본해를 구하는 방법을 정리한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 19)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_19.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

<strong>Final:</strong> December 14th (Mon), 14:30–15:45.

Chapters 10, 12, 13, 14.

### 12.2 Green's Function, Revisited

Consider

$$
W(x):=
\begin{cases}
-\dfrac1{2\pi}\log|x|,&d=2,\\[5pt]
\dfrac{C_d}{|x|^{d-2}},&d\ge3.
\end{cases}
$$

Then $$\Delta W=0$$ when $$x\ne0$$. This is Green's function, or the fundamental
solution to $$-\Delta W=\delta_0$$. That is,

$$
(-\Delta W,\psi):=(W,-\Delta\psi)=\psi(0)
\qquad\text{for any test function }\psi\in\mathcal D(\mathbb R^d),
$$

once we identify

$$
(W,\psi)=\int_{\mathbb R^d}W(x)\psi(x)\,dx.
$$

To see this,

$$
\int_{\mathbb R^d}W(x)(-\Delta\psi)(x)\,dx
=
\left(
\underbrace{\int_{|x|<\varepsilon}}_{\mathrm I}
+\underbrace{\int_{\varepsilon\le|x|\le R}}_{\mathrm{II}}
+\underbrace{\int_{|x|>R}}_{\mathrm{III}}
\right)\square.
$$

Since $$\psi$$ is a test function, there is $$R^*$$ such that $$\psi(x)=0$$
whenever $$\vert x\vert >R^*$$. Taking $$R>2R^*$$, we have $$\mathrm{III}=0$$.
For $$\mathrm{II}$$,

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-19-green-second-term.png" alt="Integration by parts on the annulus and the limiting inner boundary term." width="446" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

Hence, as $$\varepsilon\to0$$, one has $$(W,-\Delta\psi)=\psi(0)$$.
Any solution to $$-\Delta u=f$$ is given by

$$
u=W*f
$$

if $$f$$ is $$C^1$$ and compactly supported.

### 12.3 Fourier Transform

<div class="real-analysis-statement" markdown="1">

**Definition.**

For an integrable function $$f$$, that is, $$\int_{\mathbb R}\vert f(x)\vert \,dx<\infty$$,
define

$$
\widehat f(\xi):=\int_{\mathbb R}f(x)e^{-i\xi x}\,dx,
\qquad \xi\in\mathbb R,
$$

called the Fourier transform of $$f$$. Since

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-19-fourier-bound.png" alt="The absolute value of the Fourier transform is bounded by the integral of the absolute value of f." width="152" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

$$\widehat f$$ is well-defined.

</div>

<div class="real-analysis-statement" markdown="1">

**Remark.**

For $$f\in\mathcal D(\mathbb R)$$,

$$
f(x)=\frac1{2\pi}\int_{\mathbb R}\widehat f(\xi)e^{i\xi x}\,d\xi
\qquad\text{(Fourier inversion formula)}.
$$

It holds if both $$f$$ and $$\widehat f$$ are integrable.

</div>

<div class="table-responsive">
<table class="table table-sm">
<thead><tr><th>\(f(x)\)</th><th>\(\widehat f(\xi)\)</th></tr></thead>
<tbody>
<tr><td>\(\delta_0\)</td><td>\(1\)</td></tr>
<tr><td colspan="2">\(\text{i.e., if }\{\psi_n\}\subseteq\mathcal D(\mathbb R) \text{ converges to }\delta_0,\quad\widehat{\psi_n}\to1.\)</td></tr>
<tr><td>\(H(a-\vert x\vert )\)</td><td>\(\displaystyle\frac2\xi\sin a\xi\)</td></tr>
<tr><td>\(e^{-a\vert x\vert }\quad(a&gt;0)\)</td><td>\(\displaystyle\frac{2a}{a^2+\xi^2}\)</td></tr>
<tr><td>\(H(x)\)</td><td>\(\displaystyle\pi\delta(\xi)+\frac1{i\xi}\)</td></tr>
<tr><td>\(\operatorname{sgn}(x)=H(x)-H(-x)\)</td><td>\(\displaystyle\frac2{i\xi}\)</td></tr>
<tr><td>\(1\)</td><td>\(2\pi\delta(\xi)\)</td></tr>
<tr><td>\(\displaystyle e^{-x^2/2}\)</td><td>\(\displaystyle\sqrt{2\pi}\,e^{-\vert \xi\vert ^2/2}\)</td></tr>
<tr><td>\(\displaystyle\frac{df}{dx}\)</td><td>\(i\xi\widehat f(\xi)\)</td></tr>
<tr><td>\(xf(x)\)</td><td>\(\displaystyle i\frac{d\widehat f}{d\xi}\)</td></tr>
<tr><td>\(f(x-a)\)</td><td>\(e^{-ia\xi}\widehat f(\xi)\)</td></tr>
<tr><td>\(e^{iax}f(x)\)</td><td>\(\widehat f(\xi-a)\)</td></tr>
<tr><td>\(f(ax)\)</td><td>\(\displaystyle\frac1{\vert a\vert }\widehat f\left(\frac{\xi}{\vert a\vert }\right) \quad(a\ne0)\)</td></tr>
</tbody>
</table>
</div>

<div class="real-analysis-statement" markdown="1">

**Remark.**

$$
\begin{align*}
\delta(x-a)&\longmapsto e^{-ia\xi}=\cos a\xi+i\sin a\xi,\\
\frac12\delta(x+a)+\frac12\delta(x-a)
&\longmapsto\frac12e^{ia\xi}+\frac12e^{-ia\xi}=\cos a\xi.
\end{align*}
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Proposition (Plancherel's Theorem).**

$$
\int_{\mathbb R}f(x)\overline{g(x)}\,dx
=\frac1{2\pi}\int_{\mathbb R}
\widehat f(\xi)\overline{\widehat g(\xi)}\,d\xi.
$$

Consequently,

$$
\int_{\mathbb R}|f(x)|^2\,dx
=\frac1{2\pi}\int_{\mathbb R}|\widehat f(\xi)|^2\,d\xi
\qquad\text{(Parseval's identity)}.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Remark (Convolution).**

For integrable $$f,g$$, define

$$
(f*g)(x):=\int_{\mathbb R}f(x-y)g(y)\,dy.
$$

Then

$$
\widehat{f*g}(\xi)=\widehat f(\xi)\widehat g(\xi),
\qquad \widehat f*\widehat g=\widehat{fg}.
$$

</div>

<strong>Generalization.</strong>
Let $$f(x)$$ be integrable on $$\mathbb R^d$$. For $$\xi\in\mathbb R^d$$,

$$
\widehat f(\xi):=\frac1{(2\pi)^d}
\int_{\mathbb R^d}f(x)e^{-i\xi\cdot x}\,dx.
$$

All the properties similar to the one-dimensional case hold:

$$
\partial_{x_j}f\longmapsto i\xi_j\widehat f(\xi).
$$

### 12.4 Source Functions

$$
S_t=S_{xx}\qquad(x\in\mathbb R,\ t>0),
\qquad S(x,0)=\delta(x).
$$

Here $$S(x,t)\to\delta_0$$, and $$\widehat S(\xi,0)=1$$.
Taking the Fourier transform gives

$$
\frac{\partial}{\partial t}\widehat S
=(i\xi)^2\widehat S=-|\xi|^2\widehat S,
\qquad \widehat S=\widehat S(\xi,t).
$$

For fixed $$\xi$$, this is an ODE, $$f'=af$$. Thus,

$$
\widehat S(\xi,t)
=\widehat S(\xi,0)e^{-|\xi|^2t}=e^{-|\xi|^2t}.
$$

Use

$$
\widehat{f(ax)}=\frac1a\widehat f\left(\frac\xi a\right)
\qquad\text{for }a>0,
$$

or equivalently,

$$
\widehat{af(ax)}=\widehat f\left(\frac\xi a\right).
$$

Choose $$a=1/\sqrt t$$. The factor $$1/(2\pi)$$ should be considered. Then

$$
S(x,t)=\frac1{\sqrt{4\pi t}}e^{-x^2/(4t)}
$$

by the uniqueness of the Fourier transform.

<strong>Wave equation.</strong>

$$
S_{tt}=c^2S_{xx},\qquad S(x,0)=0,\qquad S_t(x,0)=\delta(x).
$$

Hence,

$$
\frac{\partial^2}{\partial t^2}\widehat S
=-c^2|\xi|^2\widehat S,\qquad
\widehat S(\xi,0)=0,\qquad\widehat S_t(\xi,0)=1.
$$

Therefore,

$$
\widehat S(\xi,t)=A\cos(c|\xi|t)+B\sin(c|\xi|t),
$$

and

$$
0=\widehat S(\xi,0)=A,\qquad
1=\frac{\partial\widehat S}{\partial t}(\xi,0)=c|\xi|B.
$$

Thus,

$$
\widehat S(\xi,t)=\frac{\sin c|\xi|t}{c|\xi|}
=\frac{e^{ic|\xi|t}-e^{-ic|\xi|t}}{2ic|\xi|}.
$$

Here,

$$
\widehat{\operatorname{sgn}(x)}=\frac2{i\xi},
\qquad \widehat{f(x-a)}=e^{-ia\xi}\widehat f(\xi).
$$

From this, one deduces

$$
S(x,t)=\frac{\operatorname{sgn}(x+ct)-\operatorname{sgn}(x-ct)}{4c}
=
\begin{cases}
0,&|x|>ct>0,\\[3pt]
\dfrac1{2c},&|x|<ct,
\end{cases}
$$

or

$$
S(x,t)=\frac{H(c^2t^2-x^2)}{2c}.
$$

For three dimensions,

$$
S_{tt}=c^2\Delta S,\qquad S(x,0)=0,\qquad S_t(x,0)=\delta_0.
$$

Then

$$
\begin{align*}
\frac{\partial^2}{\partial t^2}\widehat S
&=c^2\widehat{\partial_x^2S+\partial_y^2S+\partial_z^2S}\\
&=c^2\bigl((i\xi_1)^2+(i\xi_2)^2+(i\xi_3)^2\bigr)\widehat S
=-c^2|\xi|^2\widehat S,
\qquad \xi=(\xi_1,\xi_2,\xi_3).
\end{align*}
$$

That is,

$$
\widehat S(\xi,t)=\frac{\sin c|\xi|t}{c|\xi|}.
$$

Use spherical coordinates in which $$x$$ points in the positive $$z$$-direction.
<span>$$\quad\Rightarrow\xi\cdot x={}$$</span>

$$
\begin{align*}
S(x,t)
&=\frac1{(2\pi)^3}\int_{\mathbb R^3}
\frac{\sin c|\xi|t}{c|\xi|}e^{i\xi\cdot x}\,d\xi\\
&=\frac1{(2\pi)^3}
\int_0^\infty\int_0^{2\pi}\int_0^\pi
\frac{\sin crt}{cr}e^{ir|x|\cos\theta}
r^2\sin\theta\,d\theta\,d\phi\,dr\\
&=\frac1{2\pi^2c|x|}
\int_0^\infty\sin crt\,\sin r|x|\,dr.
\end{align*}
$$

Here,

$$
\sin crt=\frac{e^{icrt}-e^{-icrt}}{2i},
\qquad
\sin r|x|=\frac{e^{ir|x|}-e^{-ir|x|}}{2i}.
$$

Thus,

$$
\begin{align*}
S(x,t)
&=\frac1{8\pi^2c|x|}
\int_{-\infty}^{\infty}
\bigl(e^{ir(ct-|x|)}-e^{ir(ct+|x|)}\bigr)\,dr\\
&=\frac1{4\pi c|x|}
\bigl[\delta(ct-|x|)-\delta(ct+|x|)\bigr].
\end{align*}
$$

{% endraw %}

<!-- prettier-ignore-end -->
