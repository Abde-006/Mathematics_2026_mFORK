# Problem 9. A Logarithm and the Chain Rule

## Problem statement

For

$$
f(x)=\ln(x^2+1),
$$

compute $f'(x)$, determine its sign for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

## Named quantities

- $u=x^2+1$ is the inner expression.
- $m=f'(x)$ is the derivative.

## Step 1 - Apply the chain rule

**Logarithmic chain rule.** For a positive differentiable function $u(x)$, $\frac{d}{dx}\ln u=\frac{1}{u}\frac{du}{dx}$ multiplies the outer derivative $\frac{1}{u}$ of $\ln u$ by the inner rate of change $\frac{du}{dx}$. It applies here because $u=x^2+1\ge 1>0$ for all real $x$:

$$
\frac{d}{dx}\ln u=\frac{1}{u}\frac{du}{dx}.
$$

The inner derivative is $\frac{du}{dx}=2x$, so substituting $u=x^2+1$ and $\frac{du}{dx}=2x$ gives

$$
f'(x)=\frac{1}{x^2+1}(2x)=\frac{2x}{x^2+1}.
$$

## Step 2 - Determine the sign

The denominator $x^2+1$ is positive for every real $x$. Thus the sign is the sign of $2x$:

$$
\begin{aligned}
x<0 &: f'(x)<0, \\
x=0 &: f'(0)=0, \\
x>0 &: f'(x)>0.
\end{aligned}
$$

## Verification

At $x=1$, $f'(1)=1$. At $x=-1$, $f'(-1)=-1$. The derivatives agree by symmetry with the even function $f(x)$.

## Interpretation

The function decreases for $x<0$, has horizontal tangent at $x=0$, and increases for $x>0$. Its minimum is $f(0)=\ln1=0$.

## Final answer

$$
f'(x)=\frac{2x}{x^2+1}.
$$

It is negative for $x<0$, zero at $x=0$, and positive for $x>0$.
