# Lessons 51–60: Tier 2 Rotation — Normal & Lognormal, Varying Annuities, Inference Begins

*Part of the 8-month Actuarial Study Plan — see `Actuarial_Curriculum_Syllabus.md`.*

---

## Lesson 51 — [MAS-I · Statistics] Maximum Likelihood Estimation: Multiple Parameters

**Date:** 2026-08-05

### 1. Concept Introduction

Real models rarely have one dial. A normal has $(\mu, \sigma^2)$; a gamma has $(\alpha, \theta)$. Multi-parameter MLE is the same recipe with partial derivatives: set *every* score to zero simultaneously. Today also brings the most instructive counterexample in estimation — the uniform, where calculus fails entirely and the maximum must be found by *thinking* — plus the definitive comparison of MLE vs. method of moments.

### 2. Mathematical Foundation

**The recipe.** For $\ell(\theta_1, \theta_2) = \sum \ln f(x_i; \theta_1, \theta_2)$: solve

$$\frac{\partial \ell}{\partial \theta_1} = 0 \qquad \text{and} \qquad \frac{\partial \ell}{\partial \theta_2} = 0 \quad \text{jointly.}$$

**Normal($\mu, \sigma^2$)** — the flagship result:

$$\ell = -\frac{n}{2}\ln(2\pi\sigma^2) - \frac{1}{2\sigma^2}\sum(x_i - \mu)^2$$

$\partial\ell/\partial\mu = 0$ gives $\hat\mu = \bar x$; substituting and solving $\partial\ell/\partial\sigma^2 = 0$ gives

$$\hat\mu = \bar{x} \qquad \hat\sigma^2 = \frac{1}{n}\sum (x_i - \bar{x})^2$$

Note: the MLE of $\sigma^2$ uses the **$n$ divisor** — it is the *biased* estimator of Lesson 42. MLE trades a little bias for likelihood optimality; multiply by $\frac{n}{n-1}$ if you want unbiasedness.

**When calculus fails: Uniform$[0, \theta]$.**

$$L(\theta) = \theta^{-n} \cdot \mathbb{1}\{\theta \ge \max x_i\}$$

$L$ is *decreasing* in $\theta$ wherever it's positive — so make $\theta$ as small as legality allows:

$$\hat\theta_{\text{MLE}} = \max_i x_i$$

No derivative was set to zero; the maximum sits on the boundary of the allowed region. Contrast MoM's $\hat\theta = 2\bar x$, which can fall *below* the largest observation (Lesson 39's embarrassment). The MLE never contradicts its own data.

**Why MLE is the default (stated, not proved):** under regularity conditions, MLEs are consistent, asymptotically normal, and asymptotically *efficient* — no regular estimator beats their large-sample variance.

### 3. Worked Examples

**Example 1 — Normal fit.**
Five loss ratios: $\{0.62, 0.75, 0.58, 0.90, 0.65\}$. $\sum x = 3.50 \Rightarrow \hat\mu = 0.70$.
Deviations: $-0.08, 0.05, -0.12, 0.20, -0.05$; squares sum $= 0.0064+0.0025+0.0144+0.04+0.0025 = 0.0658$.

$$\hat\sigma^2_{\text{MLE}} = \frac{0.0658}{5} = \mathbf{0.01316} \qquad (\text{unbiased version: } 0.0658/4 = 0.01645)$$

**Example 2 — Uniform boundary logic.**
Losses $\{1.2,\ 2.8,\ 4.9\}$ under Uniform$[0,\theta]$: $\hat\theta_{\text{MLE}} = \mathbf{4.9}$, versus MoM's $5.93$ (Lesson 39). The MLE hugs the data; it is biased low ($E[\max] = \frac{n}{n+1}\theta$, Lesson 42), and $\frac{n+1}{n}\max = \frac43(4.9) = 6.53$ is the bias-corrected version.

**Example 3 — Gamma, and an honest limitation.**
For Gamma($\alpha, \theta$), $\partial\ell/\partial\theta = 0$ gives $\hat\theta = \bar x/\hat\alpha$, but the $\alpha$ equation involves $\Gamma'(\alpha)/\Gamma(\alpha)$ and has **no closed form** — real fits solve it numerically. Exam strategy: MoM ($\hat\alpha = \bar x^2/\hat\sigma^2$) supplies the by-hand answer; software refines it by likelihood. Knowing *which tool the situation demands* is the tested skill.

### 4. Practice Problems

**Problem 1.** Data $\{4, 6, 8, 10, 12\}$, model Normal($\mu, \sigma^2$). Find both MLEs.

**Problem 2.** Convert Problem 1's $\hat\sigma^2_{\text{MLE}}$ to the unbiased estimate.

**Problem 3.** Data $\{0.3, 0.9, 0.4, 0.7\}$ under Uniform$[0, \theta]$: give the MLE, the MoM estimate, and say which is impossible-proof.

**Problem 4.** For Normal data with $n = 8$, $\sum x = 96$, $\sum x^2 = 1{,}250$: find $\hat\mu$ and $\hat\sigma^2_{\text{MLE}}$ (use $\sum(x-\bar x)^2 = \sum x^2 - n\bar x^2$).

**Problem 5.** True or false: the MLE of $\sigma$ (the SD) for a normal is $\sqrt{\hat\sigma^2_{\text{MLE}}}$. Which property justifies your answer?

---

### Solutions

**Problem 1.** $\hat\mu = 40/5 = \mathbf{8}$. Deviations $\pm4, \pm2, 0$: squares sum $= 40$. $\hat\sigma^2 = 40/5 = \mathbf{8}$.

**Problem 2.** $40/4 = \mathbf{10}$.

**Problem 3.** MLE $= \mathbf{0.9}$; MoM $= 2(2.3/4) = \mathbf{1.15}$. The **MLE** can never be contradicted by data (it's the largest observation); MoM could in principle land below an observation (here it didn't).

**Problem 4.** $\hat\mu = \mathbf{12}$; $\sum(x-\bar x)^2 = 1250 - 8(144) = 98$; $\hat\sigma^2 = 98/8 = \mathbf{12.25}$.

**Problem 5.** **True** — invariance (Lesson 48): the MLE of $g(\theta)$ is $g(\hat\theta)$, so $\hat\sigma = \sqrt{\hat\sigma^2}$.

### 5. Key Takeaway

Multi-parameter MLE: solve all score equations at once — normal gives $(\bar x,\ \frac1n\sum(x-\bar x)^2)$; but when the parameter bounds the support (uniform), abandon calculus and take the boundary value $\max x_i$.

---

## Lesson 52 — [Exam 1 · Probability] The Normal Distribution and Z-Scores

**Date:** 2026-08-05

### 1. Concept Introduction

The **normal distribution** earned its centrality honestly: the CLT (Lesson 36) manufactures it out of any aggregation of independent risks. Portfolio totals, average claims, measurement errors, asset returns over long horizons — all approximately normal. Today: the distribution itself, the standardization ritual, and the percentile arithmetic every actuary does on autopilot.

### 2. Mathematical Foundation

**PDF.** $X \sim N(\mu, \sigma^2)$:

$$f(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$$

Symmetric about $\mu$; mean = median = mode = $\mu$; spread set by $\sigma$. The CDF has no closed form — hence tables and the standardization ritual.

**Standardization.** If $X \sim N(\mu, \sigma^2)$:

$$Z = \frac{X - \mu}{\sigma} \sim N(0, 1)$$

and every probability question becomes a $\Phi$ lookup: $P(X \le x) = \Phi\!\left(\frac{x-\mu}{\sigma}\right)$.

**Symmetry tools:** $\Phi(-z) = 1 - \Phi(z)$; $P(|Z| \le z) = 2\Phi(z) - 1$.

**Numbers to know cold:**

| $z$ | 1.000 | 1.282 | 1.645 | 1.960 | 2.326 | 2.576 |
|---|---|---|---|---|---|---|
| $\Phi(z)$ | 0.8413 | 0.90 | 0.95 | 0.975 | 0.99 | 0.995 |

**Empirical rule:** ±1σ ≈ 68.3%, ±2σ ≈ 95.4%, ±3σ ≈ 99.7%.

**Percentiles:** $x_p = \mu + z_p\,\sigma$.

**Closure under linearity:** $aX + b \sim N(a\mu + b,\ a^2\sigma^2)$; independent normals sum to a normal (means add, variances add). Normality survives every linear operation — a big reason it's so convenient.

### 3. Worked Examples

**Example 1 — Tail probability.**
Aggregate monthly claims $\sim N(5000, 800^2)$.

$$P(X > 6000) = P\left(Z > \frac{6000-5000}{800}\right) = P(Z > 1.25) = 1 - 0.8944 = \mathbf{0.1056}$$

**Example 2 — Percentile (capital setting).**
The 95th percentile of the same claims:

$$x_{0.95} = 5000 + 1.645 \times 800 = \mathbf{6316}$$

**Example 3 — Interval, using symmetry.**
$$P(4200 < X < 5800) = P(-1 < Z < 1) = 2\Phi(1) - 1 = 2(0.8413) - 1 = \mathbf{0.6826}$$
(The ±1σ band — the empirical rule, derived rather than recited.)

**Example 4 — Sum of independent normals.**
Two independent lines: $N(3000, 600^2)$ and $N(2000, 500^2)$. Total $\sim N(5000, 600^2 + 500^2) = N(5000, 610{,}000)$, $\sigma = 781.02$:

$$P(\text{total} > 6500) = P\left(Z > \frac{1500}{781.02}\right) = P(Z > 1.921) \approx \mathbf{0.0274}$$

### 4. Practice Problems

**Problem 1.** $X \sim N(100, 15^2)$: find $P(X > 130)$ and $P(85 < X < 115)$.

**Problem 2.** Claims $\sim N(12{,}000,\ 2{,}500^2)$: find the 99th percentile.

**Problem 3.** For $X \sim N(50, 100)$: find $c$ such that $P(X > c) = 0.10$.

**Problem 4.** $X \sim N(70, 9)$, $Y = 2X + 10$: give the distribution of $Y$, then $P(Y > 160)$.

**Problem 5.** Independent $X \sim N(200, 400)$ and $Y \sim N(300, 500)$: find $P(X + Y < 460)$.

---

### Solutions

**Problem 1.** $z = 2$: $P = 1 - 0.9772 = \mathbf{0.0228}$. $P(-1 < Z < 1) = \mathbf{0.6826}$.

**Problem 2.** $12000 + 2.326(2500) = \mathbf{17{,}815}$.

**Problem 3.** $\sigma = 10$; $z_{0.90} = 1.282$: $c = 50 + 12.82 = \mathbf{62.82}$.

**Problem 4.** $Y \sim N(150, 36)$, $\sigma = 6$: $P(Y > 160) = P(Z > 1.667) \approx \mathbf{0.0478}$.

**Problem 5.** $X + Y \sim N(500, 900)$, $\sigma = 30$: $P(Z < \frac{460-500}{30}) = \Phi(-1.333) \approx \mathbf{0.0912}$.

### 5. Key Takeaway

Standardize everything: $Z = \frac{X - \mu}{\sigma}$, read $\Phi$, and build percentiles as $\mu + z_p\sigma$; normals are closed under linear combinations — means add, variances (never SDs) add.

---

## Lesson 53 — [Exam 2 · Financial Math] Annuities with Non-Annual Payments

**Date:** 2026-08-05

### 1. Concept Introduction

Real payments are monthly: mortgages, car loans, pension checks. The cleanest method — and the one to make second nature — is to **match the rate to the payment period**: convert the quoted rate to an effective rate per month (or quarter), count periods, and use the ordinary annuity machinery of Lesson 38 unchanged. One conversion step, then everything you already know applies verbatim.

### 2. Mathematical Foundation

**The method (three steps):**
1. **Convert** the quoted rate to the effective rate per payment period $j$:
   - From nominal $i^{(m)}$ compounded $m$-thly, payments $m$-thly: $j = i^{(m)}/m$ (immediate).
   - From annual effective $i$, payments $m$-thly: $j = (1+i)^{1/m} - 1$.
2. **Count** periods: $n = (\text{years}) \times m$.
3. **Apply** $a_{\overline{n}|j}$, $s_{\overline{n}|j}$ as usual.

**Consistency check that saves exams:** the period rate and the period count must refer to the *same* period. Most non-annual annuity errors are a monthly rate paired with a count of years, or vice versa.

**Alternative (annual-valuation) formulas** like $a^{(m)}_{\overline{n}|} = \frac{1-v^n}{i^{(m)}}$ exist and appear in some texts; they are algebraically identical to the convert-and-count method. Master one method deeply — convert-and-count — and translate the other if an exam question forces it.

### 3. Worked Examples

**Example 1 — Monthly savings.**
\$200 deposited at each month-end for 3 years; $i^{(12)} = 6\%$. So $j = 0.5\%$, $n = 36$:

$$a_{\overline{36}|0.005} = \frac{1 - 1.005^{-36}}{0.005} = \frac{1 - 0.835645}{0.005} = 32.871016$$
$$PV = 200 \times 32.871016 = \mathbf{\$6{,}574.20}$$

Accumulated instead: $s_{\overline{36}|} = 32.871016 \times 1.005^{36} = 39.336105$, so $AV = \mathbf{\$7{,}867.22}$.

**Example 2 — Mortgage payment.**
\$300,000 mortgage, 30 years of month-end payments, $i^{(12)} = 5.4\%$ ($j = 0.45\%$, $n = 360$):

$$a_{\overline{360}|0.0045} = \frac{1 - 1.0045^{-360}}{0.0045} = \frac{1 - 0.198619}{0.0045} = 178.084624$$
$$P = \frac{300{,}000}{178.084624} = \mathbf{\$1{,}684.59 \text{ per month}}$$

**Example 3 — Annual effective quoted, monthly payments.**
\$500 at each month-end for 2 years; quoted rate 8% *annual effective*. Monthly rate $j = 1.08^{1/12} - 1 = 0.643403\%$, $n = 24$:

$$a_{\overline{24}|j} = \frac{1 - 1.08^{-2}}{j} = \frac{1 - 0.857339}{0.00643403} = 22.172911 \Rightarrow PV = \mathbf{\$11{,}086.46}$$

(Note the numerator shortcut: $(1+j)^{24} = 1.08^2$ exactly, so $v_j^{24} = 1.08^{-2}$.)

### 4. Practice Problems

**Problem 1.** \$150 at each month-end for 5 years at $i^{(12)} = 4.8\%$: find the PV.

**Problem 2.** Quarterly deposits of \$1,000 (end of quarter) for 6 years at $i^{(4)} = 6\%$: find the AV.

**Problem 3.** A car loan of \$28,000 at $i^{(12)} = 7.2\%$ with 48 month-end payments: find the payment.

**Problem 4.** \$250 monthly (month-end) for 10 years at 6% *annual effective*: find the PV, being careful with the rate conversion.

**Problem 5.** Recompute Problem 1's PV if payments are at month-*beginnings* instead.

---

### Solutions

**Problem 1.** $j = 0.4\%$, $n = 60$: $a = \frac{1 - 1.004^{-60}}{0.004} = 53.248868$; $PV = \mathbf{\$7{,}987.33}$.

**Problem 2.** $j = 1.5\%$, $n = 24$: $s = \frac{1.015^{24}-1}{0.015} = 28.633521$; $AV = \mathbf{\$28{,}633.52}$.

**Problem 3.** $j = 0.6\%$, $n = 48$: $a = \frac{1 - 1.006^{-48}}{0.006} = 41.602978$; $P = 28000/41.602978 = \mathbf{\$673.03}$.

**Problem 4.** $j = 1.06^{1/12} - 1 = 0.4868\%$; $n = 120$; $a = \frac{1 - 1.06^{-10}}{0.0048676} = \frac{0.441605}{0.0048676} = 90.722836$; $PV = \mathbf{\$22{,}680.71}$.

**Problem 5.** Multiply by $(1+j)$: $7987.33 \times 1.004 = \mathbf{\$8{,}019.28}$.

### 5. Key Takeaway

Convert the rate to the payment period ($j = i^{(m)}/m$, or $(1+i)^{1/m}-1$ from an effective annual), count periods in that same unit, and reuse the ordinary $a_{\overline{n}|}$/$s_{\overline{n}|}$ machinery — rate and period must always speak the same language.

---

## Lesson 54 — [MAS-I · Statistics] Confidence Intervals for a Mean

**Date:** 2026-08-05

### 1. Concept Introduction

A point estimate without an error bar is a guess wearing a suit. The **confidence interval (CI)** packages the estimate with its uncertainty: "\$1,000 ± \$59" says what the data know and how firmly. Built from Lesson 33's standard error and Lesson 36's normality, the CI is the first fully-assembled product of statistical inference — and the interpretation subtlety at the end of this lesson is a perennial exam trap.

### 2. Mathematical Foundation

**Known σ (z-interval).** For i.i.d. data with known population SD $\sigma$:

$$\bar{x} \pm z_{\alpha/2}\,\frac{\sigma}{\sqrt{n}}$$

where $z_{\alpha/2}$ cuts off $\alpha/2$ in each tail: **1.645** for 90%, **1.960** for 95%, **2.576** for 99%.

*Where it comes from:* $P\left(-z < \frac{\bar X - \mu}{\sigma/\sqrt n} < z\right) = 1-\alpha$, unwrapped for $\mu$.

**Unknown σ (t-interval)** — the realistic case. Replacing $\sigma$ with the sample SD $s$ adds estimation noise; the correct reference distribution is **Student's t** with $n-1$ degrees of freedom, whose heavier tails widen the interval:

$$\bar{x} \pm t_{\alpha/2,\,n-1}\,\frac{s}{\sqrt{n}}$$

$t$ critical values exceed their $z$ counterparts, converging to them as $n$ grows (e.g. 95%: $t_{24} = 2.064$, $t_{60} \approx 2.000$ vs $z = 1.960$). For $n \gtrsim 30$–40 the difference is small and $z$ is often used.

**Interpretation (the trap).** "95% confident" describes the *procedure*: across repeated samples, 95% of intervals so constructed capture the true $\mu$. It is **not** "the probability that $\mu$ lies in this particular interval is 0.95" — $\mu$ is a fixed number, not a random one. (Bayesian intervals, MAS-I Tier 3, do license the probability phrasing — different machinery.)

**Width control:** width $= 2z\sigma/\sqrt n$ — halve it by quadrupling $n$; a 99% interval is wider than a 95% (certainty costs width).

### 3. Worked Examples

**Example 1 — z-interval.**
$n = 25$ claims, $\bar x = 1{,}000$, known $\sigma = 150$. 95% CI:

$$1000 \pm 1.96 \times \frac{150}{5} = 1000 \pm 58.8 = \mathbf{(941.2,\ 1058.8)}$$

**Example 2 — t-interval.**
$n = 16$ severities, $\bar x = 2{,}400$, sample $s = 640$; $t_{0.025,15} = 2.131$:

$$2400 \pm 2.131 \times \frac{640}{4} = 2400 \pm 340.96 = \mathbf{(2059.0,\ 2741.0)}$$

(The z-interval would give ±313.6 — misleadingly tight, ignoring that $s$ itself is noisy.)

**Example 3 — Sample size planning.**
How many claims to estimate mean severity to ±\$50 with 95% confidence, if $\sigma \approx 400$?

$$1.96 \times \frac{400}{\sqrt n} \le 50 \Rightarrow \sqrt n \ge 15.68 \Rightarrow n \ge 245.9 \Rightarrow \mathbf{n = 246}$$

### 4. Practice Problems

**Problem 1.** $n = 64$, $\bar x = 520$, $\sigma = 48$: build the 90% CI.

**Problem 2.** $n = 9$, $\bar x = 75$, $s = 12$, $t_{0.025,8} = 2.306$: build the 95% CI.

**Problem 3.** For Problem 1's data, build the 99% CI and compare widths.

**Problem 4.** What sample size estimates a mean to ±2 units at 95% confidence when $\sigma = 15$?

**Problem 5.** An analyst reports a 95% CI of (941.2, 1058.8) and states "there is a 95% probability that the true mean is between 941.2 and 1058.8." Critique precisely.

---

### Solutions

**Problem 1.** $520 \pm 1.645(6) = 520 \pm 9.87 = \mathbf{(510.13,\ 529.87)}$.

**Problem 2.** $75 \pm 2.306(4) = 75 \pm 9.22 = \mathbf{(65.78,\ 84.22)}$.

**Problem 3.** $520 \pm 2.576(6) = 520 \pm 15.46 = \mathbf{(504.54,\ 535.46)}$ — about 57% wider than the 90% interval; certainty is bought with width.

**Problem 4.** $n \ge (1.96 \times 15/2)^2 = (14.7)^2 = 216.09 \Rightarrow \mathbf{n = 217}$.

**Problem 5.** After the data are in, the interval either contains $\mu$ or it doesn't — no probability remains. The correct claim: the *method* produces intervals that capture $\mu$ in 95% of repeated samples. (The probability statement would be legitimate for a Bayesian credible interval, which treats $\mu$ as random.)

### 5. Key Takeaway

CI = estimate ± (critical value) × (standard error): $z$ when $\sigma$ is known, $t_{n-1}$ when it's estimated — and "95%" grades the procedure across repeated samples, not the odds on any single interval.

---

## Lesson 55 — [Exam 1 · Probability] The Lognormal Distribution

**Date:** 2026-08-05

### 1. Concept Introduction

Take a normal random variable and exponentiate it: the result is **lognormal** — always positive, right-skewed, heavy-tailed. That's the profile of claim severities, house prices, and stock prices, which is why the lognormal is a leading severity model in practice and the backbone of Black-Scholes. The golden rule: **never work with the lognormal directly — take logs, use the normal, translate back.**

### 2. Mathematical Foundation

**Definition.** $X$ is lognormal($\mu, \sigma^2$) if $\ln X \sim N(\mu, \sigma^2)$. Equivalently $X = e^Y$, $Y$ normal. Caution: $\mu$ and $\sigma$ are the parameters *of the log*, not the mean/SD of $X$.

**Probabilities — the log-and-standardize ritual:**

$$P(X \le x) = P(\ln X \le \ln x) = \Phi\!\left(\frac{\ln x - \mu}{\sigma}\right)$$

**Moments (memorize both):**

$$E[X] = e^{\mu + \sigma^2/2} \qquad E[X^2] = e^{2\mu + 2\sigma^2} \qquad \text{Var}(X) = e^{2\mu+\sigma^2}\left(e^{\sigma^2} - 1\right)$$

**Median vs mean:** median $= e^{\mu}$ (exponentiate the normal's center), while the mean carries the extra factor $e^{\sigma^2/2} > 1$ — the right tail's contribution. Mean > median, always: built-in right skew.

**Multiplicative closure:** products of independent lognormals are lognormal (logs add, and sums of normals are normal) — the multiplicative mirror of the normal's additive closure. Multiplicative growth (returns compounding, claims inflating) naturally generates lognormals via the CLT applied to logs.

### 3. Worked Examples

**Example 1 — Tail probability.**
Claim severity: $\ln X \sim N(7, 0.5^2)$.

$$P(X > 2000) = P\left(Z > \frac{\ln 2000 - 7}{0.5}\right) = P\left(Z > \frac{7.6009 - 7}{0.5}\right) = P(Z > 1.202) \approx \mathbf{0.1147}$$

**Example 2 — Mean, median, and the gap.**

$$E[X] = e^{7 + 0.125} = e^{7.125} \approx \mathbf{\$1{,}242.58} \qquad \text{median} = e^7 \approx \mathbf{\$1{,}096.63}$$

The mean sits 13% above the median ($e^{0.125} = 1.133$) — modest here because $\sigma = 0.5$ is modest; severity fits with $\sigma \ge 1$ show dramatic gaps.

**Example 3 — Percentile.**
The 95th percentile of the same severity:

$$x_{0.95} = e^{\mu + 1.645\sigma} = e^{7 + 0.8225} = e^{7.8225} \approx \mathbf{\$2{,}496.14}$$

(Percentiles transfer through monotone functions: exponentiate the normal percentile. Means do *not* transfer this way — Jensen's inequality.)

### 4. Practice Problems

**Problem 1.** $\ln X \sim N(5, 1)$: find $P(X > 400)$.

**Problem 2.** For Problem 1's $X$: compute the mean and median.

**Problem 3.** For Problem 1's $X$: find the 90th percentile.

**Problem 4.** A severity is lognormal with $E[X] = 1{,}000$ and median $600$. Find $\sigma^2$ and $\mu$.

**Problem 5.** If $X_1, X_2$ are i.i.d. lognormal($\mu=1, \sigma^2=0.09$), what is the distribution of $X_1 X_2$?

---

### Solutions

**Problem 1.** $\ln 400 = 5.9915$: $P(Z > 0.9915) \approx \mathbf{0.1607}$.

**Problem 2.** Mean $= e^{5.5} \approx \mathbf{244.69}$; median $= e^5 \approx \mathbf{148.41}$.

**Problem 3.** $e^{5 + 1.282} = e^{6.282} \approx \mathbf{534.71}$.

**Problem 4.** $\frac{\text{mean}}{\text{median}} = e^{\sigma^2/2} = \frac{1000}{600} = 1.6667 \Rightarrow \sigma^2 = 2\ln(1.6667) \approx \mathbf{1.0217}$; $\mu = \ln 600 \approx \mathbf{6.3969}$.

**Problem 5.** $\ln(X_1X_2) = \ln X_1 + \ln X_2 \sim N(2, 0.18)$: product is **lognormal($2, 0.18$)**.

### 5. Key Takeaway

Lognormal = $e^{\text{normal}}$: probabilities and percentiles via $\frac{\ln x - \mu}{\sigma}$ and $\Phi$; mean $e^{\mu+\sigma^2/2}$ vs median $e^\mu$ quantifies the right skew — take logs first, always.

---

## Lesson 56 — [Exam 2 · Financial Math] Increasing and Decreasing Annuities (Arithmetic)

**Date:** 2026-08-05

### 1. Concept Introduction

Payments that climb a fixed dollar step each year — 100, 200, 300, … — or descend one — 500, 400, 300, … — are **arithmetic varying annuities**. They model inflation-stepped benefits, declining insurance cover, and mine a rich vein of exam questions. Two closed forms handle everything, and any general arithmetic pattern decomposes into level + increasing pieces.

### 2. Mathematical Foundation

**Increasing annuity-immediate** $(Ia)_{\overline{n}|}$: payments $1, 2, \ldots, n$ at times $1, \ldots, n$:

$$(Ia)_{\overline{n}|} = \frac{\ddot{a}_{\overline{n}|} - n v^n}{i}$$

**Decreasing annuity-immediate** $(Da)_{\overline{n}|}$: payments $n, n-1, \ldots, 1$:

$$(Da)_{\overline{n}|} = \frac{n - a_{\overline{n}|}}{i}$$

**Elegant check** (adds a rising and a falling staircase into a level wall):

$$(Ia)_{\overline{n}|} + (Da)_{\overline{n}|} = (n+1)\,a_{\overline{n}|}$$

**General arithmetic pattern** — first payment $P$, common step $Q$ (payments $P, P+Q, P+2Q, \ldots$):

$$PV = P\,a_{\overline{n}|} + Q\,\frac{a_{\overline{n}|} - n v^n}{i}$$

(Reduces to $(Ia)$ when $P = Q = 1$; handles negative $Q$ for declining patterns.)

**Increasing perpetuity** (payments $1, 2, 3, \ldots$ forever):

$$(Ia)_{\overline{\infty}|} = \frac{1}{i} + \frac{1}{i^2} = \frac{1+i}{i^2}$$

### 3. Worked Examples

**Example 1 — Both staircases at $n=5$, $i=5\%$.**
$a_{\overline{5}|} = 4.329477$, $\ddot a_{\overline{5}|} = 4.545951$, $v^5 = 0.783526$.

$$(Ia)_{\overline{5}|} = \frac{4.545951 - 5(0.783526)}{0.05} = \frac{4.545951 - 3.917631}{0.05} = \mathbf{12.566405}$$

$$(Da)_{\overline{5}|} = \frac{5 - 4.329477}{0.05} = \mathbf{13.410461}$$

**Check:** $12.566405 + 13.410461 = 25.976866$; $(n+1)a_{\overline{5}|} = 6 \times 4.329477 = 25.976864$ ✓

**Example 2 — Priced streams.**
Payments $100, 200, \ldots, 500$ over 5 years at 5%: $PV = 100 \times (Ia)_{\overline{5}|} = \mathbf{\$1{,}256.64}$.
Declining cover $500, 400, \ldots, 100$: $PV = 100 \times (Da)_{\overline{5}|} = \mathbf{\$1{,}341.05}$.
The declining stream is worth more — its big payments arrive early.

**Example 3 — General pattern.**
Payments start at \$1,000 and rise \$100 per year for 10 years, $i = 6\%$: $P = 1000$, $Q = 100$, $a_{\overline{10}|} = 7.360087$, $v^{10} = 0.558395$.

$$PV = 1000(7.360087) + 100 \times \frac{7.360087 - 10(0.558395)}{0.06} = 7360.09 + 100 \times \frac{1.776137}{0.06}$$
$$= 7360.09 + 2960.23 = \mathbf{\$10{,}320.32}$$

### 4. Practice Problems

**Problem 1.** Compute $(Ia)_{\overline{4}|}$ and $(Da)_{\overline{4}|}$ at $i = 10\%$, and verify their sum against $5a_{\overline{4}|}$.

**Problem 2.** Price payments of $50, 100, 150, \ldots, 500$ (10 years) at 5%.

**Problem 3.** A decreasing insurance benefit pays $10{,}000, 9{,}000, \ldots, 1{,}000$ over 10 years at 6%. Find the PV.

**Problem 4.** Payments start at \$2,000 and *fall* \$150/year for 8 years at 5%. Find the PV via the $P$/$Q$ formula ($Q = -150$).

**Problem 5.** Find the value of an increasing perpetuity paying $1, 2, 3, \ldots$ at $i = 8\%$.

---

### Solutions

**Problem 1.** $a_{\overline{4}|} = 3.169865$; $\ddot a = 3.486852$; $v^4 = 0.683013$.
$(Ia) = \frac{3.486852 - 2.732054}{0.1} = \mathbf{7.547986}$; $(Da) = \frac{4 - 3.169865}{0.1} = \mathbf{8.301345}$.
Sum $= 15.849331$; $5 \times 3.169865 = 15.849327$ ✓.

**Problem 2.** $(Ia)_{\overline{10}|5\%} = \frac{\ddot a_{\overline{10}|} - 10v^{10}}{0.05} = \frac{8.107822 - 6.139133}{0.05} = 39.373783$. $PV = 50 \times 39.373783 = \mathbf{\$1{,}968.69}$.

**Problem 3.** $(Da)_{\overline{10}|6\%} = \frac{10 - 7.360087}{0.06} = 43.998550$. $PV = 1000 \times 43.998550 = \mathbf{\$43{,}998.55}$.

**Problem 4.** $a_{\overline{8}|5\%} = 6.463213$, $v^8 = 0.676839$: $PV = 2000(6.463213) - 150 \times \frac{6.463213 - 8(0.676839)}{0.05} = 12926.43 - 150(20.969957) = 12926.43 - 3145.49 = \mathbf{\$9{,}780.94}$.

**Problem 5.** $\frac{1.08}{0.0064} = \mathbf{168.75}$.

### 5. Key Takeaway

$(Ia) = \frac{\ddot a_{\overline{n}|} - nv^n}{i}$, $(Da) = \frac{n - a_{\overline{n}|}}{i}$, and they sum to $(n+1)a_{\overline{n}|}$; any arithmetic stream is level + step via $P\,a_{\overline{n}|} + Q\frac{a_{\overline{n}|} - nv^n}{i}$.

---

## Lesson 57 — [MAS-I · Statistics] Confidence Intervals for Proportions and Variances

**Date:** 2026-08-05

### 1. Concept Introduction

Two more intervals complete the basic toolkit. **Proportions** — lapse rates, fraud rates, loss frequencies — get a normal-approximation interval powered by the CLT. **Variances** — the risk dimension itself — require a new reference distribution, the **chi-square** (previewed here, formally met in Lesson 67), and produce intervals that are *asymmetric*, because variance estimates have skewed sampling distributions.

### 2. Mathematical Foundation

**Proportion (Wald interval).** With $x$ successes in $n$ trials, $\hat p = x/n$:

$$\hat{p} \pm z_{\alpha/2}\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$$

Validity rule of thumb: $n\hat p \ge 10$ and $n(1-\hat p) \ge 10$. Near $\hat p = 0$ or 1 the approximation frays (better intervals exist; the exam wants Wald).

**Variance (chi-square interval).** For a *normal* population, the pivot is

$$\frac{(n-1)s^2}{\sigma^2} \sim \chi^2_{n-1}$$

giving

$$\left(\frac{(n-1)s^2}{\chi^2_{\alpha/2}},\ \frac{(n-1)s^2}{\chi^2_{1-\alpha/2}}\right)$$

where $\chi^2_{\alpha/2}$ is the *upper* tail critical value (bigger number goes in the denominator of the lower limit — the classic slip). Take square roots of the endpoints for a CI on $\sigma$. This interval leans right: $s^2$ underestimates spread more often than it overestimates, and it is **sensitive to non-normality** (unlike the mean's CI, which the CLT robustifies).

### 3. Worked Examples

**Example 1 — Lapse rate.**
60 lapses among 400 policies: $\hat p = 0.15$. 95% CI:

$$0.15 \pm 1.96\sqrt{\frac{0.15 \times 0.85}{400}} = 0.15 \pm 1.96(0.017854) = 0.15 \pm 0.035 = \mathbf{(0.115,\ 0.185)}$$

**Example 2 — Variance of severities.**
$n = 20$ normal-ish claim amounts with $s^2 = 250{,}000$ (i.e. $s = 500$). With $\chi^2_{0.025,19} = 32.852$ and $\chi^2_{0.975,19} = 8.907$:

$$\left(\frac{19 \times 250000}{32.852},\ \frac{19 \times 250000}{8.907}\right) = \mathbf{(144{,}587,\ 533{,}289)}$$

For $\sigma$: $(380.2,\ 730.3)$. Note the asymmetry around $s = 500$ — more room above than below.

**Example 3 — Sample size for a proportion.**
To pin a fraud rate within ±2% at 95% confidence, worst case ($p = 0.5$):

$$n \ge \frac{1.96^2 (0.25)}{0.02^2} = \frac{0.9604}{0.0004} = \mathbf{2{,}401}$$

Proportions near 50% are expensive to estimate precisely.

### 4. Practice Problems

**Problem 1.** 45 claims among 900 policies: build the 95% CI for the claim frequency.

**Problem 2.** Build the 90% CI for Problem 1 ($z = 1.645$) and compare.

**Problem 3.** $n = 15$, $s^2 = 64$; $\chi^2_{0.025,14} = 26.119$, $\chi^2_{0.975,14} = 5.629$. Build the 95% CI for $\sigma^2$ and for $\sigma$.

**Problem 4.** What sample size estimates a proportion believed to be near 0.1 to within ±1.5% at 95%?

**Problem 5.** Why is the variance CI asymmetric while the mean CI is symmetric? One or two sentences.

---

### Solutions

**Problem 1.** $\hat p = 0.05$: $0.05 \pm 1.96\sqrt{0.05 \times 0.95/900} = 0.05 \pm 1.96(0.007265) = \mathbf{(0.0358,\ 0.0642)}$.

**Problem 2.** $0.05 \pm 1.645(0.007265) = \mathbf{(0.0380,\ 0.0620)}$ — narrower, less confident.

**Problem 3.** $\sigma^2$: $\left(\frac{14 \times 64}{26.119}, \frac{14 \times 64}{5.629}\right) = \mathbf{(34.30,\ 159.18)}$. $\sigma$: $\mathbf{(5.86,\ 12.62)}$.

**Problem 4.** $n \ge \frac{1.96^2(0.1)(0.9)}{0.015^2} = \frac{0.345744}{0.000225} = 1536.6 \Rightarrow \mathbf{n = 1537}$.

**Problem 5.** The mean's pivot ($z$ or $t$) is symmetric, so the interval is estimate ± margin; the variance's pivot is the skewed chi-square, whose unequal tail critical values produce unequal distances above and below $s^2$.

### 5. Key Takeaway

Proportions: $\hat p \pm z\sqrt{\hat p\hat q/n}$ (CLT-powered, check $n\hat p, n\hat q \ge 10$); variances: $\left(\frac{(n-1)s^2}{\chi^2_{\text{upper}}}, \frac{(n-1)s^2}{\chi^2_{\text{lower}}}\right)$ — asymmetric, normality-dependent, and the larger chi-square value builds the *lower* limit.

---

## Lesson 58 — [Exam 1 · Probability] The Beta Distribution

**Date:** 2026-08-05

### 1. Concept Introduction

Some random quantities live on $[0, 1]$ by nature: loss ratios, the proportion of a policy limit consumed, default probabilities, market shares. The **beta distribution** is the flexible family on the unit interval — two shape parameters bend it into uniform, U-shaped, bell-shaped, or J-shaped forms. It also stars as the conjugate prior for probabilities in Bayesian credibility (MAS-I Tier 3), so the investment here pays twice.

### 2. Mathematical Foundation

**PDF.** $X \sim \text{Beta}(a, b)$, $a, b > 0$:

$$f(x) = \frac{\Gamma(a+b)}{\Gamma(a)\Gamma(b)}\,x^{a-1}(1-x)^{b-1}, \qquad 0 < x < 1$$

The normalizing constant is just "whatever makes it integrate to 1"; for integer parameters $\frac{\Gamma(a+b)}{\Gamma(a)\Gamma(b)} = \frac{(a+b-1)!}{(a-1)!(b-1)!}$.

**Moments:**

$$E[X] = \frac{a}{a+b} \qquad \text{Var}(X) = \frac{ab}{(a+b)^2(a+b+1)}$$

The mean is the "share of $a$"; larger $a + b$ = more concentration (in Bayesian terms: more data, tighter beliefs).

**Shape gallery:** $a = b = 1$: uniform. $a, b > 1$: unimodal hump at mode $\frac{a-1}{a+b-2}$. $a, b < 1$: U-shaped. $a < 1 < b$: J-shaped at 0.

**Integer-parameter probabilities** are polynomial integrals — Lesson 9 skills:

$$P(X \le x) = \int_0^x f(t)\,dt \quad (\text{expand } (1-t)^{b-1} \text{ and integrate term by term})$$

**Connection:** Beta(1,1) = U[0,1]; order statistics of uniforms are beta (Lesson 85's block).

### 3. Worked Examples

**Example 1 — Loss ratio model.**
A line's loss ratio is Beta($a=2, b=3$): $f(x) = \frac{4!}{1!\,2!}x(1-x)^2 = 12x(1-x)^2$.

$$E[X] = \frac{2}{5} = \mathbf{0.40} \qquad \text{Var}(X) = \frac{6}{25 \times 6} = \mathbf{0.04} \qquad \sigma = 0.2$$

**Example 2 — A probability, by direct integration.**
$$P(X \le 0.5) = \int_0^{0.5} 12x(1-x)^2 dx = 12\int_0^{0.5}(x - 2x^2 + x^3)dx = 12\left[\frac{x^2}{2} - \frac{2x^3}{3} + \frac{x^4}{4}\right]_0^{0.5}$$
$$= 12(0.125 - 0.083333 + 0.015625) = 12(0.057292) = \mathbf{0.6875}$$

More than half the mass below 0.5, consistent with mean 0.40 and mild right lean.

**Example 3 — Choosing parameters from beliefs.**
An underwriter believes a renewal probability averages 0.8, "as if based on 20 policies' worth of evidence": set $a + b = 20$, $\frac{a}{a+b} = 0.8$: Beta($16, 4$). Variance: $\frac{64}{400 \times 21} = 0.00762$, $\sigma \approx 0.087$ — beliefs quantified and update-ready (the Bayesian payoff comes in MAS-I Tier 3).

### 4. Practice Problems

**Problem 1.** $X \sim$ Beta(3, 3): find $E[X]$, Var$(X)$, and the mode.

**Problem 2.** Write the PDF of Beta(3, 2) with its explicit constant, and compute $P(X > 0.8)$.

**Problem 3.** A default probability is Beta($1, 9$): find its mean and $P(X \le 0.1)$ (note $f(x) = 9(1-x)^8$).

**Problem 4.** Match moments: a proportion has mean 0.25 and variance 0.0125. Find $a$ and $b$.

**Problem 5.** Show Beta(1,1) probabilities reduce to lengths, i.e. the uniform.

---

### Solutions

**Problem 1.** $E[X] = \mathbf{0.5}$; Var $= \frac{9}{36 \times 7} = \mathbf{1/28 \approx 0.0357}$; mode $= \frac{2}{4} = \mathbf{0.5}$ (symmetric bell).

**Problem 2.** $f(x) = \frac{4!}{2!\,1!}x^2(1-x) = 12x^2(1-x)$. $P(X>0.8) = \int_{0.8}^1 (12x^2 - 12x^3)dx = \left[4x^3 - 3x^4\right]_{0.8}^1 = 1 - (2.048 - 1.2288) = 1 - 0.8192 = \mathbf{0.1808}$.

**Problem 3.** Mean $= \frac{1}{10} = \mathbf{0.1}$. $P(X\le0.1) = 1 - (1-0.1)^9 = 1 - 0.9^9 = 1 - 0.387420 = \mathbf{0.6126}$ (integrating $9(1-x)^8$ gives $1-(1-x)^9$).

**Problem 4.** $\frac{a}{a+b} = 0.25$ and $\frac{ab}{(a+b)^2(a+b+1)} = 0.0125$. With $s = a+b$: $\frac{0.25 \times 0.75}{s+1} = 0.0125 \Rightarrow s + 1 = 15 \Rightarrow s = 14$: $a = \mathbf{3.5}$, $b = \mathbf{10.5}$.

**Problem 5.** $a=b=1$: $f(x) = \frac{\Gamma(2)}{\Gamma(1)\Gamma(1)}x^0(1-x)^0 = 1$ on $(0,1)$ — the uniform; $P(c \le X \le d) = d - c$.

### 5. Key Takeaway

Beta($a,b$) owns the unit interval: mean $\frac{a}{a+b}$, variance shrinking as $a+b$ grows, shapes from uniform to U to bell — and with integer parameters, its probabilities are just polynomial integrals.

---

## Lesson 59 — [Exam 2 · Financial Math] Geometrically Increasing Annuities

**Date:** 2026-08-05

### 1. Concept Introduction

Payments growing by a constant *percentage* — salaries with COLAs, inflation-indexed benefits, dividends — form **geometric annuities**. There's one formula, one danger zone ($g = i$), and one beautiful trick: geometric growth can be absorbed into the discount rate, turning a growing annuity into a level one at an *adjusted rate*. You saw the perpetual version as $\frac{1}{i-g}$ in Lesson 50; today the finite case.

### 2. Mathematical Foundation

**Setup.** Payments at times $1, \ldots, n$: first payment $P$, growing at rate $g$ per year: $P,\ P(1+g),\ \ldots,\ P(1+g)^{n-1}$. Valuation rate $i$.

**Present value (for $g \ne i$):**

$$PV = P \cdot \frac{1 - \left(\frac{1+g}{1+i}\right)^n}{i - g}$$

*(Geometric series with ratio $\frac{1+g}{1+i}$; multiply and divide to taste.)*

**The special case $g = i$:** every term of the series equals $Pv$, so

$$PV = \frac{nP}{1+i}$$

(Growth exactly cancels discounting; don't plug $g = i$ into the main formula — $0/0$.)

**The adjusted-rate trick.** Define $j$ by $1 + j = \frac{1+i}{1+g}$, i.e. $j = \frac{i - g}{1 + g}$. Then

$$PV = \frac{P}{1+g}\,\ddot{a}_{\overline{n}|j} = P\,a_{\overline{n}|j}\times\frac{1+j}{1+i}\cdots$$

— cleanest as: $PV = \frac{P}{1+g} \cdot \ddot a_{\overline n | j}$. In practice the direct formula above is safest; the trick shines when $n$ is large or tables at rate $j$ exist.

**Perpetuity limit:** $n \to \infty$ (needs $g < i$): $PV = \frac{P}{i - g}$ ✓ (Lesson 50).

### 3. Worked Examples

**Example 1 — Inflation-indexed benefit.**
First payment \$1,000 at year-end, growing 3% annually, 20 payments, $i = 7\%$:

$$PV = 1000 \times \frac{1 - \left(\frac{1.03}{1.07}\right)^{20}}{0.07 - 0.03} = 1000 \times \frac{1 - (0.962617)^{20}}{0.04} = 1000 \times \frac{1 - 0.466698}{0.04} = \mathbf{\$13{,}332.55}$$

Compare a level \$1,000 annuity: $a_{\overline{20}|7\%} = 10.594$ → \$10,594. Indexing adds ~26% of value.

**Example 2 — The $g = i$ knife-edge.**
First payment \$500, growing 5%, valued at $i = 5\%$, 12 payments:

$$PV = \frac{12 \times 500}{1.05} = \mathbf{\$5{,}714.29}$$

**Example 3 — Salary accumulation.**
Deposits of 4% of salary at each year-end; salary starts at \$60,000 and grows 3%; fund earns 6%; 30 years. First deposit $P = 2{,}400$:

$$PV = 2400 \times \frac{1 - (1.03/1.06)^{30}}{0.03} = 2400 \times \frac{1 - 0.422611}{0.03} = 2400 \times 19.246300 = 46{,}191.12$$
$$AV = 46{,}191.12 \times 1.06^{30} = 46{,}191.12 \times 5.743491 = \mathbf{\$265{,}298.30}$$

(Value the growing stream at time 0, then roll the lump forward — often the cleanest route to accumulated values.)

### 4. Practice Problems

**Problem 1.** First payment \$2,000, growth 2%, 15 payments, $i = 6\%$: find the PV.

**Problem 2.** Same stream valued at $i = 2\%$ (the $g = i$ case): find the PV.

**Problem 3.** A perpetuity's first payment is \$900, growing 4%, at $i = 9\%$: find the PV (Lesson 50 check).

**Problem 4.** First payment \$5,000 *declining* 10% per year ($g = -0.10$), 10 payments, $i = 5\%$: find the PV.

**Problem 5.** For Example 1's stream, what level annual payment for 20 years at 7% has the same PV? (Divide by $a_{\overline{20}|}$.)

---

### Solutions

**Problem 1.** $\frac{1.02}{1.06} = 0.962264$; $0.962264^{15} = 0.561466$; $PV = 2000 \times \frac{1 - 0.561466}{0.04} = 2000 \times 10.963350 = \mathbf{\$21{,}926.70}$.

**Problem 2.** $PV = \frac{15 \times 2000}{1.02} = \mathbf{\$29{,}411.76}$.

**Problem 3.** $\frac{900}{0.09 - 0.04} = \mathbf{\$18{,}000}$.

**Problem 4.** Ratio $\frac{0.9}{1.05} = 0.857143$; $0.857143^{10} = 0.214335$; $PV = 5000 \times \frac{1 - 0.214335}{0.05 - (-0.10)} = 5000 \times \frac{0.785665}{0.15} = 5000 \times 5.237767 = \mathbf{\$26{,}188.83}$.

**Problem 5.** $a_{\overline{20}|7\%} = \frac{1 - 1.07^{-20}}{0.07} = 10.594014$; level equivalent $= \frac{13{,}332.55}{10.594014} = \mathbf{\$1{,}258.50}$.

### 5. Key Takeaway

Geometric annuity: $PV = P\,\frac{1 - ((1+g)/(1+i))^n}{i - g}$, with the special case $\frac{nP}{1+i}$ when $g = i$ — growth fights discounting, and the difference $i - g$ is all that's left standing.

---

## Lesson 60 — [MAS-I · Statistics] Hypothesis Testing: The Basic Framework

**Date:** 2026-08-05

### 1. Concept Introduction

Estimation asks "what is the parameter?"; **hypothesis testing** asks "is the evidence strong enough to overturn a default claim?" A reinsurer claims its book's loss rate is 5%; your sample hints higher — hint, or proof? Testing supplies the courtroom: a presumption (the null), a challenger (the alternative), a standard of evidence ($\alpha$), and a verdict protocol. Today the framework; the error-rate machinery and specific tests follow in Lessons 63, 66, 69.

### 2. Mathematical Foundation

**The cast:**

- **Null hypothesis $H_0$** — the default, the "no effect / no change / as-claimed" state; it gets the benefit of the doubt and *always contains the equality* (e.g. $\mu = 500$).
- **Alternative $H_1$** — what you'd conclude if evidence suffices: two-sided ($\mu \ne 500$) or one-sided ($\mu > 500$ or $\mu < 500$). Choose the sidedness from the *question*, before seeing data.
- **Test statistic** — a standardized measure of discrepancy; for a mean with known $\sigma$:
$$z = \frac{\bar{x} - \mu_0}{\sigma/\sqrt{n}}$$
- **Significance level $\alpha$** — the false-alarm rate you'll tolerate (0.05 default; 0.01 when false alarms are costly).
- **Rejection region** — statistic values extreme enough to reject: $|z| > z_{\alpha/2}$ (two-sided), $z > z_\alpha$ (right-sided). At $\alpha = 0.05$: $|z| > 1.96$, or $z > 1.645$.
- **p-value** — the probability, *computed under $H_0$*, of evidence at least this extreme. Reject iff $p \le \alpha$. It is **not** the probability $H_0$ is true.

**The protocol:** hypotheses → $\alpha$ → statistic → rejection region (or p-value) → decision → *plain-language conclusion*. Verdicts are "reject $H_0$" or "**fail to reject** $H_0$" — never "accept $H_0$": absence of proof isn't proof of absence.

**Duality with CIs:** a two-sided level-$\alpha$ test rejects $H_0: \mu = \mu_0$ exactly when $\mu_0$ falls outside the $(1-\alpha)$ CI. Same information, two costumes.

### 3. Worked Examples

**Example 1 — Two-sided z-test.**
Claimed average settlement time: 40 days. Sample: $n = 36$, $\bar x = 43.5$, known $\sigma = 9$. Test at $\alpha = 0.05$.

$H_0: \mu = 40$ vs $H_1: \mu \ne 40$.

$$z = \frac{43.5 - 40}{9/6} = \frac{3.5}{1.5} = 2.333$$

$|2.333| > 1.96$: **reject**. p-value $= 2(1 - \Phi(2.333)) = 2(0.0098) \approx \mathbf{0.0196}$. Conclusion: the data are inconsistent with a 40-day average at the 5% level.

**Example 2 — One-sided test, insufficient evidence.**
A vendor claims defect rate improvements mean $\mu \le 100$ (test $H_0: \mu = 100$ vs $H_1: \mu > 100$); $n = 25$, $\bar x = 104$, $\sigma = 15$, $\alpha = 0.05$.

$$z = \frac{104 - 100}{15/5} = 1.333 < 1.645: \textbf{fail to reject}$$

p-value $= 1 - \Phi(1.333) \approx 0.0912$. The sample leans high but within ordinary sampling noise.

**Example 3 — CI duality.**
Example 1's 95% CI: $43.5 \pm 1.96(1.5) = (40.56,\ 46.44)$. It excludes 40 — matching the rejection, as duality guarantees.

### 4. Practice Problems

**Problem 1.** $H_0: \mu = 500$ vs $H_1: \mu \ne 500$; $n = 49$, $\bar x = 493$, $\sigma = 21$, $\alpha = 0.05$. Test and give the p-value.

**Problem 2.** Regulator requires average response under 30 min. Test $H_0: \mu = 30$ vs $H_1: \mu < 30$ with $n = 64$, $\bar x = 28.8$, $\sigma = 4$, $\alpha = 0.01$.

**Problem 3.** For Problem 1, build the 95% CI and confirm the duality.

**Problem 4.** A p-value of 0.03 is reported. What are the verdicts at $\alpha = 0.05$ and at $\alpha = 0.01$? What does 0.03 *mean*?

**Problem 5.** Explain the sidedness choice: an insurer will re-price only if the true claim rate *exceeds* the assumed 5%. Which $H_1$, and why must it be chosen before seeing the data?

---

### Solutions

**Problem 1.** $z = \frac{-7}{3} = -2.333$; $|z| > 1.96$: **reject**; p $\approx \mathbf{0.0196}$.

**Problem 2.** $z = \frac{-1.2}{0.5} = -2.4$; critical $-z_{0.01} = -2.326$; $-2.4 < -2.326$: **reject** — evidence the standard is met (p $= \Phi(-2.4) \approx 0.0082$).

**Problem 3.** $493 \pm 1.96(3) = (487.12,\ 498.88)$ — excludes 500 ✓.

**Problem 4.** Reject at 0.05; fail to reject at 0.01. Meaning: *if* $H_0$ were true, data this extreme would occur 3% of the time — a statement about the data under $H_0$, not the probability $H_0$ is true.

**Problem 5.** $H_1: p > 0.05$ (one-sided) — only exceedance triggers action. Choosing sidedness after peeking at the data inflates the false-alarm rate beyond the advertised $\alpha$ (it's choosing the test to fit the verdict).

### 5. Key Takeaway

State $H_0$ (with equality) and $H_1$ (sided by the question), fix $\alpha$, standardize the evidence, and reject only beyond the critical value — p-values measure the data's extremeness under $H_0$, and "fail to reject" is not "accept."

---

## Block Recap — Lessons 51–60

- **MAS-I (L51, 54, 57, 60):** multi-parameter MLE (normal → $\bar x$ and the $n$-divisor variance; uniform → the boundary answer $\max x_i$); confidence intervals for means ($z$ vs $t$, procedure-level interpretation), proportions (Wald), and variances (asymmetric chi-square); and the hypothesis-testing courtroom — $H_0$ with equality, sided alternatives, $\alpha$, p-values, CI duality.
- **Exam 1 (L52, 55, 58):** the normal (standardize, $\Phi$, percentiles $\mu + z_p\sigma$, closure under sums), the lognormal (take logs first; mean $e^{\mu+\sigma^2/2}$ vs median $e^\mu$), and the beta on $[0,1]$ (mean $\frac{a}{a+b}$, polynomial integrals, Bayesian prior in waiting).
- **Exam 2 (L53, 56, 59):** non-annual annuities (convert rate to payment period, then business as usual), arithmetic variation ($(Ia)$, $(Da)$, and the $P$/$Q$ decomposition), and geometric growth ($\frac{1 - ((1+g)/(1+i))^n}{i-g}$, knife-edge $\frac{nP}{1+i}$ at $g=i$).

**Next block (Lessons 61–70):** MGFs and their uses, chi-square/t/F, mixed distributions (Exam 1); yield rates, outstanding balances, amortization (Exam 2); Type I/II errors and power, tests for means and proportions (MAS-I).
