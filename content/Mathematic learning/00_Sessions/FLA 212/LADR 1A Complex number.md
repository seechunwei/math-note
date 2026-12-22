## Complex number
Complex number are invented so that we can take square root of negative number.

> [!definition] 1.1 Complex numbers
> A complex number is an ordered pair $(a,b)$ where $a,b\in \mathbb{R}$, but we will write it as $a+bi$.
> 
> The set of all complex numbers is denoted by $\mathbb{C}$:
> $$
> \mathbb{C}=\{ a+bi|a,b\in \mathbb{R} \}
> $$
> Addition and multiplication are defined by
> $$
> \begin{align}
> (a+bi)+(c+di)&=(a+c)+(c+d)i \\
> (a+bi)(c+di)&=(ac-bd)+(ad+bc)i &&(1)
> \end{align}
> $$
> 

(1).The $ac$ and $(bi)(di)=-bd$ are the real part while $(aci+bci)$ is the imaginary part.

If the imaginary part is $0$ like $a+0i$, then it is a real number $a$. Thus, $\mathbb{R}\subseteq \mathbb{C}$.

> [!theorem] 1.3 Properties of complex arithmetic 
> - commutativity
> - associativity
> - identity (additive and multiplicative)
> - inverse (additive and multiplicative)
> - distributive property

^3dd2b8

Note that addition and multiplication we defined earlier can be rederive by using 1.3 properties: (it is derive but actually it is defined first and used to prove 1.3 properties [[LADR 1A Complex number#^a16675]])

Addition:
$$
\begin{align}
(a+bi)+(c+di)&=  a+bi+c+di &&\text{(Associativity)}
 \\ 
 &= a+c+bi+di&&\text{(Commutativity)} \\
 &=(a+c)+(bi+di)&&\text{(Associativity)} \\
 &=(a+c)+(b+d)i&&(\text{Distributive})
\end{align}
$$

Multiplication:
$$
\begin{align}
(a+bi)(c+di)&=a(c+di)+bi(c+di) \\
&=ac+adi+bci-bd \\
&=(ac-bd)+(ad+bc)i
\end{align}
$$

We can define subtraction and division by inverse of complex numbers.

---
## List and length

> [!definition] Definition: List, length
> - Suppose $n$ is a nonnegative numbers. A list of length $n$ is a collection of ordered $n$ elements. 
> - Two lists are equal in the sense of they have same length and same element in same order.

Thus, a list of length two is an ordered pair denoted by $(a,b)$.
It can also be called n-tuple.

A list of length 0 look like $()$ for convenience. (The spanning set theorem and $Span(\emptyset)=\{ 0 \}$)

What is the difference of set and list?
[[Chapter 1-Speaking mathematically#^6f10f7]]. For list, the ordered ant number of element is important even though it is repeated. (it represent the dimension)

> [!remark]
> A list is finite in length while sequence is infinite in length, see [[LADR 2A Span and Linear Independence#^499e71]]
> 
> For example element in $\mathbb{F}^{\infty}$ is an infinite sequence.

> [!definition] $F^{n}$, coordinate
> $F^{n}$ is the set of all lists of length $n$ of elements of $F$:
> 
> $$
> F^{n}=\{ (x_{1},\dots,x_{n}):x_{k}\in F\text{ for }k=1,\dots,n \}
> $$
> We say that $x_{k}$ is the $k^{th}$ coordinate of $(x_{1},\dots,x_{n})$

> [!definition] Addition in $F^{n}$
> Addition in $F^{n}$ is defined by adding corresponding coordinates
> $$
> (x_{1},\dots,x_{n})+(y_{1},\dots,y_{n})=(x_{1}+y_{1},\dots,x_{n}+y_{n})
> $$
> 

We usually use a letter like $x$ or $y$ to represent the list of $n$ number. And the subscript is being used to denote the corresponding coordinate.

If $0\in F^{n}$, then we usually means the list contain 0 as each coordinate: $0=(0,\dots,0)$. Thus $x+0=0$ in $F^{n}$.

> [!theorem] Commutativity of addition in $F^{n}$. 
> If $x,y\in F^{n}$, then $x+y=y+x$

Prove using properties of real number and definition above.


---
## Vector

We can use a point or arrow (vector) to represent $n-tuple$, but we usually only use $F^{2}$ as example. The position of a vector is not important, we can move an arrow parallel to itself (not changing length or direction) and still think they are same vector.

![[Pasted image 20261023153646.png]]

> [!remark]
> Consider an affine line
> $L_{0}=\{ av:a\in \mathbb{R} \}$ a line pass though the origin
> $L=\{ av+c:a\in \mathbb{R} \}$ is a parallel line shifted by $c$


Whenever we use pictures in $\mathbb{R}^{2}$ or use the somewhat vague language of points and vectors, remember that these are just aids to our understanding, not substitutes for the actual mathematics that we will develop.

How to connect it with addition of vector?
Recall that sum of 2 element of $F^{n}$ obtained by adding corresponding coordinates. 

It is simply a vector add at the end point of another vector. So the new vector connect initial point and endpoint of 2 vector.

It is clear that the additive inverse is the vector with same length but opposite direction.

> [!remark]
> The length of list and the length of vector is different thing.
> The length of vector is the norm of a vector $\lVert v \rVert=\sqrt{ v\cdot v }$
> And the direction is determine by the unit vector $\frac{v}{\lVert v \rVert}$
> A vector is identify by its displacement (ending point - starting point)

Scalar multiplication basically can be view as stretching or shrinking a vector by a number.   

---
## Fields
A fields is a set containing at least 2 distinct element called $0$ and 1, along with operation of addition and multiplication satisfying all properties listed in [[LADR 1A Complex number#^3dd2b8]]

Thus, $\mathbb{R}$ and $\mathbb{C}$ are field as well as rational number. 

---

## Exercise

^a16675

1) Show that $\alpha+\beta=\beta+\alpha$ for all $\alpha,\beta \in \mathbb{C}$ (Commutativity)

Proof:
Suppose $\alpha=a+bi$ and $\beta=c+di$ where $a,b,c,d\in \mathbb{R}$, then
definition of addition of complex number
$$
\begin{align}
\alpha+\beta&= (a+c)+(b+d)i \\
&=(c+a)+(d+b)i \qquad \text{Commutativity of real number}\\
&= \beta+\alpha
\end{align}
$$

2) Show that $(\alpha+\beta)+\lambda=\alpha+(\beta+\lambda)$ for all $\alpha,\beta,\lambda \in \mathbb{C}$ (Associativity for addition)

Let $\alpha,\beta$ defined as in (1), and $\lambda=e+fi$ for $e,f\in \mathbb{R}$. Hence, by definition of addition of complex number we have

View $\alpha+\beta$ as a complex number:
$$
\begin{align}
(\alpha+\beta)+\lambda&= ((a+c)+(b+d)i)+\lambda \\
&= ((a+c)+e)+((b+d)+f)i \\
&=(a+(c+e))+(b+(d+f))i
\end{align}
$$

The last equality hold because of **associativity of addition in $\mathbb{R}$**

View $\beta+\lambda$ as a complex number we have:
$$
\begin{align}
(\alpha+\beta)+\lambda&= \alpha+((c+e)+(d+f)i) \\
&=\alpha+(\beta+\lambda)
\end{align}
$$

3) Show that $(\alpha \beta)\lambda=\alpha(\beta\lambda)$ for all $\alpha,\beta,\lambda \in \mathbb{C}$ (Associativity for multiplication)

Proof:

By definition
$$
\begin{align}
(\alpha \beta)\lambda&= [(ac-bd)+(ad+bc)i] \cdot\lambda \\
&=[(ac-bd)(e)-(ad+bc)(f)]+[(ac-bd)(f)+(ad+bc)(e)] i\\
\end{align}
$$

By By distributivity, commutativity and associativity in $\mathbb{R}$ we have 

$\mathrm{Re}((\alpha \beta)\lambda)$:
$$
\begin{align}
(ac-bd)(e)-(ad+bc)(f)&=ace-bde-adf-bcf  \\
&=(ce-df)(a)-(cf+de)(b)
\end{align}
$$

and
$\mathrm{Im}((\alpha \beta)\lambda)$:

$$
\begin{align}
(ac-bd)(f)+(ad+bc)(e)&= acf-bdf+ade+bce \\
&=(ce-df)(b)+(cf+de)(a)
\end{align}
$$

Compare with $\mathrm{Re}(\alpha(\beta\lambda))$ and $\mathrm{Im}(\alpha(\beta\lambda))$:
$$
\begin{align}
\alpha(\beta\lambda)&=\alpha \cdot[(ce-df)+(cf+de)i] \\
&=[(ce-df)(a)-(cf+de)(b)]+[(ce-df)(b)+(cf+de)(a)]i
\end{align}
$$

Since 
$$
\begin{gathered}
\mathrm{Re}((\alpha \beta)\lambda)= \mathrm{Re}(\alpha(\beta\lambda)) \qquad \mathrm{Im}((\alpha \beta)\lambda)= \mathrm{Im}(\alpha(\beta\lambda)) 
\end{gathered}
$$

Hence, 
$$
(\alpha \beta)\lambda=\alpha(\beta\lambda)
$$
4) Show that $\lambda(\alpha+\beta)=\lambda \alpha+\lambda \beta$ for all $\lambda,\alpha,\beta \in \mathbb{C}$. (Distributivity)

Proof:
By definition
$$
\alpha+\beta=(a+c)+(b+d)i
$$
and
$$
\begin{align}
\lambda(\alpha+\beta)&=[(a+c)(e)-(b+d)(f)]+[(a+c)(f)+(b+d)e]i \\
&=[ae+ce-fb-fd]+[af+cf+be+de]i
\end{align}
$$

Comparing with the real part and imaginary part of $\lambda \alpha+\lambda \beta$:

$$
\begin{align}
\lambda \alpha+\lambda \beta&=[ae-fb+(af+be)i]+[ce-df+(cf+de)i] \\
&=[ae-fb+ce-df]+[af+be+cf+de]i
\end{align}
$$

It is clear that
$$
\lambda(\alpha+\beta)=\lambda \alpha+\lambda \beta
$$

5) Show that for every $\alpha \in \mathbb{C}$, there exists a unique $\beta \in \mathbb{C}$ such that $\alpha+\beta=0$

Proof of existence:
$$
\begin{align}
\alpha= a+bi
\end{align}
$$
For any $a,b\in \mathbb{R}$ there exist $c,d\in \mathbb{R}$ such that $a+c=0$ and $b+d=0$. Hence, let $\beta=c+di$, thus we have
$$
\begin{align}
\alpha+\beta&=(a+c)+(b+d)i \\
&=0+0i \\
&=0
\end{align}
$$

> [!remark]
> $c=-a$ and $d=-b$

Proof of uniqueness:
Suppose there exist another $\beta'\in \mathbb{C}$ such that $\alpha+\beta'=0$. 
Then by (1) and (2)
$$
\begin{align}
\beta&=\beta+(\alpha+\beta') \\
&=(\beta+\alpha)+\beta' \\
&=0+\beta' \\
&=\beta'
\end{align}
$$

6) Show that for every $\alpha \in \mathbb{C}$ with $\alpha \neq 0$, there exists a unique $\beta \in \mathbb{C}$ such that $\alpha \beta=1$.

Proof:
$$
\begin{align}
\alpha= a+bi
\end{align}
$$
. Hence, suppose $\beta=c+di$, then we have

$$
\begin{align}
\alpha \beta&=(ac-bd)+(ad+bc)i \\
1&=(ac-bd)+(ad+bc)i
\end{align}
$$

This implies that
$$
\begin{align}
ac-bd&=1 \tag*{(1)}\\
ad+bc&=0 \tag*{(2)}
\end{align}
$$
Hence,  (1)$\times b$ and (2)$\times a$ we have
$$
\begin{align}
abc-b^{2}d&=b \tag*{(3)}\\
a^{2}d+abc&=0 \tag*{(4)}
\end{align}
$$

Hence (3)-(4), we have
$$
\begin{align}
-b^{2}d-a^{2}d&=b \\
-d(a^{2}+b^{2})&=b \\
d&= -\frac{b}{a^{2}+b^{2}}
\end{align}
$$
(Note that $a^{2}+b^{2} \neq 0$).

Now we multiply (1) with $a$ and (2) with $b$:
$$
\begin{align}
a^{2}c-abd&=a \tag*{(5)}\\
abd+b^{2}c&=0 \tag*{(6)}
\end{align}
$$
Hence, (5)+(6). we have
$$
\begin{align}
a^{2}c+b^{2}c&=a \\
c(a^{2}+b^{2})&=a \\
c&= \frac{a}{a^{2}+b^{2}}
\end{align}
$$

Therefore we just let $\beta= \frac{a}{a^{2}+b^{2}}- \frac{b}{a^{2}+b^{2}}i$ and thus we shown the existence.

Proof of uniqueness:
Suppose there exist other $\beta'\in \mathbb{C}$ such that $\alpha \beta'=1$
$$
\begin{align}
\beta&=\beta(\alpha \beta') \\
&=(\beta \alpha)\beta' \\
&=1\beta' \\
&=\beta'
\end{align}
$$

> [!warning]
> By [[Basic Properties of Numbers#^2c26f2]], we know for any $a,b\in \mathbb{R}$ where $a,b \neq 0$, there exist $a^{-1},b^{-1}\in \mathbb{R}$ such that $aa^{-1}=1$ and $bb^{-1}=1$. We cannot say this because $a+bi \neq 0$ doesn't guaranteed that $a$ and $b$ not equal to 0. (it can be one of them equal to 0)

7) Show that

$$
\frac{-1+\sqrt{ 3 }i}{2}
$$
is a cube root of 1.

$$
\begin{align}
\frac{-1+\sqrt{ 3 }i}{2} \cdot\frac{-1+\sqrt{ 3 }i}{2}&= \frac{1}{4}(1-3-2\sqrt{ 3 }i) \\
&= \frac{1}{4}(-2-2\sqrt{ 3 }i) \\
&= \frac{-1-\sqrt{ 3 }i}{2}
\end{align}
$$
$$
\begin{align}
\frac{-1+\sqrt{ 3 }i}{2} \cdot \frac{-1-\sqrt{ 3 }i}{2}&=\frac{1}{4}(1+3) \\
&= 1
\end{align}
$$

> [!remark]
> Note that $1$ have 3 distinct complex cube root ($1$, $\omega$, $\omega^2$, where $\omega = \frac{-1 + \sqrt{3}i}{2}$). [[LADR 1C Subspaces#^9cbafb]]
> Hence, every complex number have 3 cube root and note that
> 1) $\omega^{3}=1$
> 2) $1+\omega+\omega^{2}=0$
> 3) $\omega^{2}=\frac{1}{\omega}$


8) Find 2 distinct square root of $i$
$$
\pm \sqrt{ i }
$$
Suppose $z=a+bi$ is the square root of $i$, then
$$
\begin{align}
z^{2}&=(a+bi)(a+bi) \\
i&=a^{2}-b^{2}+(2ab)i
\end{align}
$$
Hence $a^{2}-b^{2}=0\implies a=b$ or $a=-b$ and $2ab=1$. 
 
 **Case 1 ($a = -b$):** Substituting $a = -b$ into the second equation gives $-2b^2 = 1$, or $b^2 = -\frac{1}{2}$, which has no solutions for $b \in \mathbb{R}$.

 **Case 2 ($a = b$):** Substituting $a = b$ into the second equation gives:


$$2b^2 = 1$$

$$b^2 = \frac{1}{2}$$

$$b = \pm \frac{1}{\sqrt{2}} = \pm \frac{\sqrt{2}}{2}$$

Since $a = b$, the two pairs $(a, b)$ are $\left(\frac{\sqrt{2}}{2}, \frac{\sqrt{2}}{2}\right)$ and $\left(-\frac{\sqrt{2}}{2}, -\frac{\sqrt{2}}{2}\right)$.

Verify:
$$
\begin{align}
\left( \frac{\sqrt{ 2 }}{2}+ \frac{\sqrt{ 2 }}{2}i \right)^{2}&= \frac{1}{2}-\frac{1}{2}+ \left( \frac{1}{2}+ \frac{1}{2} \right)i \\
&=i
\end{align}
$$
Generalize it to any complex number:
Let $w=x+yi$ $(x,y\in \mathbb{R})$. We need to find $a,b$ such that $(a+bi)^{2}=x+yi$. By expanding , we have
$$
\begin{align}
a^{2}-b^{2}&=x \\
2ab&=y
\end{align}
$$

If $x=0$:
Case 1: $a-b=0$. Then $a=b$. Hence
$$
\begin{align}
2b^{2}&= y \\
b&= \pm\sqrt{ \frac{y}{2} }
\end{align}
$$
This hold when $y\geq 0$. thus, $(a,b)$ are $\pm\left(  \sqrt{ \frac{y}{2} }, \sqrt{ \frac{y}{2} } \right)$ is the solution.

Case 2: $a+b=0$. Then $a=-b$. Hence,
$$
\begin{align}
-2b^{2}&= y \\
b^{2}&=-\frac{y}{2}  \\
b&=\pm \sqrt{ -\frac{y}{2} }
\end{align}
$$
This hold when $y< 0$. Hence $\sqrt{ -\frac{y}{2} }- \sqrt{ -\frac{y}{2} }i$ and $-\sqrt{ -\frac{y}{2} }+ \sqrt{ -\frac{y}{2} }i$ are the solution.


> [!remark]
> $\frac{1}{\sqrt{ 2 }}= \frac{\sqrt{ 2 }}{2}$

If $x \neq 0$:
Square both equation we get
$$
\begin{align}
(a^{2}-b^{2})^{2}&= a^{4}-2a^{2}b^{2}+b^{4}=x^{2}
\end{align}
$$
and
$$
\begin{align}
(2ab)^{2}&=y^{2} \\
4a^{2}b^{2}&=y^{2}
\end{align}
$$

Add together we have
$$
\begin{align}
a^{4}+2a^{2}b^{2}+b^{4}&=x^{2}+y^{2} \\
(a^{2}+b^{2})^{2}&= x^{2}+y^{2} \\
a^{2}+b^{2}&=\sqrt{ x^{2}+y^{2} }
\end{align}
$$


Now add with $a^2 - b^2 = x$, we get
$$
\begin{align}
2a^{2}&= \sqrt{ x^{2}+y^{2} }+x \\
a^{2}&= \frac{\sqrt{ x^{2}+y^{2} }+x}{2}
\end{align}
$$
Subtract $a^{2} - b^{2} = x$ from $a^{2} + b^{2} = \sqrt{x^{2} + y^{2}}$, we get
$$
\begin{align}
b^{2}&= \frac{\sqrt{ x^{2}+y^{2} }-x}{2}
\end{align}
$$

Since $\sqrt{ x^{2}+y^{2} }\geq \lvert x \rvert$ for all $x,y\in \mathbb{R}$, both numerator are guaranteed to be nonnegative so
$$a = \pm\sqrt{\frac{\sqrt{x^2 + y^2} + x}{2}}, \qquad b = \pm\sqrt{\frac{\sqrt{x^2 + y^2} - x}{2}}$$

There are four combination, hence look at the equation $2ab=y$. It follow that

Case 1: $y\geq 0$
$(a,b)$ where $a,b$ have same sign are the solution

Case 2 : $y<0$
$(a,b)$ where $a,b$ have opposite sign are the solution


> [!remark]
> - **Pairing $a^2 - b^2$ with $a^2 + b^2$:** You already have $a^2 - b^2 = x$. If you can also express $a^2 + b^2$ in terms of $x$ and $y$, you can simply add and subtract those two equations to isolate $a^2$ and $b^2$ immediately.
>     
> - **Flipping the cross-term sign:** Look at the middle term in $(a^2 - b^2)^2 = a^4 - 2a^2b^2 + b^4$.

9)
$$
\begin{align}
(4,-3,1,7)+2(x_{1},x_{2},x_{3},x_{4})&=(5,9,-6,8)
\end{align}
$$
By definition of summation of 2 vector:
$$
\begin{gathered}
4+2x_{1}=5\implies x_{1}= \frac{1}{2} \\
-3+2x_{2}=9\implies x_{2}= 6 \\
1+2x_{3}=-6\implies x_{3}= -\frac{7}{2} \\
7+2x_{4}=8\implies x_{4}= \frac{1}{2}
\end{gathered}
$$
10)
Let $\lambda=a+bi$, then we have

First coordinate:
$$
\begin{align}
\lambda(2-3i)&=12-5i \\
2a+3b-(-3a+2b)i&=12-5i
\end{align}
$$

Thus, we have
$$
\begin{align}
2a+3b&=12 \\
-3a+2b&=-5
\end{align}
$$

Solving this we get
$$
\begin{align}
-3\left( \frac{12-3b}{2} \right)+2b&=-5 \\
-18+ \frac{9}{2}b+2b&=-5 \\
b&=2
\end{align}
$$
while $a= 3$.

Second coordinate:
$$
\begin{align}
\lambda(5+4i)&= 7+22i \\
(a+bi)(5+4i)&=7+22i \\
5a-4b+(4a+5b)i&=7+22i
\end{align}
$$
Hence,
$$
\begin{align}
5a-4b&=7 \\
4a+5b&=22
\end{align}
$$

we have $a=3$ and $b=2$

Verify for third coordinate:
$$
\begin{align}
(3+2i)(-6+7i)&= -18-14+(21-12)i \\
&=-32+9i \\
&  \neq -32-91
\end{align}
$$

Hence, it follow that there is no $\lambda=a+bi\in \mathbb{C}$ that the equation holds.


11-15 ask us to show that the space $\mathbb{F}^{n}$ is a vector space.
