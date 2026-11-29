# Problem 13. An Integral Depending on the Upper Limit

## Problem

Let

$$
F(x)=\int_0^x(t^2+1)\,dt.
$$

Determine $F(x)$, compute $F'(x)$, compare $F'(x)$ with the integrand, and explain in your own words why the height of the graph describes the local rate of increase of the accumulated area.

## Solution

### Named quantities

- $t$ is the dummy integration variable.
- $f(t)=t^2+1$ is the continuous, positive integrand.
- $x$ is the variable upper limit of integration.
- $F(x)=\int_0^x(t^2+1)\,dt$ is the area-accumulation function from $0$ to $x$.
- $h>0$ is a small horizontal increment in the upper limit $x$.

### Step 1 - Determine $F(x)$

**Fundamental Theorem of Calculus (evaluation).** If $G'(t)=f(t)$, then $\int_a^x f(t)\,dt=G(x)-G(a)$ computes the accumulated signed area from $t=a$ to $t=x$. Taking the power-rule antiderivative $G(t)=\frac{t^3}{3}+t$ of $f(t)=t^2+1$ with $a=0$ gives

$$
\begin{aligned}
F(x)
&=\int_0^x(t^2+1)\,dt \\
&=\left[\frac{t^3}{3}+t\right]_0^x \\
&=\left(\frac{x^3}{3}+x\right)-\left(\frac{0^3}{3}+0\right) \\
&=\frac{x^3}{3}+x.
\end{aligned}
$$

### Step 2 - Compute $F'(x)$ and compare with the integrand

**Power rule for differentiation.** Differentiating $F(x)=\frac{x^3}{3}+x$ term by term gives

$$
F'(x)=\frac{d}{dx}\left(\frac{x^3}{3}+x\right)=x^2+1.
$$

Comparing $F'(x)=x^2+1$ with the integrand $f(t)=t^2+1$ shows that $F'(x)=f(x)$: differentiating the accumulation integral with respect to its upper limit recovers the integrand evaluated at $t=x$, in direct agreement with the Fundamental Theorem of Calculus.

### Verification

Checking $F(0)$ and estimating $F(1)$ independently confirms $F(x)=\frac{x^3}{3}+x$:
- At $x=0$, an integral with equal limits vanishes, and indeed $F(0)=\frac{0}{3}+0=0$.
- On $[0,1]$, $1\le t^2+1\le 2$, so by the integral bounds property $1\cdot 1\le F(1)\le 2\cdot 1$; the formula gives $F(1)=\frac{1}{3}+1=\frac{4}{3}$, which satisfies $1<\frac{4}{3}<2$.

### Geometric interpretation (local rate of accumulated area)

When the upper limit moves from $x$ to $x+h$ (for a small $h>0$), the accumulated area grows by a thin vertical strip between $t=x$ and $t=x+h$ of width $h$ and height approximately $f(x)=x^2+1$. Thus

$$
F(x+h)-F(x)\approx (x^2+1)h,
$$

so the average rate of area change is $\frac{F(x+h)-F(x)}{h}\approx x^2+1$. Letting $h\to 0$ shows that the instantaneous rate of increase $F'(x)$ equals the height $x^2+1$ at the moving right boundary: taller sections of the curve add area faster per unit step in $x$.

## Final Answer

$$
F(x)=\frac{x^3}{3}+x,\qquad F'(x)=x^2+1=f(x),
$$

which equals the integrand evaluated at the upper limit $x$, because the graph's height at $x$ gives the area added per unit increase in $x$.
