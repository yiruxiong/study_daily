# Lessons 71–80: Tier 2 Rotation — Bonds & Sinking Funds, Loss Models, First Review Sets

*Part of the 8-month Actuarial Study Plan — see `Actuarial_Curriculum_Syllabus.md`.*

---

## Lesson 71 — [Exam 2 · Financial Math] Sinking Funds

**Date:** 2026-08-05

### 1. Concept Introduction

Amortization retires debt gradually. The **sinking fund** method takes the other road: pay the lender *interest only* each period, and separately deposit into a fund that will accumulate to the full principal at maturity. Corporations financing bond redemptions and jurisdictions retiring municipal debt use exactly this structure. The analytical payoff: comparing the two methods exposes precisely how the *fund's* earning rate drives total cost — and reveals a beautiful identity when the two rates agree.

### 2. Mathematical Foundation

**Setup.** Loan $L$ for $n$ periods; loan (interest) rate $i$; sinking fund earns rate $j$.

**Periodic outlay:**

$$\text{Total payment} = \underbrace{L\,i}_{\text{interest to lender}} + \underbrace{\frac{L}{s_{\overline{n}|j}}}_{\text{sinking fund deposit}}$$

The deposit is sized so the fund hits $L$ at time $n$: $D\,s_{\overline{n}|j} = L$.

**Comparison with amortization at rate $i$:** the amortization payment is $L/a_{\overline{n}|i}$.

**The identity (Lesson 38's mystery resolved):**

$$\frac{1}{a_{\overline{n}|i}} = \frac{1}{s_{\overline{n}|i}} + i$$

If the sinking fund earns the *loan* rate ($j = i$), the two methods cost exactly the same per period — an amortization payment *is* interest plus a principal deposit earning the loan rate.

**When $j < i$ (the usual case):** the sinking fund method costs more per period — your savings earn less than your debt charges. When $j > i$: cheaper (rare — arbitrage-scented).

**Net interest view:** effective periodic cost of debt $= Li - (\text{fund's interest earnings})$; some problems ask for the borrower's "net effective rate" — solve $L/a_{\overline{n}|i^*} = $ total outlay for $i^*$.

### 3. Worked Examples

**Example 1 — Full comparison.**
$L = \$20{,}000$, $n = 10$ years, loan rate $i = 7\%$, sinking fund earns $j = 5\%$.

Interest to lender: $20{,}000 \times 0.07 = 1{,}400$ per year.
Sinking fund deposit: $s_{\overline{10}|5\%} = 12.577893$, so $D = \frac{20{,}000}{12.577893} = 1{,}590.09$.

$$\text{Total outlay} = 1400 + 1590.09 = \mathbf{\$2{,}990.09 \text{ per year}}$$

Amortization at 7%: $a_{\overline{10}|7\%} = 7.023582$, payment $= \frac{20{,}000}{7.023582} = \mathbf{\$2{,}847.55}$.

The sinking fund route costs \$142.54 more per year — the toll for parking savings at 5% while owing at 7%.

**Example 2 — The $j = i$ identity, numerically.**
Same loan with $j = 7\%$: $s_{\overline{10}|7\%} = 13.816448$, $D = 1447.53$; total $= 1400 + 1447.53 = 2847.53$ — the amortization payment to the penny (rounding) ✓. And indeed $\frac{1}{7.023582} = 0.142378 = \frac{1}{13.816448} + 0.07 = 0.072378 + 0.07$ ✓.

**Example 3 — Fund balance mid-stream.**
In Example 1, the sinking fund balance after 6 deposits: $1590.09 \times s_{\overline{6}|5\%} = 1590.09 \times 6.801913 = \mathbf{\$10{,}815.65}$ — the borrower's *net* debt position is $20{,}000 - 10{,}815.65 = \$9{,}184.35$, though the lender still sees the full \$20,000 owed.

### 4. Practice Problems

**Problem 1.** $L = 5{,}000$, $n = 5$, loan rate 6%, fund rate 4%. Find the annual outlay under the sinking fund method.

**Problem 2.** Compare Problem 1 with amortization at 6%.

**Problem 3.** For Problem 1, find the fund balance after 3 deposits and the borrower's net debt.

**Problem 4.** A borrower can amortize at 6.5% or use a sinking fund with loan rate 6% and fund rate $j$. For what $j$ are the methods equal in annual cost on a 10-year, \$100,000 loan? (Set up and solve numerically to the nearest 0.1%.)

**Problem 5.** Verify the identity $\frac{1}{a_{\overline{5}|6\%}} = \frac{1}{s_{\overline{5}|6\%}} + 0.06$ numerically.

---

### Solutions

**Problem 1.** Interest $= 300$; $s_{\overline{5}|4\%} = 5.416323$, $D = 5000/5.416323 = 923.14$. Total $= \mathbf{\$1{,}223.14}$.

**Problem 2.** $a_{\overline{5}|6\%} = 4.212364$; payment $= \mathbf{\$1{,}186.98}$ — \$36.16/year cheaper than the sinking-fund route.

**Problem 3.** $923.14 \times s_{\overline{3}|4\%} = 923.14 \times 3.1216 = \mathbf{\$2{,}881.68}$; net debt $= 5000 - 2881.68 = \mathbf{\$2{,}118.32}$.

**Problem 4.** Amortization cost: $100000/a_{\overline{10}|6.5\%} = 100000/7.188830 = 13{,}910.47$. Sinking fund: $6000 + 100000/s_{\overline{10}|j} = 13910.47 \Rightarrow s_{\overline{10}|j} = 12.643681 \Rightarrow j \approx \mathbf{5.1\%}$ (trial: $s_{\overline{10}|5\%} = 12.578$, $s_{\overline{10}|5.2\%} \approx 12.694$; interpolating ≈ 5.11%).

**Problem 5.** $a_{\overline{5}|} = 4.212364 \Rightarrow 1/a = 0.237396$; $s_{\overline{5}|} = 5.637093 \Rightarrow 1/s = 0.177396$; $0.177396 + 0.06 = 0.237396$ ✓.

### 5. Key Takeaway

Sinking fund outlay $= Li + L/s_{\overline{n}|j}$: pay interest, fund the principal separately — identical to amortization when $j = i$ (the identity $\frac1{a_{\overline{n}|}} = \frac1{s_{\overline{n}|}} + i$), more expensive whenever the fund earns less than the loan charges.

---

## Lesson 72 — [MAS-I · Statistics] Goodness-of-Fit Tests (Chi-Square)

**Date:** 2026-08-05

### 1. Concept Introduction

You've fitted a Poisson to claim counts (Lesson 48). Does it actually *fit*? The **chi-square goodness-of-fit test** compares observed category counts with the counts the model predicts, aggregating the discrepancies into one statistic with a known null distribution. It's the standard first screen for "is this model consistent with the data?" — for dice, for claim-count distributions, for severity models after binning.

### 2. Mathematical Foundation

**Setup.** $n$ observations across $k$ categories; observed counts $O_1, \ldots, O_k$; a hypothesized model giving expected counts $E_i = n p_i$.

**Statistic:**

$$\chi^2 = \sum_{i=1}^{k} \frac{(O_i - E_i)^2}{E_i} \;\sim\; \chi^2_{k - 1 - m} \text{ under } H_0 \text{ (approximately)}$$

where $m$ = number of parameters **estimated from the data** to compute the $E_i$ — each estimated parameter spends one degree of freedom.

**Mechanics and rules of thumb:**
- Right-tailed test only: big $\chi^2$ = bad fit. Reject if $\chi^2 > \chi^2_{\alpha,\,df}$.
- Validity: all $E_i \ge 5$ (merge sparse categories — usually the right tail — before computing).
- Failing to reject means *consistent with*, not *proven* — small samples lack power to expose misfit (Lesson 63's lesson, echoed).
- Suspiciously *small* $\chi^2$ (fit too good) occasionally flags fabricated data — a famous forensic use.

### 3. Worked Examples

**Example 1 — Is the die fair?**
60 rolls: observed $\{8, 12, 9, 11, 10, 10\}$; fair-die expected: $E_i = 10$ each.

$$\chi^2 = \frac{4 + 4 + 1 + 1 + 0 + 0}{10} = 1.0 \qquad df = 6 - 1 - 0 = 5, \quad \chi^2_{0.05,5} = 11.07$$

$1.0 \ll 11.07$: **fail to reject** — thoroughly consistent with fairness.

**Example 2 — Poisson fit to claim counts (parameter estimated).**
200 policies; observed counts of claims: 0 claims: 80; 1: 75; 2: 30; 3 or more: 15. Fitted $\hat\lambda = \bar x = 1.0$ (estimated from this data). Expected under Poisson(1):

$E_0 = 200e^{-1} = 73.58$, $E_1 = 73.58$, $E_2 = 36.79$, $E_{3+} = 200 - 183.95 = 16.05$.

$$\chi^2 = \frac{(80-73.58)^2}{73.58} + \frac{(75-73.58)^2}{73.58} + \frac{(30-36.79)^2}{36.79} + \frac{(15-16.05)^2}{16.05}$$
$$= 0.560 + 0.027 + 1.253 + 0.069 = 1.909$$

$df = 4 - 1 - 1 = 2$ (one for the total, one for $\hat\lambda$); $\chi^2_{0.05,2} = 5.99$: **fail to reject** — Poisson(1) is a reasonable frequency model here.

**Example 3 — Merging sparse cells.**
If the model had predicted $E = \{60, 30, 7, 2.4, 0.6\}$ across five categories, the last two cells violate $E \ge 5$: merge to "3+" with $E = 3$... still under 5, so merge again to "2+" with $E = 10$ — *then* test with the reduced $k$. Merging is done on **expected**, not observed, counts.

### 4. Practice Problems

**Problem 1.** A claims triage system routes 4 categories with claimed proportions 40/30/20/10%. Observed among 500: $\{219, 138, 100, 43\}$. Test at 5% ($\chi^2_{0.05,3} = 7.81$).

**Problem 2.** 100 rolls of a suspect die: $\{10, 12, 30, 14, 18, 16\}$. Test fairness at 5%.

**Problem 3.** In Example 2, suppose the observed counts had been $\{90, 60, 35, 15\}$. Recompute $\chi^2$ and the verdict.

**Problem 4.** Why does estimating $\hat\lambda$ from the same data reduce the degrees of freedom by one? Intuition, not proof.

**Problem 5.** A colleague reports $\chi^2 = 0.02$ on $df = 5$ ($p \approx 0.9999$) for an agent's self-reported production data. What might you suspect, and why?

---

### Solutions

**Problem 1.** $E = \{200, 150, 100, 50\}$: $\chi^2 = \frac{361}{200} + \frac{144}{150} + 0 + \frac{49}{50} = 1.805 + 0.960 + 0 + 0.980 = \mathbf{3.745} < 7.81$: **fail to reject** — routing consistent with claims.

**Problem 2.** $E_i = 16.667$: deviations $\{-6.67, -4.67, 13.33, -2.67, 1.33, -0.67\}$; $\chi^2 = \frac{44.44 + 21.78 + 177.78 + 7.11 + 1.78 + 0.44}{16.667} = \frac{253.33}{16.667} = \mathbf{15.2} > 11.07$: **reject** — the pile-up on face 3 is beyond luck.

**Problem 3.** $\chi^2 = \frac{(90-73.58)^2}{73.58} + \frac{(60-73.58)^2}{73.58} + \frac{(35-36.79)^2}{36.79} + \frac{(15-16.05)^2}{16.05} = 3.664 + 2.506 + 0.087 + 0.069 = \mathbf{6.33} > 5.99$: **reject** — too many zero-claim policies for a pure Poisson (a hint toward zero-inflated or negative binomial models, Lesson 78).

**Problem 4.** Fitting $\hat\lambda$ tunes the model *toward this sample* — the expected counts are pulled closer to the observed ones than a pre-specified model's would be, so the statistic is systematically smaller; dropping one df recalibrates the yardstick.

**Problem 5.** Fit *that* good is itself improbable — genuine sampling noise should produce moderate discrepancies. Data manufactured to match expectations too neatly is a classic audit red flag (Fisher famously leveled this critique at Mendel's pea data).

### 5. Key Takeaway

$\chi^2 = \sum (O-E)^2/E$ against $\chi^2_{k-1-m}$: merge cells until every $E \ge 5$, spend one df per estimated parameter, reject only for *large* values — and treat "fits" as "not yet contradicted."

---

## Lesson 73 — [Exam 1 · Probability] Percentiles and the Inverse CDF Method

**Date:** 2026-08-05

### 1. Concept Introduction

"The 95th percentile loss" is regulatory language, pricing language, and risk-management language — it's the Value-at-Risk of Lesson 70's capital example. Computing percentiles means *inverting the CDF*, and that same inversion powers the standard algorithm for **simulating** any distribution from uniform random numbers — the inverse CDF (inverse transform) method, which every actuarial simulation ultimately rests on.

### 2. Mathematical Foundation

**Percentile.** The $100p$-th percentile $x_p$ solves

$$F(x_p) = p$$

(For continuous, strictly increasing $F$: unique. For discrete: take the *smallest* $x$ with $F(x) \ge p$.)

**Closed-form inversions worth memorizing:**

- **Uniform$[a,b]$:** $x_p = a + p(b-a)$
- **Exponential(mean $\theta$):** $1 - e^{-x/\theta} = p \Rightarrow x_p = -\theta\ln(1-p) = \theta\ln\frac{1}{1-p}$
- **Normal:** $x_p = \mu + z_p\sigma$ (via the z-table — Lesson 52)
- **Lognormal:** $x_p = e^{\mu + z_p \sigma}$ (Lesson 55)
- **Pareto** ($S(x) = (\frac{\theta}{x+\theta})^\alpha$): $x_p = \theta\left[(1-p)^{-1/\alpha} - 1\right]$

**The inverse CDF (simulation) theorem.** If $U \sim \text{Uniform}(0,1)$, then

$$X = F^{-1}(U) \text{ has CDF } F.$$

*Proof (one line):* $P(F^{-1}(U) \le x) = P(U \le F(x)) = F(x)$. ∎

So: generate a uniform random number, push it through the inverse CDF, and you've sampled from *any* target distribution. Discrete version: partition $[0,1]$ by the CDF's steps and look up which interval $u$ lands in.

### 3. Worked Examples

**Example 1 — Exponential percentiles.**
Severity exponential, mean \$1,000: median $= 1000\ln 2 = 693.15$; 90th percentile $= 1000\ln 10 = \mathbf{2302.59}$; 99th $= 1000\ln 100 = 4605.17$. Note the spacing: each extra "9" of confidence costs another $\theta\ln 10 \approx 2.3\theta$ — the exponential tail's signature.

**Example 2 — Simulating a claim.**
With $u = 0.35$ drawn from $U(0,1)$, simulate from the same exponential:

$$x = -1000\ln(1 - 0.35) = -1000\ln 0.65 = \mathbf{430.78}$$

(Equally valid: $-1000 \ln u$, since $1-U$ is also uniform — a common shortcut in practice.)

**Example 3 — Discrete simulation.**
Claim count PMF: $p(0) = 0.5$, $p(1) = 0.3$, $p(2) = 0.2$; CDF steps: 0.5, 0.8, 1.0. Draw $u = 0.73$: since $0.5 < 0.73 \le 0.8$, output $\mathbf{N = 1}$. Draw $u = 0.94$: output $N = 2$. The unit interval is carved into slabs of width $p(x)$ — nothing more.

### 4. Practice Problems

**Problem 1.** Losses uniform on $[500, 2500]$: find the median and 95th percentile.

**Problem 2.** Pareto with $\alpha = 2$, $\theta = 1000$: find the median (solve $(1000/(x+1000))^2 = 0.5$).

**Problem 3.** Simulate two exponential (mean 500) severities from $u_1 = 0.20$, $u_2 = 0.85$ using $x = -\theta\ln(1-u)$.

**Problem 4.** Lognormal severity, $\mu = 7$, $\sigma = 0.5$ (Lesson 55): find the 75th percentile ($z_{0.75} = 0.674$).

**Problem 5.** Using the CDF-step method with PMF $p(1) = 0.6$, $p(2) = 0.25$, $p(3) = 0.15$: what outputs do $u = 0.55,\ 0.61,\ 0.86$ produce? What *fraction* of uniform draws produce each value in the long run — and why is that the point?

---

### Solutions

**Problem 1.** Median $= 500 + 0.5(2000) = \mathbf{1500}$; $x_{0.95} = 500 + 0.95(2000) = \mathbf{2400}$.

**Problem 2.** $\frac{1000}{x+1000} = \sqrt{0.5} = 0.707107 \Rightarrow x + 1000 = 1414.21 \Rightarrow x_{0.5} = \mathbf{414.21}$. (Check with the formula: $1000(2^{1/2} - 1) = 414.21$ ✓.)

**Problem 3.** $x_1 = -500\ln 0.80 = \mathbf{111.57}$; $x_2 = -500\ln 0.15 = \mathbf{948.56}$.

**Problem 4.** $x_{0.75} = e^{7 + 0.674 \times 0.5} = e^{7.337} \approx \mathbf{1535.85}$.

**Problem 5.** CDF steps: 0.60, 0.85, 1.00. Outputs: $u=0.55 \to \mathbf{1}$; $u = 0.61 \to \mathbf{2}$; $u = 0.86 \to \mathbf{3}$. Long-run fractions: 60%, 25%, 15% — exactly the target PMF, which is precisely why the method works.

### 5. Key Takeaway

Percentiles solve $F(x_p) = p$ — memorize the exponential's $-\theta\ln(1-p)$ and the normal's $\mu + z_p\sigma$ — and the same inversion turns uniform random numbers into samples from any distribution: $X = F^{-1}(U)$.

---

## Lesson 74 — [Exam 2 · Financial Math] Bonds: Pricing and Basic Terminology

**Date:** 2026-08-05

### 1. Concept Introduction

A **bond** is a loan securitized: the issuer promises periodic **coupons** plus a lump-sum **redemption value** at maturity. Insurers are enormous bondholders — bonds are how reserves get invested — so bond mathematics is both exam material and daily professional reality. The pricing principle is Lesson 35 verbatim: price = present value of all promised cash flows at the buyer's yield.

### 2. Mathematical Foundation

**Vocabulary.** Face (par) value $F$; coupon rate $r$ per period (coupon payment $= Fr$); redemption value $C$ (usually $= F$; assume so unless told otherwise); yield $j$ per period; $n$ periods. Semiannual everything is the U.S. convention: a "6% bond yielding 5%" typically means $r = 3\%$ and $j = 2.5\%$ per half-year.

**The price formula** (an annuity plus a lump sum):

$$P = Fr\,a_{\overline{n}|j} + C\,v_j^{\,n}$$

**The premium/discount trichotomy (know it cold):**

$$P - C = (Fr - Cj)\,a_{\overline{n}|j}$$

- $r > j$ (coupons beat the yield): $P > C$ — bond sells at a **premium**
- $r = j$: $P = C$ — **par**
- $r < j$: $P < C$ — **discount**

*Price and yield move inversely* — the seesaw underneath all of fixed income.

**Alternative form (Makeham-flavored):** $P = C + (Fr - Cj)a_{\overline{n}|j}$ — same content, often faster.

**Zero-coupon bond:** no coupons at all: $P = Cv^n$ — pure discounting.

### 3. Worked Examples

**Example 1 — Premium bond.**
\$1,000 par, 6% annual coupon rate paid semiannually (\$30 per half-year), 10 years ($n = 20$), yield 5% convertible semiannually ($j = 2.5\%$).

$$a_{\overline{20}|2.5\%} = \frac{1 - 1.025^{-20}}{0.025} = 15.589162 \qquad v^{20} = 0.610271$$
$$P = 30(15.589162) + 1000(0.610271) = 467.67 + 610.27 = \mathbf{\$1{,}077.94}$$

Premium of \$77.94, as predicted by $r = 3\% > j = 2.5\%$. Check via the shortcut: $(30 - 25) \times 15.589162 = 77.95$ ✓.

**Example 2 — Same bond, higher yield.**
Yield 7% convertible semiannually ($j = 3.5\%$):

$$a_{\overline{20}|3.5\%} = 14.212403 \qquad v^{20} = 0.502566$$
$$P = 30(14.212403) + 1000(0.502566) = 426.37 + 502.57 = \mathbf{\$928.94}$$

Now a discount bond ($r = 3\% < j = 3.5\%$). Yield rose 2 points, price fell 14% — the seesaw quantified.

**Example 3 — Zero-coupon.**
\$1,000 payable in 15 years, priced to yield 6% annual effective:

$$P = 1000(1.06)^{-15} = 1000 \times 0.417265 = \mathbf{\$417.27}$$

### 4. Practice Problems

**Problem 1.** \$5,000 par, 4% annual coupons (\$200/year), 8 years, priced to yield 5% annual. Find the price; premium or discount?

**Problem 2.** Verify Problem 1 with the shortcut $P = C + (Fr - Cj)a_{\overline{n}|}$.

**Problem 3.** \$1,000 par, 8% semiannual-pay bond ($40 per half), 5 years ($n=10$), yield 8% convertible semiannually. Price without computing (then confirm).

**Problem 4.** What yield (convertible semiannually) prices Example 1's bond at exactly \$1,000? Answer conceptually, then state the yield.

**Problem 5.** A 20-year zero-coupon bond sells for \$456.39 per \$1,000. Find the annual effective yield.

---

### Solutions

**Problem 1.** $a_{\overline{8}|5\%} = 6.463213$, $v^8 = 0.676839$: $P = 200(6.463213) + 5000(0.676839) = 1292.64 + 3384.20 = \mathbf{\$4{,}676.84}$ — a **discount** bond ($r = 4\% < j = 5\%$).

**Problem 2.** $P = 5000 + (200 - 250)(6.463213) = 5000 - 323.16 = \mathbf{4{,}676.84}$ ✓.

**Problem 3.** $r = j = 4\%$ per period → **par: \$1,000**. Confirm: $40(8.110896) + 1000(0.675564) = 324.44 + 675.56 = 1000.00$ ✓.

**Problem 4.** Par requires $j = r = 3\%$ per half-year, i.e. a **6% yield convertible semiannually** — a bond prices at par exactly when the market demands what the coupons deliver.

**Problem 5.** $(1000/456.39)^{1/20} - 1 = 2.191108^{0.05} - 1 = \mathbf{4.00\%}$.

### 5. Key Takeaway

Price = coupons' annuity + redemption's PV: $P = Fr\,a_{\overline{n}|j} + Cv^n$, with premium/par/discount decided by $r$ vs $j$ (shortcut $P - C = (Fr - Cj)a_{\overline{n}|j}$) — and price always moves opposite to yield.

---

## Lesson 75 — [MAS-I · Statistics] Introduction to Loss/Severity Models

**Date:** 2026-08-05

### 1. Concept Introduction

Which distribution should model *how big* a claim is? You now own a shelf of candidates — exponential, gamma, lognormal (Exam 1 lessons) — and today adds the casualty actuary's heavy-tail specialist: the **Pareto**. The organizing question of severity modeling is **tail weight**: how fast does $P(X > x)$ decay? Get the tail wrong and you'll price the routine claims correctly while being blindsided by the catastrophes.

### 2. Mathematical Foundation

**The candidates and their tails** (light → heavy):

| Model | Survival $S(x)$ | Tail behavior |
|---|---|---|
| Exponential($\theta$) | $e^{-x/\theta}$ | light (exponential decay) |
| Gamma($\alpha,\theta$) | (no closed form) | exponential-ish |
| Lognormal($\mu,\sigma$) | $1 - \Phi(\frac{\ln x - \mu}{\sigma})$ | moderately heavy |
| Pareto($\alpha, \theta$) | $\left(\dfrac{\theta}{x+\theta}\right)^{\alpha}$ | heavy (power-law decay) |

**Pareto essentials** (two-parameter / "Lomax" form used in actuarial work):

$$S(x) = \left(\frac{\theta}{x+\theta}\right)^\alpha, \qquad E[X] = \frac{\theta}{\alpha - 1}\ (\alpha > 1), \qquad E[X^2] = \frac{2\theta^2}{(\alpha-1)(\alpha-2)}\ (\alpha>2)$$

Moments *fail to exist* for small $\alpha$: infinite variance when $\alpha \le 2$, infinite mean when $\alpha \le 1$ — Lesson 10's divergent integrals, now underwriting reality (unlimited-liability lines behave this way).

**The diagnostic that separates them — mean excess (mean residual life):** $e(d) = E[X - d \mid X > d]$:

- Exponential: $e(d) = \theta$ — **constant** (memorylessness, Lesson 46)
- Gamma ($\alpha>1$): decreasing; Lognormal: increasing (slowly)
- Pareto: $e(d) = \frac{d + \theta}{\alpha - 1}$ — **increasing linearly**: the deeper into the tail, the *worse* the overshoot

Plotting sample mean-excess against $d$ is a standard model-selection graphic: flat → exponential; upward-sloping line → Pareto territory.

### 3. Worked Examples

**Example 1 — Pareto basics.**
Severity Pareto with $\alpha = 3$, $\theta = 2000$: $E[X] = \frac{2000}{2} = \mathbf{1000}$.

$$P(X > 1000) = \left(\frac{2000}{3000}\right)^3 = \mathbf{0.2963}$$

**Example 2 — Same mean, different planets.**
Compare with exponential mean 1000 at increasing thresholds:

| $x$ | Exponential $e^{-x/1000}$ | Pareto $(\frac{2000}{x+2000})^3$ |
|---|---|---|
| 1,000 | 0.3679 | 0.2963 |
| 5,000 | 0.0067 | 0.0233 |
| 10,000 | 0.0000454 | 0.00463 |

At \$10,000 the Pareto tail is **100× heavier** — identical means, utterly different reinsurance needs. This single table is the reason severity model choice matters.

**Example 3 — Mean excess in action.**
Same Pareto, deductible $d = 2000$: $e(2000) = \frac{2000 + 2000}{2} = \mathbf{2000}$ — double the unconditional mean. An insurer writing the *excess layer* above 2000 faces average overshoots of 2000, versus a constant 1000 under the exponential model. Heavy tails make excess layers disproportionately dangerous.

### 4. Practice Problems

**Problem 1.** Pareto $\alpha = 2$, $\theta = 500$: find $E[X]$ and $P(X > 2000)$.

**Problem 2.** For Problem 1's Pareto, what is Var$(X)$? Interpret.

**Problem 3.** A Pareto severity has mean 1,500 with $\alpha = 4$. Find $\theta$, then $P(X > 3000)$.

**Problem 4.** Sample mean-excess values at deductibles 500 / 1000 / 2000 come out ≈ 800 / 805 / 795. Which model does this favor, and what parameter estimate does it suggest?

**Problem 5.** Rank for suitability as a *catastrophe* severity model and justify in one sentence each: exponential, lognormal, Pareto.

---

### Solutions

**Problem 1.** $E[X] = \frac{500}{1} = \mathbf{500}$. $P(X>2000) = \left(\frac{500}{2500}\right)^2 = \mathbf{0.04}$.

**Problem 2.** $\alpha = 2$: $E[X^2] = \frac{2\theta^2}{(\alpha-1)(\alpha-2)}$ requires $\alpha > 2$ — **infinite variance**. Sample variances from such a process never stabilize; capital models based on a few years of data will badly understate risk.

**Problem 3.** $\frac{\theta}{3} = 1500 \Rightarrow \theta = \mathbf{4500}$. $P(X>3000) = \left(\frac{4500}{7500}\right)^4 = 0.6^4 = \mathbf{0.1296}$.

**Problem 4.** Flat mean-excess ≈ 800 → **exponential** with $\hat\theta \approx \mathbf{800}$ (Lesson 46: constant mean residual life characterizes it).

**Problem 5.** Pareto first (power-law tails match observed cat losses); lognormal second (heavy-ish, often adequate for large-but-not-extreme lines); exponential last (its light tail makes billion-dollar events essentially impossible — dangerously optimistic).

### 5. Key Takeaway

Severity modeling is tail selection: Pareto's $S(x) = (\frac{\theta}{x+\theta})^\alpha$ decays by power law (mean $\frac{\theta}{\alpha-1}$, moments failing for small $\alpha$), and the mean-excess function — flat for exponential, linearly rising for Pareto — is the field guide for telling tails apart.

---

## Lesson 76 — [Exam 1 · Probability] Functions of a Single Random Variable

**Date:** 2026-08-05

### 1. Concept Introduction

Given the distribution of $X$, what is the distribution of $Y = g(X)$? Inflation multiplies losses ($Y = 1.1X$), policy terms transform them ($Y = \min(X, u)$), models re-express them ($Y = \ln X$). You've been dodging this with LOTUS-style expectations; today you get the *full distribution* of $Y$ — the **CDF method** (always works) and its streamlined corollary for monotone transformations. This is also where the lognormal's definition (Lesson 55) and the inverse-CDF theorem (Lesson 73) reveal themselves as one idea.

### 2. Mathematical Foundation

**The CDF method (universal):**

$$F_Y(y) = P(g(X) \le y) = P(X \in \{x : g(x) \le y\})$$

Translate the event about $Y$ into an event about $X$, evaluate with $F_X$, then differentiate if the density is wanted.

**Monotone shortcut.** If $g$ is strictly monotone with inverse $g^{-1}$:

$$f_Y(y) = f_X\!\left(g^{-1}(y)\right)\,\left|\frac{d}{dy}g^{-1}(y)\right|$$

*(The $|\cdot|$ term — the Jacobian — rescales lengths: probability mass is conserved, densities stretch or compress.)*

**Linear case (memorize):** $Y = aX + b$:

$$f_Y(y) = \frac{1}{|a|}\,f_X\!\left(\frac{y - b}{a}\right)$$

**Non-monotone caution:** e.g. $Y = X^2$ with $X$ ranging over negatives and positives — the event $\{X^2 \le y\}$ is $\{-\sqrt y \le X \le \sqrt y\}$, two branches; use the CDF method and keep both.

### 3. Worked Examples

**Example 1 — Square of a uniform (CDF method).**
$X \sim U(0,1)$, $Y = X^2$. For $0 < y < 1$:

$$F_Y(y) = P(X^2 \le y) = P(X \le \sqrt{y}) = \sqrt{y} \qquad f_Y(y) = \frac{1}{2\sqrt{y}}$$

The density blows up near 0 (squaring crushes small values together) yet integrates to 1 — an improper-integral moment (Lesson 10).

**Example 2 — Inflation on an exponential.**
$X \sim$ Exp(mean 1000); next year's claim $Y = 1.1X$:

$$F_Y(y) = P(X \le y/1.1) = 1 - e^{-y/1100}$$

— exponential with mean **1100**. Scaling an exponential rescales its mean; the family is closed under positive scaling (as are gamma, lognormal, Pareto — "scale families").

**Example 3 — Log of a lognormal.**
$X$ lognormal($\mu, \sigma^2$), $Y = \ln X$: by construction $Y \sim N(\mu, \sigma^2)$ — Lesson 55's "take logs first" is exactly the monotone-transformation principle run in reverse.

**Example 4 — Linear on a uniform.**
$X \sim U(0,2)$, $Y = 3X + 1$: range $(1, 7)$, and $f_Y(y) = \frac13 \times \frac12 = \frac16$ — **Uniform(1,7)**. Linear maps of uniforms stay uniform.

### 4. Practice Problems

**Problem 1.** $X \sim U(0,1)$: find the density of $Y = -\ln(1 - X)$ and name the distribution (Lesson 73 will feel familiar).

**Problem 2.** $X \sim$ Exp(rate 1): find the CDF and density of $Y = \sqrt{X}$.

**Problem 3.** $X \sim U(-1, 1)$: find $F_Y$ and $f_Y$ for $Y = X^2$ (careful: two branches).

**Problem 4.** Losses $X \sim$ Exp(mean 800) are subject to 25% coinsurance: the insurer pays $Y = 0.75X$. Give the distribution of $Y$ and its mean.

**Problem 5.** $X$ has density $f_X(x) = 2x$ on $(0,1)$. Find the density of $Y = 1/X$ (note the range of $Y$).

---

### Solutions

**Problem 1.** $F_Y(y) = P(-\ln(1-X) \le y) = P(X \le 1 - e^{-y}) = 1 - e^{-y}$: **Exponential(rate 1)** — the inverse-CDF simulation theorem, rederived as a transformation.

**Problem 2.** $F_Y(y) = P(X \le y^2) = 1 - e^{-y^2}$; $f_Y(y) = \mathbf{2y\,e^{-y^2}}$, $y > 0$ (a Rayleigh/Weibull density).

**Problem 3.** For $0 < y < 1$: $F_Y(y) = P(-\sqrt y \le X \le \sqrt y) = \frac{2\sqrt y}{2} = \sqrt y$; $f_Y(y) = \frac{1}{2\sqrt y}$ — identical to Example 1, though $X$'s range differed: both branches contributed.

**Problem 4.** Scale family: $Y \sim$ **Exp(mean 600)**; $E[Y] = \mathbf{600}$.

**Problem 5.** $Y \in (1, \infty)$; $g^{-1}(y) = 1/y$, $|dg^{-1}/dy| = 1/y^2$: $f_Y(y) = 2\cdot\frac{1}{y}\cdot\frac{1}{y^2} = \mathbf{2/y^3}$ — precisely Lesson 10, Problem 5's heavy-tailed density (finite mean, infinite variance), now revealed as the reciprocal of a simple polynomial density.

### 5. Key Takeaway

Push events, not densities: $F_Y(y) = P(g(X) \le y)$ always works; for monotone $g$ use $f_Y = f_X(g^{-1})\,|dg^{-1}/dy|$, and remember the linear special case $\frac{1}{|a|}f_X(\frac{y-b}{a})$ — with two-branch care whenever $g$ folds the axis.

---

## Lesson 77 — [Exam 2 · Financial Math] Bond Amortization of Premium and Discount

**Date:** 2026-08-05

### 1. Concept Introduction

Buy Lesson 74's bond at \$1,077.94 and hold it to maturity: you'll be repaid only \$1,000. Where did the \$77.94 go? It drains away — deliberately, predictably — through the **amortization of premium**: each coupon slightly overpays the yield you're truly earning, and the excess is accounted as a return *of* principal, stepping the **book value** down to the redemption amount. Discount bonds mirror this with a write-*up*. This is the loan amortization schedule of Lesson 68 wearing a bond costume — and it matters practically because insurers carry bonds on their books at amortized values.

### 2. Mathematical Foundation

**Book value after $k$ coupons** (prospective — same instinct as Lesson 65):

$$B_k = Fr\,a_{\overline{n-k}|j} + C\,v^{\,n-k}$$

**The recursion (one period of honest accounting):**

$$\text{Interest earned}_k = j\,B_{k-1} \qquad \text{Premium amortized}_k = Fr - j\,B_{k-1} \qquad B_k = B_{k-1}(1+j) - Fr$$

- Premium bond ($Fr > jB$): the write-down $Fr - jB_{k-1} > 0$ shrinks $B_k$ toward $C$.
- Discount bond ($Fr < jB$): the quantity is negative — a **write-up** (accretion) toward $C$.
- Amortization amounts grow geometrically by $(1+j)$ per period (Lesson 68's pattern, verbatim).

**Closed form for the $k$-th write-down:**

$$\text{Amort}_k = (Fr - Cj)\,v^{\,n-k+1}$$

**Endpoint check:** $B_0 = P$, $B_n = C$; total premium amortized $= P - C = (Fr - Cj)a_{\overline{n}|j}$ (Lesson 74's shortcut, reinterpreted).

### 3. Worked Examples

**Example 1 — First two rows of the premium bond.**
Lesson 74, Example 1: $P = B_0 = 1077.94$, $Fr = 30$, $j = 2.5\%$.

Period 1: interest earned $= 0.025 \times 1077.94 = 26.95$; amortization $= 30 - 26.95 = 3.05$; $B_1 = 1077.94 - 3.05 = \mathbf{1074.89}$.
Period 2: interest $= 0.025 \times 1074.89 = 26.87$; amortization $= 3.13$; $B_2 = \mathbf{1071.76}$.

(Geometric check: $3.05 \times 1.025 = 3.13$ ✓.) Thirty periods of this walk $B$ down to exactly \$1,000.

**Example 2 — Jumping to a row.**
The write-down in the 10th period, by closed form:

$$\text{Amort}_{10} = (30 - 25)\,v^{\,20-10+1} = 5 \times 1.025^{-11} = 5 \times 0.762145 = \mathbf{3.81}$$

**Example 3 — A discount bond writes up.**
Lesson 74, Example 2: $B_0 = 928.94$ at $j = 3.5\%$. Interest earned $= 0.035 \times 928.94 = 32.51$; coupon only 30; accretion $= 2.51$; $B_1 = 928.94 + 2.51 = \mathbf{931.45}$ — book value climbs toward 1000, and the investor's true income (32.51) *exceeds* the cash coupon.

### 4. Practice Problems

**Problem 1.** For Example 1's bond, compute $B_1$ prospectively ($30\,a_{\overline{19}|2.5\%} + 1000v^{19}$) and confirm.

**Problem 2.** Build periods 1–3 of the amortization table for a \$1,000 par, 3-year annual 7%-coupon bond priced to yield 5% ($P = ?$ first).

**Problem 3.** For Problem 2's bond, verify the total premium amortized equals $P - 1000$.

**Problem 4.** For Example 3's discount bond, find the accretion in period 2 and $B_2$.

**Problem 5.** An insurer reports bond income of $jB_{k-1}$ rather than the cash coupon $Fr$. In one sentence: why is that the economically faithful number?

---

### Solutions

**Problem 1.** $a_{\overline{19}|2.5\%} = 14.978891$, $v^{19} = 0.625528$: $B_1 = 30(14.978891) + 1000(0.625528) = 449.37 + 625.53 = \mathbf{1074.90}$ ✓ (penny).

**Problem 2.** $P = 70\,a_{\overline{3}|5\%} + 1000v^3 = 70(2.723248) + 863.838 = 190.63 + 863.84 = \mathbf{1054.47}$.
Row 1: interest $52.72$, amort $17.28$, $B_1 = 1037.19$.
Row 2: interest $51.86$, amort $18.14$, $B_2 = 1019.05$.
Row 3: interest $50.95$, amort $19.05$, $B_3 = \mathbf{1000.00}$ ✓.

**Problem 3.** $17.28 + 18.14 + 19.05 = 54.47 = 1054.47 - 1000$ ✓ (and $= (70-50)a_{\overline{3}|} = 20 \times 2.723248 = 54.46$, penny).

**Problem 4.** Interest $= 0.035 \times 931.45 = 32.60$; accretion $= 2.60$; $B_2 = \mathbf{934.05}$.

**Problem 5.** $jB_{k-1}$ is the yield actually being earned on capital actually invested; the coupon overstates income for premium bonds (part is principal coming back) and understates it for discount bonds (part of income accrues as write-up).

### 5. Key Takeaway

Book value rolls as $B_k = B_{k-1}(1+j) - Fr$: premium bonds amortize down and discount bonds accrete up to $C$, with per-period adjustments $(Fr - Cj)v^{n-k+1}$ growing geometrically — Lesson 68's schedule, reborn in bond accounting.

---

## Lesson 78 — [MAS-I · Statistics] Introduction to Frequency Models

**Date:** 2026-08-05

### 1. Concept Introduction

Severity asked "how big?"; **frequency** asks "how many?" The three workhorse claim-count models — **binomial, Poisson, negative binomial** — are all old friends from Exam 1 lessons. What's new is the *statistical* question: given real claim-count data, which one fits? The answer usually hinges on a single elegant diagnostic — the **variance-to-mean ratio** — and on understanding *why* real portfolios so often show more spread than Poisson allows.

### 2. Mathematical Foundation

**The trichotomy:**

| Model | Mean | Variance | Var/Mean |
|---|---|---|---|
| Binomial($m, q$) | $mq$ | $mq(1-q)$ | $< 1$ (**under**dispersed) |
| Poisson($\lambda$) | $\lambda$ | $\lambda$ | $= 1$ (equidispersed) |
| Negative binomial | $r\beta$ | $r\beta(1+\beta)$ | $> 1$ (**over**dispersed) |

*(NB in its count parameterization: $r > 0$, $\beta > 0$ — the "number of failures" cousin of Lesson 31, extended to non-integer $r$.)*

**The diagnostic:** compute $\bar x$ and $s^2$ from claim counts; the ratio $s^2/\bar x$ points at the family. Then estimate by moments:

- NB: $1 + \beta = s^2/\bar x$ and $r = \bar x/\beta$
- Binomial: $1 - q = s^2/\bar x$ and $m = \bar x / q$

**Why overdispersion is the norm:** portfolios are *heterogeneous* — different insureds have different true $\lambda$'s. A Poisson count with a **gamma-distributed** $\lambda$ across policyholders is *exactly* negative binomial (stated now, derived in Tier 3). Between-insured variation inflates total variance beyond the Poisson's within-insured floor. Underdispersion is rarer (near-capped counts, e.g. at-most-one-claim-per-policy structures → binomial).

**Zero inflation:** more zeros than even the NB predicts (Lesson 72, Problem 3's symptom) suggests a zero-inflated model — a point mass of "never-claimers" mixed with a count distribution (Lesson 70's mixing idea applied to frequency).

### 3. Worked Examples

**Example 1 — Diagnose and fit.**
Claim counts across a book: $\bar x = 0.8$, $s^2 = 1.2$. Ratio $= 1.5 > 1$: **overdispersed → negative binomial.** Moments:

$$1 + \beta = 1.5 \Rightarrow \beta = 0.5 \qquad r = \frac{0.8}{0.5} = 1.6$$

**Example 2 — When Poisson is fine.**
Another book: $\bar x = 0.31$, $s^2 = 0.32$. Ratio $\approx 1.03$: Poisson($\hat\lambda = 0.31$) is entirely adequate — don't buy a second parameter you don't need (parsimony; formalized by AIC/BIC in Tier 3).

**Example 3 — The capital consequence.**
Two models of the same book ($n = 10{,}000$ policies, mean 0.8 claims each): Poisson total variance $= 8{,}000$; NB (Example 1) total variance $= 12{,}000$. Aggregate SDs: 89.4 vs 109.5 claims. At a 99.5% solvency standard ($z = 2.576$), the NB view demands $2.576 \times (109.5 - 89.4) \approx 52$ more claims' worth of cushion — model choice is capital.

### 4. Practice Problems

**Problem 1.** Data: $\bar x = 1.4$, $s^2 = 2.1$. Choose a family and estimate its parameters by moments.

**Problem 2.** Data: $\bar x = 0.24$, $s^2 = 0.18$. Choose and fit.

**Problem 3.** For a NB with $r = 2$, $\beta = 0.3$: compute the mean, variance, and variance-to-mean ratio.

**Problem 4.** A colleague fits Poisson to data with $s^2/\bar x = 1.6$ and proceeds to set capital. In one or two sentences: what goes wrong, and in which direction?

**Problem 5.** Explain the gamma-mixing story for overdispersion in your own words (two sentences max).

---

### Solutions

**Problem 1.** Ratio 1.5 → **NB**: $\beta = 0.5$, $r = 1.4/0.5 = \mathbf{2.8}$.

**Problem 2.** Ratio 0.75 → **binomial**: $1 - q = 0.75 \Rightarrow q = 0.25$; $m = 0.24/0.25 = 0.96 \approx \mathbf{1}$ — effectively a Bernoulli (at-most-one-claim) structure.

**Problem 3.** Mean $= 0.6$; variance $= 0.6(1.3) = \mathbf{0.78}$; ratio $= \mathbf{1.3}$.

**Problem 4.** The Poisson understates the count variance by 60%, so aggregate-loss percentiles and capital are set too low — solvency risk is underestimated precisely in the tail that matters.

**Problem 5.** Each insured has their own Poisson rate, but rates vary across the portfolio (say gamma-distributed); observed counts mix within-insured Poisson noise with between-insured rate differences, and that mixture is exactly the negative binomial's extra variance.

### 5. Key Takeaway

Frequency model selection in one ratio: $s^2/\bar x < 1$ binomial, $\approx 1$ Poisson, $> 1$ negative binomial (fit $1+\beta = s^2/\bar x$, $r = \bar x/\beta$) — and remember overdispersion is heterogeneity: a gamma-mixed Poisson *is* the NB.

---

## Lesson 79 — [Exam 1 · Probability] Review: Discrete Distributions Problem Set

**Date:** 2026-08-05

### 1. The Discrete Toolkit (Lessons 25–40, at a glance)

| Distribution | Story | $P(X=k)$ | Mean | Variance |
|---|---|---|---|---|
| Binomial($n,p$) | successes in $n$ trials | $\binom nk p^kq^{n-k}$ | $np$ | $npq$ |
| Geometric($p$) | trials to 1st success | $q^{k-1}p$ | $1/p$ | $q/p^2$ |
| Neg. binomial($r,p$) | trials to $r$-th success | $\binom{k-1}{r-1}p^rq^{k-r}$ | $r/p$ | $rq/p^2$ |
| Hypergeometric | sampling w/o replacement | $\frac{\binom Kk\binom{N-K}{n-k}}{\binom Nn}$ | $n\frac KN$ | $npq\frac{N-n}{N-1}$ |
| Poisson($\lambda$) | counts at constant rate | $\frac{e^{-\lambda}\lambda^k}{k!}$ | $\lambda$ | $\lambda$ |

**Selection drill:** fixed trials, count successes → binomial. Waiting for success(es) → geometric/NB. Finite pool, no replacement → hypergeometric. Events in time/space → Poisson. Then: is the question a PMF value, a tail (complement?), a conditional (memoryless?), or a moment?

Work all six problems before reading solutions. Target: ~6 minutes each.

### 2. Problem Set

**Problem 1.** A portfolio holds 20 independent policies, each with a 5% annual claim probability. Find the probability of (a) no claims, (b) at least two claims.

**Problem 2.** An underwriter reviews applications until finding one that fails the screen; each fails independently with probability 0.3. Find the probability the first failure occurs on the 3rd review, and the expected number of reviews.

**Problem 3.** Claims adjusters are dispatched until the 2nd fraudulent claim is confirmed; each claim is fraudulent with probability 0.3. Find the probability exactly 5 claims are examined.

**Problem 4.** A file room holds 15 files, 6 of which are flagged. Four files are pulled at random (no replacement). Find the probability exactly 2 are flagged, and the expected number of flagged files pulled.

**Problem 5.** Claims arrive Poisson at 2.5 per month. Find (a) $P(\text{exactly 3 next month})$, (b) $P(\text{at least one})$, (c) the SD of the monthly count.

**Problem 6 (multi-concept).** Claims arrive Poisson at 4 per year; 25% are "large" independently of everything else. (a) Name the distribution of large-claim counts and give its mean. (b) Find $P(\text{no large claims this year})$. (c) Given the year had exactly 2 claims in total, find the probability both are large (binomial thinning of a *fixed* count).

---

### Solutions

**Problem 1.** Binomial(20, 0.05). (a) $0.95^{20} = \mathbf{0.3585}$. (b) $P(1) = 20(0.05)(0.95^{19}) = 0.3774$; $P(X\ge2) = 1 - 0.3585 - 0.3774 = \mathbf{0.2642}$.

**Problem 2.** Geometric(0.3): $P(X=3) = 0.7^2(0.3) = \mathbf{0.147}$; $E[X] = 1/0.3 = \mathbf{3.33}$.

**Problem 3.** NB($r=2, p=0.3$): $P(X=5) = \binom{4}{1}(0.3)^2(0.7)^3 = 4(0.09)(0.343) = \mathbf{0.1235}$.

**Problem 4.** Hypergeometric($N=15, K=6, n=4$): $P(2) = \frac{\binom62\binom92}{\binom{15}4} = \frac{15 \times 36}{1365} = \mathbf{0.3956}$. $E[X] = 4 \times \frac{6}{15} = \mathbf{1.6}$.

**Problem 5.** (a) $\frac{e^{-2.5}(2.5)^3}{6} = \mathbf{0.2138}$. (b) $1 - e^{-2.5} = \mathbf{0.9179}$. (c) $\sqrt{2.5} = \mathbf{1.581}$.

**Problem 6.** (a) Thinning (Lesson 40): **Poisson(1)**; mean 1. (b) $e^{-1} = \mathbf{0.3679}$. (c) Given $N=2$ total, each is independently large with $p = 0.25$: $P = 0.25^2 = \mathbf{0.0625}$ — conditioned on the total, the split is binomial, not Poisson.

### 3. Key Takeaway

Identify the story before the formula — trials vs. waits vs. finite pools vs. rates — then let complements, memorylessness, and thinning shorten the computation; the five-row table above is your entire discrete arsenal.

---

## Lesson 80 — [Exam 2 · Financial Math] Review: Annuities Problem Set

**Date:** 2026-08-05

### 1. The Annuity Toolkit (Lessons 38–59, at a glance)

$$a_{\overline{n}|} = \frac{1-v^n}{i} \quad \ddot a = (1+i)a \quad s_{\overline{n}|} = \frac{(1+i)^n-1}{i} \quad {}_{m|}a_{\overline{n}|} = v^m a_{\overline{n}|} \quad a_{\overline{\infty}|} = \frac1i$$

$$(Ia)_{\overline{n}|} = \frac{\ddot a_{\overline{n}|} - nv^n}{i} \quad (Da)_{\overline{n}|} = \frac{n - a_{\overline{n}|}}{i} \quad PV_{\text{geo}} = P\,\frac{1 - (\frac{1+g}{1+i})^n}{i-g}$$

**Selection drill:** end vs. beginning of period? deferred? payment frequency vs. rate basis? level, arithmetic, or geometric? finite or perpetual? Convert the rate to the payment period *first*, then pick the formula. Target: ~6 minutes per problem.

### 2. Problem Set

**Problem 1.** Find the present value of \$800 at the end of each year for 12 years at 6%, and the value if payments are at the *beginning* of each year instead.

**Problem 2.** What level deposit at the end of each year for 10 years accumulates to \$50,000 at 6%?

**Problem 3.** A settlement pays \$1,000 per year for 10 years, first payment at the end of year 6, at 5%. Find the PV.

**Problem 4.** Price a stream paying $100, 200, 300, 400, 500, 600$ at the ends of years 1–6, at 5%.

**Problem 5.** A perpetuity pays \$500 in one year, with payments growing 1% annually thereafter; $i = 5\%$. Find the PV — then the PV if payments are level at \$500 forever.

**Problem 6.** A borrower pays \$300 at the end of each month for 4 years at $i^{(12)} = 6\%$. Find the loan amount (PV), and the balance remaining just after the 24th payment.

---

### Solutions

**Problem 1.** $a_{\overline{12}|6\%} = \frac{1 - 1.06^{-12}}{0.06} = 8.383844$: $PV = \mathbf{\$6{,}707.08}$. Due: $\times 1.06 = \mathbf{\$7{,}109.50}$.

**Problem 2.** $s_{\overline{10}|6\%} = 13.180795$: deposit $= 50000/13.180795 = \mathbf{\$3{,}793.40}$.

**Problem 3.** First payment at $t=6$ → defer 5: $PV = 1000 \times 1.05^{-5} \times a_{\overline{10}|5\%} = 1000 \times 0.783526 \times 7.721735 = \mathbf{\$6{,}050.18}$.

**Problem 4.** $100 \times (Ia)_{\overline{6}|5\%}$: $\ddot a_{\overline{6}|} = 1.05 \times 5.075692 = 5.329477$; $v^6 = 0.746215$; $(Ia) = \frac{5.329477 - 6(0.746215)}{0.05} = \frac{0.852184}{0.05} = 17.043687$. $PV = \mathbf{\$1{,}704.37}$.

**Problem 5.** Growing: $\frac{500}{0.05 - 0.01} = \mathbf{\$12{,}500}$. Level: $\frac{500}{0.05} = \mathbf{\$10{,}000}$ — a single point of growth adds 25% of value at these rates.

**Problem 6.** $j = 0.5\%$, $n = 48$: $a_{\overline{48}|} = \frac{1 - 1.005^{-48}}{0.005} = 42.580318$: $PV = \mathbf{\$12{,}774.10}$. Balance after 24 payments (prospective, Lesson 65): $300 \times a_{\overline{24}|0.005} = 300 \times 22.562866 = \mathbf{\$6{,}768.86}$.

### 3. Key Takeaway

Every annuity problem is four decisions — timing (immediate/due/deferred), frequency (convert the rate first), pattern (level/arithmetic/geometric), horizon (finite/perpetual) — made *before* any formula is touched; the two boxed toolkits above cover all of Exam 2's annuity terrain.

---

## Block Recap — Lessons 71–80

- **Exam 2 (L71, 74, 77, 80):** sinking funds ($Li + L/s_{\overline{n}|j}$, equal to amortization exactly when $j=i$); bond pricing ($P = Fr\,a_{\overline{n}|j} + Cv^n$, premium/par/discount by $r$ vs $j$); premium amortization and discount accretion ($B_k = B_{k-1}(1+j) - Fr$, walking book value to $C$); and the annuity toolkit consolidated in a timed review set.
- **Exam 1 (L73, 76, 79):** percentiles by CDF inversion ($x_p$: memorize the exponential's $-\theta\ln(1-p)$), the inverse-CDF simulation theorem ($F^{-1}(U) \sim F$), full transformation machinery ($F_Y$ via events; Jacobian for monotone $g$), and the discrete-distribution arsenal drilled under review conditions.
- **MAS-I (L72, 75, 78):** chi-square goodness-of-fit ($\sum(O-E)^2/E$, df $= k-1-m$, merge cells to $E\ge5$); severity models ranked by tail weight with the Pareto's power-law survival and the mean-excess diagnostic; and frequency models chosen by the variance-to-mean ratio, with overdispersion explained as gamma-mixed heterogeneity.

**Next block (Lessons 81–90):** the remaining Tier 2 review sets (estimation, continuous distributions, loans & bonds, hypothesis testing) — then Tier 3 opens with joint probability distributions (Exam 1).
