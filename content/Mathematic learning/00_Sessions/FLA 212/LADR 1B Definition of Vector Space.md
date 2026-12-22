The motivation of definition of vector space comes from properties of addition and scalar multiplication in $\mathbb{F}^{n}$.

(We can view the element in vector space as a vector, list, n-tuple, point)

> [!definition] Definition: addition and scalar multiplication
> - An addition on a set $V$ is a function that assigns an element $u+w\in V$ to each pair of element $u,v\in V$
> - An scalar multiplication on a set $V$ is a function that assigns an element $\lambda v\in V$ to each $\lambda \in \mathbb{F}$ and each $v\in V$.

Note that Axler didn't explicitly state the properties that addition and scalar multiplication is closured but it is stated implicitly in the definition above 

Then he state 6 properties of vector space by combining addition and scalar multiplication with associativity and also the distributive include vector and scalar.
It write based on the property not based on addition and scalar multiplication.


> [!definition]
> - A vector space over $\mathbb{R}$ is called a real vector space
> - A vector space over $\mathbb{C}$ is called a complex vector space

> [!important]
> The simplest vector space is $\{ 0 \}$, which contains only one point.
> 

We can understand this statement in 2 way:
1) The subspace condition
2) Subspace theorem [[2.8 Subspace#^5776a2]]


### Example $F^{\infty}$

$F^{\infty}$ is defined to be the set of all sequences of elements of $\mathbb{F}$:

$$
\mathbb{F}^{\infty}=\{ (x_{1},x_{2},\dots):x_{k}\in \mathbb{F} \text{ for }k=1,2,\dots \}
$$

Addition and scalar multiplication on $\mathbb{F}^{\infty}$ are defined as expected:
$$
\begin{align}
(x_{1},x_{2},\dots)+(y_{1},y_{2},\dots)&=(x_{1}+y_{1},x_{2}+y_{2},\dots) \\
\lambda(x_{1},x_{2},\dots)&=(\lambda x_{1},\lambda x_{2},\dots)
\end{align}
$$

Verify it is a vector space.
It is clear that addition and scalar multiplication are closed. Since each coordinate is in $\mathbb{F}$, hence associative, commutative, distributive holds.

Additive inverse is for $(x_{1},x_{2},\dots)$ is just $-1(x_{1},x_{2},\dots)$ and the additive identity is the sequence of all $0$. While multiplicative identity is $1$. $\blacksquare$


## Vector space involves a set of functions

^42baba

Notation: $\mathbb{F}^{S}$
If $S$ is a set, then $\mathbb{F}^{S}$ denotes the set of functions from $S$ to $\mathbb{F}$.

For $f,g\in \mathbb{F}^{S}$, the sum $f+g\in \mathbb{F}^{S}$ is the function defined by
$$
(f+g)(x)=f(x)+g(x)
$$
for all $x\in S$.

For $\lambda \in \mathbb{F}$ and $f\in \mathbb{F}^{S}$, the product $\lambda f\in \mathbb{F}^{2}$ is the function defined by 
$$
(\lambda f)(x)=\lambda f(x)
$$
for all $x\in S$.

For example, if $S$ is the interval $[0,1]$ and $\mathbb{F}=\mathbb{R}$, then $\mathbb{R}^{[0.1]}$ is the set of real-valued functions on the interval $[0.1]$.

Proof that $\mathbb{F}^{S}$ is a vector space:
It is clear that it is closed under addition and scalar multiplication.

Additive identity is the function $0:S\to \mathbb{F}$ defined by
$$
0(x)=0
$$
Note that for all $f\in \mathbb{F}^{S}$
$$
\begin{align}
(f+0)(x)&=f(x)+0(x) \\
&=f(x)
\end{align}
$$
Hence $f+0=f$.

The additive inverse of $f$ is the function $-f:S\to \mathbb{F}$ defined by
$$
(-f)(x)=-f(x)
$$
because
$$
\begin{align}
(f+(-f))(x)&=f(x)+(-f)(x) \\
&=f(x)-f(x) \\
&=(1-1)f(x) \\
&=0(x)
\end{align}
$$

Commutativity:
$$
\begin{align}
(f+g)(x)=f(x)+g(x)=g(x)+f(x)=(g+f)(x)
\end{align}
$$

Associativity:

$$
\begin{align}
((f+g)+h)(x)&=(f+g)(x)+h(x) \\
&=(f(x)+g(x))+h(x) \\
&= f(x)+(g(x)+h(x)) \\
&= f(x)+(g+h)(x) \\
&=(f+(g+h))(x)
\end{align}
$$
Since this holds for all $x \in S$, $(f+g)+h = f+(g+h)$ .
$$
\begin{align}
(\lambda_{1}\lambda_{2}f)(x)&=(\lambda_{1}\lambda_{2})(f(x)) \\
&=\lambda_{1}(\lambda_{2}f(x)) \\
&=\lambda_{1}((\lambda_{2}f)(x))
\end{align}
$$
Since this holds for all $x \in S$, $(\lambda_{1}\lambda_{2})f =\lambda_{1}(\lambda _{2}f)$ .

Distributive:
$$
\begin{align}
\lambda_{1}(f+g)(x)&= \lambda_{1}(f(x)+g(x)) \\
&=\lambda_{1}f(x)+\lambda_{1}g(x) \\
&=(\lambda_{1}f)(x)+(\lambda_{1}g)(x)
\end{align}
$$
and
$$
\begin{align}
((\lambda_{1}+\lambda_{2})f)(x)&= (\lambda_{1}+\lambda_{2})f(x) \\
&=\lambda_{1}f(x)+\lambda_{2}f(x) \\
&=(\lambda_{1}f+\lambda_{2}f)(x) 
\end{align}
$$

Multiplicative identity:

$$
\begin{align}
(1\cdot f)(x)&=1\cdot f(x) \\
&=f(x)
\end{align}
$$
Thus, $1\cdot f=f$

> [!remark]
> Since $f(x),g(x),h(x),\lambda_{1},\lambda_{2}\in \mathbb{F}$ , hence the equality above is holds by the property of $\mathbb{F}$. 
> Note that additive identity is in $\mathbb{F}^{S}$ while multiplicative identity is in $\mathbb{F}$.

### $\mathbb{F}^{n}$ as special case of $\mathbb{F}^{S}$
Setting $S=\{ 1,2,\dots,n \}$ and any function $x\in \mathbb{F}^{S}$ where $x:S\to \mathbb{F}$.

Then, a function it is simply determine by its image for each element in domain
$$
x=(x(1),x(2),\dots,x(n))\in \mathbb{F}^{n}
$$

Writing a list $(x_1, \dots, x_n)$ as a function $k \mapsto x(k)$ on $\{1, \dots, n\}$ explains _why_ vector operations on $\mathbb{F}^n$ are defined coordinate-by-coordinate:

- **Addition:** Adding two lists means adding their values at each index $k$: $(x + y)(k) = x(k) + y(k)$.
    
- **Scalar multiplication:** Scaling a list means scaling its value at each index $k$: $(\lambda x)(k) = \lambda x(k)$.
    
- **Generalization beyond finite tuples:** Once a list is seen as a function on an index set $S$, the exact same vector space structure carries over to infinite sequences ($S = \{1, 2, \dots\}$), continuous functions ($S = [a, b]$), or functions on any arbitrary set $S$, without needing to invent new rules for each case.

### One Subtlety to Keep in Mind

Strictly speaking, a function $x : \{1, \dots, n\} \to \mathbb{F}$ is a map (or a set of ordered pairs $(k, x(k))$), whereas a list $(x_1, \dots, x_n)$ is an ordered tuple. In Axler's treatment, identifying $x$ with $(x(1), x(2), \dots, x(n))$ is a canonical identification—the two represent the exact same data in the exact same order, so treating $\mathbb{F}^n$ as $\mathbb{F}^{\{1, \dots, n\}}$ loses no information

> [!remark]
> Hence the element of a vector space doesn't need to be vector, it can be function or any other mathematical object

### Property of identity
[[4.1 Vector space#^407488]]


## Exercise 1B
1) Prove that $-(-v)=v$ for every $v\in V$.

We know that $-v=-1v$ for all $v\in V$. Hence,
$$
\begin{align}
-(-v)&=-1(-v) \\
&=-1(-1v) \\
&=(-1\cdot -1)v \\
&=1v \\
&=v
\end{align}
$$
Alternative proof:
Since
$$
(-v)+v=v
$$
and additive inverse is unique, then it follow that 
$$
-(-v)=v
$$

2) Suppose $a\in \mathbb{F}$, $v\in V$, and $av=0$. Prove that $a=0$ or $v=0$

We know that $0v=0$ for $0\in \mathbb{F}$ and $a 0=0$ for $0\in V$.

Case 1: $a \neq 0$,
Then, 
$$
\begin{align}
a v&=0 \\
a^{-1} (a v)&= a^{-1}0 \\
(a^{-1}a)v&=0 \\
1v&=0 \\
v&=0
\end{align}
$$

Case 2: $a=0$,
Then, $av=0$ for all $v\in V$.

Hence we show that if $av=0$, then $a=0$ or $v=0$.

3) Suppose 𝑣, 𝑤 ∈ 𝑉. Explain why there exists a unique $x \in V$ such that 𝑣 + 3𝑥 = 𝑤.

$$
\begin{align}
v+3x&=w \\
-v+v+3x&=-v+w \\
0+3x&=-v+w \\
3x&=-v+w \\
x&=\frac{1}{3}(-v+w) \in V
\end{align}
$$
4) The empty set is not a vector space. The empty set fails to satisfy only one of the requirements listed in the definition of a vector space (1.20). Which one?

Additive identity

- **Closure under addition and scalar multiplication:** There are no elements $u, v \in \emptyset$ or $v \in \emptyset$ to combine.
    
- **Commutativity, associativity, distributivity, and multiplicative identity:** Every universal statement of the form _"for all $u, v, w \in \emptyset$,..."_ holds vacuously because no such elements exist.
    
- **Additive inverses:** _"For every $v \in \emptyset$, there exists $w \in \emptyset$..."_ holds vacuously because there is no $v \in \emptyset$.

5) Show that in the definition of a vector space (1.20), the additive inverse condition can be replaced with the condition that

$$
0 v = 0 \quad \text{for all } v \in V.
$$

Proof:
Let $-v=(-1)v\in V$ by closure under scalar multiplication. Then
$$
\begin{align}
v-v&=v+(-1)v \\
&=1v+(-1)v \\
&=(1-1)v \\
&= 0v \\
&= 0
\end{align}
$$
Thus, for every $v\in V$, there exists $-v=(-1)v$ such that $v-v=0$. Hence the additive inverse axiom holds.



6) Let $\infty$ and $- \infty$ denote two distinct objects, neither of which is in 𝐑. Define an addition and scalar multiplication on $R$ $\cup \left\{ \infty , - \infty \right\}$ as you could guess from the notation. Specifically, the sum and product of two real numbers is as usual, and for $t \in \mathbf { R }$ define

$$
t \infty = \left\{ \begin{array}{l l} - \infty & \text {if} t <   0, \\ 0 & \text {if} t = 0, \\ \infty & \text {if} t > 0, \end{array} \right. \qquad t (- \infty) = \left\{ \begin{array}{l l} \infty & \text {if} t <   0, \\ 0 & \text {if} t = 0, \\ - \infty & \text {if} t > 0, \end{array} \right.
$$

and

$$
\begin{array}{c} {t + \infty = \infty + t = \infty + \infty = \infty ,} \\ {t + (- \infty) = (- \infty) + t = (- \infty) + (- \infty) = - \infty ,} \\ {\infty + (- \infty) = (- \infty) + \infty = 0.} \end{array}
$$

With these operations of addition and scalar multiplication, is $\mathbf { R } \cup \{ \infty , - \infty \}$ a vector space over 𝐑? Explain.

How about $\infty+0=\infty$ and $-\infty+0=-\infty$. There exist a additive identity.

Note that it is still closed under addition and scalar multiplication.  But we don't know if it is distributive and associative or not.

Check associativity:
$$
\begin{align}
t+(\infty-\infty)=t+0=t
\end{align}
$$
and
$$
\begin{align}
(t+\infty)-\infty&=\infty-\infty \\
&=0
\end{align}
$$
Since $0 \neq \infty$, hence associativity didn't holds.

Check distributive:
$$
\begin{align}
(2-1)\infty&=1\infty=\infty
\end{align}
$$
and
$$
\begin{align}
2(\infty)-1(\infty)=\infty-\infty=0
\end{align}
$$

Since $0 \neq \infty$, hence distributive  over scalar addition fails.

7) Suppose 𝑆 is a nonempty set. Let $V ^ { S }$ denote the set of functions from 𝑆 to 𝑉. Define a natural addition and scalar multiplication on $V ^ { S } ,$ and show that $V ^ { S }$ is a vector space with these definitions.

Let $f,g\in V^{S}$ and $\lambda \in \mathbb{F}$ , hence we define
$$
(f+g)(x)=f(x)+g(x)
$$
and
$$
(\lambda f)(x)=\lambda f(x)
$$
for all $x\in S$.

Proof can refer to [[LADR 1B Definition of Vector Space#^42baba]]


8) Suppose 𝑉 is a real vector space.

• The complexification of $V ,$ denoted by $V _ { \mathbf { C } }$ , equals $V \times V .$ An element of $V _ { \mathbf { C } }$ is an ordered pair $( u , v )$ , where $u , v \in V ,$ but we write this as $u + i v$ ^710d21

• Addition on $V _ { \mathbf { C } }$ is defined by
$$
(u _ {1} + i v _ {1}) + (u _ {2} + i v _ {2}) = (u _ {1} + u _ {2}) + i (v _ {1} + v _ {2})
$$
for all $u _ { 1 } , v _ { 1 } , u _ { 2 } , v _ { 2 } \in V .$

• Complex scalar multiplication on $V _ { \mathbf { C } }$ is defined by
$$
(a + b i) (u + i v) = (a u - b v) + i (a v + b u)
$$

for all $a , b \in \mathbf { R }$ and all $u , v \in V .$

Prove that with the definitions of addition and scalar multiplication as above, $V _ { \mathbf { C } }$ is a complex vector space.

Proof:
Refer to [[LADR 1A Complex number#^a16675]] for commutative, associative, distributive.

> [!remark]
> In section $A$ every entry is a real number, while in this problem we are dealing with vector $u,v\in V$ and $a,b\in \mathbb{R}$ are scalar. Hence, we should rely on the axiom of real vector space rather than property of real number as a field.

Additive identity is $0+0i\in V_{C}$ where $0\in V$ because for any $u+vi\in V_{C}$, we have
$$
\begin{align}
(0+0i)+(u+vi)&=(0+u)+(0+v)i \\
&=u+vi
\end{align}
$$

Additive inverse:
For any $u+vi\in V_{C}$  there exist $-u+(-v)i\in V_{C}$ (Guaranteed by axiom of real vector space $V$) such that
$$
\begin{align}
(u+vi)+(-u+(-v)i)&=(u-u)+(v-v)i \\
&=0+0i
\end{align}
$$
where $0\in V$ is the additive identity of $V$.

Multiplicative identity:
For any $u+vi\in V_{C}$, we have
$$
\begin{align}
1(u+vi)&= (1+0i)(u+vi) \\
&=(1u-0v)+(1v+0u)i \\
&=u+vi
\end{align}
$$
Hence, $1\in \mathbb{C}$ is the multiplicative identity.



> [!remark]
> Think of 𝑉 as a subset of $V _ { \mathbf { C } }$ by identifying $u \in V$ with $u + i 0$ . The construction of $V _ { \mathbf { C } }$ from 𝑉 can then be thought of as generalizing the construction of $\mathbf { C } ^ { n }$ from $\mathbf { R } ^ { n } .$
> 
> It match the definition of a complex number (2-tuple with real entry).
> 
> $V\times V$ is the cartesian product which is the set of all ordered pairs $(u,v)$ where $u\in A$ and $v\in B$
> $$
> V\times V= \{ (u,w)\mid u\in V \text{ and }w\in W \}
> $$
> 