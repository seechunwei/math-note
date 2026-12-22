
> [!definition] Basis
> A basis of $V$ is a list of vectors in $V$ that is linearly independent and spans $V$

Criterion for basis which is the biconditional statement of  Unique Representation Theorem.
![[4.4 Coordinate System#^929a40]]

Proof:
The forward direction is almost the same. We will show the back direction here.

(We use list notation here)
Suppose for every $v\in V$, there exist unique $c_{1},\dots,c_{n}\in \mathbb{F}$ such that
$$
\begin{align}
c_{1}v_{1}+\dots+c_{n}v_{n}= v
\end{align}
$$

First, this implies that the list $v_{1},\dots,v_{n}$ spans $V$. To show it is linearly independent consider the equation below:
$$
\begin{align}
c_{1}v_{1}+\dots+c_{n}v_{n}=0
\end{align}
$$
which implies that $c_{1}=\dots=c_{n}=0$ and since it is unique, it follow that $v_{1},\dots,v_{n}$ is linearly independent and thus is a basis. $\blacksquare$

> [!theorem] Every spanning list contains a basis
> Every spanning list in a vector space can be reduced to a basis of the vector space.

^thm-2-30

Proof:
Suppose $B=v_{1},\dots,v_{n}$ spans $V$. If it is linearly independent then we are done. If it is linearly dependent, 

Step 1: $v_{1}=0$
Then, by spanning set theorem, we can remove $v_{1}$. If $v_{1} \neq 0$, then leave $B$ unchanged.

Step k:
If $v_{k}\in \operatorname{span}(v_{1},\dots,v_{k-1})$, then remove $v_{k}$ from the list $B$. Stop the process until the list is linearly independent and the new list spans $V$ because $B$ spans $V$ by the spanning set theorem. Hence, $B$ is a basis of $V$. $\blacksquare$

> [!remark]
> This is the second statement of the spanning set theorem

> [!theorem] Basis of finite-dimensional vector space
> Every finite-dimensional vector space has a basis

Proof:
By definition, a finite-dimensional vector space spanned by a list. By the previous result we can construct the basis from the spanning list. $\blacksquare$

> [!theorem] Every linearly independent list extends to a basis
> Every linearly independent list of vectors in a finite-dimensional vector space can be extended to a basis of the vector space.

^thm-2-32

Proof:
Suppose $u_{1},\dots,u_{m}$ is linearly independent in a finite-dimensional vector space $V$ and let $w_{1},\dots,w_{n}$ be the spanning list of $V$. Thus,
$$
u_{1},\dots,u_{m},w_{1},\dots,w_{n}
$$
spans $V$. Since the length of this list is more than the spanning list, hence it must be linearly dependent. And by Spanning Set Theorem, we can reduced it to a basis consisting $u_{1},\dots,u_{m}$ and some $w's$. $\blacksquare$

> [!theorem]
> Every subspace of $V$ is part of a direct sum equal to $V$
> Suppose $V$ is finite-dimensional and $\mathcal{U}$ is subspace of $V$. Then there exist a subspace $W$ of $V$ such that $\mathcal{U}\oplus W=V$.

The proof idea is similar to [[Linear Transformation of Abstract Vector Spaces#^3ae8f5]]. (Extend it to be a basis of $V$ and show there are linearly independent.)


---
# Exercise 2B

1) Find all vector spaces that have exactly one basis.

**Answer:** In LADR (where $\mathbb{F} = \mathbb{R}$ or $\mathbb{C}$), only the zero vector space $\{0\}$ has exactly one basis—the empty list $()$.

**Proof:**
- For $V = \{0\}$, no list containing a nonzero vector is in $V$, and any list containing $0$ is linearly dependent. Thus the empty list $()$ is the unique basis of $\{0\}$.
- Suppose $V \neq \{0\}$ and let $B$ be a basis of $V$ containing a vector $v$. Since $v \neq 0$ and $|\mathbb{F}| \ge 3$ (e.g. $\mathbb{R}$ or $\mathbb{C}$), there exists a scalar $c \in \mathbb{F} \setminus \{0, 1\}$. Scaling $v$ to $cv$ preserves both linear independence and span, while $cv \neq v$ (otherwise $(c-1)v = 0$ with $c-1 \neq 0$). Replacing $v$ with $cv$ in $B$ yields a second, distinct basis of $V$. $\blacksquare$

> [!note] General Field Remark ($\mathbb{F}_2$)
> Over the smallest field $\mathbb{F}_2 = \{0, 1\}$, no scalar $c \notin \{0, 1\}$ exists. Thus both $\{0\}$ and any $1$-dimensional vector space over $\mathbb{F}_2$ have exactly one basis. For $\dim V \ge 2$ over $\mathbb{F}_2$, replacing a basis vector $v_1$ with $v_1 + v_2$ yields a distinct basis.


2) Verify all assertions in Example 2.27.


3) (a) Let 𝑈 be the subspace of $\mathbf { R } ^ { 5 }$ defined by

$$
U = \left\{\left(x _ {1}, x _ {2}, x _ {3}, x _ {4}, x _ {5}\right) \in \mathbf {R} ^ {5}: x _ {1} = 3 x _ {2} \quad \text {and} \quad x _ {3} = 7 x _ {4} \right\}.
$$

Find a basis of 𝑈.

$$
\begin{align}
U&=\{ (3x_{2},x_{2},7x_{4},x_{4},x_{5})\in \mathbb{R}^{5}\mid x_{2},x_{4},x_{5} \in \mathbb{R}\} \\
&= \operatorname{span}((3,1,0,0,0),(0,0,7,1,0),(0,0,0,0,1))
\end{align}
$$
Note that
$$a(3,1,0,0,0) + b(0,0,7,1,0) + c(0,0,0,0,1) = (0,0,0,0,0)$$

and read off the 2nd, 4th, and 5th coordinates to get $a = b = c = 0$. Since the list is linearly independent. It form a basis of $U$.

(b) Extend the basis in (a) to a basis of $\mathbf { R } ^ { 5 } .$
Since the free variables is $x_{2},x_{4},x_{5}$, thus we can appending the vector $(1,0,0,0,0),(0,0,1,0,0)$ to the list and form a basis.

- **Linear independence:** From $a(3,1,0,0,0) + b(0,0,7,1,0) + c(0,0,0,0,1) + d(1,0,0,0,0) + e(0,0,1,0,0) = 0$, coordinates 2, 4, 5 force $a = b = c = 0$, then coordinates 1 and 3 force $d = e = 0$.
    
- **Span:** Show an arbitrary $(x_1, x_2, x_3, x_4, x_5) \in \mathbb{R}^5$ is a linear combination of the five vectors (choose $a = x_2$, $b = x_4$, $c = x_5$, and adjust $d$ and $e$ to match $x_1$ and $x_3$).

(c) Find a subspace 𝑊 of $\mathbf { R } ^ { 5 }$ such that $\mathbf { R } ^ { 5 } = U \oplus W .$

Let $W=\operatorname{span}((1,0,0,0,0),(0,0,1,0,0))$. It follow naturally that $W\oplus U=\mathbb{R}^{5}$, because the list $(3,1,0,0,0),(0,0,7,1,0),(0,0,0,0,1),(1,0,0,0,0),(0,0,1,0,0)$ is a basis for $\mathbb{R}^{5}$.

- **Sum:** Grouping the first three basis vectors gives $u \in U$ and the last two give $w \in W$, so every $v \in \mathbb{R}^5$ splits as $u + w \in U + W$.
    
- **Intersection:** If $v \in U \cap W$, equating its expansion in $U$'s basis with its expansion in $W$'s basis and subtracting gives a linear combination of the 5 basis vectors equal to $0$; linear independence forces all coefficients to be $0$, so $v = 0$.

In other word, $W+U=\mathbb{R}^{5}$ and $W\cap U=\{ 0 \}$. (We can use statement 4 from[[Complex Vector space#^924740]] to justified) 


4) (a) Let 𝑈 be the subspace of ${ \bf C } ^ { 5 }$ defined by

$$
U = \left\{\left(z _ {1}, z _ {2}, z _ {3}, z _ {4}, z _ {5}\right) \in \mathbf {C} ^ {5}: 6 z _ {1} = z _ {2} \text { and } z _ {3} + 2 z _ {4} + 3 z _ {5} = 0 \right\}.
$$

Find a basis of 𝑈.
(b) Extend the basis in (a) to a basis of $C ^ { 5 } .$
(c) Find a subspace 𝑊 of ${ \bf C } ^ { 5 }$ such that $\mathbf { C } ^ { 5 } = U \oplus W .$


5) Suppose 𝑉 is finite-dimensional and 𝑈, 𝑊 are subspaces of  𝑉 such that $V = U + W .$ Prove that there exists a basis of 𝑉 consisting of vectors in $U\cup W$.

Since $V$ is finite dimensional, it follow that $U$ and $W$ is also finite dimensional. Suppose $B_{1}=u_{1},u_{2},\dots u_{m}$ and $B_{2}=w_{1},w_{2},\dots,w_{n}$ are basis of $U$ and $W$ respectively. Then, since $V=U+W$, it follow that for any $v\in V$, there exist $c_{1},\dots,c_{m},a_{1},\dots,a_{n}\in \mathbb{F}$ such that

$$
c_{1}u_{1}+\dots+c_{m}u_{m}+a_{1}w_{1}+\dots+a_{n}w_{n}=v
$$
Thus, $u_{1},\dots,u_{m},w_{1},\dots,w_{n}$ is a spanning list of $V$. By "every spanning list contains a basis" theorem, we can construct the basis of $V$ by discard the redundant vectors (those in the span of the preceding ones). Hence, the basis that we form consisting vectors in $U\cup W$.$\blacksquare$


6) Prove or give a counterexample: If $p _ { 0 } , p _ { 1 } , p _ { 2 } , p _ { 3 }$ is a list in $\mathcal { P } _ { 3 } ( \mathbf { F } )$ such that none of the polynomials $p _ { 0 } , p _ { 1 } , p _ { 2 } , p _ { 3 }$ has degree 2, then $p _ { 0 } , p _ { 1 } , p _ { 2 } , p _ { 3 }$ is not a basis of $\mathcal { P } _ { 3 } ( \mathbf { F } )$

**False.** Counterexample: consider the list
$$1,\; x,\; x^3 + x^2,\; x^3$$
in $\mathcal{P}_3(\mathbb{F})$. Their degrees are $0, 1, 3, 3$, so none has degree $2$.

- **Span:** Every standard basis vector lies in the span, since $x^2 = (x^3 + x^2) - x^3$. Thus the list spans $\mathcal{P}_3(\mathbb{F})$.
- **Linear independence:** Suppose $a(1) + bx + c(x^3 + x^2) + dx^3 = 0$. Collecting like terms gives $a + bx + cx^2 + (c+d)x^3 = 0$, so $a = b = c = 0$ and then $c + d = 0 \implies d = 0$.

Hence $1, x, x^3 + x^2, x^3$ is a basis of $\mathcal{P}_3(\mathbb{F})$. $\blacksquare$

> [!remark]
> Don't have degree 2 doesn't mean it don't have term $x^{2}$

7)  Suppose $v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 }$ is a basis of 𝑉. Prove that

$$
v _ {1} + v _ {2}, v _ {2} + v _ {3}, v _ {3} + v _ {4}, v _ {4}
$$

is also a basis of 𝑉.

Proof idea is similar to **9)** below (and the plus-sign twin of **2A.8** in [[LADR 2A Span and Linear Independence]]): recover $v_4, v_3, v_2, v_1$ by back-substitution for span, and solve $a_1, a_2, a_3, a_4 = 0$ from the top down for linear independence.


8) Prove or give a counterexample: If $v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 }$ is a basis of 𝑉 and 𝑈 is a subspace of 𝑉 such that $v _ { 1 } , v _ { 2 } \in U$ and $v _ { 3 } \not \in U$ and $v _ { 4 } \not \in U .$ , then $v _ { 1 } , v _ { 2 }$ is a basis of  $U$.

**False.** Counterexample: let $U = \operatorname{span}(v_1, v_2, v_3 + v_4)$ (for any basis $v_1, v_2, v_3, v_4$ of $V$, e.g. the standard basis of $\mathbb{R}^4$).

- $v_1, v_2 \in U$ directly by definition.
- $v_3 \notin U$: if $v_3 = a v_1 + b v_2 + c(v_3 + v_4)$, then $a v_1 + b v_2 + (c-1)v_3 + c v_4 = 0$. By linear independence of $v_1, v_2, v_3, v_4$, we would need $c - 1 = 0$ and $c = 0$, a contradiction. By the same argument, $v_4 \notin U$.
- $v_1, v_2$ does not span $U$: if $v_3 + v_4 = a v_1 + b v_2$, then $a v_1 + b v_2 - v_3 - v_4 = 0$, again contradicting linear independence.

Hence $v_1, v_2$ is not a basis of $U$. $\blacksquare$

> [!warning] Mistake to Avoid
> Previously, I assumed that $v_3, v_4 \notin U \implies V \setminus U = \operatorname{span}(v_3, v_4)$. That fails for two reasons:
> 1. **Set complement is not a subspace:** $0 \in U$, so $0 \notin V \setminus U$; therefore $V \setminus U$ can never equal a span.
> 2. **Individual exclusion $\neq$ combination exclusion:** Keeping $v_3$ and $v_4$ out of $U$ does not prevent a linear combination like $v_3 + v_4$ from lying inside $U$. (Also, vectors outside $U$ can still mix $v_1, v_2$ with $v_3, v_4$, such as $v_1 + v_3$.)



9)  Suppose $v _ { 1 } , . . . , v _ { m }$ is a list of vectors in 𝑉. For $k \in \{ 1 , . . . , m \}$ , let

$$
w _ {k} = v _ {1} + \dots + v _ {k}.
$$

Show that $v _ { 1 } , . . . , v _ { m }$ is a basis of 𝑉 if and only if $w _ { 1 } , . . . , w _ { m }$ is a basis of 𝑉.

Follows immediately from two results in [[LADR 2A Span and Linear Independence]]:
- **Span:** By **2A.3**, $\operatorname{span}(v_1, \dots, v_m) = \operatorname{span}(w_1, \dots, w_m)$, so $v_1, \dots, v_m$ spans $V \iff w_1, \dots, w_m$ spans $V$.
- **Linear independence:** By **2A.14** (the generalization and biconditional upgrade of **2A.8**), $v_1, \dots, v_m$ is linearly independent $\iff w_1, \dots, w_m$ is linearly independent.

Therefore, $v_1, \dots, v_m$ is a basis of $V \iff w_1, \dots, w_m$ is a basis of $V$. $\blacksquare$


10) Suppose $U$ and $W$ are subspaces of $V$ such that $V=U\oplus W$. Suppose also that $u_{1}, \dots, u_{m}$ is a basis of $U$ and $w_{1}, \dots, w_{n}$ is a basis of $W$. Prove that

$$
u_{1}, \dots, u_{m}, w_{1}, \dots, w_{n}
$$

is a basis of $V$.

See theorem and proof in [[Complex Vector space#^e822c9]]. (Note: spanning follows immediately from $V = U + W$, and linear independence follows from $U \cap W = \{0\}$.)

11 Suppose 𝑉 is a real vector space. Show that if $v _ { 1 } , . . . , v _ { n }$ is a basis of 𝑉 (as a real vector space), then $v _ { 1 } , . . . , v _ { n }$ is also a basis of the complexification $V _ { \mathbf { C } }$ (as a complex vector space).

By definition from [[LADR 1B Definition of Vector Space#^710d21]], we have
$$
V_{\mathbb{C}}=\{ a+bi\mid a,b\in V \}
$$
**Spanning over $\mathbb{C}$:**
Let $a + bi \in V_{\mathbb{C}}$, where $a, b \in V$. Since $v_1, \dots, v_n$ spans $V$ over $\mathbb{R}$, there exist real scalars $c_1, \dots, c_n, d_1, \dots, d_n \in \mathbb{R}$ such that
$$
a = \sum_{j=1}^{n} c_j v_j \quad \text{and} \quad b = \sum_{j=1}^{n} d_j v_j.
$$
Therefore,
$$
a + bi = \sum_{j=1}^{n} c_j v_j + i \sum_{j=1}^{n} d_j v_j = \sum_{j=1}^{n} (c_j + d_j i) v_j.
$$
Since each $c_j + d_j i \in \mathbb{C}$, the list $v_1, \dots, v_n$ spans $V_{\mathbb{C}}$ over $\mathbb{C}$.

**Linearly Independence over $\mathbb{C}$:**
Let $c_{j},d_{j}\in \mathbb{R}$, consider 
$$
\begin{align}
\sum_{j=1}^{n} (c_{j}+id_{j})v_{j}&=0+0i \\
\sum_{j=1}^{n} c_{j}v_{j}+ i\sum_{j=1}^{n} d_{j}v_{j}&=0+0i
\end{align}
$$

Hence, it follow that
$$
\begin{align}
\sum_{j=1}^{n} c_{j}v_{j}=0 \quad \text{and}\qquad \sum_{j=1}^{n} d_{j}v_{j}=0
\end{align}
$$
Since $v_{1},\dots,v_{n}$ is linearly independent over $\mathbb{R}$ , it follow that $c_{1}=c_{2}=\dots=c_{n}=d_{1}=\dots=d_{n}=0$. Hence, $c_{j}+id_{j}=0$ for all $j=1,\dots,n$, and thus it is linearly independent over $\mathbb{C}$.
