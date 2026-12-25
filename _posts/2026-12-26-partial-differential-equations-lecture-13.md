---
layout: post
title: "PDEs and Applications 13: Vibrations in a Ball and Spherical Harmonics"
date: 2026-12-26 02:13:00 +0900
description: "구 내부의 진동을 구면좌표로 분리하고 구면조화함수와 Bessel 함수의 역할을 살펴본다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 13)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_13.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

Thus, we have our solution formula, with $$\sqrt{\lambda_{nm}}=\beta_{nm}$$:

$$
\begin{align*}
u(r,\theta,t)
&=\sum_{m=1}^{\infty}J_0(\beta_{0m}r)
\bigl(A_{0m}\cos(\beta_{0m}ct)+C_{0m}\sin(\beta_{0m}ct)\bigr)\\
&\quad+\sum_{m,n=1}^{\infty}J_n(\beta_{nm}r)
\bigl[(A_{nm}\cos n\theta+B_{nm}\sin n\theta)\cos(\beta_{nm}ct)\\
&\qquad
+(C_{nm}\cos n\theta+D_{nm}\sin n\theta)\sin(\beta_{nm}ct)\bigr],
\end{align*}
$$

if

$$
\begin{align*}
\phi(r,\theta)
&=\sum_{m=1}^{\infty}A_{0m}J_0(\beta_{0m}r)\\
&\quad+\sum_{m,n=1}^{\infty}J_n(\beta_{nm}r)
(A_{nm}\cos n\theta+B_{nm}\sin n\theta),
\end{align*}
$$

and

$$
\begin{align*}
\psi(r,\theta)
&=\sum_{m=1}^{\infty}c\beta_{0m}C_{0m}J_0(\beta_{0m}r)\\
&\quad+\sum_{m,n=1}^{\infty}c\beta_{nm}J_n(\beta_{nm}r)
(C_{nm}\cos n\theta+D_{nm}\sin n\theta).
\end{align*}
$$

How do we determine these coefficients? Use orthogonality with respect to the inner product over the disk $$D$$:

$$
(f,g)=\iint_D f\overline g\,dx\,dy
=\int_0^a\int_{-\pi}^{\pi}f(r,\theta)\overline{g(r,\theta)}\,r\,d\theta\,dr.
$$

The Bessel functions satisfy

$$
\int_0^a J_n(\beta_{nm}r)J_n(\beta_{np}r)\,r\,dr=0
\qquad\text{for }m\ne p.
$$

Therefore,

$$
\begin{align*}
A_{0m}
&=\frac{1}{2\pi j_{0m}}\int_0^a\int_{-\pi}^{\pi}
\phi(r,\theta)J_0(\beta_{0m}r)\,r\,d\theta\,dr,\\
A_{nm}
&=\frac{1}{\pi j_{nm}}\int_0^a\int_{-\pi}^{\pi}
\phi(r,\theta)J_n(\beta_{nm})\,r\cos n\theta\,d\theta\,dr.
\end{align*}
$$

and similarly for $$B_{nm}$$, $$C_{nm}$$, and $$D_{nm}$$. Here,

$$
j_{nm}=\int_0^a[J_n(\beta_{nm}r)]^2\,r\,dr
=\frac{a^2}{2}[J_n'(\beta_{nm}a)]^2.
$$

### 10.3 Solid Vibrations in a Ball

Let

$$
D=\{(x,y,z)\in\mathbb R^3:x^2+y^2+z^2<a^2\}.
$$

For the three-dimensional wave or diffusion equation on $$D$$ with homogeneous
Dirichlet boundary condition, we encounter the eigenvalue problem

$$
\begin{cases}
-\Delta v=\lambda v&\text{in }D,\\
v=0&\text{on }\partial D.
\end{cases}
$$

Since $$D$$ is a ball, it is convenient to introduce spherical coordinates:

$$
x=r\cos\phi\sin\theta,\qquad
y=r\sin\phi\sin\theta,\qquad
z=r\cos\theta,
$$

$$
0\le r\le a,\qquad 0\le\phi<2\pi,\qquad 0\le\theta\le\pi.
$$

The coordinates are periodic in $$\phi$$, but not in $$\theta$$.

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-13-spherical-coordinates.png" alt="Spherical coordinates for a point in a ball." width="225" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

Then, after tedious computation,

$$
\Delta v=v_{rr}+\frac2r v_r+\frac1{r^2}
\left[\frac1{\sin^2\theta}v_{\phi\phi}
+\frac1{\sin\theta}(\sin\theta\,v_\theta)_\theta\right].
$$

Separate the radial coordinate first by setting $$v=R(r)Y(\theta,\phi)$$. Then

$$
\underbrace{\lambda r^2+\frac{r^2R_{rr}+2rR_r}{R}}_{\text{a function of }r}
+\underbrace{\frac{\frac1{\sin^2\theta}Y_{\phi\phi}
+\frac1{\sin\theta}(\sin\theta\,Y_\theta)_\theta}{Y}}
_{\text{a function of }\theta,\phi}=0.
$$

Hence, for a constant $$\gamma$$,

$$
\frac{\frac1{\sin^2\theta}Y_{\phi\phi}
+\frac1{\sin\theta}(\sin\theta\,Y_\theta)_\theta}{Y}
=-\left(\lambda r^2+\frac{r^2R_{rr}+2rR_r}{R}\right)=-\gamma.
$$

This gives

$$
\begin{align*}
R_{rr}+\frac2rR_r+\left(\lambda-\frac\gamma{r^2}\right)R&=0,\\
\frac1{\sin^2\theta}Y_{\phi\phi}
+\frac1{\sin\theta}(\sin\theta\,Y_\theta)_\theta+\gamma Y&=0.
\end{align*}
$$

The substitution $$w(r)=\sqrt r\,R(r)$$ gives

$$
w_{rr}+\frac1r w_r+\left(\lambda-\frac{\gamma+\frac14}{r^2}\right)w=0.
$$

We impose the boundary conditions $$\vert w(0)\vert <\infty$$ and $$w(a)=0$$.
Once $$\gamma$$ is determined, the substitution
$$w(r)=\widetilde w(\sqrt\lambda\,r)$$ gives the solution

$$
w(r)=J_{\sqrt{\gamma+\frac14}}(\sqrt\lambda\,r),
$$

a Bessel function of order $$m=\sqrt{\gamma+1/4}$$. The $$\lambda$$'s are zeros of

$$
J_{\sqrt{\gamma+\frac14}}(\sqrt\lambda\,a)=0.
$$

See Section 10.5 for the details concerning Bessel functions.

For the angular factor, we require

<div class="overflow-auto" markdown="1">

$$
Y(\theta,\phi)\text{ to have period }2\pi\text{ in }\phi,
\qquad Y(\theta,\phi)\text{ to be finite at }\theta=0,\pi.
\tag{$\ast$}
$$

</div>

Solutions of

$$
\frac1{\sin^2\theta}Y_{\phi\phi}
+\frac1{\sin\theta}(\sin\theta\,Y_\theta)_\theta+\gamma Y=0
$$

with these conditions are called eigenfunctions of the spherical surface, or
<strong>spherical harmonics</strong>.

Now separate $$\theta$$ and $$\phi$$ by writing $$Y(\theta,\phi)=p(\theta)f(\phi)$$.
We obtain

$$
\underbrace{\frac{f''}{f}}_{\text{function in }\phi}
+\underbrace{\frac{\sin\theta(\sin\theta\,p_\theta)_\theta}{p}
+\gamma\sin^2\theta}_{\text{function in }\theta}=0,
$$

so that

$$
\frac{f''}{f}
=-\left(\frac{\sin\theta(\sin\theta\,p_\theta)_\theta}{p}
+\gamma\sin^2\theta\right)=-\alpha
$$

for a constant $$\alpha$$. Thus,

$$
f_{\phi\phi}+\alpha f=0,
\qquad f(\phi)\text{ has period }2\pi.
$$

It follows that

$$
\alpha\ge0,\qquad \alpha=m^2,\qquad m\in\mathbb N\cup\{0\},\qquad
f(\phi)=A\cos m\phi+B\sin m\phi.
$$

We may also use the complex form

$$
f(\phi)=Ae^{im\phi}+Be^{-im\phi},\qquad
e^{im\phi}=\cos m\phi+i\sin m\phi.
$$

The equation for $$p$$ becomes

$$
\frac1{\sin\theta}\frac{d}{d\theta}
\left(\sin\theta\frac{dp}{d\theta}\right)
+\left(\gamma-\frac{m^2}{\sin^2\theta}\right)p=0,
$$

with $$p$$ finite at $$\theta=0,\pi$$.
Introduce $$s=\cos\theta$$. Since

$$
\sin^2\theta=1-\cos^2\theta=1-s^2,\qquad \partial_\theta=-\sin\theta\,\partial_s,
$$

we obtain

<div class="overflow-auto" markdown="1">

$$
\frac{d}{ds}\left[(1-s^2)\frac{dp}{ds}\right]
+\left(\gamma-\frac{m^2}{1-s^2}\right)p=0,
\qquad p(s)\text{ finite at }s=\pm1.
\tag{$\ast\ast$}
$$

</div>

This is the Legendre equation, to be discussed in Section 10.6.
The endpoint conditions require

$$
\gamma=\ell(\ell+1),\qquad \ell\ge m,\qquad \ell\in\mathbb Z.
$$

For each $$\ell$$, a solution is the Legendre function

$$
P_\ell^m(s)=\frac{(-1)^m}{2^\ell\ell!}(1-s^2)^{m/2}
\frac{d^{\ell+m}}{ds^{\ell+m}}(s^2-1)^\ell.
$$

Therefore, the separated eigenfunctions have the form

$$
v=R(r)p(\theta)f(\phi)
=\frac{J_{\ell+1/2}(\sqrt\lambda\,r)}{\sqrt r}
P_\ell^m(\cos\theta)(A\cos m\phi+B\sin m\phi),
$$

since

$$
\sqrt{\gamma+\frac14}
=\sqrt{\ell(\ell+1)+\frac14}=\ell+\frac12.
$$

The homogeneous Dirichlet condition gives

$$
J_{\ell+1/2}(\sqrt\lambda\,a)=0.
$$

For each $$\ell$$, there is a sequence

$$
0<\lambda_{\ell1}<\lambda_{\ell2}<\cdots,
\qquad J_{\ell+1/2}(\sqrt{\lambda_{\ell j}}\,r)=0
\quad(j=1,2,\ldots).
$$

Introduce $$Ae^{im\phi}+Be^{-im\phi}$$ instead of
$$A\cos m\phi+B\sin m\phi$$. Then

$$
v_{\ell mj}(r,\theta,\phi)
=\frac{J_{\ell+1/2}(\sqrt{\lambda_{\ell j}}\,r)}{\sqrt r}
P_\ell^{|m|}(\cos\theta)e^{im\phi}
$$

for the eigenfunctions.

<div class="real-analysis-statement" markdown="1">

**Example 1.**

Consider

$$
\begin{cases}
\partial_t u=k\Delta u&\text{in }D=\{x^2+y^2+z^2<a^2\},\\
u=0&\text{on }\partial D,\\
u(x,0)=g(x).&
\end{cases}
$$

The solution is

$$
u(x,t)=u(r,\theta,\phi,t)
=\sum_{\ell=0}^{\infty}\sum_{j=1}^{\infty}\sum_{m=-\ell}^{\ell}
A_{\ell mj}e^{-k\lambda_{\ell j}t}
\frac{J_{\ell+1/2}(\sqrt{\lambda_{\ell j}}\,r)}{\sqrt r}
P_\ell^{|m|}(\cos\theta)e^{im\phi},
$$

where

$$
A_{\ell mj}
=\frac{\langle g,v_{\ell mj}\rangle}{\langle v_{\ell mj},v_{\ell mj}\rangle}
=\frac{\iiint_D\overline{v_{\ell mj}(x)}g(x)\,dx}
{\iiint_D|v_{\ell mj}(x)|^2\,dx}.
$$

This follows from the orthogonality relations

$$
\begin{align*}
\int_0^{2\pi}e^{im\phi}e^{-im'\phi}\,d\phi&=0&&\text{if }m\ne m',\\
\int_0^\pi P_\ell^m(\cos\theta)P_{\ell'}^m(\cos\theta)
\sin\theta\,d\theta&=0&&\text{if }\ell\ne\ell',\\
\int_0^a J_{\ell+1/2}(\sqrt{\lambda_{\ell j}}\,r)
J_{\ell+1/2}(\sqrt{\lambda_{\ell j'}}\,r)\,r\,dr&=0
&&\text{if }j\ne j'.
\end{align*}
$$

Also,

$$
\begin{align*}
\int_0^\pi[P_\ell^m(\cos\theta)]^2\sin\theta\,d\theta
&=\frac2{2\ell+1}\frac{(\ell+m)!}{(\ell-m)!},\\
\int_0^a[J_{\ell+1/2}(\sqrt{\lambda_{\ell j}}\,r)]^2r\,dr
&=\frac{a^2}{2}[J_{\ell+1/2}'(\sqrt{\lambda_{\ell j}}\,a)]^2.
\end{align*}
$$

That is,

$$
A_{\ell mj}
=\frac{\langle g,v_{\ell mj}\rangle}
{\displaystyle\frac{4\pi}{2\ell+1}
\frac{(\ell+m)!}{(\ell-m)!}
\frac{a^2}{2}[J_{\ell+1/2}'(\sqrt{\lambda_{\ell j}}\,a)]^2}.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Remark (Spherical harmonics).**

Write

$$
\Delta_{S^2}
=\frac1{\sin^2\phi}\partial_{\phi\phi}
+\frac1{\sin\theta}\partial_\theta(\sin\theta\,\partial_\theta),
$$

that is,

$$
\Delta_{S^2}F(\theta,\phi)
=\frac1{\sin^2\phi}F_{\phi\phi}
+\frac1{\sin\theta}\partial_\theta(\sin\theta\,F_\theta).
$$

This is the <strong>Laplace–Beltrami operator</strong> on $$S^2$$. Then

$$
Y_\ell^m(\theta,\phi)=P_\ell^{|m|}(\cos\theta)e^{im\phi},
\qquad 0\le\ell<\infty,\quad |m|\le\ell,
$$

are its eigenfunctions:

$$
-\Delta_{S^2}Y_\ell^m=\gamma Y_\ell^m.
$$

They span the space of square integrable functions on $$S^2$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Theorem.**

Every $$F\in L^2(S^2)$$ has the series expansion

$$
F=\sum_{\ell=0}^{\infty}\sum_{m=-\ell}^{\ell}f_{\ell m}Y_\ell^m,
\qquad
f_{\ell m}=\frac{\langle f_{\ell m},Y_\ell^m\rangle}
{\langle Y_\ell^m,Y_\ell^m\rangle}.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Example 2 (Laplace equation on the ball).**

Consider

$$
\Delta u=0\quad\text{in }D=\{x^2+y^2+z^2<a^2\},
\qquad u=g\quad\text{on }\partial D.
$$

Separate variables by $$u=R(r)Y(\theta,\phi)$$. Then

$$
\underbrace{\frac{r^2R_{rr}+2rR_r}{R}}_{\gamma}
+\underbrace{\frac{\Delta_{S^2}Y}{Y}}_{-\gamma}=0,
$$

so that

$$
R_{rr}+\frac2rR_r-\frac\gamma{r^2}R=0,
\qquad -\Delta_{S^2}Y=\gamma Y,\qquad \gamma=\ell(\ell+1).
$$

Consider $$R(r)=r^\alpha$$. This gives

$$
\alpha(\alpha-1)+2\alpha-\gamma=\alpha^2+\alpha-\gamma=0,
$$

$$
0=(\alpha-\ell)(\alpha+\ell+1).
$$

Since $$R$$ is required to be bounded near $$r=0$$, we choose $$\alpha=\ell$$. Thus,

$$
u_{\ell m}(r,\theta,\phi)=r^\ell P_\ell^{|m|}(\cos\theta)e^{im\phi},
$$

and

$$
u(r,\theta,\phi)
=\sum_{\ell=0}^{\infty}\sum_{m=-\ell}^{\ell}
A_{\ell m}r^\ell P_\ell^m(\cos\theta)e^{im\phi}.
$$

Since $$g=u(a,\theta,\phi)$$, the coefficients are

$$
A_{\ell m}=\frac1{a^\ell}
\frac{\langle g,P_\ell^m e^{im\phi}\rangle_{S^2}}
{\langle P_\ell^m e^{im\phi},P_\ell^m e^{im\phi}\rangle_{S^2}}.
$$

</div>

### 10.5 Bessel Functions

Consider Bessel's equation

$$
\frac{d^2u}{dz^2}+\frac1z\frac{du}{dz}
+\left(1-\frac{s^2}{z^2}\right)u=0,\qquad s>0.
$$

Seek a solution of the form

$$
u(z)=z^\alpha\sum_{k=0}^{\infty}a_kz^k.
$$

Then, plugging the form into the equation gives

$$
\alpha=\pm s,\qquad a_k=0\quad\text{for odd }k,
$$

and

$$
a_k=-\frac{a_{k-2}}{(\alpha+k)^2-s^2}\qquad(k:\text{ even}).
$$

We mostly focus on $$\alpha=s$$. Then, by choosing

$$
a_0=\frac1{2^s\Gamma(s+1)},
$$

where the Gamma function is

$$
\Gamma(z)=\int_0^\infty t^{z-1}e^{-t}\,dt,
\qquad \operatorname{Re}z>0.
$$

one obtains

$$
a_{2j}=\frac{(-1)^j}{2^{2j+s}\Gamma(j+1)\Gamma(j+s+1)},
$$

using the property

$$
\Gamma(s+1)=s\Gamma(s)
\quad\Longrightarrow\quad
\Gamma(1)=1,\qquad \Gamma(n+1)=n!\quad\text{if }n\in\mathbb N.
$$

Thus, a solution is

$$
J_s(z)=\sum_{j=0}^{\infty}
\frac{(-1)^j}{\Gamma(j+1)\Gamma(j+s+1)}
\left(\frac z2\right)^{2j+s},
$$

which is finite near $$z=0$$. The other solution is denoted by $$J_{-s}(z)$$, which is unbounded near $$z=0$$.

<div class="real-analysis-statement" markdown="1">

**Property 1 (Zeros).**

Let $$s>0$$ and consider $$J_s(z)$$.

<ol markdown="1">

<li markdown="1">

There are infinitely many positive zeros
$$0<z_1<z_2<\cdots$$, as follows from its asymptotic behavior.

</li>

<li markdown="1">

Every positive zero is simple: if $$J_s(z^*)=0$$ with $$z^*>0$$, then
$$J_s'(z^*)\ne0$$.

</li>

</ol>

</div>

<div class="real-analysis-proof" markdown="1">

**Proof of simplicity.**

The equation is

$$
z^2J_s''(z)+zJ_s'(z)+(z^2-s^2)J_s(z)=0.
$$

Assume for a contradiction that $$J_s(z^*)=J_s'(z^*)=0$$. Then

$$
0=(z^*)^2J_s''(z^*)+z^*J_s'(z^*)+((z^*)^2-s^2)J_s(z^*)
=(z^*)^2J_s''(z^*),
$$

so $$J_s''(z^*)=0$$. Differentiating the equation gives

$$
z^2J_s^{(3)}(z)+\underbrace{(2z+1)J_s''(z)+(3+z^2-s^2)J_s'(z)+2zJ_s(z)}_{0\text{ at }z=z^*}=0.
$$

Hence $$J_s^{(3)}(z^*)=0$$. We also get $$J_s^{(n)}(z^*)=0$$ for any $$n\in\mathbb N$$, which implies $$J_s(z)\equiv0$$, a contradiction.

Actually, uniqueness of solutions to the ODE gives the assertion, since near $$z=z^*$$
the coefficients of

$$
J_s''+\frac1zJ_s'+\left(1-\frac{s^2}{z^2}\right)J_s=0
$$

are smooth, with $$J_s(z^*)=J_s'(z^*)=0$$.

∎

</div>

{% endraw %}

<!-- prettier-ignore-end -->
