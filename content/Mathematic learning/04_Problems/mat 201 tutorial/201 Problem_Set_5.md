
## Standard Problems

1) A series $\sum _ { i = 1 } ^ { \infty } a _ { i }$ is defined recursively by the equations: $a _ { 1 } = 1$ , and $a _ { i + 1 } = { \frac { 2 + \cos i } { \sqrt i } } a _ { i }$ for all $i \geq 1$ 

Determine whether the series is convergent or divergent. 

The given series $\sum_{i=1}^{\infty}a_{i}$ look like a geometric series with $a=1$ and $r= \frac{2+\cos i}{\sqrt{ i }}$. We know that $-1\leq \cos i\leq 1$ implies that
$$
\frac{1}{\sqrt{ i }}\leq \frac{2+\cos i}{\sqrt{ i }}\leq \frac{3}{\sqrt{ i }}
$$
Note that $\lim_{ i \to \infty } \frac{1}{\sqrt{ i }}=0$ and $\lim_{ i \to \infty } \frac{3}{\sqrt{ i }}=0$. Hence, $\lim_{ i \to \infty } \frac{2+\cos i}{\sqrt{ i }}=0$ by Squeeze Theorem. Hence, there exist a number $N$ such that if $i\geq N$, then

$$
\frac{2+\cos i}{\sqrt{ i }}<r
$$
where $0<r< 1$. Hence, it is clear that $\sum_{i=n}^{\infty}a_{i}$ is convergent. Note that

$$
\sum_{i=1}^{\infty} a_{i}=\sum_{i=1}^{n-1}a_{i}+\sum_{i=n}^{\infty} a_{i} 
$$
Since the second term is convergent adding a finite term $\sum_{i=1}^{n-1}a_{i}$ doesn't change the convergent behavior. Hence, $\sum_{i=1}^{\infty}a_{i}$ is convergent. $\blacksquare$

> [!remark]
> It is not rigorous, because claim that it is a geometric series is not formally correct, since ratio is not a constant. It is better to use ratio test since 
> $$
> \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert= \frac{2+\cos i}{\sqrt{ i }}
> $$
> and we have prove that $\lim_{ i \to \infty } \frac{2+\cos i}{\sqrt{ i }}=0$. Hence, by Ratio Test the series $\sum_{i=1}^{\infty}a_{i}$ converges. $\blacksquare$.  

Note that $\sum_{i=1}^{\infty} \frac{3}{\sqrt{ i }}$ is convergent, since $\frac{2+\cos i}{\sqrt{ i }}\geq 0$ and $\frac{3}{\sqrt{ i }}\geq 0$, it follow that by Direct Comparison Test. $\frac{2+\cos i}{\sqrt{ i }}$

2) Determine whether the series is convergent or divergent using the Ratio or the Root Test. 
(a*) $\sum _ { i = 1 } ^ { \infty } ( - 1 ) ^ { i + 1 } { \frac { i ^ { 2 } 2 ^ { i } } { i ! } }$ 

Let $a_{i}=(-1)^{i+1} \frac{i^{2}2^{i}}{i!}$. Note that $a_{i} \neq 0$ for all $i\geq 1$. Hence, 

$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}   \right\rvert&= \lim_{ i \to \infty }  \frac{(i+1)^{2}2^{i+1}}{(i+1)!} \cdot \frac{i!}{i^{2}2^{i}} \\
&=\lim_{ i \to \infty }   \frac{2\left(  1+ \frac{2}{i}+ \frac{1}{i^{2}} \right)}{i+1} \\
&=0
\end{align}
$$
Hence, by Ratio Test it follow that $\sum_{i=1}^{\infty}\lvert a_{i} \rvert$ is convergent and thus $\sum_{i=1}^{\infty}a_{i}$ is convergent. $\blacksquare$

(b*) $\sum _ { i = 1 } ^ { \infty } \left( { \frac { i ^ { 2 } + 1 } { 2 i ^ { 2 } + 1 } } \right) ^ { i }$ 

Let $a_{i}= \left( \frac{i^{2}+1}{2i^{2}+1} \right)^{i}$. We use Root Test, consider the limit below

$$
\begin{align}
\lim_{ i \to \infty } \sqrt[i]{\lvert a_{i} \rvert  }&=\lim_{ i \to \infty }  \sqrt[i]{\left\lvert \left(  \frac{i^{2}+1}{2i^{2}+1} \right)^{i}  \right\rvert  } \\
&=\lim_{ i \to \infty }  \sqrt[i]{\left( \frac{i^{2}+1}{2i^{2}+1} \right)^{i}  } \\
&= \lim_{ i \to \infty }  \frac{i^{2}+1}{2i^{2}+1} \\
&= \lim_{ i \to \infty }  \frac{1+ \frac{1}{i^{2}}}{2+ \frac{1}{i^{2}}} \\
&= \frac{1}{2}<1
\end{align}
$$
By Root Test, the series $\sum_{i=1}^{\infty} a_{i}$ is absolutely convergent and thus convergent.

> [!question]
> Can i argue by limit of the term inside the power is not equal to 0, since $i\geq 1$, it follow that $a_{i}$ not equal to 0, hence it is divergent by Test of Divergence?
> 
> Cannot even though the term inside power is not approaching  to 0 when $i\to \infty$, it follow that taking the power when $i\to \infty$ make it become 0. For example $\left( \frac{1}{2} \right)^{i}$

(c) $\sum _ { i = 1 } ^ { \infty } \left( 1 + { \frac { 1 } { i } } \right) ^ { i ^ { 2 } }$ 

Let $a_{i}= (1+ \frac{1}{i})^{i^{2}}$. We use Root Test, consider the limit below
$$
\begin{align}
\lim_{ i \to \infty } \sqrt[i]{ \lvert a_{i} \rvert }&= \lim_{ i \to \infty } \sqrt[i]{ \left( 1+ \frac{1}{i} \right)^{i^{2}} } \\
&=\lim_{ i \to \infty } \left( 1+\frac{1}{i} \right)^{i} \\
\end{align}
$$
Let $y=\left( 1+ \frac{1}{x} \right)^{x}$,hence $\ln y=x\ln\left( 1+ \frac{1}{x} \right)$.
$$
\begin{align}
\lim_{ x \to \infty } \ln y&= \lim_{ x \to \infty } \frac{\ln\left( 1+ \frac{1}{x} \right)}{\left( \frac{1}{x} \right)} \\
&\overset{H}{=} \lim_{ x \to \infty }  \frac{\frac{-\frac{1}{x^{2}}}{1+\frac{1}{x}}}{-\frac{1}{x^{2}}} \\
&=\lim_{ x \to \infty } \frac{1}{1+\frac{1}{x}} \\
&=1
\end{align}
$$
By continuity
$$
\lim_{ x \to \infty } y=\lim_{ x \to \infty } e^{\ln y}=e^{1}
$$

Hence, it follow that
$$
\begin{align}
\lim_{ i \to \infty } \sqrt[i]{ a_{i} }&=\lim_{ i \to \infty } y \\
&=e>1
\end{align}
$$
Hence, by the Root Test the series $\sum_{i=1}^{\infty}a_{i}$ is diverges.

(d) $\sum _ { i = 2 } ^ { \infty } { \frac { ( - 1 ) ^ { i - 1 } } { 3 \cdot 5 \cdot 7 \cdot \cdots \cdot ( 2 i - 1 ) } }$ 

Let $a_{i}= \frac{1}{3\cdot 5\cdot 7 \cdot\dots \cdot(2i-1)}$. Note that $a_{i}\geq 0$ for $i\geq 2$. Note that the following statement is true
1) $\lim_{ i \to \infty }a_{i}=0$
2) $a_{i}$ is decreasing because numerator remain unchanged while denominator get larger and larger.

By AST, $\sum_{i=2}^{\infty}(-1)^{i-1}a_{i}$ is convergent.

> [!remark]
> We can also use Ratio Test and obtained stronger conclusion $\sum_{i=1}^{\infty}a_{i}$ is absolutely convergent.

3) Determine whether the series is convergent or divergent.
(a*) $\sum _ { i = 1 } ^ { \infty } { \frac { \sin 2 i } { 1 + 2 ^ { i } } }$ 

Note that $-1\leq\sin 2i\leq 1$. Hence,
$$
 \left\lvert  \frac{\sin 2i}{1+2^{i}}  \right\rvert\leq \frac{1}{1+2^{i}}\leq \left( \frac{1}{2} \right)^{i}
$$

Note that $\sum_{i=1}^{\infty} (\frac{1}{2})^{i}$ is convergent, hence by Comparison Test, it follow that $\sum_{i=1}^{\infty} \frac{\sin 2i}{1+2^{i}}$ is absolutely convergent and thus convergent.

> [!remark]
> To use Comparison Test we need the term to be positive, that's why we consider the absolute value

(b) $\sum _ { i = 1 } ^ { \infty } i \sin ( 1 / i )$ 

Let $y=x\sin\left( \frac{1}{x} \right)$Consider the limit below:
$$
\begin{align}
\lim_{ x \to \infty } y&= \lim_{ x \to \infty }  \frac{\sin\left( \frac{1}{x} \right)}{\frac{1}{x}} \\
&\overset{H}{=} \lim_{ x \to \infty } \frac{-\frac{1}{x^{2}}\cdot \cos \left( \frac{1}{x} \right)}{-\frac{1}{x^{2}}} \\
&=\lim_{ x \to \infty } \cos\left(  \frac{1}{x} \right) \\
&=1
\end{align}
$$
Hence, it follow that $\lim_{ i \to \infty }i \sin\left( \frac{1}{i} \right)=1 \neq 0$, thus by Test of Divergence it follow the series is divergent.

(c) $\sum _ { i = 1 } ^ { \infty } ( - 1 ) ^ { i } { \frac { \ln i } { \sqrt { i } } }$ 

Let $a_{i}= \frac{\ln i}{\sqrt{ i }}$. Note that $a_{i}\geq 0$ for $i\geq 1$. 

Check decreasing:
$$
\begin{align}
\frac{d}{dx} \frac{\ln x}{\sqrt{ x }}&= \frac{ \frac{\sqrt{ x }}{x}- \left( \frac{\ln x}{2\sqrt{ x }} \right)}{x} \\
&= \frac{\frac{2x-x\ln x}{2x \sqrt{ x }}}{x} \\
&= \frac{2- \ln x}{2x \sqrt{ x }}
\end{align}
$$
$2-\ln x< 0\implies \ln x>2\implies x>e^{2}\approx 7.4$. Hence, when $x>8$, it follow that $f(x)= \frac{\ln x}{\sqrt{ x }}$ is decreasing. Hence $a_{i}$ is decreasing when $i> 8$.

Check limit:
$$
\begin{align}
\lim_{ x \to \infty } \frac{ \ln x}{\sqrt{ x }}&\overset{H}{=}\lim_{ x \to \infty }  \frac{\frac{1}{x}}{\frac{1}{2\sqrt{ x }}} \\
&= \lim_{ x \to \infty }  \frac{2\sqrt{ x }}{x} \\
&= 2\lim_{ x \to \infty } \frac{\sqrt{ \frac{1}{x} }}{1} \\
&= 2\lim_{ x \to \infty } 0 \\
&=0
\end{align}
$$
Hence, $\lim_{ i \to \infty }a_{i}=0$. Hence, by AST the series is converges.

(d) $\sum _ { i = 1 } ^ { \infty } { \frac { i ! } { e ^ { i ^ { 2 } } } }$ 

Let $a_{i}= \frac{i!}{e^{i^{2}}}$. Note that $a_{i}\neq 0$ for $i\geq 1$. We use Ratio Test:

$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&=  \lim_{ i \to \infty } \left( \frac{(i+1)!}{e^{(i+1)^{2}}} \cdot \frac{e^{i^{2}}}{i!}\right) \\
&= \lim_{ i \to \infty } \left( \frac{(i+1)e^{i^{2}}}{e^{(i^{2}+2i+1)}} \right) \\
&= \lim_{ i \to \infty }  \frac{i+1}{e^{2i+1}} \\
&\overset{H}{=} \lim_{ i \to \infty }  \frac{1}{2e^{2i+1}} \\
&=0<1
\end{align}
$$

Hence, by Ratio Test, the series is convergent.

4*) (Not hard) Is it possible to find a power series whose interval of convergence is $\lbrack 0 , \infty ) ?$ Explain your answer. 

No because, note that the interval of convergence has infinite length, according to the theorem if $R=\infty$, then the only possibility is the power series converges on $(-\infty,\infty)$.


5) Determine the interval of convergence of the power series. 
(a) $\sum _ { i = 1 } ^ { \infty } { \frac { ( - 1 ) ^ { i } x ^ { i } } { i ^ { 3 } } }$ 

Let $a_{i}= \frac{(-1)^{i}x^{i}}{i^{3}}$. Note that $a_{i} \neq 0$ for $i\geq 1$ when $x \neq 0$. 

$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty }  \frac{\lvert x^{i+1} \rvert}{(i+1)^{3}}\cdot \frac{i^{3}}{\lvert x^{i} \rvert} \\
&= \lim_{ i \to \infty } \lvert x \rvert \left( \frac{i}{i+1} \right)^{3} \\
&= \lim_{ i \to \infty } \lvert x \rvert \left( \frac{1}{1+\frac{1}{i}} \right)^{3} \\
&= \lvert x \rvert 
\end{align}
$$
By Ratio Test the Power series converges when $\lvert x \rvert<1\implies -1<x<1$.

Test the endpoint $x=-1$:
$a_{i}= \frac{1^{i}}{i^{3}}= \frac{1}{i^{3}}$. By p-series test, it follow that $\sum_{i=1}^{\infty}a_{i}$ is converges.

Test the endpoint $x=1$:
$a_{i}= \frac{(-1)^{i}}{i^{3}}$. Since $\sum_{i=1}^{\infty}\lvert a_{i} \rvert$ is converges, it follow that $\sum_{i=1}^{\infty}a_{i}$ is converges.

Therefore, the interval of convergence of power series is $[-1,1]$.

> [!remark]
> Even though the Ratio Test exclude the case when $x=0$, but it is clear that $x=0$ is the center of convergence.

(b*) $\sum _ { i = 0 } ^ { \infty } ( - 1 ) ^ { i } { \frac { i ^ { 2 } x ^ { i } } { 2 ^ { i } } }$ 

Let $a_{i}=(-1)^{i} \frac{i^{2}x^{i}}{2^{i}}$. Note that 

$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty } \frac{(i+1)^{2} \lvert x \rvert^{i+1}}{2^{i+1}}\cdot \frac{2^{i}}{i^{2}\lvert x \rvert^{i}} \\
&= \lim_{ i \to \infty }  \lvert x \rvert \cdot \frac{\left( \frac{i+1}{i} \right)^{2}}{2} \\
&= \lim_{ i \to \infty } \frac{\lvert x \rvert}{2} \left( \frac{1+ \frac{1}{i}}{1} \right)^{2} \\
&= \frac{\lvert x \rvert}{2}
\end{align}
$$
By the Ratio Test, the series is converges when $\frac{\lvert x \rvert}{2}<1\implies \lvert x \rvert<2$.

Test endpoint $x=-2$:
$a_{i}= \frac{i^{2}2^{i}}{2^{i}}=i^{2}$. Hence $\sum_{i=1}^{\infty}a_{i}$ is divergent by the Test of Divergence Test.

Test endpoint $x=2$:
$a_{i}=(-1)^{i}i^{2}$. Hence $\sum_{i=1}^{\infty}a_{i}$ is divergent by the Test of Divergence Test.

Therefore, the interval of convergence of power series is $(-2,2)$.

(c*) $\sum _ { i = 0 } ^ { \infty } ( - 1 ) ^ { i } { \frac { x ^ { 2 i + 1 } } { ( 2 i + 1 ) ! } }$ 

Let $a_{i}= (-1)^{i}\frac{x^{2i+1}}{(2i+1)!}$. We have

$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty }  \frac{\lvert x^{2i+3} \rvert}{(2i+3)!}\cdot \frac{(2i+1)!}{\lvert x^{2i+1} \rvert} \\
&= \lim_{ i \to \infty } \lvert x \rvert^{2} \frac{1}{(2i+3)(2i+2)} \\
&= 0
\end{align}
$$
By Ratio Test, the series converges everywhere. Hence, the interval of convergence is $(-\infty,\infty)$

(d) $\sum _ { i = 0 } ^ { \infty } i ! ( 2 x - 1 ) ^ { i }$ 

Let $a_{i}=i!(2x-1)^{i}$. We have
$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty } \frac{(i+1)!\lvert x^{2i+1} \rvert^{i+1}}{i!\lvert 2x-1 \rvert^{i}} \\
&= \lim_{ i \to \infty } (i+1)\lvert 2x-1 \rvert \\
&= \infty
\end{align}
$$
By the Ratio Test, the series is divergent whenever $x \neq \frac{1}{2}$. Hence, the power series converges only when $x= \frac{1}{2}$ with radius of convergence $R=0$.

(e*) $\sum _ { i = 0 } ^ { \infty } ( - 1 ) ^ { i } \frac { ( x - 3 ) ^ { i } } { 2 i + 1 }$ 

Let $a_{i}=(-1)^{i} \frac{(x-3)^{i}}{2i+1}$. We have

$$
\begin{align}
\lim_{ i \to \infty }  \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty } \frac{\lvert x-3 \rvert^{i+1}}{2i+3} \cdot \frac{2i+1}{\lvert x-3 \rvert^{i}} \\
&=\lim_{ i \to \infty }  \lvert x-3 \rvert \frac{2i+1}{2i+3} \\
&=\lim_{ i \to \infty } \frac{2+ \frac{1}{i}}{2+ \frac{3}{i}} \lvert x-3 \rvert \\
&=\lvert x-3 \rvert
\end{align}
$$
By Ratio Test, it follow that the series is converges when $\lvert x-3 \rvert<1$.

Test endpoint $x=2$:
$a_{i}= \frac{1}{2i+1}$. Let $b_{i}= \frac{1}{2i}$. Note that $a_{i},b_{i}\geq 0$ for $i\geq 1$. Consider the limit below

$$
\begin{align}
\lim_{ i \to \infty }  \frac{a_{i}}{b_{i}}&= \lim_{ i \to \infty }  \frac{2i}{2i+1} \\
&= \lim_{ i \to \infty } \frac{2}{2+ \frac{1}{i}} \\
&= 1>0
\end{align}
$$
Hence, by Limit Comparison Test, since $\sum_{i=1}^{\infty}b_{i}$ is divergent, it follow that $\sum_{i=1}^{\infty}a_{i}$ is divergent. 

Test endpoint $x=4$:
$a_{i}= \frac{(-1)^{i}}{2i+1}$. let $b_{i}= \frac{1}{2i+1}$. Note that
1) $b_{i}\geq 0$ for $i\geq 1$
2) $b_{i}$ is decreasing
3) $\lim_{ i \to \infty }b_{i}=0$
4) 
Hence, it is convergent by AST.

Therefore, the interval of convergence is $(2,4]$.

## Non-standard Problems

6) Suppose that the power series $\sum _ { i = 0 } ^ { \infty } c _ { i } ( x - a ) ^ { i }$ satisfies $c _ { i } \neq 0$ for all $i \geq 1$ . Show that if $\operatorname* { l i m } _ { i \to \infty } \left| { \frac { c _ { i + 1 } } { c _ { i } } } \right| > 0$ , then the radius of convergence of the power series is $\operatorname* { l i m } _ { i \to \infty } \left| { \frac { c _ { i } } { c _ { i + 1 } } } \right|$  ^fafb2a

Let $a_{i}=c_{i}(x-a)^{i}$. 
$$
\begin{align}
\lim_{ i \to \infty } \left\lvert  \frac{a_{i+1}}{a_{i}}  \right\rvert&= \lim_{ i \to \infty } \lvert x-a \rvert\cdot \left\lvert  \frac{c_{i+1}}{c_{i}}  \right\rvert \\
&=\lvert x-a \rvert\cdot \lim_{ i \to \infty } \left\lvert  \frac{c_{i+1}}{c_{i}}  \right\rvert\tag*{(1)}
\end{align}
$$
(1) holds by the constant factor law because $\lim_{ i \to \infty } \left\lvert  \frac{c_{i+1}}{c_{i}}  \right\rvert$ by our supposition.

![[1)a) The limit laws#^46be41]]

Hence, By Ratio Test, the series is converges when
$$
\begin{align}
\lvert x-a \rvert\cdot \lim_{ i \to \infty } \left\lvert  \frac{c_{i+1}}{c_{i}}  \right\rvert< 1 \\
\lvert x-a \rvert< \lim_{ i \to \infty }  \left\lvert  \frac{c_{i}}{c_{i+1}}  \right\rvert\tag*{$\blacksquare$}
\end{align}
$$

7)  ($*$Optional) Suppose the series $\sum _ { i = 1 } ^ { \infty } a _ { i }$ is conditionally convergent. Prove that the series $\sum _ { i = 1 } ^ { \infty } i ^ { 2 } a _ { i }$ is divergent. Note: This proof requires a brief moment of insight, but the solution is very short—just five lines!

Idea 1: Comparison
$\lim_{ i \to \infty }a_{i}=0$ , hence $\lim_{ i \to \infty }\lvert a_{i} \rvert=0$. Since $i\geq 1\implies i^{2}\geq 1$
$$
a_{i}\leq \lvert a_{i} \rvert\leq i^{2}a_{i}
$$
The inequality didn't hold if $a_{i}< 0$ because $i^{2}a_{i}<0$ while $\lvert a_{i} \rvert> 0$ 

Idea 2: Indeterminate form
$$
\begin{align}
\lim_{ i \to \infty } i^{2}a_{i}&= \lim_{ i \to \infty }  \frac{a_{i}}{\frac{1}{i^{2}}}  \\
&=\lim_{ i \to \infty } \frac{a_{i}'}{-\frac{2}{i^{3}}}
\end{align}
$$

Cannot because we don't know the derivative of $a_{i}$

Idea 3: Use standard law of series
Cannot because there is no multiplication of 2 series

Idea 4: Use contradiction
Suppose $\sum_{i=1}^{\infty}i^{2}a_{i}$ is convergent.. Then $\lim_{ i \to \infty }i^{2}a_{i}=0\implies \lim_{ i \to \infty }\lvert i^{2}a_{i} \rvert=0$. (We consider absolute value here because we either need to show $\sum_{i=1}^{\infty}a_{i}$ is divergent or $\sum_{i=1}^{\infty} \lvert a_{i} \rvert$ is convergent)

Thus, there exist a $N\in \mathbb{R}$ such that when $i\geq N$, we have
$$
\begin{align}
\lvert i^{2}a_{i} \rvert&\leq 1 \\
\lvert a_{i} \rvert&\leq \frac{1}{i^{2}}
\end{align}
$$

Note that $\sum_{i=1}^{\infty} \frac{1}{i^{2}}$ is convergent, hence by Direct Comparison Test , $\sum_{i=1}^{\infty}\lvert a_{i} \rvert$ converges. (Contradiction)


