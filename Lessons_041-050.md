# Lessons 41–50: Tier 2 Rotation — Annuity Variations, Continuous Distributions, Likelihood

*Part of the 8-month Actuarial Study Plan — see `Actuarial_Curriculum_Syllabus.md`.*

---

## Lesson 41 — [Exam 2 · Financial Math] Annuities-Due: Present and Accumulated Value

**Date:** 2026-08-05

### 1. Concept Introduction

Move every payment from the end of the period to the *beginning* — rent, insurance premiums, lease payments all work this way — and the annuity-immediate becomes an **annuity-due**. Every cash flow arrives one period earlier, so every value is exactly one factor of $(1+i)$ larger. That single sentence is the whole lesson; the rest is notation and fluency.

### 2. Mathematical Foundation

**Present value** of 1 at the *start* of each of $n$ periods (times $0, 1, \ldots, n-1$):

$$\ddot{a}_{\overline{n}|} = 1 + v + \cdots + v^{n-1} = \frac{1 - v^n}{d} \qquad (d = iv, \text{ Lesson 32})$$

**Accumulated value** at time $n$:

$$\ddot{s}_{\overline{n}|} = \frac{(1+i)^n - 1}{d}$$

**Conversion identities (the practical toolkit):**

$$\ddot{a}_{\overline{n}|} = (1+i)\,a_{\overline{n}|} \qquad \ddot{s}_{\overline{n}|} = (1+i)\,s_{\overline{n}|}$$

$$\ddot{a}_{\overline{n}|} = 1 + a_{\overline{n-1}|} \qquad \text{(first payment is cash now, the rest are an immediate annuity)}$$

Most people compute the immediate version and multiply by $(1+i)$ — recommended, fewer symbols to misremember. Note the elegant division-by-$d$ forms: annuity-immediate divides by $i$ (interest at period-end), annuity-due divides by $d$ (interest at period-start). The pattern is not a coincidence.

### 3. Worked Examples

**Example 1 — PV of premiums.**
An insured pays \$500 at the *start* of each year for 8 years; $i = 5\%$. Present value?

$$a_{\overline{8}|} = \frac{1 - 1.05^{-8}}{0.05} = \frac{1 - 0.676839}{0.05} = 6.463213$$
$$\ddot{a}_{\overline{8}|} = 1.05 \times 6.463213 = 6.786374 \Rightarrow PV = 500 \times 6.786374 = \mathbf{\$3{,}393.19}$$

**Example 2 — AV of beginning-of-year savings.**
\$1,000 deposited at the start of each year for 10 years at 6%:

$$s_{\overline{10}|} = 13.180795 \quad (\text{Lesson 38}) \qquad \ddot{s}_{\overline{10}|} = 1.06 \times 13.180795 = 13.971643$$
$$AV = \mathbf{\$13{,}971.64}$$

Each deposit gets one extra year of growth versus the end-of-year saver's \$13,180.79 — a \$790.85 reward for paying early.

**Example 3 — Identity check.**
$\ddot{a}_{\overline{8}|} = 1 + a_{\overline{7}|}$? $a_{\overline{7}|} = \frac{1 - 1.05^{-7}}{0.05} = 5.786373$; $1 + 5.786373 = 6.786373$ ✓ (matches Example 1).

### 4. Practice Problems

**Problem 1.** Find the PV of \$900 at the start of each year for 5 years at 8%.

**Problem 2.** Find the AV after 6 years of \$200 deposited at the start of each year at 4%.

**Problem 3.** A 20-year lease requires \$24,000 at the start of each year; $i = 5\%$. What lump sum today is equivalent?

**Problem 4.** Verify $\ddot a_{\overline{n}|} = \frac{1 - v^n}{d}$ for $n = 8$, $i = 5\%$, using $d = i/(1+i)$.

**Problem 5.** An annuity-immediate and an annuity-due each pay \$1,000 per year for 15 years at 6%. Find the difference in their present values, two ways: (a) subtract the two PVs, (b) compute $i \cdot a_{\overline{15}|} \times 1000 / (1+i)$... or more simply, explain why the difference equals $1000 \cdot i \cdot a_{\overline{15}|}/(1+i)$ — then just compute (a).

---

### Solutions

**Problem 1.** $a_{\overline{5}|8\%} = 3.992710$; $\ddot a = 1.08 \times 3.992710 = 4.312127$; $PV = \mathbf{\$3{,}880.91}$.

**Problem 2.** $s_{\overline{6}|4\%} = \frac{1.04^6 - 1}{0.04} = 6.632975$; $\ddot s = 1.04 \times 6.632975 = 6.898294$; $AV = \mathbf{\$1{,}379.66}$.

**Problem 3.** $a_{\overline{20}|5\%} = 12.462210$; $\ddot a = 13.085321$; lump sum $= 24000 \times 13.085321 = \mathbf{\$314{,}047.70}$.

**Problem 4.** $d = 0.05/1.05 = 0.047619$; $\frac{1 - 0.676839}{0.047619} = \frac{0.323161}{0.047619} = 6.78637$ ✓.

**Problem 5.** $a_{\overline{15}|6\%} = \frac{1 - 0.417265}{0.06} = 9.712249$; due version $= 1.06 \times 9.712249 = 10.294984$. Difference $= 1000(10.294984 - 9.712249) = \mathbf{\$582.73}$ — the due annuity is worth 6% more, i.e. $0.06 \times 9712.25/1.06$ per the discount of one period... simplest view: due = immediate × 1.06, so the gap is $0.06 \times 9{,}712.25 = 582.73$. ✓

### 5. Key Takeaway

Annuity-due = annuity-immediate shifted one period earlier: multiply by $(1+i)$, or equivalently divide $1 - v^n$ by $d$ instead of $i$ — premiums and rent are due; loan payments are immediate.

---

## Lesson 42 — [MAS-I · Statistics] Point Estimation: Bias and Mean Squared Error

**Date:** 2026-08-05

### 1. Concept Introduction

Lesson 39 produced estimators; today we grade them. An estimator is a random variable (new sample → new estimate), so its quality is a property of its *distribution*: does it center on the truth (**bias**), and how far off is it typically (**mean squared error**)? The deepest lesson today: a little bias can be worth accepting if it buys a large variance reduction — an idea that returns as credibility theory, shrinkage, and regularization throughout actuarial statistics.

### 2. Mathematical Foundation

Let $\hat\theta$ estimate $\theta$.

**Bias:**

$$\text{Bias}(\hat\theta) = E[\hat\theta] - \theta \qquad (\text{unbiased} \iff \text{bias} = 0)$$

**Mean squared error, and the fundamental decomposition:**

$$\text{MSE}(\hat\theta) = E[(\hat\theta - \theta)^2] = \text{Var}(\hat\theta) + \text{Bias}(\hat\theta)^2$$

*Derivation:* add and subtract $E[\hat\theta]$ inside the square; the cross term vanishes. (Same algebra as $E[X^2] = \text{Var} + \mu^2$.)

**Standard facts:**

- $\bar X$ is unbiased for $\mu$: $E[\bar X] = \mu$, with $\text{MSE} = \sigma^2/n$.
- The $n$-divisor variance $\hat\sigma^2_n = \frac1n\sum(x_i - \bar x)^2$ is **biased low**: $E[\hat\sigma^2_n] = \frac{n-1}{n}\sigma^2$, bias $= -\sigma^2/n$. Dividing by $n-1$ (Lesson 30) removes the bias.
- **Consistency** (preview): an estimator is consistent if it converges to $\theta$ as $n \to \infty$; MSE → 0 is sufficient. The biased variance estimator is *biased but consistent* — bias $\sigma^2/n$ vanishes.

**Bias–variance tradeoff.** Between two estimators, compare **MSE**, not bias alone: a biased, low-variance estimator can beat an unbiased, noisy one.

### 3. Worked Examples

**Example 1 — MSE decomposition in action.**
Two estimators of a true mean claim rate $\theta$:
$T_1$: unbiased, $\text{Var} = 8$. $T_2$: bias $= 1$, $\text{Var} = 3$.

$$\text{MSE}(T_1) = 8 + 0 = 8 \qquad \text{MSE}(T_2) = 3 + 1 = \mathbf{4}$$

$T_2$ is *twice as accurate* in MSE despite its bias — the tradeoff, in two lines.

**Example 2 — The biased variance estimator.**
For $n = 5$ and true $\sigma^2 = 100$: $E[\hat\sigma^2_n] = \frac45 \times 100 = 80$ (bias $-20$); the $n-1$ version: $E[s^2] = 100$ (unbiased). This is precisely why Lesson 30 divided by 4, not 5.

**Example 3 — Uniform maximum.**
$X_1,\ldots,X_n \sim U[0,\theta]$; the MLE is $\hat\theta = \max X_i$ (Lesson 51). Fact: $E[\max] = \frac{n}{n+1}\theta$, so

$$\text{Bias} = -\frac{\theta}{n+1}$$

Always low — the sample maximum can never exceed $\theta$. The corrected estimator $\frac{n+1}{n}\max X_i$ is unbiased; for $n = 9$ and $\max = 4.5$: $\hat\theta_{\text{unb}} = \frac{10}{9}(4.5) = \mathbf{5.0}$.

### 4. Practice Problems

**Problem 1.** $\hat\theta_A$: bias 0, variance 12. $\hat\theta_B$: bias 2, variance 6. Which has lower MSE?

**Problem 2.** For $n = 10$ samples from a population with $\sigma^2 = 250$: compute $E[\hat\sigma^2_n]$ (the $n$-divisor version) and its bias.

**Problem 3.** An estimator has $\text{MSE} = 20$ and variance 16. Find the magnitude of its bias.

**Problem 4.** $\bar X$ from $n=25$ observations, $\sigma = 30$: find $\text{MSE}(\bar X)$. What happens to it as $n \to \infty$, and what property does that give $\bar X$?

**Problem 5.** A shrinkage estimator: $T = c\bar X$ with $0 < c < 1$, for a mean $\mu > 0$. Explain qualitatively why some $c < 1$ can beat $c = 1$ in MSE, referencing the decomposition. (This is the germ of credibility theory — MAS-I Tier 3.)

---

### Solutions

**Problem 1.** $\text{MSE}_A = 12$; $\text{MSE}_B = 6 + 4 = \mathbf{10}$ — **B wins** despite bias.

**Problem 2.** $E = \frac{9}{10}(250) = \mathbf{225}$; bias $= \mathbf{-25}$.

**Problem 3.** $\text{Bias}^2 = 20 - 16 = 4 \Rightarrow |\text{Bias}| = \mathbf{2}$.

**Problem 4.** $\text{MSE} = \text{Var} = 900/25 = \mathbf{36}$ (no bias). As $n\to\infty$, MSE → 0: $\bar X$ is **consistent**.

**Problem 5.** Shrinking multiplies the variance by $c^2$ (a big cut) while introducing bias $(c-1)\mu$ (initially small for $c$ near 1). Near $c=1$ the variance saving is first-order, the squared bias second-order, so MSE *decreases* as $c$ dips below 1 — trading a small systematic error for a large stability gain, exactly what credibility weighting does with sparse claim data.

### 5. Key Takeaway

$\text{MSE} = \text{Variance} + \text{Bias}^2$ — judge estimators by the sum, not by unbiasedness alone: a small systematic error is often a fair price for a much steadier estimate.

---

## Lesson 43 — [Exam 1 · Probability] The Uniform Distribution (Discrete and Continuous)

**Date:** 2026-08-05

### 1. Concept Introduction

The uniform distribution is the mathematics of "complete ignorance within a range": every value equally likely. A die is discrete-uniform; an accident time within a policy year, or a random number generator's output, is continuous-uniform. It's the simplest continuous distribution — which makes it the exam's favorite canvas for testing *concepts* (conditional probability, transformations, percentiles) without computational clutter.

### 2. Mathematical Foundation

**Discrete uniform on $\{1, 2, \ldots, n\}$:** $P(X = k) = 1/n$.

$$E[X] = \frac{n+1}{2} \qquad \text{Var}(X) = \frac{n^2 - 1}{12}$$

(Check with the die, $n=6$: mean 3.5, variance $35/12$ — matching Lesson 21.)

**Continuous uniform on $[a, b]$:** $f(x) = \frac{1}{b-a}$, $F(x) = \frac{x-a}{b-a}$ on $[a,b]$.

$$E[X] = \frac{a+b}{2} \qquad \text{Var}(X) = \frac{(b-a)^2}{12} \qquad \sigma = \frac{b-a}{\sqrt{12}}$$

**Probability = length:** $P(c \le X \le d) = \frac{d - c}{b - a}$ for $[c,d] \subseteq [a,b]$.

**Conditioning stays uniform:** given $X > c$, the conditional distribution is uniform on $[c, b]$ — sub-interval logic, no integrals needed.

**Percentiles are linear:** $x_p = a + p(b-a)$.

### 3. Worked Examples

**Example 1 — Loss uniform on a band.**
A loss is uniform on $[100, 500]$.

$$E[X] = 300 \qquad \text{Var} = \frac{400^2}{12} \approx 13{,}333 \qquad \sigma \approx 115.47$$
$$P(X > 400) = \frac{100}{400} = \mathbf{0.25}$$

**Example 2 — Conditional uniform.**
Same loss, given it exceeds 200: uniform on $[200, 500]$, so

$$P(X > 400 \mid X > 200) = \frac{100}{300} = \mathbf{1/3} \qquad E[X \mid X > 200] = \frac{200+500}{2} = \mathbf{350}$$

(Note: *not* memoryless — $P(X > 400 \mid X > 200) = 1/3 \neq P(X > 300) = 1/2$. Only the exponential forgets.)

**Example 3 — Accident timing.**
An accident occurs at a uniform time in a policy year, $U[0, 12]$ months. Probability it happens in Q4 (months 9–12): $3/12 = \mathbf{0.25}$. The 90th percentile of the accident date: $0 + 0.9 \times 12 = \mathbf{10.8}$ months.

### 4. Practice Problems

**Problem 1.** Waiting time uniform on $[0, 60]$ minutes: find $P(10 < X < 25)$, $E[X]$, and $\sigma$.

**Problem 2.** Discrete uniform on $\{1, \ldots, 10\}$: find the mean and variance.

**Problem 3.** $X \sim U[0, 1000]$ with a \$200 deductible: find the probability the insurer pays nothing, and $E[X \mid X > 200]$.

**Problem 4.** For $U[a, b]$ with mean 50 and variance 75: find $a$ and $b$.

**Problem 5.** $X \sim U[0,1]$. Find $P(X^2 < 0.25)$ — and notice what transformation trick you just used (Lesson 76 formalizes it).

---

### Solutions

**Problem 1.** $15/60 = \mathbf{0.25}$; $E[X] = \mathbf{30}$; $\sigma = 60/\sqrt{12} \approx \mathbf{17.32}$.

**Problem 2.** Mean $= \mathbf{5.5}$; Var $= \frac{99}{12} = \mathbf{8.25}$.

**Problem 3.** $P(X \le 200) = \mathbf{0.2}$; given $X > 200$: uniform on $[200,1000]$, so $E = \mathbf{600}$.

**Problem 4.** $\frac{a+b}{2} = 50$; $\frac{(b-a)^2}{12} = 75 \Rightarrow b - a = 30$. So $a = \mathbf{35}$, $b = \mathbf{65}$.

**Problem 5.** $P(X^2 < 0.25) = P(X < 0.5) = \mathbf{0.5}$ — pushing the event through the (monotone) square root turned a question about $X^2$ into a question about $X$.

### 5. Key Takeaway

Uniform means probability = length over total length, mean = midpoint, variance = $\frac{(b-a)^2}{12}$; conditioning restricts to a sub-interval (still uniform) — but it is *not* memoryless.

---

## Lesson 44 — [Exam 2 · Financial Math] Deferred Annuities

**Date:** 2026-08-05

### 1. Concept Introduction

A pension bought at 45 that starts paying at 65; a settlement negotiated today with payments starting in five years — annuities that begin *after* a waiting period are **deferred annuities**. No new mathematics is needed: value the annuity as of when it starts, then discount that value back through the deferral period. The skill is bookkeeping — pinning down exactly *when* the first payment lands.

### 2. Mathematical Foundation

**Notation.** An annuity-immediate of 1 per year, deferred $m$ years, paying at times $m+1, m+2, \ldots, m+n$:

$${}_{m|}a_{\overline{n}|} = v^m \, a_{\overline{n}|}$$

**Equivalent difference form:**

$${}_{m|}a_{\overline{n}|} = a_{\overline{m+n}|} - a_{\overline{m}|}$$

(An annuity running years 1 through $m+n$, minus the years you don't get.) Both forms give identical numbers; the difference form is handy when tables of $a_{\overline{n}|}$ are available.

**Timing traps (read twice):**
- "Deferred $m$ years, annuity-immediate" → first payment at $m + 1$.
- "First payment at time $k$" (immediate structure) → deferral $m = k - 1$: ${}_{k-1|}a_{\overline{n}|}$.
- Deferred annuity-*due* with first payment at time $m$: $v^m \ddot{a}_{\overline{n}|}$.

A deferred annuity-due with first payment at $m+1$ equals a deferred-immediate with the same first payment date — when in doubt, ignore labels and list the actual payment dates.

### 3. Worked Examples

**Example 1 — Basic deferral.**
Payments of \$2,000 per year for 10 years, first payment at the end of year 6; $i = 5\%$. (First payment at $t=6$ → deferral $m = 5$.)

$$a_{\overline{10}|} = 7.721735 \qquad v^5 = 1.05^{-5} = 0.783526$$
$$PV = 2000 \times 0.783526 \times 7.721735 = 2000 \times 6.050180 = \mathbf{\$12{,}100.36}$$

**Check via differences:** $a_{\overline{15}|} - a_{\overline{5}|} = 10.379658 - 4.329477 = 6.050181$ ✓

**Example 2 — Retirement funding.**
Value today (age 55) of \$5,000 per year for 10 years, first payment at the end of the year the person turns 66 (i.e., time 11, so $m = 10$); $i = 6\%$:

$$PV = 5000 \times v^{10} \times a_{\overline{10}|} = 5000 \times 0.558395 \times 7.360087 = 5000 \times 4.109839 = \mathbf{\$20{,}549.19}$$

**Example 3 — Funding a deferred annuity with level deposits.**
Suppose the person in Example 2 funds that benefit with level deposits at the end of each of the next 10 years. Deposit $D$ satisfies $D\,a_{\overline{10}|} = 20{,}549.19$:

$$D = \frac{20{,}549.19}{7.360087} = \mathbf{\$2{,}792.00}$$

Ten deposits of \$2,792 today-through-year-10 purchase ten payments of \$5,000 in years 11–20 — the entire architecture of pension funding in one line.

### 4. Practice Problems

**Problem 1.** Find the PV of \$1,000 per year for 8 years, first payment at the end of year 4, at $i = 6\%$.

**Problem 2.** Recompute Problem 1 with the difference form and confirm.

**Problem 3.** A deferred annuity-due pays \$3,000 at the *start* of each year for 5 years, first payment exactly 7 years from now; $i = 4\%$. Find the PV.

**Problem 4.** What single deposit today funds \$10,000 per year for 15 years with the first payment at the end of year 11, at 5%?

**Problem 5.** In Example 1, suppose the buyer instead wants the same \$12,100.36 of value delivered as an annuity starting immediately (first payment at $t=1$) for 10 years at 5%. What annual payment do they get, and why is it less than \$2,000?

---

### Solutions

**Problem 1.** $m = 3$: $PV = 1000 \times 1.06^{-3} \times a_{\overline{8}|6\%} = 1000 \times 0.839619 \times 6.209794 = \mathbf{\$5{,}213.88}$.

**Problem 2.** $a_{\overline{11}|} - a_{\overline{3}|} = 7.886875 - 2.673012 = 5.213863$ → $\mathbf{\$5{,}213.86}$ ✓ (rounding pennies).

**Problem 3.** First payment at $t = 7$ (due structure): $PV = 3000 \times v^7 \times \ddot a_{\overline{5}|}$. $\ddot a_{\overline{5}|4\%} = 1.04 \times 4.451822 = 4.629895$; $v^7 = 0.759918$; $PV = 3000 \times 3.518378 = \mathbf{\$10{,}555.13}$.

**Problem 4.** $10000 \times v^{10} \times a_{\overline{15}|5\%} = 10000 \times 0.613913 \times 10.379658 = 10000 \times 6.372215 = \mathbf{\$63{,}722.15}$.

**Problem 5.** $P = 12{,}100.36 / 7.721735 = \mathbf{\$1{,}567.05}$. Less than \$2,000 because payments arriving *sooner* are individually more valuable — the same pot funds a smaller payment when the stream starts now instead of after a 5-year deferral (during which the pot would have compounded).

### 5. Key Takeaway

Deferred annuity = discount the whole block: ${}_{m|}a_{\overline{n}|} = v^m a_{\overline{n}|} = a_{\overline{m+n}|} - a_{\overline{m}|}$ — and always convert word problems to a list of actual payment dates before touching a formula.

---

## Lesson 45 — [MAS-I · Statistics] Likelihood Functions

**Date:** 2026-08-05

### 1. Concept Introduction

The **likelihood function** is the most important object in statistical inference. Flip the roles in a density: instead of "given the parameter, how probable is this data?", ask "given this *observed* data, how plausible is each parameter value?" Same formula, different variable. Everything ahead — maximum likelihood (Lessons 48, 51), likelihood ratio tests, Bayesian posteriors, GLMs — is built on this one reversal of perspective.

### 2. Mathematical Foundation

**Definition.** Data $x_1, \ldots, x_n$ observed i.i.d. from a model with density/PMF $f(x; \theta)$:

$$L(\theta) = \prod_{i=1}^n f(x_i; \theta)$$

- The data are **fixed** (they happened); $\theta$ is the variable.
- $L(\theta)$ is *not* a probability distribution over $\theta$ — it needn't integrate to 1. Only likelihood *ratios* carry meaning: $L(\theta_1)/L(\theta_2) = 3$ means the data are 3× more probable under $\theta_1$.

**Log-likelihood.** Products are miserable to differentiate; sums are pleasant:

$$\ell(\theta) = \ln L(\theta) = \sum_{i=1}^n \ln f(x_i; \theta)$$

Since $\ln$ is increasing, $L$ and $\ell$ peak at the same $\theta$ — so we always work with $\ell$.

**Multiplicative constants don't matter.** Factors free of $\theta$ (like $\prod 1/x_i!$ in a Poisson likelihood) shift $\ell$ by a constant and never affect comparisons or maximization — drop them freely.

### 3. Worked Examples

**Example 1 — Exponential likelihood.**
Claim waiting times $\{1, 3\}$ (years), model Exponential with rate $\lambda$: $f(x;\lambda) = \lambda e^{-\lambda x}$.

$$L(\lambda) = \lambda e^{-\lambda \cdot 1} \times \lambda e^{-\lambda \cdot 3} = \lambda^2 e^{-4\lambda} \qquad \ell(\lambda) = 2\ln\lambda - 4\lambda$$

Tabulate: $L(0.25) = 0.0625\,e^{-1} = 0.0230$; $L(0.5) = 0.25\,e^{-2} = 0.0338$; $L(1) = e^{-4} = 0.0183$.
The data "prefer" $\lambda = 0.5$ among these — Lesson 48 shows 0.5 is exactly the peak.

**Example 2 — Bernoulli likelihood.**
10 policies, 7 renewed: model renewals as Bernoulli($p$).

$$L(p) = p^7(1-p)^3 \qquad \ell(p) = 7\ln p + 3\ln(1-p)$$

Compare $p = 0.5$ vs $p = 0.7$: $\ell(0.5) = 10\ln 0.5 = -6.931$; $\ell(0.7) = 7\ln 0.7 + 3\ln 0.3 = -2.497 - 3.612 = -6.109$. The likelihood ratio $e^{-6.109+6.931} = e^{0.822} \approx 2.28$: the data are about 2.3× more probable under $p = 0.7$.

**Example 3 — Poisson likelihood (dropping constants).**
Claim counts $\{2, 0, 1\}$, Poisson($\lambda$):

$$L(\lambda) = \frac{e^{-\lambda}\lambda^2}{2!}\cdot e^{-\lambda} \cdot \frac{e^{-\lambda}\lambda}{1!} \propto e^{-3\lambda}\lambda^{3} \qquad \ell(\lambda) = 3\ln\lambda - 3\lambda + \text{const}$$

The $1/2!$ is $\theta$-free — discarded without loss. (Peak at $\lambda = 1 = \bar x$, as Lesson 48 will confirm.)

### 4. Practice Problems

**Problem 1.** Data $\{2, 5\}$ from Exponential(rate $\lambda$). Write $L(\lambda)$ and $\ell(\lambda)$.

**Problem 2.** For Problem 1, compare $\ell(0.2)$ and $\ell(0.4)$: which rate do the data favor?

**Problem 3.** 20 policies, 3 lapses, Bernoulli($q$) lapse model. Write $\ell(q)$ and evaluate the likelihood ratio $L(0.15)/L(0.30)$.

**Problem 4.** Counts $\{1, 1, 4\}$ from Poisson($\lambda$): write $\ell(\lambda)$ up to a constant.

**Problem 5.** Explain in one or two sentences why multiplying $L(\theta)$ by 1000 changes nothing statistically.

---

### Solutions

**Problem 1.** $L = \lambda^2 e^{-7\lambda}$; $\ell = 2\ln\lambda - 7\lambda$.

**Problem 2.** $\ell(0.2) = 2\ln 0.2 - 1.4 = -3.219 - 1.4 = -4.619$; $\ell(0.4) = 2\ln 0.4 - 2.8 = -1.833 - 2.8 = -4.633$. **$\lambda = 0.2$** edges it (the peak, $2/7 \approx 0.286$, lies between them).

**Problem 3.** $\ell(q) = 3\ln q + 17\ln(1-q)$. $\ell(0.15) = 3(-1.897) + 17(-0.163) = -5.691 - 2.763 = -8.454$; $\ell(0.30) = 3(-1.204) + 17(-0.357) = -3.612 - 6.063 = -9.675$. Ratio $= e^{1.221} \approx \mathbf{3.39}$ in favor of $q = 0.15$.

**Problem 4.** $\ell(\lambda) = 6\ln\lambda - 3\lambda + \text{const}$ (since $\sum x_i = 6$, $n = 3$).

**Problem 5.** Only ratios and the location of the maximum matter; a constant multiple shifts $\ell$ by a constant, leaving every comparison and every argmax unchanged.

### 5. Key Takeaway

$L(\theta) = \prod f(x_i;\theta)$ read as a function of $\theta$ with data fixed; take logs, drop $\theta$-free constants, and compare heights — the parameter that makes the observed data most probable is the one the data support.

---

## Lesson 46 — [Exam 1 · Probability] The Exponential Distribution and Memorylessness

**Date:** 2026-08-05

### 1. Concept Introduction

The exponential distribution is Exam 1's single most-tested continuous distribution: the waiting time in a Poisson process (Lesson 40), the simplest lifetime model, the default claim-severity example. Its superpower — **memorylessness** — makes conditional probabilities trivial where any other distribution demands integration. You've met pieces of it repeatedly; today consolidates everything in one place.

### 2. Mathematical Foundation

**Two parameterizations (be bilingual):**

- Rate $\lambda$: $f(x) = \lambda e^{-\lambda x}$, mean $1/\lambda$.
- Mean $\theta$: $f(x) = \frac{1}{\theta}e^{-x/\theta}$, mean $\theta$. (Common in loss modeling; $\theta = 1/\lambda$.)

**The essential trio** (all for $x \ge 0$):

$$S(x) = e^{-\lambda x} \qquad F(x) = 1 - e^{-\lambda x} \qquad E[X] = \frac1\lambda, \quad \text{Var}(X) = \frac{1}{\lambda^2}$$

SD = mean, always (CV = 1: the exponential's fingerprint in data).

**Memorylessness:**

$$P(X > s + t \mid X > s) = \frac{e^{-\lambda(s+t)}}{e^{-\lambda s}} = e^{-\lambda t} = P(X > t)$$

A used component is statistically as good as new; a policy that has run claim-free carries no momentum. The exponential is the *only* continuous distribution with this property (its discrete twin: the geometric, Lesson 28).

**Percentiles:** $x_p = -\frac{\ln(1-p)}{\lambda} = \theta \ln\frac{1}{1-p}$. In particular the median is $\theta \ln 2 \approx 0.693\,\theta$ — well below the mean (right skew).

**Minimum of independent exponentials:**

$$\min(X_1, X_2) \sim \text{Exponential}(\lambda_1 + \lambda_2)$$

*(Proof: $P(\min > t) = e^{-\lambda_1 t}e^{-\lambda_2 t}$.)* First-failure and first-claim problems collapse to a single exponential.

### 3. Worked Examples

**Example 1 — Tail and conditional tail.**
Claim severity is exponential with mean \$500.

$$P(X > 1000) = e^{-1000/500} = e^{-2} \approx \mathbf{0.1353}$$
$$P(X > 1500 \mid X > 500) = P(X > 1000) = e^{-2} \approx \mathbf{0.1353} \quad (\text{memorylessness — no integral})$$

**Example 2 — Median vs. mean.**
Same distribution: median $= 500\ln 2 \approx \mathbf{\$346.57}$. Half of claims are below \$347, yet the mean is \$500 — the long right tail pulls the average up. (Lesson 27's mean-vs-median diagnostic, now in closed form.)

**Example 3 — First failure of two machines.**
Machine lifetimes: exponential with means 1,000 and 500 hours ($\lambda = 0.001, 0.002$). Time to first failure $\sim$ Exp$(0.003)$: mean $\mathbf{333.3}$ hours, and

$$P(\min > 400) = e^{-0.003 \times 400} = e^{-1.2} \approx \mathbf{0.3012}$$

### 4. Practice Problems

**Problem 1.** $X \sim$ Exp(mean 2000). Find $P(X > 3000)$, the median, and the 90th percentile.

**Problem 2.** Given $X > 1000$ (same $X$): find $P(X > 4000 \mid X > 1000)$.

**Problem 3.** Lifetimes of two independent components are exponential with means 400 and 600. Find the distribution of the first failure time, its mean, and $P(\text{first failure} < 120)$.

**Problem 4.** A claim severity has CV = 1 and mean \$800; assuming exponential, find $P(500 < X < 1500)$.

**Problem 5.** Show that for the exponential, $E[X \mid X > d] = d + \theta$ (the "mean residual life" is constant). What does this say about deductibles on exponential losses?

---

### Solutions

**Problem 1.** $P(X>3000) = e^{-1.5} \approx \mathbf{0.2231}$; median $= 2000\ln2 \approx \mathbf{1386.29}$; $x_{0.9} = 2000\ln10 \approx \mathbf{4605.17}$.

**Problem 2.** $= P(X > 3000) = e^{-1.5} \approx \mathbf{0.2231}$.

**Problem 3.** Rates $\frac{1}{400} + \frac{1}{600} = \frac{1}{240}$: Exp(mean **240**). $P(\min < 120) = 1 - e^{-0.5} \approx \mathbf{0.3935}$.

**Problem 4.** $e^{-500/800} - e^{-1500/800} = e^{-0.625} - e^{-1.875} \approx 0.5353 - 0.1534 = \mathbf{0.3819}$.

**Problem 5.** $E[X \mid X > d] = d + E[X - d \mid X > d]$, and by memorylessness the excess $X - d$ given survival past $d$ is again Exp($\theta$): $E = d + \theta$. Consequence: under an exponential model, the *expected excess claim above any deductible* is always $\theta$ — raising the deductible never changes the expected overshoot (it changes only how often you pay — a fact used constantly in Lessons 15-style deductible pricing).

### 5. Key Takeaway

Exponential: $S(x) = e^{-x/\theta}$, mean = SD = $\theta$, median $= 0.693\theta$, minima stay exponential with added rates — and memorylessness turns conditional tails into plain tails.

---

## Lesson 47 — [Exam 2 · Financial Math] Annuities with Level Continuous Payments

**Date:** 2026-08-05

### 1. Concept Introduction

Imagine payments arriving not yearly or monthly but as a continuous stream — dollars flowing like water at a constant annual *rate*. This is the **continuous annuity**: partly a modeling idealization (premium income spread across a year), partly a stepping stone (its formulas are the calculus-clean limits of the discrete ones, with the force of interest $\delta$ replacing $i$). If you can integrate $e^{-\delta t}$ — Lesson 8 — today is easy.

### 2. Mathematical Foundation

**Present value** of a continuous payment stream at rate 1 per year for $n$ years, constant force $\delta$ (equivalently $i = e^\delta - 1$):

$$\bar{a}_{\overline{n}|} = \int_0^n e^{-\delta t}\,dt = \frac{1 - e^{-\delta n}}{\delta} = \frac{1 - v^n}{\delta}$$

**Accumulated value** at time $n$:

$$\bar{s}_{\overline{n}|} = \int_0^n e^{\delta(n-t)}\,dt = \frac{(1+i)^n - 1}{\delta}$$

**The family portrait** (same numerator, different denominators):

$$a_{\overline{n}|} = \frac{1 - v^n}{i} \qquad \ddot{a}_{\overline{n}|} = \frac{1 - v^n}{d} \qquad \bar{a}_{\overline{n}|} = \frac{1 - v^n}{\delta}$$

Since $d < \delta < i$, we get $a_{\overline{n}|} < \bar{a}_{\overline{n}|} < \ddot{a}_{\overline{n}|}$: continuous payments arrive "on average mid-period" — worth more than end-of-period, less than start-of-period. Handy conversion: $\bar a_{\overline{n}|} = \frac{i}{\delta}\,a_{\overline{n}|}$.

**Varying force:** for general $\delta_t$, discount each instant by $\exp(-\int_0^t \delta_s ds)$ and integrate — Lesson 29's machinery under an integral sign. (Tier 3 develops this further.)

### 3. Worked Examples

**Example 1 — PV of a continuous stream.**
Premiums flow in continuously at \$1,000/year for 10 years; $i = 6\%$, so $\delta = \ln 1.06 = 0.058269$.

$$\bar{a}_{\overline{10}|} = \frac{1 - 1.06^{-10}}{0.058269} = \frac{0.441605}{0.058269} = 7.578726 \Rightarrow PV = \mathbf{\$7{,}578.73}$$

Compare the sandwich: $a_{\overline{10}|} = 7.360$ < $\bar a = 7.579$ < $\ddot a = 7.802$ ✓.

**Example 2 — AV of continuous contributions.**
Same stream, accumulated to time 10:

$$\bar{s}_{\overline{10}|} = \frac{1.06^{10} - 1}{0.058269} = \frac{0.790847}{0.058269} = 13.572317 \Rightarrow AV = \mathbf{\$13{,}572.32}$$

(Between $s_{\overline{10}|} = 13{,}180.79$ and $\ddot s_{\overline{10}|} = 13{,}971.64$, as it must be.)

**Example 3 — Working directly with $\delta$.**
At $\delta = 0.05$, the PV of a \$2,000/year continuous stream for 5 years:

$$\bar a_{\overline{5}|} = \frac{1 - e^{-0.25}}{0.05} = \frac{0.221199}{0.05} = 4.423985 \Rightarrow PV = \mathbf{\$8{,}847.97}$$

### 4. Practice Problems

**Problem 1.** At $\delta = 0.05$, find the AV at time 5 of the \$2,000/year stream in Example 3.

**Problem 2.** Find $\bar a_{\overline{20}|}$ at $i = 5\%$, and compare it with $a_{\overline{20}|} = 12.4622$.

**Problem 3.** A settlement pays out continuously at \$36,000/year for 3 years; $\delta = 0.04$. Find the PV.

**Problem 4.** Verify $\bar a_{\overline{10}|} = \frac{i}{\delta} a_{\overline{10}|}$ numerically at $i = 6\%$.

**Problem 5.** As $n \to \infty$, what is $\bar a_{\overline{\infty}|}$ at force $\delta$? Interpret — and connect to Lesson 10's continuous perpetuity integral.

---

### Solutions

**Problem 1.** $\bar s_{\overline{5}|} = \frac{e^{0.25} - 1}{0.05} = \frac{0.284025}{0.05} = 5.680508$; $AV = \mathbf{\$11{,}361.02}$.

**Problem 2.** $\delta = \ln 1.05 = 0.048790$; $\bar a = \frac{1 - 0.376889}{0.048790} = \frac{0.623111}{0.048790} = \mathbf{12.7713}$ — about 2.5% above the immediate version, the value of receiving cash mid-period on average.

**Problem 3.** $\bar a_{\overline{3}|} = \frac{1 - e^{-0.12}}{0.04} = \frac{0.113080}{0.04} = 2.827002$; $PV = 36000 \times 2.827002 = \mathbf{\$101{,}772.06}$.

**Problem 4.** $\frac{0.06}{0.058269} \times 7.360087 = 1.029707 \times 7.360087 = 7.578726$ ✓ (matches Example 1).

**Problem 5.** $\bar a_{\overline{\infty}|} = \int_0^\infty e^{-\delta t}dt = \mathbf{1/\delta}$ — the continuous perpetuity: precisely Lesson 10's improper integral $\int_0^\infty 500e^{-0.04t}dt = 500/0.04$, now in annuity clothing.

### 5. Key Takeaway

Continuous annuities swap $i$ for $\delta$: $\bar a_{\overline{n}|} = \frac{1 - v^n}{\delta}$, $\bar s_{\overline{n}|} = \frac{(1+i)^n - 1}{\delta}$, sandwiched between the immediate and due versions — one integral, three denominators, one family.

---

## Lesson 48 — [MAS-I · Statistics] Maximum Likelihood Estimation: Single Parameter

**Date:** 2026-08-05

### 1. Concept Introduction

Lesson 45 built the likelihood function; today we climb to its peak. The **maximum likelihood estimator (MLE)** is the parameter value making the observed data most probable — the single most important estimation method in statistics, and the workhorse of actuarial model fitting (loss distributions, GLMs, survival models all run on it). For one parameter, the recipe is pure Lesson 7 calculus: differentiate the log-likelihood, set to zero, solve.

### 2. Mathematical Foundation

**The recipe:**
1. Write $\ell(\theta) = \sum \ln f(x_i; \theta)$.
2. Solve the *score equation* $\ell'(\theta) = 0$.
3. Confirm a maximum ($\ell'' < 0$, or endpoint logic).

**The classics, derived once and remembered forever:**

**Exponential (rate $\lambda$):** $\ell = n\ln\lambda - \lambda\sum x_i$; $\ell' = \frac n\lambda - \sum x_i = 0$:

$$\hat\lambda = \frac{n}{\sum x_i} = \frac{1}{\bar x} \qquad (\text{equivalently } \hat\theta_{\text{mean}} = \bar x)$$

**Poisson:** $\ell = -n\lambda + \left(\sum x_i\right)\ln\lambda + \text{const}$; $\ell' = -n + \frac{\sum x_i}{\lambda} = 0$:

$$\hat\lambda = \bar x$$

**Bernoulli/Binomial:** $\ell = (\sum x_i)\ln p + (n - \sum x_i)\ln(1-p)$:

$$\hat p = \bar x \quad (\text{sample proportion})$$

**Invariance property (free bonus):** if $\hat\theta$ is the MLE of $\theta$, then $g(\hat\theta)$ is the MLE of $g(\theta)$ — plug the MLE into any function (a survival probability, a percentile) and the result is that quantity's MLE.

**MLE vs MoM:** here they coincide (mean-matching models). They part ways when the likelihood uses information beyond the mean — Lesson 51's uniform example makes the difference vivid.

### 3. Worked Examples

**Example 1 — Exponential, completing Lesson 45.**
Data $\{1, 3\}$: $\ell(\lambda) = 2\ln\lambda - 4\lambda$, $\ell'(\lambda) = \frac2\lambda - 4 = 0 \Rightarrow \hat\lambda = \mathbf{0.5}$. ($\ell'' = -2/\lambda^2 < 0$ ✓ — the tabulated preference for 0.5 was the peak.)

**Example 2 — Poisson claim counts.**
Counts over 6 policy-years: $\{0, 1, 0, 2, 1, 2\}$; $\sum x = 6$, $n = 6$:

$$\hat\lambda = \bar x = \mathbf{1.0 \text{ claims/year}}$$

**Example 3 — Invariance at work.**
Severity data give exponential MLE $\hat\theta = \bar x = 5{,}000$ (Lesson 39's data). The MLE of $P(X > 10{,}000)$ is

$$\widehat{S(10{,}000)} = e^{-10000/5000} = e^{-2} \approx \mathbf{0.1353}$$

No new optimization — invariance hands it over.

### 4. Practice Problems

**Problem 1.** Data $\{2, 5\}$ from Exponential(rate $\lambda$) (Lesson 45, Problem 1). Find $\hat\lambda$ by solving the score equation.

**Problem 2.** 20 policies, 3 lapses: find the MLE of the lapse rate $q$, and check it against your Lesson 45 Problem 3 comparison.

**Problem 3.** Poisson counts $\{1, 1, 4\}$: find $\hat\lambda$ and the MLE of $P(X = 0) = e^{-\lambda}$.

**Problem 4.** For the exponential model with data mean $\bar x = 800$: find the MLE of the *median* claim.

**Problem 5.** A sample of $n$ waiting times from Exp($\lambda$) has $\ell(\lambda) = n\ln\lambda - \lambda n\bar x$. Show $\ell''(\hat\lambda) < 0$, confirming the critical point is a maximum.

---

### Solutions

**Problem 1.** $\ell' = \frac2\lambda - 7 = 0 \Rightarrow \hat\lambda = \mathbf{2/7 \approx 0.2857}$ — between the 0.2 and 0.4 we compared in Lesson 45, nearer 0.2, matching the tabulated preference.

**Problem 2.** $\hat q = 3/20 = \mathbf{0.15}$ — exactly the value the likelihood ratio favored 3.4-to-1 over 0.30.

**Problem 3.** $\hat\lambda = 6/3 = \mathbf{2}$; by invariance $\widehat{P(X=0)} = e^{-2} \approx \mathbf{0.1353}$.

**Problem 4.** Median $= \theta\ln2$; MLE $= 800\ln 2 \approx \mathbf{554.52}$ (invariance again).

**Problem 5.** $\ell''(\lambda) = -n/\lambda^2 < 0$ for all $\lambda > 0$ — the log-likelihood is globally concave; the critical point is the unique maximum.

### 5. Key Takeaway

Differentiate the log-likelihood, set to zero: exponential/Poisson/Bernoulli all give "match the sample mean," and invariance lets you convert $\hat\theta$ into the MLE of any derived quantity — survival probabilities, percentiles, premiums — by direct substitution.

---

## Lesson 49 — [Exam 1 · Probability] The Gamma Distribution

**Date:** 2026-08-05

### 1. Concept Introduction

Stack $\alpha$ independent exponential waits end to end — the time until the $\alpha$-th claim in a Poisson process, a repair requiring several exponential stages — and you get the **gamma distribution**. It generalizes the exponential exactly as the negative binomial generalized the geometric (a parallel worth savoring: Lesson 31's discrete story, retold in continuous time). It's also a flexible severity model in its own right, and the chi-square of Lesson 67 is a special case.

### 2. Mathematical Foundation

**PDF** (shape $\alpha > 0$, scale $\theta > 0$):

$$f(x) = \frac{x^{\alpha-1} e^{-x/\theta}}{\Gamma(\alpha)\,\theta^{\alpha}}, \qquad x > 0$$

where $\Gamma(\alpha) = \int_0^\infty t^{\alpha-1}e^{-t}dt$, with $\Gamma(\alpha) = (\alpha-1)!$ for integer $\alpha$ and $\Gamma(\alpha+1) = \alpha\Gamma(\alpha)$ generally.

**Moments:**

$$E[X] = \alpha\theta \qquad \text{Var}(X) = \alpha\theta^2 \qquad \text{CV} = \frac{1}{\sqrt\alpha}$$

**Special cases:**
- $\alpha = 1$: exponential($\theta$).
- Integer $\alpha$ (the **Erlang** case): sum of $\alpha$ i.i.d. exponentials with mean $\theta$ — hence the time to the $\alpha$-th event in a Poisson process with rate $1/\theta$.
- $\alpha = n/2, \theta = 2$: chi-square with $n$ degrees of freedom (Lesson 67).

**Erlang tail formula** (integer $\alpha$ — Poisson in disguise): the $\alpha$-th event takes longer than $x$ iff fewer than $\alpha$ events occur by time $x$:

$$P(X > x) = \sum_{k=0}^{\alpha-1} \frac{e^{-x/\theta}(x/\theta)^k}{k!}$$

This converts gamma tail probabilities into short Poisson sums — the single most useful gamma trick on Exam 1.

**Shape gallery:** $\alpha < 1$: spiked at 0; $\alpha = 1$: exponential decay; $\alpha$ large: increasingly symmetric, approaching normal (CLT — it's a sum!).

### 3. Worked Examples

**Example 1 — Multi-stage claim.**
A claim settles in 3 sequential stages, each exponential with mean \$500-equivalent time... let's keep it in time: each stage exponential with mean 500 hours, independent. Total time $X \sim$ Gamma($\alpha = 3, \theta = 500$):

$$E[X] = 1500 \qquad \text{Var}(X) = 3(500)^2 = 750{,}000 \qquad \sigma \approx \mathbf{866.03}$$

**Example 2 — Erlang tail.**
Probability the settlement takes more than 2,000 hours: $x/\theta = 4$, $\alpha = 3$:

$$P(X > 2000) = e^{-4}\left(1 + 4 + \frac{16}{2}\right) = 13e^{-4} \approx \mathbf{0.2381}$$

**Example 3 — Identifying a gamma from moments.**
A severity distribution has mean 4 and variance 8 (Lesson 39's data). As a gamma: $\alpha\theta = 4$, $\alpha\theta^2 = 8 \Rightarrow \theta = 2, \alpha = 2$. Its CV: $1/\sqrt2 \approx 0.707$ — less skewed than an exponential (CV 1); two stages of randomness average out somewhat.

### 4. Practice Problems

**Problem 1.** $X \sim$ Gamma($\alpha = 2, \theta = 1000$). Find the mean, variance, and SD.

**Problem 2.** For Problem 1's $X$ (Erlang, $\alpha = 2$): compute $P(X > 3000)$.

**Problem 3.** Claims arrive as a Poisson process at 2 per year. Find the mean and variance of the waiting time until the 5th claim, and name its distribution.

**Problem 4.** A gamma severity has mean 6 and CV $= 1/2$. Find $\alpha$ and $\theta$.

**Problem 5.** Using the Erlang tail formula with $\alpha = 1$, confirm it reduces to the exponential survival function.

---

### Solutions

**Problem 1.** Mean $= \mathbf{2000}$; Var $= 2 \times 10^6$; SD $\approx \mathbf{1414.21}$.

**Problem 2.** $x/\theta = 3$: $P = e^{-3}(1 + 3) = 4e^{-3} \approx \mathbf{0.1991}$.

**Problem 3.** Gamma($\alpha = 5, \theta = 1/2$) years — Erlang: mean $= \mathbf{2.5}$ years, variance $= 5 \times 0.25 = \mathbf{1.25}$.

**Problem 4.** CV $= 1/\sqrt\alpha = 1/2 \Rightarrow \alpha = \mathbf{4}$; $\theta = 6/4 = \mathbf{1.5}$.

**Problem 5.** $\alpha = 1$: $P(X > x) = \sum_{k=0}^{0} e^{-x/\theta}(x/\theta)^k/k! = e^{-x/\theta}$ ✓ — the exponential tail.

### 5. Key Takeaway

Gamma($\alpha, \theta$) = $\alpha$ exponential stages: mean $\alpha\theta$, variance $\alpha\theta^2$, CV $1/\sqrt\alpha$ — and for integer $\alpha$, convert tails to Poisson sums with $P(X>x) = \sum_{k<\alpha} e^{-x/\theta}(x/\theta)^k/k!$.

---

## Lesson 50 — [Exam 2 · Financial Math] Perpetuities

**Date:** 2026-08-05

### 1. Concept Introduction

Let an annuity run forever — university endowments, preferred stock dividends, British consols (the original perpetual bonds) — and the algebra *simplifies*: as $n \to \infty$, $v^n \to 0$ and the annuity factor collapses to a single division. Perpetuities are also the secret skeleton of many finite-annuity tricks: a finite annuity is one perpetuity minus a deferred one.

### 2. Mathematical Foundation

**Perpetuity-immediate** (1 per year forever, first payment in one year):

$$a_{\overline{\infty}|} = \lim_{n\to\infty} \frac{1 - v^n}{i} = \frac{1}{i}$$

Sanity check: with \$$\frac1i$ invested at rate $i$, the interest thrown off each year is exactly \$1, forever, principal untouched — a perpetuity *is* pure interest income.

**Perpetuity-due** (first payment now): $\ddot a_{\overline{\infty}|} = \frac{1}{d} = \frac{1+i}{i} = 1 + \frac1i$.

**Deferred perpetuity** (first payment at time $m+1$): $v^m/i$.

**Growing (geometric) perpetuity** — payments $1, (1+g), (1+g)^2, \ldots$ at times $1, 2, 3, \ldots$, with $g < i$:

$$PV = \frac{1}{i - g}$$

*(Geometric series with ratio $\frac{1+g}{1+i} < 1$; this is finance's "Gordon growth model.")* If $g \ge i$, the series diverges — no finite price.

**Finite = perpetuity − deferred perpetuity:**

$$a_{\overline{n}|} = \frac1i - \frac{v^n}{i}$$

— which is just the standard formula rearranged, but as a *picture* (all payments forever, minus the ones after $n$) it unlocks many problems instantly.

### 3. Worked Examples

**Example 1 — Endowment.**
A university wants \$50,000 per year forever, first payment in one year, at $i = 5\%$:

$$PV = \frac{50{,}000}{0.05} = \mathbf{\$1{,}000{,}000}$$

**Example 2 — Growing perpetuity.**
A perpetuity pays \$100 in one year, growing 2% annually thereafter; $i = 6\%$:

$$PV = \frac{100}{0.06 - 0.02} = \mathbf{\$2{,}500}$$

(Growth eats two-thirds of the discounting power: a level \$100 perpetuity would cost only \$1,667.)

**Example 3 — Deferred perpetuity.**
Payments of \$800 per year forever, first payment at the end of year 6, at 5%:

$$PV = \frac{800}{0.05} \times v^5 = 16{,}000 \times 0.783526 = \mathbf{\$12{,}536.42}$$

### 4. Practice Problems

**Problem 1.** Price a perpetuity-due of \$1,200 per year at $i = 4\%$.

**Problem 2.** What perpetual annual scholarship does a \$600,000 gift fund at 4.5% (first award in one year)?

**Problem 3.** A stock pays a \$3 dividend in one year, growing 3% forever; investors require 8%. Price the stock.

**Problem 4.** Using the perpetuity-difference picture, compute $a_{\overline{20}|5\%}$ as $\frac1i(1 - v^{20})$ and confirm it equals 12.4622.

**Problem 5.** A donor wants \$20,000/year forever, but starting in year 11 (first payment at $t = 11$), at 5%. What gift is needed today, and how much less is it than an immediate-start perpetuity?

---

### Solutions

**Problem 1.** $1200 \times \frac{1.04}{0.04} = 1200 \times 26 = \mathbf{\$31{,}200}$.

**Problem 2.** $600{,}000 \times 0.045 = \mathbf{\$27{,}000}$ per year.

**Problem 3.** $\frac{3}{0.08 - 0.03} = \mathbf{\$60}$.

**Problem 4.** $\frac{1 - 1.05^{-20}}{0.05} = \frac{1 - 0.376889}{0.05} = \mathbf{12.4622}$ ✓.

**Problem 5.** $\frac{20{,}000}{0.05} \times v^{10} = 400{,}000 \times 0.613913 = \mathbf{\$245{,}565.28}$ — versus \$400,000 immediate: the 10-year deferral saves \$154,434.72, the value of the ten skipped payments.

### 5. Key Takeaway

Perpetuity-immediate $= \frac1i$, due $= \frac1d$, growing $= \frac{1}{i-g}$ (needs $g<i$), deferred $= \frac{v^m}{i}$ — and remember the picture: every finite annuity is a perpetuity with its tail chopped off.

---

## Block Recap — Lessons 41–50

- **Exam 2 (L41, 44, 47, 50):** the annuity family filled out — due (×$(1+i)$, or divide by $d$), deferred ($v^m a_{\overline{n}|} = a_{\overline{m+n}|} - a_{\overline{m}|}$), continuous (divide by $\delta$; sandwiched between immediate and due), and perpetuities ($\frac1i$, $\frac1d$, growing $\frac{1}{i-g}$) — all one geometric series with different timing conventions.
- **Exam 1 (L43, 46, 49):** uniform (probability = length, conditioning stays uniform, *not* memoryless), exponential (mean = SD = $\theta$, memoryless, minima add rates), and gamma ($\alpha$ exponential stages, Erlang tails = Poisson sums) — the continuous waiting-time ladder paralleling geometric → negative binomial.
- **MAS-I (L42, 45, 48):** estimator quality via $\text{MSE} = \text{Var} + \text{Bias}^2$ (bias can be worth buying), the likelihood function (data fixed, $\theta$ variable, only ratios matter), and single-parameter MLE (score equation; exponential/Poisson/Bernoulli all say "use $\bar x$"; invariance converts $\hat\theta$ into the MLE of anything built from it).

**Next block (Lessons 51–60):** multi-parameter MLE and confidence intervals (MAS-I); normal, lognormal, and beta distributions (Exam 1); non-annual and varying annuities and geometric growth (Exam 2); hypothesis-testing framework (MAS-I).
