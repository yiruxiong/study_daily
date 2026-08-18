# Lessons 61–70: Tier 2 Rotation — MGFs, Loans & Amortization, Testing Machinery

*Part of the 8-month Actuarial Study Plan — see `Actuarial_Curriculum_Syllabus.md`.*

---

## Lesson 61 — [Exam 1 · Probability] Moment Generating Functions: Definition and Basic Use

**Date:** 2026-08-05

### 1. Concept Introduction

A **moment generating function (MGF)** compresses an entire distribution into a single function of one variable $t$. From it you can extract every moment (Lesson 64), *identify* an unknown distribution on sight, and — its killer application — find distributions of **sums of independent random variables** by mere multiplication. Exam 1 tests MGFs directly ("which distribution has this MGF?") and indirectly (sums, compound models); today builds the object, tomorrow's Exam-1 slot extracts moments from it.

### 2. Mathematical Foundation

**Definition:**

$$M_X(t) = E[e^{tX}] = \begin{cases}\sum_x e^{tx}\,p(x) & \text{discrete}\\[4pt] \int e^{tx} f(x)\,dx & \text{continuous}\end{cases}$$

defined for $t$ in a neighborhood of 0. Always $M_X(0) = 1$ (a built-in sanity check).

**Uniqueness theorem.** If $M_X = M_Y$ near 0, then $X$ and $Y$ have the same distribution — MGFs are fingerprints.

**Independence → multiply:**

$$M_{X+Y}(t) = M_X(t)\,M_Y(t) \qquad (X \perp Y)$$

**Linear transformations:** $M_{aX+b}(t) = e^{bt} M_X(at)$.

**The catalog (memorize — these are the exam's flash cards):**

| Distribution | $M(t)$ |
|---|---|
| Bernoulli($p$) | $1 - p + pe^t$ |
| Binomial($n,p$) | $(1 - p + pe^t)^n$ |
| Geometric($p$), trials | $\dfrac{pe^t}{1-qe^t}$ |
| Poisson($\lambda$) | $e^{\lambda(e^t - 1)}$ |
| Exponential(rate $\lambda$) | $\dfrac{\lambda}{\lambda - t}$, $t<\lambda$ |
| Gamma($\alpha$, scale $\theta$) | $(1 - \theta t)^{-\alpha}$, $t<1/\theta$ |
| Normal($\mu,\sigma^2$) | $e^{\mu t + \sigma^2 t^2/2}$ |

*Sample derivation (Poisson):* $\sum_k e^{tk}\frac{e^{-\lambda}\lambda^k}{k!} = e^{-\lambda}\sum_k \frac{(\lambda e^t)^k}{k!} = e^{-\lambda}e^{\lambda e^t} = e^{\lambda(e^t-1)}$. ✓

### 3. Worked Examples

**Example 1 — Building an MGF from a PMF.**
$X$: values 0, 1, 2 with probabilities 0.5, 0.3, 0.2.

$$M_X(t) = 0.5 + 0.3e^t + 0.2e^{2t}$$

Check: $M(0) = 1$ ✓. Conversely, handed this MGF, you can *read off* the PMF: coefficients are probabilities, exponents are values.

**Example 2 — Identification.**
"A random variable has $M(t) = e^{3(e^t - 1)}$." Match the catalog: **Poisson($\lambda = 3$)** — instantly giving mean 3, variance 3, $P(X=0) = e^{-3}$.

**Example 3 — Sums via multiplication.**
$X \sim$ Poisson(1.2) and $Y \sim$ Poisson(0.8), independent:

$$M_{X+Y}(t) = e^{1.2(e^t-1)}\,e^{0.8(e^t-1)} = e^{2(e^t-1)}$$

— the Poisson(2) fingerprint: additivity of Poissons (Lesson 37), reproved in one line. Similarly, $n$ independent Bernoulli($p$) MGFs multiply to $(1-p+pe^t)^n$: the binomial, by construction.

### 4. Practice Problems

**Problem 1.** Derive the MGF of Bernoulli($p$) from the definition.

**Problem 2.** Identify: (a) $M(t) = (0.6 + 0.4e^t)^{10}$; (b) $M(t) = \frac{2}{2-t}$; (c) $M(t) = e^{5t + 18t^2}$. Give each distribution's mean.

**Problem 3.** $X$ has $M_X(t) = 0.4 + 0.6e^{3t}$. Write the PMF of $X$.

**Problem 4.** $X_1, X_2, X_3$ are i.i.d. exponential rate $\lambda$. Find $M_{X_1+X_2+X_3}(t)$ and identify the distribution of the sum.

**Problem 5.** Using $M_{aX+b}(t) = e^{bt}M_X(at)$ and the normal MGF, show $aX + b$ is normal when $X$ is, and give its parameters.

---

### Solutions

**Problem 1.** $M(t) = e^{t\cdot0}(1-p) + e^{t\cdot1}p = \mathbf{1 - p + pe^t}$.

**Problem 2.** (a) **Binomial(10, 0.4)**, mean 4. (b) **Exponential(rate 2)**, mean 0.5. (c) **Normal($\mu=5, \sigma^2=36$)** (since $\sigma^2/2 = 18$), mean 5.

**Problem 3.** $P(X = 0) = 0.4$, $P(X = 3) = 0.6$.

**Problem 4.** $\left(\frac{\lambda}{\lambda - t}\right)^3 = (1 - t/\lambda)^{-3}$: **Gamma($\alpha = 3$, scale $1/\lambda$)** — Lesson 49's "sum of exponentials," reproved by multiplication.

**Problem 5.** $e^{bt}\,e^{\mu(at) + \sigma^2 a^2 t^2/2} = e^{(a\mu + b)t + (a\sigma)^2 t^2/2}$: the fingerprint of **$N(a\mu + b,\ a^2\sigma^2)$** — normality is preserved by linear maps (used silently in Lesson 52).

### 5. Key Takeaway

$M_X(t) = E[e^{tX}]$: check $M(0)=1$, match against the memorized catalog to identify distributions, and multiply MGFs to add independent random variables — uniqueness makes the identification airtight.

---

## Lesson 62 — [Exam 2 · Financial Math] Yield Rates and Internal Rate of Return (Intro)

**Date:** 2026-08-05

### 1. Concept Introduction

Given a price today and cash flows tomorrow, the natural question inverts the usual one: not "what's the PV at rate $i$?" but "**what rate makes the PV zero?**" That rate — the **yield** or **internal rate of return (IRR)** — is how investments are compared, how bond quotes are stated, and how Exam 2 phrases a large family of problems. Solving for a rate means solving a polynomial in $v$: quadratics by hand, anything harder by interpolation or calculator.

### 2. Mathematical Foundation

**Definition.** The yield rate of a set of cash flows $\{C_t\}$ (signs matter: negative = invested, positive = received) is the rate $i$ making net present value zero:

$$NPV(i) = \sum_t C_t\,(1+i)^{-t} = 0$$

**Decision rule (for a conventional investment — outflows first, then inflows):** invest if the IRR exceeds the required ("hurdle") rate; equivalently, if $NPV(\text{hurdle}) > 0$. For such projects, $NPV$ is decreasing in $i$, so the comparison is unambiguous.

**Solution technique:** substitute $v = (1+i)^{-1}$, obtaining a polynomial in $v$; two payment dates → quadratic → exact solution; more dates → trial-and-interpolation (or financial calculator).

**Caveats worth knowing (exam-favorite conceptual traps):**
- **Multiple sign changes → possibly multiple IRRs** (Descartes' rule): a project like $-100, +230, -132$ can have two yields; NPV at a specified rate is then the safer criterion.
- **Reinvestment:** IRR implicitly assumes intermediate cash flows are reinvested *at the IRR* — optimistic when the IRR is high.
- **Scale-blindness:** a 50% yield on \$10 is not better than 20% on \$10,000 if you can only do each once; compare NPVs when scale differs.

### 3. Worked Examples

**Example 1 — Quadratic IRR.**
Invest \$1,000 now; receive \$600 at $t=1$ and \$600 at $t=2$. Find the yield.

$$600v + 600v^2 = 1000 \quad\Longrightarrow\quad 600v^2 + 600v - 1000 = 0$$
$$v = \frac{-600 + \sqrt{600^2 + 4(600)(1000)}}{2(600)} = \frac{-600 + \sqrt{2{,}760{,}000}}{1200} = \frac{-600 + 1661.325}{1200} = 0.884437$$
$$i = \frac{1}{0.884437} - 1 = \mathbf{13.07\%}$$

**Example 2 — NPV at a hurdle rate.**
Same project, hurdle 10%:

$$NPV = -1000 + \frac{600}{1.1} + \frac{600}{1.21} = -1000 + 545.45 + 495.87 = \mathbf{+\$41.32}$$

Positive NPV at 10% ⟺ IRR (13.07%) exceeds 10%: accept, by either lens.

**Example 3 — Comparing projects by NPV.**
At an 8% hurdle: Project A: $-2000$, then $+1100, +1100$. Project B: $-2000$, then $+2380$ at $t=2$ only.

$$NPV_A = -2000 + 1100(0.925926) + 1100(0.857339) = -2000 + 1018.52 + 943.07 = \mathbf{+\${-38.41}}\cdots$$

careful: $= -2000 + 1961.59 = \mathbf{-\$38.41}$ — reject A.

$$NPV_B = -2000 + 2380(0.857339) = -2000 + 2040.47 = \mathbf{+\$40.47}$$ — accept B.

Same total undiscounted inflows (\$2,200 vs \$2,380 — B pays more, later); the discounting verdict is what counts.

### 4. Practice Problems

**Problem 1.** Invest \$5,000; receive \$2,800 at $t=1$ and \$2,900 at $t=2$. Find the yield rate.

**Problem 2.** For Problem 1's project, compute NPV at 7% and confirm consistency with the IRR decision at a 7% hurdle.

**Problem 3.** An investment of \$10,000 returns a single \$14,026.- at $t = 5$. Find the yield.

**Problem 4.** Cash flows $-100, +230, -132$ at $t = 0, 1, 2$: show both $i = 10\%$ and $i = 20\%$ are yields. What lesson?

**Problem 5.** A fund doubles invested money in 9 years. What annual yield is being earned?

---

### Solutions

**Problem 1.** $2900v^2 + 2800v - 5000 = 0$: $v = \frac{-2800 + \sqrt{7{,}840{,}000 + 58{,}000{,}000}}{5800} = \frac{-2800 + 8114.185}{5800} = 0.916239$; $i = \mathbf{9.14\%}$.

**Problem 2.** $NPV = -5000 + 2800/1.07 + 2900/1.1449 = -5000 + 2616.82 + 2532.97 = \mathbf{+\$149.79} > 0$ ✓ (IRR 9.14% > 7%).

**Problem 3.** $(1+i)^5 = 1.4026 \Rightarrow i = 1.4026^{0.2} - 1 = \mathbf{7.00\%}$.

**Problem 4.** At 10%: $-100 + 230/1.1 - 132/1.21 = -100 + 209.09 - 109.09 = 0$ ✓. At 20%: $-100 + 230/1.2 - 132/1.44 = -100 + 191.67 - 91.67 = 0$ ✓. Two sign changes → two legitimate IRRs; "the yield" is ill-defined here — use NPV at your actual cost of capital.

**Problem 5.** $(1+i)^9 = 2 \Rightarrow i = 2^{1/9} - 1 = \mathbf{8.01\%}$.

### 5. Key Takeaway

Yield = the rate zeroing the NPV: substitute $v$, solve the polynomial (quadratic when two dates), and accept when IRR > hurdle — but trust NPV over IRR when signs alternate or scales differ.

---

## Lesson 63 — [MAS-I · Statistics] Hypothesis Testing: Type I/II Errors and Power

**Date:** 2026-08-05

### 1. Concept Introduction

Every verdict can be wrong two ways: convict the innocent (**Type I**) or acquit the guilty (**Type II**). Lesson 60 fixed the Type I rate at $\alpha$ and said nothing about Type II. Today we compute it — and its complement, **power**, the probability of detecting a real effect. Power is where statistics meets budgeting: an underpowered study is a coin flip dressed as science, and power analysis is how sample sizes get justified to management.

### 2. Mathematical Foundation

| | $H_0$ true | $H_1$ true |
|---|---|---|
| Reject $H_0$ | **Type I error** ($\alpha$) | Correct (power $= 1-\beta$) |
| Fail to reject | Correct | **Type II error** ($\beta$) |

**Key structural facts:**
- $\alpha$ is chosen; $\beta$ is a *consequence* — and $\beta$ depends on which specific alternative $\mu_1$ is true: $\beta(\mu_1)$ is a function, not a number.
- Trade-off at fixed $n$: shrinking $\alpha$ (a stricter court) grows $\beta$.
- Power rises with: larger effect size $|\mu_1 - \mu_0|$, larger $n$, larger $\alpha$, smaller $\sigma$.

**Computing $\beta$ (one-sided z-test, $H_1: \mu > \mu_0$) — the two-step ritual:**
1. Find the rejection cutoff in *data units*: reject when $\bar x > c$ where $c = \mu_0 + z_\alpha\,\frac{\sigma}{\sqrt n}$.
2. Compute the probability of *not* rejecting under the alternative:
$$\beta = P(\bar X \le c \mid \mu = \mu_1) = \Phi\!\left(\frac{c - \mu_1}{\sigma/\sqrt n}\right)$$

**Sample size for target power** (one-sided): to get power $1-\beta$ against $\mu_1$:

$$n = \left(\frac{(z_\alpha + z_\beta)\,\sigma}{\mu_1 - \mu_0}\right)^2$$

### 3. Worked Examples

**Example 1 — Computing $\beta$ and power.**
$H_0: \mu = 100$ vs $H_1: \mu > 100$; $\sigma = 20$, $n = 25$, $\alpha = 0.05$. True mean is actually $\mu_1 = 105$.

**Cutoff:** $c = 100 + 1.645 \times \frac{20}{5} = 106.58$.

**Type II:** $\beta = P(\bar X \le 106.58 \mid \mu = 105) = \Phi\!\left(\frac{106.58 - 105}{4}\right) = \Phi(0.395) \approx \mathbf{0.6536}$

**Power** $\approx \mathbf{0.346}$. A real 5-point shift goes undetected two times in three — this test is underpowered.

**Example 2 — Fix it with sample size.**
Same setting, but $n = 100$: $c = 100 + 1.645 \times 2 = 103.29$;

$$\beta = \Phi\!\left(\frac{103.29 - 105}{2}\right) = \Phi(-0.855) \approx 0.1963 \qquad \text{power} \approx \mathbf{0.804}$$

Quadrupling $n$ took power from 35% to 80% (the conventional design target).

**Example 3 — Direct sample-size formula.**
Power 0.90 ($z_\beta = 1.282$) at $\alpha = 0.05$ ($z_\alpha = 1.645$) against the same 5-unit shift:

$$n = \left(\frac{(1.645 + 1.282)(20)}{5}\right)^2 = (11.708)^2 \approx 137.1 \Rightarrow \mathbf{n = 138}$$

### 4. Practice Problems

**Problem 1.** $H_0: \mu = 50$ vs $H_1: \mu > 50$; $\sigma = 12$, $n = 36$, $\alpha = 0.05$. Find the cutoff $c$ and the power against $\mu_1 = 55$.

**Problem 2.** Repeat Problem 1 with $\alpha = 0.01$ ($z = 2.326$) and comment on the trade-off.

**Problem 3.** What $n$ gives 80% power ($z_\beta = 0.842$) in Problem 1's setting?

**Problem 4.** In insurance-fraud screening, which error is a false accusation of a legitimate claimant — Type I or Type II (take $H_0$: claim is legitimate)? Which error does raising the evidence threshold reduce, and which does it inflate?

**Problem 5.** True or false: a test with power 0.95 against $\mu_1 = 110$ also has power 0.95 against $\mu_1 = 105$. Explain.

---

### Solutions

**Problem 1.** $c = 50 + 1.645(2) = 53.29$. Power $= 1 - \Phi\!\left(\frac{53.29 - 55}{2}\right) = 1 - \Phi(-0.855) \approx \mathbf{0.804}$.

**Problem 2.** $c = 50 + 2.326(2) = 54.652$; power $= 1 - \Phi(-0.174) \approx \mathbf{0.569}$. Stricter $\alpha$ cost 24 points of power — the see-saw in action.

**Problem 3.** $n = \left(\frac{(1.645+0.842)(12)}{5}\right)^2 = (5.969)^2 \approx 35.6 \Rightarrow \mathbf{n = 36}$ — Problem 1's design was, in fact, an 80%-power design.

**Problem 4.** False accusation = rejecting a true $H_0$ = **Type I**. Raising the threshold lowers Type I but inflates Type II (more real fraud slips through) — threshold-setting is explicit error-cost balancing.

**Problem 5.** **False** — power grows with effect size; against the nearer alternative 105 the same test has *less* power. Power is a curve over alternatives, not a single number.

### 5. Key Takeaway

$\alpha$ you choose, $\beta$ you compute: find the cutoff under $H_0$, then the miss probability under the alternative — and buy power with sample size via $n = \left(\frac{(z_\alpha + z_\beta)\sigma}{\text{effect}}\right)^2$.

---

## Lesson 64 — [Exam 1 · Probability] Using MGFs to Find Moments

**Date:** 2026-08-05

### 1. Concept Introduction

The "M" in MGF earns its name today: **derivatives of $M_X$ at $t = 0$ generate the moments** of $X$. One function, differentiated repeatedly, yields $E[X]$, $E[X^2]$, $E[X^3], \ldots$ — often far faster than integrating $x^k f(x)$ directly. This is the standard exam route to means and variances of gammas, and the engine behind variance formulas you've been quoting all tier.

### 2. Mathematical Foundation

**The moment-extraction theorem:**

$$E[X^n] = M_X^{(n)}(0)$$

*Why:* expand $e^{tX} = 1 + tX + \frac{t^2X^2}{2!} + \cdots$ and take expectations:

$$M_X(t) = 1 + t\,E[X] + \frac{t^2}{2!}E[X^2] + \frac{t^3}{3!}E[X^3] + \cdots$$

— the moments are the Taylor coefficients (times $n!$); differentiating $n$ times and setting $t=0$ isolates $E[X^n]$.

**Workflow for variance:** $E[X] = M'(0)$, $E[X^2] = M''(0)$, then $\text{Var} = M''(0) - M'(0)^2$.

**Shortcut — the cumulant generating function.** Let $\psi(t) = \ln M(t)$. Then

$$\psi'(0) = E[X] \qquad \psi''(0) = \text{Var}(X)$$

— variance directly, no subtraction. For exponential-family MGFs (Poisson, normal, gamma), differentiating the *log* is dramatically less work.

**Alternate reading:** if an MGF is already expanded as a power series, just read coefficients: the $t^n$ coefficient is $E[X^n]/n!$.

### 3. Worked Examples

**Example 1 — Discrete, from Lesson 61.**
$M(t) = 0.5 + 0.3e^t + 0.2e^{2t}$.

$M'(t) = 0.3e^t + 0.4e^{2t} \Rightarrow E[X] = M'(0) = \mathbf{0.7}$
$M''(t) = 0.3e^t + 0.8e^{2t} \Rightarrow E[X^2] = M''(0) = \mathbf{1.1}$
$\text{Var}(X) = 1.1 - 0.49 = \mathbf{0.61}$

**Example 2 — Gamma, the painless way.**
$M(t) = (1 - \theta t)^{-\alpha}$. Use the log: $\psi(t) = -\alpha\ln(1-\theta t)$.

$$\psi'(t) = \frac{\alpha\theta}{1-\theta t} \Rightarrow E[X] = \psi'(0) = \boldsymbol{\alpha\theta}$$
$$\psi''(t) = \frac{\alpha\theta^2}{(1-\theta t)^2} \Rightarrow \text{Var}(X) = \psi''(0) = \boldsymbol{\alpha\theta^2}$$

Two lines — Lesson 49's moment formulas, now derived rather than decreed.

**Example 3 — Poisson via the log.**
$\psi(t) = \lambda(e^t - 1)$: $\psi'(t) = \psi''(t) = \lambda e^t$, so mean $=$ variance $= \lambda$ at $t=0$ — the Poisson signature in one differentiation.

### 4. Practice Problems

**Problem 1.** $M(t) = (1 - 2t)^{-3}$ (gamma, $\theta = 2$, $\alpha = 3$): find $E[X]$, Var$(X)$, and $E[X^2]$.

**Problem 2.** $M(t) = e^{3t + 8t^2}$: identify the distribution and read off mean and variance via $\psi(t)$.

**Problem 3.** For Bernoulli($p$), $M(t) = 1 - p + pe^t$: derive mean and variance by differentiation.

**Problem 4.** An MGF expands as $M(t) = 1 + 2t + \frac{7t^2}{2} + \cdots$. Find $E[X]$, $E[X^2]$, Var$(X)$.

**Problem 5.** Exponential rate $\lambda$: $M(t) = \frac{\lambda}{\lambda - t}$. Compute $M'''(0)$ and hence $E[X^3]$; check the pattern $E[X^n] = n!/\lambda^n$.

---

### Solutions

**Problem 1.** Mean $= \alpha\theta = \mathbf{6}$; Var $= \alpha\theta^2 = \mathbf{12}$; $E[X^2] = 12 + 36 = \mathbf{48}$.

**Problem 2.** Normal fingerprint: $\mu = \mathbf{3}$, $\sigma^2/2 = 8 \Rightarrow \sigma^2 = \mathbf{16}$. ($\psi(t) = 3t + 8t^2$: $\psi'(0)=3$, $\psi''(0)=16$ — immediate.)

**Problem 3.** $M' = pe^t \Rightarrow E[X] = p$; $M'' = pe^t \Rightarrow E[X^2] = p$; Var $= p - p^2 = \mathbf{p(1-p)}$ ✓ (Lesson 21, Problem 2 — now by MGF).

**Problem 4.** $E[X] = \mathbf{2}$ (coefficient of $t$); $E[X^2]/2! = 7/2 \Rightarrow E[X^2] = \mathbf{7}$; Var $= 7 - 4 = \mathbf{3}$.

**Problem 5.** $M(t) = (1 - t/\lambda)^{-1}$: $M^{(3)}(t) = \frac{6}{\lambda^3}(1-t/\lambda)^{-4}$, so $E[X^3] = \mathbf{6/\lambda^3} = 3!/\lambda^3$ ✓.

### 5. Key Takeaway

Differentiate at zero: $E[X^n] = M^{(n)}(0)$, and for variance prefer the log trick — $\psi = \ln M$ gives mean and variance as its first two derivatives, no subtraction required.

---

## Lesson 65 — [Exam 2 · Financial Math] Loan Basics: Outstanding Balance (Prospective and Retrospective)

**Date:** 2026-08-05

### 1. Concept Introduction

Midway through a mortgage, what do you still owe? Two logically equivalent answers exist: look **forward** (the balance is the present value of the remaining payments) or look **backward** (the balance is the original loan rolled forward, minus accumulated payments). Prospective and retrospective methods must agree — and having both means every problem has an easy direction. This is also the gateway to amortization schedules (Lesson 68) and refinancing arithmetic.

### 2. Mathematical Foundation

**Setup.** Loan $L$ at rate $i$ per period, level payments $P$ at the end of each of $n$ periods: $L = P\,a_{\overline{n}|}$.

**Outstanding balance just after the $k$-th payment:**

**Prospective (forward-looking):**

$$B_k = P\,a_{\overline{n-k}|}$$

*"What I owe = PV of what I've still promised."*

**Retrospective (backward-looking):**

$$B_k = L(1+i)^k - P\,s_{\overline{k}|}$$

*"What I owe = what the loan grew to, minus what my payments grew to."*

**Equivalence** follows from $L = Pa_{\overline{n}|}$ and the identities of Lesson 38 — or simply from the equation of value at time $k$ (Lesson 35).

**When to use which:** prospective needs the *remaining* term and payment (clean for standard loans); retrospective needs only the *history* — indispensable when the future payments are unknown or about to change (refinancing, balloon payments, missed payments).

**Interest/principal split of the next payment (bridge to Lesson 68):** the $(k{+}1)$-th payment contains interest $i\,B_k$ and principal $P - i\,B_k$.

### 3. Worked Examples

**Example 1 — Both methods on a mortgage.**
$L = \$100{,}000$, 30 annual payments, $i = 5\%$: $a_{\overline{30}|} = 15.372451$, so $P = 100000/15.372451 = 6{,}505.14$.

Balance after 10 payments:

**Prospective:** $B_{10} = 6505.14 \times a_{\overline{20}|} = 6505.14 \times 12.462210 = \mathbf{\$81{,}068.60}$

**Retrospective:** $B_{10} = 100000(1.05)^{10} - 6505.14 \times s_{\overline{10}|} = 162{,}889.46 - 6505.14 \times 12.577893 = 162{,}889.46 - 81{,}820.87 = \mathbf{\$81{,}068.59}$ ✓ (penny of rounding)

Note: after a third of the payments, 81% of the loan remains — early payments are mostly interest.

**Example 2 — Split of the next payment.**
The 11th payment: interest $= 0.05 \times 81{,}068.60 = 4{,}053.43$; principal $= 6505.14 - 4053.43 = \mathbf{2{,}451.71}$.

**Example 3 — Refinancing decision.**
After 10 payments the borrower can refinance $B_{10} = 81{,}068.60$ into a 15-year loan at 4%: new payment $= \frac{81068.60}{a_{\overline{15}|4\%}} = \frac{81068.60}{11.118387} = \mathbf{\$7{,}291.40}$ — higher payment, but five fewer years; total remaining outlay drops from $20 \times 6505.14 = 130{,}102.80$ to $15 \times 7291.40 = 109{,}371.00$. (A rate cut *and* term cut compound.)

### 4. Practice Problems

**Problem 1.** \$50,000 loan, 20 annual payments at 6%. Find the payment and the balance after 8 payments (prospective).

**Problem 2.** Verify Problem 1's balance retrospectively.

**Problem 3.** For Problem 1, split payment #9 into interest and principal.

**Problem 4.** A borrower has made 24 monthly payments of \$673.03 on a 48-month car loan at $j = 0.6\%$ per month (Lesson 53). Find the payoff amount (balance) now.

**Problem 5.** Explain in one sentence why the prospective and retrospective balances must agree, invoking Lesson 35.

---

### Solutions

**Problem 1.** $a_{\overline{20}|6\%} = 11.469921$: $P = 50000/11.469921 = \mathbf{\$4{,}359.23}$. $B_8 = 4359.23 \times a_{\overline{12}|} = 4359.23 \times 8.383844 = \mathbf{\$36{,}547.13}$.

**Problem 2.** $50000(1.06)^8 - 4359.23\,s_{\overline{8}|} = 79{,}692.40 - 4359.23(9.897468) = 79{,}692.40 - 43{,}145.35 = \mathbf{\$36{,}547.05}$ ✓ (rounding).

**Problem 3.** Interest $= 0.06 \times 36547.13 = \mathbf{2{,}192.83}$; principal $= 4359.23 - 2192.83 = \mathbf{2{,}166.40}$.

**Problem 4.** $B_{24} = 673.03 \times a_{\overline{24}|0.006} = 673.03 \times 22.289933 = \mathbf{\$15{,}001.79}$.

**Problem 5.** Both are the same equation of value at time $k$ rearranged — since all cash flows balance at any comparison date under compound interest, valuing the past (retrospective) or the future (prospective) must yield the same unknown.

### 5. Key Takeaway

Balance after $k$ payments: forward $B_k = P\,a_{\overline{n-k}|}$, backward $B_k = L(1+i)^k - P\,s_{\overline{k}|}$ — identical by the equation of value; and the next payment always splits as interest $iB_k$ plus principal $P - iB_k$.

---

## Lesson 66 — [MAS-I · Statistics] Hypothesis Testing: Tests for Means

**Date:** 2026-08-05

### 1. Concept Introduction

The framework of Lesson 60 now gets its production models. Testing a mean comes in three flavors: **z-test** (σ known — textbook-land), **t-test** (σ estimated — real life), and the **two-sample test** (comparing two books of business, two regions, two years). The mechanics barely change across flavors; what changes is the standard error and the reference table.

### 2. Mathematical Foundation

**One-sample z-test** ($\sigma$ known): $z = \frac{\bar x - \mu_0}{\sigma/\sqrt n}$, compare to $z_{\alpha}$ / $z_{\alpha/2}$.

**One-sample t-test** ($\sigma$ unknown — the default in practice):

$$t = \frac{\bar{x} - \mu_0}{s/\sqrt{n}} \sim t_{n-1} \text{ under } H_0$$

Heavier-tailed critical values (e.g. 95% two-sided: $t_{15} = 2.131$ vs $z = 1.96$) charge you for estimating $\sigma$. Requires approximate normality of the data or decent $n$.

**Two-sample z-test** (independent samples, known variances):

$$z = \frac{\bar{x}_1 - \bar{x}_2 - \Delta_0}{\sqrt{\dfrac{\sigma_1^2}{n_1} + \dfrac{\sigma_2^2}{n_2}}} \qquad (\text{usually } \Delta_0 = 0: H_0: \mu_1 = \mu_2)$$

Variances of independent estimates **add** under the square root — never the SDs (Lesson 52's drumbeat). With estimated variances and large samples, the same statistic with $s_i^2$ is standard; small-sample pooled t-tests exist but the exam's center of mass is the structure above.

**Paired data caution:** before/after measurements on the *same* policies are not independent samples — difference them first and run a one-sample test on the differences.

### 3. Worked Examples

**Example 1 — One-sample t.**
Claimed mean severity \$500; sample $n = 16$, $\bar x = 520$, $s = 40$. Two-sided, $\alpha = 0.05$.

$$t = \frac{520 - 500}{40/4} = 2.0 \qquad t_{0.025,15} = 2.131$$

$2.0 < 2.131$: **fail to reject** — suggestive but not conclusive at 5%. (One-sided at 5%: critical $t_{0.05,15} = 1.753$, and 2.0 > 1.753 would reject — sidedness matters, which is why it's fixed *before* the data.)

**Example 2 — Two-sample z.**
Region 1: $n = 50$, $\bar x = 1200$, $\sigma_1 = 200$. Region 2: $n = 60$, $\bar x = 1150$, $\sigma_2 = 180$. Test equal means, $\alpha = 0.05$, two-sided.

$$SE = \sqrt{\frac{200^2}{50} + \frac{180^2}{60}} = \sqrt{800 + 540} = \sqrt{1340} = 36.606$$
$$z = \frac{50}{36.606} = 1.366 \qquad |1.366| < 1.96: \textbf{fail to reject}$$

(p $\approx 0.172$.) A \$50 gap between regions is within sampling noise at these sizes.

**Example 3 — Paired, done right.**
Settlement days before/after a process change, same 9 adjusters; differences have $\bar d = -3.2$, $s_d = 3.6$. Test improvement ($H_1: \mu_d < 0$), $\alpha = 0.05$; $t_{0.05,8} = 1.860$.

$$t = \frac{-3.2}{3.6/3} = -2.667 < -1.860: \textbf{reject}$$

— evidence of genuine improvement. (Treating the 18 numbers as two independent samples would have diluted this signal with between-adjuster noise.)

### 4. Practice Problems

**Problem 1.** $H_0: \mu = 1{,}000$ vs $H_1: \mu \ne 1{,}000$; $n = 25$, $\bar x = 940$, $s = 125$; $t_{0.025,24} = 2.064$. Test at 5%.

**Problem 2.** Two portfolios: $\bar x_1 = 8.4$, $\sigma_1 = 1.2$, $n_1 = 40$; $\bar x_2 = 7.9$, $\sigma_2 = 1.5$, $n_2 = 45$. Two-sided z-test at 5%.

**Problem 3.** For Problem 1, would the verdict change with the same numbers but $n = 100$ ($t \approx z$)? Compute and reflect.

**Problem 4.** Paired renewals: differences across 16 agencies have $\bar d = 1.5$, $s_d = 4.0$; $t_{0.05,15} = 1.753$. Test $H_1: \mu_d > 0$ at 5%.

**Problem 5.** Why does the two-sample SE combine $\frac{\sigma_1^2}{n_1} + \frac{\sigma_2^2}{n_2}$ rather than $\frac{(\sigma_1 + \sigma_2)^2}{n_1 + n_2}$ or similar? Name the underlying rule.

---

### Solutions

**Problem 1.** $t = \frac{-60}{25} = -2.4$; $|-2.4| > 2.064$: **reject** — mean severity likely differs from \$1,000.

**Problem 2.** $SE = \sqrt{\frac{1.44}{40} + \frac{2.25}{45}} = \sqrt{0.036 + 0.05} = 0.2933$; $z = \frac{0.5}{0.2933} = 1.705$; $|1.705| < 1.96$: **fail to reject** (p ≈ 0.088).

**Problem 3.** $t = \frac{-60}{12.5} = -4.8$: overwhelming rejection. Same point estimate, quadrupled information — evidence strength scales with $\sqrt n$, and verdicts are sample-size-dependent.

**Problem 4.** $t = \frac{1.5}{1} = 1.5 < 1.753$: **fail to reject** — the apparent gain is within noise.

**Problem 5.** $\text{Var}(\bar X_1 - \bar X_2) = \text{Var}(\bar X_1) + \text{Var}(\bar X_2)$ for independent samples — variances of independent quantities add (Lesson 17/21); SDs never do.

### 5. Key Takeaway

Same ritual, three flavors: $t = \frac{\bar x - \mu_0}{s/\sqrt n}$ against $t_{n-1}$ for one sample, difference-over-root-sum-of-variance-fractions for two independent samples — and pair-difference first whenever the samples aren't independent.

---

## Lesson 67 — [Exam 1 · Probability] The Chi-Square, t, and F Distributions (Intro)

**Date:** 2026-08-05

### 1. Concept Introduction

Three distributions rule statistical inference, and all three are **built from normals**: square and sum normals → **chi-square**; divide a normal by a scaled chi-square root → **t**; take a ratio of chi-squares → **F**. You've already *used* two of them (t-intervals in Lesson 54, chi-square variance intervals in Lesson 57); today you learn what they actually are, so the tables stop being magic.

### 2. Mathematical Foundation

**Chi-square.** $Z_1, \ldots, Z_k$ i.i.d. $N(0,1)$:

$$\chi^2_k = Z_1^2 + \cdots + Z_k^2 \qquad E = k, \quad \text{Var} = 2k$$

- It is a **gamma**: $\chi^2_k = \text{Gamma}(\alpha = k/2,\ \theta = 2)$ (check: mean $\alpha\theta = k$ ✓, variance $\alpha\theta^2 = 2k$ ✓ — Lesson 49 pays off).
- Special case $k = 2$: Gamma(1, 2) = **Exponential(mean 2)** — so $\chi^2_2$ tail probabilities are just $e^{-x/2}$.
- Right-skewed, approaching normal as $k$ grows (it's a sum — CLT).
- Statistical role: $(n-1)s^2/\sigma^2 \sim \chi^2_{n-1}$ for normal data (Lesson 57's pivot).

**Student's t.** $Z \sim N(0,1)$ independent of $\chi^2_k$:

$$t_k = \frac{Z}{\sqrt{\chi^2_k / k}}$$

Symmetric, mean 0 ($k>1$), variance $\frac{k}{k-2}$ ($k>2$) — heavier-tailed than normal, converging to $N(0,1)$ as $k \to \infty$. Statistical role: replacing $\sigma$ by $s$ in a z-statistic creates exactly this ratio (Lessons 54, 66). Fun fact: $t_1$ is the Cauchy distribution — no mean at all.

**F.** Independent chi-squares:

$$F_{a,b} = \frac{\chi^2_a / a}{\chi^2_b / b}$$

Right-skewed on $(0, \infty)$; mean $\frac{b}{b-2}$ for $b > 2$. Statistical role: comparing two variances ($s_1^2/s_2^2 \sim F_{n_1-1, n_2-1}$ under equal true variances), ANOVA, regression. Handy identities: $F_{1,b} = t_b^2$; $F_{a,b} = 1/F_{b,a}$ (in the sense of reciprocal critical values).

### 3. Worked Examples

**Example 1 — Chi-square as gamma.**
Find $P(\chi^2_2 > 5.99)$. Since $\chi^2_2$ = Exponential(mean 2):

$$P = e^{-5.99/2} = e^{-2.995} \approx \mathbf{0.0500}$$

— which is *why* 5.99 is the familiar 5% critical value of $\chi^2_2$.

**Example 2 — Moments.**
For $\chi^2_{19}$ (the $n = 20$ variance pivot): mean $\mathbf{19}$, variance $\mathbf{38}$, SD $\approx 6.16$. The Lesson 57 critical values (8.907 and 32.852) sit asymmetrically around 19 — the skew made visible.

**Example 3 — Recognizing a t.**
$Z \sim N(0,1)$ and $W \sim \chi^2_9$ independent; what is $\frac{Z}{\sqrt{W/9}}$, and its variance? A **$t_9$**; variance $\frac{9}{7} \approx 1.286$ — 29% more variance than the standard normal it resembles: the price of the random denominator.

### 4. Practice Problems

**Problem 1.** $Z_1, Z_2, Z_3$ i.i.d. $N(0,1)$: name the distribution of $Z_1^2 + Z_2^2 + Z_3^2$ and give its mean, variance, and gamma parameters.

**Problem 2.** Compute $P(\chi^2_2 \le 1.386)$ using the exponential identity.

**Problem 3.** As $k \to \infty$, what happens to (a) the standardized $\chi^2_k$, (b) $t_k$? Name the theorems/reasons.

**Problem 4.** $U \sim \chi^2_5$, $V \sim \chi^2_{10}$ independent: name the distribution of $\frac{U/5}{V/10}$ and give its mean.

**Problem 5.** Using $F_{1,b} = t_b^2$: the 95th percentile of $F_{1,15}$ is 4.54. Deduce the two-sided 5% critical value of $t_{15}$ and reconcile with Lesson 66.

---

### Solutions

**Problem 1.** $\chi^2_3$ = Gamma($1.5, 2$): mean **3**, variance **6**.

**Problem 2.** $1 - e^{-0.693} = 1 - 0.500 = \mathbf{0.50}$ — 1.386 ($= 2\ln 2$) is the median of $\chi^2_2$.

**Problem 3.** (a) $\frac{\chi^2_k - k}{\sqrt{2k}} \to N(0,1)$ — CLT (it's a sum of $k$ i.i.d. $Z_i^2$). (b) $t_k \to N(0,1)$ — the denominator $\sqrt{\chi^2_k/k} \to 1$ by the law of large numbers.

**Problem 4.** $F_{5,10}$; mean $= \frac{10}{8} = \mathbf{1.25}$.

**Problem 5.** $t_{15}$ critical value $= \sqrt{4.54} \approx \mathbf{2.13}$ — precisely the $t_{0.025,15} = 2.131$ used in Lessons 54 and 66. The F and t tables are one table in disguise.

### 5. Key Takeaway

All three are normal-offspring: $\chi^2_k = \sum Z_i^2$ (= Gamma($k/2, 2$), mean $k$, var $2k$), $t_k = Z/\sqrt{\chi^2_k/k}$ (heavy-tailed z), $F = $ ratio of scaled chi-squares — know the constructions and the tables explain themselves.

---

## Lesson 68 — [Exam 2 · Financial Math] Amortization Schedules

**Date:** 2026-08-05

### 1. Concept Introduction

An **amortization schedule** dissects every loan payment into its interest and principal components, row by row, until the balance hits zero. Beyond satisfying accountants, the schedule reveals the deep structure of level-payment loans: interest portions shrink, principal portions grow *geometrically*, and closed-form formulas let you jump to any row without building the table. Lesson 65 gave you the balance; today gives you the anatomy.

### 2. Mathematical Foundation

**Row-by-row recursion** (loan $L$, rate $i$, level payment $P$, balance $B_{k}$):

$$I_k = i\,B_{k-1} \qquad PR_k = P - I_k \qquad B_k = B_{k-1} - PR_k$$

**Closed forms (jump to any row):** for a loan of $a_{\overline{n}|}$ per unit payment,

$$PR_k = P\,v^{\,n-k+1} \qquad I_k = P\left(1 - v^{\,n-k+1}\right)$$

*Why:* $I_k = iB_{k-1} = iPa_{\overline{n-k+1}|} = P(1 - v^{n-k+1})$, and $PR_k$ is the rest.

**Consequences worth quoting:**
- **Principal repayments grow geometrically:** $PR_{k+1} = PR_k(1+i)$.
- **Total principal** $= \sum PR_k = L$ (of course); **total interest** $= nP - L$.
- Early payments are interest-heavy; the crossover to principal-heavy occurs when $v^{n-k+1} > \tfrac12$.

### 3. Worked Examples

**Example 1 — A full small schedule.**
$L = \$10{,}000$, $n = 3$ annual payments, $i = 8\%$: $a_{\overline{3}|} = 2.577097$, $P = 10000/2.577097 = 3{,}880.34$.

| Year | Payment | Interest ($8\% \times B$) | Principal | Balance |
|---|---|---|---|---|
| 0 | — | — | — | 10,000.00 |
| 1 | 3,880.34 | 800.00 | 3,080.34 | 6,919.66 |
| 2 | 3,880.34 | 553.57 | 3,326.76 | 3,592.90 |
| 3 | 3,880.34 | 287.43 | 3,592.90 | 0.00 |

Checks: principal column sums to 10,000.00 ✓; each principal is the prior one × 1.08 ($3080.34 \times 1.08 = 3326.77$ ✓, penny rounding); total interest $= 3(3880.34) - 10000 = \mathbf{1{,}641.02}$.

**Example 2 — Jumping to a row.**
For a 30-year, \$100,000 loan at 5% ($P = 6505.14$, Lesson 65): the principal in payment 1, without any table:

$$PR_1 = 6505.14 \times v^{30} = 6505.14 \times 0.231377 = \mathbf{\$1{,}505.14}$$

(Neat check: $PR_1 = P - iL = 6505.14 - 5000 = 1505.14$ ✓.) Principal in payment 20:

$$PR_{20} = 6505.14 \times v^{11} = 6505.14 \times 0.584679 = \mathbf{\$3{,}803.42}$$

**Example 3 — When does principal overtake interest?**
Same mortgage: need $v^{n-k+1} > 0.5 \iff (1.05)^{31-k} < 2 \iff 31 - k < \frac{\ln 2}{\ln 1.05} = 14.21 \iff k > 16.79$: from **payment 17** onward, more than half of each payment is principal — over half the loan's life passes before that switch.

### 4. Practice Problems

**Problem 1.** Build the full schedule for $L = 5{,}000$, $n = 3$, $i = 10\%$.

**Problem 2.** For Problem 1, verify $PR_2 = PR_1 \times 1.1$ and that total interest $= 3P - 5000$.

**Problem 3.** A 20-year, \$50,000 loan at 6% ($P = 4{,}359.23$, Lesson 65): find the interest and principal portions of payment 9 by closed form, and reconcile with Lesson 65, Problem 3.

**Problem 4.** For the same loan, find the total interest paid over the full 20 years.

**Problem 5.** True or false: doubling the payment frequency (same effective annual rate, same term in years) changes the *total* interest paid. Reason briefly.

---

### Solutions

**Problem 1.** $a_{\overline{3}|10\%} = 2.486852$, $P = 2010.57$.
Year 1: $I = 500.00$, $PR = 1510.57$, $B = 3489.43$.
Year 2: $I = 348.94$, $PR = 1661.63$, $B = 1827.80$.
Year 3: $I = 182.78$, $PR = 1827.79$, $B \approx 0$ ✓.

**Problem 2.** $1510.57 \times 1.1 = 1661.63$ ✓. Total interest $= 3(2010.57) - 5000 = \mathbf{1{,}031.71}$ ($= 500.00 + 348.94 + 182.78 = 1031.72$, penny check ✓).

**Problem 3.** $PR_9 = 4359.23\,v^{12} = 4359.23 \times 0.496969 = \mathbf{2{,}166.41}$; $I_9 = 4359.23 - 2166.41 = \mathbf{2{,}192.82}$ — matching Lesson 65's split of payment 9 via $iB_8$ ✓.

**Problem 4.** $20 \times 4359.23 - 50000 = \mathbf{\$37{,}184.60}$ — nearly 75% of the principal, the price of stretching repayment over 20 years.

**Problem 5.** **True** (it decreases): more frequent payments retire principal sooner within each year, so less balance accrues interest — same rate, same years, less total interest.

### 5. Key Takeaway

Each payment splits as $I_k = iB_{k-1}$, $PR_k = P - I_k$, with the elegant closed form $PR_k = Pv^{n-k+1}$ growing geometrically at $(1+i)$ — build small schedules by recursion, jump to rows of big ones by formula.

---

## Lesson 69 — [MAS-I · Statistics] Tests for Proportions and Variances

**Date:** 2026-08-05

### 1. Concept Introduction

Two final single-sample tests complete the basic battery. **Proportion tests** ask whether a lapse rate, fraud rate, or loss frequency differs from a benchmark — CLT-powered z-tests with one subtlety about which SE to use. **Variance tests** ask whether volatility matches an assumption — chi-square-powered (Lesson 67's construction), normality-sensitive, and asymmetric. Both mirror their confidence intervals from Lesson 57, as duality demands.

### 2. Mathematical Foundation

**One-sample proportion z-test.** $H_0: p = p_0$, sample proportion $\hat p = x/n$:

$$z = \frac{\hat{p} - p_0}{\sqrt{\dfrac{p_0(1-p_0)}{n}}}$$

**The subtlety:** the SE uses $p_0$, not $\hat p$ — under $H_0$ the null value dictates the spread. (The CI of Lesson 57 used $\hat p$ because there is no null to defer to; this is the one place test and interval formulas diverge slightly.) Validity: $np_0 \ge 10$, $n(1-p_0) \ge 10$.

**One-sample variance test.** $H_0: \sigma^2 = \sigma_0^2$, normal data:

$$\chi^2 = \frac{(n-1)s^2}{\sigma_0^2} \sim \chi^2_{n-1} \text{ under } H_0$$

Right-sided ($H_1: \sigma^2 > \sigma_0^2$): reject if $\chi^2 > \chi^2_{\alpha, n-1}$. Left- and two-sided analogously (two-sided splits $\alpha$ across both tails). Sensitive to non-normality — heavy-tailed data inflate false alarms.

**Two-sample variance preview:** $s_1^2/s_2^2 \sim F$ under equal variances (Lesson 67); developed when regression/ANOVA arrive.

### 3. Worked Examples

**Example 1 — Proportion test.**
Industry claim frequency is 10%; your book shows 52 claims among 400 policies ($\hat p = 0.13$). Is your book worse? $H_0: p = 0.10$ vs $H_1: p > 0.10$, $\alpha = 0.05$.

$$z = \frac{0.13 - 0.10}{\sqrt{0.1 \times 0.9/400}} = \frac{0.03}{0.015} = 2.0 > 1.645: \textbf{reject}$$

p-value $= 1 - \Phi(2.0) \approx 0.0228$. The book's frequency credibly exceeds 10%.

**Example 2 — Variance test (right-sided).**
Pricing assumes severity SD \$100 ($\sigma_0^2 = 10{,}000$); a normal-looking sample of $n = 15$ gives $s^2 = 16{,}900$. Test $H_1: \sigma^2 > 10{,}000$ at 5%; $\chi^2_{0.05,14} = 23.685$.

$$\chi^2 = \frac{14 \times 16900}{10000} = 23.66 < 23.685: \textbf{fail to reject (barely)}$$

A 69% excess in sample variance *still* isn't quite significant at $n = 15$ — variance estimates are noisy, and variance tests need more data than mean tests to see the same relative effect.

**Example 3 — Two-sided proportion test.**
A pricing model predicts 25% of policies renew at the highest tier; observed: 86 of 400 ($\hat p = 0.215$). $H_1: p \ne 0.25$, $\alpha = 0.05$.

$$z = \frac{0.215 - 0.25}{\sqrt{0.25 \times 0.75/400}} = \frac{-0.035}{0.021651} = -1.617 \qquad |z| < 1.96: \textbf{fail to reject}$$

### 4. Practice Problems

**Problem 1.** Assumed lapse rate 5%; observed 36 lapses in 500 policies. Test $H_1: p > 0.05$ at $\alpha = 0.05$ and give the p-value.

**Problem 2.** A vendor claims 90% straight-through processing; you observe 168 of 200. Test $H_1: p < 0.9$ at 5%.

**Problem 3.** Reserve model assumes $\sigma = 200$; a normal sample of $n = 10$ gives $s = 250$. Test $H_1: \sigma > 200$ at 5%; $\chi^2_{0.05,9} = 16.919$.

**Problem 4.** For Problem 3, roughly how large would $s$ need to be (same $n$) to reject? (Solve $\frac{9s^2}{40000} = 16.919$.)

**Problem 5.** Why does the proportion *test* use $p_0$ in the SE while the *interval* uses $\hat p$? One or two sentences.

---

### Solutions

**Problem 1.** $\hat p = 0.072$; $SE_0 = \sqrt{0.05 \times 0.95/500} = 0.009747$; $z = \frac{0.022}{0.009747} = 2.257 > 1.645$: **reject**; p $\approx 1 - \Phi(2.257) \approx \mathbf{0.012}$.

**Problem 2.** $\hat p = 0.84$; $SE_0 = \sqrt{0.9 \times 0.1/200} = 0.021213$; $z = \frac{-0.06}{0.021213} = -2.828 < -1.645$: **reject** — the claim is not supported (p ≈ 0.0023).

**Problem 3.** $\chi^2 = \frac{9 \times 62500}{40000} = 14.06 < 16.919$: **fail to reject** — even a 25% SD excess is inconclusive at $n = 10$.

**Problem 4.** $s^2 = \frac{16.919 \times 40000}{9} = 75{,}195.6 \Rightarrow s \approx \mathbf{274}$ — the sample SD must run 37% above the assumption before $n=10$ data can call it out.

**Problem 5.** A test provisionally *assumes* $H_0$, so the null's own $p_0$ determines the statistic's spread; an interval assumes nothing and must estimate the spread from the data via $\hat p$.

### 5. Key Takeaway

Proportions: $z = \frac{\hat p - p_0}{\sqrt{p_0 q_0/n}}$ — null value in the SE; variances: $\chi^2 = \frac{(n-1)s^2}{\sigma_0^2}$ against $\chi^2_{n-1}$ — normality required, and expect variance tests to demand surprisingly large samples.

---

## Lesson 70 — [Exam 1 · Probability] Mixed and Compound Distributions (Intro)

**Date:** 2026-08-05

### 1. Concept Introduction

Insurance payments refuse to be purely discrete or purely continuous. Most policies pay **exactly zero** most years (a point mass) and a **continuous amount** when a claim occurs — a **mixed distribution**. Zoom out to the portfolio and a second structure appears: a **random number** of claims, each of **random size** — a **compound distribution**. Both are previews of heavy Tier 3/MAS-I machinery; today builds the objects and their first moments with tools you already own (Lessons 16–19 conditioning, Lesson 19's LTE/LTV... which for this plan means: the law of total expectation, met here in applied form).

### 2. Mathematical Foundation

**Mixed distribution (two-part / zero-inflated).** With probability $1-q$ nothing happens ($X = 0$); with probability $q$, a continuous severity $Y$ with density $f_Y$:

$$F_X(x) = (1 - q) + q\,F_Y(x), \quad x \ge 0 \qquad (\text{a jump of } 1-q \text{ at } 0, \text{ then a continuous climb})$$

**Moments — condition on which piece you're in:**

$$E[X] = q\,E[Y] \qquad E[X^2] = q\,E[Y^2] \qquad \text{Var}(X) = qE[Y^2] - (qE[Y])^2$$

Note Var$(X) \ne q\,$Var$(Y)$: the on/off randomness adds its own variance.

**Compound distribution.** $S = C_1 + \cdots + C_N$: $N$ claims (random, e.g. Poisson), severities $C_i$ i.i.d., independent of $N$:

$$E[S] = E[N]\,E[C] \qquad \text{Var}(S) = E[N]\,\text{Var}(C) + \text{Var}(N)\,(E[C])^2$$

*(Frequency times severity for the mean; for the variance, "within" plus "between" — a preview of the law of total variance, proved formally in Tier 3.)* For Poisson $N$ ($E[N] = \text{Var}(N) = \lambda$), the variance collapses to the elegant

$$\text{Var}(S) = \lambda\,E[C^2]$$

**Where mixtures come from in practice:** deductibles (losses below $d$ pay 0), policy design (most insureds never claim), and two-population models (e.g. smoker/nonsmoker) — the last being a *mixture of distributions*, developed in Tier 3.

### 3. Worked Examples

**Example 1 — Mixed payment.**
A policy pays nothing with probability 0.7; with probability 0.3 it pays an exponential amount with mean \$1,000.

$$E[X] = 0.3 \times 1000 = \mathbf{\$300}$$
$$E[X^2] = 0.3 \times E[Y^2] = 0.3 \times 2(1000)^2 = 600{,}000 \quad (E[Y^2] = 2\theta^2 \text{ for exponential})$$
$$\text{Var}(X) = 600{,}000 - 300^2 = \mathbf{510{,}000} \qquad \sigma \approx \$714.14$$

Compare: if the \$300 mean came from a *certain* payment, variance would be 0; if from exponential alone (mean 300), variance would be 90,000. The on/off mixing multiplies the risk.

**Example 2 — The mixed CDF.**
Same policy: $F(0) = 0.7$ (the jump), and for $x > 0$:

$$F(x) = 0.7 + 0.3\left(1 - e^{-x/1000}\right)$$

E.g. $P(X \le 500) = 0.7 + 0.3(1 - e^{-0.5}) = 0.7 + 0.3(0.393469) = \mathbf{0.8180}$.

**Example 3 — Compound Poisson portfolio.**
Claims: $N \sim$ Poisson(5) per year; severities: mean \$2,000, SD \$1,000 (so $E[C^2] = 1{,}000^2 + 2{,}000^2 = 5{,}000{,}000$).

$$E[S] = 5 \times 2000 = \mathbf{\$10{,}000} \qquad \text{Var}(S) = 5 \times 5{,}000{,}000 = 25{,}000{,}000 \qquad \sigma_S = \mathbf{\$5{,}000}$$

With a normal approximation (CLT in spirit), capital at the 95th percentile $\approx 10{,}000 + 1.645(5{,}000) = \$18{,}225$.

### 4. Practice Problems

**Problem 1.** A policy pays 0 with probability 0.8, else Uniform$(0, 3000)$. Find $E[X]$, Var$(X)$, and $P(X \le 1000)$.

**Problem 2.** Write the CDF of Problem 1's payment and sketch its shape in words.

**Problem 3.** Compound model: $N \sim$ Poisson(3), severity mean \$500, severity SD \$500 (exponential). Find $E[S]$ and SD$(S)$.

**Problem 4.** For a compound with $E[N] = 4$, Var$(N) = 6$ (overdispersed — negative binomial), severity mean \$800, severity variance \$250{,}000: find Var$(S)$ and compare with the Poisson($\lambda=4$) version.

**Problem 5.** A loss is exponential mean \$1,000 with a \$500 deductible; the *payment* is $\max(X - 500, 0)$. Show the payment is mixed: give its point mass at 0 and, using memorylessness (Lesson 46), identify the distribution of the positive part.

---

### Solutions

**Problem 1.** $E[Y] = 1500$, $E[Y^2] = \frac{3000^2}{3} = 3{,}000{,}000$. $E[X] = 0.2(1500) = \mathbf{300}$; $E[X^2] = 600{,}000$; Var $= \mathbf{510{,}000}$ (coincidentally matching Example 1). $P(X \le 1000) = 0.8 + 0.2 \times \frac{1000}{3000} = \mathbf{0.8667}$.

**Problem 2.** $F(x) = 0.8 + 0.2\,\frac{x}{3000}$ for $0 \le x \le 3000$ (then 1): a jump to 0.8 at zero, followed by a straight-line ramp to 1 at 3000.

**Problem 3.** $E[S] = \mathbf{1500}$. $E[C^2] = 500^2 + 500^2 = 500{,}000$; Var$(S) = 3 \times 500{,}000 = 1{,}500{,}000$; SD $\approx \mathbf{1224.74}$.

**Problem 4.** Var$(S) = 4(250{,}000) + 6(640{,}000) = 1{,}000{,}000 + 3{,}840{,}000 = \mathbf{4{,}840{,}000}$. Poisson version: $4(250{,}000) + 4(640{,}000) = 3{,}560{,}000$. Frequency overdispersion added 36% more aggregate variance — why the Poisson/NB choice matters for capital.

**Problem 5.** $P(\text{payment} = 0) = P(X \le 500) = 1 - e^{-0.5} \approx \mathbf{0.3935}$. Given $X > 500$, memorylessness makes the excess $X - 500$ exponential with mean \$1,000 again: the payment is a point mass of 0.3935 at zero plus, with probability $e^{-0.5} = 0.6065$, an Exp(1000) severity — a mixed distribution manufactured by the deductible.

### 5. Key Takeaway

Mixed: point mass + continuous piece, with $E[X^k] = q\,E[Y^k]$ and a CDF that jumps then climbs; compound: $E[S] = E[N]E[C]$ and $\text{Var}(S) = E[N]\text{Var}(C) + \text{Var}(N)E[C]^2$ (just $\lambda E[C^2]$ for Poisson) — frequency times severity, the master pattern of casualty work.

---

## Block Recap — Lessons 61–70

- **Exam 1 (L61, 64, 67, 70):** MGFs as fingerprints ($M(0)=1$, catalog matching, multiply for independent sums) and as moment factories ($E[X^n] = M^{(n)}(0)$, with $\psi = \ln M$ giving mean and variance directly); the normal's offspring — $\chi^2_k = \sum Z_i^2$ = Gamma($k/2,2$), $t_k$, $F_{a,b}$; and mixed/compound structures — point-mass-plus-continuous payments and $S = \sum_1^N C_i$ with $E[S] = E[N]E[C]$.
- **Exam 2 (L62, 65, 68):** yield rates as NPV zeros (quadratics in $v$, NPV at the hurdle when IRR misbehaves), outstanding balances prospectively ($Pa_{\overline{n-k}|}$) and retrospectively ($L(1+i)^k - Ps_{\overline{k}|}$), and amortization anatomy ($I_k = iB_{k-1}$, $PR_k = Pv^{n-k+1}$ growing geometrically).
- **MAS-I (L63, 66, 69):** the error ledger — $\alpha$ chosen, $\beta$ computed, power bought with $n$; t-tests and two-sample z-tests for means (pair first when data are paired); and proportion tests ($p_0$ in the SE) plus chi-square variance tests (normality-sensitive, data-hungry).

**Next block (Lessons 71–80):** sinking funds, bonds and premium/discount (Exam 2); percentiles and transformations of random variables (Exam 1); goodness-of-fit, loss and frequency models (MAS-I); and the tier's first review problem sets.
