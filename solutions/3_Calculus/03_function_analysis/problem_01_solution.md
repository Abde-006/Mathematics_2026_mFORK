# Problem 1. A Cubic Polynomial

## Problem

Analyze the monotonicity and extrema of

$$
f(x)=x^3-3x^2+2.
$$

Then sketch the graph based on the results and mark both critical points.

## Solution

### Named quantities

- $f(x)=x^3-3x^2+2$ is the given cubic polynomial on $\mathbb{R}$.
- $f'(x)$ is the first derivative of $f$, giving the tangent slope at $x$.
- $M$ denotes the local maximum point and $m$ denotes the local minimum point.

### Step 1 - Differentiate and find critical points

**Power rule and critical-point condition.** For $cx^r$, $\frac{d}{dx}(cx^r)=crx^{r-1}$. An interior extremum of a differentiable function can occur only at a critical point where $f'(x)=0$ (horizontal tangent). Differentiating term by term gives

$$
f'(x)=3x^2-6x+0=3x(x-2).
$$

Setting $f'(x)=0$ yields the critical points $x=0$ and $x=2$.

### Step 2 - Sign chart and monotonicity

**First-derivative monotonicity test.** On any interval where $f'(x)>0$, $f$ is strictly increasing; where $f'(x)<0$, $f$ is strictly decreasing. Testing the signs of $3x$ and $(x-2)$ on the intervals separated by $x=0$ and $x=2$:

$$
\begin{aligned}
x<0 &: 3x<0,\ (x-2)<0 \implies f'(x)>0, \\
0<x<2 &: 3x>0,\ (x-2)<0 \implies f'(x)<0, \\
x>2 &: 3x>0,\ (x-2)>0 \implies f'(x)>0.
\end{aligned}
$$

Thus $f$ increases on $(-\infty,0)$ and $(2,\infty)$, and decreases on $(0,2)$.

### Step 3 - Critical values and extremum classification

**First-derivative extremum test.** If $f'$ changes from positive to negative at $x_0$, $(x_0,f(x_0))$ is a local maximum; if $f'$ changes from negative to positive, it is a local minimum. Evaluating $f$ at $x=0$ and $x=2$:

$$
f(0)=0^3-3(0)^2+2=2,\qquad f(2)=2^3-3(2)^2+2=8-12+2=-2.
$$

At $x=0$, $f'$ changes from positive to negative, so $M=(0,2)$ is a local maximum. At $x=2$, $f'$ changes from negative to positive, so $m=(2,-2)$ is a local minimum.

### Verification

Using the second derivative $f''(x)=6x-6$ independently tests concavity at the critical points: $f''(0)=-6<0$ confirms $M=(0,2)$ is a local maximum, and $f''(2)=6>0$ confirms $m=(2,-2)$ is a local minimum. Also $f(1)=1-3+2=0$ confirms the root between $(0,2)$ and $(2,-2)$, and $x^3\to\pm\infty$ confirms the cubic end behavior.

### Step 4 - Sketch of the graph

```text
  2       **M**                     *
         *  |  **
        *   |    *                 *
       *    |     **
  0 +-*-----+-------*-------+-----*-+ x
            |        **          *
     *      |          *        *
            |           **     *
 -2 *       |             **m**
   -1       0       1       2       3
```

Markers: `M` marks the local maximum $(0,2)$, and `m` marks the local minimum $(2,-2)$.

### Geometric interpretation

The cubic rises from $-\infty$ to a peak at $(0,2)$, descends across the $x$-axis at $(1,0)$ to a trough at $(2,-2)$, and rises to $+\infty$.

## Final Answer

- Increasing on $(-\infty,0)$ and $(2,\infty)$; decreasing on $(0,2)$.
- Local maximum at $M=(0,2)$ and local minimum at $m=(2,-2)$, as marked on the sketch.
