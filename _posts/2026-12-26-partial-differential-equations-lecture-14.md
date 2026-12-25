---
layout: post
title: "PDEs and Applications 14: Legendre Functions"
date: 2026-12-26 02:14:00 +0900
description: "Legendre 다항식의 성질과 생성함수를 살펴보고 연관 Legendre 함수로 확장한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 14)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_14.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

<div class="real-analysis-statement" markdown="1">

**Property 2 (Asymptotic behavior).**

As $$z\to\infty$$,

$$
J_s(z)=\sqrt{\frac2{\pi z}}
\cos\left(z-\frac{s\pi}{2}-\frac\pi4\right)+O(z^{-3/2}).
$$

That is,

$$
\left|z^{3/2}\left(J_s(z)-\sqrt{\frac2{\pi z}}
\cos\left(z-\frac{s\pi}{2}-\frac\pi4\right)\right)\right|
<\infty\quad\text{near infinity}.
$$

Stationary phase method:

$$
\begin{align*}
J_s(z)
&=\frac1\pi\int_0^\pi\cos(z\sin\theta-s\theta)\,d\theta
-\frac{\sin\pi s}{\pi}\int_0^\infty e^{-z\sinh t-st}\,dt,\\
J_s(z)
&=\frac{(z/2)^s}{\sqrt\pi\,\Gamma(s+\frac12)}
\int_{-1}^1 e^{izt}(1-t^2)^{s-1/2}\,dt,
\qquad s>-\frac12.
\end{align*}
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Property 3 (Recursion relations).**

$$
J_{s\pm1}(z)=\frac szJ_s(z)\mp J_s'(z),
\qquad J_{s-1}(z)+J_{s+1}(z)=\frac{2s}{z}J_s(z).
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Property 4 (Normalizing constants).**

$$
\int_0^a[J_s(z)]^2r\,dr
=\frac{a^2}{2}[J_s'(a)]^2+\frac{a^2-s^2}{2}[J_s(a)]^2.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Let $$u=J_s(z)$$. Bessel's equation can be written as

$$
(zu')'+z^{-1}(z^2-s^2)u=0.
$$

Multiply it by $$2zu'$$. Then

$$
\left[(zu')^2+(z^2-s^2)u^2\right]'=2zu^2.
$$

Integrating from $$0$$ to $$a$$, we obtain

$$
\begin{align*}
2\int_0^a zu^2\,dz
&=\left[(zu')^2+(z^2-s^2)u^2\right]_0^a\\
&=a^2[J_s'(a)]^2+(a^2-s^2)[J_s(a)]^2.
\end{align*}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Property 5 (Bessel functions of half-integer order).**

For $$J_{1/2}(z)$$, the equation is

$$
u''+z^{-1}u'+\left(1-\frac{1/4}{z^2}\right)u=0.
$$

The substitution $$u=z^{-1/2}v$$ gives

$$
v''+v=0,\qquad v=A\cos z+B\sin z.
$$

Thus,

$$
u=J_{1/2}(z)=A\frac{\cos z}{\sqrt z}+B\frac{\sin z}{\sqrt z}.
$$

Since $$J_{1/2}$$ is bounded near $$0$$, we have $$A=0$$. Also,

$$
\frac{J_{1/2}(z)}{\sqrt z}\longrightarrow\sqrt{\frac2\pi}
\qquad(z\to0),
$$

so that

$$
J_{1/2}(z)=\sqrt{\frac2{\pi z}}\sin z.
$$

In fact,

$$
J_{-1/2}(z)=\sqrt{\frac2{\pi z}}\cos z.
$$

Moreover, the recursion formula $$J_{s+1}=(s/z)J_s-J_s'$$ gives

$$
J_{n+1/2}(z)=(-1)^n\sqrt{\frac2\pi}\,z^{n+1/2}
\left(z^{-1}\frac{d}{dz}\right)^n\frac{\sin z}{z}.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Property 6.**

For $$n\in\mathbb Z$$,

$$
e^{iz\sin\theta}=\sum_{n=-\infty}^{\infty}e^{in\theta}J_n(z),
\qquad
J_n(z)=\frac1\pi\int_0^\pi\cos(z\sin\theta-n\theta)\,d\theta.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

For each fixed $$z$$, the function $$e^{iz\sin\theta}$$ is smooth and square integrable
on $$[-\pi,\pi]$$. Hence it has a convergent Fourier series

$$
e^{iz\sin\theta}=\sum_{n=-\infty}^{\infty}g_n(z)e^{in\theta},
\qquad
g_n(z)=\frac1{2\pi}\int_{-\pi}^{\pi}
e^{iz\sin\theta-in\theta}\,d\theta.
$$

Integration by parts gives

$$
\begin{align*}
2\pi n^2g_n(z)
&=n^2\int_{-\pi}^{\pi}e^{iz\sin\theta}e^{-in\theta}\,d\theta\\
&=nz\int_{-\pi}^{\pi}e^{iz\sin\theta}\cos\theta\,e^{-in\theta}\,d\theta\\
&=\int_{-\pi}^{\pi}e^{iz\sin\theta-in\theta}
(z^2\cos^2\theta+iz\sin\theta)\,d\theta.
\end{align*}
$$

Also, $$z^2-z^2\sin^2\theta=z^2\cos^2\theta$$, and

$$
\begin{align*}
z^2g_n''+zg_n'+(z^2-n^2)g_n
&=\frac1{2\pi}\int_{-\pi}^{\pi}e^{iz\sin\theta-in\theta}
[-z^2\sin^2\theta+iz\sin\theta+(z^2-n^2)]\,d\theta\\
&=\frac1{2\pi}\int_{-\pi}^{\pi}e^{iz\sin\theta-in\theta}
(z^2\cos^2\theta+iz\sin\theta-n^2)\,d\theta\\
&=n^2g_n-\frac{n^2}{2\pi}\int_{-\pi}^{\pi}
e^{iz\sin\theta-in\theta}\,d\theta=n^2g_n-n^2g_n=0.
\end{align*}
$$

Therefore, $$g_n(z)=J_n(z)$$, and since $$J_n(z)\in\mathbb R$$,

$$
\begin{align*}
g_n(z)=\operatorname{Re}(g_n(z))
&=\frac1{2\pi}\int_{-\pi}^{\pi}\cos(z\sin\theta-n\theta)\,d\theta\\
&=\frac1\pi\int_0^\pi\cos(z\sin\theta-n\theta)\,d\theta.
\end{align*}
$$

∎

</div>

### 10.6 Legendre Functions

Consider Legendre's equation

$$
[(1-z^2)u']'+\gamma u=0,\qquad \gamma=\ell(\ell+1).
$$

Seek a solution

$$
u(z)=\sum_{k=0}^{\infty}a_kz^k.
$$

Substitution gives

$$
\sum_{k=2}^{\infty}k(k-1)a_kz^{k-2}
-\sum_{k=0}^{\infty}(k^2+k-\gamma)a_kz^k=0,
$$

and hence

$$
\sum_{k=0}^{\infty}
[(k+2)(k+1)a_{k+2}-(k^2+k-\gamma)a_k]z^k=0.
$$

The coefficient recursion is

$$
a_{k+2}=\frac{k(k+1)-\gamma}{(k+2)(k+1)}a_k.
$$

Since $$\gamma=\ell(\ell+1)$$ for $$\ell\in\mathbb N\cup\{0\}$$,

$$
a_{\ell+2}=a_{\ell+4}=\cdots=0.
$$

$$
\begin{array}{c|l}
\ell=2m
&\underline{a_0,a_2,a_4,\ldots,a_{2m}}\\
&a_1,a_3,\ldots,a_{2m+1},\ldots\\[4pt]
\ell=2m+1
&\underline{a_1,a_3,a_5,\ldots,a_{2m+1}}\\
&a_0,a_2,a_4,\ldots,a_{2m},\ldots
\end{array}
$$

Thus, for each $$\ell\in\mathbb N\cup\{0\}$$, we can find a polynomial solution
$$P_\ell(z)$$, called the Legendre polynomial of degree $$\ell$$.

<ul markdown="1">

<li markdown="1">

$$\ell$$ even: $$P_\ell$$ has only even powers.

</li>

<li markdown="1">

$$\ell$$ odd: $$P_\ell$$ has only odd powers.

</li>

</ul>

Choosing $$a_0$$ or $$a_1$$ appropriately gives

$$
P_\ell(z)=\frac1{2^\ell}\sum_{j=0}^{m}
\frac{(-1)^j(2\ell-2j)!}{j!(\ell-2j)!(\ell-j)!}\,z^{\ell-2j},
\qquad P_\ell(1)=1.
$$

$$m=\ell/2$$ if $$\ell$$ is even, and $$m=(\ell-1)/2$$ if $$\ell$$ is odd.

<div class="real-analysis-statement" markdown="1">

**Property 1.**

$$
(\ell+1)P_{\ell+1}(z)-(2\ell+1)zP_\ell(z)+\ell P_{\ell-1}(z)=0.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Property 2.**

$$
\int_{-1}^1P_\ell(z)P_k(z)\,dz
=\begin{cases}
0,&\ell\ne k,\\[2pt]
\dfrac2{2\ell+1},&\ell=k.
\end{cases}
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Multiply the two equations

$$
[(1-z^2)P_\ell']'+\ell(\ell+1)P_\ell=0,
\qquad
[(1-z^2)P_k']'+k(k+1)P_k=0
$$

by $$P_k$$ and $$P_\ell$$, respectively. Subtract and integrate to obtain

$$
\begin{align*}
&[\ell(\ell+1)-k(k+1)]\int_{-1}^1P_\ell P_k\,dz\\
&=-\int_{-1}^1
\left\{[(1-z^2)P_\ell']'P_k-[(1-z^2)P_k']'P_\ell\right\}\,dz\\
&=-[(1-z^2)P_\ell'P_k-(1-z^2)P_k'P_\ell]_{-1}^1\\
&\qquad+\int_{-1}^1
[(1-z^2)P_\ell'P_k'-(1-z^2)P_k'P_\ell']\,dz=0.
\end{align*}
$$

Thus $$\int_{-1}^1P_\ell P_k\,dz=0$$ if $$\ell\ne k$$.

To compute the normalizing constants, write

$$
\langle f,g\rangle=\int_{-1}^1f\overline g\,dz.
$$

Multiply the recursion relation

$$
(\ell+1)P_{\ell+1}-(2\ell+1)zP_\ell+\ell P_{\ell-1}=0
$$

by $$P_{\ell-1}$$ and integrate. Orthogonality gives

$$
(2\ell+1)\langle zP_\ell,P_{\ell-1}\rangle
=\ell\langle P_{\ell-1},P_{\ell-1}\rangle.
$$

Next, multiply

$$
\ell P_\ell-(2\ell-1)zP_{\ell-1}+(\ell+1)P_{\ell-2}=0
$$

by $$P_\ell$$. Then

$$
\begin{align*}
\ell\langle P_\ell,P_\ell\rangle
&=(2\ell-1)\langle zP_{\ell-1},P_\ell\rangle\\
&=(2\ell-1)\langle zP_\ell,P_{\ell-1}\rangle\\
&=\frac{2\ell-1}{2\ell+1}\,
\ell\langle P_{\ell-1},P_{\ell-1}\rangle.
\end{align*}
$$

Therefore,

$$
\begin{align*}
\langle P_\ell,P_\ell\rangle
&=\frac{2\ell-1}{2\ell+1}\langle P_{\ell-1},P_{\ell-1}\rangle\\
&=\frac{2\ell-1}{2\ell+1}\frac{2\ell-3}{2\ell-1}
\langle P_{\ell-2},P_{\ell-2}\rangle
=\cdots=\frac1{2\ell+1}\langle P_0,P_0\rangle
=\frac2{2\ell+1}.
\end{align*}
$$

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Property 3 (Rodrigues' formula).**

$$
P_\ell(z)=\frac1{2^\ell\ell!}\frac{d^\ell}{dz^\ell}(z^2-1)^\ell.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Set $$Q(z)=(z^2-1)^\ell$$ and $$v=Q^{(\ell)}$$. Since

$$
\underbrace{(\log Q)'}_{Q'/Q}=\frac{2\ell z}{z^2-1},
\qquad (z^2-1)Q'=2\ell zQ,
$$

we have

$$
\begin{align*}
(z^2-1)Q''
&=[(z^2-1)Q']'-2zQ'\\
&=(2\ell zQ)'-2zQ'=2\ell Q+2(\ell-1)zQ,\\
(z^2-1)Q'''
&=[(z^2-1)Q'']'-2zQ''=\cdots.
\end{align*}
$$

Continuing,

$$
(z^2-1)Q^{(\ell+2)}+2(\ell+1)zQ^{(\ell+1)}(z)
+\ell(\ell+1)Q^{(\ell)}
=2\ell zQ^{(\ell+1)}+2\ell(\ell+1)Q^{(\ell)}.
$$

Equivalently,

$$
(1-z^2)v''-2zv'+\ell(\ell+1)v=0.
$$

Thus $$v$$ solves Legendre's equation. Also,

$$
Q(z)=(z-1)^\ell(z+1)^\ell
\quad\Longrightarrow\quad Q^{(\ell)}(1)=2^\ell\ell!.
$$

The normalization $$P_\ell(1)=1$$ gives Rodrigues' formula.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Property 4 (Zeros).**

$$P_\ell(z)$$ has exactly $$\ell$$ zeros inside $$(-1,1)$$.
More generally,

$$
\frac{d^k}{dz^k}P_\ell(z)
$$

has exactly $$\ell-k$$ zeros in $$(-1,1)$$.

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

Let

$$
Q(z)=(z^2-1)^\ell=(z-1)^\ell(z+1)^\ell
\quad\Longrightarrow\quad P_\ell=\frac1{2^\ell\ell!}Q^{(\ell)}.
$$

$$Q$$ has no zeros in $$(-1,1)$$, but $$Q(1)=Q(-1)=0$$.
By Rolle's theorem, $$Q'$$ has at least one zero $$\alpha_1$$ in $$(-1,1)$$.

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-14-rolle-first.png" alt="A zero of the first derivative between the endpoints." width="192" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

Also, $$Q'(1)=Q'(-1)=0$$. By using Rolle's theorem in $$[-1,\alpha_1]$$ and
$$[\alpha_1,1]$$, $$Q''$$ has at least one zero in $$(-1,\alpha_1)$$ and $$(\alpha_1,1)$$.

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-14-rolle-second.png" alt="Rolle’s theorem on the two subintervals." width="306" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

Recursively, one shows that $$Q^{(\ell)}$$ has $$\ell$$ zeros in $$(-1,1)$$,
that is, $$P_\ell$$ has $$\ell$$ zeros in $$(-1,1)$$.

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-14-rolle-zeros.png" alt="Successive zeros of the derivatives in the interval from −1 to 1." width="330" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

For $$P_\ell'$$, it is guaranteed to have $$(\ell-1)$$ zeros in $$(-1,1)$$
by Rolle's theorem, $$\ldots$$.

∎

</div>

<div class="real-analysis-statement" markdown="1">

**Property 5 (Generating function).**

For $$\vert t\vert ,\vert z\vert <1$$,

$$
(1-2tz+t^2)^{-1/2}=\sum_{\ell=0}^{\infty}P_\ell(z)t^\ell.
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Proof.**

$$
|t^2-2tz|<1\qquad\text{for }|t|,|z|<1.
$$

<img src="/assets/img/2026-fall/partial-differential-equations/lecture-14-generating-domain.png" alt="Domain for the generating function of the Legendre polynomials." width="167" loading="lazy" style="display: block; max-width: 100%; height: auto; margin: 1rem auto;">

Thus,

$$
g(t,z):=(1-2tz+t^2)^{-1/2}
=\sum_{\ell=0}^{\infty}Q_\ell(z)t^\ell
$$

is analytic near $$t=0$$. Then

$$
[(1-z^2)g_z]_z+t[tg]_{tt}=0.
$$

Substitution of the series yields

$$
\sum_{\ell=0}^{\infty}[(1-z^2)Q_\ell'(z)]'t^\ell
+\sum_{\ell=0}^{\infty}\ell(\ell+1)Q_\ell(z)t^\ell=0.
$$

Hence

$$
[(1-z^2)Q_\ell']'+\ell(\ell+1)Q_\ell=0,
$$

so $$Q_\ell$$ solves Legendre's equation. Moreover,

$$
g(t,1)=(1-2t+t^2)^{-1/2}=(1-t)^{-1}
=\sum_{\ell=0}^{\infty}t^\ell.
$$

That is,

$$
Q_\ell(1)-g(0,1)=1=P_\ell(1).
$$

Therefore, $$Q_\ell\equiv P_\ell$$.

∎

</div>

#### Associated Legendre Functions

Consider

$$
[(1-z^2)u']'
+\left(\gamma-\frac{m^2}{1-z^2}\right)u=0,
\qquad \gamma=\ell(\ell+1),\qquad \ell\ge m.
$$

The associated Legendre functions are

$$
P_\ell^m(z)=(1-z^2)^{m/2}\frac{d^m}{dz^m}P_\ell(z).
$$

To see this, start from

$$
(1-z^2)P_\ell''-2zP_\ell'+\ell(\ell+1)P_\ell=0.
$$

Set $$v=d^mP_\ell/dz^m$$. Differentiating gives

$$
(1-z^2)v''-2(m+1)zv'
+[\ell(\ell+1)-m(m+1)]v=0.
$$

Substitute $$v=(1-z^2)^{-m/2}w(z)$$. Then $$w$$ satisfies the associated Legendre
equation.

The orthogonality and normalization formulas are

$$
\int_{-1}^1P_\ell^m(z)P_k^m(z)\,dz
=\begin{cases}
0,&\ell\ne k,\\[4pt]
\dfrac{2(\ell+m)!}{(2\ell+1)(\ell-m)!},&\ell=k.
\end{cases}
$$

Orthogonality follows by the same argument used for the Legendre polynomials.
For the normalizing constants, set

$$
v_m=\frac{d^m}{dz^m}P_\ell.
$$

The differentiated equation can be written as

$$
\frac{d}{dz}\left[(1-z^2)^{m+1}v_m'\right]
=-[\ell(\ell+1)-m(m+1)](1-z^2)^m v_m.
$$

Multiply both sides by $$v_m$$. Then

$$
\int_{-1}^1[P_\ell^{m+1}(z)]^2\,dz
=(\ell-m)(\ell+m+1)\int_{-1}^1[P_\ell^m(z)]^2\,dz.
$$

and

$$
\int_{-1}^1[P_\ell^{(0)}(z)]^2\,dz=\frac2{2\ell+1}.
$$

{% endraw %}

<!-- prettier-ignore-end -->
