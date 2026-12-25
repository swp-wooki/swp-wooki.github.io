---
layout: post
title: "PDEs and Applications 11: The Heat Equation in a Cube"
date: 2026-12-26 02:11:00 +0900
description: "정육면체의 열방정식을 세 개의 고유값 문제로 분리하고 삼중 사인 급수로 해를 표현한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 11)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_11.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

<div class="real-analysis-statement" markdown="1">

**Example.**

Let $$Q=[0,\pi]^3$$. Consider

$$
\begin{cases}
u_t=k\Delta u & \text{in }Q,\\
u=0 & \text{on }\partial Q,\\
u(x,0)=\phi(x).
\end{cases}
$$

</div>

<div class="real-analysis-proof" markdown="1">

**Solution.**

Separate the variables:

$$
u(x,y,z,t)=T(t)X(x)Y(y)Z(z).
$$

Then

$$
T'XYZ=k\bigl(X''YZ+XY''Z+XYZ''\bigr),
$$

and hence

$$
\frac{T'}{kT}
=\frac{X''}{X}+\frac{Y''}{Y}+\frac{Z''}{Z}
=-\lambda.
$$

Also,

$$
\frac{X''}{X}
=-\lambda-\frac{Y''}{Y}-\frac{Z''}{Z}
=-\alpha,
$$

and similarly,

$$
\frac{Y''}{Y}=-\beta,\qquad
\frac{Z''}{Z}=-\gamma,
\qquad\lambda=\alpha+\beta+\gamma.
$$

The homogeneous Dirichlet boundary condition gives

$$
X(0)=X(\pi)=0=Y(0)=Y(\pi)=Z(0)=Z(\pi).
$$

From $$X''+\alpha X=0$$ and its boundary conditions, we have $$\alpha>0$$ and

$$
X(x)=A\sin(\sqrt\alpha\,x),
\qquad X(\pi)=\sin(\sqrt\alpha\,\pi)=0.
$$

Thus $$\sqrt\alpha=l$$ for some $$l\in\mathbb N$$. Similarly,

$$
\beta=m^2,\qquad\gamma=n^2,
\qquad m,n\in\mathbb N.
$$

That is, $$u$$ is a multiple of the factors

$$
X:\ \sin(lx),\qquad Y:\ \sin(my),\qquad Z:\ \sin(nz),
$$

and

$$
T:\ e^{-(l^2+m^2+n^2)kt}.
$$

Also,

$$
T'=-k\lambda T,
\qquad T(t)=e^{-(l^2+m^2+n^2)kt}
$$

Therefore, the solution consists of eigenfunctions of the form

$$
u_{lmn}(x,y,z,t)
=e^{-(l^2+m^2+n^2)kt}\sin(lx)\sin(my)\sin(nz).
$$

Hence,

$$
u(x,y,z,t)=\sum_{l,m,n=1}^{\infty}
A_{lmn}e^{-(l^2+m^2+n^2)kt}\sin(lx)\sin(my)\sin(nz),
$$

is a general solution if

$$
\phi(x)=\sum_{l,m,n=1}^{\infty}
A_{lmn}\sin(lx)\sin(my)\sin(nz).
$$

∎

</div>

{% endraw %}

<!-- prettier-ignore-end -->
