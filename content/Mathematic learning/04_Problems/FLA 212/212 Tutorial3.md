
1. Suppose $T : V \to W$ is linear. Show that $T ( 0 ) = 0$ 

Approach 1:
Note that $0v=0$ for all $v\in V$. Hence, by linearity it follow that
$$
\begin{align}
 T(0)&=T(0v)\\
&=0T(v) \\
&=0\in W
\end{align}
$$

Approach 2:
Note that $0+0=0$. Hence,

$$
\begin{align}
T(0)&=T(0+0) \\
&=T(0)+T(0)
\end{align}
$$
Hence, it follow that $T(0)=0\in W$.

2. Suppose $T : V \to W$ is linear. Show that $T ( - u ) = - T ( u )$ 
Since $u\in V$, it follow that $-u=-1u$. Hence,

$$
\begin{align}
T(-u)&=T(-1u) \\
&=-1T(u) \\
&= -T(u)
\end{align}
$$

3. Let V be a vector space $\mathbb { C } ^ { 2 }$ over C and let $T : V \to V$ be the translation mapping defined by $T ( x , y ) = ( x - 2 , y )$ . Is T linear? 

Suppose $v_{1}=(x_{1},y_{1})\in V$ and $v_{2}=(x_{2},y_{2})\in V$. Hence, we have
$$
\begin{align}
T(v_{1}+v_{2})&=T(x_{1}+x_{2},y_{1}+y_{2}) \\
&= (x_{1}+x_{2}-2,y_{1}+y_{2})
\end{align}
$$
$$
\begin{align}
T(v_{1})+T(v_{2})&= (x_{1}-2,y_{1})+(x_{2}-2,y_{2}) \\
&=(x_{1}+x_{2}-4,y_{1}+y_{2}) \\
& \neq T(v_{1}+v_{2})
\end{align}
$$

Hence, it is not a linear transformation.


4. Consider $T : \mathbb { C } ^ { 2 } \to \mathbb { C }$ defined by $T ( x , y ) = x y$ over R. Determine whether T is linear. 

Suppose $c_{1}=(a+bi,c+di)\in \mathbb{C}^{2}$ and $c_{2}=(e+fi,g+hi)\in \mathbb{C}^{2}$. Thus, we have

$$
\begin{align}
T(c_{1}+c_{2})&=T((a+e)+(b+f)i,(c+g)+(d+h)i) \\
&=((a+e)(c+g)-(b+f)(d+h))+ ((a+e)(d+h)+(b+f)(c+g))i
\end{align}
$$

$$
\begin{align}
T(c_{1})+T(c_{2})&= (ac-bd)+(ad+bc)i +(eg-fh)+(eh+fg)i \\
& \neq T(c_{1}+c_{2})
\end{align}
$$

In fact, we the homogeneity also didn't work. We can just give an counter example:
Let $c_{1}=(1,0)$ and $c_{2}=(0,1)$, we have
$$
\begin{align}
T(c_{1}+c_{2})&= 1
\end{align}
$$
while
$$
T(c_{1})+T(c_{2})=0
$$

Hence, $T$ is not linear.

> [!remark]
> If we suspect it is not linear, then we just give counterexample.
> 
> In this case, we actually no need to separate real and imaginary part because the scalar do not appear in additivity at all and for scalar multiplication since it the transformation didn't map each real part and imaginary part specifically (it map the number as a whole), then it is not a good way to decompose here.
>
>The next question show when we need to decompose it


5. Determine whether the following transformations are linear. For those that are linear, determine whether they are one to one and onto. 

a. $T ( x + i y ) = x { \mathrm { ~ f r o m ~ } } \mathbb { C } { \mathrm { ~ t o ~ } } \mathbb { C } { \mathrm { ~ o v e r ~ } } \mathbb { C }$ 

We suspect it is linear.
Suppose $u=a+bi\in \mathbb{C}$ and $w=c+di\in \mathbb{C}$. Hence, we have

Additivity:
$$
\begin{align}
T(u+v)&= T(a+c,(b+d)i) \\
&=a+c \\
&= T(u)+T(v)
\end{align}
$$
Homogeneity:
$$
\begin{align}
T(cu)&= T(ca+c bi) \\
&=ca \\
&= cT(u)
\end{align}
$$
hence, it is linear.

b. $T ( x + i y ) = i ( x + i y )$ from C to C over C 

We suspect it is linear. Suppose $u\in \mathbb{C}$ and $v\in \mathbb{C}$. Hence we have
$$
\begin{align}
T(u+v)&=i(u+v) \\
&=iu+iv \\
&= T(u)+T(v)
\end{align}
$$
and
$$
\begin{align}
T(cu)&= i(cu) \\
&=c(iu) \\
&=cT(u)
\end{align}
$$
hence, it is linear.

c. $T ( f ( t ) ) = f ^ { \prime \prime } ( t ) + 4 f ^ { \prime } ( t )$ from $P _ { 2 } ( \mathbb { C } )$ to $P _ { 2 } ( \mathbb { C } )$ over R. 

Note that polynomial is a specific type of function. Hence, $f_{1}+f_{2}$
Suppose $f_{1}(t),f_{2}(t)\in P_{2}(\mathbb{C})$. Note that polynomial is a specific type of function. Hence, $(f_{1}+f_{2})(t)=f_{1}(t)+f_{2}(t)$ and $(cf_{1})(t)=cf_{1}(t)$

Note that it map polynomial to polynomial, hence the better way to express $T$ is 
$$
T(f)=f''+4f'
$$


Hence,

$$
\begin{align}
T(f_{1}+f_{2})&=(f_{1}+f_{2})''+4(f_{1}+f_{2})'\ \\
&=f_{1}''+f_{2}''+4f_{1}'+4f_{2}' \\
&=f_{1}''+4f_{1}'+f_{2}''+4f_{2}' \\
&= T(f_{1})+T(f_{2})
\end{align}
$$
and 
$$
\begin{align}
T(cf_{1})&= (cf_{1})''+4(cf_{1})'\\
&=cf_{1}''+4cf_{1}' \\
&=c(f_{1}''+4f_{1}') \\
&= cT(f_{1})
\end{align}
$$
Hence it is linear.


d. Let $T : M _ { 2 \times 3 } ( \mathbb { C } ) \to M _ { 2 \times 2 } ( \mathbb { C } )$ over $\mathbb{C}$ defined by 

$$
T \left[ \begin{array}{c c c} a _ {1 1} & a _ {1 2} & a _ {1 3} \\ a _ {2 1} & a _ {2 2} & a _ {2 3} \end{array} \right] = \left[ \begin{array}{c c} 2 a _ {1 1} - a _ {1 2} & a _ {1 3} + 2 a _ {1 2} \\ 0 & 0 \end{array} \right]
$$

We suspect it is linear. Suppose $A=[a_{ij}],B=[b_{ij}]\in M_{2\times 3}(\mathbb{C})$. Hence,

$$
\begin{align}
T(A+B)&= T\left( \begin{bmatrix}
a_{11}+b_{11}  & a_{12}+b_{12} & a_{13}+b_{13} \\
a_{21}+b_{21} & a_{22}+b_{22} & a_{23}+b_{23}
\end{bmatrix} \right) \\
&= \begin{bmatrix}
2(a_{11}+b_{11})-(a_{12}+b_{12}) & (a_{13}+b_{13})+2(a_{12}+b_{12}) \\
0 & 0
\end{bmatrix} \\
&=\begin{bmatrix}
2a_{11}-a_{12} & a_{13}+2a_{12} \\
0 & 0
\end{bmatrix}+ \begin{bmatrix}
2b_{11}-b_{12} & b_{13}+2b_{12} \\
0 & 0
\end{bmatrix} \\
&=T(A)+T(B)
\end{align}
$$

It can be easily show that $T(cA)=cT(A)$. Hence, it is linear.


6. Consider the conjugate mapping $T : \mathbb { C } \to \mathbb { C }$ that is $T ( z ) = \bar { z }$ where $z \in \mathbb { C } .$ , or $T ( a + b i ) = a - b i$ where $a , b \in \mathbb { R }$ 

a. Show that T is not linear if C is viewed as a vector space over itself. 

It is related to question 4 from [[212 Assignment 1 (Group 8)]]

Let $c=i\in \mathbb{C}$ and $u=a+bi\in \mathbb{C}$. hence, we have

$$
\begin{align}
T(cu)&=T(i(a+bi)) \\
&=T(ai-b) \\
&= -b-ai
\end{align}
$$
while
$$
\begin{align}
cT(u)&= iT(a+bi) \\
&=i(a-bi) \\
&=b+ai \\
& \neq T(cu)
\end{align}
$$
Hence, $T$ is not linear over itself.

> [!remark]
> it is linear over $\mathbb{R}$ and note that $T(cu)=-cT(u)$. Why?
>
>Because $T(cz)= \overline{cz}=\bar{c}\cdot \bar{z}=\overline{c}\cdot T(z)$ and $c=\overline{c}$ iff $c\in \mathbb{R}$

b. Show that T is linear if C is viewed as a vector space over the real field R. 

7. Theorem : Let V and W be vector spaces over a field F. Let $\{ v _ { 1 } , \ldots , v _ { n } \}$ be a basis of V and let $w _ { 1 } , \ldots , w _ { n }$ be any arbitrary vectors in W. Then there exists a unique linear transformation $T : V \to W$ such that $T ( v _ { 1 } ) = w _ { 1 } , \ldots , T ( v _ { n } ) = w _ { n }$ 

a. Using the Theorem, show that there is a unique linear transformation $T : \bar { \mathbb { R } ^ { 2 } } \to \mathbb { R } ^ { 2 }$ for which $T ( 1 , 2 ) = ( 2 , 3 )$ and $T ( 0 , 1 ) = ( 1 , 4 )$ 

b. Find a formula for $T \ : \mathrm { i . e }$ find $T ( a , b )$ 

c. Find $T ( 5 , 6 )$ 

[[Matrix representation of linear transformation#^d17da0]]

8. Suppose the linear mapping $T : V \to U$ is injective and surjective. Show that the inverse mapping $T ^ { - 1 } : U \to V$ is also linear. 

[[Linear Transformation of Abstract Vector Spaces#^0c422d]]

9. Let $T : \mathbb { C } ^ { 3 } \to \mathbb { C } ^ { 3 }$ be the linear transformation over C defined by $T ( x , y , z ) \ =$ $( x + 2 y - z , y + z , x + y - 2 z )$ 

a. Find a basis and the dimension of the kernel of $T .$ 

$$
\begin{align}
\ker(T)&=\{ (x,y,z)\in \mathbb{C}^{3}\mid T(x,y,z)=0 \} \\
&=\{ (x,y,z)\in \mathbb{C}^{3} \mid x+2y-z=0,  y+z=0 ,x+y-2z=0 \}
\end{align}
$$

Hence it form a system where can be presented by the matrix equation below

$$
\begin{align}
\begin{bmatrix}
1 & 2 & -1 \\
0 & 1 & 1 \\
1 & 1 & -2
\end{bmatrix} \begin{bmatrix}
x \\
y \\
z
\end{bmatrix}= \begin{bmatrix}
0 \\
0 \\
0
\end{bmatrix}
\end{align}
$$
Hence we can obtain the solution set by row reduce the augmented matrix (omit the 0 column) below

$$
\begin{align}
\begin{bmatrix}
1 & 2 & -1 \\
0 & 1 & 1 \\
1 & 1 & -2
\end{bmatrix}&\xrightarrow[R^{1}_{3}(-1)]{} \begin{bmatrix}
1 & 2 & -1 \\
0 & 1 & 1 \\
0 & -1 & -1
\end{bmatrix} \\
&\xrightarrow[R^{2}_{3}(1)]{} \begin{bmatrix}
1 & 2 & -1 \\
0 & 1 & 1 \\
0 & 0 & 0
\end{bmatrix} \\
&\xrightarrow[R^{2}_{1}(-2)]{} \begin{bmatrix}
1 & 0 & -3 \\
0 & 1 & 1 \\
0 & 0 & 0
\end{bmatrix}
\end{align}
$$
Hence, the general solution is

$$
\begin{bmatrix}
x \\
y \\
z
\end{bmatrix}= \operatorname{span}\begin{bmatrix}
3 \\
-1 \\
1
\end{bmatrix}
$$
Hence, 

$$
\ker(T)=\operatorname{span}\{ (3,-1,1) \}
$$
And since any nonzero vector is linearly independent, it follow that $\{ (3,-1,1) \}$ is the basis for $\ker(T)$ and thus $\dim(\ker(T))=1$.


b. Find a basis and the dimension of the image of $T .$ 

$$
\begin{align}
\mathrm{Im} (T)&=\{ ( x + 2 y - z , y + z , x + y - 2 z )\mid x,y,z\in \mathbb{C} \} \\
&=\{ x(1,0,1)+y(2,1,1)+z(-1,1,-2)\mid  x,y,z\in \mathbb{C} \} \\
&=\operatorname{span}\{ (1,0,1),(2,1,1),(-1,1,-2) \}
\end{align}
$$

Find the linear dependence:
Row reduced the augmented matrix $A$ below

$$
\begin{align}
\begin{bmatrix}
1 & 2 & -1 \\
0 & 1 & 1 \\
1 & 1 & -2
\end{bmatrix}&\xrightarrow[R^{1}_{3}(-1)]{} \begin{bmatrix}
1 & 2 & -1 \\
0 & 1 & 1 \\
0 & -1 & -1
\end{bmatrix} \\
&\xrightarrow[R^{2}_{3}(1)]{} \begin{bmatrix}
1 & 2 & -1 \\
0 & 1 & 1 \\
0 & 0 & 0
\end{bmatrix} \\
&\xrightarrow[R^{2}_{1}(-2)]{} \begin{bmatrix}
1 & 0 & -3 \\
0 & 1 & 1 \\
0 & 0 & 0
\end{bmatrix}
\end{align}
$$

It is clear that
$$
-3 \begin{bmatrix}
1 \\
0 \\
0
\end{bmatrix}+1 \begin{bmatrix}
0 \\
1 \\
0
\end{bmatrix}= \begin{bmatrix}
-3 \\
1 \\
0
\end{bmatrix}
$$
Since the column of $ref(A)$ and $A$ have the same linear dependence relationship. [[4.3 Linearly Independent Sets, Bases#^77621b]]. 

Or we can use the theorem [[4.3 Linearly Independent Sets, Bases#^d9179d]], the pivot column of $A$ form the basis for $\operatorname{Col}(A)$. 

Hence, by Spanning Set Theorem, it follow that

$$
\mathrm{Im}(T)= \operatorname{span}\{ (1,0,1),(2,1,1) \}
$$
Since $\dim(\mathrm{Im}(T))=2$ (Because we know the dimension of $\ker(T)$) and the spanning set consist of 2 vector, hence by The Basis Theorem, it follow that it is a basis for $\mathrm{Im}(T)$.

Or we can argue by the vector set is linearly independent, hence it must be a basis for $\mathrm{Im}(T)$.

> [!remark]
> Actually, we can directly refer to part (a)!
> The matrix $A = \begin{bmatrix} T(e_1) & T(e_2) & T(e_3) \end{bmatrix} = \begin{bmatrix} 1 & 2 & -1 \\ 0 & 1 & 1 \\ 1 & 1 & -2 \end{bmatrix}$ whose columns span $\mathrm{Im}(T)$ is the exact same matrix we already row-reduced in part (a). Since the pivot columns in part (a) are columns 1 and 2, the first two columns of $A$, $\{(1,0,1), (2,1,1)\}$, immediately form a basis for $\operatorname{Col}(A) = \mathrm{Im}(T)$ without having to redo the row reduction.


10. Find a linear transformation $T : \mathbb { C } ^ { 3 } \to \mathbb { C } ^ { 4 }$ over C whose image is spanned by $( 1 , 2 , 0 , - 4 )$ and $( 2 , 0 , - 1 , - 3 )$  ^a4ba5c

$$
\begin{align}
\mathrm{Im}(T)&=\operatorname{span}\{ (1,2,0,-4),(2,0,-1,-3) \} \\
&= \{ x(1,2,0,-4)+y(2,0,-1,-3)\mid x,y\in \mathbb{C} \} \\
&= \{ (x+2y,2x,-y,-4x-3y) \mid x,y\in \mathbb{C} \} \\
\end{align}
$$
We define a linear transformation:
$$
T(x,y,z)=(x+2y,2x,-y.-4x-3y)
$$

It is not a good solution since we don't know if the $T$ is well defined or not?

A better approach:
Note that $T:\mathbb{C}^{3}\to \mathbb{C}^{4}$, thus it follow that

$$
\mathrm{Im}(T)=\operatorname{span}\{ T(e_{1}),T(e_{2}),T(e_{3}) \}
$$
By choosing $T(e_{3})=0$, we get
$$
\begin{gathered}
T(e_{1})= (1,2,0,-4) & \text{and} & T(e_{2})=(2,0,-1,-3)
\end{gathered}
$$
Hence, by Linear Extension Theorem $T$ is a well defined linear transformation.

Note that for any $(x,y,z)\in \mathbb{C}^{3}$, we have
$$
\begin{align}
(x,y,z)&=xe_{1}+ye_{2}+ze_{3} \\
T(x,y,z)&= xT(e_{1})+yT(e_{2})+zT(e_{3}) \\
&=x(1,2,0,-4)+y(2,0,-1,-3) \\
&= (x+2y,2x,-y,-4x,-3y)
\end{align}
$$


11. If A is an invertible matrix with m rows, what can you say about $\ker(A)$ and $\dim(R(A))$? 
12. 
- $\ker(A)=\{ 0 \}$ and $\dim(\ker(A))=0$
- $\dim(R(A))=m-0=m$ (By rank nullity theorem)


12. (Test) Let V be the vector space $\mathbb { C } ^ { 2 }$ over R and W be the vector space $P _ { 1 } ( \mathbb { C } )$ over R. Let $T : V \to W$ be a mapping defined by 

$$
T (x, y) = x i + (y - x) t.
$$
a. Show that T is a linear transformation. 


b. Determine whether T is an isomorphism. 

This one can be show by Theorem 12 ![[Linear Transformation of Abstract Vector Spaces#^0a09eb]]
