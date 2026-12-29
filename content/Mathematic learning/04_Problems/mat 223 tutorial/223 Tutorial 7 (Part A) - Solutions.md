# 223 Tutorial 7 (Part A) — Solutions & Exam Quick Review

> **Note on the source file:** a few symbols in the original Markdown are corrupted (`�`). I have interpreted them as:
> - Q2: frequency $a$, i.e. $e^{iat}=\cos at+i\sin at$, find $\mathcal L\{\sin at\}$ and $\mathcal L\{\cos at\}$.
> - Q4: $g(t)=e^{-2t}\sin 4t$.
> - Q6(c): $f(t)=(t^2+4)e^{2t}-e^{-t}\cos t$.
>
> If your original has a different frequency in Q6(c), replace the final denominator accordingly (see the note at the end).

Throughout, assume $s$ is real unless stated otherwise. The usual convergence condition is written with each answer.

---

## 1. Induction proof of $\mathcal L\{t^n\}=\dfrac{n!}{s^{n+1}}$

**Given recurrence:**

$$
\mathcal L\{t^n\}=\frac{n}{s}\,\mathcal L\{t^{n-1}\},\qquad n\ge 1.
$$

**Base case ($n=0$):**

$$
\mathcal L\{1\}=\int_0^\infty e^{-st}\,dt=\frac1s=\frac{0!}{s^{1}},\qquad s>0.
$$

**Inductive step:** Assume for some integer $k\ge 0$ that

$$
\mathcal L\{t^k\}=\frac{k!}{s^{k+1}}.
$$

Then, using the given recurrence with $n=k+1$,

$$
\mathcal L\{t^{k+1}\}
=\frac{k+1}{s}\,\mathcal L\{t^k\}
=\frac{k+1}{s}\cdot\frac{k!}{s^{k+1}}
=\frac{(k+1)!}{s^{k+2}}.
$$

Thus the formula holds for $k+1$. By mathematical induction,

**Answer:**

$$
\mathcal L\{t^n\}=\frac{n!}{s^{n+1}},\qquad n=0,1,2,\dots,\quad s>0.
$$

---

## 2. Laplace transforms of $\sin at$ and $\cos at$ using Euler's formula

Euler's formula:

$$
e^{iat}=\cos at+i\sin at.
$$

First compute

$$
\mathcal L\{e^{iat}\}
=\int_0^\infty e^{-st}e^{iat}\,dt
=\int_0^\infty e^{-(s-ia)t}\,dt
=\frac{1}{s-ia},\qquad s>0.
$$

Rationalise the denominator:

$$
\frac{1}{s-ia}=\frac{s+ia}{s^2+a^2}
=\frac{s}{s^2+a^2}+i\frac{a}{s^2+a^2}.
$$

On the other hand, by linearity of $\mathcal L$ and Euler's formula,

$$
\mathcal L\{e^{iat}\}
=\mathcal L\{\cos at\}+i\,\mathcal L\{\sin at\}.
$$

Equating real and imaginary parts (for real $s$ and real $a$):

**Answer:**

$$
\mathcal L\{\cos at\}=\frac{s}{s^2+a^2},\qquad
\mathcal L\{\sin at\}=\frac{a}{s^2+a^2},\qquad s>0.
$$

---

## 3. Piecewise functions from the definition

$$
\mathcal L\{f(t)\}=\int_0^\infty e^{-st}f(t)\,dt.
$$

### 3(a)

$$
f(t)=
\begin{cases}
1, & 0\le t<2,\\
t-2, & t\ge 2.
\end{cases}
$$

Split the integral at $t=2$:

$$
\mathcal L\{f\}
=\int_0^2 e^{-st}\,dt+\int_2^\infty (t-2)e^{-st}\,dt.
$$

For the first integral:

$$
\int_0^2 e^{-st}\,dt
=\left[-\frac{e^{-st}}{s}\right]_0^2
=\frac{1-e^{-2s}}{s}.
$$

For the second integral, substitute $u=t-2$:

$$
\int_2^\infty (t-2)e^{-st}\,dt
=\int_0^\infty u\,e^{-s(u+2)}\,du
=e^{-2s}\int_0^\infty u e^{-su}\,du
=e^{-2s}\cdot\frac{1}{s^2}.
$$

Therefore,

**Answer:**

$$
\mathcal L\{f(t)\}
=\frac{1-e^{-2s}}{s}+\frac{e^{-2s}}{s^2}
=\frac{s-(s-1)e^{-2s}}{s^2},\qquad s>0.
$$

### 3(b)

$$
f(t)=
\begin{cases}
t^2, & 0\le t\le 1,\\
5-t, & 1<t\le 2,\\
6, & t>2.
\end{cases}
$$

Split into three integrals:

$$
\mathcal L\{f\}
=\underbrace{\int_0^1 t^2e^{-st}\,dt}_{I_1}
+\underbrace{\int_1^2 (5-t)e^{-st}\,dt}_{I_2}
+\underbrace{\int_2^\infty 6e^{-st}\,dt}_{I_3}.
$$

**First integral:**

$$
I_1
=\left[-e^{-st}\left(\frac{t^2}{s}+\frac{2t}{s^2}+\frac{2}{s^3}\right)\right]_0^1
=\frac{2}{s^3}-e^{-s}\left(\frac1s+\frac{2}{s^2}+\frac{2}{s^3}\right).
$$

**Second integral:**

$$
I_2
=\left[e^{-st}\left(\frac{t-5}{s}+\frac{1}{s^2}\right)\right]_1^2
=e^{-2s}\left(-\frac3s+\frac{1}{s^2}\right)
+e^{-s}\left(\frac4s-\frac{1}{s^2}\right).
$$

**Third integral:**

$$
I_3=\int_2^\infty 6e^{-st}\,dt=\frac{6e^{-2s}}{s}.
$$

Adding and collecting like terms:

**Answer:**

$$
\mathcal L\{f(t)\}
=\frac{2}{s^3}
+e^{-s}\left(\frac3s-\frac{3}{s^2}-\frac{2}{s^3}\right)
+e^{-2s}\left(\frac3s+\frac{1}{s^2}\right),\qquad s>0.
$$

**Shortcut check (step functions):**

$$
f(t)=t^2+(5-t-t^2)H(t-1)+(1+t)H(t-2),
$$

which gives the same result after shifting $s\mapsto s$ and using $\mathcal L\{t^n\}=n!/s^{n+1}$.

---

## 4. Laplace transform of $g(t)=e^{-2t}\sin 4t$ and its validity

Use the first-shift theorem:

$$
\mathcal L\{e^{at}f(t)\}=F(s-a),
$$

where $F(s)=\mathcal L\{f(t)\}$.

Here $a=-2$ and $f(t)=\sin 4t$, so

$$
F(s)=\mathcal L\{\sin 4t\}=\frac{4}{s^2+16},\qquad s>0.
$$

Hence,

**Answer:**

$$
\mathcal L\{g(t)\}
=\frac{4}{(s+2)^2+16},\qquad \operatorname{Re} s>-2.
$$

**Why $s>-2$?** The shifted transform is valid when $s+2>0$, i.e. $s>-2$. Equivalently,

$$
|g(t)|\le e^{-2t},
$$

so

$$
\int_0^\infty e^{-st}|g(t)|\,dt\le\int_0^\infty e^{-(s+2)t}\,dt<\infty
\qquad\text{for } s>-2.
$$

---

## 5. Laplace transform of $g'(t)$

We have

$$
G(s)=\mathcal L\{g(t)\}=\frac{4}{(s+2)^2+16},\qquad g(0)=e^0\sin 0=0.
$$

By the derivative theorem,

$$
\mathcal L\{g'(t)\}=sG(s)-g(0)
=s\cdot\frac{4}{(s+2)^2+16}-0
=\frac{4s}{(s+2)^2+16}.
$$

Valid for $\operatorname{Re} s>-2$.

**Answer:**

$$
\mathcal L\{g'(t)\}=\frac{4s}{(s+2)^2+16},\qquad \operatorname{Re} s>-2.
$$

**Direct check:** differentiating

$$
g'(t)=-2e^{-2t}\sin 4t+4e^{-2t}\cos 4t,
$$

so

$$
\mathcal L\{g'\}
=-2\cdot\frac{4}{(s+2)^2+16}
+4\cdot\frac{s+2}{(s+2)^2+16}
=\frac{4s}{(s+2)^2+16}.
$$

---

## 6. Laplace transforms using the table

Standard table entries used:

$$
\mathcal L\{1\}=\frac1s,\qquad
\mathcal L\{t^n\}=\frac{n!}{s^{n+1}},\qquad
\mathcal L\{e^{at}\}=\frac{1}{s-a},
$$

$$
\mathcal L\{\sin bt\}=\frac{b}{s^2+b^2},\qquad
\mathcal L\{\cos bt\}=\frac{s}{s^2+b^2}.
$$

### 6(a) $f(t)=t^3+5t-2$

**Answer:**

$$
\mathcal L\{f(t)\}
=\frac{3!}{s^4}+5\cdot\frac{1!}{s^2}-\frac{2}{s}
=\frac{6}{s^4}+\frac{5}{s^2}-\frac{2}{s},\qquad s>0.
$$

### 6(b) $f(t)=e^{2t}(t^3+5t-2)$

Let $F(s)=\mathcal L\{t^3+5t-2\}=\dfrac{6}{s^4}+\dfrac{5}{s^2}-\dfrac{2}{s}$.

By the first-shift theorem, replace $s$ by $s-2$:

**Answer:**

$$
\mathcal L\{f(t)\}
=\frac{6}{(s-2)^4}+\frac{5}{(s-2)^2}-\frac{2}{s-2},\qquad s>2.
$$

### 6(c) $f(t)=(t^2+4)e^{2t}-e^{-t}\cos t$

First,

$$
\mathcal L\{(t^2+4)e^{2t}\}
=\mathcal L\{t^2e^{2t}\}+4\mathcal L\{e^{2t}\}
=\frac{2}{(s-2)^3}+\frac{4}{s-2}.
$$

Second, using $\mathcal L\{\cos t\}=\dfrac{s}{s^2+1}$ and shifting $s\mapsto s+1$:

$$
\mathcal L\{e^{-t}\cos t\}
=\frac{s+1}{(s+1)^2+1}.
$$

Therefore,

**Answer:**

$$
\mathcal L\{f(t)\}
=\frac{2}{(s-2)^3}+\frac{4}{s-2}
-\frac{s+1}{(s+1)^2+1},\qquad s>2.
$$

> If Q6(c) was actually $\cos bt$ instead of $\cos t$, the last term becomes
> $\dfrac{s+1}{(s+1)^2+b^2}$.

---

# Quick Exam Review

## 1. Must-know table

| $f(t)$ | $F(s)=\mathcal L\{f(t)\}$ | Typical domain |
|---|---|---|
| $1$ | $\dfrac1s$ | $s>0$ |
| $t^n$ | $\dfrac{n!}{s^{n+1}}$ | $s>0$ |
| $e^{at}$ | $\dfrac{1}{s-a}$ | $s>a$ |
| $\sin bt$ | $\dfrac{b}{s^2+b^2}$ | $s>0$ |
| $\cos bt$ | $\dfrac{s}{s^2+b^2}$ | $s>0$ |
| $e^{at}\sin bt$ | $\dfrac{b}{(s-a)^2+b^2}$ | $s>a$ |
| $e^{at}\cos bt$ | $\dfrac{s-a}{(s-a)^2+b^2}$ | $s>a$ |

## 2. Key properties

- **Linearity:** $\mathcal L\{\alpha f+\beta g\}=\alpha F(s)+\beta G(s)$.
- **First shift:** $\mathcal L\{e^{at}f(t)\}=F(s-a)$. Replace **every** $s$ by $s-a$, and shift the domain: $s>a$ (if $F$ was valid for $s>0$).
- **Derivative:** $\mathcal L\{f'(t)\}=sF(s)-f(0)$.
- **Second derivative:** $\mathcal L\{f''(t)\}=s^2F(s)-sf(0)-f'(0)$.
- **Multiplication by $t$:** $\mathcal L\{tf(t)\}=-F'(s)$.
- **Recurrence for powers:** $\mathcal L\{t^n\}=\dfrac{n}{s}\mathcal L\{t^{n-1}\}$.
- **Piecewise functions:** split the integral at each breakpoint. If a piece looks like a shifted function, substitute $u=t-c$ to bring out $e^{-cs}$.

## 3. Problem-type workflow

1. **Polynomial / exponential / trig?** Match the table directly.
2. **Has a factor $e^{at}$?** Compute the transform of the rest first, then replace $s\to s-a$.
3. **Piecewise?** Write one integral per interval; integrate carefully; collect $1$, $e^{-s}$, $e^{-2s}$ terms.
4. **Asks for $g'$?** Prefer $\mathcal L\{g'\}=sG(s)-g(0)$; check $g(0)$ first.
5. **Always state the domain** by checking the rightmost exponential growth rate (or the shifted inequality).

## 4. Common traps

- **Shift sign:** $e^{-2t}\sin 4t$ gives $(s+2)^2+16$, not $(s-2)^2+16$.
- **Shift domain:** $e^{2t}$ shifts $s>0$ to $s>2$; $e^{-2t}$ shifts it to $s>-2$.
- **Do not forget $g(0)$** in $\mathcal L\{g'\}=sG(s)-g(0)$ (it happens to be $0$ in Q5).
- **Factorial:** $\mathcal L\{t^3\}=3!/s^4=6/s^4$, not $3/s^4$.
- **Sine vs cosine numerator:** sine has $b$ on top; cosine has $s$ (or $s-a$) on top.
- **Piecewise jumps:** values at a single point do not affect the Laplace transform, but you must still split the integral at the correct breakpoints.
- **Sanity check:** as $s\to\infty$, $F(s)\sim f(0^+)/s$ for bounded $f$; for $f(t)=t^n$, $F(s)\sim n!/s^{n+1}$.

## 5. Quick active-recall drill

Cover the answers and try:

1. $\mathcal L\{t^4\}$ → $\dfrac{24}{s^5}$.
2. $\mathcal L\{e^{3t}t^2\}$ → $\dfrac{2}{(s-3)^3}$, $s>3$.
3. $\mathcal L\{e^{-t}\sin 2t\}$ → $\dfrac{2}{(s+1)^2+4}$, $s>-1$.
4. If $F(s)=\mathcal L\{f(t)\}$ and $f(0)=2$, then $\mathcal L\{f'\}=sF(s)-2$.
5. $\mathcal L\{e^{-t}\cos 3t\}$ → $\dfrac{s+1}{(s+1)^2+9}$, $s>-1$.
