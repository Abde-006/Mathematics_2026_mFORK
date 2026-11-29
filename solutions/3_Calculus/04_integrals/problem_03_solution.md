# Problem 3. Recognizing Basic Antiderivatives

## Problem

Compute

$$
\int\left(2e^x+3\cos x-4\sin x\right)\,dx.
$$

Match each term in the integrand with a known derivative, and verify the entire result with a single differentiation.

## Solution

### Named quantities

- $f(x)=2e^x+3\cos x-4\sin x$ is the given integrand.
- $F(x)$ is the general antiderivative of $f(x)$.
- $C\in\mathbb{R}$ is the arbitrary constant of integration.

### Step 1 - Match each term to a known derivative

**Anti-differentiation by derivative matching.** Because integration reverses differentiation and is linear ($\int (ag+bh)\,dx=a\int g\,dx+b\int h\,dx$), each term of $f(x)$ can be integrated by identifying an elementary function whose derivative matches it:

- Since $(e^x)'=e^x$, the term $2e^x$ has antiderivative $2e^x$.
- Since $(\sin x)'=\cos x$, the term $3\cos x$ has antiderivative $3\sin x$.
- Since $(\cos x)'=-\sin x$, rewriting $-4\sin x=4(-\sin x)$ gives antiderivative $4\cos x$.

### Step 2 - Combine the antiderivatives

Adding the matched antiderivatives and including the constant $C\in\mathbb{R}$ gives

$$
\begin{aligned}
F(x)
&=\int\left(2e^x+3\cos x-4\sin x\right)\,dx \\
&=2e^x+3\sin x+4\cos x+C.
\end{aligned}
$$

### Verification

Differentiating the entire sum $F(x)$ once checks every coefficient and trigonometric sign at the same time:

$$
\begin{aligned}
F'(x)
&=\frac{d}{dx}\left(2e^x+3\sin x+4\cos x+C\right) \\
&=2e^x+3\cos x+4(-\sin x)+0 \\
&=2e^x+3\cos x-4\sin x=f(x).
\end{aligned}
$$

Recovering $f(x)$ confirms both the magnitudes and signs of all three terms.

### Conceptual interpretation

Every basic integration rule is a familiar differentiation formula read backward; in particular, the sign flip in $\int(-\sin x)\,dx=\cos x$ mirrors $(\cos x)'=-\sin x$.

## Final Answer

$$
\int\left(2e^x+3\cos x-4\sin x\right)\,dx=2e^x+3\sin x+4\cos x+C.
$$
