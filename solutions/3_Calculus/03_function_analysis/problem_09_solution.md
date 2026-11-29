# Problem 9. An Oblique Asymptote

## Problem

Analyze the asymptotes of

$$
f(x)=\frac{x^2+1}{x-1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

## Solution

### Named quantities

- $f(x)=\frac{x^2+1}{x-1}$ is the given rational function on $D_f=(-\infty,1)\cup(1,\infty)$.
- $q(x)=x+1$ is the linear quotient from polynomial division, and $r=2$ is the constant remainder.

### Step 1 - Polynomial division

**Polynomial division decomposition.** When the degree of the numerator exceeds the degree of the denominator by $1$, dividing numerator by denominator writes $f(x)=q(x)+\frac{r}{x-1}$, separating the linear trend $q(x)$ from the fractional remainder $\frac{r}{x-1}$. Dividing $x^2+1$ by $x-1$:

$$
x^2+1=(x^2-x)+(x-1)+2=(x-1)(x+1)+2,
$$

so for $x\neq 1$,

$$
f(x)=x+1+\frac{2}{x-1}.
$$

### Step 2 - Vertical and oblique asymptotes

**Vertical and oblique asymptote conditions.** A line $x=c$ is a vertical asymptote when one-sided limits diverge to $\pm\infty$; a line $y=mx+b$ is an oblique asymptote when $\lim_{|x|\to\infty}(f(x)-(mx+b))=0$.

At $x=1$, the numerator $x^2+1$ tends to $2\neq 0$ while $x-1$ approaches $0$:

$$
\lim_{x\to 1^-}f(x)=-\infty,\qquad \lim_{x\to 1^+}f(x)=\infty,
$$

so $x=1$ is a vertical asymptote.

Comparing $f(x)$ with $y=x+1$ isolates the remainder term:

$$
f(x)-(x+1)=\frac{2}{x-1}.
$$

As $|x|\to\infty$, the numerator $2$ is fixed while $|x-1|$ grows without bound, so $\lim_{|x|\to\infty}\frac{2}{x-1}=0$. Because this remainder vanishes for large $|x|$, the vertical gap between $y=f(x)$ and $y=x+1$ shrinks to $0$, proving that $y=x+1$ is an oblique asymptote.

### Verification

Evaluating at $x=3$ and $x=101$ checks the decomposition and asymptote behavior directly:
- At $x=3$: $f(3)=\frac{3^2+1}{3-1}=\frac{10}{2}=5$ and $3+1=4$, with difference $5-4=1=\frac{2}{3-1}$.
- At $x=101$: $f(101)=\frac{10202}{100}=102.02$ and $101+1=102$, with remainder $\frac{2}{100}=0.02$, confirming that the gap decays toward $0$ as $|x|$ increases.

### Geometric interpretation

The graph approaches the slanted line $y=x+1$ from above for $x\gg 1$ (since $\frac{2}{x-1}>0$) and from below for $x\ll -1$ (since $\frac{2}{x-1}<0$), while diverging vertically along $x=1$.

## Final Answer

- Polynomial division: $f(x)=x+1+\frac{2}{x-1}$.
- Vertical asymptote: $x=1$; oblique asymptote: $y=x+1$, because the remainder $\frac{2}{x-1}\to 0$ as $|x|\to\infty$.
