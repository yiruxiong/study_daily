# Lessons 21–30: Phase 0 Finale & the Three-Exam Rotation Begins

*Part of the 8-month Actuarial Study Plan — see `Actuarial_Curriculum_Syllabus.md`.*

Lessons 21–24 complete Phase 0 (Foundations). From Lesson 25 onward, the plan rotates daily through the three exams: **Exam 1 (Probability) → Exam 2 (Financial Mathematics) → MAS-I (Statistics)**, so all three subjects develop in parallel.

---

## Lesson 21 — Variance and Standard Deviation of a Discrete Random Variable

**Date:** 2026-08-05

### 1. Concept Introduction

Yesterday's expected value tells an insurer its break-even price. But two portfolios with identical means can be wildly different businesses: one pays out \$280 per policy like clockwork; the other pays \$0 on most policies and \$10,000 occasionally. **Variance** and its square root, the **standard deviation**, measure that spread — and spread is what capital reserves, risk loadings, and reinsurance exist to manage.

### 2. Mathematical Foundation

**Definition.** With $\mu = E[X]$:

$$\text{Var}(X) = E[(X-\mu)^2] = \sum_x (x-\mu)^2\,p(x)$$

**Computational formula (use this one in practice):**

$$\text{Var}(X) = E[X^2] - (E[X])^2$$

*Derivation:* $E[(X-\mu)^2] = E[X^2 - 2\mu X + \mu^2] = E[X^2] - 2\mu\,E[X] + \mu^2 = E[X^2] - \mu^2$. ✓

**Standard deviation:** $\sigma = \sqrt{\text{Var}(X)}$ — same units as $X$ (dollars, claims), which makes it interpretable where variance (dollars²) is not.

**Properties:**

- $\text{Var}(X) \ge 0$, with equality iff $X$ is constant.
- **Shift/scale rule:** $\text{Var}(aX + b) = a^2\,\text{Var}(X)$ — adding a constant $b$ moves the distribution but doesn't change spread; scaling by $a$ scales the SD by $|a|$.
- $\text{Var}(c) = 0$ for a constant.
- **Coefficient of variation** $\text{CV} = \sigma/\mu$: unit-free spread, used to compare riskiness across portfolios of different sizes.

### 3. Worked Examples

**Example 1 — The Lesson 20 policy.**
Loss $X$: $P(0)=0.90$, $P(1000)=0.08$, $P(10000)=0.02$; we found $E[X] = 280$.

$$E[X^2] = 0^2(0.90) + 1000^2(0.08) + 10000^2(0.02) = 80{,}000 + 2{,}000{,}000 = 2{,}080{,}000$$
$$\text{Var}(X) = 2{,}080{,}000 - 280^2 = 2{,}080{,}000 - 78{,}400 = \mathbf{2{,}001{,}600}$$
$$\sigma = \sqrt{2{,}001{,}600} \approx \mathbf{\$1{,}414.78}$$

The SD is five times the mean ($\text{CV} \approx 5.05$) — the signature of a rare-but-large-loss risk. Pricing at \$280 covers the *average*; the \$1,415 spread is why the insurer holds capital.

**Example 2 — Fair die.**
$E[X] = 3.5$, $E[X^2] = 91/6$ (Lesson 20). So
$$\text{Var}(X) = \frac{91}{6} - \frac{49}{4} = \frac{182 - 147}{12} = \frac{35}{12} \approx \mathbf{2.9167}, \qquad \sigma \approx \mathbf{1.7078}$$

**Example 3 — Shift/scale.**
If claim costs next year are $Y = 2X + 3$ where $\text{Var}(X) = 35/12$:
$$\text{Var}(Y) = 4 \times \frac{35}{12} = \frac{35}{3} \approx \mathbf{11.667}$$
The "+3" contributes nothing to the variance.

### 4. Practice Problems

**Problem 1.** Claim count $N$: $p(0)=0.5$, $p(1)=0.3$, $p(2)=0.15$, $p(3)=0.05$ (Lesson 20: $E[N]=0.75$, $E[N^2]=1.35$). Find $\text{Var}(N)$ and $\sigma_N$.

**Problem 2.** For $X \sim \text{Bernoulli}(p)$, show $\text{Var}(X) = p(1-p)$, and find the $p$ that maximizes it.

**Problem 3.** $p(1)=0.3$, $p(2)=0.5$, $p(3)=0.2$. Find $E[X]$, $\text{Var}(X)$, $\sigma$.

**Problem 4.** Using Problem 3's $X$, find $\text{Var}(3X - 5)$.

**Problem 5.** Compute the coefficient of variation for Example 1's loss and for Problem 3's $X$. Which is "riskier" per unit of mean?

---

### Solutions

**Problem 1.** $\text{Var}(N) = 1.35 - 0.75^2 = 1.35 - 0.5625 = \mathbf{0.7875}$; $\sigma_N \approx \mathbf{0.8874}$.

**Problem 2.** $E[X] = p$, $E[X^2] = p$ (since $X^2 = X$). $\text{Var} = p - p^2 = \mathbf{p(1-p)}$, maximized at $p = \mathbf{1/2}$ (value $1/4$) — a 50/50 event is the most unpredictable.

**Problem 3.** $E[X] = 0.3 + 1.0 + 0.6 = \mathbf{1.9}$. $E[X^2] = 0.3 + 2.0 + 1.8 = 4.1$.
$\text{Var} = 4.1 - 3.61 = \mathbf{0.49}$; $\sigma = \mathbf{0.7}$.

**Problem 4.** $9 \times 0.49 = \mathbf{4.41}$.

**Problem 5.** Example 1: $1414.78/280 \approx \mathbf{5.05}$. Problem 3: $0.7/1.9 \approx \mathbf{0.368}$. The insurance loss is vastly riskier relative to its mean — low-frequency/high-severity vs. a tame, concentrated distribution.

### 5. Key Takeaway

Compute $E[X]$, then $E[X^2]$, then $\text{Var}(X) = E[X^2] - (E[X])^2$; remember $\text{Var}(aX+b) = a^2\text{Var}(X)$ — shifts don't spread, and scales act *squared*.

---

## Lesson 22 — Probability Density Functions (PDFs) for Continuous Random Variables

**Date:** 2026-08-05

### 1. Concept Introduction

Loss sizes, waiting times, interest rates — the continuous quantities of actuarial work — can't be described by a PMF, because every individual point has probability zero. Instead, a continuous r.v. carries a **density**: a curve whose *area* over an interval gives the probability of landing there. Here is where your integration work from Lessons 8–10 pays off: probability for continuous r.v.s *is* integration.

### 2. Mathematical Foundation

**Definition.** $f(x)$ is the PDF of $X$ if for all $a \le b$:

$$P(a \le X \le b) = \int_a^b f(x)\,dx$$

**Validity requirements:**
1. $f(x) \ge 0$ everywhere
2. $\int_{-\infty}^{\infty} f(x)\,dx = 1$

**Crucial differences from PMFs:**
- $f(x)$ is *not* a probability — it can exceed 1 (only areas are probabilities).
- $P(X = a) = 0$ for every point, so endpoints don't matter: $P(a < X < b) = P(a \le X \le b)$. (Contrast with the discrete endpoint traps of Lesson 19.)

**CDF connection:**

$$F(x) = P(X \le x) = \int_{-\infty}^{x} f(t)\,dt \qquad \Longleftrightarrow \qquad f(x) = F'(x)$$

The CDF of a continuous r.v. is a smooth ramp (no jumps); the density is its slope.

**Survival function** (used constantly in insurance): $S(x) = P(X > x) = 1 - F(x)$.

### 3. Worked Examples

**Example 1 — Find the constant, compute a probability, build the CDF.**
Suppose a loss (in \$1,000s) has $f(x) = c\,x^2$ on $[0, 2]$, 0 elsewhere.

**Normalize:** $\int_0^2 c x^2\,dx = c \cdot \frac{8}{3} = 1 \Rightarrow c = \mathbf{3/8}$.

**Probability:** $P(1 \le X \le 2) = \int_1^2 \frac{3}{8}x^2\,dx = \frac{1}{8}\left[x^3\right]_1^2 = \frac{8-1}{8} = \mathbf{7/8}$.

**CDF:** for $0 \le x \le 2$: $F(x) = \int_0^x \frac{3}{8}t^2\,dt = \mathbf{x^3/8}$ (0 below, 1 above). Check: $F(2) = 1$ ✓, $F' = 3x^2/8 = f$ ✓.

**Example 2 — Exponential density (the workhorse).**
$f(x) = 0.5\,e^{-0.5x}$ for $x \ge 0$. Valid? $\int_0^\infty 0.5e^{-0.5x}\,dx = \left[-e^{-0.5x}\right]_0^\infty = 1$ ✓ (an improper integral — Lesson 10).

$$P(X > 2) = \int_2^\infty 0.5e^{-0.5x}\,dx = e^{-1} \approx \mathbf{0.3679}$$

**Example 3 — Uniform density.**
$X$ uniform on $[0, 10]$: $f(x) = 1/10$ there. $P(3 < X < 7) = \frac{7-3}{10} = \mathbf{0.4}$. Uniform probability is just length over total length.

### 4. Practice Problems

**Problem 1.** $f(x) = c\,x$ on $[0,4]$. Find $c$, then $P(X \le 2)$.

**Problem 2.** A r.v. has CDF $F(x) = x^3/8$ on $[0,2]$. Find the PDF and $P(X > 1)$.

**Problem 3.** $f(x) = 3x^2$ on $[0,1]$. Find the median (the $m$ with $F(m) = 0.5$).

**Problem 4.** Is $g(x) = 1 + x$ on $[-1, 0]$ a valid PDF? If not, find the constant $k$ that makes $k(1+x)$ valid.

**Problem 5.** For the exponential $f(x) = 0.5e^{-0.5x}$, write the survival function $S(x)$ and compute $P(1 < X < 3)$.

---

### Solutions

**Problem 1.** $c \int_0^4 x\,dx = 8c = 1 \Rightarrow c = \mathbf{1/8}$. $P(X\le 2) = \int_0^2 \frac{x}{8}dx = \frac{4}{16} = \mathbf{0.25}$.

**Problem 2.** $f(x) = F'(x) = \mathbf{3x^2/8}$ on $[0,2]$. $P(X>1) = 1 - F(1) = 1 - 1/8 = \mathbf{7/8}$.

**Problem 3.** $F(x) = x^3$; $m^3 = 0.5 \Rightarrow m = 2^{-1/3} \approx \mathbf{0.7937}$.

**Problem 4.** $\int_{-1}^0 (1+x)\,dx = \left[x + \tfrac{x^2}{2}\right]_{-1}^0 = 0 - (-\tfrac12) = \tfrac12 \ne 1$: **not valid**. Take $k = \mathbf{2}$.

**Problem 5.** $S(x) = e^{-0.5x}$. $P(1<X<3) = S(1) - S(3) = e^{-0.5} - e^{-1.5} \approx 0.6065 - 0.2231 = \mathbf{0.3834}$.

### 5. Key Takeaway

For continuous r.v.s, probability is area: $P(a\le X\le b) = \int_a^b f$, the CDF is the accumulated area with $f = F'$, individual points carry zero probability — and always check $f \ge 0$ and total area 1.

---

## Lesson 23 — Expectation and Variance of a Continuous Random Variable

**Date:** 2026-08-05

### 1. Concept Introduction

Same concepts as Lessons 20–21, new machinery: sums become integrals. The expected value is still the balance point and the pure premium; the variance is still the spread. Today we also derive the mean/variance of the two most-used continuous families — **uniform** and **exponential** — results you'll use hundreds of times before exam day.

### 2. Mathematical Foundation

**Expectation:**

$$E[X] = \int_{-\infty}^{\infty} x\,f(x)\,dx \qquad E[g(X)] = \int_{-\infty}^{\infty} g(x)\,f(x)\,dx$$

**Variance (same computational formula):**

$$\text{Var}(X) = E[X^2] - (E[X])^2, \qquad E[X^2] = \int x^2 f(x)\,dx$$

All Lesson 20–21 properties carry over unchanged: linearity of $E$, $\text{Var}(aX+b) = a^2\text{Var}(X)$.

**Uniform on $[a,b]$** ($f = \frac{1}{b-a}$):

$$E[X] = \frac{a+b}{2} \qquad \text{Var}(X) = \frac{(b-a)^2}{12}$$

*Derivation of the mean:* $\int_a^b \frac{x}{b-a}dx = \frac{b^2-a^2}{2(b-a)} = \frac{a+b}{2}$ — the midpoint, as symmetry demands. (The variance takes one more integral; try it once, then memorize.)

**Exponential with rate $\lambda$** ($f = \lambda e^{-\lambda x}$, $x \ge 0$):

$$E[X] = \frac{1}{\lambda} \qquad \text{Var}(X) = \frac{1}{\lambda^2} \qquad (\text{so } \sigma = \text{mean — always, for exponentials})$$

*Derivation of the mean:* integration by parts, $\int_0^\infty x\lambda e^{-\lambda x}dx = \left[-xe^{-\lambda x}\right]_0^\infty + \int_0^\infty e^{-\lambda x}dx = 0 + \frac{1}{\lambda}$.

### 3. Worked Examples

**Example 1 — Polynomial density.**
$f(x) = 3x^2$ on $[0,1]$.

$$E[X] = \int_0^1 3x^3\,dx = \frac{3}{4} = \mathbf{0.75} \qquad E[X^2] = \int_0^1 3x^4\,dx = \frac{3}{5} = 0.6$$
$$\text{Var}(X) = 0.6 - 0.5625 = \mathbf{0.0375}, \qquad \sigma \approx \mathbf{0.1936}$$

Note $E[X] = 0.75 >$ median $0.7937$? No — check: median was $0.7937 > 0.75$. The density piles mass near 1, dragging the median above the mean here; for right-skewed *loss* distributions the usual pattern is mean > median. Always compute rather than assume.

**Example 2 — Uniform loss.**
A loss is uniform on $[0, 5000]$.

$$E[X] = 2500 \qquad \text{Var}(X) = \frac{5000^2}{12} \approx 2{,}083{,}333 \qquad \sigma \approx \mathbf{\$1{,}443.38}$$

**Example 3 — Exponential loss, transformed.**
Claim size $X$ is exponential with mean \$800 ($\lambda = 1/800$). Next year's claims include 10% inflation and a \$25 handling fee: $Y = 1.1X + 25$.

$$E[Y] = 1.1(800) + 25 = \mathbf{\$905} \qquad \text{Var}(Y) = 1.21 \times 800^2 = \mathbf{774{,}400} \qquad \sigma_Y = 1.1 \times 800 = \$880$$

### 4. Practice Problems

**Problem 1.** $f(x) = x/8$ on $[0,4]$. Find $E[X]$, $E[X^2]$, $\text{Var}(X)$.

**Problem 2.** $f(x) = 2x$ on $[0,1]$. Find $E[X]$ and $\text{Var}(X)$.

**Problem 3.** Repair times are uniform on $[10, 30]$ days. Find the mean, variance, and $P(X > 25)$.

**Problem 4.** Claim severity is exponential with mean \$1,000. Find $\text{Var}(X)$, and $P(X > 1500)$.

**Problem 5.** For Problem 4's severity, the insurer's cost is $Y = X + 50$ (fixed adjuster fee). Find $E[Y]$, $\sigma_Y$, and the CV of $Y$ vs. the CV of $X$.

---

### Solutions

**Problem 1.** $E[X] = \int_0^4 \frac{x^2}{8}dx = \frac{64}{24} = \mathbf{8/3 \approx 2.667}$. $E[X^2] = \int_0^4 \frac{x^3}{8}dx = \frac{256}{32} = \mathbf{8}$.
$\text{Var} = 8 - 64/9 = \mathbf{8/9 \approx 0.889}$.

**Problem 2.** $E[X] = \int_0^1 2x^2 dx = \mathbf{2/3}$. $E[X^2] = \int_0^1 2x^3 dx = 1/2$. $\text{Var} = \frac12 - \frac49 = \mathbf{1/18 \approx 0.0556}$.

**Problem 3.** Mean $= \mathbf{20}$; Var $= 400/12 \approx \mathbf{33.33}$; $P(X>25) = 5/20 = \mathbf{0.25}$.

**Problem 4.** $\text{Var} = 1000^2 = \mathbf{10^6}$. $P(X>1500) = e^{-1.5} \approx \mathbf{0.2231}$.

**Problem 5.** $E[Y] = \mathbf{1050}$; $\sigma_Y = \sigma_X = \mathbf{1000}$ (shifts don't change spread). CV falls from $1000/1000 = 1$ to $1000/1050 \approx \mathbf{0.952}$ — same absolute risk, slightly diluted relative to the mean.

### 5. Key Takeaway

Continuous expectation and variance are the discrete formulas with $\sum \to \int$; memorize uniform ($\frac{a+b}{2}$, $\frac{(b-a)^2}{12}$) and exponential ($\frac{1}{\lambda}$, $\frac{1}{\lambda^2}$) — for an exponential, the standard deviation *equals* the mean.

---

## Lesson 24 — Phase 0 Capstone: Foundations Review & Mixed Problem Set

**Date:** 2026-08-05

### 1. What You've Built (Lessons 1–23)

- **Calculus toolkit:** exponents/logs, sequences and geometric series, limits, derivatives, integrals, improper integrals.
- **Counting:** multiplication principle, permutations, combinations, the hypergeometric sampling pattern.
- **Probability rules:** axioms, inclusion–exclusion, complements, conditional probability, Bayes' theorem, independence.
- **Random variables:** discrete vs. continuous, PMF/PDF/CDF, expectation, variance.

Today: no new theory — a mixed problem set that cuts across all of it, the way real exams do. Work each problem *before* reading the solutions. Budget ~45 seconds of thinking before any algebra: identifying the *type* of problem is half the exam skill.

### 2. Problem Set

**Problem 1 (geometric series → finance preview).** Compute the present value of \$100 payable at the end of each year for 10 years at 5% annual effective interest: $PV = 100\sum_{k=1}^{10} (1.05)^{-k}$.

**Problem 2 (optimization).** An insurer's cost function per policy is $f(x) = x^2 - 6x + 13$ where $x$ is the deductible level (in \$100s). Find the deductible minimizing cost, and the minimum cost.

**Problem 3 (improper integral / density).** Verify $f(x) = 2e^{-2x}$ ($x \ge 0$) is a valid density and find its mean.

**Problem 4 (counting).** A review board of 4 is drawn from 7 actuaries and 5 underwriters. How many boards contain at least 3 actuaries?

**Problem 5 (Bayes).** Underwriters A, B, C process 50%, 30%, 20% of applications, with error rates 1%, 2%, 5% respectively. An application is found to contain an error. Find the probability each underwriter processed it.

**Problem 6 (CDF → PMF → mean).** $F(x) = 0$ for $x<0$; $0.30$ for $0\le x<1$; $0.75$ for $1\le x<2$; $1$ for $x\ge2$. Find the PMF and $E[X]$.

**Problem 7 (expectation & variance).** $p(0)=0.4$, $p(1)=0.3$, $p(2)=0.2$, $p(3)=0.1$. Find $E[X]$, $\text{Var}(X)$, and $\sigma$.

**Problem 8 (independence).** Three independent policies each have claim probability 0.05. Find the probability of at least one claim, and compare with the (wrong) answer $3 \times 0.05$.

---

### Solutions

**Problem 1.** Geometric series with ratio $v = 1/1.05$:
$$PV = 100 \cdot \frac{1 - 1.05^{-10}}{0.05} = 100 \times 7.72173 = \mathbf{\$772.17}$$
(You have just computed your first annuity factor, $a_{\overline{10}|}$ — Lesson 38 makes this official.)

**Problem 2.** $f'(x) = 2x - 6 = 0 \Rightarrow x = 3$ (min, since $f'' = 2 > 0$). Minimum cost $f(3) = 9 - 18 + 13 = \mathbf{4}$.

**Problem 3.** $\int_0^\infty 2e^{-2x}dx = 1$ ✓. Mean: exponential with $\lambda = 2$, so $E[X] = \mathbf{1/2}$.

**Problem 4.** Exactly 3: $\binom{7}{3}\binom{5}{1} = 35 \times 5 = 175$. Exactly 4: $\binom{7}{4} = 35$. Total $\mathbf{210}$.

**Problem 5.** Branches: $0.50 \times 0.01 = 0.005$; $0.30 \times 0.02 = 0.006$; $0.20 \times 0.05 = 0.010$. Total $P(\text{error}) = 0.021$.
$$P(A|E) = \frac{0.005}{0.021} \approx \mathbf{0.238}, \quad P(B|E) = \frac{0.006}{0.021} \approx \mathbf{0.286}, \quad P(C|E) = \frac{0.010}{0.021} \approx \mathbf{0.476}$$
C handles the least volume but is the most likely source of an error — the Bayes signature.

**Problem 6.** Jumps: $p(0) = 0.30$, $p(1) = 0.45$, $p(2) = 0.25$.
$E[X] = 0(0.30) + 1(0.45) + 2(0.25) = \mathbf{0.95}$.

**Problem 7.** $E[X] = 0.3 + 0.4 + 0.3 = \mathbf{1.0}$. $E[X^2] = 0.3 + 0.8 + 0.9 = 2.0$. $\text{Var} = 2.0 - 1.0 = \mathbf{1.0}$; $\sigma = \mathbf{1.0}$.

**Problem 8.** $1 - 0.95^3 = 1 - 0.857375 = \mathbf{0.1426}$. The naive $0.15$ overstates it by ignoring overlaps — with small $p$ the error is small, but it *always* overstates (union bound).

### 3. Key Takeaway

Phase 0 is complete: you can integrate, count, condition, and compute moments — the four motions underlying all three exams. Starting tomorrow, the three-subject rotation begins.

---

## Lesson 25 — [Exam 1 · Probability] The Binomial Distribution

**Date:** 2026-08-05

### 1. Concept Introduction

The rotation opens with the most famous discrete distribution. Whenever you run $n$ **independent, identical yes/no trials** and count successes, the count is **binomial**. Actuarial examples are endless: claims among $n$ policyholders (each claims with probability $p$), lapses among $n$ policies, deaths among $n$ insured lives. You built Binomial(2, 0.3) and Binomial(3, 0.2) by hand in Lesson 18 — today, the general machine.

### 2. Mathematical Foundation

**Setup (check all four before using the binomial):** fixed $n$; each trial success/failure; same $p$ per trial; trials independent.

**PMF.** For $X \sim \text{Bin}(n, p)$, $q = 1-p$:

$$P(X = k) = \binom{n}{k} p^k q^{n-k}, \qquad k = 0, 1, \ldots, n$$

*Why:* any particular sequence with $k$ successes has probability $p^k q^{n-k}$ (independence), and $\binom{n}{k}$ counts which trials were the successes (Lesson 12). The PMF sums to 1 by the binomial theorem: $\sum_k \binom{n}{k}p^k q^{n-k} = (p+q)^n = 1$.

**Moments:**

$$E[X] = np \qquad \text{Var}(X) = npq$$

(Cleanest proof: $X = \sum_{i=1}^n X_i$ with $X_i$ independent Bernoulli($p$); expectations add always, variances add under independence: $n \cdot p$ and $n \cdot p(1-p)$.)

**Useful facts:**
- Complement shortcut: $P(X \ge 1) = 1 - q^n$ (the Lesson 17 "at least one").
- If $X \sim \text{Bin}(n,p)$ counts successes, then $n - X \sim \text{Bin}(n, q)$ counts failures.
- Sums: independent $\text{Bin}(n_1, p) + \text{Bin}(n_2, p) = \text{Bin}(n_1+n_2, p)$ (same $p$ required).

### 3. Worked Examples

**Example 1 — Claim counts.**
Ten independent policies, each with claim probability 0.1 this year. Find $P(\text{exactly 2 claims})$ and $P(\text{at least one claim})$.

$$P(X=2) = \binom{10}{2}(0.1)^2(0.9)^8 = 45 \times 0.01 \times 0.430467 \approx \mathbf{0.1937}$$
$$P(X \ge 1) = 1 - 0.9^{10} = 1 - 0.348678 = \mathbf{0.6513}$$

**Example 2 — Portfolio mean and spread.**
400 policies, $p = 0.02$ each, independent.

$$E[X] = 400 \times 0.02 = \mathbf{8 \text{ claims}} \qquad \text{Var} = 400 \times 0.02 \times 0.98 = 7.84 \qquad \sigma = \mathbf{2.8}$$

The insurer expects 8 claims, give or take ~3 — the kind of one-line risk summary binomial moments make possible.

**Example 3 — Choosing the right tool.**
"A sample of 3 policies is drawn *without replacement* from 20, of which 5 have errors — binomial?" **No**: without replacement, trials aren't independent and $p$ changes — that's the *hypergeometric* (Lesson 34). Binomial needs independent trials with constant $p$.

### 4. Practice Problems

**Problem 1.** $X \sim \text{Bin}(5, 0.3)$. Compute $P(X = 2)$.

**Problem 2.** Same $X$: compute $P(X \le 1)$, then deduce $P(X \ge 2)$.

**Problem 3.** 60 independent policies, claim probability 0.25 each. Find the mean, variance, and SD of the claim count.

**Problem 4.** An underwriter reviews 8 applications; each independently contains an error with probability 0.15. Find $P(\text{no errors})$ and $P(\text{exactly one error})$.

**Problem 5.** For fixed $n$, at what $p$ is the binomial variance largest? Connect to Lesson 21, Problem 2.

---

### Solutions

**Problem 1.** $\binom{5}{2}(0.3)^2(0.7)^3 = 10 \times 0.09 \times 0.343 = \mathbf{0.3087}$

**Problem 2.** $P(0) = 0.7^5 = 0.16807$; $P(1) = 5(0.3)(0.7^4) = 0.36015$. $P(X\le1) = \mathbf{0.5282}$; $P(X\ge2) = \mathbf{0.4718}$.

**Problem 3.** Mean $= 15$; Var $= 60(0.25)(0.75) = \mathbf{11.25}$; SD $\approx \mathbf{3.354}$.

**Problem 4.** $P(0) = 0.85^8 \approx \mathbf{0.2725}$; $P(1) = 8(0.15)(0.85^7) \approx \mathbf{0.3847}$.

**Problem 5.** $\text{Var} = np(1-p)$ is maximized at $p = \mathbf{1/2}$ — $n$ copies of the maximally uncertain Bernoulli.

### 5. Key Takeaway

Count of successes in $n$ independent constant-$p$ trials $\Rightarrow$ $P(X=k) = \binom{n}{k}p^kq^{n-k}$ with mean $np$ and variance $npq$ — and check the independence/constant-$p$ conditions before reaching for it.

---

## Lesson 26 — [Exam 2 · Financial Math] Simple vs. Compound Interest

**Date:** 2026-08-05

### 1. Concept Introduction

Financial mathematics starts with one question: *what is money worth at a different point in time?* Interest is the rent paid for money. Under **simple interest**, only the original principal earns; under **compound interest**, interest earns interest — the exponential growth you studied in Lesson 1, now with dollar signs. Nearly all of Exam 2 lives in the compound world, but simple interest still appears (short-term instruments, exam traps).

### 2. Mathematical Foundation

Let $P$ = principal, $i$ = annual interest rate, $t$ = time in years, $A(t)$ = accumulated value.

**Simple interest** — linear growth:

$$A(t) = P(1 + it)$$

**Compound interest** — exponential growth:

$$A(t) = P(1 + i)^t$$

**Present value** (discounting — running time backwards): a payment of $K$ due at time $t$ is worth today

$$PV = \frac{K}{(1+i)^t} = K v^t, \qquad \text{where } v = \frac{1}{1+i} \text{ (the discount factor)}$$

The symbol $v$ will appear in virtually every Exam 2 formula from here on.

**Comparison:** for $0 < t < 1$, simple beats compound; at $t = 1$ they're equal; for $t > 1$, compound wins and the gap grows without bound. (Sketch $1 + it$ vs. $(1+i)^t$ — a line vs. a convex curve through the same two points at $t=0,1$.)

**Solving for time and rate (log skills from Lesson 1):**
- Doubling time under compound: $(1+i)^t = 2 \Rightarrow t = \frac{\ln 2}{\ln(1+i)}$ (≈ the "rule of 72": $t \approx 72/(100i)$).
- Rate from growth: $P(1+i)^t = A \Rightarrow i = (A/P)^{1/t} - 1$.

### 3. Worked Examples

**Example 1 — Side by side.**
\$1,000 for 5 years at 6%.

Simple: $1000(1 + 0.06 \times 5) = \mathbf{\$1{,}300.00}$
Compound: $1000(1.06)^5 = 1000 \times 1.338226 = \mathbf{\$1{,}338.23}$

The \$38.23 difference is interest-on-interest.

**Example 2 — Doubling time.**
At 8% compound: $t = \frac{\ln 2}{\ln 1.08} = \frac{0.693147}{0.076961} \approx \mathbf{9.006 \text{ years}}$. (Rule of 72: $72/8 = 9$ — excellent approximation.)

**Example 3 — Present value.**
An insurer must pay a \$50,000 claim settlement in 3 years. At 5%, it should reserve
$$PV = 50000 \times (1.05)^{-3} = 50000 \times 0.863838 = \mathbf{\$43{,}191.88}$$
Reserving is discounting: today's assets, tomorrow's obligations.

### 4. Practice Problems

**Problem 1.** \$5,000 for 3 years at 4%: accumulated value under simple and under compound interest.

**Problem 2.** An investment grows from \$2,000 to \$2,500 in 4 years under compound interest. Find the annual rate.

**Problem 3.** How long for money to triple at 10% compound?

**Problem 4.** Find the present value of \$10,000 due in 6 years at 7% compound.

**Problem 5.** At 5% *simple* interest, when does the accumulated value first fall behind 5% *compound*? Answer conceptually, then verify with $t = 2$.

---

### Solutions

**Problem 1.** Simple: $5000(1.12) = \mathbf{\$5{,}600}$. Compound: $5000(1.04)^3 = 5000 \times 1.124864 = \mathbf{\$5{,}624.32}$.

**Problem 2.** $i = (2500/2000)^{1/4} - 1 = 1.25^{0.25} - 1 \approx \mathbf{5.74\%}$.

**Problem 3.** $t = \ln 3 / \ln 1.1 = 1.098612 / 0.095310 \approx \mathbf{11.53}$ years.

**Problem 4.** $10000(1.07)^{-6} = 10000 \times 0.666342 = \mathbf{\$6{,}663.42}$.

**Problem 5.** They tie at $t = 1$; compound pulls ahead for all $t > 1$. At $t=2$: simple factor $1.10$ vs. compound $1.05^2 = 1.1025$ ✓.

### 5. Key Takeaway

Compound growth $(1+i)^t$ and its inverse $v^t = (1+i)^{-t}$ are the twin engines of Exam 2 — accumulate forward by multiplying, discount backward with $v$, and reach for logarithms whenever time or rate is the unknown.

---

## Lesson 27 — [MAS-I · Statistics] Descriptive Statistics: Measures of Central Tendency

**Date:** 2026-08-05

### 1. Concept Introduction

MAS-I begins where data begins: summarizing it. Before fitting models, an actuary looks at claim data and asks "what's typical?" — and *typical* has several defensible answers. The **mean**, **median**, and **mode** measure the center differently, and with skewed insurance data (many small claims, a few enormous ones) they can disagree dramatically. Knowing *which* to use, and what their disagreement reveals, is genuine actuarial judgment.

### 2. Mathematical Foundation

For a data set $x_1, \ldots, x_n$:

**Sample mean:** $\bar{x} = \frac{1}{n}\sum_{i=1}^n x_i$ — the balance point. Uses every value; sensitive to outliers.

**Median:** the middle value after sorting ($n$ odd), or the average of the two middle values ($n$ even). Robust — one enormous claim barely moves it.

**Mode:** the most frequent value (or the peak of a distribution). Can be non-unique; most useful for discrete/categorical data.

**Weighted mean:** $\bar{x}_w = \frac{\sum w_i x_i}{\sum w_i}$ — e.g., average premium across regions weighted by policy counts.

**Trimmed mean:** drop the smallest and largest $k$ values, then average — a compromise between mean and median.

**Skewness diagnostic (rule of thumb):**
- Right-skewed (long right tail — typical of losses): mean > median
- Symmetric: mean ≈ median
- Left-skewed: mean < median

The gap between mean and median is your first heavy-tail alarm.

### 3. Worked Examples

**Example 1 — All three centers.**
Days-to-settle for 7 claims: $\{2, 3, 3, 5, 7, 10, 12\}$.

Mean: $42/7 = \mathbf{6}$. Median: 4th sorted value $= \mathbf{5}$. Mode: $\mathbf{3}$.
Mean > median > mode — right skew, driven by the slow 10- and 12-day settlements.

**Example 2 — The outlier effect.**
Add one catastrophic claim settling in 60 days: $\{2,3,3,5,7,10,12,60\}$.

New mean: $102/8 = \mathbf{12.75}$ (more than doubled). New median: $(5+7)/2 = \mathbf{6}$ (barely moved).
One observation dragged the mean past every other data point. For management reporting on "typical" settlement time, the median tells the truer story; for *cost* projections the mean is what matters — totals are $n \times$ mean, not $n \times$ median.

**Example 3 — Weighted mean.**
Average premiums by region: Urban \$800 (50% of policies), Suburban \$1,200 (30%), Rural \$2,000 (20%).

$$\bar{x}_w = 0.5(800) + 0.3(1200) + 0.2(2000) = 400 + 360 + 400 = \mathbf{\$1{,}160}$$

The unweighted average $(800+1200+2000)/3 = \$1{,}333$ would overstate the book's average premium by 15% — weights matter.

### 4. Practice Problems

**Problem 1.** Claim counts per adjuster: $\{4, 4, 5, 7, 9, 13\}$. Find mean, median, mode.

**Problem 2.** For Problem 1's data, compute the trimmed mean after dropping the min and max. Which center changed most from Problem 1?

**Problem 3.** A portfolio: 200 policies averaging \$900 premium and 50 policies averaging \$2,100. Find the overall average premium.

**Problem 4.** A loss data set has mean \$8,400 and median \$3,100. What does this suggest about its shape, and which figure belongs in a total-cost projection?

**Problem 5.** Give an example (numbers of your choosing) of a 5-point data set where mean < median. What shape does that indicate?

---

### Solutions

**Problem 1.** Mean $= 42/6 = \mathbf{7}$; median $= (5+7)/2 = \mathbf{6}$; mode $= \mathbf{4}$.

**Problem 2.** Drop 4 and 13: $(4+5+7+9)/4 = \mathbf{6.25}$. The mean moved (7 → 6.25); a trimmed mean discounts the tails.

**Problem 3.** $\bar{x}_w = \frac{200(900) + 50(2100)}{250} = \frac{180{,}000 + 105{,}000}{250} = \mathbf{\$1{,}140}$.

**Problem 4.** Mean ≫ median → strongly **right-skewed** (heavy-tailed losses). Use the **mean** for cost projections (totals scale with it), the median for describing a "typical" claim.

**Problem 5.** E.g. $\{1, 9, 10, 10, 10\}$: mean 8 < median 10 — **left-skewed** (a long lower tail).

### 5. Key Takeaway

Mean for totals and pricing, median for "typical" and robustness, mode for most-common — and when the mean drifts far above the median, you're looking at right-skewed, heavy-tailed data: the natural habitat of insurance losses.

---

## Lesson 28 — [Exam 1 · Probability] The Geometric Distribution

**Date:** 2026-08-05

### 1. Concept Introduction

The binomial fixes the number of trials and counts successes. Flip the question: keep trying until the *first* success — how many trials does it take? That's the **geometric distribution**: the first year a policyholder files a claim, the first defective part off a line, the first success of any repeated independent attempt. Its signature property, **memorylessness**, is one of the most examined facts in Exam 1.

### 2. Mathematical Foundation

**Setup:** independent trials, success probability $p$ each; $X$ = trial number of the first success.

**PMF:**

$$P(X = k) = q^{k-1}p, \qquad k = 1, 2, 3, \ldots \quad (q = 1-p)$$

*(Fail $k-1$ times, then succeed.)* Sums to 1 as a geometric series (Lesson 4): $p\sum_{k\ge1} q^{k-1} = \frac{p}{1-q} = 1$.

**Survival function (cleaner than the PMF for most problems):**

$$P(X > k) = q^k \quad \text{— "the first } k \text{ trials all failed."}$$

**Moments:**

$$E[X] = \frac{1}{p} \qquad \text{Var}(X) = \frac{q}{p^2}$$

(Mean is intuitive: success 10% of the time → wait 10 trials on average.)

**Memorylessness:**

$$P(X > m + n \mid X > m) = P(X > n)$$

*Proof:* $\frac{P(X > m+n)}{P(X>m)} = \frac{q^{m+n}}{q^m} = q^n$. ✓ Having already waited $m$ trials tells you nothing about the remaining wait — the process doesn't "owe" you a success. The geometric is the *only* discrete distribution with this property (the exponential is its continuous twin — Lesson 46).

**Convention warning:** some texts define $Y$ = number of *failures before* the first success ($Y = X - 1$, support starts at 0, mean $q/p$). Exam problems specify; read carefully.

### 3. Worked Examples

**Example 1 — First claim.**
Each year, independently, a policyholder claims with probability $p = 0.2$.

$$P(\text{first claim in year 4}) = (0.8)^3(0.2) = \mathbf{0.1024}$$
$$P(\text{no claim in 5 years}) = P(X > 5) = 0.8^5 = \mathbf{0.3277}$$
$$E[X] = 1/0.2 = \mathbf{5 \text{ years}}, \qquad \text{Var}(X) = 0.8/0.04 = \mathbf{20}$$

**Example 2 — Memorylessness in action.**
Same policyholder has gone 3 years without a claim. Probability they go at least 5 *more*?

$$P(X > 8 \mid X > 3) = P(X > 5) = 0.8^5 = \mathbf{0.3277}$$

The 3 claim-free years are irrelevant — no partial credit for waiting.

### 4. Practice Problems

**Problem 1.** $p = 0.1$ per year. Find $P(\text{first claim in year 3})$ and $E[X]$.

**Problem 2.** $p = 0.25$. Find the mean, variance, and $P(X \le 3)$.

**Problem 3.** A recruiter interviews candidates until finding one who passes a screen; each passes independently with probability 0.3. Find the probability more than 4 interviews are needed.

**Problem 4.** Using memorylessness with $p = 0.25$: given more than 2 trials have passed, find $P(X > 6 \mid X > 2)$.

**Problem 5.** For which value of $k$ is $P(X = k)$ largest, for any geometric distribution? Why?

---

### Solutions

**Problem 1.** $(0.9)^2(0.1) = \mathbf{0.081}$; $E[X] = \mathbf{10}$ years.

**Problem 2.** Mean $= 4$; Var $= 0.75/0.0625 = \mathbf{12}$; $P(X\le3) = 1 - q^3 = 1 - 0.421875 = \mathbf{0.5781}$.

**Problem 3.** $P(X > 4) = 0.7^4 = \mathbf{0.2401}$.

**Problem 4.** $= P(X > 4) = 0.75^4 = \mathbf{0.3164}$.

**Problem 5.** $k = \mathbf{1}$: the PMF $q^{k-1}p$ declines geometrically, so the first trial is always the single most likely one — even when $p$ is small (counterintuitive but true; the *mean* is large because of the long tail).

### 5. Key Takeaway

Geometric = trials until first success: $P(X=k) = q^{k-1}p$, $P(X>k) = q^k$, mean $1/p$ — and memorylessness means the past wait never changes the future distribution.

---

## Lesson 29 — [Exam 2 · Financial Math] Accumulated Value, Present Value, and the Force of Interest

**Date:** 2026-08-05

### 1. Concept Introduction

Compound interest at annual steps is a staircase; the **force of interest** $\delta$ is the smooth ramp — interest compounding *continuously*. It's the bridge between financial math and calculus: accumulation becomes $e^{\delta t}$, discounting becomes $e^{-\delta t}$, and time-varying rates become integrals. Actuarial models of investment income, and much of Exam 2, use $\delta$ freely, so fluency here compounds (pun fully intended).

### 2. Mathematical Foundation

**Accumulation function.** $a(t)$ = value at time $t$ of 1 invested at time 0. Compound interest: $a(t) = (1+i)^t$.

**Force of interest** — the instantaneous growth rate:

$$\delta_t = \frac{a'(t)}{a(t)} = \frac{d}{dt}\ln a(t)$$

**General accumulation from a (possibly varying) force:**

$$a(t) = \exp\left(\int_0^t \delta_s\,ds\right)$$

**Constant force.** If $\delta_t = \delta$:

$$a(t) = e^{\delta t}, \qquad PV = e^{-\delta t}$$

**Equivalence with annual effective $i$:** the two describe the same growth iff

$$1 + i = e^{\delta} \qquad \Longleftrightarrow \qquad \delta = \ln(1+i)$$

Since $\delta = \ln(1+i) < i$ for $i>0$, the continuous rate is always numerically smaller than the equivalent annual rate — smoother compounding needs a lower quoted rate to achieve the same growth.

### 3. Worked Examples

**Example 1 — Constant force.**
\$1,000 for 8 years at $\delta = 0.05$:

$$1000\,e^{0.05 \times 8} = 1000\,e^{0.4} = 1000 \times 1.491825 = \mathbf{\$1{,}491.82}$$

Equivalent annual effective rate: $i = e^{0.05} - 1 = \mathbf{5.127\%}$.

**Example 2 — Varying force.**
$\delta_t = 0.02t$ (force grows over time). Accumulation over $[0,3]$:

$$a(3) = \exp\left(\int_0^3 0.02t\,dt\right) = \exp\left(0.01 t^2 \Big|_0^3\right) = e^{0.09} = \mathbf{1.09417}$$

So \$1 grows to \$1.094 — the integral inside the exponential is the whole trick.

**Example 3 — From effective to force.**
A fund earns 6% annual effective. The equivalent force: $\delta = \ln(1.06) = \mathbf{0.058269}$. Check: $e^{0.058269} = 1.06$ ✓.

### 4. Practice Problems

**Problem 1.** Find the force of interest equivalent to $i = 6\%$, and the annual effective rate equivalent to $\delta = 0.04$.

**Problem 2.** Find the present value of \$10,000 due in 5 years at $\delta = 0.04$.

**Problem 3.** $\delta_t = \frac{1}{1+t}$. Show the accumulation factor over $[0, 4]$ equals 5. What simple pattern is this force describing?

**Problem 4.** \$1,200 invested for 10 years at $\delta = 0.03$: accumulated value?

**Problem 5.** Rank for the same quoted 5%: (a) simple interest, (b) annual compound, (c) continuous compounding, by accumulated value at $t = 10$. Compute (b) and (c).

---

### Solutions

**Problem 1.** $\delta = \ln 1.06 = \mathbf{0.05827}$. $i = e^{0.04} - 1 = \mathbf{4.081\%}$.

**Problem 2.** $10000\,e^{-0.2} = 10000 \times 0.818731 = \mathbf{\$8{,}187.31}$.

**Problem 3.** $\int_0^4 \frac{ds}{1+s} = \ln 5$, so $a(4) = e^{\ln 5} = \mathbf{5}$. This force reproduces *simple interest at 100%*: $a(t) = 1 + t$ — a declining force is exactly how linear growth looks in continuous terms.

**Problem 4.** $1200\,e^{0.3} = 1200 \times 1.349859 = \mathbf{\$1{,}619.83}$.

**Problem 5.** (a) $1.5$; (b) $1.05^{10} = \mathbf{1.6289}$; (c) $e^{0.5} = \mathbf{1.6487}$. Order: simple < annual compound < continuous — more frequent compounding always accumulates more at the same quoted rate.

### 5. Key Takeaway

$a(t) = \exp\left(\int_0^t \delta_s ds\right)$: constant force gives $e^{\delta t}$, and $\delta = \ln(1+i)$ converts between the continuous and annual-effective worlds — integrate the force, then exponentiate.

---

## Lesson 30 — [MAS-I · Statistics] Descriptive Statistics: Measures of Spread and Shape

**Date:** 2026-08-05

### 1. Concept Introduction

Lesson 27 located the center of a data set; today we measure its width and asymmetry. For an insurer, two books of business with the same average claim are *not* interchangeable if one is steady and the other swings violently — spread is risk. The key subtlety today: the **sample variance divides by $n-1$, not $n$**, and knowing why marks the difference between memorizing and understanding.

### 2. Mathematical Foundation

**Range:** max − min. Crude; determined entirely by two observations.

**Quartiles and IQR:** $Q_1$ (25th percentile), $Q_3$ (75th percentile); $\text{IQR} = Q_3 - Q_1$ — the width of the middle half. Robust to outliers. (Boxplot fences: $Q_1 - 1.5\,\text{IQR}$, $Q_3 + 1.5\,\text{IQR}$ flag outlier candidates.)

**Sample variance and standard deviation:**

$$s^2 = \frac{1}{n-1}\sum_{i=1}^n (x_i - \bar{x})^2, \qquad s = \sqrt{s^2}$$

**Why $n-1$?** The deviations $x_i - \bar{x}$ are measured from the *sample* mean, which was itself fit to the data — the deviations automatically sum to zero, so only $n-1$ of them carry information ("degrees of freedom"). Dividing by $n$ would systematically underestimate the true variance; $n-1$ makes $s^2$ unbiased (proved properly in Lesson 42).

**Computational shortcut:** $\sum(x_i - \bar{x})^2 = \sum x_i^2 - n\bar{x}^2$.

**Coefficient of variation:** $\text{CV} = s/\bar{x}$ — unit-free, compares volatility across different scales.

**Shape:**
- **Skewness** sign: right-skewed (losses!) → mean > median, long right tail.
- **Kurtosis** (heaviness of tails) — flagged now, quantified later in MAS-I: heavy tails mean extreme outcomes are more common than a normal curve suggests.

### 3. Worked Examples

**Example 1 — Sample variance, by hand.**
Claim counts across 5 branches: $\{4, 8, 6, 5, 7\}$. $\bar{x} = 30/5 = 6$.

Deviations: $-2, 2, 0, -1, 1$ → squares: $4, 4, 0, 1, 1$, sum $= 10$.

$$s^2 = \frac{10}{5-1} = \mathbf{2.5} \qquad s = \mathbf{1.5811}$$

(Dividing by $n=5$ would give 2.0 — a 20% understatement of variability.)

**Example 2 — IQR.**
Sorted settlement days: $\{1, 3, 4, 6, 8, 9, 12, 15\}$ ($n=8$).
Lower half $\{1,3,4,6\}$: $Q_1 = (3+4)/2 = 3.5$. Upper half $\{8,9,12,15\}$: $Q_3 = (9+12)/2 = 10.5$.

$$\text{IQR} = 10.5 - 3.5 = \mathbf{7} \qquad \text{Range} = 14$$

**Example 3 — CV comparison.**
Portfolio A: mean claim \$1,000, SD \$300 → CV = 0.30. Portfolio B: mean \$5,000, SD \$900 → CV = 0.18.
B has triple the absolute spread but is *relatively* steadier — per premium dollar, A is the more volatile book.

### 4. Practice Problems

**Problem 1.** Data: $\{10, 12, 15, 15, 18\}$. Compute $\bar{x}$, $s^2$, $s$, and the range.

**Problem 2.** Verify the shortcut on Problem 1: compute $\sum x_i^2 - n\bar{x}^2$ and compare.

**Problem 3.** Sorted data: $\{2, 5, 6, 7, 9, 11, 14, 20\}$. Find the IQR and the upper outlier fence $Q_3 + 1.5\,\text{IQR}$. Is 20 an outlier candidate?

**Problem 4.** A loss data set has $\bar{x} = 8{,}400$, median $3{,}100$, $s = 22{,}000$. Describe the shape, and compute the CV.

**Problem 5.** True or false: adding \$100 to every claim in a data set changes $s$; multiplying every claim by 1.1 changes $s$. Explain.

---

### Solutions

**Problem 1.** $\bar{x} = 70/5 = \mathbf{14}$. Deviations $-4,-2,1,1,4$ → squares sum $= 38$. $s^2 = 38/4 = \mathbf{9.5}$; $s = \mathbf{3.0822}$; range $= \mathbf{8}$.

**Problem 2.** $\sum x^2 = 100+144+225+225+324 = 1018$; $1018 - 5(196) = 1018 - 980 = \mathbf{38}$ ✓ — same sum of squared deviations.

**Problem 3.** $Q_1 = (5+6)/2 = 5.5$; $Q_3 = (11+14)/2 = 12.5$; IQR $= \mathbf{7}$. Fence: $12.5 + 10.5 = \mathbf{23}$. 20 < 23 → **not** flagged.

**Problem 4.** Mean ≫ median and $s$ ≫ mean: strongly **right-skewed and heavy-tailed**. CV $= 22000/8400 \approx \mathbf{2.62}$ — extremely volatile relative to its mean (typical severity data).

**Problem 5.** Adding a constant: **false** — deviations are unchanged, so $s$ is unchanged. Multiplying by 1.1: **true** — $s$ scales to $1.1s$ (and $s^2$ by $1.21$). Same shift/scale logic as $\text{Var}(aX+b) = a^2\text{Var}(X)$.

### 5. Key Takeaway

Spread is risk: $s^2 = \frac{\sum(x-\bar{x})^2}{n-1}$ (the $n-1$ buys unbiasedness), IQR for robustness, CV for scale-free comparisons — and mean ≫ median with a huge $s$ is the fingerprint of heavy-tailed loss data.

---

## Block Recap — Lessons 21–30

- **Phase 0 completed (L21–24):** variance via $E[X^2]-(E[X])^2$ with $\text{Var}(aX+b)=a^2\text{Var}(X)$; PDFs where probability is area and $f = F'$; continuous moments with uniform ($\frac{a+b}{2}, \frac{(b-a)^2}{12}$) and exponential ($\frac1\lambda, \frac1{\lambda^2}$) memorized; and a cross-cutting capstone problem set.
- **The rotation opened (L25, 28 — Exam 1; L26, 29 — Exam 2; L27, 30 — MAS-I):** binomial ($np$, $npq$) and geometric ($1/p$, memoryless) distributions; simple vs. compound interest, $v = 1/(1+i)$, and the force of interest $a(t) = e^{\int \delta}$ with $\delta = \ln(1+i)$; measures of center (mean/median/mode and skew diagnostics) and spread (the $n-1$ sample variance, IQR, CV).
- **Recurring theme:** the same mean can hide wildly different risks — variance, CV, and skew are how actuaries quantify the difference, whether the object is a random variable, a fund, or a data set.

**Next block (Lessons 31–40):** negative binomial and hypergeometric and Poisson (Exam 1); nominal/effective rates, equations of value, annuities-immediate (Exam 2); sampling distributions, the CLT, method of moments (MAS-I).
