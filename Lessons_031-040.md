# Lessons 31–40: Tier 2 Rotation — Counting Distributions, Rates & Annuities, Sampling Theory

*Part of the 8-month Actuarial Study Plan — see `Actuarial_Curriculum_Syllabus.md`.*

---

## Lesson 31 — [Exam 1 · Probability] The Negative Binomial Distribution

**Date:** 2026-08-05

### 1. Concept Introduction

The geometric waited for the *first* success. The **negative binomial** waits for the $r$-th: how many trials until a claims auditor finds the 3rd error, or until a portfolio experiences its 5th claim. It generalizes the geometric ($r=1$) exactly as the binomial generalizes the Bernoulli. In casualty work the negative binomial has a second life as a claim-*count* model with more spread than Poisson allows (Lesson 78) — it's worth knowing well.

### 2. Mathematical Foundation

**Setup:** independent trials, success probability $p$; $X$ = trial number on which the $r$-th success occurs.

**PMF:**

$$P(X = k) = \binom{k-1}{r-1} p^r q^{k-r}, \qquad k = r, r+1, r+2, \ldots$$

*Why:* the $k$-th trial must be a success ($p$), and the previous $k-1$ trials must contain exactly $r-1$ successes in some order: $\binom{k-1}{r-1}p^{r-1}q^{k-r}$. Multiply.

**Moments** (a sum of $r$ independent geometric waits, so means and variances add):

$$E[X] = \frac{r}{p} \qquad \text{Var}(X) = \frac{rq}{p^2}$$

**Special case $r=1$:** exactly the geometric distribution of Lesson 28.

**Convention warning (same as geometric):** the "number of failures before the $r$-th success" version has support starting at 0, mean $rq/p$, variance $rq/p^2$. Read the problem statement carefully — the variance is the same, the mean shifts by $r$.

### 3. Worked Examples

**Example 1 — Third claim.**
Each year a policyholder independently claims with probability $p = 0.2$. Probability the 3rd claim occurs in year 10:

$$P(X = 10) = \binom{9}{2}(0.2)^3(0.8)^7 = 36 \times 0.008 \times 0.209715 \approx \mathbf{0.0604}$$

**Example 2 — Moments.**
Same setup: expected year of the 3rd claim, and its variance.

$$E[X] = \frac{3}{0.2} = \mathbf{15 \text{ years}} \qquad \text{Var}(X) = \frac{3 \times 0.8}{0.04} = \mathbf{60} \qquad \sigma \approx 7.75$$

Three geometric(0.2) waits of mean 5 stacked end to end — means add to 15, variances add to $3 \times 20 = 60$.

**Example 3 — Recognizing the distribution.**
"An examiner grades papers until finding the 2nd failing paper; each fails with probability 0.25 independently. Find $P(\text{exactly 6 papers graded})$."

$$P(X=6) = \binom{5}{1}(0.25)^2(0.75)^4 = 5 \times 0.0625 \times 0.316406 \approx \mathbf{0.0989}$$

### 4. Practice Problems

**Problem 1.** $r = 2$, $p = 0.5$. Find $P(X = 4)$.

**Problem 2.** For Problem 1's setup, find $E[X]$ and $\text{Var}(X)$.

**Problem 3.** $r = 3$, $p = 0.6$: find $P(X = 5)$ and $E[X]$.

**Problem 4.** A fraud unit investigates cases until confirming its 4th fraud; each case is fraudulent with probability 0.1. How many cases does it expect to review, with what standard deviation?

**Problem 5.** Show that the negative binomial PMF with $r = 1$ reduces to the geometric PMF.

---

### Solutions

**Problem 1.** $\binom{3}{1}(0.5)^2(0.5)^2 = 3 \times 0.0625 = \mathbf{0.1875}$

**Problem 2.** $E[X] = 2/0.5 = \mathbf{4}$; $\text{Var} = 2(0.5)/0.25 = \mathbf{4}$.

**Problem 3.** $\binom{4}{2}(0.6)^3(0.4)^2 = 6 \times 0.216 \times 0.16 = \mathbf{0.2074}$. $E[X] = 3/0.6 = \mathbf{5}$.

**Problem 4.** $E[X] = 4/0.1 = \mathbf{40}$ cases; $\text{Var} = 4(0.9)/0.01 = 360$, $\sigma \approx \mathbf{18.97}$.

**Problem 5.** $\binom{k-1}{0}p^1q^{k-1} = q^{k-1}p$ ✓ — the Lesson 28 PMF.

### 5. Key Takeaway

Negative binomial = wait for the $r$-th success: $\binom{k-1}{r-1}p^rq^{k-r}$, mean $r/p$, variance $rq/p^2$ — just $r$ geometric waits laid end to end.

---

## Lesson 32 — [Exam 2 · Financial Math] Nominal vs. Effective Interest and Discount Rates

**Date:** 2026-08-05

### 1. Concept Introduction

Banks quote "6% compounded monthly." That 6% is a **nominal** rate — an annual label on a rate that actually operates monthly. The true annual growth is higher, because of monthly compounding. Converting between nominal, effective, and discount rates is pure bookkeeping, but Exam 2 tests it relentlessly, and rate-conversion errors silently poison every later calculation. Nail the notation now.

### 2. Mathematical Foundation

**Effective annual rate $i$:** actual growth over one year. \$1 → \$$(1+i)$.

**Nominal rate $i^{(m)}$ compounded $m$ times per year:** the period rate is $i^{(m)}/m$, applied $m$ times:

$$1 + i = \left(1 + \frac{i^{(m)}}{m}\right)^m$$

**Effective discount rate $d$:** interest paid *in advance*. \$1 due in a year sells for $1 - d$ today. Relations to memorize (each is one algebra step from the others):

$$d = \frac{i}{1+i} = iv \qquad v = 1 - d \qquad i = \frac{d}{1-d}$$

**Nominal discount rate $d^{(m)}$:**

$$1 - d = \left(1 - \frac{d^{(m)}}{m}\right)^m \qquad \text{i.e. } v = \left(1 - \frac{d^{(m)}}{m}\right)^m$$

**The whole family, one growth process.** All of these describe the same accumulation when equivalent:

$$(1+i) = \left(1+\frac{i^{(m)}}{m}\right)^m = (1-d)^{-1} = \left(1-\frac{d^{(m)}}{m}\right)^{-m} = e^{\delta}$$

**Ordering (for the same equivalent growth):** $d < d^{(2)} < d^{(4)} < \cdots < \delta < \cdots < i^{(4)} < i^{(2)} < i$. More frequent compounding pulls a nominal interest rate *down* toward $\delta$ and a nominal discount rate *up* toward $\delta$.

### 3. Worked Examples

**Example 1 — Nominal to effective.**
$i^{(12)} = 6\%$: monthly rate $0.5\%$, so

$$i = (1.005)^{12} - 1 = \mathbf{6.1678\%}$$

The "6% monthly-compounded" account truly earns 6.17% per year.

**Example 2 — Effective to nominal.**
Find $i^{(4)}$ equivalent to $i = 8\%$:

$$i^{(4)} = 4\left(1.08^{1/4} - 1\right) = 4(0.019427) = \mathbf{7.7706\%}$$

**Example 3 — Interest to discount.**
$i = 6\%$: $d = \frac{0.06}{1.06} = \mathbf{5.6604\%}$. Interpretation: paying \$5.66 *now* per \$100 due in a year is the same deal as paying \$6 interest *at year-end* — advance payment earns its own year of interest, hence the smaller number.

**Example 4 — Nominal discount to effective interest.**
$d^{(2)} = 8\%$: $v = (1 - 0.04)^2 = 0.9216$, so

$$i = \frac{1}{0.9216} - 1 = \mathbf{8.5069\%}$$

### 4. Practice Problems

**Problem 1.** $i^{(2)} = 10\%$. Find the effective annual rate.

**Problem 2.** Find $i^{(12)}$ equivalent to $i = 6\%$ effective.

**Problem 3.** $i = 9\%$. Find $d$ and verify $v = 1 - d$.

**Problem 4.** $d^{(4)} = 6\%$. Find the equivalent effective annual interest rate.

**Problem 5.** A lender quotes "5.9% compounded monthly"; another quotes "6.0% effective annual." Which loan is cheaper for the borrower?

---

### Solutions

**Problem 1.** $(1.05)^2 - 1 = \mathbf{10.25\%}$.

**Problem 2.** $12(1.06^{1/12} - 1) = 12(0.0048676) = \mathbf{5.8411\%}$.

**Problem 3.** $d = 0.09/1.09 = \mathbf{8.2569\%}$; $v = 1/1.09 = 0.917431 = 1 - 0.082569$ ✓.

**Problem 4.** $v = (1 - 0.015)^4 = 0.985^4 = 0.941336$; $i = 1/0.941336 - 1 = \mathbf{6.2321\%}$.

**Problem 5.** First loan: $i = (1 + 0.059/12)^{12} - 1 = \mathbf{6.062\%}$ effective — slightly *worse* than the 6.0% effective quote. Nominal quotes always understate; convert to effective before comparing.

### 5. Key Takeaway

Convert everything to one common basis — usually effective annual — using $(1+i) = (1+\frac{i^{(m)}}{m})^m = (1-\frac{d^{(m)}}{m})^{-m} = e^\delta$, and remember $d = iv$: discount is just interest paid up front.

---

## Lesson 33 — [MAS-I · Statistics] Sampling and Sampling Distributions

**Date:** 2026-08-05

### 1. Concept Introduction

Here is the conceptual leap that powers all of statistics: a summary you compute from data — the sample mean, a sample proportion — is itself a **random variable**, because a different random sample would have produced a different number. The distribution of that statistic across hypothetical repeated samples is its **sampling distribution**, and knowing it is what lets us attach uncertainty to estimates: "the average claim is \$3,000, give or take \$120."

### 2. Mathematical Foundation

**Setup.** $X_1, \ldots, X_n$ i.i.d. (independent, identically distributed) draws from a population with mean $\mu$ and variance $\sigma^2$. The **sample mean** is $\bar{X} = \frac{1}{n}\sum X_i$.

**Mean and variance of $\bar{X}$ (exact, any population):**

$$E[\bar{X}] = \mu \qquad \text{Var}(\bar{X}) = \frac{\sigma^2}{n} \qquad \text{SE}(\bar{X}) = \frac{\sigma}{\sqrt{n}}$$

*Derivations (one line each, using Lessons 20–21 rules):* $E[\bar X] = \frac1n \sum E[X_i] = \mu$; $\text{Var}(\bar X) = \frac{1}{n^2}\sum \text{Var}(X_i) = \frac{\sigma^2}{n}$ (independence).

The **standard error** shrinks like $1/\sqrt{n}$: quadrupling the sample halves the uncertainty. This is the mathematical engine of insurance pooling.

**Shape:**
- If the population is normal, $\bar{X}$ is *exactly* normal.
- If not, $\bar{X}$ is *approximately* normal for large $n$ — that's the CLT, formalized in Lesson 36.

**Sample proportion.** For yes/no data with true proportion $p$: $\hat{p}$ = sample fraction of yeses.

$$E[\hat{p}] = p \qquad \text{SE}(\hat{p}) = \sqrt{\frac{p(1-p)}{n}}$$

(It's a binomial count divided by $n$ — mean and variance follow from Lesson 25.)

### 3. Worked Examples

**Example 1 — Standard error of a claim average.**
Claim sizes have $\sigma = 1{,}200$. An actuary averages a random sample of $n = 36$ claims.

$$\text{SE}(\bar{X}) = \frac{1200}{\sqrt{36}} = \mathbf{200}$$

Whatever the population mean is, the sample average lands within about ±\$400 (2 SEs) of it most of the time.

**Example 2 — Precision planning.**
How large a sample to get the SE down to \$100? $\frac{1200}{\sqrt n} = 100 \Rightarrow n = \mathbf{144}$. Halving the SE from 200 to 100 required *quadrupling* $n$ from 36 — precision is bought at a quadratic price.

**Example 3 — Proportion of claims with attorneys.**
True rate $p = 0.10$, sample $n = 400$:

$$\text{SE}(\hat p) = \sqrt{\frac{0.1 \times 0.9}{400}} = \sqrt{0.000225} = \mathbf{0.015}$$

A sample estimate near 10% ± 3% (2 SEs) is the expected resolution.

### 4. Practice Problems

**Problem 1.** Population: $\mu = 500$, $\sigma = 48$; sample $n = 64$. Find $E[\bar X]$ and $\text{SE}(\bar X)$.

**Problem 2.** For Problem 1, what $n$ makes $\text{SE}(\bar X) = 3$?

**Problem 3.** $p = 0.25$, $n = 300$. Find the SE of $\hat p$.

**Problem 4.** Two auditors each sample claims from the same population ($\sigma = 900$): auditor A uses $n=25$, auditor B uses $n=100$. Compare their standard errors. Is B's estimate 4× better?

**Problem 5.** True or false: $\text{Var}(\bar X) = \sigma^2/n$ requires the population to be normal. Explain.

---

### Solutions

**Problem 1.** $E[\bar X] = \mathbf{500}$; $\text{SE} = 48/8 = \mathbf{6}$.

**Problem 2.** $48/\sqrt n = 3 \Rightarrow \sqrt n = 16 \Rightarrow n = \mathbf{256}$.

**Problem 3.** $\sqrt{0.25 \times 0.75/300} = \sqrt{0.000625} = \mathbf{0.025}$.

**Problem 4.** A: $900/5 = 180$; B: $900/10 = 90$. B's SE is only **2× smaller** despite 4× the data — the $\sqrt{n}$ law.

**Problem 5.** **False** — it follows from independence and identical distribution alone (Lesson 21 algebra). Normality affects the *shape* of $\bar X$'s distribution, not its mean or variance.

### 5. Key Takeaway

A statistic is a random variable: $\bar X$ centers on $\mu$ with SE $\sigma/\sqrt n$, $\hat p$ centers on $p$ with SE $\sqrt{pq/n}$ — and precision improves only with the square root of the sample size.

---

## Lesson 34 — [Exam 1 · Probability] The Hypergeometric Distribution

**Date:** 2026-08-05

### 1. Concept Introduction

Draw a sample *without replacement* from a finite pool containing some "special" items — audit 3 files out of 20 of which 5 contain errors — and the count of special items in your sample is **hypergeometric**. You've already used its formula twice (Lessons 12 and 25) without the name. Today it becomes official, with mean, variance, and the precise line between hypergeometric and binomial.

### 2. Mathematical Foundation

**Setup:** population of $N$ items, $K$ of them special; draw $n$ without replacement; $X$ = number of special items drawn.

**PMF** (the Lesson 12 sampling pattern):

$$P(X = k) = \frac{\binom{K}{k}\binom{N-K}{n-k}}{\binom{N}{n}}, \qquad \max(0, n-(N-K)) \le k \le \min(n, K)$$

**Moments:**

$$E[X] = n\,\frac{K}{N} \qquad \text{Var}(X) = n\,\frac{K}{N}\left(1 - \frac{K}{N}\right)\frac{N-n}{N-1}$$

Write $p = K/N$ (the population fraction). Then $E[X] = np$ — *identical* to the binomial — and

$$\text{Var}(X) = npq \times \underbrace{\frac{N-n}{N-1}}_{\text{finite population correction}}$$

The correction factor is $< 1$: sampling without replacement is *less* variable than with replacement, because drawing a special item depletes the pool and pulls later draws toward the average.

**Binomial limit:** when $N \gg n$ (sampling a tiny fraction), the correction $\approx 1$ and hypergeometric $\approx$ binomial$(n, K/N)$. Rule of thumb: fine when $n < 0.05N$.

### 3. Worked Examples

**Example 1 — Full distribution.**
$N = 20$ applications, $K = 5$ with errors, sample $n = 3$:

$$P(0) = \frac{\binom{15}{3}}{\binom{20}{3}} = \frac{455}{1140} \approx 0.3991 \qquad P(1) = \frac{5 \times 105}{1140} \approx 0.4605$$
$$P(2) = \frac{\binom{5}{2}\binom{15}{1}}{1140} = \frac{150}{1140} \approx 0.1316 \qquad P(3) = \frac{\binom{5}{3}}{1140} = \frac{10}{1140} \approx 0.0088$$

(Sum $= 1.0000$ ✓)

**Example 2 — Moments.**
Same setup: $p = 5/20 = 0.25$.

$$E[X] = 3 \times 0.25 = \mathbf{0.75} \qquad \text{Var}(X) = 3(0.25)(0.75)\times\frac{17}{19} = 0.5625 \times 0.8947 \approx \mathbf{0.5033}$$

The binomial answer would have been $0.5625$; the finite-population correction trims ~11% of the variance.

**Example 3 — When binomial is fine.**
An insurer samples 20 policies from a book of 10,000 of which 8% have a rating error. With $n/N = 0.2\%$, use binomial(20, 0.08): $P(X = 0) = 0.92^{20} \approx \mathbf{0.1887}$ — the hypergeometric answer agrees to four decimals.

### 4. Practice Problems

**Problem 1.** A committee of 4 is drawn at random from 6 actuaries and 8 accountants. Find the probability of exactly 2 actuaries.

**Problem 2.** For Problem 1, find the expected number of actuaries on the committee.

**Problem 3.** From a shipment of 12 laptops, 3 are defective; 5 are selected for a department. Find $P(\text{no defectives})$ and $P(\text{at least one})$.

**Problem 4.** For $N = 50$, $K = 10$, $n = 5$: compute the variance, and the binomial approximation to it. How big is the correction?

**Problem 5.** True or false: for the hypergeometric, the draws are independent. What *is* true about each individual draw?

---

### Solutions

**Problem 1.** $\dfrac{\binom{6}{2}\binom{8}{2}}{\binom{14}{4}} = \dfrac{15 \times 28}{1001} = \dfrac{420}{1001} \approx \mathbf{0.4196}$

**Problem 2.** $E[X] = 4 \times \frac{6}{14} = \mathbf{12/7 \approx 1.714}$.

**Problem 3.** $P(0) = \dfrac{\binom{9}{5}}{\binom{12}{5}} = \dfrac{126}{792} \approx \mathbf{0.1591}$; $P(\ge 1) \approx \mathbf{0.8409}$.

**Problem 4.** $p = 0.2$: exact $= 5(0.2)(0.8)\frac{45}{49} = 0.8 \times 0.91837 \approx \mathbf{0.7347}$; binomial $= \mathbf{0.8}$. Correction shaves ~8%.

**Problem 5.** **False** — without replacement, later draws depend on earlier ones. But *each individual draw*, viewed alone, has probability $K/N$ of being special (symmetry) — which is why the mean is exactly $np$ even though independence fails.

### 5. Key Takeaway

Sampling without replacement: $P(X=k) = \binom{K}{k}\binom{N-K}{n-k}/\binom{N}{n}$, mean $np$ with $p = K/N$, variance $npq \cdot \frac{N-n}{N-1}$ — binomial's careful cousin, converging to binomial when the sample is a small fraction of the pool.

---

## Lesson 35 — [Exam 2 · Financial Math] Equations of Value and the Time Value of Money

**Date:** 2026-08-05

### 1. Concept Introduction

Every financial mathematics problem — every one — reduces to a single principle: **value all cash flows at one common date, then set inflows equal to outflows**. That statement is called an *equation of value*, and the common date is the *comparison date*. Loans, annuities, bonds, immunization: all are equations of value wearing costumes. Learn the principle nakedly today and the rest of Exam 2 becomes variations.

### 2. Mathematical Foundation

**The principle.** Under compound interest at rate $i$, a payment of $C_t$ at time $t$ is worth $C_t(1+i)^{s-t}$ at any comparison date $s$ (accumulate if $s > t$, discount if $s < t$). An equation of value at date $s$:

$$\sum_{\text{inflows}} C_t\,(1+i)^{s-t} = \sum_{\text{outflows}} C'_t\,(1+i)^{s-t}$$

**Key facts:**
- **The comparison date doesn't matter** under compound interest: changing $s$ multiplies both sides by the same factor $(1+i)^{\Delta}$. Choose whichever date minimizes arithmetic. (Under *simple* interest the date does matter — a classic exam trick.)
- Unknowns can be a payment amount, a date, or the rate itself; the equation of value is the same, solved for a different symbol.

**Method of equated time (approximation for an unknown date).** To replace payments $C_1, \ldots, C_k$ at times $t_1, \ldots, t_k$ with a single payment $\sum C_j$ at one date, the weighted-average date

$$\bar{t} = \frac{\sum C_j t_j}{\sum C_j}$$

is a decent first guess — and it always *overstates* the exact $t$ (a convexity fact: discounting is convex, so the true equivalent date is earlier).

### 3. Worked Examples

**Example 1 — Unknown payment.**
Debts of \$1,000 due at $t=2$ and \$2,000 due at $t=5$ are to be repaid by a single payment $X$ at $t=3$, with $i = 5\%$. Equation of value at $t = 3$:

$$X = 1000(1.05)^{1} + 2000(1.05)^{-2} = 1050 + 1814.06 = \mathbf{\$2{,}864.06}$$

(The first debt is *accumulated* one year forward, the second *discounted* two years back — both to the comparison date.)

**Example 2 — Unknown time.**
Payments of \$1,000 now and \$2,000 at $t=4$ are to be replaced by a single \$3,000 payment at time $t$, at $i = 6\%$. Equation of value at $t=0$:

$$3000\,v^t = 1000 + 2000\,v^4 = 1000 + 2000(0.792094) = 2584.19$$
$$v^t = 0.861396 \Rightarrow t = \frac{\ln 0.861396}{-\ln 1.06} = \frac{-0.149206}{-0.058269} \approx \mathbf{2.561 \text{ years}}$$

**Method of equated time check:** $\bar t = \frac{1000(0) + 2000(4)}{3000} = 2.667$ — close, and (as promised) an overstatement of the exact 2.561.

**Example 3 — Choosing a clever comparison date.**
"\$500 invested at $t=0$ and \$700 at $t=2$ accumulate to \$1,500 at $t=4$; find $i$." Comparison date $t=4$:
$$500(1+i)^4 + 700(1+i)^2 = 1500$$
Let $x = (1+i)^2$: $500x^2 + 700x - 1500 = 0 \Rightarrow x = \frac{-700 + \sqrt{490000 + 3000000}}{1000} = \frac{-700 + 1868.15}{1000} = 1.16815$.
So $(1+i)^2 = 1.16815 \Rightarrow i = \sqrt{1.16815} - 1 \approx \mathbf{8.08\%}$. (A substitution turned a quartic into a quadratic — a standard trick.)

### 4. Practice Problems

**Problem 1.** Redo Example 1 with the comparison date at $t = 5$ instead of $t = 3$, and confirm the same $X$.

**Problem 2.** A \$5,000 obligation due at $t=6$ is to be replaced by \$2,000 at $t=2$ plus a payment $Y$ at $t=4$; $i = 4\%$. Find $Y$.

**Problem 3.** At $i = 5\%$, payments of \$800 at $t=1$ and \$800 at $t=3$ are replaced by one \$1,600 payment at time $t$. Find the exact $t$ and the equated-time approximation.

**Problem 4.** \$1,000 grows to \$1,400 with a single deposit; a second scenario adds \$500 at $t=1$ and reaches \$2,000, both at the same unknown rate over 2 years: $1000(1+i)^2 + 500(1+i) = 2000$. Find $i$.

---

### Solutions

**Problem 1.** At $t=5$: $X(1.05)^2 = 1000(1.05)^3 + 2000 \Rightarrow X(1.1025) = 1157.63 + 2000 = 3157.63 \Rightarrow X = \mathbf{2864.06}$ ✓ — date irrelevant, as claimed.

**Problem 2.** At $t=4$: $2000(1.04)^2 + Y = 5000(1.04)^{-2} \Rightarrow 2163.20 + Y = 4622.78 \Rightarrow Y = \mathbf{\$2{,}459.58}$.

**Problem 3.** $1600v^t = 800v + 800v^3 = 800(0.952381) + 800(0.863838) = 1452.98$. $v^t = 0.908110 \Rightarrow t = \frac{\ln 0.908110}{-\ln 1.05} \approx \mathbf{1.975}$. Equated time: $\bar t = \frac{800(1)+800(3)}{1600} = 2$ — again slightly high.

**Problem 4.** Let $x = 1+i$: $1000x^2 + 500x - 2000 = 0 \Rightarrow x = \frac{-500 + \sqrt{250000 + 8{,}000{,}000}}{2000} = \frac{-500 + 2872.28}{2000} = 1.18614$. $i \approx \mathbf{18.61\%}$.

### 5. Key Takeaway

Pick one comparison date, move every cash flow to it with $(1+i)^{\pm t}$, set the two sides equal — the date choice is free under compound interest, so choose the one that makes the algebra shortest.

---

## Lesson 36 — [MAS-I · Statistics] The Central Limit Theorem

**Date:** 2026-08-05

### 1. Concept Introduction

Lesson 33 gave the mean and SE of $\bar X$ but stayed silent on its *shape*. The **Central Limit Theorem** fills that in with the most remarkable fact in probability: sum or average enough i.i.d. random variables, and the result is approximately **normal** — *no matter what distribution you started from*. Skewed claim severities, lumpy claim counts: aggregate enough of them and the bell curve emerges. This is why insurers can quote solvency probabilities without knowing the true shape of individual risks.

### 2. Mathematical Foundation

**Theorem (CLT).** $X_1, \ldots, X_n$ i.i.d. with mean $\mu$ and finite variance $\sigma^2$. Then as $n \to \infty$:

$$Z = \frac{\bar{X} - \mu}{\sigma/\sqrt{n}} \;\xrightarrow{d}\; N(0, 1) \qquad \text{equivalently} \qquad \frac{S_n - n\mu}{\sigma\sqrt{n}} \xrightarrow{d} N(0,1)$$

**In practice:**

$$\bar{X} \approx N\!\left(\mu, \frac{\sigma^2}{n}\right) \qquad S_n = \sum X_i \approx N(n\mu, n\sigma^2)$$

**How large is "large"?** Rule of thumb $n \ge 30$; heavily skewed populations need more, symmetric ones far fewer. (For a normal population it's exact at any $n$.)

**Standard normal notation.** $\Phi(z) = P(Z \le z)$. Values worth memorizing: $\Phi(1.645) = 0.95$, $\Phi(1.96) = 0.975$, $\Phi(1) \approx 0.8413$, $\Phi(2) \approx 0.9772$.

**Recipe:** identify $\mu, \sigma, n$ → compute the mean and SD of the quantity you care about ($\bar X$ or $S_n$) → standardize → look up $\Phi$.

### 3. Worked Examples

**Example 1 — Sample mean.**
Claims have $\mu = 3{,}000$, $\sigma = 1{,}200$ (any shape). For $n = 100$: $\bar X \approx N(3000, 120^2)$.

$$P(\bar X > 3200) = P\left(Z > \frac{3200 - 3000}{120}\right) = P(Z > 1.667) \approx 1 - 0.9522 = \mathbf{0.0478}$$

**Example 2 — Portfolio total.**
Same claims, total of $n = 100$: $S \approx N(300{,}000, (12{,}000)^2)$.

$$P(S > 320{,}000) = P(Z > 1.667) \approx \mathbf{0.0478}$$

(Same $z$ as Example 1, necessarily: $S > 320{,}000 \iff \bar X > 3{,}200$.)

**Example 3 — Capital at 95%.**
How much must the insurer hold to cover the total with 95% probability?

$$s_{0.95} = 300{,}000 + 1.645 \times 12{,}000 = \mathbf{\$319{,}740}$$

The 1.645-SD cushion above the mean is the price of a 95% solvency standard.

### 4. Practice Problems

**Problem 1.** $\mu = 500$, $\sigma = 14$, $n = 49$. Find $P(\bar X < 497)$.

**Problem 2.** 400 policies, each with claim probability 0.2 (Bernoulli). Approximate $P(\hat p > 0.23)$.

**Problem 3.** 64 claims with mean \$2,000 and SD \$1,600. Approximate the probability total claims exceed \$140,000.

**Problem 4.** For Problem 3, find the 99th percentile of total claims ($z_{0.99} = 2.326$).

**Problem 5.** Why does the CLT justify using normal tables for a *sum of exponential* claim amounts, even though the exponential is heavily skewed? What's the caveat?

---

### Solutions

**Problem 1.** SE $= 14/7 = 2$; $z = -3/2 = -1.5$; $P = \Phi(-1.5) \approx \mathbf{0.0668}$.

**Problem 2.** SE $= \sqrt{0.2 \times 0.8/400} = 0.02$; $z = 0.03/0.02 = 1.5$; $P \approx \mathbf{0.0668}$.

**Problem 3.** $E[S] = 128{,}000$; SD $= 1600\sqrt{64} = 12{,}800$. $z = \frac{140000 - 128000}{12800} = 0.9375$; $P \approx 1 - 0.8257 = \mathbf{0.1743}$.

**Problem 4.** $128{,}000 + 2.326 \times 12{,}800 = 128{,}000 + 29{,}773 = \mathbf{\$157{,}773}$.

**Problem 5.** The CLT needs only finite mean and variance — skewness washes out as $n$ grows. Caveat: convergence is *slower* for skewed distributions, so with modest $n$ the normal approximation understates the right tail — exactly the tail insurers care about (motivating the corrections and heavy-tail methods later in MAS-I).

### 5. Key Takeaway

Averages and totals of many i.i.d. risks are approximately normal: standardize with $\sigma/\sqrt n$ (means) or $\sigma\sqrt n$ (totals) and read $\Phi$ — the universality of the bell curve is the statistical foundation of pooling.

---

## Lesson 37 — [Exam 1 · Probability] The Poisson Distribution

**Date:** 2026-08-05

### 1. Concept Introduction

Count events that occur randomly, independently, and at a constant average rate — claims arriving at an insurer, typos on a page, accidents at an intersection — and the count follows the **Poisson distribution**. It's arguably the most important distribution in casualty insurance: the default model for claim *frequency*, with one parameter, a famous mean-equals-variance signature, and deep connections to the binomial and exponential.

### 2. Mathematical Foundation

**PMF.** $X \sim \text{Poisson}(\lambda)$, $\lambda > 0$:

$$P(X = k) = \frac{e^{-\lambda}\lambda^k}{k!}, \qquad k = 0, 1, 2, \ldots$$

(Sums to 1 by the Taylor series $\sum \lambda^k/k! = e^{\lambda}$.)

**Moments — the signature:**

$$E[X] = \lambda \qquad \text{Var}(X) = \lambda$$

Mean = variance. Real claim data with variance *greater* than the mean ("overdispersion") signals a poor Poisson fit — the negative binomial handles that (Lesson 78).

**Additivity.** Independent $X_1 \sim \text{Poisson}(\lambda_1)$, $X_2 \sim \text{Poisson}(\lambda_2)$:

$$X_1 + X_2 \sim \text{Poisson}(\lambda_1 + \lambda_2)$$

Business lines merge; their Poisson parameters just add.

**As a binomial limit.** Bin$(n, p)$ with $n$ large, $p$ small, $np = \lambda$ moderate $\approx$ Poisson$(\lambda)$. (Rule of thumb: $n \ge 100$, $p \le 0.05$.) Rare events among many exposures — the insurance situation exactly.

### 3. Worked Examples

**Example 1 — Basic probabilities.**
A policyholder's annual claim count is Poisson with $\lambda = 2$.

$$P(X = 0) = e^{-2} \approx \mathbf{0.1353}$$
$$P(X \ge 3) = 1 - e^{-2}\left(1 + 2 + \frac{4}{2}\right) = 1 - 5e^{-2} \approx 1 - 0.6767 = \mathbf{0.3233}$$

**Example 2 — Additivity.**
Auto claims arrive Poisson(1.2) per year and home claims Poisson(0.8), independently. Total claims $\sim$ Poisson(2.0), so $P(\text{no claims at all}) = e^{-2} \approx \mathbf{0.1353}$.

**Example 3 — Binomial → Poisson.**
1,000 independent policies, each with claim probability 0.002. Exact: Bin(1000, 0.002); approximate: Poisson($\lambda = 2$).

$$P(X = 0): \text{ exact } 0.998^{1000} = 0.1352, \quad \text{Poisson } e^{-2} = 0.1353$$

Four-decimal agreement — this is why frequency modeling lives in the Poisson world.

### 4. Practice Problems

**Problem 1.** $\lambda = 4$: find $P(X = 2)$ and $P(X \le 1)$.

**Problem 2.** A claims office receives Poisson(3) claims per day. Find the probability of exactly 5 claims in a day, and the SD of the daily count.

**Problem 3.** Two independent branches log Poisson(1.5) and Poisson(2.5) complaints weekly. Find the probability the *combined* count is exactly 2.

**Problem 4.** Claims are Poisson with $P(X=0) = 0.2231$. Find $\lambda$ and then $P(X = 2)$.

**Problem 5.** A data set of claim counts has sample mean 1.1 and sample variance 2.4. Is Poisson a promising model? What does the comparison suggest?

---

### Solutions

**Problem 1.** $P(2) = e^{-4} \cdot 16/2 = 8e^{-4} \approx \mathbf{0.1465}$; $P(X\le1) = e^{-4}(1+4) = 5e^{-4} \approx \mathbf{0.0916}$.

**Problem 2.** $P(5) = e^{-3}3^5/120 = e^{-3} \cdot 2.025 \approx \mathbf{0.1008}$; SD $= \sqrt3 \approx \mathbf{1.732}$.

**Problem 3.** Total $\sim$ Poisson(4): $P(2) = 8e^{-4} \approx \mathbf{0.1465}$.

**Problem 4.** $e^{-\lambda} = 0.2231 \Rightarrow \lambda = \mathbf{1.5}$. $P(2) = e^{-1.5}(1.5)^2/2 = 1.125e^{-1.5} \approx \mathbf{0.2510}$.

**Problem 5.** Variance ≈ 2.2× the mean — strong **overdispersion**; Poisson (which forces them equal) will understate the spread. A negative binomial frequency model is the natural next candidate.

### 5. Key Takeaway

Poisson$(\lambda)$: $P(X=k) = e^{-\lambda}\lambda^k/k!$ with mean = variance = $\lambda$, independent Poissons add, and rare-event binomials converge to it — the default first model for claim counts.

---

## Lesson 38 — [Exam 2 · Financial Math] Annuities-Immediate: Present and Accumulated Value

**Date:** 2026-08-05

### 1. Concept Introduction

An **annuity** is a stream of level payments at regular intervals: loan installments, pension checks, bond coupons, structured settlements. The **annuity-immediate** — payments at the *end* of each period — is the exam's default and finance's most-used object. Its present value formula is nothing more than the geometric series from Lesson 4 with $r = v$, which you already evaluated numerically in Lesson 24, Problem 1. Today it gets its official symbols and its full toolkit.

### 2. Mathematical Foundation

**Present value** of 1 per period for $n$ periods (payments at times $1, 2, \ldots, n$), rate $i$, $v = \frac{1}{1+i}$:

$$a_{\overline{n}|} = v + v^2 + \cdots + v^n = \frac{1 - v^n}{i}$$

*Derivation:* geometric series with first term $v$, ratio $v$: $\frac{v(1-v^n)}{1-v}$, and $1 - v = iv$, so the $v$'s cancel to give $\frac{1-v^n}{i}$. ✓

**Accumulated value** at time $n$ (value of the same payments just after the last one):

$$s_{\overline{n}|} = (1+i)^{n-1} + \cdots + (1+i) + 1 = \frac{(1+i)^n - 1}{i}$$

**Fundamental relation** (move the whole block through time):

$$s_{\overline{n}|} = (1+i)^n\,a_{\overline{n}|}$$

**Two identities worth knowing:**
- $\frac{1}{a_{\overline{n}|}} = \frac{1}{s_{\overline{n}|}} + i$ (installment = sinking-fund deposit + interest; meaning arrives in Lesson 71)
- $1 = i\,a_{\overline{n}|} + v^n$ (a \$1 loan = PV of interest payments + PV of principal repayment)

**Level payment $P$:** just scale — $PV = P\,a_{\overline{n}|}$, $AV = P\,s_{\overline{n}|}$.

### 3. Worked Examples

**Example 1 — Present and accumulated value.**
\$1,000 at each year-end for 10 years, $i = 6\%$.

$$a_{\overline{10}|} = \frac{1 - 1.06^{-10}}{0.06} = \frac{1 - 0.558395}{0.06} = 7.360087 \Rightarrow PV = \mathbf{\$7{,}360.09}$$
$$s_{\overline{10}|} = \frac{1.06^{10} - 1}{0.06} = \frac{0.790847}{0.06} = 13.180795 \Rightarrow AV = \mathbf{\$13{,}180.79}$$

Check the relation: $7360.09 \times 1.06^{10} = 7360.09 \times 1.790847 = 13{,}180.79$ ✓

**Example 2 — Solving for the payment (a loan).**
A \$250,000 mortgage repaid by 25 level annual year-end payments at 5%:

$$a_{\overline{25}|} = \frac{1 - 1.05^{-25}}{0.05} = \frac{1 - 0.295303}{0.05} = 14.09394$$
$$P = \frac{250{,}000}{14.09394} = \mathbf{\$17{,}738.11}$$

Every amortized loan is this one line: payment = principal ÷ annuity factor.

**Example 3 — Solving for $n$.**
How many \$5,000 year-end deposits at 4% to accumulate \$100,000?

$$s_{\overline{n}|} = 20 \Rightarrow \frac{1.04^n - 1}{0.04} = 20 \Rightarrow 1.04^n = 1.8 \Rightarrow n = \frac{\ln 1.8}{\ln 1.04} \approx \mathbf{14.99}$$

So 15 deposits (the 15th slightly overshoots — in practice the last deposit is reduced, a "drop payment").

### 4. Practice Problems

**Problem 1.** Find the PV of \$600 at each year-end for 5 years at 8%.

**Problem 2.** Find the AV of \$1,500 deposited at each year-end for 8 years at 4%.

**Problem 3.** A court orders a structured settlement of \$12,000 per year for 20 years (year-end). At 5%, what lump sum funds it today?

**Problem 4.** Verify the identity $1 = i\,a_{\overline{n}|} + v^n$ numerically for $n = 10$, $i = 6\%$.

**Problem 5.** A loan of \$40,000 at 7% is repaid by year-end payments of \$5,000. Find the number of full payments needed (solve for $n$, round down) .

---

### Solutions

**Problem 1.** $a_{\overline{5}|8\%} = \frac{1 - 1.08^{-5}}{0.08} = \frac{1 - 0.680583}{0.08} = 3.99271$; $PV = \mathbf{\$2{,}395.63}$.

**Problem 2.** $s_{\overline{8}|4\%} = \frac{1.04^8 - 1}{0.04} = \frac{0.368569}{0.04} = 9.21423$; $AV = \mathbf{\$13{,}821.35}$.

**Problem 3.** $a_{\overline{20}|5\%} = \frac{1 - 0.376889}{0.05} = 12.46221$; lump sum $= \mathbf{\$149{,}546.52}$.

**Problem 4.** $0.06 \times 7.360087 + 0.558395 = 0.441605 + 0.558395 = \mathbf{1.000000}$ ✓

**Problem 5.** $5000\,a_{\overline{n}|} = 40000 \Rightarrow a_{\overline{n}|} = 8 \Rightarrow \frac{1 - 1.07^{-n}}{0.07} = 8 \Rightarrow 1.07^{-n} = 0.44 \Rightarrow n = \frac{-\ln 0.44}{\ln 1.07} \approx 12.14$: **12 full payments** (plus a smaller 13th to finish).

### 5. Key Takeaway

$a_{\overline{n}|} = \frac{1-v^n}{i}$ and $s_{\overline{n}|} = \frac{(1+i)^n - 1}{i}$, linked by $s = (1+i)^n a$ — one geometric series powering every loan, settlement, and savings plan on Exam 2.

---

## Lesson 39 — [MAS-I · Statistics] Point Estimation: Method of Moments

**Date:** 2026-08-05

### 1. Concept Introduction

Statistics inverts probability. Probability says: given Poisson($\lambda = 2$), what data should we expect? Statistics asks: given this claim data, what is $\lambda$? An **estimator** is a recipe turning data into a parameter guess, and the oldest recipe is the **method of moments (MoM)**: make the model's theoretical moments match the sample's observed moments, then solve for the parameters. Crude but fast, and often the first fit an actuary tries on loss data.

### 2. Mathematical Foundation

**Sample moments:**

$$m_1 = \bar{x} = \frac{1}{n}\sum x_i \qquad m_2 = \frac{1}{n}\sum x_i^2 \qquad (\text{in general } m_k = \tfrac1n\sum x_i^k)$$

**The method.** For a model with $r$ unknown parameters:
1. Write the first $r$ theoretical moments as functions of the parameters.
2. Set them equal to the sample moments: $E[X] = m_1$, $E[X^2] = m_2$, ...
3. Solve for the parameters. Hats denote estimates: $\hat\theta$.

**Standard one-parameter results:**

| Model | Match | Estimator |
|---|---|---|
| Poisson($\lambda$) | $\lambda = \bar x$ | $\hat\lambda = \bar x$ |
| Exponential (mean $\theta$) | $\theta = \bar x$ | $\hat\theta = \bar x$ |
| Bernoulli($p$) | $p = \bar x$ | $\hat p = \bar x$ |
| Uniform$[0, \theta]$ | $\theta/2 = \bar x$ | $\hat\theta = 2\bar x$ |

**Two-parameter template.** Note $\text{Var} = E[X^2] - (E[X])^2$, so matching the first two moments is equivalent to matching mean and variance (with the $n$-divisor variance $\hat\sigma^2 = m_2 - m_1^2$).

**Gamma($\alpha$, scale $\theta$)** (mean $\alpha\theta$, variance $\alpha\theta^2$):

$$\hat\alpha = \frac{\bar x^2}{\hat\sigma^2} \qquad \hat\theta = \frac{\hat\sigma^2}{\bar x}$$

### 3. Worked Examples

**Example 1 — Exponential severity.**
Four claims: \$2,000, \$5,000, \$5,000, \$8,000. Model: exponential with mean $\theta$.

$\bar x = 20{,}000/4 = 5{,}000$, so $\hat\theta = \mathbf{\$5{,}000}$. (Fitted model: $S(x) = e^{-x/5000}$; e.g. estimated $P(X > 10{,}000) = e^{-2} = 0.135$.)

**Example 2 — Gamma, two moments.**
Loss data yield $\bar x = 4$ and $m_2 = 24$ (in \$1,000s).

$$\hat\sigma^2 = 24 - 16 = 8 \qquad \hat\alpha = \frac{16}{8} = \mathbf{2} \qquad \hat\theta = \frac{8}{4} = \mathbf{2}$$

Fitted: Gamma(shape 2, scale 2) — mean $4$ ✓, variance $8$ ✓.

**Example 3 — Uniform, and a warning.**
Data: $\{1.2,\ 2.8,\ 4.9\}$ modeled as Uniform$[0, \theta]$. $\bar x = 2.9\overline{6}$, $\hat\theta = 2\bar x = \mathbf{5.93}$.

Warning: MoM can produce *impossible* estimates — if the data were $\{1, 2, 9\}$, $\hat\theta = 8 < 9 = $ the largest observation, an estimate contradicted by its own data. (Maximum likelihood fixes this; Lesson 51.)

### 4. Practice Problems

**Problem 1.** Annual claim counts for 6 policies: $\{0, 1, 0, 2, 1, 2\}$. Fit Poisson($\lambda$) by MoM.

**Problem 2.** Data with $\bar x = 3$ modeled as Uniform$[0,\theta]$: find $\hat\theta$, and the fitted $P(X > 4)$.

**Problem 3.** Normal model: sample of $n=5$ gives $\sum x = 250$, $\sum x^2 = 13{,}250$. Find $\hat\mu$ and $\hat\sigma^2$ (MoM, i.e. $n$-divisor).

**Problem 4.** Loss data: $\bar x = 10$, $m_2 = 160$. Fit Gamma($\alpha, \theta$).

**Problem 5.** For the exponential model, MoM used $E[X] = \theta$. Show that matching the *second* moment instead ($E[X^2] = 2\theta^2$) gives a different estimator, using Example 1's data. What does this reveal about MoM?

---

### Solutions

**Problem 1.** $\bar x = 6/6 = 1$: $\hat\lambda = \mathbf{1}$.

**Problem 2.** $\hat\theta = \mathbf{6}$; $P(X>4) = (6-4)/6 = \mathbf{1/3}$.

**Problem 3.** $\hat\mu = 50$; $m_2 = 2650$; $\hat\sigma^2 = 2650 - 2500 = \mathbf{150}$.

**Problem 4.** $\hat\sigma^2 = 160 - 100 = 60$; $\hat\alpha = 100/60 = \mathbf{5/3}$; $\hat\theta = 60/10 = \mathbf{6}$.

**Problem 5.** $m_2 = \frac{4 + 25 + 25 + 64}{4} \times 10^6 = 29.5 \times 10^6$; $\hat\theta = \sqrt{m_2/2} = \sqrt{14.75 \times 10^6} \approx \mathbf{\$3{,}841}$ — different from \$5,000. MoM estimators depend on *which* moments you match: the method is a family of recipes, not a single answer (one reason likelihood-based estimation, with its optimality properties, is preferred when tractable).

### 5. Key Takeaway

Set model moments equal to sample moments and solve: one parameter → match the mean; two parameters → match mean and variance ($\hat\alpha = \bar x^2/\hat\sigma^2$, $\hat\theta = \hat\sigma^2/\bar x$ for the gamma) — quick first estimates, refined later by maximum likelihood.

---

## Lesson 40 — [Exam 1 · Probability] The Poisson Process and Its Applications

**Date:** 2026-08-05

### 1. Concept Introduction

The Poisson *distribution* counts events in one fixed window. The Poisson *process* upgrades it to a machine running through time: claims arriving at rate $\lambda$ per year, continuously and independently. It answers richer questions — counts over any interval, waiting times between claims, splitting a claim stream into large and small — and it is the backbone of frequency modeling across Exam 1, MAS-I, and actuarial practice.

### 2. Mathematical Foundation

**Definition.** A Poisson process with rate $\lambda$ satisfies:
1. Counts in **disjoint intervals are independent**;
2. The count in any interval of length $t$ is **Poisson($\lambda t$)**;
3. Events occur one at a time.

$$P(N(t) = k) = \frac{e^{-\lambda t}(\lambda t)^k}{k!} \qquad E[N(t)] = \text{Var}(N(t)) = \lambda t$$

**Waiting times.** The time to the first event (equivalently, between consecutive events):

$$P(T_1 > t) = P(N(t) = 0) = e^{-\lambda t} \quad \Rightarrow \quad T_1 \sim \text{Exponential}(\lambda)$$

Interarrival times are i.i.d. exponential with mean $1/\lambda$ — and inherit its memorylessness. The time to the $r$-th event is a sum of $r$ exponentials: Gamma($r, 1/\lambda$) (Lesson 49).

**Thinning (splitting).** If each event is independently "type A" with probability $p$: type-A events form their own Poisson process with rate $\lambda p$, type-B with rate $\lambda(1-p)$, and the two processes are independent. (Remarkable — and heavily tested.)

**Superposition.** Independent Poisson processes with rates $\lambda_1, \lambda_2$ merge into one with rate $\lambda_1 + \lambda_2$.

### 3. Worked Examples

**Example 1 — Counts over an interval.**
Claims arrive Poisson at $\lambda = 3$ per year. Probability of exactly 4 claims in 2 years: $N(2) \sim$ Poisson(6):

$$P(N(2) = 4) = \frac{e^{-6}6^4}{4!} = \frac{1296}{24}e^{-6} = 54e^{-6} \approx \mathbf{0.1339}$$

**Example 2 — Waiting time.**
Same process: probability the *first* claim takes more than 6 months.

$$P(T_1 > 0.5) = e^{-3(0.5)} = e^{-1.5} \approx \mathbf{0.2231}$$

**Example 3 — Thinning.**
20% of claims exceed \$50,000. Large claims form a Poisson process at rate $3 \times 0.2 = 0.6$/year:

$$P(\text{no large claims in a year}) = e^{-0.6} \approx \mathbf{0.5488}$$

No conditioning gymnastics required — thinning hands you an independent process directly.

### 4. Practice Problems

**Problem 1.** Calls arrive Poisson at 5 per day. Find $P(\text{exactly 3 calls in half a day})$.

**Problem 2.** For Problem 1's process: the expected number and SD of calls over a 4-day span.

**Problem 3.** Claims arrive at $\lambda = 2$/year. Find the probability the first claim of the year arrives in the first quarter (i.e., $T_1 \le 0.25$).

**Problem 4.** A process has $\lambda = 10$/hour; each event is flagged with probability 0.3. Find the probability of exactly 2 flagged events in one hour.

**Problem 5.** Two independent claim streams: auto at 1.5/year, property at 0.5/year. Find the probability of exactly one claim (of any type) in the next 6 months, and the probability it's an auto claim given exactly one occurred.

---

### Solutions

**Problem 1.** $N(0.5) \sim$ Poisson(2.5): $P(3) = e^{-2.5}(2.5)^3/6 = 2.604e^{-2.5} \approx \mathbf{0.2138}$.

**Problem 2.** Poisson(20): mean $\mathbf{20}$, SD $= \sqrt{20} \approx \mathbf{4.472}$.

**Problem 3.** $1 - e^{-2(0.25)} = 1 - e^{-0.5} \approx \mathbf{0.3935}$.

**Problem 4.** Flagged process: Poisson(3) per hour. $P(2) = e^{-3}9/2 = 4.5e^{-3} \approx \mathbf{0.2240}$.

**Problem 5.** Merged rate 2/year → over 0.5 years, Poisson(1): $P(\text{exactly one}) = e^{-1} \approx \mathbf{0.3679}$. Given one event, it's auto with probability $\frac{1.5}{2} = \mathbf{0.75}$ (rates split proportionally — the flip side of thinning).

### 5. Key Takeaway

Poisson process: counts over length-$t$ windows are Poisson($\lambda t$), gaps between events are exponential($\lambda$), streams split (rate $\lambda p$) and merge (rates add) — one model, four superpowers.

---

## Block Recap — Lessons 31–40

- **Exam 1 (L31, 34, 37, 40):** the waiting-time family grew — negative binomial ($r$-th success, mean $r/p$) beside the geometric; hypergeometric for sampling without replacement (binomial mean, variance shrunk by $\frac{N-n}{N-1}$); and the Poisson distribution (mean = variance = $\lambda$, additive) extended to the Poisson process with exponential interarrivals, thinning, and superposition.
- **Exam 2 (L32, 35, 38):** rate conversions through the master identity $(1+i) = (1+\frac{i^{(m)}}{m})^m = (1-\frac{d^{(m)}}{m})^{-m} = e^\delta$; equations of value — every problem is cash flows moved to one comparison date; and the annuity-immediate pair $a_{\overline{n}|} = \frac{1-v^n}{i}$, $s_{\overline{n}|} = \frac{(1+i)^n-1}{i}$ applied to loans, settlements, and savings.
- **MAS-I (L33, 36, 39):** statistics as inverted probability — statistics are random variables with $\text{SE}(\bar X) = \sigma/\sqrt n$; the CLT makes averages and totals normal regardless of population shape (standardize and read $\Phi$); and the method of moments turns sample moments into first-pass parameter estimates.

**Next block (Lessons 41–50):** annuities-due, deferred and continuous annuities, perpetuities (Exam 2); uniform, exponential, and gamma distributions (Exam 1); estimator quality, likelihood, and maximum likelihood estimation (MAS-I).
