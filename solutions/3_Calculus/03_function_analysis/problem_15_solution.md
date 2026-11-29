# Problem 15. Find the Error in the Monotonicity Analysis

## Problem

For the function

$$
f(x)=x^3-3x,
$$

the derivative was correctly computed as

$$
f'(x)=3(x-1)(x+1).
$$

However, a student wrote the following incorrect conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and diagnose the error in the student's sign claim.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and confirm your classification using the sign of $f'(x)$.

## Solution

### Named quantities

- $f(x)=x^3-3x$ is the given cubic polynomial on $\mathbb{R}$.
- $f'(x)=3(x-1)(x+1)$ is the correctly computed derivative, with roots $x=-1$ and $x=1$.

### 1. Diagnosis of the error

**Sign-chart principle.** Finding the zeros $x=-1$ and $x=1$ of a continuous derivative $f'$ partitions $\mathbb{R}$ into the three open intervals $(-\infty,-1)$, $(-1,1)$, and $(1,\infty)$ on each of which $f'$ maintains a constant sign; however, the roots alone do not reveal which sign ($+$ or $-$) holds on each interval.

The student's claim that "$f'(x)$ is positive between its zeros and negative outside them" reverses the sign of the quadratic $f'(x)=3(x-1)(x+1)=3x^2-3$. Because its leading coefficient is positive ($+3>0$), the parabola opens upward, so $f'(x)$ is **positive outside** the roots and **negative between** them. Every subsequent conclusion (decreasing vs. increasing intervals and minimum vs. maximum) was inverted because of this reversed sign claim.

### 2. Correct sign chart for $f'(x)$

Testing the signs of the factors $(x+1)$ and $(x-1)$ in $f'(x)=3(x-1)(x+1)$:

$$
\begin{aligned}
x<-1 &: (x+1)<0,\ (x-1)<0 \implies f'(x)>0, \\
-1<x<1 &: (x+1)>0,\ (x-1)<0 \implies f'(x)<0, \\
x>1 &: (x+1)>0,\ (x-1)>0 \implies f'(x)>0.
\end{aligned}
$$

### 3. Correct monotonicity and extrema

**First-derivative monotonicity and extremum tests.** Where $f'(x)>0$, $f$ increases; where $f'(x)<0$, $f$ decreases; sign changes of $f'$ determine local maxima and minima:
- $f$ is increasing on $(-\infty,-1)$ and $(1,\infty)$, and decreasing on $(-1,1)$.
- Evaluating $f(x)=x^3-3x$ at the critical points gives $f(-1)=(-1)^3-3(-1)=2$ and $f(1)=1^3-3(1)=-2$.
- At $x=-1$, $f'$ changes from positive to negative, so $(-1,2)$ is a **local maximum**.
- At $x=1$, $f'$ changes from negative to positive, so $(1,-2)$ is a **local minimum**.

### 4. Confirmation with test points

Substituting one simple point from each interval into $f'(x)=3(x-1)(x+1)$ verifies the sign chart:
- On $(-\infty,-1)$, choose $x=-2$: $f'(-2)=3(-2-1)(-2+1)=3(-3)(-1)=9>0$ (increasing).
- On $(-1,1)$, choose $x=0$: $f'(0)=3(0-1)(0+1)=3(-1)(1)=-3<0$ (decreasing).
- On $(1,\infty)$, choose $x=2$: $f'(2)=3(2-1)(2+1)=3(1)(3)=9>0$ (increasing).

### Verification

Evaluating $f$ at $x=-2$ and $x=2$ gives $f(-2)=-8+6=-2<2=f(-1)$ and $f(2)=8-6=2>-2=f(1)$, confirming that $f$ rises into $(-1,2)$, drops across $(-1,1)$ to $(1,-2)$, and rises again for $x>1$.

### Geometric interpretation

Because $f(x)=x^3-3x$ has a positive leading term $x^3$, the curve rises from $-\infty$ to a peak at $(-1,2)$, falls through $(0,0)$ to a trough at $(1,-2)$, and rises to $+\infty$—the opposite of the inverted turning pattern described by the student.

## Final Answer

1. Zeros alone do not fix signs; the student inverted the sign of $f'(x)=3(x-1)(x+1)$, which is positive outside $(-1,1)$ and negative inside.
2. $f'(x)>0$ on $(-\infty,-1)$ and $(1,\infty)$; $f'(x)<0$ on $(-1,1)$.
3. Increasing on $(-\infty,-1)$ and $(1,\infty)$, decreasing on $(-1,1)$; local maximum $(-1,2)$ and local minimum $(1,-2)$.
4. Confirmed by $f'(-2)=9>0$, $f'(0)=-3<0$, and $f'(2)=9>0$.
