# Problem 10. A Cable Through Water and Land

## Question

Point $A$ lies on one bank of a river of width $100\,\mathrm{m}$, and point $B$ lies on the other bank, $500\,\mathrm{m}$ along the bank from the point directly opposite $A$. The cost per meter of laying cable underwater is twice the cost per meter of laying cable on land.

1. Build a cost function depending on the point where the cable comes out of the water.
2. Determine the feasible domain of this function.
3. Find the exit point that minimizes the total cost.

## Solution

### Quantities

Let $k>0$ be the land cost in currency units per meter, $P$ the point where the cable comes out of the water, and $x$ the distance along the opposite bank from the point directly opposite $A$ to $P$, measured in meters.

The underwater segment forms the hypotenuse of a right triangle with perpendicular legs $100\,\mathrm{m}$ (river width) and $x\,\mathrm{m}$. The remaining straight segment along the bank from $P$ to $B$ has length $(500-x)\,\mathrm{m}$.

### Step 1 - Build the cost function

By the Pythagorean theorem, the underwater cable length is

$$
d_w=\sqrt{x^2+100^2}=\sqrt{x^2+10000}.
$$

Because underwater cable costs $2k$ per meter and land cable costs $k$ per meter, the total cost as a function of $x$ is

$$
C(x)=2k\sqrt{x^2+10000}+k(500-x).
$$

### Step 2 - Determine the domain

The exit point $P$ can lie anywhere between the point directly opposite $A$ ($x=0$) and the destination $B$ ($x=500$). Thus the feasible interval is

$$
0\le x\le500.
$$

Going past $B$ ($x>500$) or backward away from $B$ ($x<0$) would strictly increase both the underwater and land distances, so the minimum must occur on $[0,500]$. The positive factor $k$ scales the cost without changing the minimizing value of $x$.

### Step 3 - Find the critical point

At an interior minimum, the derivative of $C(x)$ is zero. Factoring $k$ and differentiating,

$$
C'(x)=k\left(\frac{2x}{\sqrt{x^2+10000}}-1\right).
$$

Setting $C'(x)=0$ gives

$$
\frac{2x}{\sqrt{x^2+10000}}=1.
$$

For $x\ge0$, both sides are nonnegative, so squaring preserves equivalence:

$$
\begin{aligned}
4x^2&=x^2+10000, \\
3x^2&=10000, \\
x&=\frac{100}{\sqrt3}\approx57.735.
\end{aligned}
$$

The negative root is outside the feasible domain $[0,500]$.

### Step 4 - Verify the minimum

The second derivative is

$$
C''(x)=k\frac{20000}{(x^2+10000)^{3/2}}>0
$$

for $0\le x\le500$. A positive second derivative proves strict convexity on $[0,500]$, so the critical point is the global minimum.

For an independent endpoint comparison,

$$
C(0)=k(200+500)=700k,
$$

and

$$
C(500)=k\left(2\sqrt{260000}\right)\approx1019.804k.
$$

At $x=100/\sqrt3$,

$$
\begin{aligned}
C\left(\frac{100}{\sqrt3}\right)
&=k\left(2\sqrt{\frac{10000}{3}+10000}+500-\frac{100}{\sqrt3}\right) \\
&\approx673.205k,
\end{aligned}
$$

which is strictly less than both endpoint costs.

### Interpretation

The cable exits the water about $57.735\,\mathrm{m}$ along the bank from the point directly opposite $A$, leaving

$$
500-\frac{100}{\sqrt3}\approx442.265\,\mathrm{m}
$$

to run on the less expensive land segment.

### Final answer

1. Cost function: $C(x)=2k\sqrt{x^2+10000}+k(500-x)$, where $k>0$ is the land cost per meter.
2. Feasible domain: $0\le x\le500$ (in meters).
3. Cost-minimizing exit distance from the point directly opposite $A$:

$$
x=\frac{100}{\sqrt3}\,\mathrm{m}\approx57.735\,\mathrm{m}.
$$
