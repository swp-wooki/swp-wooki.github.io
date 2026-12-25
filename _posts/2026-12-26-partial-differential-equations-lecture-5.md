---
layout: post
title: "PDEs and Applications 5: Reflections, Sources, and Separation of Variables"
date: 2026-12-26 02:05:00 +0900
description: "반직선에서 경계조건에 따라 초기값을 연장하고, 비제차 방정식의 해와 유한 구간의 변수분리법을 구한다."
tags: partial-differential-equations lecture-notes
categories: partial-differential-equations
giscus_comments: true
related_posts: true
toc:
  sidebar: left
last_updated: 2026-12-26
---

<!-- prettier-ignore-start -->

> 2026년 가을학기 편미분방정식과 응용 강의노트이다. (Lecture 5)

[이번 회차 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/lecture_5.pdf' | relative_url }}) · [전체 강의노트 PDF]({{ '/assets/pdf/2026-fall/partial-differential-equations/main.pdf' | relative_url }})

{% raw %}

#### Homogeneous Diffusion Equation with Homogeneous Neumann Boundary Condition

Next, consider the diffusion equation with homogeneous Neumann boundary condition on the half line:

$$
\begin{align*}
w_t &= k w_{xx}, \quad (x > 0, t > 0) \\
w(x, 0) &= \phi(x), \quad (x > 0) \\
w_x(0, t) &= 0, \quad (t > 0)
\end{align*}
$$

In this case, we consider the even extension;

$$
\phi_{\text{even}}(x) = \begin{cases}
\phi(x), & \text{if }x \geq 0 \\
\phi(-x), & \text{if }x < 0
\end{cases}
$$

Thus, $$\phi'(0) = 0$$, if $$\phi$$ is differentiable. Let define

$$
w(x, t) \coloneq u(x, t) \big|_{x \geq 0}
$$

where

$$
\begin{align*}
u_t - k u_{xx} &= 0, \quad (x \in \mathbb{R}, t > 0) \\
u(x, 0) &= \phi_{\text{even}}(x), \quad (x \in \mathbb{R})
\end{align*}
$$

To check $$\partial_x u(0, t) = 0$$, one uses $$f*g = g*f$$, which implies

$$
\partial_x (f*g) = \partial_x (g*f) = (\partial_x g)*f.
$$

Thus, we have

$$
\begin{align*}
u(x, t)
&= \int_{-\infty}^{\infty} S(x - y, t) \phi_{\text{even}}(y) \, dy \\
&= \int_{-\infty}^{\infty} \left(S(x-y, t) + S(x+y, t)\right)\phi(y) \, dy
\end{align*}
$$

since $$u(x, t) = u(-x, t) \implies \partial_x u(0, t) = 0$$.

#### Inhomogeneous Diffusion Equation on $$\mathbb{R}$$

Now we consider the inhomogeneous diffusion equation on $$\mathbb{R}$$:

$$
\begin{align*}
u_t - k u_{xx} &= f(x, t), \quad (x \in \mathbb{R}, t > 0) \\
u(x, 0) &= \phi(x), \quad (x \in \mathbb{R})
\end{align*}
$$

<div class="real-analysis-statement" markdown="1">

**Intuition.**

Consider the ODE

$$
\begin{align*}
\frac{du}{dt} + A u &= f(t), \qquad \text{where } \; u(\cdot), f(\cdot) \in \mathbb{R}^n, A \in \mathcal{M}_n(\mathbb{R}) \\
u(0) &= \phi \in \mathbb{R}^n
\end{align*}
$$

Note that

$$
\frac{d}{dt} \left( e^{At} u(t) \right) = e^{At} f(t), \quad \text{where } e^{At} = \mathbb{I} +\sum_{k=1}^{\infty} \frac{(At)^k}{k!}.
$$

therefore, we have

$$
u(t) = e^{-At} \phi + \int_0^t e^{-A(t-s)} f(s) ds
$$

which is called the <strong>Duhamel's formula</strong>.

Here, $$e^{-tA}$$ can be regarded as the <strong>solution operator</strong> to the homogeneous equation;

$$
e^{-tA}: \phi \mapsto e^{-tA} \phi
$$

where $$\phi$$ represents the initial data, so that $$e^{-tA} \phi$$ is the solution to the homogeneous equation at time $$t$$. Let us write $$S(t) \coloneq e^{-tA}$$, then we get

$$
u(t) = S(t) \phi + \int_{0}^{t} S(t-s) f(s) ds.
$$

For the diffusion equation, define $$\mathcal{S}(t)$$ as

$$
(\mathcal{S}(t)\phi)(x) \coloneq \int_{\infty}^{\infty} S(x - y, t) \phi(y) \, dy
$$

Then, our guess for the solution to the inhomogeneous diffusion equation is

$$
\begin{align*}
u(x, t)
&= \mathcal{S}(t)\phi + \int_{0}^{t} \mathcal{S}(t-s) f(s) ds \\
&= \int_{-\infty}^{\infty} \mathcal{S}(x - y, t) \phi(y) dy + \int_{0}^{t} \int_{-\infty}^{\infty} \mathcal{S}(x - y, t-s) f(y, s) dy ds
\end{align*}
$$

For the verification, one knows

$$
(\partial_t - \partial_{xx})(\mathcal{S}(t)\phi) = 0
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Lemma.**

$$f = f(x, t)$$ and $$\frac{\partial f}{\partial x}$$ are continuous on $$[A, B] \times [c, d]$$, and $$a = a(t), b = b(t)$$ are differentiable and

$$
\operatorname{dom} a, \operatorname{dom} b \subset [c, d] \quad \text{and} \quad \operatorname{Im}a, \operatorname{Im}b \subset [A, B].
$$

Then,

$$
\frac{d}{dt} \int_{a(t)}^{b(t)} f(x, t) dx = \int_{a(t)}^{b(t)} \frac{\partial f}{\partial t}(x, t) dx + f(b(t), t) b'(t) - f(a(t), t) a'(t).
$$

</div>

Hence,

$$
\begin{align*}
\partial_t \left(\int_{0}^{t} \mathcal{S}(t-s) f(s) ds\right)
&= \int_{0}^{t} \frac{\partial \mathcal{S}}{\partial t}(x-y, t-s) f(y, s) dy ds + \lim_{s \nearrow t} \int_{-\infty}^{\infty} \mathcal{S}(x-y, t-s) f(y, s) dy \\
&= \int_{0}^{t} \int_{-\infty}^{\infty} k \frac{\partial^2 \mathcal{S}}{\partial x^2}(x-y, t-s) f(y, s) dy ds + f(x, t) \\
&= k \partial^2_{x} \left(\int_{0}^{t} \mathcal{S}(t-s) f(s) ds\right) + f(x, t)
\end{align*}
$$

we have $$(\partial_t - k \partial_{xx})u(x, t) = f(x, t)$$.

#### Source on a half line

Start with the inhomogeneous diffusion equation with homogeneous Dirichlet boundary condition on the half line:

$$
\begin{align*}
v_t - k v_{xx} &= f(x, t), \quad (x > 0, t > 0) \\
v(x, 0) &= \phi(x), \quad (x > 0) \\
v(0, t) &= 0, \quad (t > 0)
\end{align*}
$$

Introduce the odd extension of <sup id="note-ref-1"><a href="#note-1" aria-label="Footnote 1">1</a></sup> $$f$$ and $$\phi$$:

$$
v(x, t) = u(x, t) \big|_{x \geq 0}
$$

then we have

$$
u(x, t) = \int_{-\infty}^{\infty} S(x-y, t) \phi_{\text{odd}}(y) dy + \int_{0}^{t} \int_{-\infty}^{\infty} S(x-y, t-s) f_{\text{odd}}(y, s) dy ds.
$$

Note that for homogeneous Neumann boundary condition, even extension of $$\phi$$ and $$f$$ yields the solution.

For inhomogeneous boundary condition,

$$
\begin{align*}
v_t - k v_{xx} &= f(x, t), \quad (x > 0, t > 0) \\
v(x, 0) &= \phi(x), \quad (x > 0) \\
v(0, t) &= h(t), \quad (t > 0)
\end{align*}
$$

Set $$V(x, t) = v(x, t) - h(t)$$ to convert the problem into the homogeneous boundary condition case:

$$
\begin{align*}
V_t - k V_{xx} &= f(x, t) - h'(t), \quad (x > 0, t > 0) \\
V(x, 0) &= \phi(x) - h(0), \quad (x > 0) \\
V(0, t) &= 0, \quad (t > 0)
\end{align*}
$$

Similarly, for

$$
\begin{align*}
w_t - k w_{xx} &= f(x, t), \quad (x > 0, t > 0) \\
w(x, 0) &= \phi(x), \quad (x > 0) \\
w_x(0, t) &= h(t), \quad (t > 0)
\end{align*}
$$

we set $$W(x, t) = w(x, t) - x h(t)$$ to get

$$
\begin{align*}
W_t - k W_{xx} &= f(x, t) - x h'(t), \quad (x > 0, t > 0) \\
W(x, 0) &= \phi(x), \quad (x > 0) \\
W_x(0, t) &= 0, \quad (t > 0)
\end{align*}
$$

### 3.2 Reflections of Waves (Sec. 3.2 and 3.4)

#### Homogeneous Dirichlet Problem on the Half Line

$$
\begin{align*}
v_{tt} - c^2 v_{xx} &= 0, \quad (x > 0, t \in \mathbb{R}) \\
v(x, 0) &= \phi(x), \quad (x > 0) \\
v_t(x, 0) &= \psi(x), \quad (x > 0) \\
v(0, t) &= 0, \quad (t \in \mathbb{R})
\end{align*}
$$

As we did for the diffusion equation, we introduce the odd extensions to the initial data. Consider $$u(x, t)$$, solution on $$\mathbb{R}$$ with $$\phi_{\text{odd}}$$ and $$\psi_{\text{odd}}$$ belong its initial data. Then, we have

$$
u(x, t) = \frac{1}{2} \left( \phi_{\text{odd}}(x - ct) + \phi_{\text{odd}}(x + ct) \right) + \frac{1}{2c} \int_{x - ct}^{x + ct} \psi_{\text{odd}}(y) dy
$$

since $$u(-x, t) = -u(x, t)$$, that is, $$u(0, t) = 0$$, and let

$$
v(x, t) \coloneq u(x, t) \big|_{x \geq 0}.
$$

For $$x > c\vert t\vert  \geq 0$$, one can write

$$
v(x, t) = \frac{1}{2} \left( \phi(x - ct) + \phi(x + ct) \right) + \frac{1}{2c} \int_{x - ct}^{x + ct} \psi(y) dy
$$

For $$0 \leq x < c\vert t\vert  = ct$$, we have, $$\phi_{\text{odd}}(x - ct) = -\phi(ct - x)$$, so

$$
\begin{align*}
v(x, t)
&= \frac{1}{2} \left( -\phi(ct - x) + \phi(x + ct) \right) + \frac{1}{2c} \int_{0}^{x+ct} \psi(y)dy + \frac{1}{2c} \int_{x-ct}^{0} \left[-\psi(-y)\right] dy \\
&= \frac{1}{2} \left( -\phi(ct - x) + \phi(x + ct) \right) + \frac{1}{2c} \int_{ct-x}^{x+ct} \psi(y)dy
\end{align*}
$$

Note that we may get similar result for $$0 < x < -ct$$, but a little bit different.

For the domain of dependence, we assume $$t > 0$$. Recall that d'Alembert's formula can be rewritten as

$$
u(x, t) = \frac{1}{2} \left[u(x - c\Delta t, t') + u(x + c\Delta t, t')\right] + \frac{1}{2c} \int_{x - c\Delta t}^{x + c\Delta t} u_t(s, t')ds, \quad \text{where } \Delta t = t - t'.
$$

Hence, up to $$t' = t - \frac{x}{c}$$, that is, $$x - c\Delta t = 0$$, for fixed $$(x, t)$$, we have

$$
v(x, t) = \frac{1}{2} \left[ v(x - c\Delta t, t') + v(x + c\Delta t, t') \right] + \frac{1}{2c} \int_{x - c\Delta t}^{x + c\Delta t} v_t(s, t') ds,
$$

up to $$t' = t - \frac{x}{c}$$, data at time $$t'$$ which determines $$v(x, t)$$ ranges from $$x - c\Delta t$$ to $$x + c\Delta t$$.

When $$0 < t' < t - \frac{x}{c}$$, since

$$
u(x, t') = v(x, t') \quad \text{if } x \geq 0 \quad \text{and} \quad u(x, t') = -u(-x, t'),
$$

we can get

$$
v(x, t) = \frac{1}{2} \left[ v(c\Delta t + x, t') - v(c\Delta t - x, t') \right] + \frac{1}{2c} \int_{c\Delta t - x}^{c\Delta t + x} v_t(s, t') ds.
$$

Therefore, the domain of dependence at time $$t'$$ is

$$
[c\Delta t - x, c\Delta t + x] = [c(t - t') - x, c(t - t') + x].
$$

#### Homogeneous Neumann Problem on the Half Line

One can verify that

$$
\begin{align*}
u(x, t) &= \frac{1}{2} \left( \phi_{\text{even}}(x - ct) + \phi_{\text{even}}(x + ct) \right) + \frac{1}{2c} \int_{x - ct}^{x + ct} \psi_{\text{even}}(y) dy
\end{align*}
$$

and when we define $$v(x, t) \coloneq u(x, t) \big\vert _{x \geq 0}$$.

#### Inhomogeneous Wave Equation on $$\mathbb{R}$$

$$
\begin{align*}
u_{tt} - c^2 u_{xx} &= f(x, t), \quad (x \in \mathbb{R}, t > 0) \\
u(x, 0) &= \phi(x), \quad (x \in \mathbb{R}) \\
u_t(x, 0) &= \psi(x), \quad (x \in \mathbb{R})
\end{align*}
$$

Our idea is similar to the inhomogeneous equation. Let

$$
v \coloneq u_t - cu_x \implies v_t + c v_x = f(x, t)
$$

since $$v(x, 0) = \psi(x) - c\phi'(x)$$. By the method of characteristics, we have

$$
\frac{d}{dt} v(x + ct, t) = f(x + ct, t)
$$

which implies

$$
\begin{align*}
v(x, t) &= v(x - ct, 0) + \int_{0}^{t} f(x - c(t-s), s) ds \\
v(y, s) &= v(y - cs, 0) + \int_{0}^{s} f(y - c(s-\tau), \tau) d\tau
\end{align*}
$$

note that $$y = x - cs + ct$$.
Again,

$$
\frac{d}{dt} u(x - ct, t) = v(x - ct, t)
$$

which implies that

$$
\begin{align*}
u(x, t)
&= u(x + ct) + \int_{0}^{t} v(x - cs + ct, s) ds \\
&= \phi(x + ct) + \int_{0}^{t} v(y - cs, 0)ds + \int_{0}^{t} \int_{0}^{s} f(y - cs + c\tau, \tau) d\tau ds \\
&= \frac{1}{2} \left( \phi(x - ct) + \phi(x + ct) \right) + \frac{1}{2c} \int_{x - ct}^{x + ct} \psi(y) dy +
\int_{0}^{t} \int_{\tau}^{t} f(x + ct - 2cs + c\tau, \tau) ds d\tau \\
&= \frac{1}{2} \left( \phi(x - ct) + \phi(x + ct) \right) + \frac{1}{2c} \int_{x - ct}^{x + ct} \psi(y) dy +
\frac{1}{2c} \int_{0}^{t} \int_{x - c(t-\tau)}^{x + c(t-\tau)} f(z, \tau) dz d\tau \\
&= \frac{1}{2} \left(\phi(x + ct) + \phi(x - ct)\right) + \frac{1}{2c} \int_{x - ct}^{x + ct} \psi(y) dy + \frac{1}{2c} \int\int_{\Delta} f,
\end{align*}
$$

during the calculation, we used the change of variable $$y = x - cs + ct$$ and $$z = x + ct - 2cs + c\tau$$ and where we define <span class="d-inline-block mw-100 overflow-auto align-middle">$$\Delta = \{(z, \tau) : 0 < \tau < t, \; x - c(t-\tau) < z < x + c(t-\tau)\}$$</span>.

### 3.3 $$L^{\infty}$$-Stability

<div class="real-analysis-statement" markdown="1">

**Definition.**

We define

$$
|| w ||_{\infty} \coloneq \sup_{x \in \mathbb{R}} |w(x)| \quad \text{: } L^{\infty}\text{-norm of } w
$$

$$
|| w ||_{\infty, T} \coloneq \sup_{\substack{x \in \mathbb{R} \\ t \in [0, T]}} |w(x, t)| \quad \text{ (}T > 0\text{ is fixed)}
$$

</div>

In the formula for solutions to inhomogeneous wave equation on $$\mathbb{R}$$,

$$
|u(x, t)| \leq || \phi ||_{\infty} + \frac{1}{2c}|| \psi ||_{\infty} \cdot 2cT + \frac{1}{2c} || f ||_{\infty, T} \cdot cT^2
$$

for $$t \leq T$$. Since we have a linearity in the equation, if $$u_i$$ ($$i = 1, 2$$) is the solution to

$$
\begin{align*}
(u_i)_{tt} - c^2 (u_i)_{xx} &= f_i(x, t), \quad (x \in \mathbb{R}, t > 0) \\
u_i(x, 0) &= \phi_i(x), \quad (x \in \mathbb{R}) \\
(u_i)_t(x, 0) &= \psi_i(x), \quad (x \in \mathbb{R}),
\end{align*}
$$

we have

$$
|| u_1 - u_2 ||_{\infty, T} \leq || \phi_1 - \phi_2 ||_{\infty} + T || \psi_1 - \psi_2 ||_{\infty} + \frac{T^2}{2} || f_1 - f_2 ||_{\infty, T}
$$

which implies the stability with respect to uniform norm.

## Chapter 4. Boundary Problems

### 4.1 Separation of Variables; the Dirichlet Condition

#### Homogeneous Wave Equation with Homogeneous Dirichlet Boundary Condition on a Finite Interval

Consider the following:

$$
\begin{align*}
u_{tt} - c^2 u_{xx} &= 0, \quad (0 < x < l, t > 0) \\
u(x, 0) &= \phi(x), \quad (0 < x < l) \\
u_t(x, 0) &= \psi(x), \quad (0 < x < l) \\
u(0, t) &= u(l, t) = 0, \quad (t > 0)
\end{align*}
$$

<div class="real-analysis-statement" markdown="1">

**Definition.**

A separated solution is of the form

$$
u(x, t) = X(x) T(t).
$$

</div>

<div class="real-analysis-statement" markdown="1">

**Observation.**

Plugging the separted solution into the equation gives

$$
X(t)T''(t) = c^2 X''(x)T(t)
$$

which implies that

$$
\frac{T''(t)}{c^2 T(t)} = -\frac{X''(x)}{X(x)} = \lambda
$$

is constant since it is independent of $$x$$ and $$t$$

</div>

Temporarily, we assume that $$\lambda > 0$$, such positivity would be justified later. Now we write

$$
\lambda = \beta^2 > 0 \implies X'' + \beta^2 X = 0 \quad \text{and} \quad T'' + c^2 \beta^2 T = 0
$$

which implies that

$$
\begin{align*}
T(t) &= A \cos(\beta ct) + B \sin(\beta ct) \\
X(x) &= C \cos(\beta x) + D \sin(\beta x)
\end{align*}
$$

Due to the boundary condition, we have

$$
0 = X(0) = X(l) \quad (\because 0 = u(0, t) = u(l, t))
$$

and note that $$X(0) = C$$ and $$X(l) = D \sin(\beta l)$$. Here, $$X(0) = 0$$ yields $$C = 0$$ and $$X(l) = 0$$ yields $$D\sin(\beta l) = 0$$. Since we are not interested in the trivial solution $$C = D = 0$$, we set $$D \neq 0$$, that is, $$\sin(\beta l) = 0$$.

Hence, for each $$n \in \mathbb{N}$$, we set

$$
\lambda_n = \left(\frac{n\pi}{l}\right)^2 \quad \text{and} \quad X_n(x) = \sin\left(\frac{n\pi}{l}x\right)
$$

solves

$$
X'' + \lambda X = 0
$$

that is, if $$\lambda$$ is chosen by $$\lambda_n$$, then $$X_n$$ solves $$X'' + \lambda_n X = 0$$.

For arbitrary chosen constants $$A_n, B_n$$, we have

$$
u_n(x, t) \coloneq \left( A_n \cos\left(\frac{n\pi c}{l}t\right) + B_n \sin\left(\frac{n\pi c}{l}t\right) \right) \sin\left(\frac{n\pi}{l}x\right) \quad \text{for } n \in \mathbb{N}
$$

solves the homogeneous wave equation with homogeneous Dirichlet boundary condition.

Due to the linearity, any finite sum

$$
u(x, t) = \sum_{n: \text{ finite}} \left(A_n \cos\left(\frac{n\pi c}{l}t\right) + B_n \sin\left(\frac{n\pi c}{l}t\right)\right) \sin\left(\frac{n\pi}{l}x\right)
$$

solves the homogeneous wave equation with homogeneous Dirichlet boundary condition.

<div class="real-analysis-statement" markdown="1">

**Question.**

What about the initial condition?

</div>

It has to be

$$
\begin{align*}
\phi(x) &= \sum_{n: \text{ finite}} A_n \sin\left(\frac{n\pi}{l}x\right) \\
\psi(x) &= \sum_{n: \text{ finite}} \frac{n\pi c}{l}B_n \sin\left(\frac{n\pi}{l}x\right)
\end{align*}
$$

Thus, if $$\phi$$ is a finite sum of $$\sin\left(\frac{n\pi}{l}x\right)$$, and $$\psi$$ is a finite sum of $$n \cdot \sin\left(\frac{n\pi}{l}x\right)$$, we have the explict solution according to the above formula.

<div class="real-analysis-statement" markdown="1">

**Question.**

What if one of the $$\psi$$ and $$\phi$$ is not in the form above?

</div>

In this case, we allow $$u$$ to be an infinite sum of $$u_n$$, that is, for sufficiently smooth<sup id="note-ref-2"><a href="#note-2" aria-label="Footnote 2">2</a></sup> $$\phi$$ and $$\psi$$, with

$$
\phi(0) = \phi(l) = \psi(0) = \psi(l) = 0,
$$

they can be written as an infinite sum of trigonometric functions by Fourier series. Which means that there exsits $$\{A_n\}_{n \geq 1}$$ and $$\{B_n\}_{n \geq 1}$$ satisfying

$$
\begin{align*}
\phi(x) &= \sum_{n=1}^{\infty} A_n \sin\left(\frac{n\pi}{l}x\right) \\
\psi(x) &= \sum_{n=1}^{\infty} \frac{n\pi c}{l}B_n \sin\left(\frac{n\pi}{l}x\right)
\end{align*}
$$

Then, out solution becomes

$$
u(x, t) = \sum_{n=1}^{\infty} \left(A_n \cos\left(\frac{n\pi c}{l}t\right) + B_n \sin\left(\frac{n\pi c}{l}t\right)\right) \sin\left(\frac{n\pi}{l}x\right)
$$

For your information, we may find $$A_n$$ and $$B_n$$ by using the Fourier coefficients.

$$
\begin{align*}
A_n &= \frac{<\phi, \sin\left(\frac{n\pi}{l}x\right)>}{<\sin\left(\frac{n\pi}{l}x\right), \phi>} = \frac{\int_{0}^{l} \phi(x) \sin\left(\frac{n\pi}{l}x\right) dx}{\int_{0}^{l} \sin^2\left(\frac{n\pi}{l}x\right) dx} \\
\frac{n\pi c}{l} B_n &= \frac{<\psi, \sin\left(\frac{n\pi}{l}x\right)>}{<\sin\left(\frac{n\pi}{l}x\right), \sin\left(\frac{n\pi}{l}x\right)>}
\end{align*}
$$

## Footnotes

<ol markdown="1">

<li id="note-1" markdown="1">

We use the odd extension of $$f$$ only in $$x$$.

<a href="#note-ref-1" aria-label="Back to reference 1">↩</a>

</li>

<li id="note-2" markdown="1">

Not necessarily $$\phi, \psi \in C^{\infty}$$, just $$\psi, \phi \in C^1$$ or $$C^{\frac{1}{2}\epsilon}$$

<a href="#note-ref-2" aria-label="Back to reference 2">↩</a>

</li>

</ol>

{% endraw %}

<!-- prettier-ignore-end -->
