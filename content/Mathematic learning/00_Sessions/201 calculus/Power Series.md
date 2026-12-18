# What is a power series?

> [!definition]
> A power series is like an infinite polynomial:
> 
> $$
> \sum_{n=0}^{\infty} c_{n}(x-a)^{n}=c_{0}+c_{1}(x-a)+c_{2}(x-a)^{2}+\dots
> $$
> Here:
> $x$ is variable
> $c_{n}$ are the coefficient of the series
> $a$ is a fixed number called the center.
> 
> It is called a power series centered at $a$.

> [!remark]
> Power series provide a way to represent functions using infinite polynomial-like expressions (View it as a function $f(x)$ with $x$ as variable)

## Center of Convergence (a)

What determine the convergence of a power series?
Since the value is depend on the variable $x$, hence its convergence also depends on $x$.

Suppose we want to find the value of $x$ where the power series converges.

Key property: A power series always converges at its center.
If you plug in $x=a$:
$$
(x-a)=0\implies c_{0}+c_{1}(0)+\dots=c_{0}
$$
Example:

$\sum x^{n}$: Center is $a=0$ 
$\sum(x-3)^{n}$: Center is $a=3$

## Radius of Convergence (R)

Is $x=a$ is the only possible value of $x$ to make the power series converges?

What if we move away from the center $x=a$. ($x<a$ or $x>a$).

The radius of convergence is (denoted by $R$, where $R\geq 0$ or $R=\infty$) is the maximum distance you can move away from the center while the series is still converges.

- **Inside the radius ($\lvert x-a \rvert<R$) :** The series converges (in fact, absolutely converges).
- **Outside the radius ($\lvert x-a \rvert>R$):** The series diverges.
- **At the boundary ($\lvert x-a \rvert=R$):** The test is inconclusive; each endpoint must be checked individually.

> [!remark]
> It is a theorem but we just take it for granted here and it can be justified by the Ratio Test to some extent.

### The 3 possibilities for $R$:
1. $R=0$: The series only converges at the center $x=a$
2. $0<R<\infty$: The series converges in a finite interval around $a$
3. $R=\infty$: The series converges for all real numbers $x\in(-\infty,\infty )$


Hence, the interval of convergent is the one of the following
1) $(a-R,a+R)$
2) $(a-R,a+R]$
3) $[a-R,a+R)$
4) $[a-R,a+R]$

At the endpoints $x=a-R$ and $x=a+R$, the series may converge absolutely, converge conditionally, or diverge. We must check each endpoint.

> [!remark]
> In practice, we use the Ratio Test (or sometimes the Root Test) to determine the radius and interval of convergence.
>
> However, these tests do not determine convergence at the endpoints. At the endpoints, the limit in the Ratio Test is 1, so the test is inconclusive.
>
>Hence, we must check each endpoint separately using other tests. The Alternating Series is often useful. 


## Why is it called a "Radius"

On the 1D real number line, the region of convergence is an interval:
$$
(a-R,a+R)
$$
Here $R$ refer to half of the width of interval.

However if we expand $x$ to complex numbers ($z\in \mathbb{C}$):
$$
\lvert z-a \rvert<R
$$
The equation defines the interior geometric disk of radius $R$ in the complex plane. This is where the term radius come from.

## Example

Consider the series:
$$
\sum_{i=0}^{\infty} (-4)^{i}(x-5)^{i} = \sum_{i=0}^{\infty} \big(-4(x-5)\big)^{i}
$$

### 1. Identifying the Center ($a$)
From the standard power series form $\sum c_i (x - a)^i$:
$$
\sum_{i=0}^{\infty} (-4)^i (x - 5)^i
$$
The center is directly visible as **$a = 5$**.

> **Note:** While algebraically $\big(-4(x-5)\big)^i = (-4x + 20)^i$, keeping $(x - 5)$ factored out ensures $x$ has a leading coefficient of $1$, keeping the center $a = 5$ explicit.

### 2. Finding the Radius of Convergence ($R$)
This is a geometric series $\sum r^i$ with common ratio $r = -4(x - 5)$. It converges if and only if $\lvert r \rvert < 1$:

$$
\begin{align}
\lvert -4(x - 5) \rvert &< 1 \\
\lvert -4 \rvert \cdot \lvert x - 5 \rvert &< 1 \\
4\lvert x - 5 \rvert &< 1 \\
\lvert x - 5 \rvert &< \frac{1}{4}
\end{align}
$$

Comparing this to the standard condition $\lvert x - a \rvert < R$:
- **Center:** $a = 5$
- **Radius of convergence:** $R = \frac{1}{4}$

### 3. Interval of Convergence
$$
\left(5 - \frac{1}{4}, \; 5 + \frac{1}{4}\right) = \left(\frac{19}{4}, \; \frac{21}{4}\right) = (4.75, \; 5.25)
$$

> [!remark]
> When the power series look like this 
> $$
> \sum c^{i}(x-a)^{i}
> $$
> Note that the coefficient of the series is a geometric series itself. Or in other word, the whole series can be rewrite to a geometric series:
> $$
> \sum(c(x-a))^{i}
> $$
> 
> By theorem, it follow that the series is converges when $\lvert c(x-a) \rvert< 1$. Hence, we have
> 
> $$
> \begin{align}
> \lvert c(x-a) \rvert&<1 \\
> \lvert c \rvert\cdot \lvert x-a \rvert&<1 \tag*{(1)} \\
> \lvert x-a \rvert&< \frac{1}{\lvert c \rvert}
> \end{align}
> $$
> 
> (1) is justified by [[Problem Chapter 1 Basic Properties of Number#^3c32b7]]


![[201 Problem_Set_5#^fafb2a]]


## Example 2
For what values of $x$ does the power series $\sum_{i=1}^{\infty} \frac{(x-3)^{i}}{i}$ converge?

We use the Ratio Test. Let $a_{i}= \frac{(x-3)^{i}}{i}$, then we have

$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty } \left\lvert  \frac{\frac{(x-3)^{i+1}}{i+1}}{\frac{(x-3)^{i}}{i}}  \right\rvert \\
&=\lim_{ i \to \infty } \frac{i}{i+1} \lvert x-3 \rvert \\
&= \lvert x-3 \rvert
\end{align}
$$

By the Ratio Test, the series is convergent when $\lvert x-3 \rvert< 1$ and divergent when $\lvert x-3 \rvert>1$. Hence, the series is diverges when $2<x<4$.

Let's test the end point:
When $x=2$. Then, $a_{i}= \frac{(-1)^{i}}{i}$. By alternating series test $\sum_{i=1}^{\infty}a_{i}$ is conditionally convergent.

When $x=4$, Then $a_{i}= \frac{1}{i}$. Then $\sum_{i=1}^{\infty}a_{i}$ is a harmonic series and thus divergent.

Therefore, the power series converges exactly when $2\leq x<4$.

## Example 3
For what values of $x$ is the series $\sum_{i=0}^{\infty}i!x^{i}$ convergent?

We use the Ratio Test. Let $a_{i}=i!x^{i}$. If $x \neq 0$, then

$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty }  \left\lvert  \frac{(i+1)!x^{i+1}}{i!x^{i}}  \right\rvert \\
&=\lim_{ i \to \infty } \lvert (i+1) x \rvert \\
&=\lim_{ i \to \infty } (i+1)\lvert x \rvert \\
&= \infty
\end{align}
$$

Hence, by the Ratio Test, the series diverges whenever $x \neq 0$. Thus, the given series converges only when $x=0$.
[[Absolute Convergence and the Ratio and Root Tests#^2b0d7a]]
Thus, in this case $R=0$. It only converges at the center $x=0$.

## Example 4
Find the radius of convergence and interval of convergence of the power series $\sum_{i=1}^{\infty} \frac{(x-2)^{i}}{i^{2}4^{i}}$. 

Let $a_{i}= \frac{(x-2)^{i}}{i^{2}4^{i}}$. Using Ratio Test, we have
$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&=\lim_{ i \to \infty } \left\lvert  \frac{(x-2)^{i+1}}{(i+1)^{2}4^{i+1}} \times \frac{i^{2}4^{i}}{(x-2)^{i}} \right\rvert \\
&= \lim_{ i \to \infty }  \frac{i^{2}}{4(i+1)^{2}}  \lvert x-2 \rvert \\
&= \lim_{ i \to \infty } \frac{1}{4}\left( \frac{1}{\frac{1}{i}+1} \right)^{2} \lvert x-2 \rvert \\
&= \frac{1}{4}\lvert x-2 \rvert
\end{align}
$$

By Ratio Test, the series is convergent if
$$
\begin{align}
\frac{1}{4}\lvert x-2 \rvert&<1 \\
\lvert x-2 \rvert&< 4
\end{align}
$$
Hence, the power series is converges at $-2<x<6$. Hence, the radius of convergent is $R=4$.

We now test the endpoint.
When $x=-2$, $a_{i}= \frac{(-4)^{i}}{i^{2}4^{i}}= \frac{(-1)^{i}}{i^{2}}$. Hence, $\sum_{i=1}^{\infty}a_{i}$ is convergent by alternating series test.

When $x=6$, $a_{i}= \frac{4^{i}}{i^{2}4^{i}}= \frac{1}{i^{2}}$. Hence, $\sum_{i=1}^{\infty}a_{i}$ is convergent by p-series test.

Therefore the interval of convergence is $[-2,6]$.

## Example 3 (Root test)
Find the interval of convergence of the power series $\sum_{i=1}^{\infty} \frac{(x-1)^{i}}{\left( 2+ \frac{1}{i} \right)^{i}}$.

We use the Root Test. Let $a_{i}= \frac{(x-1)^{i}}{\left( 2+ \frac{1}{i} \right)^{i}}$. Hence, 
$$
\begin{align}
\lim_{ i \to \infty } \sqrt[i]{ \lvert a_{i} \rvert }&= \lim_{ i \to \infty } \left\lvert  \frac{x-1}{2+ \frac{1}{i}}  \right\rvert \\
&=\frac{1}{2}\lvert x-1 \rvert
\end{align}
$$

By Root Test, the power series converges when 
$$
\begin{align}
\frac{1}{2}\lvert x-1 \rvert&<1 \\
\lvert x-1 \rvert&< 2 \\
-1<x&<3
\end{align}
$$

We now test the endpoints.
When $x=-1$, then $a_{i}= \frac{(-2)^{i}}{\left( 2+ \frac{1}{i} \right)^{i}}$ and when $x=3$, then $a_{i}= \frac{2^{i}}{\left( 2+ \frac{1}{i} \right)^{i}}$. Note that we can consider $\lvert a_{i} \rvert= \left( \frac{2}{2+ \frac{1}{i}} \right)^{i}$ for both case.

Using L'Hospital's Rule, it can be shown that
$$
\lim_{ i \to \infty } \lvert a_{i} \rvert= e^{-1/2} \neq 0
$$
It follow that the terms of both series is not equal to 0 at either endpoint. Hence, by the Test of Divergence, the series diverges at both endpoint.

Therefore, the interval of convergence is $(-1,3)$.

---
# Sum of a Power Series

For each $x$ in the interval of convergent, the power series converges to some value. We can therefore think of power series as defining a function.

> [!definition]
> A power series $\sum_{i=0}^{\infty}c_{i}x^{i}$ defines a function $f$, called the sum of the power series, where
> - the domain of $f$ is the set of all $x$ for which the series converges; and
> - $f(x)=\sum_{i=0}^{\infty}c_{i}x^{i}$ for each $x\in dom(f)$
> 

Consider the power series $\sum_{i=0}^{\infty} x^{i}$.

It converges at $x\in(-1,1)$ by geometric series theorem and it's sum is
$$
f(x)=\frac{a}{1-r}= \frac{1}{1-x}
$$

> [!remark]
> To determine the sum of a power series, we need to know:
> - The interval of convergence of the power series
> - The value of the sum of power series

## Representations of functions as Power Series

Since we can define power series as a function within the interval of convergence, the more interesting question is can we represent certain type of function as sum of power series?

From our earlier example, we can say the power series $\sum_{i=0}^{\infty}x^{i}$ represents the function $f(x)= \frac{1}{1-x}$ when $\lvert x \rvert<1$.

> [!remark]
> The function can have different power series representation in center with different interval
[[Mathematic learning/00_Sessions/201 calculus/Power Series#^8d226a|Power Series]] 
>But note that power series representation is unique at same center and radius of interval if a power series exists, it must be the Taylor series [[Maclaurin Series and Taylor Series#^3d5d7b]]

> [!definition]
> Suppose $f$ is a function. We say that $f$ is represented by the power series $\sum_{i=0}^{\infty}c_{i}(x-a)^{i}$ if
> $$
> \begin{gathered}
> f(x)=\sum_{i=0}^{\infty} c_{i}(x-a)^{i},  & \text{for }\lvert x-a \rvert<R
> \end{gathered}
> $$
> where $R$ is the radius of convergence of the power series.

> [!remark]
> For simplicity, we do not consider the endpoint, because it might converges or diverges, or converges but not representing the function 

## Obtaining New Representations by Substitution

For example we know the the power series representation for $f(x)= \frac{1}{1-x}$ at $x\in(-1,1)$ is
$$
\begin{gathered}
\frac{1}{1-x}=\sum_{i=0}^{\infty} x^{i}=1+x+\dots & \text{for }\lvert x \rvert<1
\end{gathered}
$$

What if we replace $x$ by $-x$ , then we obtain

$$
\begin{gathered}
\frac{1}{1-(-x)}= \sum_{i=0}^{\infty} (-x)^{i} & \text{provided }\lvert -x \rvert<1\implies \lvert x \rvert<1
\end{gathered}
$$

Hence, we have obtain the following power series representation for the function $\frac{1}{1+x}$

$$
\begin{gathered}
\frac{1}{1+x}= \sum_{i=0}^{\infty}(-1)^{i}x^{i}  & \text{for }\lvert x \rvert<1
\end{gathered}
$$

### Example
Represent $\frac{1}{1+x^{2}}$ as the sum of a power series. ^096777

We replace $x$ by $-x^{2}$, hence we obtain 

$$
\begin{gathered}
\frac{1}{1-(-x^{2})}= \sum_{i=1}^{\infty} (-x^{2})^{i}=\sum_{i=1}^{\infty} (-1)^{i}x^{2i}
\end{gathered}
$$
at interval
$$
\lvert -x^{2} \rvert<1\implies \lvert x \rvert<1
$$

### Example
Represent $\frac{1}{x+2}$ as the sum of a power series. Note that $\frac{1}{x+2}= \frac{1}{1-(-1-x)}$. Hence, ^8d226a
$$
\frac{1}{x+2}= \sum_{i=0}^{\infty} (-1-x)^{i}=\sum_{i=0}^{\infty} (-1)^{i}(x+1)^{i}
$$
for interval
$$
\begin{gathered}
\lvert -1-x \rvert<1 \\
-1<-1-x<1 \\
0<-x<2 \\
-2<x<0
\end{gathered}
$$

Another representation:
Note that $\dfrac{1}{x+2}= \dfrac{1}{2\left( 1-\left( -\frac{x}{2} \right) \right)}$. Hence,

$$
\begin{align}
\frac{1}{x+2}= \frac{1}{2} \sum_{i=0}^{\infty} \left( -\frac{x}{2} \right)^{i}= \sum_{i=0}^{\infty}  \frac{(-1)^{i}}{2^{i+1}}x^{i}
\end{align}
$$
for interval,

$$
\begin{gathered}
\left\lvert  -\frac{x}{2}  \right\rvert<1 \\
-1< -\frac{x}{2}<1 \\
-2<-x<2 \\
-2<x<2
\end{gathered}
$$

> [!remark]
> - The first representation centered at $a=-1$ with $R=1$
> - The second representation centered at $a=0$ with $R=2$.
> 
> Note that both representation have same left end point $x=2$, why? 
> It is because $f(x)= \frac{1}{x+2}$ has a vertical asymptote at $x=-2$.
> 
> Tip:
> The radius of convergence $R$ from any center $a$ is always the distance from the center $a$ to the nearest singularity 
>
>That's why $R=1$ for first representation and $R=2$ for second representation.

> [!question]
> Why $\frac{1}{1+x^{2}}$ is continuous everywhere (no singularity) but from earlier example it's power series representation still converges when $\lvert x \rvert<1$?
> 
> It is because the rule "distance to the nearest singularity" take place in the complex plane $\mathbb{C}$:
> $$
> 1=x^{2}=0\implies x= \pm i
> $$
> They sit at a distance of 1 unit from 0 in the complex plane: So $R=1$

### Example
Represent $\frac{x^{3}}{x+2}$ as the sum of a power series. Note that

$$
\frac{x^{3}}{x+2}= x^{3} \frac{1}{x+2}
$$
Hence, from earlier result, we have

$$
\begin{align}
\frac{x^{3}}{x+2}=x^{3}\sum_{i=0}^{\infty}  \frac{(-1)^{i}}{2^{i+1}}x^{i}=\sum_{i=1}^{\infty}  \frac{(-1)^{i}}{2^{i+1}}x^{i+3}
\end{align}
$$
for $\lvert x \rvert<2$.

## A second method: Term-by-term Differentiation

> [!theorem]
> Suppose $f$ is represented by the power series
> $$
> \begin{gathered}
> f(x)=\sum_{i=o}^{\infty} c_{i}(x-a)^{i}, & \text{for }\lvert x-a \rvert<R
> \end{gathered}
> $$
> where $R>0$ is the radius of convergence. Then $f$ is differentiable (thus continuous) on $(a-R,a+R)$. Furthermore, $f'$ is represented by the power series
> 
> $$
> \begin{gathered}
> f'(x)=\sum_{i=1}^{\infty} ic_{i}(x-a)^{i-1}, & \text{for }\lvert x-a \rvert<R
> \end{gathered}
> $$

> [!theorem]  Corollary
> Suppose $f$ has a power series representation centered at $a$ with radius of convergence $R>0$. Then $f$ is infinitely differentiable on the interval $(a-R,a+R)$
^6395ed

### Example
Represent $\frac{1}{(1-x)^{2}}$ as a sum of a power series representation:

Note that 
$$
\frac{d}{dx} \frac{1}{1-x}= \frac{1}{(1-x)^{2}}
$$
Recalled that
$$
\begin{gathered}
\frac{1}{1-x}=\sum_{i=0}^{\infty} x^{i} & \text{for }\lvert x \rvert<1
\end{gathered}
$$
Hence, by term-by-term differentiation, we obtain

$$
\begin{gathered}
\frac{1}{(1-x)^{2}}= \sum_{i=0}^{\infty} ix^{i-1}  & \text{for }\lvert x \rvert<1
\end{gathered}
$$

> [!remark]
> The power series representation of $f'$ follow the same $R$ as $f$.

### Example
Determine the sum of the series $\sum_{i=0}^{\infty}(i+1)x^{i}$ for $\lvert x \rvert<1$.

Note that by differentiating-term-by-term for the series $x\sum_{i=0}^{\infty}x^{i}=\sum_{i=0}^{\infty}x^{i+1}$, we obtain ^ec780d
 
$$
\sum_{i=0}^{\infty} (i+1)x^{i}
$$
Since
$$
\begin{gathered}
\frac{1}{1-x}=\sum_{i=0}^{\infty} x^{i} & ,\text{for }\lvert x \rvert<1
\end{gathered}
$$

Multiplying by $x$,

$$
\begin{align}
\frac{x}{1-x}=\sum_{i=0}^{\infty} x^{i+1}
\end{align}
$$

By differentiating both side, we have

$$
\begin{align}
\frac{d}{dx} \frac{x}{1-x}&= \sum_{i=0}^{\infty} (i+1)x^{i} \\
\frac{d}{dx}\left( -1+ \frac{1}{1-x} \right)&=\sum_{i=0}^{\infty} (i+1)x^{i} \\
 \frac{1}{(1-x)^{2}}&= \sum_{i=0}^{\infty} (i+1)x^{i}
\end{align}
$$
for $\lvert x\rvert<1$.

Alternative solution:
From earlier example we know that
$$
\begin{gathered}
\frac{1}{(1-x)^{2}}= \sum_{i=0}^{\infty} ix^{i-1}=\sum_{i=1}^{\infty} ix^{i-1} & \text{for }\lvert x \rvert<1
\end{gathered}
$$

Let $j=i-1$. Hence, we have
$$
\frac{1}{(1-x)^{2}}= \sum_{j=0}^{\infty} (j+1)x^{j}
$$
for $\lvert x \rvert<1$.

## Term-by-term Integration

> [!theorem]
> Suppose $f$ is represented by the power series
> $$
> \begin{align}
> f(x)= \sum_{i=0}^{\infty} c_{i}(x-a)^{i}, & \text{for }\lvert x-a  \rvert<R
> \end{align}
> $$
> where $R>0$ is the radius of convergence. Then $f$ has an antiderivative on $(a-R,a+R)$ represented by 
> 
> $$
> F(x)=C+ \sum_{i=0}^{\infty} \frac{c_{i}(x-a)^{i+1}}{i+1}
> $$
> where $C$ is an arbitrary constant. 

> [!remark]
> The interval of convergence of the differentiated and integrated series and the original series need not be the same, although they have the same radius of convergence (The difference come from endpoint).
> 
> **Why do endpoints differ?**
> - **Inside the radius ($\lvert x-a \rvert < R$):** Exponential decay dominates. Multiplying by $i$ (derivative) or dividing by $i+1$ (integral) cannot change exponential shrinking, so the **radius $R$ remains unchanged**.
> - **At the endpoints ($\lvert x-a \rvert = R$):** The exponential decay cancels out ($\lvert x-a \rvert^i = R^i$). What remains is a numerical series (like a $p$-series), where the extra power of $i$ decides convergence:
>   - **Differentiation multiplies by $i$:** Makes terms larger $\implies$ **weakens** convergence (can **lose** endpoints).
>   - **Integration divides by $i+1$:** Makes terms smaller $\implies$ **strengthens** convergence (can **gain** endpoints).
> 
> $$
> \begin{array}{rcccl}
> \text{Differentiating} & \longleftarrow & \text{Original} & \longrightarrow & \text{Integrating} \\
> \small\text{(can LOSE endpoints)} & & & & \small\text{(can GAIN endpoints)}
> \end{array}
> $$
> 
> **Examples:**
> 
> 1. **Integration can GAIN an endpoint:**
>    - **Original:** $f(x) = \frac{1}{1-x} = \sum_{i=0}^{\infty} x^i$ with $R = 1$.
>      - At $x = 1$: $\sum 1$ (diverges).
>      - At $x = -1$: $\sum (-1)^i$ (diverges).
>      - Interval: **$(-1, 1)$** (neither endpoint included).
>    - **Integrated:** $-\ln(1-x) = \sum_{i=0}^{\infty} \frac{x^{i+1}}{i+1}$ with $R = 1$.
>      - At $x = 1$: $\sum \frac{1}{i+1}$ (harmonic series $\implies$ diverges).
>      - At $x = -1$: $\sum \frac{(-1)^{i+1}}{i+1}$ (alternating harmonic series $\implies$ **converges**).
>      - Interval: **$[-1, 1)$** $\implies$ **Gained $x = -1$!**
> 
> 2. **Differentiation can LOSE an endpoint:**
>    - **Original:** $g(x) = \sum_{i=1}^{\infty} \frac{x^i}{i^2}$ with $R = 1$.
>      - At $x = 1$: $\sum \frac{1}{i^2}$ ($p$-series, $p = 2 \implies$ converges).
>      - At $x = -1$: $\sum \frac{(-1)^i}{i^2}$ (absolutely converges).
>      - Interval: **$[-1, 1]$** (both endpoints included).
>    - **Differentiated:** $g'(x) = \sum_{i=1}^{\infty} \frac{x^{i-1}}{i}$ with $R = 1$.
>      - At $x = 1$: $\sum \frac{1}{i}$ (harmonic series, $p = 1 \implies$ **diverges**!).
>      - At $x = -1$: $\sum \frac{(-1)^{i-1}}{i}$ (alternating harmonic series $\implies$ converges).
>      - Interval: **$[-1, 1)$** $\implies$ **Lost $x = 1$!**

### Example $\ln (1+x)$
Represent $\ln(1+x)$ as the sum of a power series. 

Note that $\frac{d}{dx} \frac{1}{1+x}=\ln(1+x)$. Since 
$$
\begin{gathered}
\frac{1}{1-x}= \sum_{i=0}^{\infty} x^{i} & \text{for }\lvert x \rvert<1
\end{gathered}
$$
Thus, by substitution we have
$$
\begin{gathered}
\frac{1}{1+x}= \frac{1}{1-(-x)}= \sum_{i=0}^{\infty} (-1)^{i}x^{i} & \text{for } \lvert -x \rvert=\lvert x \rvert<1
\end{gathered}
$$
By integrating term-by-term , we have
$$
\begin{gathered}
\ln \lvert 1+x \rvert= C+\sum_{i=0}^{\infty} \frac{(-1)^{i}x^{i+1}}{i+1} & \text{for }\lvert x \rvert<1
\end{gathered}
$$
Note that when $\lvert x \rvert<1$, $\ln \lvert 1+x \rvert=\ln(1+x)$, hence,
$$
\begin{gathered}
\ln(1+x)=C+ \sum_{i=0}^{\infty} \frac{(-1)^{i}x^{i+1}}{i+1} & \text{for }\lvert x \rvert<1
\end{gathered}
$$
Substitute $x=0$, we obtain $\ln(1)=C+0\implies C=0$. Therefore,
$$
\begin{gathered}
\ln(1+x)=\sum_{i=0}^{\infty} \frac{(-1)^{i}x^{i+1}}{i+1} & \text{for }\lvert x \rvert<1
\end{gathered}
$$

### Example
Represent $\tan ^{-1}x$ as the sum of a power series. ^a50b06

We know that $\frac{d}{dx}\tan ^{-1}x= \frac{1}{1+x^{2}}\implies \int \frac{1}{1+x^{2}} \, dx=\tan ^{-1}x+C$. And also we know that
$$
\begin{gathered}
\frac{1}{1+x^{2}}=\sum_{i=0}^{\infty} (-1)^{i}x^{2i} & \text{for }\lvert -x^{2} \rvert=\lvert x \rvert<1
\end{gathered}
$$
Integrating term by term we get
$$
\begin{gathered}
\tan ^{-1}x=C+\sum_{i=0}^{\infty} \frac{(-1)^{i}x^{2i+1}}{2i+1} & \text{for }\lvert x \rvert<1
\end{gathered}
$$
Substituting $x=0$, we obtain $C=0$. Hence,
$$
\begin{gathered}
\tan ^{-1}x=\sum_{i=0}^{\infty} \frac{(-1)^{i}x^{2i+1}}{2i+1} & \text{for }\lvert x \rvert<1
\end{gathered}
$$

> [!question]
> If $f$ is a sufficiently nice function, we might expect it to have a power series representation. Can we find such a representation directly from $f$?
> This bring us to Taylor Series and Maclaurin Series