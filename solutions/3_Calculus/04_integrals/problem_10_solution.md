# Problem 10. Definite Integral and Checking the Result

## Problem

Before carrying out the exact calculation, estimate the range of possible values for

$$
\int_0^2(x^2+1)\,dx
$$

using the inequality $1\le x^2+1\le 5$ on $[0,2]$. Only then compute the integral exactly, compare the exact value with the estimate, and explain what types of computational error such a bound check can detect.

## Solution

### Named quantities

- $f(x)=x^2+1$ is the continuous integrand on $[a,b]=[0,2]$.
- $m=1$ and $M=5$ are the minimum and maximum bounds of $f(x)$ on $[0,2]$.
- $b-a=2-0=2$ is the interval length.
- $I=\int_0^2(x^2+1)\,dx$ is the definite integral.

### Step 1 - Estimate the integral using bounds

**Integral bounds property.** If a continuous function $f$ satisfies $m\le f(x)\le M$ for all $x\in[a,b]$, then

$$
m(b-a)\le\int_a^b f(x)\,dx\le M(b-a).
$$

This inequality compares the region under $y=f(x)$ with two rectangles of base $b-a$ and heights $m$ and $M$. Substituting $m=1$, $M=5$, and $b-a=2$ gives

$$
1\cdot 2\le I\le 5\cdot 2,
$$

so

$$
2\le I\le 10.
$$

### Step 2 - Compute the integral exactly

**Fundamental Theorem of Calculus.** Using the power-rule antiderivative $F(x)=\frac{x^3}{3}+x$ of $f(x)=x^2+1$ on $[0,2]$ gives $I=F(2)-F(0)$:

$$
\begin{aligned}
I
&=\int_0^2(x^2+1)\,dx \\
&=\left[\frac{x^3}{3}+x\right]_0^2 \\
&=\left(\frac{2^3}{3}+2\right)-\left(\frac{0^3}{3}+0\right) \\
&=\frac{8}{3}+2=\frac{14}{3}\approx 4.667.
\end{aligned}
$$

### Verification and comparison with the estimate

Comparing the exact result with the predicted range shows

$$
2 < \frac{14}{3}\approx 4.667 < 10,
$$

so the exact value lies well inside $[2,10]$. As a sharper check, the midpoint rectangle at $x=1$ has height $f(1)=2$ and area $2\cdot 2=4$, which is close to $4.667$ and slightly below it because $x^2+1$ is convex.

### Conceptual interpretation (errors detected by a bound check)

Because the true integral must lie in $[2,10]$, this bound check immediately catches **gross errors** that fall outside $[2,10]$, such as:
- sign errors (e.g., obtaining a negative value for a positive integrand),
- swapped limits of integration,
- omitting the constant term $+1$ or the interval width, or
- major antiderivative/arithmetic mistakes (e.g., writing $\frac{x^3}{3}$ without dividing by $3$, giving $8+2=10$ or larger).

It does not guarantee exactness against small errors that still remain within $[2,10]$.

## Final Answer

- Estimated range: $2\le\int_0^2(x^2+1)\,dx\le 10$.
- Exact value: $\frac{14}{3}$ (satisfies $2<\frac{14}{3}<10$).
- Errors detected: gross errors that push the calculated value outside $[2,10]$, such as wrong signs, swapped limits, or large arithmetic/antiderivative mistakes.
