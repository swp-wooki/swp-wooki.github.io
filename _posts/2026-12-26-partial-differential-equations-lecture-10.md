---
layout: post
title: "PDEs and Applications 10: Fourier’s Method and Orthogonality"
date: 2026-12-26 02:10:00 +0900
description: "경계값 문제에서 고유함수의 직교성을 이용해 초기조건에 맞는 전개 계수를 구한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 10)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_10.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

## Chapter 10. Boundaries in the Plane and in Space

### 10.1 Fourier's Method, Revisited

$$
u_{tt}=c^2\Delta u
\quad\text{or}\quad
u_t=k\Delta u,
\qquad x\in D,\quad t>0,
$$

where $$D$$ is a bounded domain and a homogeneous boundary condition is imposed.
Separate the time and spatial variables:

$$
-\lambda=\frac{T''}{c^2T}=\frac{\Delta v}{v}
\quad\text{or}\quad
-\lambda=\frac{T'}{kT}=\frac{\Delta v}{v}.
$$

In either case, we have the eigenvalue problem

$$
\begin{cases}
-\Delta v=\lambda v & \text{in }D,\\
\text{homogeneous boundary condition} & \text{on }\partial D.
\end{cases}
$$

#### Orthogonality

Define the inner product by

$$
(f,g)\coloneq\iiint_D f(x)\overline{g(x)}\,dx,
$$

allowing complex-valued functions. Note that the following identity holds:

$$
u\Delta v-(\Delta u)v
=\nabla\cdot\underbrace{\bigl(u\nabla v-(\nabla u)v\bigr)}_{\mathbf F},
\qquad (u,v:\mathbb R\text{-valued}).
$$

Use the divergence theorem to get

$$
\begin{align*}
\underbrace{\iiint_D\bigl[u\Delta v-(\Delta u)v\bigr]\,dx}
_{(u,\Delta v)-(\Delta u,v)}
&=\iint_{\partial D}\mathbf F\cdot d\mathbf S\\
&=\iint_{\partial D}(\mathbf F\cdot\mathbf n)\,dS\\
&=\iint_{\partial D}
\bigl[u(\nabla v\cdot\mathbf n)-(\nabla u\cdot\mathbf n)v\bigr]\,dS\\
&=\iint_{\partial D}
\left[u\frac{\partial v}{\partial n}
-\frac{\partial u}{\partial n}v\right]\,dS,
\end{align*}
$$

where $$\mathbf n$$ is the outward unit normal vector field to $$\partial D$$.
For the homogeneous Robin condition,

$$
\frac{\partial u}{\partial n}+au=0
$$

implies

$$
u\frac{\partial v}{\partial n}
-\frac{\partial u}{\partial n}v
=u(-av)-(-au)v=0.
$$

Here, the surface integral vanishes if both $$u$$ and $$v$$ satisfy the same
homogeneous boundary condition.
Hence, each of the three boundary conditions is <strong>symmetric</strong>
in the sense that

$$
(u,\Delta v)=(\Delta u,v)
$$

for any smooth functions $$u,v$$ satisfying the same homogeneous boundary condition.

<div class="real-analysis-statement" markdown="1">

**Observation.**

Suppose that $$u$$ and $$v$$ are eigenfunctions:

$$
-\Delta u=\lambda_1u,\qquad
-\Delta v=\lambda_2v
\quad\text{in }D,
$$

where $$u$$ and $$v$$ both satisfy the same homogeneous boundary condition
(Dirichlet, Neumann, or Robin).

<ol markdown="1">

<li markdown="1">

$$
\begin{align*}
(-\Delta u,u)&=(\lambda_1u,u)=\lambda_1(u,u),\\
(u,-\Delta u)&=(u,\lambda_1u)=\overline{\lambda_1}(u,u).
\end{align*}
$$

Here $$u\ne0$$. That is, $$\lambda_1$$ must be real.

</li>

<li markdown="1">

$$
\begin{align*}
(\lambda_1-\lambda_2)(u,v)
&=(\lambda_1u,v)-(u,\lambda_2v)\\
&=(-\Delta u,v)-(u,-\Delta v)=0.
\end{align*}
$$

Thus, if $$\lambda_1\ne\lambda_2$$, then $$(u,v)=0$$; that is, $$u$$ and $$v$$
are orthogonal.

</li>

<li markdown="1">

For eigenfunctions corresponding to the same eigenvalue, apply the
Gram–Schmidt process to obtain an orthogonal set of eigenfunctions.

</li>

<li markdown="1">

For $$-\Delta u=\lambda u$$, all eigenvalues are positive for the
homogeneous Dirichlet boundary condition, and nonnegative for the homogeneous
Neumann boundary condition or the homogeneous Robin boundary condition

$$
\frac{\partial u}{\partial n}+au=0,
\qquad a\ge0.
$$

Indeed,

$$
\lambda(u,u)=(-\Delta u,u)
=-\iint_{\partial D}u\frac{\partial u}{\partial n}\,dS
+(\nabla u,\nabla u)\ge0.
$$

The boundary term is zero if $$u=0$$ or $$\partial u/\partial n=0$$; it is

$$
a\iint_{\partial D}|u|^2\,dS
\quad\text{if }\frac{\partial u}{\partial n}+au=0.
$$

Hence $$\lambda\ge0$$. If $$\lambda=0$$, then $$(\nabla u,\nabla u)=0$$, so
$$\nabla u=0$$ in $$D$$ and $$u$$ is constant. For the Dirichlet boundary condition,
this constant must be zero, contradicting the fact that an eigenfunction is
nontrivial.

</li>

</ol>

</div>

{% endraw %}

<!-- prettier-ignore-end -->
