
1. Let $B = \{ u _ { 1 } = ( 1 , 1 ) , u _ { 2 } = ( 1 , 2 ) \}$ of $\mathbb { R } ^ { 2 }$ and the linear maps S and $T$ defined by $S ( x , y ) = ( x + 2 y , 4 x ) { \mathrm { ~ a n d ~ } } T ( x , y ) = ( y , x + 3 y )$ 

a. Find the coordinates of an arbitrary vector $( a , b ) \in \mathbb { R } ^ { 2 }$ with respect to the above basis B. 

b. Find [S], the matrix representation S based on B. 

c. Find [T], the matrix representation T relative to the basis $B .$ 

d. Write $( S + T ) ( u _ { 1 } )$ as a linear combination of $u _ { 1 }$ and $u _ { 2 }$ . 

e. Write $( S + T ) ( u _ { 2 } )$ as a linear combination of $u _ { 1 }$ and $u _ { 2 }$ . 

f. Find [S + T]. 

g. Verify from Theorem (i) above such that $[ S ] + [ T ] = [ S + T ]$ 

h. Write $( 3 T ) ( u _ { 1 } )$ as a linear combination of $u _ { 1 }$ and u . 

i. Write $( 3 T ) ( u _ { 2 } )$ as a linear combination of $u _ { 1 }$ and u . 

j. Find [3T]. 

k. Verify that 3[T] = [3T]. 

l. Write $( S \circ T ) ( u _ { 1 } )$ as a linear combination of $u _ { 1 }$ and $u _ { 2 }$ . 

 By definition $(S\circ T)(u)=S(T(u))$, hence for any $u=(x,y)\in \mathbb{R}^{2}$, we have
$$
\begin{align}
T(u)&=(y,x+3y) \\
S(T(u))&=(y+2(x+3y),4y) \\
(S\circ T)(u)&=(y+2x+6y,4y) \\
&=(2x+7y,4y)
\end{align}
$$
Then,
$$
\begin{align}
(S\circ T)(u_{1})&=(S\circ T)(1,1) \\
&=(9,4)
\end{align}
$$
Express in term of $u_{1}$ and $u_{2}$:
$$
\begin{align}
(9,4)&=a(1,1)+b(1,2)
\end{align}
$$
We need to solve the system
$$
\begin{align}
a+b&=9 \tag*{(1)}\\
a+2b&=4\tag*{(2)}
\end{align}
$$

(1)-(2)
$$
\begin{align}
-b&=5 \\
b&=-5
\end{align}
$$
thus 
$$
\begin{align}
a-5&=9 \\
a&=14
\end{align}
$$
Hence,
$$
[(S\circ T)(u_{1})]_{B}= \begin{bmatrix}
14 \\
-5
\end{bmatrix}
$$


m. Write $( S \circ T ) ( u _ { 2 } )$ as a linear combination of $u _ { 1 }$ and $u _ { 2 }$ . 

$$
\begin{align}
(S\circ T)(u_{2})&=(S\circ T)(1,2) \\
&=(16,8)
\end{align}
$$
Express in term of $u_{1}$ and $u_{2}$:
$$
\begin{align}
(16,8)&=a(1,1)+b(1,2) \\
&=24(1,1)-8(1,2)
\end{align}
$$
Hence, 
$$
[(S\circ T)(u_{2})]_{B}=\begin{bmatrix}
24 \\
-8
\end{bmatrix}
$$

n. Find [S ◦ T]. 

If the question refer to the matrix representation $[S\circ T]$ with respect to basis $B$ and standard basis $\epsilon$, then
$$
\begin{align}
[S\circ T]_{\epsilon \leftarrow B}&= \begin{bmatrix}
S(T(u_{1})) & S(T(u_{2}))
\end{bmatrix} \\
&= \begin{bmatrix}
9 & 16 \\
4 & 8
\end{bmatrix}
\end{align}
$$
If it want $[S\circ T]_{B}$, then
$$
\begin{align}
[S\circ T]_{B}&= \begin{bmatrix}
[(S\circ T)(u_{1})]_{B} & [(S\circ T)(u_{2})]_{B}
\end{bmatrix} \\
&= \begin{bmatrix}
14 & 24 \\
-5 & -8
\end{bmatrix}
\end{align}
$$



o. Verify Theorem (iii) such that $[ S ] [ T ] = [ S \circ T ]$ 

2. Define the similarity of matrices and a similarity transformation. 

Matrix $A$ is similar to matrix $B$ iff there exists an invertible matrix $P$ such that $A=P^{-1}BP^{}$. 

For two linear operators $T, S: V \to V$ on a vector space $V$ over a field $\mathbb{F}$, **$T$ is similar to $S$** if there exists an invertible linear operator $P: V \to V$ such that:

$$S = P^{-1} T P$$

_(Equivalently, $S = Q T Q^{-1}$ by setting $Q = P^{-1}$.)_

> [!question]
> **What this means geometrically:** $T$ and $S$ represent the **exact same geometric action**, just viewed from different coordinate systems. $P$ translates from the new basis into the old basis, $T$ applies the transformation, and $P^{-1}$ translates the result back into the new basis.

[[Diagonalization#^e8e43d]]

3. Show that A is similar to A for any square matrix A. 

Suppose $A$ is a $n\times n$ matrix. Let $P=I_{n}$ which is identity matrix and thus invertible. Then
$$
A=P^{-1}AP
$$
By definition, $A$ is similar to $A$ itself.

4. Show that if $A$ is similar to $B$, then $B$ is similar to $A$. 

Suppose $A$ similar to $B$, then there exist an invertible matrix $P$ such that
$$
A=P^{-1}BP
$$
Let $Q=P^{-1}$, note that $Q$ is invertible such that $Q^{-1}=P$. Hence, 
$$
\begin{align}
QA&=(QP^{-1})BP \\
QA&=BP \\
QAQ^{-1}&=B(PQ^{-1}) \\
B&=QAQ^{-1}
\end{align}
$$
Hence, $B$ is similar to $A$.

5. Show that if $A$ is similar to $B$ and $B$ is similar to $C$, then $A$ is similar to $C .$ 

Suppose  $A$ is similar to $B$ and $B$ is similar to $C$, then there exist an invertible matrix $P$ and $Q$ such that
$$
\begin{align}
A=P^{-1}BP \quad \text{and}\quad B=Q^{-1}CQ
\end{align}
$$

By substitution,
$$
\begin{align}
A=P^{-1}Q^{-1}CQP
\end{align}
$$
Note that 
$$
\begin{align}
(P^{-1}Q^{-1})\times(QP)&=P^{-1}(Q^{-1}Q)P \\
&=P^{-1}(I)P \\
&=P^{-1}P \\
&=I
\end{align}
$$
Hence, there exist an invertible matrix $U=PQ$ such that
$$
A=U^{-1}CU
$$
By definition $A$ is similar to $C$.

6. Suppose $B$ is similar to $A$, $B = P ^ { - 1 } A P .$ Show that $B ^ { - 1 }$ is similar to $A ^ { - 1 }$ 

$$
\begin{align}
B&=P^{-1}AP \\
B^{-1}&=PA^{-1}P^{-1}
\end{align}
$$
Let $Q=P^{-1}$, thus we have
$$
B^{-1}=Q^{-1}A^{-1}Q
$$
Hence, $B^{-1}$ is similar to $A^{-1}$.

7. Suppose $B$ is similar to $A$, $B = P ^ { - 1 } A P$ . Show that $B ^ { n } = P ^ { - 1 } A ^ { n } P$ and so $B ^ { n }$ is similar to $A ^ { n }$ 

Let $S(n)$ defined as $B^{n}=P^{-1}A^{n}P$. 

For basis step, $S(1)$ is true because
$$
\begin{align}
B&=P^{-1}AP 
\end{align}
$$
For induction step, suppose $n$ is an arbitrary integer such that $n\geq 1$ and $S(n)$ is true. Then

$$
\begin{align}
B^{n+1}&= B^{n}\cdot B \\
&=P^{-1}A^{n}P(P^{-1}AP) \qquad \text{By IH} \\
&=P^{-1}A^{n}(PP^{-1})AP \\
&=P^{-1}A^{n}(I_{n}A)P \\
&=P^{-1}(A^{n}A)P \\
&=P^{-1}A^{n+1}P
\end{align}
$$

Hence, $S(n+1)$ is true and thus $S(n)$ is true for all $n\geq 1$.And by definition, $B^{n}$ is similar to $A^{n}$.

