## Equivalence Relation
An equivalence relation on set $X$ is a binary relation $\sim$ that generalizes the idea of "sameness" or "being on the same category". To qualify as an equivalence relation, $\sim$ must satisfy three axioms for all elements $a,b,c\in X$:
1) Reflexivity $a\sim a$ (every element is equivalent to itself)
2) Symmetry: If $a\sim b$, then $b\sim a$ (order does not matter)
3) Transitivity: If $a\sim b$ and $b\sim c$, then $a\sim c$

![[Pasted image 20261209163731.png]]

Equivalence classes partition a set into disjoint subsets.

### The Fundamental Theorem of Equivalence Relations

The entire reason mathematicians care about proving those three axioms is that **any equivalence relation on a set $X$ automatically partitions $X$ into disjoint, non-empty subsets called equivalence classes**.

For any element $a \in X$, its **equivalence class** is the set of all elements equivalent to $a$:

$$[a] = \{ x \in X \mid x \sim a \}$$

Because of the three axioms:

- **Every element belongs to a class** (by **Reflexivity**, $a \in [a]$).
    
- **No two distinct classes overlap** (by **Symmetry** and **Transitivity**, if $[a] \cap [b] \neq \emptyset$, then $[a] = [b]$).
    

In short, an equivalence relation slices a messy set into clean, non-overlapping buckets where elements inside the same bucket are considered "identical" for whatever property you care about.

### Everyday & Mathematical Examples

- **Equality ($=$) on $\mathbb{R}$:** The strictest equivalence relation—each equivalence class $[a] = \{a\}$ contains only a single element.
    
- **Congruence Modulo $3$ ($a \equiv b \pmod 3$) on $\mathbb{Z}$:** Two integers are related if they leave the same remainder when divided by $3$. This partitions all of $\mathbb{Z}$ into exactly three equivalence classes:
    
    - $[0] = \{\dots, -6, -3, 0, 3, 6, \dots\}$
        
    - $[1] = \{\dots, -5, -2, 1, 4, 7, \dots\}$
        
    - $[2] = \{\dots, -4, -1, 2, 5, 8, \dots\}$
        
- **Row Equivalence on Matrices:** Two matrices $A, B$ are row-equivalent if one can be obtained from the other via elementary row operations. Its equivalence classes have a unique canonical representative: the **Reduced Row Echelon Form (RREF)**.

### Connecting Back to Matrix Similarity ($A \sim B$)

When you proved Questions 1–3, you proved that **similarity partitions $M_{n \times n}(\mathbb{F})$ into disjoint similarity classes**:

$$[A] = \{ P^{-1} A P \mid P \in \operatorname{GL}_n(\mathbb{F}) \}$$

1. **What lives inside one bucket $[A]$?** Every matrix in $[A]$ is a different coordinate snapshot of the **exact same linear operator** $T: V \to V$ viewed through different bases.
    
2. **Invariants:** Properties like determinant, trace, rank, eigenvalues, and characteristic polynomial are constant across the entire bucket $[A]$—which is why we call them _similarity invariants_.
    
3. **Canonical Representatives:** Just as RREF is the cleanest representative for row equivalence, **Diagonal Matrices** (when $A$ is diagonalizable) or **Jordan Canonical Form** (in general) serve as the cleanest representative inside a similarity class $[A]$.


## Similarity of linear operator and equivalence
^e8e43d
### 1. The Coordinate-Free Definition (Linear Operators $T, S: V \to V$)

For two linear operators $T, S: V \to V$ on a vector space $V$ over a field $\mathbb{F}$, **$T$ is similar to $S$** if there exists an invertible linear operator $P: V \to V$ such that:


$$S = P^{-1} T P$$

where $P$ is the identity linear transformation of $\alpha,\beta$ i.e. $I_{\alpha,\beta}=P^{-1}$, $I_{\beta,\alpha}=P$. _(Equivalently, $S = Q T Q^{-1}$ by setting $Q = P^{-1}$.)_

  
**What this means geometrically:** $T$ and $S$ represent the **exact same geometric action**, just viewed from different coordinate systems. $P$ translates from the new basis into the old basis, $T$ applies the transformation, and $P^{-1}$ translates the result back into the new basis.


### 2. The Matrix / Basis Definition (Finite-Dimensional Case)

If $\dim(V) = n < \infty$, the coordinate-free definition is completely equivalent to two matrix statements. Two operators $T, S: V \to V$ are **similar** if any of the following equivalent conditions hold:

  

1. **Same matrix under two bases:** There exist bases $\alpha$ and $\beta$ of $V$ such that the matrix of $S$ in basis $\beta$ equals the matrix of $T$ in basis $\alpha$:
    
    $$[S]_\beta = [T]_\alpha$$
    
2. **Change-of-basis conjugation (using your identity-map notation):** For any fixed basis $\alpha$ of $V$, there exists another basis $\beta$ of $V$ such that:
    
    $$[S]_\alpha = [I]_\beta^\alpha \, [T]_\alpha \, [I]_\alpha^\beta$$
    
    _(where $[I]_\alpha^\beta$ is the change-of-basis matrix from $\alpha$ to $\beta$, and $[I]_\beta^\alpha = \left([I]_\alpha^\beta\right)^{-1}$)._
    

> **Note on Matrix Similarity:** Two $n \times n$ matrices $A, B \in M_{n \times n}(\mathbb{F})$ are called **similar** if there exists an invertible matrix $Q$ such that $B = Q^{-1}AQ$. By the isomorphism between $\mathcal{L}(V)$ and $M_{n \times n}(\mathbb{F})$, two operators $T, S$ are similar **if and only if** their matrix representations $[T]_\alpha$ and $[S]_\alpha$ (with respect to the _same_ basis $\alpha$) are similar matrices.
> 
>   

### 3. General Linear Transformations ($T, S: V \to W$, where $V \neq W$)

When $T$ and $S$ map between **two different spaces** $V$ and $W$, similarity is **not defined** (because $P^{-1}TP$ requires the output of $T$ to live in the same space as the input of $T$ so you can compose them).

  
Instead, the corresponding relation for $T, S: V \to W$ is **equivalence**:

- **Coordinate-free definition:** $T$ and $S$ are **equivalent** if there exist invertible linear operators $P: V \to V$ and $Q: W \to W$ such that:
    
    $$S = Q^{-1} T P$$
    
- **Basis / Matrix definition:** There exist bases $\alpha, \alpha'$ of $V$ and $\beta, \beta'$ of $W$ such that:
    
    $$[S]_{\alpha'}^{\beta'} = [I_W]_\beta^{\beta'} \, [T]_\alpha^\beta \, [I_V]_{\alpha'}^\alpha$$
    
    _(Equivalently, $[S]_{\alpha'}^{\beta'} = [T]_\alpha^\beta$ for some choice of bases $\alpha, \alpha'$ of $V$ and $\beta, \beta'$ of $W$.)_
    

### Quick Comparison

|**Property**|**Linear Operator (V→V)**|**General Transformation (V→W)**|
|---|---|---|
|**Relation Name**|**Similarity**|**Equivalence**|
|**Operator Equation**|$S = P^{-1} T P$|$S = Q^{-1} T P$|
|**Matrix Equation**|$[S]_\alpha = [I]_\beta^\alpha [T]_\alpha [I]_\alpha^\beta$|$[S]_{\alpha'}^{\beta'} = [I_W]_\beta^{\beta'} [T]_\alpha^\beta [I_V]_{\alpha'}^\alpha$|
|**Same-Matrix Form**|$[S]_\beta = [T]_\alpha$|$[S]_{\alpha'}^{\beta'} = [T]_\alpha^\beta$|
|**Complete Invariant**|Rational / Jordan Canonical Form|Rank ($\operatorname{rank}(T) = \operatorname{rank}(S)$)|

---
# Diagonalization

> [!definition]
> Let $V$ be a vector space over $\mathbb{F}$ and $T:V\to V$ be a linear operator over $\mathbb{F}$. Then $T$ is diagonalized over $\mathbb{F}$ iff there exists a basis $\beta$ of $V$ such that $[T]_{\beta,\beta}$ is a diagonal matrix. 


> [!theorem] Theorem 22
> Let $V$ be a vector space over $\mathbb{F}$ and $T:V\to V$ be a linear operator over $\mathbb{F}$. Then $T$ is diagonalized over $\mathbb{F}$ iff there exists $\beta=\{ v_{1},v_{2},\dots,v_{n} \}$ a basis of $V$ over $\mathbb{F}$ where each $v_{i}$ is an eigenvector of $T$ for $1\leq i\leq n$
[!theorem] Equivalence of Matrix and Operator Diagonalizability

> [!theorem] Equivalence of Matrix and Operator Diagonalizability
> 
> Let $V$ be a finite-dimensional vector space over $\mathbb{F}$, let $T: V \to V$ be a linear operator, and let $\alpha$ be **any** basis of $V$. Then:
> 
> $$T \text{ is diagonalizable} \iff [T]_\alpha \text{ is diagonalizable over } \mathbb{F}.$$
> 
> In particular, when $V = \mathbb{F}^n$ and $T = L_A$ (so $A$ is the standard matrix of $T$), $A$ is diagonalizable over $\mathbb{F}$ if and only if $L_A$ is diagonalizable.

> [!remark]
> - Standard basis only exists for linear operator $T:\mathbb{F}^{n}\to \mathbb{F}^{n}$ because it is fixed
> - All matrix representation $T$ similar to the same diagonal matrix

What is $L_{A}$?
Given an $m \times n$ matrix $A \in M_{m \times n}(\mathbb{F})$, $L_A: \mathbb{F}^n \to \mathbb{F}^m$ is the linear map defined for every column vector $x \in \mathbb{F}^n$ by:

$$L_A(x) = Ax$$

_(For a linear operator on $\mathbb{F}^n$, $A$ is $n \times n$ and $L_A: \mathbb{F}^n \to \mathbb{F}^n$.)_
 Why Textbooks Use $L_A$

1. **Separating Functions from Arrays:** Strictly speaking, a matrix $A$ is a rectangular grid of scalars, whereas $T$ is a function (a linear transformation). Writing $T = L_A$ makes clear that $T$ is the **function** whose rule is "multiply the input vector on the left by $A$."

2. **Every Linear Map on $\mathbb{F}^n$ Has This Form:** If $T: \mathbb{F}^n \to \mathbb{F}^m$ is _any_ linear transformation and $A = [T]_\varepsilon^{\varepsilon'}$ is its standard matrix (with respect to the standard bases $\varepsilon$ of $\mathbb{F}^n$ and $\varepsilon'$ of $\mathbb{F}^m$), then $T$ and $L_A$ are the exact same function:
$$T(x) = Ax = L_A(x) \quad \text{for all } x \in \mathbb{F}^n.$$

Conversely, the standard matrix of $L_A$ is $A$ itself: $[L_A]_\varepsilon^{\varepsilon'} = A$.

> [!theorem]
> Let $V$ be a vector space over $\mathbb{F}$ and $T:V\to V$ be a linear operator over $\mathbb{F}$. Let $\lambda_{1},\lambda_{2},\dots,\lambda_{n}$ be all the eigenvalues of $T$ such that $\lambda_{i} \neq\lambda_{j}$. Then $\beta=\{ v_{1},\dots,v_{n} \}$ is linearly independent over $\mathbb{F}$ where each $v_{j}$ is the eigenvector of $T$ with respect to $\lambda_{i}$

Proof:
[[5.1 Eigenvectors and Eigenvalues#^17e5ed]]

---
# Cayley-Hamilton Theorem


> [!theorem] Cayley–Hamilton Theorem
> Let $A \in M_{n \times n}(\mathbb{F})$ be **any** square matrix (with no extra conditions such as diagonalizability), and let
> $$f(x) = \det(A - xI_n)$$
> be its characteristic polynomial. Then $A$ satisfies its own characteristic polynomial:
> $$f(A) = O.$$

---

## Special Case: Proof When $A$ Is Diagonalizable

> [!proposition] Diagonalizable Case
> If $A \in M_{n \times n}(\mathbb{F})$ is diagonalizable over $\mathbb{F}$, then $f(A) = O$.

Proof:
Since $A$ is diagonalizable over $\mathbb{F}$, there exists an invertible matrix $C \in M_{n \times n}(\mathbb{F})$ such that
$$B = C^{-1}AC = \operatorname{diag}(\lambda_1, \lambda_2, \dots, \lambda_n).$$

**Step 1: Compute the characteristic polynomial of $B$.**
Since $B - xI_n$ is diagonal, its determinant is the product of its diagonal entries:
$$
\begin{aligned}
f(x) &= \det(B - xI_n) \\
&= \det(C^{-1}AC - xI_n) \\
&= \det\left(\operatorname{diag}(\lambda_1, \dots, \lambda_n) - xI_n\right) \\
&= \det\begin{bmatrix}
\lambda_1 - x & 0 & \cdots & 0 \\
0 & \lambda_2 - x & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & \lambda_n - x
\end{bmatrix} \\
&= (\lambda_1 - x)(\lambda_2 - x)\cdots(\lambda_n - x).
\end{aligned}
$$

**Step 2: Show that $f(B) = O$.**
Substituting $B = C^{-1}AC$ into $f(x)$ gives a product of $n$ diagonal matrices:
$$
\begin{aligned}
f(B) &= f(C^{-1}AC) \\
&= (\lambda_1 I_n - C^{-1}AC)(\lambda_2 I_n - C^{-1}AC)\cdots(\lambda_n I_n - C^{-1}AC) \\
&= \begin{bmatrix}
0 & 0 & \cdots & 0 \\
0 & \lambda_1 - \lambda_2 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & \lambda_1 - \lambda_n
\end{bmatrix}
\begin{bmatrix}
\lambda_2 - \lambda_1 & 0 & \cdots & 0 \\
0 & 0 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & \lambda_2 - \lambda_n
\end{bmatrix}
\cdots
\begin{bmatrix}
\lambda_n - \lambda_1 & 0 & \cdots & 0 \\
0 & \lambda_n - \lambda_2 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & 0
\end{bmatrix} \\
&= (d_{ij})_{n \times n}.
\end{aligned}
$$
Since the product of diagonal matrices is diagonal, $d_{ij} = 0$ for all $i \neq j$. For each diagonal entry $d_{ii}$, the $i$-th factor has $0$ in the $(i, i)$ position, so
$$d_{ii} = \prod_{j=1}^{n} (\lambda_j - \lambda_i) = 0.$$
Therefore, $f(C^{-1}AC) = O$.

**Step 3: Deduce that $f(A) = O$.**
Using the similarity conjugation property $f(C^{-1}AC) = C^{-1}f(A)C$:

Since $f(C^{-1}AC) = O$, we have $C^{-1}f(A)C = O$. Multiplying on the left by $C$ and on the right by $C^{-1}$ yields
$$f(A) = C O C^{-1} = O. \quad \blacksquare$$

> [!note] Why Cayley–Hamilton Is Stronger Than This Proof
> * **This proof only covers diagonalizable matrices:** It relies on $C^{-1}AC$ being diagonal so that $f(x)$ splits into linear factors $(\lambda_j - x)$ and each factor kills one diagonal coordinate.
> * **General Cayley–Hamilton removes the diagonalizability hypothesis:** Even when $A$ is **not** diagonalizable (or when $f(x)$ does not split over $\mathbb{F}$), $f(A) = O$ still holds for every $A \in M_{n \times n}(\mathbb{F})$.
> * **Characteristic polynomial invariant under similarity:** Notice Step 1 uses the fact that similar matrices $B = C^{-1}AC$ and $A$ share the same characteristic polynomial, since $\det(C^{-1}AC - xI_n) = \det\big(C^{-1}(A - xI_n)C\big) = \det(A - xI_n)$.

---
# Approach to find characteristic polynomial

In practice, choose your approach based on what the matrix looks like:

1. **Row/Column Operations First (Best for $3 \times 3$ and larger):**
    
    Scan $A - \lambda I$ for two rows or columns where adding or subtracting them cancels $\lambda$ in one spot and leaves the same $(c - \lambda)$ factor in the others—just like $R_3 \leftarrow R_3 + R_2$ did for your matrix. Once you pull $(c - \lambda)$ out, use the remaining constants to make zeros before expanding.
    
2. **Triangular or Block-Triangular Shortcut:**
    
    If a row or column already has zeros everywhere except the diagonal (or a smaller block), expand along it immediately—the determinant of a block-triangular matrix is just the product of the determinants of its diagonal blocks.
    
3. **Trace & Determinant Formula (Best fallback for $2 \times 2$ or messy $3 \times 3$s):**
    
    When no row/column trick jumps out, you can bypass $\det(A - \lambda I)$ completely using invariants:
    
    - **$2 \times 2$:** $\lambda^2 - \operatorname{tr}(A)\lambda + \det(A)$
        
    - **$3 \times 3$:** $-\lambda^3 + \operatorname{tr}(A)\lambda^2 - (\text{sum of the three principal } 2\times 2 \text{ minors})\lambda + \det(A)$
        

Notice how the trace trick doubles as an instant sanity check on your earlier work: for $A = \begin{bmatrix} 2 & 2 & 3 \\ 1 & 3 & 3 \\ -1 & -2 & -2 \end{bmatrix}$, $\operatorname{tr}(A) = 2 + 3 + (-2) = 3$, which matches the $+3\lambda^2$ term in $-\lambda^3 + 3\lambda^2 - 3\lambda + 1$.

## Complex root 
To find complex roots of a characteristic polynomial in practice, you combine two steps:

1. **Peel off real roots first until you hit a quadratic:**
    
    - If you didn't already get linear factors from row/column operations, test candidate rational roots using the **Rational Root Theorem** ($\pm \frac{\text{divisors of constant term}}{\text{divisors of leading coefficient}}$) for degree $3$ or higher.
        
    - Once you find a real root $r$, divide out $(\lambda - r)$ using synthetic or polynomial division to drop the degree by $1$.
        
2. **Apply the quadratic formula to the remaining degree-$2$ factor:**
    
    - For $a\lambda^2 + b\lambda + c = 0$, compute
        
        $$\lambda = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$
        
    - When the discriminant $b^2 - 4ac < 0$, rewrite $\sqrt{b^2 - 4ac} = i\sqrt{4ac - b^2}$ to get the complex conjugate pair $\alpha \pm \beta i$ (which always appear in conjugate pairs whenever the original matrix $A$ has real entries).
        

_(Note: For degree $3$ or $4$ without any real rational roots, general cubic/quartic formulas exist, though exam and textbook JCF problems are constructed to factor down to quadratics.)_