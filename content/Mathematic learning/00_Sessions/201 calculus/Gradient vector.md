
> [!definition]
> For a function $f$ of 2 variables $x$ and $y$, the gradient of $f$ is the vector function $\nabla f$ defined by
> $$
> \nabla f(x,y)=(f_{x}(x,y),f_{y}(x,y))
> $$
> 

$\nabla f(x,y)$ means the gradient vector of the function $f$ evaluate at $(x,y)$. A vector function $\nabla f$ assigns a vector to each point $(x,y)$, rather than a single number.

### Example
If $f(x,y)=\sin x+e^{xy}$, then
$$
\nabla f=(f_{x},f_{y})=(\cos x+ye^{xy},xe^{xy})
$$

and thus $\nabla f(0,1)=(\cos 0+1,0)=(2,0)$.

### Connection to directional derivative
If $u=(a,b)$ is a unit vector, then
$$
\begin{align}
D_{u}f(x,y)&=f_{x}(x,y)a+f_{y}(x,y)b \\
&=(f_{x}(x,y),f_{y}(x,y))\cdot(a,b)
\end{align}
$$
where refer to the dot product.

Thus, the directional derivative can be written simply as
$$
D_{u}f=\nabla f\cdot u
$$

For functions of three variables, directional derivatives are defined in a similar manner.
$$
\begin{align}
D_{u}f(x,y,z)&=\nabla f(x,y,z)\cdot u \\
&=f_{x}(x,y,z)a+f_{y}(x,y,z)b+f_{z}(x,y,z)c
\end{align}
$$

> [!remark]
> In short: in single-variable calculus, the derivative $f'(x)$ is the number you multiply by $\Delta x$ to get linear change ($\Delta y \approx f'(x)\Delta x$). In multivariable calculus, $\nabla f$ is the **vector** you dot with a displacement $\Delta \mathbf{r} = (\Delta x, \Delta y)$ to get linear change:
>
> $$\Delta f \approx \nabla f \cdot \Delta \mathbf{r}$$

---
# Maximizing the Directional Derivative

> [!theorem]
> Suppose $f$ is a differentiable function of 2 variables. The maximum value of the directional derivative $D_{u}f(x_{0},y_{0})$ is $\lVert \nabla f(x_{0},y_{0})  \rVert$, and when $\nabla f(x_{0},y_{0})\neq 0$, it occurs when the unit vector $u$ has the same direction as $\nabla f(x_{0},y_{0})$.

Proof:
For any unit vector $u$, we have
$$
\begin{align}
D_{u}f(x_{0},y_{0})&=\nabla f(x_{0},y_{0})\cdot u \\
&=\lVert \nabla f(x_{0},y_{0}) \rVert \lVert u \rVert\cos \theta 
\end{align}
$$

Since $u$ is a unit vector, it follow that $\lVert u \rVert=1$, hence
$$
\begin{align}
D_{u}f(x_{0},y_{0})&= \lVert \nabla f(x_{0},y_{0}) \rVert \cos \theta
\end{align}
$$

where $\theta$ is the angle between $\nabla f(x_{0},y_{0})$ and $u$ and since $-1\leq \cos \theta\leq 1$. It follow that
$$
D_{u}f(x_{0},y_{0})\leq \lVert \nabla f(x_{0},y_{0}) \rVert
$$
with equality when $\theta=0$, that is when $u$ has the same direction as $\nabla f(x_{0},y_{0})$.

> [!remark]
> Hence, the vector $\nabla f(x_0, y_0)$ is direction that give maximum directional derivative, to normalize it we divide it by its own length:
> 
> $$\mathbf{u} = \frac{\nabla f(x_0, y_0)}{\Vert{}\nabla f(x_0, y_0)\Vert{}}$$
> Hence , $\nabla f(x_{0},y_{0})\neq 0$ 
>
>This is what the second part of the statement said 

> [!remark]
> Note that the maximum directional derivative is depend on the vector, and by vector function, it is different from each point $(x,y)$
> Since the maximum directional derivative at $(x,y)$ equals $\Vert{}\nabla f(x,y)\Vert{}$ and occurs in the direction of $\nabla f(x,y)$, both the **steepest slope** and the **steepest direction** change from point to point across the domain.

# Geometric Interpretation for Gradient Vector

![[Pasted image 20261214220208.png]]

### Gradient Vector is Perpendicular to Level curve

^6c6cb7

![[Pasted image 20261214221525.png]]

Think of standing on a mountain side at point $P(x_0, y_0)$:

1. **Walking along the level curve (blue tangent line):** A level curve $f(x,y) = k$ is a contour line of constant elevation. If you step in the direction of the unit tangent vector $\mathbf{T}$ along that blue line, your height $f$ does not change at all—so the directional derivative is $0$:
$$D_{\mathbf{T}}f(x_0, y_0) = 0$$

2. **Rewriting via the dot product:** Using the gradient formula, that zero rate of change becomes:

$$\nabla f(x_0, y_0) \cdot \mathbf{T} = 0$$

2. **Why they must be perpendicular:** Recall your dot product projection formula:

$$\nabla f(x_0, y_0) \cdot \mathbf{T} = \Vert{}\nabla f(x_0, y_0)\Vert{} \Vert{}\mathbf{T}\Vert{} \cos\theta$$

Assuming $\nabla f(x_0, y_0) \neq \mathbf{0}$ and $\Vert{}\mathbf{T}\Vert{} = 1$, the only way their product equals $0$ is if $\cos\theta = 0$, which forces $\theta = 90^\circ$.

> [!theorem]
> If $S$ is a surface defined by $z=f(x,y)$ with $f$ differentiable, and $C$ is any well-behaved curve on $S$ that passes though $P$, then the tangent line to $C$ at $P$ lies in the tangent plane at $P$

Now we will show this using the gradient vector.

## Parametrized Space curve

To **parameterize** a curve means to express all of its coordinates $(x, y, z)$ as functions of a single independent input variable—usually $t$, which you can think of as **time**.

Instead of describing the curve statically as an equation linking $x$, $y$, and $z$ together, you turn the curve into the **path traced by a moving particle**:

- At time $t$, the particle's position is $\mathbf{r}(t) = \bigl(x(t),\, y(t),\, z(t)\bigr)$.
    
- As $t$ varies over an interval, the tip of the position vector $\mathbf{r}(t)$ sweeps out the curve $C$ in 3D space.
    

### Concrete Example

Suppose our surface is the paraboloid $z = x^2 + y^2$, and we take the circular curve $C$ at height $z = 4$ (so $x^2 + y^2 = 4$).

- **Unparameterized (static equation):** $x^2 + y^2 = 4, \; z = 4$
- **Parameterized (motion over time $t$):**

$$\mathbf{r}(t) = \bigl(2\cos t,\; 2\sin t,\; 4\bigr), \quad 0 \le t \le 2\pi$$
### Why We Do This in the Proof

A 3D curve $C$ cannot be written as a single ordinary function $y = g(x)$ in general (for instance, a circle fails the vertical line test, and a 3D curve has three coordinates).

By parameterizing $C$ with $\mathbf{r}(t) = (x(t), y(t), z(t))$, every coordinate becomes a **single-variable function of $t$**. That lets you:

1. Differentiate with respect to $t$ using the single-variable Chain Rule.

### Why can a curve on $S$ be written as $\mathbf{r}(t) = (x(t), y(t), z(t))$?

Think of projecting the 3D curve $C$ straight down onto the flat $xy$-plane:

- Its shadow in the $xy$-plane is a 2D curve, which can be traced by a parameter $t$ as $\bigl(x(t), y(t)\bigr)$.
    
- Because $C$ is constrained to lie _on_ the surface $z = f(x, y)$, its height $z$ at time $t$ isn't free—it is automatically forced to be $z(t) = f\bigl(x(t), y(t)\bigr)$.
    

So any curve $C$ on $S$ is completely determined by specifying its horizontal path $(x(t), y(t))$ and lifting it onto the surface via $z(t) = f(x(t), y(t))$.

----
### Proof of the theorem:

Suppose $S$ is a surface with equation $F(x,y,z)=k$, that is, it is a level surface of a function $F$ of 3 variables, with **$F$ differentiable**, and let $P(x_{0},y_{0},z_{0})$ be a point on $S$.

Let [^1]$C$ be any differentiable curve that lies on the surface $S$ and passes through the point $P$

[^1]: saying $C$ is "well-behaved" is the textbook's shorthand for assuming $C$ admits a **regular, differentiable parameterization** $\mathbf{r}(t)$—the minimum requirement needed so that both the tangent vector $\mathbf{r}'(t_0)$ and the Chain Rule exist in the next step of the proof.

**This means that the curve $C$ is described by a vector function $r(t)=(x(t),y(t),z(t))$, with $x,y,z$ differentiable.**

Let $t_{0}$ be the parameter value corresponding to the point $P$, that is $r(t_{0})=(x_{0},y_{0},z_{0})$.

Since $C$ lies on $S$, any point must satisfy the equation of $S$ that is,
$$
F(x(t),y(t),z(t))=k
$$
We can use the Chain Rule to differentiate both sides:
$$
\frac{ \partial F }{ \partial x }  \frac{dx}{dt}+ \frac{ \partial F }{ \partial y } \frac{dy}{dt}+ \frac{ \partial F }{ \partial z }  \frac{dz}{dt}=0
$$

Since $\nabla F=(F_{x},F_{y},F_{z})$ and $r'(t)=(x'(t),y'(t),z'(t))$, we can rewrite this equation in terms of a dot product as
$$
\nabla F\cdot r'(t)=0
$$

In particular, at point $P$ we have $t=t_{0}$ and $r(t_{0})=(x_{0},y_{0},z_{0})$, so
$$
\nabla F(x_{0},y_{0},z_{0})\cdot r'(t_{0})=0
$$
Because $\nabla F(x_0, y_0, z_0) \cdot \mathbf{r}'(t_0) = 0$ holds for _every_ curve $C$ on $S$ through $P$, that exact gradient vector is perpendicular to every tangent vector at $P$

---

### Why does the setup look different from the earlier proof?
[[Gradient vector#^6c6cb7]]
Because the two proofs describe the surface $S$ using **different numbers of variables**, which shifts the dimension by $1$:

|**Feature**|**Earlier Proof (Explicit Graph)**|**Your Proof (Implicit Level Surface)**|
|---|---|---|
|**Surface equation**|$z = f(x, y)$ (2-variable function $f$)|$F(x, y, z) = k$ (3-variable function $F$)|
|**Gradient vector**|$\nabla f = (f_x, f_y)$ lives in **2D** (flat $xy$-plane)|$\nabla F = (F_x, F_y, F_z)$ lives in **3D**|
|**What the gradient is perpendicular to**|A **1D level curve** $f(x,y) = k$ in the $xy$-plane|A **2D level surface** $F(x,y,z) = k$ in 3D space|
|**Normal vector to the tangent plane**|$(f_x, f_y, -1)$|$\nabla F = (F_x, F_y, F_z)$|