# Problem 2. A Parabola from the Perspective of the Derivative

## Problem

For $f(x)=x^2-4x+1$, find the minimum using the derivative, compare the result with the vertex form, and explain why both approaches lead to the same point.

## Solution

### Named quantities

- $f(x)=x^2-4x+1$ is the given quadratic function on $\mathbb{R}$.
- $f'(x)$ is the derivative (slope of the tangent line).
- $(h,k)$ denotes the vertex of the parabola $y=(x-h)^2+k$.

### Step 1 - Find the critical point via the derivative

**Critical-point and first-derivative test.** For a differentiable function on $\mathbb{R}$, an interior extremum occurs where $f'(x)=0$ (horizontal tangent), and a sign change of $f'(x)$ from negative to positive establishes a local minimum. Differentiating $f(x)=x^2-4x+1$ by the power rule gives

$$
f'(x)=2x-4=2(x-2).
$$

Setting $f'(x)=0$ gives $2(x-2)=0$, so $x=2$ is the unique critical point. Since $f'(x)<0$ for $x<2$ and $f'(x)>0$ for $x>2$, $f$ decreases on $(-\infty,2)$ and increases on $(2,\infty)$, making $x=2$ the global minimum.

### Step 2 - Compute the minimum value

Substituting $x=2$ into $f(x)$ gives

$$
f(2)=2^2-4(2)+1=4-8+1=-3.
$$

Thus the minimum point is $(2,-3)$.

### Step 3 - Vertex-form comparison and explanation

**Completing the square.** Rewriting $x^2-4x+1$ in vertex form $(x-h)^2+k$ isolates the squared distance from the axis of symmetry:

$$
f(x)=(x^2-4x+4)-4+1=(x-2)^2-3.
$$

Because $(x-2)^2\ge 0$ for every real $x$ with equality only at $x=2$, the vertex is $(h,k)=(2,-3)$ and the minimum value is $-3$.

Both approaches lead to the same point because completing the square writes $f(x)=(x-h)^2+k$, whose derivative is $f'(x)=2(x-h)$. Hence the algebraic condition $x-h=0$ that minimizes $(x-h)^2$ is equivalent to the calculus condition $f'(x)=0$ locating the horizontal tangent at the vertex.

### Verification

Evaluating the second derivative gives $f''(x)=2>0$ everywhere, proving that $f$ is strictly convex on $\mathbb{R}$ and independently confirming that $(2,-3)$ is the global minimum.

### Geometric interpretation

At the lowest point $(2,-3)$ of an upward-opening parabola, the axis of symmetry $x=2$ passes through the vertex and the tangent line is horizontal ($y=-3$).

## Final Answer

Both the derivative method and the vertex form $(x-2)^2-3$ yield the global minimum $-3$ at $x=2$, i.e., $(2,-3)$, because $f'(x)=2(x-2)=0$ coincides with $(x-2)^2=0$.
