---
title: MAT 223 Tutorial 6 (Part B)
tags:
  - math/ode
  - mat223
  - exam-review
  - power-series
  - frobenius
---

# 223 Tutorial 6 (Part B) — Solutions & Exam Review

> [!tip] Exam Quick-Map
> - **Q1 (Singular Points):** Put into standard form $y'' + P(x)y' + Q(x)y = 0$. A singular point $x_0$ is **regular** iff both $(x-x_0)P(x)$ and $(x-x_0)^2Q(x)$ are analytic at $x_0$; otherwise it is **irregular**.
> - **Q2 (Ordinary Point Power Series):** Substitute $y = \sum_{n=0}^{\infty} c_n x^n$, shift indices to match powers of $x^k$, get the recurrence, and split into independent chains (usually $c_0$ and $c_1$).
> - **Q3–Q4 (Frobenius Method):** Substitute $y = \sum_{n=0}^{\infty} c_n x^{n+r}$ ($c_0 \neq 0$), solve the indicial equation for $r_1 \ge r_2$.
>   - $r_1 - r_2 \notin \mathbb{Z}$ $\implies$ two Frobenius series directly.
>   - $r_1 - r_2 \in \mathbb{Z}^+$ $\implies$ test $r_2$! If an equation collapses to $0 = 0$, you get **two** series with **no** $\ln x$ (like Q3c & Q4c). Otherwise, $y_2$ needs a $C y_1 \ln x$ term (like Q3d).
>   - $r_1 = r_2$ $\implies$ $y_2$ always has a $\ln x$ term (like Q3e).
> - **Q5 (Irregular Singular Point at $0$):** Use $t = 1/x$ to move the singularity from $0$ to $\infty$ (turning $\infty$ into $t = 0$).

---

## 1. Singular Points & Classification

Determine the singular points of the following differential equation. Classify each singular point as regular or irregular.

Standard form: $y'' + P(x)y' + Q(x)y = 0$.

> [!note] Alternative Exam Approaches (Equivalent for Rational Functions)
> 1. **Limit Test:** A singular point $x_0$ is **regular** if both limits exist and are finite:
>    $$p_0 = \lim_{x \to x_0} (x - x_0)P(x) \quad \text{and} \quad q_0 = \lim_{x \to x_0} (x - x_0)^2 Q(x).$$
>    If either limit does not exist (e.g., $\pm\infty$), $x_0$ is **irregular**. *(Bonus: $p_0$ and $q_0$ also give the indicial equation $r(r-1) + p_0 r + q_0 = 0$ directly!)*
> 2. **"Power at Most" (Pole-Order) Test:** After fully simplifying $P(x)$ and $Q(x)$ to lowest terms, check the exponent of $(x - x_0)$ in each denominator:
>    - Power in denominator of $P(x)$ $\le 1$, **AND**
>    - Power in denominator of $Q(x)$ $\le 2$.
>    If **both** hold $\implies$ **regular**. If **either** exceeds the cap $\implies$ **irregular**.

### a) $x^3 y'' + 4x^2 y' + 3y = 0$

Divide by $x^3$:
$$y'' + \frac{4}{x}y' + \frac{3}{x^3}y = 0 \implies P(x) = \frac{4}{x}, \quad Q(x) = \frac{3}{x^3}.$$

- **Singular point:** $x = 0$.
- At $x_0 = 0$:
  - $x P(x) = 4$ (analytic at $0$).
  - $x^2 Q(x) = \frac{3}{x}$ (**not** analytic at $0$).
- **Classification:** $x = 0$ is an **irregular singular point**.

---

### b) $x(x + 3)^2 y'' - y = 0$

Divide by $x(x+3)^2$:
$$y'' - \frac{1}{x(x+3)^2}y = 0 \implies P(x) = 0, \quad Q(x) = -\frac{1}{x(x+3)^2}.$$

- **Singular points:** $x = 0$ and $x = -3$.
- At $x_0 = 0$: $x P(x) = 0$ and $x^2 Q(x) = -\frac{x}{(x+3)^2}$ (both analytic at $0$) $\implies$ **regular**.
- At $x_0 = -3$: $(x+3)P(x) = 0$ and $(x+3)^2 Q(x) = -\frac{1}{x}$ (both analytic at $-3$) $\implies$ **regular**.

---

### c) $y'' - \frac{1}{x}y' + \frac{1}{(x-2)^3}y = 0$

Already in standard form: $P(x) = -\frac{1}{x}$, $Q(x) = \frac{1}{(x-2)^3}$.

- **Singular points:** $x = 0$ and $x = 2$.
- At $x_0 = 0$: $x P(x) = -1$ and $x^2 Q(x) = \frac{x^2}{(x-2)^3}$ (both analytic at $0$) $\implies$ **regular**.
- At $x_0 = 2$: $(x-2)P(x) = -\frac{x-2}{x}$ (analytic at $2$), but $(x-2)^2 Q(x) = \frac{1}{x-2}$ (**not** analytic at $2$) $\implies$ **irregular**.

---

### d) $(x^3 + 4x)y'' - 2xy' + 6y = 0$

Factor $x^3 + 4x = x(x^2 + 4) = x(x - 2i)(x + 2i)$. In standard form:
$$y'' - \frac{2}{x^2+4}y' + \frac{6}{x(x^2+4)}y = 0.$$

- **Singular points:** $x = 0$ (real), and $x = \pm 2i$ (complex).
- At $x_0 = 0$: $x P(x) = -\frac{2x}{x^2+4}$ and $x^2 Q(x) = \frac{6x}{x^2+4}$ (both analytic at $0$) $\implies$ **regular**.
- At $x_0 = 2i$: $(x-2i)P(x) = -\frac{2}{x+2i}$ and $(x-2i)^2 Q(x) = \frac{6(x-2i)}{x(x+2i)}$ (both analytic at $2i$) $\implies$ **regular**.
- At $x_0 = -2i$: $(x+2i)P(x) = -\frac{2}{x-2i}$ and $(x+2i)^2 Q(x) = \frac{6(x+2i)}{x(x-2i)}$ (both analytic at $-2i$) $\implies$ **regular**.

---

### e) $x(x^2 + 1)^2 y'' + y = 0$

Factor $x(x^2 + 1)^2 = x(x - i)^2(x + i)^2$. In standard form:
$$y'' + \frac{1}{x(x^2+1)^2}y = 0 \implies P(x) = 0, \quad Q(x) = \frac{1}{x(x-i)^2(x+i)^2}.$$

- **Singular points:** $x = 0$ (real), and $x = \pm i$ (complex).
- At $x_0 = 0$: $x P(x) = 0$ and $x^2 Q(x) = \frac{x}{(x^2+1)^2}$ (both analytic at $0$) $\implies$ **regular**.
- At $x_0 = i$: $(x-i)P(x) = 0$ and $(x-i)^2 Q(x) = \frac{1}{x(x+i)^2}$ (both analytic at $i$) $\implies$ **regular**.
- At $x_0 = -i$: $(x+i)P(x) = 0$ and $(x+i)^2 Q(x) = \frac{1}{x(x-i)^2}$ (both analytic at $-i$) $\implies$ **regular**.

---

### f) $x^3(x^2 - 25)(x - 2)^2 y'' + 3x(x - 2)y' + 7(x + 5)y = 0$

> [!warning] Classic Exam Trap
> Always **reduce fractions first** before multiplying by $(x - x_0)$ or $(x - x_0)^2$! Here $(x+5)$ cancels in $Q(x)$, though it remains in $P(x)$.

In standard form:
$$P(x) = \frac{3}{x^2(x-5)(x+5)(x-2)}, \qquad Q(x) = \frac{7}{x^3(x-5)(x-2)^2}.$$

- **Singular points:** $x = 0, \, 5, \, -5, \, 2$.
- At $x_0 = 0$: $x P(x) = \frac{3}{x(x^2-25)(x-2)}$ (not analytic at $0$), $x^2 Q(x) = \frac{7}{x(x-5)(x-2)^2}$ (not analytic at $0$) $\implies$ **irregular**.
- At $x_0 = 5$: $(x-5)P(x) = \frac{3}{x^2(x+5)(x-2)}$ and $(x-5)^2 Q(x) = \frac{7(x-5)}{x^3(x-2)^2}$ (both analytic at $5$) $\implies$ **regular**.
- At $x_0 = -5$: $(x+5)P(x) = \frac{3}{x^2(x-5)(x-2)}$ and $(x+5)^2 Q(x) = \frac{7(x+5)^2}{x^3(x-5)(x-2)^2}$ (both analytic at $-5$) $\implies$ **regular**.
- At $x_0 = 2$: $(x-2)P(x) = \frac{3}{x^2(x^2-25)}$ and $(x-2)^2 Q(x) = \frac{7}{x^3(x-5)}$ (both analytic at $2$) $\implies$ **regular**.

### Quick-Check Summary (Limit & "Power at Most" Tests)

| Part | Singular Point $x_0$ | Denominator Power in $P(x)$ ($\le 1$?) | Denominator Power in $Q(x)$ ($\le 2$?) | Limits $(p_0, q_0)$ | Classification |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **a)** | $x = 0$ | $1$ (OK) | $3$ (**$> 2$**) | $p_0 = 4$, $q_0 = \text{DNE}$ | **Irregular** |
| **b)** | $x = 0$ | $0$ (OK) | $1$ (OK) | $p_0 = 0$, $q_0 = 0$ | **Regular** |
| **b)** | $x = -3$ | $0$ (OK) | $2$ (OK) | $p_0 = 0$, $q_0 = \frac{1}{3}$ | **Regular** |
| **c)** | $x = 0$ | $1$ (OK) | $0$ (OK) | $p_0 = -1$, $q_0 = 0$ | **Regular** |
| **c)** | $x = 2$ | $0$ (OK) | $3$ (**$> 2$**) | $p_0 = 0$, $q_0 = \text{DNE}$ | **Irregular** |
| **d)** | $x = 0$ | $0$ (OK) | $1$ (OK) | $p_0 = 0$, $q_0 = 0$ | **Regular** |
| **d)** | $x = \pm 2i$ | $1$ (OK) | $1$ (OK) | $p_0 = \pm\frac{i}{2}$, $q_0 = 0$ | **Regular** |
| **e)** | $x = 0$ | $0$ (OK) | $1$ (OK) | $p_0 = 0$, $q_0 = 0$ | **Regular** |
| **e)** | $x = \pm i$ | $0$ (OK) | $2$ (OK) | $p_0 = 0$, $q_0 = \pm\frac{i}{4}$ | **Regular** |
| **f)** | $x = 0$ | $2$ (**$> 1$**) | $3$ (**$> 2$**) | $p_0 = \text{DNE}$, $q_0 = \text{DNE}$ | **Irregular** |
| **f)** | $x = 5$ | $1$ (OK) | $1$ (OK) | $p_0 = \frac{1}{250}$, $q_0 = 0$ | **Regular** |
| **f)** | $x = -5$ | $1$ (OK) | $0$ (OK) | $p_0 = \frac{3}{1750}$, $q_0 = 0$ | **Regular** |
| **f)** | $x = 2$ | $1$ (OK) | $2$ (OK) | $p_0 = -\frac{1}{28}$, $q_0 = -\frac{7}{24}$ | **Regular** |

### How to Write It in Full Sentences (Exam Model — Q1f)

Rewriting the equation in standard form and reducing to lowest terms gives:
$$P(x) = \frac{3}{x^2(x - 5)(x + 5)(x - 2)}, \qquad Q(x) = \frac{7}{x^3(x - 5)(x - 2)^2}.$$
The singular points are $x = 0$, $x = 5$, $x = -5$, and $x = 2$.

- **Using the "Power at Most" (Pole-Order) Test:**
  - *For $x = 0$:* In lowest terms, the factor $x$ appears in the denominator of $P(x)$ to power $2$ (which exceeds $1$) and in the denominator of $Q(x)$ to power $3$ (which exceeds $2$). Therefore, $x = 0$ is an **irregular singular point**.
  - *For $x = 5$:* The factor $(x - 5)$ appears in the denominator of $P(x)$ to power $1$ ($\le 1$) and in the denominator of $Q(x)$ to power $1$ ($\le 2$). Therefore, $x = 5$ is a **regular singular point**.
  - *For $x = -5$:* Although $(x + 5)$ cancels from $Q(x)$, it remains in the denominator of $P(x)$ to power $1$ ($\le 1$), while its power in the denominator of $Q(x)$ is $0$ ($\le 2$). Therefore, $x = -5$ is a **regular singular point**.
  - *For $x = 2$:* The factor $(x - 2)$ appears in the denominator of $P(x)$ to power $1$ ($\le 1$) and in the denominator of $Q(x)$ to power $2$ ($\le 2$). Therefore, $x = 2$ is a **regular singular point**.

- **Using the Limit Test:**
  - *For $x = 0$:* Since $\lim_{x \to 0} xP(x) = \lim_{x \to 0} \frac{3}{x(x^2 - 25)(x - 2)}$ and $\lim_{x \to 0} x^2Q(x) = \lim_{x \to 0} \frac{7}{x(x - 5)(x - 2)^2}$ do not exist as finite numbers, $x = 0$ is an **irregular singular point**.
  - *For $x = 5$:* Since $\lim_{x \to 5} (x - 5)P(x) = \lim_{x \to 5} \frac{3}{x^2(x + 5)(x - 2)} = \frac{1}{250}$ and $\lim_{x \to 5} (x - 5)^2Q(x) = \lim_{x \to 5} \frac{7(x - 5)}{x^3(x - 2)^2} = 0$ both exist and are finite, $x = 5$ is a **regular singular point**.
  - *For $x = -5$:* Since $\lim_{x \to -5} (x + 5)P(x) = \lim_{x \to -5} \frac{3}{x^2(x - 5)(x - 2)} = \frac{3}{1750}$ and $\lim_{x \to -5} (x + 5)^2Q(x) = \lim_{x \to -5} \frac{7(x + 5)^2}{x^3(x - 5)(x - 2)^2} = 0$ both exist and are finite, $x = -5$ is a **regular singular point**.
  - *For $x = 2$:* Since $\lim_{x \to 2} (x - 2)P(x) = \lim_{x \to 2} \frac{3}{x^2(x^2 - 25)} = -\frac{1}{28}$ and $\lim_{x \to 2} (x - 2)^2Q(x) = \lim_{x \to 2} \frac{7}{x^3(x - 5)} = -\frac{7}{24}$ both exist and are finite, $x = 2$ is a **regular singular point**.

---

## 2. Power Series Method About $x = 0$

Use the ansatz $y = \sum_{n=0}^{\infty} c_n x^n$, so $y' = \sum_{n=1}^{\infty} n c_n x^{n-1}$ and $y'' = \sum_{n=2}^{\infty} n(n-1) c_n x^{n-2}$.

### a) $y' = xy$

$$\sum_{n=1}^{\infty} n c_n x^{n-1} = \sum_{n=0}^{\infty} c_n x^{n+1}.$$

Reindex each sum into powers of $x^k$:

- **LHS** ($k = n-1$, so $n = k+1$; $n = 1 \Rightarrow k = 0$):
  $$\sum_{n=1}^{\infty} n c_n x^{n-1} = \sum_{k=0}^{\infty} (k+1)c_{k+1}x^k = c_1 + \sum_{k=1}^{\infty} (k+1)c_{k+1}x^k.$$
- **RHS** ($k = n+1$, so $n = k-1$; $n = 0 \Rightarrow k = 1$):
  $$\sum_{n=0}^{\infty} c_n x^{n+1} = \sum_{k=1}^{\infty} c_{k-1}x^k.$$

Hence
$$c_1 + \sum_{k=1}^{\infty} (k+1)c_{k+1} x^k = \sum_{k=1}^{\infty} c_{k-1} x^k.$$
Move everything to one side and merge the two sums (both now run over $k \ge 1$):
$$c_1 + \sum_{k=1}^{\infty} \bigl[(k+1)c_{k+1} - c_{k-1}\bigr] x^k = 0.$$
The left side is a power series that equals $0$ on its interval of convergence, so every coefficient vanishes (uniqueness of power-series coefficients — same principle as in the note in part (b) below). The $k = 0$ term is simply the constant $c_1$, since the RHS sum starts at $k = 1$ (its $k = 0$ coefficient is $0$). Equating coefficients of each power $x^k$:
- $k = 0$: $c_1 = 0$.
- $k \ge 1$: $(k+1)c_{k+1} - c_{k-1} = 0 \implies c_{k+1} = \dfrac{c_{k-1}}{k+1}$.

Now unroll the two chains step by step:

| $k$ | Relation | Result |
| :---: | :--- | :--- |
| $1$ | $c_2 = \dfrac{c_0}{2}$ | $c_2 = \dfrac{c_0}{2}$ |
| $2$ | $c_3 = \dfrac{c_1}{3}$ | $c_3 = 0$ (since $c_1=0$) |
| $3$ | $c_4 = \dfrac{c_2}{4}$ | $c_4 = \dfrac{c_0}{2\cdot 4} = \dfrac{c_0}{2^2\cdot 2!}$ |
| $4$ | $c_5 = \dfrac{c_3}{5}$ | $c_5 = 0$ |
| $5$ | $c_6 = \dfrac{c_4}{6}$ | $c_6 = \dfrac{c_0}{2\cdot 4\cdot 6} = \dfrac{c_0}{2^3\cdot 3!}$ |

- **Odd coefficients:** $c_1 = 0$ and $c_{2m+1} = \dfrac{c_{2m-1}}{2m+1}$, so by induction $c_{2m+1} = 0$ for all $m \ge 0$. Every odd power of $x$ drops out.
- **Even coefficients:** $c_{2m} = \dfrac{c_{2m-2}}{2m}$ with $c_0$ free, so
  $$c_{2m} = \frac{c_0}{2\cdot 4\cdot 6\cdots (2m)} = \frac{c_0}{2^m m!} \qquad (m \ge 0).$$

Substituting back into $y(x) = \sum_{n=0}^{\infty} c_n x^n$ and factoring out $c_0$:
$$y(x) = c_0\left(1 + \frac{x^2}{2} + \frac{x^4}{2^2 \cdot 2!} + \frac{x^6}{2^3 \cdot 3!} + \cdots\right) = c_0\left(1 + \frac{1}{1!}\left(\frac{x^2}{2}\right)^1 + \frac{1}{2!}\left(\frac{x^2}{2}\right)^2 + \frac{1}{3!}\left(\frac{x^2}{2}\right)^3 + \cdots\right).$$

Matching with the Maclaurin series $e^u = \sum_{m=0}^{\infty} \frac{u^m}{m!}$ at $u = \frac{x^2}{2}$:
$$y(x) = c_0 \sum_{m=0}^{\infty} \frac{1}{m!}\left(\frac{x^2}{2}\right)^m = c_0 e^{x^2/2}.$$

*(Check: $y' = c_0 x e^{x^2/2} = xy$ ✓.)*

> [!tip] Product-to-Factorial Shortcuts (Exam Quick-Ref)
> - **Even product** (factor $2$ out of each of the $m$ terms):
>   $$2 \cdot 4 \cdot 6 \cdots (2m) = (2\cdot 1)(2\cdot 2)(2\cdot 3)\cdots(2\cdot m) = 2^m m!$$
> - **Odd product** (fill in the missing even numbers on top and bottom):
>   $$1 \cdot 3 \cdot 5 \cdots (2m - 1) = \frac{1 \cdot 2 \cdot 3 \cdot 4 \cdots (2m)}{2 \cdot 4 \cdot 6 \cdots (2m)} = \frac{(2m)!}{2^m m!}$$
>   *(And similarly, $1 \cdot 3 \cdot 5 \cdots (2m + 1) = \dfrac{(2m+1)!}{2^m m!}$.)*
>   - **Quick check:** Plug in $m = 1$ — if you get $1$, it's $2m - 1$; if you get $3$, it's $2m + 1$.
> - **Index watch ($c_{k+1}$ vs. $c_{k+2}$):** Here the LHS is $c_{k+1}$, so **odd $k$** ($k = 1, 3, 5, \dots$) gives the **even** coefficients ($c_2, c_4, c_6, \dots$), while **even $k$** ($k = 2, 4, 6, \dots$) gives the **odd** coefficients ($c_3, c_5, c_7, \dots$).

---

### b) $(1 + x)y' + y = 0$

Expand $(1+x)y' + y = y' + xy' + y$ and substitute the three series:
$$\underbrace{\sum_{n=1}^{\infty} n c_n x^{n-1}}_{y'} + \underbrace{\sum_{n=1}^{\infty} n c_n x^{n}}_{xy'} + \underbrace{\sum_{n=0}^{\infty} c_n x^{n}}_{y} = 0.$$

Reindex each sum into powers of $x^k$:

1. **First sum ($y'$):** let $k = n-1$, so $n = k+1$. Since $n$ starts at $1$, $k$ starts at $0$:
   $$\sum_{n=1}^{\infty} n c_n x^{n-1} = \sum_{k=0}^{\infty} (k+1)c_{k+1}x^k.$$
2. **Second sum ($xy'$):** rename the dummy index $n \to k$:
   $$\sum_{n=1}^{\infty} n c_n x^{n} = \sum_{k=1}^{\infty} k c_k x^{k}.$$
   The third sum starts at $k = 0$, while this one starts at $k = 1$. The missing $k = 0$ term is $0 \cdot c_0 = 0$, so we may extend the second sum down to $k = 0$ without changing it:
   $$\sum_{k=1}^{\infty} k c_k x^{k} = \sum_{k=0}^{\infty} k c_k x^{k} \qquad \bigl(\text{because } k c_k\big|_{k=0} = 0\bigr).$$
3. **Third sum ($y$):** already in powers of $x^k$:
   $$\sum_{n=0}^{\infty} c_n x^{n} = \sum_{k=0}^{\infty} c_k x^{k}.$$

All three sums now run over $k \ge 0$, so we combine them coefficient by coefficient:
$$\sum_{k=0}^{\infty} \bigl[(k+1)c_{k+1} + k c_k + c_k\bigr]x^k = 0 \implies \sum_{k=0}^{\infty} \bigl[(k+1)c_{k+1} + (k+1)c_k\bigr]x^k = 0.$$
Factor out $(k+1)$:
$$\sum_{k=0}^{\infty} (k+1)\bigl(c_{k+1} + c_k\bigr)x^k = 0.$$
The left side is a power series that equals $0$ for all $x$ in its interval of convergence, so **every coefficient is zero** (uniqueness of power-series coefficients — see the note below). Hence, for each $k \ge 0$,
$$(k+1)\bigl(c_{k+1} + c_k\bigr) = 0.$$
Since $k + 1 \ge 1 \neq 0$, we may divide by $k+1$:
$$c_{k+1} + c_k = 0 \implies c_{k+1} = -c_k \qquad (k \ge 0).$$

> [!note] Why "each coefficient must vanish" is justified (not a shortcut)
> If $\sum_{k=0}^{\infty} a_k x^k = 0$ for all $x$ in some open interval $(-\rho, \rho)$, then every $a_k = 0$.
> - **Proof 1 (divide by $x^m$):** put $x = 0 \Rightarrow a_0 = 0$. Then $\sum_{k\ge1} a_k x^{k-1} = 0$ for $x \neq 0$; letting $x \to 0 \Rightarrow a_1 = 0$. Repeating (divide by $x^m$, let $x \to 0$) gives $a_m = 0$ for every $m$.
> - **Proof 2 (differentiate):** $a_m = \dfrac{f^{(m)}(0)}{m!} = 0$, where $f(x) = \sum a_k x^k$ is identically zero.
>
> In the line above, $a_k = (k+1)(c_{k+1}+c_k)$: the theorem gives $a_k = 0$, and the condition $k+1 \neq 0$ is only what allows us to **divide** by $k+1$ afterwards. This is the same principle used at every "equating coefficients" step (and, after factoring out $x^r$, in the Frobenius method too).

Unrolling: $c_1 = -c_0$, $c_2 = -c_1 = c_0$, $c_3 = -c_2 = -c_0$, $\dots$, and by induction $c_n = (-1)^n c_0$. Hence
$$y(x) = c_0 \sum_{n=0}^{\infty} (-1)^n x^n = \frac{c_0}{1 + x} \qquad (|x| < 1).$$

*(Check: $y' = -\dfrac{c_0}{(1+x)^2}$, so $(1+x)y' + y = -\dfrac{c_0}{1+x} + \dfrac{c_0}{1+x} = 0$ ✓.)*

---

### c) $y'' + xy = 0$

$$\underbrace{\sum_{n=2}^{\infty} n(n-1)c_n x^{n-2}}_{y''} + \underbrace{\sum_{n=0}^{\infty} c_n x^{n+1}}_{xy} = 0.$$

Reindex each sum into powers of $x^k$:

- **$y''$** ($k = n-2$, so $n = k+2$; $n = 2 \Rightarrow k = 0$):
  $$\sum_{n=2}^{\infty} n(n-1)c_n x^{n-2} = \sum_{k=0}^{\infty} (k+2)(k+1)c_{k+2}x^k = 2c_2 + \sum_{k=1}^{\infty} (k+2)(k+1)c_{k+2}x^k.$$
- **$xy$** ($k = n+1$, so $n = k-1$; $n = 0 \Rightarrow k = 1$):
  $$\sum_{n=0}^{\infty} c_n x^{n+1} = \sum_{k=1}^{\infty} c_{k-1}x^k.$$

Combining:
$$2c_2 + \sum_{k=1}^{\infty} \bigl[(k+2)(k+1)c_{k+2} + c_{k-1}\bigr] x^k = 0.$$

Equating coefficients:
- $k = 0$: $2c_2 = 0 \implies c_2 = 0$.
- $k \ge 1$: $(k+2)(k+1)c_{k+2} + c_{k-1} = 0 \implies c_{k+2} = -\dfrac{c_{k-1}}{(k+2)(k+1)}$.

Computing term by term:
- $k = 1$: $c_3 = -\dfrac{c_0}{3\cdot 2}$.
- $k = 2$: $c_4 = -\dfrac{c_1}{4\cdot 3}$.
- $k = 3$: $c_5 = -\dfrac{c_2}{5\cdot 4} = 0$.
- $k = 4$: $c_6 = -\dfrac{c_3}{6\cdot 5} = \dfrac{c_0}{2\cdot 3\cdot 5\cdot 6}$.
- $k = 5$: $c_7 = -\dfrac{c_4}{7\cdot 6} = \dfrac{c_1}{3\cdot 4\cdot 6\cdot 7}$.
- $k = 6$: $c_8 = -\dfrac{c_5}{8\cdot 7} = 0$.

Each step advances the lower index by $3$ ($c_{k+2}$ depends on $c_{k-1}$), so there are three independent chains seeded by $c_0$, $c_1$, $c_2$:

- **Seed $c_2 = 0$:** $c_5 = c_8 = \dots = c_{3m+2} = 0$.
- **Seed $c_0$:** each step multiplies by $-\dfrac{1}{(3j-1)(3j)}$, so
  $$c_3 = -\frac{c_0}{2\cdot 3}, \quad c_6 = \frac{c_0}{2\cdot 3\cdot 5\cdot 6}, \quad \dots, \quad c_{3m} = \frac{(-1)^m c_0}{2\cdot 3\cdot 5\cdot 6 \cdots (3m-1)(3m)}.$$
- **Seed $c_1$:** each step multiplies by $-\dfrac{1}{(3j)(3j+1)}$, so
  $$c_4 = -\frac{c_1}{3\cdot 4}, \quad c_7 = \frac{c_1}{3\cdot 4\cdot 6\cdot 7}, \quad \dots, \quad c_{3m+1} = \frac{(-1)^m c_1}{3\cdot 4\cdot 6\cdot 7 \cdots (3m)(3m+1)}.$$

$$y(x) = c_0 \left(1 + \sum_{m=1}^{\infty} \frac{(-1)^m x^{3m}}{2\cdot 3\cdot 5\cdot 6 \cdots (3m-1)(3m)}\right) + c_1 \left(x + \sum_{m=1}^{\infty} \frac{(-1)^m x^{3m+1}}{3\cdot 4\cdot 6\cdot 7 \cdots (3m)(3m+1)}\right).$$

---

### d) $(x - 1)y'' + y' = 0$

Write $(x-1)y'' + y' = xy'' - y'' + y'$ and substitute:
$$xy'' = \sum_{n=2}^{\infty} n(n-1)c_n x^{n-1}, \qquad -y'' = -\sum_{n=2}^{\infty} n(n-1)c_n x^{n-2}, \qquad y' = \sum_{n=1}^{\infty} n c_n x^{n-1}.$$

Reindex each sum into powers of $x^k$:

- **$xy''$** ($k = n-1$, so $n = k+1$; $n = 2 \Rightarrow k = 1$):
  $$\sum_{k=1}^{\infty} (k+1)k\,c_{k+1}x^k.$$
- **$-y''$** ($k = n-2$, so $n = k+2$; $n = 2 \Rightarrow k = 0$):
  $$-\sum_{k=0}^{\infty} (k+2)(k+1)c_{k+2}x^k.$$
- **$y'$** ($k = n-1$, so $n = k+1$; $n = 1 \Rightarrow k = 0$):
  $$\sum_{k=0}^{\infty} (k+1)c_{k+1}x^k.$$

The $xy''$ sum starts at $k = 1$, but its $k = 0$ term would be $(0+1)(0)c_1 = 0$, so we may extend it to $k = 0$ and combine it with $y'$:
$$xy'' + y' = \sum_{k=0}^{\infty} \bigl[(k+1)k + (k+1)\bigr]c_{k+1}x^k = \sum_{k=0}^{\infty} (k+1)^2 c_{k+1}x^k.$$

Therefore
$$\sum_{k=0}^{\infty} \bigl[(k+1)^2 c_{k+1} - (k+2)(k+1)c_{k+2}\bigr] x^k = 0.$$
Dividing by $(k+1) \neq 0$:
$$(k+1)c_{k+1} - (k+2)c_{k+2} = 0 \implies c_{k+2} = \frac{k+1}{k+2} c_{k+1} \qquad (k \ge 0).$$
*(Here $c_0$ never appears because the ODE has no $y$-term: $y'$ and $y''$ only involve $c_1, c_2, \dots$. Equivalently, $y \equiv 1$ is a solution, so the $c_0$-chain stops immediately and $c_0$ stays free.)*

Unrolling from $c_1$:
$$c_2 = \frac{1}{2}c_1, \quad c_3 = \frac{2}{3}\cdot\frac{1}{2}c_1 = \frac{1}{3}c_1, \quad c_4 = \frac{3}{4}\cdot\frac{1}{3}c_1 = \frac{1}{4}c_1, \quad \dots$$
By induction, $c_n = \dfrac{c_1}{n}$ for $n \ge 1$: indeed, if $c_{k+1} = \dfrac{c_1}{k+1}$, then $c_{k+2} = \dfrac{k+1}{k+2}\cdot\dfrac{c_1}{k+1} = \dfrac{c_1}{k+2}$.

Using the Maclaurin series $-\ln(1-x) = \sum_{n=1}^{\infty} \dfrac{x^n}{n}$:
$$y(x) = c_0 + c_1 \sum_{n=1}^{\infty} \frac{x^n}{n} = c_0 - c_1 \ln(1 - x) \qquad (|x| < 1).$$

*(Check: $y' = \dfrac{c_1}{1-x}$, $y'' = \dfrac{c_1}{(1-x)^2}$, so $(x-1)y'' + y' = -\dfrac{c_1}{1-x} + \dfrac{c_1}{1-x} = 0$ ✓.)*

---

### e) $(x^2 + 1)y'' - 6y = 0$

Write $(x^2+1)y'' - 6y = x^2y'' + y'' - 6y$ and substitute:
$$x^2y'' = \sum_{n=2}^{\infty} n(n-1)c_n x^{n}, \qquad y'' = \sum_{n=2}^{\infty} n(n-1)c_n x^{n-2}, \qquad -6y = -6\sum_{n=0}^{\infty} c_n x^{n}.$$

Reindex:
- **$x^2y''$** ($k = n$): $\displaystyle\sum_{k=2}^{\infty} k(k-1)c_k x^k$. Since $k(k-1) = 0$ at $k = 0$ and $k = 1$, we may start the sum at $k = 0$:
  $$\sum_{k=0}^{\infty} k(k-1)c_k x^k.$$
- **$y''$** ($k = n-2$, $n = k+2$): $\displaystyle\sum_{k=0}^{\infty} (k+2)(k+1)c_{k+2}x^k$.
- **$-6y$**: $\displaystyle\sum_{k=0}^{\infty} (-6)c_k x^k$.

Combining:
$$\sum_{k=0}^{\infty} \bigl[(k+2)(k+1)c_{k+2} + \bigl(k(k-1) - 6\bigr)c_k\bigr] x^k = 0.$$
Since $k(k-1) - 6 = k^2 - k - 6 = (k-3)(k+2)$:
$$(k+2)(k+1)c_{k+2} + (k-3)(k+2)c_k = 0 \implies (k+2)\bigl[(k+1)c_{k+2} + (k-3)c_k\bigr] = 0.$$
For every $k \ge 0$, $k+2 \neq 0$, so
$$c_{k+2} = \frac{3-k}{k+1} c_k \qquad (k \ge 0).$$

- **Odd terms (from $c_1$):**
  - $k = 1$: $c_3 = \dfrac{3-1}{1+1}c_1 = \dfrac{2}{2}c_1 = c_1$.
  - $k = 3$: $c_5 = \dfrac{3-3}{4}c_3 = 0$.
  - $k = 5$: $c_7 = \dfrac{3-5}{6}c_5 = 0$, and inductively $c_{2m+1} = 0$ for all $m \ge 2$.
  - Chain terminates: $y_2(x) = x + x^3$.
- **Even terms (from $c_0$):**
  - $k = 0$: $c_2 = \dfrac{3}{1}c_0 = 3c_0$.
  - $k = 2$: $c_4 = \dfrac{1}{3}c_2 = c_0$.
  - $k = 4$: $c_6 = -\dfrac{1}{5}c_4 = -\dfrac{1}{5}c_0$.
  - $k = 6$: $c_8 = -\dfrac{3}{7}c_6 = \dfrac{3}{35}c_0$.
  - Closed pattern for all $m \ge 0$: $c_{2m} = \dfrac{(-1)^m \cdot 3}{(2m-3)(2m-1)} c_0$.

  *(Pattern check: $m=0 \Rightarrow \frac{3}{(-3)(-1)} = 1$ ✓; $m=1 \Rightarrow \frac{-3}{(-1)(1)} = 3$ ✓. The ratio $\frac{c_{2m}}{c_{2m-2}} = -\frac{2m-5}{2m-1}$ matches the recurrence at $k = 2m-2$: $\frac{3-(2m-2)}{2m-1} = \frac{5-2m}{2m-1}$ ✓.)*

$$y(x) = c_0 \left(1 + 3x^2 + x^4 - \frac{1}{5}x^6 + \frac{3}{35}x^8 - \cdots\right) + c_1(x + x^3).$$

*(Radius of convergence is $|x| < 1$, set by the nearest singularities $x = \pm i$.)*

---

## Frobenius Theorem — Quick Review

**Use when** $x = 0$ is a **regular singular point**: $xP(x)$ and $x^2Q(x)$ are analytic at $0$. (If the singular point is $x_0 \neq 0$, set $t = x - x_0$ first.)

**What to write — 5 steps:**

1. **Ansatz:** $y = \sum_{n=0}^{\infty} c_n x^{n+r}$, $c_0 \neq 0$ (write out $y'$, $y''$ too).
2. **Substitute** into the ODE and group terms into powers of $x$.
3. **Indicial equation** (lowest power $x^{r-1}$):
   $$r(r-1) + p_0 r + q_0 = 0, \qquad p_0 = \lim_{x\to0} xP(x), \quad q_0 = \lim_{x\to0} x^2Q(x).$$
   Solve for $r_1 \ge r_2$.
4. **Recurrence** (coefficient of $x^{k+r}$): get $c_{k+1}$ in terms of $c_k$ (or $c_{k+2}$ in terms of $c_k$). Compute 3–4 terms.
5. **Finish by $r_1 - r_2$:**

- **Not an integer:** do both roots $\Rightarrow$ two Frobenius series, no log.
- **Integer $N \ge 1$:** **shortcut — plug the smaller root $r_2$ first** and run the recurrence; at the step where the denominator is $0$:
  - $0\cdot c_N = 0$ $\Rightarrow c_N$ is free $\Rightarrow$ this single ansatz gives **both** solutions: the $c_0$-chain (the $r_2$-solution) and the $c_N$-chain (the $r_1$-solution, reindexed). No log. Done — no need to do $r_1$ separately.
  - $0\cdot c_N = \text{nonzero}$ $\Rightarrow$ contradiction (forces $c_0 = 0$) $\Rightarrow$ $r_2$ gives nothing; now do $r_1$ $\Rightarrow y_1$, and the second solution has a log:
    $$y_2 = C\,y_1\ln x + x^{r_2}\sum b_n x^n, \qquad b_0 = 1;$$
    find $C$ from the lowest power, then the $b_n$.
- **Repeated root $r_1 = r_2$:** $y_2$ always has $\ln x$; use reduction of order
  $$y_2 = y_1\int\frac{e^{-\int P}}{y_1^2}\,dx.$$

**Answer:** $y = C_1 y_1 + C_2 y_2$ on $(0, \infty)$.

**Tutorial at a glance:**

| Question | Roots | Outcome |
| :--- | :--- | :--- |
| Q3a | $\frac{5}{2}, 0$ | diff $\notin \mathbb{Z}$ $\Rightarrow$ two series |
| Q3b | $1, \frac{1}{2}$ | diff $\notin \mathbb{Z}$ $\Rightarrow$ two series |
| Q3c | $0, -1$ | $0\cdot c_1 = 0 \Rightarrow c_1$ free $\Rightarrow \frac{\cosh x}{x}, \frac{\sinh x}{x}$ |
| Q3d | $1, -1$ | contradiction $\Rightarrow$ log, $C = -\frac{1}{2}$ |
| Q3e | $0$ double | $\ln x$ $\Rightarrow e^x$, $e^x\ln x + e^x\sum_{n\ge1}\frac{(-1)^n x^n}{n\cdot n!}$ |
| Q4 | $7, 0$ | $0\cdot c_7 = 0 \Rightarrow c_7$ free $\Rightarrow$ two solutions, no log |
| Q5 | $0, -1$ | $0\cdot c_1 = 0 \Rightarrow c_1$ free $\Rightarrow x\cos\frac{\sqrt\lambda}{x}, x\sin\frac{\sqrt\lambda}{x}$ |

**Don't forget:** when $r_1 - r_2 \in \mathbb{Z}^+$, test the smaller root first; normalize $c_0 = 1$; $x^r$ needs $x > 0$ if $r \notin \mathbb{Z}$.

---

## 3. Frobenius Method About $x = 0$ on $(0, \infty)$

Substitute $y = \sum_{n=0}^{\infty} c_n x^{n+r}$ with $c_0 \neq 0$, so:
$$y' = \sum_{n=0}^{\infty} (n+r)c_n x^{n+r-1}, \qquad y'' = \sum_{n=0}^{\infty} (n+r)(n+r-1)c_n x^{n+r-2}.$$

### a) $2xy'' - (3 + 2x)y' + y = 0$

Substitute term by term:
- $2xy'' = \displaystyle\sum_{n=0}^{\infty} 2(n+r)(n+r-1)c_n x^{n+r-1}$.
- $-(3+2x)y' = \displaystyle -3\sum_{n=0}^{\infty}(n+r)c_n x^{n+r-1} - 2\sum_{n=0}^{\infty}(n+r)c_n x^{n+r}$.
- $+y = \displaystyle\sum_{n=0}^{\infty} c_n x^{n+r}$.

Group terms with the same power:
- Power $x^{n+r-1}$: $\bigl[2(n+r)(n+r-1) - 3(n+r)\bigr] = (n+r)\bigl[2(n+r)-5\bigr] = (n+r)(2n+2r-5)$.
- Power $x^{n+r}$: $\bigl[-2(n+r) + 1\bigr] = -(2n+2r-1)$.

So the equation becomes
$$\sum_{n=0}^{\infty} (n+r)(2n+2r-5)c_n x^{n+r-1} - \sum_{n=0}^{\infty} (2n+2r-1)c_n x^{n+r} = 0.$$

- **Indicial equation** (coefficient of the lowest power $x^{r-1}$, i.e. $n = 0$ in the first sum):
  $$r(2r - 5)c_0 = 0.$$
  Since $c_0 \neq 0$ (part of the Frobenius ansatz: $r$ is the lowest exponent, so its coefficient cannot be zero — otherwise the series would just start at a higher power): $r(2r - 5) = 0 \implies r_1 = \frac{5}{2}, \quad r_2 = 0$.
  Since $r_1 - r_2 = \frac{5}{2} \notin \mathbb{Z}$, we obtain two linearly independent Frobenius series directly.
- **Recurrence** (coefficient of $x^{k+r}$, $k \ge 0$): match the exponent in each sum:
  - first sum has $x^{n+r-1}$: $n+r-1 = k+r \implies n = k+1$;
  - second sum has $x^{n+r}$: $n+r = k+r \implies n = k$.
  $$(k+1+r)\bigl(2(k+1)+2r-5\bigr)c_{k+1} - (2k+2r-1)c_k = 0,$$
  that is,
  $$(k+r+1)(2k+2r-3)c_{k+1} = (2k+2r-1)c_k \implies c_{k+1} = \frac{2k + 2r - 1}{(k + r + 1)(2k + 2r - 3)} c_k.$$

**For $r_1 = \frac{5}{2}$:**
Numerator: $2k + 5 - 1 = 2k + 4 = 2(k+2)$. Denominator: $(k + \frac{7}{2})(2k + 2) = \frac{2k+7}{2}\cdot 2(k+1) = (2k+7)(k+1)$. Hence
$$c_{k+1} = \frac{2(k+2)}{(k+1)(2k+7)} c_k.$$
Computing terms (with $c_0 = 1$):
- $k = 0$: $c_1 = \dfrac{2\cdot 2}{1\cdot 7} = \dfrac{4}{7}$.
- $k = 1$: $c_2 = \dfrac{2\cdot 3}{2\cdot 9}\cdot\dfrac{4}{7} = \dfrac{1}{3}\cdot\dfrac{4}{7} = \dfrac{4}{21}$.
- $k = 2$: $c_3 = \dfrac{2\cdot 4}{3\cdot 11}\cdot\dfrac{4}{21} = \dfrac{8}{33}\cdot\dfrac{4}{21} = \dfrac{32}{693}$.

General term: unrolling from $j = 0$ to $n-1$,
$$c_n = \prod_{j=0}^{n-1}\frac{2(j+2)}{(j+1)(2j+7)} = \frac{2^n \prod_{j=0}^{n-1}(j+2)}{n! \prod_{j=0}^{n-1}(2j+7)} = \frac{2^n (n+1)!}{n!\,[7\cdot 9\cdots(2n+5)]} = \frac{2^n(n+1)}{7\cdot 9\cdots(2n+5)},$$
using $\prod_{j=0}^{n-1}(j+2) = 2\cdot 3\cdots(n+1) = (n+1)!$ and $\prod_{j=0}^{n-1}(j+1) = n!$.
$$y_1(x) = x^{5/2}\left(1 + \frac{4}{7}x + \frac{4}{21}x^2 + \frac{32}{693}x^3 + \cdots\right).$$

**For $r_2 = 0$:**
$$c_{k+1} = \frac{2k - 1}{(k+1)(2k - 3)} c_k.$$
Computing terms (with $c_0 = 1$):
- $k = 0$: $c_1 = \dfrac{-1}{1\cdot(-3)} = \dfrac{1}{3}$.
- $k = 1$: $c_2 = \dfrac{1}{2\cdot(-1)}\cdot\dfrac{1}{3} = -\dfrac{1}{6}$.
- $k = 2$: $c_3 = \dfrac{3}{3\cdot 1}\cdot\left(-\dfrac{1}{6}\right) = -\dfrac{1}{6}$.
- $k = 3$: $c_4 = \dfrac{5}{4\cdot 3}\cdot\left(-\dfrac{1}{6}\right) = -\dfrac{5}{72}$.

General term: unrolling from $j = 1$ to $n-1$,
$$c_n = \frac{1}{3}\prod_{j=1}^{n-1}\frac{2j-1}{(j+1)(2j-3)} = \frac{1}{3}\cdot\frac{\prod_{j=1}^{n-1}(2j-1)}{\prod_{j=1}^{n-1}(j+1)\prod_{j=1}^{n-1}(2j-3)}.$$
The products telescope:
$$\prod_{j=1}^{n-1}\frac{2j-1}{2j-3} = \frac{1\cdot 3\cdots(2n-3)}{(-1)\cdot 1\cdot 3\cdots(2n-5)} = -(2n-3), \qquad \prod_{j=1}^{n-1}(j+1) = n!,$$
so
$$c_n = -\frac{2n - 3}{3\, n!} \qquad (n \ge 1).$$
Recognizing the exponential:
$$e^x\left(1 - \frac{2}{3}x\right) = \sum_{n=0}^{\infty}\frac{x^n}{n!} - \frac{2}{3}\sum_{n=0}^{\infty}\frac{x^{n+1}}{n!} = 1 + \sum_{n=1}^{\infty}\left[\frac{1}{n!} - \frac{2}{3(n-1)!}\right]x^n = 1 + \sum_{n=1}^{\infty}\frac{3-2n}{3n!}x^n,$$
which matches $1 + \sum_{n\ge 1} c_n x^n$. Hence
$$y_2(x) = 1 + \frac{1}{3}x - \frac{1}{6}x^2 - \frac{1}{6}x^3 - \cdots = e^x\!\left(1 - \frac{2}{3}x\right).$$

**General solution on $(0, \infty)$:**
$$y(x) = C_1 x^{5/2}\left(1 + \frac{4}{7}x + \frac{4}{21}x^2 + \frac{32}{693}x^3 + \cdots\right) + C_2\left(1 + \frac{1}{3}x - \frac{1}{6}x^2 - \frac{1}{6}x^3 - \cdots\right).$$

---

### b) $2x^2 y'' - xy' + (x^2 + 1)y = 0$

Collect the terms with the same power:
- $2x^2y'' - xy' + y = \displaystyle\sum_{n=0}^{\infty}\bigl[2(n+r)(n+r-1) - (n+r) + 1\bigr]c_n x^{n+r}$.
- Simplify the bracket:
  $$2(n+r)^2 - 2(n+r) - (n+r) + 1 = 2(n+r)^2 - 3(n+r) + 1 = \bigl(2(n+r)-1\bigr)\bigl((n+r)-1\bigr).$$
- $x^2y = \displaystyle\sum_{n=0}^{\infty} c_n x^{n+r+2}$.

So:
$$\sum_{n=0}^{\infty} (2n+2r-1)(n+r-1)c_n x^{n+r} + \sum_{n=0}^{\infty} c_n x^{n+r+2} = 0.$$

- **Indicial equation** ($n = 0$, power $x^r$):
  $$(2r - 1)(r - 1) = 0 \implies r_1 = 1, \quad r_2 = \frac{1}{2}.$$
  Since $r_1 - r_2 = \frac{1}{2} \notin \mathbb{Z}$, we obtain two linearly independent Frobenius series directly.
- **Coefficient of $x^{r+1}$** (only the first sum contributes, with $n = 1$): $(2r+1)r\,c_1 = 0$.
  - $r = 1$: $3c_1 = 0 \implies c_1 = 0$.
  - $r = \frac{1}{2}$: $(2)(\frac{1}{2})c_1 = c_1 = 0$.
  So $c_1 = 0$ for both roots, and since the recurrence steps by $2$, all odd $c_k = 0$.
- **Recurrence** (power $x^{k+r}$, $k \ge 2$): first sum with $n = k$, second sum with $n = k-2$:
  $$(2k+2r-1)(k+r-1)c_k + c_{k-2} = 0 \implies c_k = -\frac{c_{k-2}}{(2k + 2r - 1)(k + r - 1)}.$$

**For $r_1 = 1$:** $(2k+2-1)(k) = k(2k+1)$, so $c_k = -\dfrac{c_{k-2}}{k(2k+1)}$. With $k = 2m$:
$$c_{2m} = -\frac{c_{2m-2}}{2m(4m+1)}.$$
- $m = 1$: $c_2 = -\dfrac{c_0}{2\cdot 5} = -\dfrac{c_0}{10}$.
- $m = 2$: $c_4 = -\dfrac{c_2}{4\cdot 9} = \dfrac{c_0}{360}$.
- Unrolling: $c_{2m} = \dfrac{(-1)^m c_0}{\prod_{j=1}^{m} 2j(4j+1)} = \dfrac{(-1)^m c_0}{2^m m!\,5\cdot 9\cdots(4m+1)}$.

$$y_1(x) = x\left(1 - \frac{x^2}{10} + \frac{x^4}{360} - \cdots\right) = x\left(1 + \sum_{m=1}^{\infty} \frac{(-1)^m x^{2m}}{2^m m!\, 5\cdot 9\cdots(4m+1)}\right).$$

**For $r_2 = \frac{1}{2}$:** $2k + 2(\frac{1}{2}) - 1 = 2k$ and $k + \frac{1}{2} - 1 = k - \frac{1}{2}$, so the denominator is $2k(k-\frac{1}{2}) = k(2k-1)$ and $c_k = -\dfrac{c_{k-2}}{k(2k-1)}$. With $k = 2m$:
$$c_{2m} = -\frac{c_{2m-2}}{2m(4m-1)}.$$
- $m = 1$: $c_2 = -\dfrac{c_0}{2\cdot 3} = -\dfrac{c_0}{6}$.
- $m = 2$: $c_4 = -\dfrac{c_2}{4\cdot 7} = \dfrac{c_0}{168}$.
- Unrolling: $c_{2m} = \dfrac{(-1)^m c_0}{\prod_{j=1}^{m} 2j(4j-1)} = \dfrac{(-1)^m c_0}{2^m m!\,3\cdot 7\cdots(4m-1)}$.

$$y_2(x) = x^{1/2}\left(1 - \frac{x^2}{6} + \frac{x^4}{168} - \cdots\right) = x^{1/2}\left(1 + \sum_{m=1}^{\infty} \frac{(-1)^m x^{2m}}{2^m m!\, 3\cdot 7\cdots(4m-1)}\right).$$

**General solution on $(0, \infty)$:**
$$y(x) = C_1 y_1(x) + C_2 y_2(x).$$

---

### c) $xy'' + 2y' - xy = 0$

**1. Substitute** $y = \sum_{n=0}^{\infty} c_n x^{n+r}$:
$$xy'' + 2y' - xy = \sum_{n=0}^{\infty}\bigl[(n+r)(n+r-1) + 2(n+r)\bigr]c_n x^{n+r-1} - \sum_{n=0}^{\infty} c_n x^{n+r+1} = 0.$$
Since $(n+r)(n+r-1) + 2(n+r) = (n+r)(n+r+1)$:
$$\sum_{n=0}^{\infty}(n+r)(n+r+1)c_n x^{n+r-1} - \sum_{n=0}^{\infty} c_n x^{n+r+1} = 0.$$

**2. Indicial equation** (lowest power $x^{r-1}$, i.e. $n = 0$ in the first sum):
$$r(r+1)c_0 = 0 \implies r(r+1) = 0 \implies r_1 = 0, \quad r_2 = -1.$$
$r_1 - r_2 = 1 \in \mathbb{Z}$, so test the **smaller root $r_2 = -1$** first.

**3. Put $r = -1$:**
$$\sum_{n=0}^{\infty}(n-1)n\,c_n x^{n-2} - \sum_{n=0}^{\infty} c_n x^{n} = 0.$$
The $n = 0$ and $n = 1$ terms of the first sum vanish, so it effectively starts at $n = 2$:
- $n = 0$: $(-1)(0)c_0 x^{-2} = 0$ ✓ (indicial equation, no information).
- $n = 1$: $(0)(1)c_1 x^{-1} = 0 \implies c_1$ is **free**.
- For $n \ge 2$: reindex the first sum with $k = n-2$ (so $n = k+2$); the second sum is already $\sum_{k\ge0} c_k x^k$:
  $$\sum_{k=0}^{\infty}(k+1)(k+2)c_{k+2}x^k - \sum_{k=0}^{\infty} c_k x^k = 0 \implies (k+1)(k+2)c_{k+2} = c_k.$$
  $$c_{k+2} = \frac{c_k}{(k+1)(k+2)} \qquad (k \ge 0).$$

**4. Compute coefficients:**
- $k = 0$: $c_2 = \dfrac{c_0}{1\cdot2} = \dfrac{c_0}{2!}$.
- $k = 1$: $c_3 = \dfrac{c_1}{2\cdot3} = \dfrac{c_1}{3!}$.
- $k = 2$: $c_4 = \dfrac{c_2}{3\cdot4} = \dfrac{c_0}{4!}$; $k = 3$: $c_5 = \dfrac{c_3}{4\cdot5} = \dfrac{c_1}{5!}$.
- In general:
  $$c_{2m} = \frac{c_0}{(2m)!}, \qquad c_{2m+1} = \frac{c_1}{(2m+1)!}.$$

**5. Write the solution:**
$$y(x) = \sum_{n=0}^{\infty} c_n x^{n-1} = c_0 x^{-1}\sum_{m=0}^{\infty}\frac{x^{2m}}{(2m)!} + c_1 x^{-1}\sum_{m=0}^{\infty}\frac{x^{2m+1}}{(2m+1)!} = C_1\frac{\cosh x}{x} + C_2\frac{\sinh x}{x}.$$

*(Check: $y = \dfrac{\cosh x}{x}$ gives $y' = \dfrac{\sinh x}{x} - \dfrac{\cosh x}{x^2}$, $y'' = \dfrac{\cosh x}{x} - \dfrac{2\sinh x}{x^2} + \dfrac{2\cosh x}{x^3}$, so $xy'' + 2y' - xy = 0$ ✓; the same holds for $\sinh x/x$.)*

---

### d) $x^2 y'' + xy' + (x^2 - 1)y = 0$ *(Bessel's equation, $\nu = 1$)*

Collect the terms:
- $x^2y'' + xy' - y = \displaystyle\sum_{n=0}^{\infty}\bigl[(n+r)(n+r-1) + (n+r) - 1\bigr]c_n x^{n+r} = \sum_{n=0}^{\infty}\bigl[(n+r)^2 - 1\bigr]c_n x^{n+r}$.
- $x^2y = \displaystyle\sum_{n=0}^{\infty} c_n x^{n+r+2}$.

So:
$$\sum_{n=0}^{\infty} \bigl[(n+r)^2 - 1\bigr] c_n x^{n+r} + \sum_{n=0}^{\infty} c_n x^{n+r+2} = 0.$$

- **Indicial equation** ($n = 0$, power $x^r$):
  $$r^2 - 1 = 0 \implies r_1 = 1, \quad r_2 = -1.$$
  Notice $r_1 - r_2 = 2 \in \mathbb{Z}$.

**For $r_1 = 1$:**
$(n+1)^2 - 1 = n^2 + 2n = n(n+2)$.
- $n = 1$ (power $x^2$): $1\cdot 3\,c_1 = 0 \implies c_1 = 0$, and since the recurrence steps by $2$, all odd $c_k = 0$.
- For $k \ge 2$ (power $x^{k+1}$): first sum with $n = k$ gives $k(k+2)c_k$; second sum with $n = k-2$ gives $c_{k-2}$:
  $$k(k+2)c_k + c_{k-2} = 0 \implies c_k = -\frac{c_{k-2}}{k(k+2)}.$$
  With $k = 2m$: $c_{2m} = -\dfrac{c_{2m-2}}{2m(2m+2)} = -\dfrac{c_{2m-2}}{4m(m+1)}$.
- $m = 1$: $c_2 = -\dfrac{c_0}{4\cdot 1\cdot 2} = -\dfrac{c_0}{8}$.
- $m = 2$: $c_4 = -\dfrac{c_2}{4\cdot 2\cdot 3} = \dfrac{c_0}{192}$.
- Unrolling:
  $$c_{2m} = \frac{(-1)^m c_0}{\prod_{j=1}^{m} 4j(j+1)} = \frac{(-1)^m c_0}{2^{2m} m!(m+1)!}.$$
  $$y_1(x) = x \sum_{m=0}^{\infty} \frac{(-1)^m x^{2m}}{2^{2m} m!(m+1)!} = x - \frac{x^3}{8} + \frac{x^5}{192} - \cdots$$
  *(Note: choosing $c_0 = \frac{1}{2}$ gives the standard Bessel function $J_1(x)$.)*

**For $r_2 = -1$:**
$(n-1)^2 - 1 = n^2 - 2n = n(n-2)$. The sums become
$$\sum_{n=0}^{\infty} n(n-2)c_n x^{n-1} + \sum_{n=0}^{\infty} c_n x^{n+1} = 0.$$
At $n = 2$ in the first sum and $n = 0$ in the second sum (both give the power $x^1$):
$$2(0)c_2 + c_0 = 0 \implies c_0 = 0,$$
contradicting $c_0 \neq 0$. So no pure Frobenius series exists for $r_2 = -1$.

By Frobenius's Theorem (Case 3), seek the second solution in the form:
$$y_2(x) = C y_1(x)\ln x + \sum_{n=0}^{\infty} b_n x^{n-1} \qquad (b_0 \neq 0).$$

Let $L[y] = x^2 y'' + xy' + (x^2 - 1)y$. For any smooth $f(x)$:
$$(f\ln x)' = f'\ln x + \frac{f}{x}, \qquad (f\ln x)'' = f''\ln x + \frac{2f'}{x} - \frac{f}{x^2},$$
so
$$L[f\ln x] = \ln x\,L[f] + 2x f' - f + f = \ln x\,L[f] + 2x f'.$$
Since $L[y_1] = 0$, we get $L[C y_1 \ln x] = 2C x y_1'$. For the $b$-series, the bracket simplifies to $(n-1)(n-2) + (n-1) - 1 = n(n-2)$:
$$L\left[\sum_{n=0}^{\infty} b_n x^{n-1}\right] = \sum_{n=0}^{\infty} n(n-2)b_n x^{n-1} + \sum_{n=0}^{\infty} b_n x^{n+1}.$$
Therefore
$$2Cx\left(1 - \frac{3}{8}x^2 + \frac{5}{192}x^4 - \cdots\right) + \sum_{n=0}^{\infty} n(n-2)b_n x^{n-1} + \sum_{n=0}^{\infty} b_n x^{n+1} = 0.$$

Writing out the first few terms of each piece:
- $2Cx y_1' = 2Cx - \dfrac{3C}{4}x^3 + \dfrac{5C}{96}x^5 - \cdots$
- $\sum n(n-2)b_n x^{n-1} = 0 - b_1 + 0\cdot b_2 x + 3b_3 x^2 + 8b_4 x^3 + 15b_5 x^4 + 24b_6 x^5 + \cdots$
- $\sum b_n x^{n+1} = b_0 x + b_1 x^2 + b_2 x^3 + b_3 x^4 + b_4 x^5 + \cdots$

Equating coefficients of each power of $x$:
- $x^0$: $-b_1 = 0 \implies b_1 = 0$.
- $x^1$: $2C + b_0 = 0 \implies C = -\frac{1}{2}$ once we set $b_0 = 1$.
- $x^2$: $3b_3 + b_1 = 0 \implies b_3 = 0$.
- $x^3$: $-\frac{3C}{4} + 8b_4 + b_2 = 0 \implies 8b_4 + b_2 - \frac{3C}{4} = 0$.
- $x^4$: $15b_5 + b_3 = 0 \implies b_5 = 0$.
- $x^5$: $\frac{5C}{96} + 24b_6 + b_4 = 0 \implies 24b_6 + b_4 + \frac{5C}{96} = 0$.

Inductively, all odd $b_n$ vanish ($b_1 = b_3 = b_5 = \cdots = 0$). In general, for $m \ge 2$ the coefficient of $x^{2m-1}$ gives
$$2m(2m-2)b_{2m} + b_{2m-2} + 2C(2m-1)a_{m-1} = 0, \qquad a_j = \frac{(-1)^j}{2^{2j} j!(j+1)!},$$
where $2C(2m-1)a_{m-1}$ is the contribution from $2Cxy_1'$.

Normalize $b_0 = 1$ (so $C = -\frac{1}{2}$) and set $b_2 = 0$ (the homogeneous part of the $b$-recurrence is a multiple of $x^{-1}y_1 = 1 - \frac{x^2}{8} + \cdots$, so $b_2$ only adds a multiple of $y_1$). Then:
- $8b_4 + 0 - \dfrac{3(-1/2)}{4} = 8b_4 + \dfrac{3}{8} = 0 \implies b_4 = -\dfrac{3}{64}$.
- $24b_6 - \dfrac{3}{64} + \dfrac{5(-1/2)}{96} = 24b_6 - \dfrac{3}{64} - \dfrac{5}{192} = 0 \implies 24b_6 = \dfrac{9 + 5}{192} = \dfrac{7}{96} \implies b_6 = \dfrac{7}{2304}$.

**General solution on $(0, \infty)$:**
$$y(x) = C_1 y_1(x) + C_2 \left(-\frac{1}{2}y_1(x)\ln x + \frac{1}{x} - \frac{3}{64}x^3 + \frac{7}{2304}x^5 - \cdots\right)$$
*(Equivalently, $y(x) = C_1 J_1(x) + C_2 Y_1(x)$.)*

---

### e) $xy'' + (1 - x)y' - y = 0$

Collect the terms:
- $xy'' + (1-x)y' = \displaystyle\sum_{n=0}^{\infty}\bigl[(n+r)(n+r-1) + (n+r)\bigr]c_n x^{n+r-1} - \sum_{n=0}^{\infty}(n+r)c_n x^{n+r}$
  $\phantom{xy'' + (1-x)y'} = \displaystyle\sum_{n=0}^{\infty}(n+r)^2 c_n x^{n+r-1} - \sum_{n=0}^{\infty}(n+r)c_n x^{n+r}$.
- $-y = \displaystyle -\sum_{n=0}^{\infty} c_n x^{n+r}$.

So:
$$\sum_{n=0}^{\infty} (n+r)^2 c_n x^{n+r-1} - \sum_{n=0}^{\infty} (n+r+1) c_n x^{n+r} = 0.$$

- **Indicial equation** ($n = 0$, power $x^{r-1}$):
  $$r^2 c_0 = 0 \implies r^2 = 0 \implies r_1 = r_2 = 0 \quad (\text{repeated root}).$$
- **Recurrence** (power $x^{k+r}$, $k \ge 0$): first sum with $n = k+1$, second sum with $n = k$:
  $$(k+r+1)^2 c_{k+1} - (k+r+1)c_k = 0 \implies (k+r+1)\bigl[(k+r+1)c_{k+1} - c_k\bigr] = 0.$$
  For $r = 0$ and $k \ge 0$, $k + 1 \neq 0$, hence
  $$c_{k+1} = \frac{c_k}{k + 1}.$$

**First solution ($r = 0$):**
$$c_{k+1} = \frac{c_k}{k+1} \implies c_n = \frac{c_0}{n!} \implies y_1(x) = \sum_{n=0}^{\infty} \frac{x^n}{n!} = e^x.$$
*(Check: $x e^x + (1-x)e^x - e^x = 0$ ✓.)*

**Second solution (repeated root $r = 0$, via Reduction of Order):**
In standard form $y'' + P(x)y' + Q(x)y = 0$,
$$P(x) = \frac{1-x}{x} = \frac{1}{x} - 1, \qquad \int P(x)\,dx = \ln x - x, \qquad e^{-\int P(x)\,dx} = e^{-\ln x + x} = \frac{e^x}{x}.$$
Thus
$$y_2(x) = y_1(x)\int \frac{e^{-\int P(x)\,dx}}{y_1(x)^2}\,dx = e^x \int \frac{e^x / x}{(e^x)^2}\,dx = e^x \int \frac{e^{-x}}{x}\,dx.$$
Expand the integrand:
$$\frac{e^{-x}}{x} = \frac{1}{x}\sum_{n=0}^{\infty} \frac{(-1)^n x^n}{n!} = \frac{1}{x} + \sum_{n=1}^{\infty} \frac{(-1)^n x^{n-1}}{n!}.$$
Integrating term by term on $(0, \infty)$:
$$\int \frac{e^{-x}}{x}\,dx = \ln x + \sum_{n=1}^{\infty} \frac{(-1)^n x^n}{n \cdot n!} + \text{const}.$$
The integration constant is just a multiple of $y_1 = e^x$, so we drop it:
$$y_2(x) = e^x \ln x + e^x \sum_{n=1}^{\infty} \frac{(-1)^n x^n}{n \cdot n!}.$$
Since $y_2$ contains $e^x\ln x$ while $y_1 = e^x$ does not, $y_1$ and $y_2$ are linearly independent, so they form a fundamental set on $(0, \infty)$.

*(Note: the Frobenius derivative method $\left.\frac{\partial y(x,r)}{\partial r}\right|_{r=0}$ yields the same function written as $e^x \ln x - \sum_{n=1}^{\infty} \frac{H_n}{n!}x^n$, where $H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$. Indeed $c_n(r) = \frac{1}{(r+1)\cdots(r+n)}$, so $\left.\frac{\partial c_n}{\partial r}\right|_{r=0} = -\frac{H_n}{n!}$, and the identity $\sum_{n\ge 1}\frac{H_n}{n!}x^n = -e^x\sum_{n\ge 1}\frac{(-1)^n x^n}{n\cdot n!}$ identifies the two forms.)*

**General solution on $(0, \infty)$:**
$$y(x) = C_1 e^x + C_2 e^x\!\left(\ln x + \sum_{n=1}^{\infty} \frac{(-1)^n x^n}{n \cdot n!}\right).$$

---

## 4. Integer Root Difference: $xy'' + (x - 6)y' - 3y = 0$

Substitute $y = \sum_{n=0}^{\infty} c_n x^{n+r}$ ($c_0 \neq 0$):
- $xy'' = \displaystyle\sum_{n=0}^{\infty} (n+r)(n+r-1)c_n x^{n+r-1}$.
- $(x-6)y' = \displaystyle\sum_{n=0}^{\infty} (n+r)c_n x^{n+r} - 6\sum_{n=0}^{\infty} (n+r)c_n x^{n+r-1}$.
- $-3y = \displaystyle -3\sum_{n=0}^{\infty} c_n x^{n+r}$.

Group terms with the same power:
- Power $x^{n+r-1}$: $(n+r)(n+r-1) - 6(n+r) = (n+r)(n+r-7)$.
- Power $x^{n+r}$: $(n+r) - 3$.

So the equation becomes
$$\sum_{n=0}^{\infty} (n+r)(n+r-7)c_n x^{n+r-1} + \sum_{n=0}^{\infty} (n+r-3)c_n x^{n+r} = 0.$$

### a) Show that the indicial roots differ by an integer.

From the lowest power $x^{r-1}$ ($n = 0$ in the first sum):
$$r(r - 7)c_0 = 0 \implies r(r-7) = 0 \implies r_1 = 7, \quad r_2 = 0.$$
The difference is $r_1 - r_2 = 7 - 0 = 7 \in \mathbb{Z}^+$, an integer.

---

### b) Larger root $r_1 = 7$: how many solutions?

The coefficient of $x^{k+r}$ ($k \ge 0$) receives $(n = k+1)$ from the first sum and $(n = k)$ from the second sum:
$$(k+r+1)(k+r-6)c_{k+1} + (k+r-3)c_k = 0.$$

With $r_1 = 7$:
$$(k+8)(k+1)c_{k+1} + (k+4)c_k = 0 \implies c_{k+1} = -\frac{k+4}{(k+8)(k+1)} c_k \qquad (k \ge 0).$$

Computing the first few terms:
- $k = 0$: $c_1 = -\dfrac{4}{8\cdot 1}c_0 = -\dfrac{1}{2}c_0$.
- $k = 1$: $c_2 = -\dfrac{5}{9\cdot 2}c_1 = -\dfrac{5}{18}\left(-\dfrac{1}{2}c_0\right) = \dfrac{5}{36}c_0$.
- $k = 2$: $c_3 = -\dfrac{6}{10\cdot 3}c_2 = -\dfrac{1}{5}\cdot\dfrac{5}{36}c_0 = -\dfrac{1}{36}c_0$.

- **Answer:** **1** linearly independent solution (only one arbitrary constant, $c_0$):
  $$y_1(x) = x^7\left(1 - \frac{1}{2}x + \frac{5}{36}x^2 - \frac{1}{36}x^3 + \cdots\right).$$

---

### c) Smaller root $r_2 = 0$: how many solutions?

With $r_2 = 0$, the recurrence is:
$$(k+1)(k-6)c_{k+1} + (k-3)c_k = 0 \qquad (k \ge 0).$$

Evaluating term by term:
- $k = 0$: $(1)(-6)c_1 + (-3)c_0 = 0 \implies -6c_1 = 3c_0 \implies c_1 = -\frac{1}{2}c_0$.
- $k = 1$: $(2)(-5)c_2 + (-2)c_1 = 0 \implies -10c_2 = 2c_1 \implies c_2 = -\frac{1}{5}c_1 = \frac{1}{10}c_0$.
- $k = 2$: $(3)(-4)c_3 + (-1)c_2 = 0 \implies -12c_3 = c_2 \implies c_3 = -\frac{1}{120}c_0$.
- $k = 3$: $(4)(-3)c_4 + 0 \cdot c_3 = 0 \implies -12c_4 = 0 \implies c_4 = 0$.
- $k = 4$: $(5)(-2)c_5 + c_4 = 0 \implies -10c_5 = 0 \implies c_5 = 0$.
- $k = 5$: $(6)(-1)c_6 + 2c_5 = 0 \implies -6c_6 = 0 \implies c_6 = 0$.
- $k = 6$: $(7)(0)c_7 + 3c_6 = 0 \implies 0 = 0$, so **$c_7$ is arbitrary!**
- For $k \ge 7$: $c_{k+1} = -\dfrac{k-3}{(k+1)(k-6)}c_k$. At $k = 7$ this gives $c_8 = -\frac{4}{8\cdot 1}c_7 = -\frac{1}{2}c_7$, then $c_9 = -\frac{5}{9\cdot 2}c_8 = \frac{5}{36}c_7$, $\dots$ — the exact same chain as $r_1 = 7$ with $c_0$ replaced by $c_7$.

- **Answer:** **2** linearly independent solutions (both $c_0$ and $c_7$ are arbitrary, so there is **no** $\ln x$ term):
  $$y(x) = c_0\left(1 - \frac{1}{2}x + \frac{1}{10}x^2 - \frac{1}{120}x^3\right) + c_7 x^7\left(1 - \frac{1}{2}x + \frac{5}{36}x^2 - \frac{1}{36}x^3 + \cdots\right).$$

---

## 5. Irregular Singular Point Substitution: $x^4 y'' + \lambda y = 0$

### a) Show that $t = 1/x$ yields $\dfrac{d^2y}{dt^2} + \dfrac{2}{t}\dfrac{dy}{dt} + \lambda y = 0$.

With $t = x^{-1}$ (on $x > 0$), we have $\dfrac{dt}{dx} = -x^{-2} = -t^2$. By the chain rule:
$$\frac{dy}{dx} = \frac{dy}{dt}\frac{dt}{dx} = -t^2 \frac{dy}{dt}.$$
Differentiating again with respect to $x$:
$$\frac{d^2y}{dx^2} = \frac{d}{dt}\!\left(-t^2 \frac{dy}{dt}\right)\frac{dt}{dx} = \left(-t^2 \frac{d^2y}{dt^2} - 2t\frac{dy}{dt}\right)(-t^2) = t^4 \frac{d^2y}{dt^2} + 2t^3 \frac{dy}{dt}.$$
Substituting $x^4 = t^{-4}$ into $x^4 y'' + \lambda y = 0$:
$$t^{-4}\!\left(t^4 \frac{d^2y}{dt^2} + 2t^3 \frac{dy}{dt}\right) + \lambda y = 0 \implies \frac{d^2y}{dt^2} + \frac{2}{t}\frac{dy}{dt} + \lambda y = 0.$$

---

### b) Solve the equation about the regular singular point $t = 0$.

Multiply by $t$: $t y'' + 2y' + \lambda t y = 0$. Substitute $y = \sum_{n=0}^{\infty} c_n t^{n+r}$ ($c_0 \neq 0$):
- $ty'' + 2y' = \displaystyle\sum_{n=0}^{\infty}\bigl[(n+r)(n+r-1) + 2(n+r)\bigr]c_n t^{n+r-1} = \sum_{n=0}^{\infty}(n+r)(n+r+1)c_n t^{n+r-1}$.
- $\lambda ty = \displaystyle \lambda\sum_{n=0}^{\infty} c_n t^{n+r+1}$.

So:
$$\sum_{n=0}^{\infty} (n+r)(n+r+1) c_n t^{n+r-1} + \lambda \sum_{n=0}^{\infty} c_n t^{n+r+1} = 0.$$

- **Indicial equation** ($n = 0$, power $t^{r-1}$):
  $$r(r + 1) = 0 \implies r_1 = 0, \quad r_2 = -1.$$
- Using the smaller root **$r_2 = -1$**: the sums become
  $$\sum_{n=0}^{\infty} (n-1)n\,c_n t^{n-2} + \lambda\sum_{n=0}^{\infty} c_n t^{n} = 0.$$
  - $n = 0$: $(-1)(0)c_0 t^{-2} = 0$ — the indicial equation, satisfied identically.
  - $n = 1$: $(0)(1)c_1 t^{-1} = 0 \implies c_1$ is **arbitrary** (so both solutions appear with no $\ln t$ term!).
  - For $n \ge 2$: reindex the first sum with $k = n-2$ (so $n = k+2$); the second sum is already in powers of $t^k$:
    $$\sum_{k=0}^{\infty} (k+1)(k+2)c_{k+2}t^k + \lambda\sum_{k=0}^{\infty} c_k t^k = 0 \implies (k+1)(k+2)c_{k+2} + \lambda c_k = 0.$$
    Hence
    $$c_{k+2} = -\frac{\lambda}{(k+1)(k+2)}c_k \qquad (k \ge 0).$$
  - $k = 0$: $c_2 = -\dfrac{\lambda}{1\cdot 2}c_0 = -\dfrac{\lambda}{2}c_0$; $k = 1$: $c_3 = -\dfrac{\lambda}{2\cdot 3}c_1 = -\dfrac{\lambda}{6}c_1$.
  - **Even terms (from $c_0$):**
    $$c_{2m} = \frac{(-\lambda)^m}{(1\cdot 2)(3\cdot 4)\cdots\bigl((2m-1)(2m)\bigr)}c_0 = \frac{(-1)^m \lambda^m}{(2m)!}c_0.$$
  - **Odd terms (from $c_1$):**
    $$c_{2m+1} = \frac{(-\lambda)^m}{(2\cdot 3)(4\cdot 5)\cdots\bigl((2m)(2m+1)\bigr)}c_1 = \frac{(-1)^m \lambda^m}{(2m+1)!}c_1 \qquad (m \ge 0;\ \text{for } m=0,\ c_1/1! = c_1\ \checkmark).$$

$$y(t) = c_0 t^{-1}\sum_{m=0}^{\infty} \frac{(-1)^m \lambda^m t^{2m}}{(2m)!} + c_1 t^{-1}\sum_{m=0}^{\infty} \frac{(-1)^m \lambda^m t^{2m+1}}{(2m+1)!}.$$

---

### c) Express each series solution of the original equation in terms of elementary functions.

Assuming $\lambda > 0$, compare the two series in (b) with the Maclaurin series
$$\cos(\sqrt{\lambda}\,t) = \sum_{m=0}^{\infty} \frac{(-1)^m (\sqrt{\lambda}\,t)^{2m}}{(2m)!} = \sum_{m=0}^{\infty} \frac{(-1)^m \lambda^m t^{2m}}{(2m)!},$$
$$\frac{\sin(\sqrt{\lambda}\,t)}{\sqrt{\lambda}} = \sum_{m=0}^{\infty} \frac{(-1)^m (\sqrt{\lambda}\,t)^{2m+1}}{(2m+1)!\,\sqrt{\lambda}} = \sum_{m=0}^{\infty} \frac{(-1)^m \lambda^m t^{2m+1}}{(2m+1)!}.$$
Hence
$$y(t) = c_0\,\frac{\cos(\sqrt{\lambda}\,t)}{t} + c_1\,\frac{\sin(\sqrt{\lambda}\,t)}{\sqrt{\lambda}\,t}.$$
So a basis of solutions in $t$ is
$$y_1(t) = \frac{\cos(\sqrt{\lambda}\,t)}{t}, \qquad y_2(t) = \frac{\sin(\sqrt{\lambda}\,t)}{\sqrt{\lambda}\,t}.$$

Substituting back $t = 1/x$:
$$y_1(x) = x\cos\!\left(\frac{\sqrt{\lambda}}{x}\right), \qquad y_2(x) = \frac{x}{\sqrt{\lambda}}\sin\!\left(\frac{\sqrt{\lambda}}{x}\right).$$
Since $\frac{1}{\sqrt{\lambda}}$ is a constant, it may be absorbed into $C_2$; equivalently we may take $y_2(x) = x\sin\!\left(\frac{\sqrt{\lambda}}{x}\right)$.

**General solution (for $\lambda > 0$):**
$$y(x) = C_1 x\cos\!\left(\frac{\sqrt{\lambda}}{x}\right) + C_2 x\sin\!\left(\frac{\sqrt{\lambda}}{x}\right).$$

*(Check: for $y = x\cos(\sqrt{\lambda}/x)$, writing $a = \sqrt{\lambda}$, $y' = \cos(a/x) + \frac{a}{x}\sin(a/x)$ and $y'' = -\frac{a^2}{x^3}\cos(a/x)$, so $x^4y'' + \lambda y = -a^2 x\cos(a/x) + a^2 x\cos(a/x) = 0$ ✓; the check for $x\sin(a/x)$ is analogous.)*

*(Note: if $\lambda = 0$, $x^4y'' = 0 \implies y'' = 0$, so $y(x) = C_1 x + C_2$; if $\lambda < 0$, write $\mu = \sqrt{|\lambda|}$ and replace $\cos, \sin$ with $\cosh, \sinh$: $y(x) = C_1 x\cosh(\mu/x) + C_2 x\sinh(\mu/x)$.)*
