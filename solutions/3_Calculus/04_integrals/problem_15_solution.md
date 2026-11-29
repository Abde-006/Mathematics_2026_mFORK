# Problem 15. Recovering a Function from Its Derivative and a Condition

## Problem

The function $F$ satisfies

$$
F'(x)=2xe^{x^2}
$$

and

$$
F(0)=3.
$$

1. Recognize the integration method needed to find $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0)=3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x=0$.

## Solution

### Named quantities

- $F(x)$ is the unknown function satisfying $F'(x)=2xe^{x^2}$ and $F(0)=3$.
- $u=x^2$ is the inner substitution variable, with differential $du$.
- $C\in\mathbb{R}$ is the arbitrary constant of integration naming the vertical shift of the antiderivative family.

### Step 1 - Recognize the method

In $F'(x)=2xe^{x^2}$, the composite exponential $e^{x^2}$ has inner exponent $x^2$, whose derivative $\frac{d}{dx}(x^2)=2x$ appears directly as a multiplying factor. Therefore **substitution** ($u=x^2$, $du=2x\,dx$) is the appropriate method because it reverses the chain rule.

### Step 2 - Determine the family of antiderivatives

**Substitution and exponential integration.** Setting $u=x^2$ gives $du=2x\,dx$. Using the exponential antiderivative rule $\int e^u\,du=e^u+C$ reverses $\frac{d}{du}(e^u)=e^u$:

$$
\begin{aligned}
F(x)
&=\int 2xe^{x^2}\,dx \\
&=\int e^u\,du \\
&=e^u+C \\
&=e^{x^2}+C,\qquad C\in\mathbb{R}.
\end{aligned}
$$

This gives the complete family of functions whose derivative is $2xe^{x^2}$.

### Step 3 - Use $F(0)=3$ to determine the constant

Substituting $x=0$ into the family $F(x)=e^{x^2}+C$ and enforcing the initial condition $F(0)=3$ gives

$$
F(0)=e^{0^2}+C=e^0+C=1+C=3.
$$

Solving for $C$ yields

$$
C=3-1=2.
$$

Substituting $C=2$ back into the family gives the unique function

$$
F(x)=e^{x^2}+2.
$$

### Verification

Checking both conditions independently:
1. **Differentiation check:** Applying the chain rule to $F(x)=e^{x^2}+2$ gives

$$
F'(x)=e^{x^2}\cdot\frac{d}{dx}(x^2)+0=2xe^{x^2},
$$

which reproduces the given derivative.
2. **Initial-value check:** Substituting $x=0$ gives

$$
F(0)=e^{0^2}+2=1+2=3,
$$

which confirms the initial condition.

### Geometric interpretation

The family $F(x)=e^{x^2}+C$ represents infinitely many vertical translates of the same curve, all sharing identical slope $2xe^{x^2}$ at every $x$; requiring the curve to pass through $(0,3)$ selects the single member with $C=2$.

## Final Answer

1. Method: substitution ($u=x^2$, $du=2x\,dx$).
2. Family of antiderivatives: $F(x)=e^{x^2}+C$ ($C\in\mathbb{R}$).
3. Constant from $F(0)=3$: $C=2$.
4. Specific function:

$$
F(x)=e^{x^2}+2.
$$
