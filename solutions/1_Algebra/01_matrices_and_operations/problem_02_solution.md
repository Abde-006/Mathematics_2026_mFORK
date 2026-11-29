## Exercise 2 — Addition and Scalar Multiplication

### Problem Statement
For

$$
A=\begin{pmatrix}
1 & 2 \\
-1 & 3 \\
\end{pmatrix},\qquad B=\begin{pmatrix}
4 & -2 \\
0 & 5 \\
\end{pmatrix},
$$

compute

$$
A+B,\quad A-B,\quad 3A-2B.
$$

Explain why matrix addition is possible only for matrices of the same size.

### Named Quantities
- $A=(a_{ij})$ and $B=(b_{ij})$ are the given $2\times 2$ matrices, where $a_{ij}$ and $b_{ij}$ denote the entries in row $i$ and column $j$ ($i,j\in\{1,2\}$).
- $S=A+B$ is the matrix sum, $D=A-B$ is the matrix difference, and $E=3A-2B$ is the linear combination.
- $c\in\mathbb{R}$ denotes a scalar multiplier.

### Step-by-Step Solution

#### Step 1 — Compute $S=A+B$
**Entrywise matrix addition.** For two $m\times n$ matrices $A=(a_{ij})$ and $B=(b_{ij})$, the sum $S=A+B$ has entries $s_{ij}=a_{ij}+b_{ij}$. This rule computes the combined entry in each position $(i,j)$ and applies here because both $A$ and $B$ have size $2\times 2$.

Substituting the entries of $A$ and $B$:

$$
S=A+B=
\begin{pmatrix}
1 & 2 \\
-1 & 3 \\
\end{pmatrix}+
\begin{pmatrix}
4 & -2 \\
0 & 5 \\
\end{pmatrix}
= \begin{pmatrix}
1+4 & 2+(-2) \\
-1+0 & 3+5 \\
\end{pmatrix}
= \begin{pmatrix}
5 & 0 \\
-1 & 8 \\
\end{pmatrix}.
$$

#### Step 2 — Compute $D=A-B$
**Entrywise matrix subtraction.** For two $m\times n$ matrices $A=(a_{ij})$ and $B=(b_{ij})$, the difference $D=A-B$ has entries $d_{ij}=a_{ij}-b_{ij}$, subtracting each entry of $B$ from the corresponding entry of $A$. It applies because $A$ and $B$ both have size $2\times 2$.

Substituting the entries of $A$ and $B$:

$$
D=A-B=
\begin{pmatrix}
1 & 2 \\
-1 & 3 \\
\end{pmatrix}-
\begin{pmatrix}
4 & -2 \\
0 & 5 \\
\end{pmatrix}
= \begin{pmatrix}
1-4 & 2-(-2) \\
-1-0 & 3-5 \\
\end{pmatrix}
= \begin{pmatrix}
-3 & 4 \\
-1 & -2 \\
\end{pmatrix}.
$$

#### Step 3 — Compute $E=3A-2B$
**Scalar multiplication.** Multiplying an $m\times n$ matrix $M=(m_{ij})$ by a scalar $c$ scales every entry individually, giving $(cM)_{ij}=c\,m_{ij}$. Apply this rule with $c=3$ to $A$ and $c=2$ to $B$:

$$
3A = 3\begin{pmatrix}
1 & 2 \\
-1 & 3 \\
\end{pmatrix}
= \begin{pmatrix}
3\cdot 1 & 3\cdot 2 \\
3\cdot(-1) & 3\cdot 3 \\
\end{pmatrix}
= \begin{pmatrix}
3 & 6 \\
-3 & 9 \\
\end{pmatrix},
$$

$$
2B = 2\begin{pmatrix}
4 & -2 \\
0 & 5 \\
\end{pmatrix}
= \begin{pmatrix}
2\cdot 4 & 2\cdot(-2) \\
2\cdot 0 & 2\cdot 5 \\
\end{pmatrix}
= \begin{pmatrix}
8 & -4 \\
0 & 10 \\
\end{pmatrix}.
$$

Using entrywise subtraction on the two $2\times 2$ scaled matrices $3A$ and $2B$:

$$
E=3A-2B=
\begin{pmatrix}
3 & 6 \\
-3 & 9 \\
\end{pmatrix}-
\begin{pmatrix}
8 & -4 \\
0 & 10 \\
\end{pmatrix}
= \begin{pmatrix}
3-8 & 6-(-4) \\
-3-0 & 9-10 \\
\end{pmatrix}
= \begin{pmatrix}
-5 & 10 \\
-3 & -1 \\
\end{pmatrix}.
$$

#### Step 4 — Why same-size matrices are required
Matrix addition is defined only when both matrices have the same dimensions, because each entry in position $(i,j)$ of the first matrix must be paired with the entry in position $(i,j)$ of the second matrix.

If the first matrix were $2\times 2$ and the second matrix were $2\times 3$, the first matrix would have no third-column entry to pair with the third column of the second matrix (such as positions $(1,3)$ and $(2,3)$). Likewise, if the numbers of rows differed, some rows in one matrix would have no matching rows in the other. Therefore, the operation is not well defined unless both matrices share the exact same dimensions.

### Verification
Adding $S=A+B$ and $D=A-B$ should recover $2A$ because $(A+B)+(A-B)=2A$:

$$
S+D=
\begin{pmatrix}
5 & 0 \\
-1 & 8 \\
\end{pmatrix}+
\begin{pmatrix}
-3 & 4 \\
-1 & -2 \\
\end{pmatrix}
= \begin{pmatrix}
2 & 4 \\
-2 & 6 \\
\end{pmatrix}
= 2A.
$$

Likewise, computing $E$ directly in position $(1,2)$ gives $3a_{12}-2b_{12}=3(2)-2(-2)=6+4=10$, matching $e_{12}=10$. These checks confirm all entrywise additions, subtractions, and scalar products.

### Conceptual Interpretation
Matrix addition and scalar multiplication act componentwise, just like vector addition and scaling in $\mathbb{R}^4$: a $2\times 2$ matrix represents four ordered coordinates, so adding two matrices requires identical grid dimensions so every coordinate slot has a unique partner.

### Final Answer

$$
A+B=\begin{pmatrix}
5 & 0 \\
-1 & 8 \\
\end{pmatrix},\qquad
A-B=\begin{pmatrix}
-3 & 4 \\
-1 & -2 \\
\end{pmatrix},\qquad
3A-2B=\begin{pmatrix}
-5 & 10 \\
-3 & -1 \\
\end{pmatrix}.
$$
