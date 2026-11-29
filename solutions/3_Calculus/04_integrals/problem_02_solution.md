# Problem 2. Powers, Roots, and the Domain

## Problem

Compute

$$
\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)\,dx.
$$

First rewrite each term of the integrand in power form, determine the domain of the original integrand, and verify the antiderivative by differentiation.

## Solution

### Named quantities

- $f(x)=2\sqrt{x}+\frac{3}{x^2}-x^{1/3}$ is the given integrand.
- $D_f$ is the domain of the original expression $f(x)$.
- $F(x)$ denotes a general antiderivative of $f(x)$, and $C\in\mathbb{R}$ is the arbitrary constant of integration.
- $n$ denotes the exponent in each power term $x^n$.

### Step 1 - Rewrite as powers and find the domain

**Radical and reciprocal exponent identities.** Writing $\sqrt{x}=x^{1/2}$ and $\frac{1}{x^2}=x^{-2}$ converts every term into power form $cx^n$, which prepares the integrand for the power rule of integration:

$$
f(x)=2\sqrt{x}+\frac{3}{x^2}-x^{1/3}=2x^{1/2}+3x^{-2}-x^{1/3}.
$$

For the original expression $f(x)$, the square root $\sqrt{x}$ requires $x\ge 0$, the denominator $x^2$ requires $x\neq 0$, and $x^{1/3}=\sqrt[3]{x}$ is defined for all real $x$. Intersecting $x\ge 0$ and $x\neq 0$ gives the domain

$$
D_f=(0,\infty),
$$

that is, $x>0$.

### Step 2 - Integrate term by term

**Power rule for integration.** For any exponent $n\neq -1$, $\int x^n\,dx=\frac{x^{n+1}}{n+1}+C$ reverses power differentiation by increasing the exponent $n$ by $1$ and dividing by the new exponent $n+1$. By linearity of integration, it applies to each term here because $n=\frac{1}{2}$, $n=-2$, and $n=\frac{1}{3}$ are all different from $-1$:

$$
\begin{aligned}
\int 2x^{1/2}\,dx&=2\cdot\frac{x^{1/2+1}}{\frac{1}{2}+1}=2\cdot\frac{x^{3/2}}{3/2}=\frac{4}{3}x^{3/2}, \\
\int 3x^{-2}\,dx&=3\cdot\frac{x^{-2+1}}{-2+1}=3\cdot\frac{x^{-1}}{-1}=-3x^{-1}=-\frac{3}{x}, \\
\int (-x^{1/3})\,dx&=-\frac{x^{1/3+1}}{\frac{1}{3}+1}=-\frac{x^{4/3}}{4/3}=-\frac{3}{4}x^{4/3}.
\end{aligned}
$$

Combining the three antiderivatives and adding the integration constant $C\in\mathbb{R}$ on $D_f=(0,\infty)$ yields

$$
F(x)=\frac{4}{3}x^{3/2}-\frac{3}{x}-\frac{3}{4}x^{4/3}+C.
$$

### Verification

**Differentiation check.** Differentiating $F(x)$ term by term using $\frac{d}{dx}(cx^r)=crx^{r-1}$ tests whether $F'(x)$ reproduces $f(x)$:

$$
\begin{aligned}
F'(x)
&=\frac{4}{3}\cdot\frac{3}{2}x^{1/2}-3(-1)x^{-2}-\frac{3}{4}\cdot\frac{4}{3}x^{1/3}+0 \\
&=2x^{1/2}+3x^{-2}-x^{1/3} \\
&=2\sqrt{x}+\frac{3}{x^2}-x^{1/3}=f(x).
\end{aligned}
$$

This proves that $F(x)$ is a valid antiderivative of $f(x)$ on $(0,\infty)$.

### Conceptual interpretation

Rewriting roots and fractions as fractional or negative powers brings all three terms under a single integration rule, while tracking $D_f=(0,\infty)$ ensures the antiderivative is stated on the interval where the original expression is defined.

## Final Answer

- Rewritten integrand: $2x^{1/2}+3x^{-2}-x^{1/3}$.
- Domain of the original expression: $D_f=(0,\infty)$ ($x>0$).
- Indefinite integral:

$$
\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)\,dx=\frac{4}{3}x^{3/2}-\frac{3}{x}-\frac{3}{4}x^{4/3}+C,\qquad x>0.
$$
