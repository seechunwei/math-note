Given
$$
f(y)= \frac{dy}{dt}= ry\left( 1- \frac{y}{K} \right)-h
$$

a) Analyze this fishery model for $h < \frac { r K } { 4 }$ to show that the equation (1) has two steady-states, $y _ { 1 }$ and $y _ { 2 }$ , with $y _ { 1 } < y _ { 2 }$ . Calculate these steady states. (C4: 2 Marks) 

At a steady-state, the population remains constant over time. Therefore, 

$$
\frac{dy}{dt} = 0.
$$

Substituting this condition into the differential equation gives 

$$
ry \left(1 - \frac{y}{K}\right) - h = 0.
$$

Expanding and rearranging the equation, 

$$
ry - \left(\frac{r}{K}\right) y^2 - h = 0,
$$

and multiplying both sides by $-K/r$, we obtain 

$$
y^2 - Ky + \frac{hK}{r} = 0.
$$

Using the quadratic formula, where $a = 1$, $b = -K$ and $c = \frac{hK}{r}$ 

$$
y = \frac{K \pm \sqrt{K^2 - \frac{4hK}{r}}}{2}.
$$

Factoring $K^2$ inside the square root and simplifying gives 

$$
y = \frac{K}{2} \left[ 1 \pm \sqrt{1 - \frac{4h}{rK}} \right].
$$

Since $h < \frac{rK}{4}$, we have $\frac{4h}{rK} < 1$. Hence, 

$$
1 - \frac{4h}{rK} > 0.
$$

Therefore, the expression under the square root is positive, so the quadratic equation has two distinct real roots. The root with the minus sign is smaller than the root with the plus sign. Thus, the two steady-states are 

$$
y_1 = \frac{K}{2} \left[ 1 - \sqrt{1 - \frac{4h}{rK}} \right]
$$

$$
y_2 = \frac{K}{2} \left[ 1 + \sqrt{1 - \frac{4h}{rK}} \right]
$$

$$
\text{Hence, } y_1 < y_2.
$$


---
b) Examine the stability of steady-states, $y _ { 1 }$ and $y _ { 2 }$ . 

By linearization test:
$$
\begin{align}
f(y)&= -\frac{r}{K}y^{2}+ry-h \\
\frac{ \partial f }{ \partial y }  &= -\frac{2r}{K}y+ r
\end{align}
$$

From part (a), the two steady-states are:
$$
y_1 = \frac{K}{2} \left[ 1 - \sqrt{1 - \frac{4h}{rK}} \right], \quad y_2 = \frac{K}{2} \left[ 1 + \sqrt{1 - \frac{4h}{rK}} \right]
$$

When $y = y_{1} = \frac{K}{2} \left[ 1 - \sqrt{1 - \frac{4h}{rK}} \right]$:
$$
\begin{align}
\frac{ \partial f }{ \partial y } &= -\frac{2r}{K}\left( \frac{K}{2} \left[ 1 - \sqrt{1 - \frac{4h}{rK}} \right] \right)+r \\
&= -r\left( 1 - \sqrt{1 - \frac{4h}{rK}} \right)+r \\
&= -r + r\sqrt{1 - \frac{4h}{rK}} + r \\
&= r\sqrt{ 1-\frac{4h}{rK} }
\end{align}
$$

From part (a), since $h < \frac{rK}{4}$, we have $1 - \frac{4h}{rK} > 0$. With $r > 0$, it follows that:

$$
\frac{ \partial f }{ \partial y } > 0
$$

Therefore, $y_{1}$ is a repeller (asymptotically unstable equilibrium point).

When $y = y_{2} = \frac{K}{2} \left[ 1 + \sqrt{1 - \frac{4h}{rK}} \right]$:
$$
\begin{align}
\frac{ \partial f }{ \partial y } &= -\frac{2r}{K}\left( \frac{K}{2} \left[ 1 + \sqrt{1 - \frac{4h}{rK}} \right] \right)+r \\
&= -r\left( 1 + \sqrt{1 - \frac{4h}{rK}} \right)+r \\
&= -r - r\sqrt{1 - \frac{4h}{rK}} + r \\
&= -r\sqrt{ 1-\frac{4h}{rK} }
\end{align}
$$

Since $r > 0$ and $1 - \frac{4h}{rK} > 0$, it follows that:

$$
\frac{ \partial f }{ \partial y } < 0
$$

Therefore, $y_{2}$ is an attractor (asymptotically stable equilibrium point).

> [!remark]
> **When $h < \frac{rK}{4}$ (Sustainable Harvesting):**
> 
> - **Mathematical Behavior:**  
>   There are two distinct steady states: an unstable threshold $y_{1}$ and a stable carrying capacity $y_{2}$ ($y_{1} < y_{2}$).
> 
> - **Ecological & Fishery Interpretation:**
>   - **Sustainability:** The harvest rate is strictly below the maximum reproductive capacity of the fish. If the population exceeds $y_{1}$, it stabilizes at $y_{2}$. The fishery can harvest $h$ fish per unit time indefinitely.
>   - **The Tipping Point ($y_{1}$):** If the population falls below $y_{1}$, natural births cannot offset the fixed harvest $h$, causing the population to collapse to extinction.

---

c) For $\begin{array} { r } { h > \frac { r K } { 4 } , } \end{array}$ show that $y$ decreases to zero as $t$ increases. (C3: 1.5 Marks) 

Given the differential equation: 

$$
\frac {d y}{d x} = r y \left(1 - \frac {y}{k}\right) - h
$$

We can expand the equation. 

$$
\frac {d y}{d x} = r y - \frac {r y ^ {2}}{k} - h
$$

$$
\frac {d y}{d x} = - \frac {r}{k} (y ^ {2} - k y) - h
$$

$$
\frac {d y}{d x} = - \frac {r}{k} \left[ \left(y - \frac {k}{2}\right) ^ {2} - \frac {k ^ {2}}{4} \right] - h
$$

Then, 

$$
\frac {d y}{d x} = - \frac {r}{k} \left(y - \frac {k}{2}\right) ^ {2} + \frac {r k}{4} - h
$$

Since $h > \frac{rk}{4}$, then it follows that $\frac{rk}{4} - h < 0$. Also, $\left(y - \frac{k}{2}\right)^2 \geq 0$. Since $r > 0$ and $k > 0$, we have $-\frac{r}{k} \left(y - \frac{k}{2}\right)^2 \leq 0$.

Thus, $\frac{dy}{dx} = -\frac{r}{k}\left(y - \frac{k}{2}\right)^2 + \frac{rk}{4} - h < 0$. Hence, $\frac{dy}{dx} < 0$ for all $y \geq 0$. 

Since the rate of change of the fish population is always negative, the fish population continuously decreases as time increases. Note that the fish population $y(t)$ is bounded by $y=0$. Hence, we have
$$
\lim _ {t \to \infty} y (t) = 0
$$

Therefore, the fish population decreases to zero as time increases. 

---

d) What happens to the steady-state population and its stability when $h = \frac { r K } { 4 } ?$ Provide a detailed analysis of the equilibrium and its stability. Relate your findings to the biological interpretation of this critical harvesting intensity as an environmental tipping point and its implications for the long-term sustainability of harvesting from the natural fish population. 

The ordinary differential equation:

$$
\frac{dy}{dt}=f\left(y\right)=ry\left(1-\frac{y}{K}\right)-h
$$

Let $h=\frac{rK}{4}$  in the differential equation:

$$
\frac{dy}{dt}=ry\left(1-\frac{y}{K}\right)-\frac{rK}{4}
$$

$$
\frac{dy}{dt}=ry-\frac{ry^{2}}{K}-\frac{rK}{4}
$$

$$
\frac{dy}{dt}=-\frac{r}{K}\left(y^{2}-yK+\frac{K^{2}}{4}\right)
$$

$$
\frac{dy}{dt}=-\frac{r}{K}\left(y-\frac{K}{2}\right)^{2}
$$

To obtain the steady-state:

$$
\frac{dy}{dt}=0
$$

$$
-\frac{r}{K}\left(y-\frac{K}{2}\right)^{2}=0
$$

$$
y=\frac{K}{2}
$$

This yields a single repeated steady-state at $y=\frac{K}{2}$ .

To evaluate the linear stability:

$$
f'\left(y\right)=r-\frac{2ry}{K}
$$

$$
f'\left(\frac{K}{2}\right)=r-\frac{2r}{K}\left(\frac{K}{2}\right)=r-r=0
$$

Since $f'\left(\frac{K}{2}\right)=0$ , the linearization test is **inconclusive**.

Phase-line analysis is performed to determine its stability.

$$
f\left(y\right)=-\frac{r}{K}\left(y-\frac{K}{2}\right)^{2}
$$

For any population size other than the equilibrium point ( $y\ne \frac{K}{2}$ ):

$$
\left(y-\frac{K}{2}\right)^{2}>0
$$

Because both the intrinsic growth rate $r$  and the carrying capacity $K$  are positive biological constants, the coefficient $-\frac{r}{K}$  is strictly negative.

Therefore, multiplying a negative constant by a positive term gives:

$$
f\left(y\right)=\frac{dy}{dt}<0
$$

Phase-line directional analysis:

- For $y > \frac{K}{2}$ (above the equilibrium), the rate of change is negative ($\frac{dy}{dt} < 0$), so trajectories move downward toward $\frac{K}{2}$, decreasing toward the steady state.
- For $y < \frac{K}{2}$ (below the equilibrium), the rate of change remains negative ($\frac{dy}{dt} < 0$), so trajectories continue downward away from $\frac{K}{2}$ toward extinction at $y = 0$.

Hence, the equilibrium $y = \frac{K}{2}$ is semi-stable.

Maximum Sustainable Yield (MSY):

Under standard logistic growth, the population's natural replenishment rate is given by the growth function:

$$
G\left(y\right)=ry\left(1-\frac{y}{K}\right)
$$

This function forms a symmetric downward-opening parabola with its maximum reproduction rate at the vertex $y = \frac{K}{2}$. Therefore, the critical harvesting quota $h = \frac{rK}{4}$ represents the theoretical Maximum Sustainable Yield (MSY), corresponding to the peak renewal capacity of the fish population.

As the harvest rate $h$ increases toward $h = \frac{rK}{4}$, the stable equilibrium $y_{2}$ and the unstable threshold $y_{1}$ move closer together until they merge into a single point at $y = \frac{K}{2}$. Any further increase in fishing beyond this value causes all equilibrium points to vanish, meaning the population can no longer balance itself and will inevitably collapse to extinction. In dynamical systems, this qualitative transition where two equilibria collide and disappear is known as a saddle-node bifurcation.

Implications for long-term sustainability:

The semi-stable state offers no ecological resilience against real-world disturbances. While a larger population contracts toward $\frac{K}{2}$, any environmental fluctuation, disease, or slight over-catch will push $y$ below $\frac{K}{2}$, leading to $\frac{dy}{dt} < 0$ and triggering irreversible stock collapse to extinction ($y \to 0$).

Consequently, operating at static MSY ($h = \frac{rK}{4}$) is biologically hazardous. Sustainable harvesting quotas must be set conservatively below this critical threshold to maintain a stable equilibrium and provide a safe buffer above the extinction threshold.

---


e) By plotting the right-hand side of equation (1) i.e., $f(y)$ against $y$, using an appropriate computer package, demonstrate that your graphical findings are consistent with your analytical results in parts (a)–(d).

![[A1QeMAT223.png]]

The presented graphical representation illustrates the variation of the population rate of change $f(y)$ as a function of the population size $y$ under diverse harvesting thresholds, thereby corroborating the analytical findings. 

- Under conditions of sub-critical harvesting ($h = 15.0$) ($h < \frac { r K } { 4 }$)
The curve intersects the abscissa at two distinct points, indicating an unstable threshold at $y_1 = 18.4$ and a stable population equilibrium at $y_2 = 81.6$. 

- At the critical harvesting rate ($h_c = 25.0$) ($h = \frac { r K } { 4 }$)
The curve is tangent to the axis at a singular semi-stable equilibrium point ($y_c = 50.0$). 

- Conversely, when super-critical harvesting conditions are established ($h = 35.0$)$(h > \frac { r K } { 4 })$
The entirety of the curve lies below the zero axis, indicating that the population will inevitably decline toward extinction, irrespective of the initial population magnitude.



Code for the plotting the graph above: 
```python
import matplotlib.pyplot as plt
import numpy as np

r = 1.0
K = 100.0
h_crit = (r * K) / 4
h_low = 15.0
h_high = 35.0
y = np.linspace(0, 160, 500)

def f(y_val, h_val):
    return r * y_val * (1 - y_val / K) - h_val

y1 = (K / 2) - np.sqrt((K**2 / 4) - (h_low * K / r))
y2 = (K / 2) + np.sqrt((K**2 / 4) - (h_low * K / r))
yc = K / 2

plt.figure(figsize=(9, 6), dpi=300)

plt.plot(
    y, f(y, h_low), color="#1b9e77", lw=1.5,
    label=f"Sub-critical Harvesting ($h = {h_low:.1f} < h_c$)"
)
plt.plot(
    y, f(y, h_crit), color="#d95f02", lw=1.5,
    label=f"Critical Harvesting ($h_c = {h_crit:.1f}$)"
)
plt.plot(
    y, f(y, h_high), color="#e7298a", lw=1.5,
    label=f"Super-critical Harvesting ($h = {h_high:.1f} > h_c$)"
)
plt.axhline(0, color="#333333", linewidth=0.8, linestyle="--")

plt.scatter(
    [y1], [0], color="#e74c3c", s=30, zorder=5,
    label=f"Unstable Equilibrium $y_1 = {y1:.1f}$"
)
plt.vlines(
    x=y1, ymin=0, ymax=-150, color="#e74c3c",
    linewidth=0.8, linestyle="--"
)

plt.scatter(
    [y2], [0], color="#2ecc71", s=30, zorder=5,
    label=f"Stable Equilibrium $y_2 = {y2:.1f}$"
)
plt.vlines(
    x=y2, ymin=0, ymax=-150, color="#2ecc71",
    linewidth=0.8, linestyle="--"
)

plt.scatter(
    [yc], [0], color="#f39c12", s=30, zorder=5,
    label=f"Semi-stable Equilibrium $y_c = {yc:.1f}$"
)
plt.vlines(
    x=yc, ymin=0, ymax=-150, color="#f39c12",
    linewidth=0.8, linestyle="--"
)

plt.title(
    "Phase Line Dynamics for Fishery Harvesting Model",
    fontsize=14, fontweight="bold", pad=12
)
plt.xlabel("Fish Population Size", fontsize=11, labelpad=8)
plt.ylabel("Population Rate of Change", fontsize=11, labelpad=8)
plt.xlim(0, 160)
plt.ylim(-140, 20)
plt.grid(True, which="both", linestyle="-", linewidth=0.5, alpha=0.7)
plt.legend(
    loc="lower left", frameon=True,
    framealpha=0.9, fontsize=9.5
)
plt.tight_layout()
plt.savefig("A1QeMAT223.png", dpi=300)
plt.show()
```

---

### Task Distribution

| Member          | Task                                                                      |
| :-------------- | :------------------------------------------------------------------------ |
| Loh Chia Hoay   | Question (d): Critical Harvesting ($h = \frac{rK}{4}$) & MSY              |
| See Chun Wei    | Question (b): Linear Stability Analysis of Steady States                  |
| Ch'ng Ming Kang | Question (a): Calculation of Steady States ($h < \frac{rK}{4}$)           |
| Goh Zhia Wue    | Question (e): Python Numerical Simulation & Plotting                      |
| Tu, Sihan       | Question (c): Extinction Dynamics for Overharvesting ($h > \frac{rK}{4}$) |


