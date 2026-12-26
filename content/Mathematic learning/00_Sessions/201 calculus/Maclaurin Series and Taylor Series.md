---
tags:
  - calculus
  - power-series
  - maclaurin-series
  - taylor-series
  - interpolation
  - approximation
---
# Maclaurin Series and Taylor Series

## 1. The Core Motivation: Why Infinite Polynomials?

In calculus and practical analysis, functions like $\sin(x)$, $\cos(x)$, $e^x$, and $\ln(x)$ are **transcendental**—they cannot be evaluated, differentiated, or integrated using basic four-function arithmetic ($+, -, \times, \div$).

**Polynomials**, by contrast, are the simplest functions in all of mathematics:
- They are easy to evaluate with simple multiplications and additions.
- Their derivatives and antiderivatives are trivial (via the power rule).

Mathematicians asked: **Can we represent any smooth, infinitely differentiable function $f(x)$ as an "infinite polynomial" (power series)?**

$$f(x) = c_0 + c_1 x + c_2 x^2 + c_3 x^3 + c_4 x^4 + \dots = \sum_{n=0}^{\infty} c_n x^n$$

---

## 2. How the Series Was Discovered

### A. The Derivative-Matching Mechanism (Maclaurin's Derivation)

^af0cd0

To make a polynomial $P(x)$ mimic $f(x)$ near $x = 0$, we require $P(x)$ and $f(x)$ to share the exact same value, slope, curvature, and all higher rates of change at the center $x = 0$.

Suppose:

$$P(x) = c_0 + c_1 x + c_2 x^2 + c_3 x^3 + c_4 x^4 + \dots$$

1. **Match function values at $x = 0$**:
   $$P(0) = c_0 \implies c_0 = f(0)$$

2. **Match slopes (tangent line)** by differentiating once:
   $$P'(x) = c_1 + 2c_2 x + 3c_3 x^2 + 4c_4 x^3 + \dots$$
   Evaluating at $x = 0$:
   $$P'(0) = c_1 \implies c_1 = f'(0)$$

3. **Match curvature (concavity)** by differentiating twice:
   $$P''(x) = 2c_2 + (3 \cdot 2)c_3 x + (4 \cdot 3)c_4 x^2 + \dots$$
   Evaluating at $x = 0$:
   $$P''(0) = 2 \cdot c_2 \implies c_2 = \frac{f''(0)}{2!}$$

4. **Match higher-order rates of change**:
   By the power rule, differentiating $x^n$ repeatedly produces $n \cdot (n-1) \cdot (n-2) \cdots 1 = n!$.
   Evaluating the $n$-th derivative at $0$:
   $$P^{(n)}(0) = n! \cdot c_n \implies c_n = \frac{f^{(n)}(0)}{n!}$$

Substituting each coefficient $c_n$ back into $P(x)$ gives the **Maclaurin series**:

> [!definition]
> 
> $$f(x) = f(0) + f'(0)x + \frac{f''(0)}{2!}x^2 + \frac{f'''(0)}{3!}x^3 + \dots = \sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!} x^n$$
> 

---

### B. Shifting the Center: Taylor's General Series

The Maclaurin series is anchored exclusively at the origin $x = 0$. If we want to approximate a function near an arbitrary point $x = a$ (for instance, approximating $\ln(x)$ near $a = 1$, where $\ln(0)$ is undefined), we replace $x$ with the shifted distance $(x - a)$:

> [!definition]
> 
> $$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!} (x - a)^n$$
> 

This general form was published by **Brook Taylor** in 1715. Colin Maclaurin popularized the special case centered at $a = 0$ in his 1742 *Treatise of Fluxions*.

---

### C. The Historical Foundation: From Finite Differences to Continuous Limits

Brook Taylor did not derive the formula simply by guessing an infinite polynomial and differentiating it. Instead, he worked from **finite difference calculus** (discrete step mathematics established by Isaac Newton and James Gregory).

In discrete steps of size $h$:
- $f(x + h) = f(x) + \Delta f(x)$
- $f(x + 2h) = f(x) + 2\Delta f(x) + \Delta^2 f(x)$
- $f(x + nh) = \sum_{k=0}^{n} \binom{n}{k} \Delta^k f(x)$ *(Gregory-Newton interpolation formula)*

Taylor investigated what happens when the discrete step size $h \to 0$ while the total distance $\Delta x = nh$ is held fixed:
- The finite differences $\frac{\Delta^k f(x)}{h^k}$ become continuous derivatives $f^{(k)}(x)$.
- The binomial coefficients $\binom{n}{k}$ scale as $\frac{n^k}{k!} = \frac{(nh)^k}{k! h^k}$.

Taking this limit directly produced Taylor's continuous expansion formula:

$$f(x + h) = f(x) + f'(x)h + \frac{f''(x)}{2!}h^2 + \frac{f'''(x)}{3!}h^3 + \dots$$

---

## 3. The Deep Connection: Why Newton is the Bridge from Lagrange to Taylor

We studied **Lagrange interpolation** in [[Problem Chapter 3 Function#Question 6 (Lagrange Interpolation)|Problem Chapter 3 (Question 6: Lagrange Interpolation)]], where a polynomial matches $f(x)$ at $n$ distinct points $x_0, x_1, \dots, x_{n-1}$:

$$P(x) = \sum_{i=0}^{n-1} f(x_i) \prod_{j \neq i} \frac{x - x_j}{x_i - x_j}$$

We want to know what happens when all points coalesce into a single point $a$ ($x_i \to a$). 

### The Problem with Direct Lagrange Limits
If you try to take the limit $x_i \to a$ directly on Lagrange’s raw formula, every denominator $(x_i - x_j)$ becomes zero, yielding an indeterminate $\frac{0}{0}$ mess. Lagrange’s formula is symmetric across all points, which obscures how derivatives emerge.

**Newton’s Divided-Difference Form is the essential algebraic bridge.**

```
   Lagrange Form (Symmetric fractions)
              │
              │  Algebraic rearrangement (nested basis)
              ▼
   Newton Form (Hierarchical building blocks)
              │
              │  Take limit as points coalesce: x_i -> a
              ▼
   Taylor Polynomial (Single-point derivatives & factorials)
```

---

### A. The 2-Point Algebraic Bridge (Step-by-Step)

For two points $x_0$ and $x_1$, Lagrange's formula is:

$$P_1(x) = f(x_0) \frac{x - x_1}{x_0 - x_1} + f(x_1) \frac{x - x_0}{x_1 - x_0}$$

Rewrite the first fraction by splitting the numerator: $(x - x_1) = (x - x_0) + (x_0 - x_1)$:

$$\frac{x - x_1}{x_0 - x_1} = 1 - \frac{x - x_0}{x_1 - x_0}$$

Substitute this back into $P_1(x)$:

$$P_1(x) = f(x_0)\left(1 - \frac{x - x_0}{x_1 - x_0}\right) + f(x_1)\left(\frac{x - x_0}{x_1 - x_0}\right)$$

$$P_1(x) = f(x_0) + \left(\frac{f(x_1) - f(x_0)}{x_1 - x_0}\right)(x - x_0)$$

Notice what just happened:
1. The formula is now in **Newton's form**: a constant term $f(x_0)$ plus a slope term multiplying $(x - x_0)$.
2. Now take the limit as $x_1 \to x_0 = a$:
   $$\lim_{x_1 \to a} \frac{f(x_1) - f(a)}{x_1 - a} = f'(a)$$

The polynomial collapses directly into the **first-degree Taylor polynomial**:

$$P_1(x) = f(a) + f'(a)(x - a)$$


---

### B. The General $n$-Point Newton Bridge

Newton generalized this by constructing the polynomial in nested "Lego blocks":

$$P(x) = c_0 + c_1(x - x_0) + c_2(x - x_0)(x - x_1) + c_3(x - x_0)(x - x_1)(x - x_2) + \dots$$

Where the coefficients $c_k$ are **divided differences** (slopes of slopes):
- $c_0 = f(x_0)$
- $c_1 = \frac{f(x_1) - f(x_0)}{x_1 - x_0} = f[x_0, x_1]$
- $c_2 = \frac{f[x_1, x_2] - f[x_0, x_1]}{x_2 - x_0} = f[x_0, x_1, x_2]$

By the Mean Value Theorem, divided differences satisfy:

$$f[x_0, x_1, \dots, x_k] = \frac{f^{(k)}(\xi)}{k!}$$

for some $\xi$ between the points.

#### When all points collide into $a$ ($x_0, x_1, \dots, x_k \to a$):
1. **The factors**:
   $$(x - x_0)(x - x_1) \cdots (x - x_{k-1}) \longrightarrow (x - a)^k$$
2. **The coefficients**:
   $$\xi \to a \implies c_k \longrightarrow \frac{f^{(k)}(a)}{k!}$$

Newton’s polynomial becomes:

$$P(x) = f(a) + f'(a)(x - a) + \frac{f''(a)}{2!}(x - a)^2 + \frac{f'''(a)}{3!}(x - a)^3 + \dots$$

which is the exact **Taylor polynomial**!

---

## 4. Why We Need Single-Point Series (Why Not Just Lagrange?)

| Feature                              | Lagrange Interpolation                                                                                            | Taylor / Maclaurin Series                                                                                  |
| :----------------------------------- | :---------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------- |
| **Data Required**                    | Function values at $n$ distinct points spread out.                                                                | Values and derivatives at **one single anchor point** ($a$ or $0$).                                        |
| **Circular Dependency**              | **Trapped**: To compute $\sin(0.01)$ via Lagrange, you need to already know values like $\sin(0.01), \sin(0.02)$. | **Free**: At $x = 0$, $\sin(0) = 0$ and derivatives are trivial integers ($1, 0, -1$).                     |
| **Extensibility**                    | Adding one more point forces **recomputing every term from scratch**.                                             | Adding higher accuracy simply means adding **one more term** ($+ \frac{f^{(n+1)}(a)}{(n+1)!}(x-a)^{n+1}$). |
| **Physics / Differential Equations** | Future points are unknown; cannot interpolate.                                                                    | Only requires initial conditions at present moment $t = 0$: $x(0), x'(0), x''(0)$.                         |

> [!remark]
> Lagrange interpolation include finite term while Taylor series include infinite term.  

---

## 5. Concrete Demonstration: Computing $\sin(0.01)$

Let $f(x) = \sin(x)$ centered at $a = 0$:

- $f(0) = \sin(0) = 0$
- $f'(0) = \cos(0) = 1$
- $f''(0) = -\sin(0) = 0$
- $f'''(0) = -\cos(0) = -1$
- $f^{(4)}(0) = \sin(0) = 0$
- $f^{(5)}(0) = \cos(0) = 1$

The Maclaurin series is:

$$\sin(x) = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \dots$$

To evaluate $\sin(0.01)$ to 10 decimal places, we only need the first two terms:

$$\sin(0.01) \approx 0.01 - \frac{(0.01)^3}{6} = 0.01 - \frac{0.000001}{6} \approx 0.0099998333...$$

---

## Further Reading & References

1. **Michael Spivak — *Calculus***
   - **Chapter 3 (Functions, Problem 6)**: The algebraic derivation of the Lagrange interpolation formula.
   - **Chapter 20 (Approximation by Polynomial Functions)**: Rigorous treatment of Taylor polynomials, the remainder term $R_n(x)$, and polynomial approximation.

2. **Richard L. Burden & J. Douglas Faires — *Numerical Analysis***
   - **Chapter: *Interpolation and Polynomial Approximation***
   - Covers Lagrange polynomials, proves Newton’s Divided-Difference theorem ($f[x_0,\dots,x_k] = \frac{f^{(k)}(\xi)}{k!}$), and introduces **Hermite Interpolation** (osculating polynomials) as the direct bridge to Taylor series.

3. **David M. Bressoud — *A Radical Approach to Real Analysis***
   - **Chapters 2 & 3**: A historical exploration showing how Newton, Gregory, and Taylor discovered power series directly from discrete finite differences.

4. **Morris Kline — *Mathematical Thought from Ancient to Modern Times***
   - Historical context on Brook Taylor’s *Methodus Incrementorum* (1715) and Colin Maclaurin’s *Treatise of Fluxions* (1742).


---

## Related Notes
- [[Problem Chapter 3 Function#Question 6 (Lagrange Interpolation)|Lagrange Interpolation (Problem Chapter 3, Question 6)]]
- [[Derivative]]


---
### Example $e^{x}$

^245515

Derive the Maclaurin series of the function $f(x)=e^{x}$ and find its radius of convergence.

By formula, the Maclaurin Series of $e^{x}$ is
$$
\begin{align}
e^{x}&= \sum_{i=0}^{\infty}  \frac{f^{(i)}(0)}{i!}x^{i} \\
\end{align}
$$
Since $f^{(i)}(0)=e^{0}=1$ for all $i\geq 0$. Hence,
$$
e^{x}=\sum_{i=0}^{\infty}  \frac{x^{i}}{i!}=1+x+ \frac{x^{2}}{2}+ \frac{x^{3}}{6}+\dots
$$
We apply the Ratio Test. Let $a_{i}=\frac{x^{i}}{i!}$. Then

$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty } \left\lvert \frac{x^{i+1}}{i!}\times \frac{(i+1)!}{x^{i}} \right\rvert \\
&= \lim_{ i \to \infty } \frac{\lvert x \rvert}{i+1} \\
&=0
\end{align}
$$
Therefore, by The Ratio Test, the series converges everywhere thus the radius of convergence is $\infty$.

### Example binomial series
Derive the Maclaurin series for $f(x)=(1+x)^{r}$, where $r$ is a real number. find its radius of convergence when $r$ is not a nonnegative integer. (This series is called the binomial series)

$$
\begin{align}
f(x)&=(1+x)^{r} \\
f'(x)&=r(1+x)^{r-1} \\
f''(x)&=r(r-1)(1+x)^{r-2} \\
f^{(i)}(x)&= \frac{r!}{(r-i)!}(1+x)^{r-i}
\end{align}
$$
When $x=0$,
$$
f^{(i)}(0)= \frac{r!}{(r-i)!}
$$

Hence, its Maclaurin series is
$$
\begin{align}
(1+x)^{r}&= \sum_{i=0}^{\infty} \frac{f^{(i)}(0)}{i!}x^{i} \\
&=\sum_{i=0}^{\infty}  \frac{r!}{i!(r-i)!}x^{i} \\
&= \sum_{i=0}^{\infty} \binom{r}{i}x^{i}
\end{align}
$$

We apply the Ratio Test. Let $a_{i}= \frac{r!}{i!(r-i)!}x^{i}$, hence we have

$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&=\lim_{ i \to \infty } \left\lvert  \frac{r!x^{i+1}}{(i+1)!(r-i-1)!} \times \frac{i!(r-i)!}{r!x^{i}} \right\rvert \\
&=\lim_{ i \to \infty }\left\lvert  \frac{r-i}{(i+1)}  \right\rvert \lvert x \rvert \\
&= 1 \lvert x \rvert
\end{align}
$$
By Ratio Test, the series converges when $\lvert x \rvert<1$.Hence, $R=1$.

> [!remark]
> $r!$ is not defined here because factorial only defined for integer, hence we should expand it rather than use factorial

> [!question]
> Does the Maclaurin series of a function really represent the function as  the sum of a power series?
> 
> We will present an example of an infinitely differentiable function whose Maclaurin series converges everywhere but represents the function at only one point.

---
## Significance of Taylor Series

Recall that
![[Mathematic learning/00_Sessions/201 calculus/Power Series#^6395ed|Power Series]]

> [!remark]
> It is not true for the converse, infinitely differentiable doesn't mean the function necessarily have a power series representation. (it need extra condition that $R_{\infty}(x)=0$).  
>
>Note that the representation means equal, so it is actually means analytic

> [!theorem] **Uniqueness Theorem for Power Series**
> Suppose $f$ is represented by the power series
> $$
> \begin{gathered}
> f(x)=\sum_{i=0}^{\infty} c_{i}(x-a)^{i} & \text{for }\lvert x-a \rvert<R
> \end{gathered}
> $$
> where $R>0$ is the radius of convergence. Then its coefficient are given by the formula
> $$
> c_{i}= \frac{f^{(i)}(a)}{i!}
> $$
> 

^3d5d7b

> [!remark]
> The theorem state that if a power series centered at $a$ represents a function $f$ within $R$, then this power series must be Taylor series of $f$ at $a$. If it is centered at $x=0$, then it is Maclaurin series. For example, [[Mathematic learning/00_Sessions/201 calculus/Power Series#^096777|Power Series]]


> [!remark]
> Logical Chain:
> 1) Term-by-term Differentiation Theorem:
> Suppose a function $f$ have power series representation, then by theorem the series obtained by differentiating term-by-term represent $f'$ at same $R$
> 2) The Corollary:
> Since the resulting series is still a power series in $R$, hence, by theorem we differentiate again and again (infinitely many times)
> 3) Uniqueness Theorem:
> Since $f^{(i)}(a)$ exists for all $i\geq 0$ and by the derivation [[Maclaurin Series and Taylor Series#^af0cd0]] , the coefficient is $\frac{f^{(i)}(a)}{i!}$

## Remark
[[5.1 Euler Method and Error Analysis#^f72c81]]

----
## Taylor Series May Not Sum to the Function

^b5ec37

Consider the function
$$
f(x)=\begin{cases}
e^{-1/x^{2}} & \text{if }x \neq 0 \\
0 & \text{if }x=0
\end{cases}
$$

It can be shown that $f^{(i)}(0)=0$ for all $i\geq 0$. Thus, its Maclaurin series is
$$
\sum_{i=0}^{\infty} \frac{f^{(i)}(0)}{i!}x^{i}= \sum_{i=0}^{\infty}  \frac{0}{i!}=0
$$
This is the zero power series, which converges for all real $x$. However, its sum equals $f(x)$ only when $x=0$.

> [!question]
> So when does a Taylor series sum to the function within its interval of convergence?

### Taylor Polynomial

> [!definition]
> Suppose $f$ is infinitely differentiable at $a$. The $n$-th degree Taylor polynomial of $f$ at $a$ (for $n\geq 1$), denoted by $T_{n}$ is
> $$
> T_{n}(x)=\sum_{i=0}^{n}  \frac{f^{(i)}(a)}{i!}(x-a)^{i}
> $$
> 

> [!remark]
> The Taylor polynomial $T_{n}$ can be view as n-th partial sum for the power series (Taylor series)

For a fixed real number $x$, the Taylor series becomes a series of real numbers, and $T_{n}(x)$ is its nth partial sum.

Therefore, by definition,

$$
\sum_{i=0}^{\infty} \frac{f^{(i)}(a)}{i!}(x-a)^{i}=\lim_{ n \to \infty } T_{n}(x)
$$
provided the series converges.

Let $R_{n}(x)=f(x)-T_{n}(x)$, for all $n\geq 1$. The function $R_{n}(x)$ is called the n-th remainder of the Taylor series.

For each $x$ such that $\lim_{ n \to \infty }R_{n}(x)=0$, we have
$$
\begin{align}
\sum_{i=0}^{\infty}  \frac{f^{(i)}(a)}{i!}(x-a)^{i}&= \lim_{ n \to \infty } T_{n}(x) \\
&=\lim_{ n \to \infty } (f(x)-R_{n}(x)) \\
&=f(x)-\lim_{ n \to \infty } R_{n}(x) \\
&=f(x)
\end{align}
$$

Hence, if $\lim_{ n \to \infty }R_{n}(x)=0$ whenever $\lvert x-a \rvert<R$ then
$$
f(x)=\sum_{i=1}^{\infty}  \frac{f^{(i)}(a)}{i!}(x-a)^{i}
$$
for all $\lvert x-a \rvert<R$.

> [!theorem]
> If $R_{n}(x)=f(x)-T_{n}(x)$, where $T_{n}(x)$ is the n-th degree Taylor polynomial, if 
> $$
> \begin{gathered}
> \lim_{ n \to \infty } R_{n}(x)=0 & \text{for }\lvert x-a \rvert<R
> \end{gathered}
> $$
> then,
> $$
> \begin{gathered}
> f(x)=\sum_{i=0}^{\infty} \frac{f^{(i)}(a)}{i!}(x-a)^{i} & \text{for }\lvert x-a \rvert<R
> \end{gathered}
> $$

To apply this theorem we need to determine if $\lim_{ n \to \infty }R_{n}(x)=0$ whenever $\lvert x-a \rvert\leq R$. (We know that $R_{n}(x)$ is construct using $f(x)$, but we don't even know $f(x)$)

## Taylor's Inequality

> [!theorem] Taylor's Inequality
> For any integer $n\geq 1$, if $\lvert f^{(n+1)}(x) \rvert\leq M$ whenever $\lvert x-a \rvert\leq d$, then the n-th remainder $R_{n}(x)$ of the Taylor series centered at $a$ satisfy the inequality
> $$
> \begin{gathered}
> \lvert R_{n}(x) \rvert\leq \frac{M}{(n+1)!}\lvert x-a \rvert^{n+1} & \text{wherever }\lvert x-a \rvert\leq d
> \end{gathered}
> $$

How to understand this?
It is speed limit law integrated over and over again.

1) **The speed limit ($n =0$)**
Suppose i approximate a function with the first term of Taylor polynomial: $T_{0}=f(a)$. Hence, the error is
$$
R_{0}(x)=f(x)-f(a)
$$
Note that it look like a definite integral, by the FTOC;
$$
f(x)-f(a)= \int_{a}^{x} f'(t) \, dt 
$$
Now suppose the 'rate of change' $\lvert f'(t) \rvert\leq M$ for all $t\in[a,x]$.

Hence,
$$
\begin{align}
\lvert f(x)-f(a) \rvert&= \left\lvert  \int_{a}^{x} f'(t) \, dt   \right\rvert \\
\lvert R_{n}(x) \rvert&\leq \int_{a}^{x} \lvert f'(t) \rvert \, dt  \tag*{(1)} \\
&\leq \int_{a}^{x} M \, dt  \\
&\leq M(x-a) \tag*{(2)}\\
&\leq \frac{M}{1!}(x-a)^{1}
\end{align}
$$

(1): we can view integration as taking limit of a series, hence by Triangle inequality the absolute of sum less than the sum of absolute. (assuming $x\geq a$)  ^c4b9c2

What if $x\leq a$? we approximate from lefthand side, then
$$
\int_{a}^{x} f'(t) \, dt =-\int_{x}^{a} f'(t) \, dt 
$$
and take the absolute value throw the minus sign then we have the same expression as above.

(2): Note that it is a corollary follow by Mean Value Theorem ![[9 The mean value theorem#^17553e]]

2) **n=1**
Now we approximate $f(x)$ up until second term $(n =1)$ of Taylor polynomial:
$$
T_{1}(x)=f(a)+f'(a)(x-a)
$$
It is a straight tangent line with $f'(a)$ is fixed. The error between the curve and the tangent line exists precisely because the true speed does not stay frozen at $f'(a)$. Hence, we should concern about $f''(t)$. Suppose 
$$
\lvert f''(t) \rvert\leq M
$$
By the the corollary again, we have
$$
\lvert f'(x)-f'(a) \rvert\leq M(t-a)
$$

To find $\lvert R_{1}(x) \rvert=\lvert f(x)-(f(a)+f'(a)(x-a))\rvert$,  Note that
$$
\begin{align}
\int_{a}^{x} f'(t)-f'(a) \, dt &= \int_{a}^{x} f'(t) \, dt -\int_{a}^{x} f'(a) \, dt  \\
&=f(x)-f(a)-[f'(a)t]^{x}_{a} \\
&=f(x)-f(a)-f'(a)(x-a) \\
&= R_{1}(x)
\end{align}
$$

Hence, we integrate the right hand side
$$
\begin{align}
\lvert R_{1}(x) \rvert&\leq \int_{a}^{x} M(t-a) \, dt  \\
&\leq \int_{a}^{x} Mt-Ma \, dt \\
&\leq \left[ \frac{Mt^{2}}{2}- Mat \right]^{x}_{a} \\
&\leq \left( \frac{Mx^{2}}{2}-Max \right)-\left( \frac{Ma^{2}}{2}-Ma^{2} \right) \\
&\leq \frac{M}{2}(x^{2}-2ax-a^{2}+2a^{2}) \\
&\leq \frac{M}{2}(x^{2}-2ax+a^{2}) \\
&\leq \frac{M}{2}(x-a)^{2}
\end{align}
$$
Now we can see the general pattern (by integrating $n$ times )
$$
\lvert R_{n}(x) \rvert\leq \frac{M}{(n+1)!}\lvert x-a \rvert^{n+1}
$$

> [!remark]
> The absolute value of $(x-a)$ is justified by [[Maclaurin Series and Taylor Series#^c4b9c2]]. (it work for $x\geq a$ or $x<a$)

### Prove $e^{x}$

> [!tip]
> Note that
> $$
> \begin{gathered}
> \lim_{ n \to \infty } \frac{x^{n}}{n!}=0 & \text{for any real number }x
> \end{gathered}
> $$
> In other words, $n!$ grows faster than $x^{n}$ for any fixed real number $x$.

^0b13c3

> [!question] How to show?
> Note that it is term of Maclaurin series of $e^{x}$: $\sum_{i=1}^{\infty} \frac{x^{i}}{i!}$ [[Maclaurin Series and Taylor Series#^245515]] and we prove that the series is converges everywhere and hence, $\lim_{ i \to \infty } \frac{x^{i}}{i!}=0$.


> [!theorem]
> The function $e^{x}$ is equal to the sum of its Maclaurin series for all real number $x$, that is,
> $$
> \begin{gathered}
> e^{x}=\sum_{i=0}^{\infty}  \frac{x^{i}}{i!} & \text{for all }x\in \mathbb{R}
> \end{gathered}
> $$
> 

Proof:
To show that the series represent $e^{x}$, we need to show that $\lim_{ n \to \infty }R_{n}(x)=0$ for every real number $x$, where $R_{n}(x)$ is the n-th remainder of the Maclaurin series.

Finding the bound $M$:
Fix an arbitrary integer $n\geq 1$ and $x$. We need a $M$ such that
$$
\begin{gathered}
\lvert f^{(n+1)}(t) \rvert\leq M  & \text{for }t\in[0,x]
\end{gathered}
$$

Note that for $f(t)=e^{t}$, $f^{(n+1)}(t)=e^{t}$. Since $f(t)$ is an increasing function, it follow that the upper bound for $f(t)$ in the interval $[0,x]$ is $f(x)=e^{x}$. Hence,

$$
\lvert f^{(n+1)}(t) \rvert\leq e^{x}
$$

Applying Taylor's Inequality:
$$
\begin{gathered}
0\leq\lvert R_{n}(x) \rvert\leq \frac{e^{x}}{(n+1)!}\lvert x \rvert^{n+1} & \text{for }t\in[0,x] 
\end{gathered}
$$

Note that for any fixed $x$, both $e^{x}$ and $\lvert x \rvert$ are fixed constants. Only $n$ is moving!

Taking limit $n\to \infty$:
$$
\lim_{ n \to \infty } \lvert R_{n}(x) \rvert= e^{x}\lim_{ n \to \infty } \frac{\lvert x \rvert^{n+1}}{(n+1)!}
$$
By [[Maclaurin Series and Taylor Series#^0b13c3]], it follow that $\lim_{ n \to \infty } \frac{\lvert x \rvert^{n+1}}{(n+1)!}=0$.

By Squeeze Theorem, it follow that 
$$
\lim_{ n \to \infty } \lvert R_{n}(x) \rvert=0\implies \lim_{ n \to \infty } R_{n}(x)=0
$$

Therefore, by theorem
$$
\begin{gathered}
e^{x}= \sum_{i=0}^{\infty}  \frac{x^{i}}{i!} & \text{for all }x\in \mathbb{R}
\end{gathered}
$$


> [!remark]
> We construct the $0$ part for the Taylor's Inequality to use the squeeze theorem. And Note that there are 2 variable here $t$ and $x$. Note that $t$ is a dummy variable, while $x$ is an fixed arbitrary number (destination) that we want to estimate.
> 
> We should use $x$ for $R_{n}(x)$ because the remainder is the error between the function and our polynomial evaluated at chosen point $x$:
> $$
> R_{n}(x)=f(x)-T_{n}(x)
> $$
> 

> [!question]
> Why we need to fix $x$?
> To take the limit $n\to \infty$

> [!question]
> Where is the condition $\lvert x-a \rvert<R$?
> 
We want to prove the theorem under assumption of $R=\infty$. Hence, we let $x$ to be arbitrary number and we let $t\in[0,x]$. Hence, by generalizing from the generic particular, it is true for $\lvert x \rvert\leq R$ where $R=\infty$.
>
> Or we can just fix an $x$ such that $\lvert x \rvert\leq d$. Then $M=e^{d}$

### Proof of $\sin x$


> [!theorem]
> The function $\sin x$ is equal to the sum of its Maclaurin series for all real numbers $x$, that is,
> $$
> \begin{gathered}
> \sin x= \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{2i+1}}{(2i+1)!} & \text{for all }x\in \mathbb{R}
> \end{gathered}
> $$
> 

Proof:
Identify the Maclaurin Series for $\sin x$:

By definition, Maclaurin Series is defined as
$$
\sum_{i=0}^{\infty}  \frac{f^{(i)}(0)}{i!}x^{i}
$$
$$
\begin{align}
f(0)&=\sin(0)=0 \\
f'(0)&=\cos(0)=1 \\
f''(0)&=-\sin(0)=0\\
f^{(3)}(0)&=-\cos(0)=-1
\end{align}
$$

Note that when $i=2\mathbb{Z}^{+}$, it follow that $f^{i}(0)=0$. Hence, the only term that contribute to the series is $f^{i}(0)$ when $i=2\mathbb{Z}^{+}+1$ and it is alternating. Hence, the Maclaurin Series for $\sin x$ is 

$$
\sum_{i=0}^{\infty} (-1)^{i} \frac{x^{2i+1}}{(2i+1)!}
$$

Show that it converges everywhere:
Let $a_{i}= (-1)^{i} \frac{x^{2i+1}}{(2i+1)!}$. Since $a_{i} \neq 0$ when $x \neq 0$, hence we should use Ratio Test:

$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty }  \left\lvert  \frac{x^{2i+3}}{(2i+3)!} \cdot \frac{(2i+1)!}{x^{2i+1}} \right\rvert \\
&=\lim_{ i \to \infty } \frac{1}{(2i+3)(2i+2)}  \lvert x^{2} \rvert \\
&=0
\end{align}
$$
Hence, by Ratio Test, it converges everywhere.

Prove the theorem using Taylor's Inequality:
Identify the $M$:
Let $f(t)=\sin t$. Note that $f^{(n)}(t)$ is either $\pm\cos t$ or $\pm\sin t$ for $n\geq 0$. Hence, an obvious upper bound for $f^{(n)}(t)$ is 1.

Let $M=1$,for $n\geq 0$,we fix a number $x$, we have
$$
\begin{gathered}
\lvert f^{(n+1)}(t) \rvert\leq 1  & \text{for }t\in[0,x]
\end{gathered}
$$

Applying the Taylor's Inequality:
$$
\begin{gathered}
0\leq\lvert R_{n}(x) \rvert\leq \frac{1}{(n+1)!}\lvert x \rvert^{n+1} & \text{for }t\in[0,x]
\end{gathered}
$$
By [[Maclaurin Series and Taylor Series#^0b13c3]], we have $\lim_{ n \to \infty } \frac{\lvert x \rvert^{n+1}}{(n+1)!}=0$. By the Squeeze Theorem, it follow that $\lim_{ n \to \infty }\lvert R_{n}(x) \rvert=0$ and thus $\lim_{ n \to \infty }R_{n}(x)=0$. Since $x$ is arbitrary, this holds for all $x\in \mathbb{R}$.

Hence, by theorem
$$
\begin{gathered}
\sin x=\sum_{i=0}^{\infty} (-1)^{i} \frac{x^{2i+1}}{(2i+1)!} & \text{for all }x\in \mathbb{R}
\end{gathered}
$$


> [!question]
> Why we use Maclaurin Series instead of Taylor's Series (centered at $a$)?
> 
> We use Maclaurin Series in general proof, standard formulas and approximate near 0 while we use Taylor's series when the function is not differentiable at $x=0$ or undefined, or we approximate near a specific value $a$.


---

### Proof of binomial series

> [!theorem]
> If $r$ is any real number, then
> $$
> \begin{gathered}
> (1+x)^{r}= \sum_{i=0}^{\infty} \binom{r}{i}x^{i} & \text{for }\lvert x \rvert<1,
> \end{gathered}
> $$
> 

> [!remark]
> The number $\binom{r}{i}$ are called the binomial coefficient. Note that it is exact the same formula for Binomial Theorem($r\in \mathbb{Z}$). But, here we obtained it using Maclaurin Series.

Note that we didn't prove using Taylor's Inequality, we prove using a trick that used by Euler.

Proof:
**The Secret Behind the Trick**:
Let $f(x)=(1+x)^{r}$. Note that
$$
f'(x)=r(1+x)^{r-1}
$$
We want to create a differential equation that only involved $y',y,x$. Hence, we multiply both side with $(1+x)$ to obtain $(1+x)^{r}$ on right hand side.

$$
\begin{align}
(1+x)y'&=r(1+x)^{r}=ry \\
y'+xy'&=ry \tag*{(1)}
\end{align}
$$
It is a DE with initial condition $y(0)=1$. Hence, we need to show that $g(x)=\sum_{i=0}^{\infty}\binom{r}{i}x^{i}$ satisfies the DE above.

**Differentiate the Series $g(x)$**:

Note that the first term ($i=0$) is just a constant 1, hence its derivative is 0, so we start with $i=1$:
$$
\begin{align}
g'(x)&= \sum_{i=1}^{\infty} i \binom{r}{i}x^{i-1}
\end{align}
$$
**Find $x\cdot g'(x)$**:
$$
x\cdot g'(x)= \sum_{i=1}^{\infty} i \binom{r}{i}x^{i}
$$
Since we want to satisfy (1), hence we need to make both term start with $i=0$:

For $g'(x)$ we shift the index by substituting $k=i-1$. Hence,
$$
g'(x)= \sum_{k=0}^{\infty} (k+1) \binom{r}{k+1}x^{k}
$$
Use $i$ as running index:
$$
g'(x)= \sum_{i=0}^{\infty} (i+1)\binom{r}{i+1}x^{i}
$$

For $x\cdot g'(x)$, Note that the series still the same if it start with $i=0$, hence
$$
x\cdot g'(x)= \sum_{i=0}^{\infty} i\binom{r}{i}x^{i}
$$

> [!question]
> Why we need to do this?
> Note that $g'(x)$ starting with $i=1$
> $$
> g'(x)= 1+\left[ 2\binom{r}{2} x\right]+\left[ 3\binom{r}{3}x^{2} \right]+\dots
> $$
> While starting $i=1$
> $$
> x\cdot g'(x)=\left[ 1\binom{r}{1}x \right]+\left[ 2\binom{r}{2}x^{2} \right]+\left[ 3\binom{r}{3} x^{3}\right]
> $$
> 
> Note that their power is not aligned and not start with $i=0$, hence we first shifting the index of $g'(x)$ so it start with $i=0$, while $x\cdot g'(x)$ we just add $i=0$ term in front

Hence,
$$
\begin{align}
x\cdot g'(x)+g'(x)&= \sum_{i=0}^{\infty} i\binom{r}{i}x^{i}+\sum_{i=0}^{\infty} (i+1)\binom{r}{i+1}x^{i} \\
&=\left( \sum_{i=0}^{\infty} i\binom{r}{i}+\sum_{i=0}^{\infty} (i+1)\binom{r}{i} \right)x^{i} \\
\end{align}
$$
Note that when we multiply a binomial coefficient by its lower index: ^69a3c1

$$
\begin{align}
k\binom{r}{k}&=k\cdot \frac{r(r-1)(r-2)\dots(r-k+1)}{k(k-1)!} \\
&= \frac{r(r-1)(r-2)\dots(r-k+1)}{(k-1)!} \\
&=r \cdot \frac{(r-1)(r-2)\dots(r-k+1)}{(k-1)!} \\
\end{align}
$$
Now inspect the fraction:
- It start at $r-1$
- It has $k-1$ terms (because initially it have $k$ term, we take out the $r$ it become $k-1$ term)
- It divide by $(k-1)!$

By definition it is
$$
\binom{r-1}{k-1}
$$
Multiply by the $r$ in front gives
$$
r\binom{r-1}{k-1}
$$

Note that we just pull out $r$ and the index inside -1. Hence,

$$
\begin{gathered}
k\binom{r}{k}=r\binom{r-1}{k-1} \\
(k+1)\binom{r}{k+1}= r \binom{r-1}{k}
\end{gathered}
$$
Hence, we sum them together
$$
\begin{align}
k\binom{r}{k}+(k+1)\binom{r}{k+1}&=r\left[ \binom{r-1}{k-1}+\binom{r-1}{k} \right] \\
&=r \binom{r}{k}\tag*{(1)}
\end{align}
$$

(1) is justified by Pascal identity [[Problem Chapter 2 Numbers of Various Sorts#^cfcd28]]

Hence, substitute back we get
$$
\begin{align}
x\cdot g'(x)+g'(x)&= r\sum_{i=0}^{\infty} \binom{r}{i}x^{i} \\
x\cdot g'(x)+g'(x)&=rg(x)
\end{align}
$$

> [!remark]
> We cannot stop here even though $g(x)$ is a solution of DE, but $f(x)$ not necessarily equal to $g(x)$ because the solution might be not unique.  
>
>Hence, we need to show that $g(x)$ belongs to the family of solutions:
> $$
> g(x)= C(1+x)^{r}
> $$
> Why we need to show?
> Because we need a self-contained calculus argument so we cannot cited Existence and Uniqueness Theorem from differential equation.

It is equivalent of showing $h(x)=\frac{g(x)}{(1+x)^{r}}=C$. [^1]To show this we only need to show $h'(x)=0$.

By Quotient Rule:
$$
\begin{align}
h'(x)&= \frac{g'(x)(1+x)^{r}-g(x) \cdot r(1+x)^{r-1}}{(1+x)^{2r}} \\
&= \frac{(1+x)^{r-1}[g'(x)(1+x)-r\cdot g(x)]}{(1+x)^{2r}}
\end{align}
$$

Note that since $g(x)$ is a solution of DE, it follow that
$$
\begin{align}
(1+x)g'(x)&=r\cdot g(x) \\
(1+x)g'(x)-r\cdot g(x)&=0
\end{align}
$$

Hence it follow that
$$
\begin{gathered}
h'(x)=0 & \text{for all }\lvert x \rvert<1
\end{gathered}
$$

[^1]: It is a technique

Hence, when $x=0$
$$
h(0)= \frac{g(0)}{(1+0)^{r}}= \frac{1}{1}=1\implies C=1
$$
Therefore,
$$
\begin{gathered}
(1+x)^{r}=\sum_{i=0}^{\infty} \binom{r}{i}x^{i} & \text{for all }\lvert x \rvert<1
\end{gathered}
$$

## Standard Power Series Representation

^c4f40c

$$
\begin{align}
\frac{1}{1-x}&= \sum_{i=0}^{\infty} x^{i}=1+x+x^{2}+\dots &\text{for }\lvert x \rvert<1
\end{align}
$$

$$
\begin{align}
(1+x)^{r}&= \sum_{i=0}^{\infty} \binom{r}{i}x^{i} &\text{for }\lvert x \rvert<1
\end{align}
$$

$$
\begin{align}
\ln(1+x)&= \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{i+1}}{i+1}&\text{for }\lvert x \rvert<1
\end{align}
$$
[[Mathematic learning/00_Sessions/201 calculus/Power Series^]]
or
$$
\begin{gathered}
\ln(1-x)=\sum_{i=0}^{\infty} \frac{x^{i+1}}{i+1} & \text{for }\lvert x \rvert<1
\end{gathered}
$$

$$
e^{x}=\sum_{i=0}^{\infty} \frac{x^{i}}{i!}=1+x+ \frac{x^{2}}{2!}+\dots
$$
for all $x\in \mathbb{R}$.

$$
\begin{align}
\sin x&=\sum_{i=0}^{\infty} (-1)^{i} \frac{x^{2i+1}}{(2i+1)!} \\
&= x- \frac{x^{3}}{3!}+ \frac{x^{5}}{5!}- \frac{x^{7}}{7!}+\dots
\end{align}
$$

for all $x\in \mathbb{R}$

By differentiating term by term, we have
$$
\begin{align}
\cos x&= \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{2i}}{(2i)!} \\
&=1- \frac{x^{2}}{2!}+ \frac{x^{4}}{4!}- \frac{x^{6}}{6!}+\dots
\end{align}
$$
for $x\in \mathbb{R}$

$\tan ^{-1}x$ [[Mathematic learning/00_Sessions/201 calculus/Power Series#^a50b06|Power Series]]
$$
\begin{align}
\tan ^{-1}x&=\sum_{i=0}^{\infty} \frac{(-1)^{i}x^{2i+1}}{2i+1} \qquad  \text{for }\lvert x \rvert<1 \\
&= x- \frac{x^{3}}{3}+ \frac{x^{5}}{5}-\dots
\end{align}
$$

### Example
Find the sum of the series
$$
\frac{1}{1\cdot 2}- \frac{1}{2\cdot 2^{2}}
+ \frac{1}{3\cdot{2}^{3}}- \frac{1}{4\cdot 2^{4}}+\dots$$

The series can be rewritten as
$$
\begin{align}
\sum_{i=0}^{\infty } (-1)^{i} \frac{1}{(i+1)2^{i+1}}&= \sum_{i=0}^{\infty} (-1)^{i} \frac{\left( \frac{1}{2} \right)^{i+1}}{i+1} \\
&=\ln\left( 1+\frac{1}{2} \right) \\
&=\ln\left( \frac{3}{2} \right)
\end{align}
$$

### Example 
Find the binomial series representation for $\frac{1}{\sqrt{ 4-x }}$. Simplify.

Note that
$$
\begin{align}
\frac{1}{\sqrt{ 4-x }}&= (4-x)^{-1/2} \\
&=\left( 4\left( 1- \frac{x}{4} \right) \right)^{-1/2} \\
&=\frac{1}{2} \left( 1- \frac{x}{4} \right)^{-1/2}
\end{align}
$$
Hence we apply the binomial series formula with $r= -\frac{1}{2}$ and $x$ by $-\frac{x}{4}$

$$
\begin{align}
\frac{1}{\sqrt{ 4-x }}&= \frac{1}{2}\sum_{i=0}^{\infty} \binom{-\frac{1}{2}}{i} \left( -\frac{x}{4} \right)^{i} \\
&=\frac{1}{2}\left[ 1+ \sum_{i=1}^{\infty} \frac{\left( -\frac{1}{2} \right)\left( -\frac{1}{2}-1 \right)\dots\left( -\frac{1}{2}-i+1 \right)}{i!}\cdot \frac{(-1)^{i}x^{i}}{4^{i}} \right] \\
&=\frac{1}{2}\left[ 1+ \sum_{i=1}^{\infty} \frac{(-1)^{i}\left( \frac{1}{2} \right)\left( \frac{3}{2} \right)\dots\left( \frac{2i-1}{2} \right)}{i!} \cdot \frac{(-1)^{i}x^{i}}{4^{i}}\right] \\
&=\frac{1}{2}\left[ 1+ \sum_{i=1}^{\infty} \frac{1\cdot 3\cdot 5\cdot\dots \cdot(2i-1)}{i!8^{i}}x^{i} \right]
\end{align}
$$

The equality holds when $\left\lvert  -\frac{x}{4}  \right\rvert<1$, that is, $\lvert x \rvert<4$.

---
## Application of Taylor Series

Some functions, such as $e^{-x^{2}}$ and $x\cos(x^{3})$ cannot be integrated in term of elementary function, but since they are continuous, it follow that they are Riemann Integrable and thus their definite integrals exists.

### Example
a) Find the indefinite integral $\int x\cos(x^{3}) \, dx$ as a power series.
b) Show that $\int_{0}^{1} x\cos x(x^{3}) \, dx=\sum_{i=0}^{\infty} \frac{(-1)^{i}}{(2i)!(6i+2)}$.

Solution for (a):
Begin with the power series representation for cosine:
$$
\begin{align}
\cos x= \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{2i}}{(2i)!}\qquad \text{for all }x\in \mathbb{R}
\end{align}
$$
We substitute $x^{3}$ for $x$ and multiply by $x$:
$$
\begin{align}
x\cos(x^{3})&= x\sum_{i=0}^{\infty} (-1)^{i} \frac{x^{6i}}{(2i)!} \\
&=\sum_{i=0}^{\infty} (-1)^{i} \frac{x^{6i+1}}{(2i)!} \qquad \text{for all x}\in \mathbb{R}
\end{align}
$$
Hence we integrate term by term,

$$
\begin{align}
\int x\cos (x^{3}) \, dx &=C+  \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{6i+2}}{(2i)!(6i+2)} \qquad \text{for all }x\in \mathbb{R}
\end{align}
$$

Solution for (b):
Let
$$
\begin{align}
F(x)= C+ \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{6i+2}}{(2i)!(6i+2)} \qquad \text{for all }x\in \mathbb{R}
\end{align}
$$

By FTOC, it follow that 
$$
\begin{align}
\int_{0}^{1} x\cos (x^{3}) \, dx &= F(1)-F(0) \\
&= \sum_{i=0}^{\infty}  \frac{(-1)^{i}}{(2i)!(6i+2)} -0 \\
&= \sum_{i=0}^{\infty}  \frac{(-1)^{i}}{(2i)!(6i+2)}
\end{align}
$$


### Example
Find the first four nonzero terms in the Maclaurin series for $e^{x}\sin x$ by multiplying power series.

We know that
$$
\begin{align}
e^{x}= 1+ x+ \frac{x^{2}}{2!}+ \frac{x^{3}}{3!} + \frac{x^{4}}{4!}+\dots\qquad \text{for all }x\in \mathbb{R}
\end{align}
$$
and
$$
\begin{align}
\sin x=x- \frac{x^{3}}{3!}+ \frac{x^{5}}{5!}- \frac{x^{7}}{7!}+\dots \qquad  \text{for all }x\in \mathbb{R}
\end{align}
$$

For first term, the lower degree is $1\cdot x=x$. 

For $x^{2}$: We have $(x\cdot x)=x^{2}$

For $x^{3}$: We have
$$
\begin{align}
\left( 1\cdot -\frac{x^{3}}{3!} \right)+ \left( x\cdot \frac{x^{2}}{2!} \right)&= -\frac{x^{3}}{3!}+ \frac{x^{3}}{2!} \\
&=\left( \frac{1}{2!}- \frac{1}{3!} \right)x^{3} \\
&= \frac{x^{3}}{3}
\end{align}
$$
For $x^{4}:$ We have

$$
\begin{align}
\left( x\cdot -\frac{x^{3}}{3!} \right)+\left( \frac{x^{3}}{3!}\cdot x \right)=0
\end{align}
$$

Hence, the forth term is $x^{5}$:

$$
\begin{align}
\left( 1\cdot \frac{x^{5}}{5!} \right)+\left( \frac{x^{2}}{2!}\cdot -\frac{x^{3}}{3!} \right)+\left(  \frac{x^{4}}{4!}\cdot x \right)&=\left( \frac{1}{5!}- \frac{1}{2!3!}+ \frac{1}{4!} \right)x^{5} \\
&= -\frac{x^{5}}{30}
\end{align}
$$

Thus we have
$$
\begin{align}
e^{x}\sin x&= x+x^{2}+ \frac{x^{3}}{3}- \frac{x^{5}}{30}+\dots & \text{for all }x\in \mathbb{R}
\end{align}
$$

### Example 
Find the first three nonzero terms in the Maclaurin series for $\tan x$ by dividing out power series.

We have 
$$
\begin{align}
\tan x&= \frac{\sin x}{\cos x} \\
&= \frac{x- \frac{x^{3}}{3!}+ \frac{x^{5}}{5!}- \frac{x^{7}}{7!}+\dots}{1-\frac{x^{2}}{2!}+ \frac{x^{4}}{4!}- \frac{x^{6}}{6!}+\dots} 
\end{align}
$$

![[Pasted image 20261119174407.png]]

Therefore, $\tan x=x+ \frac{1}{3}x^{3}+ \frac{2}{15}x^{5}+\dots$ for $-\frac{\pi}{2}<x< \frac{\pi}{2}$.

### Example evaluate limit

$$
\begin{align}
\lim_{ x \to 0 } \frac{\tan x-x}{x^{3}}&= \lim_{ x \to{0} } \frac{\left( x+ \frac{x^{3}}{3}+ \frac{2x^{5}}{15}+\dots \right)-x}{x^{3}} \\
&= \lim_{ x \to 0 } \left( \frac{1}{3}+ \frac{2}{15}x^{2}+\dots \right) \\
&= \frac{1}{3} \tag*{(1)}
\end{align}
$$

> [!remark]
> We can also use L'Hospital's Rule three times to solve this problem 

> [!remark] Justification for (1)
> Every power series defines an infinitely differentiable function on the open interval of convergence, and its derivative can be represented by the series obtained by term-by-term differentiation within that open interval.
> 
> Thus, $f'$ is also differentiable and thus continuous at $0$.
> $$
> f'(x)= \frac{1}{3}+ \frac{2}{15}x^{2}+\dots
> $$
> 
> Hence this justify that
> $$
> \lim_{ x \to 0 } f(x)=f(0)
> $$
> Since a power series is infinitely differentiable and thus continuous, therefore we can just evaluate the limit by substitution.

---
## Approximating Functions by Taylor Polynomials

^a60c33

### Example
a) Approximate the function $f(x)= \sqrt{ x }$ by its Taylor polynomial of degree 2 centered at 9.

By definition the Taylor's series of $f(x)$ centered at $9$ of degree 2 is

$$
\begin{align}
T_{2}(x)&= f(9)+ \frac{f'(9)}{1!}(x-9)+ \frac{f''(9)}{2!}(x-9)^{2} \\
&= \sqrt{ 9 }+ \frac{1}{2}(9)^{-1/2}(x-9)+\frac{1}{2!}\left( -\frac{1}{4}(9)^{-3/2} \right)(x-9)^{2} \\
&=3+ \frac{1}{6}(x-9)- \frac{1}{216}(x-9)^{2}
\end{align}
$$



b) How accurate is the approximation when $8\leq x\leq 10$?

Since $f'''(x)= \frac{3}{8}x^{-5/2}$, it follow that the upper bound is at $x=8$:

$$
\begin{align}
\lvert f'''(x) \rvert&\leq f'''(8) \\
&\leq \frac{3}{8(8)^{5/2}} \approx 0.00207 \\
\end{align}
$$
whenever $8\leq x\leq 10 \iff \lvert x-9 \rvert\leq1$.

Hence, by Taylor's Inequality, whenever $\lvert x-9 \rvert\leq 1$, we have
$$
\begin{align}
\lvert R_{2}(x) \rvert&\leq  \frac{0.00207}{3!}\lvert x-9 \rvert^{3} \\
&\leq \frac{0.00207}{3!}1^{3} \\
&\leq 0.00345
\end{align}
$$
The approximation by $T_{2}(x)$ is accurate to within 0.000345.

> [!remark]
> The approximation require no knowledge about whether the infinite Taylor series converges, nor (even if it does converge) whether it actually sums to the function.

### Example
Alternating series test