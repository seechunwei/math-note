

1. Determine which of the following matrices is a Jordan matrix. 

a. 

$$
\left[ \begin{array}{c c} 2 & 0 \\ 0 & 6 \end{array} \right]
$$
Yes


b. 

$$
\left[ \begin{array}{c c} 2 & 1 \\ 0 & 6 \end{array} \right]
$$
Yes

c. 

$$
\left[ \begin{array}{c c} 4 & 1 \\ 0 & 4 \end{array} \right]
$$
Yes

d. 

$$
\left[ \begin{array}{c c c} 5 & 1 & 0 \\ 0 & 5 & 0 \\ 0 & 0 & 9 \end{array} \right]
$$
yes

e. 

$$
\left[ \begin{array}{c c c} 1 2 & 1 & 0 \\ 0 & 1 2 & 1 \\ 0 & 0 & 2 \end{array} \right]
$$
Yes

2. Find the Jordan Canonical Form for all of the matrices in the following: 

a. 

$$
\left[ \begin{array}{c c c} 2 & 2 & 3 \\ 1 & 3 & 3 \\ - 1 & - 2 & - 2 \end{array} \right]
$$

Find characteristic polynomial
$$
\begin{align}
\det(A-\lambda I)&= \begin{vmatrix}
2-\lambda & 2 & 3 \\
1 & 3-\lambda & 3 \\
-1 & -2 & -2-\lambda
\end{vmatrix}  \\
&= \begin{vmatrix}
2-\lambda & 2 & 3 \\
1 & 3-\lambda & 3 \\
0 & 1-\lambda & 1-\lambda
\end{vmatrix} \\
&=(1-\lambda) \begin{vmatrix}
2-\lambda & 2 & 3 \\
1 & 3-\lambda & 3 \\
0 & 1 & 1
\end{vmatrix} \\
&=(1-\lambda) \begin{vmatrix}
2-\lambda & -1 & 3 \\
1 & -\lambda & 3 \\
0 & 0 & 1
\end{vmatrix}
\end{align}
$$

Cofactor expansion across last row give
$$
\begin{align}
\det(A-\lambda I)&=(1-\lambda)1 \begin{vmatrix}
2-\lambda & -1 \\
1 & -\lambda
\end{vmatrix} \\
&=(1-\lambda)[(-2\lambda+\lambda^{2})+1] \\
&=-2\lambda+\lambda^{2}+2\lambda^{2}-\lambda^{3}+(1-\lambda)\\
&=-\lambda^{3}+3\lambda^{2}-3\lambda+1
\end{align}
$$
Try $\lambda=1$:
$$
\begin{align}
p(1)&=-1+3-3+1=0
\end{align}
$$

By long division we have 
$$
p(\lambda)=(1-\lambda)(\lambda-1)^{2}=(1-\lambda)^{3}
$$
So $A$ has a single eigenvalue $\lambda = 1$ with **algebraic multiplicity $3$**.

b. 

$$
\left[ \begin{array}{c c c} 2 & 4 & - 3 \\ 0 & 2 & 0 \\ 0 & 3 & - 1 \end{array} \right]
$$

c. 

$$
\left[ \begin{array}{c c c} 1 & 1 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{array} \right]
$$

d. 

$$
\left[ \begin{array}{c c c} - 1 & - 1 & 0 \\ 0 & - 1 & - 2 \\ 0 & 0 & - 1 \end{array} \right]
$$

e. 

$$
\left[ \begin{array}{c c c} 5 & 4 & 2 \\ 4 & 5 & 2 \\ 2 & 2 & 2 \end{array} \right]
$$

3. [FE] 

a. Let $A = \begin{bmatrix} 3 & 0 & 0 \\ -3 & 3 & 4 \\ 2 & 0 & 1 \end{bmatrix}$ . Determine the Jordan Canonical Form of $A$ . 

b. Determine the Jordan Canonical Form of a $4 \times 4$ matrix with eigenvalues $\lambda_{1} = 2$ (algebraic multiplicity 3 and geometric multiplicity 1) and $\lambda_{2} = 1$ (algebraic multiplicity 1 and geometric multiplicity 1). 

4. [FE] Let $f(t) = (t - 3)^{3}(t - 1)$ be the characteristic polynomial for a $4 \times 4$ matrix A. Give all possible Jordan Canonical Forms of A. 

5. [Test] Determine the Jordan Canonical Form for $A = \begin{bmatrix} 2 & -1 & 1 \\ 1 & 5 & -2 \\ 0 & 1 & 2 \end{bmatrix}$ . 