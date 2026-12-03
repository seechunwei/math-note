$$
\begin{align}
\frac{d}{dx}\sin x&= \lim_{ h \to 0  } \frac{\sin(x+h)-\sin(x)}{h} \\

\end{align}
$$

By triangle identity, $\sin(x+h)=\sin x\cos h+\cos x\sin h$
[[Derivative#^ea71b3]]

$$
\begin{align}
\lim_{ h \to 0 }  \frac{\sin x \cos h+\cos x\sin h-\sin x}{h}&=\lim_{ h \to 0 } \frac{\sin x(\cos h -1)}{h} + \lim_{ h \to 0 } \frac{\cos x\sin h}{h} \\
&=\sin x \lim_{ h \to 0 } \frac{\cos h-1}{h}+\cos x \lim_{ h \to 0 }  \frac{\sin h}{h}
\end{align}
$$




Evaluate the first limit:
$$
\begin{align}
\lim_{ h \to 0 }  \frac{\cos h-1}{h}&= \lim_{ h \to 0 }  \frac{(\cos h-1)(\cos h+1)}{h(\cos h+1)} &&(1)\\
&= \lim_{ h \to 0 } \frac{\cos ^{2}h-1}{h(\cos h+1)} \\
&=\lim_{ h \to 0 }  \frac{-\sin ^{2}h}{h(\cos h+1)} \\
&= \lim_{ h \to 0 }  \frac{\sin h}{h} \times \frac{\sin h}{\cos h+1} \\ 
\end{align}
$$

We need to evaluate what is $\lim_{ h \to 0 } \frac{\sin h}{h}$?  [[Squeeze Theorem]]
We know that $\lim_{ h \to 0 } \frac{\sin h}{h}=1$. Thus,

$$
\begin{align}
\lim_{ h \to 0 } \frac{\cos h-1}{h}&=1\times 0 \\
&=0
\end{align}
$$

Thus,
$$
\begin{align}
\lim_{ h \to 0  } \frac{\sin(x+h)-\sin(x)}{h}&= 0+\cos x \lim_{ h \to 0 }  \frac{\sin h}{h} \\
&=\cos x(1) \\
&=\cos x
\end{align}
$$

> [!remark]
> (1) is a common trick call multiply with conjugate


### Derivative for $\cos x$

$$
\begin{align}
\frac{d}{dx}\cos x&= \lim_{ h \to 0 }  \frac{\cos (x+h)-\cos(x)}{h} \\
&=\lim_{ h \to 0 } \frac{\cos x\cos h-\sin x\sin h-\cos x}{h} \\
&=\cos x\lim_{ h \to 0 } \frac{\cos h-1}{h}- \sin x\lim_{ h \to 0 } \frac{\sin h}{h} \\
&= \cos x(0)-\sin x (1) \\
&=-\sin x 
\end{align}
$$

## Derivative of $\tan x$

$$
\begin{align}
\frac{d}{dx}\tan x&= \frac{d}{dx} \left( \frac{\sin x}{\cos x} \right)  \\
&= \frac{\cos ^{2}x+\sin ^{2}x}{\cos ^{2}x} \\
&= \frac{1}{\cos ^{2}x} \\
&=\sec ^{2}x
\end{align}
$$

## Derivative of $\cot x$

$$
\begin{align}
\frac{d}{dx}\cot x&=\frac{d}{dx} \frac{\cos x}{\sin x} \\
&= \frac{-\sin ^{2}x-\cos ^{2}x}{\sin ^{2}x} \\
&= \frac{-1}{\sin ^{2}x} \\
&=-\csc ^{2} x
\end{align}
$$

##  Derivative of $\sec x$

$$
\begin{align}
\frac{d}{dx}\sec x&= \frac{d}{dx} \frac{1}{\cos x} \\
&= \frac{\sin x}{\cos ^{2}x} \\
&= \tan x\sec x
\end{align}
$$
## Derivative of $\csc x$
$$
\begin{align}
\frac{d}{dx}\csc x&= \frac{d}{dx} \frac{1}{\sin x} \\
&= \frac{-\cos x}{\sin ^{2}x} \\
&=-\cot x\csc x
\end{align}
$$

## Derivative of $\sin ^{-1}x$

Let $\sin ^{-1}x=y$. Thus, $\sin y=x$ where $y\in\left[ -\frac{\pi}{2}, \frac{\pi}{2} \right]$ 

$$
\begin{align}
\frac{d}{dx}\sin y&= \frac{d}{dx}x \\
\cos y \frac{dy}{dx}&=1 \\
\frac{dy}{dx}&= \frac{1}{\cos y} \\
&= \frac{1}{\sqrt{ 1-\sin ^{2}y }} &&(1) \\
&= \frac{1}{\sqrt{ 1-x^{2} }}
\end{align}
$$



(1) is positive because $\cos y$ is positive in first and fourth quadrant. 


## Derivative of $\cos ^{-1}x$

Let $\cos ^{-1}x=y$.  Then, $\cos y=x$ with $y\in[0,\pi]$

$$
\begin{align}
\frac{d}{dx} \cos y&= \frac{d}{dx}x \\
-\sin y \frac{dy}{dx}&=1 \\
\frac{dy}{dx}&= -\frac{1}{\sin y} \\
&=- \left(  \frac{1}{\sqrt{ 1-\cos ^{2}y }}   \right) &&(1) \\
&=- \frac{1}{\sqrt{ 1-x^{2} }}
\end{align}
$$

(1) is positive because $\sin y\geq 0$ when $y\in[0,\pi]$.

## Derivative of $\tan ^{-1}x$

Let $y=\tan ^{-1}x\implies \tan y=x$ where $y\in\left[ -\frac{\pi}{2}, \frac{\pi}{2} \right]$ .Thus,

$$
\begin{align}
\frac{d}{dx}\tan y&= \frac{d}{dx}x \\
\sec ^{2}y \frac{dy}{dx}&= 1 \\
\frac{dy}{dx}&= \frac{1}{\sec ^{2}y} \\
&= \frac{1}{1+\tan ^{2}x} \\
&= \frac{1}{1+x^{2}}
\end{align}
$$
## Derivative of $\cot ^{-1}x$
It is negative of $\tan ^{-1}x$ which is $-\frac{1}{1+x^{2}}$

## Derivative of $\sec ^{-1}x$

Let $y=\sec ^{-1}x\implies \sec y=x$ such that $y\in\left[ 0, \frac{\pi}{2} \right)\cup\left(  \frac{\pi}{2},\pi \right]$. 

Thus,

$$
\begin{align}
\frac{d}{dx}\sec y&= \frac{d}{dx} x \\
\sec y\tan y \frac{dy}{dx}&=1 \\
\frac{dy}{dx}&= \frac{1}{x \tan y} \\
&=  \pm\frac{1}{x \sqrt{ \sec ^{2}x-1}} \\
&= \pm \frac{1}{x \sqrt{ x^{2}-1 }}
\end{align}
$$

Notice that $x\in(-oo,-1]\cup[1,\infty)$ . 

Case 1: $x<-1$
Then, $y\in\left( \frac{\pi}{2},\pi \right)$ (Quadrant 2). Thus, it become

$$
\frac{dy}{dx}=- \frac{1}{x \sqrt{ x^{2}-1 }}
$$

Since $x<-1$, it follow that

$$
\frac{dy}{dx}=  \frac{1}{|x|\sqrt{ x^{2}-1 }}
$$

Case 2: $x\geq1$, then $y\in\left[ 0, \frac{\pi}{2} \right)$. Then

$$
\begin{align}
\frac{d}{dx}&= \frac{1}{x \sqrt{ x^{2}-1 }} \\
&= \frac{1}{|x| \sqrt{ x^{2}-1 }}
\end{align}
$$

## Derivative of $\csc ^{-1}x$

$$
\frac{d}{dx}=- \frac{1}{|x| \sqrt{ x^{2}-1 }}
$$

## Derivative of $e^{x}$


---

## Trigonometric Substitution and its Formulas

### 1. The Three Standard Inverse Trigonometric Integrals ($a > 0$)

From the base derivatives of inverse trigonometric functions:
- $\frac{d}{dx} \sin^{-1} x = \frac{1}{\sqrt{1 - x^2}}$
- $\frac{d}{dx} \tan^{-1} x = \frac{1}{1 + x^2}$
- $\frac{d}{dx} \sec^{-1} |x| = \frac{1}{|x|\sqrt{x^2 - 1}}$

We obtain the general integral formulas for any constant $a > 0$:

$$
\begin{align}
\int \frac{dx}{\sqrt{a^2 - x^2}} &= \sin^{-1}\left(\frac{x}{a}\right) + C \\
\int \frac{dx}{a^2 + x^2} &= \frac{1}{a}\tan^{-1}\left(\frac{x}{a}\right) + C \\
\int \frac{dx}{x\sqrt{x^2 - a^2}} &= \frac{1}{a}\sec^{-1}\left(\frac{|x|}{a}\right) + C
\end{align}
$$

---

### 2. Understanding the Formulas via Algebraic Scaling ($u = \frac{x}{a}$)

Why is there **no** $\frac{1}{a}$ in front of $\sin^{-1}$, but there **is** a $\frac{1}{a}$ in front of $\tan^{-1}$ and $\sec^{-1}$?

#### Case 1: $\int \frac{dx}{\sqrt{a^2 - x^2}}$ (The constants cancel)
Factor $a^2$ out of the square root:
$$
\sqrt{a^2 - x^2} = \sqrt{a^2\left(1 - \frac{x^2}{a^2}\right)} = a\sqrt{1 - \left(\frac{x}{a}\right)^2}
$$
Let $u = \frac{x}{a} \implies dx = a\,du$:
$$
\int \frac{a\,du}{a\sqrt{1 - u^2}} = \int \frac{du}{\sqrt{1 - u^2}} = \sin^{-1}(u) + C = \sin^{-1}\left(\frac{x}{a}\right) + C
$$
*The $a$ in the numerator and the $a$ from the root cancel completely.*

#### Case 2: $\int \frac{dx}{a^2 + x^2}$ (One factor of $a$ remains)
Factor $a^2$ out of the denominator:
$$
a^2 + x^2 = a^2\left(1 + \left(\frac{x}{a}\right)^2\right)
$$
Let $u = \frac{x}{a} \implies dx = a\,du$:
$$
\int \frac{a\,du}{a^2(1 + u^2)} = \frac{1}{a}\int \frac{du}{1 + u^2} = \frac{1}{a}\tan^{-1}(u) + C = \frac{1}{a}\tan^{-1}\left(\frac{x}{a}\right) + C
$$

#### Case 3: $\int \frac{dx}{x\sqrt{x^2 - a^2}}$
Factor $a$ from the root:
$$
x\sqrt{x^2 - a^2} = x \cdot a\sqrt{\left(\frac{x}{a}\right)^2 - 1} = a^2\left(\frac{x}{a}\right)\sqrt{\left(\frac{x}{a}\right)^2 - 1}
$$
Let $u = \frac{x}{a} \implies dx = a\,du$:
$$
\int \frac{a\,du}{a^2 u \sqrt{u^2 - 1}} = \frac{1}{a}\int \frac{du}{u\sqrt{u^2 - 1}} = \frac{1}{a}\sec^{-1}\left(\frac{|x|}{a}\right) + C
$$

> [!tip] Quick Sanity Check: Dimensional Analysis (Units)
> Let $x$ and $a$ have units of length $[L]$ (so $dx$ also has unit $[L]$):
> - **$\frac{dx}{\sqrt{a^2 - x^2}}$**: $\frac{[L]}{\sqrt{[L^2]}} = \frac{[L]}{[L]} = 1$ (dimensionless) $\implies$ Output must be dimensionless $\implies \sin^{-1}\left(\frac{x}{a}\right)$ has **no** $\frac{1}{a}$.
> - **$\frac{dx}{a^2 + x^2}$**: $\frac{[L]}{[L^2]} = \frac{1}{[L]} \implies$ Output must have unit $\frac{1}{[L]} \implies \mathbf{\frac{1}{a}}\tan^{-1}\left(\frac{x}{a}\right)$.
> - **$\frac{dx}{x\sqrt{x^2 - a^2}}$**: $\frac{[L]}{[L]\cdot[L]} = \frac{1}{[L]} \implies$ Output must have unit $\frac{1}{[L]} \implies \mathbf{\frac{1}{a}}\sec^{-1}\left(\frac{|x|}{a}\right)$.

---

### 3. Formula Shortcut vs. Trigonometric Substitution

Both methods evaluate these integrals, but serve different purposes:

| Feature | The 3 Formula Shortcuts ($u = \frac{x}{a}$) | Trigonometric Substitution ($x = a\sin\theta, \dots$) |
| :--- | :--- | :--- |
| **Concept** | Pattern matching with known inverse trig derivative rules | Direct substitution using Pythagorean trig identities to eliminate roots |
| **Speed** | ⚡ Fast (immediate evaluation) | 🐢 Longer (requires trig identity, integration, and back-substitution) |
| **Scope** | **Only** works when the integral matches these exact forms | **General** tool for any integral with $\sqrt{a^2 - x^2}$, $a^2 + x^2$, or $\sqrt{x^2 - a^2}$ |

#### Standard Trigonometric Substitutions
When integrals cannot be matched directly to standard formulas (e.g., $\int \sqrt{a^2 - x^2}\,dx$, $\int \frac{x^2}{\sqrt{a^2 - x^2}}\,dx$, or $\int \frac{dx}{(a^2 - x^2)^{3/2}}$), use full trigonometric substitution:

| Radical / Expression | Substitution | Differential | Identity Used |
| :--- | :--- | :--- | :--- |
| $\sqrt{a^2 - x^2}$ | $x = a\sin\theta$ | $dx = a\cos\theta\,d\theta$ | $a^2 - a^2\sin^2\theta = a^2\cos^2\theta$ |
| $a^2 + x^2$ | $x = a\tan\theta$ | $dx = a\sec^2\theta\,d\theta$ | $a^2 + a^2\tan^2\theta = a^2\sec^2\theta$ |
| $\sqrt{x^2 - a^2}$ | $x = a\sec\theta$ | $dx = a\sec\theta\tan\theta\,d\theta$ | $a^2\sec^2\theta - a^2 = a^2\tan^2\theta$ |

> [!note] Rule of Thumb
> - If the integral is **strictly** in one of the 3 base forms $\to$ **use the formula shortcut** to save time.
> - If the root is in the numerator, has extra powers of $x$, or non-square-root powers $\to$ **use full Trigonometric Substitution**.
