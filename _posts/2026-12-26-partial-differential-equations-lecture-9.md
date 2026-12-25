---
layout: post
title: "PDEs and Applications 9: The Hydrogen Atom"
date: 2026-12-26 02:09:00 +0900
description: "수소 원자의 Schrödinger 방정식을 반지름에 관한 식으로 바꾸고 에너지 준위와 Laguerre 다항식을 구한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 9)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_9.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

### 9.5 The hydrogen atom

Consider the following PDE which describes the motion of the electron of the hydrogen atom:

$$
-iu_t=\frac12\Delta u+\frac1r u,
\qquad r=|x|=(x^2+y^2+z^2)^{1/2}.
$$

Note that

$$
\iiint_D|u|^2\,dx
$$

denotes the probability of finding the electron in the region $$D$$ at time $$t$$.

We require

$$
\iiint|u(x,t)|^2\,dx<\infty,
$$

and if $$u$$ is uniformly continuous, then $$u\to0$$ as $$\vert x\vert \to\infty$$. It vanishes at infinity.

Now to construct a solution, we separate variables;

$$
u(x,t)=T(t)v(x) \implies 2i\frac{T'}{T}
=\frac{-\Delta v-\frac2r v}{v}=\lambda
\quad\text{(constant).}
$$

Once we find $$(\lambda,v)$$, then

$$
u=v(x)e^{-i\lambda t/2}
$$

Here, $$\lambda$$ is called the <strong>energy state</strong> of the bound state $$u(x,t)$$ and Bohr observed in 1913 that the energy levels of the electron in a hydrogen atom occur only at special values.

We additionally assume that $$v$$ is spherically symmetric (or radial),

$$
\text{i.e.}\quad v(x)=R(r).
$$

Note that
<sup id="note-ref-1"><a href="#note-1" aria-label="Footnote 1">1</a></sup>

$$
\partial_i v=\frac{x_i}{r}\cdot R_r \quad \text{and}\quad \quad \partial_{ij}v
=\frac{\delta_{ij}}rR_r-\frac{x_ix_j}{r^3}R_r
+\frac{x_ix_j}{r^2}R_{rr}.
$$

$$
\text{where }\left(\delta_{ij}=\begin{cases}
1,&i=j,\\
0,&i\ne j
\end{cases}\right)
$$

Then, $$\Delta v$$ can be computed as

$$
\Delta v=R_{rr}+\frac2rR_r.
\qquad\left(\text{and } \; R_{rr}+\frac{d-1}{r}R_r
\text{ in }\mathbb R^d\right)
$$

Hence, the equation for $$v$$ can be rewritten as

$$
-R_{rr}-\frac2rR_r-\frac2rR=\lambda R
\quad\text{in }0<r<\infty,
$$

$$
\text{and }\quad\iiint|v(x,t)|^2\,dx
\mathrel{\underset{\substack{\uparrow\\\text{spherical coordinates}}}{=}}
C\int_0^\infty r^2R^2(r)\,dr<\infty.
$$

Furthermore, we also require $$R(0)$$ is finite, that is, $$u(0, t)$$ is finite.

Note that near infinity, the equation looks like $$-R_{rr}=\lambda R$$, and we want $$R$$ to vanish near infinity. Hence we assume

$$
\lambda<0 \quad\text{and set}\quad \beta=\sqrt{-\lambda},
$$

and we substitute $$R$$ as

$$
R(r)=e^{-\beta r}w(r).
$$

Then, we obtain

$$
R_r=(w_r-\beta w)e^{-\beta r},
\qquad R_{rr}=(w_{rr}-2\beta w_r+\beta^2w)e^{-\beta r}.
$$

Hence,

$$
-w_{rr}+2\left(\beta-\frac1r\right)w_r
+\left(2(\beta-1)\frac1r\right)w=0 \iff \frac12r w_{rr}-\beta r w_r+w_r+(1-\beta)w=0
$$

Here, $$r=0$$ is called the <strong>regular singular point</strong>.

<div class="real-analysis-statement" markdown="1">

**Definition.**

[Regular singular point]

$$
P(t)y''+Q(t)y'+R(t)y=0.
$$

Then, $$t=t_0$$ is a <strong>regular singular point</strong> if

$$
P(t_0)=0 \quad \text{and}\quad (t-t_0)\cdot\frac QP,\quad (t-t_0)^2\frac RP \; \; \text{ are analytic at }t_0.
$$

</div>

In this case, one solution can be obtained by the power series method.
We set

$$
w(r)=\sum_{k=0}^\infty a_kr^k.
$$

Then we get

$$
\begin{align*}
&\frac12\sum_{k=2}^\infty k(k-1)a_kr^{k-1}
-\beta\sum_{k=1}^\infty ka_kr^k
+\sum_{k=1}^\infty ka_kr^{k-1}
+(1-\beta)\sum_{k=0}^\infty a_kr^k=0
\\[6pt]
\implies\quad
&\frac12\sum_{k=1}^\infty k(k+1)a_{k+1}r^k
-\beta\sum_{k=1}^\infty ka_kr^k
+\sum_{k=0}^\infty(k+1)a_{k+1}r^k
+(1-\beta)\sum_{k=0}^\infty a_kr^k=0
\\[6pt]
\implies\quad
&\frac12\sum_{k=0}^\infty k(k+1)a_{k+1}r^k
-\beta\sum_{k=0}^\infty ka_kr^k
+\sum_{k=0}^\infty(k+1)a_{k+1}r^k
+(1-\beta)\sum_{k=0}^\infty a_kr^k=0
\\[6pt]
\implies\quad
&\sum_{k=0}^\infty
\left[\left(\frac12k(k+1)+k+1\right)a_{k+1}
-(\beta k+\beta-1)a_k\right]r^k=0
\end{align*}
$$

Finally, we have

$$
\frac{(k+1)(k+2)}2a_{k+1}
=\bigl(\beta(k+1)-1\bigr)a_k,\quad k=0,1,2,\ldots.
$$

which means that

$$
a_1=(\beta-1)a_0,\quad
3a_2=(2\beta-1)a_1,\quad6a_3=(3\beta-1)a_2,\quad\ldots.
$$

If $$\beta$$ happens to be $$\beta=1/n$$ for some $$n\in\mathbb N$$, then

$$
a_n=\square\,(\beta n-1)a_{n-1}=0 \quad \text{and}\quad a_{n+1}=a_{n+2}=\cdots=0
$$

hereby the corresponding series solution $$w(r)$$ is a polynomial.

Then,

$$
v(x)=R(r)=w(r)e^{-\beta r}
$$

satisfies the condition at infinity and $$\vert R(0)\vert <\infty$$.
Thus, the corresponding energy states are

$$
\lambda=-\frac1{n^2}
$$

which agrees with the experiments by Bohr.

<div class="table-responsive">
<table class="table table-sm">
<thead><tr><th>\(n\)</th><th>\(\beta\)</th><th>\(\lambda\)</th><th>\(w(r)\)</th></tr></thead>
<tbody>
<tr><td>\(1\)</td><td>\(1\)</td><td>\(-1\)</td><td>\(1\)</td></tr>
<tr><td>\(2\)</td><td>\(\frac12\)</td><td>\(-\frac14\)</td><td>\(1-\frac12r\)</td></tr>
<tr><td>\(3\)</td><td>\(\frac13\)</td><td>\(-\frac19\)</td><td>\(1-\frac23r+\frac2{27}r^2\)</td></tr>
</tbody>
</table>
</div>

These polynomials are called <strong>Laguerre polynomials</strong> which satisfy

$$
\int_0^\infty w_i(r)w_j(r)e^{-r}\,dr=0
\quad\text{if }i\ne j.
$$

<div class="real-analysis-statement" markdown="1">

**Remark.**

<ol markdown="1">

<li markdown="1">

The other solution to Laguerre equation when $$\beta=1/n$$ is of the form

$$
\widetilde w(r)
=a\cdot\underbrace{w_n(r)}_{\substack{\text{Laguerre polynomial}\\
\text{of degree }(n-1).}}\ln r
+r^{-1}\left[1+\sum_{n=1}^\infty C_nr^n\right],
$$

which is unbounded near origin.

</li>

<li markdown="1">

When $$\beta\ne1/n$$, the corresponding solutions do not satisfy
the condition at infinity.

</li>

<li markdown="1">

By dropping the spherical symmetry assumption, we can find different types of eigenfunctions.

</li>

</ol>

</div>

## Footnotes

<ol markdown="1">

<li id="note-1" markdown="1">

Consider the following calculation:

$$
\begin{align*}
\partial_i|x|
&=\partial_i\left(\sum x_i^2\right)^{1/2}\\
&=\frac12\cdot2x_i\left(\sum x_i^2\right)^{1/2}
=\frac{x_i}{r}.
\end{align*}
$$

<a href="#note-ref-1" aria-label="Back to reference 1">↩</a>

</li>

</ol>

{% endraw %}

<!-- prettier-ignore-end -->
