1) (a) $\operatorname { I f } z = \sin x \cos y$ , where $x = s t ^ { 2 }$ and $y = s ^ { 2 } t$ , find $\frac { \partial z } { \partial t }$ 

Let $u(s,t) = \sin(s t^{2})$ and $v(s,t) = \cos(s^{2} t)$. Then $z = f(u(s,t),v(s,t))$ where $f(u,v) = u v$.

By using Chain rule , we have
$$
\begin{align}
\frac{ \partial z }{ \partial t } &=\frac{ \partial z }{ \partial u } \frac{\partial u}{\partial t}+ \frac{ \partial z }{ \partial v } \frac{\partial v}{\partial t} \\
&=v\left(2 s t \cos (s t^{2})\right)+u\left(-s^{2} \sin (s^{2} t)\right) \\
&=2 s t \cos (s t^{2}) \cos (s^{2} t)-s^{2} \sin (s t^{2}) \sin (s^{2} t)
\end{align}
$$

> [!remark]
> If your intermediates are $x=s t^{2}$, $y=s^{2} t$, then the outer function is $f(x,y)=\sin x\cos y$. If your intermediates are $u=\sin(s t^{2})$, $v=\cos(s^{2} t)$, then the outer function is $f(u,v)=uv$

(b*) If $z = x ^ { 2 }$ sin y, where $x = t ^ { 3 }$ and $y = e ^ { t }$ , find $\frac { d z } { d t }$ . 

Let $u(t)=t^{3}$ and $v(t)=\sin e^{t}$. Then, $z=f(u(t),v(t))$ where $z=uv$. Then, by Chain rule,

$$
\begin{align}
\frac{\partial z}{\partial t} &=\frac{ \partial z }{ \partial u }  \frac{du}{dt}+ \frac{ \partial z }{ \partial v } \frac{dv}{dt} \\
&= v (3t^{2})+u(e^{t}\cos e^{t}) \\
&= 3t^{2}\sin e^{t}+ t^{3}e^{t}\cos e^{t}
\end{align}
$$


(c) If $w = x ^ { 2 } y + y z ^ { 3 }$ , where $x = s t , y = s e ^ { t }$ , and $z = t ^ { 2 }$ , find $\frac { \partial w } { \partial s }$ 

Let $w=f(x,y,z)=x^{2} y+yz ^{3}$. Note that since $z(t)=t^{2}$, it follow that $\frac{ \partial z }{ \partial s }=0$ by treating $t$ as constant. Hence,


$$
\begin{align}
\frac{ \partial w }{ \partial s } &= \frac{ \partial w }{ \partial x }  \frac{ \partial x }{ \partial s } + \frac{ \partial w }{ \partial y } \frac{ \partial y }{ \partial s }+ \frac{ \partial w }{ \partial z } \frac{ \partial z }{ \partial s }   \\
&=(2xy)(t)+(x^{2}+z^{3})(e^{t}) +(3yz^{2})(0) \\
&=2xyt+ (x^{2}+z^{3})(e^{t})
\end{align}
$$


2*) If $g ( s , t ) = f ( s ^ { 2 } - t ^ { 2 } , s t )$ and $f$ is differentiable, show that 

$$
s \frac {\partial g}{\partial s} + t \frac {\partial g}{\partial t} = (2 s ^ {2} - 2 t ^ {2}) \frac {\partial f}{\partial x} + 2 s t \frac {\partial f}{\partial y}.
$$

Let $x(s,t)=s^{2}-t^{2}$ and $y(s,t)=st$. Then, $f(s^{2}-t^{2},st)=f(x,y)$. 

Then,
$$
\begin{align}
\frac{ \partial g }{ \partial s } &=\frac{ \partial f }{ \partial x } \frac{ \partial x }{ \partial s } +\frac{ \partial f }{ \partial y } \frac{ \partial y }{ \partial s }  \\
&=\frac{ \partial f }{ \partial x } (2s)+ \frac{ \partial f }{ \partial y } (t) \\
s\frac{ \partial g }{ \partial s } &= \frac{ \partial f }{ \partial x } (2s^{2})+\frac{ \partial f }{ \partial y } (ts)
\end{align}
$$
and
$$
\begin{align}
\frac{ \partial g }{ \partial t } &= \frac{ \partial f }{ \partial x } \frac{ \partial x }{ \partial t } +\frac{ \partial f }{ \partial y } \frac{ \partial y }{ \partial t }  \\
&=\frac{ \partial f }{ \partial x } (-2t)+ \frac{ \partial f }{ \partial y } (s) \\
t\frac{ \partial g }{ \partial t } &= \frac{ \partial f }{ \partial x } (-2t^{2})+ \frac{ \partial f }{ \partial y } (st)
\end{align}
$$
Hence,
$$
s \frac {\partial g}{\partial s} + t \frac {\partial g}{\partial t} = (2 s ^ {2} - 2 t ^ {2}) \frac {\partial f}{\partial x} + 2 s t \frac {\partial f}{\partial y}
$$

> [!remark]
> Since $f$ is differentiable and $x,y$ have partial derivatives, hence the Multivariable Chain Rule holds 

> [!remark]
> - **Individual partials ($\frac{\partial g}{\partial s}$ or $\frac{\partial g}{\partial t}$):** Move parallel to one coordinate axis at a time—changing $s$ while holding $t$ fixed, or vice versa.
> 
> - **The radial operator ($s\frac{\partial g}{\partial s} + t\frac{\partial g}{\partial t} = \nabla g(s,t) \cdot (s,t)$)**
> Note that it is the directional derivative along the vector $(s,t)$: $D_{(s,t)}g=\nabla g(s,t)\cdot(s,t)$
> 
>  Moves along the position vector $(s,t)$ itself, which means **scaling both $s$ and $t$ together** by the same factor $\lambda$:
> 
> $$(s, t) \longmapsto (\lambda s, \lambda t)$$
> 
> view $\mathbf{r}(\lambda) = (\lambda s_0, \lambda t_0)$ directly as a **parametrization of the radial ray** passing through the origin and a fixed point $(s_0, t_0)$ in the $st$-plane, with $\lambda$ acting as the curve's parameter:
> 
> - At $\lambda = 0$, the curve starts at the origin $(0, 0)$.
>     
> - At $\lambda = 1$, it passes right through $(s_0, t_0)$.
>     
> - Differentiating with respect to $\lambda$ gives the velocity (tangent) vector along that ray:
>     
>     $$\mathbf{r}'(\lambda) = (s_0, t_0)$$
> introducing the ray parameter $\lambda$ turns the whole setup into a **3-layer composition**:
> 
> $$\lambda \xrightarrow{\text{Layer 1}} (s, t) \xrightarrow{\text{Layer 2}} (x, y) \xrightarrow{\text{Layer 3}} f(x, y)$$
> 
> 1. **Layer 1 ($\lambda \to (s, t)$):** Scales the base point $(s_0, t_0)$ radially along a ray:
>     
>     $$(s, t) = (\lambda s_0, \lambda t_0)$$
>     
> 2. **Layer 2 ($(s, t) \to (x, y)$):** Maps $(s, t)$ quadratically into $(x, y) = (s^2 - t^2, st)$, which turns the $\lambda$-scaling into $\lambda^2$-scaling:
>     
>     $$(x, y) = (\lambda^2 x_0, \lambda^2 y_0)$$
>     
> 1. **Layer 3 ($(x, y) \to \mathbb{R}$):** Evaluates the scalar function $f(x, y)$.

3) The radius of a right circular cone is increasing at a rate of 1.2 cm/s while its height is decreasing at a rate of $0 . 5 ~ \mathrm { c m / s }$ . At what rate is the volume of the cone changing when the radius is 10 cm and the height is 15 cm? 

Given $\frac{dr}{dt}=1.2$ while $\frac{dh}{dt}=-0.5$. The volume of the cone is given by the formula
$$
V= \frac{1}{3}\pi r^{2} h
$$

$$
\begin{align}
\frac{ d V }{d t } &= \frac{ \partial V }{ \partial r } \cdot \frac{dr}{dt}+ \frac{ \partial V }{ \partial h } \cdot \frac{dh}{dt} \\
&= \frac{2}{3}\pi rh(1.2)+ \frac{1}{3}\pi r^{2}(-0.5) \\
&= \frac{1}{3}\pi r(2.4h-0.5r)
\end{align}
$$

When $r=10$ and $h=15$:
$$
\begin{align}
\frac{ \partial V }{ \partial t } &= \frac{1}{3}\pi (10) (31) \\
&=324.63
\end{align}
$$

4*) If $z = f ( x , y )$ has continuous second-order partial derivatives and $x = r ^ { 2 } - s ^ { 2 }$ and $y = r s$ find $\frac{ \partial^2 z }{ \partial r \partial s }$

Given $f_{x x},f_{yy},f_{xy},f_{yx}$ are continuous, means that all the first partial derivative is differentiable which is $(f_{x},f_{y})$. 

The second-order partials of $z$ with respect to the independent variables $(r, s)$ depend on **both** the second partials of $f$ (with respect to $x, y$) **and** the second partials of $x(r,s) = r^2 - s^2$ and $y(r,s) = rs$ (with respect to $r, s$). Because $x$ and $y$ are polynomials in $r$ and $s$, all of their derivatives with respect to $r$ and $s$ are automatically continuous.

Hence, this provide us sufficient condition to use Chain Rule,

$$
\begin{align}
\frac{ \partial }{ \partial r } \left( \frac{ \partial z }{ \partial s }  \right)&=\frac{\partial}{\partial r}\left( \frac{ \partial z }{ \partial x } (-2s) + \frac{ \partial z }{ \partial y } (r)\right)
\end{align}
$$

First term:
$$
\begin{align}
\frac{\partial}{\partial r}\left( \frac{ \partial z }{ \partial x } (-2s) \right)&=-2s\left( \frac{\partial}{\partial r}\left( \frac{ \partial z }{ \partial x }  \right) \right) \\
&=-2s\left( \frac{\partial }{\partial x}\left( \frac{ \partial z }{ \partial x }  \right)\cdot \frac{ \partial x }{ \partial r } + \frac{\partial}{\partial y}\left( \frac{ \partial z }{ \partial x }  \right)\cdot \frac{ \partial y }{ \partial r }  \right) \\
&=-2s\left( \frac{ \partial^2 z }{ \partial x ^{2} } (2r)+ \frac{ \partial^2 z }{ \partial y \partial x } (s) \right) \\
&= -4s r \left( \frac{ \partial^2 z }{ \partial x ^{2} }  \right)-2s^{2} \frac{ \partial^2 z }{ \partial y \partial x }  
\end{align}
$$

We evaluate second term using product rule:
$$
\begin{align}
\frac{\partial}{\partial r}\left( \frac{ \partial z }{ \partial y }r  \right)&=r\left( \frac{\partial}{\partial x}\left( \frac{ \partial z }{ \partial y }  \right)\cdot \frac{dx}{dr} +\frac{\partial}{\partial y}\left( \frac{ \partial z }{ \partial y }  \right)\cdot \frac{dy}{dr} \right)+ \frac{ \partial z }{ \partial y }  \\
&=r\left(  \frac{ \partial^2 z }{ \partial x \partial y } (2r)+ \frac{ \partial^2 z }{ \partial y ^{2} } (s) \right)+ \frac{ \partial z }{ \partial y }  \\
&=2r^{2}  \frac{ \partial^2 z }{ \partial x \partial y }+ rs\frac{ \partial^2 z }{ \partial y ^{2} }+ \frac{ \partial z }{ \partial y } 
\end{align}
$$

Since $z = f ( x , y )$ has continuous second-order partial derivatives which implies that $\frac{ \partial^2 z }{ \partial x \partial y }$ and $\frac{ \partial^2 z }{ \partial y \partial x }$ are continuous. By Clairaut's Theorem, $\frac{ \partial^2 z }{ \partial x \partial y }=\frac{ \partial^2 z }{ \partial y \partial x }$.Add together we have

$$
\begin{align}
\frac{ \partial }{ \partial r } \left( \frac{ \partial z }{ \partial s }  \right)&=(2r^{2}-2s^{2}) \frac{ \partial^2 z }{ \partial r \partial s } +rs \frac{\partial^{2}z}{\partial y^{2}}+ \frac{ \partial z }{ \partial y } -4rs \frac{\partial^{2}z}{\partial x^{2}}
\end{align}
$$




5) Use the implicit differentiation formulas ${ \frac { \partial z } { \partial x } } = - { \frac { F _ { x } } { F _ { z } } }$ and ${ \frac { \partial z } { \partial y } } = - { \frac { F _ { y } } { F _ { z } } }$ to find $\frac { \partial z } { \partial x }$ and $\frac { \partial z } { \partial y }$ if: 

(a) $x ^ { 3 } + y ^ { 3 } + z ^ { 3 } + 6 x y z = 1$ 

Let $F=x^{3}+y^{3}+z^{3}+6xyz-1$. Then, $F_{x}=3x^{2}+6yz$ , $F_{y}=3y^{2}+6xz$ and $F_{z}=3z^{2}+6xy$. Hence

$$
\begin{align}
\frac{ \partial z }{ \partial x } &= - \frac{F_{x}}{F_{z}} \\
&=- \frac{3x^{2}+6yz}{3z^{2}+6xy} \\
&= -\frac{x^{2}+2yz}{z^{2}+2xy}
\end{align}
$$
and
$$
\begin{align}
\frac{ \partial z }{ \partial y } &=- \frac{F_{y}}{F_{z}} \\
&=- \frac{3y^{2}+6xz}{3z^{2}+6xy} \\
&=- \frac{y^{2}+2xz}{z^{2}+2xy}
\end{align}
$$


(b*) $e ^ { z } = x y z$ 



6*) If z is defined implicitly as a function of x and y by the equation sin $( x + y ) + \sin ( y + z ) +$ $\sin ( x + z ) = 0$ , find $\frac { \hat { \partial } z } { \partial x }$ and evaluate it at the point $( \pi , \pi , \pi )$ 

Let $F=( x + y ) + \sin ( y + z ) +\sin(x+z)$
Find $F_{x}$:
$$
\begin{align}
F_{x}&= \cos(x+y)+\cos(x+z)
\end{align}
$$
Find $F_{y}$:
$$
\begin{align}
F_{z}= \cos(y+z)+\cos(x+z)
\end{align}
$$
Using the implicit differentiation formula, we have
$$
\frac{ \partial z }{ \partial x } =- \frac{F_{x}}{F_{z}}= -\frac{\cos(x+y)+\cos(x+z)}{\cos(y+z)+\cos(x+z)}
$$
When $(x,y,z)=(\pi,\pi,\pi)$, we have
$$
\frac{ \partial z }{ \partial x } =-1
$$



7) Let $f ( x , y ) = x e ^ { x y }$ 

(a) Let $\widetilde { \mathbf { u } } = \langle a , b \rangle$ be a unit vector. Find an expression for the directional derivative $D _ { \widetilde { \mathbf { u } } } f ( 1 , 0 )$ in terms of a and b. 


(b) Find the directional derivative of f at (1, 0) in the direction of the vector $\widetilde { \mathbf { v } } = \langle 3 , 4 \rangle$ 

(c) Find the directional derivative of f at $( 1 , 0 )$ in the direction of the unit vector given by the angle $\theta = \pi / 3$ 

8*) Let $f ( x , y ) = 3 x ^ { 2 } - 4 x y$ 

(a) Find the gradient vector of f at the point (2, 1). 

(b) (Easy) According to the directional derivative formula, if $\widetilde { \mathbf { u } } = \langle a , b \rangle$ is a unit vector, then: 

$$
D _ {\widetilde {\mathbf {u}}} f (2, 1) = f _ {x} (2, 1) a + f _ {y} (2, 1) b.
$$

How does $D _ { \widetilde { \mathbf { u } } } f ( 2 , 1 )$ relate to the gradient vector found in part $\mathrm { ( a ) ? }$ 

(c) Find the maximum value of the directional derivative of f at the point (2, 1) and specify the unit vector in which this maximum occurs. 

9*) Suppose that the electric potential at a point $( x , y , z )$ in space is given by 

$$
V (x, y, z) = x y z,
$$

where V is measured in volts and $x , y , z { \mathrm { ~ a r e } }$ in meters. In which direction does the electric potential increase fastest at the point (1, 2, 3)? What is the maximum rate of increase at this point? 

10) Find the equations of the tangent plane and normal line to the surface $z = x ^ { 2 } + 2 y ^ { 2 }$ at the point (1, 1, 3). 

11) Find the point(s) on the ellipsoid $x ^ { 2 } + 2 y ^ { 2 } + 3 z ^ { 2 } = 1 4$ where the tangent plane is parallel to the plane $3 x - 2 y + 3 z = 0$ 

Hint: For any plane written in standard form $A x + B y + C z = D$ , a normal vector to the plane is given by the coeficients: $\langle A , B , C \rangle$ 

## Non-standard Problems

12) If $u = f ( x , y )$ , where $x = e ^ { s }$ cos t and $y = e ^ { s }$ sin t, show that<sup>1</sup> 

$$
\left(\frac {\partial u}{\partial s}\right) ^ {2} + \left(\frac {\partial u}{\partial t}\right) ^ {2} = e ^ {2 s} \left[ \left(\frac {\partial u}{\partial x}\right) ^ {2} + \left(\frac {\partial u}{\partial y}\right) ^ {2} \right].
$$

13) Let $f ( x , y ) = x ^ { 2 } - y ^ { 2 }$ . Find all unit vectors u at the point (2, 1) such that the directional derivative $D _ { \widetilde { \mathbf { u } } } f ( 2 , 1 ) = 0$ 

(Food for Thought) In the case of a function of two variables, the gradient vector at a point is perpendicular to the tangent line of the level curve at that point. Since $\nabla f ( 2 , 1 ) = \left. 4 , - 2 \right.$ the unit vectors u˜︁ you obtained point in the exact direction of the tangent line to the level curve at (2, 1). Hence, moving in this direction means you are walking along the level curve. This explains why the directional derivative is zero.<sup>2</sup> 