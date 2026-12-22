> [!theorem] 2.34 Basis length does not depend on basis
> Any two bases of a finite-dimensional vector space have the same length.

**Cross-references in vault:**
- [[4.3 Linearly Independent Sets, Bases#^1b960a]] (Lay's set-based version: *any two bases contain the same number of elements*)
- [[2.3 linearly independence]] (Strang's version under *Dimension of a Vector Space*)
- [[Ch02_Finite_Dimensional_Vector_Spaces]] (Axler's list-based proof via **2.22**: length of linearly independent list $\le$ length of spanning list)


> [!definition] dimension, $\dim V$
> - The dimension of a finite-dimensional vector space is the length of any basis of the vector space.
> - The dimension of a finite-dimensional vector space $V$ is denoted by $\dim V$.

> [!theorem] 2.37 Dimension of a subspace
> If $V$ is finite-dimensional and $U$ is a subspace of $V$, then $\dim U \le \dim V$.

^3d8c3e

**Proof:** Take a basis of $U$ (a linearly independent list in $V$) and a basis of $V$ (a spanning list in $V$). By **2.22**, the length of the linearly independent list is at most the length of the spanning list, so $\dim U \le \dim V$. $\blacksquare$  
*(See also Lay's Theorem 12 in [[4.5 The Dimension of a Vector Space#^dim-thm12]].)*

> [!theorem] 2.38 Linearly independent list of the right length is a basis
> Suppose $V$ is finite-dimensional. Then every linearly independent list of vectors in $V$ of length $\dim V$ is a basis of $V$.

^b49f47

**Proof:** Let $\dim V = n$ and let $v_1, \dots, v_n$ be linearly independent in $V$. By [[LADR 2B Bases#^thm-2-32|2.32]], it can be extended to a basis of $V$. Since every basis of $V$ has length $n$ (**2.34**), no vectors are added, so $v_1, \dots, v_n$ is already a basis of $V$. $\blacksquare$  
*(See also the first half of Lay's Theorem 13 in [[4.5 The Dimension of a Vector Space#^dim-thm13]]; the second half covers **2.42**, spanning list of the right length is a basis.)*

> [!theorem] 2.39 Subspace of full dimension equals the whole space
> Suppose $V$ is finite-dimensional and $U$ is a subspace of $V$ such that $\dim U = \dim V$. Then $U = V$.

^432ccc

**Proof:** Let $u_1, \dots, u_n$ be a basis of $U$, so $n = \dim U = \dim V$. Then $u_1, \dots, u_n$ is a linearly independent list in $V$ of length $\dim V$, hence a basis of $V$ by **2.38**. In particular, every vector in $V$ is a linear combination of $u_1, \dots, u_n \in U$, so $U = V$. $\blacksquare$

> [!theorem] 2.42 Spanning list of the right length is a basis
> Suppose $V$ is finite-dimensional. Then every spanning list of vectors in $V$ of length $\dim V$ is a basis of $V$.

**Proof:** Let $\dim V = n$ and suppose $v_1, \dots, v_n$ spans $V$. By [[LADR 2B Bases#^thm-2-30|2.30]], this spanning list can be reduced to a basis of $V$. Since every basis of $V$ has length $n$ (**2.34**), no vectors are deleted, so $v_1, \dots, v_n$ is already a basis of $V$. $\blacksquare$  
*(See also the second half of Lay's Theorem 13 in [[4.5 The Dimension of a Vector Space#^dim-thm13]].)*

---

> [!theorem] 2.43 Dimension of a sum
> If $V_1$ and $V_2$ are subspaces of a finite-dimensional vector space, then
> $$\dim(V_1 + V_2) = \dim V_1 + \dim V_2 - \dim(V_1 \cap V_2).$$

### Setup
- Let $v_1, \dots, v_m$ be a basis of $V_1 \cap V_2$, so $\dim(V_1 \cap V_2) = m$.
- Extend it to a basis $v_1, \dots, v_m, u_1, \dots, u_j$ of $V_1$, so $\dim V_1 = m + j$.
- Extend it to a basis $v_1, \dots, v_m, w_1, \dots, w_k$ of $V_2$, so $\dim V_2 = m + k$.
- Combine them into list **2.44**:
  $$v_1, \dots, v_m, u_1, \dots, u_j, w_1, \dots, w_k.$$
- Goal: show **2.44** is a basis of $V_1 + V_2$. Then
  $$\dim(V_1 + V_2) = m + j + k = (m + j) + (m + k) - m = \dim V_1 + \dim V_2 - \dim(V_1 \cap V_2).$$

### 1. Why list 2.44 is in $V_1 + V_2$
> *"The list 2.44 is contained in $V_1 \cup V_2$ and thus is contained in $V_1 + V_2$."*

1. Every vector in **2.44** belongs to $V_1$ or $V_2$, so the list lies in $V_1 \cup V_2$.
2. $V_1 \cup V_2 \subseteq V_1 + V_2$: for any $x \in V_1 \cup V_2$,
   - if $x \in V_1$, write $x = x + 0 \in V_1 + V_2$ (since $0 \in V_2$);
   - if $x \in V_2$, write $x = 0 + x \in V_1 + V_2$ (since $0 \in V_1$).

See also the theorem *Sum of subspaces is the smallest containing subspace* in [[Complex Vector space]]. ^39b2e3

### 2. Why $\operatorname{span}(2.44) = V_1 + V_2$ (Two Inclusions)
> *"The span of this list contains $V_1$ and contains $V_2$ and hence is equal to $V_1 + V_2$."*

> [!lemma] Span of Combined Spanning Lists = Sum of Subspaces
> Let $V_1$ and $V_2$ be subspaces of a vector space $V$. If $L$ is a list of vectors in $V_1 \cup V_2$ that contains a spanning list of $V_1$ and a spanning list of $V_2$, then
> $$\operatorname{span}(L) = V_1 + V_2.$$
> In particular, if $B_1$ spans $V_1$ and $B_2$ spans $V_2$ (with or without shared vectors removed), then $\operatorname{span}(B_1, B_2) = V_1 + V_2$.

^988cce

> [!remark] Why the "$L \subseteq V_1 \cup V_2$" condition is written
> If $L$ is formed strictly by combining spanning lists $B_1$ of $V_1$ and $B_2$ of $V_2$ (optionally removing duplicates), then $L \subseteq V_1 \cup V_2$ holds **automatically**, so $\operatorname{span}(B_1, B_2) = \operatorname{span}(B_1) + \operatorname{span}(B_2) = V_1 + V_2$.
> The condition $L \subseteq V_1 \cup V_2$ is only needed because the broader wording (*"$L$ **contains** a spanning list of $V_1$ and of $V_2$"*) allows extra vectors from outside $V_1 + V_2$ (e.g., $V_1 = \operatorname{span}((1,0,0))$, $V_2 = \operatorname{span}((0,1,0))$ in $\mathbb{R}^3$, with $L = (1,0,0),(0,1,0),(0,0,1)$ gives $\operatorname{span}(L) = \mathbb{R}^3 \neq V_1 + V_2$).

- **$\operatorname{span}(2.44) \subseteq V_1 + V_2$:** List **2.44** sits inside the subspace $V_1 + V_2$, and $\operatorname{span}(2.44)$ is the smallest subspace containing list **2.44** ([[LADR 2A Span and Linear Independence#^thm-2-6|LADR 2.6]]).
- **$V_1 + V_2 \subseteq \operatorname{span}(2.44)$:** Because list **2.44** contains a basis of $V_1$ (set the coefficients of the $w$'s to $0$) and a basis of $V_2$ (set the coefficients of the $u$'s to $0$), $\operatorname{span}(2.44)$ is a subspace containing both $V_1$ and $V_2$. By [[Complex Vector space]], $V_1 + V_2$ is the smallest subspace containing both $V_1$ and $V_2$, so $V_1 + V_2 \subseteq \operatorname{span}(2.44)$.

Combining both inclusions gives $\operatorname{span}(2.44) = V_1 + V_2$.

### 3. Linear Independence of 2.44 (Intersection Bridge)
Suppose
$$a_1 v_1 + \dots + a_m v_m + b_1 u_1 + \dots + b_j u_j + c_1 w_1 + \dots + c_k w_k = 0.$$

1. **Isolate the $w$'s (force into $V_1 \cap V_2$):**
   $$c_1 w_1 + \dots + c_k w_k = -a_1 v_1 - \dots - a_m v_m - b_1 u_1 - \dots - b_j u_j.$$
   The LHS is in $V_2$ and the RHS is in $V_1$, so $c_1 w_1 + \dots + c_k w_k \in V_1 \cap V_2$.
2. **Swap into the intersection's basis:** Since $v_1, \dots, v_m$ is a basis of $V_1 \cap V_2$, there exist scalars $d_1, \dots, d_m$ such that
   $$c_1 w_1 + \dots + c_k w_k = d_1 v_1 + \dots + d_m v_m.$$
3. **Eliminate the $w$'s (using $V_2$'s basis):** Rewriting gives
   $$c_1 w_1 + \dots + c_k w_k - d_1 v_1 - \dots - d_m v_m = 0.$$
   Because $v_1, \dots, v_m, w_1, \dots, w_k$ is a basis of $V_2$ (hence linearly independent), all $c$'s (and $d$'s) equal $0$.
4. **Finish with $V_1$'s basis:** With the $w$'s gone, the original equation reduces to
   $$a_1 v_1 + \dots + a_m v_m + b_1 u_1 + \dots + b_j u_j = 0.$$
   Because $v_1, \dots, v_m, u_1, \dots, u_j$ is linearly independent, all $a$'s and $b$'s equal $0$.

Hence list **2.44** is linearly independent and spans $V_1 + V_2$, so it is a basis of $V_1 + V_2$. $\blacksquare$

> [!remark] Key Insight from Discussion
> Step 2 (rewriting $c_1 w_1 + \dots + c_k w_k$ in the basis of $V_1 \cap V_2$) is the essential bridge: without it, the RHS still contains $u$'s, and the combined list of $u$'s, $v$'s, and $w$'s isn't yet known to be linearly independent.

---

## Chapter 2 Theorem Map (2A → 2B → 2C)

```mermaid
flowchart LR
    subgraph S2A["2A: Tools"]
        T219["2.19 Linear Dep. Lemma"]
        T222["2.22 |lin. ind.| ≤ |span|"]
        T225["2.25 Subspaces are f.-d."]
    end

    subgraph S2B["2B: Bases"]
        T230["2.30 Reduce span → basis"]
        T231["2.31 Every f.-d. has basis"]
        T232["2.32 Extend l.i. → basis"]
        T233["2.33 Direct-sum complement"]
    end

    subgraph S2C["2C: Dimension"]
        T234["2.34 Basis length invariant"]
        T235["2.35 Def: dim V"]
        T237["2.37 dim U ≤ dim V"]
        T238["2.38 l.i. of dim V → basis"]
        T239["2.39 dim U = dim V ⇒ U = V"]
        T242["2.42 span of dim V → basis"]
        T243["2.43 Dim of a sum"]
    end

    T219 --> T222 --> T225
    T219 --> T230 --> T231
    T219 --> T232 --> T233

    T222 --> T234 --> T235
    T222 --> T237
    T232 --> T238 --> T239
    T230 --> T242
    T232 --> T243
    T235 --> T237
    T235 --> T238
    T235 --> T242
    T235 --> T243
```

---

# Exercise 2C


1) Show that the subspaces of $\mathbf { R } ^ { 2 }$ are precisely {0}, all lines in $\mathbf { R } ^ { 2 }$ containing the origin, and $\mathbf { R } ^ { 2 } .$

We know that the dimension of subspace is always less than or equal to the dimension of whole space. [[LADR 2C Dimension#^3d8c3e]] Since $\operatorname{span}((1,0),(0,1))=\mathbb{R}^{2}$ and the list is linearly independent, it follow that $\dim \mathbb{R}^{2}=2$.

Case 1: $\dim$ subspaces $=0$
In this case the basis is $()$ empty list and $\operatorname{span}()=\{ 0 \}$ which is the origin of $\mathbb{R}^{2}$.

Case 2: $\dim$ subspaces $=1$
In this case the basis consist of one nonzero vector in $\mathbb{R}^{2}$ and a vector in $\mathbb{R}^{2}$ spans a line passing though origin in $\mathbb{R}^{2}$.

Case 3: $\dim$ subspaces $=2$
In this case the subspaces is $\mathbb{R}^{2}$ by [[LADR 2C Dimension#^432ccc]]

Converse part:
Since $\{ 0 \}=\operatorname{span}()$ and $\operatorname{span}(v)$, every line through the origin is $\operatorname{span}(v)$ for some nonzero $v \in \mathbb{R}^2$, and $\mathbb{R}^2 = \operatorname{span}((1,0),(0,1))$, so all three are indeed subspaces of $\mathbb{R}^2$ by [[LADR 2A Span and Linear Independence#^thm-2-6]]

2) Show that the subspaces of $\mathbf { R } ^ { 3 }$ are precisely {0}, all lines in $\mathbf { R } ^ { 3 }$ containing the origin, all planes in $\mathbf { R } ^ { 3 }$ containing the origin, and $\mathbf { R } ^ { 3 } .$


3) (a) Let $U = \{ p \in \mathcal { P } _ { 4 } ( \mathbf { F } ) : p ( 6 ) = 0 \}$ . Find a basis of 𝑈.

Note that $x=6$ is the root of $p\in U$. Hence, we can construct a list $(x-6),(x-6)^{2},(x-6)^{3},(x-6)^{4}$. ($1$ is not in the list because it didn't fulfill $p(6)=0$).


Check linearly independence:
Let $c_{1},c_{2},c_{3},c_{4}\in \mathbb{F}$, we have
$$
\begin{align}
c_{1}(x-6)+c_{2}(x-6)^{2}+c_{3}(x-6)^{3}+c_{4}(x-6)^{4}&=0
\end{align}
$$
for every $x\in \mathbb{F}$. Without explicitly expanding the left side of the equation above, we can see that the left side has a $c_{4}x^{6}$ term. Because right hand side has no $x^{4}$ term, this implies that $c_{4}=0$. Because $c_{4}=0$, we see that the left side has a $c_{3}x^{3}$ term, which implies that $c_{3}=0$. By the same argument we can conclude $c_{4}=c_{3}=c_{2}=c_{1}=0$. Hence, it is   linearly independent. 

By the dimension of a subspace theorem, $4\leq \dim U\leq \mathcal{P}_{4}(\mathbb{F})=5$. Since the constant polynomial $1\not\in U$
, we have $U \neq \mathcal{P}_{4}(\mathbb{F})$. So by the **subspace of full dimension equals the whole space** theorem, $\dim U \neq 5$, forcing $\dim U = 4$.

Because $(x-6), (x-6)^2, (x-6)^3, (x-6)^4$ is linearly independent in $U$ of length $\dim U = 4$, the **linearly independent list of the right length is a basis** theorem guarantees it is a basis of $U$.

> [!remark]
> To show spanning property is complicated as we don't want to expand the polynomial. Hence, we use alternative approach which show that $\dim U$ equal to the length of the linearly independent list by finding linearly independent polynomials you can append to $L$ that stay outside $U$. 


(b) Extend the basis in (a) to a basis of $\mathcal { P } _ { 4 } ( \mathbf { F } )$

Since $1 \not\in U$, it follow that we can appending $1$ to the list and still linearly independent: 
$$
1,(x-6), (x-6)^2, (x-6)^3, (x-6)^4
$$
Note that the list have length $5$, by 2.38, it is basis of $\mathcal{P}_{4}(\mathbb{F})$


(c) Find a subspace 𝑊 of $\mathcal { P } _ { 4 } ( \mathbf { F } )$ such that ${ \mathcal { P } } _ { 4 } ( \mathbf { F } ) = U \oplus W .$

$W=\operatorname{span}(1)$. 
Sum $(U+W=\mathcal{P}_{4}(\mathbb{F}))$:
Let $B_{1}=(x-6),(x-6)^{2},(x-6)^{3},(x-6)^{4}$ spans $U$ and $B_{2}=1$ spans $W$. Their combine list $L=1,B_{1}=(x-6),(x-6)^{2},(x-6)^{3},(x-6)^{4}$ lies in $U\cup W$, so by [[LADR 2C Dimension#^988cce]]
$$
U+W=\operatorname{span}(L)=\mathcal{P}_{4}(\mathbb{F})
$$

Show $U\cap W=\{ 0 \}$
By the **dimension of a sum** theorem: $\dim(U \cap W) = \dim U + \dim W - \dim(U + W) = 4 + 1 - 5 = 0$. Hence, $U\cap W=\{ 0 \}$

4) (a) Let $U = \left\{ p \in { \mathcal { P } } _ { 4 } ( \mathbf { R } ) : p ^ { \prime \prime } ( 6 ) = 0 \right\}$ . Find a basis of 𝑈.

Consider the list $L=1,x,(x-6)^{3},(x-6)^{4}$. $p(x)=(x-6)^{2}$ is not in the list because $p''(6)=2 \neq 0$. $L\subseteq U$ trivially. 

Show linearly independence:
The same argument as question above.

Show $\operatorname{span}(L)=U$:
We know that since $L$ is a linearly independent list with length 4, it follow that $4\leq \dim U\leq \dim \mathcal{P}_{4}(\mathbb{R})=5$.  Because $(x-6)^2 \notin U$, we have $U \neq \mathcal{P}_4(\mathbb{R})$, so by the **subspace of full dimension equals the whole space** theorem, $\dim U \neq 5$, forcing $\dim U = 4$. (In fact $x^{2} \not\in U$ )

(b) Extend the basis in (a) to a basis of $\mathcal { P } _ { 4 } ( \mathbf { R } )$

Since $(x-6)^{2}\not\in U$, we appending it to the list $L$, we have
$$
L'=1,x,(x-6)^{2},(x-6)^{3},(x-6)^{4}
$$
is a linearly independent list with length $5$, by [[LADR 2C Dimension#^b49f47]], it is a basis for $\mathcal{P}_{4}(\mathbb{R})$.


(c) Find a subspace 𝑊 of $\mathcal { P } _ { 4 } ( \mathbf { R } )$ such that ${ \mathcal { P } } _ { 4 } ( \mathbf { R } ) = U \oplus W .$

Let $W=\operatorname{span}((x-6)^{2})$. Follow the same argument from previous question above.


5) (a) Let $U = \left\{ p \in \mathcal { P } _ { 4 } ( \mathbf { F } ) : p ( 2 ) = p ( 5 ) \right\}$ . Find a basis of 𝑈.

(b) Extend the basis in (a) to a basis of $\mathcal { P } _ { 4 } ( \mathbf { F } )$


(c) Find a subspace 𝑊 of $\mathcal { P } _ { 4 } ( \mathbf { F } )$ such that ${ \mathcal { P } } _ { 4 } ( \mathbf { F } ) = U \oplus W .$

6) (a) Let $U = \left\{ p \in { \mathcal { P } } _ { 4 } ( \mathbf { F } ) : p ( 2 ) = p ( 5 ) = p ( 6 ) \right\}$ . Find a basis of 𝑈.

Consider the list $L=1,(x-5)(x-6)(x-2),(x-5)^{2}(x-6)(x-2)$. 

They have distinct degrees $0, 3, 4$, so they're linearly independent ($3 \le \dim U\leq \dim \mathcal{P}_{4}(\mathbb{F})=5$). We need to find 2 linearly independent polynomials append to $L$ that stay outside $U$. Consider $x,x^{2}\not\in U$. Let $W=\operatorname{span}(x,x^{2})$. 

Check $U\cap W=\{ 0 \}$:
If $ax + bx^2 \in U$, then evaluating at $2, 5, 6$ gives

$$2a + 4b = 5a + 25b = 6a + 36b,$$

which solves to $a = b = 0$. - Apply the **dimension of a sum** theorem together with the **dimension of a subspace** theorem:

$$\dim U + \dim W - \dim(U \cap W) = \dim(U + W) \le \dim \mathcal{P}_4(\mathbf{F}) = 5.$$

- Plug in $\dim W = 2$ and $\dim(U \cap W) = 0$:

$$\dim U + 2 - 0 \le 5 \implies \dim U \le 3.$$

> [!remark] Key Difference from Questions 3, 4, 5, and 7
> - **Codimension 1 (Questions 3, 4, 5, 7):** There is only **1** linear constraint, so $4 \le \dim U \le 5$. Picking **one** polynomial outside $U$ suffices to rule out $\dim U = 5$ via the **subspace of full dimension equals the whole space** theorem — pinning $\dim U = 4$ immediately.
> - **Codimension 2 (Question 6):** There are **2** independent constraints ($p(2) = p(5) = p(6)$), leaving a wider gap: $3 \le \dim U \le 5$. Just finding two polynomials outside $U$ is **not** enough to rule out $\dim U = 4$; you must form $W = \operatorname{span}(x, x^2)$ with $\dim W = 2$, verify $U \cap W = \{0\}$, and apply the **dimension of a sum** theorem together with the **dimension of a subspace** theorem to force $\dim U \le 3$.
> - **Bonus payoff:** Once $U \cap W = \{0\}$ and $\dim U = 3$, $\dim(U + W) = 5$ immediately gives $U + W = \mathcal{P}_4(\mathbf{F})$, which solves **(c)** at the same time.

(b) Extend the basis in (a) to a basis of $\mathcal { P } _ { 4 } ( \mathbf { F } )$

(c) Find a subspace 𝑊 of $\mathcal { P } _ { 4 } ( \mathbf { F } )$ such that ${ \mathcal { P } } _ { 4 } ( \mathbf { F } ) = U \oplus W .$


7) (a) Let $\begin{array} { r } { U = \left\{ p \in \mathcal { P } _ { 4 } ( \mathbf { R } ) : \int _ { - 1 } ^ { 1 } p = 0 \right\} } \end{array}$ . Find a basis of 𝑈.

If $p$ is odd, then $\int_{-1}^{1} p \, dx = 0$ (note: the converse is false — even polynomials can also integrate to $0$ over $[-1,1]$). That gives $x, x^3 \in U$.

For the even powers $x^2$ and $x^4$:
$$\int_{-1}^{1} x^2 \, dx = \frac{2}{3}, \qquad \int_{-1}^{1} x^4 \, dx = \frac{2}{5}, \qquad \int_{-1}^{1} 1 \, dx = 2.$$
Subtracting $\frac{1}{3}$ from $x^2$ and $\frac{1}{5}$ from $x^4$ cancels their integrals:
$$\int_{-1}^{1} \left(x^2 - \frac{1}{3}\right) dx = 0, \qquad \int_{-1}^{1} \left(x^4 - \frac{1}{5}\right) dx = 0.$$

Consider the list
$$L = x,\; x^2 - \frac{1}{3},\; x^3,\; x^4 - \frac{1}{5}.$$
- **Membership:** Each polynomial satisfies $\int_{-1}^{1} p \, dx = 0$, so $L$ is in $U$.
- **Linear independence:** The four polynomials have distinct degrees $1, 2, 3, 4$, so $L$ is linearly independent.
- **Dimension:** By the **dimension of a subspace** theorem, $4 \le \dim U \le \dim \mathcal{P}_4(\mathbb{R}) = 5$. Since $1 \notin U$ ($\int_{-1}^{1} 1 \, dx = 2 \neq 0$), we have $U \neq \mathcal{P}_4(\mathbb{R})$, so by the **subspace of full dimension equals the whole space** theorem, $\dim U \neq 5$, forcing $\dim U = 4$.
- **Conclusion:** By the **linearly independent list of the right length is a basis** theorem, $L$ is a basis of $U$.

(b) Extend the basis in (a) to a basis of $\mathcal { P } _ { 4 } ( \mathbf { R } )$

Since $1 \notin U = \operatorname{span}(L)$, appending $1$ gives the linearly independent list
$$1,\; x,\; x^2 - \frac{1}{3},\; x^3,\; x^4 - \frac{1}{5}$$
of length $5 = \dim \mathcal{P}_4(\mathbb{R})$. By the **linearly independent list of the right length is a basis** theorem, it is a basis of $\mathcal{P}_4(\mathbb{R})$.

(c) Find a subspace 𝑊 of $\mathcal { P } _ { 4 } ( \mathbf { R } )$ such that ${ \mathcal { P } } _ { 4 } ( \mathbf { R } ) = U \oplus W .$

Let $W = \operatorname{span}(1)$.
- **Sum ($U + W = \mathcal{P}_4(\mathbb{R})$):** By the **Span of Combined Spanning Lists = Sum of Subspaces** lemma, $U + W = \operatorname{span}(1, L) = \mathcal{P}_4(\mathbb{R})$.
- **Intersection ($U \cap W = \{0\}$):** By the **dimension of a sum** theorem, $\dim(U \cap W) = \dim U + \dim W - \dim(U + W) = 4 + 1 - 5 = 0$, so $U \cap W = \{0\}$. (Directly: if $p = c \in W$ lies in $U$, then $2c = \int_{-1}^{1} c\,dx = 0 \implies c = 0$.)

Hence $\mathcal{P}_4(\mathbb{R}) = U \oplus W$.

8) Suppose $v _ { 1 } , . . . , v _ { m }$ is linearly independent in 𝑉 and $w \in V .$ Prove that

$$
\dim \operatorname{span} (v _ {1} + w,..., v _ {m} + w) \geq m - 1.
$$




9) Suppose 𝑚 is a positive integer and $p _ { 0 } , p _ { 1 } , . . . , p _ { m } \in \mathcal { P } ( \mathbf { F } )$ are such that each $p _ { k }$ has degree 𝑘. Prove that $p _ { 0 } , p _ { 1 } , . . . , p _ { m }$ is a basis of $\mathcal { P } _ { m } ( \mathbf { F } )$

10) Suppose 𝑚 is a positive integer. For $0 \leq k \leq m$ , let

$$
p _ {k} (x) = x ^ {k} (1 - x) ^ {m - k}.
$$

Show that $p _ { 0 } , . . . , p _ { m }$ is a basis of $\mathcal { P } _ { m } ( \mathbf { F } )$

The basis in this exercise leads to what are called Bernstein polynomials. You can do a web search to learn how Bernstein polynomials are used to approximate continuous functions on [0, 1].

11) Suppose 𝑈 and 𝑊 are both four-dimensional subspaces of $C ^ { 6 } .$ Prove that there exist two vectors in $U \cap W$ such that neither of these vectors is a scalar multiple of the other.

12) Suppose that 𝑈 and 𝑊 are subspaces of $\mathbf { R } ^ { 8 }$ such that dim $U = 3$ , dim $W = 5$ and $U + W = \mathbf { R } ^ { 8 } .$ Prove that $\mathbf { R } ^ { 8 } = U \oplus W .$

13) Suppose 𝑈 and 𝑊 are both five-dimensional subspaces of $\mathbf { R } ^ { 9 } .$ Prove that $U \cap W \neq \{ 0 \}$

14) Suppose 𝑉 is a ten-dimensional vector space and $V _ { 1 } , V _ { 2 } , V _ { 3 }$ are subspaces of 𝑉 with dim $V _ { 1 } = \dim V _ { 2 } = \dim V _ { 3 } = 7 .$ Prove that $V _ { 1 } \cap V _ { 2 } \cap V _ { 3 } \neq \{ 0 \}$

15) Suppose 𝑉 is finite-dimensional and $V _ { 1 } , V _ { 2 } , V _ { 3 }$ are subspaces of 𝑉 with dim 𝑉 + dim n + dim ᵄ9 > 2 dim 𝑉. Prove that $V _ { 1 } \cap V _ { 2 } \cap V _ { 3 } \neq \{ 0 \}$

16) Suppose 𝑉 is finite-dimensional and 𝑈 is a subspace of 𝑉 with $U \neq V .$ Let $n = \dim V$ and 𝑈 = dim 𝑉. Prove that there exist 𝑛 − 𝑚 subspaces of 𝑉, each of dimension 𝑛 − 1, whose intersection equals 𝑈.

17) Suppose that $V _ { 1 } , . . . , V _ { m }$ are finite-dimensional subspaces of 𝑉. Prove that $V _ { 1 } + \cdots + V _ { m }$ is finite-dimensional and

$$
\dim (V _ {1} + \dots + V _ {m}) \leq \dim V _ {1} + \dots + \dim V _ {m}.
$$

The inequality above is an equality ifand only if $V _ { 1 } + \cdots + V _ { m }$ is a direct sum, as will be shown in 3.94.

18) Suppose 𝑉 is finite-dimensional, with dim $V = n \geq 1$ . Prove that there exist one-dimensional subspaces $V _ { 1 } , . . . , V _ { n }$ of 𝐅 such that

$$
V = V _ {1} \oplus \dots \oplus V _ {n}.
$$

19) Explain why you might guess, motivated by analogy with the formula for the number of elements in the union of three finite sets, that if $V _ { 1 } , V _ { 2 } , V _ { 3 }$ are subspaces of a finite-dimensional vector space, then

$$
\begin{array}{l} \dim (V _ {1} + V _ {2} + V _ {3}) \\ \qquad = \dim V _ {1} + \dim V _ {2} + \dim V _ {3} \\ \qquad - \dim (V _ {1} \cap V _ {2}) - \dim (V _ {1} \cap V _ {3}) - \dim (V _ {2} \cap V _ {3}) \\ \qquad + \dim (V _ {1} \cap V _ {2} \cap V _ {3}). \end{array}
$$

Then either prove the formula above or give a counterexample.

20) Prove that if $V _ { 1 } , V _ { 2 }$ , and $V _ { 3 }$ are subspaces of a finite-dimensional vector space, then

$$
\begin{array}{l} \dim (V _ {1} + V _ {2} + V _ {3}) \\ = \dim V _ {1} + \dim V _ {2} + \dim V _ {3} \\ - \frac {\dim (V _ {1} \cap V _ {2}) + \dim (V _ {1} \cap V _ {3}) + \dim (V _ {2} \cap V _ {3})}{3} \\ - \frac {\dim ((V _ {1} + V _ {2}) \cap V _ {3}) + \dim ((V _ {1} + V _ {3}) \cap V _ {2}) + \dim ((V _ {2} + V _ {3}) \cap V _ {1})}{3}. \end{array}
$$


Out of the 20 exercises in **2C**, you don't need to grind all of them—several repeat the exact same pattern (like **3–7**). Here is the high-value set that actually tests every theorem in your `LADR 2C Dimension.md` note:

  

### Must-do Core (7 problems)

- **2** (Classification of subspaces of $\mathbb{R}^3$) — ties **2.37**, **2.38**, and **2.39** together in one proof. _(Skips **1**, which is the easier $\mathbb{R}^2$ warm-up.)_
    
- **9** (Distinct degrees $0, \dots, m \implies$ basis of $\mathcal{P}_m(\mathbb{F})$) — classic **2.38** argument you'll reuse often.
    
- **10** (Bernstein polynomials $x^k(1-x)^{m-k}$) — sharpens linear independence proofs via **2.38**.
    
- **8** ($\dim \operatorname{span}(v_1+w, \dots, v_m+w) \ge m-1$) — good proof flexibility with span and dimension bounds.
    
- **11** (4D subspaces of $\mathbb{C}^6$) — tests **2.43** on intersections. _(Subsumes **13**, so you can skip 13 if 11 feels easy.)_
    
- **15** ($\dim V_1 + \dim V_2 + \dim V_3 > 2\dim V \implies V_1 \cap V_2 \cap V_3 \neq \{0\}$) — general version of **14**; do **15** and skip **14**.
    
- **19** _(unnumbered paragraph after 18 in your OCR)_ — inclusion–exclusion for three subspaces. Essential counterexample trap showing where the set-cardinality analogy breaks.
    

### Quick Pick-One / Optional

- **4** or **7** _(pick just 1 of **3–7**)_ — practice finding a basis and complement $W$ in $\mathcal{P}_4(\mathbb{R})$ (`p''(6) = 0` or $\int_{-1}^1 p = 0$ are the most interesting).
    
- **12** — 2-minute sanity check linking **2.43** directly to direct sums.
    
- **16** — strong synthesis problem (expressing an $m$-dimensional subspace as an intersection of $n-m$ subspaces of dimension $n-1$).
    
- **17, 18, 20** — optional stretch; **20** is just a clever averaging trick applying **2.43** three times.
    

Want to start by working through **19** (the inclusion–exclusion trap) or **15**?