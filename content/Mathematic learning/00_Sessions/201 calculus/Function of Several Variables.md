
> [!definition]
> A function of 2 variable is a rule that assigns to each ordered pair of real numbers $(x,y)$ in a set D a unique real number denoted by $f(x,y)$. The set $D$ is the domain of $f$ and its range is the set of values that $f$ takes on, that is,
> $$
> \text{range of f}=\{ f(x,y)\in \mathbb{R} \mid (x,y)\in D\}
> $$

 Note that $D\subseteq \mathbb{R}^{2}$, which is a subset of the $xy-$plane and the range is a set of numbers on a real line
 ![[Pasted image 20261201125405.png]]

> [!definition]
> If $f$ is a function of 2 variables with domain $D$, then the graph of $f$ is the set of all points $(x,y,z)$ in $\mathbb{R}^{3}$ such that $z=f(x,y)$ and $(x,y)\in D$. 

![[Pasted image 20261201125627.png]]

### Example
Sketch the graph of the function $f(x,y)=6-3x-2y$.

Let $z=f(x,y)$. Thus, we have
$$
\begin{align}
z&=6-3x-2y \\
3x+2y+z&=6
\end{align}
$$

Note that the solution of this equation is
$$
y=y_{p}+y_{c}
$$
Since there is only 1 equation for 3 variable, it follow that the rank is 1 and thus dimension of nullspace is $2$. (It is a shifted plane in a 3D space)

## Level curve
> [!definition] Level Curve
> The level curve of a function $f$ of 2 variables are the curves with equations $f(x,y)=k$, where $k$ is a constant (in the range of $f$)

## Function of 3 variables

We can generalize the definition of function to 3 independent variable. $f$ is a rule assigns each ordered triple $(x,y,z)\in D\subseteq \mathbb{R}^{3}$ to a unique real number $f(x,y,z)\in \mathbb{R}$

How about the level curve of $f$?
It is called level surface, which are the surfaces with equation
$$
f(x,y,z)=k
$$
for some constant $k$.

Can imagine we fixed a $k$ and we find all the $3D$ object that being mapped to the real number $k$.

### Example
Find the level surfaces of the function $f(x,y,z)=x^{2}+y^{2}+z^{2}$

The level surfaces are $x^{2}+y^{2}+z^{2}=k$ where $k\geq 0$. These form a family of spheres with radius $\sqrt{ k }$. Thus, as $(x,y,z)$ varies over any sphere with center $O$, the value of $f(x,y,z)$ remains fixed.
![[Pasted image 20261201131415.png]]

> [!remark]
> We can generalize to $n$ variable

## Limit 

> [!definition]
> Let $f$ be a function of two variables defined on some open disk centered at $(a,b)$, except possibly at $(a,b)$ itself. We say that the limit of $f(x,y)$ as $(x,y)$ approach to $(a,b)$ is $L$ and write
> $$
> \lim_{ (x,y) \to (a,b) } f(x,y)=L
> $$
> if for every number $\epsilon> 0$, there is number $\delta>0$ such that if 
> $0<\sqrt{ (x-a)^{2}+(y-b)^{2} }<\delta$, then $\lvert f(x,y)-L \rvert<\epsilon$ .

The distance in 1 dimension is simply $\lvert x-a \rvert<\delta$ , in 2 dimension we have the distance formula for 2 point
$$
\sqrt{ (x-a)^{2}+(y-b)^{2} }
$$

Remark:
We can approach to a point in infinitely many way we can approach, the infinitely many come from 2 aspect:
1) infinitely direction-
- we can approach a point using straight line from infinitely many direction
2) infinitely way
- We can approach though any function or any sequence of ordered pair, it can be $y=mx$, $y=mx^{2}$ and so on

For function in one single variable, we know that $\lim_{ x \to a }f(x)$ does not exist iff
$$
\lim_{ x \to a^{-} }f(x) \neq \lim_{ x \to a^{+} } f(x) 
$$

We use the same analogy here, if we can find 2 difference path approaching $(a,b)$ that $f$ approaching to different value, Then,
$$
\lim_{ (x,y) \to (a,b) } f(x,y)\quad \text{does not exists}
$$

See [[201 Problem_Set_7]] for example.

> [!remark]
> We can only consider approaching though the path that are in the domain of function.
> [[201 Problem_Set_7#^16756c]]
> 

> [!remark]
> Note that the properties that we have learn for limit can be extend to functions of 2 variables. [[1)a) The limit laws]]

### Example prove limit using definition of limit

Prove that $\lim_{ (x,y) \to (0,0) } \frac{3x^{2}y}{x^{2}+y^{2}}=0$ using the definition of limit.

Proof:
For any $\epsilon> 0$, we need to find $\delta >0$ such that if $0<\sqrt{ x^{2}+y^{2} }<\delta$ then $\left\lvert  \frac{3x^{2}y}{x^{2}+y^{2}}  \right\rvert<\epsilon$.

Note that
$$
\begin{align}
\left\lvert  \frac{3x^{2}y}{x^{2}+y^{2}}  \right\rvert&= \frac{3x^{2}}{x^{2}+y^{2}}\lvert y \rvert
\end{align}
$$
and
$$
\begin{align}
\frac{x^{2}}{x^{2}+y^{2}}\leq1
\end{align}
$$
Hence,
$$
\begin{align}
\left\lvert  \frac{3x^{2}y}{x^{2}+y^{2}}  \right\rvert\leq 3\lvert y \rvert
\end{align}
$$
Note that
$$
\begin{gathered}
x^{2}+y^{2}\geq y^{2} \\
\sqrt{ x^{2}+y^{2} }\geq\lvert y \rvert
\end{gathered}
$$

Put piece 1 and piece 2 side by side:

$$\vert{}y\vert{} \leq \underbrace{\sqrt{x^2 + y^2}}_{\text{smaller than }\delta} < \delta$$

If $A \leq B$ and $B < C$, then $A < C$. So you can drop the middle part and conclude:

$$\vert{}y\vert{} < \delta$$

Finally, multiply both sides of the inequality by $3$ (since $3$ is positive, the $<$ sign stays the same):

$$3\vert{}y\vert{} < 3\delta$$
Hence,
$$
\left\lvert  \frac{3x^{2}y}{x^{2}+y^{2}}  \right\rvert<3\delta
$$
This implies that 
$$
\begin{align}
3\delta&=\epsilon \\
\delta&= \frac{\epsilon}{3}
\end{align}
$$
Hence, by the definition of limit
$$
\lim_{ (x,y) \to (0,0) } \frac{3x^{2}y}{x^{2}+y^{2}}=0
$$

> [!remark]
> Notice how the two inequalities worked together:
> 
> - One piece ($\frac{x^2}{x^2 + y^2}$) was **bounded by a constant** ($\leq 1$).
> - The other piece ($\lvert y \rvert$) **collapsed to zero** ($0\leq \sqrt{x^2 + y^2} < \delta$).
> 
> The collapsed to 0 here is just the intuition because there is only one way to approach.

### Prove using squeeze theorem
For all $(x,y)\neq (0,0)$,

$$
\begin{align}
\left\lvert  \frac{3x^{2}y}{x^{2}+y^{2}}  \right\rvert\leq 3\lvert y \rvert
\end{align}
$$
Hence,
$$
-3\lvert y \rvert\leq \left\lvert  \frac{3x^{2}y}{x^{2}+y^{2}}  \right\rvert\leq 3\lvert y \rvert
$$
Since
$$
\lim_{ (x,y) \to (0,0) } 3\lvert y \rvert=0\quad \text{and} \quad \lim_{ (x,y) \to (0,0) } -3\lvert y \rvert=0
$$
Hence, by Squeeze Theorem
$$
\lim_{ (x,y) \to (0,0) }  \left\lvert  \frac{3x^{2}y}{x^{2}+y^{2}}  \right\rvert=0
$$


## Continuity of Functions of Two Variables

Analogy from single variable calculus, we have

> [!definition]
> A function $f$ or two variables is continuous at $(a,b)$ if
> $$
> \lim_{ (x,y) \to (a,b) } f(x,y)=f(a,b)
> $$

We say that $f$ is continuous on $D$ if $f$ is continuous at any $(a,b)\in D$.

> [!remark]
> If a function of 2 variables is continuous, we can think the graph of $f$ as a smooth sheet or blanket with no holes, tears or sudden jumps.
> We can extend the property of continuous to the multivariable function

Consider the function:
$$f(x, y) = \begin{cases} \frac{xy^2}{x^2 + y^4} & \text{if } (x,y) \neq (0,0) \\ 0 & \text{if } (x,y) = (0,0) \end{cases}$$

If you slice this surface with _any_ vertical plane through the origin (approaching along straight lines $y = mx$), the cross-section smoothly approaches a height of **$0$**—so from every straight-line angle, it looks like there's no tear at all!

But if we approach along $x=y^{2}$ and $x=-y^{2}$. Note that they are approaching different value.

![[torn_sheet_3d.png]]


![[torn_sheet_contour.png]]

![[torn_sheet_paths.png]]

> [!remark]
> Note that there is no wall in the middle, can imagine a paper is being torn into 2 part and connected with one point $(0,0)$

### Standard Elementary Functions Are Continuous
- A polynomial of 2 function
- A rational function
- exponential function, logarithmic, trigonometric functions 

> [!definition] Composite function
> Suppose $f$ is a function of 2 variables and $g$ is a function of one variable defined on a set containing by the range of $f$. The composite function $g\circ f$ is defined by
> $$
> (g\circ f)(x,y)=g(f(x,y))
> $$

> [!remark]
> If $f$ and $g$ are continuous on their respective domains, then $g\circ f$ is also continuous on its domain

### Example 

The function $f(x,y)= \frac{y}{x}$ is a rational function and therefore continuous wherever $x \neq 0$.

The function $g(t)= \sin t$ is continuous everywhere. Hence, the composite function $g(f(x,y))$ is continuous on $\{ (x,y)\in \mathbb{R}^{2}:x \neq 0 \}$


In this example both function is continuous on their own domain.

> [!question]
> What if only subset of the domain is continuous?
> Is it only continuous in the subset or it might continuous outside the subset?

The reason of not continuous
1) Limit does not exist
2) Limit does not equal to function value

We can view the outer function $g$ as a new rule to assign the value. Thus, if it is case 1 then it is indeed continuous in the subset. If it is case 2, then it might happen that the new assign value is continuous. (in the sense of we can just assign the particular point to the limit value). For example

Case 1:
$$
h(x,y)= \begin{cases}
\sin\left( \frac{y}{x} \right) & \text{if }x \neq 0 \\
0 & \text{if }x=0
\end{cases}
$$
Note that 
$$
\lim_{ (x,y) \to (0,0) } \sin \left( \frac{y}{x} \right)
$$
does not exist, hence it is not continuous at $(0,0)$ even we extend the domain.

Case 2:
$$f(x,y) = \begin{cases} \frac{xy^2}{x^2 + y^4} & \text{if } (x,y) \neq (0,0) \\ 0 & \text{if } (x,y) = (0,0) \end{cases}$$
It is continuous at $(0,0)$


> [!question]
> Can composition of 2 not continuous function become continuous?

Yes, they definitely can! In fact, two discontinuous functions can "heal" each other when combined—whether you add them, multiply them, or compose them.

Using our "torn paper" visual, imagine two surfaces that are both torn at the exact same spot $(0,0)$:

- ➕ **By adding them (Canceling tears):** Imagine $f(x,y)$ has an upward jump of $+1$ at $(0,0)$, and $g(x,y)$ has an exact downward jump of $-1$ at $(0,0)$. When you add them together, the tears cancel out completely, leaving a flat, unbroken surface!
    
    - _Quick example:_ $f(x,y) = \frac{x^2}{x^2+y^2}$ and $g(x,y) = \frac{y^2}{x^2+y^2}$ (both defined as $0$ at the origin). Neither is continuous at $(0,0)$, yet $f(x,y) + g(x,y) = \frac{x^2+y^2}{x^2+y^2} = 1$ everywhere (if we define the sum at $(0,0)$ to be $1$)!
        
- ✖️ **By multiplying them:** Even if one function is torn (bounded, jumping between $0$ and $1$), multiplying it by another function that pinches down to $0$ can flatten the whole surface smoothly at the origin.
    
- 🔗 **By composing them ($g(f(x,y))$):** If $f(x,y)$ jumps between two values—say, $1$ and $-1$—and you plug it into a function $g(t)$ that maps _both_ $1$ and $-1$ to the exact same output (like $g(t) = t^2$), the jump disappears!