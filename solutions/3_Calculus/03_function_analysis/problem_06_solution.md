# Problem 6. A Logarithmic Function

## Problem

Analyze the domain, zero, and monotonicity of

$$
f(x)=\ln x-x+1,
$$

and explain why the analysis must begin with the domain.

## Solution

### Named quantities

- $f(x)=\ln x-x+1$ is the given function.
- $D_f$ is the domain of $f$.
- $f'(x)$ is the first derivative of $f$ on $D_f$.

### Step 1 - Determine the domain and why it comes first

**Logarithm domain condition.** The real natural logarithm $\ln x$ is defined if and only if its argument is strictly positive ($x>0$). Thus

$$
D_f=(0,\infty).
$$

Analysis must begin with the domain because formulas derived later can look valid outside $D_f$: here $f'(x)=\frac{1-x}{x}$ is algebraically defined for $x<0$ as well, where $\frac{1-x}{x}<0$. Without establishing $D_f=(0,\infty)$ first, one could mistakenly include $(-\infty,0)$ in sign charts or search for zeros and asymptotes at $x\le 0$ where $f(x)$ does not exist.

### Step 2 - Derivative and monotonicity

**Logarithmic and power differentiation.** On $(0,\infty)$, $\frac{d}{dx}(\ln x)=\frac{1}{x}$ and $\frac{d}{dx}(-x+1)=-1$, giving

$$
f'(x)=\frac{1}{x}-1=\frac{1-x}{x}.
$$

Because $x>0$ throughout $D_f=(0,\infty)$, the sign of $f'(x)$ equals the sign of the numerator $1-x$:
- on $(0,1)$, $1-x>0 \implies f'(x)>0$, so $f$ is strictly increasing;
- on $(1,\infty)$, $1-x<0 \implies f'(x)<0$, so $f$ is strictly decreasing.

At $x=1$, $f'$ changes sign from positive to negative, so $x=1$ gives the unique global maximum on $(0,\infty)$.

### Step 3 - Zero

Evaluating $f$ at $x=1$ gives

$$
f(1)=\ln 1-1+1=0-1+1=0.
$$

Because $f$ strictly increases on $(0,1)$ up to $f(1)=0$ and strictly decreases on $(1,\infty)$ from $0$ downward, $f(x)<0$ for all $x\neq 1$ in $(0,\infty)$, so $x=1$ is the unique zero of $f$.

### Verification

Checking sample points on either side of $x=1$ and the second derivative confirms both the monotonicity and the uniqueness of the zero:
- $f(1/e)=-1-\frac{1}{e}+1=-\frac{1}{e}<0$ and $f(e)=1-e+1=2-e<0$, both strictly below $f(1)=0$.
- $f''(x)=-\frac{1}{x^2}<0$ for all $x>0$, proving strict concavity on $(0,\infty)$ and confirming $(1,0)$ is the global maximum.

### Geometric interpretation

The graph of $y=\ln x-x+1$ lives entirely in the right half-plane $x>0$, rises to touch the $x$-axis tangentially from below at $(1,0)$, and falls back into negative values as $x\to 0^+$ and $x\to\infty$ (equivalent to the line $y=x-1$ being tangent to $y=\ln x$ at $(1,0)$).

## Final Answer

- Domain: $D_f=(0,\infty)$ (must be determined first so $x\le 0$ is excluded before analyzing $f'$).
- Unique zero: $x=1$ (also the global maximum $(1,0)$).
- Monotonicity: strictly increasing on $(0,1)$ and strictly decreasing on $(1,\infty)$.
