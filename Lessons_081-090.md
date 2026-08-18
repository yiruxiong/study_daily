# Lessons 81–90: Tier 2 Closes, Tier 3 "Core" Opens

*Part of the 8-month Actuarial Study Plan — see `Actuarial_Curriculum_Syllabus.md`.*

Lessons 81–84 are the final Tier 2 review sets (estimation, continuous distributions, loans & bonds, hypothesis testing). Lesson 85 opens **Tier 3 "Core"** with joint distributions. *(This file continues through Lesson 90.)*

---

## Lesson 81 — [MAS-I · Statistics] Review: Estimation Problem Set

**Date:** 2026-08-05

### 1. The Estimation Toolkit (Lessons 39–57, at a glance)

- **Method of moments:** match $E[X] = \bar x$ (and $E[X^2] = m_2$ for two parameters). Gamma: $\hat\alpha = \bar x^2/\hat\sigma^2$, $\hat\theta = \hat\sigma^2/\bar x$.
- **Maximum likelihood:** maximize $\ell(\theta) = \sum\ln f(x_i;\theta)$; exponential/Poisson/Bernoulli → $\bar x$; Uniform$[0,\theta]$ → $\max x_i$ (boundary!); normal → $(\bar x, \frac1n\sum(x-\bar x)^2)$. Invariance: MLE of $g(\theta)$ is $g(\hat\theta)$.
- **Quality:** $\text{MSE} = \text{Var} + \text{Bias}^2$; compare by MSE, not bias alone.
- **Intervals:** $\bar x \pm z\,\sigma/\sqrt n$ (or $t_{n-1}$ with $s$); $\hat p \pm z\sqrt{\hat p\hat q/n}$; variance via $\chi^2_{n-1}$.

Work each problem before reading solutions. Target: ~6 minutes each.

### 2. Problem Set

**Problem 1.** Severities $\{300, 700, 800, 1200\}$ modeled as exponential. Fit by MoM (= MLE here) and estimate $P(X > 1000)$.

**Problem 2.** Loss data give $\bar x = 6$ and $m_2 = 54$. Fit Gamma($\alpha, \theta$) by moments.

**Problem 3.** Claim counts $\{0, 2, 1, 1, 0, 2\}$, Poisson model: find $\hat\lambda_{\text{MLE}}$ and the MLE of $P(X = 0)$.

**Problem 4.** Data $\{2.1, 3.7, 1.4, 4.4\}$ under Uniform$[0, \theta]$: give the MLE, the MoM estimate, and the bias-corrected MLE $\frac{n+1}{n}\max$.

**Problem 5.** Estimator A: unbiased, variance 10. Estimator B: bias $-1.5$, variance 6. Which wins on MSE?

**Problem 6.** $n = 36$ claims, $\bar x = 850$, known $\sigma = 90$: build the 95% CI for the mean, and state what "95%" refers to.

---

### Solutions

**Problem 1.** $\hat\theta = \bar x = 3000/4 = \mathbf{750}$. By invariance: $\widehat{P(X>1000)} = e^{-1000/750} = e^{-4/3} \approx \mathbf{0.2636}$.

**Problem 2.** $\hat\sigma^2 = 54 - 36 = 18$: $\hat\alpha = 36/18 = \mathbf{2}$, $\hat\theta = 18/6 = \mathbf{3}$.

**Problem 3.** $\hat\lambda = 6/6 = \mathbf{1}$; $\widehat{P(X=0)} = e^{-1} \approx \mathbf{0.3679}$.

**Problem 4.** MLE $= \mathbf{4.4}$; MoM $= 2(11.6/4) = \mathbf{5.8}$; corrected $= \frac54(4.4) = \mathbf{5.5}$. (MoM here exceeds even the corrected value — with tiny samples the estimators disagree substantially.)

**Problem 5.** $\text{MSE}_A = 10$; $\text{MSE}_B = 6 + 2.25 = \mathbf{8.25}$: **B wins** despite its bias.

**Problem 6.** $850 \pm 1.96 \times 15 = \mathbf{(820.6,\ 879.4)}$. "95%" grades the *procedure*: in repeated sampling, 95% of intervals built this way capture the true mean — not a probability statement about this particular interval.

### 3. Key Takeaway

Moments for speed, likelihood for optimality (and boundaries when support depends on the parameter), MSE for judging, and intervals for honesty — the four moves of estimation, now drilled.

---

## Lesson 82 — [Exam 1 · Probability] Review: Continuous Distributions Problem Set

**Date:** 2026-08-05

### 1. The Continuous Toolkit (Lessons 22–76, at a glance)

| Distribution | Density / trigger | Mean | Variance | Tail $S(x)$ |
|---|---|---|---|---|
| Uniform$[a,b]$ | flat; "equally likely" | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ | length ratio |
| Exponential($\theta$) | waiting time; memoryless | $\theta$ | $\theta^2$ | $e^{-x/\theta}$ |
| Gamma($\alpha,\theta$) | $\alpha$ exponential stages | $\alpha\theta$ | $\alpha\theta^2$ | Poisson sum (integer $\alpha$) |
| Normal($\mu,\sigma^2$) | sums/averages (CLT) | $\mu$ | $\sigma^2$ | $1-\Phi(\frac{x-\mu}{\sigma})$ |
| Lognormal($\mu,\sigma$) | $e^{\text{normal}}$; multiplicative | $e^{\mu+\sigma^2/2}$ | — | $1-\Phi(\frac{\ln x-\mu}{\sigma})$ |
| Beta($a,b$) | proportions on $[0,1]$ | $\frac{a}{a+b}$ | $\frac{ab}{(a+b)^2(a+b+1)}$ | polynomial |

Plus: percentiles by inverting $F$; transformations by the CDF method; mixed distributions with $E[X^k] = qE[Y^k]$. Target: ~6 minutes per problem.

### 2. Problem Set

**Problem 1.** Losses uniform on $[200, 1200]$: find $P(X > 900)$, $E[X]$, and Var$(X)$.

**Problem 2.** Severity exponential with mean 400: find $P(300 < X < 800)$ and the median.

**Problem 3.** Settlement time is Gamma($\alpha = 2$, $\theta = 500$) hours: find the mean, variance, and $P(X > 1500)$.

**Problem 4.** Aggregate claims $\sim N(10{,}000, 1{,}500^2)$: find $P(X > 12{,}475)$ and the 99th percentile.

**Problem 5.** Severity lognormal with $\mu = 6$, $\sigma = 0.8$: find the median, the mean, and $P(X > 1000)$.

**Problem 6 (mixed).** A policy pays 0 with probability 0.6; otherwise the payment is exponential with mean 2,000. Find $E[X]$, SD$(X)$, and $P(X > 1000)$.

---

### Solutions

**Problem 1.** $P(X>900) = \frac{300}{1000} = \mathbf{0.3}$; $E[X] = \mathbf{700}$; Var $= \frac{1000^2}{12} \approx \mathbf{83{,}333}$.

**Problem 2.** $e^{-300/400} - e^{-800/400} = e^{-0.75} - e^{-2} = 0.4724 - 0.1353 = \mathbf{0.3370}$; median $= 400\ln2 \approx \mathbf{277.26}$.

**Problem 3.** Mean $= \mathbf{1000}$; Var $= \mathbf{500{,}000}$. Erlang tail, $x/\theta = 3$: $P = e^{-3}(1 + 3) = \mathbf{0.1991}$.

**Problem 4.** $z = \frac{2475}{1500} = 1.65$: $P \approx \mathbf{0.0495}$. 99th percentile: $10000 + 2.326(1500) = \mathbf{13{,}489}$.

**Problem 5.** Median $= e^6 \approx \mathbf{403.43}$; mean $= e^{6.32} \approx \mathbf{555.57}$. $P(X>1000) = P\left(Z > \frac{\ln 1000 - 6}{0.8}\right) = P(Z > 1.135) \approx \mathbf{0.1283}$.

**Problem 6.** $E[X] = 0.4(2000) = \mathbf{800}$. $E[X^2] = 0.4 \times 2(2000)^2 = 3{,}200{,}000$; Var $= 3.2\text{M} - 640{,}000 = 2{,}560{,}000$; SD $= \mathbf{1600}$. $P(X>1000) = 0.4\,e^{-0.5} \approx \mathbf{0.2426}$.

### 3. Key Takeaway

Six distributions cover the continuous exam terrain — pick by story (flat / waiting / staged / aggregated / multiplicative / proportional), then compute with tails, percentile inversions, and the mixed-distribution weighting $qE[Y^k]$.

---

## Lesson 83 — [Exam 2 · Financial Math] Review: Loans & Bonds Problem Set

**Date:** 2026-08-05

### 1. The Loans & Bonds Toolkit (Lessons 62–77, at a glance)

- **Loan payment:** $P = L / a_{\overline{n}|i}$. **Balance:** prospective $Pa_{\overline{n-k}|}$; retrospective $L(1+i)^k - Ps_{\overline{k}|}$.
- **Amortization row:** $I_k = iB_{k-1}$, $PR_k = P - I_k = Pv^{n-k+1}$ (growing at $1+i$); total interest $= nP - L$.
- **Sinking fund:** outlay $= Li + L/s_{\overline{n}|j}$; equals amortization iff $j = i$.
- **Bond price:** $P = Fr\,a_{\overline{n}|j} + Cv^n = C + (Fr - Cj)a_{\overline{n}|j}$; premium iff $r > j$. **Book value:** $B_k = B_{k-1}(1+j) - Fr$.
- **Yield:** the rate making NPV zero; quadratic in $v$ for two-date problems.

Target: ~6 minutes per problem.

### 2. Problem Set

**Problem 1.** A \$200,000 loan is repaid by 20 level annual year-end payments at 6%. Find the payment.

**Problem 2.** For Problem 1's loan, find the outstanding balance after 5 payments (prospective) and the interest/principal split of payment 6.

**Problem 3.** A \$100,000 obligation due in 15 years is handled by paying 6% annual interest plus level deposits into a sinking fund earning 4%. Find the total annual outlay and compare with amortizing at 6%.

**Problem 4.** Price a \$1,000 par bond with 5% annual coupons, 12 years, yielding 6% annual. Premium or discount?

**Problem 5.** For Problem 4's bond, compute the book value after one coupon and identify the accretion.

**Problem 6.** An investment of \$8,000 returns \$4,500 at $t=1$ and \$4,500 at $t=2$. Find the yield rate.

---

### Solutions

**Problem 1.** $a_{\overline{20}|6\%} = 11.469921$: $P = 200000/11.469921 = \mathbf{\$17{,}436.91}$.

**Problem 2.** $B_5 = 17436.91 \times a_{\overline{15}|6\%} = 17436.91 \times 9.712249 = \mathbf{\$169{,}352.35}$.
Payment 6: interest $= 0.06 \times 169352.35 = \mathbf{10{,}161.14}$; principal $= 17436.91 - 10161.14 = \mathbf{7{,}275.77}$.

**Problem 3.** Interest: 6,000. Deposit: $s_{\overline{15}|4\%} = 20.023588$, $D = 100000/20.023588 = 4{,}994.11$. Total $= \mathbf{\$10{,}994.11}$. Amortizing: $100000/a_{\overline{15}|6\%} = 100000/9.712249 = \mathbf{\$10{,}296.28}$ — the 4% fund costs \$697.83/year extra.

**Problem 4.** $a_{\overline{12}|6\%} = 8.383844$, $v^{12} = 0.496969$: $P = 50(8.383844) + 496.97 = 419.19 + 496.97 = \mathbf{\$916.16}$ — **discount** ($r = 5\% < j = 6\%$).

**Problem 5.** $B_1 = 916.16(1.06) - 50 = 971.13 - 50 = \mathbf{\$921.13}$. Interest earned $54.97$ vs coupon $50$: accretion $= \mathbf{\$4.97}$, walking the book value up toward 1,000.

**Problem 6.** $4500v + 4500v^2 = 8000 \Rightarrow 4500v^2 + 4500v - 8000 = 0$: $v = \frac{-4500 + \sqrt{4500^2 + 4(4500)(8000)}}{9000} = \frac{-4500 + \sqrt{164{,}250{,}000}}{9000} = \frac{-4500 + 12816.01}{9000} = 0.924001$; $i = 1/v - 1 = \mathbf{8.23\%}$.

### 3. Key Takeaway

Loans and bonds are one machine: level payments priced by annuity factors, balances by prospective/retrospective valuation, book values rolling as $B(1+j) - \text{cash}$, and yields as NPV zeros — the toolkit box above is the whole tier in nine lines.

---

## Lesson 84 — [MAS-I · Statistics] Review: Hypothesis Testing Problem Set

**Date:** 2026-08-05

### 1. The Testing Toolkit (Lessons 60–72, at a glance)

- **Framework:** $H_0$ (with equality) vs $H_1$ (sided by the question); fix $\alpha$; reject beyond the critical value; p-value = extremeness under $H_0$; never "accept" $H_0$.
- **Statistics:** mean: $z = \frac{\bar x - \mu_0}{\sigma/\sqrt n}$ or $t_{n-1}$ with $s$; two independent means: $\frac{\bar x_1 - \bar x_2}{\sqrt{\sigma_1^2/n_1 + \sigma_2^2/n_2}}$; proportion: $\frac{\hat p - p_0}{\sqrt{p_0q_0/n}}$ ($p_0$ in the SE!); variance: $\frac{(n-1)s^2}{\sigma_0^2} \sim \chi^2_{n-1}$; GOF: $\sum\frac{(O-E)^2}{E} \sim \chi^2_{k-1-m}$.
- **Errors:** $\alpha$ chosen, $\beta$ computed via the cutoff-in-data-units two-step; power $= 1-\beta$; $n = \left(\frac{(z_\alpha + z_\beta)\sigma}{\text{effect}}\right)^2$.

Target: ~6 minutes per problem.

### 2. Problem Set

**Problem 1.** Assumed mean severity \$1,200; sample: $n = 49$, $\bar x = 1{,}150$, known $\sigma = 175$. Two-sided test at 5%, with p-value.

**Problem 2.** Settlement times: $n = 16$, $\bar x = 42$ days, $s = 8$. Test $H_0: \mu = 38$ vs $H_1: \mu > 38$ at 5% ($t_{0.05,15} = 1.753$).

**Problem 3.** Assumed renewal-at-full-price rate 20%; observed 70 of 400. Two-sided test at 5%.

**Problem 4.** Assumed severity variance $\sigma_0^2 = 2{,}500$; a normal sample of $n = 21$ gives $s^2 = 3{,}600$. Test $H_1: \sigma^2 > 2500$ at 5% ($\chi^2_{0.05,20} = 31.410$).

**Problem 5.** For the setup $H_0: \mu = 200$ vs $H_1: \mu > 200$, $\sigma = 40$, $n = 64$, $\alpha = 0.05$: find the power against a true mean of 210.

**Problem 6.** A fraud model is tuned so that flagging an honest claim (take $H_0$: claim honest) happens 1% of the time. Management asks to "also make sure we never miss real fraud." Explain the constraint in error-trade-off terms and name the only two levers available.

---

### Solutions

**Problem 1.** $z = \frac{-50}{175/7} = \frac{-50}{25} = -2.0$; $|z| > 1.96$: **reject**; p $= 2(1 - \Phi(2)) \approx \mathbf{0.0455}$.

**Problem 2.** $t = \frac{4}{8/4} = 2.0 > 1.753$: **reject** — evidence settlement times exceed 38 days.

**Problem 3.** $\hat p = 0.175$; $SE_0 = \sqrt{0.2 \times 0.8/400} = 0.02$; $z = \frac{-0.025}{0.02} = -1.25$; $|z| < 1.96$: **fail to reject** (p ≈ 0.2113).

**Problem 4.** $\chi^2 = \frac{20 \times 3600}{2500} = 28.8 < 31.410$: **fail to reject** — a 44% variance excess is still within noise at $n = 21$ (variance tests are data-hungry; Lesson 69).

**Problem 5.** Cutoff: $c = 200 + 1.645 \times 5 = 208.225$. Power $= 1 - \Phi\left(\frac{208.225 - 210}{5}\right) = 1 - \Phi(-0.355) \approx \mathbf{0.639}$.

**Problem 6.** "Never miss fraud" means $\beta = 0$, impossible at fixed $\alpha = 1\%$ with fixed data: at a given sample size, shrinking one error inflates the other. The only levers: accept a higher false-alarm rate $\alpha$, or buy more information (larger $n$ / better features) to push the whole trade-off curve outward.

### 3. Key Takeaway

Every test is the same sentence — standardized discrepancy vs. a null reference distribution — with five statistics to choose among, and the error trade-off ($\alpha$ chosen, $\beta$ bought with $n$) governing what any verdict is worth.

---

## Lesson 85 — [Exam 1 · Probability] Joint Probability Distributions: The Discrete Case

**Date:** 2026-08-05

*Tier 3 "Core" begins.* Tier 2 studied one random variable at a time. Real portfolios are webs of related quantities — auto and home claims from the same household, frequency and severity of the same account. Tier 3's Exam 1 track is the mathematics of **several random variables at once**, and it starts here, with the discrete joint distribution.

### 1. Concept Introduction

A **joint PMF** is a table: every combination of values for $(X, Y)$ gets a probability, and the whole table sums to 1. Everything you might want — each variable's own ("marginal") distribution, probabilities of combined events like $X + Y \le 1$ or $X > Y$, expectations of products — is read off the table by summing the right cells. The one deep lesson: **the marginals do not determine the joint.** How variables co-move is extra information, and it is exactly the information insurers care about.

### 2. Mathematical Foundation

**Joint PMF:** $p(x, y) = P(X = x, Y = y)$, with $p \ge 0$ and $\sum_x\sum_y p(x,y) = 1$.

**Marginal PMFs** (sum out the other variable — row and column totals):

$$p_X(x) = \sum_y p(x, y) \qquad p_Y(y) = \sum_x p(x, y)$$

**Probability of any event:** sum the qualifying cells: $P((X,Y) \in A) = \sum_{(x,y)\in A} p(x,y)$.

**Expectations over the table:**

$$E[g(X, Y)] = \sum_x \sum_y g(x,y)\,p(x,y)$$

— in particular $E[XY]$ (sum of $xy \cdot p$ over all cells), and $E[X + Y] = E[X] + E[Y]$ *always* (linearity needs no independence).

**Independence** (the product test): $X \perp Y$ iff

$$p(x, y) = p_X(x)\,p_Y(y) \quad \text{for every cell.}$$

One failing cell kills independence. (Checking all cells is the only complete test; a single product match proves nothing.)

**Conditional slices (preview of the coming lessons):** $P(X = x \mid Y = y) = \frac{p(x,y)}{p_Y(y)}$ — a renormalized row or column.

### 3. Worked Examples

Household policies: $X$ = auto claims (0, 1, 2), $Y$ = home claims (0, 1) this year:

| $p(x,y)$ | $y = 0$ | $y = 1$ | $p_X(x)$ |
|---|---|---|---|
| $x = 0$ | 0.40 | 0.05 | 0.45 |
| $x = 1$ | 0.25 | 0.10 | 0.35 |
| $x = 2$ | 0.05 | 0.15 | 0.20 |
| $p_Y(y)$ | 0.70 | 0.30 | 1.00 ✓ |

**Example 1 — Marginals and means.**
Row/column sums as shown. $E[X] = 0(0.45) + 1(0.35) + 2(0.20) = \mathbf{0.75}$; $E[Y] = \mathbf{0.30}$; and immediately $E[X+Y] = 1.05$ total expected claims.

**Example 2 — Event probabilities.**

$$P(X + Y \le 1) = p(0,0) + p(0,1) + p(1,0) = 0.40 + 0.05 + 0.25 = \mathbf{0.70}$$
$$P(X > Y) = p(1,0) + p(2,0) + p(2,1) = 0.25 + 0.05 + 0.15 = \mathbf{0.45}$$

(Just circle the qualifying cells and add — no formulas.)

**Example 3 — $E[XY]$ and the independence check.**
Only cells with both $x \ne 0$ and $y \ne 0$ contribute:

$$E[XY] = (1)(1)(0.10) + (2)(1)(0.15) = \mathbf{0.40}$$

Independence test on one cell: $p(0,0) = 0.40$ vs $p_X(0)p_Y(0) = 0.45 \times 0.70 = 0.315$ — **not independent**. Households with auto claims are disproportionately likely to have home claims too ($E[XY] = 0.40 > E[X]E[Y] = 0.225$ — positive association; the "covariance" naming this arrives in the Tier 3 sequence). An insurer covering both perils for the same households holds more joint risk than independent marginals would suggest.

### 4. Practice Problems

Use this table: $p(1,1) = 0.15$, $p(1,2) = 0.10$, $p(1,3) = 0.05$, $p(2,1) = 0.10$, $p(2,2) = 0.20$, $p(2,3) = 0.10$, $p(3,1) = 0.05$, $p(3,2) = 0.10$, $p(3,3) = 0.15$.

**Problem 1.** Verify it's a valid joint PMF and find both marginals.

**Problem 2.** Compute $P(X = Y)$, $P(X < Y)$, and $P(X + Y = 4)$.

**Problem 3.** Find $E[X]$, $E[Y]$, and $E[X + Y]$.

**Problem 4.** Find $E[XY]$ and compare with $E[X]E[Y]$: which direction is the association?

**Problem 5.** Are $X$ and $Y$ independent? Test the cell $(1,1)$.

**Problem 6.** Construct the joint table that *would* make $X$ and $Y$ independent with these same marginals, and give its $(1,1)$ entry.

---

### Solutions

**Problem 1.** Sum $= 0.15+0.10+0.05+0.10+0.20+0.10+0.05+0.10+0.15 = 1.00$ ✓.
$p_X$: $0.30, 0.40, 0.30$ (rows). $p_Y$: $0.30, 0.40, 0.30$ (columns) — same shape by coincidence of design.

**Problem 2.** $P(X=Y) = 0.15 + 0.20 + 0.15 = \mathbf{0.50}$. $P(X<Y) = p(1,2)+p(1,3)+p(2,3) = \mathbf{0.25}$. $P(X+Y=4) = p(1,3)+p(2,2)+p(3,1) = 0.05+0.20+0.05 = \mathbf{0.30}$.

**Problem 3.** $E[X] = 1(0.3)+2(0.4)+3(0.3) = \mathbf{2.0}$; $E[Y] = \mathbf{2.0}$; $E[X+Y] = \mathbf{4.0}$.

**Problem 4.** $E[XY] = 1(0.15)+2(0.10)+3(0.05)+2(0.10)+4(0.20)+6(0.10)+3(0.05)+6(0.10)+9(0.15) = 0.15+0.20+0.15+0.20+0.80+0.60+0.15+0.60+1.35 = \mathbf{4.20}$. Versus $E[X]E[Y] = 4.0$: **positive association** (matching values are overweighted — see $P(X=Y) = 0.5$).

**Problem 5.** $p(1,1) = 0.15$ vs $p_X(1)p_Y(1) = 0.09$: **not independent**.

**Problem 6.** Independent table: every cell $= p_X(x)p_Y(y)$; the $(1,1)$ entry would be $0.3 \times 0.3 = \mathbf{0.09}$ (full table: rows $0.09, 0.12, 0.09 / 0.12, 0.16, 0.12 / 0.09, 0.12, 0.09$). Same marginals, different joint — the co-movement is genuinely *extra* information.

### 5. Key Takeaway

A discrete joint distribution is a table summing to 1: marginals are row/column totals, event probabilities are sums of qualifying cells, $E[g(X,Y)]$ weights $g$ over the table — and independence demands *every* cell factor into its marginals, because marginals alone never pin down the joint.

---

*Lessons 86–90 continue in this file: joint continuous distributions, marginals, conditional distributions, and independence of random variables (Tier 3 rotation).*
