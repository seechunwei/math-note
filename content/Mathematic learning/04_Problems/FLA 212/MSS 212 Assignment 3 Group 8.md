---
author:
  - CONNIE CHEN WAN TING
  - LIM YEE HONG
  - NUR AISYAH BINTI TAJUDIN
  - SEE CHUN WEI
---

## PART A

Let $A$ be a 4×4 matrix. Present all possible cases for the Jordan Canonical Form of $A$ systematically.

Since $A$ is a $4\times 4$ matrix, hence the characteristic polynomial $p(\lambda)$ is a degree 4 polynomial. By Fundamental Theorem of Algebra, there exist 4 linear factor for the characteristic polynomial corresponding to 4 eigenvalue over $\mathbb{C}$. 

**Case 1**: 4 distinct eigenvalue
For example, $p(\lambda)=(\lambda-x_{1})(\lambda-x_{2})(\lambda-x_{3})(\lambda-x_{4})$ where $x_{1},x_{2},x_{3},x_{4}\in \mathbb{C}$ are distinct.

Notice that $AM(x_{i})=1$ for $i=1,2,3,4$.  Hence, since 

$$
\begin{align}
1\leq GM(x_{i})\leq AM(x_{i}) \tag*{(1)}
\end{align}
$$

^430e6d

for each $\lambda=x_{i}$. Hence, it follow that $GM(x_{i})=1$ for $i=1,2,3,4$. 

Therefore, for each $x_i$, $\text{GM}(x_i) = 1$ means there is 1 Jordan block for $x_i$, and $\text{AM}(x_i) = 1$ means the generalized eigenspace $G(x_i) = \ker(A - x_i I)$ has dimension $1$, so that single Jordan block has size $1 \times 1$ . 

$$
\begin{align}
JCF(A)&=J_{1}(x_{1})\oplus J_{1}(x_{2})\oplus J_{1}(x_{3})\oplus J_{1}(x_{4}) \\
&= \begin{bmatrix}
x_{1} & 0 & 0 & 0 \\
0 & x_{2} & 0 & 0 \\
0 & 0 & x_{3} & 0 \\
0 & 0 & 0 & x_{4}
\end{bmatrix}
\end{align}
$$
Note that in this case $JCF(A)=\operatorname{diag}(x_{1},x_{2},x_{3},x_{4})$ implies that it can be diagonalized.

> [!remark]
> $AM(\lambda)=GM(\lambda)$ for each $\lambda$ implies that it can be diagonalize obviously, but since the question want us to present about Jordan Canonical Form, it is better to explicitly linking $\text{AM}(\lambda)$ to the sum of block sizes for $\lambda$, and $\text{GM}(\lambda)$ to the number of Jordan blocks for $\lambda$

**Case 2**: $3$ distinct eigenvalue
For example, $p(\lambda)=(\lambda-x_{1})^{2}(\lambda-x_{2})(\lambda-x_{3})$ where $x_{1},x_{2},x_{3}\in \mathbb{C}$ are distinct.

From the same argument from case 1, we have 
$$
AM(x_{i})=1=GM(x_{i})
$$
for $i=2,3$. Hence, there are 2 Jordan Blocks with size $1\times 1$ for each eigenvalue $x_{2}$ and $x_{3}$. 

For $x_{1}$, we know that $AM(x_{1})=2$ which means that the dimension of generalized eigenspace $\dim G(x_{1})=\dim\ker((A-x_{1}I)^{2})=2$. Hence the total size of the Jordan Blocks for $G(x_{1})$ is $2\times 2$. Note, for $GM(x_{1})$, there are 2 possibility:

**Case 2.1**: $GM(x_{1})=1$
In this case, there is only one Jordan Block, therefore that single Jordan Block is $2\times 2$. Hence,
$$
\begin{align}
JCF(A)&=J_{2}(x_{1})\oplus J_{1}(x_{2})\oplus J_{1}(x_{3}) \\
&= \begin{bmatrix}
x_{1} & 1 & 0 & 0 \\
0 & x_{1} & 0 & 0 \\
0 & 0 & x_{2} & 0 \\
0 & 0 & 0 & x_{3}
\end{bmatrix}
\end{align}
$$

**Case 2.2**: $GM(x_{1})=2$
In this case, there is 2 Jordan Block. Hence, each single Jordan Block is $1\times 1$. Hence,
$$
\begin{align}
JCF(A)&=J_{1}(x_{1})\oplus J_{1}(x_{1})\oplus J_{1}(x_{2})\oplus J_{1}(x_{3}) \\
&= \begin{bmatrix}
x_{1} & 0 & 0 & 0 \\
0 & x_{1} & 0 & 0 \\
0 & 0 & x_{2} & 0 \\
0 & 0 & 0 & x_{3}
\end{bmatrix}
\end{align}
$$

Note that, $JCF(A)=\operatorname{diag}(x_{1},x_{1},x_{2},x_{3})$ which is a diagonal matrix.

**Case 3**: 2 distinct eigenvalue

**Case 3.1**:  $p(\lambda)=(\lambda-x_{1})^{2}(\lambda-x_{2})^{2}$ where $x_{1},x_{2}\in \mathbb{C}$ are distinct.
Then, we know that 
$$
AM(x_{i})=2
$$
for $i=1,2$. Hence, dimension of generalized eigenspace $\dim G(x_{i})=\dim\ker((A-x_{i}I)^{2})=2$ for $i=1,2$. Hence the total size of Jordan Blocks for each $x_{1},x_{2}$ is $2\times 2$.
 
**Case 3.1.1**: $GM(x_{1})=2$ and $GM(x_{2})=2$
In this case, for each $x_{1},x_{2}$, we have 2 single $1\times 1$ Jordan Block. Hence,
$$
\begin{align}
JCF(A)&=J_{1}(x_{1})\oplus J_{1}(x_{1})\oplus J_{1}(x_{2})\oplus J_{1}(x_{2}) \\
&= \begin{bmatrix}
x_{1} & 0 & 0 & 0 \\
0 & x_{1} & 0 & 0 \\
0 & 0 & x_{2} & 0 \\
0 & 0 & 0 & x_{2}
\end{bmatrix}
\end{align}
$$
Note that $JCF(A)=\operatorname{diag}(x_{1},x_{1},x_{2},x_{2})$.

**Case 3.1.2**: WLOG, $GM(x_{1})=1$ and $GM(x_{2})=2$
In this case, there is single $2\times 2$ Jordan Block for $x_{1}$ and there are two $1\times 1$ Jordan Block for $x_{2}$. (By comparing $AM$ and $GM$) . Hence,

$$
\begin{align}
JCF(A)&=J_{2}(x_{1})\oplus J_{1}(x_{2})\oplus J_{1}(x_{2}) \\
&= \begin{bmatrix}
x_{1} & 1 & 0 & 0 \\
0 & x_{1} & 0 & 0 \\
0 & 0 & x_{2} & 0 \\
0 & 0 & 0 & x_{2}
\end{bmatrix}
\end{align}
$$

**Case 3.1.3**: $GM(x_{2})=1$ and $GM(x_{1})=1$
There is single $2\times 2$ Jordan Block for $x_{1}$ and single $2\times 2$ Jordan Block for $x_{2}$. Hence,

$$
\begin{align}
JCF(A)&=J_{2}(x_{1})\oplus J_{2}(x_{2}) \\
&= \begin{bmatrix}
x_{1} & 1 & 0 & 0 \\
0 & x_{1} & 0 & 0 \\
0 & 0 & x_{2} & 1 \\
0 & 0 & 0 & x_{2}
\end{bmatrix}
\end{align}
$$

**Case 3.2**:  WLOG, $p(\lambda)=(\lambda-x_{1})^{3}(\lambda-x_{2})^{1}$ where $x_{1},x_{2}\in \mathbb{C}$ are distinct.

Then $AM(x_{1})=3$ which means that dimension of generalized eigenspace $\dim G(x_{1})=\dim\ker((A-x_{1}I)^{3})=3$. hence the total sizes of Jordan Blocks is $3 \times 3$.

$AM(x_{2})=1\implies GM(x_{2})=1$. Hence, there is only single $1\times 1$ Jordan Block for $x_{2}$. There are some subcases depend on the value of $GM(x_{1})$:

**Case 3.2.1:** $GM(x_{1})=3$
Then, there are $3$ Jordan Blocks with size $1\times 1$. Hence,
$$
\begin{align}
JCF(A)&=J_{1}(x_{1})\oplus J_{1}(x_{1})\oplus J_{1}(x_{1})\oplus J_{1}(x_{2}) \\
&= \begin{bmatrix}
x_{1} & 0 & 0 & 0 \\
0 & x_{1} & 0 & 0 \\
0 & 0 & x_{1} & 0 \\
0 & 0 & 0 & x_{2}
\end{bmatrix}
\end{align}
$$
which is $\operatorname{diag}(x_{1},x_{1},x_{1},x_{2})$.

**Case 3.2.2:** $GM(x_{1})=2$
Then, there are $2$ Jordan Blocks for $x_{1}$.  Hence, for $x_{1}$ there are one $2\times 2$ block and one $1\times 1$ block. Hence,

$$
\begin{align}
JCF(A)&=J_{2}(x_{1})\oplus J_{1}(x_{1})\oplus J_{1}(x_{2}) \\
&= \begin{bmatrix}
x_{1} & 1 & 0 & 0 \\
0 & x_{1} & 0 & 0 \\
0 & 0 & x_{1} & 0 \\
0 & 0 & 0 & x_{2}
\end{bmatrix}
\end{align}
$$

**Case 3.2.3:** $GM(x_{1})=1$
Then, there is only single $3\times 3$ Jordan Block for $x_{1}$. Hence,
$$
\begin{align}
JCF(A)&=J_{3}(x_{1})\oplus J_{1}(x_{2}) \\
&= \begin{bmatrix}
x_{1} & 1 & 0 & 0 \\
0 & x_{1} & 1 & 0 \\
0 & 0 & x_{1} & 0 \\
0 & 0 & 0 & x_{2}
\end{bmatrix}
\end{align}
$$

**Case 4**: 1 eigenvalue with algebraic multiplicity 4

For example, $p(\lambda)=(\lambda-x_{1})^{4}$. Hence, $AM(x_{1})=4$. It follow that the dimension of generalized eigenspace $\dim G(x_{1})=\dim \ker((A-x_{1}I)^{4})=4$ implies that the total size of Jordan Blocks is $4\times 4$. There are 4 subcases depend on different value of $GM(x_{1})$:

**Case 4.1**: $GM(x_{1})=4$
Then, there are four $1\times 1$ Jordan Block for $x_{1}$. Hence,
$$
\begin{align}
JCF(A)&=J_{1}(x_{1})\oplus J_{1}(x_{1})\oplus J_{1}(x_{1})\oplus J_{1}(x_{1}) \\
&= \begin{bmatrix}
x_{1} & 0 & 0 & 0 \\
0 & x_{1} & 0 & 0 \\
0 & 0 & x_{1} & 0 \\
0 & 0 & 0 & x_{1}
\end{bmatrix}
\end{align}
$$

**Case 4.2**: $GM(x_{1})=3$
Then, there are three Jordan Block in this case. Since the total size of Jordan Blocks is $4\times 4$. It follow that up to permutation of the Jordan blocks, the size of each Jordan Block is $(2+1+1)$ , hence
$$
\begin{align}
JCF(A)&=J_{2}(x_{1})\oplus J_{1}(x_{1})\oplus J_{1}(x_{1}) \\
&= \begin{bmatrix}
x_{1} & 1 & 0 & 0 \\
0 & x_{1} & 0 & 0 \\
0 & 0 & x_{1} & 0 \\
0 & 0 & 0 & x_{1}
\end{bmatrix}
\end{align}
$$

**Case 4.3**: $GM(x_{1})=2$
Then, there are 2 Jordan Blocks in this case. Hence there are 2 possible subcase depend on the $\dim \ker((A-x_{1}I)^{2})$:

**Case 4.3.1**: $\dim \ker((A-x_{1}I)^{2})=3$:
Hence the number of Jordan Block with size at least $2\times 2$ is $\dim \ker((A-x_{1}I)^{2})-\dim \ker(A-x_{1}I)=3-2=1$. Hence, the only one possible $JCF(A)$ which is $(3+1)$:
$$
\begin{align}
JCF(A)&=J_{3}(x_{1})\oplus J_{1}(x_{1}) \\
&= \begin{bmatrix}
x_{1} & 1 & 0 & 0 \\
0 & x_{1} & 1 & 0 \\
0 & 0 & x_{1} & 0 \\
0 & 0 & 0 & x_{1}
\end{bmatrix}
\end{align}
$$

**Case 4.3.2**: $\dim \ker((A-x_{1}I)^{2})=4$:
Hence the number of Jordan Block with size at least $2\times 2$ is $\dim \ker((A-x_{1}I)^{2})-\dim \ker(A-x_{1}I)=4-2=2$. Hence, the only possible $JCF(A)$ is $(2+2)$:

$$
\begin{align}
JCF(A)&=J_{2}(x_{1})\oplus J_{2}(x_{1}) \\
&= \begin{bmatrix}
x_{1} & 1 & 0 & 0 \\
0 & x_{1} & 0 & 0 \\
0 & 0 & x_{1} & 1 \\
0 & 0 & 0 & x_{1}
\end{bmatrix}
\end{align}
$$

**Case 4.4**: $GM(x_{1})=1$ 
There is only single $4\times 4$ Jordan Block, hence
$$
\begin{align}
JCF(A)&=J_{4}(x_{1}) \\
&= \begin{bmatrix}
x_{1} & 1 & 0 & 0 \\
0 & x_{1} & 1 & 0 \\
0 & 0 & x_{1} & 1 \\
0 & 0 & 0 & x_{1}
\end{bmatrix}
\end{align}
$$


> [!remark]
> The Jordan Canonical Form of $A$ is unique **up to permutation** of the Jordan blocks. Hence the different order of Jordan Blocks in the same Jordan Matrix is considered in a same similarity class


```mermaid
flowchart LR
    Root["<b>4×4 Matrix A over ℂ</b><br/>Characteristic Polynomial p(λ) of degree 4"]

    Root --> C1["<b>Case 1: 4 distinct eigenvalues</b><br/>AM = (1, 1, 1, 1)"]
    Root --> C2["<b>Case 2: 3 distinct eigenvalues</b><br/>AM = (2, 1, 1)"]

    C1 --> C1_1["GM = (1, 1, 1, 1)<br/><b>Blocks: (1), (1), (1), (1)</b>"]

    C2 --> C2_1["Case 2.1: GM(x₁) = 2<br/><b>Blocks: (1,1), (1), (1)</b>"]
    C2 --> C2_2["Case 2.2: GM(x₁) = 1<br/><b>Blocks: (2), (1), (1)</b>"]
```

```mermaid
flowchart LR
    C3["<b>Case 3: 2 distinct eigenvalues</b>"]

    C3 --> C3A["<b>Case 3.1: AM = (2, 2)</b><br/>p(λ) = (λ - x₁)²(λ - x₂)²"]
    C3 --> C3B["<b>Case 3.2: AM = (3, 1)</b><br/>p(λ) = (λ - x₁)³(λ - x₂)"]

    C3A --> C3A_1["Case 3.1.1: GM = (2, 2)<br/><b>Blocks: (1,1), (1,1)</b>"]
    C3A --> C3A_2["Case 3.1.2: GM = (1, 2)<br/><b>Blocks: (2), (1,1)</b>"]
    C3A --> C3A_3["Case 3.1.3: GM = (1, 1)<br/><b>Blocks: (2), (2)</b>"]

    C3B --> C3B_1["Case 3.2.1: GM(x₁) = 3<br/><b>Blocks: (1,1,1), (1)</b>"]
    C3B --> C3B_2["Case 3.2.2: GM(x₁) = 2<br/><b>Blocks: (2,1), (1)</b>"]
    C3B --> C3B_3["Case 3.2.3: GM(x₁) = 1<br/><b>Blocks: (3), (1)</b>"]
```

```mermaid
flowchart LR
    C4["<b>Case 4: 1 distinct eigenvalue</b><br/>AM = (4)"]

    C4 --> C4_1["Case 4.1: GM(x₁) = 4<br/><b>Blocks: (1,1,1,1)</b>"]
    C4 --> C4_2["Case 4.2: GM(x₁) = 3<br/><b>Blocks: (2,1,1)</b>"]
    C4 --> C4_3["Case 4.3: GM(x₁) = 2"]
    C4 --> C4_4["Case 4.4: GM(x₁) = 1<br/><b>Blocks: (4)</b>"]

    C4_3 --> C4_3_1["Case 4.3.1: dim ker(N²) = 3<br/><b>Blocks: (3,1)</b>"]
    C4_3 --> C4_3_2["Case 4.3.2: dim ker(N²) = 4<br/><b>Blocks: (2,2)</b>"]
```


---

## PART B

1. Determine all possible Jordan Canonical Forms of $A$ if the characteristic polynomial is given by $(2-\lambda)^{2}(3-\lambda)^{1}$.


Given $p(\lambda)=(2-\lambda)^{2}(3-\lambda)^{1}$. Hence, $AM(2)=2$ and $AM(3)=1$. 

Note that $AM(3)=1$ implies that $GM(3)=1$ from [[MSS 212 Assignment 3 Group 8#^430e6d|(1)]] . Hence the dimension of generalized eigenspace $\dim G(3)=\dim \ker(A-3I)=1$ which means that the sum of the sizes of Jordans Blocks is $1\times 1$, and $GM(3)$ implies that there is only one Jordan Block. Hence, there is single $1\times 1$ Jordan Block for $\lambda=3$. 

For $\lambda=2$, $AM(2)=2$ implies that  the dimension of generalized eigenspace is $\dim G(2)=\dim \ker((A-2I)^{2})=2$ which means that the sum of the sizes of Jordans Blocks is $2\times 2$.  .Note that we have 2 subcases based on the value of $GM(2)$

**Case 1:** $GM(2)=1$
Then there is single $2\times 2$ Jordan Block for $\lambda=2$.  Hence,
$$
\begin{align}
JCF(A)&=J_{2}(2)\oplus J_{1}(3) \\
&= \begin{bmatrix}
2 & 1 & 0 \\
0 & 2 & 0 \\
0 & 0 & 3
\end{bmatrix}
\end{align}
$$
**Case 2:** $GM(2)=2$
Then there are two $1\times 1$ Jordan Block for $\lambda=2$ . Hence,
$$
\begin{align}
JCF(A)&=J_{1}(2)\oplus J_{1}(2)\oplus J_{1}(3) \\
&= \begin{bmatrix}
2 & 0 & 0 \\
0 & 2 & 0 \\
0 & 0 & 3
\end{bmatrix}
\end{align}
$$

---

2. Determine the Jordan Canonical Form of A if the characteristic polynomial of A is given by 
$$
(1-\lambda)^{3}(2-\lambda)^{3}
$$

with $\dim(\ker(A-I))=2$ and $\dim(\ker(A-2I))=1$.

Note that for $\lambda=1$, we have $AM(1)=3$ and $GM(1)=\dim(\ker(A-I))=2$. Hence, the sum of the size of Jordan Blocks for $\lambda=1$ is $3\times 3$ and the number of Jordan Blocks is 2. Hence, the only possibility is $J_{2}(1)\oplus J_{1}(1)$

For $\lambda=2$, we have $AM(2)=3$ and $GM(2)=\dim(\ker(A-2I))=1$. Hence, the sum of the size of Jordan Blocks for $\lambda=2$ is $3\times 3$ and the number of Jordan Blocks is 1. Hence, there is single $3\times 3$ Jordan Block for $\lambda=2$. Hence,

$$
\begin{align}
JCF(A)&=J_{2}(1)\oplus J_{1}(1)\oplus J_{3}(2) \\
&= \begin{bmatrix}
1 & 1 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0  & 0\\
0 & 0 & 1 & 0 & 0  & 0\\
0 & 0 & 0 & 2 & 1  & 0\\
0 & 0 & 0 & 0 & 2 & 1 \\
0 & 0 & 0 & 0 & 0 & 2
\end{bmatrix}
\end{align}
$$



