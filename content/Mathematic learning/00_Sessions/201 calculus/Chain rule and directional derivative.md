
# Chain rule

Let say we have a function $f(x,y)$ where $x=x(t)$ and $y=y(t)$.

Hence, $t$ is the independent variable and $x,y$ is intermediate variable while $z=f(x,y)$ is the dependent variable. We say that $f$ is indirectly a function of $t$ denoted as $z=f(x(t),y(t))$.

> [!theorem]
> Suppose that $z=f(x,y)$ is a differentiable function of $x$ and $y$, where $x$ and $y$ are both differentiable functions of $t$. Then $z$ is a differentiable function of $t$ and
> $$
> \begin{align}
> \frac{dz}{dt}= \frac{ \partial z }{ \partial x } \frac{dx}{dt}+ \frac{ \partial z }{ \partial y }  \frac{dy}{dt}
> \end{align}
> $$
> 

> [!remark]
> Think about the definition of differentiability [[Partial Derivatives#^a1c270]], it is the same thing but divide by $\Delta t=dt$.

> [!tip]
> Throughout this section, we will usually use a less cumbersome form of the statement, omitting the point at which differentiability is being considered.

Proof:
By the definition of differentiability,
$$
\Delta z= \frac{ \partial z }{ \partial x } \Delta x+ \frac{ \partial z }{ \partial y } \Delta y+\epsilon_{1}\Delta x+\epsilon_{2}\Delta y
$$
where
$$
\epsilon_{1},\epsilon_{2}\to 0 \quad \text{as}\quad (\Delta x,\Delta y)\to(0,0)
$$
We divide the equation by $\Delta t$, then we get
$$
\frac{\Delta z}{\Delta t}= \frac{ \partial z }{ \partial x } \frac{\Delta x}{\Delta t}+ \frac{ \partial z }{ \partial y } \frac{\Delta y}{\Delta t}+\epsilon_{1} \frac{\Delta x}{\Delta t}+\epsilon_{2} \frac{\Delta y}{\Delta t}
$$

Since $x$ and $y$ are differentiable function of $t$,
$$
\frac{\Delta x}{\Delta t}\to \frac{dx}{dt}, \quad \frac{\Delta y}{\Delta t}\to \frac{dy}{dt}
$$

Since $x$ and $y$ are differentiable, they are continuous. Hence, as $\Delta t\to 0$,
$$
\Delta x,\Delta y\to 0\quad \text{and thus}\quad  \epsilon_{1},\epsilon_{2}\to 0
$$
by the definition of differentiability, hence
$$
\frac{dz}{dt}= \frac{ \partial z }{ \partial x } \frac{dx}{dt}+ \frac{ \partial z }{ \partial y } \frac{dy}{dt}
$$
which gives the desired result. $\blacksquare$

> [!remark]
> The rate of change of z with respect to t depends on how z changes with respect to x and y, as well as on how x and y change with respect to t. The Chain Rule governs how these rates of change are combined.

# The Chain Rule: Two Independent Variables

We now consider the situation where $z=f(x,y)$ but each of $x$ and $y$ is a function of 2 variables $s$ and $t$, that is
$$
x=g(s,t)\quad \text{and}\quad y=h(s,t)
$$
Analogous to the earlier theorem we have
$$
\frac{ \partial z }{ \partial s } =\frac{ \partial z }{ \partial x } \frac{ \partial x }{ \partial s } + \frac{ \partial z }{ \partial y } \frac{ \partial y }{ \partial s } \quad \frac{ \partial z }{ \partial t } =\frac{ \partial z }{ \partial x }  \frac{ \partial x }{ \partial t } +\frac{ \partial z }{ \partial y } \frac{ \partial y }{ \partial t } 
$$

> [!remark]
> This can be generalize to a dependent variable and $n$ intermediate variables $x_{1},x_{2},\dots,x_{n}$ and $m$ independent variables $t_{1},\dots,t_{m}$

# Formula for Implicit Differentiation

Suppose we have a implicit function $z=f(x,y)$ int the form of $F(x,y,z)=0$

To use the Chain Rule, we regard $F$ as a function of the 3 quantities $x,y,z$ which depend on the independent variables $x$ and $y$. 

It find kind of confusing here, let give the 3 input slot of $F$ separate temporary names 

$$
\begin{gathered}
u(x,y)=x \\
v(x,y)=y \\
w(x,y)=f(x,y)
\end{gathered}
$$
> [!remark]
> Note that $f(x,y)=x$ can be view as a 2 variable function $f(x,y)$ 
> 

Note that we replace the $x,y$ with $u,v$, for example
$$
\begin{align}
F(x,y,z)&=x^{2}y+z^{3}-1 \\
F(u,v,w)&=u^{2}v+w^{2}-1
\end{align}
$$
So now we form the composite function $g(x,y)=F(u(x,y),v(x,y),w(x,y))$. Because we assume that $z=f(x,y)$ that satisfies $F(x,y,z)=0$. Then for every $(x,y)\in D$, 
$$
g(x,y)=0
$$
Applying the standard Chain Rule to $g(x, y) = F(u, v, w)$ with respect to $x$ gives:

$$\frac{\partial g}{\partial x} = \frac{\partial F}{\partial u}\frac{\partial u}{\partial x} + \frac{\partial F}{\partial v}\frac{\partial v}{\partial x} + \frac{\partial F}{\partial w}\frac{\partial w}{\partial x}.$$

Since $\frac{ \partial g }{ \partial x }=0$ and replacing back to $x,y$ ,we have
$$
\frac{ \partial F }{ \partial x } \frac{ \partial x }{ \partial x } +\frac{ \partial F }{ \partial y } \frac{ \partial y }{ \partial x } +\frac{ \partial F }{ \partial z } \frac{ \partial z }{ \partial x } =0
$$

However,
$$
\frac{ \partial x }{ \partial x } =1 \quad \text{and}\quad  \frac{ \partial y }{ \partial x } =0
$$

$\frac{ \partial y }{ \partial x }=0$ because $y$ is not in in term of $x$. So this become

$$
\begin{align}
\frac{ \partial F }{ \partial x } + \frac{ \partial F }{ \partial z } \frac{ \partial z }{ \partial x } &=0 
\end{align}
$$
If $\frac{ \partial F }{ \partial z } \neq 0$, we can then solve for $\frac{ \partial z }{ \partial x }$. Similarly, $\frac{ \partial z }{ \partial y }$ can be obtained. Therefore,
$$
\frac{ \partial z }{ \partial x } = -\frac{\frac{ \partial F }{ \partial x } }{\frac{ \partial F }{ \partial z } }=-\frac{F_{x}}{F_{z}}
$$
and
$$
\frac{ \partial z }{ \partial y } = -\frac{\frac{ \partial F }{ \partial y } }{\frac{ \partial F }{ \partial z } }=-\frac{F_{y}}{F_{z}}
$$


> [!question]
> What is the relation with Implicit Function Theorem?

---
# Directional Derivatives 

Directional Derivative is the rate of change of $f(x,y)$ in some direction (imagine a tilted vertical plane and the slop of the intersection curve on the plane) 

## Vector and Unit Vector

Suppose $u=(a,b)$ is a vector in $\mathbb{R}^{2}$. Recall that the length of a vector is $\lVert u \rVert=\sqrt{ u\cdot u }=\sqrt{ a^{2}+b^{2} }$ (According to Pythagorean Theorem [[6.1 Inner Product, Length, and Orthogonality#^f74a57]] )

A unit vector of $u$ is a vector in same direction as $u$ with length $1$ denoted by $v= \frac{u}{\lVert u \rVert}$. Note that in section later the vector we refer is the unit vector.

## Directional Derivative

We know that the partial derivative $f_{x}$ is the derivative of the curve on the plane $y=y_{0}$ while $f_{y}$ is the derivative of the curve on the plane $x=x_{0}$.

Hence, the represent the rates of change of $z$ in $x$ and $y$ direction, which is in the direction of unit vectors $i$ and $j$.

![[Pasted image 20261208222109.png]]

Suppose now we want to fund the rate of change of $z$ at $(x_{0},y_{0})$ in the arbitrary **unit vector** $u=(a,b)$.

To do this we consider the surface $S$ with the equation $z=f(x,y)$ and let $z=f(x,y)$(the graph of $f$) and we let $z_{0}=f(x_{0},y_{0})$.

Then, the point $P(x_{0},y_{0},z_{0})$ lies on $S$. The vertical plane that passes through $P$ in the direction of $u$ intersects $S$ in a curve $C$.

If $Q(x,y,z)$ is another point on $C$, and $P',Q'$ are the projections of $P,Q$ onto the $xy-$plane, then the vector $P'Q'$ is parallel to $u$ 
$$
\begin{align}
P'Q'&=OQ'-OP'  \\
&=(x,y)-(x_{0},y_{0}) \\
&=(x-x_{0},y-y_{0}) \\
&=h(u) \\
&=(ha,hb)
\end{align}
$$

for some scalar $h>0$.

Since $u$ is a unit vector, $h$ is the distance between $P'$ and $Q'$. Then, 
$$
\frac{\Delta z}{h}= \frac{f(x,y)-f(x_{0},y_{0})}{h}= \frac{f(x_{0}+ha,y_{0}+hb)-f(x_{0},y_{0})}{h}
$$

> [!remark]
> The main idea here is we use $h$ to measure the difference on that particular direction, so that we can express $\Delta z$ in term of $x_{0}+ha,y_{0}+hb$ and taking $h\to 0$.
> 

> [!definition]
> The directional derivative of $f$ at $(x_{0},y_{0})$ in the direction of a unit vector $u=(a,b)$ is
> $$
> D_{u}f(x_{0},y_{0})=\lim_{ h \to 0 }  \frac{f(x_{0}+ha,y_{0}+hb)-f(x_{0},y_{0})}{h}
> $$
> if this limit exists

If $u=i=(1,0)$, then
$$
\begin{align}
D_{i}f(x_{0},y_{0})&= \lim_{ h \to 0 } \frac{f(x_{0}+h,y_{0})-f(x_{0},y_{0})}{h} \\
&= f_{x}(x_{0},y_{0})
\end{align}
$$
Because $P'Q'$ is $(h,0)$

If $u=j=(0,1)$, then
$$
\begin{align}
D_{j}f(x_{0},y_{0})&=\lim_{ h \to 0 }  \frac{f(x_{0},y_{0}+h)-f(x_{0},y_{0})}{h} \\
&=f_{y}(x_{0},y_{0})
\end{align}
$$

> [!remark]
> Thus, partial derivative $f_{x}$ and $f_{y}$ are special cases of the directional derivative along the coordinate axes.

> [!theorem]
> If $f$ is a differentiable function of $x$ and $y$, then $f$ has a directional derivative in the direction of any unit vector $u=(a,b)$ and
> $$
> D_{u}f(x,y)=f_{x}(x,y)a+f_{y}(x,y)b
> $$

The main idea is how to connect them together


Proof:
We define a function $g$ of a single variable $h$ by
$$
g(h)= f(x_{0}+ha,y_{0}+hb)
$$
Now $g$ control the distance $h$.Notice that moving along $u$ turns a multivariable function into an ordinary 1D function of $h$. Then by the definition of a derivative, we have
$$
\begin{align}
g'(0)&= \lim_{ h \to 0 }  \frac{g(h)-g(0)}{h} \\
&= \lim_{ h \to 0 }  \frac{f(x_{0}+ha,y_{0}+hb)-f(x_{0},y_{0})}{h}
\end{align}
$$

We we know that $g'(0)=D_{u}f(x_{0},y_{0})$. Thus, we just need to show that $g'(0)=f_{x}(x,y)a+f_{y}(x,y)b$. 

By considering $x(h)=x_{0}+ha$ and $y(h)=y_{0}+hb$. We have $g(h)=f(x(h),y(h))$. Thus, by chain rule

$$
\begin{align}
g'(h)&= \frac{ \partial f }{ \partial x } \frac{dx}{dh}+ \frac{ \partial f }{ \partial y } \frac{dy}{dh} \\
&= f_{x}(x,y)a+f_{y}(x,y)b
\end{align}
$$
Now we want to express the right hand side expression in term of $h$ and set $h=0$ to compare with $g'(0)$. If we put back $h=0$, then $x=x_{0}$ and $y=y_{0}$, so

$$
g'(0)=f_{x}(x_{0},y_{0})a+f_{y}(x_{0},y_{0})b
$$
Hence, we have
$$
D_{u}f(x_{0},y_{0})=f_{x}(x_{0},y_{0})a+f_{y}(x_{0},y_{0})b
$$
Since $(x_{0},y_{0})$ is an arbitrary point in the domain of $f$, this proves the formula for any $(x,y)$.


> [!remark]
> We want to introduce an intermediate variable $x,y$ to be a function of $h$ so that we can use chain rule. (we study the change of $z$ with respect to $x,y$ and the change of $x,y$ with respect to $h$)
> 
> We want to use $x_{0},y_{0}$ instead of $x,y$ to avoid using the same symbol for a arbitrary constant and intermediate variable
> 
> To use chain rule, we need to construct a function $g(h)=f(x(h),y(h))$ and take the derivative with respect to $h$. Note that $g'(0)$ is the original expression
> 
> **Why evaluate at $h = 0$?** Because $h$ measures your _step distance_ away from the anchor point $(x_0, y_0)$. At $h = 0$, you haven't stepped anywhere yet—so $g'(0)$ captures the instantaneous slope right at $(x_0, y_0)$

> [!tip]
> If the unit vector $u$ makes an angle with positive x-axis, then $u=(\cos \theta ,\sin \theta)$
> 
> If the angle start from quadrant 1 x-axis, then we no need to care about the minus sign in other quadrant. But if we use reference angle (the nearest distance from x-axis), then we need to consider the sign.

