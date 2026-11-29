# Problem 9. Definite Integral and Geometric Area

## Problem

Compute

$$
\int_{-1}^{2}x\,dx.
$$

Then separately compute the geometric areas of the parts of the graph of $y=x$ below and above the $x$-axis on $[-1,2]$, and explain why the definite integral and total geometric area differ.

## Solution

### Named quantities

- $f(x)=x$ is the integrand on $[-1,2]$.
- $I=\int_{-1}^{2}x\,dx$ is the definite integral.
- $A_{\mathrm{below}}$ is the geometric area between $y=x$ and the $x$-axis on $[-1,0]$, where $f(x)\le 0$.
- $A_{\mathrm{above}}$ is the geometric area between $y=x$ and the $x$-axis on $[0,2]$, where $f(x)\ge 0$.
- $A_{\mathrm{total}}=A_{\mathrm{below}}+A_{\mathrm{above}}$ is the total geometric area.

### Step 1 - Compute the definite integral

**Fundamental Theorem of Calculus.** If $F$ is an antiderivative of a continuous function $f$ on $[a,b]$, then $\int_a^b f(x)\,dx=F(b)-F(a)$, computing the net signed accumulation of $f$ over $[a,b]$. Using $F(x)=\frac{x^2}{2}$ on $[-1,2]$ gives

$$
\begin{aligned}
I=\int_{-1}^{2}x\,dx
&=\left[\frac{x^2}{2}\right]_{-1}^{2} \\
&=\frac{2^2}{2}-\frac{(-1)^2}{2} \\
&=2-\frac{1}{2} \\
&=\frac{3}{2}.
\end{aligned}
$$

Splitting the integral at the zero $x=0$ isolates the signed pieces:

$$
\int_{-1}^{0}x\,dx=\left[\frac{x^2}{2}\right]_{-1}^{0}=0-\frac{1}{2}=-\frac{1}{2},\qquad
\int_0^2 x\,dx=\left[\frac{x^2}{2}\right]_0^2=2-0=2.
$$

### Step 2 - Compute the geometric areas below and above the $x$-axis

**Triangle area formula.** The area of a right triangle with base $b$ and height $h$ is $A=\frac{1}{2}bh$. It applies to both subintervals because $y=x$ is linear and crosses the $x$-axis at $x=0$:
- On $[-1,0]$, the region below the $x$-axis is a right triangle with base $1$ (from $-1$ to $0$) and height $1$ (since $|f(-1)|=1$):

$$
A_{\mathrm{below}}=\frac{1}{2}(1)(1)=\frac{1}{2}.
$$

- On $[0,2]$, the region above the $x$-axis is a right triangle with base $2$ (from $0$ to $2$) and height $2$ (since $f(2)=2$):

$$
A_{\mathrm{above}}=\frac{1}{2}(2)(2)=2.
$$

Adding both nonnegative areas gives the total geometric area:

$$
A_{\mathrm{total}}=A_{\mathrm{below}}+A_{\mathrm{above}}=\frac{1}{2}+2=\frac{5}{2}.
$$

### Verification

Comparing the signed integral with the difference of geometric areas gives

$$
A_{\mathrm{above}}-A_{\mathrm{below}}=2-\frac{1}{2}=\frac{3}{2}=I,
$$

which independently confirms the Fundamental Theorem of Calculus calculation using geometry alone.

### Geometric interpretation and explanation of the difference

The definite integral $\int_{-1}^{2}x\,dx=\frac{3}{2}$ measures **signed** accumulation: the region below the $x$-axis contributes $-A_{\mathrm{below}}=-\frac{1}{2}$ and partially cancels the region above the $x$-axis ($+A_{\mathrm{above}}=+2$). By contrast, total geometric area measures $\int_{-1}^{2}|x|\,dx$, treating all regions positively so both areas add to $A_{\mathrm{total}}=\frac{5}{2}$.

## Final Answer

- Definite integral: $\int_{-1}^{2}x\,dx=\frac{3}{2}$.
- Geometric areas: $A_{\mathrm{below}}=\frac{1}{2}$ and $A_{\mathrm{above}}=2$, giving total geometric area $\frac{5}{2}$.
- Difference: the definite integral subtracts the area below the $x$-axis from the area above, whereas geometric area adds both nonnegative areas.
