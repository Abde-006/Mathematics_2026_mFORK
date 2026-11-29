# Problem 4. A Function with Two Vertical Asymptotes

## Problem

Analyze

$$
f(x)=\frac{1}{x^2-1}.
$$

Determine its domain, asymptotes, sign, and monotonicity on each interval of the domain, and explain why the intervals of the domain must be analyzed separately.

## Solution

### Named quantities

- $f(x)=\frac{1}{x^2-1}=\frac{1}{(x-1)(x+1)}$ is the given rational function.
- $D_f$ is the domain of $f$.
- $f'(x)$ is the derivative of $f$.

### Step 1 - Domain and asymptotes

**Domain and asymptote conditions.** A rational function is undefined where its denominator vanishes, and has vertical asymptotes where the denominator approaches $0$ while the numerator remains nonzero. Solving $x^2-1=0$ gives $x=-1$ and $x=1$, so

$$
D_f=(-\infty,-1)\cup(-1,1)\cup(1,\infty).
$$

Checking the one-sided limits at $x=-1$ and $x=1$ (where the numerator is $1>0$ and $x^2-1$ changes sign):

$$
\lim_{x\to -1^-}f(x)=\infty,\quad \lim_{x\to -1^+}f(x)=-\infty,\quad \lim_{x\to 1^-}f(x)=-\infty,\quad \lim_{x\to 1^+}f(x)=\infty.
$$

Thus $x=-1$ and $x=1$ are vertical asymptotes. As $|x|\to\infty$, $x^2-1\to\infty$, so $\lim_{x\to\pm\infty}f(x)=0$, giving the horizontal asymptote $y=0$.

### Step 2 - Sign and zeros

Because the numerator $1$ never vanishes, $f$ has no zeros. The denominator $x^2-1=(x-1)(x+1)$ is positive outside $[-1,1]$ and negative on $(-1,1)$, so:
- $f(x)>0$ on $(-\infty,-1)\cup(1,\infty)$, and
- $f(x)<0$ on $(-1,1)$.

### Step 3 - Monotonicity on each interval and why intervals are separate

**Power/chain rule.** Writing $f(x)=(x^2-1)^{-1}$ and applying $\frac{d}{dx}(u^{-1})=-u^{-2}\frac{du}{dx}$ with $u=x^2-1$ ($\frac{du}{dx}=2x$) gives

$$
f'(x)=-\frac{2x}{(x^2-1)^2}.
$$

Because $(x^2-1)^2>0$ on $D_f$, the sign of $f'(x)$ equals the sign of $-2x$: positive for $x<0$ and negative for $x>0$. Splitting at the excluded points $x=-1$ and $x=1$:

$$
\begin{aligned}
(-\infty,-1) &: \mathrm{increasing}\ (f'(x)>0), \\
(-1,0) &: \mathrm{increasing}\ (f'(x)>0), \\
(0,1) &: \mathrm{decreasing}\ (f'(x)<0), \\
(1,\infty) &: \mathrm{decreasing}\ (f'(x)<0).
\end{aligned}
$$

At $x=0$, $f'(x)$ changes from positive to negative, giving the local maximum $(0,f(0))=(0,-1)$.

Each interval of $D_f$ must be analyzed separately because $f$ is undefined and jumps across vertical asymptotes at $x=-1$ and $x=1$. Monotonicity theorems apply only on intervals where $f$ is defined and continuous; for instance, $f$ increases on $(-\infty,-1)$ and on $(-1,0)$, yet $f(-2)=\frac{1}{3}>-\frac{4}{3}=f(-1/2)$, so $f$ does not increase across the gap $x=-1$.

### Verification

Since $f(-x)=\frac{1}{(-x)^2-1}=f(x)$, $f$ is even, which independently confirms the symmetry between $(-\infty,-1)$ and $(1,\infty)$ and between $(-1,0)$ and $(0,1)$. Evaluating at $x=\pm 2$ gives $f(\pm 2)=\frac{1}{3}>0$ and at $x=\pm\frac{1}{2}$ gives $f(\pm\frac{1}{2})=-\frac{4}{3}<-1=f(0)$, confirming the sign chart and local maximum $(0,-1)$.

### Geometric interpretation

The graph has three symmetric branches separated by vertical asymptotes at $x=\pm 1$: two positive outer branches approaching $y=0$ from above as $|x|\to\infty$, and an inverted U-shaped central branch peaking at $(0,-1)$.

## Final Answer

- Domain: $(-\infty,-1)\cup(-1,1)\cup(1,\infty)$.
- Asymptotes: vertical $x=-1$ and $x=1$; horizontal $y=0$.
- Sign: positive on $(-\infty,-1)\cup(1,\infty)$ and negative on $(-1,1)$; no zeros.
- Monotonicity: increasing on $(-\infty,-1)$ and $(-1,0)$, decreasing on $(0,1)$ and $(1,\infty)$, with local maximum $(0,-1)$.
