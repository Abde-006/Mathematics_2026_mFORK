# Problem 11. A Parameter and the Number of Extrema

## Problem

For the family of cubic functions

$$
f_a(x)=x^3-3ax,
$$

depending on the real parameter $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes as $a$ varies.

## Solution

### Named quantities

- $a\in\mathbb{R}$ is a fixed real parameter.
- $f_a(x)=x^3-3ax$ is the family of cubic polynomials on $\mathbb{R}$.
- $f_a'(x)$ and $f_a''(x)$ are the first and second derivatives with respect to $x$.

### Step 1 - Critical points in terms of $a$

**Critical-point equation.** Differentiating $f_a(x)=x^3-3ax$ with respect to $x$ (treating $a$ as constant) by the power rule gives

$$
f_a'(x)=3x^2-3a=3(x^2-a).
$$

Critical points satisfy $f_a'(x)=0$, i.e., $x^2=a$. The number of real roots depends on the sign of $a$:
- **Case 1 ($a<0$):** $x^2=a<0$ has no real solutions ($0$ critical points).
- **Case 2 ($a=0$):** $x^2=0$ has one real solution, $x=0$ ($1$ critical point).
- **Case 3 ($a>0$):** $x^2=a>0$ has two distinct real solutions, $x=-\sqrt{a}$ and $x=\sqrt{a}$ ($2$ critical points).

### Step 2 - Character of the critical points and monotonicity

**First-derivative monotonicity and extremum tests.**
- **When $a<0$:** Because $-3a>0$, $f_a'(x)=3(x^2-a)>0$ for all $x\in\mathbb{R}$, so $f_a$ is strictly increasing everywhere and has no extrema.
- **When $a=0$:** Here $f_0(x)=x^3$ and $f_0'(x)=3x^2\ge 0$ for all $x\in\mathbb{R}$, vanishing only at $x=0$ without changing sign. Thus $x=0$ is a stationary inflection point (horizontal tangent), not an extremum, and $f_0$ is strictly increasing on $\mathbb{R}$.
- **When $a>0$:** Factoring gives $f_a'(x)=3(x+\sqrt{a})(x-\sqrt{a})$. Since $f_a'(x)>0$ on $(-\infty,-\sqrt{a})\cup(\sqrt{a},\infty)$ and $f_a'(x)<0$ on $(-\sqrt{a},\sqrt{a})$, $f_a$ has a local maximum at $x=-\sqrt{a}$ and a local minimum at $x=\sqrt{a}$, with values

$$
f_a(-\sqrt{a})=(-\sqrt{a})^3-3a(-\sqrt{a})=2a\sqrt{a},\qquad f_a(\sqrt{a})=(\sqrt{a})^3-3a(\sqrt{a})=-2a\sqrt{a}.
$$

### Step 3 - Why the structure of the graph changes with $a$

The function $f_a(x)=x^3-3ax$ combines the strictly increasing cubic $x^3$ (slope $3x^2\ge 0$) with the line $-3ax$ (constant slope $-3a$). When $a<0$, the linear term adds positive slope $+3|a|$, keeping the graph strictly monotonic with no turning points. At $a=0$, the slope flattens momentarily to $0$ at $(0,0)$ without reversing sign. Once $a>0$, the linear term subtracts slope $3a$ everywhere, pushing $f_a'(x)$ negative on $(-\sqrt{a},\sqrt{a})$ and creating an S-shaped fold with two turning points separated horizontally by $2\sqrt{a}$.

### Verification

Applying the second derivative $f_a''(x)=6x$ when $a>0$ gives $f_a''(-\sqrt{a})=-6\sqrt{a}<0$ and $f_a''(\sqrt{a})=6\sqrt{a}>0$, independently confirming that $-\sqrt{a}$ is a local maximum and $\sqrt{a}$ is a local minimum. Testing $a=-1$, $a=0$, and $a=1$ gives $f_{-1}'(x)=3(x^2+1)>0$, $f_0'(x)=3x^2\ge 0$, and $f_1'(x)=3(x^2-1)$, confirming all three structural regimes.

### Geometric interpretation

As $a$ increases across $0$, the cubic transitions smoothly from a monotonic curve ($a<0$), through a flat-centered inflection ($a=0$), into a curve with a peak and valley ($a>0$) whose height and width grow with $a$.

## Final Answer

- $a<0$: $0$ critical points, strictly increasing on $\mathbb{R}$, no extrema.
- $a=0$: $1$ critical point at $x=0$ (stationary inflection point), strictly increasing on $\mathbb{R}$, no extrema.
- $a>0$: $2$ critical points giving local maximum $(-\sqrt{a},2a\sqrt{a})$ and local minimum $(\sqrt{a},-2a\sqrt{a})$.
