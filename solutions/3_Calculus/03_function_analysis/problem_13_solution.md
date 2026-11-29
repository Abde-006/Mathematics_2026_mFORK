# Problem 13. A Logarithm and an Asymptote

## Problem

Perform a complete analysis of

$$
f(x)=\frac{\ln x}{x},\qquad x>0.
$$

Find the maximum and the behavior at both ends of the domain ($x\to 0^+$ and $x\to\infty$), and explain which pieces of information are necessary to produce a correct sketch of the graph.

## Solution

### Named quantities

- $f(x)=\frac{\ln x}{x}$ is the given function on $D_f=(0,\infty)$.
- $f'(x)$ is the first derivative of $f$.

### Step 1 - Domain, zero, and sign

For $x>0$, the denominator is strictly positive, so the sign and zeros of $f$ match those of $\ln x$:
- $f(x)=0$ at $x=1$, giving the unique zero $(1,0)$;
- $f(x)<0$ on $(0,1)$ and $f(x)>0$ on $(1,\infty)$.

### Step 2 - Derivative, monotonicity, and maximum

**Quotient rule and first-derivative test.** For $f=u/v$ with $u=\ln x$ ($u'=1/x$) and $v=x$ ($v'=1$):

$$
f'(x)=\frac{\frac{1}{x}\cdot x-(\ln x)\cdot 1}{x^2}=\frac{1-\ln x}{x^2}.
$$

Since $x^2>0$ on $(0,\infty)$, the sign of $f'(x)$ equals the sign of $1-\ln x$:
- on $(0,e)$, $\ln x<1 \implies f'(x)>0$, so $f$ is strictly increasing;
- on $(e,\infty)$, $\ln x>1 \implies f'(x)<0$, so $f$ is strictly decreasing.

At $x=e$, $f'$ changes from positive to negative, so $f$ attains its unique global maximum:

$$
f(e)=\frac{\ln e}{e}=\frac{1}{e}\approx 0.368.
$$

### Step 3 - End behavior of the domain

At the left boundary $x\to 0^+$, $\ln x\to -\infty$ and $\frac{1}{x}\to +\infty$, so their product diverges negatively:

$$
\lim_{x\to 0^+}\frac{\ln x}{x}=-\infty,
$$

giving a vertical asymptote at $x=0$ along the negative $y$-axis.

**L'Hôpital's rule at $\infty/\infty$.** As $x\to\infty$, both $\ln x\to\infty$ and $x\to\infty$; applying L'Hôpital's rule gives

$$
\lim_{x\to\infty}\frac{\ln x}{x}=\lim_{x\to\infty}\frac{1/x}{1}=0.
$$

Because $f(x)>0$ for $x>1$, the graph approaches the horizontal asymptote $y=0$ from above as $x\to\infty$.

### Verification

Comparing $f(e)=\frac{1}{e}\approx 0.368$ with nearby points $f(2)=\frac{\ln 2}{2}\approx 0.347$ and $f(e^2)=\frac{2}{e^2}\approx 0.271$ confirms that both lie strictly below $f(e)$. Also differentiating $f'(x)=\frac{1-\ln x}{x^2}$ gives $f''(e)=\frac{-1/e\cdot e^2 - 0}{e^4}=-\frac{1}{e^3}<0$, independently confirming the maximum at $x=e$.

### Step 4 - Information necessary for a correct sketch and geometric interpretation

To sketch $y=\frac{\ln x}{x}$ accurately, the essential pieces of information are:
1. **Domain and left vertical asymptote:** $D_f=(0,\infty)$ with $\lim_{x\to 0^+}f(x)=-\infty$, showing the curve starts steeply downward near $x=0$.
2. **Zero and sign change:** the crossing at $(1,0)$, separating negative values on $(0,1)$ from positive values on $(1,\infty)$.
3. **Monotonicity and global maximum:** rising on $(0,e)$ to the peak $(e,1/e)$ and falling on $(e,\infty)$.
4. **Right horizontal asymptote:** $\lim_{x\to\infty}f(x)=0$ from above, showing that the tail flattens toward the positive $x$-axis without touching it again.

## Final Answer

- Domain: $(0,\infty)$; unique zero: $(1,0)$.
- Increasing on $(0,e)$, decreasing on $(e,\infty)$; global maximum at $(e,1/e)$.
- End behavior: $\lim_{x\to 0^+}f(x)=-\infty$ ($x=0$ vertical asymptote) and $\lim_{x\to\infty}f(x)=0$ from above ($y=0$ horizontal asymptote); together with $(1,0)$ and $(e,1/e)$, these determine the sketch.
