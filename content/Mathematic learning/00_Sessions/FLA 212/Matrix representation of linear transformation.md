# Matrix Representation of Linear Transformations

## 1. Fundamentals: From Standard Matrix to Single-Basis Matrix

Linear transformation from vector space $V$ to vector space $W$ ($T:V\to W$) is determine by where it send the basis of $V$ to some vector set of $W$. From [[Linear Transformation of Abstract Vector Spaces#^fceb18]], we know that we can always form a matrix $A$ that represent the linear transformation where each column of $A$ is the destination (image) of each vector in the basis of $V$ under linear map $T$. 

If $V=\mathbb{R}^{n}$ and $W=\mathbb{R}^{n}$ and we choose standard basis of $V$ and $W$, then 
$$
A=\begin{bmatrix}
T(e_{1}) & \dots & T(e_{n})
\end{bmatrix}
$$
which is called standard matrix for $T$. More precisely, it is actually

$$
A= \begin{bmatrix}
[T(e_{1})]_{S} & \dots & [T(e_{n})_{S}]
\end{bmatrix}
$$
where $S=\{ s_{1},s_{2} \}$ is the standard basis for $W$. Why? Because we are mapping the element in $V$ to the element in $W$ with $S$ as representation. (In other word coordinate vector with respect to $S$)

$$
\begin{align}
a&=xe_{1}+ye_{2} \\
T(a)&= xT(e_{1})+yT(e_{2}) \\
[T(a)]_{S}&= x[T(e_{1})]_{S}+y[T(e_{2})]_{S} \\
&= \begin{bmatrix}
[T(e_{1})]_{S} & \dots & [T(e_{n})]_{S} 
\end{bmatrix} \begin{bmatrix}
x \\
y
\end{bmatrix}
\end{align}
$$
In practice we will just ignore the coordinate mapping $S$ if the context is about mapping it into the same vector space (Linear operator). Because usually we will use the same standard basis for domain and codomain since they are the same vector space. 

What if we choose different basis? then we have
![[5.4 Eigenvectors and linear transformation#^e94aa5]]

We didn't write $[T]_{B,B}$ in Lay Book which is kind of confused and not precise. In fact we should write $[T]_{S,S}$ for standard basis.

> [!remark]
> We work under basis $B$
> $$
> [T(x)]_{B}=[T]_{B}[x]_{B}
> $$
>

---

## 2. Transformations Between Different Spaces: $[T]_{\alpha,\beta}$ and $[T]_{C,B}$

Note that a finite dimensional vector space have infinitely many basis. Hence, it is very natural to think that we use different basis for $V$ and $W$. Hence, suppose $\alpha=\{ v_{1},\dots,v_{n} \}$ is the basis for $V$ and $\beta=\{ w_{1},\dots,w_{m} \}$. Then

$$
\begin{align}
[T]_{\alpha,\beta}= \begin{bmatrix}
[T(v_{1})]_{\beta} & \dots & [T(v_{n})]_{\beta}
\end{bmatrix}
\end{align}
$$

^df6f9b

For example $\mathbb{R}^{3}\to \mathbb{R}^{4}$ or $\mathbb{R}^{3}\to P_{2}$? 

Consider a linear transformation $T:V\to W$. Let $B$ and $C$ be the bases for $V$ and $W$, respectively. Then, is there exist a matrix of $T$ relative to the bases $B$ and $C$ denoted by $\begin{bmatrix}T\end{bmatrix}_{C,B}$ that map $\begin{bmatrix}x\end{bmatrix}_{B}$ to $\begin{bmatrix}T(x)\end{bmatrix}_{C}$?

Let $B=\{b_{1},\dots,b_{n}  \}$ and $C=\{ c_{1},\dots,c_{m} \}$. Since $B$ is a basis it follow that there exist unique $c_{1},\dots,c_{n}$ such that

$$
\begin{align} 
x&= c_{1}b_{1}+\dots c_{n}b_{n}
\end{align}
$$
Apply linear transformation $T$ for both side

$$
\begin{align}
T(x)&=c_{1}T(b_{1})+\dots+c_{n}T(b_{n})
\end{align}
$$
Apply the coordinate mapping to $V$ with respect to basis $C$.

$$
\begin{align}
[T(x)]_{C}&=c_{1}[T(b_{1})]_{C}+\dots+c_{n}[T(b_{n})]_{C} \\
&=M \begin{bmatrix}
c_{1} \\
\vdots  \\
c_{n}
\end{bmatrix} 
\end{align}
$$
where 
$$
M=\begin{bmatrix}
[T(b_{1})]_{C} & \dots & [T(b_{n})]_{C}
\end{bmatrix}
$$

where $M$ is a $m\times n$ matrix. Notice that the matrix $\begin{bmatrix}c_{1} \\ \vdots \\ c_{n}\end{bmatrix}=[x]_{B}$ is the coordinate matrix of $x$ with respect to basis $B$. Thus, the answer is yes.

> [!theorem]
> Let $V$ and $W$ be two vector spaces and $T:V\to W$ be a linear transformation. Let $B=\{ b_{1},\dots ,b_{n} \}$ and $C=\{ c_{1},\dots,c_{m} \}$. be bases for $V$ and $W$ respectively. Then, there is an $m\times n$ matrix $[T]_{C,B}$ called the matrix for $T$ relative to the bases $B$ and $C$ such that 
> 
> $$
> [T]_{C,B}=\begin{bmatrix}
> [T(b_{1})]_{C} & \dots & [T(b_{n})]_{C}
> \end{bmatrix}
> $$
> 

> [!remark]
> 
> If $W=V$ and $C=B$, then $M=[T]_{B,B}=[T]_{B}$ is the $B-$matrix of $T$.

![[Pasted image 20260725134209.png]]



> [!remark]
> Note that $[T(e_{1})]_{\beta}\neq T([e_{1}]_{\beta})$ . (Linear transformation is not commute just like multiplication of matrix)
>

### The Representation Isomorphism

> [!theorem] The Representation Isomorphism
> Let $V$ and $W$ be finite-dimensional vector spaces over $F$ with ordered bases $\alpha = \{v_1, \dots, v_n\}$ and $\beta = \{w_1, \dots, w_m\}$ of $V$ and $W$ respectively.
> Define the mapping:
> $$M : \mathcal{L}(V, W) \to M_{m \times n}(F) \quad \text{such that} \quad M(T) = [T]_{\alpha,\beta}$$
> Then $M$ is an **isomorphism** over $F$.

$\mathcal{L}(V,W)$ is the set of all linear transformation $T:V\to W$ and it is also a vector space.

> [!remark]
> 
> 1) $M$ is a linear transformation
> For any $F,G\in \mathcal{L}(V,W)$ and scalar $k$, we have
> - $M(F+G)=M(F)+M(G)$ 
> - $M(kF)=kM(F)$
> 2) $M$ is bijective

Proof linear transformation:
1) Additivity
We need to show that $M(F+G)=M(F)+M(G)$ for $F,G\in \mathcal{L}(V,W)$. 

To show 2 matrix are equal, we need to show their corresponding column are equal. Consider the $j-th$ column:

The $j-th$ column of $M(F+G)=[F+G]_{\alpha,\beta}$ is 
$$
\begin{align}
[(F+G)(v_{j})]_{\beta}&= [F(v_{j})+G(v_{j})]_{B} \\
&= [F(v_{j})]_{B}+ [G(v_{j})]_{B}
\end{align}
$$

The equality holds because of the definition of function addition and linearity of the coordinate mapping $[-]_{\beta}$

Now consider the $j-th$ column of $M(F)+M(G)=[F]_{\alpha,\beta}+[G]_{\alpha,\beta}$ :
$$
\begin{align}
[F(v_{j})]_{\beta}+[G(v_{j})]_{\beta}
\end{align}
$$
Hence, ,
$$
M(F+G)=M(F)+M(G)
$$

2) Homogeneity
The $j-th$ column of $M(kF)=[kF]_{\alpha,\beta}$ is
$$
\begin{align}
[kF(v_{j})]_{\beta}&=k[F(v_{j})]_{\beta}
\end{align}
$$
which is equal to the $j-th$ column of $kM(F)=k[F]_{\beta}$. (The equality holds because of the linearity of $[-]_{\beta}$). Hence,
$$
M(kF)=kM(F)
$$

Proof for Bijective:
1) Injectivity:
$$
\begin{align}
\ker(M)&=\{ F\in \mathcal{L}(V,W)\mid  M(F)=0\} \\
&=\{ F\in \mathcal{L}(V,W) \mid  [F(v_{j})]_{\beta}=0 \quad \text{for }j=1,2,\dots,n \} \\
&=\{ 0\in \mathcal{L}(V,W) \}
\end{align}
$$
Since coordinate mapping $[-]_{\beta}$ is an isomorphism, $[F(v_{j})]_{\beta}=0\implies F(v_{j})=0\implies F(x)=0$ for all $x\in V$. Hence $F=0$. Therefore, $M$ is injective.

2) Surjectivity 
let $A=M(F)\in M_{m\times n}(\mathbb{F})$ with column $C_{1},C_{2},\dots,C_{n}\in \mathbb{F}^{m}$ ($m-$tuple). Note that each column of $M(F)$ is a coordinate vector in $\mathbb{F}^{m}$, hence there exist a unique vector $[u_{j}]_{\beta}=C_{j}$.
(Note that the $u_{j}$ here is arbitrary vector in $W$)
By the Linear Extension Theorem, there exists a unique linear map $F\in \mathcal{L}(V,W)$ such that $F(v_{j})=u_{j}$ .

Hence, the $j-th$ column of $A=M(F)=[F]_{\alpha,\beta}$ is
$$
C_{j}=[u_{j}]_{\beta}=[F(v_{j})]_{B}
$$
Hence, given any $A\in M_{m\times n}(\mathbb{F})$, we can find a linear transformation $F\in \mathcal{L}(V,W)$ that map $v_{1},\dots,v_{j}$ to the vector $u_{j}\in W$ whose coordinate vector $[u_{j}]_{\beta}$ is the column vector of $M(F)$. $\blacksquare$

> [!remark]
> We prove the Surjectivity using the definition of ontoness of a function rather than showing $\mathrm{Im}(M)=W$ because we we write out $\mathrm{Im}(M)$:
> $$
> \begin{align}
> \mathrm{Im}(M)&= \{ M(F)\in M_{m\times n}(\mathbb{F})\mid  F\in \mathcal{L}(V,W) \} 
> \end{align}
> $$
> We cannot proceed. 


> [!remark]
> **Key Takeaway for Problem Solving:**
>  - **Bijective (Unique Representation):** For fixed bases $\alpha$ and $\beta$, every linear transformation $T$ has a **strictly unique** matrix representation $[T]_{\alpha,\beta}$, and conversely every matrix corresponds to a unique linear map. 
> - This is the exact theorem used to prove existence and uniqueness in [[#^d17da0|Tutorial 3 (a)]].
> - $\dim(\mathcal{L}(V, W)) = \dim(M_{m \times n}(F)) = m \times n$.
> 

> [!theorem] Corollary 3
> A linear transformation $T:V\to W$ is an isomorphism iff its matrix representation $A$ is invertible.
> 

^232250

> [!remark]
> If we know the matrix representation of a linear transformation, then we can compute determinant to see if $T$ is isomorphism or not (See assignment 2 question 3b)


---

## 3. Change of Basis and Composition of Linear Transformations

### 3.1 Change of Basis via the Identity Transformation

What if the linear transformation is a identity transformation?

> [!theorem] Corollary
> Let $I:V\to V$ be the identity transformation on a vector space $V$. Let $B$ and $C$ be two bases for $V$. Then $[I]_{C,B}=P_{C\leftarrow B}$

Proof:
Suppose $B=\{ b_{1},\dots,b_{n} \}$. Then, 

$$
\begin{align}
[I]_{C,B}&= \begin{bmatrix}
[I(b_{1})]_{C} & \dots & [I(b_{n})]_{C}
\end{bmatrix} \\
&=\begin{bmatrix}
[b_{1}]_{C} & \dots & [b_{n}]_{C}
\end{bmatrix} \\
&= P_{C\leftarrow B}
\end{align}
$$
It is the change of coordinate matrix from basis $B$ to basis $C$. $\blacksquare$

> [!theorem]
> Let $T:V\to V$ be a linear transformation on vector space $V$, and let $B$ and $C$ be two bases for $V$. Then, 
> 
> $$
> [T]_{C,C}=[I]_{C,B}[T]_{B,B},[I]_{B,C}
> $$

Imagine i need to work under $C-$coordinate $([x]_{C})$, but i need to apply linear transformation $[T]_{B.B}$ . First we need to map $[x]_{C}$ to $[x]_{B}$

Formally, let $V$ be a vector space, and let $T:V\to V$ be a linear transformation. Thus,

$$
\begin{align}
[x]_{B}&=P_{B\leftarrow C}[x]_{C} \\
&=[I]_{B,C}[x]_{C}
\end{align}
$$


By definition of matrix representation:

1. $T_{C,C} [x]_C = [T(x)]_C$
2. $T_{B,B} [x]_B = [T(x)]_B$


Then. we apply linear transformation $[T]_{B,B}$ to both side

$$
\begin{align}
[T(x)]_{B}=[T]_{B,B}[x]_{B}&=[T]_{B,B}[I]_{B,C}[x]_{C} 
\end{align}
$$
Then we map it back to $C-$coordinate

$$
\begin{align}
[I]_{C,B}[T]_{B,B}[x]_{B}=[I]_{C,B}[T]_{B,B}[I]_{B,C}[x]_{C}
\end{align}
$$

Thus, $[T]_{C,C}=[I]_{C,B}[T(x)]_{B}=[I]_{C,B}[T]_{B,B},[I]_{B,C}$
$\blacksquare$

> [!remark]
> It is the same as $A=P^{-1}BP$

---

### 3.2 Alternative Proof via Composition of Linear Transformations

Given a matrix of composition of 2 linear transformation relative to 2 bases, we can always split them into 2 linear transformation by adding a basis between them.

> [!theorem] Lemma
> Let $V,V'$ and $W$ be vector spaces and $T:V\to V'$ and $S:V'\to W$ be two linear transformations. Suppose that $B,B'$ and $C$ are bases for $V,V'$ and $W$ respectively. Then the matrix of $S\circ T$ relative to $B$ and $C$ is given by
> 
> $$
> [S\circ T]_{C,B}=[S]_{C,B'}[T]_{B',B}
> $$

(Notice that the codomain of $T$ is the domain of $S$)

Proof:
From definition, we know that
$$
[T(x)]_{B'}=[T]_{B',B}[x]_{B}
$$

Since $[T(x)]_{B'}$ is in $V'$, thus we apply $[S]_{C,B'}$ 

$$
[S(T(x))]_{C}=[S]_{C,B'}[T(x)]_{B'}
$$
By substitution
$$[(S \circ T)(x)]_{C} = [S(T(x))]_{C} = [S]_{C,B'} \left( [T]_{B',B} [x]_B \right)$$

By definition, the matrix representation of $S \circ T: V \to W$ relative to bases $B$ and $C$
$$[(S \circ T)(v)]_{C} = [S \circ T]_{C,B} [v]_B$$
Comparing the two expressions, we have:

$$[S \circ T]_{C,B} [v]_B = \left( [S]_{C,B'} [T]_{B',B} \right) [v]_B \quad \text{for all } v \in V$$

By [[1.9 The Matrix of a Linear Transformation#^f90e92]] (Uniqueness of matrix representation)

$$[S \circ T]_{C,B} = [S]_{C,B'} [T]_{B',B} \quad \blacksquare$$

#### Proof for the theorem using this lemma:

We can write $T=I\circ T\circ I$. Then by the lemma below,

$$
\begin{align}
[T]_{C}=[T]_{C,C}&=[I\circ T\circ I]_{C,C} \\
&=[I\circ T]_{C,B}[I]_{B,C} \\
&=[I]_{C,B}[T]_{B,B}[I]_{B,C} &&\blacksquare
\end{align}
$$

---

### 3.3 Diagnostic Checks & Standard Matrix Retrieval

#### Determining if a Linear Transformation is the Identity Transformation
A linear transformation $T$ is identity transformation iff $T(x)=x$ for all $x$ in domain. It implies that the standard matrix of $T$ is an identity matrix. Why?

Let
$$
\begin{align}
x&= \begin{bmatrix}
x_{1} \\
\vdots  \\
x_{n}
\end{bmatrix} \\
&= x_{1} \begin{bmatrix}
1 \\
\vdots  \\
0
\end{bmatrix}+\dots+x_{n}\begin{bmatrix}
0 \\
\vdots  \\
1
\end{bmatrix}
\end{align}
$$

and $A$ be the standard matrix of $T$. We know that

$$
\begin{align}
T(x)&=x_{1}T(e_{1})+\dots+x_{n}T(e_{n}) \\ 
&= \begin{bmatrix}
T(e_{1}) & \dots & T(e_{n})
\end{bmatrix}x
\end{align}
$$

Thus, 
$$
A=\begin{bmatrix}
T(e_{1}) & \dots & T(e_{n})
\end{bmatrix}
$$

Since $T$ is a identity transformation, it follow that

$$
T(e_{i})=e_{i}
$$
for $1\leq i\leq n$. Thus, $A$ is an identity matrix.

#### Finding the Standard Matrix Given $[T]_{C,B}$
First method: We just find out the standard matrix since we know

$$
[T]_{C,B}=\begin{bmatrix}
[T(b_{1})]_{C} & \dots & [T(b_{n})]_{C}
\end{bmatrix}
$$

Thus, we can left multiply $P_{S\leftarrow C}$ to $[T]_{C,B}$ and right multiply the $P_{B \leftarrow S}$. ($T(x)=P_{S\leftarrow C}[T]_{C,B}P_{B\leftarrow S}$)

Second method: Find $P_{C\leftarrow B}$ to see if it is equal to $[T]_{C,B}$ by corollary above.


---

## 4. Problem Solving: Tutorial 3

### Tutorial 3

^d17da0

a. Using the Theorem, show that there is a unique linear transformation $T : \bar { \mathbb { R } ^ { 2 } } \to \mathbb { R } ^ { 2 }$ for which $T ( 1 , 2 ) = ( 2 , 3 )$ and $T ( 0 , 1 ) = ( 1 , 4 )$ 

b. Find a formula for $T \ : \mathrm { i . e }$ find $T ( a , b )$ 

### Approach 1: Vector Form (Finding Coordinates by Hand)
How to find the formula? 
First we need to express arbitrary vector in $\mathbb{R}^{2}$ in term of the basis $\{ (1,2),(0,1) \}$ because $T$ is defined when it send the basis.

$$
\begin{align}
(a,b)&= c_{1}(1,2)+c_{2}(0,1)
\end{align}
$$

This step is equal to find the coordinate vector of $(a,b)$ with respect to basis $\{ (1,2),(0,1) \}$. We can get what is $c_{1},c_{2}$ by solving the system, but in this case we know $c_{1}=a$ and $c_{2}+2c_{1}=b\implies c_{2}+2a=b\implies c_{2}=b-2a$.

$$
\begin{align}
(a,b)&=a(1,2)+(b-2a)(0,1) \\
T(a,b)&= aT(1,2)+(b-2a)T(0,1) \\
&=a(2,3)+(b-2a)(1,4) \\
&= (b,-5a+4b)
\end{align}
$$

### Approach 2: Matrix Form (Standard Matrix Equation)
Instead of solving for coordinates vector-by-vector, we find the standard matrix $A$ directly such that $T(x) = Ax$ for all $x \in \mathbb{R}^2$.

Since $T(v_1) = A v_1$ and $T(v_2) = A v_2$, we bundle them column-by-column into a single matrix equation:

$$
A \begin{bmatrix} v_1 & v_2 \end{bmatrix} = \begin{bmatrix} T(v_1) & T(v_2) \end{bmatrix}
$$

Multiplying on the right by the inverse matrix $\begin{bmatrix} v_1 & v_2 \end{bmatrix}^{-1}$:

$$
A = \begin{bmatrix} T(v_1) & T(v_2) \end{bmatrix} \begin{bmatrix} v_1 & v_2 \end{bmatrix}^{-1}
$$

Substitute the given basis vectors $v_1 = \begin{bmatrix} 1 \\ 2 \end{bmatrix}, v_2 = \begin{bmatrix} 0 \\ 1 \end{bmatrix}$ and target images $T(v_1) = \begin{bmatrix} 2 \\ 3 \end{bmatrix}, T(v_2) = \begin{bmatrix} 1 \\ 4 \end{bmatrix}$:

$$
\begin{aligned}
A &= \begin{bmatrix} 2 & 1 \\ 3 & 4 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix}^{-1} \\
&= \begin{bmatrix} 2 & 1 \\ 3 & 4 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ -2 & 1 \end{bmatrix} \\
&= \begin{bmatrix} 0 & 1 \\ -5 & 4 \end{bmatrix}
\end{aligned}
$$

Now evaluate the transformation for any arbitrary vector $\begin{bmatrix} a \\ b \end{bmatrix}$:

$$
T\begin{pmatrix} \begin{bmatrix} a \\ b \end{bmatrix} \end{pmatrix} = \begin{bmatrix} 0 & 1 \\ -5 & 4 \end{bmatrix} \begin{bmatrix} a \\ b \end{bmatrix} = \begin{bmatrix} b \\ -5a + 4b \end{bmatrix}
$$

> [!remark]
> [[5.4 Eigenvectors and linear transformation#^173d59]]. It is the same thing we did, it is the last step of finding B from $A=P^{-1}BP$ .
> 1) Step 1: Multiply both side with $P$: $PA=BP$
> 2) Step 2: Multiply $P^{-1}$ which is what we did in this question $PAP^{-1}=B$
> 
> We can omit the first step because The given $A=\begin{bmatrix}T(v_{1}) & T(v_{2})\end{bmatrix}=PB$ where $B$ is the B-matrix of $T$. $PB$ is just standard matrix of $T$.

### Matrix representation of new function

[[1.9 The Matrix of a Linear Transformation#^5a9819]]

---

### Comparison & Corresponding Steps

Both approaches perform the **exact same operations**, but package the sequence differently:

| Step                      | Approach 1 (Vector / Hand Solving)                                                                               | Approach 2 (Matrix Inverse)                                                                                                                                                     | Mathematical Meaning                                                      |
| :------------------------ | :--------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------ |
| **1. Find Coordinates**   | Solve system by hand: $c_1 = a$, $c_2 = b - 2a$                                                                  | $\begin{bmatrix} c_1 \\ c_2 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix}^{-1} \begin{bmatrix} a \\ b \end{bmatrix} = \begin{bmatrix} a \\ b - 2a \end{bmatrix}$ | Computing coordinate vector $[x]_B = P^{-1}x$                             |
| **2. Combine Images**     | $c_1 T(v_1) + c_2 T(v_2) = a \begin{bmatrix} 2 \\ 3 \end{bmatrix} + (b-2a) \begin{bmatrix} 1 \\ 4 \end{bmatrix}$ | $\begin{bmatrix} T(v_1) & T(v_2) \end{bmatrix} \begin{bmatrix} c_1 \\ c_2 \end{bmatrix}$                                                                                        | Linear combination of column images                                       |
| **3. Compound Execution** | Carried out on demand for vector $(a, b)$.                                                                       | Multiplies $[T(B)] [B]^{-1}$ *up front* to form matrix $A$.                                                                                                                     | Pre-compounding the two steps into a single operator $A = [T(B)] P^{-1}$. |


---
# The difference of Row vector and Column vector
### 1. Multiplication Position & Dimensions

Let $T: \mathbb{R}^n \to \mathbb{R}^m$.

* **Column Vector Convention (Standard in math):**  
  $\mathbf{x}$ is $n \times 1$. The matrix $A$ must multiply from the **left**:
  $$T(\mathbf{x}) = A\mathbf{x} \qquad (\underbrace{m \times n}_{A})(\underbrace{n \times 1}_{\mathbf{x}}) = \underbrace{m \times 1}_{\text{output}}$$

* **Row Vector Convention (Common in computer graphics / DirectX):**  
  $\mathbf{x}$ is $1 \times n$. To make the matrix multiplication valid, the matrix $B$ must multiply from the **right**:
  $$T(\mathbf{x}) = \mathbf{x}B \qquad (\underbrace{1 \times n}_{\mathbf{x}})(\underbrace{n \times m}_{B}) = \underbrace{1 \times m}_{\text{output}}$$

---

### 2. Columns vs. Rows for Basis Images

* **Column convention:** The transformed basis vectors $T(e_j)$ form the **columns** of $A$:
  $$A = \begin{bmatrix} | & | \\ T(e_1) & T(e_2) \\ | & | \end{bmatrix}$$

* **Row convention:** The transformed basis vectors $T(e_i)$ form the **rows** of $B$:
  $$B = \begin{bmatrix} \text{---} & T(e_1) & \text{---} \\ \text{---} & T(e_2) & \text{---} \end{bmatrix}$$

> [!remark]
> Suppose $B=\{e_{1},e_{2}  \}$ is the standard basis of $\mathbb{R}^{2}$ in the form of row vector. Then given any vector $x=(a,b)\in \mathbb{R}^{2}$ it follow that
> $$
> \begin{align}
> x&=ae_{1}+be_{2} \\
> &=a(1,0)+b(0,1)
> \end{align}
> $$
> Apply linear transformation $T$
> $$
> \begin{align}
> T(x)&= aT(e_{1})+bT(e_{2})
> \end{align}
> $$
> Note that $T(e_{1})$ and $T(e_{2})$ are row vector, hence it is linear combination of row vector:
> $$
> \begin{bmatrix}
> a & b
> \end{bmatrix} \begin{bmatrix}
> T(e_{1}) \\
> T(e_{2})
> \end{bmatrix}=T(x)\in \mathbb{R}^{2}
> $$



Because of this, the two matrices are transposes of each other:

$$B = A^T$$

*(Check via transpose: $(A\mathbf{x})^T = \mathbf{x}^T A^T = \mathbf{x}^T B$.)*

---

### 3. A Quick Concrete Example

Suppose $T(x, y) = (2x + 3y, \; 4x + 5y)$.

* **Column format:**

$$
\begin{align}
T\left( \begin{bmatrix}
x \\
y
\end{bmatrix} \right)&= \begin{bmatrix}
2x+3y \\
4x+5y
\end{bmatrix} \\
&= x \begin{bmatrix}
2 \\
4
\end{bmatrix}+ y\begin{bmatrix}
3 \\
5
\end{bmatrix} \\
&= \begin{bmatrix}
2 & 3 \\
4 & 5
\end{bmatrix} \begin{bmatrix}
x \\
y
\end{bmatrix}
\end{align}
$$
Hence,
  $$\begin{bmatrix} 2 & 3 \\ 4 & 5 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} 2x + 3y \\ 4x + 5y \end{bmatrix}$$

* **Row format:**

$$
\begin{align}
T\left( \begin{bmatrix}
x & y
\end{bmatrix} \right)&=\begin{bmatrix}
2x+3y & 4x+5y
\end{bmatrix} \\
&= x\begin{bmatrix}
2 & 4
\end{bmatrix}+y\begin{bmatrix}
3 & 5
\end{bmatrix} \\
&= \begin{bmatrix}
x & y
\end{bmatrix} \begin{bmatrix}
2 & 4 \\
3 & 5
\end{bmatrix}
\end{align}
$$
  Hence,
  $$\begin{bmatrix} x & y \end{bmatrix} \begin{bmatrix} 2 & 4 \\ 3 & 5 \end{bmatrix} = \begin{bmatrix} 2x + 3y & 4x + 5y \end{bmatrix}$$

Notice the matrix in the row format is $\begin{bmatrix} 2 & 4 \\ 3 & 5 \end{bmatrix} = \begin{bmatrix} 2 & 3 \\ 4 & 5 \end{bmatrix}^T$.

> [!remark]
> We can also find $T(e_{1}),T(e_{1}),T(e_{3})$ and form the row or column of $\begin{bmatrix}T\end{bmatrix}$


---

### 4. Composition Order

* **Column vectors:** Applying $T_1$ first, then $T_2$:
  $$T_2(T_1(\mathbf{x})) = A_2(A_1\mathbf{x}) = (A_2 A_1)\mathbf{x}$$
  *(Matrix order is right-to-left, matching function composition $T_2 \circ T_1$.)*

* **Row vectors:** Applying $T_1$ first, then $T_2$:
  $$T_2(T_1(\mathbf{x})) = (\mathbf{x}B_1)B_2 = \mathbf{x}(B_1 B_2)$$
  *(Matrix order is left-to-right, matching the chronological order of operations.)*

---

## 5. Change of Basis under Row-Vector Convention

When using the **row-vector convention** (vectors multiply from the left: $T(x) = x [T]$), the change-of-basis mechanics flip consistently to the right.

### 5.1 Transition Matrix $P$
For an ordered basis $B = \{b_1, \dots, b_n\}$ and standard basis $E$:
The basis vectors form the **rows** of the transition matrix:
$$
P_{B \to E} = P_{E \leftarrow B} = \begin{bmatrix} [b_1]_E \\ \vdots \\ [b_n]_E \end{bmatrix} = \begin{bmatrix} \text{---} & b_1 & \text{---} \\ & \vdots & \\ \text{---} & b_n & \text{---} \end{bmatrix}
$$
- Coordinate conversion from $B$ to $E$:
  $$[v]_E = [v]_B P_{B \to E}$$
- Inverse coordinate conversion from $E$ to $B$:
  $$[v]_B = [v]_E (P_{B \to E})^{-1} = [v]_E P_{B \leftarrow E}$$

### 5.2 Transformation Similarity Formula
Tracing an input row vector $[v]_E$ from left to right:
$$
[T(v)]_E = \underbrace{\underbrace{\underbrace{[v]_E \, \mathbf{P_{B \leftarrow E}}}_{\text{convert to } B} \, \mathbf{[T]_B}}_{\text{apply } T \text{ in basis } B} \, \mathbf{P_{E \leftarrow B}}}_{\text{convert back to } E} = [v]_E [T]_E
$$
Hence:
$$
[T]_E = P_{B \leftarrow E} [T]_B P_{E \leftarrow B} \qquad \Longleftrightarrow \qquad [T]_B = P_{E \leftarrow B} [T]_E P_{B \leftarrow E}
$$

> [!note] Comparison: Column vs. Row Conventions
> | Operation | Column Convention (Vector on Right) | Row Convention (Vector on Left) |
> | :--- | :--- | :--- |
> | **Coordinate Action** | $[v]_E = P_{E \leftarrow B} [v]_B$ | $[v]_E = [v]_B P_{B \to E}$ |
> | **Operator Action** | $[T(v)] = [T] [v]$ | $[T(v)] = [v] [T]$ |
> | **Matrix Construction** | Basis images are **columns** | Basis images are **rows** |
> | **Change of Basis** | $[T]_E = P_{E \leftarrow B} [T]_B P_{B \leftarrow E}$ | $[T]_E = P_{B \leftarrow E} [T]_B P_{E \leftarrow B}$ |

---

## 6. Eigenvalues and Diagonalization in Row Convention

### 6.1 The Row Eigenvector Equation
By definition, a non-zero row vector $x$ is an eigenvector of $[T]$ corresponding to eigenvalue $\lambda$ if:
$$
x [T] = \lambda x \iff x [T] - \lambda x I = \mathbf{0} \iff \mathbf{x ([T] - \lambda I) = \mathbf{0}}
$$
Taking the transpose gives $([T] - \lambda I)^T x^T = \mathbf{0}$. If $[T]$ is symmetric ($[T]^T = [T]$), row eigenvectors and column eigenvectors are identical.

### 6.2 The Diagonal Matrix Representation
For an eigenbasis $B' = \{v_1, \dots, v_n\}$, the row matrix representation is:
$$
[T]_{B'} = \begin{bmatrix} [T(v_1)]_{B'} \\ \vdots \\ [T(v_n)]_{B'} \end{bmatrix} = \begin{bmatrix} \lambda_1 [v_1]_{B'} \\ \vdots \\ \lambda_n [v_n]_{B'} \end{bmatrix} = \begin{bmatrix} \lambda_1 & 0 & \dots & 0 \\ 0 & \lambda_2 & \dots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \dots & \lambda_n \end{bmatrix}
$$
Because diagonal matrices are symmetric ($D^T = D$), the **diagonal representation $D$ is completely unchanged** between row and column conventions.

---

## 7. Conceptual Deep Dive: Vector vs. Coordinate Vector

A critical conceptual distinction in linear algebra: **A vector is the object; its coordinate vector is the recipe.**

### 7.1 Why $[T(e_i)]_E \neq T(e_i)$ in Strict Mathematics
- $T(e_i) \in V$ is an abstract vector in the vector space $V$.
- $[T(e_i)]_E \in \mathbb{R}^n$ (or $\mathbb{C}^n$) is a matrix of coordinates relative to basis $E$.
- In $\mathbb{R}^n$ with standard basis $E$, the components happen to look identical, leading to the informal shorthand $[v]_E = v$. However, treating them as identical creates confusion when the field or basis changes.

### 7.2 Complex Spaces Regarded as Real Vector Spaces ($\mathbb{C}^n$ over $\mathbb{R}$)
Formally, Hamilton defined complex numbers as ordered pairs of real numbers:
$$
a + bi := (a, b) \in \mathbb{R}^2
$$
When $V = \mathbb{C}^2$ is regarded as a vector space over $\mathbb{R}$:
- Scalars are restricted to $\mathbb{R}$ (multiplying by $i$ is not a scalar operation).
- Dimension doubles: $\dim_{\mathbb{R}}(\mathbb{C}^2) = 2 \times 2 = 4$.
- The **standard real basis** is:
  $$S = \{s_1 = (1, 0), \; s_2 = (i, 0), \; s_3 = (0, 1), \; s_4 = (0, i)\}$$
- The vector $(1, i)$ is shorthand for $(1 + 0i, \; 0 + 1i)$.
- When expanded in the basis $S$:
  $$(1, i) = \mathbf{1}(1, 0) + \mathbf{0}(i, 0) + \mathbf{0}(0, 1) + \mathbf{1}(0, i)$$
  giving the 4-element coordinate row:
  $$[(1, i)]_S = \begin{bmatrix} 1 & 0 & 0 & 1 \end{bmatrix} \in \mathbb{R}^4$$
- This demonstrates why $[(1, i)]_S \neq (1, i)$: one is a vector with 2 complex entries; the other is a coordinate vector with 4 real entries!

> [!example] Related Examples in Other Notes
> - **Constructing $T$ on $M_{1\times 2}(\mathbb{C})$ over $\mathbb{R}$:** Decomposing $\begin{pmatrix} a+bi & c+di \end{pmatrix}$ into its 4 real coordinates $(a,b,c,d)$ before mapping — see [[212 Tutorial4]].
> - **Abstract Function Spaces (Differential Equations):** Matrices cannot multiply functions directly; they act on the coordinate vector $[y]_{\mathcal{B}}$ — see [[4.1 Chapter 4 Higher-order DE 4.1  Preliminary theory—linear equations#^coord-bridge]].

---

## 8.  Practical Applications

 Let $V = \mathbb { C } ^ { 2 }$ be a vector space over $\mathbb { C }$ and let $T : V \to V$ be a linear transformation defined by 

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

By theorem
$$
[T]_{E}= \begin{bmatrix}
[T(e_{1})]_{E} \\
[T(e_{2})]_{E}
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
z_{1} & z_{2}
\end{bmatrix} \begin{bmatrix}
[T(e_{1})]_{E} \\
[T(e_{2})]_{E}
\end{bmatrix}
\end{align}
$$
. Hence it follow that

$$
[T]_{E}= \begin{bmatrix}
[T(e_{1})]_{E} \\
[T(e_{2})]_{E}
\end{bmatrix}
$$
where
$$
[T(x)]_{E}=[x]_{E}[T]_{E}
$$

Since $E$ is the standard basis, it follow that 
$$
\begin{align}
[T(e_{1})]_{E}=T(e_{1}) \qquad \text{and}\qquad [T(e_{2})]_{E}=T(e_{2})
\end{align}
$$
Hence,
$$
[T]_{E}= \begin{bmatrix}
T(e_{1})  \\
T(e_{2})
\end{bmatrix}
$$

> [!remark]
> The change of coordinate matrix from basis $E$ to basis $E$  is
> $$
> \begin{align}
> P_{E\leftarrow E}&= \begin{bmatrix}
> [e_{1}]_{E}  \\
>  [e_{2}]_{E}
> \end{bmatrix} \\
> &= \begin{bmatrix}
> e_{1}  \\
>  e_{2} 
> \end{bmatrix} \tag*{(1)}
> \end{align}
> $$
> (1) is justified by the fact that $e_{1}=1e_{1}+0e_{2}$ and $e_{2}=0e_{1}+1e_{2}$. Hence,
> $$
> P_{E\leftarrow E}=I_{2\times 2}
> $$
> It is an identity mapping, in fact argument above is true for any 2 identical basis.

Find $T(e_{1})$:
$$
\begin{align}
T(e_{1})&=T(1,0) \\
&=(2,i)
\end{align}
$$
Find $T(e_{2})$:
$$
\begin{align}
T(e_{2})&= T(0,1) \\
&= (i,2)
\end{align}
$$

Therefore,
$$
[T]_{E}= \begin{bmatrix}
2 & i \\
i & 2
\end{bmatrix}
$$

(b) Determine the matrix representation $[ T ] _ { B }$ relative to the ordered basis B. Hence, verify the relationship between $[ T ] _ { E }$ and $[ T ] _ { B }$ using the change of basis formula. 

By theorem
$$
\begin{align}
[T]_{B}= \begin{bmatrix}
[T(b_{1})]_{B}  \\
[T(b_{2})]_{B}
\end{bmatrix}
\end{align}
$$
where $B=\{ b_{1},b_{2} \}$

Find $T(b_{1})$:
$$
\begin{align}
T(b_{1})&=T(1,i) \\
&=(2+i(i),i+2i) \\
&=(1,3i)
\end{align}
$$
Find $T(b_{2})$:
$$
\begin{align}
T(b_{2})&= T(1,-i) \\
&=(2-i(i),i-2i) \\
&=(3,-i)
\end{align}
$$

Note that the change of coordinate matrix $P_{B\leftarrow E}$ is 
$$
\begin{align}
P_{B\leftarrow E}&= (P_{E\leftarrow B})^{-1} \\
&= \begin{bmatrix}
[b_{1}]_{E}  \\
 [b_{2}]_{E}
\end{bmatrix}^{-1} \\
&= \begin{bmatrix}
b_{1}  \\
 b_{2}
\end{bmatrix}^{-1} \\
&= \begin{bmatrix}
1 & i \\
1 & -i
\end{bmatrix}^{-1} \\
&= \frac{1}{-i-i} \begin{bmatrix}
-i & -i \\
-1 & 1
\end{bmatrix} \\
&= \begin{bmatrix}
\frac{1}{2} & \frac{1}{2} \\
\frac{1}{2i} & -\frac{1}{2i}
\end{bmatrix}
\end{align}
$$

Find $[T(b_{1})]_{B}$:
$$
\begin{align}
[T(b_{1})]_{B}&= T(b_{1})P_{B\leftarrow E} \\
&=\begin{bmatrix}
1 & 3i
\end{bmatrix} \begin{bmatrix}
\frac{1}{2} & \frac{1}{2} \\
\frac{1}{2i} & -\frac{1}{2i}
\end{bmatrix} \\
&= 1 \begin{bmatrix}
\frac{1}{2} & \frac{1}{2}
\end{bmatrix}+3i \begin{bmatrix}
\frac{1}{2i} & -\frac{1}{2i}
\end{bmatrix} \\
&= \begin{bmatrix}
\frac{1}{2} & \frac{1}{2}
\end{bmatrix}+ \begin{bmatrix}
\frac{3}{2} & -\frac{3}{2}
\end{bmatrix} \\
&= \begin{bmatrix}
2 & -1
\end{bmatrix}
\end{align}
$$

Find $[T(b_{2})]_{B}$:
$$
\begin{align}
[T(b_{2})]_{B}&=T(b_{2}) P_{B\leftarrow E} \\
&= \begin{bmatrix}
3 & -i
\end{bmatrix} \begin{bmatrix}
\frac{1}{2} & \frac{1}{2} \\
\frac{1}{2i} & -\frac{1}{2i}
\end{bmatrix} \\
&=3\begin{bmatrix}
\frac{1}{2} & \frac{1}{2}
\end{bmatrix}+ -i\begin{bmatrix}
\frac{1}{2i} & -\frac{1}{2i}
\end{bmatrix} \\
&=\begin{bmatrix}
\frac{3}{2} & \frac{3}{2} 
\end{bmatrix}+ \begin{bmatrix}
-\frac{1}{2} & \frac{1}{2}
\end{bmatrix} \\
&= \begin{bmatrix}
1 & 2
\end{bmatrix}
\end{align}
$$
Hence,
$$
[T]_{B}= \begin{bmatrix}
2 & -1 \\
1 & 2
\end{bmatrix}
$$

Verify  the relationship between $[ T ] _ { E }$ and $[ T ] _ { B }$:
Note that
$$
\begin{align}
[T]_{E}&= P_{B\leftarrow E}[T]_{B}P_{E\leftarrow B} \\
&= \begin{bmatrix}
\frac{1}{2} & \frac{1}{2} \\
\frac{1}{2i} & -\frac{1}{2i} 
\end{bmatrix} \begin{bmatrix}
2 & -1 \\
1 & 2
\end{bmatrix} \begin{bmatrix}
1 & i \\
1 & -i
\end{bmatrix} \\
&= \begin{bmatrix}
\frac{3}{2} & \frac{1}{2} \\
\frac{1}{2i} & -\frac{3}{2i}
\end{bmatrix} \begin{bmatrix}
1 & i \\
1 & -i
\end{bmatrix} \\
&= \begin{bmatrix}
2 & i \\
-\frac{1}{i} & 2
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

> [!remark]
> Since we work for row vector, the order swap for change of coordinate matrix because $[T(x)]_{E}=[x]_{E}P_{B\leftarrow E}[T]_{B}P_{E\leftarrow B}$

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
Hence one of the eigenvector for $\lambda_{1}=2+i$ is $v_{1} = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$ (or $(1, 1)$ in row form).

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
\end{bmatrix} \qquad x_{2}\in \mathbb{C}\setminus\{0\} \\
&= \operatorname{span}\left\{  \begin{bmatrix}
-1 \\
1
\end{bmatrix}  \right\}
\end{align}
$$
Hence one of the eigenvector for $\lambda_{2}=2-i$ is $v_{2} = \begin{bmatrix} 1 \\ -1 \end{bmatrix}$ (or $(1, -1)$ in row form).


**Relationship with basis $B$:** 
A matrix representation is diagonal if and only if the chosen basis consists of eigenvectors. The given basis $B = \{(1, i), (1, -i)\}$ is not formed by eigenvectors, which is why $[T]_B = \begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix}$ is not diagonal. To obtain the diagonal matrix representation $D = \begin{bmatrix} 2+i & 0 \\ 0 & 2-i \end{bmatrix}$, one must choose the basis that consists of linearly independent eigenvector for example $B' = \{v_1, v_2\} = \{(1, 1), (1, -1)\}$.



