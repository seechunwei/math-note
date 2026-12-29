		## Cauchy–Euler Equations

We consider the second-order Cauchy–Euler equation on the **interval of definition** $(0, \infty)$:
$$
ax^2 \frac{d^2y}{dx^2} + bx \frac{dy}{dx} + cy = g(x)
$$
Dividing by $ax^2$ puts it in standard form with $P(x) = \frac{b}{ax}$ and $Q(x) = \frac{c}{ax^2}$, which are undefined at $x = 0$. Restricting to $(0, \infty)$ keeps the coefficients continuous on a single connected interval.

---

## Homogeneous Cauchy-Euler equations

 Why We Try $y = x^m$ (Homogeneous Case)

For the homogeneous equation
$$
ax^2 y'' + bx y' + cy = 0 \qquad (x > 0),
$$
the substitution $y = x^m$ plays the exact same role that $y = e^{mx}$ plays for constant-coefficient equations.

### 1. The First-Order Building Block

| Equation Type | Building Block | Separating Variables | Resulting Form |
| :--- | :--- | :--- | :--- |
| Constant-coefficient | $y' = my$ | $\frac{dy}{y} = m\,dx \implies \ln y = mx + C$ | $y = Ce^{mx}$ |
| Cauchy–Euler | $xy' = my$ | $\frac{dy}{y} = \frac{m}{x}\,dx \implies \ln y = m\ln x + C$ | $y = Cx^m$ |

### 2. Why $x^m$ Cancels Out in the Second-Order DE

- In $ay'' + by' + cy = 0$, differentiating $y = e^{mx}$ gives a constant multiple of itself:
  $$y' = me^{mx}, \qquad y'' = m^2e^{mx}.$$
- In $ax^2y'' + bxy' + cy = 0$, each derivative drops the power of $x$ by $1$, and the $x$ (or $x^2$) in front raises it right back up:
  $$y = x^m, \qquad xy' = x\left(mx^{m-1}\right) = mx^m, \qquad x^2y'' = x^2\left(m(m-1)x^{m-2}\right) = m(m-1)x^m.$$

Substituting into the DE makes $x^m$ a common factor across every term:
$$
\bigl[am(m-1) + bm + c\bigr]x^m = 0.
$$
Since $x^m \neq 0$ on $(0, \infty)$, dividing it out reduces the differential equation to the quadratic **auxiliary (indicial) equation**:
$$
am(m-1) + bm + c = 0.
$$

> [!tip] Key Idea
> - For constant-coefficient ODEs, $\frac{d}{dx}$ turns $e^{mx}$ into a constant times itself.
> - For Cauchy–Euler ODEs, $x\frac{d}{dx}$ turns $x^m$ into a constant times itself.

### Three cases of solutions
Solving $am^{2}+(b-a)m+c=0$ leads to the following cases.

1) **Distinct roots**, $m_{1} \neq m_{2}$. The fundamental set of solutions is $\{ x^{m_{1}},x^{m_{2}} \}$, so the solution is 

$$
y=c_{1}x^{m_{1}}+c_{2}x^{m_{2}}=c_{1}y_{1}+c_{2}y_{2}
$$
2) **Repeated roots**, $m_{1}=m_{2}$. From the quadratic formula applied to $am^{2}+(b-a)m+c=0$:
$$
m = \frac{-(b-a) \pm \sqrt{(b-a)^{2}-4ac}}{2a}.
$$
For repeated roots, the discriminant $(b-a)^{2}-4ac = 0$, so the root is
$$
m_{1} = -\frac{b-a}{2a} = \frac{a-b}{2a}.
$$

One solution is $y_{1}=x^{m_{1}}$. The other solution $y_{2}$ can be obtained by reduction of order. 

First, we put the DE into standard form
$$
\begin{align}
ax^2 y'' + bx y' + cy &= 0 \qquad \\
y''+ \frac{bx}{ax^{2}}y+ \frac{c}{a}y&=0 \\
y''+ \frac{b}{ax}y+ \frac{c}{a}y&=0
\end{align}
$$

By [[4.2 Reduction of Order#^237d40]], we have
$$
\begin{align}
y_{2} &= y_{1} \int \frac{e^{-\int P(x)\,dx}}{y_{1}^{2}}\,dx \\
&= x^{m_{1}} \int \frac{e^{-\frac{b}{a}\ln x}}{x^{\frac{a-b}{a}}}\,dx \\
&= x^{\frac{a-b}{2a}} \int \frac{x^{-\frac{b}{a}}}{x^{1-\frac{b}{a}}}\,dx \\
&= x^{\frac{a-b}{2a}} \int x^{-1}\,dx \\
&= x^{\frac{a-b}{2a}}\ln x = x^{m_{1}}\ln x.
\end{align}
$$

The solution is therefore
$$
y=c_{1}x^{m_{1}}+c_{2}x^{m_{1}}\ln x=c_{1}y_{1}+c_{2}y_{2}
$$

3) **Complex roots**, $m_{1}=\overline{m_{2}}$.


For $m=\alpha\pm i\beta$, the two solutions are
$$
\begin{align}
x^{\alpha+i\beta}&=x^{\alpha}e^{i\beta \ln x}=x^{\alpha}[\cos(\beta \ln x)+i\sin(\beta \ln x)] \\
x^{\alpha-i\beta}&=x^{\alpha}e^{-i\beta \ln x}=x^{\alpha}[\cos(\beta \ln x)-i\sin(\beta \ln x)]
\end{align}
$$

> [!remark] Euler's formula:
> $$
> e^{i\theta}=\cos \theta+i\sin \theta
> $$

Add and subtract we get

$$
y_{1}=x^{\alpha}[2\cos(\beta \ln x)] \quad y_{2}=x^{\alpha}[2i\sin(\beta \ln x)]
$$

Hence, this solution form the fundamental set (ignore the 2 and $2i$) on $(0,\infty)$. Consequently, the general solution is 
$$
\begin{align}
y&=x^{\alpha}(c_{1}\cos(\beta \ln x)+c_{2}\sin(\beta \ln x))
\end{align}
$$


## Nonhomogeneous Cauchy-Euler equations

We use the same method from [[4.6 Variation of paramters]]:

$$
y_{p}= y_{1}\left( \int \frac{W_{1}}{W} \, dx  \right)+y_{2}\left( \int \frac{ W_{2}}{W} \, dx  \right)
$$

where,
$$W = \begin{vmatrix} y_1 & y_2 \\ y_1' & y_2' \end{vmatrix}, \qquad W_1 = \begin{vmatrix} 0 & y_2 \\ f(x) & y_2' \end{vmatrix} = -y_2 f(x), \qquad W_2 = \begin{vmatrix} y_1 & 0 \\ y_1' & f(x) \end{vmatrix} = y_1 f(x).$$

The difference from the constant-coefficient case is $y_{1}$ and $y_{2}$ in the complementary solution are now product of powers of $x$ and $\log$ and trigonometric functions.


### Example 6. 
Find the solution of 
$$
x^{2} \frac{d^{2}y}{dx^{2}}-2x \frac{dy}{dx}+2y=x\ln x
$$

**Solution**:

Find $y_{c}$ by solving the auxiliary equation obtained by substitute $y=x^{m}$ into the corresponding homogeneous equation
$$
\begin{align}
m(m-1)-2m+2&=0 \\
m^{2}-3m+2&=0 \\
(m-2)(m-1)&=0
\end{align}
$$

So the root is $m_{1}=2$ and $m_{2}=1$. Hence,
$$
y_{c}=c_{1}x+c_{2}x^{2}=c_{1}y_{1}+c_{2}y_{2}
$$

To use the variation-parameters formula, first write the equation in standard form:
$$
y''- \frac{2}{x}y'+ \frac{2}{x^{2}}y= \frac{\ln x}{x}
$$
So $f(x)= \frac{\ln x}{x}$, $y_{1}=x$ and $y_{2}=x^{2}$,  find $W_{1},W_{2},W$:

$$
\begin{align}
W_{1}&= \begin{vmatrix}
0 & y_{2} \\
\frac{\ln x}{x} & y_{2}'
\end{vmatrix} \\
&= -x^{2} \left( \frac{\ln x}{x} \right) \\
&=-x\ln x
\end{align}
$$
and
$$
\begin{align}
W_{2}&= \begin{vmatrix}
y_{1} & 0 \\
y_{1}' & \frac{\ln x}{x}
\end{vmatrix} \\
&= x \left( \frac{\ln x}{x} \right) \\
&=\ln x
\end{align}
$$
and
$$
\begin{align}
W&= \begin{vmatrix}
y_{1} & y_{2} \\
y_{1}' & y_{2}'
\end{vmatrix} \\
&= \begin{vmatrix}
x & x^{2} \\
1 & 2x
\end{vmatrix} \\
&=2x^{2}-x^{2} \\
&=x^{2}
\end{align}
$$

Let$y_{p}=y_{1}u_{1}+y_{2}u_{2}$.  Hence, 
$$
\begin{align}
u_{1}'&= \frac{W_{1}}{W} \\
&= -\frac{\ln x}{x} \\
u_{1}&= \int -\frac{\ln x}{x} \, dx  \\
&= - \frac{(\ln x)^{2}}{2}
\end{align}
$$
and
$$
\begin{align}
u_{2}'&= \frac{W_{2}}{W} \\
&= \frac{\ln x}{x^{2}} \\
u_{2}&= \int  \frac{\ln x}{x^{2}} \, dx  
\end{align}
$$
Let $u=\ln x\implies u'= \frac{1}{x}$ and $v'=\frac{1}{x^{2}}\implies v=-\frac{1}{x}$. Integration by parts, we have
$$
\begin{align}
u_{2}&= \frac{-\ln x}{x}- \int  \frac{1}{x}\left( -\frac{1}{x} \right) \, dx  \\
&= -\frac{\ln x}{x}+ \int \frac{1}{x^{2}} \, dx  \\
&= -\frac{\ln x}{x}- \frac{1}{x}
\end{align}
$$

Hence,
$$
\begin{align}
y_{p}&= x\left( -\frac{(\ln x)^{2}}{2} \right)+x^{2}\left( -\frac{\ln x}{x}- \frac{1}{x} \right) \\
&=-\frac{1}{2}x(\ln x)^{2}-x\ln x-x
\end{align}
$$

Hence,
$$
y=c_{1}x+c_{2}x^{2}-\frac{1}{2}x(\ln x)^{2}-x\ln x-x
$$

Ignore the integral constant $c$, because it will be absorbed eventually to the $y_{c}$.

## Reduction to constant coefficients

A Cauchy–Euler equation can always be rewritten as a linear differential equation with constant coeﬀicients by using the substitution
$$
x=e^{t}\quad (t=\ln x)
$$
This can be seen from the solution of Cauchy-Euler equation

Substituting $t = \ln x$ (so $e^{mt} = x^m$) directly translates every constant-coefficient solution into a Cauchy–Euler solution:

| **Root case of $am^{2}+(b-a)m+c=0$** | **Constant-coeff solution (in t)**                            | **Replace t=lnx (in x)**                                        |
| ------------------------------------ | ------------------------------------------------------------- | --------------------------------------------------------------- |
| **Distinct** ($m_1 \neq m_2$)        | $c_1 e^{m_1 t} + c_2 e^{m_2 t}$                               | $c_1 x^{m_1} + c_2 x^{m_2}$                                     |
| **Repeated** ($m_1 = m_2$)           | $c_1 e^{m_1 t} + c_2\, t\, e^{m_1 t}$                         | $c_1 x^{m_1} + c_2\, x^{m_1}\ln x$                              |
| **Complex** ($\alpha \pm i\beta$)    | $e^{\alpha t}\bigl[c_1\cos(\beta t) + c_2\sin(\beta t)\bigr]$ | $x^\alpha\bigl[c_1\cos(\beta\ln x) + c_2\sin(\beta\ln x)\bigr]$ |

### The operator identities behind $x=e^{t}$

We know that $t=\ln x\implies \frac{dy}{dx}= \frac{1}{x}$. Hence, by viewing $t$ as the intermediate variable we can use chain rule to get

$$
\begin{align}
\frac{dy}{dx}&= \frac{dy}{dt} \frac{dt}{dx} \\
&= \frac{dy}{dt} \frac{1}{x} \\
x\frac{dy}{dx}&= \frac{dy}{dt}
\end{align}
$$

and
$$
\begin{align}
x^{2} \frac{d^{2}y}{dx^{2}}&= x^{2} \frac{d}{dx}\left( \frac{dy}{dx} \right) \\
&=x^{2} \frac{d}{dx}\left( \frac{1}{x} \frac{dy}{dt} \right) \\
&=x^{2}\left[ \underbrace{\left(-\frac{1}{x^2}\right)\frac{dy}{dt}}_{\text{derivative of } 1/x} + \underbrace{\frac{1}{x}\left(\frac{d^2y}{dt^2}\cdot\frac{dt}{dx}\right)}_{\text{chain rule on } dy/dt} \right] \\ &=x^{2} \left[ -\frac{1}{x^2}\frac{dy}{dt} + \frac{1}{x^2}\frac{d^2y}{dt^2} \right] \\
&= -\frac{dy}{dt}+ \frac{d^{2}y}{dt^{2}}
\end{align}
$$
Therefore by substitution,

$$
\begin{align}
ax^{2}y''+bxy'+cy&=a\left( -\frac{dy}{dt}+ \frac{d^{2}y}{dt^{2}} \right)+b \left( \frac{dy}{dt} \right)+cy \\
&=a \frac{d^{2}y}{dt^{2}}+ (b-a) \frac{dy}{dt}+cy
\end{align}
$$
which is a constant-coefficient equation in $t$, and its characteristic equation $am^{2}+(b-a)m+c=0$ is exactly the Cauchy-Euler auxiliary equation. Hence, the three cases of the Cauchy-Euler method are just the constant-coefficient cases written in the variable $t=\ln x$.

### Example 7
Consider

$$
x^{2} \frac{d^{2}y}{dx^{2}}-2x \frac{dy}{dx}+2y=x\ln x
$$

**Solution**:
Let $x=e^{t}$  Hence, we have $\frac{dx}{dt}=e^{t}=x$. By viewing $x$ as the intermediate variable and using chain rule we have
$$
\begin{align}
\frac{dy}{dt}= \frac{dy}{dx}\cdot \frac{dx}{dt}=  \frac{dy}{dx}\cdot x
\end{align}
$$
And 
$$
\begin{align}
\frac{d^{2}y}{dt^{2}}&= \frac{d}{dt}\left( \frac{dy}{dt} \right) \\
&=\frac{d}{dt}\left( x \frac{dy}{dx} \right) \\
&= \frac{dx}{dt} \frac{dt}{dx}+ x \frac{d^{2}y}{dx^{2}} \frac{dx}{dt} \\
&= x \frac{dy}{dx}+ x^{2} \frac{d^{2}y}{dx^{2}} \\
&= \frac{dy}{dt}+x^{2} \frac{d^{2}y}{dx^{2}} \\
x^{2} \frac{d^{2}y}{dx^{2}}&= \frac{d^{2}y}{dt^{2}} -\frac{dy}{dt}
\end{align}
$$

Substituting into the DE, we get

$$
\begin{align}
\frac{d^{2}y}{dt^{2}} -\frac{dy}{dt}-2 \frac{dy}{dt}+2y=te^{t}
\end{align}
$$
The last equation is a nonhomogeneous linear second-order differential equation with constant coefficients.

> [!remark] Two equivalent approaches (w.r.t. $x$ vs. w.r.t. $t$)
> Both derivations above produce the **exact same** operator identities—$x\frac{dy}{dx} = \frac{dy}{dt}$ and $x^2\frac{d^2y}{dx^2} = \frac{d^2y}{dt^2} - \frac{dy}{dt}$—because $x = e^t$ and $t = \ln x$ are inverse functions on $(0, \infty)$:
>
> | Approach | Intermediate variable | Differentiate w.r.t. | Key derivative | First-order identity |
> | :--- | :--- | :--- | :--- | :--- |
> | **Operator identities** | $t = \ln x$ | $x$ | $\dfrac{dt}{dx} = \dfrac{1}{x}$ | $\dfrac{dy}{dx} = \dfrac{dy}{dt}\cdot\dfrac{1}{x} \implies x\dfrac{dy}{dx} = \dfrac{dy}{dt}$ |
> | **Example 7** | $x = e^t$ | $t$ | $\dfrac{dx}{dt} = e^t = x$ | $\dfrac{dy}{dt} = \dfrac{dy}{dx}\cdot x \implies x\dfrac{dy}{dx} = \dfrac{dy}{dt}$ |
>
> Either way, you are applying the chain rule to the same relationship $y(x) = y(e^t)$; the only difference is whether you start from the $x$-side (to match the original DE directly) or from the $t$-side (and solve for $x^2\frac{d^2y}{dx^2}$ at the end).

Solution continue:
Now we have constant-coefficient ODE:
$$
y''-3y'+2y= te^{t} \tag*{(1)}
$$

Find $y_{c}$:
Solve the auxiliary equation
$$
\begin{align}
m^{2}-3m+2&=0 \\
(m-2)(m-1)&=0
\end{align}
$$
Hence, $m_{1}=2$ and $m_{2}=1$. Thus,
$$
y_{c}=c_{1}e^{t}+c_{2}e^{2t}
$$

By undetermined coefficient method, it suggests the particular solution is in the form of $(At+B)e^{t}$, but since $e^{t}$ already appear in $y_{c}$, it follow that we can multiply $t$ and get
$$
y_{p}=t(At+B)e^{t}=(At^{2}+Bt)e^{t}
$$

By ![[4.2 Reduction of Order#^648aa7]]
Let $\mu(t)=At^{2}+Bt$, then
$$
\begin{align}
L(D)[\mu(t)e^{t}]&=e^{t}L(D+1)[u(t)]
\end{align}
$$

We know that
$$
\begin{align}
L(D)&=D^{2}-3D+2 \\
L(D+1)&= (D+1)^{2}-3(D+1)+2 \\
&=D^{2}+2D+1-3D-3+2 \\
&=D^{2}-D
\end{align}
$$

Hence,
$$
\begin{align}
e^{t}(D^{2}-D)[u] &=te^{t} \\
u''(t)-u'(t)&=t \\
2A-(2At+B)&=t \\
-2At+(2A-B)&=t
\end{align}
$$
Compare the coefficient, we get
$$
\begin{align}
-2A&=1 \\
A&= - \frac{1}{2}
\end{align}
$$
and
$$
\begin{align}
2A-B&=0 \\
-1-B&=0 \\
B&= -1
\end{align}
$$
Hence, 
$$
y_{p}=\left( -\frac{1}{2}t^{2}-t \right)e^{t}
$$
Hence, the solution for the constant-coefficient ODE (1) is
$$
\begin{align}
y&=y_{c}+y_{p} \\
&= c_{1}e^{t}+c_{2}e^{2t} + \left( -\frac{1}{2}t^{2}-t \right)e^{t}
\end{align}
$$
Substitute back $e^{t}=x$ and $t= \ln x$, we get
$$
y= c_{1}x+c_{2}x^{2}+\left( -\frac{1}{2}(\ln x)^{2}- \ln x \right)x
$$


|**Method**|**Standard form needed**|**Why**|
|---|---|---|
|**Integrating factor** (1st-order linear)|$y' + P(x)y = f(x)$|Need the true $P(x)$ for $\mu = e^{\int P(x)\,dx}$|
|**Reduction of order**|$y'' + P(x)y' + Q(x)y = 0$|Need the true $P(x)$ for $e^{-\int P(x)\,dx}$|
|**Variation of parameters**|$y'' + P(x)y' + Q(x)y = f(x)$|Need $f(x) = g(x)/a_2(x)$ for $W_1, W_2$|
|**Classifying singular points**|$y'' + P(x)y' + Q(x)y = 0$|Check analyticity of $(x-x_0)P$ and $(x-x_0)^2Q$|
|**Indicial equation shortcut**|$y'' + P(x)y' + Q(x)y = 0$|Need $p_0 = \lim xP(x)$, $q_0 = \lim x^2Q(x)$|
