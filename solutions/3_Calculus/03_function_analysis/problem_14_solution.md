# Problem 14. Reconstructing Information from the Derivative

## Problem

It is known that

$$
f'(x)=(x-1)(x+2).
$$

Determine the monotonicity and the locations of the extrema of $f$, and sketch a possible qualitative shape of the function. Then, for

$$
g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x,
$$

verify that $g'(x)=(x-1)(x+2)$ and compare the specific graph of $g$ with the earlier qualitative sketch.

## Solution

### Named quantities

- $f(x)$ is an unknown differentiable function on $\mathbb{R}$ with $f'(x)=(x-1)(x+2)$.
- $g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x$ is a specific cubic polynomial.
- $C\in\mathbb{R}$ denotes an arbitrary vertical shift constant.
- `M` and `m` mark the local maximum and local minimum on the sketches.

### Step 1 - Monotonicity and extrema from $f'(x)$

**First-derivative monotonicity and extremum tests.** Where $f'(x)>0$, $f$ increases; where $f'(x)<0$, $f$ decreases; sign changes of $f'$ locate local extrema. The roots of $f'(x)=(x-1)(x+2)$ are $x=-2$ and $x=1$. Testing the factors $(x+2)$ and $(x-1)$ on the three intervals:

$$
\begin{aligned}
x<-2 &: (x+2)<0,\ (x-1)<0 \implies f'(x)>0, \\
-2<x<1 &: (x+2)>0,\ (x-1)<0 \implies f'(x)<0, \\
x>1 &: (x+2)>0,\ (x-1)>0 \implies f'(x)>0.
\end{aligned}
$$

Hence:
- $f$ is increasing on $(-\infty,-2)$ and $(1,\infty)$, and decreasing on $(-2,1)$.
- At $x=-2$, $f'$ changes from positive to negative, so $f$ has a local maximum at $x=-2$.
- At $x=1$, $f'$ changes from negative to positive, so $f$ has a local minimum at $x=1$.

Because $f'$ fixes only slopes, $f(x)$ is determined only up to an additive constant $C$, leaving its vertical position arbitrary while its S-shaped cubic profile is fixed.

### Step 2 - Qualitative sketch of a possible $f$

```text
y (vertical shift arbitrary)
            M
          ** **              *
         *     *
        *       *           *
                 *
       *          *        *
                   *
      *             **    *
                      **m*
   -4      -2       0   1       3   x
```

Markers: `M` = local maximum at $x=-2$; `m` = local minimum at $x=1$.

### Step 3 - Verification and comparison with $g(x)$

**Power rule.** Differentiating $g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x$ term by term gives

$$
g'(x)=x^2+x-2=(x-1)(x+2)=f'(x).
$$

Because $g'(x)=f'(x)$, $g$ has the exact same monotonicity intervals and extremum $x$-coordinates ($x=-2$ and $x=1$). Evaluating $g$ fixes the vertical coordinates and anchors the curve at $g(0)=0$:

$$
g(-2)=\frac{(-2)^3}{3}+\frac{(-2)^2}{2}-2(-2)=-\frac{8}{3}+2+4=\frac{10}{3}\approx 3.333,
$$

$$
g(1)=\frac{1^3}{3}+\frac{1^2}{2}-2(1)=\frac{1}{3}+\frac{1}{2}-2=-\frac{7}{6}\approx -1.167.
$$

Thus the specific graph of $g$ reproduces the qualitative sketch above with exact extrema $M=(-2,10/3)$ and $m=(1,-7/6)$ and $y$-intercept $(0,0)$:

```text
  4                 |
            M       |         *
  3       ** **     |
         *     *    |
                *   |        *
        *        *  |
                  * |
       *           *|       *
  0 +-------+-------*---+--*----+ x
                    |*
      *             | **m**
                    |
 -2                 |
   -4      -2       0   1       3
```

### Verification

Evaluating $g''(x)=2x+1$ gives $g''(-2)=-3<0$ and $g''(1)=3>0$, independently confirming the local maximum at $x=-2$ and local minimum at $x=1$. Also $g(-2)-g(1)=\frac{10}{3}-\left(-\frac{7}{6}\right)=\frac{27}{6}=\frac{9}{2}$, matching $-\int_{-2}^{1}(x-1)(x+2)\,dx=\frac{9}{2}$.

### Geometric interpretation

Knowing $f'(x)$ determines the shape (slopes, turning $x$-coordinates, and vertical drop $\frac{9}{2}$ between peak and trough), while specifying $g(x)$ picks the particular vertical translate passing through $(0,0)$.

## Final Answer

- Increasing on $(-\infty,-2)$ and $(1,\infty)$, decreasing on $(-2,1)$; local maximum at $x=-2$ and local minimum at $x=1$.
- $g'(x)=x^2+x-2=(x-1)(x+2)$, so $g$ shares the exact qualitative shape of $f$ with anchored extrema $(-2,10/3)$ and $(1,-7/6)$ and $y$-intercept $(0,0)$.
