# Problem 4. Substitution as Reversing the Chain Rule

## Problem

Compute

$$
\int 2x(x^2+1)^4\,dx.
$$

Before calculating, identify a candidate for the substitution variable $u$, show that its derivative appears in the integrand, and finally verify the result by differentiation.

## Solution

### Named quantities

- $I=\int 2x(x^2+1)^4\,dx$ is the target indefinite integral.
- $u=x^2+1$ is the inner substitution variable.
- $du$ is the differential of $u$.
- $F(x)$ is the resulting antiderivative, and $C\in\mathbb{R}$ is the constant of integration.

### Step 1 - Identify $u$ and verify that its derivative appears

In the integrand $2x(x^2+1)^4$, the inner polynomial $x^2+1$ is raised to the fourth power while $2x$ multiplies it. Choose the inner expression as the new variable:

$$
u=x^2+1.
$$

Differentiating $u$ with respect to $x$ gives

$$
\frac{du}{dx}=2x,
$$

so $du=2x\,dx$. The derivative $2x$ of $u=x^2+1$ appears explicitly as a factor in the integrand, meaning $2x\,dx$ can be replaced directly by $du$.

### Step 2 - Substitute and integrate

**Substitution rule.** For a composite integrand of the form $g(u(x))u'(x)$, substituting $u=u(x)$ and $du=u'(x)\,dx$ reverses the chain rule and transforms $\int g(u(x))u'(x)\,dx$ into $\int g(u)\,du$. Applying this with $g(u)=u^4$ and then using the power rule $\int u^n\,du=\frac{u^{n+1}}{n+1}+C$ ($n=4\neq -1$) gives

$$
\begin{aligned}
I
&=\int (x^2+1)^4(2x\,dx) \\
&=\int u^4\,du \\
&=\frac{u^5}{5}+C \\
&=\frac{(x^2+1)^5}{5}+C.
\end{aligned}
$$

### Verification

Differentiating $F(x)=\frac{(x^2+1)^5}{5}+C$ by the chain rule tests whether it reproduces the integrand:

$$
F'(x)=\frac{d}{dx}\left(\frac{(x^2+1)^5}{5}+C\right)
=\frac{5(x^2+1)^4}{5}\cdot\frac{d}{dx}(x^2+1)+0
=2x(x^2+1)^4.
$$

This matches the integrand identically, confirming the substitution and power-rule steps.

### Conceptual interpretation

Substitution systematically reverses the chain rule: recognizing $2x$ as the inner derivative $(x^2+1)'$ collapses a complicated product into the simple power integral $\int u^4\,du$.

## Final Answer

$$
\int 2x(x^2+1)^4\,dx=\frac{(x^2+1)^5}{5}+C.
$$
