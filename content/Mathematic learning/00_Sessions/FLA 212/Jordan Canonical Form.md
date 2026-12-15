# Introduction

Jordan Canonical form (JCF) exists for $T$ if and only if the characteristic polynomial of $T$ has all its roots in the field $\mathbb{F}$.

Let $T$ be any linear operator on an n-dimensional vector space $V$. Suppose $T$ is represented by a triangular matrix, then
$$
\det(A-\lambda I_{n})=(a_{11}-\lambda)(a_{22}-\lambda)\dots(a_{nn}-\lambda)
$$

> [!theorem] Schur's Triangularization Theorem
> Let $T:V\to V$ be a linear operator whose characteristics polynomial factors has linear polynomials. Then there exists a basis of $V$ in which $T$ is represented by a triangular matrix.


In point of view of matrix:
> [!theorem]
> Let $A$ be a square matrix whose characteristic polynomial factors has linear polynomials. Then, $A$ is similar to a triangular matrix

## Invariance

Let say we have a linear operator $T:V\to V$ and **subspace** of $V$ ($W$). Then $W$ is invariant under $T$ or $T-$invariant if for any $v\in W$, $T(v)\in W$.


## Invariant Direct Sum Decomposition

> [!theorem] First part
> Suppose $W_{1},\dots,W_{r}$ are subspaces of $V$. Suppose $B_{1},\dots,B_{r}$ are bases for $W_{1},\dots,W_{r}$ respectively. Then $V$ is the direct sum of $W_{i}$ if the union $\bigcup_{i=1}^{j}B_{i}$ is a basis of $V$.

From [[Complex Vector space#^e822c9]] , we know it is equivalent to the statement above.

> [!remark]
> These 2 statement are equivalent statement, it is just the spanning property is explicitly stated over here. 
> 
> - **Spanning:** $\mathcal{B}_1 \cup \dots \cup \mathcal{B}_r$ spans $V \iff V = W_1 + \dots + W_r$.
> - **Linear independence:** $\mathcal{B}_1 \cup \dots \cup \mathcal{B}_r$ is linearly independent $\iff$ the sum is **direct** ($W_1 \oplus \dots \oplus W_r$).
> 
> Put together: $\mathcal{B}_1 \cup \dots \cup \mathcal{B}_r$ is a **basis** (both spans AND linearly independent) of $V$ if and only if $V = W_1 \oplus \dots \oplus W_r$
> 

Now Suppose $T:V\to V$ is linear and $V$ is the direct sum of $T-$invariant subspaces $W_{1},\dots,W_{r}$ that is $T(W_{i})\subseteq W_{i}$ for $i=1,2,\dots,r$. 

> [!theorem] Second part
> Let $T_{i}$ denotes restriction of $T$ to $W_{i}$. Then $T$ is said to be **decomposable** into operators $T_{i}$ (or $T$ is said to be the direct sum of $T_{i}$ written $T=T_{1}\oplus\dots \oplus T_{r}$. Also, $W_{1},\dots,W_{r}$ are said to reduce $T$ or to form a **$T-$ invariant direct sum decomposition of $V$.**


Why we need first part of the theorem since it look like completely separate theorem?

- **You can't write a matrix without a basis of $V$:** The direct sum $V = W_1 \oplus \dots \oplus W_r$ is purely coordinate-free—it talks about subspaces, not bases. To turn $T = T_1 \oplus \dots \oplus T_r$ into a block-diagonal matrix, you need an explicit **ordered basis $\mathcal{B}$ of the whole space $V$**.
    
- **Glueing local bases into a global basis:** The first theorem gives you the legal bridge between the two worlds: if you pick a good basis $\mathcal{B}_i$ for each smaller subspace $W_i$ (later, these will be Jordan chains!), simply concatenating them ($\mathcal{B} = \mathcal{B}_1 \cup \dots \cup \mathcal{B}_r$) is guaranteed to form a valid basis for all of $V$

### What This Means Geometrically & Matrix-Wise

When $V = W_1 \oplus \dots \oplus W_r$ and each $W_i$ is **$T$-invariant**, $T$ never mixes vectors from different subspaces $W_i$ and $W_j$. Because of that, the matrix $[T]_{\mathcal{B}}$ splits into independent square blocks along the main diagonal, with **zeros everywhere else**:

$$[T]_{\mathcal{B}} = \begin{bmatrix} [T_1]_{\mathcal{B}_1} & 0 & \cdots & 0 \\ 0 & [T_2]_{\mathcal{B}_2} & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & [T_r]_{\mathcal{B}_r} \end{bmatrix}$$

- **Diagonalization** is the ideal case where every $W_i$ is $1$-dimensional (spanned by a single eigenvector), so each $[T_i]_{\mathcal{B}_i}$ is a $1 \times 1$ block $[\lambda_i]$.
    
- **Jordan Canonical Form** is what happens when $T$ doesn't have enough eigenvectors to break $V$ into $1$-dimensional invariant lines—instead, we break $V$ into the smallest possible $T$-invariant subspaces (called **generalized eigenspaces** or **cyclic subspaces**), turning each $[T_i]_{\mathcal{B}_i}$ into a clean **Jordan block**.

#### 1. Remember How Any Matrix $[T]_{\mathcal{B}}$ Is Built

Each **column** of $[T]_{\mathcal{B}}$ records what $T$ does to one basis vector from $\mathcal{B}$, expressed as coordinates in $\mathcal{B}$.

Specifically, if $\mathcal{B} = \{w_{11}, \dots, w_{1n_1}, \; w_{21}, \dots, w_{2n_2}, \; \dots, \; w_{r1}, \dots, w_{rn_r}\}$:

- The first $n_1$ columns correspond to applying $T$ to the basis vectors of $W_1$.
    
- The next $n_2$ columns correspond to applying $T$ to the basis vectors of $W_2$, and so on.
    
- Similarly, the rows are grouped into $n_1$ rows for $\mathcal{B}_1$-coordinates, $n_2$ rows for $\mathcal{B}_2$-coordinates, etc.
    

#### 2. Why the Off-Diagonal Blocks Are All $0$

Take any basis vector $w_{1j} \in \mathcal{B}_1 \subseteq W_1$. Because $W_1$ is **$T$-invariant** ($T(W_1) \subseteq W_1$), the output $T(w_{1j})$ stays completely inside $W_1$.

Therefore, when you write $T(w_{1j})$ as a linear combination of the entire basis $\mathcal{B}$, **only** the vectors from $\mathcal{B}_1$ are needed—every vector from $\mathcal{B}_2, \dots, \mathcal{B}_r$ gets a coefficient of $0$:

$$T(w_{1j}) = \underbrace{a_{1j} w_{11} + \dots + a_{n_1 j} w_{1n_1}}_{\text{entries inside } [T_1]_{\mathcal{B}_1}} + \underbrace{0 w_{21} + \dots + 0 w_{rn_r}}_{\text{all } 0\text{s below the first block}}$$

Those coefficients inside $W_1$ form a column of $[T_1]_{\mathcal{B}_1}$, while all the $0$s below it form the zero blocks in those first $n_1$ columns. The exact same thing happens for every $W_i$, isolating each $[T_i]_{\mathcal{B}_i}$ on the main diagonal.

## Jordan chain and Length of the chain

> [!definition]
> Start with a nonzero vector $v_k$ such that $N^k v_k = 0$ but $N^{k-1} v_k \neq 0$. The **Jordan chain** generated by $v_k$ is the ordered list of nonzero vectors produced by repeatedly applying $N$ until you hit $0$:
> 
> $$\mathcal{C} = (v_1, v_2, \dots, v_k) \quad \text{where } Nv_k = v_{k-1},\; Nv_{k-1} = v_{k-2},\; \dots,\; Nv_2 = v_1,\; Nv_1 = 0$$
> 
> Here $v_1 \neq 0$ is a true eigenvector, and $v_2, \dots, v_k$ are generalized eigenvectors. (Because $v_1, \dots, v_k$ are automatically linearly independent, $\operatorname{span}(\mathcal{C})$ forms a $k$-dimensional $T$-invariant cyclic subspace.)

**Length of the chain:** The positive integer **$k$**—the number of nonzero vectors in the chain. Equivalently, $k$ is:

1. The smallest power of $N$ that kills the top vector $v_k$ ($N^k v_k = 0$, $N^{k-1} v_k \neq 0$), and
    
2. The exact dimension $k \times k$ of the Jordan block $J_k(\lambda)$ that this chain produces

## Generalized Eigenspace $G(\lambda)$ and Cyclic Subspace $Z(v; T)$

> [!definition]
> For an eigenvalue $\lambda$ with $\text{AM}(\lambda) = m$, the generalized eigenspace is
> 
> $$G(\lambda) = \ker\big((T - \lambda I)^m\big) = \ker(N^m)$$
> 
> It collects **every** vector in $V$ that is eventually killed by some power of $N = T - \lambda I$.

- **In our $3 \times 3$ example ($\lambda = 2$):** Since $N^2 = (A - 2I)^2 = 0$, every vector in $\mathbb{C}^3$ satisfies $N^2 v = 0$, so $G(2) = \mathbb{C}^3$ (dimension $3$). It holds **both** Jordan blocks for $\lambda = 2$ inside one single space.

> [!definition] Cyclic Subspace $Z(v; T)$
> Starting from a **single** vector $v \neq 0$, the $T$-cyclic subspace generated by $v$ is the smallest $T$-invariant subspace containing $v$:
> 
> $$Z(v; T) = \operatorname{span}\{v, Tv, T^2v, \dots\} = \operatorname{span}\{v, Nv, N^2v, \dots\}$$
> 
> When $v = v_k \in G(\lambda)$ is the top vector of a Jordan chain $(v_1, \dots, v_k)$ of length $k$, its cyclic subspace is simply the span of that **one chain**:
> 
> $$Z = \operatorname{span}\{v_1, v_2, \dots, v_k\}$$

> [!remark]
> Jordan Chain form by a generator vector $v\in G(\lambda)$ is a basis for a cyclic subspace $Z(v;T)$

| **Property**              | **Generalized Eigenspace G(λ)**         | **Cyclic Subspace Z=span(Chain)**                                   |
| ------------------------- | --------------------------------------- | ------------------------------------------------------------------- |
| **Defined by**            | An **eigenvalue** $\lambda$             | A **single generator vector** $v_k$                                 |
| **Jordan correspondence** | **All** Jordan blocks sharing $\lambda$ | **One** single Jordan block $J_k(\lambda)$                          |
| **Decomposability**       | Splits further if $\dim \ker(N) > 1$    | **Indecomposable** (cannot split into smaller $T$-invariant pieces) |


---

# Jordan Block and Jordan Matrix

> [!definition] Jordan Block
> A **Jordan block** $J_k(\lambda)$ is a $k \times k$ upper-triangular square matrix associated with a single eigenvalue $\lambda$, built with three exact rules:
> 
> 1. **Main diagonal:** Every entry on the main diagonal is $\lambda$.
>     
> 2. **Super diagonal (the diagonal immediately above the main diagonal):** Every entry is $1$.
>     
> 3. **Everywhere else:** All other entries are $0$.
>     

For example, here is what Jordan blocks look like for sizes $k = 1, 2, 3$:

$$J_1(\lambda) = \begin{bmatrix} \lambda \end{bmatrix}, \qquad J_2(\lambda) = \begin{bmatrix} \lambda & 1 \\ 0 & \lambda \end{bmatrix}, \qquad J_3(\lambda) = \begin{bmatrix} \lambda & 1 & 0 \\ 0 & \lambda & 1 \\ 0 & 0 & \lambda \end{bmatrix}$$



> [!definition] Jordan matrix
> A Jordan matrix $J$ is a block diagonal matrix whose diagonal blocks are Jordan blocks:
> 
> $$
> \begin{align}
> J=J_{k_{1}}(\lambda_{1})\oplus J_{k_{2}}(\lambda_{2})\oplus \dots \oplus J_{k_{r}}(\lambda_{r})
> \end{align}
> $$


## What a Jordan Block Actually Does (The Operator View)

Connecting this right back to the block-diagonal theorem you just read: suppose $W_i$ is a $3$-dimensional $T$-invariant subspace with basis $\mathcal{B}_i = \{v_1, v_2, v_3\}$, and the restricted operator $T_i : W_i \to W_i$ has matrix $[T_i]_{\mathcal{B}_i} = J_3(\lambda)$.

Reading the three columns of $J_3(\lambda)$ tells us exactly how $T$ acts on that basis:

- **Column 1** $\begin{bmatrix} \lambda \\ 0 \\ 0 \end{bmatrix}$: $T(v_1) = \lambda v_1$ $\implies$ $(T - \lambda I)v_1 = 0$ (so $v_1$ is a true **eigenvector**!).
    
- **Column 2** $\begin{bmatrix} 1 \\ \lambda \\ 0 \end{bmatrix}$: $T(v_2) = v_1 + \lambda v_2$ $\implies$ $(T - \lambda I)v_2 = v_1$.
    
- **Column 3** $\begin{bmatrix} 0 \\ 1 \\ \lambda \end{bmatrix}$: $T(v_3) = v_2 + \lambda v_3$ $\implies$ $(T - \lambda I)v_3 = v_2$.
    

Notice the chain reaction: $(T - \lambda I)$ steps $v_3 \mapsto v_2 \mapsto v_1 \mapsto 0$. That is why $\{v_1, v_2, v_3\}$ is called a **Jordan chain** of **generalized eigenvectors**—each Jordan block corresponds to **one** true eigenvector ($v_1$) together with the chain of generalized eigenvectors anchored to it. (Precise count: [[#^ref-amgm|Quick Reference §1]].)

Note that there is only one true eigenvector $(v_{1})$, hence
$$
\dim \ker(T-\lambda I)=1
$$
So $\text{AM} = 3$ but $\text{GM} = 1$, giving exactly $1$ true eigenvector $(v_{1})$. See the generalized eigenspace [[Jordan Canonical Form#^8b5de0]].

## 0 on the superdiagonal = chain break in the full Jordan matrix

Inside **one** block every superdiagonal entry is $1$. But a matrix carrying **several** Jordan blocks has **$1$s and $0$s** on that same diagonal — and a $\mathbf{0}$ is exactly where one chain ends and a new, independent chain begins.

Compare what happens when you flip the second superdiagonal entry from $1$ to $0$:

| **One 3×3 Block (1 Chain of Length 3)** | **2×2 Block + 1×1 Block (2 Chains: Length 2 & Length 1)** |
| --- | --- |
| $J = \begin{bmatrix} \lambda & \mathbf{1} & 0 \\ 0 & \lambda & \mathbf{1} \\ 0 & 0 & \lambda \end{bmatrix}$ | $J' = \begin{bmatrix} \lambda & \mathbf{1} & 0 \\ 0 & \lambda & \mathbf{0} \\ 0 & 0 & \lambda \end{bmatrix}$ |
| Basis $\{v_1, v_2, v_3\}$ forms **one single chain**:<br><br>$v_3 \xrightarrow{N} v_2 \xrightarrow{N} v_1 \xrightarrow{N} 0$ | Basis $\{v_1, v_2,\, w_1\}$ splits into **two separate chains**:<br><br>Chain 1: $v_2 \xrightarrow{N} v_1 \xrightarrow{N} 0$<br><br>Chain 2: $w_1 \xrightarrow{N} 0$ |

So: **number of blocks = number of chains = $\dim\ker(N) = d_1$**, and each $0$ on the superdiagonal of $J$ is one seam between two blocks. (Full dictionary: [[#^ref-dict|Quick Reference §4]].)


## Algebraic multiplicity of root and power of $(T-\lambda I)$

For our $3 \times 3$ Jordan block $J_3(\lambda)$:

$$p(t) = \det\begin{bmatrix} t - \lambda & 1 & 0 \\ 0 & t - \lambda & 1 \\ 0 & 0 & t - \lambda \end{bmatrix} = (t - \lambda)^{\mathbf{3}}$$

Notice that because $J_3(\lambda)$ is upper triangular, its determinant is simply the product of its diagonal entries, so the exponent $3$ is literally $\text{AM}(\lambda)$.

We can defined a generalized eigenspace for $\lambda$ (Which is the domain of $J_{3}$ in this case): $\ker((J_{3}(\lambda)-\lambda I)^{3})$ , Why? 

$$N = J_3(\lambda) - \lambda I = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}$$
    
Each multiplication by $N$ steps a vector one rung down the Jordan chain ($v_3 \mapsto v_2 \mapsto v_1 \mapsto 0$), Each power shifts the $1$s up-right until $N^{3}=(J_3(\lambda) - \lambda I)^3 = 0$

Hence,
$$\dim \ker\big((J_3(\lambda) - \lambda I)^3\big) = \mathbf{3}$$
(This implies that the jordan block size is $3\times 3$) ^8b5de0

- **Why the exponent matches the polynomial:** In the characteristic polynomial factor $(t - \lambda)^3$, replacing the variable $t$ with the operator $T$ literally turns $(t - \lambda)^3$ into $(T - \lambda I)^3$.  By the **Cayley–Hamilton Theorem**, plugging $T$ into its own characteristic polynomial always gives the zero operator: $p(T) = (T - \lambda I)^3 = 0$. In that sense, $T$ is an **operator root** of the polynomial $p(t)$!

## The Discovery History

In the mid-1800s, mathematicians studying systems of linear differential equations ($x'(t) = Ax(t)$) and repeated transformations ($A^k$) realized that **diagonal matrices** made everything effortless—raising a diagonal matrix to a power or exponentiating it just means doing it entry-by-entry on the diagonal.

The crisis hit when they encountered **defective matrices**—matrices with repeated eigenvalues that were "missing" eigenvectors, such as:

$$A = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$$

No change of basis could ever make $A$ diagonal. So mathematicians asked a natural classification question: _If we cannot always reach a diagonal matrix, what is the **simplest possible** upper-triangular representative in each similarity class ($P^{-1}AP$)?_

### Jordan's Key Insight: Subtract Out the Eigenvalue

First, mathematicians broke the space into independent generalized eigenspaces—one for each distinct eigenvalue $\lambda$—so they could study a single eigenvalue at a time.

On a single generalized eigenspace for $\lambda$, every vector is eventually killed by $(T - \lambda I)^k = 0$. That allowed Jordan to split the operator into two parts:

$$T = \lambda I + N, \qquad \text{where } N = T - \lambda I$$

Because $\lambda I$ looks identical in **every** basis, the entire problem collapsed into classifying a **nilpotent** operator $N$—an operator whose powers eventually hit zero ($N^k = 0$).


To study one eigenvalue at a time, mathematicians needed to split the entire vector space $V$ into a **$T$-invariant direct sum** grouped by distinct eigenvalues $\lambda_1, \dots, \lambda_k$:

$$V = G(\lambda_1) \oplus G(\lambda_2) \oplus \dots \oplus G(\lambda_k)$$

where each **generalized eigenspace** $G(\lambda_i) = \ker\big((T - \lambda_i I)^{m_i}\big)$ collects all true and generalized eigenvectors belonging to $\lambda_i$.

### Why This Separates the Eigenvalues

1. **"Independent" means Direct Sum ($\oplus$):** Vectors from different generalized eigenspaces never overlap ($G(\lambda_i) \cap G(\lambda_j) = \{0\}$ for $\lambda_i \neq \lambda_j$), and together they span all of $V$. That means you can pick a basis for each $G(\lambda_i)$ independently and concatenate them into a global basis $\mathcal{B}$ of $V$.
See [[Jordan Canonical Form#^845749]] for more detail.

2. **Each $G(\lambda_i)$ is $T$-invariant:** Applying $T$ to any vector inside $G(\lambda_i)$ keeps it inside $G(\lambda_i)$. As your slide showed, this forces $[T]_{\mathcal{B}}$ into a block-diagonal matrix where each diagonal block $B_i$ belongs purely to a **single eigenvalue** $\lambda_i$:
    
    $$[T]_{\mathcal{B}} = \begin{bmatrix} B_1 & 0 & \cdots & 0 \\ 0 & B_2 & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & B_k \end{bmatrix}$$

Sketch of Proof:
, $(T - \lambda_i I)^{m_i}(Tv) = T\big((T - \lambda_i I)^{m_i}v\big) = T(0) = 0$,

Once $V$ is split this way, the eigenvalues never interact—you can zoom in on a single block $B_i$ (which only has one eigenvalue $\lambda_i$) and break it down further into Jordan blocks.

> [!question]
> Why mathematician split the space by define the number of times it hit 0 $N^{k}(v)=0$? Is it possible that a vector never hit 0 after applying many $N$?
> 
> Suppose a vector $v$ takes $k$ steps to reach $0$ (so $N^{k-1}v \neq 0$, but $N^k v = 0$). Then the $k$ vectors
> 
> $$v,\; Nv,\; N^2 v,\; \dots,\; N^{k-1}v$$
> 
> are **linearly independent**. Because an $n$-dimensional space $V$ cannot hold more than $n$ linearly independent vectors, $k$ can never exceed $n$—so if a vector is ever going to reach $0$, it _must_ finish in at most $n$ steps


### Split _Inside_ That Single $G(\lambda)$ (One Subspace per Jordan Block)

Even though $G(5)$ is **one** generalized eigenspace, it does not have to be a single Jordan block. Whenever the true eigenspace $E_5 = \ker(A - 5I)$ has dimension greater than $1$, that single generalized eigenspace $G(5)$ breaks down further into a direct sum of smaller $T$-invariant subspaces—one for each Jordan chain:

$$G(5) = \underbrace{\operatorname{span}(\text{Chain 1})}_{Z_1} \oplus \underbrace{\operatorname{span}(\text{Chain 2})}_{Z_2}$$

- Each $Z_i$ is called a **cyclic subspace**, and it cannot be broken down any further.
    
- Each $Z_i$ produces **one Jordan block**, so their number is $\dim \ker(A - 5I) = d_1$ — see [[#^ref-dict|Quick Reference §4]].

Detail and see in this question [[Jordan Canonical Form#^307211]]

The blocks are now fully determined, but nothing has been said about *which vectors* realise them. That is the other half of the story, and it is kept in one place only — **Part 2** of [[#Find Jordan Matrix J]].

# Conceptual Problem

## 1)**Block-Size Detective Work:**

^307211

Suppose a $4 \times 4$ complex matrix $A$ has characteristic polynomial $p(t) = (t - 5)^4$, and you compute $\dim \ker(A - 5I) = 2$.

- How many Jordan blocks does $A$ have?
- What are the possible combinations of block sizes? (And what extra kernel dimension would you compute to tell those possibilities apart?)

Solution:
- $\dim \ker(A - 5I) = 2$ means that the basis for the true eigenspace only consists 2 vector. Because each Jordan block contributes **1** true eigenvector, having $2$ linearly independent true eigenvectors directly guarantees **2 Jordan blocks**. (The **generalized eigenspace** is $\ker((A - 5I)^4)$, which has dimension $4$—matching the $4 \times 4$ size of $A$).
- Since $A$ is $4\times 4$, it follow that it have 2 Jordan block? (but why only one $\lambda$) Because there is only one distinct eigenvalue $\lambda = 5$, there is only **one** generalized eigenspace: $G(5) = \mathbb{C}^4$. The eigenvalue alone cannot separate the two blocks. 
- Instead, what keeps the two Jordan blocks inside $G(5)$ from overlapping is that we anchor each chain to a **different, linearly independent true eigenvector** inside $\ker(A - 5I)$!

Suppose $\dim \ker(A-5I)=2$, and we pick 2 linearly independent true eigenvectors $u_{1},w_{1}\in \ker(A-5I)$ .

Now suppose we build 2 chain of length 2 on top of them, where $N=A-5I$:
- **Block 1:** $\{u_1, u_2\}$ with $N u_2 = u_1$ and $N u_1 = 0$.
- **Block 2:** $\{w_1, w_2\}$ with $N w_2 = w_1$ and $N w_1 = 0$.

Consider the vector equation below
$$
c_{1}u_{1}+c_{2}u_{2}+d_{1}w_{1}+d_{2}w_{2}=0
$$
Now we apply $N$ to both sides of that equation
$$
\begin{align}
N(c_{1}u_{1}+c_{2}u_{2}+d_{1}w_{1}+d_{2}w_{2})&=N(0) \\
c_{1}N(u_{1})+c_{2}N(u_{2})+d_{1}N(w_{1})+d_{2}N(w_{2})&= 0 \\
0+c_{2}u_{1}+0+d_{2}w_{1}&=0
\end{align}
$$

Since $u_{1}$ and $w_{1}$ are chosen to be linearly independent true eigenvectors, Hence, $c_{2}=0$ and $d_{2}=0$

Substitute $c_{2}=0$ and $d_{2}=0$ back into the equation, we have
$$
\begin{align}
c_{1}u_{1}+d_{1}w_{1}=0
\end{align}
$$
which implies that $c_{1}=0$ and $d_{1}=0$.

- With 2 Jordan blocks whose sizes add up to $4$, the only possibilities are **$3 + 1$** or **$2 + 2$** — and one extra nullity, $\dim \ker((A - 5I)^2)$, separates them ($3$ vs. $4$). The $d_2$ bookkeeping is worked out in [[#^ref-check|Quick Reference §5]].

- Up to block ordering ($3 + 1$ and $1 + 3$ are the same JCF under a basis permutation), the two cases are:

- **Case A ($3 + 1$):** One $3 \times 3$ block (chain $u_3 \xrightarrow{N} u_2 \xrightarrow{N} u_1 \xrightarrow{N} 0$) and one $1 \times 1$ block ($w_1 \xrightarrow{N} 0$).
   
- **Case B ($2 + 2$):** Two $2 \times 2$ blocks ($u_2 \xrightarrow{N} u_1 \xrightarrow{N} 0$ and $w_2 \xrightarrow{N} w_1 \xrightarrow{N} 0$).



Note that a matrix can have many different JCF in the sense of equality of matrix (we can choose difference order).The matrix

$$J_{\text{A}} = \begin{bmatrix} 5 & 1 & 0 & 0 \\ 0 & 5 & 1 & 0 \\ 0 & 0 & 5 & 0 \\ 0 & 0 & 0 & 5 \end{bmatrix} \quad \text{and} \quad J_{\text{B}} = \begin{bmatrix} 5 & 0 & 0 & 0 \\ 0 & 5 & 1 & 0 \\ 0 & 0 & 5 & 1 \\ 0 & 0 & 0 & 5 \end{bmatrix}$$

are literally not the same matrix ($J_{\text{A}} \neq J_{\text{B}}$ because the $1$s sit in different positions). But they are still in the same equivalence class

**Same similarity class:** Because changing the order of basis vectors is just a change of basis, the two matrices are automatically similar ($J_{1+3} = P^{-1} J_{3+1} P$). By convention, textbooks usually list larger blocks first ($3+1$), so we don't count $1+3$ as a separate possibility.

## 2) **Inside a Jordan Chain:**

Suppose $\{v_1, v_2, v_3\}$ is a Jordan chain for eigenvalue $\lambda = 3$, meaning $(T - 3I)v_3 = v_2$, $(T - 3I)v_2 = v_1$, and $(T - 3I)v_1 = 0$.

- Which vector(s) in this list are **true eigenvectors** of $T$?
- If you apply $T$ directly to $v_2$, what linear combination of $v_1, v_2, v_3$ do you get?

Solution:
- $v_{1}$ is the true eigenvector and other 2 is generalized eigenvector

- $[N(v_{2})]_{B}=\begin{bmatrix}1 & 0 & 0\end{bmatrix}^{T}$ which corresponding to the second column of matrix of $N$ (Nilpotent operator). But in this question it want $T(v_{2})$ rather then $N(v_{2})$, hence
$$
\begin{align}
(T-3I)v_{2}&=v_{1} \\
T(v_{2})-3Iv_{2}&=v_{1} \\
T(v_{2})&=v_{1}+3v_{2}
\end{align}
$$

Thus, the second column of $T$ in JCF is $\begin{bmatrix}1 & 3 & 0 \end{bmatrix}^{T}$ where $3=\lambda$ and super diagonal is $1$



## 3) **Why Concatenating Chains Works:**

^845749

Suppose $V = G(\lambda_1) \oplus G(\lambda_2)$ splits into two generalized eigenspaces, and you find a Jordan chain basis $\mathcal{B}_1$ for $G(\lambda_1)$ and $\mathcal{B}_2$ for $G(\lambda_2)$.

- Why is $\mathcal{B}_1 \cup \mathcal{B}_2$ guaranteed to be a valid basis for all of $V$, and what ensures there are zero entries in the top-right and bottom-left blocks of $[T]_{\mathcal{B}_1 \cup \mathcal{B}_2}$?

Proof $V = G(\lambda_1) \oplus G(\lambda_2)$:
To prove $V = G(\lambda_1) \oplus G(\lambda_2)$ (where $p(t) = (t - \lambda_1)^{m_1}(t - \lambda_2)^{m_2}$ with $\lambda_1 \neq \lambda_2$), we need two things:

1. **Zero overlap:** $G(\lambda_1) \cap G(\lambda_2) = \{0\}$.
2. **Full span:** Every $v \in V$ can be written as $v = u + w$ with $u \in G(\lambda_1)$ and $w \in G(\lambda_2)$.

> [!theorem] Lemma: Bezout's identity for polynomials
> If 2 polynomial factors $f_{1}(t)$ and $f_{2}(t)$ share no common roots, then $gcd(f_{1},f_{2})=1$. Therefore, there exists polynomials $q_{1}(t)$ and $q_{2}(t)$ such that:
> 
> $$q_1(t)f_{1}(t) + q_2(t)f_{2}(t) = 1$$
> [[Bezout's identity]]

Hence, we have 
$$q_1(t)(t - \lambda_1)^{m_1} + q_2(t)(t - \lambda_2)^{m_2} = 1$$

Plug the operator $T$ in for $t$, and apply both sides to any vector $v \in V$:

$$\underbrace{q_1(T)(T - \lambda_1 I)^{m_1} v}_{w} + \underbrace{q_2(T)(T - \lambda_2 I)^{m_2} v}_{u} = I(v) = v$$

- **First term ($w = q_1(T)(T - \lambda_1 I)^{m_1}v$):** It already carries $(T - \lambda_1 I)^{m_1}$, so it is **missing** $(T - \lambda_2 I)^{m_2}$. When you multiply it by $(T - \lambda_2 I)^{m_2}$, both factors come together to form $p(T) = 0$ (By Cayley-Hamilton Theorem)—meaning $w$ gets killed by $(T - \lambda_2 I)^{m_2}$, which is the definition of belonging to **$G(\lambda_2)$** (where we named vectors $w$).
- **Second term ($u = q_2(T)(T - \lambda_2 I)^{m_2}v$):** It already carries $(T - \lambda_2 I)^{m_2}$, so it is **missing** $(T - \lambda_1 I)^{m_1}$.

Note that  any two **polynomials in the exact same operator $T$**—like $f(T)$ and $g(T)$—**always commute** ($f(T)g(T) = g(T)f(T)$), because every term in both polynomials is built strictly out of **powers of $T$** and **the identity operator $I$**.

Thus, using second term as example
$$
\begin{align}
(T-\lambda_{1}I)^{m_{1}} \cdot q_{2}(T) \cdot (T-\lambda_{2}I)^{m_{2}}v&= q_{2}(T)(T-\lambda_{1}I)^{m_{1}}(T-\lambda_{2}I)^{m_{2}}v \\
&=0
\end{align}
$$
(By Cayley-Hamilton Theorem)

Show $G(\lambda_{1})\cap G(\lambda_{2})=\{  0 \}$:
Suppose $x\in G(\lambda_{1})\cap G(\lambda_{2})$ meaning **both** $(T - \lambda_1 I)^{m_1}x = 0$ and $(T - \lambda_2 I)^{m_2}x = 0$ hold at the same time and plug $x$ into that same Bezout's identity:

$$q_1(T)(T - \lambda_1 I)^{m_1}x + q_2(T)(T - \lambda_2 I)^{m_2}x = x$$

Now the left hand side collapse to $0$, hence
$$
\begin{align}
x=0 \tag*{$\blacksquare$}
\end{align}
$$

Proof linearly independent:
Let $B_{1}=\{ u_{1},\dots,u_{p} \}$ and $B_{2}=\{ w_{1},\dots,w_{q} \}$. Consider the vector equation below

$$
\begin{align}
\underbrace{(a_1 u_1 + \dots + a_p u_p)}_{u \,\in\, G(\lambda_1)} + \underbrace{(b_1 w_1 + \dots + b_q w_q)}_{w \,\in\, G(\lambda_2)} &= 0 \\
a_{1}u_{1}+\dots+a_{p}u_{p}&=-b_{1}w_{1}-\dots-b_{q}w_{q}
\end{align}
$$

Since $G(\lambda_{1})\cap G(\lambda_{2})=\{ 0 \}$, it follow that both side are zero, and since $\{ u_{1},\dots,u_{p} \}$ and $\{ w_{1},\dots,w_{q} \}$ are basis, it follow that
$$
\begin{align}
a_{1}=\dots=a_{p}=b_{1}=\dots=b_{q}=0 \tag*{$\blacksquare$}
\end{align}
$$

Since $V = G(\lambda_1) + G(\lambda_2)$, every $v \in V$ splits as $v = u + w$, so $\mathcal{B}_1 \cup \mathcal{B}_2$ automatically spans $V$ as well.

Since $G(\lambda_{1})$ and $G(\lambda_{2})$ are $T$-invariant, hence for any $u_{1}\in G(\lambda_{1})$ and $w_{1}\in G(\lambda_{2})$, we have $T(u_{1})\in G(\lambda_{1})$ and $T(w_{1})\in G(\lambda_{2})$ leaving zero entries in the bottom-left and top-right blocks of $[T]_{\mathcal{B}_1 \cup \mathcal{B}_2}$.

# Find Jordan Matrix $J$

Finding the Jordan Canonical Form of an $n \times n$ matrix $A$ splits into two parts: finding the **Jordan matrix $J$** (which only requires eigenvalues and nullities), and—if required—finding the **change-of-basis matrix $P$** such that $A = PJP^{-1}$.

Every nullity count below is justified in the [[#Quick Reference: Blocks, Multiplicities & Nullities|Quick Reference]] at the end of this note: §1–§3 for block sizes, §4 for the vectors.

### Part 1: Find the Jordan Matrix $J$

1. **Find the eigenvalues and algebraic multiplicities:**
    
    Compute $p(t) = \det(tI - A) = (t - \lambda_1)^{m_1} \cdots (t - \lambda_r)^{m_r}$.
    
    Each $m_i$ is the sum of the sizes of all Jordan blocks for $\lambda_i$.
    
2. **Count the block sizes for each $\lambda_i$ using nullities:**
    
    Set $N_i = A - \lambda_i I$ and compute $d_k = \dim \ker(N_i^k)$ for $k = 1, 2, 3, \dots$ until $d_k = m_i$.
    
    Because $N_i^k$ kills the bottom $k$ vectors of every chain, each jump $d_k - d_{k-1}$ counts **how many blocks have size $\ge k$** (derivation: [[#^ref-jumps|Quick Reference §3]]):
    
    - Blocks of size $\ge 1$: $d_1$
        
    - Blocks of size $\ge 2$: $d_2 - d_1$
        
    - Blocks of size $\ge k$: $d_k - d_{k-1}$
        
    
    _(Notice how this matches your $4 \times 4$ problem with $d_1 = 2$: when $d_2 = 3$, there are $3 - 2 = 1$ block of size $\ge 2$ and $4 - 3 = 1$ block of size $\ge 3$, giving $3 + 1$; when $d_2 = 4$, there are $4 - 2 = 2$ blocks of size $\ge 2$, giving $2 + 2$.)_
    
3. **Assemble $J$:**
    
    Write down the Jordan blocks $J_s(\lambda_i)$ along the main diagonal in any chosen order.
    

### Part 2: Find the Change-of-Basis Matrix $P$ (if needed)

Part 1 fixes the **shape** of $J$ from nullities alone, without ever touching a vector. Part 2 runs the reverse direction: now that you know a block of size $k$ exists, you must produce $k$ concrete vectors obeying $N_i v_j = v_{j-1}$. Both methods below build exactly that — they differ only in **which end of the chain you start from**.

Work from the **longest chain down to the shortest**, so a short chain cannot steal a vector a long chain still needs:

1. **Pick a top vector:** For a block of size $k$, choose $v_k \in \ker(N_i^k)$ that is **not** in $\ker(N_i^{k-1})$ (and linearly independent of every chain already built) — the ladder this rests on is [[#^ref-ladder|Quick Reference §2]].

2. **Generate the chain downward:** Repeatedly apply $N_i$:

    $$v_{k-1} = N_i v_k, \quad v_{k-2} = N_i^2 v_k, \quad \dots, \quad v_1 = N_i^{k-1} v_k$$

3. **Stack into $P$:** Place each chain as columns of $P$ in bottom-to-top order $\begin{bmatrix} v_1 & v_2 & \cdots & v_k \end{bmatrix}$, so the column order matches the block order in $J$. Then $P$ is the change-of-basis matrix $[I]_{\mathcal{E} \leftarrow \mathcal{B}}$ from the Jordan basis $\mathcal{B} = \bigcup_{i=1}^{n}B_{i}$ to the standard basis $\mathcal{E}$, and $[T]_{\mathcal{B}} = P^{-1}AP = J$.

#### Two ways to run steps 1–2: Method 2 (top-down) vs Method 1 (bottom-up)

**Method 2 — top-down (the default).** Pick a vector that survives $k-1$ steps, then let $N$ walk it down:

$$v_k \xrightarrow{\;N\;} v_{k-1} \xrightarrow{\;N\;} \cdots \xrightarrow{\;N\;} v_1 \xrightarrow{\;N\;} 0$$

Concretely, on a nilpotent $N$ with $N^3 = 0$ in a $3$-dimensional space, choose $v$ with $N^2v \neq 0$ and take the ordered basis

$$\mathcal{B} = \{N^2 v,\; Nv,\; v\} = \{v_1, v_2, v_3\}$$

Applying $N$ to each basis vector gives $N(v_1) = N^3v = \mathbf{0}$, $N(v_2) = N^2v = \mathbf{v_1}$, $N(v_3) = Nv = \mathbf{v_2}$ — literally the three columns of $J_3(0)$. See [[212 Tutorial7#^6b689f]].

**Method 1 — bottom-up (the shortcut when $\text{GM}(\lambda) = 1$).** Start from the true eigenvector $v_1$ and solve the nonhomogeneous systems upward:

$$Nv_2 = v_1, \qquad Nv_3 = v_2, \qquad \dots$$

See [[212 Tutorial7#^815e6b]].

> [!tip] Which method to use
> - **Use Method 1 when $\text{GM}(\lambda) = 1$** (e.g. Example 77 or Example 80): you already row-reduced $N = A - \lambda I$ to get $v_1$, and with only one eigenvector direction $v_1$ is *guaranteed* to lie in $\operatorname{im}(N)$ — so solving upward never hits an inconsistent system, and you never compute $N^2$ or $N^3$.
> - **Use Method 2 when $\text{GM}(\lambda) \ge 2$ and some block has size $\ge 2$** (e.g. Example 79): you have to compute $N^2$ anyway to get the block sizes, and an arbitrary eigenvector from $\ker(N)$ risks an inconsistent system in Method 1. Method 2 lets you pick $v_k \in \ker(N^k) \setminus \ker(N^{k-1})$ and multiply downward with zero guesswork.

> [!warning] Pick $v_k$ from the right $\ker(N_i^k)$
> **In plain words:** if $A$ has more than one generalized eigenspace, each chain must be built **inside its own** $\ker(N_i^k)$. Take a vector from the whole space and you may grab one belonging to another eigenvalue — then $N_i^k$ never kills it, and no chain forms.
>
> The shortcut "pick almost any vector, apply $N$ top-down" is only safe when **all of $V$ is one eigenvalue's space** (so $N^k = 0$ everywhere).
>
> Example: $A$ with $\lambda = 2$ and $\lambda = -1$. On $\ker(A+I)$, $N = A-2I$ multiplies by $-1-2 = -3$, so it is **not** nilpotent there. The guess $v_2 = \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix}$ contains a piece $-\begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} \in \ker(A+I)$, so $N^2 v_2 = (-3)^2\left(-\begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix}\right) = \begin{bmatrix} -9 \\ 0 \\ -9 \end{bmatrix} \neq \mathbf{0}$.
>(Detail [[212 Tutorial7#^188b77]])
> So: compute $N^2$ first, find a basis for $\ker(N^2)$, then pick $v_2$ from it.

^387030

> [!question] Why do the chains become the *columns* of $P$?
> Matrix-multiplication check: multiplying $P^{-1}AP = J$ on the left by $P$ gives $AP = PJ$. Writing $P = \begin{bmatrix} u_1 & \cdots & u_n \end{bmatrix}$, the left side is $\begin{bmatrix} Au_1 & \cdots & Au_n \end{bmatrix}$ and the right side forms $\lambda u_1$, $u_1 + \lambda u_2$, etc.—which holds column-by-column **if and only if** the columns of $P$ satisfy the exact Jordan chain equations of each cyclic subspace.

### Example 

Consider a $3\times 3$ matrix $A$ with $p(t)=(t-2)^{3}$, $\dim \ker(A-2I)=2$, and $\dim \ker((A-2I)^{2})=3$

Step 1: Find $JCF(A)$
Let $N_{2}=A-2I$. Then we have $\dim \ker(N_{2})=2$ and $\dim \ker(N_{2}^{2})=3$. 

From $\dim \ker(N_{2})=2$, we know that there exist 2 Jordan Block. By the procedure, block of size $\geq 2$: $3-2=1$

Since $A$ is a $3\times 3$ matrix. Hence 1 Jordan block with size $2\times 2$ and 1 with size $1\times 1$ .$(2+1)$ combination. Thus 

$$
\begin{align}
JCF(A)&= \begin{bmatrix}
2 & 1 & 0 \\
0 & 2 & 0 \\
0 & 0 & 2
\end{bmatrix}
\end{align}
$$
we obtained $JCF(A)$ by placing $J_{2}(2)$ in top-left and $J_{1}(2)$ in the bottom-right.

Step 2: Find the Jordan basis $\mathcal{B}$ (this is Method 2, top-down)
Here $N = A - 2I = \begin{bmatrix} -1 & 1 & 0 \\ -1 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix}$, and $N^2 = 0$, so $\ker(N^2) = \mathbb{C}^3$ — only one eigenvalue, so the shortcut is safe.

We need to find basis for $\ker(N^{2})$:
We want $P = \begin{bmatrix} v_1 & v_2 & w_1 \end{bmatrix}$ such that $A = PJP^{-1}$, where:

- $\{v_1, v_2\}$ is the length-$2$ chain for the $2 \times 2$ block ($Nv_2 = v_1$ and $Nv_1 = 0$),
- $\{w_1\}$ is the length-$1$ chain for the $1 \times 1$ block ($Nw_1 = 0$, linearly independent of $v_1$).

To build the length-2 chain $\{ v_{1},v_{2} \}$, pick any simple vector $v_{2}\in \ker(N^{2})=\mathbb{C}^{3}$ such that $v_{2}\not\in \ker(N)$ (meaning $N{v_{2}} \neq 0$)

Let $v_{2}=e_{1}= \begin{bmatrix}1 \\  0 \\  0\end{bmatrix}$ , then
$$
\begin{align}
Nv_{2}&= \begin{bmatrix}
-1 & 1 & 0 \\
-1 & 1 & 0 \\
0 & 0 & 0
\end{bmatrix} \begin{bmatrix}
1 \\
0 \\
0
\end{bmatrix} \\
&= \begin{bmatrix}
-1 \\
-1 \\
0
\end{bmatrix}
\end{align}
$$

 and notice that
 $$
 \begin{align}
 Nv_{1}&= \begin{bmatrix}
 -1 & 1 & 0 \\
 -1 & 1 & 0 \\
 0 & 0 & 0
 \end{bmatrix} \begin{bmatrix}
 -1 \\
 -1 \\
 0
 \end{bmatrix} \\
 &= \begin{bmatrix}
 0 \\
 0 \\
 0
 \end{bmatrix}
 \end{align}
 $$
Hence, $(v_{1},v_{2})=\left( \begin{bmatrix}-1 \\  -1 \\  0\end{bmatrix}, \begin{bmatrix}1 \\  0 \\  0\end{bmatrix} \right)$ is a valid length-2 Jordan Chain for the $2\times 2$ block.

Now we need one vector $w_1$ for the $1 \times 1$ block such that:

1. $w_1 \in \ker(N)$ (so $Nw_1 = 0$), and
2. $w_1$ is **linearly independent** of $v_1 = \begin{bmatrix} -1 \\ -1 \\ 0 \end{bmatrix}$ (so the second chain does not overlap with the first).

Let $w_{1}= \begin{bmatrix}0 \\  0 \\  1\end{bmatrix}$ which gives $Nw_{1}= \begin{bmatrix}0 \\  0 \\  0\end{bmatrix}$ and also linear independent of $v_{1}$.

Stacking the chains in bottom-to-top order gives your change-of-basis matrix:

$$P = \begin{bmatrix} v_1 & v_2 & w_1 \end{bmatrix} = \begin{bmatrix} -1 & 1 & 0 \\ -1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$
 Quick Verification ($AP = PJ$)

- **Left-hand side ($AP$):**
    
    $$AP = \begin{bmatrix} 1 & 1 & 0 \\ -1 & 3 & 0 \\ 0 & 0 & 2 \end{bmatrix} \begin{bmatrix} -1 & 1 & 0 \\ -1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} -2 & 1 & 0 \\ -2 & -1 & 0 \\ 0 & 0 & 2 \end{bmatrix}$$
    
- **Right-hand side ($PJ$):**
    
    $$PJ = \begin{bmatrix} -1 & 1 & 0 \\ -1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix} = \begin{bmatrix} -2 & 1 & 0 \\ -2 & -1 & 0 \\ 0 & 0 & 2 \end{bmatrix}$$
    

Since $\det(P) = 1 \neq 0$, $P$ is invertible and $P^{-1}AP = J$.

---

# Quick Reference: Blocks, Multiplicities & Nullities

Everything about **how many** Jordan blocks there are, **how big** they are, and **how to read both off nullities** — collected in one place. Fix one eigenvalue $\lambda$, let $N = A - \lambda I$, and write
$$d_k = \dim \ker(N^k), \qquad d_0 = 0$$
and let $m = \text{AM}(\lambda)$, $g = \text{GM}(\lambda)$ be the algebraic and geometric multiplicities of $\lambda$.

> [!abstract] TL;DR
> - $d_1 = \dim \ker(N)$ = **number of blocks** = $\text{GM}(\lambda)$.
> - $d_m = \dim \ker(N^m) = \dim G(\lambda)$ = **total size of all blocks** = $\text{AM}(\lambda)$.
> - Number of blocks of size $\ge k$ is $d_k - d_{k-1}$.
> - Largest block size = the least $r$ with $d_r = \text{AM}(\lambda)$.
> - Each block carries exactly **one** true eigenvector, sitting at the bottom of its chain.

## 1. AM and GM

^ref-amgm

$$\text{AM}(\lambda) = m = \dim G(\lambda), \qquad \text{GM}(\lambda) = g = \dim \ker(N)$$
Note that $G(\lambda)=\ker((T-\lambda I)^{m})=\ker(N^{m})$ while $\ker(N)=\ker(T-\lambda I)$ which is the ordinary eigenspace.

> [!theorem] Precise statement
> For an eigenvalue $\lambda$ of $A$, with $N = A - \lambda I$:
> 1. $\text{AM}(\lambda) = \dim G(\lambda)$ = the **sum of the sizes** of all Jordan blocks for $\lambda$;
> 2. $\text{GM}(\lambda) = \dim \ker(N)$ = the **number of** Jordan blocks for $\lambda$;
> 3. $1 \le \text{GM}(\lambda) \le \text{AM}(\lambda)$;
> 4. $\text{GM}(\lambda) = \text{AM}(\lambda)$ for every eigenvalue $\lambda$ $\iff$ every block is $1\times1$ $\iff$ $A$ is diagonalizable.

Why (2) holds: **each block contributes exactly one true eigenvector** — its bottom vector $v_1$, the only column of the block with no $1$ above it. So counting eigenvectors counts blocks.

## 2. The nullity ladder

^ref-ladder

Kernels only ever grow, and they grow in steps that stop at $m$:
$$\{0\} = \ker(N^0) \subseteq \ker(N) \subseteq \ker(N^2) \subseteq \cdots \subseteq \ker(N^r) = \ker(N^{r+1}) = \cdots = G(\lambda)$$
hence
$$0 = d_0 < d_1 < d_2 < \cdots < d_r = d_{r+1} = \cdots = m$$

- **Why $\ker(N^k) \subseteq \ker(N^{k+1})$:** if $N^k v = 0$ then $N^{k+1}v = N(N^k v) = N(0) = 0$. Once a vector dies it stays dead.
- **Why the ladder stops for good:** if $d_k = d_{k+1}$ then $\ker(N^k) = \ker(N^{k+1})$, and applying $N$ again gives $\ker(N^{k+1}) = \ker(N^{k+2})$ — the dimensions can never increase again. So you may **stop computing** the moment $d_k = m$.
- **$r$ = size of the largest block**, and $r \le m \le n$.
- The two ends are the two multiplicities: $d_1 = g$ and $d_r = m$.
[[212 Tutorial7#^ccd9d1]]

## 3. Reading block sizes off $d_k$

^ref-jumps

Since $N^k$ kills the bottom $k$ vectors in each Jordan chain (or the whole chain if its size $s_j \le k$), the total nullity is $d_k = \dim \ker(N^k) = \sum_j \min(s_j, k)$. Therefore, each jump $d_k - d_{k-1}$ equals the number of Jordan blocks of size $\ge k$.

- **$s_j$**: The size (height) of the $j$-th Jordan block for $\lambda$. For example, if $\lambda$ has one $3 \times 3$ block and one $1 \times 1$ block, then $s_1 = 3$ and $s_2 = 1$.
    
- **$d_k$**: The nullity of $N^k$, i.e., $d_k = \dim \ker(N^k)$ (with $d_0 = 0$). This is the total number of basis vectors killed within $k$ steps of applying $N$.
    
- **$\min(s_j, k)$**: The smaller of $s_j$ and $k$. If a chain has height $s_j$, applying $N^k$ kills **at most** all $s_j$ vectors in that chain (if $k \ge s_j$), or only its bottom $k$ vectors (if $k < s_j$).
    
- **$\sum_j \min(s_j, k)$**: Add up how many vectors get killed inside Block 1, plus Block 2, plus Block 3, etc.
    
- **$d_k - d_{k-1}$**: How many _new_ basis vectors get killed at step $k$ that were not already killed at step $k-1$.


| Question | Answer |
| --- | --- |
| How many blocks in total? | $d_1$ |
| How many blocks of size $\ge k$? | $d_k - d_{k-1}$ |
| How many blocks of size **exactly** $k$? | $(d_k - d_{k-1}) - (d_{k+1} - d_k) = 2d_k - d_{k-1} - d_{k+1}$ |
| Largest block size? | least $r$ with $d_r = m$ |
| Consistency check | $\sum_{k \ge 1} \#\{\text{blocks of size} \ge k\} = m$ |

## 4. Block ↔ chain ↔ vector dictionary

^ref-dict

| Object | How many for one $\lambda$ | Size / dimension |
| --- | --- | --- |
| Jordan block $J_k(\lambda)$ | $g$ blocks | $k \times k$ |
| Jordan chain | $g$ chains (one per block) | length $k$ |
| Cyclic subspace $Z$ | $g$ of them | $\dim Z = k$ |
| True eigenvector | exactly **1 per block** ($v_1$, at the bottom) | — |
| Generalized eigenspace $G(\lambda)$ | $1$ per distinct eigenvalue | $\dim G(\lambda) = m$ |

- Chain length = block size = the smallest $k$ with $N^k v_k = 0$ and $N^{k-1}v_k \neq 0$.
- Chain length is always $\le n$ (an $n$-dimensional space cannot hold $n+1$ independent vectors $v, Nv, \dots, N^{n}v$).
- Sizes add up: $\sum$ chain lengths $= m = \dim G(\lambda)$.
- Inside one $G(\lambda)$: $G(\lambda) = Z_1 \oplus \cdots \oplus Z_g$ — one cyclic subspace per block.
- In the full matrix $J$: a $1$ on the superdiagonal **links** a chain, a $0$ **seams** two blocks. So the number of maximal runs of $1$s is $g$.

## 5. Worked mini-check

^ref-check

$A$ is $4 \times 4$ with $p(t) = (t-5)^4$ and $d_1 = \dim\ker(A-5I) = 2$.

- $2$ blocks, sizes summing to $4$ → only $3+1$ or $2+2$.
- If $d_2 = 3$: blocks of size $\ge 2$ is $3 - 2 = 1$; blocks of size $\ge 3$ is $4 - 3 = 1$ → one $3\times 3$ and one $1\times1$, i.e. $3+1$.
- If $d_2 = 4$: blocks of size $\ge 2$ is $4 - 2 = 2$; blocks of size $\ge 3$ is $4 - 4 = 0$ → two $2\times2$, i.e. $2+2$.

So **one extra nullity** $d_2$ is what separates the two possible JCFs.

These facts are applied in [[#Find Jordan Matrix J]] — Part 1 uses §1–§3 to get the block sizes, Part 2 uses §4 to build the vectors.