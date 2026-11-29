# Problem 10. The Tangent Line as an Application of the Derivative

## Problem statement

For

$$
f(x)=x^2-3x+1,
$$

find the equation of the tangent line at the point with $x=2$. State the point of tangency, the derivative value $f'(2)$, and the tangent-line equation, and verify by substitution that the point lies on the line.

## Named quantities

- $x_0=2$ is the tangency coordinate.
- $y_0=f(x_0)$ is the tangency height.
- $m=f'(x_0)$ is the tangent slope.

## Step 1 - Find the point of tangency

$$
y_0=f(2)=2^2-3(2)+1=4-6+1=-1.
$$

Thus the point is $(2,-1)$.

## Step 2 - Find the derivative and slope

**Power and sum rules.** Differentiating $f(x)=x^2-3x+1$ term by term using $\frac{d}{dx}(cx^r)=crx^{r-1}$ gives the instantaneous slope at any $x$:

$$
f'(x)=2x-3.
$$

At $x=2$,

$$
m=f'(2)=4-3=1.
$$

## Step 3 - Write the tangent line

**Tangent-line formula.** Given a tangency point $(x_0,y_0)$ and slope $m=f'(x_0)$, the line is $y-y_0=m(x-x_0)$; it is the unique affine line with the graph's instantaneous slope.

$$
y-(-1)=1(x-2).
$$

Simplifying,

$$
y=x-3.
$$

## Verification

Substitute $(2,-1)$ into $y=x-3$:

$$
-1=2-3=-1.
$$

The point lies on the tangent, and the line slope $1$ equals $f'(2)$.

## Interpretation

The tangent rises one unit vertically for each unit of horizontal change at $(2,-1)$.

## Final answer

$$
(2,-1),\qquad f'(2)=1,\qquad y=x-3.
$$
