---
layout: post
title: "PDEs and Applications 18: Green’s Function"
date: 2026-12-26 02:18:00 +0900
description: "분포의 관점에서 Laplace 연산자의 기본해를 구하고 점원에 대한 해를 해석한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 18)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_18.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

### 12.2 Green's Function

Let $$\phi\in\mathcal D(\mathbb R^3)$$. The function $$W(x)=C/\vert x\vert$$ is integrable
near the origin. Write

$$
(f*g)(x):=\int_{\mathbb R^3}f(x-y)g(y)\,dy.
$$

The equation $$-\Delta u=\phi$$ has a unique solution $$u=W*\phi$$;
that is, $$-\Delta W=\delta$$.

For $$\psi\in\mathcal D(\mathbb R^3)$$, we can regard $$W$$ as a distribution:

$$
(W,\psi):=\int_{\mathbb R^3}W(x)\psi(x)\,dx.
$$

Thus,

$$
\begin{align*}
(-\Delta W,\psi)
&=\int_{\mathbb R^3}W(-\Delta\psi)\,dx\\
&=\int_{|x|<\varepsilon}\ \int_{\varepsilon<|x|<R}\
\int_{|x|>R}W(-\Delta\psi)\,dx\\
&=:\mathrm I+\mathrm {II}+\mathrm {III}.
\end{align*}
$$

With $$n=x/\vert x\vert$$ the outward unit normal, the first term is

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-18-green-first-term.png" alt="Estimate of the integral over the small ball as its radius tends to zero." width="371" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

That is, $$\mathrm I$$ vanishes as $$\varepsilon\to0$$.
Since $$-\Delta\psi$$ vanishes outside $$B(0,R^*)$$ for some $$R^*$$,
$$\mathrm {III}=0$$ as $$R\to\infty$$.

For the second term,

$$
\begin{align*}
\mathrm {II}
&=\int_{\partial B(0,\varepsilon)}
\frac{1}{|x|}\nabla\psi\cdot(-n)\,dS\\
&\quad+\underbrace{\int_{\partial B(0,R)}
\frac{1}{|x|}\nabla\psi\cdot\frac{x}{|x|}\,dS}
_{\to\,0\ \text{as }R\to\infty}\\
&\quad-\int_{\varepsilon\le |x|\le R}
\frac{1}{|x|^3}\nabla\psi\,dx.
\end{align*}
$$

For any $$\delta>0$$,

$$
\nabla\cdot\left(\frac{x}{|x|^3}\right)=0
\qquad\text{on }|x|>\delta.
$$

Thus,

$$
\begin{align*}
\mathrm {II}
&=-\int_{\partial B(0,\varepsilon)}
\frac{x}{|x|^3}\psi\cdot(-n)\,dS\\
&\quad-\int_{\partial B(0,R)}
\frac{x}{|x|^3}\psi\cdot\left(\frac{x}{|x|^3}\right)dS\\
&\quad+\text{terms to be cancelled}
+\text{terms that vanish as }R\to\infty.
\end{align*}
$$

Taking $$R=2R^*$$ gives

$$
\begin{align*}
(-\Delta W,\psi)
&=\int_{\partial B(0,\varepsilon)}
\frac{x}{|x|^3}\cdot\frac{x}{|x|}\psi\,dS+O(\varepsilon)
\qquad\left(\text{take }W=\frac{1}{4\pi|x|}\right)\\
&=\frac{4\pi}{4\pi\varepsilon^2}
\int_{\partial B(0,\varepsilon)}\psi\,dS
\longrightarrow 4\pi\psi(0)\qquad\text{as }\varepsilon\to\infty.
\end{align*}
$$

Hence

$$
(-\Delta W,\psi)=\psi(0)=(\delta,\psi)
\quad\Longrightarrow\quad
-\Delta(W*\psi)(x)=\psi(x)\qquad\text{for every }x.
$$

The function

$$
W(x):=\begin{cases}
-\dfrac{1}{2\pi}\log|x|, & d=2,\\[4pt]
\dfrac{C_d}{|x|^{d-2}}, & d\ge3
\end{cases}
$$

satisfies $$-\Delta W=\delta_0$$. It is called the fundamental solution
of the Poisson equation.

Next, consider

$$
S(x,t)=\frac{1}{\sqrt{4\pi t}}\,
e^{-\frac{|x|^2}{\Delta kt}}
\quad\Longrightarrow\quad S(x,t)\to\delta\quad\text{as }t\to0.
$$

Also, $$S_t=kS_{xx}$$ for $$t>0$$.
In this sense, we say that $$S$$ solves

$$
S_t=kS_{xx},\qquad S(x,0)=\delta.
$$

For the wave equation, consider

$$
S_{tt}=c^2\Delta S,\qquad S(x,0)=0,\qquad S_t(x,0)=\delta.
$$

In one dimension,

$$
u(x,t)=\frac{1}{2c}\int_{x-ct}^{x+ct}S_t(y,0)\,dy=(\delta,f_c),
$$

where

$$
f_c=\begin{cases}
\dfrac{1}{2c}, & [x-ct,x+ct],\\[3pt]
0, & \text{otherwise}.
\end{cases}
$$

This makes sense if $$0\in[x-ct,x+ct]$$. Thus,

$$
S(x,t)=\begin{cases}
\dfrac{1}{2c}, & |x|<ct,\\[3pt]
0, & \text{otherwise}.
\end{cases}
$$

That is, $$S(x,t)=\dfrac{1}{2c}H(c^2t^2-x^2)$$ if $$t>0$$.
It can be extended to $$t<0$$ so that

$$
S=\frac{1}{2c}H(c^2t^2-x^2)\operatorname{sgn}(t).
$$

In three and two dimensions, respectively, we have

$$
\begin{align*}
S(x,t)&=\frac{1}{2\pi c}\delta(c^2t^2-|x|^2)\operatorname{sgn}(t)
&&\text{(3D)},\\
S(x,t)&=\begin{cases}
\dfrac{1}{2\pi c}(c^2t^2-|x|^2)^{-1/2}, & |x|<ct,\\[3pt]
0, & \text{otherwise}.
\end{cases} &&\text{(2D)}.
\end{align*}
$$

{% endraw %}

<!-- prettier-ignore-end -->
