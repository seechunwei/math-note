## Standard Problems

1) From the power series representation for tan $^ { - 1 } x .$ , show that the following series sum to π: 

$$
\pi = 2 \sqrt {3} \sum_ {i = 0} ^ {\infty} \frac {(- 1) ^ {i}}{(2 i + 1) 3 ^ {i}}.
$$

From [[Power Series#^a50b06]], we have
$$
\begin{gathered}
\tan ^{-1}x=\sum_{i=0}^{\infty} \frac{(-1)^{i}x^{2i+1}}{2i+1} & \text{for }\lvert x \rvert<1
\end{gathered}
$$
Note that when we substitute $x=1$
$$
\begin{align}
\tan ^{-1}(1)&= \sum_{i=0}^{\infty}  \frac{(-1)^{i}}{2i+1} \\
\sum_{i=0}^{\infty} \frac{(-1)^{i}}{2i+1}&= \frac{\pi}{4} 
\end{align}
$$

Note that we need to make $x^{2i+1}= \frac{1}{3^{i}}$. Let
$x= \frac{1}{\sqrt{ 3 }}$, then $\left( \frac{1}{\sqrt{ 3 }} \right)^{2i+1}=\left( \frac{1}{\sqrt{ 3 }} \right)^{2i} \left( \frac{1}{\sqrt{ 3 }} \right)=\left( \frac{1}{3} \right)^{i}\left( \frac{1}{\sqrt{ 3 }} \right)$

Hence 
$$
\begin{align}
\tan ^{-1}\left( \frac{1}{\sqrt{ 3 }} \right)&= \frac{1}{\sqrt{ 3 }} \sum_{i=0}^{\infty} \frac{(-1)^{i}}{(2i+1)3^{i}}  \\
\frac{\pi}{6}&= \frac{1}{\sqrt{ 3 }} \sum_{i=0}^{\infty}  \frac{(-1)^{i}}{(2i+1)3^{i}} \\
\pi&= \frac{6\cdot \sqrt{ 3 }}{3} \sum_{i=0}^{\infty}  \frac{(-1)^{i}}{(2i+1)3^{i}} \\
&=2\sqrt{ 3 } \sum_{i=0}^{\infty} \frac{(-1)^{i}}{(2i+1)3^{i}} \tag*{$\blacksquare$}
\end{align}
$$

2) Starting with the power series representation for $\frac { 1 } { 1 - x }$ , represent each of the following functions as a sum of power series. 

(a*) $\frac { 1 } { ( 1 - 2 x ) ^ { 2 } }$ 

Note that 
$$
\begin{align}
\frac{1}{1-x}= \sum_{i=0}^{\infty} x^{i} \qquad \text{for all }\lvert x \rvert<1
\end{align}
$$

and 
$$
\frac{1}{(1-2x)^{2}}= \frac{1}{4x^{2}-4x+1}= \frac{1}{1-(4x-4x^{2})}
$$
Hence, by substitution
$$
\begin{align}
\frac{1}{1-(4x-4x^{2})}&= \sum_{i=0}^{\infty} (4x-4x^{2})^{i} \qquad \text{for all }\lvert 4x-4x^{2} \rvert<1
\end{align}
$$

But observe that it is not a standard form of power series
$$
\sum_{i=0}^{\infty} c_{n}x^{n}
$$
Consider the structure below
$$
\frac{1}{(1-u)^{2}}
$$
where $u=2x$.

We know that 
$$
\begin{align}
\frac{1}{(1-x)^{2}}&= \frac{d}{dx} \frac{1}{1-x} \\
&= \sum_{i=1}^{\infty} (i)(x)^{i-1}\qquad \text{for }\lvert x \rvert<1
\end{align}
$$

 Since when $i=0$ the term $x^{i}=1$ for any $x\in \mathbb{R}$ and derivative of a constant is always equal to 0. Hence, we start with $i=1$.

Now by substitution
$$
\begin{align}
\frac{1}{(1-2x)^{2}} &= \sum_{i=0}^{\infty} (i+1)(2x)^{i} \qquad \text{for }\lvert 2x \rvert<1\implies \lvert x \rvert< \frac{1}{2}
\end{align}
$$

> [!remark]
> See [[Power Series#^ec780d]] for difference of index

(b) $\frac { 2 x } { x ^ { 2 } + 4 }$ 

We know that
$$
\frac{2x}{x^{2}+4}= 2x \cdot \frac{1}{1-(-x^{2}-3)}
$$
It didn't work, instead of adding 1 try factor out 4

$$
\begin{align}
\frac{2x}{x^{2}+4}&= 2x \cdot \frac{1}{4\left( 1+ \frac{x^{2}}{4} \right)} \\
&=\frac{x}{2}\cdot \frac{1}{1+ \frac{x^{2}}{4}}
\end{align}
$$

By substitution
$$
\begin{align}
\frac{2x}{x^{2}+4}&= \frac{x}{2} \sum_{i=0}^{\infty} \left( -\frac{x^{2}}{4} \right)^{i} \\
&=\frac{x}{2} \sum_{i=0}^{\infty} \left( -\frac{1}{4} \right)^{i}x^{2i} \\
&= \sum_{i=0}^{\infty} \frac{(-1)^{i}x^{2i+1}}{2(4)^{i}} \qquad \text{for }\left\lvert  -\frac{x^{2}}{4}  \right\rvert=\frac{1}{4}\lvert x^{2} \rvert<1
\end{align}
$$

Note that $\frac{1}{4}\lvert x^{2} \rvert<1\implies \lvert x \rvert^{2}<4\implies \lvert x \rvert<2$



(c*) $\ln ( x ^ { 2 } + 4 )$ 

Note that
$$
\int \frac{2x}{x^{2}+4} \, dx = \ln(x^{2}+4)
$$

Hence, integrating term by term give
$$
\begin{align}
\ln(x^{2}+4)&= C+ \sum_{i=0}^{\infty} \frac{(-1)^{i}x^{2i+2}}{2(2i+2)(4)^{i}} \qquad \text{for all } \lvert x \rvert<2
\end{align}
$$
When $x=0$:
$$
\begin{align}
\ln(4)&= C
\end{align}
$$
Hence,
$$
\begin{align}
\ln(x^{2}+4)&= \ln 4+ \sum_{i=0}^{\infty} \frac{(-1)^{i}x^{2i+2}}{(i+1)(4)^{i+1}} \qquad \text{for all } \lvert x \rvert<2
\end{align}
$$

Note that we get $(i+1)(4)^{i+1}$ by argument below
$$
\begin{align}
2(2i+2)(4)^{i}=4(i+1)(4)^{i}=(i+1)(4)^{i+1}
\end{align}
$$

> [!remark]
> $0^{0}=1$ by convention, thus if right hand side is $x^{i}$, then we will have the constant coefficient $\frac{1}{4}$

3*) Suppose $f ( x ) = \sum _ { i = 0 } ^ { \infty } b _ { i } ( x - 5 ) ^ { i }$ for all $x \in \mathbb { R }$ . Write a formula for $b _ { 8 }$ 

Since $f(x)$ have a power series representation. By theorem
![[Maclaurin Series and Taylor Series#^3d5d7b]]

It follow that
$$
\begin{align}
b_{8}&= \frac{f^{(8)}(5)}{8!} \\
\end{align}
$$

4) If $f ^ { ( i ) } ( 0 ) = ( i + 1 ) !$ for all $i \geq 0$ , find the Maclaurin series for f and its radius of convergence. 

By definition the Maclaurin Series for $f$ is
$$
\begin{align}
\sum_{i=0}^{\infty} \frac{f^{(i)}(0)}{i!}x^{i}&= \sum_{i=0}^{\infty} \frac{(i+1)!}{i!}x^{i} \\
&=\sum_{i=0}^{\infty} (i+1)x^{i}
\end{align}
$$
Let $a_{i}= (i+1)x^{i}$. Hence, we have

$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty } \lvert x \rvert \cdot  \frac{i+1}{i} \\
&= \lvert x \rvert\cdot \lim_{ i \to \infty } \frac{1+ \frac{1}{i}}{1} \\
&= \lvert x \rvert
\end{align}
$$

By Ratio Test, the series is converges when $\lvert x \rvert<1$.

> [!remark]
> Note that the power series $\sum_{i=0}^{\infty}(i+1)x^{i}=\sum_{i=1}^{\infty}ix^{i-1}$ which obtained by differentiating term by term $\sum_{i=0}^{\infty}x^{i}$ which representing $\frac{1}{1-x}$. Hence, the $f(x)= \frac{d}{dx} \frac{1}{1-x}= \frac{1}{(1-x)^{2}}$
> 

5) Derive the Maclaurin series for f from the definition and find its radius of convergence. 

$( \mathrm { a } ^ { \ast } ) \ x e ^ { x }$ 

Let $f(x)= xe^{x}$. By definition the Maclaurin series of $f$ is

$$
\begin{align}
\sum_{i=0}^{\infty}  \frac{f^{(i)}(0)}{i!}x^{i}
\end{align}
$$

$$
\begin{align}
f'(x)&=xe^{x}+e^{x} \\
f''(x)&=xe^{x}+e^{x}+e^{x}  \\
\vdots  \\
f^{(i)}(x)&=xe^{x}+ie^{x}
\end{align}
$$

Hence, by substitution
$$
\begin{align}
f^{(i)}(0)&=i
\end{align}
$$
Therefore, the Maclaurin Series for $f$ is
$$
\begin{align}
\sum_{i=1}^{\infty} \frac{i}{i!}x^{i}=\sum_{i=1}^{\infty} \frac{x^{i}}{(i-1)!} 
\end{align}
$$
We start at $i=1$ because when $i=0$, $f(0)=0\cdot e^{0}=0$.

Let $a_{i}= \frac{1}{(i-1)!}$. Hence, we have
$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty }  \lvert x \rvert \frac{(i-1)!}{(i)!} \\
&= \lim_{ i \to \infty } \lvert x \rvert \frac{1}{i} \\
&= 0
\end{align}
$$
Hence,  by Ratio Test the series is converges everywhere. $R=\infty$.

(b) $\sin \pi x$

Let $f(x)=\sin \pi x$. By definition the Maclaurin series of $f$ is

$$
\begin{align}
\sum_{i=0}^{\infty}  \frac{f^{(i)}(0)}{i!}x^{i}
\end{align}
$$

Note that the power series for $\sin x$ is
$$
\begin{align}
\sin x&=\sum_{i=0}^{\infty} \frac{(-1)^{i}x^{2i+1}}{(2i+1)!}\qquad \text{for all }x\in \mathbb{R}
\end{align}
$$
Hence by substitution
$$
\begin{align}
\sin \pi x&= \sum_{i=0}^{\infty} (-1)^{i} \frac{\pi^{2i+1}x^{2i+1}}{(2i+1)!} \qquad \text{for all }x\in \mathbb{R}
\end{align}
$$

6) Use the list of standard power series representations to represent each of the following functions as a sum of power series.<sup>1</sup> 

(a) $x \cos \left( { \frac { x ^ { 2 } } { 2 } } \right)$ 

Note that
$$
\cos x= \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{2i}}{(2i)!}
$$

By substitution,
$$
\begin{align}
\cos \left( \frac{x^{2}}{2} \right)&= \sum_{i=0}^{\infty} (-1)^{i} \frac{\left( \frac{x^{2}}{2} \right)^{2i}}{(2i)!} \\
&= \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{4i}}{4^{i}(2i)!} \qquad \text{for all }x\in \mathbb{R}
\end{align}
$$

Multiplying $x$ at both side, we get

$$
x\cos\left( \frac{x^{2}}{2} \right)= \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{4i+1}}{4^{i}(2i)!}
$$

(b*) $e ^ { x } + 2 e ^ { - x }$ 

Note that
$$
\begin{align}
e^{x}&= \sum_{i=0}^{\infty} \frac{x^{i}}{i!} \qquad \text{for all }x\in \mathbb{R}
\end{align}
$$

By substitution we have
$$
\begin{align}
e^{-x}&= \sum_{i=0}^{\infty}(-1)^{i} \frac{x^{i}}{i!} \\
2e^{-x}&= \sum_{i=0}^{\infty}  (-1)^{i} \frac{2x^{i}}{i!} \qquad \text{for all }x\in \mathbb{R}
\end{align}
$$

Since both of them have same interval of convergent, it follow that

$$
\begin{align}
e^{x}+2e^{-x}&= \sum_{i=0}^{\infty} [2(-1)^{i}+1] \frac{x^{i}}{i!} \qquad \text{for all }x\in \mathbb{R}
\end{align}
$$


(c) $\frac { x } { { \sqrt { 4 + x ^ { 2 } } } }$ 

Note that
$$
\frac{x}{\sqrt{ 4+x^{2} }}=x(4+x^{2})^{-1/2}=\frac{x}{2}\left( 1+ \frac{x^{2}}{4} \right)^{-1/2}
$$
and
$$
\begin{gathered}
(1+x)^{r}= \sum_{i=0}^{\infty} \binom{r}{i}x^{i} \qquad \text{for }\lvert x \rvert<1
\end{gathered}
$$

Hence, by substitution

$$
\begin{align}
\left( 1+ \frac{x^{2}}{4} \right)^{-1/2}&= \sum_{i=0}^{\infty} \binom{-\frac{1}{2}}{i} \left( \frac{x^{2}}{4} \right)^{i} \\
&=\sum_{i=0}^{\infty} \binom{-\frac{1}{2}}{i}\left( \frac{1}{4} \right)^{i} x^{2i} \qquad \text{for }\left\lvert  \frac{x^{2}}{4}  \right\rvert<1
\end{align}
$$

Note that $\left\lvert  \frac{x^{2}}{4}  \right\rvert<1\implies \lvert x \rvert^{2}< 4\implies \lvert x \rvert< 2$.

Therefore, multiplying $\frac{x}{2}$ to both side we get
$$
\begin{align}
\frac{x}{2}\left( 1+ \frac{x^{2}}{4} \right)^{1/2}=\sum_{i=0}^{\infty} \binom{-\frac{1}{2}}{i}\left( \frac{1}{4} \right)^{i} \frac{x^{2i+1}}{2} \qquad \text{for }\lvert x \rvert< 2
\end{align}
$$

8) Use the list of standard power series representations, determine the sum of each of the following series. (

a) $\sum _ { i = 0 } ^ { \infty } { \frac { ( - 1 ) ^ { i } \pi ^ { 2 i + 1 } } { 4 ^ { 2 i + 1 } ( 2 i + 1 ) ! } }$ 

Let $x= \frac{\pi}{4}$. Note that

$$
\begin{align}
\sin x&= \sum_{i=0}^{\infty} \frac{(-1)^{i}x^{2i+1}}{(2i+1)!} \qquad \text{for all }x\in \mathbb{R}
\end{align}
$$
By substitution,
$$
\begin{align}
\sin \frac{\pi}{4}&= \sum_{i=0}^{\infty}  \frac{(-1)^{i}\pi^{2i+1}}{4^{2i+1}(2i+1)!} \\
\sum_{i=0}^{\infty}  \frac{(-1)^{i}\pi^{2i+1}}{4^{2i+1}(2i+1)!} &= \frac{\sqrt{ 2 }}{2}
\end{align}
$$

(b*) $1 - \ln 2 + { \frac { ( \ln 2 ) ^ { 2 } } { 2 ! } } - { \frac { ( \ln 2 ) ^ { 3 } } { 3 ! } } + \cdot \cdot \cdot$ 

Note that
$$
\begin{align}
e^{x}&= \sum_{i=0}^{\infty}  \frac{x^{i}}{i!} \qquad \text{for all }x\in \mathbb{R}
\end{align}
$$
By substitution we have
$$
\begin{align}
e^{-x}=\sum_{i=0}^{\infty} (-1)^{i} \frac{x^{i}}{i!} \qquad \text{for all }x\in \mathbb{R}
\end{align}
$$

By substitution again, we have
$$
\begin{align}
e^{-\ln 2}=e^{\ln 1/2}=\frac{1}{2}=\sum_{i=0}^{\infty} (-1)^{i} \frac{(\ln 2)^{i}}{i!}
\end{align}
$$
Note that the series on right hand side is the series given, hence
$$
1- \ln 2+ \frac{(\ln 2)^{2}}{2!}-\dots= \frac{1}{2}
$$

8*) Evaluate the indefinite integral $\int { \frac { e ^ { x } - 1 } { x } }$ dx as an infinite series.<sup>2</sup> 

Idea 1:
Note that
$$
\begin{align}
\int \frac{ e^{x}-1}{x} \, dx &= \int \frac{e^{x}}{x} \, dx - \int  \frac{1}{x} \, dx 
\end{align}
$$
Note that 
$$
\int  \frac{1}{x} \, dx = C+\ln \lvert x \rvert
$$
and
$$
\begin{align}
\ln \lvert 1+x \rvert=\sum_{i=0}^{\infty}  (-1)^{i} \frac{x^{i+1}}{(i+1)!} \qquad \text{for all } \lvert x \rvert<1
\end{align}
$$

> [!warning]
> **Why Idea 1 fails:**
> The answer lies in the difference between a removable hole and a true blow-up (pole):
> 
> 1. **Splitting creates a true blow-up ($\frac{1}{x}$ and $\ln \lvert x \rvert$):**
>    Splitting into $\int \frac{e^x}{x} \, dx - \int \frac{1}{x} \, dx$ introduces $\frac{1}{x}$. In $\frac{e^x}{x} = \frac{1}{x} + 1 + \frac{x}{2!} + \dots$, the leading $\frac{1}{x}$ cannot be cancelled. Integrating it term-by-term introduces $\ln \lvert x \rvert$, which blows up to $-\infty$ at $x = 0$ and cannot be represented as a Maclaurin series centered at $0$.
> 
> 2. **The original function $\frac{e^x - 1}{x}$ is just a removable hole:**
>    Notice that $e^x - 1 = x + \frac{x^2}{2!} + \frac{x^3}{3!} + \dots$ has a common factor of $x$ in every single term. Factoring out $x$ cancels the denominator completely:
>    $$
>    \frac{e^x - 1}{x} = \frac{x\left(1 + \frac{x}{2!} + \frac{x^2}{3!} + \dots\right)}{x} = 1 + \frac{x}{2!} + \frac{x^2}{3!} + \dots
>    $$
>    At $x = 0$, the function doesn't blow up—it just has a single missing point that the power series smoothly fills with $1$. Expanding first eliminates any $\frac{1}{x}$ term and avoids logarithms entirely.

Corrected solution:
Note that
$$
\begin{align}
e^{x}&= \sum_{i=0}^{\infty}  \frac{x^{i}}{i!} \qquad \text{ for all }x\in \mathbb{R} \\
&=1+ x+ \frac{x^{2}}{2!}+ \frac{x^{3}}{3!}+\dots \\
e^{x}-1&=x+ \frac{x^{2}}{2!}+ \frac{x^{3}}{3!}+\dots \\
\frac{e^{x}-1}{x}&= 1+ \frac{x}{2!}+ \frac{x^{2}}{3!}+\dots \\
&= \sum_{i=1}^{\infty}  \frac{x^{i-1}}{i!}
\end{align}
$$

Hence, integrating term by term we get
$$
\begin{align}
\int \frac{ e^{x}-1}{x} \, dx &=C+ \sum_{i=1}^{\infty}  \frac{x^{i}}{(i)(i)!}
\end{align}
$$


> [!remark]
> The Taylor series of a polynomial is equal to itself. We no need to find $C$ because it is an indefinite integral

9) Use multiplication of power series to find the first four nonzero terms in the Maclaurin series for the function $f ( x ) = { \overset {  } { e } } ^ { - x ^ { 2 } }$ cos x. 

Note that
$$
\begin{align}
e^{-x^{2}}&= \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{2i}}{i!}  \\
&= 1-x^{2}+ \frac{x^{4}}{2!}- \frac{x^{6}}{3!}+\dots
\end{align}
$$
and
$$
\begin{align}
\cos x&= \sum_{i=0}^{\infty} (-1)^{i}\frac{x^{2i}}{(2i)!} \\
&= 1- \frac{x^{2}}{2!}+ \frac{x^{4}}{4!}- \frac{x^{6}}{6!}+\dots
\end{align}
$$

First term: $1(1)=1$

Second term:
$$
\begin{align}
\left( -\frac{x^{2}}{2!} -x^{2}\right)= -\frac{3x^{2}}{2!}
\end{align}
$$

Third term:
$$
\begin{align}
\frac{x^{4}}{4!}+ \frac{x^{4}}{2!}+\left( -x^{2}\cdot -\frac{x^{2}}{2!} \right)&= \frac{13x^{4}}{4!}+\left( \frac{x^{4}}{2!} \right) \\
&= \frac{25x^{4}}{4!}
\end{align}
$$

Fourth term:
$$
\begin{align}
-\frac{x^{6}}{6!}- \frac{x^{6}}{3!}+\left( -x^{2}\cdot \frac{x^{4}}{4!} \right)+ \left( -\frac{x^{2}}{2!}\cdot \frac{x^{4}}{2!} \right)&=- \frac{121x^{6}}{6!}- \frac{x^{6}}{4!}- \frac{x^{6}}{4} \\
&= -\frac{331}{6!}x^{6}
\end{align}
$$

Hence,
$$
e^{-x^{2}}\cos x=1- \frac{3x^{2}}{2!}+ \frac{25x^{4}}{4!}- \frac{331x^{6}}{6!}+\dots
$$

10*) Use power series to evaluate  $\lim_{ x \to 0 }\frac { 1 - \cos x } { 1 + x - e ^ { x } }$ 

Note that
$$
\begin{align}
\cos x&= \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{2i}}{(2i)!} \\
&= 1- \frac{x^{2}}{2!}+ \frac{x^{4}}{4!}-\dots \\
-\cos x&= -1+ \frac{x^{2}}{2!}- \frac{x^{4}}{4!}+\dots \\
1-\cos x&= \frac{x^{2}}{2!}- \frac{x^{4}}{4!}+\dots. \\
&= \sum_{i=0}^{\infty} (-1)^{i} \frac{x^{2i+2}}{(2i+2)!}
\end{align}
$$
and
$$
\begin{align}
e^{x}&= \sum_{i=0}^{\infty} \frac{x^{i}}{i!} \\
&=1+x + \frac{x^{2}}{2!}+ \frac{x^{3}}{3!}+\dots \\
1+x-e^{x}&=- \frac{x^{2}}{2!}- \frac{x^{3}}{3!}-\dots \\
&= \sum_{i=0}^{\infty} - \frac{x^{i+2}}{(i+2)!}
\end{align}
$$
Hence we have
$$
\begin{align}
\frac{1-\cos x}{1+x-e^{x}}&= \frac{\frac{x^{2}}{2!}- \frac{x^{4}}{4!}+\dots}{-\frac{x^{2}}{2!}- \frac{x^{3}}{3!}-\dots} \\
&= \frac{\frac{1}{2!}- \frac{x^{2}}{4!}+\dots}{-\frac{1}{2!}- \frac{x}{3!}-\dots} \\
\lim_{ x \to 0 }  \frac{1-\cos x}{1+x-e^{x}}&= -1
\end{align}
$$

> [!remark]
> Factor out the lowest degree $x^{2}$ when we evaluate limit approach to 0 is the same idea as we divide the highest degree when we evaluate limit approach limit to infinity. The main idea behind is;
> 1) When $x\to 0$, the lowest degree term dominate
> 2) When $x\to \infty$, the highest degree term dominate
> Both technique do the exact same job: isolate the dominant term and let the rest fade away.
> 

11*) Use Taylor’s Inequality to determine the number of terms of the Maclaurin series for $e ^ { x }$ that would estimate $e ^ {  { 0 . 1 } }$ to within 0.00001. 

Let $f(t)=e^{t}$. Note that $f^{(n+1)}(t)\leq e^{0.1}<e^{1}\approx 3$ for all $t\in[0,0.1]$.
$$
\begin{align}
\lvert R_{n}(0.1) \rvert&\leq  \frac{3}{(n+1)!}\lvert 0.1 \rvert^{n+1} \\
 \frac{3}{(n+1)!} \lvert 0.1 \rvert^{n+1}&\leq 0.00001
\end{align}
$$

When $n =3$, $\frac{3}{(n+1)!}\lvert 0.1 \rvert^{n+1}=0.0000125>0.00001$
When $n =4$ , $\frac{3}{(n+1)!}\lvert 0.1 \rvert^{n+1}=0.00000025<0.00001$. 

Hence, when $n =4$
$$
T_{4}(x)= 1+ x+ \frac{x^{2}}{2!}+ \frac{x^{3}}{3!}+ \frac{x^{4}}{4!}
$$
We need 5 terms to estimate.

## Non-standard Problem

12) Show that if p is an nth-degree polynomial, then 

$$
p (x + 1) = \sum_ {i = 0} ^ {n} \frac {p ^ {(i)} (x)}{i !}.
$$

(You may assume that any polynomial is equal to its own Taylor series.) 

General Taylor expansion for a polynomial $p(t)$ centered at an arbitrary center $a$:

$$
p(t)= \sum_{i=0}^{n} \frac{p^{(i)}(a)}{i!}(t-a)^{i}
$$
In the equation we want to prove $(t-a)^{i}=1$
1) $t=x+1$
2) $a=x$

Hence, $(t-a)^{i}=(x+1-x)^{i}=1^{i}=1$. $\blacksquare$
$$
\begin{align}
p(x+1)&=c_{0}+c_{1}(x+1-x)+c_{2}(x+1-x)^{2}+c_{n}(x+1-x)^{n}  
\end{align}
$$

It feel kind of confused because $x$ is playing the role of the center, while another variable is moving. (We cannot write substitute $x+1=x\implies 1=0$) 

Let's use $t=x-1$ to represent to moving point (the dummy variable), we have
$$
p(t)=c_{0}+c_{1}(t-x)+c_{2}(t-x)^{2}+\dots+c_{n}(t-x)^{n}
$$
Substitute $t=x$ $(a=x)$:

$$
\begin{align}
p(x)&=c_{0}+c_{1}(x-x)+\dots c_{n}(x-x)^{n} \\
p(x)&=c_{0} 
\end{align}
$$
Now consider $p'(t)$:

$$
\begin{align}
p'(t)&= c_{1}+2c_{2}(t-x)+\dots+nc_{n}(t-x)^{n}
\end{align}
$$
substitute $t=x$, we get
$$
p'(x)=c_{1}
$$
(This is the coefficient for $(t-x)$). And doing forward we will get the coefficient of Taylor Series.

> [!remark]
> **To see the full picture:**
> 
> 1. **At the center ($t = x$):**
>    The difference term is $(t - x) = (x - x) = 0$. Because this is explicitly **$0$**, every term containing $(t - x)$ vanishes completely ($0^i = 0$ for all $i \ge 1$), 
>
> 2. **At the step forward ($t = x + 1$):**
>    The difference term is $(t - x) = (x + 1 - x) = 1$. Since $1^i = 1$, all powers evaluate to $1$, yielding the desired formula:
>    $$
>    p(x + 1) = \sum_{i=0}^{n} \frac{p^{(i)}(x)}{i!} (1)^i = \sum_{i=0}^{n} \frac{p^{(i)}(x)}{i!}
>    $$
> 
> 3. **At the step backward ($t = x - 1$):**
>    The difference term is $(t - x) = (x - 1 - x) = -1$, yielding:
>    $$
>    p(x - 1) = \sum_{i=0}^{n} \frac{p^{(i)}(x)}{i!} (-1)^i
>    $$
> 
> ---
> 
> **Why this formula is useful:**
> This formula shows that we can compute the shifted polynomial $p(x+1)$ directly from the local derivatives of $p$ evaluated at $x$.
> 
> Look at how magic it is with a simple example like $p(x) = x^2$:
> - **On the left:**
>   $$
>   p(x + 1) = (x + 1)^2 = x^2 + 2x + 1
>   $$
> - **On the right:**
>   - For $i = 0$: $\frac{p(x)}{0!} = x^2$
>   - For $i = 1$: $\frac{p'(x)}{1!} = 2x$
>   - For $i = 2$: $\frac{p''(x)}{2!} = \frac{2}{2} = 1$
>   - Sum:
>     $$
>     x^2 + 2x + 1
>     $$
> Both sides match identically for every $x$!

> [!theorem]
> The General Version:
> For any n-th degree polynomial $f(x+h)$ :
> $$
> f(x+h)= \sum_{i=0}^{n} \frac{f^{(i)}(x)}{i!}h^{i} 
> $$
> 
> Approximating $x$ using $x+h$ (is actually not approximating it is the exact value)

> [!note] Alternative Proof (Binomial Theorem — Why It Is Exact)
> We do not even need to assume Taylor's theorem to see why this is an exact equality for polynomials—it follows directly from the **Binomial Theorem**:
>
> For any single power $x^k$ ($0 \le k \le n$), expanding $(x+h)^k$ gives:
> $$
> (x+h)^k = \sum_{i=0}^{k} \binom{k}{i} x^{k-i} h^i = \sum_{i=0}^{k} \frac{k!}{i!(k-i)!} x^{k-i} h^i
> $$
> Since the $i$-th derivative of $x^k$ is $\frac{d^i}{dx^i}(x^k) = \frac{k!}{(k-i)!} x^{k-i}$ (and $0$ for $i > k$), this becomes:
> $$
> (x+h)^k = \sum_{i=0}^{n} \frac{\frac{d^i}{dx^i}(x^k)}{i!} h^i
> $$
> Because any $n$-th degree polynomial $f(x) = \sum_{k=0}^{n} a_k x^k$ is a linear combination of powers $x^k$, summing over all terms gives the exact algebraic identity:
> $$
> f(x+h) = \sum_{i=0}^{n} \frac{f^{(i)}(x)}{i!} h^i
> $$
> *(Setting $h = 1$ immediately yields $p(x+1) = \sum_{i=0}^{n} \frac{p^{(i)}(x)}{i!}$ with zero approximation error.)*

^d36a21

