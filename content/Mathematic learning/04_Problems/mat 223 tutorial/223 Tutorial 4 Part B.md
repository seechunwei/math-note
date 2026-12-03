1. Solve the initial-value problem 

$$
\frac {d ^ {2} y}{d x ^ {2}} + y = 0, y (0) = 2, y ^ {\prime} (0) = 3
$$

Solve the auxiliary equation:
$$
\begin{align}
m^{2}+1&=0 \\
m&=\pm i
\end{align}
$$
Hence, it follow the general solution is
$$
\begin{align}
y=c_{1} \cos x+c_{2} \sin x
\end{align}
$$
Substitute $y(0)=2$:
$$
\begin{align}
2&=c_{1} \cos(0)+c_{2} \sin(0) \\
c_{1}&=2
\end{align}
$$
Substitute $y'(0)=3$:
Note that
$$
\begin{align}
y'&=-c_{1}\sin x+c_{2}\cos x \\
3&= -2\sin(0)+c_{2}\cos(0) \\
c_{2}&=3
\end{align}
$$
Hence, the solution of the IVP is
$$
y=2\cos x+3\sin x
$$

2. Solve the boundary-value problem 

$$
\frac {d ^ {2} y}{d x ^ {2}} + 2 \frac {d y}{d x} + y = 0, y (0) = 1, y (1) = 3
$$
Solve the auxiliary equation:
$$
\begin{align}
m^{2}+2m+1&=0 \\
(m+1)^{2}&=0 \\
m&=-1
\end{align}
$$
Hence, the general solution is
$$
\begin{align}
y=c_{1}e^{-x}+c_{2} xe^{-x}
\end{align}
$$
Substitute $y(0)=1$:
$$
\begin{align}
1&= c_{1}+c_{2}0(1) \\
c_{1}&=1
\end{align}
$$

Substitute $y(1)=3$:
$$
\begin{align}
3&=e^{-1}+c_{2}e^{-1} \\
&=e^{-1}(1+c_{2}) \\
1+c_{2}&=3e \\
c_{2}&=3e-1
\end{align}
$$
Hence, the solution for the BVP is
$$
y=e^{-x}+(3e-1)xe^{-x}
$$


3. Solve the following differential equations: 

a) $y ^ { \prime \prime } - y ^ { \prime } - 2 y = 4 x ^ { 2 }$ 

Find $y_{c}$:
Solve auxiliary equation:
$$
\begin{align}
m^{2}-m-2&=0 \\
(m-2)(m+1)&=0
\end{align}
$$
Hence, $m_{1}=2$ and $m_{2}=-1$, it follow that
$$
y_{c}=c_{1}e^{2x}+c_{2}e^{-x}
$$

Note that the coefficient of the DE is all constant.
Since $g(x)=4x^{2}$. By undetermined coefficient method,
$$
y_{p}=Ax^{2}+Bx+C
$$
.Hence, we have
$$
\begin{align}
y'_{p}&=2Ax+B \\
y_{p}''&=2A
\end{align}
$$
Substitute into the DE, we have
$$
\begin{align}
2A-(2Ax+B)-2(Ax^{2}+Bx+C)&=4x^{2} \\
-2Ax^{2}+(-2A-2B)x+(2A-B-2C)&=4x^{2}
\end{align}
$$
Hence, 
$$
-2A=4\implies A= -2
$$
$$
\begin{align}
-2A-2B&=0 \\
4-2B&=0 \\
B&=2
\end{align}
$$
$$
\begin{align}
2A-B-2C&=0 \\
-4-2-2C&=0 \\
-2C&=6 \\
C&=-3
\end{align}
$$
Therefore,
$$
y_{p}=-2x^{2}+2x-3
$$

Hence, the general solution is
$$
y=c_{1}e^{2x}+c_{2}e^{-x}-2x^{2}+2x-3
$$

b) $\frac {d ^ {2} y}{d x ^ {2}} = 9 x ^ {2} + 2 x - 1$

$$
\begin{align}
y''&=9x^{2}+2x-1 \\
y'&=\int 9x^{2}+2x-1 \, dx  \\
&=3x^{3}+x^{2}-x+c_{1} \\
y&=\int  3x^{3}+x^{2}-x+c_{1}  \, dx  \\
&=\frac{3}{4}x^{4}+ \frac{1}{3}x^{3}- \frac{1}{2}x^{2}+c_{1}x+c_{2}
\end{align}
$$

> [!remark]
>When the coefficient is constant and if $y$ does not appear, then we can just use direct integration or substitution to solve the DE

4. Solve the following differential equations: 

a) $\ddot {x} - 2 \dot {x} - 3 x = e ^ {2 t}$

Find $y_{c}$:
Solve the auxiliary equation:
$$
\begin{align}
m^{2}-2m-3&=0 \\
(m+1)(m-3)&=0
\end{align}
$$
Hence, $m_{1}=-1$ and $m_{2}=3$, it follow that
$$
x_{c}=c_{1}e^{-t}+c_{2}e^{3t}
$$

Find $y_{p}$:
Note that the coefficient of the DE is all constant. Since $g(t)=e^{2t}$, by undetermined coefficient
$$
\begin{align}
x_{p}&=Ae^{2t} \\
x_{p}'&=2Ae^{2t} \\
x_{p}''&=4Ae^{2t}
\end{align}
$$

Substitute into the DE:
$$
\begin{align}
4Ae^{2t}-2(2Ae^{2t})-3(Ae^{2t})&=e^{2t} \\
e^{2t}(4A-4A-3A)&=e^{2t}  \\
-3A&=1 \\
A&= -\frac{1}{3}
\end{align}
$$
Hence.
$$
x_{p}= -\frac{1}{3}e^{2t}
$$
and
$$
x=c_{1}e^{-t}+c_{2}e^{3t} -\frac{1}{3}e^{2t}
$$

b) $\ddot {x} - 2 \dot {x} - 3 x = 3 t ^ {2} + 4 t - 5$

Find $y_{c}$: from part a) 
$$
x_{c}= c_{1}e^{-t}+c_{2}e^{3t}
$$
Find $y_{p}$:
By undetermined coefficient, it follow that
$$
\begin{align}
x_{p}&=At^{2}+Bt+C \\
x_{p}'&= 2At+B \\
x_{p}''&=2A
\end{align}
$$

By substitution,
$$
\begin{align}
2A-2(2At+B)-3(At^{2}+Bt+C)&=3t^{2}+4t-5 \\
-3At^{2}+(-4A-3B)t+(2A-2B-3C)&=3t^{2}+4t-5
\end{align}
$$

Hence, 
For $t^{2}$:
$$
\begin{align}
-3A=3\implies A=-1
\end{align}
$$
$t$:
$$
\begin{align}
-4A-3B&=4 \\
B&=0
\end{align}
$$
constant:
$$
\begin{align}
2A-2B-3C&=-5 \\
-2-3C&=-5 \\
-3C&=-3 \\
C&=1
\end{align}
$$
Hence,
$$
x_{p}=-t^{2}+1
$$
Therefore,
$$
x= c_{1}e^{-t}+c_{2}e^{3t}-t^{2}+1
$$

c) $\ddot {x} - 2 \dot {x} - 3 x = 5 \cos 2 t$

Form part (a), we know that
$$
x_{c}= c_{1}e^{-t}+c_{2}e^{3t}
$$

Find $x_{p}$:
Since $g(t)=5\cos 2t$, by undetermined coefficient method,
$$
\begin{align}
x_{p}&=A\cos 2t+B\sin 2t \\
x_{p}'&=-2A\sin 2t+2B\cos 2t \\
x_{p}''&=-4A \cos 2t-4B \sin 2t
\end{align}
$$

Substitute into the DE
$$
\begin{align}
-4A \cos 2t-4B \sin 2t-2(-2A\sin 2t+2B\cos 2t)-3(A\cos 2t+B\sin 2t )&=5\cos 2t \\
(-4A-4B-3A)\cos 2t+(-4B+4A-3B)\sin 2t&=5 \cos 2t
\end{align}
$$

Hence,
$$
\begin{align}
-7A-4B&=5 \tag*{(1)}\\
-7B+4A&=0 \tag*{(2)}
\end{align}
$$

From (1): we have
$$
A= \frac{5+4B}{-7}
$$
Substitute into (2):
$$
\begin{align}
-7B+4\left( \frac{5+4B}{-7} \right)&=0 \\
-49B+20+16B&=0 \\
-33B&=-20 \\
B&= \frac{20}{33}
\end{align}
$$
and
$$
\begin{align}
A&= \frac{5+4\left( \frac{20}{33} \right)}{-7}= -\frac{35}{33}
\end{align}
$$
Hence,
$$
x_{p}=-\frac{35}{33}\cos 2t+ \frac{20}{33}\sin 2t
$$
Therefore,
$$
y= c_{1}e^{-t}+c_{2}e^{3t}-\frac{35}{33}\cos 2t+ \frac{20}{33}\sin 2t
$$

d) $\ddot {x} - 2 \dot {x} - 3 x = e ^ {2 t} + 3 t ^ {2} + 4 t - 5 + 5 \cos 2 t$

By superposition principle for nonhomogeneous DE, we know that 
$$
x_{p}=-\frac{1}{3}e^{2t}-t^{2}+1-\frac{35}{33}\cos 2t+ \frac{20}{33}\sin 2t
$$
Hence, 
$$
y= c_{1}e^{-t}+c_{2}e^{3t}-\frac{1}{3}e^{2t}-t^{2}+1-\frac{35}{33}\cos 2t+ \frac{20}{33}\sin 2t
$$

> [!remark]
> This tutorial didn't examine the multiplication rule

5. Find solutions to the following differential equations:

a) $\frac {d ^ {2} y}{d x ^ {2}} - 2 \frac {d y}{d x} + y = \frac {e ^ {x}}{x}$

Find $y_{c}$:
$$
\begin{align}
m^{2}-2m+1&=0 \\
(m-1)^{2}&=0 \\
m&=1
\end{align}
$$
Hence, 
$$
y_{c}=c_{1}e^{x}+c_{2}xe^{x}
$$

Since $g(x)= \frac{e^{x}}{x}$, hence we cannot use undetermined coefficient method, we need to use variation of parameter.

Let $y_{1}=e^{x}\implies y_{1}'=e^{x}$ and let $y_{2}=xe^{x}\implies y_{2}'=xe^{x}+e^{x}$

Evaluate $W(y_{1},y_{2})$:
$$
\begin{align}
W(y_{1},y_{2})&= \begin{vmatrix}
e^{x} & xe^{x} \\
e^{x} & xe^{x}+e^{x}
\end{vmatrix} \\
&=  (xe^{2x}+e^{2x})-(xe^{2x}) \\
&=e^{2x}
\end{align}
$$

By identifying $f(x)= \frac{e^{x}}{x}$, evaluate $W_{1}$ and $W_{2}$:
$$
\begin{align}
W_{1}&= \begin{vmatrix}
0 & xe^{x} \\
\frac{e^{x}}{x} & xe^{x}+e^{x}
\end{vmatrix} \\
&=-e^{2x}
\end{align}
$$
and
$$
\begin{align}
W_{2}&= \begin{vmatrix}
e^{x} & 0 \\
e^{x} & \frac{e^{x}}{x}
\end{vmatrix} \\
&=\frac{e^{2x}}{x}
\end{align}
$$

Hence,
$$
\begin{align}
u_{1}'&= \frac{W_{1}}{W} \\
&= \frac{-e^{2x}}{e^{2x}} \\
&=-1
\end{align}
$$
and
$$
\begin{align}
u_{2}'&= \frac{W_{2}}{W} \\
&= \frac{1}{x}
\end{align}
$$

Integrating $u_{1}'$ and $u_{2}'$:
$$
\begin{align}
u_{1}=-x \quad  u_{2}=\ln \lvert x \rvert
\end{align}
$$
Hence, 
$$
y_{p}=-xe^{x}+ xe^{x}\ln \lvert x \rvert 
$$
Note that the first term appear in $y_{c}$, hence
$$
y=c_{1}e^{x}+C_{2}xe^{x}+xe^{x}\ln \lvert
$$
where $C_{2}=c_{2}-1$

b) $x ^ {2} \frac {d ^ {2} y}{d x ^ {2}} - 2 x \frac {d y}{d x} + 2 y = x \ln x, y _ {1} = x, y _ {2} = x ^ {2}.$

Given
$$
y_{c}=c_{1}x+c_{2}x^{2}
$$

Evaluate $W(y_{1},y_{2})$:
$$
\begin{align}
W(y_{1},y_{2})&= \begin{vmatrix}
x & x^{2} \\
1 & 2x
\end{vmatrix} \\
&=2x^{2}-x^{2} \\
&=x^{2}
\end{align}
$$

**We need to divide DE by $x^{2}$** and thus identifying $f(x)=\frac{\ln x}{x}$, evaluate $W_{1}$ and $W_{2}$:
$$
\begin{align}
W_{1}&=\begin{vmatrix}
0 & x^{2} \\
\frac{\ln x}{x} & 2x
\end{vmatrix} \\
&=-x^{}\ln x
\end{align}
$$
and
$$
\begin{align}
W_{2}&= \begin{vmatrix}
x & 0 \\
1 & \frac{\ln x}{x}
\end{vmatrix} \\
&=\ln x
\end{align}
$$

Hence, find $u_{1}'$ and $u_{2}'$:
$$
\begin{align}
u_{1}'&= \frac{W_{1}}{W} \\
&=-\frac{\ln x}{x}
\end{align}
$$
and
$$
\begin{align}
u_{2}'&= \frac{W_{2}}{W} \\
&=\frac{\ln x}{x^{2}}
\end{align}
$$

Integrating $u_{1}'$ we get
$$
\begin{align}
u_{1}&= -\frac{(\ln x)^{2}}{2}
\end{align}
$$
by substitution.

Integrating $u_{2}'$:
$$
\begin{align}
u_{2}=\int  \frac{\ln x}{x^{2}} \, dx 
\end{align}
$$
Let $u=\ln x\implies du= \frac{1}{x}$ and $dv= \frac{1}{x^{2}}\implies v= -\frac{1}{x}$. By integration by part we have
$$
\begin{align}
u_{2}&= -\frac{\ln x}{x}-\int \frac{1}{x}\cdot -\frac{1}{x} \, dx  \\
&= -\frac{\ln x}{x}- \frac{1}{x} \\
&=- \frac{\ln x+1}{x}
\end{align}
$$
Hence,
$$
\begin{align}
y_{p}&= -\frac{(\ln x)^{2}}{2}x-\frac{\ln x+1}{x}x^{2} \\
&=- \frac{x(\ln x)^{2}}{2}- x(\ln x+1) \\
&= \frac{x(-(\ln x)^{2}-2\ln x)}{2}-x
\end{align}
$$
Therefore,
$$
y=C_{1}x+c_{2}x^{2}+\frac{x(-(\ln x)^{2}-2\ln x)}{2}
$$
where $C_{1}=c_{1}-1$.


