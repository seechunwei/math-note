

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

2. Find the Jordan Canonical Form for all of the matrices in the following:  ^6b689f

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

Find geometric multiplicity:
To find $\ker(A-\lambda I)$ we row reduce the matrix below
$$
\begin{align}
A-\lambda I&= \begin{bmatrix}
1 & 2 & 3 \\
1 & 2 & 3 \\
-1 & -2 & -3
\end{bmatrix} \\
&\sim \begin{bmatrix}
1 & 2 & 3 \\
0 & 0 & 0 \\
0 & 0 & 0
\end{bmatrix}
\end{align}
$$

Thus,
$$
\begin{align}
\ker(A-I)= \operatorname{span}\left\{  \begin{bmatrix}
-2 \\
1 \\
0
\end{bmatrix},\begin{bmatrix}
-3 \\
0 \\
1
\end{bmatrix}  \right\}
\end{align}
$$
Hence $\dim \ker(A-\lambda I)=2$ which means that the geometric multiplicity for $\lambda=1$ is $2$. Since $AM(1)\neq GM(1)$, it follow that $A$ is not diagonalizable.

There are 2 true eigenvector , since each Jordan block only can have 1 eigenvector, it follow that there are 2 Jordan block in $JCF(A)$. 

Since $A$ is a $3 \times 3$ matrix, it follow that the only possible combination of the size of Jordan Block are $(2+1)$. Hence,

$$
JCF(A)= \begin{bmatrix}
1 & 1 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix}
$$

**Method 2**: Find $P$

We need to find the Jordan Chain, let
- $\{v_1, v_2\}$ is the length-$2$ chain for the $2 \times 2$ block ($Nv_2 = v_1$ and $Nv_1 = 0$),
- $\{w_1\}$ is the length-$1$ chain for the $1 \times 1$ block ($Nw_1 = 0$, linearly independent of $v_1$).

We know that
$$
N=A-\lambda I= \begin{bmatrix}
1 & 2 & 3 \\
1 & 2 & 3 \\
-1 & -2 & -3
\end{bmatrix}
$$
We know that $N^{2}=0$, hence $\ker(N^{2})=\mathbb{C}^{2}$. Let's choose an vector $v_{2}=\begin{bmatrix}1 \\  0 \\  0\end{bmatrix}\in \mathbb{C}^{2}$. Note that
$$
\begin{align}
Nv_{2}&= \begin{bmatrix}
1 & 2 & 3 \\
1 & 2 & 3 \\
-1 & -2 & -3
\end{bmatrix} \begin{bmatrix}
1 \\
0 \\
0
\end{bmatrix} \\
&= \begin{bmatrix}
1 \\
1 \\
-1
\end{bmatrix} \neq 0
\end{align}
$$

^188b77

And
$$
\begin{align}
N^{2}v_{2}&= \begin{bmatrix}
1 & 2 & 3 \\
1 & 2 & 3 \\
-1 & -2 & -3
\end{bmatrix} \begin{bmatrix}
1 \\
1 \\
-1
\end{bmatrix} \\
&= \begin{bmatrix}
0 \\
0 \\
0
\end{bmatrix}
\end{align}
$$

Hence, $\left\{  \begin{bmatrix}1 \\  0 \\  0\end{bmatrix} ,\begin{bmatrix}1 \\  1 \\  -1\end{bmatrix} \right\}$ is the valid Jordan Chain for $J_{2}(1)$. and let $w_{1}= \begin{bmatrix}-2 \\  1 \\  0\end{bmatrix}$ which is linearly independent with $v_{1}$ and $Nw_{1}=0$ (It is the true eigenvector we obtained earlier)

Hence,
$$
\begin{align}
P&= \begin{bmatrix}
v_{1} & v_{2} & w_{1}
\end{bmatrix} \\
&= \begin{bmatrix}
1 & 1 & -2 \\
0 & 1 & -1 \\
0 & -1 & 0
\end{bmatrix}
\end{align}
$$


> [!question]
> Can we use method 1 here?

^815e6b

Let's try, since we already have 2 linearly independent eigenvector, let $v_{1}=\begin{bmatrix}-2 & 1 & 0\end{bmatrix}^{T}$then we try to find $v_{2}$ by solving
$$
\begin{align}
Nv_{2}&=v_{1} \\
\begin{bmatrix}
1 & 2 & 3 \\
1 & 2 & 3 \\
-1 & -2 & -3
\end{bmatrix} \begin{bmatrix}
x \\
y \\
z
\end{bmatrix}&= \begin{bmatrix}
-2 \\
1 \\
0
\end{bmatrix}
\end{align}
$$
Row 1 requires $x + 2y + 3z = -2$, while Row 2 requires $x + 2y + 3z = 1$ — **inconsistent**.
$$\begin{bmatrix} 1 & 2 & 3 \\ 1 & 2 & 3 \\ -1 & -2 & -3 \end{bmatrix} \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} -3 \\ 0 \\ 1 \end{bmatrix}$$
Row 1 requires $x + 2y + 3z = -3$, while Row 2 requires $x + 2y + 3z = 0$ — **also inconsistent**.

> [!remark]
> Even though we only need to solve one system here, but each linearly independent eigenvector that we get is not in $\mathrm{Im}(N)$, hence the system is inconsistent. 
> 
> Every column of $N$ is a scalar multiple of $\begin{bmatrix} 1 \\ 1 \\ -1 \end{bmatrix}$. That means for **any** vector $v_2 = \begin{bmatrix} x \\ y \\ z \end{bmatrix}$, the product $N v_2$ is forced to look like:
> 
> $$N \begin{bmatrix} x \\ y \\ z \end{bmatrix} = (x + 2y + 3z) \begin{bmatrix} 1 \\ 1 \\ -1 \end{bmatrix}$$
> 
> So $N v_2 = v_1$ is **inconsistent** whenever $v_1$ is not a multiple of $\begin{bmatrix} 1 \\ 1 \\ -1 \end{bmatrix}$.

b. 

$$
\left[ \begin{array}{c c c} 2 & 4 & - 3 \\ 0 & 2 & 0 \\ 0 & 3 & - 1 \end{array} \right]
$$
Find the characteristic polynomial:

Cofactor expand thought column one we get,
$$
\begin{align}
p(\lambda)&= \det(A-\lambda I) \\
&= (2-\lambda)\begin{vmatrix}
2-\lambda & 0 \\
3 & -1-\lambda
\end{vmatrix} \\
&=(2-\lambda)[(2-\lambda)(-1-\lambda)] \\
&= (2-\lambda)^{2}(-1-\lambda)
\end{align}
$$

Hence we have $\lambda=2$ and $\lambda=-1$.

Find $\ker(A-\lambda I):$

When $\lambda=2$, we row reduce the matrix $A-2I$:

$$
\begin{align}
A-2I&= \begin{bmatrix}
0 & 4 & -3 \\
0 & 0 & 0 \\
0 & 3 & -3
\end{bmatrix} \\
&\sim \begin{bmatrix}
0 & 4 & -3 \\
0 & 3 & -3 \\
0 & 0 & 0
\end{bmatrix} \qquad(R_{2} \leftrightarrow R_{3}) \\
&\sim \begin{bmatrix}
0 & 1 & -\frac{3}{4} \\
0 & 3 & -3 \\
0 & 0 & 0
\end{bmatrix}\qquad \left( \frac{1}{4}R_{1}\to R_{1} \right) \\
&\sim \begin{bmatrix}
0 & 1 & -\frac{3}{4} \\
0 & 0 & -\frac{3}{4} \\
0 & 0 & 0
\end{bmatrix}\qquad (R_{2}-3R_{1}\to R_{2}) \\
&\sim \begin{bmatrix}
0 & 1 & 0 \\
0 & 0 & 1 \\
0 & 0 & 0
\end{bmatrix}
\end{align}
$$
Hence,

$$
\ker(A-2I)= \operatorname{span}\left\{  \begin{bmatrix}
1 \\
0 \\
0
\end{bmatrix}  \right\}
$$
Hence, $GM(2)=1$

When $\lambda=-1$:
$$
\begin{align}
A-I&= \begin{bmatrix}
3 & 4 & -3 \\
0 & 3 & 0 \\
0 & 3 & 0
\end{bmatrix} \\
&\sim \begin{bmatrix}
3 & 4 & -3 \\
0 & 1 & 0 \\
0 & 0 & 0
\end{bmatrix} \\
&\sim \begin{bmatrix}
1 & 0 & -1 \\
0 & 1 & 0 \\
0 & 0 & 0
\end{bmatrix} 
\end{align}
$$
Hence,
$$
\begin{align}
\ker(A+I)= \operatorname{span}\left\{  \begin{bmatrix}
1 \\
0 \\
1
\end{bmatrix}  \right\}
\end{align}
$$

^6a1073

> [!remark]
> If we only want to find $JCF(A)$ then we no need to find the exact eigenvector (We only need to know the geometric multiplicity, we only need eigenvector if we want to form $P$.

$GM(2)=1$ and $GM(-1)=1$. Hence there is 2 Jordan block
$$
JCF(A)= \begin{bmatrix}
2 & 1 & 0 \\
0 & 2 & 0 \\
0 & 0 & -1
\end{bmatrix}
$$
Find $P$:
We need 2 find 
- Length-2 Jordan chain $\{ v_{1},v_{2} \}$ $(Nv_{2}=v_{1}.Nv_{1}=0)$ for $2\times 2$ Jordan Block
- length-1 Jordan Chain $\{ w_{1} \}$ $(Nw_{1}=0)$ for $1\times 1$ Jordan Block

To build the length-2 chain $\{ v_{1},v_{2} \}$, pick any simple vector $v_{2}\in \ker(N^{2})=\mathbb{C}^{3}$ such that $v_{2}\not\in \ker(N)$ (meaning $N{v_{2}} \neq 0$)

> [!remark]
> For $2\times 2$ Jordan Block $\ker(N^{2})=0$ but for $1\times 1$ Jordan Block $\ker(N)=1$ (Can refer to the definition of generalized eigenspace)


For example. let $v_{2}=\begin{bmatrix}1 \\  1\\  0\end{bmatrix}$, then 
$$
\begin{align}
Nv_{2}&= \begin{bmatrix}
0 & 4 & -3 \\
0 & 0 & 0 \\
0 & 3 & -3
\end{bmatrix} \begin{bmatrix}
1 \\
1 \\
0
\end{bmatrix} \\
v_{1}&= \begin{bmatrix}
4 \\
0 \\
3
\end{bmatrix}
\end{align}
$$
and
$$
\begin{align}
Nv_{1}&= \begin{bmatrix}
0 & 4 & -3 \\
0 & 0 & 0 \\
0 & 3 & -3
\end{bmatrix} \begin{bmatrix}
4 \\
0 \\
3
\end{bmatrix} \\
& = \begin{bmatrix}
-9 \\
0 \\
-9
\end{bmatrix} \neq \begin{bmatrix}
0 \\
0 \\
0
\end{bmatrix}
\end{align}
$$
This means that $v_{2}$ is not a valid vector. (Since $N^{2}v_{2}=Nv_{1}\neq 0$). [[Jordan Canonical Form#^387030]]

We find $\ker(N_{2}^{2})$ 
$$
\begin{align}
N_{2}^{2}&= (A-2I)^{2} \\
&= \begin{bmatrix}
0 & 4 & -3 \\
0 & 0 & 0 \\
0 & 3 & -3
\end{bmatrix}\begin{bmatrix}
0 & 4 & -3 \\
0 & 0 & 0 \\
0 & 3 & -3
\end{bmatrix} \\
&= \begin{bmatrix}
0 & -9 & 9 \\
0 & 0 & 0 \\
0 & -9 & 9
\end{bmatrix} \\
&\sim \begin{bmatrix}
0 & 1 & -1 \\
0 & 0 & 0 \\
0 & 0 & 0
\end{bmatrix}
\end{align}
$$
Thus,
$$
\ker(N_{2}^{2})= \operatorname{span}\left\{  \begin{bmatrix}
1 \\
0 \\
0
\end{bmatrix} ,\begin{bmatrix}
0 \\
1 \\
1
\end{bmatrix} \right\} 
$$

> [!remark]
> Note that $\ker(N_{2})\subset\ker(N^{2}_{2})$, because the vector $\begin{bmatrix}1 \\  0 \\  0\end{bmatrix}$ is also the basis for $\ker(N_{2})$ 

^ccd9d1


Hence we cannot choose $v_{2}=\begin{bmatrix}1 \\  0 \\  0\end{bmatrix}$ because it is in $\ker(N_{2})$. Therefore , we choose $v_{2}=\begin{bmatrix}0 \\  1 \\  1\end{bmatrix}$ and we get
$$
\begin{align}
v_{1}&=Nv_{2} \\
&= \begin{bmatrix}
0  & 4 & -3 \\
0 & 0 & 0 \\
0 & 3 & -3
\end{bmatrix} \begin{bmatrix}
0 \\
1 \\
1
\end{bmatrix} \\
&= \begin{bmatrix}
1 \\
0 \\
0
\end{bmatrix}
\end{align}
$$
Hence the Jordan Chain for the $2\times 2$ Jordan Block is $\left\{  \begin{bmatrix}1 \\  0 \\  0\end{bmatrix} , \begin{bmatrix}0 \\  1 \\  1\end{bmatrix} \right\}$

For $w_{1}$, we have find the $\ker(N_{-1})$ [[212 Tutorial7#^6a1073]]. Hence, we let $w_{1}= \begin{bmatrix}1 \\  0 \\  1\end{bmatrix}$. Thus, 

$$
\begin{align}
P&=  \begin{bmatrix}
v_{1} & v_{2} & w_{1}
\end{bmatrix} \\
&= \begin{bmatrix}
1 & 0 & 1 \\
0 & 1 & 0 \\
0 & 1 & 1
\end{bmatrix}
\end{align}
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