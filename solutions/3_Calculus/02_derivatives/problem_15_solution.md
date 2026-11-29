# Problem 15. The Difference Quotient as a Check of the Derivative

## Problem statement

Choose one function from the problem set and a point $x_0$ where the derivative exists. Compute $f'(x_0)$ exactly, evaluate the difference quotient $\frac{f(x_0+h)-f(x_0)}{h}$ for $h=1$, $0.1$, and $0.01$, compare these three values with $f'(x_0)$, and explain why observing convergence toward one number is consistent with the definition of the derivative while three finite quotient values cannot replace a limit proof.

## Named quantities

- $f(x)=x^2$ is the chosen function.
- $x_0=2$ is the chosen point.
- $D(h)=\frac{f(x_0+h)-f(x_0)}h$ is the difference quotient.

## Step 1 - Compute the exact derivative

**Power rule.** For $f(x)=x^r$, $f'(x)=rx^{r-1}$ gives the exact instantaneous rate of change; here $r=2$:

$$
\frac{d}{dx}(x^2)=2x.
$$

At $x_0=2$,

$$
f'(2)=2(2)=4.
$$

## Step 2 - Simplify the difference quotient

**Derivative definition.** The difference quotient $D(h)=[f(x_0+h)-f(x_0)]/h$ computes the secant slope and tends to $f'(x_0)$ as $h\to0$.

$$
\begin{aligned}
D(h)
&=\frac{(2+h)^2-2^2}{h} \\
&=\frac{4+4h+h^2-4}{h} \\
&=\frac{4h+h^2}{h} \\
&=4+h,\qquad h\neq0.
\end{aligned}
$$

## Step 3 - Substitute the three values

$$
\begin{aligned}
D(1)&=4+1=5, \\
D(0.1)&=4.1, \\
D(0.01)&=4.01.
\end{aligned}
$$

## Verification

The values approach $4$, exactly matching $f'(2)$. Algebraically,

$$
\lim_{h\to0}(4+h)=4.
$$

## Interpretation

The difference quotient represents the secant slope over $[x_0,x_0+h]$. As $h$ shrinks through $1$, $0.1$, and $0.01$, the secant slopes $5$, $4.1$, and $4.01$ approach $4$, which is consistent with $f'(2)=4$. However, three discrete positive samples cannot replace a limit proof: a limit requires $D(h)$ to stay arbitrarily close to $4$ for all sufficiently small nonzero $h$ on both sides ($h>0$ and $h<0$), whereas finitely many sample values could match a function that jumps, oscillates, or behaves differently at smaller or negative $h$.

## Final answer

$$
f'(2)=4,
\qquad
D(1)=5,\ D(0.1)=4.1,\ D(0.01)=4.01.
$$
