# Problem 7. A Trigonometric Function

## Problem

On the closed interval $[0,2\pi]$, find the intervals of monotonicity and the extrema of

$$
f(x)=\sin x+\cos x.
$$

Include the endpoints of the interval and compare the function values at the critical points with both endpoint values.

## Solution

### Named quantities

- $f(x)=\sin x+\cos x$ is the given function on the closed bounded interval $[0,2\pi]$.
- $f'(x)$ is the derivative of $f$.

### Step 1 - Find the interior critical points

**Trigonometric derivatives and critical-point condition.** Because $\frac{d}{dx}(\sin x)=\cos x$ and $\frac{d}{dx}(\cos x)=-\sin x$, differentiating $f(x)$ gives

$$
f'(x)=\cos x-\sin x.
$$

Interior extrema on $(0,2\pi)$ occur only where $f'(x)=0$, i.e., $\cos x=\sin x$. Since $\cos x=0$ gives $\sin x=\pm 1\neq 0$, we may divide by $\cos x$ to obtain $\tan x=1$. On $(0,2\pi)$, the two solutions are

$$
x=\frac{\pi}{4},\qquad x=\frac{5\pi}{4}.
$$

### Step 2 - Sign chart and monotonicity

**First-derivative monotonicity test.** Testing $f'(x)=\cos x-\sin x$ on the subintervals of $[0,2\pi]$ separated by $\frac{\pi}{4}$ and $\frac{5\pi}{4}$ (using sample points $x=0$, $x=\frac{\pi}{2}$, and $x=\frac{3\pi}{2}$):

$$
\begin{aligned}
x\in\left(0,\frac{\pi}{4}\right) &: f'(0)=\cos 0-\sin 0=1>0\quad (\mathrm{increasing}), \\
x\in\left(\frac{\pi}{4},\frac{5\pi}{4}\right) &: f'\left(\frac{\pi}{2}\right)=\cos\frac{\pi}{2}-\sin\frac{\pi}{2}=-1<0\quad (\mathrm{decreasing}), \\
x\in\left(\frac{5\pi}{4},2\pi\right) &: f'\left(\frac{3\pi}{2}\right)=\cos\frac{3\pi}{2}-\sin\frac{3\pi}{2}=1>0\quad (\mathrm{increasing}).
\end{aligned}
$$

Thus $f$ increases on $[0,\pi/4]$ and $[5\pi/4,2\pi]$, and decreases on $[\pi/4,5\pi/4]$.

### Step 3 - Compare critical-point values and endpoint values

**Closed-interval extremum theorem.** A continuous function on a closed bounded interval $[a,b]$ attains its absolute maximum and minimum at interior critical points or at the endpoints $a,b$. Evaluating $f(x)=\sin x+\cos x$ at both critical points and both endpoints gives:

$$
\begin{aligned}
f(0)&=\sin 0+\cos 0=0+1=1, \\
f\left(\frac{\pi}{4}\right)&=\sin\frac{\pi}{4}+\cos\frac{\pi}{4}=\frac{\sqrt{2}}{2}+\frac{\sqrt{2}}{2}=\sqrt{2}\approx 1.414, \\
f\left(\frac{5\pi}{4}\right)&=\sin\frac{5\pi}{4}+\cos\frac{5\pi}{4}=-\frac{\sqrt{2}}{2}-\frac{\sqrt{2}}{2}=-\sqrt{2}\approx -1.414, \\
f(2\pi)&=\sin 2\pi+\cos 2\pi=0+1=1.
\end{aligned}
$$

Comparing all four values gives

$$
f\left(\frac{5\pi}{4}\right)=-\sqrt{2} < f(0)=f(2\pi)=1 < f\left(\frac{\pi}{4}\right)=\sqrt{2}.
$$

Therefore $(\pi/4,\sqrt{2})$ is the absolute (and local) maximum, $(5\pi/4,-\sqrt{2})$ is the absolute (and local) minimum, while the endpoints $(0,1)$ and $(2\pi,1)$ give neither absolute extremum (though $(0,1)$ is a local boundary minimum and $(2\pi,1)$ is a local boundary maximum).

### Verification

Rewriting $f(x)=\sin x+\cos x=\sqrt{2}\sin\left(x+\frac{\pi}{4}\right)$ shows directly that the amplitude is $\sqrt{2}$, with peak at $x+\frac{\pi}{4}=\frac{\pi}{2}\implies x=\frac{\pi}{4}$ and trough at $x+\frac{\pi}{4}=\frac{3\pi}{2}\implies x=\frac{5\pi}{4}$, and $f(0)=f(2\pi)=\sqrt{2}\sin\frac{\pi}{4}=1$. This independently confirms all four values and both extrema.

### Geometric interpretation

On $[0,2\pi]$, $y=\sin x+\cos x$ is one full period of a sine wave of amplitude $\sqrt{2}$ shifted left by $\pi/4$, starting at height $1$, rising to $\sqrt{2}$ at $\pi/4$, falling to $-\sqrt{2}$ at $5\pi/4$, and rising back to $1$ at $2\pi$.

## Final Answer

- Increasing on $(0,\pi/4)$ and $(5\pi/4,2\pi)$; decreasing on $(\pi/4,5\pi/4)$.
- Comparison: $f(5\pi/4)=-\sqrt{2}<f(0)=f(2\pi)=1<f(\pi/4)=\sqrt{2}$.
- Absolute maximum: $(\pi/4,\sqrt{2})$; absolute minimum: $(5\pi/4,-\sqrt{2})$.
