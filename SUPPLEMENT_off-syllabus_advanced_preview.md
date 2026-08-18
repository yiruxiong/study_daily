# Actuarial Exam Prep — Lessons 11–20
### Topics: Expected Value, Variance, MGFs, Insurance Mathematics, Joint Distributions, CLT

> **Curriculum position:** Weeks 9–12 (Expected value, variance, moment-generating functions) plus a bridge into multivariate distributions.
> **Prerequisite:** Lessons 1–10 (probability fundamentals, all major distributions).

---

## Lesson 11 — Expected Value and Variance: First Principles

### Concept Introduction

You've used the mean and variance formulas for named distributions (np for binomial, λ for Poisson, etc.). Today we derive them from scratch — so you can handle *any* distribution, including messy real-world ones that don't fit a textbook label.

Expected value answers: "what does this random variable average out to over many trials?" Variance answers: "how much does it bounce around?" Both are things an insurer *must* know: the premium covers the mean, and the capital reserve covers the spread.

### Mathematical Foundation

**Expected value — discrete:**
$$E[X] = \sum_{x} x \cdot P(X = x)$$

**Expected value — continuous:**
$$E[X] = \int_{-\infty}^{\infty} x \cdot f(x)\, dx$$

**Variance (computational formula — use this one):**
$$\text{Var}(X) = E[X^2] - \bigl(E[X]\bigr)^2$$

*Why it works:* Expand $E[(X-\mu)^2] = E[X^2 - 2\mu X + \mu^2] = E[X^2] - 2\mu^2 + \mu^2 = E[X^2] - \mu^2$.

**Linearity rules (use constantly):**
$$E[aX + b] = a\,E[X] + b \qquad \text{Var}(aX + b) = a^2\,\text{Var}(X)$$

Note: adding a constant shifts the mean but doesn't change variance (spread is unaffected by a shift).

### Worked Example

An auto insurer's claim severity (in \$1,000s) has this distribution:

| Claim $x$ | 0 | 1 | 2 | 5 |
|---|---|---|---|---|
| $P(X=x)$ | 0.60 | 0.25 | 0.10 | 0.05 |

**Find $E[X]$, $E[X^2]$, $\text{Var}(X)$, and $\sigma$.**

**Step 1:** $E[X] = 0(0.60)+1(0.25)+2(0.10)+5(0.05) = 0+0.25+0.20+0.25 = \mathbf{0.70}$ (\$700 average claim)

**Step 2:** $E[X^2] = 0^2(0.60)+1^2(0.25)+2^2(0.10)+5^2(0.05) = 0+0.25+0.40+1.25 = \mathbf{1.90}$

**Step 3:** $\text{Var}(X) = 1.90 - (0.70)^2 = 1.90 - 0.49 = \mathbf{1.41}$

**Step 4:** $\sigma = \sqrt{1.41} \approx \mathbf{1.187}$ (\$1,187)

The standard deviation (\$1,187) exceeds the mean (\$700) — a classic heavy-tailed pattern: most claims are \$0, but rare large claims dominate the spread. Insurers must reserve capital for that spread, not just the average.

### Practice Problems

**Problem 1:** A dental claim (in \$100s) has: $P(X=0)=0.5$, $P(X=2)=0.3$, $P(X=4)=0.2$.
Find $E[X]$, $E[X^2]$, and $\text{Var}(X)$.

**Problem 2:** A continuous r.v. has density $f(x) = 2x$ for $0 \le x \le 1$.
Find $E[X]$ using $\int_0^1 x \cdot 2x\, dx$.

**Solutions:**

*Problem 1:* $E[X] = 0(0.5)+2(0.3)+4(0.2) = 1.4$.
$E[X^2] = 0(0.5)+4(0.3)+16(0.2) = 4.4$.
$\text{Var}(X) = 4.4 - 1.4^2 = 4.4 - 1.96 = \mathbf{2.44}$.

*Problem 2:* $E[X] = \int_0^1 2x^2\,dx = \bigl[\tfrac{2x^3}{3}\bigr]_0^1 = \mathbf{2/3} \approx 0.667$.

### Key Takeaway

Always compute $\text{Var}(X) = E[X^2] - (E[X])^2$ by finding $E[X]$ first, then $E[X^2]$ (square each outcome, keep the same weights), then subtract the square of the mean — this two-step method works for any distribution.

---

## Lesson 12 — LOTUS: Expected Value of Functions of Random Variables

### Concept Introduction

Once you have a distribution for $X$, you're often asked: "what's the expected payout after a deductible?" or "what's the expected squared loss?" These require $E[g(X)]$ for some function $g$.

The naive approach — find the distribution of $Y = g(X)$, then compute $E[Y]$ — works but is tedious. **LOTUS (Law of the Unconscious Statistician)** lets you skip that intermediate step entirely: just plug $g(x)$ in place of $x$ in the expectation sum/integral, using the *original* distribution of $X$.

### Mathematical Foundation

**LOTUS — discrete:**
$$E[g(X)] = \sum_{x} g(x) \cdot P(X = x)$$

**LOTUS — continuous:**
$$E[g(X)] = \int_{-\infty}^{\infty} g(x) \cdot f(x)\, dx$$

No need to find the distribution of $g(X)$. You already know $P(X=x)$ or $f(x)$; just replace $x$ with $g(x)$ in the weighting.

**Key uses:**
- $E[X^2]$: set $g(x) = x^2$ (needed for variance)
- $E[e^{tX}]$: set $g(x) = e^{tx}$ (needed for MGFs, next lesson)
- $E[\max(X-d, 0)]$: insurance payout after a deductible $d$ (see worked example)

**Warning — Jensen's inequality:** In general, $E[g(X)] \ne g(E[X])$. For example, $E[X^2] \ne (E[X])^2$ (that difference is exactly the variance). Only for linear $g$ does equality hold.

### Worked Example

**Problem:** An insurer sells policies with a \$1,000 deductible. Losses $X$ (in \$1,000s) are exponentially distributed with mean 2 (i.e., $\lambda = 0.5$, $f(x) = 0.5e^{-0.5x}$ for $x \ge 0$).

The insurer pays $Y = \max(X - 1, 0) = (X-1)_+$. Find $E[Y]$, the expected insurance payment.

**Solution using LOTUS:**

$$E[Y] = E[\max(X-1, 0)] = \int_0^{\infty} \max(x-1, 0) \cdot 0.5e^{-0.5x}\, dx$$

Split: for $x < 1$, $\max(x-1,0) = 0$; for $x \ge 1$, $\max(x-1,0) = x-1$.

$$E[Y] = \int_1^{\infty} (x-1) \cdot 0.5e^{-0.5x}\, dx$$

Substitute $u = x - 1$, so $x = u+1$, $dx = du$, limits $0$ to $\infty$:

$$= \int_0^{\infty} u \cdot 0.5e^{-0.5(u+1)}\, du = 0.5e^{-0.5} \int_0^{\infty} u \cdot e^{-0.5u}\, du$$

The remaining integral is $E[U]$ for an exponential with $\lambda = 0.5$, multiplied by its normalizing constant: $\int_0^\infty u \cdot e^{-0.5u}\, du = \frac{1}{(0.5)^2} = 4$.

$$E[Y] = 0.5 \cdot e^{-0.5} \cdot 4 = 2e^{-0.5} \approx 2 \times 0.6065 \approx \mathbf{1.213}$$

Expected payout per claim: \$1,213. (Without the deductible, $E[X] = 2$, so \$2,000. The deductible saves the insurer about \$787 per claim on average.)

**Shortcut for exponential:** For exponential with mean $\mu$ and deductible $d$:
$$E[(X-d)_+] = \mu \cdot e^{-d/\mu}$$

This formula is worth memorizing for Exam P.

### Practice Problems

**Problem 1:** $X$ is discrete with $P(X=0)=0.4$, $P(X=2)=0.4$, $P(X=5)=0.2$.
Find $E[X^2]$ using LOTUS.

**Problem 2:** $X \sim \text{Exp}(\lambda = 1)$ (mean = 1). Using the shortcut, find $E[(X - 0.5)_+]$.

**Solutions:**

*Problem 1:* $E[X^2] = 0^2(0.4)+2^2(0.4)+5^2(0.2) = 0 + 1.6 + 5.0 = \mathbf{6.6}$.

*Problem 2:* $\mu = 1$, $d = 0.5$. $E[(X-0.5)_+] = 1 \cdot e^{-0.5/1} = e^{-0.5} \approx \mathbf{0.607}$.

### Key Takeaway

LOTUS: to find $E[g(X)]$, plug $g(x)$ into the expectation formula using the original distribution of $X$ — no need to derive the distribution of $g(X)$ first.

---

## Lesson 13 — Moment-Generating Functions: Definition and Properties

### Concept Introduction

A **moment-generating function (MGF)** is a single mathematical object that encodes *all* moments ($E[X]$, $E[X^2]$, $E[X^3]$, ...) of a distribution. More powerfully: if two distributions have the same MGF, they are the same distribution. This makes MGFs the ultimate identification tool.

On exams, MGFs are tested for: (1) computing moments by differentiation, (2) identifying distributions, (3) finding the distribution of sums of independent random variables.

### Mathematical Foundation

**Definition:**
$$M_X(t) = E[e^{tX}]$$

For discrete: $M_X(t) = \sum_x e^{tx} P(X=x)$

For continuous: $M_X(t) = \int_{-\infty}^{\infty} e^{tx} f(x)\, dx$

**Extracting moments by differentiation:**

$$E[X^n] = M_X^{(n)}(0) = \left.\frac{d^n}{dt^n} M_X(t)\right|_{t=0}$$

Why? Expand $e^{tX} = 1 + tX + \frac{t^2 X^2}{2!} + \cdots$, take expectation:
$$M_X(t) = 1 + t\,E[X] + \frac{t^2}{2!}E[X^2] + \cdots$$

Differentiating $n$ times and setting $t=0$ isolates $E[X^n]$.

**Uniqueness theorem:** If $M_X(t) = M_Y(t)$ for all $t$ in some neighborhood of 0, then $X$ and $Y$ have the same distribution.

**MGF of a sum (independent r.v.s):**
$$M_{X+Y}(t) = M_X(t) \cdot M_Y(t)$$

This is one of the most useful properties on exams.

### Worked Example

**Problem:** $X$ takes values 0, 1, 2 with probabilities 0.5, 0.3, 0.2. Find $M_X(t)$, then use it to verify $E[X]$ and $E[X^2]$.

**Step 1 — Find MGF:**
$$M_X(t) = e^{t \cdot 0}(0.5) + e^{t \cdot 1}(0.3) + e^{t \cdot 2}(0.2) = 0.5 + 0.3e^t + 0.2e^{2t}$$

**Step 2 — First derivative:**
$$M_X'(t) = 0.3e^t + 0.4e^{2t}$$
$$M_X'(0) = 0.3 + 0.4 = \mathbf{0.7} = E[X] \checkmark$$

(Direct check: $E[X] = 0(0.5)+1(0.3)+2(0.2) = 0.7$. ✓)

**Step 3 — Second derivative:**
$$M_X''(t) = 0.3e^t + 0.8e^{2t}$$
$$M_X''(0) = 0.3 + 0.8 = \mathbf{1.1} = E[X^2]$$

**Step 4 — Variance check:**
$$\text{Var}(X) = E[X^2] - (E[X])^2 = 1.1 - 0.49 = 0.61$$

### Practice Problems

**Problem 1:** $X \sim \text{Bernoulli}(p)$: $P(X=1) = p$, $P(X=0) = 1-p$.
Find $M_X(t)$, then compute $M_X'(0)$ and verify it equals $p$.

**Problem 2:** Using the MGF from the worked example, find $E[X^3]$ by computing $M_X'''(0)$.

**Solutions:**

*Problem 1:* $M_X(t) = (1-p)e^{0} + p\,e^{t} = (1-p) + pe^t$.
$M_X'(t) = pe^t$, so $M_X'(0) = p$. ✓

*Problem 2:* $M_X'''(t) = 0.3e^t + 1.6e^{2t}$.
$M_X'''(0) = 0.3 + 1.6 = \mathbf{1.9} = E[X^3]$.

### Key Takeaway

The $n$th derivative of $M_X(t)$ evaluated at $t=0$ gives $E[X^n]$ — so differentiate once for the mean, twice for $E[X^2]$ (then subtract mean² for variance), three times for the third moment, and so on.

---

## Lesson 14 — MGFs of the Common Distributions

### Concept Introduction

You've seen MGFs abstractly. Today we derive them for the five key distributions from Lessons 6–10, and collect their properties in one place. Examiners frequently ask you to recognize a distribution from its MGF, or use the MGF to quickly recover its mean and variance.

### Mathematical Foundation

**Bernoulli$(p)$:**
$$M(t) = 1 - p + pe^t \qquad E[X] = p, \quad \text{Var} = p(1-p)$$

**Binomial$(n, p)$** — sum of $n$ independent Bernoullis, so multiply Bernoulli MGFs:
$$M(t) = (1 - p + pe^t)^n \qquad E[X] = np, \quad \text{Var} = np(1-p)$$

**Poisson$(\lambda)$:**
$$M(t) = e^{\lambda(e^t - 1)} \qquad E[X] = \lambda, \quad \text{Var} = \lambda$$

*Derivation:* $M(t) = \sum_{k=0}^\infty e^{tk} \frac{e^{-\lambda}\lambda^k}{k!} = e^{-\lambda} \sum_{k=0}^\infty \frac{(\lambda e^t)^k}{k!} = e^{-\lambda} e^{\lambda e^t} = e^{\lambda(e^t-1)}$

**Exponential$(\lambda)$** (with rate $\lambda$, mean $1/\lambda$):
$$M(t) = \frac{\lambda}{\lambda - t}, \quad t < \lambda \qquad E[X] = \frac{1}{\lambda}, \quad \text{Var} = \frac{1}{\lambda^2}$$

**Normal$(\mu, \sigma^2)$:**
$$M(t) = e^{\mu t + \frac{1}{2}\sigma^2 t^2} \qquad E[X] = \mu, \quad \text{Var} = \sigma^2$$

The Normal MGF is particularly elegant and memorizable. It appears constantly.

### Worked Example

**Problem:** Use the Poisson MGF to derive $E[X]$ and $E[X^2]$ (and hence $\text{Var}(X) = \lambda$).

$M(t) = e^{\lambda(e^t - 1)}$

**First derivative:**
$$M'(t) = e^{\lambda(e^t-1)} \cdot \lambda e^t$$

$$M'(0) = e^0 \cdot \lambda e^0 = \mathbf{\lambda} = E[X] \checkmark$$

**Second derivative** (product rule):
$$M''(t) = \lambda e^t \cdot e^{\lambda(e^t-1)} \cdot \lambda e^t + e^{\lambda(e^t-1)} \cdot \lambda e^t = \lambda^2 e^{2t} e^{\lambda(e^t-1)} + \lambda e^t e^{\lambda(e^t-1)}$$

$$M''(0) = \lambda^2 + \lambda = E[X^2]$$

$$\text{Var}(X) = E[X^2] - (E[X])^2 = (\lambda^2 + \lambda) - \lambda^2 = \mathbf{\lambda} \checkmark$$

Confirmed: for Poisson, mean = variance = $\lambda$.

### Practice Problems

**Problem 1:** For $X \sim \text{Exponential}(\lambda)$ with MGF $M(t) = \frac{\lambda}{\lambda-t}$, find $M'(0)$ and $M''(0)$, then verify $E[X] = 1/\lambda$ and $\text{Var}(X) = 1/\lambda^2$.

**Problem 2:** The MGF of a random variable is $M(t) = e^{3t + 8t^2}$. What distribution does this suggest, and what are the mean and variance?

**Solutions:**

*Problem 1:* $M'(t) = \frac{\lambda}{(\lambda-t)^2}$, so $M'(0) = \frac{\lambda}{\lambda^2} = \frac{1}{\lambda} = E[X]$. ✓
$M''(t) = \frac{2\lambda}{(\lambda-t)^3}$, so $M''(0) = \frac{2}{\lambda^2} = E[X^2]$.
$\text{Var}(X) = \frac{2}{\lambda^2} - \frac{1}{\lambda^2} = \frac{1}{\lambda^2}$. ✓

*Problem 2:* $M(t) = e^{\mu t + \frac{1}{2}\sigma^2 t^2}$ matches Normal with $\mu = 3$ and $\frac{1}{2}\sigma^2 = 8 \Rightarrow \sigma^2 = 16$.
So $X \sim \text{Normal}(3, 16)$: **mean = 3, variance = 16**.

### Key Takeaway

Memorize the five MGFs in the table above — especially Normal ($e^{\mu t + \sigma^2 t^2/2}$) and Poisson ($e^{\lambda(e^t-1)}$). On exams, you'll frequently be given an MGF and asked to identify it or read off the parameters directly.

---

## Lesson 15 — Insurance Mathematics: Deductibles, Policy Limits, and Expected Cost

### Concept Introduction

This lesson is pure applied Exam P material. Real insurance policies almost always include a **deductible** (the insured pays the first $d$ dollars) and/or a **policy limit** (the insurer's maximum payment is $u$). Computing expected payouts under these modifications is one of the most heavily tested Exam P topics.

### Mathematical Foundation

Let $X$ = loss amount. Insurer's payment under various structures:

**Ordinary deductible $d$:** Insurer pays $(X-d)_+ = \max(X-d, 0)$

**Policy limit $u$:** Insurer pays $\min(X, u)$

**Both deductible $d$ and limit $u$:** Insurer pays $\min((X-d)_+, u) = \min(X, d+u) - d$ for $X > d$, and 0 otherwise.

**Key formula — Deductible using the survival function:**

$$E[(X-d)_+] = \int_d^{\infty} S(x)\, dx$$

where $S(x) = P(X > x) = 1 - F(x)$ is the **survival function**.

*Derivation:* Integration by parts on $\int_d^\infty (x-d) f(x)\, dx$ yields this elegant result. It's worth knowing by heart.

**For exponential$(\lambda)$ with mean $\mu = 1/\lambda$:**
$$E[(X-d)_+] = \mu \cdot e^{-d/\mu}$$

**Expected payment with limit $u$ only:**
$$E[\min(X,u)] = \int_0^u S(x)\, dx = E[X] - E[(X-u)_+]$$

### Worked Example

**Problem:** Losses $X$ follow an exponential distribution with mean \$2,000 ($\lambda = 1/2000$). A policy has deductible \$500 and maximum payment (limit) of \$3,000 (so the insurer pays at most \$3,000).

Find the expected payment per loss.

**Setup:** Insurer pays $Y = \min((X-500)_+, 3000)$.

Equivalently: Insurer pays $\min(X, 3500) - \min(X, 500)$.

Using the survival function formula for exponential, $S(x) = e^{-x/2000}$:

**Step 1 — $E[\min(X, 3500)]$:**
$$E[\min(X, 3500)] = \int_0^{3500} e^{-x/2000}\, dx = 2000\bigl[1 - e^{-3500/2000}\bigr] = 2000(1 - e^{-1.75}) \approx 2000(0.8262) = 1652.4$$

**Step 2 — $E[\min(X, 500)]$:**
$$E[\min(X, 500)] = \int_0^{500} e^{-x/2000}\, dx = 2000(1 - e^{-0.25}) \approx 2000(0.2212) = 442.4$$

**Step 3 — Expected payment:**
$$E[Y] = 1652.4 - 442.4 = \mathbf{\$1,210}$$

Without any modification, $E[X] = \$2,000$. The deductible and cap together reduce the expected payout to \$1,210 — the actuary uses this to price the coverage.

### Practice Problems

**Problem 1:** $X \sim \text{Exp}(\text{mean} = 1000)$. Find $E[(X-200)_+]$ using the exponential shortcut.

**Problem 2:** For the same exponential (mean = 1000), find $E[\min(X, 500)]$ using $\int_0^{500} S(x)\, dx$.

**Solutions:**

*Problem 1:* $E[(X-200)_+] = 1000 \cdot e^{-200/1000} = 1000e^{-0.2} \approx \mathbf{819.0}$

*Problem 2:* $\int_0^{500} e^{-x/1000}\, dx = 1000(1 - e^{-0.5}) \approx 1000(0.3935) \approx \mathbf{393.5}$

### Key Takeaway

$E[(X-d)_+] = \int_d^\infty S(x)\,dx$ is the survival-function formula for expected payout with a deductible — memorize it, and for exponential distributions use the shortcut $\mu e^{-d/\mu}$.

---

## Lesson 16 — Joint Distributions: Joint PMF/PDF and Marginals

### Concept Introduction

So far, every random variable has lived in isolation. Real actuarial models involve *multiple* correlated risks: a hurricane causes both property loss and business interruption; a policyholder's age and health both affect mortality. Joint distributions describe how two (or more) random variables behave *together*.

### Mathematical Foundation

**Joint PMF (discrete):** $p(x, y) = P(X = x, Y = y)$

**Joint PDF (continuous):** $f_{X,Y}(x, y)$ such that $\iint f_{X,Y}(x,y)\,dx\,dy = 1$

**Marginal distributions** (recover individual distributions from the joint):

Discrete: $p_X(x) = \sum_y p(x, y)$ (sum over all $y$)

Continuous: $f_X(x) = \int_{-\infty}^{\infty} f_{X,Y}(x,y)\, dy$ (integrate out $y$)

**Independence:** $X$ and $Y$ are independent if and only if:
$$f_{X,Y}(x, y) = f_X(x) \cdot f_Y(y) \quad \text{for all } x, y$$

**Expected value of a function of two variables:**
$$E[g(X,Y)] = \iint g(x,y)\, f_{X,Y}(x,y)\, dx\, dy$$

### Worked Example

**Problem:** $(X, Y)$ has joint PDF $f(x,y) = \frac{3}{2}(x^2 + y^2)$ for $0 \le x \le 1$, $0 \le y \le 1$ (and 0 elsewhere).

**(a)** Verify this is a valid PDF.
**(b)** Find the marginal PDF of $X$.
**(c)** Are $X$ and $Y$ independent?

**Part (a):**
$$\int_0^1 \int_0^1 \frac{3}{2}(x^2+y^2)\,dx\,dy = \frac{3}{2}\int_0^1 \left[\frac{x^3}{3}+xy^2\right]_0^1 dy = \frac{3}{2}\int_0^1 \left(\frac{1}{3}+y^2\right)dy$$
$$= \frac{3}{2}\left[\frac{y}{3}+\frac{y^3}{3}\right]_0^1 = \frac{3}{2} \cdot \frac{2}{3} = 1 \checkmark$$

**Part (b):**
$$f_X(x) = \int_0^1 \frac{3}{2}(x^2+y^2)\,dy = \frac{3}{2}\left[x^2 y + \frac{y^3}{3}\right]_0^1 = \frac{3}{2}\left(x^2 + \frac{1}{3}\right)$$

By symmetry, $f_Y(y) = \frac{3}{2}(y^2 + \frac{1}{3})$.

**Part (c):** Check whether $f_{X,Y}(x,y) = f_X(x) \cdot f_Y(y)$:
$$f_X(x) \cdot f_Y(y) = \frac{3}{2}\left(x^2+\frac{1}{3}\right) \cdot \frac{3}{2}\left(y^2+\frac{1}{3}\right) \ne \frac{3}{2}(x^2+y^2)$$

**Not independent.** (You can see why intuitively: knowing $X$ is small shifts our belief about $Y$, since the joint PDF depends on both together in a way that can't factor.)

### Practice Problems

**Problem 1:** A discrete joint distribution has $p(1,1)=0.2$, $p(1,2)=0.3$, $p(2,1)=0.1$, $p(2,2)=0.4$.
Find the marginal PMFs $p_X(x)$ and $p_Y(y)$.

**Problem 2:** Joint PDF $f(x,y) = 6xy$ for $0 \le x \le 1$, $0 \le y \le 1$, $x+y \le 1$... Actually, for simplicity: $f(x,y) = 2$ for $0 \le x \le y \le 1$. Find $f_X(x)$.

**Solutions:**

*Problem 1:*
$p_X(1) = 0.2+0.3 = 0.5$; $p_X(2) = 0.1+0.4 = 0.5$.
$p_Y(1) = 0.2+0.1 = 0.3$; $p_Y(2) = 0.3+0.4 = 0.7$.

*Problem 2:* For fixed $x \in [0,1]$, $y$ ranges from $x$ to $1$:
$f_X(x) = \int_x^1 2\, dy = 2(1-x)$, for $0 \le x \le 1$.

### Key Takeaway

Get marginals by integrating (or summing) out the *other* variable; check independence by verifying the joint equals the product of the marginals — if it doesn't factor, the variables are dependent.

---

## Lesson 17 — Covariance and Correlation

### Concept Introduction

Two risks moving together is a fundamental actuarial concern. If two investments both crash at once, your portfolio is far more volatile than if they're independent. **Covariance** measures whether two variables move together; **correlation** normalizes this to a [-1, 1] scale.

### Mathematical Foundation

**Covariance:**
$$\text{Cov}(X, Y) = E[XY] - E[X]\,E[Y]$$

*Also:* $\text{Cov}(X,Y) = E[(X-\mu_X)(Y-\mu_Y)]$, but the formula above is almost always easier.

**Correlation:**
$$\rho_{X,Y} = \frac{\text{Cov}(X,Y)}{\sigma_X \cdot \sigma_Y}, \qquad -1 \le \rho \le 1$$

**Variance of a sum:**
$$\text{Var}(X + Y) = \text{Var}(X) + \text{Var}(Y) + 2\,\text{Cov}(X, Y)$$

More generally:
$$\text{Var}(aX + bY) = a^2\text{Var}(X) + b^2\text{Var}(Y) + 2ab\,\text{Cov}(X, Y)$$

**Key facts:**
- $\text{Cov}(X, X) = \text{Var}(X)$
- If $X, Y$ are independent: $\text{Cov}(X,Y) = 0$ (because $E[XY] = E[X]E[Y]$)
- **Converse is FALSE:** $\text{Cov}(X,Y) = 0$ does NOT imply independence in general

**Finding $E[XY]$ from a joint distribution:**
$$E[XY] = \sum_{x,y} xy \cdot p(x,y) \quad \text{(discrete)} \quad \text{or} \quad \iint xy\,f(x,y)\,dx\,dy \quad \text{(continuous)}$$

### Worked Example

**Problem:** Using the discrete joint distribution from Lesson 16 Practice Problem 1:

| | $Y=1$ | $Y=2$ |
|---|---|---|
| $X=1$ | 0.2 | 0.3 |
| $X=2$ | 0.1 | 0.4 |

Find $\text{Cov}(X, Y)$ and $\rho$.

**Step 1 — Marginals and means:**
$p_X$: $P(X=1) = 0.5$, $P(X=2) = 0.5$ → $E[X] = 1.5$, $E[X^2] = 0.5(1)+0.5(4) = 2.5$, $\text{Var}(X) = 2.5 - 2.25 = 0.25$

$p_Y$: $P(Y=1) = 0.3$, $P(Y=2) = 0.7$ → $E[Y] = 0.3+1.4 = 1.7$, $E[Y^2] = 0.3(1)+0.7(4) = 3.1$, $\text{Var}(Y) = 3.1 - 2.89 = 0.21$

**Step 2 — $E[XY]$:**
$$E[XY] = 1\cdot1\cdot(0.2) + 1\cdot2\cdot(0.3) + 2\cdot1\cdot(0.1) + 2\cdot2\cdot(0.4) = 0.2 + 0.6 + 0.2 + 1.6 = 2.6$$

**Step 3 — Covariance:**
$$\text{Cov}(X,Y) = E[XY] - E[X]E[Y] = 2.6 - 1.5 \times 1.7 = 2.6 - 2.55 = \mathbf{0.05}$$

Positive: when $X$ is large, $Y$ tends to be large too (which we can see: $P(X=2, Y=2) = 0.4$ dominates).

**Step 4 — Correlation:**
$$\rho = \frac{0.05}{\sqrt{0.25} \cdot \sqrt{0.21}} = \frac{0.05}{0.5 \times 0.458} = \frac{0.05}{0.229} \approx \mathbf{0.218}$$

Mild positive correlation.

### Practice Problems

**Problem 1:** $X$ and $Y$ are independent with $\text{Var}(X) = 4$ and $\text{Var}(Y) = 9$.
Find $\text{Var}(2X - 3Y)$.

**Problem 2:** $\text{Cov}(X, Y) = 6$, $\sigma_X = 3$, $\sigma_Y = 4$.
Find $\rho$.

**Solutions:**

*Problem 1:* Independent means $\text{Cov}(X,Y) = 0$.
$\text{Var}(2X - 3Y) = 4(4) + 9(9) + 0 = 16 + 81 = \mathbf{97}$.

*Problem 2:* $\rho = 6/(3 \times 4) = \mathbf{0.5}$.

### Key Takeaway

$\text{Cov}(X,Y) = E[XY] - E[X]E[Y]$ and $\text{Var}(X+Y) = \text{Var}(X) + \text{Var}(Y) + 2\text{Cov}(X,Y)$ — the "+2Cov" term is the piece most students forget, and it's the piece that costs you points.

---

## Lesson 18 — Conditional Distributions and Conditional Expectation

### Concept Introduction

Lesson 3 gave us conditional probability: $P(A|B)$. Now we extend this to full distributions. Given that $Y = y$, what does the distribution of $X$ look like? And what is $E[X|Y=y]$, the expected value of $X$ given what we know about $Y$?

This is how actuaries model: "given this policyholder is 60 years old and a smoker, what's the expected claim?" — the age and health status condition the distribution of loss.

### Mathematical Foundation

**Conditional PDF:**
$$f_{X|Y}(x|y) = \frac{f_{X,Y}(x,y)}{f_Y(y)}, \qquad f_Y(y) > 0$$

This is a valid PDF in $x$ (integrates to 1 for each fixed $y$).

**Conditional expectation:**
$$E[X|Y=y] = \int x\, f_{X|Y}(x|y)\, dx \quad \text{(continuous)}$$
$$E[X|Y=y] = \sum_x x\, p_{X|Y}(x|y) \quad \text{(discrete)}$$

**Important:** $E[X|Y]$ (without fixing the value $y$) is itself a **random variable** — it's a function of $Y$. Since $Y$ is random, so is $E[X|Y]$.

**Conditional variance:**
$$\text{Var}(X|Y=y) = E[X^2|Y=y] - \bigl(E[X|Y=y]\bigr)^2$$

### Worked Example

**Problem:** Joint PDF $f(x,y) = \frac{3}{2}(x^2+y^2)$ on $[0,1]\times[0,1]$ (from Lesson 16).
Find $f_{X|Y}(x|y)$ and $E[X|Y=y]$.

**Step 1 — Marginal $f_Y(y)$** (by symmetry with Lesson 16 result):
$$f_Y(y) = \frac{3}{2}\left(y^2 + \frac{1}{3}\right)$$

**Step 2 — Conditional PDF:**
$$f_{X|Y}(x|y) = \frac{\frac{3}{2}(x^2+y^2)}{\frac{3}{2}(y^2+\frac{1}{3})} = \frac{x^2+y^2}{y^2 + \frac{1}{3}}, \qquad x \in [0,1]$$

**Step 3 — Conditional expectation:**
$$E[X|Y=y] = \int_0^1 x \cdot \frac{x^2+y^2}{y^2+\frac{1}{3}}\, dx = \frac{1}{y^2+\frac{1}{3}} \int_0^1 (x^3 + xy^2)\, dx$$

$$= \frac{1}{y^2+\frac{1}{3}} \left[\frac{x^4}{4} + \frac{x^2 y^2}{2}\right]_0^1 = \frac{\frac{1}{4} + \frac{y^2}{2}}{y^2 + \frac{1}{3}}$$

This is a function of $y$ — as expected. If $y$ is large, $E[X|Y=y]$ changes accordingly (reflecting the dependence between $X$ and $Y$).

### Practice Problems

**Problem 1:** Joint PMF: $p(1,1)=0.2$, $p(1,2)=0.3$, $p(2,1)=0.1$, $p(2,2)=0.4$.
Find $p_{X|Y}(x|Y=2)$ and $E[X|Y=2]$.

**Problem 2:** If $X$ and $Y$ are independent, what is $E[X|Y=y]$?

**Solutions:**

*Problem 1:* $f_Y(2) = P(Y=2) = 0.3 + 0.4 = 0.7$.
$p_{X|Y}(1|2) = 0.3/0.7 \approx 0.429$; $p_{X|Y}(2|2) = 0.4/0.7 \approx 0.571$.
$E[X|Y=2] = 1(0.429)+2(0.571) = 0.429+1.143 = \mathbf{1.571}$.

*Problem 2:* If independent, $f_{X|Y}(x|y) = f_X(x)$, so $E[X|Y=y] = E[X]$. Knowing $Y$ tells you nothing.

### Key Takeaway

Conditional expectation $E[X|Y=y]$ is computed just like a regular expectation, but using the conditional PDF/PMF — and the result is a function of $y$, which becomes a random variable $E[X|Y]$ when $y$ is itself random.

---

## Lesson 19 — Law of Total Expectation and Law of Total Variance

### Concept Introduction

These two laws are the **bridge** between conditional and unconditional reasoning. They let you break a complex random variable into pieces — condition on a simpler variable, work out each piece, then reassemble. Heavily tested on Exam P; also essential for Exam MAS-I (credibility theory).

### Mathematical Foundation

**Law of Total Expectation (LTE):**
$$E[X] = E\bigl[E[X|Y]\bigr]$$

In words: average the conditional expectations over all possible values of $Y$.

*Proof sketch:* $E[E[X|Y]] = \int E[X|Y=y]\, f_Y(y)\, dy = \int \int x\, f_{X|Y}(x|y)\, dx\, f_Y(y)\, dy = \int\int x\, f_{X,Y}(x,y)\, dx\, dy = E[X]$. ✓

**Law of Total Variance (LTV):**
$$\text{Var}(X) = E[\text{Var}(X|Y)] + \text{Var}(E[X|Y])$$

In words: total variance = average of conditional variances + variance of conditional means.

The first term captures "within-group" variation; the second captures "between-group" variation. This decomposition appears everywhere in credibility theory.

### Worked Example

**Problem (Compound distribution):** A portfolio has $N$ claims in a year, where $N \sim \text{Poisson}(\lambda = 5)$. Each individual claim size $C_i$ has mean \$2,000 and variance \$1,000,000. All $C_i$ are independent of each other and of $N$.

Total claim: $S = C_1 + C_2 + \cdots + C_N$.

Find $E[S]$ and $\text{Var}(S)$.

**Using LTE to find $E[S]$:**

Condition on $N$: given $N=n$, $S = C_1 + \cdots + C_n$, so $E[S|N=n] = n \cdot E[C] = 2000n$.

Therefore $E[S|N] = 2000N$ (a random variable).

$$E[S] = E[E[S|N]] = E[2000N] = 2000\,E[N] = 2000 \times 5 = \mathbf{\$10,000}$$

**Using LTV to find $\text{Var}(S)$:**

$\text{Var}(S|N=n) = n \cdot \text{Var}(C) = 1{,}000{,}000n$, so $\text{Var}(S|N) = 1{,}000{,}000N$.

$E[S|N] = 2000N$, so $\text{Var}(E[S|N]) = \text{Var}(2000N) = 2000^2 \text{Var}(N) = 4{,}000{,}000 \times 5 = 20{,}000{,}000$.

$$\text{Var}(S) = E[\text{Var}(S|N)] + \text{Var}(E[S|N])$$
$$= E[1{,}000{,}000 N] + 20{,}000{,}000$$
$$= 1{,}000{,}000 \times E[N] + 20{,}000{,}000$$
$$= 5{,}000{,}000 + 20{,}000{,}000 = \mathbf{25{,}000{,}000}$$

So $\text{SD}(S) = \sqrt{25,000,000} = \$5,000$.

**General formula for compound distributions** (worth memorizing):
$$E[S] = E[N]\cdot E[C], \qquad \text{Var}(S) = E[N]\cdot\text{Var}(C) + \text{Var}(N)\cdot(E[C])^2$$

For Poisson $N$: $E[N] = \text{Var}(N) = \lambda$, which simplifies things further.

### Practice Problems

**Problem 1:** $N \sim \text{Poisson}(3)$. Each claim has mean 500 and variance 250,000.
Find $E[S]$ and $\text{Var}(S)$.

**Problem 2:** A fair die is rolled; result is $Y$. Then $X|Y=y \sim \text{Uniform}(0, y)$.
Find $E[X]$ using LTE.

**Solutions:**

*Problem 1:* $E[S] = 3 \times 500 = \mathbf{1,500}$.
$\text{Var}(S) = 3(250{,}000) + 3(250{,}000) = 750{,}000 + 750{,}000 = \mathbf{1,500,000}$.
(For Poisson, $E[N] = \text{Var}(N)$, so both terms involve the same 750,000.)

*Problem 2:* $E[X|Y=y] = y/2$ (midpoint of Uniform(0,y)).
$E[X] = E[Y/2] = \frac{1}{2}E[Y]$.
$E[Y] = (1+2+3+4+5+6)/6 = 3.5$.
$E[X] = \mathbf{1.75}$.

### Key Takeaway

LTE: $E[X] = E[E[X|Y]]$ — condition, compute, average. LTV adds the variance of the conditional means on top of the average conditional variance. Together, these let you break hierarchical models (random number of random claims) into manageable pieces.

---

## Lesson 20 — Sums of Random Variables and the Central Limit Theorem

### Concept Introduction

An insurer doesn't care about one claim — it cares about *total* claims across thousands of policies. The **Central Limit Theorem (CLT)** is the reason actuaries can model aggregate losses with the normal distribution even when individual claims are exponential, lognormal, or otherwise non-normal. It is arguably the most practically important theorem in all of probability.

### Mathematical Foundation

Let $X_1, X_2, \ldots, X_n$ be i.i.d. (independent, identically distributed) with mean $\mu$ and variance $\sigma^2$.

Define $S_n = X_1 + X_2 + \cdots + X_n$ (the sum).

**Exact results (no approximation needed):**
$$E[S_n] = n\mu \qquad \text{Var}(S_n) = n\sigma^2 \qquad \text{SD}(S_n) = \sigma\sqrt{n}$$

**MGF of sum (independent r.v.s):**
$$M_{S_n}(t) = \bigl[M_X(t)\bigr]^n$$

**Central Limit Theorem:**

For large $n$, regardless of the shape of the original distribution:
$$S_n \approx \text{Normal}(n\mu,\; n\sigma^2)$$

Standardized:
$$Z = \frac{S_n - n\mu}{\sigma\sqrt{n}} \xrightarrow{d} \text{Normal}(0,1)$$

**Rule of thumb:** CLT is a good approximation for $n \ge 30$ in most actuarial applications; less when the original distribution is very skewed.

**Sample mean $\bar{X} = S_n / n$:**
$$E[\bar{X}] = \mu \qquad \text{Var}(\bar{X}) = \frac{\sigma^2}{n} \qquad \bar{X} \approx \text{Normal}\!\left(\mu, \frac{\sigma^2}{n}\right)$$

As $n \to \infty$, $\bar{X} \to \mu$ (Law of Large Numbers) and the variance shrinks to zero.

### Worked Example

**Problem:** An insurer's portfolio has 100 independent policies. Each policy's annual claim $X_i$ has mean \$3,000 and standard deviation \$1,200.

**(a)** Find the mean and standard deviation of total claims $S = \sum_{i=1}^{100} X_i$.

**(b)** Approximate $P(S > \$320,000)$.

**(c)** Find the 95th percentile of $S$.

**Part (a):**
$$E[S] = 100 \times 3000 = \mathbf{\$300,000}$$
$$\text{SD}(S) = 1200\sqrt{100} = 1200 \times 10 = \mathbf{\$12,000}$$

**Part (b):** By CLT, $S \approx \text{Normal}(300000, 12000^2)$.

$$Z = \frac{320000 - 300000}{12000} = \frac{20000}{12000} = 1.67$$

$$P(S > 320000) = P(Z > 1.67) = 1 - \Phi(1.67) \approx 1 - 0.9525 = \mathbf{0.0475} \approx 4.75\%$$

**Part (c):** 95th percentile means $P(S \le s) = 0.95$, so $Z_{0.95} = 1.645$.

$$s = \mu + Z_{0.95} \cdot \sigma = 300000 + 1.645 \times 12000 = 300000 + 19740 = \mathbf{\$319,740}$$

The insurer needs to hold roughly \$319,740 to cover claims with 95% confidence.

### Practice Problems

**Problem 1:** 64 independent claims, each with mean 500 and SD 400.
Find $P(\bar{X} > 550)$ (probability the sample mean exceeds 550).

**Problem 2:** 200 independent Poisson(3) claims. Approximate $P(S > 620)$.

**Solutions:**

*Problem 1:* $\bar{X} \approx \text{Normal}(500,\; 400^2/64) = \text{Normal}(500, 2500)$, so $\text{SD}(\bar{X}) = 50$.
$Z = (550-500)/50 = 1$. $P(\bar{X} > 550) = P(Z>1) \approx \mathbf{0.1587}$.

*Problem 2:* Each Poisson(3): mean = 3, Var = 3.
$E[S] = 600$, $\text{Var}(S) = 600$, $\text{SD}(S) = \sqrt{600} \approx 24.49$.
$Z = (620-600)/24.49 \approx 0.816$. $P(S>620) = 1 - \Phi(0.816) \approx 1 - 0.793 = \mathbf{0.207}$.

### Key Takeaway

$S_n \approx \text{Normal}(n\mu, n\sigma^2)$ for large $n$ — always standardize with $Z = (S - n\mu)/(\sigma\sqrt{n})$, then use the standard normal table. This is how actuaries price aggregate coverage and set capital requirements.

---

## Summary: Lessons 11–20

| Lesson | Topic | Core Formula |
|---|---|---|
| 11 | Expected value & variance | $\text{Var}(X) = E[X^2] - (E[X])^2$ |
| 12 | LOTUS | $E[g(X)] = \int g(x)\,f(x)\,dx$ |
| 13 | MGF definition | $M(t) = E[e^{tX}]$; $M^{(n)}(0) = E[X^n]$ |
| 14 | MGFs of distributions | Normal: $e^{\mu t + \sigma^2 t^2/2}$; Poisson: $e^{\lambda(e^t-1)}$ |
| 15 | Deductibles & limits | $E[(X-d)_+] = \int_d^\infty S(x)\,dx$ |
| 16 | Joint distributions | Marginal: integrate out the other variable |
| 17 | Covariance & correlation | $\text{Cov}=E[XY]-E[X]E[Y]$; $\text{Var}(X+Y)$ adds 2Cov |
| 18 | Conditional expectation | $f_{X\|Y}=f_{X,Y}/f_Y$; $E[X\|Y]$ is a r.v. |
| 19 | LTE & LTV | $E[X]=E[E[X\|Y]]$; $\text{Var}(X)=E[\text{Var}]+\text{Var}(E)$ |
| 20 | CLT & sums | $Z=(S-n\mu)/(\sigma\sqrt{n})\to N(0,1)$ |

**Next block (Lessons 21–30):** Introduction to Financial Mathematics — time value of money, interest rates, annuities, and bond pricing (Exam FM core content).
