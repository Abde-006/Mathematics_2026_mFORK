# Problem 5. An Exponential Function with a Maximum

## Problem

Analyze the monotonicity and extrema of

$$
f(x)=xe^{-x}.
$$

Also examine the limit as $x\to\infty$ and explain how this limit shapes the right-hand side of the graph.

## Solution

### Named quantities

- $f(x)=xe^{-x}$ is the given function on $\mathbb{R}$, with factors $u(x)=x$ and $v(x)=e^{-x}$.
- $f'(x)$ is the first derivative of $f$.

### Step 1 - Derivative and monotonicity

**Product and exponential chain rules.** For $f=uv$, $(uv)'=u'v+uv'$ accounts for the rates of change of both factors, and $\frac{d}{dx}(e^{-x})=-e^{-x}$. With $u=x$ ($u'=1$) and $v=e^{-x}$ ($v'=-e^{-x}$):

$$
f'(x)=1\cdot e^{-x}+x(-e^{-x})=(1-x)e^{-x}.
$$

Because $e^{-x}>0$ for all real $x$, the sign of $f'(x)$ equals the sign of $1-x$:
- for $x<1$, $f'(x)>0$, so $f$ is strictly increasing on $(-\infty,1)$;
- for $x>1$, $f'(x)<0$, so $f$ is strictly decreasing on $(1,\infty)$.

### Step 2 - Extrema

**First-derivative extremum test.** Because $f'$ changes sign from positive to negative at $x=1$ and nowhere else, $x=1$ gives the unique local—and in fact global—maximum:

$$
f(1)=1\cdot e^{-1}=\frac{1}{e}\approx 0.368.
$$

Thus $(1,1/e)$ is the global maximum, and there is no local minimum.

### Step 3 - Right-hand limit and effect on the graph

**L'Hôpital's rule at $\infty/\infty$.** Writing $xe^{-x}=\frac{x}{e^x}$ produces an $\frac{\infty}{\infty}$ indeterminate form as $x\to\infty$. Applying L'Hôpital's rule gives

$$
\lim_{x\to\infty}xe^{-x}=\lim_{x\to\infty}\frac{x}{e^x}=\lim_{x\to\infty}\frac{1}{e^x}=0.
$$

Because $f(x)=xe^{-x}>0$ for all $x>0$ and $f'(x)<0$ for $x>1$, this limit shapes the right-hand side of the graph into a strictly decreasing, positive tail for $x>1$ that approaches the horizontal asymptote $y=0$ from above without crossing the $x$-axis.

### Verification

Evaluating at $x=0$ and $x=2$ checks the rise before $x=1$ and the decay after $x=1$: $f(0)=0<\frac{1}{e}=f(1)$ and $f(2)=\frac{2}{e^2}\approx 0.271<\frac{1}{e}$. Differentiating $f'(x)=(1-x)e^{-x}$ gives $f''(x)=(x-2)e^{-x}$, so $f''(1)=-e^{-1}<0$, independently confirming the maximum at $x=1$.

### Geometric interpretation

The graph passes through $(0,0)$ from negative values (since $xe^{-x}<0$ for $x<0$), climbs to a peak at $(1,1/e)$, and then decays smoothly toward the positive $x$-axis as $x\to\infty$.

## Final Answer

- Increasing on $(-\infty,1)$; decreasing on $(1,\infty)$.
- Global maximum at $(1,1/e)$; no local minima.
- $\lim_{x\to\infty}f(x)=0$, shaping the right side ($x>1$) into a decreasing tail approaching the horizontal asymptote $y=0$ from above.
