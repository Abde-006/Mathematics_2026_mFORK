# Problem 12. Complete Model and Computer Verification

## Question

A museum wants to create a rectangular exhibition room next to an existing straight wall, so the side along the wall does not need to be built. The remaining three sides have unequal unit costs: the two sides perpendicular to the wall cost $300\,\mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\,\mathrm{PLN/m}$. The total budget is $30\,000\,\mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

1. definition of variables and units,
2. mathematical model,
3. domain resulting from the problem statement,
4. computation of the derivative,
5. determination and verification of the optimum,
6. interpretation of the result,
7. graph of the objective function,
8. numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation, producing the graph and numerical verification only after completing the mathematical solution and treating them as verification.

## Solution

### Step 1 - Variables and units

Let $x$ be the length of each side perpendicular to the existing wall, in meters ($\mathrm{m}$). Let $y$ be the length of the side parallel to the existing wall, in meters ($\mathrm{m}$). Let $C$ denote the total construction cost in Polish zloty ($\mathrm{PLN}$), and let $A$ denote the enclosed room area in square meters ($\mathrm{m^2}$).

### Step 2 - Mathematical model (budget constraint and objective function)

The two perpendicular sides cost $300x$ each, giving a combined cost of $600x\,\mathrm{PLN}$. The parallel side costs $500y\,\mathrm{PLN}$. Using the full $30\,000\,\mathrm{PLN}$ budget gives the budget constraint

$$
600x+500y=30000.
$$

Solving for $y$ eliminates the second variable:

$$
\begin{aligned}
500y&=30000-600x, \\
y&=60-\frac65x.
\end{aligned}
$$

The area of a rectangle is $A=xy$. Substituting $y=60-\frac65x$ yields the single-variable objective function

$$
\begin{aligned}
A(x)
&=x\left(60-\frac65x\right) \\
&=60x-\frac65x^2.
\end{aligned}
$$

### Step 3 - Domain from the problem statement

Physical side lengths must be nonnegative (with $0$ as the degenerate boundary limit):

$$
x\ge0,\qquad y=60-\frac65x\ge0.
$$

The second inequality gives

$$
x\le50.
$$

Thus the closed physical domain is

$$
0\le x\le50,
$$

while strictly positive side lengths correspond to $0<x<50$.

### Step 4 - Compute the derivative

For a differentiable objective function, interior critical points satisfy $A'(x)=0$. Differentiating $A(x)$ gives

$$
\begin{aligned}
A'(x)
&=\frac{d}{dx}\left(60x-\frac65x^2\right) \\
&=60-\frac{12}{5}x.
\end{aligned}
$$

### Step 5 - Determine and verify the optimum

Setting $A'(x)=0$,

$$
\begin{aligned}
60-\frac{12}{5}x&=0, \\
300-12x&=0, \\
x&=25.
\end{aligned}
$$

The corresponding parallel side length is

$$
y=60-\frac65(25)=60-30=30.
$$

The second derivative tests concavity:

$$
A''(x)=-\frac{12}{5}<0.
$$

Therefore $A(x)$ is strictly concave downward on $[0,50]$ and $x=25$ gives a strict global maximum. Comparing with the degenerate endpoints confirms this:

$$
A(0)=0,\qquad A(50)=50(60-60)=0,\qquad A(25)=25(30)=750\,\mathrm{m^2}.
$$

Substituting $(x,y)=(25,30)$ into the budget equation verifies the constraint:

$$
600(25)+500(30)=15000+15000=30000\,\mathrm{PLN}.
$$

### Step 6 - Interpretation of the result

To enclose the largest possible exhibition room within the $30\,000\,\mathrm{PLN}$ budget, the two sides perpendicular to the existing wall should each be $25\,\mathrm{m}$ long and the side parallel to the wall should be $30\,\mathrm{m}$ long. Notice that half of the budget ($15\,000\,\mathrm{PLN}$) goes to the two perpendicular sides together and half ($15\,000\,\mathrm{PLN}$) goes to the parallel side, yielding the maximum area of $750\,\mathrm{m^2}$.

### Step 7 - Graph of the objective function (post-solution verification)

The graph of

$$
A(x)=60x-\frac65x^2,\qquad 0\le x\le50,
$$

is a downward-opening parabola with roots at $x=0$ and $x=50$, and vertex at $(25,750)$:

```text
A (m^2)
750 |                   *
    |           *               *
500 |       *                       *
    |     *                           *
250 |   *                               *
    | *                                   *
  0 *---------+---------+---------+---------*--- x (m)
    0        12.5       25       37.5       50
```

This plot visualizes the completed analytical model and confirms the roots at $x=0$ and $x=50$ as well as the peak at $(25,750)$.

### Step 8 - Numerical verification near the optimum

Evaluating $y=60-1.2x$ and $A(x)=60x-1.2x^2$ at nearby values of $x$ checks the optimum numerically while keeping the total cost at $30\,000\,\mathrm{PLN}$:

| $x$ ($\mathrm{m}$) | $y$ ($\mathrm{m}$) | Cost ($\mathrm{PLN}$) | Area ($\mathrm{m^2}$) |
|---:|---:|---:|---:|
| 24.0 | 31.2 | 30,000 | 748.8 |
| 24.5 | 30.6 | 30,000 | 749.7 |
| 25.0 | 30.0 | 30,000 | 750.0 |
| 25.5 | 29.4 | 30,000 | 749.7 |
| 26.0 | 28.8 | 30,000 | 748.8 |

The area values decrease symmetrically on both sides of $x=25.0\,\mathrm{m}$, independently confirming the analytical maximum.

### Modeling versus calculation

- **Modeling:** Defining the variables and units ($x$, $y$, $C$, $A$), translating the three-sided geometry and unequal costs into the budget equation $600x+500y=30000$, determining the physical domain $0\le x\le50$, and reducing $A=xy$ to the one-variable objective $A(x)=60x-\frac65x^2$.
- **Calculation and verification:** Differentiating $A(x)$, solving $A'(x)=0$, checking $A''(x)<0$ and the endpoints, substituting back into the budget equation, plotting the graph, and tabulating nearby numerical values to verify the analytical optimum.

### Final answer

The optimal dimensions are $x=25\,\mathrm{m}$ (for each side perpendicular to the wall) and $y=30\,\mathrm{m}$ (for the side parallel to the wall), giving a maximum exhibition area of $750\,\mathrm{m^2}$.
