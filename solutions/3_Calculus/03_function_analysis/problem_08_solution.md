# Problem 8. The Second Derivative

## Problem

For

$$
f(x)=x^4-4x^2,
$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

## Solution

### Named quantities

- $f(x)=x^4-4x^2$ is the given even polynomial on $\mathbb{R}$.
- $f'(x)$ and $f''(x)$ are the first and second derivatives of $f$.
- `M` denotes the local maximum, `m` denotes the local minima, and `I` denotes the inflection points.

### Step 1 - First and second derivatives and local extrema

**Power rule and second-derivative extremum test.** At a critical point $x_0$ where $f'(x_0)=0$, $f''(x_0)<0$ indicates a local maximum (concave downward) and $f''(x_0)>0$ indicates a local minimum (concave upward). Differentiating twice by the power rule gives

$$
\begin{aligned}
f'(x)&=4x^3-8x=4x(x^2-2), \\
f''(x)&=12x^2-8=4(3x^2-2).
\end{aligned}
$$

Setting $f'(x)=0$ yields $x=-\sqrt{2}$, $x=0$, and $x=\sqrt{2}$. Evaluating $f$ and $f''$ at these critical points:
- At $x=0$: $f(0)=0$ and $f''(0)=-8<0$, so $M=(0,0)$ is a local maximum.
- At $x=\pm\sqrt{2}$: $f(\pm\sqrt{2})=(\pm\sqrt{2})^4-4(\pm\sqrt{2})^2=4-8=-4$ and $f''(\pm\sqrt{2})=12(2)-8=16>0$, so $m=(-\sqrt{2},-4)$ and $m=(\sqrt{2},-4)$ are local (and global) minima.

### Step 2 - Convexity, concavity, and inflection points

**Second-derivative concavity and inflection tests.** Where $f''(x)>0$, $f$ is convex (concave upward); where $f''(x)<0$, $f$ is concave (concave downward); and a point where $f''$ changes sign is an inflection point. Setting $f''(x)=0$ gives

$$
12x^2-8=0\implies x^2=\frac{2}{3}\implies x=\pm\sqrt{\frac{2}{3}}\approx\pm 0.816.
$$

Checking the sign of $f''(x)=4(3x^2-2)$:
- on $(-\infty,-\sqrt{2/3})$ and $(\sqrt{2/3},\infty)$, $x^2>\frac{2}{3}\implies f''(x)>0$ (convex / concave upward);
- on $(-\sqrt{2/3},\sqrt{2/3})$, $x^2<\frac{2}{3}\implies f''(x)<0$ (concave / concave downward).

Because $f''$ changes sign at $x=-\sqrt{2/3}$ and $x=\sqrt{2/3}$, both are inflection points. Evaluating $f$ at $x=\pm\sqrt{2/3}$ gives

$$
f\left(\pm\sqrt{\frac{2}{3}}\right)=\left(\frac{2}{3}\right)^2-4\left(\frac{2}{3}\right)=\frac{4}{9}-\frac{24}{9}=-\frac{20}{9}\approx -2.222,
$$

so the inflection points are $I=(-\sqrt{2/3},-20/9)$ and $I=(\sqrt{2/3},-20/9)$.

### Verification

Factoring $f(x)=x^2(x^2-4)=x^2(x-2)(x+2)$ locates the zeros at $x=-2$, $x=0$ (double root, consistent with $(0,0)$ being an extremum), and $x=2$. Also $f(x)=(x^2-2)^2-4\ge -4$ with equality only at $x=\pm\sqrt{2}$, independently confirming that $(\pm\sqrt{2},-4)$ are the global minima.

### Step 3 - Sketch of the graph

```text
  2                   |
     *                |                *
                      |
                      |
  0 --+-------+-----**M**-----+-------+-- x
      *            *  |  *            *
                  *   |   *
                 *    |    *
 -2    *       I*     |     *I       *
               *      |      *
        *     *       |       *     *
         *  **        |        **  *
 -4       m*          |          *m
     -2      -1       0       1       2
```

Markers: `M` = local maximum $(0,0)$; `m` = local minima $(\pm\sqrt{2},-4)$; `I` = inflection points $(\pm\sqrt{2/3},-20/9)$.

### Geometric interpretation

The graph is a symmetric W-shaped quartic curve: it bends upward into two valleys at $(\pm\sqrt{2},-4)$, flips curvature at the inflection points $(\pm\sqrt{2/3},-20/9)$, and arches downward over the central peak $(0,0)$.

## Final Answer

- Local maximum: $(0,0)$; local (and global) minima: $(-\sqrt{2},-4)$ and $(\sqrt{2},-4)$.
- Convex (concave up) on $(-\infty,-\sqrt{2/3})\cup(\sqrt{2/3},\infty)$; concave (concave down) on $(-\sqrt{2/3},\sqrt{2/3})$.
- Inflection points: $(-\sqrt{2/3},-20/9)$ and $(\sqrt{2/3},-20/9)$, marked on the sketch.
