1. By using Euler's method with $h = 0.1$ and $y(0) = 1$, find $y(0.5)$ for the following differential equations:

a) $y' = y^{2} + 1$

$$
y_{n+1}=y_{n}+hf(x_{n},y_{n})
$$
Given $h=0.1, x_{0}=0,y_{0}=1$, find $y_{1}$:
$$
\begin{align}
y_{1}&=1+0.1f(0,1) \\
&=1+0.1(1^{2}+1) \\
&=1.2
\end{align}
$$

$x_{1}=0.1,y_{1}=1.2$, find $y_{2}$:
$$
\begin{align}
y_{2}&=1.2+0.1f(0.1,1.2) \\
&=1.2+0.1(2.44) \\
&=1.444
\end{align}
$$

$x_{2}=0.2,y_{2}=1.444$, find $y_{3}$:
$$
\begin{align}
y_{3}&=1.444+0.1f(0.2,1.444) \\
&=1.753
\end{align}
$$
$x_{3}=0.3,y_{3}=1.753$, find $y_{4}$:
$$
\begin{align}
y_{4}&=1.753+0.1f(0.3,1.753) \\
&=2.16
\end{align}
$$
$x_{4}=0.4,y_{4}=2.16$, find $y_{5}$:
$$
\begin{align}
y_{5}&=2.16+0.1f(0.4,2.16) \\
y(0.5)&=2.727
\end{align}
$$

b) $y' = -y + x + 2$

$$
y_{n+1}=y_{n}+hf(x_{n},y_{n})
$$
$x_{0}=0,y_{0}=1,h=0.1$, find $y_{1}$:
$$
\begin{align}
y_{1}&=1+0.1f(0,1) \\
&=1.1
\end{align}
$$
$x_{1}=0.1,y_{1}=1.1$. find $y_{2}$:
$$
\begin{align}
y_{2}&=1.1+0.1f(0.1,1.1) \\
&=1.2
\end{align}
$$

Note that it follow a pattern $y_{n}=1+n(0.1)$. Hence $y_{5}=y(0.5)=1.5$

2. For the IVP

$y' + 2y = 2 - e^{-4x}, \quad y(0) = 1$

use Euler's method with the step size $h = 0.1$ to find approximate values of the solution at $x = 0.1, 0.2, 0.3, 0.4$, and $0.5$. Compare them to the exact values of the solution at these points.

Find analytic solution:

Integrating factor:
$$
e^{\int P(x) \, dx }=e^{\int 2 \, dx }=e^{2x}
$$
Multiplying by $e^{2x}$:
$$
\begin{align}
\frac{d}{dx}(ye^{2x})&=2e^{2x}- e^{-2x} \\
ye^{2x}&= e^{2x}+ \frac{1}{2}e^{-2x}+c \\
y&=1+ \frac{1}{2}e^{-4x}+ \frac{c}{e^{2x}}
\end{align}
$$
Substitute $y(0)=1$:
$$
\begin{align}
1&=1+\frac{1}{2}e^{0}+ce^{0} \\
1&=1+\frac{1}{2}+c \\
c&=-\frac{1}{2}
\end{align}
$$
Hence,
$$
y(x)=1+\frac{1}{2}e^{-4x}-\frac{1}{2}e^{-2x}
$$

Euler Method:
$$
y_{n+1}=y_{n}+hf(x_{n},y_{n})
$$
and note that
$$
f(x,y)= 2-e^{-4x}-2y
$$
$x_{0}=0,y_{0}=1,h=0.1$, find $y_{1}$:
$$
\begin{align}
y_{1}&= 1+0.1f(0,1) \\
&= 0.9
\end{align}
$$
$x_{1}=0.1,y_{1}=0.9,h=0.1$, find $y_{2}$:
$$
\begin{align}
y_{2}&=0.9+0.1f(0.1,0.9) \\
&=0.853
\end{align}
$$
$x_{2}=0.2,y_{2}=0.853,h=0.1$, find $y_{3}$:
$$
\begin{align}
y_{3}&=0.853+0.1f(0.2,0.853) \\
&=0.837
\end{align}
$$
$x_{3}=0.3,y_{3}=0.837$, find $y_{4}$:
$$
\begin{align}
y_{4}&=0.837+0.1f(0.3,0.837) \\
&=0.839
\end{align}
$$
$x_{4}=0.4,y_{4}=0.839$, find $y_{5}$:
$$
\begin{align}
y_{5}&=0.839+0.1f(0.4,0.839) \\
&=0.851
\end{align}
$$

Comparison with exact values:

| $x$ | Euler $y_n$ | Exact $y(x)$ | Absolute Error |
| :---: | :---: | :---: | :---: |
| $0.1$ | $0.900$ | $0.926$ | $0.026$ |
| $0.2$ | $0.853$ | $0.890$ | $0.037$ |
| $0.3$ | $0.837$ | $0.876$ | $0.039$ |
| $0.4$ | $0.839$ | $0.876$ | $0.037$ |
| $0.5$ | $0.851$ | $0.884$ | $0.033$ |


3. Repeat question (2), only this time give the approximations at $x = 1$, $x = 2$, and $x = 3$. Use $h = 0.05$ and $h = 0.005$ for the approximations. What can you say from these variations? (Note: You are advised to use any Mathematical Programming Package)

Using Euler's method on $y' = 2 - e^{-4x} - 2y$ with $y(0) = 1$ and exact solution $y(x) = 1 + \frac{1}{2}e^{-4x} - \frac{1}{2}e^{-2x}$:

| $x$ | Exact $y(x)$ | Euler ($h = 0.05$) | Abs. Error ($h = 0.05$) | Euler ($h = 0.005$) | Abs. Error ($h = 0.005$) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $1$ | $0.941490$ | $0.936470$ | $0.005020$ | $0.940996$ | $0.000494$ |
| $2$ | $0.991010$ | $0.991113$ | $0.000103$ | $0.991014$ | $0.000004$ |
| $3$ | $0.998764$ | $0.998898$ | $0.000134$ | $0.998776$ | $0.000013$ |

Observations:
- **First-order convergence ($O(h)$):** Reducing $h$ by a factor of $10$ (from $0.05$ to $0.005$) reduces the absolute error by roughly a factor of $10$ (e.g., at $x = 1$ from $0.005020$ to $0.000494$).
- **Error decays as $x$ increases:** Because $e^{-4x}$ and $e^{-2x}$ decay to $0$, the exact solution flattens toward the horizontal asymptote $y = 1$, so linear tangent steps become much more accurate.
- **Accuracy vs. effort:** Smaller $h$ yields better accuracy at the cost of $10\times$ more steps ($n = 200, 400, 600$ vs. $20, 40, 60$).
- **Sign change in error:** Euler underestimates at $x = 1$, then slightly overshoots at $x = 2$ and $x = 3$ as the concavity of the exact curve flips while approaching $y = 1$.

```python
import math

def f(x, y):
    return 2.0 - math.exp(-4.0 * x) - 2.0 * y

def exact(x):
    return 1.0 + 0.5 * math.exp(-4.0 * x) - 0.5 * math.exp(-2.0 * x)

def euler(h, targets_x):
    x, y = 0.0, 1.0
    target_steps = {tx: round(tx / h) for tx in targets_x}
    results = {}
    for n in range(1, max(target_steps.values()) + 1):
        y = y + h * f(x, y)
        x = n * h
        for tx, step in target_steps.items():
            if n == step:
                results[tx] = y
    return results

for h in [0.05, 0.005]:
    res = euler(h, [1, 2, 3])
    print(f"h = {h}:")
    for tx in [1, 2, 3]:
        ex = exact(tx)
        print(f"  x={tx}: Euler={res[tx]:.6f}, Exact={ex:.6f}, Err={abs(ex - res[tx]):.6f}")
```

4. Find the approximate solutions accurate up to four decimal places using Modified Euler's method by solving the IVP

$$ {\frac {d y}{d x}} = - 2 x y ^ {2}, y (0) = 1 $$

with step length $\Delta x = \frac{1}{5}$ on the interval $\left[ 0 , \frac{4}{5} \right]$

Improved euler method:
$$
y_{n+1}= y_{n}+ \frac{1}{2}h (f_{n}+ f(x_{n+1},y_{n}+hf(x_{n},y_{n})))
$$

Find the predictor for $y_{1}$:
$x_{0}=0,y_{0}=1,,h= \frac{1}{5}$:
$$
\begin{align}
y_{1}^{*}&= 1+0.2f(0,1) \\
&=1
\end{align}
$$
and thus
$$
\begin{align}
f(0.2,1)= -\frac{2}{5}
\end{align}
$$
Hence,
$$
\begin{align}
y_{1}&= 1+ \frac{0.2}{2}\left( 0- \frac{2}{5} \right) \\
&=0.96 
\end{align}
$$

Find the predictor for $y_{2}$:
$x_{1}=0.2,y_{1}=0.96,h = \frac{1}{5}$:
$$
\begin{align}
y_{2}^{*}&= 0.96+0.2f(0.2,0.96) \\
&=0.8863
\end{align}
$$
Hence,
$$
\begin{align}
f(0.4,0.8863)&= -0.6284
\end{align}
$$
and
$$
f(0.2,0.96)=-0.3686
$$
Hence,
$$
\begin{align}
y_{2}&=0.96+ \frac{0.2}{2}(-0.3686-0.6284) \\
&=0.8603
\end{align}
$$
Find the predictor for $y_{3}$:
$x_{2}=0.4,y_{2}=0.8603,h=0.2$:

$$
\begin{align}
y_{3}^{*}&=0.8603+ 0.2f(0.4,0.8603) \\
&=0.7419
\end{align}
$$

Hence,
$$
f(0.6,0.7419)=-0.6605
$$
and
$$
f(0.4,0.8603)=-0.5921
$$
Hence,
$$
\begin{align}
y_{3}&= 0.8603+ \frac{0.2}{2}(-0.6605-0.5921) \\
&=0.735
\end{align}
$$

Find the predictor for $y_{4}$:
$x_{3}=0.6,y_{3}=0.735,h=0.2$:
$$
\begin{align}
y_{4}^{*}&=0.735+ 0.2f(0.6,0.735) \\
&=0.6053
\end{align}
$$
Hence,
$$
f(0.8,0.6053)=-0.5862
$$
and
$$
f(0.6,0.735)=-0.6483
$$
Hence,
$$
\begin{align}
y_{4}&= 0.735+ \frac{0.2}{2} (-0.6483-0.5862) \\
y(0.8)&=0.6116
\end{align}
$$

5. Use the Modified Euler's method to solve

$y' = y^{2} + 1, \quad y(0) = 0$

on the interval $[0, 0.5]$ with $h = 0.1$

6. By using the Fourth Order Runge-Kutta method, solve the initial value problem

$$ {\frac {d y}{d x}} = - 2 y + x + 4, \quad y (0) = 1 $$

to obtain $y(0.2)$ using $\Delta x = 0.2$.

$$
y_{n+1}=y_{n}+ \frac{h}{6}(k_{1}+2k_{2}+2k_{3}+k_{4})
$$
where
$$
\begin{align}
k_{1}&=f(x_{n},y_{n}) \\
k_{2}&= f\left(x_{n}+ \frac{1}{2}h, y_{n}+ \frac{h}{2}k_{1} \right) \\
k_{3}&= f\left( x_{n}+ \frac{1}{2}h,y_{n}+\frac{h}{2}k_{2} \right) \\
k_{4}&=f(x_{n}+h, y_{n}+h k_{3})
\end{align}
$$

With $f(x, y) = -2y + x + 4$, $x_0 = 0$, $y_0 = 1$, and $h = 0.2$:
$$
\begin{align}
k_1 &= f(0, 1) = -2(1) + 0 + 4 = 2 \\
k_2 &= f(0.1, 1 + 0.1(2)) = f(0.1, 1.2) = -2(1.2) + 0.1 + 4 = 1.7 \\
k_3 &= f(0.1, 1 + 0.1(1.7)) = f(0.1, 1.17) = -2(1.17) + 0.1 + 4 = 1.76 \\
k_4 &= f(0.2, 1 + 0.2(1.76)) = f(0.2, 1.352) = -2(1.352) + 0.2 + 4 = 1.496
\end{align}
$$
Hence,
$$
\begin{align}
y(0.2) &\approx y_1 = 1 + \frac{0.2}{6}\bigl(2 + 2(1.7) + 2(1.76) + 1.496\bigr) \\
&= 1 + \frac{0.2}{6}(10.416) \\
&= 1.3472
\end{align}
$$

7. Use the Fourth Order Runge-Kutta method to solve

$y' - y = 0, \quad y(0) = 1$

on the interval $\left[ 0 , \frac{1}{2} \right]$ with $h = 0.1$

Here $f(x, y) = y$, $x_0 = 0$, $y_0 = 1$, and $h = 0.1$, using $y_{n+1} = y_n + \frac{h}{6}(k_1 + 2k_2 + 2k_3 + k_4)$:

| $n$ | $x_n$ | $k_1$ | $k_2$ | $k_3$ | $k_4$ | $y_n$ | Exact $e^{x_n}$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $1$ | $0.1$ | $1.000000$ | $1.050000$ | $1.052500$ | $1.105250$ | $1.105171$ | $1.105171$ |
| $2$ | $0.2$ | $1.105171$ | $1.160429$ | $1.163192$ | $1.221490$ | $1.221403$ | $1.221403$ |
| $3$ | $0.3$ | $1.221403$ | $1.282473$ | $1.285526$ | $1.349955$ | $1.349858$ | $1.349859$ |
| $4$ | $0.4$ | $1.349858$ | $1.417351$ | $1.420726$ | $1.491931$ | $1.491824$ | $1.491825$ |
| $5$ | $0.5$ | $1.491824$ | $1.566415$ | $1.570145$ | $1.648839$ | $1.648721$ | $1.648721$ |

8. Use the Adams-Bashforth-Moulton method to solve

$y' = y^{2} + 1, \quad y(0) = 0$

on the interval $[0, 0.5]$ with $h = 0.1$

Predictor:
$$
y_{n+1}^{*}= y_{n}+ \frac{h}{24}(55f_{n}-59f_{n-1}+37f_{n-2}-9f_{n-3})
$$

Slope evaluation at predicted point:
$$
f_{n+1}^{*}=f(x_{n+1},y_{n+1}^{*})
$$
Corrector:
$$
y_{n+1}= y_{n}+\frac{h}{24}(9f_{n+1}^{*}+19f_{n}-5f_{n-1}+f_{n-2})
$$

First we need to use RK4 to find $y_{1},y_{2},y_{3}$ (with $f(x, y) = y^2 + 1$, $x_0 = 0$, $y_0 = 0$, $h = 0.1$):
$$
\begin{align}
y_{n+1}=y_{n}+ \frac{h}{6}(k_{1}+2k_{2}+2k_{3}+k_{4})
\end{align}
$$

| $n$ | $x_n$ | $k_1$ | $k_2$ | $k_3$ | $k_4$ | $y_n$ | $f_n = y_n^2 + 1$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $0.0$ | — | — | — | — | $0.000000$ | $1.000000$ |
| $1$ | $0.1$ | $1.000000$ | $1.002500$ | $1.002513$ | $1.010050$ | $0.100335$ | $1.010067$ |
| $2$ | $0.2$ | $1.010067$ | $1.022752$ | $1.022944$ | $1.041059$ | $0.202710$ | $1.041091$ |
| $3$ | $0.3$ | $1.041091$ | $1.064905$ | $1.065513$ | $1.095642$ | $0.309336$ | $1.095689$ |

Then, for $n = 3$ ($x_4 = 0.4$), the predictor is:
$$
\begin{align}
y_{4}^{*} &= 0.309336 + \frac{0.1}{24}\bigl(55(1.095689) - 59(1.041091) + 37(1.010067) - 9(1.000000)\bigr) \\
&= 0.422715
\end{align}
$$
Slope evaluation at the predicted point:
$$
f_{4}^{*} = f(0.4, 0.422715) = (0.422715)^2 + 1 = 1.178688
$$
Corrector:
$$
\begin{align}
y_{4} &= 0.309336 + \frac{0.1}{24}\bigl(9(1.178688) + 19(1.095689) - 5(1.041091) + 1.010067\bigr) \\
&= 0.422798
\end{align}
$$
Update slope at the corrected point:
$$
f_{4} = f(0.4, 0.422798) = (0.422798)^2 + 1 = 1.178758
$$

Next, for $n = 4$ ($x_5 = 0.5$), the predictor is:
$$
\begin{align}
y_{5}^{*} &= 0.422798 + \frac{0.1}{24}\bigl(55(1.178758) - 59(1.095689) + 37(1.041091) - 9(1.010067)\bigr) \\
&= 0.546197
\end{align}
$$
Slope evaluation at the predicted point:
$$
f_{5}^{*} = f(0.5, 0.546197) = (0.546197)^2 + 1 = 1.298332
$$
Corrector:
$$
\begin{align}
y_{5} &= 0.422798 + \frac{0.1}{24}\bigl(9(1.298332) + 19(1.178758) - 5(1.095689) + 1.041091\bigr) \\
&= 0.546315
\end{align}
$$

Summary (compared with the exact solution $y(x) = \tan x$):

| $n$ | $x_n$ | $y_n$ | Exact $\tan(x_n)$ | Method |
| :---: | :---: | :---: | :---: | :---: |
| $0$ | $0.0$ | $0.000000$ | $0.000000$ | Initial |
| $1$ | $0.1$ | $0.100335$ | $0.100335$ | RK4 |
| $2$ | $0.2$ | $0.202710$ | $0.202710$ | RK4 |
| $3$ | $0.3$ | $0.309336$ | $0.309336$ | RK4 |
| $4$ | $0.4$ | $0.422798$ | $0.422793$ | ABM |
| $5$ | $0.5$ | $0.546315$ | $0.546302$ | ABM |

> [!note] Remark: How ABM Repeats After RK4
> RK4 is only needed once at the start to get $y_1, y_2, y_3$ (giving four points with $y_0$ and four slopes $f_0, f_1, f_2, f_3$). Starting at $y_4$ and for every step after it, just repeat the **PECE** loop using the latest four slopes:
> 1. **Predict** $y_{n+1}^*$ with Adams-Bashforth.
> 2. **Evaluate** $f_{n+1}^* = f(x_{n+1}, y_{n+1}^*)$.
> 3. **Correct** $y_{n+1}$ with Adams-Moulton.
> 4. **Evaluate** $f_{n+1} = f(x_{n+1}, y_{n+1})$ for the next step.
>
> Because earlier slopes are reused, each ABM step needs only **2** new function evaluations instead of **4** for RK4.
