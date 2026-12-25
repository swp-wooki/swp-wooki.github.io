---
layout: post
title: "PDEs and Applications 17: Distributions"
date: 2026-12-26 02:17:00 +0900
description: "시험함수에 대한 작용으로 분포를 정의하고 Dirac 델타와 분포 미분을 계산한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 17)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_17.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

## Chapter 12. Distributions and Transforms

### 12.1 Distributions

<div class="real-analysis-statement" markdown="1">

**Definition.**

<ol markdown="1">

<li markdown="1">

A <strong>test function</strong> $$\phi(x)$$ is a real $$C^\infty$$ function
which vanishes outside a finite interval. For example,

$$
\phi(x)=
\begin{cases}
e^{-1/(1-|x|^2)}, & |x|<1,\\
0, & |x|\geq 1.
\end{cases}
$$

In particular, $$\phi(x)=0$$ for $$x$$ near either $$+\infty$$ or $$-\infty$$.
Denote the collection of all test functions by $$\mathcal D$$.

</li>

<li markdown="1">

A <strong>distribution</strong> $$f$$ is a linear, continuous functional
$$f:\mathcal D\to\mathbb R$$. For $$\phi\in\mathcal D$$, write $$(f,\phi)=f(\phi)$$.
Denote the set of all distributions by $$\mathcal D'$$.

</li>

</ol>

</div>

<div class="real-analysis-statement" markdown="1">

**Remark.**

By linearity we mean that for any $$a,b\in\mathbb R$$ and $$\phi,\psi\in\mathcal D$$,

$$
(f,a\phi+b\psi)=a(f,\phi)+b(f,\psi).
$$

For continuity, suppose that $$\{\phi_n\}$$ is a sequence of test functions that
vanish outside a common interval and converge uniformly to $$\phi\in\mathcal D$$. If all their
derivatives converge uniformly as well, then

$$
(f,\phi_n)\longrightarrow(f,\phi)\qquad\text{as }n\to\infty.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Examples.**

<ol markdown="1">

<li markdown="1">

The functional $$\phi\mapsto\phi(0)$$ is a distribution, called the
<strong>Dirac delta function</strong> $$\delta$$. Thus $$(\delta,\phi)=\phi(0)$$.

</li>

<li markdown="1">

If $$f$$ is an integrable function, i.e.,
$$\int_{-\infty}^\infty \vert f(x)\vert \,dx<\infty$$, then
$$\displaystyle\phi\mapsto\int_{\mathbb R}f(x)\phi(x)\,dx$$ is a distribution.

</li>

</ol>

It is common to use the notation $$\int_{\mathbb R}\delta(x)\phi(x)\,dx=\phi(0)$$
rather than $$(\delta,\phi)$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

A sequence of distributions $$\{f_N\}$$ is said to <strong>converge weakly</strong> to
$$f\in\mathcal D'$$ (or to converge to $$f$$ <strong>in the sense of distributions</strong>) if

$$
(f_N,\phi)\longrightarrow(f,\phi)\qquad\text{as }N\to\infty
\quad\text{for every }\phi\in\mathcal D.
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Example.**

Let

$$
S(x,t)=\frac{1}{\sqrt{4\pi kt}}e^{-x^2/(4kt)}.
$$

Then

$$
\int_{-\infty}^\infty S(x,t)\phi(x)\,dx\longrightarrow\phi(0)
\qquad\text{as }t\to0.
$$

(see Section 3). In this sense we say that $$S(x,t)\to\delta(x)$$ as $$t\to0$$
(in the sense of distributions).

</div>

<div class="real-analysis-statement" markdown="1">

**Definition.**

For $$f\in\mathcal D'$$, its <strong>distributional derivative</strong> $$f'$$ is defined by

$$
(f',\phi)=-(f,\phi').
$$

This is similar to $$\int_{\mathbb R}f'\phi=-\int_{\mathbb R}f\phi'$$ for a
smooth function $$f$$. The derivatives $$f'', f''',\ldots$$ can also be defined.

</div>

<div class="real-analysis-statement" markdown="1">

**Remark.**

If $$f_N\to f$$ weakly, then $$f_N'\to f'$$ weakly.

</div>

<div class="real-analysis-statement" markdown="1">

**Examples.**

<ol markdown="1">

<li markdown="1">

The first two derivatives of $$\delta$$ act by

$$
\begin{align*}
(\delta',\phi)&:=-(\delta,\phi')=-\phi'(0),\\
(\delta'',\phi)&=-(\delta',\phi')=(\delta,\phi'')=\phi''(0),\ \ldots
\end{align*}
$$

</li>

<li markdown="1">

The <strong>Heaviside function</strong>

$$
H(x)=\begin{cases}1,&x\ge0,\\0,&x<0\end{cases}
$$

defines a distribution by $$(H,\phi):=\int_{\mathbb R}H(x)\phi(x)\,dx$$.
Its distributional derivative is given by

$$
(H',\phi):=-(H,\phi')=-\int_{\mathbb R}H(x)\phi'(x)\,dx=-\int_0^\infty\phi'(x)\,dx
=-\left.\phi(x)\right|_0^\infty=\phi(0).
$$

Hence $$H'=\delta$$.

</li>

<li markdown="1">

For the plus function

$$
p(x)=x^+:=\begin{cases}x,&x\ge0,\\0,&x<0,\end{cases}
$$

we have $$p'=H$$ and $$p''=\delta$$.

</li>

</ol>

</div>

<div class="real-analysis-statement" markdown="1">

**Distributions in general dimensions.**

A test function $$\phi(x)=\phi(x_1,\ldots,x_n)$$ is a real $$C^\infty$$ function
which vanishes outside an open ball. Write $$\mathcal D=\mathcal D(\mathbb R^n)$$
for the set of all test functions defined on $$\mathbb R^n$$. A distribution
$$f\in\mathcal D'(\mathbb R^n)$$ is a continuous linear map. In the statement
of continuity, replace the common interval by a common open ball. The delta distribution again assigns $$\phi(0)$$ to
each $$\phi\in\mathcal D(\mathbb R^n)$$.

</div>

<div class="real-analysis-statement" markdown="1">

**Example.**

Consider

$$
u_{tt}=c^2u_{xx},\qquad
u(x,0)=\phi(x)=\left(b-\frac{b|x|}{a}\right)^+,
\qquad u_t(x,0)=\psi(x).
$$

Here $$\phi$$ is not $$C^2$$. However, we set

$$
\begin{align*}
u(x,t)&=\tfrac12\phi(x+ct)+\tfrac12\phi(x-ct)\\
&=\frac12\left(b-\frac{b|x+ct|}{a}\right)^+
+\frac12\left(b-\frac{b|x-ct|}{a}\right)^+.
\end{align*}
$$

Regard it as a distribution, $$u\longleftrightarrow\int_{\mathbb R}u\phi\,dx$$.
Calculate the distributional derivatives of $$u$$:

$$
\begin{align*}
u_x&=-\frac{b}{2a}H(x+ct)-\frac{b}{2a}H(x-ct),\\
u_{xx}&=-\frac{b}{2a}\big[\delta(x+ct)+\delta(x-ct)\big],\\
u_t&=-\frac{bc}{2a}H(x+ct)+\frac{bc}{2a}H(x-ct),\\
u_{tt}&=-\frac{bc^2}{2a}\big[\delta(x+ct)+\delta(x-ct)\big].
\end{align*}
$$

Thus $$u_{tt}=c^2u_{xx}$$ as a distribution, or

$$
\underbrace{(u,\phi_{tt}-c^2\phi_{xx})}
_{\displaystyle\int_{\mathbb R}u(\phi_{tt}-c^2\phi_{xx})\,dx}=0
\qquad\text{for any test function }\phi.
$$

So we say $$u$$ is a solution to the wave equation in the sense of distributions.

</div>

{% endraw %}

<!-- prettier-ignore-end -->
