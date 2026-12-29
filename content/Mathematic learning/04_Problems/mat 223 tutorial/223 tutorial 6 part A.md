1. Solve the following differential equation. 

a) $x ^ { 2 } y ^ { \prime \prime } + 5 x y ^ { \prime } + 3 y = 0$ 

Solve the auxiliary equation:
$$
\begin{align}
m(m-1)+5m+3&=0 \\
m^{2}+4m+3&=0 \\
(m+1)(m+3)&=0
\end{align}
$$
Thus, we have $m_{1}=-1$ and $m_{2}=-3$. Thus,
$$
y_{c}=c_{1}x^{-1}+c_{2}x^{-3}
$$

b) $a x ^ { 2 } y ^ { \prime \prime } + y = 0$ 

Solve the auxiliary equation:
$$
\begin{align}
am(m-1)+1&=0 \\
am^{2}-am+1&=0 \\
m^{2}-m+ \frac{1}{a}&=0 \qquad \text{assume }a\neq0\\
\left( m- \frac{1}{2} \right)^{2}-\left( -\frac{1}{2} \right)^{2}+ \frac{1}{a}&=0 \\
\left( m- \frac{1}{2} \right)^{2}&=  \frac{1}{4}-\frac{1}{a} \\
m-\frac{1}{2}&= \pm \sqrt{ \frac{a-4}{4a} } \\
m&=\pm \sqrt{ \frac{a-4}{4a} }+ \frac{1}{2}
\end{align}
$$
Case 1: If $\frac{a-4}{4a}>0$, then we obtain 2 real root, hence
$$
y_{c}= c_{1}x^{\sqrt{ \frac{a-4}{4a} }+\frac{1}{2}}+c_{2}x^{-\sqrt{  \frac{a-4}{4a}}+ \frac{1}{2}}
$$

Case 2:If $\frac{a-4}{4a}<0$, then we obtain 2 complex root, $m_{1}= i\sqrt{ -\frac{a-4}{4a} }+ \frac{1}{2}, -i\sqrt{- \frac{a-4}{4a} }+\frac{1}{2}$

hence
$$
y_{c}= x^{ 1/2}\left(c_{1} \cos\left( \sqrt{ -\frac{a-4}{4a}}\ln x \right)+c_{2}\sin\left( \sqrt{ -\frac{a-4}{4a} }\ln x \right) \right)
$$

Case 3: if $\frac{a-4}{4a}=0$, then, we only obtain one root which is $m=\frac{1}{2}$. Hence,
$$
y_{c}=c_{1}x^{\frac{1}{2}}+c_{2}x^{\frac{1}{2}}\ln x
$$

If $a=0$, then $y=0$ is the trivial solution.

> [!warning] Careless Mistakes
> - **Auxiliary equation setup:** Substituted $+y$ as $-m$ instead of $+1$ (should be $am(m-1)+1=0$, not $am(m-1)-m=0$).
> - **Factoring sign slip:** Distributed $-(a+1)$ as $-a+1$ instead of $-a-1$.
> - **Square root:** Dropped the $\pm$ when taking $\sqrt{\frac{a-4}{4a}}$.
> - **Case analysis:** Forgot to state $a \neq 0$ before dividing by $a$ and handle $a = 0$ ($y = 0$) separately.
> - **Complex roots:** Wrote $+i$/$-i$ as addition instead of multiplying $\sqrt{-\frac{a-4}{4a}}$ by $\pm i$.
> - **Complex general solution:** Wrote the single complex form $x^{1/2}(\cos + i\sin)$ instead of combining the real and imaginary parts with $c_1, c_2$ (without $i$).
> - **Notation typo:** Missing `m_{2}=` label before the second complex root.


c) $2 5 x ^ { 2 } y ^ { \prime \prime } + 2 5 x y ^ { \prime } + y = 0$ 

Solve the auxiliary equation:
$$
\begin{align}
25m(m-1)+25m+1&=0 \\
25m^{2}+1&=0 \\
25m^{2}&=-1 \\
m^{2}&= -\frac{1}{25} \\
m&= \pm i \frac{1}{5}
\end{align}
$$
Hence,
$$
y_{c}=c_{1}\cos\left( \frac{1}{5}\ln x \right)+c_{2}\sin\left( \frac{1}{5}\ln x \right)
$$

> [!warning] Careless Mistakes
> - **Square root slip:** Evaluated $\sqrt{\frac{1}{25}}$ as $\sqrt{\frac{1}{5}}$ instead of $\frac{1}{5}$ (in both $m$ and $y_c$).


d) $x ^ { 2 } y ^ { \prime \prime } + 8 x y ^ { \prime } + 6 y = 0$ 

Solve the auxiliary equation:
$$
\begin{align}
m(m-1)+8m+6&=0 \\
m^{2}+7m+6&=0 \\
(m+6)(m+1)&=0
\end{align}
$$
$m=-6$ or $m=-1$. Hence,
$$
y_{c}=c_{1}x^{-6}+c_{2}x^{-1}
$$

> [!warning] Careless Mistakes
> - **Notation typo:** Originally wrote `$m-1$` instead of `$m=-1$`.

e) $x ^ { 2 } y ^ { \prime \prime } - x y ^ { \prime } + y = 2 x$ 

Solve the auxiliary solution:
$$
\begin{align}
m(m-1)-m+1&=0 \\
m^{2}-2m+1&=0 \\
(m-1)^{2}&=0
\end{align}
$$
Hence,
$$
y_{c}=c_{1}x+c_{2}x\ln x=c_{1}y_{1}+c_{2}y_{2}
$$

Let, $y_{p}=y_{1}u_{1}+y_{2}u_{2}$. We solve by variation of parameter. Find $W,W_{1},W_{2}$. Write  the given DE is standard form
$$
y''- \frac{1}{x}y'+ \frac{1}{x^{2}}y= \frac{2}{x}
$$

$$
\begin{align}
W&= \begin{vmatrix}
x & x\ln x \\
1 & 1+ \ln x
\end{vmatrix} \\
&=x+x\ln x-x\ln x \\
&= x
\end{align}
$$
and
$$
\begin{align}
W_{1}&= \begin{vmatrix}
0 & x\ln x \\
\frac{2}{x} & 1+\ln x
\end{vmatrix} \\
&=- 2\ln x
\end{align}
$$
and
$$
\begin{align}
W_{2}&= \begin{vmatrix}
x & 0 \\
1 & \frac{2}{x}
\end{vmatrix} \\
&=2
\end{align}
$$
$$
\begin{align}
u_{1}'&= \frac{W_{1}}{W} \\
&= \frac{-2\ln x}{x}
\end{align}
$$
and
$$
\begin{align}
u_{2}'&= \frac{W_{2}}{W} \\
&= \frac{2}{x}
\end{align}
$$
Integrating we get,
$$
\begin{align}
u_{1}&= \int \frac{-2\ln x }{x} \, dx  \\
&=-(\ln x)^{2}
\end{align}
$$
and
$$
\begin{align}
u_{2}&=\int \frac{2}{x} \, dx  \\
&= 2\ln x
\end{align}
$$
Hence,
$$
\begin{align}
y_{p}&= -x(\ln x)^{2}+2x(\ln x)^{2} \\
&= x(\ln x)^{2}
\end{align}
$$
Hence,
$$
y=c_{1}x+c_{2}x\ln x+x(\ln x)^{2}
$$

> [!warning] Careless Mistakes
> - **Standard form:** Forgot to divide by $x^2$ first, so used $f(x) = 2x$ instead of $f(x) = \frac{2}{x}$.
> - **Distribution in $W$:** Expanded $x(1+\ln x)$ as $x+\ln x$ instead of $x+x\ln x$.
> - **Sign in $W_1$:** Dropped the minus sign in $W_1 = -y_2 f(x)$.
> - **Integration error:** Integrated $\int \frac{2}{x}\,dx$ as $x^2$ instead of $2\ln x$.
> - **Variation of parameters formula:** Wrote $y_p = u_1 + u_2$ instead of $y_p = u_1 y_1 + u_2 y_2$.
> - **Sign slip combining $y_p$:** Combined $-x(\ln x)^2 + 2x(\ln x)^2$ as $-x(\ln x)^2$ instead of $+x(\ln x)^2$.

f) $x ^ { 2 } y ^ { \prime \prime } - 2 x y ^ { \prime } + 2 y = x ^ { 4 } e ^ { x }$ 

Solve the auxiliary equation:
$$
\begin{align}
m(m-1)-2m+2&=0 \\
m^{2}-3m+2&=0 \\
(m-2)(m-1)&=0
\end{align}
$$
Hence,
$$
y_{c}= c_{1}x+c_{2}x^{2}=c_{1}y_{1}+c_{2}y_{2}
$$
Write the DE in standard form:
$$
y''- \frac{2}{x}y'+ \frac{2}{x^{2}}y=x^{2}e^{x}
$$

Solve using variation parameter and let $y_{p}=u_{1}y_{1}+u_{2}y_{2}$. Find $W_{1},W_{2},W$:

$$
\begin{align}
W&= \begin{vmatrix}
x & x^{2} \\
1 & 2x
\end{vmatrix} \\
&=2x^{2}-x^{2} \\
&=x^{2}
\end{align}
$$
and
$$
\begin{align}
W_{1}&= \begin{vmatrix}
0 & x^{2} \\
x^{2}e^{x} & 2x
\end{vmatrix} \\
&=-x^{4}e^{x}
\end{align}
$$
and
$$
\begin{align}
W_{2}&=\begin{vmatrix}
x & 0 \\
1 & x^{2}e^{x}
\end{vmatrix} \\
&=x^{3}e^{x}
\end{align}
$$
Hence,
$$
\begin{align}
u_{1}'&= \frac{W_{1}}{W} \\
&=-x^{2}e^{x}
\end{align}
$$
and
$$
\begin{align}
u_{2}'&=  \frac{W_{2}}{W} \\
&= x e^{x}
\end{align}
$$
Integrating give
$$
\begin{align}
u_{1}&= \int -x^{2}e^{x} \, dx  
\end{align}
$$
Let $u=-x^{2}\implies u'=-2x$ and $v'=e^{x}\implies v=e^{x}$. Hence,
$$
\begin{align}
u_{1}&=-x^{2}e^{x}-\int -2xe^{x} \, dx  \\
&=-x^{2}e^{x}+2u_{2} 
\end{align}
$$

Find $u_{2}$:
$$
\begin{align}
u_{2}&= \int xe^{x} \, dx 
\end{align}
$$
Let $u=x\implies u'=1$ and $v'=e^{x}\implies v=e^{x}$. Hence,
$$
\begin{align}
u_{2}&=xe^{x}- \int e^{x} \, dx  \\
&=xe^{x}-e^{x} \\
&=e^{x}(x-1)
\end{align}
$$
Substituting $u_{2}$ into $u_{1}$:
$$
\begin{align}
u_{1}&=-x^{2}e^{x}+2e^{x}(x-1) \\
&=e^{x}(-x^{2}+2x-2)
\end{align}
$$
Hence,
$$
\begin{align}
y_{p}&=u_{1}y_{1}+u_{2}y_{2} \\
&=xe^{x}(-x^{2}+2x-2)+x^{2}e^{x}(x-1) \\
&=e^{x}(-x^{3}+2x^{2}-2x+x^{3}-x^{2}) \\
&=(x^{2}-2x)e^{x}
\end{align}
$$
Hence, the general solution is
$$
y=c_{1}x+c_{2}x^{2}+(x^{2}-2x)e^{x}
$$

> [!warning] Careless Mistakes
> - **Double negative sign slip:** Simplified $-\int -2xe^{x}\,dx$ as $-2u_{2}$ instead of $+2u_{2}$.



2. Solve the following initial-value problem. Use an online graphing utility (such as Desmos or GeoGebra) to graph the solution curve. 

a) $x ^ { 2 } y ^ { \prime \prime } + x y ^ { \prime } + y = 0 , \quad y ( 1 ) = 1 , \ y ^ { \prime } ( 1 ) = 2$ 

Solve the auxiliary equation:
$$
\begin{align}
m(m-1)+m+1&=0 \\
m^{2}+1&=0 \\
m&=\pm i
\end{align}
$$

Hence,
$$
\begin{align}
y_{c}=c_{1}\cos(\ln x)+c_{2}\sin(\ln x)
\end{align}
$$
Substitute $y(1)=1$
$$
\begin{align}
1&= c_{1}\cos(0)+c_{2}\sin(0) \\
&=c_{1}
\end{align}
$$
Note that
$$
y_{c}'=-c_{1} \frac{1}{x}\sin(\ln x)+ c_{2} \frac{1}{x}\cos(\ln x)
$$
Substituting $y ^ { \prime } ( 1 ) = 2$:
$$
\begin{align}
2&=-1 \sin(0)+c_{2}\cos(0) \\
&=c_{2}
\end{align}
$$
Hence,
$$
y_{c}=\cos(\ln x)+2\sin(\ln x)
$$
![[Pasted image 20261228162041.png]]

> [!warning] Careless Mistakes
> - **Notation typo:** Wrote $m^{2}=\pm i$ instead of $m=\pm i$.

b) $x ^ { 2 } y ^ { \prime \prime } - 3 x y ^ { \prime } + 4 y = 0 , \quad y ( 1 ) = 5 , y ^ { \prime } ( 1 ) = 3$ 

Solve the auxiliary equation:
$$
\begin{align}
m(m-1)-3m+4&=0 \\
m^{2}-4m+4&=0 \\
(m-2)^{2}&=0
\end{align}
$$
Hence, $m=2$ is a repeated real root, so
$$
y=c_{1}x^{2}+c_{2}x^{2}\ln x
$$
Substitute $y(1)=5$:
$$
\begin{align}
5&=c_{1}(1)^{2}+c_{2}(1)^{2}\ln(1) \\
c_{1}&=5
\end{align}
$$
Differentiate $y$:
$$
y'=2c_{1}x+c_{2}(2x\ln x+x)
$$
Substitute $y'(1)=3$:
$$
\begin{align}
3&=2(5)(1)+c_{2}(2(1)\ln(1)+1) \\
3&=10+c_{2} \\
c_{2}&=-7
\end{align}
$$
Hence,
$$
y=5x^{2}-7x^{2}\ln x
$$

3. Consider the differential equation 

$$
x ^ {2} y ^ {\prime \prime} - 3 x y ^ {\prime} + 1 3 y = 4 + 3 x.
$$

a) Solve the equation above as a Cauchy-Euler equation. 

Solve the auxiliary equation for the complementary solution:
$$
\begin{align}
m(m-1)-3m+13&=0 \\
m^{2}-4m+13&=0 \\
(m-2)^{2}&=-9 \\
m&=2\pm 3i
\end{align}
$$
Hence,
$$
y_{c}=x^{2}\left(c_{1}\cos(3\ln x)+c_{2}\sin(3\ln x)\right)
$$
Write the differential equation in standard form (assuming $x>0$):
$$
y''-\frac{3}{x}y'+\frac{13}{x^{2}}y=\frac{4}{x^{2}}+\frac{3}{x}
$$
so $f(x)=\frac{4}{x^{2}}+\frac{3}{x}$. Solve for $y_{p}=u_{1}y_{1}+u_{2}y_{2}$ using variation of parameters, where
$$
y_{1}=x^{2}\cos(3\ln x), \qquad y_{2}=x^{2}\sin(3\ln x)
$$
and
$$
\begin{align}
y_{1}'&=2x\cos(3\ln x)-3x\sin(3\ln x) \\
y_{2}'&=2x\sin(3\ln x)+3x\cos(3\ln x)
\end{align}
$$
Find the Wronskian $W$:
$$
\begin{align}
W&=\begin{vmatrix}
x^{2}\cos(3\ln x) & x^{2}\sin(3\ln x) \\
2x\cos(3\ln x)-3x\sin(3\ln x) & 2x\sin(3\ln x)+3x\cos(3\ln x)
\end{vmatrix} \\
&=x^{3}\bigl[2\cos(3\ln x)\sin(3\ln x)+3\cos^{2}(3\ln x)-2\sin(3\ln x)\cos(3\ln x)+3\sin^{2}(3\ln x)\bigr] \\
&=3x^{3}
\end{align}
$$
Find $W_{1}$ and $W_{2}$:
$$
\begin{align}
W_{1}&=\begin{vmatrix}
0 & x^{2}\sin(3\ln x) \\
\frac{4}{x^{2}}+\frac{3}{x} & y_{2}'
\end{vmatrix}=-(4+3x)\sin(3\ln x) \\
W_{2}&=\begin{vmatrix}
x^{2}\cos(3\ln x) & 0 \\
y_{1}' & \frac{4}{x^{2}}+\frac{3}{x}
\end{vmatrix}=(4+3x)\cos(3\ln x)
\end{align}
$$
Hence,
$$
\begin{align}
u_{1}'&=\frac{W_{1}}{W}=-\left(\frac{4}{3x^{3}}+\frac{1}{x^{2}}\right)\sin(3\ln x) \\
u_{2}'&=\frac{W_{2}}{W}=\left(\frac{4}{3x^{3}}+\frac{1}{x^{2}}\right)\cos(3\ln x)
\end{align}
$$
Integrate using the substitution $s=\ln x$ (so $x=e^{s}$ and $dx=e^{s}\,ds$):
$$
\begin{align}
u_{1}&=-\int \left(\frac{4}{3}e^{-2s}+e^{-s}\right)\sin(3s)\,ds \\
u_{2}&=\int \left(\frac{4}{3}e^{-2s}+e^{-s}\right)\cos(3s)\,ds
\end{align}
$$
Using the standard formulas
$$
\int e^{as}\sin(bs)\,ds=\frac{e^{as}(a\sin bs-b\cos bs)}{a^{2}+b^{2}}, \qquad \int e^{as}\cos(bs)\,ds=\frac{e^{as}(a\cos bs+b\sin bs)}{a^{2}+b^{2}}
$$
we obtain (for $(a,b)=(-2,3)$ with $a^{2}+b^{2}=13$, and $(a,b)=(-1,3)$ with $a^{2}+b^{2}=10$):
$$
\begin{align}
u_{1}&=\frac{4e^{-2s}(2\sin 3s+3\cos 3s)}{39}+\frac{e^{-s}(\sin 3s+3\cos 3s)}{10} \\
u_{2}&=\frac{4e^{-2s}(-2\cos 3s+3\sin 3s)}{39}+\frac{e^{-s}(-\cos 3s+3\sin 3s)}{10}
\end{align}
$$
Form $y_{p}=u_{1}y_{1}+u_{2}y_{2}=e^{2s}(u_{1}\cos 3s+u_{2}\sin 3s)$:
$$
\begin{align}
y_{p}&=\frac{4}{39}\bigl[(2\sin 3s+3\cos 3s)\cos 3s+(-2\cos 3s+3\sin 3s)\sin 3s\bigr] \\
&\quad+\frac{e^{s}}{10}\bigl[(\sin 3s+3\cos 3s)\cos 3s+(-\cos 3s+3\sin 3s)\sin 3s\bigr] \\
&=\frac{4}{39}(3)+\frac{e^{s}}{10}(3) \\
&=\frac{4}{13}+\frac{3}{10}x
\end{align}
$$
Hence, the general solution is
$$
y=x^{2}\left(c_{1}\cos(3\ln x)+c_{2}\sin(3\ln x)\right)+\frac{4}{13}+\frac{3}{10}x
$$

b) Use the substitution $x = e ^ { t }$ to transform the equation above to a differential equation with constant coefficients and then solve it. 

Let $x=e^{t}$ ($x>0$), so $t=\ln x$. Then
$$
xy'=\frac{dy}{dt}, \qquad x^{2}y''=\frac{d^{2}y}{dt^{2}}-\frac{dy}{dt}
$$
Substituting into the differential equation:
$$
\begin{align}
\left(\frac{d^{2}y}{dt^{2}}-\frac{dy}{dt}\right)-3\frac{dy}{dt}+13y&=4+3e^{t} \\
\frac{d^{2}y}{dt^{2}}-4\frac{dy}{dt}+13y&=4+3e^{t}
\end{align}
$$
Auxiliary equation for the homogeneous part:
$$
\begin{align}
r^{2}-4r+13&=0 \\
(r-2)^{2}&=-9 \\
r&=2\pm 3i
\end{align}
$$
Hence,
$$
y_{c}(t)=e^{2t}\left(c_{1}\cos(3t)+c_{2}\sin(3t)\right)
$$
For the particular solution, try $y_{p}(t)=A+Be^{t}$:
$$
y_{p}'=Be^{t}, \qquad y_{p}''=Be^{t}
$$
Substitute into the transformed equation:
$$
\begin{align}
Be^{t}-4Be^{t}+13(A+Be^{t})&=4+3e^{t} \\
13A+10Be^{t}&=4+3e^{t}
\end{align}
$$
Thus $A=\frac{4}{13}$ and $B=\frac{3}{10}$, so $y_{p}(t)=\frac{4}{13}+\frac{3}{10}e^{t}$, giving
$$
y(t)=e^{2t}\left(c_{1}\cos(3t)+c_{2}\sin(3t)\right)+\frac{4}{13}+\frac{3}{10}e^{t}
$$
Back-substituting $t=\ln x$ ($e^{t}=x$, $e^{2t}=x^{2}$):
$$
y=x^{2}\left(c_{1}\cos(3\ln x)+c_{2}\sin(3\ln x)\right)+\frac{4}{13}+\frac{3}{10}x
$$

> [!tip] When to use $x = e^{t}$ ($x > 0$)
> Use it when the RHS is powers of $x$ or $\ln x$ (so it becomes $e^{nt}$ or $t$ for **undetermined coefficients**)—especially when $y_{c}$ has $\cos/\sin$, since it lets you skip the messy variation-of-parameters integrals.

4. a) Use the substitution $t = x - x _ { 0 }$ to solve the differential equation 

$$
(x - 4) ^ {2} y ^ {\prime \prime} - 5 (x - 4) y ^ {\prime} + 9 y = 0.
$$

Let $t=x-4$ (so $x_{0}=4$). Since $\frac{dt}{dx}=1$, we have $\frac{dy}{dx}=\frac{dy}{dt}$ and $\frac{d^{2}y}{dx^{2}}=\frac{d^{2}y}{dt^{2}}$. The equation becomes
$$
t^{2}\frac{d^{2}y}{dt^{2}}-5t\frac{dy}{dt}+9y=0
$$
Solve the auxiliary equation:
$$
\begin{align}
m(m-1)-5m+9&=0 \\
m^{2}-6m+9&=0 \\
(m-3)^{2}&=0
\end{align}
$$
Thus $m=3$ is a repeated real root, so
$$
y(t)=c_{1}t^{3}+c_{2}t^{3}\ln|t|
$$
Back-substituting $t=x-4$:
$$
y=c_{1}(x-4)^{3}+c_{2}(x-4)^{3}\ln|x-4|
$$

b) Give the largest interval over which the general solution in part (a) is defined. 

The leading coefficient $(x-4)^{2}$ vanishes at $x=4$ and $\ln|x-4|$ is undefined at $x=4$. Under the standard Cauchy-Euler assumption $x-4>0$, the largest interval is $(4, \infty)$ (or either $(-\infty, 4)$ or $(4, \infty)$ if using $\ln|x-4|$).