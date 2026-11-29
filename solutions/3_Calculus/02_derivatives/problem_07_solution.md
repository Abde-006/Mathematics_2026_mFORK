# Problem 7. A Trigonometric Composition

## Problem statement

For

$$
f(x)=\sin(x^2+1),
$$

compute $f'(x)$, explicitly identifying the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Named quantities

- $u(x)=x^2+1$ is the inner function.
- $g(u)=\sin u$ is the outer function.

## Step 1 - Differentiate the inner function

By the power and constant rules, the inner polynomial $u(x)=x^2+1$ has derivative

$$
u'(x)=2x.
$$

## Step 2 - Differentiate the outer function

**Derivative of sine.** The outer function $g(u)=\sin u$ has derivative $g'(u)=\cos u$, giving the rate of change with respect to the intermediate variable $u$:

$$
g'(u)=\cos u.
$$

Substituting $u=x^2+1$ gives

$$
g'(u(x))=\cos(x^2+1).
$$

## Step 3 - Apply the chain rule

**Chain rule.** For a composite function $f(x)=g(u(x))$, $f'(x)=g'(u(x))u'(x)$ multiplies the outer derivative evaluated at $u(x)$ by the inner derivative $u'(x)$. It applies here because $\sin(x^2+1)$ composes $g(u)=\sin u$ with $u(x)=x^2+1$:

$$
f'(x)=\cos(x^2+1)\cdot 2x=2x\cos(x^2+1).
$$

## Step 4 - Determine the sign at zero

$$
f'(0)=2(0)\cos(1)=0.
$$

## Verification

For small positive $x$, $2x>0$ and $\cos(x^2+1)$ is close to $\cos1>0$, so $f'(x)>0$ for sufficiently small positive $x$. For small negative $x$, $f'(x)<0$.

## Interpretation

The sign changes from negative to positive through $x=0$, consistent with $f'(0)=0$ and a local minimum of $f$ near $x=0$.

## Final answer

$$
f'(x)=2x\cos(x^2+1),
\qquad
f'(0)=0.
$$
