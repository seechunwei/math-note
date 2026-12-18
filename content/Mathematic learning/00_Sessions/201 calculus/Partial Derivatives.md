# Definition of Partial Derivatives
We now ask a different question: 
$$
\text{How fast does a function change?}
$$
For a function of one variable, the derivative tells us how fast the function changes as its input changes.

In many applications, we therefore want to understand the effect of changing one variable at a time.

In general suppose $f$ is a function of 2 variables $x$ and $y$. To study how $f$ changes with respect to $x$, we allow $x$ to vary while keeping $y$ fixed, say $y=b$, where $b$ is a constant.

Then, we are essentially considering a function of a single variable $x$, namely
$$
g(x)=f(x,b)
$$
The partial derivative of $f$ with respect to $x$ at $(a,b)$, denoted by $f_{x}(a,b)$ is defined to be the derivative of $g$ at $a$. Thus,

$$
f_{x}(a,b)=g'(a)\quad \text{where}\quad g(x)=f(x,b)
$$

By the definition of the derivative,
$$
\begin{align}
g'(a)&=\lim_{ h \to 0 }  \frac{g(a+h)-g(a)}{h}
\end{align}
$$

Therefore,
$$
f_{x}(a,b)= \lim_{ h \to 0 }  \frac{f(a+h,b)-f(a,b)}{h}
$$
provided the limit exists.

Similarly,
$$
f_{y}(a,b)=G'(b)\quad \text{where}\quad G(y)=f(a,y)
$$
Therefore,
$$
f_{y}(a,b)= \lim_{ h \to 0 }  \frac{f(a,b+h)-f(a,b)}{h}
$$
provided the limit exists.

At each point $(a,b)$ the partial derivatives $f_{x}(a,b)$ and $f_{y}(a,b)$ when they exist, are real numbers. Thus, we can regard $f_{x}$ and $f_{y}$ as real-valued function of 2 variables.


> [!definition]
> If $f$ is a function of 2 variables, its partial derivatives $f_{x}$ and $f_{y}$ are the functions defined by
> 
> $$
> f_{x}(x,y)=\lim_{ h \to 0 }  \frac{f(x+h,y)-f(x,y)}{h}
> $$
> and
> $$
> f_{y}(x,y)=\lim_{ h \to 0 } \frac{f(x,y+h)-f(x,y)}{h}
> $$
> whenever these limits exists

Thus

> [!tip]
> 
> a) To find $f_{x}$, regard $y$ as a constant and differentiate $f(x,y)$ with respect to $x$.
> b) To find $f_{y}$ regard $x$ as a constant and differentiate $f(x,y)$ with respect to $y$.


---

# Interpretations of Partial Derivatives

Let $z=f(x,y)$
By fixing $y=b$, we actually restricting our attention to the curve formed by intersection of the vertical plane $y=b$ with the surface.

For example. the figures below show the plane $x=1$ intersecting the surface to form a curve and its tangent line.

![[Pasted image 20261207160510.png]]

Thus, the slope of this tangent line is
$$
f_{y}(1,y)= \lim_{ h \to 0 }  \frac{f(1,y+h)-f(1,y)}{h}
$$
As we have seen in MAT101, derivatives can also be interpreted as rates of change, in addition to slopes of tangent lines. This interpretation extends naturally to partial derivatives

# Implicit Differentiation
Find $\frac{ \partial z }{ \partial x }$ if $z$ is defined implicitly as a function of $x$ and $y$ by the equation $x^{3}+y^{3}+z^{3}+6xyz=3y$.

To find $\frac{ \partial z }{ \partial x }$ we differentiate implicitly with respect to $x$, we take $y$ as a constant and $z$ as a function of $x,y$ 
$$
\begin{align}
3x^{2}+0+3z^{2} \frac{ \partial z }{ \partial x } +6y\left( z+ x\frac{ \partial z }{ \partial x }  \right)=0
\end{align}
$$
Solving this we have
$$
\frac{ \partial z }{ \partial x } =- \frac{x^{2}+2yz}{z^{2}+2xy}
$$

> [!remark]
> Partial derivatives can also be defined for functions for 3 or more variables.


# Higher Derivatives 

The partial derivatives $(f_{x})_{x},(f_{x})_{y},(f_{y})_{x},$ and $(f_{y})_{y}$, which are called the second partial derivatives of $f$.

Note that
$$
\begin{gathered}
(f_{x})_{x}= \frac{\partial}{\partial x}\left( \frac{\partial f}{\partial x} \right)= \frac{\partial^{2}f}{\partial x^{2}} \\
(f_{x})_{y}= \frac{\partial}{\partial y}\left( \frac{ \partial f }{ \partial x }  \right)= \frac{\partial^{2}f}{\partial y\partial x} \\
(f_{y})_{x}= \frac{\partial}{\partial x}\left( \frac{ \partial f }{ \partial y }  \right)= \frac{\partial^{2}f}{\partial x\partial y}
\end{gathered}
$$
The notation $f_{xy}$ means we first differentiate with respect to $x$ and then with respect to $y$ whereas it is the opposite for $\frac{\partial^{2}f}{\partial y\partial x}$.


---

# Clairaut's Theorem

> [!theorem] Clairaut's Theorem
> Suppose $f$ is defined on a disk $D$ that contains the point $(a,b)$. If the functions $f_{xy}$ and $f_{yx}$ are both continuous in $D$, then
> $$
> f_{xy}(a,b) = f_{yx}(a,b)
> $$

> [!proof] Proof
> Let $(a,b) \in D$. Choose $h \neq 0$ and $k \neq 0$ sufficiently small so that the rectangle with vertices $(a,b)$, $(a+h,b)$, $(a,b+k)$, and $(a+h,b+k)$ lies entirely inside the open disk $D$. Define the second-order difference
> $$
> \Delta(h,k) = f(a+h, b+k) - f(a+h, b) - f(a, b+k) + f(a,b)
> $$
> **Step 1: Apply the Mean Value Theorem in $x$, then in $y$.**
> Define $g(x) = f(x, b+k) - f(x,b)$ for $x$ between $a$ and $a+h$. Then
> $$
> \Delta(h,k) = g(a+h) - g(a)
> $$
> Because $f_{xy}$ exists on $D$, $f_x$ exists on $D$, so $g$ is differentiable. By the single-variable [[Mean Value Theorem]], there exists $c$ strictly between $a$ and $a+h$ such that
> $$
> \Delta(h,k) = g'(c)h = \big[f_x(c, b+k) - f_x(c,b)\big]h
> $$
> Next, apply the [[Mean Value Theorem]] to the single-variable function $y \mapsto f_x(c,y)$ on the interval between $b$ and $b+k$. Since $f_{xy}$ exists on $D$, there exists $d$ strictly between $b$ and $b+k$ such that
> $$
> f_x(c, b+k) - f_x(c,b) = f_{xy}(c,d)k
> $$
> Substituting this back yields
> $$
> \Delta(h,k) = f_{xy}(c,d)hk
> $$
> **Step 2: Apply the Mean Value Theorem in $y$, then in $x$.**
> Regroup $\Delta(h,k)$ using $H(y) = f(a+h, y) - f(a,y)$ for $y$ between $b$ and $b+k$, so that
> $$
> \Delta(h,k) = H(b+k) - H(b)
> $$
> Applying the [[Mean Value Theorem]] to $H$ produces a number $\tilde{d}$ strictly between $b$ and $b+k$ such that
> $$
> \Delta(h,k) = H'(\tilde{d})k = \big[f_y(a+h, \tilde{d}) - f_y(a, \tilde{d})\big]k
> $$
> Applying the [[Mean Value Theorem]] again to $x \mapsto f_y(x, \tilde{d})$ between $a$ and $a+h$ produces a number $\tilde{c}$ strictly between $a$ and $a+h$ such that
> $$
> \Delta(h,k) = f_{yx}(\tilde{c}, \tilde{d})hk
> $$
> **Step 3: Equate and take the limit.**
> Since $h \neq 0$ and $k \neq 0$, dividing both expressions for $\Delta(h,k)$ by $hk$ gives
> $$
> f_{xy}(c,d) = \frac{\Delta(h,k)}{hk} = f_{yx}(\tilde{c}, \tilde{d})
> $$
> As $(h,k) \to (0,0)$, both $(c,d)$ and $(\tilde{c}, \tilde{d})$ lie inside the shrinking rectangle $[a, a+h] \times [b, b+k]$ and therefore converge to $(a,b)$. Since $f_{xy}$ and $f_{yx}$ are continuous at $(a,b)$,
> $$
> f_{xy}(a,b) = \lim_{(h,k) \to (0,0)} f_{xy}(c,d) = \lim_{(h,k) \to (0,0)} f_{yx}(\tilde{c}, \tilde{d}) = f_{yx}(a,b) \qquad \blacksquare
> $$

> [!remark] Geometric Intuition
> Rewriting $\Delta(h,k)$ relative to the base point $(a,b)$ gives
> $$
> \Delta(h,k) = \underbrace{\big[f(a+h, b+k) - f(a,b)\big]}_{\text{Total diagonal change } \Delta f} - \underbrace{\big[f(a+h, b) - f(a,b)\big]}_{\text{Pure } x\text{-change}} - \underbrace{\big[f(a, b+k) - f(a,b)\big]}_{\text{Pure } y\text{-change}}
> $$
> Stripping away the pure $x$-change and pure $y$-change from the total diagonal change leaves the **twist** (warping) of the surface over the rectangle $[a, a+h] \times [b, b+k]$. Dividing by the rectangle's area $hk$ measures the rate of twist per unit area at $(a,b)$.

## Examples

> [!example] Flat Plane vs. Twisted Saddle Surface
> 1. **Flat plane ($f(x,y) = 2x + 3y$):**
>    $$
>    \begin{aligned}
>    \Delta(h,k) &= \big[2(a+h) + 3(b+k)\big] - \big[2(a+h) + 3b\big] - \big[2a + 3(b+k)\big] + \big[2a + 3b\big] \\
>                &= (2h + 3k) - 2h - 3k = 0
>    \end{aligned}
>    $$
>    Because the $x$-slope stays constant at $2$ as $y$ varies, there is zero twist, matching $f_{xy}(a,b) = f_{yx}(a,b) = 0$.
> 2. **Twisted saddle ($f(x,y) = xy$):**
>    $$
>    \begin{aligned}
>    \Delta(h,k) &= (a+h)(b+k) - (a+h)b - a(b+k) + ab \\
>                &= (ab + ak + bh + hk) - (ab + bh) - (ab + ak) + ab \\
>                &= hk
>    \end{aligned}
>    $$
>    Dividing by $hk$ yields $\frac{\Delta(h,k)}{hk} = 1$, matching $f_{xy}(a,b) = 1 = f_{yx}(a,b)$.

### Four-Corner Bookkeeping Illustration

Consider a function taking the values $10$, $13$, $15$, and $20$ at the four corners of $[a, a+h] \times [b, b+k]$:

| Position | Left ($x = a$) | Right ($x = a+h$) | Change moving right ($+x$) |
| :--- | :---: | :---: | :---: |
| **Top ($y = b+k$)** | $15$ | $20$ | $+5$ |
| **Bottom ($y = b$)** | $10$ | $13$ | $+3$ |
| **Change moving up ($+y$)** | $+5$ | $+7$ | $\Delta(h,k) = +2$ |

- **Change in $x$-step from bottom to top ($f_{xy}$ direction):** $(+5) - (+3) = +2$.
- **Change in $y$-step from left to right ($f_{yx}$ direction):** $(+7) - (+5) = +2$.
---

# Tangent Planes and Linear Approximations

If $f$ is differentiable at $(x_{0},y_{0})$, then the tangent plane gives the best linear approximation to the surface near $P$.

Moreover, if $C$ is any other well-behaved curve that lies on the surface $S$ and passes through $P$, then its tangent line at $P$ also lies in this plane.

![[Pasted image 20261207211051.png]]

A nonzero vector $n$ is called a normal vector to a plane if it is perpendicular to the plane.

Note that a point $P(x_{0},y_{0},z_{0})$ together with a normal vector $n =(a,b,c)$ uniquely determines a plane. This plane has equation
$$
a(x-x_{0})+b(y-y_{0})+c(z-z_{0})=0
$$

Where does this equation come from?
Recall from linear algebra that the dot product of orthogonal vectors is zero.
![[Pasted image 20261207204102.png]]

Note that the vector lies in the plane can be determined by
$$
r-r_{0}=\overrightarrow{P_0 P}=(x-x_{0},y-y_{0},z-z_{0})
$$
Since $n =(a,b,c)$ is normal to the plane,
$$
n\cdot(r-r_{0})=0
$$
Thus,
$$
(a,b,c)\cdot(x-x_{0},y-y_{0},z-z_{0})=0
$$
which give the equation of the plane. Hence, we have
$$
a(x-x_{0})+b(y-y_{0})+c(z-z_{0})=0
$$

Note that $c \neq 0$, because if $c=0$, the normal vector $\neq(a,b,0)$ lies in the $xy$ plane, a horizontal normal forces the plane itself to stand straight up like a vertical wall which is impossible (analogous to single variable, vertical tangent line mean it is not differentiable) 

Hence, we can divide the equation by $C$ and let
$$
A= - \frac{a}{c}\quad \text{and}\quad B= -\frac{b}{c}
$$
we can write the tangent plane equation in the form
$$
z-z_{0}= a(x-x_{0})+b(y-y_{0})
$$

Consider the intersection of the tangent plane with the plane $y=y_{0}$. Setting $y=y_{0}$ in the tangent plane equation gives
$$
z-z_{0}=a(x-x_{0})
$$
The above equation is the tangent line $T_{1}$ at $P$ with slope $a$. Note that $a=f_{x}(x_{0},y_{0})$. Similarly, we get $b=f_{y}(x_{0},y_{0})$

Hence, we have 
A equation of the tangent plane to the surface $z=f(x,y)$ at the point $P(x_{0},y_{0},z_{0})$ is
$$
z-z_{0}=f_{x}(x_{0},y_{0})(x-x_{0})+f_{y}(x_{0},y_{0})(y-y_{0})
$$

---
# Linear approximations

As in single variable calculus, when we zoom in closer, the surface will look like the tangent plane letting
$$
L(x,y)= f_{x}(x_{0},y_{0})(x-x_{0})+f_{y}(x_{0},y_{0})(y-y_{0})
$$
and we know that 
$$
f(x,y)\approx L(x,y)
$$
when $(x,y)$ is near $(x_{0},y_{0})$.

The function $L$ is called the linear approximation or tangent plane approximation of $f$ at $(x_{0},y_{0})$.


> [!question]
> What additional condition do we need for the tangent plane to provide a good linear approximation to f ?

---
# Differentiability

Let $\frac{\Delta y}{\Delta x}$ denote the ratio of change of $y$ and change of $x$ where $y=f(x)$.

If $f$ is differentiable at $a$, then
$$
\frac{\Delta y}{\Delta x}\to f'(a)\quad \text{as }\Delta x\to 0
$$
Letting
$$
\epsilon= \frac{\Delta y}{\Delta x}-f'(a)
$$
we have
$$
\Delta y=f'(a)\Delta x+\epsilon \Delta x,\quad \text{where }\epsilon\to 0\text{ as }\Delta x\to 0
$$

Now consider function of 2 variables, $z=f(x,y)$. then
$$
\Delta z= f(a+\Delta x,b+\Delta y)-f(a,b)
$$

By analogy, we define

> [!definition]
> If $z=f(x,y)$, then $f$ is differentiable at $(a,b)$ if $\Delta z$ can be expressed in the form
> $$
> \Delta z=f_{x}(a,b)\Delta x+f_{y}(a,b)\Delta y+\epsilon_{1}\Delta x+\epsilon_{2}\Delta y
> $$
> where
> $$
> \epsilon_{1}\to 0\quad \text{and}\quad \epsilon_{2}\to 0 \qquad \text{as }(\Delta x,\Delta y)\to(0,0)
> $$

^a1c270

> [!remark]
> If it is differentiable, then as $(\Delta x,\Delta y)\to(0,0)$, then the tangent plane can approximate it with less error because $\epsilon_{1}\Delta x\to 0$ and $\epsilon_{2}\Delta y\to 0$.

Another definition of differentiable: [[201 Problem Set 8#^e7e4cb]]

> [!theorem]
> If f is differentiable at $(a,b)$, then $f$ is continuous at $(a,b)$.

Proof:
Since $f$ is differentiable at $(a,b)$,
$$
\Delta z=f_{x}(a,b)\Delta x+f_{y}(a,b)\Delta y+\epsilon_{1}\Delta x+\epsilon_{2}\Delta y
$$
where 
$$
 \epsilon_{1}\to 0\quad \text{and}\quad \epsilon_{2}\to 0 \qquad \text{as }(\Delta x,\Delta y)\to(0,0)
$$

Therefore, $\Delta z\to 0$ as $(\Delta x,\Delta y)\to (0,0)$. Since $\Delta z=f(a+\Delta x,b+\Delta y)-f(a,b)$, it follow that
$$
f(a+\Delta x,b+\Delta y)\to f(a,b)\quad \text{as }(\Delta x,\Delta y)\to (0,0)
$$
which means that $f$ is continuous at $(a,b)$.$\blacksquare$

> [!remark]
> From the point of single variable function, differentiability mean the existence of tangent line, the difference of continuous and differentiability is just continuous can have vertical tangent line (division by zero) and smooth(locally linear on small steps) but it is not allow in the case of differentiability. 


> [!theorem] Sufficient condition for differentiablity
> If the first partial derivatives $f_{x}$ and $f_{y}$ exist near $(a,b)$ and are continuous at $(a,b)$, then $f$ is differentiable at $(a,b)$

---
#  Total differential:

$$
dz= \frac{ \partial z }{ \partial x } dx+ \frac{ \partial z }{ \partial y } dy
$$
where the partial derivatives are evaluated at $(a,b)$.

When $f$ is differentiable at $(a,b)$, the tangent plane provides a good approximation near $(a,b)$. Thus, for small increments $dx$ and $dy$, $\Delta z \approx dz$.

## Estimating measurement error

If $\lvert \Delta x \rvert<E_{x}$ and $\lvert \Delta y \rvert\leq E_{y}$, the triangle inequality gives the first-order error estimate
$$
\lvert \Delta z \rvert \approx \lvert dz \rvert\leq \lvert f_{x}(a,b) \rvert E_{x}+\lvert f_{y}(a,b) \rvert E_{y}
$$
This is a bound on the linearized error, not necessarily a rigorous bound on the actual error.

