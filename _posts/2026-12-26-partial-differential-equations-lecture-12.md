---
layout: post
title: "PDEs and Applications 12: Drumhead Vibrations and Bessel’s Equation"
date: 2026-12-26 02:12:00 +0900
description: "원형 막의 진동을 극좌표로 표현하고 Bessel 함수의 영점으로 진동 모드를 구한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 12)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_12.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

### 10.2 Vibration of a Drumhead

Let

$$
D=\{x^2+y^2<a^2\}
$$

be a membrane stretched across the top of a circular drum.

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-12-drumhead.png" alt="The circular drumhead D." width="152" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

The displacement satisfies

$$
\begin{cases}
u_{tt}=c^2(u_{xx}+u_{yy}) & \text{in }D,\\
u=0 & \text{on }\partial D,\\
u,\ u_t\text{ are given} & \text{at }t=0.
\end{cases}
$$

Due to the shape of the domain, introduce polar coordinates:

$$
(x,y)\longleftrightarrow(r\cos\theta,r\sin\theta),
\qquad r=\sqrt{x^2+y^2},\qquad
\theta=\tan^{-1}\left(\frac yx\right).
$$

Rather than regarding $$u$$ as $$u(x,y)$$, regard it as
$$u(r\cos\theta,r\sin\theta)$$.
The chain rule gives

$$
\begin{align*}
u_r
&=u_x\frac{\partial x}{\partial r}
+u_y\frac{\partial y}{\partial r}
=\cos\theta\,u_x+\sin\theta\,u_y,\\
u_{rr}
&=\cos^2\theta\,u_{xx}+\sin^2\theta\,u_{yy}
+2\cos\theta\sin\theta\,u_{xy},\\
u_\theta
&=u_x\frac{\partial x}{\partial\theta}
+u_y\frac{\partial y}{\partial\theta}
=-r\sin\theta\,u_x+r\cos\theta\,u_y,\\
u_{\theta\theta}
&=r^2\sin^2\theta\,u_{xx}+r^2\cos^2\theta\,u_{xx}
-2r^2\cos\theta\sin\theta\,u_{xy}\\
&\qquad-r\cos\theta\,u_x-r\sin\theta\,u_y.
\end{align*}
$$

Therefore,

$$
\begin{align*}
\frac1{r^2}u_{\theta\theta}+u_{rr}
&=u_{xx}+u_{yy}
-\frac1r\bigl(\cos\theta\,u_x+\sin\theta\,u_y\bigr)\\
&=u_{xx}+u_{yy}-\frac1r u_r.
\end{align*}
$$

In polar coordinates, the wave equation becomes

$$
c^{-2}u_{tt}=u_{rr}+\frac1r u_r+\frac1{r^2}u_{\theta\theta}.
$$

Separate variables:

$$
u(r,\theta,t)=R(r)\Theta(\theta)T(t).
$$

Then

$$
\frac{T''}{c^2T}
=\frac{R''}{R}+\frac{R'}{rR}+\frac{\Theta''}{r^2\Theta}
=-\lambda,
$$

and

$$
\frac{\Theta''}{\Theta}
=r^2\left(-\lambda-\frac{R''}{R}-\frac{R'}{rR}\right)
=-\gamma,
$$

where $$\lambda,\gamma$$ are constants. Thus,

$$
\begin{cases}
T''+c^2\lambda T=0,\\
\Theta''+\gamma\Theta=0,\\
R''+\dfrac1rR'+\left(\lambda-\dfrac\gamma{r^2}\right)R=0.
\end{cases}
$$

The separated factors are

$$
T=C_n\cos(\sqrt{\lambda_{nm}}ct)+D_n\sin(\sqrt{\lambda_{nm}}ct),
$$

$$
\Theta(r)=A_n\cos n\theta+B_n\sin n\theta,
\qquad R(r)=J_n(\sqrt{\lambda_{nm}}r).
$$

Since $$\Theta$$ comes from the angular part of polar coordinates, it satisfies
the periodic boundary condition

$$
\Theta(\theta+2\pi)=\Theta(\theta).
$$

Thus, $$\gamma\ge0$$.

<ol markdown="1">

<li markdown="1">

If $$\gamma=0$$, then $$\Theta(\theta)=A+B\theta$$, but periodicity
requires $$B=0$$. Write this constant solution as

$$
\Theta(\theta)=\frac12A_0.
$$

</li>

<li markdown="1">

If $$\gamma>0$$, then

$$
\Theta(\theta)=A\cos(\sqrt\gamma\,\theta)
+B\sin(\sqrt\gamma\,\theta).
$$

Its period is $$2\pi/\sqrt\gamma$$, so $$2\pi$$-periodicity requires
$$\sqrt\gamma=n$$ for some $$n\in\mathbb N$$. Hence

$$
\Theta(\theta)=A_n\cos(n\theta)+B_n\sin(n\theta).
$$

</li>

</ol>

Hence, it remains to find $$\lambda$$ and $$R$$ for each $$n\in\mathbb N$$:

$$
R_{rr}+\frac1rR_r+\left(\lambda-\frac{n^2}{r^2}\right)R=0,
\qquad R(a)=0.
$$

We also impose $$\vert R(0)\vert <\infty$$. Here $$\lambda>0$$.
If $$\lambda=0$$, the condition $$R(a)=0$$ yields a trivial solution, and $$\lambda$$
cannot be nonnegative since it is a homogeneous Dirichlet problem.

Changing the scale by $$\rho=\sqrt\lambda\,r$$ gives

$$
R_{\rho\rho}+\frac1\rho R_\rho
+\left(1-\frac{n^2}{\rho^2}\right)R=0.
$$

This is <strong>Bessel's differential equation of order $$n$$</strong>.

#### Bessel's Equation

For this equation, $$\rho=0$$ is a regular singular point. Near a regular singular
point, seek a solution of the form

$$
R(\rho)=\rho^\alpha\sum_{l=0}^{\infty}a_l\rho^l,
\qquad a_0\ne0.
$$

If $$a_0=0$$, find the smallest $$n$$ such that $$a_n\ne0$$, replace $$\alpha$$ by
$$\alpha+n$$, and set $$b_l\coloneq a_{n+l}$$.

Substitution gives

$$
\rho^\alpha\sum_{l=0}^{\infty}
\left[(\alpha+l)(\alpha+l-1)a_l\rho^{l-2}
+(\alpha+l)a_l\rho^{l-2}
+a_l\rho^l-n^2a_l\rho^{l-2}\right]=0.
$$

For the third term, change the index:

$$
\rho^\alpha\sum_{l=2}^{\infty}a_{l-2}\rho^{l-2}.
$$

Comparing coefficients, we obtain

$$
\begin{align*}
l=0:\quad&[\alpha(\alpha-1)+\alpha-n^2]a_0=0
&&\text{(coefficient of }\rho^{\alpha-2}\text{)},\\
l=1:\quad&[(\alpha+1)\alpha+\alpha+1-n^2]a_1=0
&&\text{(coefficient of }\rho^{\alpha-1}\text{)},\\
l\ge2:\quad&
\bigl[\underbrace{(\alpha+l)(\alpha+l-1)+\alpha+l-n^2}
_{=(\alpha+l)^2-n^2}\bigr]a_l+a_{l-2}=0.
\end{align*}
$$

Since $$a_0\ne0$$, the first equation yields

$$
\alpha(\alpha-1)+\alpha-n^2=0,
\qquad\alpha=\pm n.
$$

The $$l=1$$ equation becomes $$[(\alpha+1)^2-n^2]a_1=0$$, and hence $$a_1=0$$.
For $$l\ge2$$, the recurrence is

$$
a_l=-\frac{a_{l-2}}{(\alpha+l)^2-n^2}
=-\frac{a_{l-2}}{l(l+2n)}.
$$

The choice $$\alpha=n$$ causes no problem in constructing the coefficients,
but if $$\alpha=-n$$, it becomes bothersome.
Consider only $$\alpha=n$$. Then $$a_l=0$$ for odd $$l$$, and

$$
\begin{align*}
a_2
&=-\frac{a_0}{2(2+2n)}
=-\frac{a_0}{2^2(n+1)},\\
a_4
&=-\frac{a_2}{4(4+2n)}
=-\frac{a_2}{2^2\cdot2(n+2)}
=\frac{a_0}{2^4\cdot2(n+1)(n+2)},\\
a_6
&=-\frac{a_4}{6(6+2n)}
=-\frac{a_4}{2^2\cdot3(n+3)}
=-\frac{a_0}{2^6\cdot3!(n+1)(n+2)(n+3)},\\
&\vdots\\
a_{2j}
&=\frac{(-1)^j a_0}{2^{2j}j!(n+1)(n+2)\cdots(n+j)}.
\end{align*}
$$

Set $$a_0=2^{-n}/n!$$. We obtain

$$
\begin{align*}
J_n(\rho)
&=\rho^n\sum_{j=0}^{\infty}
\frac{(-1)^ja_0\rho^{2j}}
{2^{2j}j!(n+1)(n+2)\cdots(n+j)}\\
&=\frac{\rho^n}{2^n}\sum_{j=0}^{\infty}
\frac{(-1)^j\rho^{2j}}{2^{2j}j!(n+j)!}\\
&=\sum_{j=0}^{\infty}
\frac{(-1)^j(\rho/2)^{n+2j}}{j!(n+j)!}.
\end{align*}
$$

This is called the
<strong>Bessel function of the first kind of order $$n$$</strong>. It is bounded near $$\rho=0$$.

<div class="real-analysis-statement" markdown="1">

**Remark.**

The solution corresponding to $$\alpha=-n$$ is called the
<strong>Bessel function of the second kind of order $$n$$</strong>, which behaves like

$$
\rho^n\log\rho+C\rho^{-n}
$$

near $$\rho=0$$.

</div>

#### Eigenfunction Expansion

Set

$$
R(r)=J_n(\sqrt\lambda\,r).
$$

The boundary condition $$R(a)=0$$ requires

$$
J_n(\sqrt\lambda\,a)=0.
$$

The Bessel function has infinitely many positive simple roots. Hence, we can find
a sequence

$$
0<\lambda_{n1}<\lambda_{n2}<\cdots,
\qquad J_n(\sqrt{\lambda_{nm}}\,a)=0.
$$

Thus, the solution formula is

$$
\begin{align*}
u(r,\theta,t)
&=\sum_{m=1}^{\infty}J_0(\sqrt{\lambda_{0m}}\,r)
\left[A_{0m}\cos(c\sqrt{\lambda_{0m}}\,t)
+C_{0m}\sin(c\sqrt{\lambda_{0m}}\,t)\right]\\
&\quad+\sum_{m,n=1}^{\infty}J_n(\sqrt{\lambda_{nm}}\,r)
\Bigl[(A_{nm}\cos n\theta+B_{nm}\sin n\theta)
\cos(c\sqrt{\lambda_{nm}}\,t)\\
&\qquad +(C_{nm}\cos n\theta+D_{nm}\sin n\theta)
\sin(c\sqrt{\lambda_{nm}}\,t)\Bigr],
\end{align*}
$$

if

$$
\begin{align*}
\phi(r,\theta)
&=\sum_{m=1}^{\infty}A_{0m}J_0(\sqrt{\lambda_{0m}}\,r)\\
&\quad+\sum_{m,n=1}^{\infty}J_n(\sqrt{\lambda_{nm}}\,r)
(A_{nm}\cos n\theta+B_{nm}\sin n\theta),\\[5pt]
\text{and}\qquad\psi(r,\theta)
&=\sum_{m=1}^{\infty}c\sqrt{\lambda_{0m}}\,C_{0m}
J_0(\sqrt{\lambda_{0m}}\,r)\\
&\quad+\sum_{m,n=1}^{\infty}c\sqrt{\lambda_{nm}}
J_n(\sqrt{\lambda_{nm}}\,r)
(C_{nm}\cos n\theta+D_{nm}\sin n\theta).
\end{align*}
$$

{% endraw %}

<!-- prettier-ignore-end -->
