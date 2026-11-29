# Problem 10. Complete Function Analysis

## Problem

Perform a complete analysis of

$$
f(x)=\frac{x}{x^2+1},
$$

including its domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

## Solution

### Named quantities

- $f(x)=\frac{x}{x^2+1}$ is the given rational function.
- $D_f$ is the domain of $f$.
- $f'(x)$ and $f''(x)$ are the first and second derivatives of $f$.
- `m`, `M`, and `I` denote the minimum, maximum, and inflection points on the sketch.

### Step 1 - Domain, symmetry, and zeros

Because $x^2+1\ge 1>0$ for all real $x$, the denominator never vanishes, so $D_f=\mathbb{R}$.

**Parity test.** Testing $f(-x)$ determines even or odd symmetry:

$$
f(-x)=\frac{-x}{(-x)^2+1}=-\frac{x}{x^2+1}=-f(x),
$$

so $f$ is odd (symmetric about the origin). Setting $f(x)=0$ gives $x=0$, so $(0,0)$ is the unique zero (and $y$-intercept).

### Step 2 - Limits and asymptotes

Because $f$ is continuous everywhere on $\mathbb{R}$, there are no vertical asymptotes. Dividing numerator and denominator by $x^2$ gives the end behavior:

$$
\lim_{x\to\pm\infty}\frac{x}{x^2+1}=\lim_{x\to\pm\infty}\frac{1/x}{1+1/x^2}=0.
$$

Thus $y=0$ is a horizontal asymptote (approached from above as $x\to\infty$ and from below as $x\to-\infty$).

### Step 3 - Monotonicity and extrema

**Quotient rule and first-derivative test.** For $f=u/v$ with $u=x$ ($u'=1$) and $v=x^2+1$ ($v'=2x$):

$$
f'(x)=\frac{1\cdot(x^2+1)-x(2x)}{(x^2+1)^2}=\frac{1-x^2}{(x^2+1)^2}=\frac{(1-x)(1+x)}{(x^2+1)^2}.
$$

Since $(x^2+1)^2>0$, the sign of $f'(x)$ equals the sign of $1-x^2$:
- on $(-\infty,-1)$, $f'(x)<0$ ($f$ decreasing);
- on $(-1,1)$, $f'(x)>0$ ($f$ increasing);
- on $(1,\infty)$, $f'(x)<0$ ($f$ decreasing).

At $x=-1$, $f'$ changes negative to positive, giving the local (and global) minimum $m=(-1,f(-1))=(-1,-1/2)$. At $x=1$, $f'$ changes positive to negative, giving the local (and global) maximum $M=(1,f(1))=(1,1/2)$.

### Step 4 - Convexity and inflection points

**Quotient rule for $f''$ and concavity test.** Differentiating $f'(x)=\frac{1-x^2}{(x^2+1)^2}$:

$$
\begin{aligned}
f''(x)
&=\frac{-2x(x^2+1)^2-(1-x^2)\cdot 2(x^2+1)(2x)}{(x^2+1)^4} \\
&=\frac{-2x(x^2+1)-4x(1-x^2)}{(x^2+1)^3} \\
&=\frac{2x^3-6x}{(x^2+1)^3} \\
&=\frac{2x(x^2-3)}{(x^2+1)^3}.
\end{aligned}
$$

The zeros of $f''$ are $x=-\sqrt{3}$, $x=0$, and $x=\sqrt{3}$. Testing the sign of $2x(x^2-3)$:
- on $(-\infty,-\sqrt{3})$, $f''(x)<0$ (concave down);
- on $(-\sqrt{3},0)$, $f''(x)>0$ (concave up);
- on $(0,\sqrt{3})$, $f''(x)<0$ (concave down);
- on $(\sqrt{3},\infty)$, $f''(x)>0$ (concave up).

Thus the inflection points are $(-\sqrt{3},-\sqrt{3}/4)$, $(0,0)$, and $(\sqrt{3},\sqrt{3}/4)$.

### Verification

For all $x\in\mathbb{R}$, $(|x|-1)^2\ge 0 \implies x^2+1\ge 2|x| \implies \left|\frac{x}{x^2+1}\right|\le\frac{1}{2}$, with equality at $x=\pm 1$. This independently proves that $(1,1/2)$ and $(-1,-1/2)$ are the global maximum and global minimum. Also $f''(\pm 1)=\frac{\pm 2(-2)}{8}=\mp\frac{1}{2}$ matches the signs for the maximum at $x=1$ and minimum at $x=-1$.

### Step 5 - Sketch based on the analysis

```text
  0.5                 |  *M**
                      | *    I****
                      |*          *****
                      |
    0 +-------+---+---I---+---+-------+ x
                      |
      *****          *|
           ****I    * |
 -0.5           **m*  |
     -4      -2  -1   0   1   2       4
```

Markers: `m` = minimum $(-1,-1/2)$; `M` = maximum $(1,1/2)$; `I` = inflection points $(-\sqrt{3},-\sqrt{3}/4)$, $(0,0)$, and $(\sqrt{3},\sqrt{3}/4)$.

### Geometric interpretation

The odd S-shaped curve rises steeply through the origin from its minimum $(-1,-1/2)$ to its maximum $(1,1/2)$ and then flattens out asymptotically toward $y=0$ in both directions.

## Final Answer

- Domain: $\mathbb{R}$; odd symmetry; unique zero: $(0,0)$; horizontal asymptote: $y=0$.
- Decreasing on $(-\infty,-1)$ and $(1,\infty)$; increasing on $(-1,1)$; minimum $(-1,-1/2)$ and maximum $(1,1/2)$.
- Concave down on $(-\infty,-\sqrt{3})\cup(0,\sqrt{3})$; concave up on $(-\sqrt{3},0)\cup(\sqrt{3},\infty)$; inflections at $(0,0)$ and $(\pm\sqrt{3},\pm\sqrt{3}/4)$.
