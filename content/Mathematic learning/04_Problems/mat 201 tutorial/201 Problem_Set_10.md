
## Standard Problems

1) Find the local maximum and minimum values and saddle points of 

$$
f (x, y) = x ^ {3} - 3 x + y ^ {2} - 4 y + 5.
$$

Solution:
By Fermat's Theorem, any local extremum must occur at a critical point:
$$
\begin{align}
f_{x}(x,y)=3x^{2}-3 \quad f_{y}(x,y)=2y-4
\end{align}
$$
Set both to 0:
$$
\begin{align}
3x^{2}-3&=0 \\
x^{2}-1&=0 \\
x^{2}&=1 \\
x&= \pm 1
\end{align}
$$
and
$$
\begin{align}
2y-4&=0 \\
2y&=4 \\
y&=2
\end{align}
$$
Hence, we have 2 points $(1,2),(-1,2)$. By definition, these are critical points. 

Since the second partial derivative of $f$ are continuous, thus we can use second derivative test:
$$
\begin{align}
D(x,y)&= 6x(2)-(0)^{2} \\
&=12x 
\end{align}
$$

For point $(1,2)$, $D(1,2)>0$ and $f_{x x}(1,2)>0$. Hence, $f(1,2)$ is a local minimum value.

For point $(-1,2)$, $D(-1,2)<0$, thus $(-1,2)$ is a saddle point.



Substitute into the function $f(x,y)$:
$$
\begin{align}
f(1,2)&=1-3+4-8+5 \\
&=-1
\end{align}
$$

Hence, $(1,2)$ is local minimum point with value $-1$.

> [!remark]
> We don't consider the case where one of the partial derivative does not exist in this case because it is polynomial


2*) Find the local maximum and minimum values and saddle points of 

$$
f (x, y) = x ^ {3} + y ^ {3} - 3 x y + 2.
$$

Solution:
By Fermat's Theorem, any local extremum must occur at a critical point:
$$
\begin{align}
f_{x}(x,y)=3x^{2}-3y \quad f_{y}(x,y)=3y^{2}-3x
\end{align}
$$

Set both to 0:
$$
\begin{align}
3x^{2}-3y&=0 \tag*{(1)}\\
3y^{2}-3x&=0\tag*{(2)}
\end{align}
$$

From $(1)$:
$$
\begin{align}
-3y&=-3x^{2} \\
y&=x^{2}
\end{align}
$$
Substitute into (2):
$$
\begin{align}
3x^{4}-3x&=0 \\
3x(x^{3}-1)&=0 
\end{align}
$$
Thus, we have $x=0$ or $x=1$.

Substitute $x=0$ into (1):
$$
\begin{align}
-3y&=0 \\
y&=0
\end{align}
$$
We have $(0,0)$ as a critical point.

Substitute $x=1$ into $(1)$:
$$
\begin{align}
3-3y&=0 \\
-3y&=-3 \\
y&=1
\end{align}
$$
We have $(1,1)$ as a critical point.

Since the second partial derivative of $f$ is continuous, we can use second derivative test:

$$
\begin{align}
D(x,y)&=f_{x x}(x,y)f_{yy}(x,y)-(f_{xy}(x,y))^{2} \\
&=(6x)(6y)-(-3)^{2} 
\end{align}
$$

For $(0,0)$, we have $D(0,0)=-9<0$ which is a saddle point.

For $(1,1)$, we have $D(1,1)=27>0$ and $f_{x x}(1,1)=6>0$, hence $f(1,1)$ is a local minimum value.

$$
\begin{align}
f(1,1)&=1+1-3+2 \\
&=1
\end{align}
$$
Hence, 1 is the local minimum value.


3) Locate the critical points of $f ( x , y ) = ( x - y ^ { 2 } ) ^ { 2 }$ and determine the absolute minimum value of the function without using the Second Derivative Test. 

4) Find the $\mathrm { { p o i n t } ( s ) }$ on the surface $z ^ { 2 } = x y + 4$ that are closest to the origin (0, 0, 0). 

5*) A manufacturer is designing a rectangular closed box with a volume of $\mathrm { 3 2 m ^ { 3 } }$ . The material for the top and bottom costs $\mathrm { \$ 6/ m ^ { 2 } }$ , while the material for the side walls costs $\mathrm { \$ 3/ m ^ { 2 } }$ . Find the dimensions of the box that minimize the total cost of construction. 

Volume formula:
Let $x,y,z$ denote the width, long and height of the rectangular closed box. Then,
$$
V(x,y,z)=xyz=32
$$

And the cost for building it is
$$
\begin{align}
C(x,y,z)&=2(6xy)+2(3xz)+2(3yz) \\
&=12xy+6xz+6yz
\end{align}
$$

By Fermat's Theorem, any local extremum must occur at a critical point:

$$
\begin{align}
C_{x}(x,y,z)&=12y+6z \\
C_{y}(x,y,z)&=12x+6z \\
C_{z}(x,y,z)&=6x+6y
\end{align}
$$

> [!remark]
> We cannot set $C_x = C_y = C_z = 0$ directly because $x, y, z$ are not independent—they are coupled by the constraint $xyz = 32$ (with $x, y, z > 0$). Incorporate the constraint first via substitution ($z = \frac{32}{xy}$) or Lagrange multipliers ($\nabla C = \lambda \nabla V$).

Substitute $z= \frac{32}{xy}$, we have
$$
\begin{align}
C(x,y)&=12xy+6x\left( \frac{32}{xy} \right)+6y\left( \frac{32}{xy} \right) \\
&=12xy+ \frac{192}{y}+ \frac{192}{x}\qquad x>0,y>0
\end{align}
$$

Then, we have
$$
\begin{align}
C_{x}(x,y)&=12y- \frac{192}{x^{2}}=0 \tag*{(1)}\\
C_{y}(x,y)&= 12x- \frac{192}{y^{2}}=0 \tag*{(2)}
\end{align}
$$

From (1), we have
$$
\begin{align}
12y&= \frac{192}{x^{2}} \\
y&= \frac{16}{x^{2}} \tag*{(3)}
\end{align}
$$
Substitute into (2)
$$
\begin{align}
12x- \frac{3}{4} x^{4}&=0 \\
x\left( 12- \frac{3}{4}x^{3} \right)&=0
\end{align}
$$

Since $x>0$, we eliminate $x=0$. Hence, we have
$$
\begin{align}
12- \frac{3}{4}x^{3}&=0 \\
x^{3}&=16 \\
x&= \sqrt[3]{ 16 }
\end{align}
$$

Substitute into (3) we get
$$
\begin{align}
y&= \frac{16}{(\sqrt[3]{16  })^{2}} \\
&= 16^{1/3} \\
&= \sqrt[3]{ 16 }
\end{align}
$$
Hence, we have $(\sqrt[3]{ 16 },\sqrt[3]{ 16 })$ as the critical point.

> [!tip] Alternative (by symmetry)
> Rewrite (1) and (2) as $x^2 y = 16$ and $x y^2 = 16$. Equating them gives
> $$x^2 y = x y^2 \implies xy(x - y) = 0.$$
> Since $x, y > 0$, we must have $x = y$. Substituting back into $x^2 y = 16$ gives $x^3 = 16$, so $x = y = \sqrt[3]{16} = 2\sqrt[3]{2}$.

> [!remark]
> On the open first quadrant $D = \{(x,y) : x > 0, y > 0\}$, $C(x,y) = 12xy + \frac{192}{y} + \frac{192}{x} \to +\infty$ as $x \to 0^+$, as $y \to 0^+$, or as $x$ or $y$ grows large (with the other bounded away from $0$). Hence $C$ attains an absolute minimum in $D$. By **Fermat's Theorem**, this absolute minimum must occur at a critical point; since $(\sqrt[3]{16}, \sqrt[3]{16})$ is the **only** critical point in $D$, it must be the absolute minimum.

Now solve for $z$ using $xyz = 32$:
$$
\begin{align}
z &= \frac{32}{xy} \\
&= \frac{2^5}{2^{4/3} \cdot 2^{4/3}} \\
&= \frac{2^5}{2^{8/3}} \\
&= 2^{7/3} = 4\sqrt[3]{2}.
\end{align}
$$

Since $\sqrt[3]{16} = 2\sqrt[3]{2}$, the dimensions of the box that minimize the total cost are $2\sqrt[3]{2}\,\text{m} \times 2\sqrt[3]{2}\,\text{m} \times 4\sqrt[3]{2}\,\text{m}$.


6) Find the absolute maximum and minimum values of $f ( x , y ) = 2 x ^ { 2 } + y ^ { 2 } - 4 x - 2 y$ on the closed triangular region D bounded by the lines $x = 0 , y = 0$ , and $x + y = 4$ 

Note: Along each of the three boundary segments, substituting the boundary equation reduces f to a function of a single variable. Unlike the example from Lecture 33, this single-variable function is not monotonic, requiring the closed-interval method from MAT101 to find its extrema, which must occur at either critical points or endpoints. 

7*) Find the absolute maximum and minimum values of $f ( x , y ) = 2 x ^ { 2 } + y ^ { 2 } - 2 y$ on the region D bounded by the parabola $y = x ^ { 2 }$ and the line $y = 4$ 

8) Find the extreme value of $f ( x , y , z ) = x y + z ^ { 2 }$ subject to the constraint $x + y + 2 z = 4$ (You need not determine whether the extreme value is a maximum or minimum.) 

9*) Find the absolute maximum and minimum values of $f ( x , y , z ) = x - 2 y + 2 z$ subject to the constraint $x ^ { 2 } + 2 y ^ { 2 } + z ^ { 2 } = 2 8$ 

10*) Find the absolute maximum and minimum values of $f ( x , y , z ) = x ^ { 2 } + 2 y + 2 z$ subject to the constraint $x ^ { 2 } + y ^ { 2 } + z ^ { 2 } = 1 8$ 

Hint: When solving $2 x = 2 \lambda x$ , consider two distinct cases based on whether $x = 0$ or $x \neq 0$ 

## Non-standard Problems

11) Let $f ( x , y ) = x ^ { 3 } - 3 x + y ^ { 3 } - 3 y$ . Show that f has no absolute maximum and no absolute minimum on $\mathbb { R } ^ { 2 }$ 

12*) Consider the function $f ( x , y ) = ( y - x ^ { 2 } ) ( y - 2 x ^ { 2 } )$ . Show that the only critical point (0, 0) of f is not an extreme value, without using the Second Derivative Test.<sup>1</sup> 

Hint: To investigate whether (0, 0) is an extreme value, test along the paths given by $y = c x ^ { 2 }$ 

13) A researcher measures the temperature $T ~ ( \mathrm { i n } ~ ^ { \circ } \mathrm { C } )$ of a chemical solution at time t (in minutes) and records the following data points: $( t , T ) = ( 1 , 2 ) , ( 2 , 3 )$ , and (3, 7). Find the line of best fit $T = m t + b$ that minimizes the sum of squared vertical errors between the line and the data points. 

Note: This problem introduces the method of least squares in linear regression! The formulas used for lines of best fit aren’t arbitrary rules to memorize—they can be derived directly from scratch using this exact multivariable calculus optimization. 