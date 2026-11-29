# Problem 12. Symmetry, Sign, and Absolute Value

## Problem

Compare

$$
\int_{-2}^{2}x\,dx
$$

and

$$
\int_{-2}^{2}|x|\,dx.
$$

Before carrying out the calculations, predict both results from symmetry and a sketch; then compute the two integrals and explain why their values differ.

## Solution

### Named quantities

- $f(x)=x$ and $g(x)=|x|$ are the two integrands on the symmetric interval $[-a,a]=[-2,2]$ ($a=2$).
- $I_1=\int_{-2}^{2}x\,dx$ is the signed integral of $f(x)$.
- $I_2=\int_{-2}^{2}|x|\,dx$ is the integral of $g(x)=|x|$.

### Step 1 - Sketch and predict from symmetry

```text
y = x on [-2, 2]
 2         |       *
           |     *
 1         |   *
           | *
 0 +---+---*---+---+  x
         * |
-1     *   |
     *     |
-2 *       |
   -2  -1   0   1   2

y = |x| on [-2, 2]
 2 *       |       *
     *     |     *
 1     *   |   *
         * | *
 0 +---+---*---+---+  x
           |
-1         |
           |
-2         |
   -2  -1   0   1   2
```

**Odd and even symmetry properties.** On a symmetric interval $[-a,a]$:
- If $h(-x)=-h(x)$ (odd), opposite signed areas on $[-a,0]$ and $[0,a]$ cancel, so $\int_{-a}^{a}h(x)\,dx=0$.
- If $h(-x)=h(x)$ (even), the graphs on $[-a,0]$ and $[0,a]$ are mirror images, so $\int_{-a}^{a}h(x)\,dx=2\int_0^a h(x)\,dx$.

Applying these conditions to $f(x)=x$ and $g(x)=|x|$ on $[-2,2]$ gives the predictions:
- **Prediction for $I_1$:** Because $f(-x)=-x=-f(x)$, $f$ is odd; the negative triangle on $[-2,0]$ (signed area $-2$) cancels the positive triangle on $[0,2]$ (signed area $+2$), so $I_1=0$.
- **Prediction for $I_2$:** Because $g(-x)=|-x|=|x|=g(x)$, $g$ is even and nonnegative; both $[-2,0]$ and $[0,2]$ form positive triangles of base $2$ and height $2$, each of area $\frac{1}{2}(2)(2)=2$, so $I_2=2\cdot 2=4$.

### Step 2 - Compute both integrals

**Fundamental Theorem of Calculus.** Using antiderivative $\frac{x^2}{2}$ for $x$ gives

$$
I_1=\int_{-2}^{2}x\,dx
=\left[\frac{x^2}{2}\right]_{-2}^{2}
=\frac{2^2}{2}-\frac{(-2)^2}{2}
=2-2=0.
$$

For $g(x)=|x|$, using even symmetry ($|x|=x$ on $[0,2]$) gives

$$
\begin{aligned}
I_2=\int_{-2}^{2}|x|\,dx
&=2\int_0^2 x\,dx \\
&=2\left[\frac{x^2}{2}\right]_0^2 \\
&=2\left(\frac{2^2}{2}-0\right)=2(2)=4.
\end{aligned}
$$

### Verification

Splitting $I_2$ directly at $x=0$ without using the even-symmetry shortcut (where $|x|=-x$ on $[-2,0]$ and $|x|=x$ on $[0,2]$) gives

$$
\int_{-2}^{0}(-x)\,dx+\int_0^2 x\,dx
=\left[-\frac{x^2}{2}\right]_{-2}^{0}+\left[\frac{x^2}{2}\right]_0^2
=(0-(-2))+(2-0)=2+2=4,
$$

independently confirming $I_2=4$ and agreeing with the triangle areas in the sketch.

### Geometric interpretation and explanation of the difference

The integral $I_1=\int_{-2}^{2}x\,dx=0$ measures net signed area, so the region below the $x$-axis on $[-2,0]$ cancels the congruent region above the $x$-axis on $[0,2]$. Taking the absolute value $|x|$ reflects the negative part across the $x$-axis into the upper half-plane, turning $-2$ into $+2$ so both halves add constructively to $I_2=4$.

## Final Answer

- Predictions: $\int_{-2}^{2}x\,dx=0$ (odd symmetry) and $\int_{-2}^{2}|x|\,dx=4$ (even symmetry).
- Calculated values:

$$
\int_{-2}^{2}x\,dx=0,\qquad \int_{-2}^{2}|x|\,dx=4.
$$
