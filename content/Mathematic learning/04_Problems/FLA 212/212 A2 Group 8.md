---
author:
  - CONNIE CHEN WAN TING
  - LIM YEE HONG
  - NUR AISYAH BINTI TAJUDIN
  - SEE CHUN WEI
---

1. Consider the matrices 

$$
A = \left( \begin{array}{c c} 2 & 1 \\ 0 & 2 \end{array} \right), \qquad B = \left( \begin{array}{c c} 2 & 0 \\ 0 & 2 \end{array} \right).
$$

A student claims that A and B are similar because they have the same characteristic polynomial. 

(a) Determine the characteristic polynomial of each matrix. 

Characteristic equation of $A$:
$$
\begin{align}
\det(A-\lambda I)&=0 
\end{align}
$$
Note that
$$
\begin{align}
A-\lambda I&= \begin{bmatrix}
2 & 1 \\
0 & 2 
\end{bmatrix}- \begin{bmatrix}
\lambda & 0 \\
0 & \lambda
\end{bmatrix} \\
&= \begin{bmatrix}
2-\lambda & 1 \\
0 & 2-\lambda
\end{bmatrix}
\end{align}
$$

Since $(A-\lambda I) \in M_{2\times 2}$ , hence by theorem
$$
\begin{align}
\det(A-\lambda I)&= (2-\lambda)(2-\lambda)- 1(0) \\
&=(2-\lambda)^{2}
\end{align}
$$

Hence, the characteristic polynomial of $A$ is
$$
\begin{align}
\det(A-\lambda I)=p_{1}(\lambda)= (2-\lambda)^{2}
\end{align}
$$

Characteristic equation of $B$:
$$
\det(B-\lambda I)=0
$$
Note that
$$
\begin{align}
B-\lambda I&= \begin{bmatrix}
2 & 0 \\
0 & 2
\end{bmatrix}- \begin{bmatrix}
\lambda & 0 \\
0 & \lambda
\end{bmatrix} \\
&= \begin{bmatrix}
2-\lambda & 0 \\
0 & 2-\lambda
\end{bmatrix}
\end{align}
$$
Since $(B-\lambda I)\in M_{2\times 2}$, it follow that by theorem
$$
\begin{align}
\det(B-\lambda I)&=(2-\lambda)(2-\lambda)-0 \\
&=(2-\lambda)^{2}
\end{align}
$$

Hence,  the characteristic polynomial of $B$ is
$$
\det(B-\lambda I)=p_{2}(\lambda)=(2-\lambda)^{2}
$$

---


(b) Determine the geometric multiplicity of the eigenvalue of each matrix. 

From (a), we know that 2 is the eigenvalue for 2 matrix $A$ and $B$.  

By definition geometric multiplicity is the dimension of the eigenspace which is the solution of the homogeneous equation below
$$
\begin{align}
(A-\lambda I)x=0
\end{align}
$$
and
$$
(B-\lambda I)x=0
$$
respectively where $x=\begin{pmatrix}x_{1} \\  x_{2}\end{pmatrix}$

Matrix $A$:
Solving $(A-\lambda I)x=0$ for $\lambda=2$:

$$
\begin{align}
A-\lambda I&= A-2I \\
&=\begin{bmatrix}
0 & 1 \\
0 & 0
\end{bmatrix} \\
&\xrightarrow[]{R^{1}_{2}}\begin{bmatrix}
0 & 0 \\
0 & 1
\end{bmatrix}
\end{align}
$$

Note that $x_{1}$ is free variable and $x_{2}=0$ hence the general solution is
$$
\begin{align}
x&= x_{1} \begin{pmatrix}
1 \\
0
\end{pmatrix} \qquad \text{for all }x_{1}\in \mathbb{R} \\
&=\operatorname{span}\left\{  \begin{pmatrix}
1 \\
0
\end{pmatrix}  \right\}
\end{align}
$$

Note that eigenspace for $\lambda=2$ is spanned by $\begin{pmatrix}1 \\  0 \end{pmatrix}$, hence its dimension is $1$ and thus geometric multiplicity for $\lambda=2$ is 1.

Matrix B:
Solving $(B-\lambda I)x=0$ for $\lambda=2$:

$$
\begin{align}
B-\lambda I&= B-2I \\
&=\begin{bmatrix}
0 & 0 \\
0 & 0
\end{bmatrix} 
\end{align}
$$
Note that $x_{1}$ and $x_{2}$ are free variable, hence the general solution is
$$
\begin{align}
x &= x_{1} \begin{pmatrix}
1 \\
0
\end{pmatrix}+x_{2} \begin{pmatrix}
0 \\
1
\end{pmatrix} \qquad \text{for all }x_{1},x_{2}\in \mathbb{R}\\
&=\operatorname{span}\left\{  \begin{pmatrix}
1 \\
0
\end{pmatrix} ,\begin{pmatrix}
0 \\
1
\end{pmatrix} \right\}
\end{align}
$$
Note that eigenspace for $\lambda=2$ is spanned by 2 linearly independent vector, hence its dimension is $2$ and thus geometric multiplicity for $\lambda=2$ is 2.

---

(c) Evaluate the student’s claim. Justify your answer using the necessary conditions for matrix similarity. 

> [!theorem]
> If $n\times n$ matrices $A$ and $B$ are similar, then they have the same characteristic polynomial and hence the same eigenvalues (with the same multiplicities).

Since the geometric multiplicity of $\lambda=2$ for matrix $A$ and $B$ are not same, it follow that $A$ is not similar to $B$. The characteristic polynomial alone is not sufficient to establish the similarity. Hence, the student claim is incorrect.  

---


2. Let $V = \mathbb { C } ^ { 2 }$ be a vector space over $\mathbb { C }$ and let $T : V \to V$ be a linear transformation defined by 

$$
T (z _ {1}, z _ {2}) = (2 z _ {1} + i z _ {2}, i z _ {1} + 2 z _ {2}).
$$

Consider the standard ordered basis 

$$
E = \{(1, 0), (0, 1) \}
$$

and the ordered basis 

$$
B = \{(1, i), (1, - i) \}.
$$

(a) Determine the matrix representation $[ T ] _ { E }$ relative to the standard ordered basis $E .$ 

By theorem, 
$$
[T]_{E}= \begin{bmatrix}
[T(e_{1})]_{E} & [T(e_{2})]_{E}
\end{bmatrix}
$$
where $E=\{ e_{1},e_{2} \}$.

Proof:
For any $v=(z_{1},z_{2})\in \mathbb{C}^{2}$, we have
$$
\begin{align}
v&=z_{1}e_{1}+z_{2}e_{2} \\
T(v)&=T(z_{1}e_{1}+z_{2}e_{2}) \\
&=z_{1}T(e_{1})+z_{2}T(e_{2}) \\
[T(v)]_{E}&= z_{1}[T(e_{1})]_{E}+z_{2} [T(e_{2})]_{E} \\
&= \begin{bmatrix}
[T(e_{1})]_{E} & [T(e_{2})]_{E}
\end{bmatrix} \begin{bmatrix}
z_{1} \\
z_{2}
\end{bmatrix}
\end{align}
$$
. Hence it follow that

$$
[T]_{E}= \begin{bmatrix}
[T(e_{1})]_{E} & [T(e_{2})]_{E}
\end{bmatrix}
$$
where
$$
[T(x)]_{E}=[T]_{E}[x]_{E}
$$

Since $E$ is the standard basis for $\mathbb{C}^{2}$ over $\mathbb{C}$, it follow that 
$$
\begin{align}
[T(e_{1})]_{E}=T(e_{1}) \quad  \text{and}\quad  [T(e_{2})]_{E}=T(e_{2})
\end{align}
$$
Hence,
$$
[T]_{E}= \begin{bmatrix}
T(e_{1}) & T(e_{2})
\end{bmatrix}
$$
%%
> [!remark]
> The change of coordinate matrix from basis $E$ to basis $E$  is
> $$
> \begin{align}
> P_{E\leftarrow E}&= \begin{bmatrix}
> [e_{1}]_{E} & [e_{2}]_{E}
> \end{bmatrix} \\
> &= \begin{bmatrix}
> e_{1} & e_{2} 
> \end{bmatrix} \tag*{(1)}
> \end{align}
> $$
> (1) is justified by the fact that $e_{1}=1e_{1}+0e_{2}$ and $e_{2}=0e_{1}+1e_{2}$. Hence,
> $$
> P_{E\leftarrow E}=I_{2\times 2}
> $$
> It is an identity mapping, in fact argument above is true for any 2 identical bases.
%%

Find $T(e_{1})$:
$$
\begin{align}
T(e_{1})&=T(1,0) \\
&=\begin{bmatrix}
2 \\
i
\end{bmatrix}
\end{align}
$$
Find $T(e_{2})$:
$$
\begin{align}
T(e_{2})&= T(0,1) \\
&= \begin{bmatrix}
i \\
2
\end{bmatrix}
\end{align}
$$

Therefore,
$$
[T]_{E}= \begin{bmatrix}
2 & i \\
i & 2
\end{bmatrix}
$$

---

(b) Determine the matrix representation $[ T ] _ { B }$ relative to the ordered basis B. Hence, verify the relationship between $[ T ] _ { E }$ and $[ T ] _ { B }$ using the change of basis formula. 

By theorem, 
$$
\begin{align}
[T]_{B}= \begin{bmatrix}
[T(b_{1})]_{B} & [T(b_{2})]_{B}
\end{bmatrix}
\end{align}
$$
where $B=\{ b_{1},b_{2} \}$

Find $T(b_{1})$:
$$
\begin{align}
T(b_{1})&=T(1,i) \\
&=\begin{bmatrix}
2+i(i) \\
i+2i
\end{bmatrix} \\
&=\begin{bmatrix}
1 \\
3i
\end{bmatrix}
\end{align}
$$
Find $T(b_{2})$:
$$
\begin{align}
T(b_{2})&= T(1,-i) \\
&=\begin{bmatrix}
2-i(i) \\
i-2i
\end{bmatrix} \\
&=\begin{bmatrix}
3 \\
-i
\end{bmatrix}
\end{align}
$$

Note that the change of coordinate matrix $P_{B\leftarrow E}$ is 
$$
\begin{align}
P_{B\leftarrow E}&= (P_{E\leftarrow B})^{-1} \\
&= \begin{bmatrix}
[b_{1}]_{E} & [b_{2}]_{E}
\end{bmatrix}^{-1} \\
&= \begin{bmatrix}
b_{1} & b_{2}
\end{bmatrix}^{-1} \\
&= \begin{bmatrix}
1 & 1 \\
i & -i
\end{bmatrix}^{-1} \\
&= \frac{1}{-i-i} \begin{bmatrix}
-i & -1 \\
-i & 1
\end{bmatrix} \\
&= \begin{bmatrix}
\frac{1}{2} & \frac{1}{2i} \\
\frac{1}{2} & -\frac{1}{2i}
\end{bmatrix}
\end{align}
$$

Find $[T(b_{1})]_{B}$:
$$
\begin{align}
[T(b_{1})]_{B}&= P_{B\leftarrow E} T(b_{1}) \\
&= \begin{bmatrix}
\frac{1}{2} & \frac{1}{2i} \\
\frac{1}{2} & -\frac{1}{2i}
\end{bmatrix} \begin{bmatrix}
1 \\
3i
\end{bmatrix} \\
&= 1 \begin{bmatrix}
\frac{1}{2} \\
\frac{1}{2}
\end{bmatrix}+3i \begin{bmatrix}
\frac{1}{2i} \\
-\frac{1}{2i}
\end{bmatrix} \\
&= \begin{bmatrix}
\frac{1}{2} \\
\frac{1}{2}
\end{bmatrix}+ \begin{bmatrix}
\frac{3}{2} \\
-\frac{3}{2}
\end{bmatrix} \\
&= \begin{bmatrix}
2 \\
-1
\end{bmatrix}
\end{align}
$$

Find $[T(b_{2})]_{B}$:
$$
\begin{align}
[T(b_{2})]_{B}&= P_{B\leftarrow E} T(b_{2}) \\
&= \begin{bmatrix}
\frac{1}{2} & \frac{1}{2i} \\
\frac{1}{2} & -\frac{1}{2i}
\end{bmatrix} \begin{bmatrix}
3 \\
-i
\end{bmatrix} \\
&=3\begin{bmatrix}
\frac{1}{2} \\
\frac{1}{2}
\end{bmatrix}+ (-i)\begin{bmatrix}
\frac{1}{2i} \\
-\frac{1}{2i}
\end{bmatrix} \\
&=\begin{bmatrix}
\frac{3}{2} \\
\frac{3}{2} 
\end{bmatrix}+ \begin{bmatrix}
-\frac{1}{2} \\
\frac{1}{2}
\end{bmatrix} \\
&= \begin{bmatrix}
1 \\
2
\end{bmatrix}
\end{align}
$$
Hence,
$$
[T]_{B}= \begin{bmatrix}
2 & 1 \\
-1 & 2
\end{bmatrix}
$$

Verify  the relationship between $[ T ] _ { E }$ and $[ T ] _ { B }$:
Note that
$$
\begin{align}
[T]_{E}&= P_{E\leftarrow B}[T]_{B}P_{B\leftarrow E} \\
&= \begin{bmatrix}
1 & 1 \\
i & -i
\end{bmatrix} \begin{bmatrix}
2 & 1 \\
-1 & 2
\end{bmatrix} \begin{bmatrix}
\frac{1}{2} & \frac{1}{2i} \\
\frac{1}{2} & -\frac{1}{2i} 
\end{bmatrix} \\
&= \begin{bmatrix}
1 & 3 \\
3i & -i
\end{bmatrix} \begin{bmatrix}
\frac{1}{2} & \frac{1}{2i} \\
\frac{1}{2} & -\frac{1}{2i}
\end{bmatrix} \\
&= \begin{bmatrix}
2 & -\frac{1}{i} \\
i & 2
\end{bmatrix} 
\end{align}
$$
Note that $-\frac{1}{i}=- \frac{i}{i(i)}=i$. Hence,
$$
[T]_{E}= \begin{bmatrix}
2 & i \\
i & 2
\end{bmatrix}
$$

---

(c) A student claims that $[ T ] _ { E }$ is diagonalizable over $\mathbb { C }$ because its characteristic polynomial has two distinct roots. Evaluate this claim and explain the relationship between the diagonal matrix representation and the choice of basis B. 

Characteristic equation of $[T]_{E}$:
$$
\begin{align}
\det([T]_{E}-\lambda I)&=0 \\
\begin{vmatrix}
2-\lambda & i \\
i & 2-\lambda
\end{vmatrix}&=0 \\
(2-\lambda)(2-\lambda)-i(i)&=0 \\
(2-\lambda)^{2}+1&=0 \\
2-\lambda&=\pm i \\
\lambda&=2 \mp i
\end{align}
$$
Hence $\lambda=2+i$ or $\lambda=2-i$.

Since $[T]_{E}$ have 2 distinct eigenvalue over field $\mathbb{C}$, it follow that $[T]_{E}$ is diagonalizable over $\mathbb{C}$.

Find the eigenvector for $\lambda=2+i$:
We need to find the solution set of 
$$
\begin{align}
([T]_{E}-\lambda I)x&=0 \qquad \text{where } x\in \mathbb{C}^{2} 
\end{align}
$$

Row reduce the matrix $([T]_{E}-(2+i)I)$:

$$
\begin{align}
[T]_{E}-(2+i)I =& \begin{bmatrix}
2-(2+i) & i \\
i & 2-(2+i)
\end{bmatrix} \\
=& \begin{bmatrix}
-i & i \\
i & -i
\end{bmatrix} \\
\xrightarrow[]{R_{1}(i)} &\begin{bmatrix}
1 & -1 \\
i & -i
\end{bmatrix} \\
\xrightarrow[]{R^{1}_{2}(-i)} &\begin{bmatrix}
1 & -1 \\
0 & 0
\end{bmatrix}
\end{align}
$$

Note that $x_{2}$ is free variable. Hence, the general solution for the system is
$$
\begin{align}
x&= x_{2}\begin{bmatrix}
1 \\
1
\end{bmatrix} \qquad x_{2}\in \mathbb{C} \\
&= \operatorname{span}\left\{  \begin{bmatrix}
1 \\
1
\end{bmatrix}  \right\}
\end{align}
$$
Hence one of the eigenvector for $\lambda_{1}=2+i$ is $v_{1} = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$.

Find the eigenvector for $\lambda=2-i$:

Row reduce the matrix $([T]_{E}-(2-i)I)$:

$$
\begin{align}
[T]_{E}-(2-i)I =&\begin{bmatrix}
2-(2-i) & i \\
i & 2-(2-i)
\end{bmatrix} \\
=& \begin{bmatrix}
i & i \\
i & i
\end{bmatrix} \\
\xrightarrow[]{R_{1}(-i)}& \begin{bmatrix}
1 & 1 \\
i & i
\end{bmatrix} \\
\xrightarrow[]{R^{1}_{2}(-i)}&\begin{bmatrix}
1 & 1 \\
0 & 0
\end{bmatrix}
\end{align}
$$

Note that $x_{2}$ is free variable ($x_{1} + x_{2} = 0 \implies x_{1} = -x_{2}$). Hence, the general solution for the system is
$$
\begin{align}
x&= x_{2}\begin{bmatrix}
-1 \\
1
\end{bmatrix} \qquad x_{2}\in \mathbb{C} \\
&= \operatorname{span}\left\{  \begin{bmatrix}
-1 \\
1
\end{bmatrix}  \right\}
\end{align}
$$
Hence one of the eigenvector for $\lambda_{2}=2-i$ is $v_{2} = \begin{bmatrix} 1 \\ -1 \end{bmatrix}$.


**Relationship with basis $B$:** 
A matrix representation is diagonal if and only if the chosen basis consists of eigenvectors. The given basis $B = \left\{ \begin{bmatrix} 1 \\ i \end{bmatrix}, \begin{bmatrix} 1 \\ -i \end{bmatrix} \right\}$ is not formed by eigenvectors, which is why $[T]_B = \begin{bmatrix} 2 & 1 \\ -1 & 2 \end{bmatrix}$ is not diagonal. To obtain the diagonal matrix representation $D = \begin{bmatrix} 2+i & 0 \\ 0 & 2-i \end{bmatrix}$, one must choose the basis that consists of linearly independent eigenvector for example $B' = \{v_1, v_2\} = \left\{ \begin{bmatrix} 1 \\ 1 \end{bmatrix}, \begin{bmatrix} 1 \\ -1 \end{bmatrix} \right\}$.

---

(d) A student claims that every linear transformation on a finite-dimensional complex vector space is diagonalizable because every characteristic polynomial splits over $\mathbb{C}$. Evaluate this claim. Justify your answer using an appropriate counterexample. 

> [!theorem] Theorem 24
> A linear transformation $T:V\to V$ on a finite-dimensional space is diagonalizable iff the algebraic multiplicity of every $\lambda$ is equal to the geometric multiplicity of the same $\lambda$. 

It is true that By Fundamental Theorem of Algebra, the characteristic polynomial of any linear operator on a $n$dimensional complex vector space can split into $n$ linear factor over $\mathbb{C}$. There are 2 possibility:

1) All linear factor are distinct
- In this case, $T$ have $n$ linearly independent eigenvector, hence $T$ is diagonalizable.

2) The exist identical linear factor
- In this case, we need to check iff  the algebraic multiplicity of every $\lambda$ is equal to the geometric multiplicity of the same $\lambda$

Hence, we may construct a counterexample that with repeated $\lambda$ and $\dim(\ker(T-\lambda I))\leq$ algebraic multiplicity for the $\lambda$.

Let $T$ be a linear operator such that $T:V\to V$ where $V=\mathbb{\mathbb{C}}^{2}$. Suppose $T$ is diagonalizable with repeated $\lambda$ and let $A$ be the standard matrix of $T$. Hence, by theorem $A$ is diagonalizable and thus there exist a diagonal matrix $D$ such that
$$
D= \begin{bmatrix}
\lambda & 0 \\
0 & \lambda
\end{bmatrix}=\lambda I
$$
Hence,
$$
\begin{align}
A&=PDP^{-1} \\
&=P(\lambda I)P^{-1} \\
&=\lambda(PP^{-1}) \\
&= \lambda I \\
&= \begin{bmatrix}
\lambda & 0 \\
0 & \lambda
\end{bmatrix}=D
\end{align}
$$

Hence, we can construct a counter example by replacing $0$ with any non-zero constant and chose any $\lambda \in \mathbb{C}$.

For example, let $T$ be a linear operator on $V$ such that $T\left( \begin{bmatrix}a \\  b\end{bmatrix} \right)=\begin{bmatrix}a+b \\  b\end{bmatrix}$ for any $\begin{bmatrix}a \\  b \end{bmatrix}\in \mathbb{C}^{2}$. 

Hence, it can be shown that the standard matrix of $T$ is
$$
\begin{align}
A=\begin{bmatrix}
1 & 1 \\
0 & 1
\end{bmatrix} 
\end{align}
$$
Characteristic polynomial:
$$
\begin{align}
p(\lambda)&=\det (A-\lambda I) \\
&=\begin{vmatrix}
1-\lambda & 1 \\
0 & 1-\lambda
\end{vmatrix} \\
&=(1-\lambda)(1-\lambda)-0 \\
&= (1-\lambda)^{2}
\end{align}
$$
Hence $\lambda=1$ is the eigenvalue with algebraic multiplicity 2.

Check eigenspace $\ker(A-\lambda I)$ when $\lambda=1$:

$$
\begin{align}
A-\lambda I=& A-I \\
=& \begin{bmatrix}
0 & 1 \\
0 & 0
\end{bmatrix} \\
\xrightarrow[]{R^{1}_{2}}& \begin{bmatrix}
0 & 0 \\
0 & 1
\end{bmatrix}
\end{align}
$$

.The general solution for $(A-\lambda I)x=0$ is
$$
x= \operatorname{span}\left\{  \begin{bmatrix}
0 \\
1
\end{bmatrix}  \right\}
$$

Hence, the $\dim(\ker(A-\lambda I))=1$ which does not equal to algebraic multiplicity for $\lambda=1$ .

By theorem 24, $A$ is not diagonalizable and thus $T$ is not diagonalizable. 

---

3. Let $V = \mathbb { C } ^ { 2 }$ and $W = \mathbb { C } ^ { 2 }$ , both regarded as vector spaces over $\mathbb { R } .$ 

Let $S = \{ ( 1 , 0 ) , ( i , 0 ) , ( 0 , 1 ) , ( 0 , i ) \}$ , which is an ordered basis of $V$ over $\mathbb { R }$ and define a mapping $T : V \to W$ by 

$$
\begin{array}{l} T (1, 0) = (1, i), \\ T (i, 0) = (i, - 1), \\ T (0, 1) = (1, 1), \\ T (0, i) = (i, 2 i). \end{array}
$$

Let $T : V \to W$ be the linear extension over $\mathbb { R }$ . 

(a) Determine the explicit form of $T ( z _ { 1 } , z _ { 2 } )$ , where $z _ { 1 } , z _ { 2 } \in \mathbb { C }$ 

For any $z_{1},z_{2}\in \mathbb{C}^{2}$ such that $z_{1}=a+bi$ and $z_{2}=c+di$ where $a,b,c,d\in \mathbb{R}$, we have

$$
\begin{align}
(z_{1},z_{2})&= (a+bi,c+di) \\
&= a(1,0)+b(i,0)+c(0,1)+d(0,i) \\
T(z_{1},z_{2})&= aT(1,0)+bT(i,0)+cT(0,1)+dT(0,i) \\
&=a(1,i)+b(i,-1)+c(1,1)+d(i,2i) \\
&= (a+bi+c+di, ai-b+c+2di) \\ 
&=((a+c)+(b+d)i, (c-b)+(a+2d)i)
\end{align}
$$

---

(b) Determine whether $T$ is an isomorphism over $\mathbb{R}$. Justify your answer by considering the matrix representation of $T$ with respect to the standard real bases of $V$ and $W$ 

Note that the standard real basis of $V$ and $W$ are
$$
\begin{align}
S &=\{ s_{1},s_{2},s_{3},s_{4} \} \\
&=\{ ( 1 , 0 ) , ( i , 0 ) , ( 0 , 1 ) , ( 0 , i ) \}
\end{align}
$$

Hence, the matrix representation of $T$ with respect to the standard real basis $S$ is 
$$
[T]_S = \begin{bmatrix}
[T(s_1)]_S & [T(s_2)]_S & [T(s_3)]_S & [T(s_4)]_S
\end{bmatrix}
$$

Note that 
- $T(s_1) = (1, i) = 1s_1 + 0s_2 + 0s_3 + 1s_4 \implies [T(s_1)]_S = \begin{bmatrix} 1 \\ 0 \\ 0 \\ 1 \end{bmatrix}$
- $T(s_2) = (i, -1) = 0s_1 + 1s_2 - 1s_3 + 0s_4 \implies [T(s_2)]_S = \begin{bmatrix} 0 \\ 1 \\ -1 \\ 0 \end{bmatrix}$
- $T(s_3) = (1, 1) = 1s_1 + 0s_2 + 1s_3 + 0s_4 \implies [T(s_3)]_S = \begin{bmatrix} 1 \\ 0 \\ 1 \\ 0 \end{bmatrix}$
- $T(s_4) = (i, 2i) = 0s_1 + 1s_2 + 0s_3 + 2s_4 \implies [T(s_4)]_S = \begin{bmatrix} 0 \\ 1 \\ 0 \\ 2 \end{bmatrix}$

Therefore:
$$
[T]_S = \begin{bmatrix}
1 & 0 & 1 & 0 \\
0 & 1 & 0 & 1 \\
0 & -1 & 1 & 0 \\
1 & 0 & 0 & 2
\end{bmatrix}
$$

To determine whether $T$ is an isomorphism over $\mathbb{R}$, we evaluate $\det([T]_S)$ by cofactor expansion along the first column:
$$
\begin{align}
\det([T]_S) &= \begin{vmatrix}
1 & 0 & 1 & 0 \\
0 & 1 & 0 & 1 \\
0 & -1 & 1 & 0 \\
1 & 0 & 0 & 2
\end{vmatrix} \\
&= 1 \begin{vmatrix} 1 & 0 & 1 \\ -1 & 1 & 0 \\ 0 & 0 & 2 \end{vmatrix} - 1 \begin{vmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ -1 & 1 & 0 \end{vmatrix} \\
&= 1(2) - 1(-1)  \\
&= 2 + 1 = 3 \\
& \neq 0
\end{align}
$$

Since $\det([T]_S) = 3 \neq 0$, $[T]_S$ is invertible. By Corollary 3, $T$ is an isomorphism over $\mathbb{R}$.
![[Matrix representation of linear transformation#^232250]]

---

(c) A student argues that since $V = W = \mathbb { C } ^ { 2 }$ , the mapping $T$ must be an isomorphism over $\mathbb { C }$ . Evaluate this argument. 

> [!theorem] Theorem 16
> Suppose $V$ and $W$ are finite dimensional vector spaces. If $\dim V=\dim W$ then $V$ and $W$ are isomorphic.

$V$ and $W$ are isomorphic implies that there exists a isomorphism $T_{1}:V\to W$. But not all mapping from $V$ to $W$ must be isomorphism.

A mapping $T$ form $V$ to $W$ is isomorphism iff
1) $T$ is linear transformation
2) $T$ is bijective

As a counterexample, consider the mapping $T : \mathbb{C}^2 \to \mathbb{C}^2$ defined by
$$T(z_1, z_2) = \bigl(z_1 + z_2,\; \operatorname{Re}(z_2) + 2i\operatorname{Im}(z_2)\bigr).$$

Consider $v = (0, 1) \in \mathbb{C}^2$:
- $T(iv) = T\bigl(i(0, 1)\bigr) = T(0, i) = (i, 2i)$
- $iT(v) = iT(0, 1) = i(1, 1) = (i, i)$

Since $(i, 2i) \neq (i, i)$, we have $T(iv) \neq iT(v)$. Therefore, $T$ is not linear over $\mathbb{C}$, and hence $T$ is not an isomorphism over $\mathbb{C}$. Thus, the student's argument is incorrect.