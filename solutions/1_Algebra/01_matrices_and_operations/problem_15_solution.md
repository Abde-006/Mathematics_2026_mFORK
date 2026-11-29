## Exercise 15 — Associativity of Multiplication and Different Calculation Paths

### Problem Statement
Given

$$
A=\begin{pmatrix}
1 & 2 & 0 \\
0 & 1 & 1 \\
\end{pmatrix},\quad B=\begin{pmatrix}
1 & 0 \\
2 & 1 \\
-1 & 3 \\
\end{pmatrix},\quad C=\begin{pmatrix}
2 & 1 \\
0 & -1 \\
\end{pmatrix},
$$

compute $(AB)C$ and $A(BC)$. Compare the results and the number of intermediate operations. Explain what associativity of matrix multiplication means in this example.

### Named Quantities
- $A=(a_{ij})$ is the given $2\times 3$ matrix, $B=(b_{jk})$ is the given $3\times 2$ matrix, and $C=(c_{kl})$ is the given $2\times 2$ matrix.
- $P=AB$ is the $2\times 2$ intermediate product in the left-associated path, and $L=PC=(AB)C$ is the resulting $2\times 2$ matrix.
- $Q=BC$ is the $3\times 2$ intermediate product in the right-associated path, and $R=AQ=A(BC)$ is the resulting $2\times 2$ matrix.
- $m,k,n$ denote general matrix dimensions when counting operations in an $m\times k$ by $k\times n$ product.

### Step-by-Step Solution

#### Step 1 — Compute $P=AB$
**Matrix multiplication.** The product $XY$ of an $m\times k$ matrix $X=(x_{ir})$ and a $k\times n$ matrix $Y=(y_{rj})$ is an $m\times n$ matrix whose $(i,j)$-entry is the dot product of row $i$ of $X$ and column $j$ of $Y$, namely $\sum_{r=1}^k x_{ir}y_{rj}$. It applies to $P=AB$ because $A$ has $3$ columns and $B$ has $3$ rows, yielding a $2\times 2$ matrix:

$$
P=AB=
\begin{pmatrix}
1 & 2 & 0 \\
0 & 1 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & 0 \\
2 & 1 \\
-1 & 3 \\
\end{pmatrix}.
$$

Computing each entry:
- Row 1, column 1: $1\cdot 1+2\cdot 2+0\cdot(-1)=1+4+0=5$.
- Row 1, column 2: $1\cdot 0+2\cdot 1+0\cdot 3=0+2+0=2$.
- Row 2, column 1: $0\cdot 1+1\cdot 2+1\cdot(-1)=0+2-1=1$.
- Row 2, column 2: $0\cdot 0+1\cdot 1+1\cdot 3=0+1+3=4$.

Thus,

$$
P=AB=\begin{pmatrix}
5 & 2 \\
1 & 4 \\
\end{pmatrix}.
$$

#### Step 2 — Compute $L=(AB)C=PC$
Applying the same matrix-multiplication rule to the $2\times 2$ matrices $P$ and $C$ (the inner dimensions both equal $2$):

$$
L=(AB)C=
\begin{pmatrix}
5 & 2 \\
1 & 4 \\
\end{pmatrix}
\begin{pmatrix}
2 & 1 \\
0 & -1 \\
\end{pmatrix}.
$$

Computing each entry:
- Row 1, column 1: $5\cdot 2+2\cdot 0=10+0=10$.
- Row 1, column 2: $5\cdot 1+2\cdot(-1)=5-2=3$.
- Row 2, column 1: $1\cdot 2+4\cdot 0=2+0=2$.
- Row 2, column 2: $1\cdot 1+4\cdot(-1)=1-4=-3$.

Hence,

$$
L=(AB)C=
\begin{pmatrix}
10 & 3 \\
2 & -3 \\
\end{pmatrix}.
$$

#### Step 3 — Compute $Q=BC$
Because $B$ is $3\times 2$ and $C$ is $2\times 2$, the product $Q=BC$ is defined and has size $3\times 2$:

$$
Q=BC=
\begin{pmatrix}
1 & 0 \\
2 & 1 \\
-1 & 3 \\
\end{pmatrix}
\begin{pmatrix}
2 & 1 \\
0 & -1 \\
\end{pmatrix}.
$$

Computing each row's entries:
- Row 1: $(1\cdot 2+0\cdot 0,\;1\cdot 1+0\cdot(-1))=(2,1)$.
- Row 2: $(2\cdot 2+1\cdot 0,\;2\cdot 1+1\cdot(-1))=(4,1)$.
- Row 3: $((-1)\cdot 2+3\cdot 0,\;(-1)\cdot 1+3\cdot(-1))=(-2,-4)$.

Thus,

$$
Q=BC=\begin{pmatrix}
2 & 1 \\
4 & 1 \\
-2 & -4 \\
\end{pmatrix}.
$$

#### Step 4 — Compute $R=A(BC)=AQ$
Because $A$ is $2\times 3$ and $Q=BC$ is $3\times 2$, the product $R=AQ$ is defined and has size $2\times 2$:

$$
R=A(BC)=
\begin{pmatrix}
1 & 2 & 0 \\
0 & 1 & 1 \\
\end{pmatrix}
\begin{pmatrix}
2 & 1 \\
4 & 1 \\
-2 & -4 \\
\end{pmatrix}.
$$

Computing each entry:
- Row 1, column 1: $1\cdot 2+2\cdot 4+0\cdot(-2)=2+8+0=10$.
- Row 1, column 2: $1\cdot 1+2\cdot 1+0\cdot(-4)=1+2+0=3$.
- Row 2, column 1: $0\cdot 2+1\cdot 4+1\cdot(-2)=0+4-2=2$.
- Row 2, column 2: $0\cdot 1+1\cdot 1+1\cdot(-4)=0+1-4=-3$.

Hence,

$$
R=A(BC)=\begin{pmatrix}
10 & 3 \\
2 & -3 \\
\end{pmatrix}.
$$

#### Step 5 — Compare the results
Comparing $L$ and $R$ gives

$$
(AB)C=A(BC)=\begin{pmatrix}
10 & 3 \\
2 & -3 \\
\end{pmatrix}.
$$

Both groupings produce the exact same final matrix.

#### Step 6 — Count and compare intermediate operations
**Scalar-operation count for a matrix product.** Multiplying an $m\times k$ matrix by a $k\times n$ matrix produces $mn$ entries, each requiring a dot product of length $k$ ($k$ scalar multiplications and $k-1$ scalar additions). Thus the product uses $m\cdot k\cdot n$ scalar multiplications and $m\cdot(k-1)\cdot n$ scalar additions.

Here the matrix sizes are $A_{2\times 3}$, $B_{3\times 2}$, and $C_{2\times 2}$.

**Path 1: $(AB)C$**
1. Computing $P=AB$ ($A_{2\times 3}B_{3\times 2}$ yields a $2\times 2$ intermediate matrix):
   - Scalar multiplications: $2\cdot 3\cdot 2=12$.
   - Scalar additions: $2\cdot(3-1)\cdot 2=8$.
2. Computing $L=PC$ ($P_{2\times 2}C_{2\times 2}$ yields a $2\times 2$ matrix):
   - Scalar multiplications: $2\cdot 2\cdot 2=8$.
   - Scalar additions: $2\cdot(2-1)\cdot 2=4$.

Total work for $(AB)C$: $12+8=20$ scalar multiplications and $8+4=12$ scalar additions ($32$ scalar arithmetic operations in total).

**Path 2: $A(BC)$**
1. Computing $Q=BC$ ($B_{3\times 2}C_{2\times 2}$ yields a $3\times 2$ intermediate matrix):
   - Scalar multiplications: $3\cdot 2\cdot 2=12$.
   - Scalar additions: $3\cdot(2-1)\cdot 2=6$.
2. Computing $R=AQ$ ($A_{2\times 3}Q_{3\times 2}$ yields a $2\times 2$ matrix):
   - Scalar multiplications: $2\cdot 3\cdot 2=12$.
   - Scalar additions: $2\cdot(3-1)\cdot 2=8$.

Total work for $A(BC)$: $12+12=24$ scalar multiplications and $6+8=14$ scalar additions ($38$ scalar arithmetic operations in total).

**Comparison:** Grouping as $(AB)C$ forms a smaller $2\times 2$ intermediate matrix (instead of $3\times 2$) and requires $4$ fewer scalar multiplications ($20$ vs. $24$) and $2$ fewer scalar additions ($12$ vs. $14$), saving $6$ scalar operations overall.

### Verification
Checking the $(2,2)$-entry directly via the triple sum $\sum_{j=1}^3\sum_{k=1}^2 a_{2j}b_{jk}c_{k2}$ gives

$$
\begin{aligned}
a_{21}(b_{11}c_{12}+b_{12}c_{22})+a_{22}(b_{21}c_{12}+b_{22}c_{22})+a_{23}(b_{31}c_{12}+b_{32}c_{22})
&=0(1)+1(2\cdot 1+1\cdot(-1))+1((-1)\cdot 1+3\cdot(-1)) \\
&=0+1-4=-3,
\end{aligned}
$$

which confirms that the $(2,2)$-entry $-3$ obtained in both $L$ and $R$ equals the underlying composition sum independently of parenthesization.

### Conceptual Interpretation
**Associativity of matrix multiplication.** Whenever adjacent dimensions match, $(AB)C=A(BC)$ because matrices represent linear maps, and composition of maps ($x\mapsto A(B(Cx))$) is associative. Parenthesization therefore leaves the final transformation unchanged, even though different groupings create intermediate matrices of different sizes and require different amounts of arithmetic work.

### Final Answer

$$
(AB)C=A(BC)=\begin{pmatrix}
10 & 3 \\
2 & -3 \\
\end{pmatrix}.
$$

Both groupings produce the same matrix by associativity, while $(AB)C$ is more efficient ($20$ scalar multiplications and $12$ scalar additions, $32$ total) than $A(BC)$ ($24$ scalar multiplications and $14$ scalar additions, $38$ total).
