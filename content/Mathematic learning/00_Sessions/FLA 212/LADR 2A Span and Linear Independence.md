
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


![[2.8 Subspace#^1a400a]]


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



(b) Show that if we think of 𝐂 as a vector space over 𝐑, then the list $1 + i , 1 - i$ is linearly dependent.

8) Suppose $v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 }$ is linearly independent in 𝑉. Prove that the list

$$
v _ {1} - v _ {2}, v _ {2} - v _ {3}, v _ {3} - v _ {4}, v _ {4}
$$

is also linearly independent.

9) Prove or give a counterexample: If $v _ { 1 } , v _ { 2 } , . . . , v _ { m }$ is a linearly independent list of vectors in $V ,$ then

$$
5 v _ {1} - 4 v _ {2}, v _ {2}, v _ {3}, \dots , v _ {m}
$$

is linearly independent.

10) Prove or give a counterexample: If $v _ { 1 } , v _ { 2 } , . . . , v _ { m }$ is a linearly independent list of vectors in 𝑉 and $\lambda \in \mathbf { F }$ with $\lambda \neq 0$ , then $\lambda v _ { 1 } , \lambda v _ { 2 } , . . . , \lambda v _ { m }$ is linearly independent.

11) Prove or give a counterexample: If $v _ { 1 } , . . . , v _ { m }$ and $w _ { 1 } , . . . , w _ { m }$ are linearly independent lists of vectors in 𝑉, then the list $v _ { 1 } + w _ { 1 } , . . . , v _ { m } + w _ { m }$ is linearly independent.

12) Suppose $v _ { 1 } , . . . , v _ { m }$ is linearly independent in 𝑉 and $w \in V .$ Prove that if $v _ { 1 } + w , . . . , v _ { m } + w$ is linearly dependent, then $w \in \mathfrak { s p a n } ( v _ { 1 } , . . . , v _ { m } )$

13) Suppose $v _ { 1 } , . . . , v _ { m }$ is linearly independent in 𝑉 and $w \in V .$ Show that $v _ { 1 } , . . . , v _ { m } ,$ 𝑚 is linearly independent $\iff w \not \in \operatorname { s p a n } ( v _ { 1 } , . . . , v _ { m } )$

14) Suppose $v _ { 1 } , . . . , v _ { m }$ is a list of vectors in 𝑉. For $k \in \{ 1 , . . . , m \}$ , let

$$
w _ {k} = v _ {1} + \dots + v _ {k}.
$$

Show that the list $v _ { 1 } , . . . , v _ { m }$ is linearly independent if and only if the list $w _ { 1 } , . . . , w _ { m }$ is linearly independent.

15) Explain why there does not exist a list of six polynomials that is linearly independent in $\mathcal { P } _ { 4 } ( \mathbf { F } )$

16) Explain why no list of four polynomials spans $\mathcal { P } _ { 4 } ( \mathbf { F } )$

17) Prove that 𝑉 is infinite-dimensional if and only if there is a sequence $v _ { 1 } , v _ { 2 } , \ldots$ of vectors in 𝑉 such that $v _ { 1 } , . . . , v _ { m }$ is linearly independent for every positive integer 𝑛.

18) Prove that $\mathbf { F } ^ { \infty }$ is infinite-dimensional.

19) Prove that the real vector space of all continuous real-valued functions on the interval [0, 1] is infinite-dimensional.

20) Suppose $p _ { 0 } , p _ { 1 } , . . . , p _ { m }$ are polynomials in $\mathcal { P } _ { m } ( \mathbf { F } )$ such that $p _ { k } ( 2 ) = 0$ for each $k \in \{ 0 , . . . , m \}$ . Prove that $p _ { 0 } , p _ { 1 } , . . . , p _ { m }$ is not linearly independent in $\mathcal { P } _ { m } ( \mathbf { F } )$
