Most of the important differential equations with variable coefficients have no solution expressible in term of elementary functions.

The strategy of this chapter is to seek a solution to
$$
\frac{d^{2}y}{dx^{2}}+p(x) \frac{dy}{dx}+q(x)y=0
$$

directly as a power series centered at a point $x_{0}$:

$$
y(x)=a_{0}+a_{1}(x-x_{0})+a_{2}(x-x_{0})^{2}+\dots= \sum_{n=0}^{\infty} a_{n}(x-x_{0})^{n}
$$

Normally, we choose $x_{0}=0$ for algebraic simplicity, or else set $x_{0}$ equal to the $x-$coordinate of the initial conditions $y(x_{0})=y_{0}$, $y'(x_{0})=y'_{0}$


# Review of Power Series and Convergence
[[Power Series]]

## Operations on convergent power series

Suppose $f(x)=\sum_{n=0}^{\infty}a_{n}(x-x_{0})^{n}$ and $g(x)=\sum_{n=0}^{\infty}b_{n}(x-x_{0})^{n}$ converge on $\lvert x-x_{0} \rvert<R$ (with $R>0$). Then:

1) Comparison:
If $\sum a_{n}(x-x_{0})^{n}$ converges at $x_{1}$, it converges absolutely for all $x$ with $\lvert x-x_{0} \rvert<\lvert x_{1}-x_{0} \rvert$; if it diverges at $x_{1}$, it diverges for all $x$ with $\lvert x-x_{0} \rvert>\lvert x_{1}-x_{0} \rvert$.

2) Addition and subtraction:
Term-by-term sums and difference converge at least for $\lvert x-x_{0} \rvert<R$:
$$
f(x)\pm g(x)=\sum_{n=0}^{\infty} (a_{n}\pm b_{n})(x-x_{0})^{n}
$$

3) Multiplication (Cauchy product): The product converges at least for $\lvert x-x_{0} \rvert<R$:

$$
f(x)g(x)= \sum_{n=0}^{\infty} c_{n}(x-x_{0})^{n},\quad c_{n}=a_{0}b_{n}+a_{1}b_{n-1}+\dots+a_{n}b_{0}=\sum_{k=0}^{n} a_{k}b_{n-k}
$$

It is actually related to Vandermonde's Identity, and it is a special case of Cauchy product. [[Problem Chapter 2 Numbers of Various Sorts#^e47e48]]

Take $(1+x)^{m}(1+x)^{r}=(1+x)^{m+r}$ and expand both sides using the binomial theorem:
- $a_{k}= \binom{m}{k}$
- $b_{j}=\binom{r}{j}$
- $c_{n}= \binom{m+r}{n}$

Applying the Cauchy product formula $c_n = \sum_{k=0}^{n} a_k b_{n-k}$ to match the $x^n$ coefficient directly gives Vandermonde's identity:

$$\binom{m+r}{n} = \sum_{k=0}^{n} \binom{m}{k} \binom{r}{n-k}.$$

4) Term-by-term differentiation: On $\lvert x-x_{0} \rvert<R$, $f$ is continuous and infinitely differentiable, with
$$
\begin{align}
f'(x)&=a_{1}+2a_{2}(x-x_{0})+3a_{3}(x-x_{0})^{2}+\dots=\sum_{n=1}^{\infty}na_{n}(x-x_{0}) ^{n-1} \\
f''(x)&=2a_{2}+6a_{3}(x-x_{0})+\dots=\sum_{n=2}^{\infty} n(n-1)a_{n}(x-x_{0})^{n-2} 
\end{align}
$$


## Analytic Functions and Taylor Series

> [!definition] Analytic function
> A function $f$ is analytic at $x_{0}$ if it equals a convergent power series $\sum_{n=0}^{\infty}a_{n}(x-x_{0})^{n}$ on some open interval containing $x_{0}$.

If $f$ has such a power series representation, repeatedly differentiating term-by-term and evaluating at $x=x_{0}$ shows that the coefficients must be the Taylor coefficients:
$$
a_{n}= \frac{f^{(n)}(x_{0})}{n!}, \quad n =0,1,2,\dots
$$

[[Maclaurin Series and Taylor Series#^af0cd0]] 

Not every infinitely differentiable $(C^{\infty})$ function is analytic. The classic counterexample is [[Maclaurin Series and Taylor Series#^b5ec37]]

By contrast, $e^{x}, \sin x,\cos x$ are analytic on all of $\mathbb{R}$. [[Maclaurin Series and Taylor Series#^c4f40c]]

## Shift of Index of Summation

The summation index in $\sum a_{n}x^{n}$ is a dummy variable, just like the integration variable in a definite integral. To combine two power series into a single sum, both must have the same power of $(x-x_{0})$ and the same starting index. We achieve this by shifting indices.

Example: Rewrite $\sum_{n=2}^{\infty}a_{n}x^{n}$ so that the first term corresponds to index 0.

Solution:
Let $k=n-2$, so $n =k+2$. When $n =2,k =0$. Substituting gives
$$
\sum_{k=0}^{\infty} a_{k+2}x^{k+2}
$$
Renaming the dummy index $k$ back to $n$:
$$
\sum_{n=2}^{\infty} a_{n}x^{n}=\sum_{n=0}^{\infty} a_{n+2}x^{n+2}
$$

Example (Matching the Exponent to $(x-x_{0})^{n}$). Rewrite $\sum_{n=2}^{\infty}(n+2)(n+1)a_{n}(x-x_{0})^{n-2}$ so that its generic term contains $(x-x_{0})^{n}$.

Let $k=n-2$, so $n =k+2$, Hence, substituting give
$$
\sum_{k=0}^{\infty} (k+4)(k+3)a_{k+2}(x-x_{0})^{k}=\sum_{n=0}^{\infty} (n+4)(n+3)a_{n+2}(x-x_{0})^{n}
$$


# Power Series Solutions of ODEs

The **identity property** of power series state that if $\sum_{n=0}^{\infty}c_{n}(x_{n}-x_{0})^{n}=0$ on some open interval around $x_{0}$, then every coefficient must vanish: $c_{n}=0$ for all $n\geq 0$. This turns a DE into a **recurrence relation** for the coefficients $a_{n}$.
It is actually the same as
![[Maclaurin Series and Taylor Series#^3d5d7b]]

**Example**: (Solving $y''+y=0$ by Power Series). Find the power series solution of $y''+y=0$ centered at $x_{0}=0$.

Solution: Assume $y(x)=\sum_{n=0}^{\infty}a_{n}x^{n}$. Differentiating term-by-term give
$$
y'(x)=\sum_{n=1}^{\infty} na_{n}x^{n-1},\quad y''(x)=\sum_{n=2}^{\infty} n(n-1)a_{n}x^{n-2}
$$

Substituting into $y''+y=0$:
$$
\sum_{n=2}^{\infty} n(n-1)a_{n}x^{n-2}+\sum_{n=0}^{\infty} a_{n}x^{n}=0
$$

First, we need to shift the index so that we can combine them into single sum:

Let $n =k-2$ so $k=n+2$ , substituting into first sum and rename $k$ back to $n$:
$$
\begin{align}
\sum_{n=0}^{\infty} (n+2)(n+1)a_{n+2}x^{n}+\sum_{n=0}^{\infty} a_{n}x^{n}&= \sum_{n=0}^{\infty} [(n+2)(n+1)a_{n+2}+a_{n}]x^{n}=0
\end{align}
$$

By the identity property, every coefficient must be 0,
$$
\begin{align}
(n+2)(n+1)a_{n+2}+a_{n}\implies a_{n+2}= - \frac{1}{(n+2)(n+1)}a_{n}\quad n =0,1,2,\dots
\end{align}
$$

Iterating for even indices $(n={0},2,4,\dots.)$:

$$
a_{2}= -\frac{a_{0}}{2\cdot 1}=- \frac{a_{0}}{2!}\quad a_{4}=- \frac{a_{2}}{4\cdot 3}= \frac{a_{0}}{4!}\quad a_{6}=-\frac{a_{4}}{6 \cdot 5}=- \frac{a_{0}}{6!}
$$

Iterating for odd indices $(n =1,3,5,\dots)$

$$
a_{3}=- \frac{a_{1}}{3\cdot 2}= -\frac{a_{1}}{3!}\quad a_{5}=-\frac{a_{3}}{5 \cdot 4}= \frac{a_{1}}{5!}\quad a_{7}=-\frac{a_{5}}{7\cdot{6}}= -\frac{a_{1}}{7!}
$$

Splitting the series into even and odd powers gives

$$
y(x)=a_{0}\sum_{n=0}^{\infty}  \frac{(-1)^{n}x^{2n}}{(2n)!}+a_{1}\sum_{n=0}^{\infty}  \frac{(-1)^{n}x^{2n+1}}{(2n+1)!}=a_{0}\cos x+a_{1}\sin x
$$

Since both $\cos x$ and $\sin x$ converge on $(-\infty,\infty)$ is the general solution on all of $\mathbb{R}$.

---

**Remark**:
Here's the exact connection:

- **Why you get 2 arbitrary constants ($a_0$ and $a_1$):** Because $y'' + y = 0$ is a **2nd-order** linear ODE, its general solution needs 2 linearly independent functions ($y = a_0 y_1(x) + a_1 y_2(x)$), so $a_0$ and $a_1$ remain free.
    
- **Why you split into even and odd:** The recurrence relation $a_{n+2} = -\frac{1}{(n+2)(n+1)} a_n$ jumps by **2** ($n \to n+2$). That naturally disconnects the indices into 2 separate chains:
    
    - $a_0 \to a_2 \to a_4 \to \cdots$ (all multiples of $a_0$)
        
    - $a_1 \to a_3 \to a_5 \to \cdots$ (all multiples of $a_1$)

In other 2nd-order ODEs, the two ideas diverge:

- **Step of 3 (like Airy's equation, $y'' - xy = 0$):** Still 2nd order (still 2 fundamental solutions), but the recurrence jumps by 3 ($a_{n+3}$ in terms of $a_n$). So you split into **3** chains ($n \equiv 0, 1, 2 \pmod 3$), and the $n \equiv 2$ chain simply collapses to $0$ because $a_2 = 0$.

- **Mixed recurrence (like $a_{n+2}$ depending on both $a_{n+1}$ and $a_n$):** Even and odd indices mix together, so there are no separate chains to iterate. Instead, you compute $a_2, a_3, a_4, \dots$ one by one in terms of $a_0$ and $a_1$, then factor out $a_0$ and $a_1$ at the end to separate $y_1(x)$ and $y_2(x)$.

So the universal rule is: **always** factor out $a_0$ and $a_1$ at the end to get your 2 fundamental solutions, and **only** split by even/odd (or mod $k$) when the recurrence jumps cleanly by 2 (or $k$).

---

**Example 3.5** (Airy's Equation):
Find a power series solution centered at $x_{0}=0$ for Airy's equation
$$
y''=xy\quad -\infty<x<\infty
$$

Solution:
Assume $y=\sum_{n=0}^{\infty}a_{n}x^{n}$. Then, $y''=\sum_{n=2}^{\infty}(n)(n-1)a_{n}x^{n-2}$ and $xy=\sum_{i=0}^{\infty}a_{n}x^{n+1}$.

Thus, we have
$$
\begin{align}
\sum_{n=2}^{\infty} (n)(n-1)a_{n}x^{n-2}&= \sum_{n=0}^{\infty} a_{n}x^{n+1} 
\end{align}
$$

Shift both sums so that the power of $x$ is $x^{k}$:

On the left, let $k=n-2$ so $n=k+2$: $\sum_{k=0}^{\infty}(k+2)(k+1)a_{k+2}x^{k}$
One the right, let $k=n+1$, so $n=k-1$: $\sum_{k=1}^{\infty}a_{k-1}x^{k}$

Pull out the $k=0$ term of the left so both sums start at $k=1$:
$$
2a_{2}+\sum_{k=1}^{\infty} [(k+2)(k+1)a_{k+2}-a_{k-1}]x^{k}=0
$$

Setting every coefficient to zero gives $a_{2}=0$ and the recurrence relation

$$
\begin{align}
a_{k+2}= \frac{a_{k-1}}{(k+2)(k+1)}\quad k=1,2,3,\dots
\end{align}
$$
Notice that the index step is 3: each coefficient depends on the one three  steps earlier. Thus, the coefficient split into three independent sequences:

- Starting from $a_{2}=0$: $a_{5}=0,a_{8}=0$ and in general $a_{3m+2}=0$ for all $m\geq 0$. 

- Starting from $a_{0}$ $(k=1,4,7,\dots)$: (Note that the summation start at $k=1$, and the corresponding term is $a_{0}$)

$$
a_{3}= \frac{a_{0}}{3\cdot2}\quad a_{6}= \frac{a_{3}}{6\cdot5}= \frac{a_{0}}{6\cdot 5\cdot 3 \cdot 2}\quad a_{9}= \frac{a_{0}}{9\cdot8\cdot6\cdot5\cdot3\cdot2}
$$

- Starting from $a_{1}$: $(k=2,5,8,\dots)$:
$$
a_{4}= \frac{a_{1}}{4\cdot 3}\quad a_{7}= \frac{a_{1}}{7\cdot6\cdot4\cdot3}\quad a_{10}= \frac{a_{1}}{10\cdot9\cdot7\cdot6\cdot4\cdot3}
$$


Grouping the terms by the 2 arbitrary constants $a_{0}$ and $a_{1}$ gives the general solution:

$$
y(x)=a_{0} \left( 1+ \frac{x^{3}}{3\cdot2}+ \frac{x^{6}}{6\cdot5\cdot3\cdot2}+ \frac{x^{9}}{9\cdot8\cdot6\cdot5\cdot3\cdot2}+\dots \right)+a_{1}\left( x+ \frac{x^{4}}{4\cdot 3}+ \frac{x^{7}}{7\cdot6\cdot4\cdot3}+ \frac{x^{10}}{10\cdot9\cdot7\cdot6\cdot4\cdot3}+\dots \right)=a_{0}y1(x)+a_{1}y_{2}(x)
$$

> [!remark] Why $a_0$ multiplies $1$ and $a_1$ multiplies $x$ (even though the recurrence starts at $k = 1$)
> The starting index $k = 1$ only applies to the **recurrence relation** (because we pulled out the $k = 0$ term $2a_2 = 0$ separately)—it tells us which higher coefficients we are solving for ($a_3, a_4, a_5, \dots$), **not** the powers of $x$ in $y(x)$.
>
> You always substitute the coefficients back into the **original assumed series**:
> $$
> y(x) = \sum_{n=0}^{\infty} a_n x^n = a_0(1) + a_1(x) + \underbrace{a_2}_{0}x^2 + a_3 x^3 + a_4 x^4 + \dots
> $$
> So each $a_n$ stays attached to its own $x^n$: $a_0 \leftrightarrow 1$, $a_1 \leftrightarrow x$, $a_3 \leftrightarrow x^3$, $a_4 \leftrightarrow x^4$, and so on.


> [!remark]
> We can use Use Ratio Test to compute the Radius of Convergence


# Ordinary Points, Singular Points, and the Method of Frobenius


1) When is a power series solution guaranteed to exist about a point $x_{0}$?
2) What can we do when a points $x_{0}$ fails that condition?

## Ordinary and Singular Points

Consider a second-order homogeneous linear ODE written in general form and in standard form:

$$
\begin{align}
a_{2}(x) \frac{d^{2}y}{dx^{2}}+a_{1}(x) \frac{dy}{dx}+a_{0}(x)y=0
\end{align}
$$
and
$$
\frac{d^{2}y}{dx^{2}}+P(x) \frac{dy}{dx}+Q(x)y=0\tag*{(1)}
$$

> [!definition] Definition (Ordinary and Singular Points):
> A point $x_{0}$ is an **ordinary point** of $(11)$ if both $P(x)$ and $Q(x)$ are analytic at $x_{0}$ (each has a convergent power series representation on some open interval containing $x_{0}$). A point that is not an ordinary point is called a **singular point**.

Because a quotient of analytic functions is analytic wherever its denominator is nonzero, we have a simple practical test:

- If $a_{2}(x),a_{1}(x),a_{0}(x)$ are all analytic at $x_{0}$ and $a_{2}(x_{0})\neq 0$. then $x_{0}$ is an ordinary point
- In particular, if $a_{2}(x),a_{1}(x),a_{0}(x)$ are polynomials with no common factor,  then $x_{0}$ is an ordinary point iff $a_{2}(x_{0})\neq0$ and $x_{0}$ is a singular point iff $a_{2}(x_{0})=0$

> [!remark] Why both rules work (and why "no common factor" matters)
> To get standard form $(1)$, we divide by $a_2(x)$, giving $P(x) = \frac{a_1(x)}{a_2(x)}$ and $Q(x) = \frac{a_0(x)}{a_2(x)}$.
> - **First rule (one-way):** A quotient of analytic functions is analytic wherever its denominator is nonzero. So $a_2(x_0) \neq 0$ immediately guarantees $P$ and $Q$ are analytic at $x_0$ (ordinary point).
> - **Second rule (if and only if):** Without "no common factor," a root of $a_2$ could cancel out—e.g. in $(x-1)y'' + (x-1)y' + (x-1)y = 0$, dividing by $(x-1)$ gives $P(x) = 1$ and $Q(x) = 1$, which are analytic at $x_0 = 1$ (so $x_0 = 1$ is actually an **ordinary** point even though $a_2(1) = 0$). When the polynomials share **no common factor**, any root $x_0$ of $a_2$ cannot cancel out of both fractions, so at least one of $P, Q$ blows up at $x_0$ and fails to be analytic there. Thus $a_2(x_0) = 0 \iff x_0$ is a singular point..

- **Bullet 1 (any analytic functions, e.g. $\sin x, \cos x, e^x$):** A **one-way test** that safely confirms ordinary points whenever $a_2(x_0) \neq 0$. If $a_2(x_0) = 0$, it doesn't decide—you have to check $P = a_1/a_2$ and $Q = a_0/a_2$ directly (for example, $xy'' + (\sin x)y' + xy = 0$ still has $x_0 = 0$ as an ordinary point because $\frac{\sin x}{x}$ is analytic at $0$).
    
- **Bullet 2 (polynomials with no common factor):** A **two-way shortcut** that immediately classifies _every_ point into ordinary ($a_2(x_0) \neq 0$) or singular ($a_2(x_0) = 0$) in one step.
    

So: use **bullet 2** whenever the coefficients are polynomials (with no shared factor canceling out at $x_0$), and fall back to **bullet 1** (plus checking $P, Q$ directly if $a_2(x_0) = 0$) for non-polynomial coefficients.


> [!theorem] Theorem 4.1 (Existence of Power Series Solutions at Ordinary Points)
> 
> If $x_{0}$ is an ordinary point of (1), then the general solution on an open interval around $x_{0}$ can be written as a power series
> $$
> y(x)= \sum_{n=0}^{\infty} a_{n}(x-x_{0})^{n}=a_{0}y_{1}(x)+a_{1}y_{2}(x)
> $$
> where $a_{0}$ and $a_{1}$ are arbitrary constants and $y_{1},y_{2}$ are linearly independent solutions analytic at $x_{0}$. 
> 
> Moreover, the radius of convergence of each series is at least the distance in the complex plane from $x_{0}$ to the nearest singular point of ODE (and $\infty$ if there are no singular points)
> 

Consider 
$$
(x^{2}+1)y''+y'-y=0 \quad \text{centered at }x_{0}=0
$$
On the real number line, $x^{2}+1$ is never zero, but in the complex plane
$$
x^{2}+1=0\implies x=\pm i
$$
Those invisible complex singular points sit at distance $\vert{}i - 0\vert{} = 1$ from $x_0 = 0$. So the expanding disk hits a wall at radius $R = 1$, and the guaranteed convergence interval on the real line is at least $(-1, 1)$ .What the theorem guarantees is that the disk **cannot** break before reaching the nearest singular point.

> [!remark]
> - **Checking whether your center $x_0$ is ordinary:** In a real ODE, your chosen center $x_0$ is usually real (e.g., $x_0 = 0$), so you just plug it in to confirm $a_2(x_0) \neq 0$ (though the exact same definition works if $x_0 \in \mathbb{C}$).
> - **Finding the guaranteed radius of convergence $R$:** You must solve $a_2(z) = 0$ over the **complex numbers $\mathbb{C}$**—finding _both_ real and complex roots—and take the distance from $x_0$ to the nearest one.

**Example 4.1** (Identifying Ordinary and Singular Points).
Classify the points of the following two equations:
1) $(x-1)^{2}y''+2xy'+6y=0$
2) $y''+x^{2}y'+(\ln x)y=0$

**Solution**
1) Note that the DE only involve polynomial coefficient, thus it is better to use bullet 2.
The polynomial coefficient $(x-1)^{2},2x,6$ have no common factor and $(x-1)^{2}\neq 0\implies x\neq1$. Hence, $x=1$ is a singular point and every $x\neq1$ is an ordinary point.

2) In standard form, $P(x)=x^{2}$ is analytic everywhere while $Q(x)=\ln x$ is analytic only on $(0,\infty)$. Therefore $x=0$ is a singular point, while every $x>0$ is an ordinary point.

**Example 4.2** (Airy's Equation Expanded about $x_{0}=1$). 
Find a power series solution of Airy's equation $y''=xy\quad(-\infty<x<\infty)$ expanded about $x_{0}=1$, of the form $y=\sum_{k=0}^{\infty}a_{k}(x-1)^{k}$ 

Check if $x_{0}=1$ is ordinary point or not:
Note that $y''-xy=0$. Note that $P(x)=0$ and $Q(x)=x$ which is analytic over $\mathbb{R}$. Hence, there is no singular points.

Differentiating term by term we get
$$
\begin{align}
y'&= \sum_{k=1}^{\infty} ka_{k}(x-1)^{k-1} \\
y''&=\sum_{k=2}^{\infty} k(k-1)a_{k}(x-1)^{k-2}
\end{align}
$$
and
$$
xy= \sum_{k=0}^{\infty} xa_{k}(x-1)^{k}
$$

Why we cannot just write like this? Because eventually we need to compare the power of $(x-1)$ and we cannot left $x$ as the coefficient. Hence, we rewrite $x=1+(x-1)$:

$$
\begin{align}
xy&= [(x-1)+1] \sum_{k=0}^{\infty} a_{k}(x-1)^{k} \\
&=\sum_{k=0}^{\infty} a_{k}(x-1)^{k}+\sum_{k=0}^{\infty} a_{k}(x-1)^{k+1}
\end{align}
$$
Note that we can shift the second sum using $n=k+1\implies k=n-1$ and replacing with $k$, we get

$$
\begin{align}
xy&=\sum_{k=0}^{\infty} a_{k}(x-1)^{k}+\sum_{k=1}^{\infty} a_{k-1}(x-1)^{k} \\
&= a_{0}+ \sum_{k=1}^{\infty} a_{k}(x-1)^{k}+\sum_{k=1}^{\infty} a_{k-1}(x-1)^{k} \\
&=a_{0}+ \sum_{k=1}^{\infty} (a_{k}+a_{k-1})(x-1)^{k}
\end{align}
$$

Substituting into the ODE:
$$
\begin{align}
\sum_{k=2}^{\infty} k(k-1)a_{k}(x-1)^{k-2}-a_{0}- \sum_{k=1}^{\infty} (a_{k}+a_{k-1})(x-1)^{k}=0
\end{align}
$$

Shifting the index of first sum by substituting $n=k-2$ and replace back with $k$:

$$
\begin{align}
-a_{0} +\sum_{k=0}^{\infty} (k+2)(k+1)a_{k+2}(x-1)^{k}-\sum_{k=1}^{\infty} (a_{k}+a_{k-1})(x-1)^{k}=0 \\
-a_{0}+2a_{2}+\sum_{k=1}^{\infty} [(k+2)(k+1)a_{k+2}-(a_{k}+a_{k-1})](x-1)^{k}&=0
\end{align}
$$

By the identity property, setting every coefficient to 0 gives:
$$
2a_{2}-a_{0}=0\quad a_{k+2}= \frac{a_{k}+a_{k-1}}{(k+2)(k+1)} \quad (k=1,2,3,\dots)
$$

The first equation implies that $a_{2}= \frac{a_{0}}{2}$ when $k=0$.

When $k=1$: 
$$
a_{3}= \frac{a_{1}+a_{0}}{3\cdot 2}= \frac{a_{0}}{6} + \frac{a_{1}}{6}
$$
When $k=2$:
$$
\begin{align}
a_{4}= \frac{a_{2}+a_{1}}{4\cdot3}=  \frac{\frac{a_{0}}{2}+a_{1}}{12}= \frac{a_{0}}{24}+ \frac{a_{1}}{12}
\end{align}
$$
When $k=3$:
$$
a_{5}= \frac{a_{3}+a_{2}}{5\cdot 4}= \frac{\left( \frac{a_{0}}{6}+ \frac{a_{1}}{6} \right)+ \frac{a_{0}}{2}}{20}= \frac{a_{0}}{30}+ \frac{a_{1}}{120}
$$

Substituting into $y=\sum_{k=0}^{\infty}a_{k}(x-1)^{k}$ and grouping by $a_{0}$ and $a_{1}$:
$$
\begin{align}
y(x)&= a_{0}\left( 1+ \frac{(x-2)^{2}}{2}+ \frac{(x-2)^{3}}{6}+ \frac{(x-2)^{4}}{24} + \frac{(x-1)^{5}}{30}+\dots \right) +a_{1}\left( (x-1)+ \frac{(x-1)^{3}}{6}+ \frac{(x-1)^{4}}{12}+ \frac{(x-1)^{5}}{120}+\dots \right) \\
&=a_{0}y_{1}(x)+a_{1}y_{2}(x)
\end{align}
$$

## Why Ordinary Power Series Fail Near Singular Points





