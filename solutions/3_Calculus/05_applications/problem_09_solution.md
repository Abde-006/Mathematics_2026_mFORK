# Problem 9. Minimizing the Material Used for a Can

## Question

A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal, and interpret the obtained relation geometrically.

## Solution

### Quantities

Let $r>0$ be the radius, $h>0$ the height, $V>0$ the fixed volume, and $S$ the total surface area.

### Step 1 - Write the volume constraint and eliminate height

The volume of a cylinder is base area times height:

$$
V=\pi r^2h.
$$

Solving for $h$ eliminates $h$ in terms of $r$:

$$
h=\frac{V}{\pi r^2}.
$$

This substitution reduces the surface area to a function of the single independent variable $r$.

### Step 2 - Express surface area as a function of radius

The closed cylinder has two circular ends and one curved side:

$$
S=2\pi r^2+2\pi rh.
$$

Substituting $h=V/(\pi r^2)$ gives

$$
\begin{aligned}
S(r)
&=2\pi r^2+2\pi r\left(\frac{V}{\pi r^2}\right) \\
&=2\pi r^2+\frac{2V}{r}.
\end{aligned}
$$

### Step 3 - Find the minimizing radius

An interior minimum of the differentiable function $S(r)$ on $r>0$ can occur where $S'(r)=0$. Differentiating,

$$
S'(r)=4\pi r-\frac{2V}{r^2}.
$$

Solving $S'(r)=0$,

$$
\begin{aligned}
4\pi r-\frac{2V}{r^2}&=0, \\
4\pi r^3-2V&=0, \\
r^3&=\frac{V}{2\pi}.
\end{aligned}
$$

Thus

$$
r=\left(\frac{V}{2\pi}\right)^{1/3}.
$$

### Step 4 - Verify the minimum and find the height

The second derivative tests whether the critical point is concave upward:

$$
S''(r)=4\pi+\frac{4V}{r^3}>0
$$

for $r>0$ and $V>0$. Hence the critical radius gives a strict global minimum on $r>0$.

Reusing the volume constraint $V=\pi r^2h$ together with $r^3=V/(2\pi)$ gives

$$
V=2\pi r^3.
$$

Therefore

$$
\begin{aligned}
h
&=\frac{V}{\pi r^2} \\
&=\frac{2\pi r^3}{\pi r^2} \\
&=2r.
\end{aligned}
$$

### Verification

The optimized height equals the diameter $2r$. Substitution into the volume constraint gives

$$
\pi r^2(2r)=2\pi r^3=V,
$$

which confirms consistency with the fixed volume.

### Geometric interpretation

The minimum-material closed cylinder has the same height as its diameter ($h=2r$). A cross-section passing through its central axis is a square.

### Final answer

1. Volume constraint: $V=\pi r^2h$.
2. Eliminated variable: $h=\dfrac{V}{\pi r^2}$.
3. Surface area function: $S(r)=2\pi r^2+\dfrac{2V}{r}$ for $r>0$.
4. Minimizing relation: $h=2r$ (the height equals the diameter).
