
> [!definition] Local extrema
> $f$ has a local maximum at $(a,b)$ if $f(x,y)\leq f(a,b)$ for all $(x,y)$ in some disk centered at $(a,b)$; $f(a,b)$ is a local maximum value.
> 
> The definition a local minimum is analogous with the inequality reversed

> [!definition] Absolute extrema
> $f$ has an absolute maximum at $(a,b)$ if $f(x,y)\leq f(a,b)$ for all $(x,y)\in D$ and an absolute minimum if the inequality is reversed.
> 

Fermat's Theorem in 2 variables

Critical point, saddle point

Second derivative test

---

## Closed and Bounded Sets

> [!definition] Boundary point, closed set, and bounded set
> - **Boundary point:** $(a,b)$ is a boundary point of $D \subseteq \mathbb{R}^2$ if every disk centered at $(a,b)$ contains points in $D$ and points not in $D$.
> - **Closed set:** $D$ is *closed* if it contains all of its boundary points.
> - **Bounded set:** $D$ is *bounded* if it is contained in some finite disk.

> [!tip] Intuition: property and fence
> Think of $D$ as a property on the $xy$-plane and its boundary as the fence around it.
> - **Boundary point ("standing on the fence"):** No matter how small a circular disk (magnifying glass) you draw around $(a,b)$, it always catches points both inside and outside $D$. For the unit disk $D = \{(x,y) : x^2 + y^2 \le 1\}$, $(0,0)$ is strictly inside (not a boundary point), $(2,0)$ is strictly outside (not a boundary point), and every point on the circle $x^2 + y^2 = 1$ (e.g., $(1,0)$) is a boundary point.
> - **Closed ("owns its whole fence"):** Same idea as $[0,1]$ (closed) vs $(0,1]$ (not closed) in 1D.
>   - $x^2 + y^2 \le 1$ is **closed** because it includes the entire circle $x^2 + y^2 = 1$.
>   - Removing even one edge point, such as $(1,0)$, makes it **not closed** — $(1,0)$ is still a boundary point, just missing from $D$.
>   - The open disk $x^2 + y^2 < 1$ is **not closed** because it is missing the whole boundary circle.
> - **Bounded ("fits inside one giant circle"):** $x^2 + y^2 \le 1$ is **bounded** (it fits inside a disk of radius $1$ or $2$). The first quadrant $\{(x,y) : x \ge 0, y \ge 0\}$ is **closed** (includes both axes) but **not bounded** (extends to infinity).

> [!note] Role in the Extreme Value Theorem
> For a continuous function on $D$, both conditions are needed to guarantee an absolute maximum and absolute minimum:
> - **Bounded** stops $D$ from extending to infinity, where $f$ could grow or drop without bound.
> - **Closed** stops an extreme value from sitting on a missing edge point (like $f(x)=x$ on $(0,1)$ approaching $0$ and $1$ without attaining either).

To find the absolute maximum and minimum values of a continuous function $f$ in a closed, bounded set $D$:
1) Evaluate $f$ at all critical points in the interior of $D$
2) find the extreme values of $f$ on the boundary of $D$
3) compare all candidate values
How to find?
Determine the equation of boundary point. For example 


---

# Lagrange multiplier

> [!tip] Intuition: hiking analogy (contour lines & trail)
> To maximize or minimize $f(x,y)$ subject to a constraint $g(x,y) = c$, picture $f(x,y)$ as the elevation of a mountain (with contour lines $f(x,y) = k$) and $g(x,y) = c$ as a fenced trail you must stay on.
> - **Crossing a contour line:** You are going uphill on one side and downhill on the other, so that point cannot be a local extremum.
> - **Tangent to a contour line:** You stop climbing and start descending — the trail *just kisses* a contour line without crossing it.

### From tangency to parallel gradients

Since $\nabla f$ is perpendicular to the level curve $f(x,y)=k$ and $\nabla g$ is perpendicular to $g(x,y)=c$, sharing the same tangent line at an extremum forces the two gradients to be collinear:

$$\nabla f(x,y) = \lambda \nabla g(x,y)$$

- $\lambda$ (the **Lagrange multiplier**) does **not** require $\nabla f$ and $\nabla g$ to have the same length or even the same direction ($\lambda$ can be negative).
- *Directional derivative view:* For a vector $\mathbf{v}$ tangent to the trail, $\nabla f \cdot \mathbf{v} = 0$. Since $\nabla g$ is normal to the trail, $\nabla f$ having zero component along the trail forces it to lie purely along $\nabla g$.

![[lagrange_multiplier_tangency_2d_3d.webp]]
> [!note] Caveat on the 3D panel
> The 3D panel draws $\nabla f$ and $\nabla g$ up on the mountain looking perpendicular, which is slightly misleading — both gradients are actually **flat 2D vectors on the $xy$-plane**, and at the optimal point they point along the exact same line (as shown in the 2D top-down panel on the right).

### Derivation (2 variables vs. 3 variables)

Both derivations use the multivariable chain rule rewritten as a dot product: differentiating $g(\mathbf{r}(t)) = c$ with respect to $t$ gives

$$\frac{\partial g}{\partial x}\frac{dx}{dt} + \frac{\partial g}{\partial y}\frac{dy}{dt} \left(+ \frac{\partial g}{\partial z}\frac{dz}{dt}\right) = 0 \implies \nabla g(\mathbf{r}(t)) \cdot \mathbf{r}'(t) = 0$$

- **For 2 variables** — $f(x,y)$ subject to $g(x,y) = c$:
  1. Parameterize the constraint **curve** as $\mathbf{r}(t) = \langle x(t), y(t) \rangle$.
  2. Chain rule on $g(\mathbf{r}(t)) = c$ gives $\nabla g(\mathbf{r}(t)) \cdot \mathbf{r}'(t) = 0$.
  3. At a constrained extremum $t_0$, $h(t) = f(\mathbf{r}(t))$ satisfies $h'(t_0) = 0$, so $\nabla f(\mathbf{r}(t_0)) \cdot \mathbf{r}'(t_0) = 0$.
  4. In 2D, only one line is perpendicular to $\mathbf{r}'(t_0)$ (assuming $\nabla g \neq \mathbf{0}$), so $\nabla f = \lambda \nabla g$.

- **For 3 variables** — $f(x,y,z)$ subject to $g(x,y,z) = c$:
  1. The constraint is a **surface**. Take **any** smooth curve $\mathbf{r}(t) = \langle x(t), y(t), z(t) \rangle$ on the surface through the extremum $(x_0, y_0, z_0) = \mathbf{r}(t_0)$.
  2. By the same chain rule, $\nabla g(x_0, y_0, z_0) \cdot \mathbf{r}'(t_0) = 0$ and $\nabla f(x_0, y_0, z_0) \cdot \mathbf{r}'(t_0) = 0$.
  3. Since this holds for *every* curve on the surface through $(x_0, y_0, z_0)$, both gradients are perpendicular to the entire **tangent plane** (one curve alone in 3D would only put them in the same perpendicular plane).
  4. In 3D, only one line (the normal line) is perpendicular to a tangent plane (assuming $\nabla g \neq \mathbf{0}$), so $\nabla f = \lambda \nabla g$.

### Method and edge case

Solve the system for candidate constrained extrema:

$$\nabla f(x,y) = \lambda \nabla g(x,y) \quad \text{and} \quad g(x,y) = c$$

> [!warning] Regularity condition
> The tangency argument requires $\nabla g \neq \mathbf{0}$. At points where $\nabla g = \mathbf{0}$ (e.g., sharp corners), the constraint curve is not smooth and the method can break down.

### Meaning of $\lambda$ (shadow price / sensitivity)

Relaxing the constraint from $g(x,y) = c$ to $g(x,y) = c + \Delta c$ shifts the optimal value $f^*$ by approximately:

$$\Delta f^* \approx \lambda \, \Delta c \implies \lambda = \frac{\partial f^*}{\partial c}$$

In economics and optimization, $\lambda$ is the **shadow price**: how much extra optimal value $f^*$ you gain per unit increase in the constraint budget $c$.

### 2D floor vs. 3D lifted path

- **On the $xy$-plane (floor):** $(x,y)$ satisfies the flat constraint curve $g(x,y) = c$. The gradients $\nabla f$ and $\nabla g$ are flat 2D vectors on this plane and are parallel at the optimal point.
- **On the surface (3D path):** Evaluating $f$ along the constraint lifts the floor curve straight up onto $z = f(x,y)$, tracing the path $(x,y,f(x,y))$. Finding the constrained extremum means finding the highest or lowest point on that lifted path.

![[lagrange_multiplier_lifted_curve.webp]]

*Source: [Lagrange Multiplier Intuition](https://docs.google.com/document/d/1e4fAEx-s8ev75_f3C7aduJ1U5QgN-qI_QgxGYmHyh_c/edit?tab=t.0)*
