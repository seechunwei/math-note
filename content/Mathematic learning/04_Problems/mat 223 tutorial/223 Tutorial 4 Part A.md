## MAT 223 – DIFFERENTIAL EQUATIONS 1

## TUTORIAL 4 (PART A)

1. Solve the following differential equations: 

a. $y ^ { \prime \prime } - y ^ { \prime } - 2 y = 0$ 

Solve the auxiliary equation:
$$
\begin{align}
m^{2}-m-2&=0 \\
(m-2)(m+1)&=0
\end{align}
$$
Hence, we have $m_{1}=2$ and $m_{2}=-1$. Therefore the general solution is
$$
\begin{align}
y= c_{1}e^{2x}+c_{2} e^{-x}
\end{align}
$$

b. $y ^ { \prime \prime } - 7 y ^ { \prime } = 0$ 

Solve the auxiliary equation:
$$
\begin{align}
m^{2}-7m&=0 \\
m(m-7)&=0
\end{align}
$$
Hence, $m_{1}=0$ and $m_{2}=7$. Therefore, the general solution is
$$
\begin{align}
y&=c_{1}+c_{2}e^{7x}
\end{align}
$$

c. $y ^ { \prime \prime } - 0 . 0 4 y = 0$ 

Solve the auxiliary equation:
$$
\begin{align}
m^{2}-0.04&=0 \\
m^{2}&=0.04 \\
m&= \pm 0.2
\end{align}
$$
Hence, $m_{1}=0.02$ and $m_{2}=-0.02$. Therefore the general solution is
$$
y=c_{1}+c_{2}e^{7x}
$$

2. Solve the following differential equations: 

a. $y ^ { \prime \prime } = 0$ 

Solving auxiliary equation:
$$
\begin{align}
m^{2}&=0 \\
m&=0
\end{align}
$$
Hence, the general solution is
$$
y=c_{1}+c_{2}x
$$
Another approach: Integrating
$$
\begin{align}
y''&=0 \\
y&=c_{1} \\
y&=c_{1}x+c_{2}
\end{align}
$$


b. $1 0 0 y ^ { \prime \prime } - 2 0 y ^ { \prime } + y = 0$ 

Solving auxiliary equation:
$$
\begin{align}
100m^{2}-20m+1&=0 \\
m^{2}- \frac{1}{5}m+ \frac{1}{100}&=0 \\
\left( m- \frac{1}{10} \right)^{2}-\left( -\frac{1}{10} \right)^{2} +\frac{1}{100}&=0 \\
\left( m- \frac{1}{10} \right)^{2}&=0 \\
m&= \frac{1}{10}
\end{align}
$$
Hence, the general solution is
$$
y=c_{1} e^{\frac{1}{10}x}+c_{2} xe^{ \frac{1}{10}x}
$$

c. $y ^ { \prime \prime } + 4 y ^ { \prime } + 4 y = 0$ 

Solve the auxiliary equation:
$$
\begin{align}
m^{2}+4m+4&=0 \\
(m+2)^{2}&=0 \\
m&=-2
\end{align}
$$
Hence, the general solution is
$$
y=c_{1}e^{-2x}+c_{2}xe^{-2x}
$$

3. Solve the following differential equations: 

a. $y ^ { \prime \prime } - 3 y ^ { \prime } + 4 y = 0$ 

Solve the auxiliary equation:
$$
\begin{align}
m^{2}-3m+4&=0 \\
(m-4)(m+1)&=0 
\end{align}
$$
hence, $m_{1}=4$ and $m_{2}=-1$. Therefore, the general solution is
$$
\begin{align}
y=c_{1}e^{4x}+c_{2}e^{-x}
\end{align}
$$

b. $y ^ { \prime \prime } + 2 0 y ^ { \prime } + 2 0 0 y = 0$ 

Solve the auxiliary equation:
$$
\begin{align}
m^{2}+20m+200&=0 \\
(m+10)^{2}-(10)^{2}+200&=0 \\
(m+10)^{2}&=-100 \\
m+10&=\pm 10i \\
m&=-10\pm 10i
\end{align}
$$
hence, the general solution is
$$
y=e^{-10x}(c_{1}\sin 10x+c_{2} \cos 10x)
$$

4. Prove that 

$$
y = c _ {1} e ^ {a x} \cos b x + c _ {2} e ^ {a x} \sin b x
$$

is algebraically equivalent to 

$$
y = d _ {1} e ^ {(a + i b) x} + d _ {2} e ^ {(a - i b) x}
$$


Proof:
Choose $d_{1}=d_{2}=1$ for case 1 and $d_{1}=1$ and $d_{2}=-1$ for case 2, then we have 2 solution
$$
y_{1}=e^{a x}(e^{ibx}+e^{-ibx})
$$
and
$$
y_{2}=e^{a x}(e^{ibx}-e^{-ibx})
$$

By Euler formula, we have
$$
e^{ibx}= \cos b x+i\sin b x \quad\text{and}\quad  e^{-ibx}= \cos bx-i\sin bx

$$

Hence, we have
$$
\begin{align}
(e^{ibx}+e^{-ibx})=2\cos bx\quad \text{and}\quad (e^{ibx}-e^{-ibx})=2i\sin bx
\end{align}
$$

Thus, we have
$$
y_{1}=2e^{ax}\cos bx \quad \text{and}\quad y_{2}=2ie^{ax}\sin bx
$$
By superposition principle  $\frac{1}{2}y_{1}$ and $\frac{1}{2i}y_{2}$ are also solution for the $DE$, hence we have
$$
\begin{align}
y&=c_{1}e^{ax}\cos bx+c_{2}e^{ax}\sin bx \\
&=e^{ax}(c_{1}\cos bx+c_{2}\sin bx)
\end{align}
$$

> [!remark]
> If we didn't divide $y_{2}$ by $2i$ and let $C_{2}= 2ic_{2}$, then $c_{2}$ has to be imaginary to make $C_{2}\in \mathbb{R}$. Since the ODE is linear and homogeneous over $\mathbb{C}$, after dividing $2i$, we can restrict the final constant to be real number to produce real valued function.

5. Find the solution to the boundary-value problem $y ^ { \prime \prime } + 1 6 y = 0$ with the following conditions: 

a. $\begin{array} { r } { y ( 0 ) = 0 , y \left( \frac { \pi } { 2 } \right) = 0 } \end{array}$ 

1) First we find the general solution:
Solving auxiliary solution:
$$
\begin{align}
m^{2}+16&=0 \\
m^{2}&=-16 \\
m&= \pm 4i
\end{align}
$$

Hence, the general solution is
$$
y=c_{1}\cos 4x+c_{2}\sin 4x
$$
2) Substitute the boundary condition:
$$
\begin{align}
0&=c_{1} \cos 4(0)+c_{2}\sin 4(0) \\
0&=c_{1}
\end{align}
$$
and
$$
\begin{align}
0&=c_{1}\cos 4\left( \frac{\pi}{2} \right)+c_{2}\sin 4\left( \frac{\pi}{2} \right) \\
0&=c_{1}
\end{align}
$$
Hence the solution is
$$
y=c_{2} \sin 4x\quad \text{for }c_{2}\in \mathbb{R}
$$

b. $\begin{array} { r } { y ( 0 ) = 0 , y \left( \frac { \pi } { 8 } \right) = 0 } \end{array}$ 
Substitute the first boundary condition $y(0)=0$, we get
$c_{1}=0$.

The second condition:
$$
\begin{align}
0&=c_{1} \cos 4 \left( \frac{\pi}{8} \right)+c_{2} \sin 4 \left( \frac{\pi}{8} \right) \\
0&=c_{2}
\end{align}
$$

Hence, the solution is
$$
y=0
$$

c. $\begin{array} { r } { y ( 0 ) = 0 , y \left( \frac { \pi } { 2 } \right) = 1 } \end{array}$ 

Again with first condition we get $c_{1}=0$. Substitute second condition we get

$$
\begin{align}
1&= c_{1} \cos 4 \left( \frac{\pi}{2} \right)+c_{2} \sin 4\left( \frac{\pi}{2} \right) \\
1&=c_{1}
\end{align}
$$

Hence, the bvp have no solution.