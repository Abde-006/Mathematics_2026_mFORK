# Problem 3. A Rational Function

## Problem

Analyze the domain, zeros, asymptotes, and monotonicity of

$$
f(x)=\frac{x+1}{x-2}.
$$

Finally, sketch a graph consistent with all the information obtained.

## Solution

### Named quantities

- $f(x)=\frac{x+1}{x-2}$ is the given rational function, with numerator $u(x)=x+1$ and denominator $v(x)=x-2$.
- $D_f$ is the domain of $f$.
- $Z$ denotes the zero ($x$-intercept) of $f$.
- $f'(x)$ is the derivative of $f$.

### Step 1 - Domain and zero

**Rational-function domain and zero conditions.** A rational function $u(x)/v(x)$ is defined wherever $v(x)\neq 0$, and equals zero where $u(x)=0$ with $v(x)\neq 0$. Setting $x-2=0$ excludes $x=2$, so

$$
D_f=(-\infty,2)\cup(2,\infty).
$$

Setting $u(x)=x+1=0$ gives $x=-1$ (where $v(-1)=-3\neq 0$), so the unique zero is $Z=(-1,0)$. Also the $y$-intercept is $(0,f(0))=(0,-1/2)$.

### Step 2 - Asymptotes

**Vertical and horizontal asymptote tests.** A line $x=c$ is a vertical asymptote when one-sided limits at $c$ diverge to $\pm\infty$, and $y=L$ is a horizontal asymptote when $\lim_{|x|\to\infty}f(x)=L$.

At $x=2$, the numerator tends to $3>0$ while the denominator $x-2$ approaches $0$ through negative values for $x\to 2^-$ and positive values for $x\to 2^+$:

$$
\lim_{x\to 2^-}f(x)=-\infty,\qquad \lim_{x\to 2^+}f(x)=\infty,
$$

so $x=2$ is a vertical asymptote. Rewriting $f(x)$ by dividing out $x-2$ gives

$$
f(x)=\frac{(x-2)+3}{x-2}=1+\frac{3}{x-2}.
$$

Since $\lim_{|x|\to\infty}\frac{3}{x-2}=0$, we obtain $\lim_{x\to\pm\infty}f(x)=1$, so $y=1$ is a horizontal asymptote.

### Step 3 - Monotonicity

**Quotient rule.** For $f=u/v$, $f'=(u'v-uv')/v^2$. Applying it with $u=x+1$ ($u'=1$) and $v=x-2$ ($v'=1$) on $D_f$:

$$
f'(x)=\frac{1\cdot(x-2)-(x+1)\cdot 1}{(x-2)^2}=\frac{-3}{(x-2)^2}<0
$$

for all $x\neq 2$. Because $f'(x)<0$ on each connected component of $D_f$, $f$ is strictly decreasing on $(-\infty,2)$ and strictly decreasing on $(2,\infty)$, with no local extrema.

### Verification

Substituting sample points in both branches into $f(x)=1+\frac{3}{x-2}$ confirms the asymptotes and monotonicity:
- For $x<2$: $f(-1)=1+\frac{3}{-3}=0$ and $f(1)=1+\frac{3}{-1}=-2$ (decreasing below $y=1$ toward $-\infty$).
- For $x>2$: $f(3)=1+\frac{3}{1}=4$ and $f(5)=1+\frac{3}{3}=2$ (decreasing above $y=1$ toward $1$).

### Step 4 - Sketch of the graph

```text
  5             |     :
                |     :
                |     :  *
                |     :   *
  3             |     :    *
                |     :     **
                |     :       *****
                |     :            ******
  1 ............|........................
    ******      |     :
  0 +-----***Z*-+-----:--------+--------+ x
               **     :
                |**   :
                |     :
                |  *  :
                |     :
 -3             |     :
   -4       -1  0     2        5        8
```

Markers: `:` denotes the vertical asymptote $x=2$, `.` denotes the horizontal asymptote $y=1$, and `Z` marks the zero $(-1,0)$.

### Geometric interpretation

The graph is a shifted rectangular hyperbola centered at the asymptote intersection $(2,1)$, with two strictly decreasing branches in the lower-left and upper-right quadrants relative to $(2,1)$.

## Final Answer

- Domain: $(-\infty,2)\cup(2,\infty)$; zero: $Z=(-1,0)$.
- Asymptotes: vertical $x=2$, horizontal $y=1$.
- Monotonicity: strictly decreasing on $(-\infty,2)$ and on $(2,\infty)$, as shown in the sketch.
