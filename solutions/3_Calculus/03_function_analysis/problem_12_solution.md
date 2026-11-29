# Problem 12. A Function with an Absolute Value

## Problem

Analyze

$$
f(x)=|x^2-4|.
$$

First sketch $y=x^2-4$, then explain the geometric effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

## Solution

### Named quantities

- $g(x)=x^2-4$ is the underlying quadratic function on $\mathbb{R}$.
- $f(x)=|g(x)|=|x^2-4|$ is the absolute-value function.
- $f'_-(x_0)$ and $f'_+(x_0)$ are the left-hand and right-hand derivatives at $x_0$.
- `M` marks the local maximum and `c` marks the corners on the reflected graph.

### Step 1 - Sketch $y=x^2-4$ and explain the absolute value

The graph of $g(x)=x^2-4$ is an upward-opening parabola with vertex $(0,-4)$ and zeros at $x=-2$ and $x=2$:

```text
y = x^2 - 4
  5 *              |              *
     *             |             *
      *            |            *
       *           |           *
        *          |          *
  0 +----*---------+---------*----+ x
          **       |       **
            *      |      *
             ***   |   ***
 -4             *******
   -3   -2         0         2    3
```

**Definition of absolute value.** Since $|y|=y$ for $y\ge 0$ and $|y|=-y$ for $y<0$, applying $|\cdot|$ keeps the graph of $g(x)=x^2-4$ unchanged where $x^2-4\ge 0$ ($|x|\ge 2$) and reflects the negative portion on $(-2,2)$ across the $x$-axis. This gives the piecewise formula

$$
f(x)=
\begin{cases}
x^2-4, & |x|\ge 2, \\
4-x^2, & |x|<2,
\end{cases}
$$

and the reflected graph:

```text
y = |x^2 - 4|
 5 *              |              *
                  |
 4  *           **M**           *
              **  |  **
     *       *    |    *       *
            *     |     *
      *    *      |      *    *
          *       |       *
       * *        |        * *
                  |
 0 +----c---------+---------c----+ x
  -3   -2         0         2    3
```

### Step 2 - Monotonicity and extrema

Differentiating each smooth open piece gives $f'(x)=2x$ on $(-\infty,-2)\cup(2,\infty)$ and $f'(x)=-2x$ on $(-2,2)$. Checking signs:
- $f'(x)<0$ on $(-\infty,-2)$ and $(0,2)$ ($f$ decreasing);
- $f'(x)>0$ on $(-2,0)$ and $(2,\infty)$ ($f$ increasing).

Hence $f$ has a local maximum at $M=(0,4)$ and global minima at $c=(-2,0)$ and $c=(2,0)$ with value $0$.

### Step 3 - Points of nondifferentiability and geometric justification

**Differentiability criterion via one-sided derivatives.** A function $f$ is differentiable at $x_0$ if and only if both one-sided limits $f'_-(x_0)=\lim_{h\to 0^-}\frac{f(x_0+h)-f(x_0)}{h}$ and $f'_+(x_0)=\lim_{h\to 0^+}\frac{f(x_0+h)-f(x_0)}{h}$ exist and are equal.

At $x_0=-2$:
- From the left ($h<0$), $f(-2+h)=(-2+h)^2-4=-4h+h^2$, so $f'_-(-2)=\lim_{h\to 0^-}(-4+h)=-4$.
- From the right ($h>0$), $f(-2+h)=4-(-2+h)^2=4h-h^2$, so $f'_+(-2)=\lim_{h\to 0^+}(4-h)=+4$.

At $x_0=2$:
- From the left ($h<0$), $f(2+h)=4-(2+h)^2=-4h-h^2$, so $f'_-(2)=\lim_{h\to 0^-}(-4-h)=-4$.
- From the right ($h>0$), $f(2+h)=(2+h)^2-4=4h+h^2$, so $f'_+(2)=\lim_{h\to 0^+}(4+h)=+4$.

Because $-4\neq +4$ at both $x=-2$ and $x=2$, $f'(x)$ does not exist at $x=\pm 2$. Geometrically, reflecting the negative arch across the $x$-axis negates its nonzero slopes at the $x$-intercepts, turning smooth crossings into sharp V-shaped corners where no unique tangent line exists.

### Verification

Testing $f$ at $x=0$ and $x=\pm 3$ confirms $f(0)=|0-4|=4$ and $f(\pm 3)=|9-4|=5$, matching the reflected graph. Also $f(x)\ge 0$ everywhere with $f(\pm 2)=0$, confirming global minima at $(\pm 2,0)$.

### Geometric interpretation

The absolute value creates a W-like curve with a smooth arch peaking at $(0,4)$ and two sharp corners at $(\pm 2,0)$ where the downward slope $-4$ abruptly jumps to upward slope $+4$.

## Final Answer

- $f(x)=|x^2-4|$ agrees with $x^2-4$ for $|x|\ge 2$ and reflects $(-2,2)$ to $4-x^2$.
- Decreasing on $(-\infty,-2)$ and $(0,2)$; increasing on $(-2,0)$ and $(2,\infty)$; global minima $(\pm 2,0)$ and local maximum $(0,4)$.
- $f'(x)$ does not exist at $x=-2$ and $x=2$, where reflection forms sharp corners with opposite one-sided derivatives $-4$ and $+4$.
