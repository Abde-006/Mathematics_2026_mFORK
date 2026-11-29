# Problem 2. Maximum Area of a Rectangle

## Question

A rectangle has perimeter $40$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

## Solution

### Quantities

Let $x$ be the length of one side, $y$ the length of an adjacent side, and $A$ the area. All lengths are in the same unspecified units.

### Step 1 - Build the area function

The perimeter is the sum of the four side lengths, so $2x+2y=40$. Solving this constraint for $y$ gives

$$
\begin{aligned}
2y&=40-2x, \\
y&=20-x.
\end{aligned}
$$

Area is length times width, $A=xy$. Substituting $y=20-x$ eliminates $y$ and produces the objective function

$$
A(x)=x(20-x)=20x-x^2.
$$

### Step 2 - Determine the domain

Geometrically, both side lengths must be positive:

$$
x>0,\qquad y=20-x>0.
$$

Therefore the physical domain is $0<x<20$. For comparison over the closed geometric limit, $x=0$ and $x=20$ are degenerate endpoint cases where no positive rectangle remains.

### Step 3 - Find the critical point

For a differentiable objective function on an interval, an interior maximum can occur where the derivative is zero. Differentiating $A(x)$ gives

$$
A'(x)=20-2x.
$$

Solving $A'(x)=0$,

$$
\begin{aligned}
20-2x&=0, \\
x&=10.
\end{aligned}
$$

Substituting $x=10$ into $y=20-x$ gives

$$
y=20-10=10.
$$

### Step 4 - Verify the maximum

The second derivative tests whether a critical point is concave downward. Thus

$$
A''(x)=\frac{d}{dx}(20-2x)=-2<0.
$$

Because $A''(10)<0$, $x=10$ is a strict local maximum. At the degenerate endpoints,

$$
A(0)=0,\qquad A(20)=20(20-20)=0,
$$

while

$$
A(10)=10(20-10)=100.
$$

The concave parabola therefore attains its greatest area at $x=10$.

### Interpretation

Among rectangles with perimeter $40$, the maximizing shape is a square. Its area is $100$ square units.

### Final answer

1. The area as a function of one side length $x$ is $A(x)=20x-x^2$.
2. The geometric domain is $0<x<20$ (or $(0,20)$).
3. The dimensions giving the maximum area are $x=10$ and $y=10$, with maximum area $100$ square units.
4. Since $A''(x)=-2<0$ everywhere and $A(10)=100$ exceeds the degenerate endpoint values $A(0)=A(20)=0$, $x=10$ gives the global maximum.
