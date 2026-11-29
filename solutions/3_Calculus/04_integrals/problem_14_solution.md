# Problem 14. A Piecewise-Defined Function

## Problem

Let

$$
f(x)=
\begin{cases}
x+1,&-1\le x<1, \\
2,&1\le x\le3.
\end{cases}
$$

Sketch the graph of $f$, decide where to split the integral, compute

$$
\int_{-1}^{3}f(x)\,dx,
$$

and verify the result geometrically.

## Solution

### Named quantities

- $f(x)$ is the piecewise-defined function on $[-1,3]$.
- $I=\int_{-1}^{3}f(x)\,dx$ is the definite integral over $[-1,3]$.
- $I_1=\int_{-1}^{1}(x+1)\,dx$ and $I_2=\int_1^3 2\,dx$ are the integrals on the two branches.
- $A_1$ and $A_2$ are the geometric areas of the corresponding regions under $y=f(x)$.

### Step 1 - Sketch the graph and decide where to split the integral

On $[-1,1)$, $y=x+1$ rises linearly from $(-1,0)$ toward $(1,2)$; on $[1,3]$, $y=2$ is horizontal at height $2$:

```text
y
 2     |   * * * * *
       | *
 1     *
     * |
 0 *---+---+---+---+-- x
   -1   0   1   2   3
```

Because the formula defining $f(x)$ changes at $x=1$, the integral must be split at $x=1$.

**Additivity of definite integrals.** If $a<b<c$ and $f$ is integrable on $[a,c]$, then $\int_a^c f(x)\,dx=\int_a^b f(x)\,dx+\int_b^c f(x)\,dx$. It applies with $a=-1$, $b=1$, and $c=3$ so each piece uses a single elementary formula (the single endpoint value at $x=1$ does not change the integral):

$$
I=\int_{-1}^{3}f(x)\,dx=\int_{-1}^{1}(x+1)\,dx+\int_1^3 2\,dx=I_1+I_2.
$$

### Step 2 - Compute the two pieces and add

**Fundamental Theorem of Calculus.** On $[-1,1]$, $x+1$ has antiderivative $\frac{x^2}{2}+x$, so

$$
\begin{aligned}
I_1=\int_{-1}^{1}(x+1)\,dx
&=\left[\frac{x^2}{2}+x\right]_{-1}^{1} \\
&=\left(\frac{1^2}{2}+1\right)-\left(\frac{(-1)^2}{2}+(-1)\right) \\
&=\frac{3}{2}-\left(-\frac{1}{2}\right) \\
&=2.
\end{aligned}
$$

On $[1,3]$, the constant $2$ has antiderivative $2x$, so

$$
I_2=\int_1^3 2\,dx=\left[2x\right]_1^3=2(3)-2(1)=6-2=4.
$$

Adding both pieces gives

$$
I=I_1+I_2=2+4=6.
$$

### Verification (geometric check)

Because $f(x)\ge 0$ on $[-1,3]$, the definite integral equals the total area under the graph:
- On $[-1,1]$, the graph of $y=x+1$ forms a right triangle with vertices $(-1,0)$, $(1,0)$, and $(1,2)$, having base $1-(-1)=2$ and height $2$, so

$$
A_1=\frac{1}{2}(2)(2)=2.
$$

- On $[1,3]$, the graph of $y=2$ forms a rectangle of width $3-1=2$ and height $2$, so

$$
A_2=2\cdot 2=4.
$$

The total geometric area is $A_1+A_2=2+4=6$, matching $I=6$ and confirming both subinterval integrals.

### Geometric interpretation

Splitting the integral at the branch point $x=1$ decomposes the region under the piecewise graph into a triangle on $[-1,1]$ and a rectangle on $[1,3]$ whose areas sum to $6$.

## Final Answer

- Split point: $x=1$.
- Value of the integral:

$$
\int_{-1}^{3}f(x)\,dx=6,
$$

verified geometrically as a triangle of area $2$ plus a rectangle of area $4$.
