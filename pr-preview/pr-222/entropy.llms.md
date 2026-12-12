# Entropy and mutual information

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-12-12 02:41:06 (PST)

This page builds on the definitions of [entropy, cross-entropy and Kullback–Leibler divergence](https://morrison-lab.github.io/pds/expectation.html#sec-entropy) in *[Probability for Data Science](https://morrison-lab.github.io/pds/)*.

## 1 Surprisal

> **NOTE:**
>
> **Definition 1 (Rarity)** The **rarity** of a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) $x$ of a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ is the [reciprocal](https://morrison-lab.github.io/mcs/number-systems.html#def-reciprocal) of its [probability mass](https://morrison-lab.github.io/pds/random-variables.html#def-pmf):
>
> $${\mathbb{r}\mathopen{}\left(x\right)\mathclose{}} \stackrel{\text{def}}{=}\frac{1}{\mathbb{P}(X=x)}. \tag{1}$$
>
> For a [continuous random variable](https://morrison-lab.github.io/pds/random-variables.html#def-continuous-rv) $X$ with [density](https://morrison-lab.github.io/pds/random-variables.html#def-pdf) $\mathbb{p}$, the rarity of a value $x$ is the reciprocal of the density:
>
> $${\mathbb{r}\mathopen{}\left(x\right)\mathclose{}} \stackrel{\text{def}}{=}\frac{1}{\mathbb{p}(x)}. \tag{2}$$
>
> When the mass or the density is $0$, the rarity is $\infty$.

> **NOTE:**
>
> **Example 1 (Rarity of the outcomes of a die)**  
>
> Let $X$ be the roll of a fair six-sided die. Each [outcome](https://morrison-lab.github.io/pds/probability-basics.html#def-experiment-outcome) has [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1/6$.
>
> Show code
>
> ``` downlit
> rarity <- function(p) 1 / p
> p_fair <- 1 / 6
> p_loaded_six <- 1 / 2
> p_loaded_other <- (1 - p_loaded_six) / 5
> rarity_fair <- rarity(p_fair)
> rarity_loaded_six <- rarity(p_loaded_six)
> rarity_loaded_other <- rarity(p_loaded_other)
> rarities <- c(
>   fair = rarity_fair,
>   loaded_six = rarity_loaded_six,
>   loaded_other = rarity_loaded_other
> )
> rarities
> #>         fair   loaded_six loaded_other 
> #>            6            2           10
> ```
>
> So each face of the fair die has [rarity](#def-rarity) ${\mathbb{r}\mathopen{}\left(x\right)\mathclose{}} = 6$: one roll in six.
>
> Suppose the die is loaded so that a six has probability $1/2$. Then ${\mathbb{r}\mathopen{}\left(6\right)\mathclose{}} = 2$. If the other five faces share the rest equally, each has ${\mathbb{r}\mathopen{}\left(x\right)\mathclose{}} = 10$. The more probable an outcome, the lower its rarity.

> **NOTE:**
>
> *Remark 1* (Source of the name). Leinster writes that, for a community whose $i$th species has relative abundance $p_i$, “$1/p_i$ is a measure of its rarity or specialness” ([Leinster 2021, sec. 2.4](#ref-leinster2021entropy), p. 52). The name “rarity” for the reciprocal of a [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) is borrowed from there.

> **NOTE:**
>
> *Remark 2* (Rarity and odds). Let $x$ be a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) of a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$, and let $A$ be the [event](https://morrison-lab.github.io/pds/probability-basics.html#def-event) $X = x$ with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $p = \mathbb{P}(X=x)$. The [odds](https://morrison-lab.github.io/pds/probability-basics.html#def-odds) in favour of $A$ are $p / (1 - p)$, and the odds against $A$ are $(1 - p) / p$ ([Grinstead and Snell 1997](#ref-grinstead1997introduction), Definition 1.4). The [rarity](#def-rarity) of $x$ is ${\mathbb{r}\mathopen{}\left(x\right)\mathclose{}} = 1/p$, so the odds against $A$ are ${\mathbb{r}\mathopen{}\left(x\right)\mathclose{}} - 1$.
>
> Show code
>
> ``` downlit
> p_value <- c(1 / 4, 1 / 100, 1)
> rarity_value <- 1 / p_value
> odds_against <- (1 - p_value) / p_value
> rarity_value - odds_against
> #> [1] 1 1 1
> rarity_value
> #> [1]   4 100   1
> odds_against
> #> [1]  3 99  0
> ```
>
> The first printed line shows that, for each $p$, the rarity of the value exceeds the odds against its event by exactly $1$. A value with probability $1/4$ has rarity $4$, and its event has odds of $3$ to $1$ against. The two differ by exactly $1$, so they are relatively close when the rarity is large. At $p = 1$ the rarity is $1$ and the odds against are $0$, but the odds in favour divide by zero.
>
> The odds compare an event with its [complement](https://morrison-lab.github.io/pds/probability-basics.html#def-complement), and the odds against take values in $[0, \infty)$ when $p$ is above $0$. At $p = 0$, the odds against and the rarity divide by zero, and both tend to $\infty$ as $p$ decreases to $0$. For a value of a discrete random variable with $p$ above $0$, the rarity takes values in $[1, \infty)$. For a [continuous random variable](https://morrison-lab.github.io/pds/random-variables.html#def-continuous-rv), the event $X = x$ for a single value has probability $0$, so its odds against and $1/\mathbb{P}(X=x)$ are not defined, but the rarity of the value is defined from the [density](https://morrison-lab.github.io/pds/random-variables.html#def-pdf). An event such as $X \le c$ can have a probability above $0$, so it can have odds.

> **NOTE:**
>
> **Theorem 1 (Surprisal of a discrete value is the logarithm of the rarity)** Let $X$ be a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv), and let $x$ be a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) of $X$ with $\mathbb{P}(X=x) > 0$. Then the [surprisal](https://morrison-lab.github.io/pds/entropy.html#def-surprisal) of $x$ is the [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) of its [rarity](#def-rarity):
>
> $${\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} = {\operatorname{log}\mathopen{}\left\{{\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}\right\}\mathclose{}}. \tag{3}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}}
> &= -{\operatorname{log}\mathopen{}\left\{\mathbb{P}(X=x)\right\}\mathclose{}} && \text{(definition of surprisal)} \\
> &= {\operatorname{log}\mathopen{}\left\{\frac{1}{\mathbb{P}(X=x)}\right\}\mathclose{}} && \text{(logarithm of a reciprocal)} \\
> &= {\operatorname{log}\mathopen{}\left\{{\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}\right\}\mathclose{}}. && \text{(definition of rarity)}
> \end{aligned}
> \tag{4}$$

> **NOTE:**
>
> **Definition 2 (Bit (shannon))** A **bit**, also called a **shannon** (symbol Sh) ([International Electrotechnical Commission 2008](#ref-iec80000132008)), is the unit of information when the [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) in [surprisal](#def-surprisal), and in every quantity built from it, has base $2$.
>
> One bit is the surprisal of a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1/2$: for a value $x$ of a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$,
>
> $$\begin{aligned}
> {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} = 1 \text{ bit}
> &\iff \log_2 {\mathbb{r}\mathopen{}\left(x\right)\mathclose{}} = 1\\
> &\iff {\mathbb{r}\mathopen{}\left(x\right)\mathclose{}} = 2\\
> &\iff \mathbb{P}(X=x) = \tfrac{1}{2}.
> \end{aligned}
> \tag{5}$$
>
> In words, a bit is the surprisal of the [outcome](https://morrison-lab.github.io/pds/probability-basics.html#def-experiment-outcome) of one trial whose two [outcomes](https://morrison-lab.github.io/pds/probability-basics.html#def-experiment-outcome) are equally likely, such as one toss of a fair coin.

> **NOTE:**
>
> **Example 2 (Surprisal and rarity of a value with probability one quarter)** Take a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1/4$:
>
> Show code
>
> ``` downlit
> p_four <- 1 / 4
> rarity_four <- 1 / p_four
> surprisal_four <- log2(rarity_four)
> surprisal_four
> #> [1] 2
> ```
>
> It has [rarity](#def-rarity) $4$ by definition. By [Theorem 1](#thm-surprisal-log-rarity), its [surprisal](https://morrison-lab.github.io/pds/entropy.html#def-surprisal) is the base-2 [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) of that rarity, $2$ [bits](#def-bit).

> **NOTE:**
>
> **Corollary 1 (Surprisal of a discrete value is nonnegative)** Let $X$ be a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv), and let $x$ be a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) of $X$ with $\mathbb{P}(X=x) > 0$. Then the [rarity](#def-rarity) of $x$ is at least $1$, with equality exactly when $\mathbb{P}(X=x) = 1$, and the [surprisal](#def-surprisal) satisfies
>
> $${\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} \ge 0. \tag{6}$$

> **NOTE:**
>
> *Proof*. Since $0 < \mathbb{P}(X=x) \le 1$, the [rarity](#def-rarity) ${\mathbb{r}\mathopen{}\left(x\right)\mathclose{}} = 1 / \mathbb{P}(X=x)$ is at least $1$, with equality exactly when $\mathbb{P}(X=x) = 1$. The [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) is increasing, and ${\operatorname{log}\mathopen{}\left\{1\right\}\mathclose{}} = 0$, so by the definition of [surprisal](#def-surprisal), ${\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} = {\operatorname{log}\mathopen{}\left\{{\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}\right\}\mathclose{}} \ge 0$.

> **NOTE:**
>
> **Example 3 (Counting bits with fair coins)** One toss of a fair coin has $2$ equally likely [outcomes](https://morrison-lab.github.io/pds/probability-basics.html#def-experiment-outcome), and one binary digit is enough to record which one happened. Two tosses have $4$ outcomes, and two binary digits record them. In general, $k$ tosses have $n = 2^k$ equally likely outcomes, and $k = \log_2 n$ binary digits record them.
>
> Each of those $n$ outcomes has [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $p = 1/n$, so
>
> $$\begin{aligned}
> k
> &= \log_2 n \\
> &= \log_2 \frac{1}{p} \\
> &= -\log_2 p,
> \end{aligned}
> \tag{7}$$
>
> which, by the [definition of surprisal](https://morrison-lab.github.io/pds/entropy.html#def-surprisal), is the [surprisal](https://morrison-lab.github.io/pds/entropy.html#def-surprisal) of any one of them, in [bits](#def-bit).
>
> Ten tosses that all land heads have probability $2^{-10}$, so
>
> $$\begin{aligned}
> {\mathbb{s}\mathopen{}\left(\text{ten heads}\right)\mathclose{}}
> &= -\log_2 2^{-10} \\
> &= 10 \text{ bits}.
> \end{aligned}
> \tag{8}$$

> **NOTE:**
>
> **Theorem 2 (Surprisal as a logarithm to base one half)** For a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) $x$ of a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ with $\mathbb{P}(X=x) > 0$, the [surprisal](#def-surprisal) in [bits](#def-bit) is
>
> $${\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} = \log_{1/2} \mathbb{P}(X=x). \tag{9}$$

> **NOTE:**
>
> *Proof*. Write $p = \mathbb{P}(X=x)$. The [change of base formula](https://morrison-lab.github.io/mds/algebra-exponentials.html#rem-logarithm-formula) gives
>
> $$\log_b y = \frac{{\operatorname{log}\mathopen{}\left\{y\right\}\mathclose{}}}{{\operatorname{log}\mathopen{}\left\{b\right\}\mathclose{}}} \tag{10}$$
>
> for $y > 0$ and $b > 0$ with $b \ne 1$. With $b = 1/2$ and $y = p$,
>
> $$\begin{aligned}
> \log_{1/2} p
> &= \frac{{\operatorname{log}\mathopen{}\left\{p\right\}\mathclose{}}}{{\operatorname{log}\mathopen{}\left\{1/2\right\}\mathclose{}}} \\
> &= \frac{{\operatorname{log}\mathopen{}\left\{p\right\}\mathclose{}}}{-{\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}} \\
> &= -\frac{{\operatorname{log}\mathopen{}\left\{p\right\}\mathclose{}}}{{\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}} \\
> &= -\log_2 p \\
> &= {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}}.
> \end{aligned}
> \tag{11}$$
>
> The step from the third to the fourth line is the change of base formula with $b = 2$, and the last step is the [definition of surprisal](https://morrison-lab.github.io/pds/entropy.html#def-surprisal).

> **NOTE:**
>
> **Example 4 (Halvings of certainty for a loaded coin)**  
>
> A coin lands heads with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $0.2$. The chunk computes the [surprisal](#def-surprisal) of heads in two ways: as $-\log_2 0.2$, and as $\log_{1/2} 0.2$.
>
> Show code
>
> ``` downlit
> p_heads <- 0.2
> from_base_two <- -log(x = p_heads, base = 2)
> from_base_half <- log(x = p_heads, base = 0.5)
> c(from_base_two, from_base_half)
> #> [1] 2.321928 2.321928
> ```
>
> Both give $2.322$ [bits](#def-bit) ([Theorem 2](#thm-surprisal-log-half)). Halving $1$ that many times gives $0.5^{2.322} = 0.2$, the probability of heads.

> **NOTE:**
>
> *Remark 3* (Surprisal as halvings of certainty). Start from certainty, [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1$. Each halving multiplies the probability by $1/2$. After $s$ halvings the probability is $(1/2)^s$, and solving $(1/2)^s = p$ for $s$ gives $s = \log_{1/2} p$. This count is only motivation. [Theorem 2](#thm-surprisal-log-half) proves that this $s$ is the [surprisal](#def-surprisal) in [bits](#def-bit). So the surprisal of a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) is the number of times certainty must be halved to reach the probability of that value. When $p$ is not $(1/2)^k$ for a whole number $k$, the number of halvings is not a whole number.

> **NOTE:**
>
> **Definition 3 (Nat)** A **nat** is the unit of information when the [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) in [surprisal](#def-surprisal), and in every quantity built from it, is the [natural logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-natural-log).
>
> One nat is the surprisal of a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1/\text{e}$: for a value $x$ of a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$,
>
> $$\begin{aligned}
> {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} = 1 \text{ nat}
> &\iff -\ln \mathbb{P}(X=x) = 1\\
> &\iff \mathbb{P}(X=x) = \text{e}^{-1} = 1/\text{e}\approx 0.368.
> \end{aligned}
> \tag{12}$$

> **NOTE:**
>
> **Example 5 (One fair coin toss in nats)** By [Example 3](#exm-surprisal-coins) with $k = 1$, one toss of a fair coin landing heads has a [surprisal](#def-surprisal) of $1$ [bit](#def-bit). In [nats](#def-nat), the same [outcome](https://morrison-lab.github.io/pds/probability-basics.html#def-experiment-outcome) has a surprisal of
>
> $$\begin{aligned}
> {\mathbb{s}\mathopen{}\left(\text{heads}\right)\mathclose{}}
> &= -\ln \tfrac{1}{2} \\
> &= \ln 2 \\
> &\approx 0.693 \text{ nats}.
> \end{aligned}
> \tag{13}$$

> **NOTE:**
>
> **Definition 4 (Hartley (ban, dit))** A **hartley** (symbol Hart) ([International Electrotechnical Commission 2008](#ref-iec80000132008)), also called a **ban** or a **dit** (decimal digit), is the unit of information when the [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) in [surprisal](#def-surprisal), and in every quantity built from it, has base $10$.
>
> One hartley is the surprisal of a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1/10$: for a value $x$ of a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$,
>
> $$\begin{aligned}
> {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} = 1 \text{ hartley}
> &\iff \log_{10} {\mathbb{r}\mathopen{}\left(x\right)\mathclose{}} = 1\\
> &\iff {\mathbb{r}\mathopen{}\left(x\right)\mathclose{}} = 10\\
> &\iff \mathbb{P}(X=x) = \tfrac{1}{10}.
> \end{aligned}
> \tag{14}$$
>
> In words, a hartley is the surprisal of the [outcome](https://morrison-lab.github.io/pds/probability-basics.html#def-experiment-outcome) of one trial whose ten [outcomes](https://morrison-lab.github.io/pds/probability-basics.html#def-experiment-outcome) are equally likely, such as one decimal digit drawn [uniformly at random](https://morrison-lab.github.io/pds/random-variables.html#def-uniform).

> **NOTE:**
>
> **Example 6 (One random decimal digit in hartleys, bits and nats)** Draw one decimal digit [uniformly at random](https://morrison-lab.github.io/pds/random-variables.html#def-uniform), so each of $0, 1, \ldots, 9$ has [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1/10$. The digit $7$ has a [surprisal](#def-surprisal) of
>
> $$\begin{aligned}
> -\log_{10} \tfrac{1}{10} &= 1 \text{ hartley},\\
> -\log_2 \tfrac{1}{10} &= \log_2 10 \approx 3.322 \text{ bits},\\
> -\ln \tfrac{1}{10} &= \ln 10 \approx 2.303 \text{ nats}.
> \end{aligned}
> \tag{15}$$

> **NOTE:**
>
> *Remark 4* (Converting between bits, nats and hartleys). For any [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $p \in (0, 1]$, the [change-of-base rule](https://morrison-lab.github.io/mds/algebra-exponentials.html#rem-logarithm-formula) for [logarithms](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) gives
>
> $$\begin{aligned}
> -\log_2 p
> &= \frac{-\ln p}{\ln 2}\\
> &\approx 1.443 \times (-\ln p).
> \end{aligned}
> \tag{16}$$
>
> So a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) with a [surprisal](#def-surprisal) of $1$ [nat](#def-nat) has a surprisal of $1 / \ln 2 \approx 1.443$ [bits](#def-bit), and the $\ln 2 \approx 0.693$ [nats](#def-nat) of [Example 5](#exm-coin-nats) are exactly $\ln 2 / \ln 2 = 1$ [bit](#def-bit).
>
> The same rule converts to and from [hartleys](#def-hartley): a surprisal of $s$ nats is $s / \ln 10$ hartleys, and a surprisal of $s$ bits is $s \cdot\log_{10} 2$ hartleys. So
>
> - $1$ hartley $= \ln 10 \approx 2.303$ nats $= \log_2 10 \approx 3.322$ bits,
> - $1$ nat $= 1 / \ln 2 \approx 1.443$ bits $= 1 / \ln 10 \approx 0.434$ hartleys,
> - $1$ bit $= \ln 2 \approx 0.693$ nats $= \log_{10} 2 \approx 0.301$ hartleys,
>
> as [Example 6](#exm-digit-hartleys) shows for one decimal digit.
>
> A bit as a unit of information is not the same thing as a bit as a binary digit. The name [shannon](#def-bit) refers only to the unit of information, so it avoids this ambiguity. A binary digit whose two values are equally likely has a surprisal of exactly $1$ bit, whichever value it takes. A binary digit that is $0$ nine times in ten does not: the value $0$ has a surprisal of $-\log_2 0.9 \approx 0.152$ bits, and the value $1$ has a surprisal of $-\log_2 0.1 \approx 3.322$ bits.

> **NOTE:**
>
> *Remark 5* (Unlikely outcomes carry more information). The [surprisal](#def-surprisal) of a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) is large when the value was unlikely, and it falls to $0$ as the value becomes certain. Correctly guessing heads on one toss of a fair coin is worth $1$ [bit](#def-bit); correctly guessing ten heads in a row is worth $10$ [bits](#def-bit).

> **NOTE:**
>
> **Theorem 3 (Surprisal of a continuous value is the logarithm of the rarity)** Let $X$ be a [continuous random variable](https://morrison-lab.github.io/pds/random-variables.html#def-continuous-rv) with [density](https://morrison-lab.github.io/pds/random-variables.html#def-pdf) $\mathbb{p}$, and let $x$ be a value with $\mathbb{p}(x) > 0$. Then the [surprisal](#def-surprisal) of $x$ is the [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) of its [rarity](#def-rarity):
>
> $${\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} = {\operatorname{log}\mathopen{}\left\{{\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}\right\}\mathclose{}}. \tag{17}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}}
> &= -{\operatorname{log}\mathopen{}\left\{\mathbb{p}(x)\right\}\mathclose{}} && \text{(definition of surprisal)} \\
> &= {\operatorname{log}\mathopen{}\left\{\frac{1}{\mathbb{p}(x)}\right\}\mathclose{}} && \text{(logarithm of a reciprocal)} \\
> &= {\operatorname{log}\mathopen{}\left\{{\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}\right\}\mathclose{}}. && \text{(definition of rarity)}
> \end{aligned}
> \tag{18}$$

> **NOTE:**
>
> *Remark 6* (Reading the rarity of a value). A [density](https://morrison-lab.github.io/pds/random-variables.html#def-pdf) can exceed $1$, so for a [continuous random variable](https://morrison-lab.github.io/pds/random-variables.html#def-continuous-rv) the [rarity](#def-rarity) can be below $1$, and then the [surprisal](#def-surprisal) is negative ([Theorem 3](#thm-surprisal-log-rarity-continuous)). For a mass, a rarity of $r$ reads “one in $r$”, and the surprisal is the [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) of $r$ ([Theorem 1](#thm-surprisal-log-rarity)).

> **NOTE:**
>
> *Remark 7* (Values of the probability, the rarity and the surprisal). For a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv), the mass $\mathbb{P}(X=x)$ of a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) with a mass above $0$, its [rarity](#def-rarity) ${\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}$ and its [surprisal](#def-surprisal) ${\mathbb{s}\mathopen{}\left(x\right)\mathclose{}}$ take the values in the middle column. For a [continuous random variable](https://morrison-lab.github.io/pds/random-variables.html#def-continuous-rv), the [density](https://morrison-lab.github.io/pds/random-variables.html#def-pdf) $\mathbb{p}(x)$ takes the place of the mass. At a value $x$ with a density above $0$, the rarity ${\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}$ is the reciprocal of $\mathbb{p}(x)$, and the surprisal ${\mathbb{s}\mathopen{}\left(x\right)\mathclose{}}$ is the [surprisal of a continuous value](https://morrison-lab.github.io/pds/expectation.html#def-surprisal-continuous). Their values are in the right column.
>
> |  | Mass $\mathbb{P}(X=x)$ | Density $\mathbb{p}(x)$ |
> |----|----|----|
> | Mass or density | $(0, 1]$ | $(0, \infty)$ |
> | Rarity ${\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}$ | $[1, \infty)$ | $(0, \infty)$ |
> | Surprisal ${\mathbb{s}\mathopen{}\left(x\right)\mathclose{}}$ | $[0, \infty)$ | $(-\infty, \infty)$ |
>
> - **Mass.** A mass of $1$ gives the smallest rarity, $1$, and the smallest surprisal, $0$. No mass exceeds $1$, the [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) of a value that is certain. So no mass gives a rarity below $1$ or a surprisal below $0$.
> - **Density.** A density can be arbitrarily large, as in the [uniform example](https://morrison-lab.github.io/pds/expectation.html#exm-entropy-uniform), so the rarity can fall below $1$ and the surprisal can fall below $0$.
> - **Zero.** A mass or density of $0$ gives a rarity and a surprisal of $\infty$.
> - **Units.** A mass has no units. A density has the units of $1/x$, so its rarity has the units of $x$. Rescaling $x$ by a nonzero $c$ shifts its surprisal by ${\operatorname{log}\mathopen{}\left\{\mathopen{}\left|c\right|\mathclose{}\right\}\mathclose{}}$.

> **NOTE:**
>
> *Remark 8* (Entropy is expected surprisal). The [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ is the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) of its [surprisal](#def-surprisal):
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}
> &= {\mathbb{E}\mathopen{}\left[-\log \mathbb{P}(X)\right]\mathclose{}} \\
> &= {\mathbb{E}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{}} \\
> &= {\mathbb{E}\mathopen{}\left[{\operatorname{log}\mathopen{}\left\{{\mathbb{r}\mathopen{}\left(X\right)\mathclose{}}\right\}\mathclose{}}\right]\mathclose{}}.
> \end{aligned}
> \tag{19}$$
>
> The second line is the [definition of surprisal](https://morrison-lab.github.io/pds/entropy.html#def-surprisal), and the third is [Theorem 1](#thm-surprisal-log-rarity), so the entropy is also the expectation of the [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) of the [rarity](#def-rarity).
>
> So ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$ is the average number of [bits](entropy.llms.md#def-bit) (with base-2 [logarithms](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm)) needed to record a value of $X$ when each value $x$ costs ${\mathbb{s}\mathopen{}\left(x\right)\mathclose{}}$ bits. The [source coding theorem](source-coding.llms.md#thm-source-coding), on a later page of these notes, makes that average precise: no [uniquely decodable code](source-coding.llms.md#def-uniquely-decodable) does better.

> **NOTE:**
>
> **Definition 5 (Perplexity)** The **perplexity** of a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ is the [exponential](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-exponential-function) of its [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy), with the same base as the [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) in the entropy:
>
> $${\mathrm{PP}\mathopen{}\left(X\right)\mathclose{}} \stackrel{\text{def}}{=}b^{{\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}}. \tag{20}$$
>
> With base-2 [logarithms](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm), ${\mathrm{PP}\mathopen{}\left(X\right)\mathclose{}} = 2^{{\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}}$ with ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$ in [bits](#def-bit). With [natural logarithms](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-natural-log), ${\mathrm{PP}\mathopen{}\left(X\right)\mathclose{}} = \text{e}^{{\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}}$ with ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$ in [nats](#def-nat). The two give the same value.

> **NOTE:**
>
> **Theorem 4 (Perplexity is the probability-weighted geometric mean of the rarities)** For a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$, the [perplexity](#def-perplexity) is a weighted geometric mean of the [rarities](#def-rarity), each raised to its [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability). Take $x$ over the values with $\mathbb{P}(X=x) > 0$. Then
>
> $${\mathrm{PP}\mathopen{}\left(X\right)\mathclose{}} = \prod_x {\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}^{\mathbb{P}(X=x)}. \tag{21}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {\mathrm{PP}\mathopen{}\left(X\right)\mathclose{}}
> &= b^{{\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}}
> && \text{(definition of perplexity)} \\
> &= b^{{\mathbb{E}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{}}}
> && \text{(entropy is expected surprisal)} \\
> &= b^{\sum_x \mathbb{P}(X=x) \log_b {\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}}
> && \text{(definition of surprisal)} \\
> &= \prod_x b^{\mathbb{P}(X=x) \log_b {\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}}
> && \text{(a sum in the exponent is a product)} \\
> &= \prod_x {\mathbb{r}\mathopen{}\left(x\right)\mathclose{}}^{\mathbb{P}(X=x)}
> && \text{(} b^{\log_b y} = y \text{)}
> \end{aligned}
> \tag{22}$$

> **NOTE:**
>
> **Example 7 (Perplexity of a uniform distribution)**  
>
> If $X$ is uniform on $k$ [values](https://morrison-lab.github.io/pds/random-variables.html#def-realization), then every value has [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1/k$ and [rarity](#def-rarity) $k$, so by [Theorem 4](#thm-perplexity-geometric-mean) the [perplexity](#def-perplexity) of $X$ is $k$. In general, the perplexity is the count of equally likely values that would give the same [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) as $X$.

> **NOTE:**
>
> **Example 8 (Perplexity of a loaded die)**  
>
> Let $X$ be the roll of the loaded die from [Example 1](#exm-rarity-die), where a six has [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1/2$ and each other face has probability $1/10$. The code computes the [perplexity](#def-perplexity) from the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) in [bits](#def-bit), and then from the [rarities](#def-rarity) by [Theorem 4](#thm-perplexity-geometric-mean).
>
> Show code
>
> ``` downlit
> p_other_faces <- rep(1 / 10, 5)
> p <- c(1 / 2, p_other_faces)
> surprisal <- -log2(p)
> entropy <- sum(p * surprisal)
> perplexity_from_entropy <- 2^entropy
> rarity <- 1 / p
> perplexity_from_rarities <- prod(rarity^p)
> c(perplexity_from_entropy, perplexity_from_rarities)
> #> [1] 4.472136 4.472136
> ```
>
> Both routes give a perplexity of about $4.47$. The loaded die has the same entropy as a fair die with about that many faces, fewer than the $6$ faces it has.

> **NOTE:**
>
> *Remark 9* (Source of the name). The name comes from speech recognition ([Jelinek et al. 1977](#ref-jelinek1977perplexity)). Leinster defines the “diversity of order 1” as the [exponential](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-exponential-function) of the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) ([Leinster 2021](#ref-leinster2021entropy), Definition 2.4.1). He calls a diversity index an “effective number” when it is $k$ for $k$ species with the same abundance ([Leinster 2021](#ref-leinster2021entropy), Definition 2.4.5).

> **NOTE:**
>
> *Remark 10* (Differential entropy differs from entropy). A [density](https://morrison-lab.github.io/pds/random-variables.html#def-pdf) value is not a [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability), so the [surprisal of a continuous value](https://morrison-lab.github.io/pds/expectation.html#def-surprisal-continuous) and the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of a [continuous random variable](https://morrison-lab.github.io/pds/random-variables.html#def-continuous-rv) (the [differential entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy)) behave differently from their counterparts for a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv):
>
> - **Sign.** A density can exceed $1$, so the [surprisal](#def-surprisal) ${\mathbb{s}\mathopen{}\left(x\right)\mathclose{}}$ and the differential entropy can fall below $0$, as in the [uniform example](https://morrison-lab.github.io/pds/expectation.html#exm-entropy-uniform) ([Cover and Thomas 2006, sec. 8.1](#ref-cover2006elements)). The entropy of a discrete random variable is never negative.
> - **Units.** Rescaling changes the differential entropy: ${\mathbb{H}\mathopen{}\left(aX\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + \log |a|$ for a constant $a \ne 0$ ([Cover and Thomas 2006](#ref-cover2006elements), Theorem 8.6.4). Measuring the same quantity in metres rather than centimetres therefore changes it. Adding a constant does not: ${\mathbb{H}\mathopen{}\left(X + c\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$ ([Cover and Thomas 2006](#ref-cover2006elements), Theorem 8.6.3).
> - **Not what the entropy approaches.** Round $X$ down to a multiple of $\Delta$, which gives a discrete random variable $X^\Delta$. Then ${\mathbb{H}\mathopen{}\left(X^\Delta\right)\mathclose{}} + \log \Delta \to {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$ as $\Delta \to 0$ ([Cover and Thomas 2006](#ref-cover2006elements), Theorem 8.3.1). The entropy ${\mathbb{H}\mathopen{}\left(X^\Delta\right)\mathclose{}}$ itself grows indefinitely as $\Delta \to 0$, so the differential entropy is not what it approaches.

> **NOTE:**
>
> **Definition 6 (Collision probability)** The **collision probability** of a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ is the chance that $X$ and a second variable $X'$ take the same value, where $X$ and $X'$ are [IID](https://morrison-lab.github.io/pds/independence.html#def-iid):
>
> $$\mathbb{P}(X = X'). \tag{23}$$

> **NOTE:**
>
> **Definition 7 (Rényi entropy of order 2 (collision entropy))** The **Rényi entropy of order 2**, also called the **collision entropy** ([Wikipedia contributors 2026](#ref-wikipedia_renyi_entropy)), of a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ is the negative [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) of the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) of its [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability), where ${\mathbb{P}\mathopen{}\left(X\right)\mathclose{}}$ is the [probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-pmf) evaluated at the [random variable](https://morrison-lab.github.io/pds/random-variables.html#def-random-variable) $X$ itself:
>
> $${\mathbb{H}_{2}\mathopen{}\left(X\right)\mathclose{}} = -\log {\mathbb{E}\mathopen{}\left[{\mathbb{P}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{}}. \tag{24}$$
>
> Rényi introduced this case of a family of [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy) ([Rényi 1961](#ref-renyi1961measures)).

> **NOTE:**
>
> **Theorem 5 (The expected probability is the collision probability)** Let $X$ be a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv), and let $X'$ be a variable such that $X$ and $X'$ are [IID](https://morrison-lab.github.io/pds/independence.html#def-iid). Then
>
> $${\mathbb{E}\mathopen{}\left[\mathbb{P}(X)\right]\mathclose{}} = \sum_x \mathbb{P}(X=x)^2 = \mathbb{P}(X = X'). \tag{25}$$

> **NOTE:**
>
> *Proof*. The [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) of $\mathbb{P}(X)$ adds, over the values $x$, the value $\mathbb{P}(X=x)$ times its [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $\mathbb{P}(X=x)$:
>
> $$\begin{aligned}
> {\mathbb{E}\mathopen{}\left[\mathbb{P}(X)\right]\mathclose{}}
> &= \sum_x \mathbb{P}(X=x) \, \mathbb{P}(X=x) \\
> &= \sum_x \mathbb{P}(X=x)^2.
> \end{aligned}
> \tag{26}$$
>
> The variables $X$ and $X'$ take the same value exactly when both equal some value $x$. Because $X$ and $X'$ are [IID](https://morrison-lab.github.io/pds/independence.html#def-iid), the [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) that both equal $x$ is $\mathbb{P}(X=x) \, \mathbb{P}(X'=x) = \mathbb{P}(X=x)^2$. Adding over the values $x$ gives
>
> $$\begin{aligned}
> \mathbb{P}(X = X')
> &= \sum_x \mathbb{P}(X=x, X'=x) \\
> &= \sum_x \mathbb{P}(X=x)^2.
> \end{aligned}
> \tag{27}$$
>
> The expectation ${\mathbb{E}\mathopen{}\left[\mathbb{P}(X)\right]\mathclose{}}$ and the [collision probability](#def-collision-probability) $\mathbb{P}(X = X')$ both equal $\sum_x \mathbb{P}(X=x)^2$, so they are equal.

> **NOTE:**
>
> **Theorem 6 (The collision entropy is at most the Shannon entropy)** Let $X$ be a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) with values $x_1, \ldots, x_n$. Then the [collision entropy](#def-renyi-entropy) is at most the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy):
>
> $${\mathbb{H}_{2}\mathopen{}\left(X\right)\mathclose{}} \le {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}. \tag{28}$$
>
> The two coincide exactly when each value that $X$ takes with positive [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) has the same probability.

> **NOTE:**
>
> *Proof*. Write ${\mathbb{P}\mathopen{}\left(X\right)\mathclose{}}$ for the [probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-pmf) evaluated at $X$. The function $-\log$ is [strictly convex](https://morrison-lab.github.io/mds/algebra-sums.html#def-convex-function), so [Jensen’s inequality](https://morrison-lab.github.io/mds/algebra-sums.html#thm-jensen) gives
>
> $${\mathbb{E}\mathopen{}\left[-\log {\mathbb{P}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{}} \ge -\log {\mathbb{E}\mathopen{}\left[{\mathbb{P}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{}}, \tag{29}$$
>
> with equality exactly when ${\mathbb{P}\mathopen{}\left(X\right)\mathclose{}}$ is constant. The left side is ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$. The right side is ${\mathbb{H}_{2}\mathopen{}\left(X\right)\mathclose{}}$ by its definition. The function ${\mathbb{P}\mathopen{}\left(X\right)\mathclose{}}$ is constant exactly when every value that $X$ takes with positive [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) has that same probability.

> **NOTE:**
>
> **Example 9 (Collision entropy and entropy of a three-valued random variable)**  
>
> Let $X$ take three values with [probabilities](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1/2$, $1/4$ and $1/4$. The code below computes the expected [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability), the [collision entropy](#def-renyi-entropy) and the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy), with base-2 [logarithms](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm).
>
> Show code
>
> ``` downlit
> p <- c(1 / 2, 1 / 4, 1 / 4)
> expected_prob <- sum(p^2)
> collision_entropy <- -log2(expected_prob)
> shannon_entropy <- -sum(p * log2(p))
> c(
>   expected_prob = expected_prob,
>   collision_entropy = collision_entropy,
>   shannon_entropy = shannon_entropy
> )
> #>     expected_prob collision_entropy   shannon_entropy 
> #>          0.375000          1.415037          1.500000
> ```
>
> By [Theorem 5](#thm-expected-probability-collision), the expected probability ${\mathbb{E}\mathopen{}\left[{\mathbb{P}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{}} = 0.375$ is the [collision probability](#def-collision-probability). The collision entropy is ${\mathbb{H}_{2}\mathopen{}\left(X\right)\mathclose{}} = 1.415$ [bits](#def-bit). The entropy is ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} = 1.5$ bits. As [Theorem 6](#thm-collision-entropy-at-most-entropy) states, ${\mathbb{H}_{2}\mathopen{}\left(X\right)\mathclose{}} \le {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$, and the two differ because the three values are not equally likely.

> **NOTE:**
>
> *Remark 11* (Two ways to summarize a random variable by its probabilities). [Entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) is the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) of the [surprisal](#def-surprisal) $-\log {\mathbb{P}\mathopen{}\left(X\right)\mathclose{}}$. Taking the expectation of the [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) ${\mathbb{P}\mathopen{}\left(X\right)\mathclose{}}$ itself summarizes $X$ differently. For a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv), [Theorem 5](#thm-expected-probability-collision) identifies that expectation with the [collision probability](#def-collision-probability), so the [collision entropy](#def-renyi-entropy) is ${\mathbb{H}_{2}\mathopen{}\left(X\right)\mathclose{}} = -\log {\mathbb{P}\mathopen{}\left(X = X'\right)\mathclose{}}$.
>
> For a [continuous random variable](https://morrison-lab.github.io/pds/random-variables.html#def-continuous-rv) with [density](https://morrison-lab.github.io/pds/random-variables.html#def-pdf) $\mathbb{p}$, the analogue is ${\mathbb{E}\mathopen{}\left[\mathbb{p}(X)\right]\mathclose{}} = \int \mathbb{p}(x)^2\,dx$. The [expected-density exercises](https://morrison-lab.github.io/pds/expectation.html#exr-expected-density) derive this quantity, then compute it in the [uniform case](https://morrison-lab.github.io/pds/expectation.html#exr-expected-density-uniform) and the [normal case](https://morrison-lab.github.io/pds/expectation.html#exr-expected-density-normal).
>
> [Theorem 6](#thm-collision-entropy-at-most-entropy) compares the collision entropy with the [Shannon entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy).

> **NOTE:**
>
> *Remark 12* (Surprisal and the Fisher information). When the [probabilities](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) depend on a parameter $\theta$, the [surprisal](#def-surprisal) of a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) $x$ is $-\log \mathbb{p}(x \mid \theta)$, which is minus the log-likelihood:
>
> $$\mathbb{s}_{\theta}(x) = -\log \mathbb{p}(x \mid \theta) = -\ell(\theta). \tag{30}$$
>
> Its [derivative with respect to](https://morrison-lab.github.io/mds/calculus-derivatives.html#def-derivative) $\theta$ is minus the [score](https://morrison-lab.github.io/sds/intro-MLEs.html#def-score):
>
> $$\frac{\partial}{\partial \theta} \mathbb{s}_{\theta}(x) = -{\ell'\mathopen{}\left(\theta\right)\mathclose{}}. \tag{31}$$
>
> The expected squared score is the [expected information](https://morrison-lab.github.io/sds/intro-MLEs.html#def-einf), also called the Fisher information. It is also the expected [second derivative](https://morrison-lab.github.io/mds/calculus-derivatives.html#def-second-derivative) of the surprisal, when $X$ is drawn from the model at the true parameter value $\theta_0$, and the score is evaluated at that same $X$:
>
> $$\mathcal{I}(\theta_0)
> = \mathbb{E}_{\theta_0}\mathopen{}\left[{\ell'\mathopen{}\left(\theta_0\right)\mathclose{}}^2\right]\mathclose{}
> = \mathbb{E}_{\theta_0}\mathopen{}\left[\left.{\frac{\partial^2}{\partial \theta^2} \mathbb{s}_{\theta}(X)}\right|_{\theta= \theta_0}\right]\mathclose{}.
> \tag{32}$$
>
> It is also the second derivative, at the true parameter value, of the [Kullback–Leibler divergence](https://morrison-lab.github.io/pds/expectation.html#def-kl-divergence) between the model at that value and the model at the varying value ([proved in the sds notes](https://morrison-lab.github.io/sds/intro-MLEs.html#thm-fisher-kl-curvature)):
>
> $$\left.{\frac{\partial^2}{\partial \theta^2} {{D_{\mathrm{KL}}}\mathopen{}\left(\theta_0 \,\Vert\, \theta\right)\mathclose{}}}\right|_{\theta= \theta_0} = \mathcal{I}(\theta_0). \tag{33}$$

## 2 Joint and conditional surprisal and entropy

> **NOTE:**
>
> **Definition 8 (Joint surprisal)** Let $X$ and $Y$ be [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) with [joint probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-joint-pmf) $p(x, y) \stackrel{\text{def}}{=}\mathbb{P}(X=x, Y=y)$. The **joint surprisal** of a pair of [values](https://morrison-lab.github.io/pds/random-variables.html#def-realization) $(x, y)$ with $p(x, y) > 0$ is the [surprisal](#def-surprisal) of that pair:
>
> $${\mathbb{s}\mathopen{}\left(x, y\right)\mathclose{}} \stackrel{\text{def}}{=}-\log p(x, y). \tag{34}$$

> **NOTE:**
>
> **Definition 9 (Conditional surprisal)** For $X$ and $Y$ as in [Definition 8](#def-joint-surprisal), the **conditional surprisal** of a [value](https://morrison-lab.github.io/pds/random-variables.html#def-realization) $y$ given a value $x$ with $\mathbb{P}(X=x) > 0$ and $\mathbb{P}(Y=y \mid X=x) > 0$ is
>
> $${\mathbb{s}\mathopen{}\left(y \mid x\right)\mathclose{}} \stackrel{\text{def}}{=}-\log \mathbb{P}(Y=y \mid X=x). \tag{35}$$

> **NOTE:**
>
> **Example 10 (Joint and conditional surprisal of a noisy copy)**  
>
> Let $X$ be a fair coin toss, coded $0$ or $1$. Let $Y$ be a noisy copy of $X$: it equals $X$ with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $0.8$ and the other value with probability $0.2$. Take the pair of values $x = 0$ and $y = 1$. The joint [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) is $\mathbb{P}(X=0, Y=1) = 0.1$, the probability of $X=0$ is $0.5$, and the [conditional probability](https://morrison-lab.github.io/pds/probability-basics.html#def-conditional-prob) is $\mathbb{P}(Y=1 \mid X=0) = 0.2$. The chunk computes the three [surprisals](#def-surprisal), in [bits](#def-bit).
>
> Show code
>
> ``` downlit
> s_xy <- -log2(0.1)
> s_x <- -log2(0.5)
> s_y_given_x <- -log2(0.2)
> c(s_xy = s_xy, s_x = s_x, s_y_given_x = s_y_given_x)
> #>        s_xy         s_x s_y_given_x 
> #>    3.321928    1.000000    2.321928
> ```
>
> The [joint surprisal](#def-joint-surprisal) is ${\mathbb{s}\mathopen{}\left(0, 1\right)\mathclose{}} = 3.322$ bits, the [surprisal](#def-surprisal) of $x = 0$ alone is ${\mathbb{s}\mathopen{}\left(0\right)\mathclose{}} = 1$ [bit](#def-bit), and the [conditional surprisal](#def-conditional-surprisal) is ${\mathbb{s}\mathopen{}\left(1 \mid 0\right)\mathclose{}} = 2.322$ bits.

> **NOTE:**
>
> **Theorem 7 (Chain rule for surprisal)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ and [values](https://morrison-lab.github.io/pds/random-variables.html#def-realization) $x$ and $y$ with $\mathbb{P}(X=x, Y=y) > 0$,
>
> $${\mathbb{s}\mathopen{}\left(x, y\right)\mathclose{}} = {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} + {\mathbb{s}\mathopen{}\left(y \mid x\right)\mathclose{}}. \tag{36}$$

> **NOTE:**
>
> *Proof*. Since $\mathbb{P}(X=x, Y=y) = \mathbb{P}(X=x) \, \mathbb{P}(Y=y \mid X=x)$,
>
> $$\begin{aligned}
> {\mathbb{s}\mathopen{}\left(x, y\right)\mathclose{}}
> &= -\log \mathbb{P}(X=x, Y=y) \\
> &= -\log \mathopen{}\left[\mathbb{P}(X=x) \, \mathbb{P}(Y=y \mid X=x)\right]\mathclose{} \\
> &= -\log \mathbb{P}(X=x) - \log \mathbb{P}(Y=y \mid X=x) \\
> &= {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} + {\mathbb{s}\mathopen{}\left(y \mid x\right)\mathclose{}}.
> \end{aligned}
> \tag{37}$$

> **NOTE:**
>
> **Corollary 2 (Conditional surprisal as a difference)** For $X$, $Y$, $x$ and $y$ as in [Theorem 7](#thm-surprisal-chain-rule),
>
> $${\mathbb{s}\mathopen{}\left(y \mid x\right)\mathclose{}} = {\mathbb{s}\mathopen{}\left(x, y\right)\mathclose{}} - {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}}. \tag{38}$$

> **NOTE:**
>
> *Proof*. Subtract ${\mathbb{s}\mathopen{}\left(x\right)\mathclose{}}$ from both sides of [Theorem 7](#thm-surprisal-chain-rule):
>
> $$\begin{aligned}
> {\mathbb{s}\mathopen{}\left(x, y\right)\mathclose{}} - {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}}
> &= {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} + {\mathbb{s}\mathopen{}\left(y \mid x\right)\mathclose{}} - {\mathbb{s}\mathopen{}\left(x\right)\mathclose{}} \\
> &= {\mathbb{s}\mathopen{}\left(y \mid x\right)\mathclose{}}.
> \end{aligned}
> \tag{39}$$

> **NOTE:**
>
> **Example 11 (Chain rule for surprisal with a noisy copy)**  
>
> For the pair of values in [Example 10](#exm-joint-conditional-surprisal), the chunk recomputes the three [surprisals](#def-surprisal) in [bits](#def-bit).
>
> Show code
>
> ``` downlit
> s_xy <- -log2(0.1)
> s_x <- -log2(0.5)
> s_y_given_x <- -log2(0.2)
> c(sum = s_x + s_y_given_x, joint = s_xy)
> #>      sum    joint 
> #> 3.321928 3.321928
> ```
>
> The [surprisal](#def-surprisal) of $x = 0$ plus the [conditional surprisal](#def-conditional-surprisal) of $y = 1$ given $x = 0$ is $3.322$ [bits](#def-bit). This sum is the [joint surprisal](#def-joint-surprisal) ${\mathbb{s}\mathopen{}\left(0, 1\right)\mathclose{}} = 3.322$ bits ([Theorem 7](#thm-surprisal-chain-rule)). Subtracting ${\mathbb{s}\mathopen{}\left(0\right)\mathclose{}} = 1$ [bit](#def-bit) from the joint surprisal recovers ${\mathbb{s}\mathopen{}\left(1 \mid 0\right)\mathclose{}} = 2.322$ bits ([Corollary 2](#cor-conditional-surprisal-difference)).

> **NOTE:**
>
> **Lemma 1 (Chain rule for surprisal with the conditioning reversed)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ and [outcomes](https://morrison-lab.github.io/pds/probability-basics.html#def-experiment-outcome) $x$ and $y$ with $\mathbb{P}(X=x, Y=y) > 0$,
>
> $${\mathbb{s}\mathopen{}\left(x, y\right)\mathclose{}} = {\mathbb{s}\mathopen{}\left(x \mid y\right)\mathclose{}} + {\mathbb{s}\mathopen{}\left(y\right)\mathclose{}}. \tag{40}$$

> **NOTE:**
>
> *Proof*. Applying [Theorem 7](#thm-surprisal-chain-rule) with the roles of $X$ and $Y$ swapped gives
>
> $${\mathbb{s}\mathopen{}\left(y, x\right)\mathclose{}} = {\mathbb{s}\mathopen{}\left(y\right)\mathclose{}} + {\mathbb{s}\mathopen{}\left(x \mid y\right)\mathclose{}}. \tag{41}$$
>
> Both $\mathbb{P}(Y=y, X=x)$ and $\mathbb{P}(X=x, Y=y)$ are the [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) of the same pair of values, so ${\mathbb{s}\mathopen{}\left(y, x\right)\mathclose{}} = {\mathbb{s}\mathopen{}\left(x, y\right)\mathclose{}}$. Substituting this into the display above, and swapping the two summands, gives the claim.

> **NOTE:**
>
> **Example 12 (Chain rule for surprisal with the conditioning reversed, for a noisy copy)**  
>
> For the pair of values in [Example 10](#exm-joint-conditional-surprisal), $\mathbb{P}(X=0, Y=1) = 0.1$, $\mathbb{P}(Y=1) = 0.5$ and $\mathbb{P}(X=0 \mid Y=1) = 0.2$. The chunk computes the three [surprisals](#def-surprisal) in [bits](#def-bit).
>
> Show code
>
> ``` downlit
> s_xy <- -log2(0.1)
> s_y <- -log2(0.5)
> s_x_given_y <- -log2(0.2)
> c(sum = s_x_given_y + s_y, joint = s_xy)
> #>      sum    joint 
> #> 3.321928 3.321928
> ```
>
> The [conditional surprisal](#def-conditional-surprisal) of $x = 0$ given $y = 1$ plus the [surprisal](#def-surprisal) of $y = 1$ is $3.322$ bits. This sum is the [joint surprisal](#def-joint-surprisal) ${\mathbb{s}\mathopen{}\left(0, 1\right)\mathclose{}} = 3.322$ bits ([Lemma 1](#lem-surprisal-chain-rule-reversed)).

> **NOTE:**
>
> **Definition 10 (Joint entropy)** For $X$ and $Y$ as in [Definition 8](#def-joint-surprisal), their **joint entropy** is the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) of their [joint surprisal](#def-joint-surprisal):
>
> $${\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} \stackrel{\text{def}}{=}{\mathbb{E}_{X, Y}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(X, Y\right)\mathclose{}}\right]\mathclose{}}. \tag{42}$$

> **NOTE:**
>
> **Definition 11 (Entropy given one value)** For $X$ and $Y$ as in [Definition 8](#def-joint-surprisal), the **entropy of** $Y$ given $X=x$, for a value $x$ with $\mathbb{P}(X=x) > 0$, is the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) given $X=x$ of ${\mathbb{s}\mathopen{}\left(Y \mid x\right)\mathclose{}}$, the [conditional surprisal](#def-conditional-surprisal) of $Y$ given $x$:
>
> $${\mathbb{H}\mathopen{}\left(Y \mid X=x\right)\mathclose{}} \stackrel{\text{def}}{=}{\mathbb{E}_{Y \mid X=x}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(Y \mid x\right)\mathclose{}} \mid X=x\right]\mathclose{}}. \tag{43}$$

> **NOTE:**
>
> **Definition 12 (Conditional entropy)** For $X$ and $Y$ as in [Definition 8](#def-joint-surprisal), the **conditional entropy** of $Y$ given $X$ is the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation), over the [joint distribution](https://morrison-lab.github.io/pds/random-variables.html#def-joint-distribution) of $X$ and $Y$, of the [conditional surprisal](#def-conditional-surprisal) of $Y$ given $X$:
>
> $${\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} \stackrel{\text{def}}{=}{\mathbb{E}_{X, Y}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(Y \mid X\right)\mathclose{}}\right]\mathclose{}}. \tag{44}$$

> **NOTE:**
>
> **Theorem 8 (Conditional entropy as an iterated expectation)** For $X$ and $Y$ as in [Definition 8](#def-joint-surprisal), the [conditional entropy](#def-conditional-entropy) of $Y$ given $X$ is the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) over $X$ of the [conditional expectation](https://morrison-lab.github.io/pds/expectation.html#def-cond-expectation) of the [conditional surprisal](#def-conditional-surprisal) given $X$:
>
> $${\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} = {\mathbb{E}_{X}\mathopen{}\left[{\mathbb{E}_{Y \mid X}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(Y \mid X\right)\mathclose{}} \mid X\right]\mathclose{}}\right]\mathclose{}}. \tag{45}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}
> &= {\mathbb{E}_{X, Y}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(Y \mid X\right)\mathclose{}}\right]\mathclose{}} \\
> &= {\mathbb{E}_{X}\mathopen{}\left[{\mathbb{E}_{Y \mid X}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(Y \mid X\right)\mathclose{}} \mid X\right]\mathclose{}}\right]\mathclose{}}.
> \end{aligned}
> \tag{46}$$
>
> The first line is [Definition 12](#def-conditional-entropy), and the second is the [law of iterated expectations](https://morrison-lab.github.io/pds/expectation.html#thm-lie).
>
> For [discrete](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$, the second line regroups a double sum over the pairs $(x, y)$ with $\mathbb{P}(X=x, Y=y) > 0$:
>
> $$\sum_{x, y} \mathbb{P}(X=x, Y=y) \, {\mathbb{s}\mathopen{}\left(y \mid x\right)\mathclose{}}
> = \sum_{x} \mathbb{P}(X=x) \sum_{y} \mathbb{P}(Y=y \mid X=x) \, {\mathbb{s}\mathopen{}\left(y \mid x\right)\mathclose{}}.
> \tag{47}$$
>
> Each [conditional surprisal](#def-conditional-surprisal) is nonnegative, because a [conditional probability](https://morrison-lab.github.io/pds/probability-basics.html#def-conditional-prob) is at most $1$. So [Tonelli’s theorem](https://morrison-lab.github.io/pds/expectation.html#thm-fubini-tonelli-measure) allows the regrouping with no [integrability](https://morrison-lab.github.io/mds/measures-integrals.html#def-absolutely-integrable) condition, and the two sides are equal even when the [conditional entropy](#def-conditional-entropy) is infinite.

> **NOTE:**
>
> **Theorem 9 (Conditional entropy as an average of entropies given a value)** For $X$ and $Y$ as in [Definition 8](#def-joint-surprisal),
>
> $${\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} = \sum_{x} p(x) \, {\mathbb{H}\mathopen{}\left(Y \mid X=x\right)\mathclose{}}, \tag{48}$$
>
> where $p(x) \stackrel{\text{def}}{=}\mathbb{P}(X=x)$, and the sum runs over the values $x$ with $p(x) > 0$.

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}
> &= {\mathbb{E}_{X}\mathopen{}\left[{\mathbb{E}_{Y \mid X}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(Y \mid X\right)\mathclose{}} \mid X\right]\mathclose{}}\right]\mathclose{}} \\
> &= \sum_{x} p(x) \, {\mathbb{E}_{Y \mid X=x}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(Y \mid x\right)\mathclose{}} \mid X=x\right]\mathclose{}} \\
> &= \sum_{x} p(x) \, {\mathbb{H}\mathopen{}\left(Y \mid X=x\right)\mathclose{}}.
> \end{aligned}
> \tag{49}$$
>
> The first line is [Theorem 8](#thm-conditional-entropy-iterated), the second line is the [definition of expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) over the values $x$ of $X$, and the last line is [Definition 11](#def-entropy-given-value).

> **NOTE:**
>
> **Theorem 10 (Chain rule for entropy)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$,
>
> $${\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}. \tag{50}$$

> **NOTE:**
>
> *Proof*. With [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1$, the pair $(X, Y)$ takes a value $(x, y)$ with $\mathbb{P}(X=x, Y=y) > 0$, so [Theorem 7](#thm-surprisal-chain-rule) applies at $(x, y) = (X, Y)$:
>
> $${\mathbb{s}\mathopen{}\left(X, Y\right)\mathclose{}} = {\mathbb{s}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{s}\mathopen{}\left(Y \mid X\right)\mathclose{}}. \tag{51}$$
>
> Both terms on the right are nonnegative ([Corollary 1](#cor-surprisal-discrete-nonnegative)), so the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) of the sum is the sum of the expectation of each term:
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}}
> &= {\mathbb{E}_{X, Y}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(X, Y\right)\mathclose{}}\right]\mathclose{}} \\
> &= {\mathbb{E}_{X}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{}} + {\mathbb{E}_{X, Y}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(Y \mid X\right)\mathclose{}}\right]\mathclose{}} \\
> &= {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}.
> \end{aligned}
> \tag{52}$$
>
> The first line is [Definition 10](#def-joint-entropy), and the last line is [Remark 8](#rem-entropy-expected-surprisal) and [Definition 12](#def-conditional-entropy).

> **NOTE:**
>
> *Remark 13* (The chain rule for entropy is the chain rule for surprisal on average). [Theorem 7](#thm-surprisal-chain-rule) holds for each pair of [values](https://morrison-lab.github.io/pds/random-variables.html#def-realization) $(x, y)$ with positive [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability). Each [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) in [Theorem 10](#thm-entropy-chain-rule) is the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) of the matching [surprisal](#def-surprisal), by [Definition 10](#def-joint-entropy), [Remark 8](#rem-entropy-expected-surprisal) and [Definition 12](#def-conditional-entropy):
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} &= {\mathbb{E}_{X, Y}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(X, Y\right)\mathclose{}}\right]\mathclose{}} \\
> {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} &= {\mathbb{E}_{X}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{}} \\
> {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} &= {\mathbb{E}_{X, Y}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(Y \mid X\right)\mathclose{}}\right]\mathclose{}}.
> \end{aligned}
> \tag{53}$$
>
> So the chain rule for entropy is the chain rule for surprisal, averaged over the pair $(X, Y)$. The [joint surprisal](#def-joint-surprisal) is the surprisal of the pair $(X, Y)$, so the [joint entropy](#def-joint-entropy) is also the entropy of that pair.

> **NOTE:**
>
> **Corollary 3 (Chain rule for entropy, other order)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$,
>
> $${\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}. \tag{54}$$

> **NOTE:**
>
> *Proof*. The pair $(Y, X)$ takes each value $(y, x)$ with the same [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) that $(X, Y)$ takes $(x, y)$, so
>
> $${\mathbb{H}\mathopen{}\left(Y, X\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}}. \tag{55}$$
>
> The [chain rule](#thm-entropy-chain-rule), applied with the roles of $X$ and $Y$ exchanged, gives
>
> $${\mathbb{H}\mathopen{}\left(Y, X\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}. \tag{56}$$
>
> Combining the two displays gives the claim.

> **NOTE:**
>
> **Corollary 4 (Conditional entropy as a difference)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy),
>
> $${\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}. \tag{57}$$

> **NOTE:**
>
> *Proof*. Subtract ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}$ from both sides of [Corollary 3](#cor-entropy-chain-rule-reversed):
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} \\
> &= {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}.
> \end{aligned}
> \tag{58}$$

> **NOTE:**
>
> **Example 13 (Chain rule for entropy with a noisy copy)**  
>
> Let $X$ be a fair coin toss, coded $0$ or $1$. Let $Y$ be a noisy copy of $X$: it equals $X$ with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $0.8$ and the other value with probability $0.2$. The [joint distribution](https://morrison-lab.github.io/pds/random-variables.html#def-joint-distribution) gives probability $0.4$ to $(0, 0)$ and $(1, 1)$, and $0.1$ to $(0, 1)$ and $(1, 0)$. The chunk computes each [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) from its definition, in [bits](#def-bit).
>
> Show code
>
> ``` downlit
> entropy <- function(p) -sum(p * log2(p))
> joint <- matrix(
>   data = c(0.4, 0.1, 0.1, 0.4),
>   nrow = 2,
>   dimnames = list(x = 0:1, y = 0:1)
> )
> p_y <- colSums(joint)
> cond_x_given_y <- sweep(x = joint, MARGIN = 2, STATS = p_y, FUN = "/")
> h_x_given_y_values <- apply(X = cond_x_given_y, MARGIN = 2, FUN = entropy)
> h_x_given_y <- sum(p_y * h_x_given_y_values)
> h_xy <- entropy(joint)
> h_y <- entropy(p_y)
> c(h_xy = h_xy, h_x_given_y = h_x_given_y, h_y = h_y)
> #>        h_xy h_x_given_y         h_y 
> #>   1.7219281   0.7219281   1.0000000
> ```
>
> The chunk computes ${\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}$ as the average of the [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy) given each value of $Y$, as in [Theorem 9](#thm-conditional-entropy-average) with $X$ and $Y$ exchanged. Here ${\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} = 1.722$ bits, ${\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} = 0.722$ bits and ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} = 1$ bits. So ${\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} = 1.722$ bits agrees with ${\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}}$ ([Corollary 3](#cor-entropy-chain-rule-reversed)), and ${\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} = 0.722$ bits agrees with ${\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}$ ([Corollary 4](#cor-conditional-entropy-difference)).

## 3 Mutual information

> **NOTE:**
>
> **Definition 13 (Mutual information)** The **mutual information** between [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy) is the sum of their [marginal](https://morrison-lab.github.io/pds/random-variables.html#def-marginal) entropies minus their [joint entropy](#def-joint-entropy):
>
> $${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} \stackrel{\text{def}}{=}{\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}}. \tag{59}$$

> **NOTE:**
>
> **Theorem 11 (Mutual information is symmetric)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy),
>
> $${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} = {\mathbb{I}\mathopen{}\left(Y ; X\right)\mathclose{}}. \tag{60}$$

> **NOTE:**
>
> *Proof*. The [joint entropy](#def-joint-entropy) of the pair $(X, Y)$ equals that of $(Y, X)$, because both are the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of the same two values, listed in either order. So [Definition 13](#def-mutual-information) gives
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} \\
> &= {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y, X\right)\mathclose{}} \\
> &= {\mathbb{I}\mathopen{}\left(Y ; X\right)\mathclose{}}.
> \end{aligned}
> \tag{61}$$

> **NOTE:**
>
> **Theorem 12 (Mutual information as a reduction in entropy)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy), the [mutual information](#def-mutual-information) is the reduction in the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of either variable from learning the other:
>
> $${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}. \tag{62}$$

> **NOTE:**
>
> *Proof*. Subtract ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$ from both sides of the [chain rule](#thm-entropy-chain-rule):
>
> $${\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}. \tag{63}$$
>
> Substituting into [Definition 13](#def-mutual-information) gives
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - \mathopen{}\left[{\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{} \\
> &= {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} \\
> &= {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}.
> \end{aligned}
> \tag{64}$$
>
> The [chain rule](#thm-entropy-chain-rule) also gives ${\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}$, so exchanging $X$ and $Y$ in the aligned display above gives ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} = {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}$.

> **NOTE:**
>
> **Theorem 13 (Mutual information from the conditional entropies)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy),
>
> $${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - \mathopen{}\left[{\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}\right]\mathclose{}. \tag{65}$$

> **NOTE:**
>
> *Proof*. By [Corollary 4](#cor-conditional-entropy-difference) and the [chain rule](#thm-entropy-chain-rule), the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of each variable is the [joint entropy](#def-joint-entropy) minus a [conditional entropy](#def-conditional-entropy):
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} &= {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} \\
> {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} &= {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}.
> \end{aligned}
> \tag{66}$$
>
> Substituting both into [Definition 13](#def-mutual-information) gives
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} \\
> &= \mathopen{}\left[{\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}\right]\mathclose{} + \mathopen{}\left[{\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}\right]\mathclose{} - {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} \\
> &= {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} - \mathopen{}\left[{\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}\right]\mathclose{}.
> \end{aligned}
> \tag{67}$$

> **NOTE:**
>
> **Theorem 14 (Decomposition of the sum of entropies)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy),
>
> $${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} + 2 \, {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}. \tag{68}$$

> **NOTE:**
>
> *Proof*. Rearranging [Theorem 13](#thm-mutual-information-joint-minus-conditionals) gives
>
> $${\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} = {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}. \tag{69}$$
>
> Rearranging [Definition 13](#def-mutual-information) gives
>
> $${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} = {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}}. \tag{70}$$
>
> Substituting the first display into the second gives
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}
> &= {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} + \mathopen{}\left[{\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}\right]\mathclose{} \\
> &= {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} + 2 \, {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}.
> \end{aligned}
> \tag{71}$$

> **NOTE:**
>
> **Theorem 15 (Twice the mutual information)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy),
>
> $$2 \, {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} = \mathopen{}\left[{\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}\right]\mathclose{} + \mathopen{}\left[{\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}\right]\mathclose{}. \tag{72}$$

> **NOTE:**
>
> *Proof*. By [Theorem 12](#thm-mutual-information-reduction),
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} &= {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} \\
> {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} &= {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}.
> \end{aligned}
> \tag{73}$$
>
> Adding the two displays gives
>
> $$\begin{aligned}
> \mathopen{}\left[{\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}\right]\mathclose{} + \mathopen{}\left[{\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}\right]\mathclose{}
> &= {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} + {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} \\
> &= 2 \, {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}.
> \end{aligned}
> \tag{74}$$

> **NOTE:**
>
> **Example 14 (Mutual information identities with a noisy copy)**  
>
> Take the fair coin $X$ and its noisy copy $Y$ from [Example 13](#exm-entropy-chain-rule-noisy-copy). The chunk computes the [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy) from the joint [probabilities](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) in [bits](#def-bit), then the [mutual information](#def-mutual-information) in four ways.
>
> Show code
>
> ``` downlit
> entropy <- function(p) -sum(p * log2(p))
> joint <- matrix(
>   data = c(0.4, 0.1, 0.1, 0.4),
>   nrow = 2
> )
> h_xy <- entropy(joint)
> h_x <- entropy(rowSums(joint))
> h_y <- entropy(colSums(joint))
> h_x_given_y <- h_xy - h_y
> h_y_given_x <- h_xy - h_x
> mi_definition <- h_x + h_y - h_xy
> mi_reduction <- h_y - h_y_given_x
> mi_conditionals <- h_xy - (h_x_given_y + h_y_given_x)
> mi_twice <- ((h_x - h_x_given_y) + (h_y - h_y_given_x)) / 2
> c(mi_definition, mi_reduction, mi_conditionals, mi_twice)
> #> [1] 0.2780719 0.2780719 0.2780719 0.2780719
> ```
>
> All four agree: ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} = 0.278$ bits ([Definition 13](#def-mutual-information), [Theorem 12](#thm-mutual-information-reduction), [Theorem 13](#thm-mutual-information-joint-minus-conditionals) and [Theorem 15](#thm-twice-mutual-information)). Also ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} = 2$ bits matches ${\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} + 2 \, {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} = 2$ bits ([Theorem 14](#thm-entropy-sum-decomposition)).

> **NOTE:**
>
> *Remark 14* (Entropies as areas). The identities above match a picture of two overlapping regions, with the area of one region standing for ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$ and the area of the other for ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}$. The overlap has area ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}$ ([Definition 13](#def-mutual-information)). The part of the first region outside the overlap has area ${\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}$, and the part of the second region outside the overlap has area ${\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}$. The two regions together have area ${\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}}$ ([Theorem 13](#thm-mutual-information-joint-minus-conditionals)). The picture is a mnemonic for two variables only.

> **NOTE:**
>
> **Example 15 (Entropies of a noisy copy as bars)** Take the fair coin $X$ and its noisy copy $Y$ from [Example 13](#exm-entropy-chain-rule-noisy-copy). [Figure 1](#fig-mutual-information-bars) draws each [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) as a bar whose length is its value in [bits](#def-bit), adapting the bar diagram of the same entropies in MacKay’s book ([MacKay 2003, fig. 8.1](#ref-mackay2003information)). The bar for ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$ starts at the left end of the bar for the [joint entropy](#def-joint-entropy) ${\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}}$, and the bar for ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}$ ends at its right end. The two bars overlap by the [mutual information](#def-mutual-information) ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}$, and the parts outside the overlap are the [conditional entropies](#def-conditional-entropy) ${\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}$ and ${\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}$.
>
> Show code
>
> ``` downlit
> entropy_bits <- function(p) -sum(p * log2(p))
> joint_copy <- matrix(data = c(0.4, 0.1, 0.1, 0.4), nrow = 2)
> h_xy_bars <- entropy_bits(joint_copy)
> h_x_bars <- entropy_bits(rowSums(joint_copy))
> h_y_bars <- entropy_bits(colSums(joint_copy))
> h_x_given_y_bars <- h_xy_bars - h_y_bars
> bars <- data.frame(
>   label = c(
>     "ℍ(X, Y)", "ℍ(X)", "ℍ(Y)",
>     "ℍ(X | Y)", "\U1D540(X ; Y)", "ℍ(Y | X)"
>   ),
>   left = c(0, 0, h_xy_bars - h_y_bars, 0, h_x_given_y_bars, h_x_bars),
>   right = c(
>     h_xy_bars, h_x_bars, h_xy_bars,
>     h_x_given_y_bars, h_x_bars, h_xy_bars
>   ),
>   row = c(4, 3, 2, 1, 1, 1)
> )
> old_par <- par(mar = c(4, 1, 1, 1), family = "DejaVu Sans")
> plot.new()
> plot.window(xlim = c(0, h_xy_bars), ylim = c(0.5, 4.5))
> rect(
>   xleft = bars$left,
>   ybottom = bars$row - 0.35,
>   xright = bars$right,
>   ytop = bars$row + 0.35,
>   col = "grey95",
>   border = "black"
> )
> text(
>   x = (bars$left + bars$right) / 2,
>   y = bars$row,
>   labels = bars$label
> )
> axis(side = 1)
> title(xlab = "bits")
> par(old_par)
> ```
>
> [![Four rows of horizontal bars on a common axis in bits. The top bar, the joint entropy of X and Y, runs from 0 to about 1.72. The second, the entropy of X, runs from 0 to 1. The third, the entropy of Y, runs from about 0.72 to 1.72. The bottom row splits the top bar into three pieces: the conditional entropy of X given Y from 0 to about 0.72, the mutual information from about 0.72 to 1, and the conditional entropy of Y given X from 1 to about 1.72.](entropy_files/figure-html/fig-mutual-information-bars-1.svg)](entropy_files/figure-html/fig-mutual-information-bars-1.svg "Figure 1: The entropies of a fair coin X and its noisy copy Y, in bits, as bars. The bottom row splits the joint entropy into the two conditional entropies and the mutual information. Adapted from the bar diagram of [@mackay2003information, Figure 8.1].")
>
> Figure 1: The entropies of a fair coin $X$ and its noisy copy $Y$, in bits, as bars. The bottom row splits the joint entropy into the two conditional entropies and the mutual information. Adapted from the bar diagram of ([MacKay 2003, fig. 8.1](#ref-mackay2003information)).
>
> In bits, the bars for ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$ and ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}$ each have length $1$, and the bar for ${\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}}$ has length $1.722$. Their overlap, ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} = 0.278$, matches [Example 14](#exm-mutual-information-identities-noisy-copy).

> **NOTE:**
>
> **Theorem 16 (Mutual information as a divergence)** Let $X$ and $Y$ be [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) with [joint probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-joint-pmf) $p(x, y)$ and [marginal](https://morrison-lab.github.io/pds/random-variables.html#def-marginal) [probability mass functions](https://morrison-lab.github.io/pds/random-variables.html#def-pmf) $p(x)$ and $p(y)$. If their [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy) are finite, then their [mutual information](#def-mutual-information) is the [Kullback–Leibler divergence](https://morrison-lab.github.io/pds/expectation.html#def-kl-divergence) of the product of the [marginals](https://morrison-lab.github.io/pds/random-variables.html#def-marginal) from the [joint distribution](https://morrison-lab.github.io/pds/random-variables.html#def-joint-distribution):
>
> $${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} = \sum_{x, y} p(x, y) \log \frac{p(x, y)}{p(x) \, p(y)}, \tag{75}$$
>
> where the sum runs over the pairs with $p(x, y) > 0$.

> **NOTE:**
>
> *Proof*. The [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy) are finite, so the [expectations](https://morrison-lab.github.io/pds/expectation.html#def-expectation) below are finite and can be split and regrouped. With [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1$, $p(X, Y) > 0$, $p(X) > 0$ and $p(Y) > 0$. By [Definition 13](#def-mutual-information) and the definitions of [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) and [joint entropy](#def-joint-entropy),
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X, Y\right)\mathclose{}} \\
> &= {\mathbb{E}\mathopen{}\left[-\log p(X)\right]\mathclose{}} + {\mathbb{E}\mathopen{}\left[-\log p(Y)\right]\mathclose{}} - {\mathbb{E}\mathopen{}\left[-\log p(X, Y)\right]\mathclose{}} \\
> &= {\mathbb{E}\mathopen{}\left[\log p(X, Y) - \log p(X) - \log p(Y)\right]\mathclose{}} \\
> &= {\mathbb{E}\mathopen{}\left[\log \frac{p(X, Y)}{p(X) \, p(Y)}\right]\mathclose{}} \\
> &= \sum_{x, y} p(x, y) \log \frac{p(x, y)}{p(x) \, p(y)}.
> \end{aligned}
> \tag{76}$$
>
> The last line is the [definition of expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) over the pairs with $p(x, y) > 0$. It is the divergence of $p(x) \, p(y)$ from $p(x, y)$ by the [discrete formula](https://morrison-lab.github.io/pds/expectation.html#thm-kl-divergence-discrete).

> **NOTE:**
>
> **Example 16 (Mutual information of a noisy copy)**  
>
> Let $X$ be a fair coin toss, coded $0$ or $1$. Let $Y$ equal $X$ with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $0.8$ and the other value with probability $0.2$. The [joint distribution](https://morrison-lab.github.io/pds/random-variables.html#def-joint-distribution) gives probability $0.4$ to $(0, 0)$ and $(1, 1)$ and $0.1$ to $(0, 1)$ and $(1, 0)$. The chunk computes the [mutual information](#def-mutual-information) in [bits](#def-bit) from the divergence formula in [Theorem 16](#thm-mutual-information-kl).
>
> Show code
>
> ``` downlit
> joint <- matrix(
>   data = c(0.4, 0.1, 0.1, 0.4),
>   nrow = 2,
>   dimnames = list(x = 0:1, y = 0:1)
> )
> p_x <- rowSums(joint)
> p_y <- colSums(joint)
> product <- outer(X = p_x, Y = p_y)
> terms <- joint * log2(joint / product)
> mutual_information <- sum(terms)
> mutual_information
> #> [1] 0.2780719
> ```
>
> So ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} = 0.278$ bits. This matches ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}$, which is $1$ [bit](#def-bit) minus the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of a coin with [probabilities](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $0.8$ and $0.2$. That is $1 - 0.722$ bits.

> **NOTE:**
>
> **Theorem 17 (The divergence is nonnegative)** Let $p$ and $q$ be [probability mass functions](https://morrison-lab.github.io/pds/random-variables.html#def-pmf) on the values $x_1, x_2, \ldots$, with $q(x) > 0$ wherever $p(x) > 0$, and suppose that
>
> $$\sum_x p(x) \, \bigl\lvert \log_2 \bigl( p(x) / q(x) \bigr) \bigr\rvert < \infty. \tag{77}$$
>
> Then the [Kullback–Leibler divergence](https://morrison-lab.github.io/pds/expectation.html#def-kl-divergence), with base-2 [logarithms](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm), satisfies
>
> $${{D_{\mathrm{KL}}}\mathopen{}\left(p \,\Vert\, q\right)\mathclose{}} \ge 0, \tag{78}$$
>
> with ${{D_{\mathrm{KL}}}\mathopen{}\left(p \,\Vert\, q\right)\mathclose{}} = 0$ exactly when $q = p$.

> **NOTE:**
>
> *Proof*. Every [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) here runs over the values $x$ with $p(x) > 0$. For every $t > 0$, [the logarithm lies below its tangent line](https://morrison-lab.github.io/mds/optimization-convexity.html#cor-log-below-tangent): $\ln t \le t - 1$, with equality exactly when $t = 1$. Apply this with $t = q(x) / p(x)$, and multiply by $p(x) > 0$, as in the proof of [Gibbs’ inequality](https://morrison-lab.github.io/pds/expectation.html#thm-kl-divergence-nonnegative) for [finitely many](https://morrison-lab.github.io/mcs/functions.html#def-finite-set) values:
>
> $$p(x) \ln \frac{q(x)}{p(x)} \le q(x) - p(x),
> \tag{79}$$
>
> with equality exactly when $q(x) = p(x)$. Both sides are summable over $x$. The left side does by the assumption in the statement, and the right side does because $\sum_x p(x) = 1$ and $\sum_x q(x) \le 1$. So the relation holds for the totals over $x$:
>
> $$\sum_x p(x) \ln \frac{q(x)}{p(x)}
> \le \sum_x q(x) - 1
> \le 0.
> \tag{80}$$
>
> The left side is $-\ln 2 \cdot {{D_{\mathrm{KL}}}\mathopen{}\left(p \,\Vert\, q\right)\mathclose{}}$, because the divergence uses base-2 [logarithms](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm), so ${{D_{\mathrm{KL}}}\mathopen{}\left(p \,\Vert\, q\right)\mathclose{}} \ge 0$.
>
> If ${{D_{\mathrm{KL}}}\mathopen{}\left(p \,\Vert\, q\right)\mathclose{}} = 0$, both relations hold with equality. The first forces $q(x) = p(x)$ at every $x$ with $p(x) > 0$. The second then gives $\sum_x q(x) = 1$, so $q$ has no mass where $p$ has none, and $q = p$. Conversely, $q = p$ gives $\log_2 (p(x)/q(x)) = 0$ for every $x$.

> **NOTE:**
>
> **Example 17 (Divergence of a biased coin from a fair coin)**  
>
> Let $p = (0.9, 0.1)$ be the [probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-pmf) of a biased coin, and let $q = (0.5, 0.5)$ be a fair coin. The code below computes the divergence both ways, in [bits](entropy.llms.md#def-bit).
>
> Show code
>
> ``` downlit
> p <- c(0.9, 0.1)
> q <- c(0.5, 0.5)
> c(
>   p_from_q = sum(p * log2(p / q)),
>   q_from_p = sum(q * log2(q / p)),
>   p_from_p = sum(p * log2(p / p))
> )
> #>  p_from_q  q_from_p  p_from_p 
> #> 0.5310044 0.7369656 0.0000000
> ```
>
> Both divergences between the two coins are positive, as [Theorem 17](#thm-kl-divergence-nonnegative) requires, and they differ, so swapping $p$ and $q$ changes the divergence. The divergence of $p$ from itself is $0$.

> **NOTE:**
>
> **Theorem 18 (Entropy is at most the logarithm of the number of values)** Let $X$ be a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) with exactly $k$ [values](https://morrison-lab.github.io/pds/random-variables.html#def-realization) of positive [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability), for a [positive integer](https://morrison-lab.github.io/mcs/number-systems.html#def-positive-integer) $k$. With base-2 [logarithms](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm), the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of $X$ is at most $\log_2 k$:
>
> $${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} \le \log_2 k, \tag{81}$$
>
> with equality exactly when $X$ is [uniform](https://morrison-lab.github.io/pds/random-variables.html#def-uniform) on those $k$ values.

> **NOTE:**
>
> *Proof*. Let $p$ be the [probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-pmf) of $X$, and let $q$ be the uniform probability mass function on the $k$ values $x$ with $p(x) > 0$, so $q(x) = 1/k$ at each of them. The [surprisal](#def-surprisal) measured by $q$ is then the same at every one of those values:
>
> $$\begin{aligned}
> {\mathbb{s}_{q}\mathopen{}\left(x\right)\mathclose{}}
> &= -\log_2 \tfrac{1}{k} \\
> &= \log_2 k.
> \end{aligned}
> \tag{82}$$
>
> The [Kullback–Leibler divergence](https://morrison-lab.github.io/pds/expectation.html#def-kl-divergence) of $q$ from $p$ is the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) of the surprisal measured by $q$ minus the surprisal measured by $p$:
>
> $$\begin{aligned}
> {{D_{\mathrm{KL}}}\mathopen{}\left(p \,\Vert\, q\right)\mathclose{}}
> &= {\mathbb{E}\mathopen{}\left[{\mathbb{s}_{q}\mathopen{}\left(X\right)\mathclose{}} - {\mathbb{s}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{}} \\
> &= {\mathbb{E}\mathopen{}\left[\log_2 k - {\mathbb{s}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{}} \\
> &= \log_2 k - {\mathbb{E}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(X\right)\mathclose{}}\right]\mathclose{}} \\
> &= \log_2 k - {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}.
> \end{aligned}
> \tag{83}$$
>
> The sum in [Theorem 17](#thm-kl-divergence-nonnegative) has [finitely many](https://morrison-lab.github.io/mcs/functions.html#def-finite-set) terms, so it is finite, and [Theorem 17](#thm-kl-divergence-nonnegative) then gives ${{D_{\mathrm{KL}}}\mathopen{}\left(p \,\Vert\, q\right)\mathclose{}} \ge 0$, with equality exactly when $q = p$. Hence $\log_2 k - {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} \ge 0$, with equality exactly when $p$ is uniform on its $k$ values.

> **NOTE:**
>
> **Example 18 (A fair coin and a loaded coin)**  
>
> A coin toss $X$ has $k = 2$ values, so [Theorem 18](#thm-entropy-at-most-log-values) gives ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} \le \log_2 2 = 1$ [bit](#def-bit).
>
> - A fair coin is [uniform](https://morrison-lab.github.io/pds/random-variables.html#def-uniform) on its two values, so by the equality case of [Theorem 18](#thm-entropy-at-most-log-values) its [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) equals $\log_2 2 = 1$ bit.
>
> - A coin that lands heads with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1/4$ has entropy below $1$ bit:
>
>   $$\begin{aligned}
>   {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}
>   &= -\tfrac{1}{4} \log_2 \tfrac{1}{4} - \tfrac{3}{4} \log_2 \tfrac{3}{4} \\
>   &\approx 0.500 + 0.311 \\
>   &\approx 0.811 \text{ bits}.
>   \end{aligned}
>   \tag{84}$$

> **NOTE:**
>
> **Theorem 19 (Mutual information is nonnegative)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy),
>
> $${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} \ge 0. \tag{85}$$
>
> Equality holds exactly when $X$ and $Y$ are [independent](https://morrison-lab.github.io/pds/independence.html#def-indpt).

> **NOTE:**
>
> *Proof*. Let $p(x, y)$ be the [joint mass function](https://morrison-lab.github.io/pds/random-variables.html#def-joint-pmf), with [marginals](https://morrison-lab.github.io/pds/random-variables.html#def-marginal) $p(x)$ and $p(y)$. By [Theorem 16](#thm-mutual-information-kl), ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}$ is the divergence of $p(x) \, p(y)$ from $p(x, y)$, and the [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) defining it is absolutely summable, as the proof of that result shows. The product $p(x) \, p(y)$ is nonzero wherever $p(x, y)$ is nonzero, because each of $p(x)$ and $p(y)$ is at least $p(x, y)$ there. By [Theorem 17](#thm-kl-divergence-nonnegative), the divergence is nonnegative, with equality exactly when $p(x) \, p(y)$ and $p(x, y)$ agree. The [logarithm](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) satisfies $\log_b t = \ln t / \ln b$, so the divergence with $\log_b$ is the divergence with $\log_2$ times $\ln 2 / \ln b$, which has the same sign and the same zero. Hence ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} \ge 0$, and ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} = 0$ exactly when $p(x, y) = p(x) \, p(y)$ for every pair, which is independence.

> **NOTE:**
>
> **Example 19 (Mutual information of dependent and independent coins)**  
>
> For the noisy copy in [Example 16](#exm-mutual-information-noisy-copy), the [mutual information](#def-mutual-information) is positive, because $Y$ depends on $X$. For two [independent](https://morrison-lab.github.io/pds/independence.html#def-indpt) fair coins, every joint [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) is $0.25$. The chunk computes the mutual information of both pairs.
>
> Show code
>
> ``` downlit
> joint_dependent <- matrix(data = c(0.4, 0.1, 0.1, 0.4), nrow = 2)
> ratio_dependent <- joint_dependent / outer(
>   X = rowSums(joint_dependent),
>   Y = colSums(joint_dependent)
> )
> mi_dependent <- sum(joint_dependent * log2(ratio_dependent))
> joint_independent <- matrix(data = 0.25, nrow = 2, ncol = 2)
> product_independent <- outer(
>   X = rowSums(joint_independent),
>   Y = colSums(joint_independent)
> )
> ratio_independent <- joint_independent / product_independent
> terms_independent <- joint_independent * log2(ratio_independent)
> mi_independent <- sum(terms_independent)
> c(mi_dependent = mi_dependent, mi_independent = mi_independent)
> #>   mi_dependent mi_independent 
> #>      0.2780719      0.0000000
> ```
>
> So the mutual information of the independent coins is $0$ [bits](#def-bit), and that of the dependent pair is $0.278$ bits ([Theorem 19](#thm-mutual-information-nonnegative)).

> **NOTE:**
>
> **Corollary 5 (Conditioning reduces entropy)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy),
>
> $${\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} \le {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}. \tag{86}$$
>
> Equality holds exactly when $X$ and $Y$ are [independent](https://morrison-lab.github.io/pds/independence.html#def-indpt).

> **NOTE:**
>
> *Proof*. By [Theorem 12](#thm-mutual-information-reduction),
>
> $${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} = {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}. \tag{87}$$
>
> By [Theorem 19](#thm-mutual-information-nonnegative), the right side is nonnegative, and it is $0$ exactly when $X$ and $Y$ are [independent](https://morrison-lab.github.io/pds/independence.html#def-indpt).

> **NOTE:**
>
> **Example 20 (Learning a noisy copy lowers the entropy)**  
>
> For the coin $X$ and noisy copy $Y$ in [Example 16](#exm-mutual-information-noisy-copy), the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of $Y$ is $1$ [bit](#def-bit). Given $X$, the variable $Y$ is a coin with [probabilities](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $0.8$ and $0.2$. The chunk computes the [conditional entropy](#def-conditional-entropy) from that coin.
>
> Show code
>
> ``` downlit
> h_y <- 1
> h_y_given_x <- -0.8 * log2(0.8) - 0.2 * log2(0.2)
> c(h_y = h_y, h_y_given_x = h_y_given_x)
> #>         h_y h_y_given_x 
> #>   1.0000000   0.7219281
> ```
>
> Here ${\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}} = 0.722$ [bits](#def-bit), which is below ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} = 1$ bit ([Corollary 5](#cor-conditioning-reduces-entropy)).

> **NOTE:**
>
> *Remark 15* (Mutual information as a divergence). Cover and Thomas ([2006, sec. 2.3](#ref-cover2006elements)) define [mutual information](#def-mutual-information) as the [Kullback–Leibler divergence](https://morrison-lab.github.io/pds/expectation.html#def-kl-divergence) of the product of the [marginals](https://morrison-lab.github.io/pds/random-variables.html#def-marginal) of $(X, Y)$ from their [joint distribution](https://morrison-lab.github.io/pds/random-variables.html#def-joint-distribution). [Theorem 16](#thm-mutual-information-kl) proves that this divergence equals ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}$ ([Cover and Thomas 2006, sec. 2.4](#ref-cover2006elements)), and [Theorem 19](#thm-mutual-information-nonnegative) proves that ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} \ge 0$ ([Cover and Thomas 2006, sec. 2.6](#ref-cover2006elements)). Learning $X$ never raises the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of $Y$ on average ([Corollary 5](#cor-conditioning-reduces-entropy)).

> **NOTE:**
>
> **Theorem 20 (Mutual information of a variable with itself)** For a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ with finite [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy),
>
> $${\mathbb{I}\mathopen{}\left(X ; X\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}. \tag{88}$$

> **NOTE:**
>
> *Proof*. Given $X=x$, the variable $X$ equals $x$ with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1$, so $p(x \mid x) = 1$. Hence $-\log p(X \mid x) = -\log 1 = 0$ given $X=x$, and the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) of this constant is $0$:
>
> $${\mathbb{H}\mathopen{}\left(X \mid X=x\right)\mathclose{}} = 0. \tag{89}$$
>
> By [Theorem 9](#thm-conditional-entropy-average),
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X \mid X\right)\mathclose{}}
> &= \sum_{x} p(x) \, {\mathbb{H}\mathopen{}\left(X \mid X=x\right)\mathclose{}} \\
> &= 0.
> \end{aligned}
> \tag{90}$$
>
> By [Theorem 12](#thm-mutual-information-reduction) with $Y = X$,
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(X ; X\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X \mid X\right)\mathclose{}} \\
> &= {\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}.
> \end{aligned}
> \tag{91}$$

> **NOTE:**
>
> **Example 21 (A fair coin is fully informative about itself)**  
>
> Let $X$ be a fair coin toss. Its [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) is $1$ [bit](#def-bit). Given $X$ itself, there is no uncertainty left, so ${\mathbb{H}\mathopen{}\left(X \mid X\right)\mathclose{}} = 0$. Hence ${\mathbb{I}\mathopen{}\left(X ; X\right)\mathclose{}} = 1 - 0 = 1$ bit ([Theorem 20](#thm-mutual-information-self)), the same as ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$.

> **NOTE:**
>
> **Definition 14 (Information gain)** A decision tree splits the points at a node into branches. The **information gain** of the split is the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of the labels at the node, minus the entropy of the labels in each branch, weighted by the share of the node’s points that branch holds ([Quinlan 1986](#ref-quinlan1986induction)).

> **NOTE:**
>
> *Remark 16* (Information gain is mutual information). Draw one point from the node of [Definition 14](#def-information-gain), and let $Y$ be its class and $X$ the branch it falls into. Then the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) at the node is ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}$, the weighted entropy left in the branches is ${\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}$, and the [information gain](#def-information-gain) is the [mutual information](#def-mutual-information) ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}$.

> **NOTE:**
>
> **Exercise 1 (Choosing between two splits)** A node holds $20$ points, $10$ red and $10$ green. Two candidate splits each send the points into two branches:
>
> | split | branch | red | green |
> |-------|--------|-----|-------|
> | A     | yes    | $4$ | $0$   |
> |       | no     | $6$ | $10$  |
> | B     | yes    | $5$ | $10$  |
> |       | no     | $5$ | $0$   |
>
> Draw one point from the node, each equally likely, let $Y$ be its color, and let $X$ be the branch it falls into ([Remark 16](#rem-information-gain)). The [information gain](#def-information-gain) of each split is then ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}$. Use base-2 [logarithms](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm) throughout.
>
> 1.  Compute ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}$.
>
> 2.  For each split, compute ${\mathbb{H}\mathopen{}\left(Y \mid X = x\right)\mathclose{}}$ for both branches, and then ${\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}$.
>
> 3.  Compute the information gain ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}$ for each split. Which split has the larger gain?

> **NOTE:**
>
> *Solution 1*.
>
> 1.  Half the points are red, so
>
>     $$\begin{aligned}
>     {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}
>     &= -\tfrac{1}{2} \log_2 \tfrac{1}{2} - \tfrac{1}{2} \log_2 \tfrac{1}{2} \\
>     &= 1 \text{ bit}.
>     \end{aligned}
>     \tag{92}$$
>
> 2.  A branch holding one color only has [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) $0$. For split A, the “no” branch holds $6$ red and $10$ green points of $16$:
>
>     $$\begin{aligned}
>     {\mathbb{H}\mathopen{}\left(Y \mid X = \text{no}\right)\mathclose{}}
>     &= -\tfrac{6}{16} \log_2 \tfrac{6}{16} - \tfrac{10}{16} \log_2 \tfrac{10}{16} \\
>     &\approx 0.531 + 0.424 \\
>     &\approx 0.954 \text{ bits}.
>     \end{aligned}
>     \tag{93}$$
>
>     The “yes” branch holds $4$ of the $20$ points and the “no” branch $16$, so
>
>     $$\begin{aligned}
>     {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}
>     &= \tfrac{4}{20} \cdot 0 + \tfrac{16}{20} \cdot 0.954 \\
>     &\approx 0.764 \text{ bits}.
>     \end{aligned}
>     \tag{94}$$
>
>     For split B, the “yes” branch holds $5$ red and $10$ green points of $15$:
>
>     $$\begin{aligned}
>     {\mathbb{H}\mathopen{}\left(Y \mid X = \text{yes}\right)\mathclose{}}
>     &= -\tfrac{1}{3} \log_2 \tfrac{1}{3} - \tfrac{2}{3} \log_2 \tfrac{2}{3} \\
>     &\approx 0.528 + 0.390 \\
>     &\approx 0.918 \text{ bits}.
>     \end{aligned}
>     \tag{95}$$
>
>     The “yes” branch holds $15$ of the $20$ points and the “no” branch $5$, so
>
>     $$\begin{aligned}
>     {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}
>     &= \tfrac{15}{20} \cdot 0.918 + \tfrac{5}{20} \cdot 0 \\
>     &\approx 0.689 \text{ bits}.
>     \end{aligned}
>     \tag{96}$$
>
> 3.  By [Theorem 12](#thm-mutual-information-reduction), the gain is ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X\right)\mathclose{}}$:
>
>     - split A: $1 - 0.764 = 0.236$ [bits](entropy.llms.md#def-bit)
>     - split B: $1 - 0.689 = 0.311$ bits
>
>     Split B has the larger gain. Both splits isolate a branch of one color, so the gain depends on the other, mixed branch. B’s mixed branch, $5$ red against $10$ green, is more lopsided than A’s $6$ against $10$, so it has less entropy, and it also holds fewer of the points, $15$ against $16$, so its entropy counts for less.

## 4 Questions and answers

> **NOTE:**
>
> **Definition 15 (Question)** Let $X$ be a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv), and let $\mathcal{X}$ be the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of its [values](https://morrison-lab.github.io/pds/random-variables.html#def-realization) with positive [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability). A **question** about $X$ is a [collection](https://morrison-lab.github.io/mcs/sets.html#def-collection) of nonempty, [disjoint](https://morrison-lab.github.io/pds/probability-basics.html#def-mutually-exclusive) [subsets](https://morrison-lab.github.io/mcs/sets.html#def-subset) of $\mathcal{X}$ whose [union](https://morrison-lab.github.io/mcs/sets.html#def-union) is $\mathcal{X}$.

> **NOTE:**
>
> **Definition 16 (Possible answer)** A **possible answer** to a [question](#def-question) about $X$ is one of the [subsets](https://morrison-lab.github.io/mcs/sets.html#def-subset) of $\mathcal{X}$, as in [Definition 15](#def-question), that make up the question.

> **NOTE:**
>
> *Remark 17* (A question partitions the sample space). The [events](https://morrison-lab.github.io/pds/probability-basics.html#def-event) $\{X \in C\}$, one for each [possible answer](#def-possible-answer) $C$ to a [question](#def-question) about $X$, are [disjoint](https://morrison-lab.github.io/pds/probability-basics.html#def-mutually-exclusive), and together they hold every [outcome](https://morrison-lab.github.io/pds/probability-basics.html#def-experiment-outcome) at which $X$ takes a value in $\mathcal{X}$, an event of [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1$. So, apart from an event of probability $0$, they form a [partition of the sample space](https://morrison-lab.github.io/pds/probability-basics.html#def-partition).

> **NOTE:**
>
> **Definition 17 (Answer)** For a [question](#def-question) about $X$, write $a(x)$ for the [possible answer](#def-possible-answer) that holds the value $x$. The **answer** to the question is the [random variable](https://morrison-lab.github.io/pds/random-variables.html#def-random-variable)
>
> $$A \stackrel{\text{def}}{=}a(X). \tag{97}$$

> **NOTE:**
>
> **Definition 18 (Polar question, yes-no question)** A **polar question**, or **yes-no question**, about $X$ is a [question](#def-question) with exactly two [possible answers](#def-possible-answer): the values of $X$ for which some statement holds, labeled “yes”, and the values for which it fails, labeled “no”.

> **NOTE:**
>
> **Example 22 (Is the number at least 32?)**  
>
> Let $X$ be [uniform](https://morrison-lab.github.io/pds/random-variables.html#def-uniform) on the [integers](https://morrison-lab.github.io/mcs/number-systems.html#def-integers) $0, 1, \ldots, 63$, so that $\mathcal{X}= \{0, 1, \ldots, 63\}$. The question “Is $X \ge 32$?” has two [possible answers](#def-possible-answer):
>
> - “yes”, the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) $\{32, 33, \ldots, 63\}$;
> - “no”, the set $\{0, 1, \ldots, 31\}$.
>
> These two sets are nonempty and [disjoint](https://morrison-lab.github.io/pds/probability-basics.html#def-mutually-exclusive), and their [union](https://morrison-lab.github.io/mcs/sets.html#def-union) is $\mathcal{X}$, so they form a [question](#def-question), and a [polar question](#def-polar-question). If $X = 35$, the [answer](#def-answer) is $a(35) = \{32, 33, \ldots, 63\}$, that is, “yes”.

> **NOTE:**
>
> **Example 23 (Overlapping sets do not form a question)**  
>
> Let $X$ be as in [Example 22](#exm-question). The two [sets](https://morrison-lab.github.io/mcs/sets.html#def-set) $\{0, 1, \ldots, 40\}$ and $\{32, 33, \ldots, 63\}$ cover $\mathcal{X}$, but both hold the values $32, 33, \ldots, 40$. They are not [disjoint](https://morrison-lab.github.io/pds/probability-basics.html#def-mutually-exclusive), so they do not form a [question](#def-question), and neither set is a [possible answer](#def-possible-answer) of a question made from these two sets. When $X = 35$, both sets hold the value of $X$, so no single set is its answer.

> **NOTE:**
>
> **Example 24 (A question with four possible answers is not polar)**  
>
> Let $X$ be as in [Example 22](#exm-question). The question “What is the remainder of $X$ divided by $4$?” has four [possible answers](#def-possible-answer), one for each remainder $r \in \{0, 1, 2, 3\}$: the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of values $x \in \mathcal{X}$ whose remainder is $r$. These four sets form a [question](#def-question), but not a [polar question](#def-polar-question), which has exactly two possible answers.

> **NOTE:**
>
> *Remark 18* (Questions as sets of replies in semantics). Hamblin ([1973](#ref-hamblin1973questions)) took a question in natural language to denote the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of propositions that count as its replies, so that a question “sets up a choice-situation between a set of propositions”. Hamblin’s account does not require those propositions to exclude one another. Groenendijk and Stokhof ([1984](#ref-groenendijk1984studies)) took a question’s replies to be [mutually exclusive](https://morrison-lab.github.io/pds/probability-basics.html#def-mutually-exclusive) and to cover every possibility, so that a question [partitions](https://morrison-lab.github.io/pds/probability-basics.html#def-partition) the possibilities. [Definition 15](#def-question) follows Groenendijk and Stokhof: the [possible answers](#def-possible-answer) to a [question](#def-question) partition $\mathcal{X}$.

> **NOTE:**
>
> *Remark 19* (Kinds of questions in grammar). Huddleston ([1994](#ref-huddleston1994contrast)) sorts questions into three kinds, by how each kind defines the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of its replies:
>
> - A [polar question](#def-polar-question), such as “Is it raining?”, has the two replies yes and no.
> - An *alternative question*, such as “Is it red or green?”, has one reply for each alternative it lists.
> - A *variable question*, such as “Who called?”, has one reply for each value of a variable, here the person who called. In English a variable question usually contains an interrogative word, such as *who*, *what*, *which*, *where*, *when*, *why*, or *how*, so it is often called a *wh-question*.
>
> Each kind is a [question](#def-question) with a different number of [possible answers](#def-possible-answer): two for a polar question, one per listed alternative for an alternative question, and one per value of the variable for a variable question, which can be many. Huddleston ([1994](#ref-huddleston1994contrast)) also separates these kinds of question from the *interrogative* clause, a grammatical form. The two need not match: a declarative clause said with rising intonation, such as “You’re leaving?”, asks a polar question.

> **NOTE:**
>
> **Theorem 21 (The information in an answer is its entropy)** Let $X$ be a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv), and let $A$ be the [answer](#def-answer) to a [question](#def-question) about $X$. If $X$ and $A$ have finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy), then the [mutual information](#def-mutual-information) between $X$ and the answer is the entropy of the answer:
>
> $${\mathbb{I}\mathopen{}\left(X ; A\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(A\right)\mathclose{}}. \tag{98}$$

> **NOTE:**
>
> *Proof*. Given $X=x$, the answer $A = a(X)$ equals $a(x)$ with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1$, so $\mathbb{P}(A = a(x) \mid X = x) = 1$. Hence the [conditional surprisal](#def-conditional-surprisal) of the answer $a(x)$ given $x$ is $-\log 1 = 0$, and its [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) given $X=x$ is $0$:
>
> $${\mathbb{H}\mathopen{}\left(A \mid X=x\right)\mathclose{}} = 0. \tag{99}$$
>
> By [Theorem 9](#thm-conditional-entropy-average),
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(A \mid X\right)\mathclose{}}
> &= \sum_{x} p(x) \, {\mathbb{H}\mathopen{}\left(A \mid X=x\right)\mathclose{}} \\
> &= 0,
> \end{aligned}
> \tag{100}$$
>
> where $p(x) \stackrel{\text{def}}{=}\mathbb{P}(X=x)$. By [Theorem 12](#thm-mutual-information-reduction) with $Y = A$,
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(X ; A\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(A\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(A \mid X\right)\mathclose{}} \\
> &= {\mathbb{H}\mathopen{}\left(A\right)\mathclose{}}.
> \end{aligned}
> \tag{101}$$

> **NOTE:**
>
> **Example 25 (Two polar questions about the same number)**  
>
> Let $X$ be as in [Example 22](#exm-question), let $A$ be the [answer](#def-answer) to each of the two questions below in turn, and use base-2 [logarithms](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm).
>
> - **“Is** $X \ge 32$?” Each [possible answer](#def-possible-answer) has [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $32/64 = 1/2$, so its [surprisal](#def-surprisal) is $1$ [bit](#def-bit), and the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of the answer, its [expected](https://morrison-lab.github.io/pds/expectation.html#def-expectation) surprisal, is $1$ bit. By [Theorem 21](#thm-answer-information), the answer carries ${\mathbb{I}\mathopen{}\left(X ; A\right)\mathclose{}} = 1$ bit about $X$.
>
> - **“Is** $X = 0$?” The possible answer “yes” has probability $1/64$ and the possible answer “no” has probability $63/64$, so the entropy of the answer is
>
>   $$\begin{aligned}
>   {\mathbb{H}\mathopen{}\left(A\right)\mathclose{}}
>   &= -\tfrac{1}{64} \log_2 \tfrac{1}{64} - \tfrac{63}{64} \log_2 \tfrac{63}{64} \\
>   &\approx 0.094 + 0.022 \\
>   &\approx 0.116 \text{ bits}.
>   \end{aligned}
>   \tag{102}$$
>
>   By [Theorem 21](#thm-answer-information), the answer carries about $0.116$ bits about $X$.
>
> The reply “yes” to “Is $X = 0$?” is worth $6$ bits, but it is rare, so on average asking “Is $X = 0$?” gains far less than the $1$ bit from “Is $X \ge 32$?”.

> **NOTE:**
>
> **Corollary 6 (An answer carries at most the logarithm of the number of possible answers)** Let $A$ be the [answer](#def-answer) to a [question](#def-question) with [finitely many](https://morrison-lab.github.io/mcs/functions.html#def-finite-set) [possible answers](#def-possible-answer), $k$ of them, about a [discrete random variable](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ with finite [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy). With base-2 [logarithms](https://morrison-lab.github.io/mds/algebra-exponentials.html#def-logarithm), the [mutual information](#def-mutual-information) between $X$ and the answer is at most $\log_2 k$ [bits](#def-bit):
>
> $${\mathbb{I}\mathopen{}\left(X ; A\right)\mathclose{}} \le \log_2 k, \tag{103}$$
>
> with equality exactly when the $k$ possible answers are equally likely. For a [polar question](#def-polar-question), $k = 2$, so the answer carries at most $1$ bit about $X$.

> **NOTE:**
>
> *Proof*. Each [possible answer](#def-possible-answer) is a nonempty [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of values of $X$ with positive [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability), so the answer $A$ has exactly $k$ values with positive probability, and its [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) is finite. By [Theorem 21](#thm-answer-information) and then [Theorem 18](#thm-entropy-at-most-log-values),
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(X ; A\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(A\right)\mathclose{}} \\
> &\le \log_2 k,
> \end{aligned}
> \tag{104}$$
>
> with equality exactly when $A$ is [uniform](https://morrison-lab.github.io/pds/random-variables.html#def-uniform) on its $k$ values. A [polar question](#def-polar-question) has $k = 2$ possible answers, and $\log_2 2 = 1$.

> **NOTE:**
>
> **Example 26 (The game of sixty-three)**  
>
> In the game of twenty questions, one player thinks of an object, and the other identifies it by asking [polar questions](#def-polar-question). MacKay ([2003, 70](#ref-mackay2003information)) simplifies the game to “sixty-three”: find an [integer](https://morrison-lab.github.io/mcs/number-systems.html#def-integers) $X$ between $0$ and $63$, each equally likely, using polar questions. Six questions suffice:
>
> 1.  Is $X \ge 32$?
> 2.  Is the remainder of $X$ divided by $32$ at least $16$?
> 3.  Is the remainder of $X$ divided by $16$ at least $8$?
> 4.  Is the remainder of $X$ divided by $8$ at least $4$?
> 5.  Is the remainder of $X$ divided by $4$ at least $2$?
> 6.  Is $X$ odd?
>
> Reading “yes” as $1$ and “no” as $0$, the six [answers](#def-answer) spell the binary expansion of $X$: $X = 35$ gives $100011$. Given the answers so far, each next question splits the values still possible into two equal halves, so each answer has [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1/2$ and carries $1$ [bit](#def-bit), the most that [Corollary 6](#cor-question-information-bound) allows for a polar question. The six answers carry $6$ bits in all, which is the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}} = \log_2 64 = 6$ bits. No strategy can be sure to finish in fewer than six polar questions: five polar questions have at most $2^5 = 32$ combinations of answers, too few to tell $64$ values apart.
>
> The single [variable question](#rem-question-types) “What is $X$?” has $64$ equally likely [possible answers](#def-possible-answer), so by [Corollary 6](#cor-question-information-bound) its answer carries all $\log_2 64 = 6$ bits at once.

## 5 Chain rules

> **NOTE:**
>
> **Theorem 22 (Chain rule for surprisal, many variables)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X_1, \ldots, X_n$ and [values](https://morrison-lab.github.io/pds/random-variables.html#def-realization) $x_1, \ldots, x_n$ with $\mathbb{P}(X_1=x_1, \ldots, X_n=x_n) > 0$,
>
> $${\mathbb{s}\mathopen{}\left(x_1, \ldots, x_n\right)\mathclose{}} = \sum_{i=1}^{n} {\mathbb{s}\mathopen{}\left(x_i \mid x_1, \ldots, x_{i-1}\right)\mathclose{}}, \tag{105}$$
>
> where the term for $i = 1$ is ${\mathbb{s}\mathopen{}\left(x_1\right)\mathclose{}}$.

> **NOTE:**
>
> *Proof*. The proof is by [induction](https://morrison-lab.github.io/mcs/induction.html#def-proof-by-induction) on $n$. The claim for $n = 1$ is ${\mathbb{s}\mathopen{}\left(x_1\right)\mathclose{}} = {\mathbb{s}\mathopen{}\left(x_1\right)\mathclose{}}$.
>
> Let $n \ge 2$, and suppose the claim holds for $n - 1$ variables. Treat $(X_1, \ldots, X_{n-1})$ as a single variable, with value $(x_1, \ldots, x_{n-1})$. That value has positive [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability), since $\mathbb{P}(X_1=x_1, \ldots, X_{n-1}=x_{n-1}) \ge \mathbb{P}(X_1=x_1, \ldots, X_n=x_n) > 0$. The chain rule for two variables ([Theorem 7](#thm-surprisal-chain-rule)) gives
>
> $${\mathbb{s}\mathopen{}\left(x_1, \ldots, x_n\right)\mathclose{}} = {\mathbb{s}\mathopen{}\left(x_1, \ldots, x_{n-1}\right)\mathclose{}} + {\mathbb{s}\mathopen{}\left(x_n \mid x_1, \ldots, x_{n-1}\right)\mathclose{}}. \tag{106}$$
>
> The induction hypothesis expands the first summand on the right:
>
> $$\begin{aligned}
> {\mathbb{s}\mathopen{}\left(x_1, \ldots, x_n\right)\mathclose{}}
> &= \sum_{i=1}^{n-1} {\mathbb{s}\mathopen{}\left(x_i \mid x_1, \ldots, x_{i-1}\right)\mathclose{}} + {\mathbb{s}\mathopen{}\left(x_n \mid x_1, \ldots, x_{n-1}\right)\mathclose{}} \\
> &= \sum_{i=1}^{n} {\mathbb{s}\mathopen{}\left(x_i \mid x_1, \ldots, x_{i-1}\right)\mathclose{}}.
> \end{aligned}
> \tag{107}$$

> **NOTE:**
>
> **Example 27 (Chain rule for surprisal along a chain of noisy copies)**  
>
> Let $X_1$ be a fair coin toss, coded $0$ or $1$. Let $X_2$ be a noisy copy of $X_1$ that flips it with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $0.2$, and let $X_3$ be a noisy copy of $X_2$ that flips it with probability $0.2$, independently of $X_1$ given $X_2$. The chunk computes the [surprisals](#def-surprisal) of the values $(x_1, x_2, x_3) = (0, 0, 1)$, in [bits](#def-bit), and compares the [joint surprisal](#def-joint-surprisal) with the sum in [Theorem 22](#thm-surprisal-chain-rule-n).
>
> Show code
>
> ``` downlit
> s_x1 <- -log2(0.5)
> s_x2_given_x1 <- -log2(0.8)
> s_x3_given_x12 <- -log2(0.2)
> s_joint <- -log2(0.5 * 0.8 * 0.2)
> c(sum = s_x1 + s_x2_given_x1 + s_x3_given_x12, joint = s_joint)
> #>      sum    joint 
> #> 3.643856 3.643856
> ```
>
> The first term of the sum is ${\mathbb{s}\mathopen{}\left(0\right)\mathclose{}} = 1$ [bit](#def-bit). The second is the [conditional surprisal](#def-conditional-surprisal) of $x_2 = 0$ given $x_1 = 0$, a copy that keeps its value, so ${\mathbb{s}\mathopen{}\left(0 \mid 0\right)\mathclose{}} = 0.322$ bits. The third is the conditional surprisal of $x_3 = 1$ given $(x_1, x_2) = (0, 0)$, a copy that flips, so ${\mathbb{s}\mathopen{}\left(1 \mid 0, 0\right)\mathclose{}} = 2.322$ bits. The sum is $3.644$ bits, which equals ${\mathbb{s}\mathopen{}\left(0, 0, 1\right)\mathclose{}} = 3.644$ bits. The rare flip from $X_2$ to $X_3$ carries most of the surprisal.

> **NOTE:**
>
> **Theorem 23 (Chain rule for entropy, many variables)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X_1, \ldots, X_n$ with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy),
>
> $${\mathbb{H}\mathopen{}\left(X_1, \ldots, X_n\right)\mathclose{}} = \sum_{i=1}^{n} {\mathbb{H}\mathopen{}\left(X_i \mid X_1, \ldots, X_{i-1}\right)\mathclose{}}, \tag{108}$$
>
> where the term for $i = 1$ is ${\mathbb{H}\mathopen{}\left(X_1\right)\mathclose{}}$.

> **NOTE:**
>
> *Proof*. With [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1$, the tuple $(X_1, \ldots, X_n)$ takes a value $(x_1, \ldots, x_n)$ with $\mathbb{P}(X_1=x_1, \ldots, X_n=x_n) > 0$, so [Theorem 22](#thm-surprisal-chain-rule-n) applies at $(x_1, \ldots, x_n) = (X_1, \ldots, X_n)$:
>
> $${\mathbb{s}\mathopen{}\left(X_1, \ldots, X_n\right)\mathclose{}} = \sum_{i=1}^{n} {\mathbb{s}\mathopen{}\left(X_i \mid X_1, \ldots, X_{i-1}\right)\mathclose{}}. \tag{109}$$
>
> Every term on the right is nonnegative ([Corollary 1](#cor-surprisal-discrete-nonnegative)), so the [expectation](https://morrison-lab.github.io/pds/expectation.html#def-expectation) of the sum is the sum of the expectation of each term:
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X_1, \ldots, X_n\right)\mathclose{}}
> &= {\mathbb{E}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(X_1, \ldots, X_n\right)\mathclose{}}\right]\mathclose{}} \\
> &= \sum_{i=1}^{n} {\mathbb{E}\mathopen{}\left[{\mathbb{s}\mathopen{}\left(X_i \mid X_1, \ldots, X_{i-1}\right)\mathclose{}}\right]\mathclose{}} \\
> &= \sum_{i=1}^{n} {\mathbb{H}\mathopen{}\left(X_i \mid X_1, \ldots, X_{i-1}\right)\mathclose{}}.
> \end{aligned}
> \tag{110}$$
>
> The first line is [Definition 10](#def-joint-entropy), with $(X_1, \ldots, X_{n-1})$ as its first variable and $X_n$ as its second. The last line is [Definition 12](#def-conditional-entropy), with $(X_1, \ldots, X_{i-1})$ as its first variable and $X_i$ as its second, and [Remark 8](#rem-entropy-expected-surprisal) for the term $i = 1$.

> **NOTE:**
>
> **Example 28 (Chain rule for entropy along a chain of noisy copies)**  
>
> Let $X_1$ be a fair coin toss, coded $0$ or $1$. Let $X_2$ be a noisy copy of $X_1$ that flips it with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $0.2$, and let $X_3$ be a noisy copy of $X_2$ that flips it with probability $0.2$, independently of $X_1$ given $X_2$. The chunk builds the [joint probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-joint-pmf) of $(X_1, X_2, X_3)$ and compares their [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy), in [bits](#def-bit), with the sum in [Theorem 23](#thm-entropy-chain-rule-n).
>
> Show code
>
> ``` downlit
> flip <- 0.2
> channel <- matrix(
>   data = c(1 - flip, flip, flip, 1 - flip),
>   nrow = 2,
>   byrow = TRUE
> )
> joint <- array(data = 0, dim = c(2, 2, 2))
> for (x1 in 1:2) {
>   for (x2 in 1:2) {
>     for (x3 in 1:2) {
>       joint[x1, x2, x3] <- 0.5 * channel[x1, x2] * channel[x2, x3]
>     }
>   }
> }
> h_joint <- -sum(joint * log2(joint))
> h_coin <- -flip * log2(flip) - (1 - flip) * log2(1 - flip)
> h_sum <- 1 + h_coin + h_coin
> c(h_joint = h_joint, h_sum = h_sum)
> #>  h_joint    h_sum 
> #> 2.443856 2.443856
> ```
>
> The first term of the sum is ${\mathbb{H}\mathopen{}\left(X_1\right)\mathclose{}} = 1$ [bit](#def-bit). Given $X_1$, the variable $X_2$ is a coin with flip probability $0.2$, and given $(X_1, X_2)$ the variable $X_3$ is the same kind of coin, so each of the other two terms is $0.722$ bits. The sum is $2.444$ bits, which equals ${\mathbb{H}\mathopen{}\left(X_1, X_2, X_3\right)\mathclose{}} = 2.444$ bits.

> **NOTE:**
>
> **Definition 19 (Conditional mutual information)** The **conditional mutual information** of [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$ and $Y$ given a third one, $Z$, with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy), is the reduction in the [conditional entropy](#def-conditional-entropy) of $Y$ given $Z$ from also learning $X$:
>
> $${\mathbb{I}\mathopen{}\left(X ; Y \mid Z\right)\mathclose{}} \stackrel{\text{def}}{=}{\mathbb{H}\mathopen{}\left(Y \mid Z\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X, Z\right)\mathclose{}}. \tag{111}$$

> **NOTE:**
>
> **Example 29 (Conditional mutual information along a chain of noisy copies)**  
>
> Take the chain of noisy copies $X_1$, $X_2$, $X_3$ from [Example 28](#exm-entropy-chain-rule-n-copies). Once $X_2$ is known, $X_1$ adds nothing to the [prediction](https://morrison-lab.github.io/pds/expectation.html#def-prediction) of $X_3$, so ${\mathbb{H}\mathopen{}\left(X_3 \mid X_1, X_2\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X_3 \mid X_2\right)\mathclose{}}$, and both equal the [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) $h$ of a coin with flip [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $0.2$. The chunk computes the [conditional mutual information](#def-conditional-mutual-information).
>
> Show code
>
> ``` downlit
> flip <- 0.2
> h_coin <- -flip * log2(flip) - (1 - flip) * log2(1 - flip)
> h_x3_given_x2 <- h_coin
> h_x3_given_x1_x2 <- h_coin
> h_x3_given_x2 - h_x3_given_x1_x2
> #> [1] 0
> ```
>
> So ${\mathbb{I}\mathopen{}\left(X_1 ; X_3 \mid X_2\right)\mathclose{}} = 0$ [bits](#def-bit).

> **NOTE:**
>
> **Theorem 24 (Chain rule for mutual information)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$, $Y$ and $Z$ whose [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy) ${\mathbb{H}\mathopen{}\left(X\right)\mathclose{}}$, ${\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}}$ and ${\mathbb{H}\mathopen{}\left(Z\right)\mathclose{}}$ are finite,
>
> $${\mathbb{I}\mathopen{}\left(X, Z ; Y\right)\mathclose{}} = {\mathbb{I}\mathopen{}\left(Z ; Y\right)\mathclose{}} + {\mathbb{I}\mathopen{}\left(X ; Y \mid Z\right)\mathclose{}}. \tag{112}$$

> **NOTE:**
>
> *Proof*. By [Theorem 12](#thm-mutual-information-reduction), applied to the pair $(X, Z)$ and to $Z$,
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(X, Z ; Y\right)\mathclose{}} &= {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X, Z\right)\mathclose{}} \\
> {\mathbb{I}\mathopen{}\left(Z ; Y\right)\mathclose{}} &= {\mathbb{H}\mathopen{}\left(Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid Z\right)\mathclose{}}.
> \end{aligned}
> \tag{113}$$
>
> Subtracting the second display from the first gives
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(X, Z ; Y\right)\mathclose{}} - {\mathbb{I}\mathopen{}\left(Z ; Y\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(Y \mid Z\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X, Z\right)\mathclose{}} \\
> &= {\mathbb{I}\mathopen{}\left(X ; Y \mid Z\right)\mathclose{}},
> \end{aligned}
> \tag{114}$$
>
> where the last line is [Definition 19](#def-conditional-mutual-information).

> **NOTE:**
>
> **Example 30 (Chain rule for mutual information along a chain of noisy copies)**  
>
> For the chain in [Example 28](#exm-entropy-chain-rule-n-copies), the [marginal distribution](https://morrison-lab.github.io/pds/random-variables.html#def-marginal) of $X_3$ is a fair coin, so ${\mathbb{H}\mathopen{}\left(X_3\right)\mathclose{}} = 1$ [bit](#def-bit). The chunk computes the [mutual information](#def-mutual-information) of $X_3$ with $X_2$, and with the pair $(X_1, X_2)$.
>
> Show code
>
> ``` downlit
> flip <- 0.2
> h_coin <- -flip * log2(flip) - (1 - flip) * log2(1 - flip)
> h_x3_given_x1_x2 <- h_coin
> i_x2_x3 <- 1 - h_coin
> i_pair_x3 <- 1 - h_x3_given_x1_x2
> c(i_x2_x3 = i_x2_x3, i_pair_x3 = i_pair_x3)
> #>   i_x2_x3 i_pair_x3 
> #> 0.2780719 0.2780719
> ```
>
> Here ${\mathbb{I}\mathopen{}\left(X_2 ; X_3\right)\mathclose{}} = 0.278$ [bits](#def-bit) and ${\mathbb{I}\mathopen{}\left(X_1, X_2 ; X_3\right)\mathclose{}} = 0.278$ bits. The difference is ${\mathbb{I}\mathopen{}\left(X_1 ; X_3 \mid X_2\right)\mathclose{}} = 0$ ([Theorem 24](#thm-mutual-information-chain-rule)), as in [Example 29](#exm-conditional-mutual-information).

> **NOTE:**
>
> **Theorem 25 (Conditional mutual information is nonnegative)** For [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$, $Y$ and $Z$ with finite [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy),
>
> $${\mathbb{I}\mathopen{}\left(X ; Y \mid Z\right)\mathclose{}} \ge 0. \tag{115}$$

> **NOTE:**
>
> *Proof*. For each value $z$ with $\mathbb{P}(Z=z) > 0$, let ${\mathbb{I}_{z}\mathopen{}\left(X ; Y\right)\mathclose{}}$ be the [mutual information](#def-mutual-information) of $X$ and $Y$ computed from their joint [probabilities](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) given $Z=z$, so that ${\mathbb{I}_{z}\mathopen{}\left(X ; Y\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(Y \mid Z=z\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X, Z=z\right)\mathclose{}}$. Applying [Definition 12](#def-conditional-entropy) to ${\mathbb{H}\mathopen{}\left(Y \mid Z\right)\mathclose{}}$ and to ${\mathbb{H}\mathopen{}\left(Y \mid X, Z\right)\mathclose{}}$ expands each over the values $z$ of $Z$:
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(X ; Y \mid Z\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(Y \mid Z\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X, Z\right)\mathclose{}} \\
> &= \sum_z \mathbb{P}(Z=z) \mathopen{}\left[{\mathbb{H}\mathopen{}\left(Y \mid Z=z\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(Y \mid X, Z=z\right)\mathclose{}}\right]\mathclose{} \\
> &= \sum_z \mathbb{P}(Z=z) \, {\mathbb{I}_{z}\mathopen{}\left(X ; Y\right)\mathclose{}}.
> \end{aligned}
> \tag{116}$$
>
> Each ${\mathbb{I}_{z}\mathopen{}\left(X ; Y\right)\mathclose{}}$ is nonnegative by [Theorem 19](#thm-mutual-information-nonnegative). Since $\mathbb{P}(Z=z) \ge 0$ as well, every summand $\mathbb{P}(Z=z) \, {\mathbb{I}_{z}\mathopen{}\left(X ; Y\right)\mathclose{}}$ is nonnegative, so ${\mathbb{I}\mathopen{}\left(X ; Y \mid Z\right)\mathclose{}} \ge 0$.

> **NOTE:**
>
> **Example 31 (Learning a third variable can create information)**  
>
> Let $X$ and $Y$ be [independent](https://morrison-lab.github.io/pds/independence.html#def-indpt) fair coins, coded $0$ or $1$, and let $Z = X + Y \bmod 2$ record whether they differ. The two coins are independent, so ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} = 0$ ([Theorem 19](#thm-mutual-information-nonnegative)). Given $Z$, each of $X$ and $Y$ determines the other. The chunk computes the [conditional mutual information](#def-conditional-mutual-information) from the [joint probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-joint-pmf), in [bits](#def-bit).
>
> Show code
>
> ``` downlit
> entropy <- function(p) -sum(p[p > 0] * log2(p[p > 0]))
> joint <- array(data = 0, dim = c(2, 2, 2))
> for (x in 0:1) {
>   for (y in 0:1) {
>     z <- (x + y) %% 2
>     joint[x + 1, y + 1, z + 1] <- 0.25
>   }
> }
> h_xyz <- entropy(joint)
> h_xz <- entropy(apply(X = joint, MARGIN = c(1, 3), FUN = sum))
> h_yz <- entropy(apply(X = joint, MARGIN = c(2, 3), FUN = sum))
> h_z <- entropy(apply(X = joint, MARGIN = 3, FUN = sum))
> h_y_given_z <- h_yz - h_z
> h_y_given_xz <- h_xyz - h_xz
> h_y_given_z - h_y_given_xz
> #> [1] 1
> ```
>
> So ${\mathbb{I}\mathopen{}\left(X ; Y \mid Z\right)\mathclose{}} = 1$ [bit](#def-bit), which is nonnegative ([Theorem 25](#thm-conditional-mutual-information-nonnegative)), although ${\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}} = 0$.

> **NOTE:**
>
> **Definition 20 (Markov chain of three random variables)** [Discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) $X$, $Y$ and $Z$ form a **Markov chain** $X \to Y \to Z$ ([Cover and Thomas 2006, sec. 2.8](#ref-cover2006elements)) if $X$ and $Z$ are [conditionally independent](https://morrison-lab.github.io/pds/independence.html#def-cind) given $Y$: for every value $y$ with $\mathbb{P}(Y=y) > 0$ and all values $x$ and $z$,
>
> $$\mathbb{P}(X=x, Z=z \mid Y=y) = \mathbb{P}(X=x \mid Y=y) \, \mathbb{P}(Z=z \mid Y=y). \tag{117}$$

> **NOTE:**
>
> **Example 32 (A chain of noisy copies is a Markov chain)**  
>
> In [Example 28](#exm-entropy-chain-rule-n-copies), each of $X_2$ and $X_3$ is a noisy copy of the variable before it. So $X_3$ depends on $X_1$ only through $X_2$. The chunk builds the [joint probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-joint-pmf) of $(X_1, X_2, X_3)$ and checks the defining equation of the chain $X_1 \to X_2 \to X_3$ for each value of $X_2$.
>
> Show code
>
> ``` downlit
> flip <- 0.2
> copy <- matrix(
>   data = c(1 - flip, flip, flip, 1 - flip),
>   nrow = 2
> )
> joint <- array(data = 0, dim = c(2, 2, 2))
> for (x1 in 1:2) {
>   for (x2 in 1:2) {
>     for (x3 in 1:2) {
>       joint[x1, x2, x3] <- 0.5 * copy[x1, x2] * copy[x2, x3]
>     }
>   }
> }
> gaps <- numeric(2)
> for (x2 in 1:2) {
>   slice <- joint[, x2, ]
>   given_x2 <- slice / sum(slice)
>   product <- outer(rowSums(given_x2), colSums(given_x2))
>   gaps[x2] <- max(abs(given_x2 - product))
> }
> gaps
> #> [1] 1.110223e-16 1.110223e-16
> ```
>
> Both gaps are zero up to rounding, so $X_1$ and $X_3$ are [conditionally independent](https://morrison-lab.github.io/pds/independence.html#def-cind) given $X_2$.

> **NOTE:**
>
> **Lemma 2 (Conditional mutual information along a Markov chain)** If $X \to Y \to Z$ is a [Markov chain](#def-markov-chain) and the [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of $X$, $Y$ and $Z$ are finite, then
>
> $${\mathbb{I}\mathopen{}\left(Z ; X \mid Y\right)\mathclose{}} = 0. \tag{118}$$

> **NOTE:**
>
> *Proof*. Fix values $y$ and $z$ with $\mathbb{P}(Y=y, Z=z) > 0$. Dividing the defining equation of the chain by $\mathbb{P}(Z=z \mid Y=y)$ gives
>
> $$\mathbb{P}(X=x \mid Y=y, Z=z) = \mathbb{P}(X=x \mid Y=y) \tag{119}$$
>
> for every $x$. So the [entropy given](#def-entropy-given-value) $(Y, Z) = (y, z)$ is the entropy given $Y = y$. Averaging over $(Y, Z)$ and over $Y$ gives
>
> $${\mathbb{H}\mathopen{}\left(X \mid Y, Z\right)\mathclose{}} = {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}}. \tag{120}$$
>
> By [Definition 19](#def-conditional-mutual-information),
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(Z ; X \mid Y\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X \mid Z, Y\right)\mathclose{}} \\
> &= {\mathbb{H}\mathopen{}\left(X \mid Y\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X \mid Y, Z\right)\mathclose{}} \\
> &= 0.
> \end{aligned}
> \tag{121}$$

> **NOTE:**
>
> **Theorem 26 (Data processing inequality)** If $X \to Y \to Z$ is a [Markov chain](#def-markov-chain) and the [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy) of $X$, $Y$ and $Z$ are finite, then
>
> $${\mathbb{I}\mathopen{}\left(X ; Z\right)\mathclose{}} \le {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}. \tag{122}$$

> **NOTE:**
>
> *Proof*. The [chain rule](#thm-mutual-information-chain-rule) for the pair $(Z, Y)$ and the pair $(Y, Z)$ gives
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(Z, Y ; X\right)\mathclose{}} &= {\mathbb{I}\mathopen{}\left(Y ; X\right)\mathclose{}} + {\mathbb{I}\mathopen{}\left(Z ; X \mid Y\right)\mathclose{}} \\
> {\mathbb{I}\mathopen{}\left(Y, Z ; X\right)\mathclose{}} &= {\mathbb{I}\mathopen{}\left(Z ; X\right)\mathclose{}} + {\mathbb{I}\mathopen{}\left(Y ; X \mid Z\right)\mathclose{}}.
> \end{aligned}
> \tag{123}$$
>
> The pairs $(Z, Y)$ and $(Y, Z)$ contain the same two variables, so ${\mathbb{I}\mathopen{}\left(Z, Y ; X\right)\mathclose{}} = {\mathbb{I}\mathopen{}\left(Y, Z ; X\right)\mathclose{}}$. By [Lemma 2](#lem-markov-chain-conditional-mutual-information), ${\mathbb{I}\mathopen{}\left(Z ; X \mid Y\right)\mathclose{}} = 0$. By [Theorem 25](#thm-conditional-mutual-information-nonnegative), ${\mathbb{I}\mathopen{}\left(Y ; X \mid Z\right)\mathclose{}} \ge 0$. Therefore
>
> $$\begin{aligned}
> {\mathbb{I}\mathopen{}\left(Y ; X\right)\mathclose{}}
> &= {\mathbb{I}\mathopen{}\left(Z ; X\right)\mathclose{}} + {\mathbb{I}\mathopen{}\left(Y ; X \mid Z\right)\mathclose{}} \\
> &\ge {\mathbb{I}\mathopen{}\left(Z ; X\right)\mathclose{}}.
> \end{aligned}
> \tag{124}$$
>
> By [Theorem 11](#thm-mutual-information-symmetric), ${\mathbb{I}\mathopen{}\left(Y ; X\right)\mathclose{}} = {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}$ and ${\mathbb{I}\mathopen{}\left(Z ; X\right)\mathclose{}} = {\mathbb{I}\mathopen{}\left(X ; Z\right)\mathclose{}}$, so ${\mathbb{I}\mathopen{}\left(X ; Z\right)\mathclose{}} \le {\mathbb{I}\mathopen{}\left(X ; Y\right)\mathclose{}}$.

> **NOTE:**
>
> **Example 33 (Each extra noisy copy loses information)**  
>
> For the chain $X_1 \to X_2 \to X_3$ in [Example 32](#exm-markov-chain-noisy-copies), the chunk computes the [mutual information](#def-mutual-information) of $X_1$ with $X_2$ and with $X_3$, in [bits](#def-bit). Each variable is a fair coin. The variable $X_3$ differs from $X_1$ when exactly one of the two copies flips, which has [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $2 \times 0.2 \times 0.8 = 0.32$.
>
> Show code
>
> ``` downlit
> h_coin <- function(flip) -flip * log2(flip) - (1 - flip) * log2(1 - flip)
> i_x1_x2 <- 1 - h_coin(flip = 0.2)
> i_x1_x3 <- 1 - h_coin(flip = 0.32)
> c(i_x1_x2 = i_x1_x2, i_x1_x3 = i_x1_x3)
> #>    i_x1_x2    i_x1_x3 
> #> 0.27807191 0.09561854
> ```
>
> Here ${\mathbb{I}\mathopen{}\left(X_1 ; X_3\right)\mathclose{}} = 0.096$ bits is below ${\mathbb{I}\mathopen{}\left(X_1 ; X_2\right)\mathclose{}} = 0.278$ bits ([Theorem 26](#thm-data-processing-inequality)).

## 6 Stationary sequences

> **NOTE:**
>
> **Definition 21 (Stationary sequence)** A **stationary sequence** is a [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) $X_1, X_2, \ldots$ of [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) whose [joint probability mass functions](https://morrison-lab.github.io/pds/random-variables.html#def-joint-pmf) do not change when the sequence is shifted in time: for every length $k \ge 1$, every shift $s \ge 0$ and all values $x_1, \ldots, x_k$,
>
> $$\mathbb{P}(X_{1+s} = x_1, \ldots, X_{k+s} = x_k) = \mathbb{P}(X_1 = x_1, \ldots, X_k = x_k). \tag{125}$$

> **NOTE:**
>
> **Example 34 (A sticky coin)**  
>
> Let $X_1$ be a fair coin toss, coded $0$ or $1$. For each $t \ge 2$, let $X_t$ equal $X_{t-1}$ with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $0.9$ and $1 - X_{t-1}$ with probability $0.1$, independently of $X_1, \ldots, X_{t-2}$ given $X_{t-1}$. If $X_{t-1}$ is fair, then so is $X_t$, because
>
> $$\mathbb{P}(X_t = 1) = 0.9 \cdot \tfrac{1}{2} + 0.1 \cdot \tfrac{1}{2}, \tag{126}$$
>
> which is $1/2$. So, by [induction](https://morrison-lab.github.io/mcs/induction.html#def-proof-by-induction) on $t$, every $X_t$ is $0$ or $1$ with probability $1/2$. The probability that $k$ consecutive tosses take given values is then $1/2$ times $0.9$ for each repeat and $0.1$ for each switch. That product does not depend on which toss the run starts at, so the sticky coin is a [stationary sequence](#def-stationary-sequence).

> **NOTE:**
>
> **Example 35 (An alternating sequence that starts at zero)**  
>
> Let $X_1 = 0$, and let $X_t = 1 - X_{t-1}$ for each $t \ge 2$, so the [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) is $0, 1, 0, 1, \ldots$ with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $1$. The sequence is not a [stationary sequence](#def-stationary-sequence): with length $k = 1$ and shift $s = 1$,
>
> $$\mathbb{P}(X_2 = 0) = 0, \tag{127}$$
>
> but
>
> $$\mathbb{P}(X_1 = 0) = 1. \tag{128}$$

> **NOTE:**
>
> **Definition 22 (**$N$-gram model) An $N$-gram model, for an [integer](https://morrison-lab.github.io/mcs/number-systems.html#def-integers) $N \ge 1$, is a [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) $X_1, X_2, \ldots$ of [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv) in which each variable depends on the earlier ones only through the $N - 1$ variables just before it: for every $t > N$ and all values $x_1, \ldots, x_t$ with $\mathbb{P}(X_1 = x_1, \ldots, X_{t-1} = x_{t-1}) > 0$,
>
> $$\mathbb{P}(X_t = x_t \mid X_1 = x_1, \ldots, X_{t-1} = x_{t-1})
> = \mathbb{P}(X_t = x_t \mid X_{t-N+1} = x_{t-N+1}, \ldots, X_{t-1} = x_{t-1}).
> \tag{129}$$

> **NOTE:**
>
> **Example 36 (The sticky coin is a 2-gram model)**  
>
> In the [sticky coin](#exm-stationary-sequence), given all the earlier tosses, $X_t$ repeats $X_{t-1}$ with [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) $0.9$. That [conditional probability](https://morrison-lab.github.io/pds/probability-basics.html#def-conditional-prob) involves only the one toss just before $X_t$, so the sticky coin is a 2-gram model ([Definition 22](#def-n-gram-model)).

> **NOTE:**
>
> **Example 37 (A sequence that repeats every second value)**  
>
> Let $X_1$ and $X_2$ be [independent](https://morrison-lab.github.io/pds/independence.html#def-indpt) fair coin tosses, coded $0$ or $1$, and let $X_t = X_{t-2}$ for each $t \ge 3$. The [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) is not a 2-gram model ([Definition 22](#def-n-gram-model)). Given both earlier tosses, $X_3$ is fixed:
>
> $$\mathbb{P}(X_3 = 0 \mid X_1 = 0, X_2 = 0) = 1. \tag{130}$$
>
> Given $X_2$ alone, $X_3 = X_1$ is still a fair coin, because $X_1$ is independent of $X_2$:
>
> $$\mathbb{P}(X_3 = 0 \mid X_2 = 0) = \frac{1}{2}. \tag{131}$$
>
> The sequence is a 3-gram model, because $X_t$ is fixed by $X_{t-2}$, one of the two variables just before it.

> **NOTE:**
>
> *Remark 20* (Guessing a text backward). A reader can guess a text one character at a time from its start, guessing each character from the characters already read. The reader can also guess it from its end, guessing each character from the characters that follow it. Most people find the backward game harder. That raises a question: does a reversed text carry more information per character than the text read forward ([MacKay 2003](#ref-mackay2003information), exercise 8.11)?

> **NOTE:**
>
> **Exercise 2 (The whole text costs the same in both orders)** Let $X_1, \ldots, X_n$ be [discrete random variables](https://morrison-lab.github.io/pds/random-variables.html#def-discrete-rv). Use the [chain rule for entropy](#thm-entropy-chain-rule-n), with the variables listed in each of two orders, to show that
>
> $$\sum_{t=1}^{n} {\mathbb{H}\mathopen{}\left(X_t \mid X_1, \ldots, X_{t-1}\right)\mathclose{}}
> = \sum_{t=1}^{n} {\mathbb{H}\mathopen{}\left(X_t \mid X_{t+1}, \ldots, X_n\right)\mathclose{}},
> \tag{132}$$
>
> where the term for $t = 1$ on the left and the term for $t = n$ on the right are unconditional [entropies](https://morrison-lab.github.io/pds/expectation.html#def-entropy).

> **NOTE:**
>
> *Solution 2*. Listing the same variables in another order does not change their [joint entropy](#def-joint-entropy), because the reordered vector takes each reordered value with the same [probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability), as in the proof of [Corollary 3](#cor-entropy-chain-rule-reversed). For the same reason, reordering the variables in a condition does not change a [conditional entropy](#def-conditional-entropy). The [chain rule](#thm-entropy-chain-rule-n), with the variables in their usual order, gives
>
> $${\mathbb{H}\mathopen{}\left(X_1, \ldots, X_n\right)\mathclose{}} = \sum_{t=1}^{n} {\mathbb{H}\mathopen{}\left(X_t \mid X_1, \ldots, X_{t-1}\right)\mathclose{}}. \tag{133}$$
>
> With the variables listed as $X_n, X_{n-1}, \ldots, X_1$, the $i$th variable is $X_{n+1-i}$, and the variables before it are $X_n, \ldots, X_{n+2-i}$. So
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X_1, \ldots, X_n\right)\mathclose{}}
> &= {\mathbb{H}\mathopen{}\left(X_n, \ldots, X_1\right)\mathclose{}} \\
> &= \sum_{i=1}^{n} {\mathbb{H}\mathopen{}\left(X_{n+1-i} \mid X_n, \ldots, X_{n+2-i}\right)\mathclose{}} \\
> &= \sum_{t=1}^{n} {\mathbb{H}\mathopen{}\left(X_t \mid X_n, \ldots, X_{t+1}\right)\mathclose{}} \\
> &= \sum_{t=1}^{n} {\mathbb{H}\mathopen{}\left(X_t \mid X_{t+1}, \ldots, X_n\right)\mathclose{}}.
> \end{aligned}
> \tag{134}$$
>
> The first line reorders the joint entropy, the second is the chain rule, the third substitutes $t = n + 1 - i$, and the fourth reorders each condition. Both sums equal ${\mathbb{H}\mathopen{}\left(X_1, \ldots, X_n\right)\mathclose{}}$, so they equal each other.

> **NOTE:**
>
> **Exercise 3 (Conditional entropy of an** $N$-gram model read forward) Let $X_1, X_2, \ldots$ be a [stationary sequence](#def-stationary-sequence) that is also an $N$-gram model with $N \ge 2$. For every $t > N$, show that the forward [conditional entropy](#def-conditional-entropy) of $X_t$ is
>
> $${\mathbb{H}\mathopen{}\left(X_t \mid X_1, \ldots, X_{t-1}\right)\mathclose{}}
> = {\mathbb{H}\mathopen{}\left(X_1, \ldots, X_N\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X_1, \ldots, X_{N-1}\right)\mathclose{}}.
> \tag{135}$$

> **NOTE:**
>
> *Solution 3*. To shorten the displays, write $p(x_a, \ldots, x_b)$ for $\mathbb{P}(X_a = x_a, \ldots, X_b = x_b)$, and $p(x_a \mid x_c, \ldots, x_d)$ for $\mathbb{P}(X_a = x_a \mid X_c = x_c, \ldots, X_d = x_d)$. Each value’s subscript says which variable takes it.
>
> For values $x_1, \ldots, x_{t-1}$ with $p(x_1, \ldots, x_{t-1}) > 0$, [Definition 11](#def-entropy-given-value) makes ${\mathbb{H}\mathopen{}\left(X_t \mid X_1 = x_1, \ldots, X_{t-1} = x_{t-1}\right)\mathclose{}}$ a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) of the [conditional probability mass function](https://morrison-lab.github.io/pds/expectation.html#def-cond-pmf) $p(\cdot \mid x_1, \ldots, x_{t-1})$ alone. The $N$-gram model makes that conditional probability mass function equal to $p(\cdot \mid x_{t-N+1}, \ldots, x_{t-1})$, so
>
> $${\mathbb{H}\mathopen{}\left(X_t \mid X_1 = x_1, \ldots, X_{t-1} = x_{t-1}\right)\mathclose{}}
> = {\mathbb{H}\mathopen{}\left(X_t \mid X_{t-N+1} = x_{t-N+1}, \ldots, X_{t-1} = x_{t-1}\right)\mathclose{}}.
> \tag{136}$$
>
> Then
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X_t \mid X_1, \ldots, X_{t-1}\right)\mathclose{}}
> &= \sum_{x_1, \ldots, x_{t-1}} p(x_1, \ldots, x_{t-1}) \, {\mathbb{H}\mathopen{}\left(X_t \mid X_1 = x_1, \ldots, X_{t-1} = x_{t-1}\right)\mathclose{}} \\
> &= \sum_{x_1, \ldots, x_{t-1}} p(x_1, \ldots, x_{t-1}) \, {\mathbb{H}\mathopen{}\left(X_t \mid X_{t-N+1} = x_{t-N+1}, \ldots, X_{t-1} = x_{t-1}\right)\mathclose{}} \\
> &= \sum_{x_{t-N+1}, \ldots, x_{t-1}} p(x_{t-N+1}, \ldots, x_{t-1}) \, {\mathbb{H}\mathopen{}\left(X_t \mid X_{t-N+1} = x_{t-N+1}, \ldots, X_{t-1} = x_{t-1}\right)\mathclose{}} \\
> &= {\mathbb{H}\mathopen{}\left(X_t \mid X_{t-N+1}, \ldots, X_{t-1}\right)\mathclose{}}.
> \end{aligned}
> \tag{137}$$
>
> The first line is [Theorem 9](#thm-conditional-entropy-average), with $(X_1, \ldots, X_{t-1})$ as the conditioning variable. The second line uses the display above. The third line sums over $x_1, \ldots, x_{t-N}$ first: the second factor of each term does not depend on them, and summing $p(x_1, \ldots, x_{t-1})$ over them gives the [marginal](https://morrison-lab.github.io/pds/random-variables.html#def-marginal) $p(x_{t-N+1}, \ldots, x_{t-1})$. The fourth line is [Theorem 9](#thm-conditional-entropy-average) again.
>
> The two-variable [chain rule](#thm-entropy-chain-rule), with $(X_{t-N+1}, \ldots, X_{t-1})$ as its first variable and $X_t$ as its second, gives
>
> $${\mathbb{H}\mathopen{}\left(X_{t-N+1}, \ldots, X_t\right)\mathclose{}}
> = {\mathbb{H}\mathopen{}\left(X_{t-N+1}, \ldots, X_{t-1}\right)\mathclose{}} + {\mathbb{H}\mathopen{}\left(X_t \mid X_{t-N+1}, \ldots, X_{t-1}\right)\mathclose{}}.
> \tag{138}$$
>
> Subtracting ${\mathbb{H}\mathopen{}\left(X_{t-N+1}, \ldots, X_{t-1}\right)\mathclose{}}$ from both sides gives
>
> $${\mathbb{H}\mathopen{}\left(X_t \mid X_{t-N+1}, \ldots, X_{t-1}\right)\mathclose{}}
> = {\mathbb{H}\mathopen{}\left(X_{t-N+1}, \ldots, X_t\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X_{t-N+1}, \ldots, X_{t-1}\right)\mathclose{}}.
> \tag{139}$$
>
> An [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) depends only on the [joint probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-joint-pmf). The [stationary sequence](#def-stationary-sequence) with shift $s = t - N$ gives $(X_{t-N+1}, \ldots, X_t)$ the same joint probability mass function as $(X_1, \ldots, X_N)$, and $(X_{t-N+1}, \ldots, X_{t-1})$ the same one as $(X_1, \ldots, X_{N-1})$. So
>
> $${\mathbb{H}\mathopen{}\left(X_t \mid X_1, \ldots, X_{t-1}\right)\mathclose{}}
> = {\mathbb{H}\mathopen{}\left(X_1, \ldots, X_N\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X_1, \ldots, X_{N-1}\right)\mathclose{}}.
> \tag{140}$$

> **NOTE:**
>
> **Exercise 4 (An** $N$-gram model read backward) Let $X_1, X_2, \ldots$ be an $N$-gram model with $N \ge 2$, let $n \ge N$, and let $1 \le t \le n - N + 1$. Show that given all the later variables, $X_t$ depends only on the $N - 1$ variables just after it: for every choice of values $x_t, \ldots, x_n$ with $\mathbb{P}(X_{t+1} = x_{t+1}, \ldots, X_n = x_n) > 0$,
>
> $$\mathbb{P}(X_t = x_t \mid X_{t+1} = x_{t+1}, \ldots, X_n = x_n)
> = \mathbb{P}(X_t = x_t \mid X_{t+1} = x_{t+1}, \ldots, X_{t+N-1} = x_{t+N-1}).
> \tag{141}$$

> **NOTE:**
>
> *Solution 4*. To shorten the displays, write $p(x_a, \ldots, x_b)$ for $\mathbb{P}(X_a = x_a, \ldots, X_b = x_b)$, and $p(x_a \mid x_c, \ldots, x_d)$ for $\mathbb{P}(X_a = x_a \mid X_c = x_c, \ldots, X_d = x_d)$. Each value’s subscript says which variable takes it.
>
> First, for each $s$ with $t + N \le s \le n$, the condition on $X_t, \ldots, X_{s-1}$ can be cut to the $N - 1$ variables just before $X_s$: for values with $p(x_t, \ldots, x_{s-1}) > 0$,
>
> $$\begin{aligned}
> p(x_s \mid x_t, \ldots, x_{s-1})
> &= \sum_{x_1, \ldots, x_{t-1}} p(x_1, \ldots, x_{t-1} \mid x_t, \ldots, x_{s-1}) \, p(x_s \mid x_1, \ldots, x_{s-1}) \\
> &= \sum_{x_1, \ldots, x_{t-1}} p(x_1, \ldots, x_{t-1} \mid x_t, \ldots, x_{s-1}) \, p(x_s \mid x_{s-N+1}, \ldots, x_{s-1}) \\
> &= p(x_s \mid x_{s-N+1}, \ldots, x_{s-1}) \sum_{x_1, \ldots, x_{t-1}} p(x_1, \ldots, x_{t-1} \mid x_t, \ldots, x_{s-1}) \\
> &= p(x_s \mid x_{s-N+1}, \ldots, x_{s-1}).
> \end{aligned}
> \tag{142}$$
>
> The first line is the [law of total probability](https://morrison-lab.github.io/pds/probability-basics.html#thm-total-prob-conditional), given $X_t, \ldots, X_{s-1}$. The second line is the $N$-gram model, which applies because $s > N$. The third line takes the factor that does not depend on $x_1, \ldots, x_{t-1}$ out of the sum. The fourth line uses that a [conditional probability mass function](https://morrison-lab.github.io/pds/expectation.html#def-cond-pmf) sums to $1$. Because $s - N + 1 \ge t + 1$, the same holds with $t + 1$ in place of $t$.
>
> Write $R$ for the product of these factors:
>
> $$R = \prod_{s=t+N}^{n} p(x_s \mid x_{s-N+1}, \ldots, x_{s-1}). \tag{143}$$
>
> The product is empty, and $R$ is $1$, when $n = t + N - 1$. No factor involves $x_t$, because each starts at $x_{s-N+1}$ with $s - N + 1 \ge t + 1$. Applying the [multiplication rule](https://morrison-lab.github.io/pds/probability-basics.html#thm-law-conditional-prob) once for each $s$ from $t + N$ to $n$, and then the cut above to each factor, gives
>
> $$\begin{aligned}
> p(x_t, \ldots, x_n)
> &= p(x_t, \ldots, x_{t+N-1}) \prod_{s=t+N}^{n} p(x_s \mid x_t, \ldots, x_{s-1}) \\
> &= p(x_t, \ldots, x_{t+N-1}) \, R.
> \end{aligned}
> \tag{144}$$
>
> The same two steps, starting from $x_{t+1}$, give
>
> $$\begin{aligned}
> p(x_{t+1}, \ldots, x_n)
> &= p(x_{t+1}, \ldots, x_{t+N-1}) \prod_{s=t+N}^{n} p(x_s \mid x_{t+1}, \ldots, x_{s-1}) \\
> &= p(x_{t+1}, \ldots, x_{t+N-1}) \, R.
> \end{aligned}
> \tag{145}$$
>
> The left side of the second display is positive by assumption, so $R > 0$ and $p(x_{t+1}, \ldots, x_{t+N-1}) > 0$. By the definition of [conditional probability](https://morrison-lab.github.io/pds/probability-basics.html#def-conditional-prob),
>
> $$\begin{aligned}
> p(x_t \mid x_{t+1}, \ldots, x_n)
> &= \frac{p(x_t, \ldots, x_n)}{p(x_{t+1}, \ldots, x_n)} \\
> &= \frac{p(x_t, \ldots, x_{t+N-1}) \, R}{p(x_{t+1}, \ldots, x_{t+N-1}) \, R} \\
> &= \frac{p(x_t, \ldots, x_{t+N-1})}{p(x_{t+1}, \ldots, x_{t+N-1})} \\
> &= p(x_t \mid x_{t+1}, \ldots, x_{t+N-1}).
> \end{aligned}
> \tag{146}$$
>
> The second line substitutes the two displays above, the third cancels $R$, and the fourth is the definition of conditional probability again.

> **NOTE:**
>
> **Exercise 5 (Conditional entropy of an** $N$-gram model read backward) Let $X_1, X_2, \ldots$ be a [stationary sequence](#def-stationary-sequence) that is also an $N$-gram model with $N \ge 2$, let $n \ge N$, and let $1 \le t \le n - N + 1$. Use [Exercise 4](#exr-reversed-n-gram-model) to show that the backward [conditional entropy](#def-conditional-entropy) of $X_t$ is
>
> $${\mathbb{H}\mathopen{}\left(X_t \mid X_{t+1}, \ldots, X_n\right)\mathclose{}}
> = {\mathbb{H}\mathopen{}\left(X_1, \ldots, X_N\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X_1, \ldots, X_{N-1}\right)\mathclose{}}.
> \tag{147}$$

> **NOTE:**
>
> *Solution 5*. To shorten the displays, write $p(x_a, \ldots, x_b)$ for $\mathbb{P}(X_a = x_a, \ldots, X_b = x_b)$. Each value’s subscript says which variable takes it.
>
> The reasoning of [Solution 3](#sol-forward-n-gram-conditional-entropy) carries over, with the later variables in place of the earlier ones and [Exercise 4](#exr-reversed-n-gram-model) in place of the $N$-gram model:
>
> $$\begin{aligned}
> {\mathbb{H}\mathopen{}\left(X_t \mid X_{t+1}, \ldots, X_n\right)\mathclose{}}
> &= \sum_{x_{t+1}, \ldots, x_n} p(x_{t+1}, \ldots, x_n) \, {\mathbb{H}\mathopen{}\left(X_t \mid X_{t+1} = x_{t+1}, \ldots, X_n = x_n\right)\mathclose{}} \\
> &= \sum_{x_{t+1}, \ldots, x_n} p(x_{t+1}, \ldots, x_n) \, {\mathbb{H}\mathopen{}\left(X_t \mid X_{t+1} = x_{t+1}, \ldots, X_{t+N-1} = x_{t+N-1}\right)\mathclose{}} \\
> &= \sum_{x_{t+1}, \ldots, x_{t+N-1}} p(x_{t+1}, \ldots, x_{t+N-1}) \, {\mathbb{H}\mathopen{}\left(X_t \mid X_{t+1} = x_{t+1}, \ldots, X_{t+N-1} = x_{t+N-1}\right)\mathclose{}} \\
> &= {\mathbb{H}\mathopen{}\left(X_t \mid X_{t+1}, \ldots, X_{t+N-1}\right)\mathclose{}}.
> \end{aligned}
> \tag{148}$$
>
> The first and fourth lines are [Theorem 9](#thm-conditional-entropy-average). The second line uses [Exercise 4](#exr-reversed-n-gram-model) and [Definition 11](#def-entropy-given-value). The third line sums over $x_{t+N}, \ldots, x_n$ first, which gives the [marginal](https://morrison-lab.github.io/pds/random-variables.html#def-marginal) $p(x_{t+1}, \ldots, x_{t+N-1})$.
>
> The [chain rule](#thm-entropy-chain-rule), with $(X_{t+1}, \ldots, X_{t+N-1})$ as its first variable, then gives
>
> $${\mathbb{H}\mathopen{}\left(X_t \mid X_{t+1}, \ldots, X_{t+N-1}\right)\mathclose{}}
> = {\mathbb{H}\mathopen{}\left(X_t, \ldots, X_{t+N-1}\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X_{t+1}, \ldots, X_{t+N-1}\right)\mathclose{}}.
> \tag{149}$$
>
> The [stationary sequence](#def-stationary-sequence) with shift $s = t - 1$ gives $(X_t, \ldots, X_{t+N-1})$ the same [joint probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-joint-pmf) as $(X_1, \ldots, X_N)$, and with shift $s = t$ it gives $(X_{t+1}, \ldots, X_{t+N-1})$ the same one as $(X_1, \ldots, X_{N-1})$. So
>
> $${\mathbb{H}\mathopen{}\left(X_t \mid X_{t+1}, \ldots, X_n\right)\mathclose{}}
> = {\mathbb{H}\mathopen{}\left(X_1, \ldots, X_N\right)\mathclose{}} - {\mathbb{H}\mathopen{}\left(X_1, \ldots, X_{N-1}\right)\mathclose{}}.
> \tag{150}$$

> **NOTE:**
>
> **Exercise 6 (Which guessing game is harder?)** Use [Exercise 2](#exr-reversed-text-total-entropy), [Exercise 3](#exr-forward-n-gram-conditional-entropy) and [Exercise 5](#exr-backward-n-gram-conditional-entropy) to compare the information per character in a reversed text and in the text read forward, and use that comparison to explain the difference in difficulty described in [Remark 20](#rem-reversed-text-guessing).

> **NOTE:**
>
> *Solution 6*. [Exercise 3](#exr-forward-n-gram-conditional-entropy) and [Exercise 5](#exr-backward-n-gram-conditional-entropy) give each character away from the ends of the text the same [conditional entropy](#def-conditional-entropy) forward and backward, and [Exercise 2](#exr-reversed-text-total-entropy) gives the whole text the same sum of conditional entropies forward and backward. So the reversed text carries no more information per character than the text read forward. The two games tie only on average: in English, “q” is almost always followed by “u”, but “u” is rarely preceded by “q”, so a single guess can be easy one way and hard the other.
>
> People find the backward game harder because their guesses are worse, not because the text holds more information. A reader who guesses with a [probability mass function](https://morrison-lab.github.io/pds/random-variables.html#def-pmf) $g$ in place of the true [conditional probability mass function](https://morrison-lab.github.io/pds/expectation.html#def-cond-pmf) $f$ spends ${\mathbb{H}\mathopen{}\left(f, g\right)\mathclose{}}$ [bits](#def-bit) per character on average, which exceeds ${\mathbb{H}\mathopen{}\left(f\right)\mathclose{}}$ by ${{D_{\mathrm{KL}}}\mathopen{}\left(f \,\Vert\, g\right)\mathclose{}}$, by the [decomposition of cross-entropy](source-coding.llms.md#thm-cross-entropy-decomposition). Years of reading forward make $g$ close to $f$ for forward guessing, and no such practice makes it close backward.

## References

Cover, Thomas M., and Joy A. Thomas. 2006. *Elements of Information Theory*. 2nd ed. Wiley-Interscience. <https://doi.org/10.1002/047174882X>.

Grinstead, Charles M., and J. Laurie Snell. 1997. *Introduction to Probability*. 2nd ed. American Mathematical Society.

Groenendijk, Jeroen, and Martin Stokhof. 1984. “Studies on the Semantics of Questions and the Pragmatics of Answers.” PhD thesis, University of Amsterdam.

Hamblin, C. L. 1973. “Questions in Montague English.” *Foundations of Language* 10 (1): 41–53. <https://www.jstor.org/stable/25000703>.

Huddleston, Rodney. 1994. “The Contrast Between Interrogatives and Questions.” *Journal of Linguistics* 30 (2): 411–39. <https://doi.org/10.1017/S0022226700016704>.

International Electrotechnical Commission. 2008. *Quantities and Units — Part 13: Information Science and Technology*. IEC 80000-13:2008. International Electrotechnical Commission.

Jelinek, F., R. L. Mercer, L. R. Bahl, and J. K. Baker. 1977. “Perplexity—a Measure of the Difficulty of Speech Recognition Tasks.” *The Journal of the Acoustical Society of America* 62 (S1): S63. <https://doi.org/10.1121/1.2016299>.

Leinster, Tom. 2021. *Entropy and Diversity: The Axiomatic Approach*. Cambridge University Press. <https://doi.org/10.1017/9781108963558>.

MacKay, David J. C. 2003. *Information Theory, Inference, and Learning Algorithms*. Cambridge University Press.

Quinlan, J. R. 1986. “Induction of Decision Trees.” *Machine Learning* 1 (1): 81–106. <https://doi.org/10.1007/BF00116251>.

Rényi, Alfréd. 1961. “On Measures of Entropy and Information.” In *Proceedings of the Fourth Berkeley Symposium on Mathematical Statistics and Probability, Volume 1: Contributions to the Theory of Statistics*, edited by Jerzy Neyman. University of California Press. <https://projecteuclid.org/euclid.bsmsp/1200512181>.

Wikipedia contributors. 2026. *Rényi Entropy — Wikipedia, the Free Encyclopedia*. <https://en.wikipedia.org/wiki/R%C3%A9nyi_entropy>.

Back to top
