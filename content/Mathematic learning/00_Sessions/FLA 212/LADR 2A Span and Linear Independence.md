
# Span

We write list of vectors without surrounding parentheses. For example $v_{1},\dots,v_{m}$ is a list of length $m$ of vector in $V$.

> [!definition] Linear Combination
> A linear combination of list $v_{1},\dots,v_{m}$ of vectors in $V$ is a vector of the form
> $$
> a_{1}v_{1}+\dots+a_{m}v_{m},
> $$
> where $a_{1},\dots,a_{m}\in \mathbb{F}$.

> [!definition] Span
> The set of all linear combinations of a list of vectors $v_{1},\dots,v_{m}$ in $V$ is called the span of $v_{1},\dots,v_{m}$, denoted by $\operatorname{span}(v_{1},\dots,v_{m})$. In other words,
> $$
> \operatorname{span}(v_{1},\dots,v_{m})=\{ a_{1}v_{1}+\dots+a_{m}v_{m}\mid a_{1},\dots,a_{m}\in \mathbb{F} \}
> $$
> The span of the empty list $()$ is defined to be $\{ 0 \}$.


> [!theorem] 2.6 Span is the smallest containing subspace
> The span of a list of vectors in $V$ is the smallest subspace of $V$ containing all the vectors in the list.

^thm-2-6

*(Previous note: ![[2.8 Subspace#^1a400a]] — [[2.8 Subspace#^1a400a]])*


> [!definition] spans
> If $\operatorname{span}(v_{1},\dots,v_{m})$ equals $V$, we say that the list $v_{1},\dots,v_{m}$ spans $V$


> [!definition] Finite-dimensional vector space
> A vector space is called finite-dimensional if some list of vectors in it spans the space.

Example:
$\mathbb{F}^{n}$ is a finite-dimensional vector space over $\mathbb{F}$, because it span by $(1,0,\dots,0),(0,1,0,\dots,0)+\dots+(0,\dots,0,1)$


## Polynomial

> [!definition] Polynomial $\mathcal{P}(\mathbb{F})$
> - A function $p:\mathbb{F}\to \mathbb{F}$ is called a polynomial with coefficients in $\mathbb{F}$ if there exists $a_{0},\dots,a_{m}\in \mathbb{F}$ such that
> $$
> p(z)=a_{0}+a_{1}z+a_{2}z^{2}+\dots+a_{m}z^{m}
> $$
> for all $z\in \mathbb{F}$.
> - $\mathcal{P}(\mathbb{F})$ is the set of all polynomials with coefficients in $\mathbb{F}$.

> [!remark]
> The $m$ here is just an arbitrary nonnegative integer which suggest that $p(z)$ is finite in length if we view the $z^{i}$ as a list of function. Later we will see $\operatorname{deg}p=m$.


> [!definition]
> degree of a polynomial,  $\operatorname{deg}p$
> - A polynomial $p\in \mathcal{P}(\mathbb{F})$ is said to have degree $m$ if there exist scalars $a_{0},a_{1},\dots,a_{m}\in \mathbb{F}$ with $a_{m}\neq 0$ such that for every $z\in \mathbb{F}$, we have
> $$
> p(z)=a_{0}+a_{1}z+\dots+a_{m}z^{m}
> $$
> - The polynomial that is identically $0$ is said to have degree $-\infty$.
> - The degree of a polynomial $p$ is denoted by $\operatorname{deg }p$

> [!definition]
> 
> $\mathcal{P}_{m}(\mathbb{F})$
> For $m$ a nonnegative integer, $P_{m}(\mathbb{F})$ denote the set of all polynomial with coefficient $\mathbb{F}$ and degree at most $m$.

If $m$ is a nonnegative integer, then $\mathcal{P}_{m}(\mathbb{F})=\operatorname{span}(1,\mathbf{z}\dots,z^{m})$. (Here we use $z^{k}$ to denote a function).Thus $\mathcal{P}_{m}(\mathbb{F})$ is a finite-dimensional vector space with dimension $m+1$.


> [!question]
> Is $\mathcal{P}(\mathbb{F})$ finite-dimensional?
> No, consider arbitrary list of element of $\mathcal{P}(\mathbb{F})$. Let $m$ denote the highest degree of the polynomial in this list. Then every polynomial in the span of this list has degree at most $m$.
> 
> - We can always find a function in $\mathcal{P}(\mathbb{F})$ such that $z^{m+1}$ that is not in the span of our list. Hence, no list spans $\mathcal{P}(\mathbb{F})$. Thus, $\mathcal{P}(\mathbb{F})$ is infinite dimensional

^b75953

> [!remark] Finite Degree vs. Infinite Dimension
> - **Each polynomial** $p \in \mathcal{P}(\mathbb{F})$ has **finite degree** (stops at some $a_m z^m$), and linear combinations are always **finite sums**—so infinite power series like $e^x = \sum_{k=0}^\infty \frac{x^k}{k!}$ are limits, not polynomials.
> - **The space $\mathcal{P}(\mathbb{F})$** is **infinite-dimensional** because there is no finite ceiling on degree—no finite list spans it (you need the infinite **sequence** $1, z, z^2, \dots$).
>
> > [!question] By Lagrange interpolation, can every continuous/smooth function be written as a polynomial (so $C([0,1]) = \mathcal{P}(\mathbb{R})$)?
> > No. Lagrange interpolation only matches $f$ at **finitely many chosen points**, not on all of $[0,1]$. Even for a smooth function like $e^x$, taking the $(m+1)$th derivative rules out equality with any degree-$m$ polynomial—and linear combinations in $\operatorname{span}$ are always finite sums, so infinite series like $\sum_{k=0}^{\infty} \frac{x^k}{k!}$ are limits, not elements of $\mathcal{P}(\mathbb{R})$ (nor do non-differentiable functions like $|x - \tfrac{1}{2}|$ even have a power series). Thus $\mathcal{P}(\mathbb{R}) \subsetneq C([0,1])$.

> [!remark] Vectors vs. Lists
> Only in $\mathbb{F}^n$ is a vector literally a list (tuple) of numbers $(x_1, \dots, x_n)$. In a general vector space $V$, a **vector** is simply any element of $V$ (e.g., a polynomial in $\mathcal{P}_4(\mathbb{F})$, a continuous function in $C([0,1])$, or an infinite sequence in $\mathbb{F}^\infty$).
> - **With parentheses** $(x_1, \dots, x_n)$: one vector in $\mathbb{F}^n$.
> - **Without parentheses** $v_1, \dots, v_m$: a list of vectors in $V$ (only the scalar coefficients $a_i$ in $\sum a_i v_i$ must be numbers in $\mathbb{F}$).

---
# Linear Independence 

Suppose $v_{1},\dots.v_{m}\in V$ and $v\in \operatorname{span}(v_{1},\dots,v_{m})$. Then by definition $v\in \{ a_{1}v_{1}+\dots+a_{m}v_{m}\mid a_{1},\dots,a_{m}\in \mathbb{F} \}$. Hence, there exist $a_{1},\dots,a_{m}\in \mathbb{F}$ such that
$$
v=a_{1}v_{1}+\dots+a_{m}v_{m}
$$

Consider there exist another linear combination such that
$$
v=c_{1}v_{1}+\dots+c_{m}v_{m}
$$

Subtracting the equation we ger
$$
0=(a_{1}-c_{1})v_{1}+\dots+(a_{m}-c_{m})v_{m}
$$

If such a linear combination is unique then $a_{i}=c_{i}\implies a_{i}-c_{i}=0$ for all $i=1,\dots,m$. Hence, the solution set of homogeneous system help us to determine if it is linear independence or not. (if a list of vector provide unique linear combination for any vector in  $\mathbb{F}^{m}$ means linearly independent and the easiest to determine is to consider 0 vector)(Unique representation)

> [!definition] Linearly independent
> - A list $v_{1},\dots,v_{m}$ of vectors in $V$ is called linearly independent iff choice of $a_{1},\dots,a_{m}\in \mathbb{F}$ that makes
> 
> $$
> a_{1}v_{1}+\dots.+a_{m}v_{m}=0
> $$
> 
> is $a_{1}=\dots.=a_{m}=0$.
> - The empty list $()$ is also declared to be linearly independent

[[1.7 Linear Independence]]

> [!definition] Linearly dependent
> - A list of vectors in $V$ is called linearly dependent if it is not linearly independent
> - In other words, a list $v_{1},\dots,v_{m}$ of vectors in $V$ is linearly dependent if there exist $a_{1},\dots,a_{m}\in \mathbb{F}$ not all 0, such that $a_{1}v_{1}+\dots+a_{m}v_{m}=0$.


If some vector in a list of vectors in $V$ is a linear combination of the other vectors, then the list is linearly dependent.

[[1.7 Linear Independence#^bdbb63]] this statement combine with the spanning set theorem [[4.3 Linearly Independent Sets, Bases#^16c047]] form linear dependence lemma to prove the result below:

> [!theorem] Length of linearly independent list$\leq$ length of spanning list
> In a finite-dimensional vector space, the length of every linearly independent list of vectors is less than or equal to the length of every spanning list of vectors.
> 

^0a6bf7

> [!remark]
> It is equivalent to this statement [[4.5 The Dimension of a Vector Space#^f0fca5]]  but in Axler book, he introduce this theorem before basis and he prove without using matrix.
> 
> Matrix-oriented textbooks (such as David C. Lay's _Linear Algebra and Its Applications_) usually prove using $n$ vectors in $\mathbb{R}^n$ with more columns than rows guarantees a free variable in $A\mathbf{x} = \mathbf{0}$—and then use it to establish $n \le m$ so they can prove that every basis of $V$ has the same size. More abstract texts (such as Sheldon Axler's _Linear Algebra Done Right_) often prove the unified statement directly (_length of any linearly independent list $\le$ length of any spanning list_), which turns both of your theorems into immediate special cases by substituting a basis on either side.



Proof:
Suppose that $u_{1},\dots,u_{m}$ is linearly independent in $V$. Suppose also that $w_{1},\dots,w_{n}$ spans $V$. We need to show that $m\leq n$. 

Step 1:
Let $B$ be the list $w_{1},\dots,w_{n}$. Note that $B$ spans $V$, hence $u_{1}\in \operatorname{span}(B)$. Thus, if we adjoint $u_{1}$ at the beginning of this list produces a linearly dependent list
$$
u_{1},w_{1},\dots,w_{n}
$$
is linearly dependent.

Note that $u_{1} \neq 0$,(because the list $u_{1},\dots,u_{m}$ is linearly independent) by lemma above, there exist a vector $w's$ that is in span of the previous vectors. And by spanning set theorem, we can throw away the particular $w's$ and still spans $V$. 

Step $k$. for $k=2,\dots,m$
[^1]Note that the list $B$ from step $k-1$ spans $V$. Hence, attaching $u_{k}$ which equivalent to attaching $u_{1},\dots,u_{k}$, we will get
$$
u_{1},\dots,u_{k},w_{j}'s
$$
where $w_{j}'s$ is the remaining vector in $B$. and the list is linearly dependent ($u_{k}\in \operatorname{span}(u_{1},\dots,u_{k-1},w_{j}'s)$) . Since the list $u_{1},\dots,u_{k}$ is linearly independent, then by the lemma there exist some remaining $w_{j}'s$ that is in spans of previous vector. Hence, by spanning set theorem we can throw away the particular $w_{j}'s$ to form a new list $B$ (of length $n$) that still spans $V$.

After step $m$, we have added all the $u's$ and the process stops.  At each step the linear dependence lemma implies that there is some $w$ to remove. Thus, there are at least as many $w's$ as $u's$. $\blacksquare$

[^1]: If we prove using induction then this is exactly come from the induction hypothesis, and P(n) will be: After step $k$, there exists a list of length $n$ consisting of $u_1, \dots, u_k$ together with $n - k$ of the original $w_j$'s that spans $V$. 


> [!theorem] Finite-dimensional subspaces
> Every subspace of a finite-dimensional vector space is finite-dimensional

^e92db5

Proof:
Suppose $V$ is finite-dimensional and $U$ is a subspace of $V$. There exists a list of vector $(v_{1},\dots,v_{n})$ that spans $V$. since $U\subseteq V$, every vector in $U$ is in $\operatorname{span}(v_{1},\dots,v_{n})$. Hence, $U\subseteq \operatorname{span}(v_{1},\dots,v_{n})$. (Which does not work)

In fact we need to use the previous lemma and theorem to prove. 

If $U=\{ 0 \}$, the empty list $()$ spans $U$, so $U$ is finite-dimensional. 

If $U \neq 0$, we can pick a vector $u_{1}\in U$, of $\operatorname{span}(u_{1})=U$, stop; otherwise pick $u_{2}\in U\setminus \operatorname{span}(u_{1})$. We keep on do the same process to construct a list that is linearly independent, by the spanning set theorem. And by the theorem above, this linearly independent list cannot be longer than any spanning list of $V$. Thus, the process eventually terminates, which means that $U$ is finite-dimensional. $\blacksquare$

---
# Exercise 2A

1) Find a list of four distinct vectors in $\mathbf { F } ^ { 3 }$ whose span equals
$$
\{(x, y, z) \in \mathbf {F} ^ {3}: x + y + z = 0 \}.
$$

Note that we can use the vector parameter form, and free variable to find the spanning set but the problem is Axler didn't teach this kind of thing, so we need to do it by inspection rather than an algorithm.

Let's try to choose any list in the set for example $(-1,0,1),(1,-1,0),(0,1,-1),(0,0,0)$. 

Show $\operatorname{span}((-1,0,1),(1,-1,0),(0,1,-1),(0,0,0))= U$:
$$
\begin{align}
a_{1}(1,-1,0)+a_{2}(1,0,-1)+a_{3}(0,1,-1)+a_{4}(0,0,0)&=(a_{1}+a_{2},-a_{1}+a_{3},-a_{2}-a_{3})
\end{align}
$$

Now consider their sum of coordinate,
$$
\begin{align}
a_{1}+a_{2}-a_{1}+a_{3}-a_{2}-a_{3}&=0
\end{align}
$$
Hence, $\operatorname{span}((-1,0,1),(1,-1,0),(0,1,-1),(0,0,0))\subseteq U$. 

Given any $(x,y,z)$ such that $x+y+z=0\implies x=-y-z$.

Let $a_{3}=0$, then we have
$$
\begin{align}
-a_{1}&=y \\
-a_{2}&=z
\end{align}
$$
which implies that $a_{1}=-y$ and $a_{2}=-z$. Hence, 

$$
(-y)(1, -1, 0) + (-z)(1, 0, -1) + 0(0, 1, -1) + 0(0, 0, 0) = (x, y, z)
$$
Hence, $U\subseteq\operatorname{span}((-1,0,1),(1,-1,0),(0,1,-1),(0,0,0))$. And thus we show that the set is spans by these 4 distinct vector.

> [!remark]
> Before this we only need to prove that $U\subseteq \operatorname{span}(B)$ for some $B\subseteq U$ to conclude $U=\operatorname{span}(B)$ because in C Lay Book $U$ is assume to be a nice vector space, hence $\operatorname{span}(B)\subseteq U$ holds trivially.
>
>On the other hand, we can show that it is actually a subspace first


2) Prove or give a counterexample: If $v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 }$ spans 𝑉, then the list

$$
v _ {1} - v _ {2}, v _ {2} - v _ {3}, v _ {3} - v _ {4}, v _ {4}
$$
also spans 𝑉.

**Approach 1: Direct Linear Combination**:

Since $v_1, v_2, v_3, v_4$ spans $V$, we have

$$V = \{ a_1 v_1 + a_2 v_2 + a_3 v_3 + a_4 v_4 \mid a_1, a_2, a_3, a_4 \in \mathbf{F} \}.$$

Note that

$$\begin{aligned} \operatorname{span}(v_1 - v_2, v_2 - v_3, v_3 - v_4, v_4) &= \{ a_1(v_1 - v_2) + a_2(v_2 - v_3) + a_3(v_3 - v_4) + a_4 v_4 \mid a_1, a_2, a_3, a_4 \in \mathbf{F} \} \\ &= \{ a_1 v_1 + (a_2 - a_1) v_2 + (a_3 - a_2) v_3 + (a_4 - a_3) v_4 \mid a_1, a_2, a_3, a_4 \in \mathbf{F} \} \\ &= \{ c_1 v_1 + c_2 v_2 + c_3 v_3 + c_4 v_4 \mid c_1, c_2, c_3, c_4 \in \mathbf{F} \} \\ &= V. \end{aligned}$$

The third equality holds because:

- **($\subseteq$)** For any $a_1, a_2, a_3, a_4 \in \mathbf{F}$, let $c_1 = a_1$, $c_2 = a_2 - a_1$, $c_3 = a_3 - a_2$, and $c_4 = a_4 - a_3$.
    
- **($\supseteq$)** For any $c_1, c_2, c_3, c_4 \in \mathbf{F}$, let $a_1 = c_1$, $a_2 = c_1 + c_2$, $a_3 = c_1 + c_2 + c_3$, and $a_4 = c_1 + c_2 + c_3 + c_4$.
    

Hence, $v_1 - v_2, v_2 - v_3, v_3 - v_4, v_4$ spans $V$. $\square$

 **Approach 2: Subspace Closure**

Let $W = \operatorname{span}(v_1 - v_2, v_2 - v_3, v_3 - v_4, v_4)$. Since every vector in the list belongs to $V$, it follows that $W \subseteq V$.

To show $V \subseteq W$, work backward to show that each original vector belongs to $W$:

1. $v_4 \in W$ (directly from the spanning list).
2. $v_3 = (v_3 - v_4) + v_4 \in W$ (sum of two vectors in $W$).
3. $v_2 = (v_2 - v_3) + v_3 \in W$ (using $v_3 \in W$ from step 2).
4. $v_1 = (v_1 - v_2) + v_2 \in W$ (using $v_2 \in W$ from step 3).


Because $W$ is a subspace containing $v_1, v_2, v_3, v_4$, it must contain all linear combinations of them. Therefore,

$$V = \operatorname{span}(v_1, v_2, v_3, v_4) \subseteq W.$$

Combining both inclusions gives $W = V$. $\square$


3) Suppose $v _ { 1 } , . . . , v _ { m }$ is a list of vectors in 𝑉. For $k \in \{ 1 , . . . , m \}$ , let

$$
w _ {k} = v _ {1} + \dots + v _ {k}.
$$

Show that span $( v _ { 1 } , . . . , v _ { m } ) = \operatorname { s p a n } ( w _ { 1 } , . . . , w _ { m } )$

Let $U = \operatorname{span}(v_1, \dots, v_m)$ and $W = \operatorname{span}(w_1, \dots, w_m)$.

Given $w_k = v_1 + \dots + v_k$ for $k \in \{1, \dots, m\}$, we have $w_k \in \operatorname{span}(v_1, \dots, v_k)$. Thus,

1. $w_1 \in \operatorname{span}(v_1) \subseteq U$

2. $w_2 \in \operatorname{span}(v_1, v_2) \subseteq U$
$\vdots$
3. $w_m \in \operatorname{span}(v_1, \dots, v_m) = U$

Thus, each vector in $W = \operatorname{span}(w_1, \dots, w_m)$ is a linear combination of vectors in $U$. Hence, $W \subseteq U$.

To show $U \subseteq W$:

1. $w_1 = v_1 \implies v_1 \in \operatorname{span}(w_1) \implies v_1 \in W$

2. $w_2 = v_1 + v_2 \implies v_2 = w_2 - v_1 \implies v_2 \in W$

$\vdots$

$v_k = w_k - w_{k-1} \implies v_k \in W$ (for $k \in \{2, \dots, m\}$)

3. $v_m \in W$


Hence, $U \subseteq W$. Therefore, $W = U$. $\square$


4 (a) Show that a list of length one in a vector space is linearly independent if and only if the vector in the list is not 0.

- **($\Leftarrow$)** Suppose $v_1 \neq 0$. If $a v_1 = 0$ for some $a \in \mathbf{F}$, then $a = 0$. By definition, $v_1$ is linearly independent.

- **($\Rightarrow$)** We prove the contrapositive: suppose $v_1 = 0$. Then $a v_1 = 0$ holds for any nonzero $a \in \mathbf{F}$ (for example, $a = 1$). By definition, $v_1$ is linearly dependent. $\square$

(b) Show that a list of length two in a vector space is linearly independent if and only if neither of the two vectors in the list is a scalar multiple of the other.

- **($\Leftarrow$)** Without loss of generality, suppose $v_1 = c v_2$ for some $c \in \mathbf{F}$. Then

$$1 \cdot v_1 + (-c) v_2 = 0.$$

Since the coefficient of $v_1$ is $1 \neq 0$, the list $v_1, v_2$ is linearly dependent by definition.

- **($\Rightarrow$)** Suppose $v_1, v_2$ is linearly dependent. Then there exist $c_1, c_2 \in \mathbf{F}$, not both zero, such that
$$c_1 v_1 + c_2 v_2 = 0.$$

- If $c_1 \neq 0$, then $v_1 = -\dfrac{c_2}{c_1} v_2$, so $v_1$ is a scalar multiple of $v_2$.

- If $c_2 \neq 0$, then $v_2 = -\dfrac{c_1}{c_2} v_1$, so $v_2$ is a scalar multiple of $v_1$.


In either case, one vector is a scalar multiple of the other. $\square$

5) Find a number 𝑡 such that

$$
(3, 1, 4), (2, - 3, 5), (5, 9, t)
$$

is not linearly independent in $\mathbf { R } ^ { 3 } .$

Consider the equation
$$
\begin{align}
a(3,1,4)+b(2,-3,5)+c(5,9,t)=0
\end{align}
$$
Hence, we can form a system
$$
\begin{align}
3a+2b+5c&=0 \\
a-3b+9c&=0 \\
4a+5b+ct&=0
\end{align}
$$

We need to solve the system by row reduce the coefficient matrix, and determine $t$ which make the system have infinitely solution.

Start with the coefficient matrix:

$$\begin{pmatrix} 3 & 2 & 5 \\ 1 & -3 & 9 \\ 4 & 5 & t \end{pmatrix}$$

**Step 1:** Swap $R_1$ and $R_2$ to get a leading $1$ in the top-left corner:

$$\xrightarrow{R_1 \leftrightarrow R_2} \begin{pmatrix} 1 & -3 & 9 \\ 3 & 2 & 5 \\ 4 & 5 & t \end{pmatrix}$$

**Step 2:** Eliminate the entries below the first pivot ($R_2 \leftarrow R_2 - 3R_1$ and $R_3 \leftarrow R_3 - 4R_1$):

$$\xrightarrow{\substack{R_2 - 3R_1 \\ R_3 - 4R_1}} \begin{pmatrix} 1 & -3 & 9 \\ 0 & 11 & -22 \\ 0 & 17 & t - 36 \end{pmatrix}$$

**Step 3:** Scale $R_2$ by $\frac{1}{11}$ to get a leading $1$ in the second row:

$$\xrightarrow{\frac{1}{11}R_2} \begin{pmatrix} 1 & -3 & 9 \\ 0 & 1 & -2 \\ 0 & 17 & t - 36 \end{pmatrix}$$

**Step 4:** Eliminate the entry below the second pivot ($R_3 \leftarrow R_3 - 17R_2$):

$$\xrightarrow{R_3 - 17R_2} \begin{pmatrix} 1 & -3 & 9 \\ 0 & 1 & -2 \\ 0 & 0 & t - 2 \end{pmatrix}$$

For the homogeneous system to have infinitely many solutions (a free variable), the last row must be all zeros:

$$t - 2 = 0 \implies t = 2.$$

Quick check: when $t = 2$, taking $c = 1$ gives $b = 2$ and $a = -3$, and indeed

$$-3(3, 1, 4) + 2(2, -3, 5) + 1(5, 9, 2) = (0, 0, 0).$$

6) Show that the list (2, 3, 1), (1, −1, 2), (7, 3, 𝑐) is linearly dependent in $\mathbf { F } ^ { 3 }$ if and only if $c = 8$

Suppose the list is linearly dependent and solve for  the system using row reduction on coefficient matrix and last row=0$\implies c=8$.

[[1.2 Row Reduction and Echelon Forms]]

Backward direction, suppose $c=8$, then find the non zero solution for the system (can obtain from the RREF of matrix)


7) (a) Show that if we think of 𝐂 as a vector space over 𝐑, then the list $1 + i , 1 - i$ is linearly independent.

Suppose there exist $c_{1},c_{2}\in \mathbb{R}$ such that
$$
\begin{align}
c_{1}(1+i)+c_{2}(1-i)&=0 \\
c_{1}+c_{2}+(c_{1}-c_{2})i&=0+0i
\end{align}
$$
Since complex number is an order pair of real number, hence it follow that
$$
\begin{align}
c_{1}+c_{2}&=0 \\
c_{1}-c_{2}&=0
\end{align}
$$

Adding 2 equation we get
$$
\begin{align}
2c_{1}&=0 \\
c_{1}&=0
\end{align}
$$
and thus
$$
\begin{align}
c_{1}+c_{2}&=0 \\
c_{2}&=0
\end{align}
$$
Hence, by definition, the list are linearly independent.


(b) Show that if we think of 𝐂 as a vector space over $\mathbb{C}$, then the list $1 + i , 1 - i$ is linearly dependent.

Note that
$$
\begin{align}
-i(1+i)=1-i
\end{align}
$$
Since $-i\in \mathbb{C}$ which is a valid scalar in $\mathbb{C}$ over $\mathbb{C}$. Hence, one them is scalar multiple of the other and thus the list are linearly dependent.

8) Suppose $v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 }$ is linearly independent in 𝑉. Prove that the list
$$
v _ {1} - v _ {2}, v _ {2} - v _ {3}, v _ {3} - v _ {4}, v _ {4}
$$
is also linearly independent.

By definition, 
$$
\begin{align}
c_{1}v_{1}+c_{2}v_{2}+c_{3}v_{3}+c_{4}v_{4}=0\implies c_{1}=c_{2}=c_{3}=c_{4}=0
\end{align}
$$
Now suppose $a_{1},a_{2},a_{3},a_{4}\in \mathbb{F}$ such that
$$
\begin{align}
a_{1}(v_{1}-v_{2})+a_{2}(v_{2}-v_{3})+a_{3}(v_{3}-v_{4})+a_{4}v_{4}&=0 \\
a_{1}v_{1}+(a_{2}-a_{1})v_{2}+(a_{3}-a_{2})v_{3}+(a_{4}-a_{3})v_{4}&=0
\end{align}
$$

Now by linear independence of $v_{1},v_{2},v_{3},v_{4}$,
$$
\begin{align}
a_{1}&=0 \\
a_{2}-a_{1}&=0 \\
a_{3}-a_{2}&=0 \\
a_{4}-a_{3}&=0
\end{align}
$$
which implies that $a_{1}=a_{2}=a_{3}=a_{4}=0$. $\blacksquare$

> [!remark]
> What is the relation of this problem with problem (2)? 
> Note that in both question we are actually mapping each vector in the original list to a new list. It is mapping form by using linear extension, and since the list of vector being mapped spans the same vector space and linearly independence. Thus The single structural property is that the map
> 
> $$(a_1, a_2, a_3, a_4) \longmapsto (a_1,\; a_2 - a_1,\; a_3 - a_2,\; a_4 - a_3)$$
> 
> is **invertible** (i.e., **bijective**)
>
>Even though each vector in the new list is the combination of the vector in original list, it doesn't  means that they are always bijective



9) Prove or give a counterexample: If $v _ { 1 } , v _ { 2 } , . . . , v _ { m }$ is a linearly independent list of vectors in $V ,$ then

$$
5 v _ {1} - 4 v _ {2}, v _ {2}, v _ {3}, \dots , v _ {m}
$$

is linearly independent.

Suppose $c_{1},c_{2},\dots,c_{m}\in \mathbb{F}$ such that
$$
\begin{align}
c_{1}(5v_{1}-4v_{2})+c_{2}(v_{2})+\dots+c_{m}v_{m}&=0 \\
5c_{1}v_{1}+(-4c_{1}+c_{2})v_{2}+\dots+c_{m}v_{m}&=0 
\end{align}
$$
By linear independence of $v_{1},v_{2},\dots,v_{m}$, we have $c_{1}=c_{2}=\dots=c_{m}=0$. Hence, it is linearly independent.


10) Prove or give a counterexample: If $v _ { 1 } , v _ { 2 } , . . . , v _ { m }$ is a linearly independent list of vectors in 𝑉 and $\lambda \in \mathbf { F }$ with $\lambda \neq 0$ , then $\lambda v _ { 1 } , \lambda v _ { 2 } , . . . , \lambda v _ { m }$ is linearly independent.

Proof:
Suppose $c_{1},c_{2},\dots ,c_{m}\in \mathbb{F}$ such that
$$
\begin{align}
c_{1}\lambda v_{1}+c_{2}\lambda v_{2}+\dots+c_{m}\lambda v_{m}&=0 \\
\lambda(c_{1}v_{1}+c_{2}v_{2}+\dots+c_{m}v_{m})&=0 \\
c_{1}v_{1}+c_{2}v_{2}+\dots+c_{m}v_{m}&=0 \qquad \text{Since }\lambda \neq 0 
\end{align}
$$
By linear independence of $v_{1},v_{2},\dots,v_{m}$, we have $c_{1}=c_{2}=\dots=c_{m}=0$. Hence, the new list of vector is linearly independent.

> [!remark]
> It holds even though with distinct $\lambda$, and it also holds for spanning property

11) Prove or give a counterexample: If $v _ { 1 } , . . . , v _ { m }$ and $w _ { 1 } , . . . , w _ { m }$ are linearly independent lists of vectors in 𝑉, then the list $v _ { 1 } + w _ { 1 } , . . . , v _ { m } + w _ { m }$ is linearly independent.

It is not true. Let $V=\mathbb{F}^{3}$ and $m=2$. Suppose $v_{1}=(0,0,1)$, $v_{2}=(1,0,0)$ and the list $v_{1},v_{2}$ is linearly independent trivially.

Let $w_{1}=v_{2}=(1,0,0)$ and $w_{2}=v_{1}=(0,0,1)$. Note that the list $w_{1},w_{2}$ is also linearly independent. Hence,

$$
\begin{align}
v_{1}+w_{1}&=v_{1}+v_{2}=v_{2}+v_{1}=v_{2}+w_{2}
\end{align}
$$
Since, they are multiple of each other, it follow that they are linearly dependent.


12) Suppose $v _ { 1 } , . . . , v _ { m }$ is linearly independent in 𝑉 and $w \in V .$ Prove that if $v _ { 1 } + w , . . . , v _ { m } + w$ is linearly dependent, then $w \in \mathfrak { s p a n } ( v _ { 1 } , . . . , v _ { m } )$

Proof:
Let $c_{1},c_{2},\dots,c_{m}\in \mathbb{F}$ such that
$$
\begin{align}
c_{1}(v_{1}+w)+c_{2}(v_{2}+w)+\dots+c_{m}(v_{m}+w)&=0 \\
c_{1}v_{1}+c_{2}v_{2}+\dots+c_{m}v_{m}&=-(c_{1}+c_{2}+\dots+c_{m})w
\end{align}
$$

Since $v _ { 1 } + w , . . . , v _ { m } + w$ is linearly dependent, we can choose $c_1, \dots, c_m \in \mathbb{F}$ not all zero so that the equation above holds.

We claim that $c_{1}+c_{2}+\dots+c_{m} \neq 0$. Suppose for the sake of contradiction that $c_{1}+c_{2}+\dots+c_{m} = 0$. Then the equation reduces to
$$
c_{1}v_{1}+c_{2}v_{2}+\dots+c_{m}v_{m}=0.
$$
Since $v_{1},\dots,v_{m}$ is linearly independent, this forces $c_{1}=c_{2}=\dots=c_{m}=0$, contradicting that at least one $c_{i}$ is nonzero.

Therefore, $c_{1}+c_{2}+\dots+c_{m} \neq 0$. Dividing both sides by $-(c_{1}+c_{2}+\dots+c_{m})$ gives
$$
w = -\frac{c_{1}}{c_{1}+\dots+c_{m}}v_{1} - \frac{c_{2}}{c_{1}+\dots+c_{m}}v_{2} - \dots - \frac{c_{m}}{c_{1}+\dots+c_{m}}v_{m}.
$$
Hence, $w \in \operatorname{span}(v_{1},\dots,v_{m})$. $\blacksquare$


> [!remark] Insight (LADR 2A.12)
> - **Contrapositive:** Shifting a linearly independent list $v_1, \dots, v_m$ by any $w \notin \operatorname{span}(v_1, \dots, v_m)$ always keeps it linearly independent.
> - **Geometric (affine combination):** Setting $S = c_1 + \dots + c_m \neq 0$ gives $-w = \sum \frac{c_i}{S} v_i$ with coefficients summing to $1$. That places $-w$ on the **affine line/plane** through the tips of $v_1, \dots, v_m$ (a flat sheet that doesn't have to pass through $0$), so shifting by $w$ drags that sheet right through the origin.

Compare it with $\operatorname{span}$:

- **Linear span (subspace):** $\{a_1 v_1 + \dots + a_m v_m \mid a_i \in \mathbb{F}\}$ — no restriction on the $a_i$, so it **always** passes through $(0, 0)$.
    
- **Affine line/plane:** $\{a_1 v_1 + \dots + a_m v_m \mid a_1 + \dots + a_m = 1\}$ — the coefficients are forced to **sum to $1$**, which pins the flat sheet directly onto the tips of $v_1, \dots, v_m$ instead of forcing it through $(0, 0)$.

```html-embed
ladr_2a_12_affine_shift.html
```

*(You can also open the standalone visualizer tab in Obsidian: [[attachments/ladr_2a_12_affine_shift.html|ladr_2a_12_affine_shift.html]])*


13) Suppose $v _ { 1 } , . . . , v _ { m }$ is linearly independent in 𝑉 and $w \in V .$ Show that $v _ { 1 } , . . . , v _ { m } ,w$ is linearly independent $\iff w \not \in \operatorname { s p a n } ( v _ { 1 } , . . . , v _ { m } )$

Forward direction using contrapositive: 
Suppose $w\in \operatorname{span}(v_{1},\dots,v_{m})$. Then there exist $a_{1},a_{2},\dots,a_{m}\in \mathbb{F}$ such that
$$
\begin{align}
a_{1}v_{1}+a_{2}v_{2}+\dots+a_{m}v_{m}=w
\end{align}
$$

Note that
$$a_1 v_1 + a_2 v_2 + \dots + a_m v_m + (-1)w = 0.$$
Since the coefficient of $w$ is $-1 \neq 0$, the list $v_{1},\dots,v_{m},w$ is linearly dependent.

Backward direction using contrapositive: 
Suppose  $v _ { 1 } , . . . , v _ { m } ,w$ is linearly dependent. Then there exist $c_1, \dots, c_m, c_{m+1} \in \mathbb{F}$, not all zero, such that
$$c_1 v_1 + \dots + c_m v_m + c_{m+1}w = 0.$$
- We must have $c_{m+1} \neq 0$: otherwise $c_1 v_1 + \dots + c_m v_m = 0$, which forces $c_1 = \dots = c_m = 0$ by linear independence of $v_1, \dots, v_m$, contradicting that not all coefficients are zero.
- Dividing by $c_{m+1}$ gives
$$w = -\frac{c_1}{c_{m+1}}v_1 - \dots - \frac{c_m}{c_{m+1}}v_m \in \operatorname{span}(v_1, \dots, v_m).$$


14) Suppose $v _ { 1 } , . . . , v _ { m }$ is a list of vectors in 𝑉. For $k \in \{ 1 , . . . , m \}$ , let

$$
w _ {k} = v _ {1} + \dots + v _ {k}.
$$

Show that the list $v _ { 1 } , . . . , v _ { m }$ is linearly independent if and only if the list $w _ { 1 } , . . . , w _ { m }$ is linearly independent.

Forward direction:
Suppose $v_1, \dots, v_m$ is linearly independent. Consider the vector equation below
$$
\begin{align}
a_{1}w_{1}+a_{2}w_{2}+\dots+a_{m}w_{m}&=0 \\
a_{1}(v_{1})+a_{2}(v_{1}+v_{2})+\dots+a_{m}(v_{1}+\dots+v_{m})&=0
\end{align}
$$

By expanding and combining the like terms 

$$
\begin{align}
(a_{1}+a_{2}+\dots+a_{m})v_{1}+(a_{2}+\dots+a_{m})v_{2}+\dots+a_{m}v_{m}&=0
\end{align}
$$

Hence, by linear independence of $v_{1},\dots,v_{m}$, it implies that
$$
\begin{align}
a_{1}+a_{2}+\dots+a_{m}&=0 \\
a_{2}+\dots+a_{m}&=0 \\
\vdots  \\
a_{m}&=0
\end{align}
$$

By solving the system we get $a_{m}=a_{m-1}=\dots=a_{2}=a_{1}=0$.

Backward direction:
We can rewrite $v_{1},\dots,v_{m}$ in term of $w_{1},\dots,w_{m}$:
$$
\begin{align}
v_{1}&=w_{1} \\
v_{2}&= w_{2}-w_{1} \\
v_{3}&=w_{3}-w_{2} \\
\vdots  \\
v_{m}&=w_{m}-w_{m-1}
\end{align}
$$

Suppose $w_{1},w_{2},\dots,w_{m}$ is linearly independent. Then, by generalizing question (8), we know that $v_{1},\dots,v_{m}$ is linearly independent.

> [!remark] Relation to Question 8
> Question 14 is both the **generalization** ($m = 4$ to any $m \ge 1$) and the **biconditional upgrade** ($\Rightarrow$ to $\iff$) of Question 8, up to reversing the list order ($u_4,\, u_3 - u_4,\, u_2 - u_3,\, u_1 - u_2$):
> - **Backward ($w$ ind. $\Rightarrow$ $v$ ind.):** Question 8 itself (differences preserve linear independence).
> - **Forward ($v$ ind. $\Rightarrow$ $w$ ind.):** Its converse (partial sums recover the original vectors and preserve linear independence).


15) Explain why there does not exist a list of six polynomials that is linearly independent in $\mathcal { P } _ { 4 } ( \mathbf { F } )$

Note that the list $1,x,x^{2},x^{3},x^{4}$ spans $\mathcal{P}_{4}(\mathbb{F})$, by [[LADR 2A Span and Linear Independence#^0a6bf7]], it follow that the length of any linearly independent list in $\mathcal{P}_{4}(\mathbb{F})$ is less than or equal to 5.


16) Explain why no list of four polynomials spans $\mathcal { P } _ { 4 } ( \mathbf { F } )$

Note that the list $1,x,x^{2},x^{3},x^{4}$ is linearly independent in $\mathcal{P}_{4}(\mathbb{F})$, by [[LADR 2A Span and Linear Independence#^0a6bf7]], it follow that the length of any list that spans $\mathcal{P}_{4}(\mathbb{F})$ is more than or equal to 5.

17) Prove that 𝑉 is infinite-dimensional if and only if there is a sequence $v _ { 1 } , v _ { 2 } , \ldots$ of vectors in 𝑉 such that $v _ { 1 } , . . . , v _ { m }$ is linearly independent for every positive integer $m$.

Backward direction:
Suppose $V$ is finite-dimensional. Then there exist $v_{1},\dots v_{n}\in V$ such that the list $v_{1},\dots,v_{n}$ spans $V$. Hence, by [[LADR 2A Span and Linear Independence#^0a6bf7]] , it follow that the length  of any linearly independent list in $V$ is less than or equal to $n$. Hence, let $m=n+1$, it follow that the list $v_{1},\dots,v_{n+1}$ is linearly dependent.

Forward direction:
Suppose $V$ is infinite-dimensional, then pick any nonzero vector $v_{1}$ in $V$ and we know that $v_{1}$ is linearly independent and $\operatorname{span}(v_{1}) \neq V$. hence, we can choose a vector  $v_{2}\in V\setminus \operatorname{span}(v_{1})$. By exercise (13), the list $v_{2}\not\in \operatorname{span}(v_{1})$ implies that $v_{1},v_{2}$ is linearly independent. 

 Suppose you already have a linearly independent list $v_1, \dots, v_n$. Because $V$ is infinite-dimensional, no finite list spans $V$, so

$$\operatorname{span}(v_1, \dots, v_n) \neq V.$$

Thus you can pick some vector $v_{n+1} \in V \setminus \operatorname{span}(v_1, \dots, v_n)$ and the longer list $v_1, \dots, v_n, v_{n+1}$ is still linearly independent.

By induction, this yields a sequence $v_1, v_2, \dots$ such that $v_1, \dots, v_n$ is linearly independent for every positive integer $n$. $\blacksquare$
 
18) Prove that $\mathbf { F } ^ { \infty }$ is infinite-dimensional. ^499e71

The element in $\mathbb{F}^{\infty}$ is an infinite sequence of element in $\mathbb{F}$. Let pick a nonzero element in $\mathbb{F}^{\infty}$ $v_{1}=(1,0,0,\dots)$. It is clear that $v_{1}$ is linearly independent. Now we can choose second vector $v_{2}=(0,1,0,\dots)$. And note that $v_{1},v_{2}$ is linearly independent because let $c_{1},c_{2}\in \mathbb{F}$, then
$$
c_{1}(1,0,0,\dots)+c_{2}(0,1,0,\dots)=(0,0,0,\dots)
$$
implies that $c_{1}=c_{2}=0$ by comparing the coordinate. Hence, suppose we have a linearly independent list $v_{1},\dots,v_{n}$ in $\mathbb{F}^{\infty}$ with length $n$ where $v_{n}$ is define as a sequence with $n$th coordinate is $1$ and other is 0. Then we can pick $v_{n+1}$ with $1$ in the $n+1$ th coordinate and 0 elsewhere. Then by comparing all $n+1$ coordinate in 
$$c_1 v_1 + \dots + c_n v_n+c_{n+1}v_{n+1} = 0$$
then we have $c_{1}=c_{2}=\dots=c_{n+1}=0$. Thus, $v_{1},\dots,v_{n+1}$ is linearly independent. By induction, this yields a sequence $v_1, v_2, \dots$ such that $v_1, \dots, v_n$ is linearly independent for every positive integer $n$. Hence, by question (17), $\mathbb{F}^{\infty}$ is infinite-dimensional.

19) Prove that the real vector space of all continuous real-valued functions on the interval [0, 1] is infinite-dimensional.

Let $V$ be a real vector space of f all continuous real-valued functions on the interval [0, 1].
Note that every polynomial is continuous on $[0,1]$. Hence, $\mathcal{P}(\mathbb{R})$ defined on $x\in[0,1]$ is a subspace $V$. By [[LADR 2A Span and Linear Independence#^b75953]], we know that $\mathcal{P}(\mathbb{R})$ is infinite dimensional. By the contrapositive of [[LADR 2A Span and Linear Independence#^e92db5]], we have $V$ is infinite dimensional.

Remark:
From ![[LADR 2A Span and Linear Independence#^b75953]]
The argument above holds for all polynomial defined on all of $\mathbb{F}$. When we restrict the domain to $[0,1]$, we need to explain why $\operatorname{deg}(z^{m+1})$ cannot be express as linear combination of lower degree polynomials on $[0,1]$. Consider the equation below:
$$
a_{0}+a_{1}x+a_{2}x^{2}+\dots+a_{m}x^{m}=0
$$

**Approach 1:**
Note that polynomial is differentiable everywhere, hence 
$$
\begin{align}
p(0)&=a_{0}=0 \\
p'(0)&=a_{1}=0 \\
\vdots  \\
p^{(m)}(0)&= a_{m}=0
\end{align}
$$
Hence, $a_{0}=a_{1}=\dots a_{m}=0$ which implies that $1,x..,x_{m}$ is linearly independent on $[0,1]$.

Even though the infinite interval $[a,b]$ does not contain $0$, it still work by taking the $n$th derivative first to get $n!a_{n}=0\implies a_{n}=0$ and taking $n-1$th derivative give $(n-1)!a_{n-1}=0\implies a_{n-1}=0$ until we get $a_{0}=0$. (Or alternatively shift the polynomial to $(x-c)$ for any $c\in[a,b]$ also work)

**Approach 2:**
Cited the theorem from 4.8 in Axler Book which we are expect to take it for granted now. Since a nonzero polynomial of degree at most $n$ has at most $n$ zeros, and $[0, 1]$ contains infinitely many points, any polynomial that is identically $0$ on $[0, 1]$ must be the zero polynomial (i.e., all its coefficients are $0$).

> [!question] Doesn't it seem to be obvious?
> No, consider we restrict it to a finite set like $\{ 0,1 \}$, then $x^{2}=x$ for all $x\in \{ 0,1 \}$. Hence, the space becomes finite-dimensional.
> 


20) Suppose $p _ { 0 } , p _ { 1 } , . . . , p _ { m }$ are polynomials in $\mathcal { P } _ { m } ( \mathbf { F } )$ such that $p _ { k } ( 2 ) = 0$ for each $k \in \{ 0 , . . . , m \}$ . Prove that $p _ { 0 } , p _ { 1 } , . . . , p _ { m }$ is not linearly independent in $\mathcal { P } _ { m } ( \mathbf { F } )$

Wait why? even though they all have the same root $p_{k}(2)=0$, but the equation $a_{0}p_{0}+a_{1}p_{1}+\dots+a_{m}p_{m}=0$ is consider for $x\in \mathbb{F}$ right? So it holds only when $a_{0}=a_{1}=\dots=a_{m}$. For example $0,x-2,(x-2)^{2},\dots$. Wait, the $0$ here is zero polynomial which is linearly dependent. Can we find another $p_{0}$ that $p_{0}(2)=0$ which make the list linearly independent?  Apparently cannot, as $(x-2)^{m+1}\not\in \mathcal{P}_{m}(\mathbb{F})$.

**Proof:**
Consider the constant polynomial $1 \in \mathcal{P}_m(\mathbb{F})$. We claim that $1 \notin \operatorname{span}(p_0, \dots, p_m)$.

Suppose for the sake of contradiction that there exist $a_0, \dots, a_m \in \mathbb{F}$ such that
$$
a_0 p_0(x) + a_1 p_1(x) + \dots + a_m p_m(x) = 1 \qquad \text{for all } x \in \mathbb{F}.
$$
Evaluating both sides at $x = 2$ and using $p_k(2) = 0$ for each $k$ gives
$$
0 = 1,
$$
a contradiction. Thus, $1 \notin \operatorname{span}(p_0, \dots, p_m)$.

Now suppose for the sake of contradiction that $p_0, \dots, p_m$ is linearly independent in $\mathcal{P}_m(\mathbb{F})$. By Exercise 13, appending $1 \notin \operatorname{span}(p_0, \dots, p_m)$ yields a linearly independent list
$$
p_0, p_1, \dots, p_m, 1
$$
of length $m + 2$ in $\mathcal{P}_m(\mathbb{F})$. However, $\mathcal{P}_m(\mathbb{F})$ is spanned by $1, x, \dots, x^m$, which has length $m + 1$. Since $m + 2 > m + 1$, this contradicts the theorem that the length of every linearly independent list is $\le$ the length of every spanning list.

Therefore, $p_0, p_1, \dots, p_m$ is not linearly independent in $\mathcal{P}_m(\mathbb{F})$. $\blacksquare$

> [!remark] Equality of functions vs. values
> In $\mathcal{P}_m(\mathbb{F})$, vectors are **functions**, not single numbers. Two functions $f$ and $g$ are equal only when $f(x) = g(x)$ holds for **every** $x \in \mathbb{F}$. So to disprove $a_0 p_0 + \dots + a_m p_m = 1$, failing at **just one input** ($x = 2$, which gives $0 = 1$) is already enough.

