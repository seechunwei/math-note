## Standard Problems

1) Find the first-order partial derivatives $\frac { \partial f } { \partial x }$ and $\frac { \partial f } { \partial y }$ for each of the following functions: 

(a) $f ( x , y ) = 3 x ^ { 4 } y ^ { 2 } - 5 x ^ { 3 } e ^ { y }$ 

$$
\begin{align}
\frac{ \partial f }{ \partial x } &= 12x^{3}y^{2}-15x^{2}e^{y}
\end{align}
$$
and
$$
\begin{align}
\frac{ \partial f }{ \partial y } &= 2y 3x^{4}-5x^{3}e^{y}
\end{align}
$$


(b*) $f ( x , y ) = \ln ( 3 x ^ { 2 } + 4 y ^ { 3 } )$ 

$$
\begin{align}
\frac{ \partial f }{ \partial x } &=  \frac{6x}{3x^{2}+4y^{3}}
\end{align}
$$
and
$$
\begin{align}
\frac{ \partial f }{ \partial y } &= \frac{12y^{2}}{3x^{2}+4y^{3}}
\end{align}
$$

(c*) $f ( x , y ) = e ^ { - x y } \cos ( 2 y )$ 

$$
\begin{align}
\frac{ \partial f }{ \partial x } &= -ye^{-xy}\cos(2y)
\end{align}
$$
and
$$
\begin{align}
\frac{ \partial f }{ \partial y } &= -xe^{-xy}\cos(2y)-2\sin(2y)e^{-xy}
\end{align}
$$
(d) $f (x, y) = \frac {x ^ {2} - y ^ {2}}{x ^ {2} + y ^ {2}}$

$$
\begin{align}
\frac{ \partial f }{ \partial x } &= \frac{2x(x^{2}+y^{2})-2x(x^{2}-y^{2})}{(x^{2}+y^{2})^{2}} \\
&= \frac{2x(2y^{2})}{(x^{2}+y^{2})^{2}} \\
&= \frac{4xy^{2}}{(x^{2}+y^{2})^{2}}
\end{align}
$$
and
$$
\begin{align}
\frac{ \partial f }{ \partial y } &= \frac{-2y(x^{2}+y^{2})-2y(x^{2}-y^{2})}{(x^{2}+y^{2})^{2}} \\
&= \frac{-2y(2x^{2})}{(x^{2}+y^{2})^{2}} \\
&= \frac{-4x^{2}y}{(x^{2}+y^{2})^{2}}
\end{align}
$$

(e*) $f ( x , y ) = { \frac { \sin ( x + y ) } { y \tan x } }$ 

$$
\begin{align}
\frac{ \partial f }{ \partial x } &= \frac{(y\tan x)\cos(x+y)-[\sin(x+y)(y\sec ^{2}x)]}{y^{2}\tan ^{2}x} \\
&= \frac{(\tan x)\cos(x+y)-\sin(x+y)\sec ^{2}x}{y\tan ^{2}x}
\end{align}
$$
and
$$
\begin{align}
\frac{ \partial f }{ \partial y } &= \frac{(y\tan x)\cos(x+y)-\sin(x+y)\tan x}{y^{2}\tan ^{2}x} \\
&= \frac{y\cos(x+y)-\sin(x+y)}{y^{2}\tan x}
\end{align}
$$

(f) $f ( x , y ) = { \sqrt { x ^ { 2 } y + y ^ { 3 } \ln ( x ) } }$ 

$$
\begin{align}
\frac{ \partial f }{ \partial y } &=  \frac{1}{2}(x^{2}+3y^{2}\ln(x))(x^{2}y+y^{3}\ln(x))^{-1/2}
\end{align}
$$
and
$$
\begin{align}
\frac{ \partial f }{ \partial x } &= \frac{1}{2}\left( 2yx+\frac{y^{3}}{x} \right)(x^{2}y+y^{3}\ln(x))^{-1/2}
\end{align}
$$

(g*) $f ( x , y ) = x ^ { 3 } \cdot e ^ { 2 y } \cdot \sin ( x y )$ 

$$
\begin{align}
\frac{ \partial f }{ \partial x } &= 3x^{2}e^{2y}\sin(xy)+ y\cos(xy)x^{3}e^{2y} \\
&= e^{2y}x^{2}(3\sin(xy)+yx\cos(xy))
\end{align}
$$
and
$$
\begin{align}
\frac{ \partial f }{ \partial y } &= 2x^{3}e^{2y}\sin(xy)+x\cos(xy)x^{3}e^{2y} \\
&=x^{3}e^{2y}(2\sin(xy)+x\cos(xy))
\end{align}
$$

(h) $f ( x , y ) = x ^ { y }$ (Hint: Rewrite using natural logarithms) 

Let $z=x^{y}$. Then,
$$
\begin{align}
\ln z&=y\ln x \\
\frac{ \partial  }{ \partial x } (\ln z)&= \frac{y}{x} \\
 \frac{1}{z}\left( \frac{ \partial z }{ \partial x }  \right)&= \frac{y}{x} \\
 \frac{ \partial z }{ \partial x } &= \frac{y}{x}z \\
 &= \frac{y\cdot x^{y}}{x} \\
 f_{x}(x,y)&=yx^{y-1}
\end{align}
$$
and
$$
\begin{align}
\ln z&=y\ln x \\
\frac{1}{z}\left( \frac{ \partial z }{ \partial y }  \right)&= \ln x \\
\frac{ \partial z }{ \partial y } &= z\ln x \\
f_{y}(x,y)&= x^{y}\ln x
\end{align}
$$

2) The wind-chill index W measures the perceived air temperature $\left( \mathrm { i n } \ ^ { \circ } \mathrm { C } \right)$ as a function of the actual air temperature $T ~ ( \mathrm { i n } ~ ^ { \circ } \mathrm { C } )$ and the wind speed v (in km/h): 

$$
W (T, v) = 1 3 + 0. 6 T - 1 1 v ^ {0. 1 6} + 0. 4 T v ^ {0. 1 6}
$$

Calculate the partial derivative $W _ { v }$ for $T = - 1 0 ^ { \circ } \mathrm { C }$ and $v = 3 2 ~ \mathrm { k m / h }$ , and interpret its meaning. 

$$
W_{v}= -\frac{44}{25}v^{-0.84}+0.064Tv^{-0.84}
$$
When $T=-10^\circ C$ and $v=32\text{ km/h}$
$$
W_{v}=-0.1306
$$

When the air temperature held fixed at $T=-10^\circ C$, the wind-chill index $W$ drop at a rate of approximately 0.1306 per 1km/h change in wind speed when the speed is $v=32$ km/h.

3) Find the indicated partial derivative if z is defined implicitly as a function of x and y by the equation: 

a)Find $\frac {\partial z}{\partial x} \text { for } x ^ {2} y + y ^ {2} z + z ^ {2} x = 5$

$$
\begin{align}
\frac{ \partial  }{ \partial x } (x^{2}y+y^{2}z+z^{2}x)&= 0 \\
2xy+ y^{2}\left( \frac{ \partial z }{ \partial x }  \right)+ 2xz \left( \frac{ \partial z }{ \partial x }  \right)&=0 \\
(y^{2}+2xz)\left( \frac{ \partial z }{ \partial x }  \right)&=-2xy \\
\frac{ \partial z }{ \partial x } &= -\frac{2xy}{y^{2}+2xz}
\end{align}
$$

b*) Find $\frac {\partial z}{\partial y} \text { for } \sin (x y z) = x + 2 y + 3 z$

$$
\begin{align}
\cos(xyz)\left( xz+xy \frac{ \partial z }{ \partial y }  \right)&= 2+3 \frac{ \partial z }{ \partial y }  \\
\left( \frac{ \partial z }{ \partial y }  \right)(xy\cos(xyz)-3)&=2-xz\cos(xyz) \\
\frac{ \partial z }{ \partial y }  &= \frac{2-xz\cos(xyz)}{xy\cos(xyz)-3}
\end{align}
$$


4) Verify that the function $u ( x , t ) = \ln ( x - c t )$ satisfies the wave equation ${ \frac { \partial ^ { 2 } u } { \partial t ^ { 2 } } } = c ^ { 2 } { \frac { \partial ^ { 2 } u } { \partial x ^ { 2 } } }$ 

$$
\begin{align}
\frac{ \partial u }{ \partial t } &= \frac{-c}{x-ct} \\
\frac{ \partial^{2} u }{ \partial t^{2} }&= \frac{-c^{2}}{(x-ct)^{2}} 
\end{align}
$$
and
$$
\begin{align}
\frac{ \partial u }{ \partial x } &= \frac{1}{x-ct} \\
\frac{ \partial^{2}u }{ \partial x^{2} }&= \frac{-1}{(x-ct)^{2}} 
\end{align}
$$
Note that
$$
{ \frac { \partial ^ { 2 } u } { \partial t ^ { 2 } } } = c ^ { 2 } { \frac { \partial ^ { 2 } u } { \partial x ^ { 2 } } }
$$


5) (a) Find the equation of the tangent plane to the graph of $f ( x , y ) = \ln ( 2 x - y )$ at the point $( 1 , 1 , 0 )$ 

At point $(1,1,0)$:
$$
\begin{align}
f_{x}(x,y)&= \frac{2}{2x-y} \\
f_{x}(1,1)&=  2
\end{align}
$$
and
$$
\begin{align}
f_{y}(x,y)&= -\frac{1}{2x-y} \\
f_{y}(1,1)&= -1
\end{align}
$$
Thus, the tangent plane equation is
$$
\begin{align}
z-0&= 2(x-1)-1(y-1)  \\
z&= 2x-2-y+1 \\
&=2x-y-1
\end{align}
$$


(b) Use a linear approximation at (1, 1) to approximate f(1.02, 0.97). 

Let $z=L(x.y)$ such that 
$$
L(x,y)=2x-y-1
$$
is the linear approximation for $f$ at $(1,1,0)$.


$$
\begin{align}
L(1.02,0.97)&=2(1.02)-(0.97)-1 \\
&=0.07
\end{align}
$$

6*) Consider the function $f ( x , y ) = e ^ { x - 2 y }$ 

(a) Find the equation of the tangent plane to the graph of f at the point (2, 1, 1). 

$$
\begin{align}
\frac{ \partial f }{ \partial x } &= e^{x-2y}
\end{align}
$$
which implies
$$
f_{x}(2,1)= 1
$$
and
$$
\frac{ \partial f }{ \partial y }=-2e^{x-2y}
$$
which implies
$$
f_{y}(2,1)=-2
$$
Equation of tangent plane:
$$
\begin{align}
z-1&=f_{x}(2,1)(x-2)+f_{y}(2,1)(y-1) \\
&=(x-2)-2(y-1) 
\end{align}
$$

(b) Use a linear approximation at (2, 1) to approximate f(2.01, 0.98). 

Writing the tangent plane as $z=L(x,y)$, we obtain
$$
L(x,y)= (x-2)-2(y-1)+1
$$
as linear approximation of $f$ at $(x,y)$. Hence,

$$
\begin{align}
L(2.01,0.98)&=0.01-2(-0.02)+1 \\
&= 1.05 
\end{align}
$$

(c) Show that f is differentiable at (2, 1). 

Note that $f_{x}(x,y)$ and $f_{y}(x,y)$ is continuous everywhere, Hence $f$ is differentiable everywhere and this differentiable at $(2,1)$.

(d) Explain why the linear approximation used in part (b) is guaranteed to be a good approximation near (2, 1). 

If $f$ is differentiable, then as $(\Delta x,\Delta y)\to(0,0)$, then the tangent plane can approximate it with less error because $\epsilon_{1}\Delta x\to 0$ and $\epsilon_{2}\Delta y\to 0$.


7) Consider the function: 

$$
f (x, y) = \left\{ \begin{array}{l l} \frac {x y}{x ^ {2} + y ^ {2}} & \text { if } (x, y) \neq (0, 0) \\ 0 & \text { if } (x, y) = (0, 0) \end{array} \right.
$$

(a) Show that $f ( x , y )$ is not continuous at (0, 0). 

Note that along the path $x=0$, 
$$
\begin{align}
\lim_{ (x,y) \to (0,0) }f(x,y)&= \lim_{ y \to 0 } 0=0 
\end{align}
$$
and along the path $x=y$,
$$
\lim_{ (x,y) \to (0,0) }f(x,y)=\lim_{ x \to 0 } \frac{x^{2}}{2x^{2}}= \frac{1}{2} 
$$

Since $f$ approaching to different value along different path, it follow that $\lim_{ (x,y) \to (0,0) }f(x,y)$ does not exist.

(b*) Verify that both partial derivatives $f _ { x } ( 0 , 0 )$ and $f _ { y } ( 0 , 0 )$ exist and evaluate to 0. 

Since $f$ is a piecewise function at $(0,0)$, we cannot use quotient rule to get $f_x(x,y) = \frac{y(y^2 - x^2)}{(x^2 + y^2)^2}$ since it is only valid for $(x,y)\neq 0$.

Hence, we evaluate using definition
$$
\begin{align}
f_{x}(0,0)&= \lim_{ h \to 0 } \frac{f(0+h,0)-f(0,0)}{h} \\
&= \lim_{ h \to 0 }  \frac{0}{h} \\
&= 0
\end{align}
$$
and
$$
\begin{align}
f_{y}(0,0)&=\lim_{ h \to 0 } \frac{f(0,0+h)-f(0,0)}{h} \\
&= \lim_{ h \to 0 } \frac{0}{h} \\
&=0
\end{align}
$$


(c*) Conclude whether f is differentiable at (0, 0). 

By part (a) we know that $f$ is not continuous at $(0,0)$, hence it is not differentiable.


(d*) Explain why $f _ { x }$ and $f _ { y }$ are discontinuous at $( 0 , 0 )$ 

From (b) we only know that $f_{x}(0,0)$ exist and $f_{y}(0,0)$ exist, how about $\lim_{ (x,y) \to (0,0) }f_{x}(x,y)$? From quotient rule we know that
$$
f_x(x,y) = \frac{y(y^2 - x^2)}{(x^2 + y^2)^2}
$$
we can do this because limit doesn't care about the point. (it is not $(0,0)$).

Along the path $y=0$, we have
$$
\begin{align}
\lim_{ (x,y) \to (0,0) } f_{x}(x,y)&= \lim_{ x \to 0 }  \frac{0}{x^{4}} \\
&=0
\end{align}
$$

Along the path $x=0$, we have
$$
\begin{align}
\lim_{ (x,y) \to (0,0) } f_{x}(x,y)&= \lim_{ y \to 0 } \frac{y^{3}}{y^{4}} \\
&= \lim_{ y \to 0 }  \frac{1}{y} \\
&=\pm\infty
\end{align}
$$
Hence, along this path limit does not exist.

Since $f_{x}$ approach to different value along the different path, hence $\lim_{ (x,y) \to (0,0) }f_{x}(x,y)$ does not exist. Hence, it is not continuous.

Find $f_{y}$:
$$
\begin{align}
f_{y}(x,y)&= \frac{x(x^{2}+y^{2})-2xy^{2}}{(x^{2}+y^{2})^{2}} \\
&= \frac{x(x^{2}-y^{2})}{x(x^{2}+y^{2})}
\end{align}
$$
Note that $f(x,y)=f(y,x)$ is symmetric, hence we have $f_{y}(x,y)=f_{x}(y,x)$ because 

$$
f_{y}(x,y)= \lim_{ h \to 0 }  \frac{f(x,y+h)-f(x,y)}{h}= \lim_{ h \to 0 }  \frac{f(y+h,x)-f(y,x)}{h}=f_{x}(y,x)
$$

> [!remark]
> 1. **The Leibniz operator $\dfrac{\partial}{\partial y}[\,\cdots\,]$ depends on the _variable_:**
>     
>     When you apply $\frac{\partial}{\partial y}$ to an expression, you hold the variable $x$ constant and differentiate with respect to the variable $y$—no matter where $y$ sits.
>     
> 2. **The subscript $f_x$ or $f_y$ depends on the _slot_ (from how $f$ was originally named):**
>     
>     When a function $f$ is introduced as $f(x,y) = \dots$, the textbook binds the label "$x$" to **slot 1** and "$y$" to **slot 2** once and for all. So $f_x$ becomes the permanent name of the new function "derivative of $f$ in slot 1," just like $g$ is the name of a function. Once $f_x$ is defined as a function, writing $f_x(y,x)$ simply plugs $y$ into slot 1 and $x$ into slot 2 of that function $f_x$—just like writing $g(y,x)$.
>     
> 
> This is why many analysis textbooks (like Spivak) refuse to write $f_x$ and write **$D_1 f$** and **$D_2 f$** instead—so nobody mistakes the subscript for a variable name!

If $f$ is **symmetric** ($f(y, x) = f(x, y)$), then swapping inputs first does not change the function at all—so taking $\frac{\partial}{\partial y}$ of both sides of $f(x, y) = f(y, x)$ immediately equates $f_y(x, y)$ with $f_x(y, x)$.

Hence, by symmetry, $\lim_{(x,y)\to(0,0)} f_y(x,y)$ also fails to exist, so $f_y$ is discontinuous at $(0,0)$.

(e*) Use a linear approximation at (0, 0) to approximate f(0.01, 0.01). 

$$
\begin{align}
z-0&= 0(x-0)+0(y-0) \\
L(x,y)&=0
\end{align}
$$
Hence, $f(0.01,0.01)\approx L(0.01,0.01)=0$

(f*) The actual value of $f ( 0 . 0 1 , 0 . 0 1 )$ is 0.5. Explain why this linear approximation fails to be a good approximation near (0, 0). 

Because $f$ is not differentiable at $(0,0)$, hence, tangent plane does not approximate the real surface well because $\epsilon_{1},\epsilon_{2}$ does not approach to 0 as $(\Delta x,\Delta y)\to(0,0)$. 

The argument above is just in general, note that

> [!definition]
> 
> $f$ is differentiable if
> $$
> \begin{align}
> \lim_{ (x,y) \to (0,0) } \frac{f(x,y)-L(x,y)}{\sqrt{ x^{2}+y^{2} }}=0
> \end{align}
> $$
> 

^e7e4cb

**Linearization $L(x,y)$:** Here $L(x,y) = f(0,0) + f_x(0,0)x + f_y(0,0)y$ (requiring both $f_x(0,0)$ and $f_y(0,0)$ to exist).

The definition only requires $f_x(0,0)$ and $f_y(0,0)$ to **exist**, not to be continuous. Having _continuous_ partial derivatives is a stronger condition (the Differentiability Theorem) that guarantees differentiability as a shortcut, rather than part of the definition itself.

1. Why the Limit Cannot Equal a Nonzero Constant $c \neq 0$

Suppose the two-variable limit exists and equals some constant $c$:

$$\lim_{(x,y) \to (0,0)} \frac{f(x,y) - \big[f(0,0) + f_x(0,0)x + f_y(0,0)y\big]}{\sqrt{x^2 + y^2}} = c$$

If a two-variable limit equals $c$, then the limit along **every** path approaching $(0,0)$ must also equal $c$. Restrict to the positive $x$-axis by setting **$y = 0$** with **$x > 0$** (so $\sqrt{x^2 + 0^2} = \vert{}x\vert{} = x$):

$$\begin{align} c &= \lim_{x \to 0^+} \frac{f(x,0) - \big[f(0,0) + f_x(0,0)x + f_y(0,0)(0)\big]}{x} \\ &= \lim_{x \to 0^+} \left( \frac{f(x,0) - f(0,0)}{x} - f_x(0,0) \right) \end{align}$$

Because $f_x(0,0)$ is defined as $\lim_{x \to 0} \frac{f(x,0) - f(0,0)}{x}$, the first term approaches $f_x(0,0)$, leaving:

$$c = f_x(0,0) - f_x(0,0) = 0$$

Thus, once $L(x,y)$ uses the true partial derivatives $f_x(0,0)$ and $f_y(0,0)$, the error-to-distance ratio **must** vanish along the coordinate axes—so if the full 2D limit exists at all, it can only be $0$.

8) Consider the function $f ( x , y ) = x ^ { 3 } - 2 x y + y ^ { 2 }$ 

(a) Find the differential dz (in terms of dx and dy) of $f ( x , y )$ at the point (2, 1). 

$$
\begin{align}
dz&= \frac{ \partial z }{ \partial x } dx+ \frac{ \partial z }{ \partial y } dy \\
&= (3x^{2}-2y)dx+(-2x+2y)dy \\
&=10dx-2dy
\end{align}
$$


(b) Use the differential from part (a) to approximate the value of f(2.02, 0.97). 

$dx=2.02-2=0,02$ and $dy=0,97-1=-0.03$. Hence
$$
\begin{align}
dz&=10(0.02)-2(-0.03) \\
&=0.26
\end{align}
$$

Since, $f(2,1)=5$, it follow that
$$
f(2.02,0.97)\approx dz+f(2,1)=5.26 
$$

(c) Explain why this approximation is expected to be a good one. 

Because $\frac{ \partial z }{ \partial x }$ and $\frac{ \partial z }{ \partial y }$ are both continuous everywhere, it follow that $f(x,y)$ is differentiable everywhere.

## Non-standard Problems

9*) Find the higher-order mixed partial derivative $\frac { \partial ^ { 3 } f } { \partial x \partial y \partial z }$ for the function: 

$$
f (x, y, z) = x ^ {4} y ^ {2} z ^ {3} + e ^ {x \sin y} + \ln (y ^ {2} + z ^ {2}) + \arctan \left(\frac {x}{z}\right)
$$

Hint: Use Clairaut’s Theorem to simplify your work. 

Because $f$ has continuous third-order partial derivatives on its domain ($z \neq 0$), you can reorder $\frac{\partial^3}{\partial x \partial y \partial z}$ separately for each term so the "missing-variable" derivative happens first:

$$\frac{\partial}{\partial z}\!\left(e^{x \sin y}\right) = 0, \qquad \frac{\partial}{\partial x}\!\big(\ln(y^2 + z^2)\big) = 0, \qquad \frac{\partial}{\partial y}\!\left(\arctan\!\left(\frac{x}{z}\right)\right) = 0$$

Then , we left with the term $x^{4}y^{2}z^{3}$
$$
\begin{align}
\frac{ \partial f }{ \partial z } &=  \frac{ \partial  }{ \partial x }  (x^{4}y^{2}z^{3}) \\
&= 3x^{4}y^{2}z^{2}  \\
\frac{ \partial^{2} f }{ \partial y\partial z} &= 6x^{4}yz^{2} \\
\frac{\partial^{3}f}{\partial x\partial y\partial z}&=  24x^{3}y
z^{2}\end{align}
$$



----

The two standard formulations in 2D are **algebraically equivalent**:

| **Formulation**                                     | **Formula**                                                                                                                                                                 | **Primary Role**                            |
| --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **Error-to-distance limit**                         | $\lim_{(\Delta x,\Delta y)\to(0,0)} \dfrac{\Delta z - \big[f_x(a,b)\Delta x + f_y(a,b)\Delta y\big]}{\sqrt{(\Delta x)^2 + (\Delta y)^2}} = 0$                               | Testing piecewise functions via path limits |
| **Increment ($\varepsilon_1, \varepsilon_2$) form** | $\Delta z = f_x(a,b)\Delta x + f_y(a,b)\Delta y + \varepsilon_1\Delta x + \varepsilon_2\Delta y$, with $\varepsilon_1,\varepsilon_2 \to 0$ as $(\Delta x,\Delta y)\to(0,0)$ | Theoretical proofs (such as the Chain Rule) |
|                                                     |                                                                                                                                                                             |                                             |