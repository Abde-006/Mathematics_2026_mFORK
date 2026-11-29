# Problem 11. Volume of a Solid of Revolution

## Question

The region under the graph

$$
y=\sqrt{x},\qquad x\in[0,4],
$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

## Solution

### Quantities

Let $x$ be a coordinate in $[0,4]$, $y=\sqrt{x}$ the radius of the circular cross-section at $x$, $A(x)$ the cross-sectional area, $dx$ an infinitesimal disk thickness, and $V$ the volume.

### Step 1 - Explain and construct the disk integral

Slicing the solid perpendicular to the $x$-axis at coordinate $x$ cuts through a circular disk formed by rotating the vertical segment from the $x$-axis up to $y=\sqrt{x}$. The radius of this disk is $y$, so the area of a circle gives the cross-sectional area

$$
A(x)=\pi y^2.
$$

Multiplying this circular cross-sectional area by a small slice thickness $dx$ gives the volume of a thin cylindrical disk:

$$
dV=A(x)\,dx=\pi y^2\,dx.
$$

Substituting $y=\sqrt{x}$ and integrating these disk slices from $x=0$ to $x=4$ yields the volume integral

$$
\begin{aligned}
V
&=\int_0^4\pi(\sqrt{x})^2\,dx \\
&=\pi\int_0^4x\,dx.
\end{aligned}
$$

### Step 2 - Compute the volume

The power-rule antiderivative of $x$ is $x^2/2$, so

$$
\begin{aligned}
V
&=\pi\left[\frac{x^2}{2}\right]_0^4 \\
&=\pi\left(\frac{16}{2}-0\right) \\
&=8\pi.
\end{aligned}
$$

### Verification

At $x=4$, the radius is $y=\sqrt4=2$, giving cross-sectional area $A(4)=\pi(2)^2=4\pi$. Since the integrand $\pi x$ is nonnegative and increases linearly from $0$ at $x=0$ to $4\pi$ at $x=4$, the integral equals the area of a triangle with base $4$ and height $4\pi$, namely $\frac{1}{2}(4)(4\pi)=8\pi$, matching the antiderivative calculation.

### Origin of the factor $\pi y^2$

The factor $\pi y^2$ comes directly from the area formula for a circle of radius $r=y$: each cross-section perpendicular to the axis of rotation ($x$-axis) is a disk of radius $y$, so its area is $\pi y^2$, and multiplying by $dx$ converts that cross-sectional area into the volume $\pi y^2\,dx$ of a thin disk before summing over $[0,4]$.

### Final answer

1. Disk-method integral: $V=\int_0^4\pi(\sqrt{x})^2\,dx=\pi\int_0^4x\,dx$.
2. Volume: $V=8\pi$.
3. Origin of $\pi y^2$: it is the area $\pi r^2$ of a circular cross-section of radius $r=y$ perpendicular to the $x$-axis.
