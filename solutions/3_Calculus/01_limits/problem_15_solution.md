# Problem 15. Observation Versus Proof

## Restatement of the problem

Choose one sequence and one function from this set. For the sequence

$$
a_n=\frac{4n^2-3n+1}{2n^2+5n-7},
$$

calculate values for increasingly large $n$, including $n=10,100,1000$, whose values are approximately $1.5267,1.9372,1.9937$. For the function

$$
g(x)=\frac{x^2-4x+3}{x-3},
$$

prepare a table with $x$ approaching $3$ from the left and right, including $x=2.99,2.999,3.001,3.01$ and the corresponding values $g(x)=1.99,1.999,2.001,2.01$. Sketch both objects. Compare these observations with the analytical limits and explain why a finite number of calculations or a sketch does not prove that a limit exists.

## Worked solution

## Named quantities

- $a_n=(4n^2-3n+1)/(2n^2+5n-7)$ is the chosen sequence.
- $g(x)=(x^2-4x+3)/(x-3)$ is the chosen function.
- $L_a$ and $L_g$ are their limits.

## Step 1 - Observe the sequence

**Sequence and function observation.** Examine increasingly large $n$ for a sequence and arguments from the left and right for a function. Numerical evidence can suggest a limit, but it does not replace an exact argument.

| $n$ | $a_n$ |
|---:|---:|
| $10$ | $(400-30+1)/(200+50-7)=371/243\approx1.5267$ |
| $100$ | $(40000-300+1)/(20000+500-7)=39701/20493\approx1.9372$ |
| $1000$ | $(4000000-3000+1)/(2000000+5000-7)=3997001/2004993\approx1.9937$ |

After division by $n^2$,

$$
a_n=\frac{4-3/n+1/n^2}{2+5/n-7/n^2}\to\frac42=2.
$$

Thus $L_a=2$.

## Step 2 - Observe the function

| $x$ | $g(x)$ | side |
|---:|---:|---|
| $2.99$ | $1.99$ | left |
| $2.999$ | $1.999$ | left |
| $3.001$ | $2.001$ | right |
| $3.01$ | $2.01$ | right |

For $x\neq3$, factorization gives

$$
g(x)=\frac{(x-1)(x-3)}{x-3}=x-1.
$$

Therefore

$$
L_g=\lim_{x\to3}(x-1)=2.
$$

## Sketch interpretation

The sequence terms approach the horizontal level $y=2$. The graph of $g$ is the line $y=x-1$ with a hole at $(3,2)$, approached from both sides.

![Sketch of the observed sequence and function behavior](figures/exercise_15_observation_vs_proof.svg)

## Verification

The sequence argument is exact because division identifies every remaining term that tends to zero. The function argument is exact because cancellation is valid for $x\neq3$.

## Observation versus proof

Finite rows and sketches provide evidence and suggest a candidate. They cannot exclude later sequence terms or further nearby function arguments. The exact algebra proves convergence for all relevant terms or arguments.

## Final answer

The sequence limit is $2$, and the function limit is $2$. Finite observations are consistent with these conclusions but do not constitute proofs.
