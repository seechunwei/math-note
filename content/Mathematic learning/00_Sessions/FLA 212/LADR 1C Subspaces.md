# Exercise 1C

1) For each of the following subsets of $\mathbf { F } ^ { 3 } ,$ determine whether it is a subspace of $\mathbf { F } ^ { 3 }$ .

a) $\left\{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) \in \mathbf { F } ^ { 3 } : x _ { 1 } + 2 x _ { 2 } + 3 x _ { 3 } = 0 \right\}$
Yes the solution of the system $x_{1}+2x_{2}+3x_{3}=0$ is nullspace for the matrix form by the system. (can be express as linear span of some vector in $\mathbb{F}^{3}$). In this case it spanned by
$\{ (-2,1,0),(-3,0,1) \}$.

b) $\left\{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) \in \mathbf { F } ^ { 3 } : x _ { 1 } + 2 x _ { 2 } + 3 x _ { 3 } = 4 \right\}$
No the solution for the system $y=y_{p}+y_{c}$ which cannot be express as linear span of some vector. (Particularly additive identity $0\in \mathbb{F}^{3}$ is not in the set)

c) $\left\{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) \in \mathbf { F } ^ { 3 } : x _ { 1 } x _ { 2 } x _ { 3 } = 0 \right\}$
$(x_{1},x_{2},x_{3})$ is in the set iff $x_{1}=0$ or $x_{2}=0$ or $x_{3}=0$.

Suppose $v_{1}=(0,1,1)$ and $v_{2}=(1,0,0)$, both are in the set but
$$
\begin{align}
v_{1}+v_{2}=(1,1,1) 
\end{align}
$$
which is not in the set. Closured under addition fails.

d) $\left\{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) \in \mathbf { F } ^ { 3 } : x _ { 1 } = 5 x _ { 3 } \right\}$
$$
\begin{align}
\{ (x_{1},x_{2},x_{3})\in \mathbb{F}^{3}\mid x_{1}=5x_{3} \}&=\{ (5x_{3},x_{2},x_{3})\mid x_{2},x_{3}\in \mathbb{F} \}
\end{align}
$$

It is a subspace, because it spanned by $\{ (5,0,1),(0,1,0) \}$.

2) Verify all assertions about subspaces in Example 1.35.

a) If $b \in \mathbf { F } ,$ , then ^48b9ee

$$
\{(x _ {1}, x _ {2}, x _ {3}, x _ {4}) \in \mathbf {F} ^ {4}: x _ {3} = 5 x _ {4} + b \}
$$

is a subspace of $\mathbf { F } ^ { 4 }$ if and only if $b = 0$

It is clear that for the additive identity $(0,0,0,0)\in \mathbb{F}^{4}$ to be in the set, the condition $b=0$ make the equality holds and also the closured of addition and scalar multiplication.  Conversely it is true.

We can prove using $b \neq 0$ and $b=0$ (biconditional).

> [!remark]
> Note that $x_{1},x_{2},x_{4}$ are free variable and $x_{3}$ is depend on $x_{4}$ 
>  

(b) The set of continuous real-valued functions on the interval $[0,1]$ is a subspace of $\mathbb{R}^{[0,1]}$.

It is true since $0(x)=0$ is continuous and thus it is in the set,  and the linear combination of continuous real-valued function is still continuous.

(c) The set of differentiable real-valued functions on 𝐑 is a subspace of $\mathbf { R } ^ { \mathbf { R } } .$

Almost the same argument as in $(b)$.

(d) The set of differentiable real-valued functions 𝑓 on the interval (0, 3) such that $f ^ { \prime } ( 2 ) = b$ is a subspace of $\mathbf { R } ^ { ( 0 , 3 ) }$ if and only if $b = 0$

It is true so that it is closed under addition and scalar multiplication and have additive identity $0:(0,3)\to \mathbb{R}$ such that $0(x)=0$. Conversely, if $b=0$, then it is a subspace.

(e) The set of all sequences of complex numbers with limit 0 is a subspace of $\mathbf { C } ^ { \infty } .$

Yes because the limit of the sequence $(0,0,\dots)$ is 0 and thus it is in the set. And it is closed under addition and scalar multiplication.


3) Show that the set of differentiable real-valued functions 𝑓 on the interval $( - 4 , 4 )$ such that $f ^ { \prime } ( - 1 ) = 3 f ( 2 )$ is a subspace of $\mathbf { R } ^ { ( - 4 , 4 ) } .$

Note that $0:(-4,4)\to \mathbb{R}$ such that $0(x)=0$ is in the set because
$$
0'(-1)=0=3(0(2))
$$

For any $f,g$ in the set, we have
$$
\begin{align}
(f+g)'(-1)&=f'(-1)+g'(-1) \\
&=3f(2)+3g(2) \\
&=3(f(2)+g(2)) \\
&=3(f+g)(2)
\end{align}
$$
The first line holds, because $f'(-1)$ and $g'(-1)$ exist.

and any $c\in \mathbb{R}$, we have
$$
\begin{align}
(cf)'(-1)&=cf'(-1) \\
&=c(3f(2)) \\
&=3cf(2) \\
&=3(cf)(2)
\end{align}
$$
The first line holds because $f'(-1)$ exist. Note that $f+g$ and $cf$ are both differentiable. Hence it is closed under addition and scalar multiplication. (It is a subspace of $\mathbb{R}^{(-4,4)}$)

5) Is $\mathbf { R } ^ { 2 }$ a subspace of the complex vector space ${ \mathbf { } } { \mathbf { C } } ^ { 2 }$?

It is a subspace over $\mathbb{R}$ but not subspace over $\mathbb{C}$. The difference lies in closured under scalar multiplication.

Since the question state it is a complex vector space, then just give a counter example. Note that $(1,0)\in \mathbb{R}^{2}$ but $i(1,0) \not\in \mathbb{R}^{2}$.

6) (a) Is $\left\{ ( a , b , c ) \in \mathbf { R } ^ { 3 } : a ^ { 3 } = b ^ { 3 } \right\}$ a subspace of $\mathbf { R } ^ { 3 \cdot }$

Note that $a^{3}=b^{3}\implies a=b$ (Monotonic for $\mathbb{R}$). Hence, it is a subspace by inspection from [[LADR 1C Subspaces#^48b9ee]] . (It is a nullspace for matrix form by the system)

(b) Is $\left\{ ( a , b , c ) \in \mathbf { C } ^ { 3 } : a ^ { 3 } = b ^ { 3 } \right\}$ a subspace of ${ \bf C } ^ { 3 } \mathrm { ? }$ ^9cbafb

No let $u=(1,1,0)\in \mathbb{C}^{3}$ and $v=(1,\omega,0)\in \mathbb{C}^{3}$. Note that $u,v$ is in the set,
$$
\begin{align}
u+v&=(2,1+\omega,0)
\end{align}
$$

Note that $2^{3}=8$ while 
$$
\begin{align}
(1+\omega )^{3}&=1+3\omega+3\omega^{2}+\omega^{3} \\
&=2+3\omega+3\omega^{2}\quad (\omega^{3}=1) \\
&=\omega+\omega^{2}\quad (1+\omega+\omega^{2}=0) \\
&=-1 \\
& \neq 8
\end{align}
$$

Hence, it is not closed under addition.

7) Prove or give a counterexample: If 𝑈 is a nonempty subset of $\mathbf { R } ^ { 2 }$ such that 𝑈 is closed under addition and under taking additive inverses (meaning $- u \in U$ whenever $u \in U )$ , then 𝑈 is a subspace of $\mathbf { R } ^ { 2 } .$

Counterexample:
Let 
$$
U=Z^{2}=\{ (m,n)\mid m,n\in \mathbb{Z} \}
$$
It is not empty since $(0,0)\in U$, and it is closed under addition and for any $(m,n)\in U$, there exist $(-m,-n)\in U$. But notice that
$$
\begin{align}
\frac{1}{2}(1,0)= \left( \frac{1}{2},0 \right) n\in U
\end{align}
$$
hence, it is not closed under scalar multiplication.

8) Give an example of a nonempty subset 𝑈 of $\mathbf { R } ^ { 2 }$ such that 𝑈 is closed under scalar multiplication, but 𝑈 is not a subspace of $\mathbf { R } ^ { 2 } .$

We need to give an example where the set is not closed under addition.

Let 
$$
U=\{ (x,y)\in \mathbb{R}^{2}\mid  xy\geq 0 \}
$$
It is clear that $(0,0)\in U$. For any $(x,y)\in U$ and $c\in \mathbb{R}$, we have 
$$
\begin{align}
c(x,y)&= (cx,cy)
\end{align}
$$
$xy\geq 0\implies c^{2}(xy)\geq 0$. Hence it is closed under scalar multiplication. 

But it is not closed under addition, consider $(1,4)\in U$ and $(-2,-2)\in U$, we have
$$
\begin{align}
(-2,-2)+(1,4)=(-1,2)\not\in U
\end{align}
$$

Alternative answer:
$$
U=\{ (x,y)\in \mathbb{R}^{2} \mid x=0\text{ or }y=0\}
$$
which is the set of containing all the point along x-axis and y-axis.

9) A function 𝑓∶ 𝐑 → 𝐑 is called periodic if there exists a positive number 𝑝 such that $f ( x ) = f ( x + p )$ for all $x \in \mathbf { R }$ . Is the set of periodic functions from 𝐑 to 𝐑 a subspace of $\mathbf { R } ^ { \mathbf { R } } ?$ Explain.

> [!warning]
> Note that $0:\mathbb{R}\to \mathbb{R}$ such that $0(x)=0$ is periodic because
> $$
> 0(x)=0=0(x+p)
> $$
> 
> For any $f,g$ in the set, we have
> $$
> \begin{align}
> (f+g)(x)&=f(x)+g(x) \\
> &=f(x+p)+g(x+p) \\
> &= (f+g)(x+p)
> \end{align}
> $$
> which is also in the set. 
> For any $f$ in the set and $c\in \mathbb{R}$, we have
> $$
> \begin{align}
> (cf)(x)&=cf(x) \\
> &=cf(x+p) \\
> &= (cf)(x+p)
> \end{align}
> $$
> which is also in the set. Hence, it is a subspace of $\mathbb{R}^{\mathbb{R}}$

The above answer is wrong because the period for both function in the set need not to be the same.
Example:
Let $f(x)=\sin x$ and $g(x)= \sin 2x$. Note that $f(x)=f(x+2\pi)$ while $g(x)=g(x+\pi)$. Let $x=0$. Hence,
$$
\begin{align}
f(0)=f(2\pi)=1\quad g(0)=g(\pi)=1
\end{align}
$$
Hence,
$$
\begin{align}
(f+g)(x+2\pi)&=f(x+2\pi)+g(x+2\pi) \\
&=\sin(x+2\pi)+\sin(2(x+2\pi)) \\
&=\sin(x+2\pi)+\sin(2x+4\pi) \\
&=\sin x+\sin 2x \\
&=(f+g)(x)
\end{align}
$$
The period of $g$ is $\pi$, hence any multiple of $\pi$ is also a period for $g$. Notice how $g(x) = \sin(2x)$ scales the input by $2$, so shifting $x$ by $2\pi$ shifts $g$'s angle by $4\pi$ (two full cycles of sine).

Thus, in this case it is still close under addition. Why this happen? 

For a function $f$ with $p_{1}>0$ as period, we have $f(x+mp_{1})=f(x)$ where $m\in \mathbb{Z}^{+}$.

For $f+g$ to  be periodic we need $p=mp_{1}=np_{2}$ for some integer $m.n$.

Look at the ratio $\frac{p_1}{p_2} = \frac{n}{m}$ if such positive integers $m, n$ exist: a ratio of two positive integers is always **rational**. So whenever $\frac{p_1}{p_2}$ is **irrational** (for instance, $p_1 = 2\pi$ and $p_2 = 1$), no positive integers $m, n$ can ever make $m p_1 = n p_2$.

Let $f(x)=\cos x$ (period $2\pi$) and $g(x)=\cos (2\pi x)$ (period 1). At $x=0$, $(f+g)(0)=\cos(0)+\cos(0)=2$.

Suppose $f+g$ had a period $p>0$, then $(f+g)(p)=(f+g)(0)$, we have
$$
\cos(p)+\cos(2\pi p)=2
$$
Since, $\cos \theta\leq 1$. Hence it follow that $\cos(p)=1$ and $\cos(2\pi p)=1$.

This happen when $p=2\pi m$ and $2\pi p=2\pi n \implies p= n$. Put the equation together we have
$$
\pi= \frac{n}{2m}
$$
which is a contradiction.


10)  Suppose $V _ { 1 }$ and $V _ { 2 }$ are subspaces of 𝑉. Prove that the intersection $V _ { 1 } \cap V _ { 2 }$ is a subspace of 𝑉.
[[4.1 Vector space#^cc5ea0]]

11) Prove that the intersection of every collection of subspaces of 𝑉 is a subspace of 𝑉.

Let $C$ be the arbitrary collection of subspaces of $V$. Then,
$$v \in \bigcap_{U \in \mathcal{C}} U \iff v \in U \text{ for every } U \in \mathcal{C}$$
(Note: induction on the number of subspaces only covers **finite** collections, whereas quantifying "for every $U \in \mathcal{C}$" handles finite, countably infinite, and uncountably infinite collections all at once!)

Let $W= \bigcap_{U\in C}U$. If $C$ is a nonempty collection of subspaces of $V$, then there exist some subspace of $V$ in $C$. Hence, $0\in U$ for every $U\in C$ and thus $0\in W$.

For any $u,w\in W$, we know that $u,w\in U$ for every $U\in C$. Hence $u+w\in U$ for every $U\in C$ ($u+w\in W$) because it is closed under addition.

And for any $u\in W$ and $\lambda \in \mathbb{F}$, we have $\lambda u\in U$ for every $U\in C$ ($\lambda u\in W$) because it is closed under scalar multiplication. Hence, $W$ is a subspace.

12) Prove that the union of two subspaces of 𝑉 is a subspace of 𝑉 if and only if one of the subspaces is contained in the other.

Forward direction:
Let $U$ and $W$ be the subspace of $V$ and suppose $U\not\subseteq W$ and $W\not\subseteq U$. Then, we can choose $u\in U\cap W^{C}$ and $w\in W\cap U^{C}$. Or we can write $u\in U\setminus W$ and $v\in W\setminus U$. Suppose for contradiction $u+w\in U$. Note that
$$
w=(u+w)-u
$$
Since $U$ is a subspace and it is closed under addition. Hence $w\in U$ which is a contradiction.

Similarly, suppose for contradiction $u+w\in W$. Note that
$$
u=(u+w)-w
$$
Since $W$ is a subspace and it is closed under addition. Hence, it follow that $u\in W$ which is a contradiction. Therefore, $u+w\not\in U$ and $u+w\not\in W$ and thus $u+w\not\in U\cup W$. (Closured under addition fails).

> [!remark]
> The core idea of this proof is contrapositive, if $U\not\subseteq W$ and $W\not\subseteq U$, then it is very natural to think about the exclusive part . And the element in the part is the counterexample. After that we use contradiction and a main step of this proof (subtraction step) to lead to a contradiction.
> If $u+w\in S$(subspace) and one of them is in $S$, then another one must be in $S$ also or $u\in V\iff w\in V$.

Backward direction:
Let $U$ and $W$ be the subspace of $V$ and $U\subseteq W$. Then, for any $u,w\in U\cup W$, we have $u,w\in W$. Since $W$ is a subspace, it follow that it is closed under addition and scalar multiplication. Hence $u+w\in W\implies u+w\in U\cup W$ and $cu\in W\implies cu\in U\cup W$ for $c\in \mathbb{F}$. Note that since $0\in W$, it follow that $0\in U\cup W$, hence, $U\cup W$ is a subspace. $\blacksquare$


13) Prove that the union of three subspaces of 𝑉 is a subspace of 𝑉 if and only if one of the subspaces contains the other two.
This exercise is surprisingly harder than Exercise 12, possibly because this exercise is not true if we replace 𝐅 with a field containing only two elements.

Backward direction:
Suppose $U,W,S$ are subspace of $V$ and one of them contains the other two say $U\cup W\subseteq S$. Then, for any $u,w\in U\cup W\cup S$, we have $u,w\in S$. Since $S$ is a subspace and thus is closed under addition and scalar multiplication. Hence, $u+w\in S\implies u+w\in U\cup W\cup S$, and $cu\in S\implies cu\in U\cup W\cup S$. Since $0\in S$, it follow that $0\in U\cup W\cup S$. Hence, $U\cup W\cup S$ is a subspace of $V$. 

> [!remark]
> **Simplification:** If $U \subseteq S$ and $W \subseteq S$ (which is equivalent to $U \cup W \subseteq S$), then $U \cup W \cup S = S$ directly, which is already a subspace of $V$ by assumption

Forward direction:
Suppose $(U \cup W \not\subseteq S) \land (U \cup S \not\subseteq W) \land (W \cup S \not\subseteq U)$. First we need to show that $U\setminus(W\cup S)$ is a nonempty set. Suppose for the sake of contradiction it is an empty set. (We cannot deduce anything).

1) Show $U\not\in W\cup S$
Or assume $U\subseteq W\cup S$ for the sake of contradiction. Then $U\cup W\cup S=W\cup S$. Since $U\cup W\cup S$ is a subspace of $V$, thus means $W\cup S$ is a subspace of $V$. [^1]We still lack one information, assume for the sake of contradiction again $U\cup W\cup S$ is a subspace. . Hence, from (12), we know that either $W\subseteq S$ or $S\subseteq W$.

Case 1: $W\subseteq S$, then $U\subseteq W\cup S=S$. Hence, $U\cup W\subseteq S$ which contradict our supposition.
Case 2: $S\subseteq W$, then $U\subseteq W\cup S=W$. Hence, $U\cup S\subseteq W$ which lead to contradiction.

Hence, $U\not\subseteq W\cup S$. By symmetry, the exact same argument proves $W\not\subseteq U\cup S$ and $S\not\subseteq U\cup W$.

2) Show it is not closed under addition

Now consider $u \in U \setminus (W \cup S)$ and $w \in W \setminus (U \cup S)$. Suppose for the sake of contradiction that $u+w\in U$. Then,
$$
w=(u+w)-u\in U
$$
which contradict the fact.

Suppose or the sake of contradiction that $u+w\in W$. Then,
$$
u=(u+w)-w\in W
$$
which contradict the fact.

Hence, the only possibility is $u+w\in S$. To get a contradiction inside $S$, we need a second vector in $S$ whose difference with $u + w$ lands outside $S$—namely, $u + 2w$.

Suppose for the sake of contradiction that $U \cup W \cup S$ is a subspace of $V$. Then $u+w\in U\cup W\cup S$ and $u+2w\in U\cup W\cup S$. Since $W$ is a subspace, hence $2w\in W$. Note that
- If $2w \in U$, then $w = \frac{1}{2}(2w) \in U$ (since $U$ is a subspace), contradicting $w \notin U$.
- If $2w \in S$, then $w = \frac{1}{2}(2w) \in S$ (since $S$ is a subspace), contradicting $w \notin S$.
Hence, $2w \in W \setminus (U \cup S)$. Therefore by the same subtraction argument, it follow that $u + 2w \notin U$ and $u + 2w \notin W$. 

Therefore, **both** $u + w \in S$ and $u + 2w \in S$ are forced! Now subtract those two vectors inside the subspace $S$:

$$(u + 2w) - (u + w) = w \in S$$

which contradicts $w \notin S$!. Hence, it is not closed under addition. Hence, $U\cup W\cup S$ is not a subspace for $V$.$\blacksquare$

### Structure of the Forward Direction (Contrapositive + Contradiction)

1. **Contrapositive Setup**
    
    - Suppose none of $U, W, S$ contains the other two: $(U \cup W \not\subseteq S) \land (U \cup S \not\subseteq W) \land (W \cup S \not\subseteq U)$.
        
    - Goal: Show $U \cup W \cup S$ is **not** a subspace of $V$. Assume for contradiction that $U \cup W \cup S$ **is** a subspace of $V$.
        
2. **Step 1 — Establish Nonemptiness of the Exclusive Differences (via Exercise 12)**
    
    - Prove $U \not\subseteq W \cup S$ by contradiction: if $U \subseteq W \cup S$, then $U \cup W \cup S = W \cup S$ is a subspace of $V$. By Exercise 12, $W \subseteq S$ or $S \subseteq W$, which yields $U \cup W \subseteq S$ or $U \cup S \subseteq W$—contradicting the supposition. Hence $U \setminus (W \cup S) \neq \emptyset$.
        
    - By symmetry, $W \setminus (U \cup S) \neq \emptyset$ and $S \setminus (U \cup W) \neq \emptyset$.
        
3. **Step 2 — Pick Witness Vectors and Linear Combinations**
    
    - Choose $u \in U \setminus (W \cup S)$ and $w \in W \setminus (U \cup S)$.
        
    - Since $U \cup W \cup S$ is a subspace of $V$ and $u, w \in U \cup W \cup S$, we have $u + w \in U \cup W \cup S$ and $u + 2w \in U \cup W \cup S$.
        
4. **Step 3 — Rule Out $U$ and $W$ for Both Sums**
    
    - Show $u + w \notin U$ (if $u + w \in U$, then $w = (u + w) - u \in U$, contradicting $w \notin U$) and $u + w \notin W$ (if $u + w \in W$, then $u = (u + w) - w \in W$, contradicting $u \notin W$). Thus $u + w \in S$.
        
    - Note that $2w \in W \setminus (U \cup S)$ (since $W$ is a subspace, $2w \in W$; if $2w \in U$ or $S$, then $w = \frac{1}{2}(2w)$ would lie in $U$ or $S$, contradicting $w \notin U \cup S$).
        
    - Apply the same subtraction logic to $u + 2w$: if $u + 2w \in U$, then $2w = (u + 2w) - u \in U$ (contradiction); if $u + 2w \in W$, then $u = (u + 2w) - 2w \in W$ (contradiction). Thus $u + 2w \in S$.
        
5. **Step 4 — Final Contradiction in $S$**
    
    - Since $S$ is a subspace and both $u + 2w$ and $u + w$ belong to $S$, their difference also belongs to $S$:
        
        $$(u + 2w) - (u + w) = w \in S$$
        
    - This contradicts $w \notin S$. Therefore, $U \cup W \cup S$ is not a subspace of $V$. $\blacksquare$

> [!remark]
> it is better to State the main contradiction assumption: $U\cup V\cup W$ is subspace. Because it is being used in step 1 and step 2

[^1]: So the **outer structure** is contrapositive, and **inside** it you use proof by contradiction (twice: once to get $U \not\subseteq W \cup S$ from Exercise 12, and once to break closure of $U \cup W \cup S$ using $u + w$ and $u + 2w$).
