
1. Let $M _ { 1 \times 2 } ( \mathbb { C } )$ be the vector space of all $1 \times 2$ complex matrices over $\mathbb { C }$ and $P _ { 1 } ( \mathbb { C } )$ be the vector space of polynomials of degree less than or equal to 1 over C. By using the linear extension method, show that $M _ { 1 \times 2 } ( \mathbb { C } ) \cong P _ { 1 } ( \mathbb { C } )$ 

Let $V=M_{1 \times 2}(\mathbb{C})$ and $W=P_{1}(\mathbb{C})$.
To use linear extension we to construct $T:V\to W$ where $T$ is a isomorphism, we need to map order basis of $V$ to ordered basis of $W$. (Ordered basis of $W$ span $W$ and unique representation and thus $T$ is isomorphism)

Let $\alpha=\left\{  \begin{pmatrix}1 & 0\end{pmatrix},\begin{pmatrix}0 & 1\end{pmatrix}  \right\}$ be the ordered basis of of $V$ and $\beta=\{ 1,x \}$ be ordered basis of $W$. Hence, we defined
$$
\begin{align}
T\begin{pmatrix}
1 & 0
\end{pmatrix}= 1 \quad \text{and} \quad  T\begin{pmatrix}
0 & 1 
\end{pmatrix}=x
\end{align}
$$

Hence,  for any $v=\begin{pmatrix}a & b\end{pmatrix}\in V$, we have
$$
\begin{align}
v&= a\begin{pmatrix}
1 & 0
\end{pmatrix}+b\begin{pmatrix}
0 & 1
\end{pmatrix} \\
T(v)&=aT\left( \begin{pmatrix}
1 & 0
\end{pmatrix} \right)+bT\left( \begin{pmatrix}
0 & 1
\end{pmatrix} \right) \\
T(v)&= a+bx
\end{align}
$$

By linear extension theorem $T$ is a unique linear transformation from $V$ to $W$ with respect to $\alpha$ and $\beta$.

Since the vector set that we chose for $W$ is a ordered basis, (it span W and have unique representation), hence by theorem [[Linear Transformation of Abstract Vector Spaces#^fd6ca0]] T is bijective and thus is isomorphism.

> [!remark]
> $T$ is isomorphism iff $T$ map basis of $V$ onto a basis of $W$  

2. Let $M _ { 1 \times 2 } ( \mathbb { C } )$ be the vector space of all $1 \times 2$ complex matrices over $\mathbb{R}$ and $P _ { 1 } ( \mathbb { C } )$ be the vector space of polynomials of degree less than or equal to 1 over $\mathbb{R}$. By using the linear extension method, show that $M _ { 1 \times 2 } ( \mathbb { C } ) \cong P _ { 1 } ( \mathbb { C } )$ 

Let $\alpha=\left\{  \begin{pmatrix}1 & 0\end{pmatrix},\begin{pmatrix}i & 0\end{pmatrix}  \right\},\begin{pmatrix}0 & 1\end{pmatrix}, \begin{pmatrix}0 & i\end{pmatrix}$ be the ordered basis of $M_{1\times 2}(\mathbb{C})$ and $\beta=\{ 1,i,x,ix \}$ be the standard basis of $P_{1}(\mathbb{C})$. We define
$$
\begin{align}
T\left( \begin{pmatrix}
1 & 0
\end{pmatrix} \right)&=1 \\
T\left( \begin{pmatrix}
i & 0
\end{pmatrix} \right)&=i \\
T\left( \begin{pmatrix}
0&1
\end{pmatrix} \right)&=x \\
T\left( \begin{pmatrix}
0&i
\end{pmatrix} \right) &=ix
\end{align}
$$

Hence for any $v=\begin{pmatrix}a+bi&c+di\end{pmatrix}\in M_{1\times 2}(\mathbb{C})$, we have

$$
\begin{align}
v&= a\begin{pmatrix}
1&0
\end{pmatrix}+b\begin{pmatrix}
i & 0
\end{pmatrix}+c\begin{pmatrix}
0&1
\end{pmatrix}+d\begin{pmatrix}
0&i
\end{pmatrix} \\
T(v)&=a+bi+(c+di)x
\end{align}
$$
Hence by linear extension theorem, $T$ is a linear transformation.

Show $\ker(T)=\{  0 \}$:
$$
\begin{align}
\ker(T)&=\{ v\in M_{1\times 2}(\mathbb{C})\mid  T(v)=0\} \\
&=\{ v=\begin{pmatrix}a+bi&c+di\end{pmatrix}\in M_{1\times 2} (\mathbb{C}) \mid  a+bi+(c+di)x=0\} \\
&=\{ v=0\in M_{1 \times 2 }(\mathbb{C}) \} \tag*{(1)}\\
&= \{ 0 \}
\end{align} 
$$
(1) by comparing the coefficient of polynomial, we get $a=b=c=d=0$, hence $v=0$.


Show $\mathrm{Im}(T)=P_{1}(\mathbb{C})$:
$$
\begin{align}
\mathrm{Im}(T)&= \{ T(v) \mid v\in M_{1\times 2}(\mathbb{C}) \} \\
&=\{ a+bi+(c+di)x \mid  a,b,c,d \in \mathbb{R} \} \\
&= P_{1}(\mathbb{C}) 
\end{align}
$$

Hence, $T$ is bijective and thus is a isomorphism.

> [!remark]
> We can also use the argument in question 1, but here we demonstrate how it work

3. Let $M _ { 1 \times 2 } ( \mathbb { C } )$ be the vector space of all $1 \times 2$ complex matrices over R and $P _ { 1 } ( \mathbb { C } )$ be the vector space of polynomials of degree less than or equal to 1 over $\mathbb { C }$ . Determine whether there exists a linear transformation $T$ that maps $M _ { 1 \times 2 } ( \mathbb { C } )$ to $P _ { 1 } ( \mathbb { C } )$ 

$M_{1\times 2}(\mathbb{C})$ is over $\mathbb{R}$ while $P_{1}(\mathbb{C})$ is over $\mathbb{C}$, since they are over the different field, hence there is no linear transformation from $M_{1\times 2}(\mathbb{C})$ to $P_{1}(\mathbb{C})$.

4. Let $M _ { 2 \times 1 } ( \mathbb { C } )$ be the vector space of all $2 \times 1$ complex matrices over R and $\mathbb { C } ^ { 2 }$ be the vector space over $\mathbb { R }$ . Let α be the standard basis for $M _ { 2 \times 1 } ( \mathbb { C } )$ 

a. List non-standard basis $\beta$ for vector space $\mathbb { C } ^ { 2 }$ 

b. By using linear extension method and $\alpha , \beta$ , determine linear transformation $T$ that maps $M _ { 2 \times 1 } ( \mathbb { C } )$ to $\mathbb { C } ^ { 2 }$ 

(Modify the question so that we find a non standard basis for domain)
a) Let $\alpha=\left\{  \begin{pmatrix}1 \\  0\end{pmatrix},\begin{pmatrix}1 \\  1\end{pmatrix}, \begin{pmatrix}i \\  0\end{pmatrix} .\begin{pmatrix}0 \\  i\end{pmatrix} \right\}$ and let $\beta=\{ (1,0),(0,1),(i,0),(0,i) \}$


For any $v= \begin{pmatrix}a+b_{i}\\  c+di\end{pmatrix}\in M_{2\times 1}$ for $a,b,c,d\in \mathbb{R}$ we have
$$
v= a \begin{pmatrix}
1 \\
0
\end{pmatrix}+ c \begin{pmatrix}
0 \\
1
\end{pmatrix}+b \begin{pmatrix}
i \\
0
\end{pmatrix}+d \begin{pmatrix}
0 \\
i
\end{pmatrix}\implies [v]_{S}=\begin{pmatrix}
a \\
c \\
b \\
d
\end{pmatrix}
$$

> [!remark]
> It seem that $P_{S\leftarrow \alpha}$ is not a a square matrix, it is because we omit that complex number is a 2-tuple of real number, hence even though each vector in $\alpha$ is $2\times1$ matrix, but each entry is actually a 2-tuple. hence we need to perform the coordinate mapping first and we get
> $$
> P_{S \leftarrow \alpha}= \begin{pmatrix}
> 1 & 1 & 0 & 0 \\
> 0 & 1 & 0 & 0 \\
> 0 & 0 & 1 & 0 \\
> 0 & 0 & 0 & 1
> \end{pmatrix}
> $$
> 

==Hence,  inverting the top-left $2\times 2$ block== $\begin{pmatrix}1 & 1 \\  0 & 1\end{pmatrix}$ gives $\begin{pmatrix}1 & -1 \\  0 & 1\end{pmatrix}$, while the bottom-right $I_{2}$ stays $I_{2}$
$$
P_{\alpha \leftarrow S}=(P_{S\leftarrow \alpha})^{-1}= \begin{pmatrix}
1 & -1 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix}
$$
Hence,
$$
\begin{align}
[v]_{\alpha}=P_{\alpha \leftarrow S} [v]_{S}&= \begin{pmatrix}
1 & -1 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix}\begin{pmatrix}
a \\
c \\
b \\
d
\end{pmatrix} \\
&= \begin{pmatrix}
a-c \\
c \\
b \\
d
\end{pmatrix}
\end{align}
$$

Hence for any $v=\begin{pmatrix}a+bi \\  c+di\end{pmatrix}\in M_{2\times 1}$ , we have
$$
\begin{align}
v&= (a-c) \begin{pmatrix}
1 \\
0
\end{pmatrix}+c \begin{pmatrix}
1 \\
1
\end{pmatrix}+b\begin{pmatrix}
i \\
0
\end{pmatrix}+d \begin{pmatrix}
0 \\
i
\end{pmatrix} \\
T(v)&= (a-c)(1,0)+c(0,1)+b(i,0)+d(0,i) \\
&=((a-c)+bi, c+di)
\end{align}
$$
Hence, by linear extension theorem, $T$ is a linear transformation.

> [!remark]
> Note that solving a system directly is much more faster here. When to use matrix instead?
> 1) Direct system is best when the basis is simple (like standard basis)
> 2) Change of basis matrix $(P_{\alpha\to S})$ is only worth building if
> - You already have the standard basis matrix and want to convert it using $[T]^{\beta}_{\alpha}$
> - The basis vector are messy


5. Let $P _ { 2 } ( \mathbb { C } )$ be the vector space of polynomials of degree less than or equal to $2$ over $\mathbb{C}$. Let $\mathbb { C } ^ { 3 }$ be the vector space over $\mathbb{C}$. By using the linear extension method, show that $P _ { 2 } ( \mathbb { C } ) \cong \mathbb { C } ^ { 3 }$ 

Let $\alpha=\{ 1,x,x^{2} \}$ be the ordered basis of $P_{2}(\mathbb{C})$ over $\mathbb{C}$ and $\beta=\{ (1,0,0),(0,1,0),(0,0,1) \}$ be the ordered basis of $\mathbb{C}^{3}$ over $\mathbb{C}$.

Hence, we define
$$
\begin{align}
T(1)&=(1,0,0) \\
T(x)&=(0,1,0) \\
T(x^{2})&=(0,0,1)
\end{align}
$$

Hence, for any $v=a+bx+cx^{2}\in P_{2}(\mathbb{C})$ for $a,b,c\in \mathbb{C}$, we have
$$
\begin{align}
v&= a(1)+b(x)+c(x^{2}) \\
T(v)&=a(1,0,0)+b(0,1,0)+c(0,0,1) \\
&=(a,b,c)
\end{align}
$$
Hence, by linear extension theorem $T$ is linear transformation.

By the same argument in question 1, $T$ is isomorphism.

6. Let $P _ { 1 } ( \mathbb { C } )$ be the vector space of polynomials of degree less than or equal to 1 over $\mathbb{R}$ and $\mathbb { C } ^ { 3 }$ be the vector space over $\mathbb{R}$. Let $\alpha = \{ 1 , i , x , x i \}$ be the basis for $P _ { 2 } ( \mathbb { C } )$ and $\beta = \{ ( 1 , 1 , 1 ) , ( 2 , 3 , 0 ) , ( i , 1 , 0 ) , ( 0 , 0 , i ) \}$ be arbitrary vectors in $\mathbb { C } ^ { 3 }$ . Determine whether the linear transformation ${  { T } } : P _ { 1 } ( \mathbb { C } ) \to \mathbb { C } ^ { 3 }$ exists by using the linear extension method. 

We define
$$
\begin{align}
T(1)&= (1,1,1) \\
T(i)&=(2,3,0) \\
T(x)&=(i,1,0) \\
T(x i)&=(0,0,i)
\end{align}
$$

Hence for any $p=a+bi+cx+dix$ for $a,b,c,d\in \mathbb{R}$, we have

$$
\begin{align}
p&= a(1)+b(i)+c(x)+d(ix) \\
T(p)&=a(1,1,1)+b(2,3,0)+c(i,1,0)+d(0,0,i) \\
&=(a+2b+ci,a+3b+c,a+di)
\end{align}
$$
Hence, by linear extension theorem, $T$ is a linear transformation.

> [!remark]
> We can write $p=d(ix)+c(x)+b(i)+a(i)$ since addition is commutative (but it will be kind of misleading), and also we can actually map the vector in basis to any vector in $\beta$, can be any order or even repeated


7. Let $T : \mathbb { R } ^ { 2 }  \mathbb { R } ^ { 2 }$ be the linear transformation defined by $T ( x , y ) = ( 2 x +$ $2 y , x + 3 y )$ relative to the basis $S = \{ u _ { 1 } = ( 1 , 1 ) , u _ { 2 } = ( 1 , 0 ) \}$ of $\mathbb { R } ^ { 2 }$ . 

a. Find $T ( u _ { 1 } )$ 

$$
\begin{align}
T(u_{1})&=T((1,1)) \\
&=(4,4)
\end{align}
$$

b. Write $T ( u _ { 1 } )$ as a linear combination of $u _ { 1 }$ and $u _ { 2 }$ . 

$$
\begin{align}
T(u_{1})&=4u_{1}+0u_{2}
\end{align}
$$

c. Find $T ( u _ { 2 } )$ 

$$
\begin{align}
T(u_{2})&=(2,1)
\end{align}
$$

d. Write $T ( u _ { 2 } )$ as a linear combination of $u _ { 1 }$ and $u _ { 2 }$ . 

$$
T(u_{2})=1u_{1}+1u_{2}
$$

e. Find $[ T ] _ { S }$ , the matrix representation of $T$ relative to $S _ { ☉ }$ . 

$$
[T]_{S}= \begin{bmatrix}
4 & 1 \\
0 & 1
\end{bmatrix}
$$

8. Let $T : \mathbb { R } ^ { 2 }\to  \mathbb { R } ^ { 2 }$ be the linear transformation defined by $T ( x , y ) = ( 2 x -$ 2y, 4x $- y )$ relative to the basis $S = \{ u _ { 1 } = ( 1 , - 2 ) , u _ { 2 } = ( 2 , - 5 ) \}$ of $\mathbb { R } ^ { 2 }$ 

a. Find an arbitrary vector $( a , b ) \in \mathbb { R } ^ { 2 }$ with respect to the basis $S .$ 

Let $v=(a,b)\in \mathbb{R}^{2}$. Note that
$$
\begin{align}
P_{S\leftarrow E}&= (P_{E\leftarrow S})^{-1} \\
&= \begin{bmatrix}
1 & 2 \\
-2 & -5
\end{bmatrix}^{-1} \\
&= \frac{1}{-5+4} \begin{bmatrix}
-5 & -2 \\
2 & 1
\end{bmatrix} \\
&= \begin{bmatrix}
5 & 2 \\
-2 & -1
\end{bmatrix}
\end{align}
$$

Hence,
$$
\begin{align}
[v]_{S}&= P_{S\leftarrow E}[v]_{E} \\
&= \begin{bmatrix}
5 & 2 \\
-2 & -1
\end{bmatrix} \begin{bmatrix}
a \\
b
\end{bmatrix} \\
&= \begin{bmatrix}
5a+2b \\
-2a-b
\end{bmatrix}
\end{align}
$$
Hence,
$$
v=(5a+2b)(1,-2)+(-2a-b)(2,-5)
$$

b. Find $T ( u _ { 1 } )$ , and write $T ( u _ { 1 } )$ as a linear combination of the vectors $u _ { 1 }$ and u<sub>2</sub>. 

$$
\begin{align}
T(u_{1})&=T(1,-2) \\
&=(6,6)
\end{align}
$$
and
$$
\begin{align}
[T(u_{1})]_{S}&= P_{S\leftarrow E}[T(u_{1})]_{E} \\
&=\begin{bmatrix}
5 & 2 \\
-2 & -1
\end{bmatrix} \begin{bmatrix}
6 \\
6
\end{bmatrix} \\
&= \begin{bmatrix}
42 \\
-18
\end{bmatrix}
\end{align}
$$

c. Find $T ( u _ { 2 } )$ and write $T ( u _ { 2 } )$ as a linear combination of $u _ { 1 }$ and $u _ { 2 }$ 

$$
\begin{align}
T(u_{2})&=T(2,-5) \\
&=(14,13)
\end{align}
$$
and
$$
\begin{align}
[T(u_{2})]_{S}&= P_{S\leftarrow E}[T(u_{2})]_{E} \\
&=\begin{bmatrix}
5 & 2 \\
-2 & -1
\end{bmatrix} \begin{bmatrix}
14 \\
13
\end{bmatrix} \\
&= \begin{bmatrix}
96 \\
-41
\end{bmatrix}
\end{align}
$$

d. Find $[ T ] _ { S }$ , the matrix representation of T relative to S. 


$$
\begin{align}
[T]_{S}= \begin{bmatrix}
42 & 96 \\
-18 & -41
\end{bmatrix}
\end{align}
$$

9. Let $P _ { 3 } ( \mathbb { C } )$ be a vector space over C and let $D : P _ { 3 } ( \mathbb { C } ) \to P _ { 3 } ( \mathbb { C } )$ be the differential operator defined by $D ( p ( t ) ) = d p / d t$ . Let $p ( t ) = a + b t + c t ^ { 2 } + d t ^ { 3 }$ Find the matrix of D relative to the basis $S=\{ 1 , t , t ^ { 2 } , t ^ { 3 } \}$ 

Note that
$$
\begin{align}
D(1)&=0\implies[D(1)]_{S}=\begin{bmatrix}
0 & 0 & 0 & 0
\end{bmatrix}^{T} \\
D(t)&=1 \implies[D(t)]_{S}=\begin{bmatrix}
1 & 0 & 0 & 0
\end{bmatrix}^{T}\\
D(t^{2})&=2t \implies[D(t^{2})]_{S}=\begin{bmatrix}
0 & 2 & 0 & 0
\end{bmatrix}^{T}\\
D(t^{3})&=3t^{2}\implies[D(t^{3})]_{S}= \begin{bmatrix}
0 & 0 & 3 & 0
\end{bmatrix}^{T}
\end{align}
$$

Therefore, 
$$
[D]_{S}= \begin{bmatrix}
0 & 1 & 0 & 0 \\
0 & 0 & 2 & 0 \\
0 & 0 & 0 & 3 \\
0 & 0 & 0 & 0
\end{bmatrix}
$$

10. Consider the basis $S = \{ ( 1 , 0 ) , ( 1 , 1 ) \}$ of $\mathbb { R } ^ { 2 }$ . Let $L : \mathbb { R } ^ { 2 } \to \mathbb { R } ^ { 2 }$ be defined by $L ( 1 , 0 ) = ( 6 , 4 )$ and $L ( 1 , 1 ) = ( 1 , 5 )$ . Find the matrix representation of $L$ with respect to the basis S. 

Just find $[L(1,0)]_{S}$ and $[L(1,1)]_{S}$ and form the columns of $[L]_{S}$.

11. Let $F : \mathbb { R } ^ { 2 } \to \mathbb { R } ^ { 2 }$ be defined by $F ( 1 , 0 ) = ( 2 , 4 )$ and $F ( 0 , 1 ) = ( 5 , 8 )$ . Find the matrix A representing F with respect to the usual basis of $\mathbb { R } ^ { 2 }$ 

$$
A= \begin{bmatrix}
2 & 5 \\
4 & 8
\end{bmatrix}
$$

12. Let the complex field $\mathbb{C}$ be a vector space over the real field R and the conjugation operator $T$ on $\mathbb { C }$ defined by $T ( z ) = { \bar { z } }$ 

a. Find the matrix of T relative to the usual basis $S=\{ 1 , i \}$ 

For any $(a+bi)\in \mathbb{C}$ for $a,b\in \mathbb{R}$, we have
$$
\begin{align}
T(a+bi)&=a-bi
\end{align}
$$

Hence, we have
$$
\begin{align}
T(1)&=1 \\
T(i)&=-i
\end{align}
$$
Note that $[T(1)]_{S}= \begin{bmatrix}1 & 0\end{bmatrix}^{T}$ and $[T(i)]_{S}=\begin{bmatrix}0 & -1\end{bmatrix}^{T}$. Hence,
$$
[T]_{S}= \begin{bmatrix}
1 & 0 \\
0 & -1
\end{bmatrix}
$$


b. Find the matrix of T relative to the basis $\{ 1 + i , 1 + 2 i \}$ 

Let $S_{1}=\{ 1+i,1+2i \}$. Hence,
$$
\begin{align}
T(1)&=2(1+i)-1(1+2i)\implies[T(1)]_{S_{1}}= \begin{bmatrix}
2 & -1
\end{bmatrix}^{T} \\
T(i)&=1(1+i)-1(1+2i)\implies[T(1)]_{S_{1}}=\begin{bmatrix}
1 & -1
\end{bmatrix}^{T}
\end{align}
$$

Hence, 
$$
[T]_{S_{1}}= \begin{bmatrix}
2 & 1 \\
-1 & -2
\end{bmatrix}
$$

13. Let 

$$
M = \left( \begin{array}{c c} 1 & 2 \\ 2 & 3 \end{array} \right)
$$

and T be the linear operator on V defined by $T ( A ) = M A$ . Find the matrix representation of T relative to the above usual basis of V. 

14. Given that the linear map $F : \mathbb { C } ^ { 3 } \to \mathbb { C } ^ { 2 }$ over C be defined by $F ( x , y , z ) =$ $( 2 x - y - z , 4 x - y )$ relative to the following basis of $\mathbb { C } ^ { 3 }$ and $\mathbb { C } ^ { 2 }$ , respectively: $B _ { 1 } = \left\{ u _ { 1 } = ( 1 , 1 , 0 ) , u _ { 2 } = ( 1 , 2 , 3 ) , u _ { 3 } = ( 1 , 3 , 5 ) \right\}$ and $B _ { 2 } = \{ v _ { 1 } = ( 1 , 1 ) , v _ { 2 } =$ (0, 1)}. 

a. Find an arbitrary vector $( a , b ) \in \mathbb { C } ^ { 2 }$ with respect to the basis vectors $v _ { 1 }$ and $v _ { 2 }$ 

b. Write $F ( u _ { 1 } )$ as a linear combination of $v _ { 1 }$ and $v _ { 2 }$ . 

c. Write $F ( u _ { 2 } )$ as a linear combination of $v _ { 1 }$ and $v _ { 2 }$ . 

d. Write $F ( u _ { 3 } )$ as a linear combination of $v _ { 1 }$ and $v _ { 2 }$ . 

e. Find [F], the matrix representation of F relative to the bases $B _ { 1 }$ and $B _ { 2 }$ 

15. [TEST] Let $T : \mathbb { R } ^ { 2 } \to \mathbb { R } ^ { 2 }$ be a linear transformation defined by $T ( x , y ) =$ $( 2 x - 5 y , x )$ 

(a) Find the matrix representation T relative to the standard basis $\alpha , [ T ] _ { \alpha }$  (4 marks) 

Let $\alpha=\{ e_{1},e_{2} \}$. Hence,
$$
\begin{align}
T(e_{1})&=T(1,0) \\
&=(2,1) 
\end{align}
$$
and
$$
\begin{align}
T(e_{2})&=T(0,1) \\
&=(-5,0)
\end{align}
$$

Note that $[T(e_{1})]_{\alpha}=T(e_{1})$ and $[T(e_{2})]_{\alpha}=T(e_{2})$. Hence,
$$
\begin{align}
[T]_{\alpha}= \begin{bmatrix}
2 & -5 \\
1 & 0
\end{bmatrix}
\end{align}
$$

(b) Determine a diagonal matrix that is similar to $[ T ] _ { \alpha }$  (11 marks) 

Characteristic polynomial for $[T]_{\alpha}$:

$$
\begin{align}
\det([T]_{\alpha}-\lambda I)&= \begin{vmatrix}
2-\lambda & -5 \\
1 & 0-\lambda
\end{vmatrix} \\
&=(2-\lambda)(-\lambda)+5 \\
&=\lambda^{2}-2\lambda+5 
\end{align}
$$
Hence, by quadratic formula,
$$
\begin{align}
\lambda&= \frac{2\pm \sqrt{ 4-4(1)(5) }}{2(1)} \\
&= 1\pm \frac{\sqrt{ -16 }}{2} \\
&=1\pm 2i
\end{align}
$$

Hence, $T$ is not diagonalizable. 

What if $T:\mathbb{C}^{2}\to \mathbb{C}^{2}$ over $\mathbb{C}$?
Then the 2 distinct complex eigenvalue work. We need to find its eigenvector

Eigenvector for $\lambda_{1}=1+2i$:
We need to solve for the homogeneous system below:
$$
\begin{align}
([T]_{\alpha}-(1+2i)I)x&=0 
\end{align}
$$
Row reduce $([T]_{\alpha}-(1+2i)I)$:

$$
\begin{align}
([T]_{\alpha}-(1+2i)I)&= \begin{bmatrix}
1-2i & -5 \\
1 & -1-2i
\end{bmatrix} \\
&\sim  \begin{bmatrix}
5 & -5-10i \\
1 & -1-2i
\end{bmatrix} \quad (R_{1}(1+2i)) \\
&\sim \begin{bmatrix}
5 & -5-10i \\
0 & 0
\end{bmatrix}\quad \left( R^{1}_{2}\left( - \frac{1}{5} \right) \right)  \\
&\sim \begin{bmatrix}
1 & -1-2i \\
0 & 0
\end{bmatrix}\quad \left( R_{1}\left(  \frac{1}{5} \right) \right)
\end{align}
$$

Hence, $x_{2}$ is free variable, and the general solution is
$$
x= \operatorname{span}\left\{\begin{bmatrix}
-1-2i \\
1
\end{bmatrix}  \right\}
$$

Eigenvalue of $\lambda_{2}=1-2i$

$$
([T]_{\alpha}-(1-2i)I) \begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}= \begin{bmatrix}
1+2i & -5 \\
1 & -1+2i
\end{bmatrix} \begin{bmatrix}
x \\
y
\end{bmatrix}= \begin{bmatrix}
0 \\
0
\end{bmatrix}
$$
Since $\det([T]_{\alpha}-(1+2i)I)=0$, the 2 row are linearly dependent. From second row,
$$
x_{1}-(1+2i)x_{2}=0\implies x_{1}=(1+2i)x_{2}
$$
Choosing $y=1$ give
$$
x= \begin{bmatrix}
1+2i \\
1
\end{bmatrix}
$$

> [!remark]
> What does that mean have free variable, it means that when we row reduce it last row will be all 0, it means they are linearly dependent (the one row it give no extra information), hence, we can just solve for the remaining equation (in term of 1 free variable)
>
>We can always use this trick when it is just a simple $2\times 2$ system

Hence,
$$
P= \begin{bmatrix}
1+2i & 1-2i \\
1 & 1
\end{bmatrix}
$$
and we have $P^{-1}[T]_{\alpha}P=D$, where
$$
D= \begin{bmatrix}
1+2i & 0 \\
0 & 1-2i
\end{bmatrix}
$$

> [!remark]
> Remark:
> We should find eigenvector even though we can construct $D$ solely by its eigenvalue. But by definition we need to construct invertible $P$ first

16. [TE]
(a) Let $V = \mathbb { C } ^ { 2 }$ be the vector space over C and let $\alpha = \{ u _ { 1 } = ( i , 1 ) , u _ { 2 } =$ (1, 0)} be vectors in V. Show that α forms a basis in V. 

(b) Let W be the $2 \times 1$ complex matrix space over C. Give a basis $\beta$ for W. 

(c) Let V and W be given as above. By using the linear extension method, determine whether V is isomorphic to W for α and $\beta$ as bases in V and W, respectively. 

(d) Find the matrix representation of the linear transformation in (c) with respect to the bases α and $\beta$ of the vector spaces. 