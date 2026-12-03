## Standard Problems

1) Find the domain of each function: 

$$
\mathrm{(a)} f (x, y) = \frac {x + y}{\sqrt {x ^ {2} + y ^ {2} - 4}} \qquad \mathrm{(b)} f (x, y) = \ln (y - 2 x + 4) \qquad (\mathrm{c} ^ {*}) f (x, y) = \frac {\sqrt {y}}{x ^ {2} - y}
$$

a) 
$$
\begin{align}
\sqrt{ x^{2}+y^{2}-4 } & > 0 \\
x^{2}+y^{2}-4&>0 \\
x^{2}+y^{2}&>4
\end{align}
$$

Domain is $\{ (x,y)\in \mathbb{R}^{2}\mid x^{2}+y^{2}>4 \}$

b)
$$
\begin{align}
y-2x+4&>0 \\
y-2x&>-4 \\
y&>2x-4
\end{align}
$$

Domain is $\{ (x,y)\in \mathbb{R}^{2}\mid y>2x-4 \}$

c)
First we know that $y\geq 0$ and
$$
\begin{align}
x^{2}-y &\neq 0 \\
x^{2} &\neq y
\end{align}
$$
Since $x^{2}\geq 0$, hence the domain is $\{ (x,y)\in \mathbb{R}^{2}\mid y\geq 0,x^{2} \neq y \}$. Geometrically this is the first quadrant in cartesian plane except the origin and parabola $y=x^{2}$

2) Describe the shape of the level curves for each function and give the specific level curve that runs through the given point: 

a) $f (x, y) = x ^ {2} + 4 y ^ {2} \text {   at   } (2, 1)$
Let 
$$
\begin{align}
x^{2}+4y^{2} &=c \\
\frac{x^{2}}{c}+ \frac{y^{2}}{\frac{c}{4}}&=1
\end{align}
$$
Since $x^{2}+4y^{2}\geq 0\implies c\geq 0$. Hence, the range is $\{ f(x,y)\in \mathbb{R}\mid f(x,y)\geq 0 \}$
For $c>0$
From [[Parabola, Ellipse and hyperbola]] It is an ellipse center at origin with horizontal major length $2\sqrt{ c }$ and vertical minor length $\frac{\sqrt{ c }}{2}$. 

For $c=0$
The level curve is a single point at the origin.

For $c<0$:
The level set is empty

Substitute $(x,y)=(2,1)$
$$
\begin{align}
f(2,1)&=2^{2}+4(1)^{2} \\
&=8
\end{align}
$$
The specific level curve passing though $(2,1)$ is
$$
\begin{align}
x^{2}+4y^{2}&=8 \\
\frac{x^{2}}{8}+ \frac{y^{2}}{2}&=0
\end{align}
$$
It is an ellipse centered at origin with horizontal vertices at $(\pm 2 \sqrt{ 2 },0)$ and vertical vertices $(0,\pm \sqrt{  2 })$.

b) $f (x, y) = e ^ {- x ^ {2} - y ^ {2}} \text {   at   } (1, 1)$

Let
$$
\begin{align}
e^{-x^{2}-y^{2}}&=c \\
-x^{2}-y^{2}&=\ln c \\
x^{2}+y^{2}&=-\ln c
\end{align}
$$
It is a circle with radius $\sqrt{ -\ln c }$ centered at origin. Note that $-\ln c\geq 0\implies \ln c\leq 0\implies 0<c\leq 1$ . The range is $\{ f(x,y)\in \mathbb{R}\mid 0<f(x,y)\leq 1 \}$.

Substitute $(x,y)=(1,1)$:
$$
\begin{align}
f(1,1)&= e^{-1-1} \\
&=e^{-2}
\end{align}
$$
Hence, the level curve equation is
$$
\begin{align}
x^{2}+y^{2}&= -\ln (e^{-2}) \\
&=2
\end{align}
$$
Hence, the level curve that pass though $(1,1)$ is a circle centered at origin with radius $\sqrt{ 2 }$.

3*) Use the Squeeze Theorem to prove that 

$$
\lim _ {(x, y) \to (0, 0)} \frac {x ^ {3} + y ^ {3}}{x ^ {2} + y ^ {2}} = 0.
$$

We know that $x^{2}+y^{2}\geq 0$.$(x+y)(x^{2}-xy+y^{2})$

$$
\begin{align}
\frac{(x+y)(x^{2}-xy+y^{2})}{x^{2}+y^{2}}
\end{align}
$$
Try use absolute value
$$
\frac{\lvert x+y \rvert \lvert x^{2}-xy+y^{2} \rvert}{x^{2}+y^{2}}
$$

Note that by triangle inequality
$$
\begin{align}
\lvert x^{2}-xy+y^{2} \rvert\leq x^{2}+ \lvert xy\rvert+y^{2}
\end{align}
$$

Note that by the AM-GM inequality
$$
\begin{align}
\frac{x^{2}+y^{2}}{2}\geq \sqrt{ x^{2}y^{2} }=\lvert xy \rvert
\end{align}
$$
Hence,
$$
\begin{align}
x^{2}+\lvert xy \rvert+y^{2}&\leq x^{2}+\frac{1}{2}(x^{2}+y^{2})+y^{2} \\
&\leq \frac{3}{2}(x^{2}+y^{2})
\end{align}
$$
Hence, we have
$$
\begin{align}
\frac{\lvert x+y \rvert \lvert x^{2}-xy+y^{2} \rvert}{x^{2}+y^{2}}&\leq \frac{\lvert x+y \rvert\cdot \frac{3}{2}(x^{2}+y^{2})}{x^{2}+y^{2}} \\
&\leq \frac{3}{2}\lvert x+y \rvert
\end{align}
$$

Proof:
For all $(x,y)\neq (0,0)$:
$$
\begin{align}
\frac{x^{3}+y^{3}}{x^{2}+y^{2}}&\leq  \left\lvert  \frac{x^{3}+y^{3}}{x^{2}+y^{2}}  \right\rvert \\
&\leq \frac{\lvert x+y \rvert\cdot \lvert x^{2}-xy+y^{3} \rvert}{x^{2}+y^{2}} \\
&\leq  \frac{\lvert x+y \rvert\cdot \frac{3}{2}(x^{2}+y^{2})}{x^{2}+y^{2}} \\
&\leq \frac{3}{2}\lvert x+y \rvert
\end{align}
$$
Hence,
$$
-\frac{3}{2}\lvert x+y \rvert\leq \frac{x^{3}+y^{3}}{x^{2}+y^{2}}\leq \frac{3}{2}\lvert x+y \rvert
$$

Note that 
$$
\lim_{(x,y) \to (0,0) } \frac{3}{2}\lvert x+y \rvert=0 \quad \text{and}\quad \lim_{(x,y) \to (0,0) } -\frac{3}{2}\lvert x+y \rvert=0 
$$

By the Squeeze Theorem, it follow that:
$$
\lim_{ (x,y) \to (0,0) } \frac{x^{3}+y^{3}}{x^{2}+y^{2}}=0
$$

4) Determine the limit, if it exists, or show that it does not exist. 
(a) $\operatorname* { l i m } _ { ( x , y ) \to ( 0 , 0 ) } { \frac { ( x - y ) ^ { 2 } } { x ^ { 2 } + y ^ { 2 } } }$ 

Let $y=mx$. Hence, we have
$$
\begin{align}
f(x,mx)&= \frac{(x-mx)^{2}}{x^{2}+(mx)^{2}} \\
&= \frac{x^{2}(1-m)^{2}}{x^{2}(1+m^{2})} \\
&=  \frac{(1-m)^{2}}{1+m^{2}}
\end{align}
$$

Hence, limiting value depends on $m$.

Along the path $y=0$, $m=0$, we have
$$
\begin{align}
\lim_{ x \to 0 } f(x,0)&=  \frac{(1-0)^{2}}{1+0^{2}} \\
&=1
\end{align}
$$
Along the path $y=x$, $m=1$

$$
\lim_{ x \to 0 } f(x,x)= \frac{(1-1)^{2}}{1+1^{2}}=0
$$
Since $f$ approach to different value along 2 different paths, the given limit does not exist.

(b) $\operatorname* { l i m } _ { ( x , y ) \to ( 0 , 0 ) } { \frac { x ^ { 3 } - x y ^ { 2 } } { x + y } }$ 

Let $y=mx$. Hence, we have
$$
\begin{align}
f(x,y)&=\frac{x^{3}-xy^{2}}{x+y} \\
&= \frac{x^{3}-x(mx)^{2}}{x+mx} \\
&= \frac{x^{3}(1-m^{2})}{x(1-m)} \\
&= x^{2}(1+m)
\end{align}
$$
As $x\to 0$, $f(x,mx)\to 0$.

Note that for $x+y \neq 0$:
$$
\begin{align}
f(x,y)&= \frac{x(x^{2}-y^{2})}{x+y} \\
&= x(x-y) \\
&= x^{2}-xy
\end{align}
$$
Hence,  it is clear that
$$
\lim_{ (x,y) \to (0,0) } f(x,y)=0
$$

> [!remark]
> In this question we establish that
> $$
> \lim_{(x,y) \to (0,0) } \frac{x(x^{2}-y^{2})}{x+y}=\lim_{ (x,y) \to (0,0) } (x^{2}-xy)
> $$
> And since $x^{2}-xy$ is a polynomial and thus continuous everywhere on $\mathbb{R}^{2}$.Hence, we use direct substitution to evaluate the limit

(c*) $\operatorname* { l i m } _ { ( x , y ) \to ( 0 , 0 ) } { \frac { x ^ { 3 } + y ^ { 3 } } { x ^ { 3 } - y ^ { 3 } } }$  ^16756c

Let $y=mx$. Hence, we have
$$
\begin{align}
f(x,mx)&= \frac{x^{3}+(mx)^{3}}{x^{3}-(mx)^{3}} \\
&= \frac{x^{3}(1+m^{3})}{x^{3}(1-m^{3})} \\
&= \frac{1+m^{3}}{1-m^{3}}
\end{align}
$$

Note that the function not defined when $y^{3}=x^{3}\implies y=x$. (Hence, when $m=1$, the function is not defined)

Along the path $y=0$ ($m=0$):
$$
\begin{align}
\lim_{ x \to 0 } f(x,0)&= \frac{1+0^{3}}{1-0^{3}} \\
&=1
\end{align}
$$
Along the path $y=2x$ $(m=2)$:
$$
\begin{align}
\lim_{ x \to 0 } f(x,2x)&= \frac{1+2^{3}}{1-2^{3}} \\
&=\frac{9}{-7}
\end{align}
$$
Since the function approach to different value along 2 different path, the limit does not exists.

(d*) $\operatorname* { l i m } _ { ( x , y ) \to ( 0 , 0 ) } { \frac { x ^ { 3 } y } { x ^ { 6 } + 2 y ^ { 2 } } }$ 

Along $y=x^{3}$,
$$
\begin{align}
\lim_{ x \to 0 } f(x,x^{3})&= \lim_{ x \to 0 }  \frac{x^{6}}{3x^{6}} \\
&= \lim_{ x \to 0 }  \frac{1}{3} \\
&= \frac{1}{3}
\end{align}
$$
Along $y=0$,
$$
\begin{align}
\lim_{ x \to 0 } f(x,0)&=0
\end{align}
$$
Since $f$ approaching to the different value along 2 different path, it follow that the limit does not exist.

> [!remark]
> For this kind of question note that numerator is a product and denominator is a sum, hence if we let $x=0$ or $y=0$, the expression will become 0 and thus limit is 0. Hence, if the limit does not exist we need to find a path where we are approaching different value. A direct way is to make numerator and denominator have same degree, (because it is approaching to 0), then the limit is the ratio of their coefficient which is never be 0

> [!remark]
> For numerator $\frac{3}{1}=3$ and for denominator $\frac{6}{2}=3$

(e*) $\operatorname* { l i m } _ { ( x , y ) \to ( 0 , 0 ) } { \frac { 2 x y ^ { 3 } } { x ^ { 2 } + y ^ { 6 } } }$ 

Along the path $y=0$,
$$
\begin{align}
\lim_{ x \to 0 } f(x,0)&= 0
\end{align}
$$

Along the path $x=y^{3}$,
$$
\begin{align}
\lim_{ y \to 0 } f(y^{3},y)&= \lim_{ y \to 0 }  \frac{2y^{6}}{2y^{6}} \\
&=\lim_{ y \to 0 } 1 \\
&=1
\end{align}
$$
Since $f$ approaching to the different value along 2 different path, it follow that the limit does not exist.


(f) $\operatorname* { l i m } _ { ( x , y ) \to ( 0 , 0 ) } { \frac { x ^ { 4 } y ^ { 2 } } { x ^ { 4 } + y ^ { 4 } } }$ 

Along the path $y=mx$,
$$
\begin{align}
\lim_{ x \to 0 } f(x,mx)&= \lim_{ x \to 0 }  \frac{x^{4}(mx)^{2}}{x^{4}+(mx)^{4}} \\
&=\lim_{ x \to 0 }  \frac{m^{2}x^{6}}{x^{4}(1+m^{4})} \\
&= \lim_{ x \to 0 } \frac{m^{2}x^{2}}{1+m^{4}} \\
&=0
\end{align}
$$
Along the path $y=x^{2}$,
$$
\begin{align}
\lim_{ x \to 0 } f(x,x^{2})&= \lim_{ x \to 0 }  \frac{x^{8}}{x^{4}+x^{6}} \\
&=\lim_{ x \to 0 } \frac{x^{4}}{1+x^{2}}  \\
&= 0
\end{align}
$$

The limit might exist.

By AM-GM inequality
$$
\begin{align}
\frac{x^{4}+y^{4}}{2}&\geq \sqrt{ x^{4}y^{4} } \\
&\geq x^{2}y^{2} \\
x^{4}+y^{4}&\geq 2x^{2} y^{2}
\end{align}
$$
Then , for all $(x,y)\neq (0,0)$ it follow that
$$
\begin{align}
0\leq \frac{x^{4}y^{2}}{x^{4}+y^{4}}\leq \frac{x^{4}y^{2}}{2x^{2}y^{2}}= \frac{1}{2}x^{2}
\end{align}
$$
Note that
$$
\lim_{ (x,y) \to (0,0) } 0=0 \quad \text{and}\quad \lim_{ (x,y) \to (0,0) } \frac{1}{2}x^{2}=0 
$$
Hence, by the Squeeze Theorem, it follow that:
$$
\lim_{ (x,y) \to (0,0) }  \frac{x^{4}y^{2}}{x^{4}+y^{4}}=0
$$


> [!remark]
> Compare the total degree of the numerator ($4+2=6$) while the homogeneous degree of the denominator (4). Since $6>4$, the limit exists and equals to 0



> [!remark]
> When you suspect a limit does not exist, testing $y \ = \ m x$ is a useful first step because it checks all non-vertical straight lines at once rather than testing lines one by one. Alternatively, once you spot two paths with diferent limiting values, focusing on just those two paths—instead of testing $y = m x { \mathrm { - o f t e n } }$ keeps the algebra simpler. Your solution can therefore vary depending on the paths you choose and whether you test $y = m x$ . Regardless, what matters is showing that two paths yield unequal limiting values. When applicable, the solution handout presents both approaches side by side so you can compare them and gain useful perspective. 

5) Determine the set of points at which each of the following functions is continuous. (You may use the limit results obtained in Problem $4 . )$ 

a)
$$
f (x, y) = \left\{ \begin{array}{l l} \frac {(x - y) ^ {2}}{x ^ {2} + y ^ {2}} & \text { if } (x, y) \neq (0, 0) \\ 0 & \text { if } (x, y) = (0, 0) \end{array} \right.
$$
For $(x,y)\neq 0$, since $f(x,y)= \frac{(x-y)^{2}}{x^{2}+y^{2}}$ is a rational function, hence it follow that $f$  is continuous at every $(x,y)\neq(0,0)$.

At $(0,0)$, we know that from 4(a), 
$$
\lim_{ (x,y) \to (0,0) } f(x,y)= \lim_{ (x,y) \to 0 }  \frac{(x-y)^{2}}{x^{2}+y^{2}}  
$$
which does not exist. Hence, $f$ is continuous in $\mathbb{R^{2}}\setminus \{ (0,0) \}$ 


b)
$$
f (x, y) = \left\{ \begin{array}{l l} \frac {x ^ {4} y ^ {2}}{x ^ {4} + y ^ {4}} & \text { if } (x, y) \neq (0, 0) \\ 0 & \text { if } (x, y) = (0, 0) \end{array} \right.
$$

Continuous everywhere in $\mathbb{R}^{2}$

## Non-standard Problems

6*) Consider the function defined by 

$$
f (x, y) = \left\{ \begin{array}{l l} 0 & \text { if   } y \leq 0 \text {   or   } y \geq x ^ {4}, \\ 1 & \text { if   } 0 <   y <   x ^ {4}. \end{array} \right.
$$

(a) Show that $\operatorname* { l i m } _ { ( x , y ) \to ( 0 , 0 ) } f ( x , y )$ does not exist. 

Along the path $y=0$,
$$
\lim_{ x \to 0 } f(x,y)= \lim_{ x \to 0 } 0=0 
$$

Along the path $y= \frac{1}{2}x^{4}$ $\left( 0< \frac{1}{2}x^{4}<x^{4} \right)$
$$
\lim_{ (x,y) \to (0,0) } f(x,y)= \lim_{ (x,y) \to (0,0) } 1=1
$$

(b) Similarly, show that in fact $\operatorname* { l i m } _ { ( x , y ) \to ( x _ { 0 } , 0 ) } f ( x , y )$ does not exist for all $x _ { 0 } \in \mathbb { R }$ 

Case 1: $x_{0}=0$
We have shown it part (a)

Case 2: $x_{0} \neq 0$
The same argument in part (a), the limit does not exist

> [!remark]
> The limit value does not depend on $x$