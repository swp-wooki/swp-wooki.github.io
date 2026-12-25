---
layout: post
title: "PDEs and Applications 6: Heat and Wave Equations with Neumann Conditions"
date: 2026-12-26 02:06:00 +0900
description: "유한 구간에서 열방정식과 파동방정식의 해를 구하고, Neumann 경계조건이 고유함수에 미치는 영향을 살펴본다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 6)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_6.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

#### Homogeneous Diffusion Equation

Consider the following:

$$
\begin{align*}
u_t = k u_{xx}, \quad (0 < x < l, t > 0) \\
u(x, 0) &= \phi(x), \quad (0 < x < l) \\
u(0, t) &= u(l, t) = 0, \quad (t > 0)
\end{align*}
$$

We separate the variables;

$$
\frac{T'}{kT} = - \frac{X''}{X} = \lambda \quad (\text{positive constant})
$$

which implies that

$$
T' = -k\lambda T \quad \text{and} \quad X'' + \lambda X = 0
$$

Similarly to the wave equation, we can get

$$
u(x, t) = \sum_{n=1}^{\infty} A_n e^{-\left(\frac{n\pi}{l}\right)^2 kt} \sin\left(\frac{n\pi}{l}x\right)
$$

provided that

$$
\phi(x) = \sum_{n=1}^{\infty} A_n \sin\left(\frac{n\pi}{l}x\right)
$$

<div class="real-analysis-statement" markdown="1">

**Remark.**

<ol markdown="1">

<li markdown="1">

The numbers

$$
\lambda_n = \left(\frac{n\pi}{l}\right)^2
$$

and the functions

$$
X_n(x) = \sin\left(\frac{n\pi}{l}x\right)
$$

are called the <strong>eigenvalues</strong> and <strong>eigenfunctions</strong> of the problem, respectively.

For a linear differential operator $$A$$ and boundary condition, if a pair $$(\lambda, X)$$ satisfies

$$
AX = \lambda X \quad \text{and} \quad X \neq 0
$$

satisfies the boundary condition, then $$\lambda$$ is called an eigenvalue and $$X$$ is called an eigenfunction of the problem with respect to the differential operator $$A$$ and the boundary condition.

</li>

<li markdown="1">

For

$$
-\frac{d^2}{dx^2} X = \lambda X, \quad X(0) = X(l) = 0,
$$

eigenvalues must be positive.

</li>

<li markdown="1">

If $$\lambda = 0$$, $$X(x) = C + Dx$$, then $$C = D = 0$$ since $$X$$ is not trivial.

</li>

<li markdown="1">

If $$\lambda < 0$$, then <span class="d-inline-block mw-100 overflow-auto align-middle">$$X(x) = C e^{\sqrt{-\lambda} x} + D e^{-\sqrt{-\lambda} x}$$</span>, and the boundary conditions imply $$C = D = 0$$.

</li>

</ol>

</div>

### 4.2 Neumann Condition

Now we consider the homogeneous Neumann boundary condition on a finite interval:

$$
\begin{align*}
u_t &= c^2 u_{xx}, \quad (0 < x < l, t > 0) \\
u(x, 0) &= \phi(x), \; u_t(x, 0) = \psi(x) \quad (0 < x < l) \\
u_x(0, t) &= u_x(l, t) = 0, \quad (t > 0)
\end{align*}
$$

Separation of variables gives

$$
-X'' = \lambda X, \quad X'(0) = X'(l) = 0
$$

where we disregard the trivial solution $$X(x) \equiv 0$$.

As we did before, we assume

$$
\lambda = \beta^2 > 0 \quad (\beta > 0).
$$

Similarly, we have

$$
X(x) = C \cos(\beta x) + D \sin(\beta x)
$$

which implies that

$$
X'(x) = -C \beta \sin(\beta x) + D \beta \cos(\beta x)
$$

hence we have

$$
0 = X'(0) = D \beta \implies D = 0
$$

and

$$
0 = X'(l) = -C \beta \sin(\beta l) \implies \sin(\beta l) = 0
$$

that is,

$$
\beta = \frac{n\pi}{l} \quad (n = \in \mathbb{N}).
$$

Therefore, we can get

$$
\text{Eigenvalues: } \lambda_n = \left(\frac{n\pi}{l}\right)^2
$$

$$
\text{Eigenfunctions: } X_n(x) = \cos\left(\frac{n\pi}{l}x\right)
$$

<div class="real-analysis-statement" markdown="1">

**Question.**

What about the case $$\lambda = 0$$?

</div>

For this case,

$$
X(x) = C + Dx \quad \text{and} \quad X'(x) \equiv D
$$

hereby $$D$$ must be 0, but not for $$C$$. Thus, for any nonzero constant $$C$$,

$$
X(x) = C
$$

is an eigenfunction corresponding to the eigenvalue $$\lambda = 0$$. As a result,

$$
\text{Eiggenvalues: } \lambda_n = \left(\frac{n\pi}{l}\right)^2, \quad (n \in \mathbb{N} \cup \{0\})
$$

$$
\text{Eigenfunctions: } X_n(x) = \cos\left(\frac{n\pi}{l}x\right).
$$

Note that by using the similar argument, $$\lambda < 0$$ is not allowed.

Moreover,

$$
T'' = \lambda_n c^2 T \implies T'' = 0 \quad \text{when } n = 0
$$

that is, $$T(t) = A + Bt$$ for some constants $$A$$ and $$B$$. Thus, we can write

$$
u(x, t) = \left(\frac{1}{2} A_0 + \frac{1}{2} B_0 t\right) + \sum_{n=1}^{\infty} \left(A_n \cos\left(\frac{n\pi c}{l}t\right) + B_n \sin\left(\frac{n\pi c}{l}t\right)\right) \cos\left(\frac{n\pi}{l}x\right)
$$

if the initial data satisfy

$$
\phi(x) = \frac{1}{2} A_0 + \sum_{n=1}^{\infty} A_n \cos\left(\frac{n\pi}{l}x\right), \quad
\psi(x) = \frac{1}{2} B_0 + \sum_{n=1}^{\infty} \frac{n\pi c}{l} B_n \cos\left(\frac{n\pi}{l}x\right)
$$

where $$\frac{1}{2}$$ is introduced due to the formula for $$A_n, B_n$$. See Chapter 5 for more details.

For the diffusion equation,

$$
\begin{align*}
u_t = k u_{xx}, \quad (0 < x < l, t > 0) \\
u(x, 0) = \phi(x), \quad (0 < x < l) \\
u_x(0, t) = u_x(l, t) = 0, \quad (t > 0)
\end{align*}
$$

using the same argument, we have

$$
-\frac{T'}{kT} = \frac{X''}{X} = \lambda
$$

and we can get

$$
\lambda_n = \left(\frac{n\pi}{l}\right)^2 \quad \text{and} \quad X_n(x) = \cos\left(\frac{n\pi}{l}x\right) \quad (n \in \mathbb{N} \cup \{0\}).
$$

Therefore, we have

$$
u(x, t) = \frac{1}{2} A_0 + \sum_{n=1}^{\infty} A_n e^{-\left(\frac{n\pi}{l}\right)^2 kt} \cos\left(\frac{n\pi}{l}x\right)
$$

if the initial data satisfy

$$
\phi(x) = \frac{1}{2} A_0 + \sum_{n=1}^{\infty} A_n \cos\left(\frac{n\pi}{l}x\right)
$$

by the same argument.

{% endraw %}

<!-- prettier-ignore-end -->
