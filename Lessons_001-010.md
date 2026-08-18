# Lessons 1–10: Foundations (Algebra & Precalculus Refresher)

*Part of the 8-month Actuarial Study Plan — see `Actuarial_Curriculum_Syllabus.md`.*

---

## Lesson 1 — Algebra Refresher: Exponents, Logarithms, and Solving Equations

**Date:** 2026-06-30

### 1. Concept Introduction

Welcome to Day 1. Before any probability or finance theory, you need total fluency with exponents and logarithms — they are *everywhere* in actuarial math:

- **Compound interest** grows money exponentially: $A = P(1+i)^t$.
- **Force of interest / continuous compounding** uses $e$: $A = Pe^{\delta t}$.
- **Survival probabilities** decay exponentially (e.g., constant hazard rate models): $S(t) = e^{-\lambda t}$.
- Solving "how long until..." or "what rate gives..." questions on both Exam 1 (Probability) and Exam 2 (Financial Mathematics) almost always reduces to an exponential or logarithmic equation.

If exponents and logs are rusty, everything downstream gets harder. This lesson rebuilds that base.

### 2. Mathematical Foundation

**Exponent rules** (for $a, b > 0$, integers or real exponents $m, n$):

| Rule | Statement |
|---|---|
| Product | $a^m \cdot a^n = a^{m+n}$ |
| Quotient | $a^m / a^n = a^{m-n}$ |
| Power of a power | $(a^m)^n = a^{mn}$ |
| Zero exponent | $a^0 = 1$ |
| Negative exponent | $a^{-n} = 1/a^n$ |
| Fractional exponent | $a^{1/n} = \sqrt[n]{a}$ |
| Power of a product | $(ab)^n = a^n b^n$ |

**Logarithm rules.** $\log_b(x)$ answers "$b$ raised to what power gives $x$?" It is the inverse of exponentiation:
$$\log_b(b^x) = x, \qquad b^{\log_b(x)} = x$$

| Rule | Statement |
|---|---|
| Product | $\log_b(xy) = \log_b(x) + \log_b(y)$ |
| Quotient | $\log_b(x/y) = \log_b(x) - \log_b(y)$ |
| Power | $\log_b(x^n) = n\log_b(x)$ |
| Change of base | $\log_b(x) = \dfrac{\ln(x)}{\ln(b)}$ |

The **natural log**, $\ln(x) = \log_e(x)$ where $e \approx 2.71828$, is the one you'll use constantly once force of interest and continuous models show up (Weeks 13+).

**Solving equations:**
- *Exponential equation* (unknown in the exponent): isolate the exponential term, then take $\ln$ of both sides.
- *Logarithmic equation* (unknown inside a log): isolate the log term, then exponentiate both sides ($b^{(\cdot)}$).
- Always check your answer against the **domain**: logs are only defined for positive arguments. A solution that makes a log argument negative or zero must be rejected.

### 3. Worked Examples

**Example 1 — Exponential equation (compound interest preview).**
How long does it take $5{,}000 to grow to $9{,}000$ at 6% annual compound interest?

Set up: $5000(1.06)^t = 9000$.

$$(1.06)^t = \frac{9000}{5000} = 1.8$$

Take $\ln$ of both sides:
$$t\ln(1.06) = \ln(1.8)$$
$$t = \frac{\ln(1.8)}{\ln(1.06)} = \frac{0.5878}{0.0583} \approx 10.09 \text{ years}$$

**Example 2 — Logarithmic equation.**
Solve for $x$: $\log_2(x+3) - \log_2(x-1) = 2$.

Combine using the quotient rule:
$$\log_2\!\left(\frac{x+3}{x-1}\right) = 2$$

Exponentiate (base 2):
$$\frac{x+3}{x-1} = 2^2 = 4$$
$$x + 3 = 4(x-1) = 4x - 4$$
$$7 = 3x \implies x = \frac{7}{3}$$

**Domain check:** need $x - 1 > 0 \Rightarrow x > 1$. Since $7/3 \approx 2.33 > 1$, the solution is valid.

**Example 3 — Continuous compounding (a first taste of force of interest).**
If $\$1$ grows to $\$2$ under continuous compounding over 5 years, find the constant force of interest $\delta$.

$$e^{5\delta} = 2$$
$$5\delta = \ln(2)$$
$$\delta = \frac{\ln(2)}{5} \approx 0.1386 \text{ (i.e., } 13.86\% \text{ per year)}$$

You'll see this exact setup again, formally, in Lesson 26 (force of interest).

### 4. Practice Problems

Try these before looking at the solutions in Section 6.

1. Solve for $t$: $1000(1.045)^t = 2500$.
2. Simplify without a calculator: $\log_3(27) + \log_3(9) - \log_3(3)$.
3. Solve for $x$: $\log_{10}(x) + \log_{10}(x-3) = 1$.
4. Solve for $r$: $2000\,e^{8r} = 5000$.
5. Simplify: $\dfrac{(a^3 b^{-2})^2}{a^{-1}b}$.

### 5. Key Takeaway

> To solve for an unknown trapped in an exponent, take a log; to solve for an unknown trapped in a log, exponentiate — and always check the domain afterward.

---

### 6. Practice Problem Solutions

1. $(1.045)^t = 2.5 \Rightarrow t = \dfrac{\ln(2.5)}{\ln(1.045)} \approx \dfrac{0.9163}{0.0440} \approx 20.82$ years.

2. $\log_3(27) = 3$, $\log_3(9) = 2$, $\log_3(3) = 1$. Sum: $3 + 2 - 1 = 4$.

3. Combine: $\log_{10}(x(x-3)) = 1 \Rightarrow x(x-3) = 10^1 = 10 \Rightarrow x^2 - 3x - 10 = 0 \Rightarrow (x-5)(x+2) = 0$, so $x = 5$ or $x = -2$. Domain requires $x > 3$ (so that both $x>0$ and $x-3>0$), so reject $x=-2$. **Answer: $x = 5$.**

4. $e^{8r} = 2.5 \Rightarrow 8r = \ln(2.5) \Rightarrow r = \dfrac{\ln(2.5)}{8} \approx \dfrac{0.9163}{8} \approx 0.1145$, i.e., about $11.45\%$.

5. $\dfrac{(a^3b^{-2})^2}{a^{-1}b} = \dfrac{a^6 b^{-4}}{a^{-1}b} = a^{6-(-1)}b^{-4-1} = a^7 b^{-5}$, i.e., $\dfrac{a^7}{b^5}$.

---

## Lesson 2 — Functions, Graphs, and Function Composition

**Date:** 2026-07-01

### 1. Concept Introduction

Functions are the language actuarial math is written in. Almost every formula you'll encounter — a survival function, a present-value formula, a density function — is a function of one or more variables. Today we lock in:

- What a function *is* and the domain/range constraints you'll constantly have to enforce
- How to read and sketch key function families (linear, quadratic, exponential, logarithmic) — these appear as building blocks inside distributions and financial models
- **Function composition** — combining two functions into one — which is essential for transformations of random variables (Exam 1) and for computing accumulated values through multiple time periods (Exam 2)

Think of composition as a pipeline: an input goes through *function A* first, and the output feeds directly into *function B*. You'll use this idea every time you say "the present value of the accumulated value of …" or "the CDF of the transform of …"

### 2. Mathematical Foundation

**Definition.** A **function** $f: D \to R$ assigns to each element $x$ in the **domain** $D$ exactly one element $f(x)$ in the **codomain** $R$. The **range** is the set of values $f$ actually takes.

**Domain conventions in actuarial math** — watch for these repeatedly:
- $\ln(x)$: domain is $x > 0$
- $\sqrt{x}$: domain is $x \geq 0$
- $\frac{1}{g(x)}$: domain excludes $g(x) = 0$
- Survival function $S(t)$: domain is $t \geq 0$

**Key function families:**

| Family | Form | Shape | Actuarial context |
|---|---|---|---|
| Linear | $f(x) = mx + b$ | Straight line | Arithmetic annuities |
| Quadratic | $f(x) = ax^2 + bx + c$ | Parabola | Optimization problems |
| Power | $f(x) = x^n$ | Polynomial curve | Moment calculations |
| Exponential | $f(x) = e^{kx}$ | Rapid growth/decay | Continuous discounting, survival models |
| Logarithmic | $f(x) = \ln(x)$ | Slow-growing curve | Solving for $t$ or $r$ in Exam 2 problems |

**Function composition.** Given two functions $f$ and $g$, the **composite** $(f \circ g)(x) = f(g(x))$.

Steps:
1. Evaluate the *inner* function $g(x)$ first.
2. Plug that result into the *outer* function $f$.

The domain of $f \circ g$ is all $x$ in the domain of $g$ such that $g(x)$ is in the domain of $f$.

**A useful special case — inverse functions.** If $f$ and $g$ are inverses of each other, then $f(g(x)) = x$ and $g(f(x)) = x$. Example: $e^x$ and $\ln(x)$ are inverses. This is exactly why taking $\ln$ of both sides *undoes* an exponential equation (from Lesson 1).

### 3. Worked Examples

**Example 1 — Domain of a composite function.**

Let $g(x) = x - 2$ and $f(u) = \sqrt{u}$. Find $(f \circ g)(x)$ and its domain.

$$
(f \circ g)(x) = f(g(x)) = \sqrt{x - 2}
$$

Domain: need $x - 2 \geq 0$, so $x \geq 2$.

*Actuarial note:* You'll see this pattern in the lognormal distribution, where $Y = e^X$ and then $\ln(Y) = X$; composing and un-composing functions is how you switch between the two.

---

**Example 2 — Composing exponential functions (multi-period accumulation preview).**

Suppose an account earns 5% per year compound interest. After 3 years the balance is multiplied by a bonus factor of $1.02$. If you start with $P$, express the final amount as a composition.

Let $g(P) = P(1.05)^3$ (accumulation) and $f(A) = 1.02 \cdot A$ (bonus applied to accumulated value).

$$
(f \circ g)(P) = f(g(P)) = 1.02 \cdot P(1.05)^3
$$

Order matters: $g \circ f$ would apply the bonus *first* and then accumulate — a different (larger) result.

---

**Example 3 — Finding the inverse to solve an equation.**

A survival function is $S(t) = e^{-0.04t}$ for $t \geq 0$. Find the time $t$ at which exactly 25% of the population survives.

Set $S(t) = 0.25$:
$$
e^{-0.04t} = 0.25
$$

Apply $\ln$ (the inverse of $e^{(\cdot)}$) to both sides:
$$
-0.04t = \ln(0.25) = -\ln(4) \approx -1.3863
$$
$$
t = \frac{1.3863}{0.04} \approx 34.66 \text{ years}
$$

*This is function composition in reverse* — we applied $f^{-1} = \ln$ to undo $f = e^{(\cdot)}$.

### 4. Practice Problems

Attempt before checking solutions.

**Problem 1.** Let $f(x) = 3x + 1$ and $g(x) = x^2 - 4$.
- (a) Find $(f \circ g)(2)$.
- (b) Find $(g \circ f)(2)$.
- (c) Are the two the same? Why or why not?

**Problem 2.** Let $h(x) = \ln(2x - 6)$. State the domain of $h$ and find $h(5)$.

**Problem 3.** A fund grows at force of interest $\delta = 0.05$ per year (continuous compounding), so an initial amount $P$ grows to $A(t) = Pe^{0.05t}$ after $t$ years. At what time does the fund first reach double its initial value?

**Problem 4.** Let $f(x) = e^x$ and $g(x) = 3\ln(x)$.
- (a) Find $(f \circ g)(x)$ and simplify.
- (b) What is the domain of $f \circ g$?

### 5. Key Takeaway

> Function composition is a *pipeline* — always evaluate the inner function first — and the inverse function *undoes* whatever the original function did, which is exactly why exponentiating undoes a logarithm and vice versa.

---

### 6. Practice Problem Solutions

**Problem 1.**

(a) $(f \circ g)(2) = f(g(2)) = f(2^2 - 4) = f(0) = 3(0) + 1 = \mathbf{1}$.

(b) $(g \circ f)(2) = g(f(2)) = g(3(2)+1) = g(7) = 7^2 - 4 = \mathbf{45}$.

(c) No — $1 \neq 45$. Composition is generally **not commutative**: $f \circ g \neq g \circ f$.

---

**Problem 2.**

Need $2x - 6 > 0 \Rightarrow x > 3$. **Domain: $(3, \infty)$.**

$h(5) = \ln(2(5) - 6) = \ln(4) \approx 1.386$.

---

**Problem 3.**

Set $Pe^{0.05t} = 2P$, so $e^{0.05t} = 2$.

$$
0.05t = \ln(2) \approx 0.6931 \implies t = \frac{0.6931}{0.05} \approx \mathbf{13.86 \text{ years}}
$$

*(This is the "Rule of 70" approximation in action: $\approx 0.693/\delta$.)*

---

**Problem 4.**

(a) $(f \circ g)(x) = e^{g(x)} = e^{3\ln(x)} = e^{\ln(x^3)} = \mathbf{x^3}$.

(Recall $e^{\ln(\cdot)} = $ identity, and $3\ln(x) = \ln(x^3)$.)

(b) Domain of $g(x) = 3\ln(x)$ is $x > 0$, and any positive $x$ gives a real $g(x)$, which $f$ accepts everywhere. **Domain: $x > 0$.**

---

## Lesson 3 — Sequences: Arithmetic Sequences and Series

**Date:** 2026-07-02

### 1. Concept Introduction

An **arithmetic sequence** is one of the two fundamental sequence types you'll use across all three exams. It's defined by a constant *difference* between consecutive terms. Here's why it matters for actuarial work:

- **Exam 2 (Financial Mathematics):** Increasing and decreasing annuities pay amounts like $1, 2, 3, \ldots, n$ — an arithmetic stream of cash flows. The present-value formulas for these annuities are built directly from the arithmetic series formula.
- **MAS-I (Statistics):** Summation formulas appear constantly when computing expected values of discrete distributions, especially for linear functions of counts.
- **General problem-solving:** Many exam problems phrase a pattern of payments or losses as "increasing by a fixed amount each period" — recognizing this as arithmetic immediately tells you which formula to reach for.

Today: recognize arithmetic sequences, find any term, and sum them efficiently.

### 2. Mathematical Foundation

**Arithmetic sequence.** A sequence $a_1, a_2, a_3, \ldots$ is arithmetic if there exists a constant **common difference** $d$ such that:
$$a_n = a_{n-1} + d \quad \text{for all } n \geq 2$$

**General term (explicit formula):**
$$\boxed{a_n = a_1 + (n-1)d}$$

where $a_1$ is the first term and $d = a_2 - a_1$.

*Mnemonic:* You add $d$ exactly $(n-1)$ times to get from the 1st term to the $n$th term.

**Partial sum (arithmetic series).** The sum of the first $n$ terms, $S_n = a_1 + a_2 + \cdots + a_n$:

$$\boxed{S_n = \frac{n}{2}(a_1 + a_n) = \frac{n}{2}\bigl[2a_1 + (n-1)d\bigr]}$$

**Why does this formula work?** The classic trick: write $S_n$ forwards and backwards, then add term-by-term.

$$S_n = a_1 + (a_1+d) + (a_1+2d) + \cdots + a_n$$
$$S_n = a_n + (a_n-d) + (a_n-2d) + \cdots + a_1$$

Adding: every column sums to $a_1 + a_n$, and there are $n$ columns:
$$2S_n = n(a_1 + a_n) \implies S_n = \frac{n}{2}(a_1 + a_n). \quad \checkmark$$

**Important special case — sum of the first $n$ positive integers:**
$$1 + 2 + 3 + \cdots + n = \frac{n(n+1)}{2}$$

This is $S_n$ with $a_1 = 1$ and $d = 1$. You will use this constantly in later lessons on expected values.

### 3. Worked Examples

**Example 1 — Find the $n$th term.**

An insurance company pays claims of $500, 700, 900, 1100, \ldots$ in successive years (increasing by $200 each year). What is the claim in year 10?

Identify: $a_1 = 500$, $d = 200$.

$$a_{10} = 500 + (10-1)(200) = 500 + 1800 = \$2{,}300$$

---

**Example 2 — Sum of an arithmetic series.**

Using the claim pattern from Example 1, what is the *total* of all claims paid over 10 years?

$$S_{10} = \frac{10}{2}(a_1 + a_{10}) = 5(500 + 2300) = 5 \times 2800 = \$14{,}000$$

*Alternatively:* $S_{10} = \frac{10}{2}[2(500) + (10-1)(200)] = 5[1000 + 1800] = 5 \times 2800 = \$14{,}000$. ✓

---

**Example 3 — Connecting to annuities (a preview of Exam 2 Lesson 37).**

An annuity pays $k$ at the end of year $k$ for $k = 1, 2, 3, \ldots, n$. The payments form an arithmetic sequence $1, 2, 3, \ldots, n$ with $a_1 = 1$ and $d = 1$.

The *undiscounted* total of all payments is:
$$S_n = 1 + 2 + 3 + \cdots + n = \frac{n(n+1)}{2}$$

For example, with $n = 5$: $S_5 = \frac{5 \times 6}{2} = 15$. You pay a total of 15 across 5 years before we even apply time-value discounting. When we add interest (Exam 2), we'll weight each payment by a discount factor — but recognizing the arithmetic structure is the first step.

---

**Example 4 — Solving for $n$ (working backwards).**

The sum of the first $n$ positive integers equals 105. Find $n$.

$$\frac{n(n+1)}{2} = 105 \implies n(n+1) = 210$$

Try $n = 14$: $14 \times 15 = 210$. ✓ So $n = 14$.

(Could also solve the quadratic $n^2 + n - 210 = 0$ via the quadratic formula if the answer isn't obvious.)

### 4. Practice Problems

Try these before checking solutions at the end.

**Problem 1.** An arithmetic sequence has first term $a_1 = 8$ and common difference $d = -3$.
- (a) Write out the first 5 terms.
- (b) Find $a_{20}$.
- (c) Find $S_{20}$.

**Problem 2.** Find the sum of all even integers from 2 to 100 (i.e., $2 + 4 + 6 + \cdots + 100$).

**Problem 3.** A loss payment increases arithmetically: the first year's loss is \$1,000, and each subsequent year the loss grows by \$250. After how many years does the *cumulative* total loss first exceed \$20,000?

**Problem 4.** Show using the partial-sum formula that $1 + 2 + \cdots + n = \dfrac{n(n+1)}{2}$ by plugging in $a_1 = 1$, $d = 1$ into the formula $S_n = \dfrac{n}{2}[2a_1 + (n-1)d]$.

### 5. Key Takeaway

> An arithmetic sequence adds a constant $d$ each step; to sum the first $n$ terms quickly, use $S_n = \tfrac{n}{2}(a_1 + a_n)$ — a formula you'll reach for again the moment increasing annuities appear in Exam 2.

---

### 6. Practice Problem Solutions

**Problem 1.**

(a) Start at 8, subtract 3 each time: $8, 5, 2, -1, -4$.

(b) $a_{20} = 8 + (20-1)(-3) = 8 - 57 = \mathbf{-49}$.

(c) $S_{20} = \dfrac{20}{2}(8 + (-49)) = 10 \times (-41) = \mathbf{-410}$.

---

**Problem 2.**

The sequence $2, 4, 6, \ldots, 100$ has $a_1 = 2$, $d = 2$, $a_n = 100$.

Number of terms: $a_n = 2 + (n-1)(2) = 100 \Rightarrow 2n = 100 \Rightarrow n = 50$.

$$S_{50} = \frac{50}{2}(2 + 100) = 25 \times 102 = \mathbf{2{,}550}$$

*(Equivalently: $2(1 + 2 + \cdots + 50) = 2 \cdot \frac{50 \times 51}{2} = 2{,}550$.)*

---

**Problem 3.**

Here $a_1 = 1000$, $d = 250$. We need the smallest $n$ such that $S_n > 20000$.

$$S_n = \frac{n}{2}[2(1000) + (n-1)(250)] = \frac{n}{2}[2000 + 250n - 250] = \frac{n}{2}[1750 + 250n]$$
$$= \frac{n(1750 + 250n)}{2} = \frac{250n^2 + 1750n}{2} = 125n^2 + 875n$$

Set $125n^2 + 875n > 20000$:
$$n^2 + 7n > 160$$
$$n^2 + 7n - 160 > 0$$

Quadratic formula: $n = \dfrac{-7 + \sqrt{49 + 640}}{2} = \dfrac{-7 + \sqrt{689}}{2} \approx \dfrac{-7 + 26.25}{2} \approx 9.62$.

Since $n$ must be a whole number, check $n = 10$:
$$S_{10} = 125(100) + 875(10) = 12500 + 8750 = 21{,}250 > 20{,}000. \checkmark$$

Check $n = 9$: $S_9 = 125(81) + 875(9) = 10125 + 7875 = 18{,}000 < 20{,}000$.

**Answer: after 10 years.**

---

**Problem 4.**

Plug $a_1 = 1$, $d = 1$ into $S_n = \dfrac{n}{2}[2a_1 + (n-1)d]$:

$$S_n = \frac{n}{2}[2(1) + (n-1)(1)] = \frac{n}{2}[2 + n - 1] = \frac{n}{2}(n+1) = \frac{n(n+1)}{2}. \quad \blacksquare$$

---

## Lesson 4 — Sequences: Geometric Sequences and Series (Critical for Annuities Later)

**Date:** 2026-07-03

### 1. Concept Introduction

If arithmetic sequences add a constant amount each step, **geometric sequences** *multiply* by a constant ratio each step. This single idea is the mathematical backbone of almost every compound-interest formula you'll meet starting in Lesson 26:

- **Exam 2 (Financial Mathematics):** The present value of an annuity — a stream of level payments — is literally a geometric series in disguise, because each payment is discounted by one more factor of $v = \frac{1}{1+i}$ than the last. The annuity formulas $a_{\overline{n}|}$ and $s_{\overline{n}|}$ that you'll memorize in a few weeks are just the geometric series sum formula wearing actuarial notation.
- **Exam 1 (Probability):** The geometric *distribution* (Lesson 26 in Phase 1) — modeling the number of trials until a first success — has a PMF built directly from geometric series, and its mean/variance derivations depend on summing geometric series.
- **General finance:** Any "grows by the same percentage each period" pattern (population growth, investment growth, depreciation) is geometric, not arithmetic — mixing the two up is one of the most common early mistakes.

Master this today, and the annuity chapter later will feel like relabeling something you already know.

### 2. Mathematical Foundation

**Geometric sequence.** A sequence $a_1, a_2, a_3, \ldots$ is geometric if there is a constant **common ratio** $r$ such that:
$$a_n = a_{n-1} \cdot r \quad \text{for all } n \geq 2$$

**General term (explicit formula):**
$$\boxed{a_n = a_1 \cdot r^{\,n-1}}$$

*Mnemonic:* you multiply by $r$ exactly $(n-1)$ times to travel from the 1st term to the $n$th term — the multiplicative twin of the arithmetic formula's "$+(n-1)d$."

**Partial sum (finite geometric series).** The sum of the first $n$ terms, $S_n = a_1 + a_2 + \cdots + a_n$, for $r \neq 1$:

$$\boxed{S_n = a_1 \cdot \frac{1 - r^n}{1 - r}}$$

**Why does this formula work?** Multiply $S_n$ by $r$ and subtract:
$$S_n = a_1 + a_1 r + a_1 r^2 + \cdots + a_1 r^{n-1}$$
$$rS_n = \phantom{a_1 + {}} a_1 r + a_1 r^2 + \cdots + a_1 r^{n-1} + a_1 r^n$$

Subtracting the second line from the first, everything cancels except the first and last terms:
$$S_n - rS_n = a_1 - a_1 r^n \implies S_n(1-r) = a_1(1 - r^n) \implies S_n = a_1\frac{1-r^n}{1-r}. \quad \checkmark$$

**Infinite geometric series.** If $|r| < 1$, then $r^n \to 0$ as $n \to \infty$, so the sum converges:
$$\boxed{S_\infty = \frac{a_1}{1-r}, \qquad |r| < 1}$$

This is exactly why a **perpetuity** (an annuity that pays forever) has a finite present value — each payment is discounted by $v^k$ with $v < 1$, so the infinite sum of payments still converges to a finite number. You'll see this formalized in Lesson 34 (Perpetuities).

**Actuarial preview — the connection to annuities.** An annuity-immediate paying $1 at the end of each year for $n$ years, valued at interest rate $i$ (with $v = \frac{1}{1+i}$), has present value:
$$PV = v + v^2 + v^3 + \cdots + v^n$$
This is a geometric series with $a_1 = v$ and common ratio $r = v$. Applying the formula above:
$$PV = v \cdot \frac{1 - v^n}{1 - v}$$
That expression — after a little algebra — becomes the annuity symbol $a_{\overline{n}|i}$ you'll formally meet in Lesson 29. Nothing new will be happening there mathematically; it's this formula with actuarial notation attached.

### 3. Worked Examples

**Example 1 — Find the $n$th term.**

A city's population grows by 3% each year. This year's population is 50,000. What will the population be in 10 years?

Identify: $a_1 = 50{,}000$ (this year, treat as term 1), $r = 1.03$.

$$a_{11} = 50{,}000 \times (1.03)^{10} \approx 50{,}000 \times 1.3439 \approx 67{,}196$$

(Note: "in 10 years" means 10 steps forward, i.e., term 11 if term 1 is *now*. Watch this off-by-one carefully — it's the single most common geometric-sequence error on exams.)

---

**Example 2 — Sum of a finite geometric series.**

An investor deposits $1,000 at the start of year 1 into a fund. Ignoring interest for now, suppose instead a *different* pattern applies: contributions of $100, 200, 400, 800, \ldots$ (doubling each year) are made for 6 years. Find the total contributed.

Identify: $a_1 = 100$, $r = 2$, $n = 6$.

$$S_6 = 100 \cdot \frac{1 - 2^6}{1 - 2} = 100 \cdot \frac{1 - 64}{-1} = 100 \cdot \frac{-63}{-1} = 100 \times 63 = \$6{,}300$$

---

**Example 3 — Infinite geometric series (perpetuity preview).**

A perpetuity pays $500 at the end of each year forever. If the annual effective interest rate is 5% ($v = \frac{1}{1.05}$), find the present value.

The payments' present values are $500v, 500v^2, 500v^3, \ldots$ — a geometric series with $a_1 = 500v$ and $r = v = \frac{1}{1.05} \approx 0.9524$.

$$PV = \frac{a_1}{1-r} = \frac{500v}{1-v}$$

Since $1 - v = 1 - \frac{1}{1.05} = \frac{0.05}{1.05}$, we get:

$$PV = \frac{500 \times \frac{1}{1.05}}{\frac{0.05}{1.05}} = \frac{500}{0.05} = \$10{,}000$$

*Shortcut worth remembering:* for a perpetuity-immediate of $1 per year, $PV = \frac{1}{i}$ exactly — you'll derive and use this constantly starting in Lesson 34.

---

**Example 4 — Solving for the number of terms.**

A machine depreciates at 10% per year (i.e., each year it retains 90% of last year's value). It originally cost $8,000. In what year does its value first drop below $3,000?

Value after $n$ years: $a_{n+1} = 8000(0.9)^n$ (treating the purchase as term 1, value after $n$ years as term $n+1$). We want the smallest $n$ with:

$$8000(0.9)^n < 3000$$
$$(0.9)^n < 0.375$$

Take $\ln$ of both sides (flip inequality since $\ln(0.9) < 0$):
$$n \ln(0.9) < \ln(0.375) \implies n > \frac{\ln(0.375)}{\ln(0.9)} = \frac{-0.9808}{-0.1054} \approx 9.31$$

So $n = 10$: check $8000(0.9)^{10} = 8000 \times 0.3487 \approx \$2{,}789 < \$3{,}000$. ✓. And $n=9$: $8000(0.9)^9 \approx \$3{,}099 > 3000$, not yet below.

**Answer: during year 10.**

### 4. Practice Problems

Try these before checking solutions in Section 6.

**Problem 1.** A geometric sequence has first term $a_1 = 6$ and common ratio $r = \frac{1}{2}$.
- (a) Write out the first 5 terms.
- (b) Find $a_8$.
- (c) Find $S_8$.

**Problem 2.** An investment of $2,000 grows at a rate such that it multiplies by 1.08 every year. Find its value after 15 years, and identify which term of a geometric sequence this corresponds to.

**Problem 3.** Find $S_\infty$ for the geometric series with $a_1 = 81$ and $r = -\frac{1}{3}$. (Note: $|r| < 1$ still guarantees convergence even when $r$ is negative.)

**Problem 4.** A perpetuity-immediate pays $1,200 per year forever, with annual effective interest rate $i = 0.06$. Find its present value using $S_\infty = \frac{a_1}{1-r}$ with $a_1 = 1200v$, $r = v$, and confirm it matches the shortcut $PV = \frac{1200}{i}$.

**Problem 5.** How many terms of the geometric series $3 + 6 + 12 + \cdots$ are needed for the sum to first exceed 1,500?

### 5. Key Takeaway

> A geometric sequence multiplies by a constant ratio $r$ each step ($a_n = a_1 r^{n-1}$), its finite sum is $S_n = a_1\frac{1-r^n}{1-r}$, and when $|r|<1$ the infinite sum $\frac{a_1}{1-r}$ converges — the exact reason perpetuities have a finite price and the direct algebraic ancestor of every annuity formula you're about to learn.

---

### 6. Practice Problem Solutions

**Problem 1.**

(a) Start at 6, multiply by $\tfrac12$ each time: $6, 3, 1.5, 0.75, 0.375$.

(b) $a_8 = 6 \left(\tfrac12\right)^7 = 6 \times \dfrac{1}{128} = \dfrac{6}{128} = \mathbf{0.046875}$.

(c) $S_8 = 6 \cdot \dfrac{1 - (1/2)^8}{1 - 1/2} = 6 \cdot \dfrac{1 - 1/256}{1/2} = 12\left(1 - \dfrac{1}{256}\right) = 12 \times \dfrac{255}{256} \approx \mathbf{11.953}$.

---

**Problem 2.**

$a_1 = 2000$ (now, term 1), $r = 1.08$. Value after 15 years is term 16:

$$a_{16} = 2000(1.08)^{15} \approx 2000 \times 3.1722 \approx \mathbf{\$6{,}344.30}$$

---

**Problem 3.**

$$S_\infty = \frac{81}{1-(-1/3)} = \frac{81}{4/3} = 81 \times \frac{3}{4} = \mathbf{60.75}$$

---

**Problem 4.**

$v = \dfrac{1}{1.06} \approx 0.94340$. Then $a_1 = 1200v \approx 1130.19$, and $1 - r = 1 - v = \dfrac{i}{1+i} = \dfrac{0.06}{1.06} \approx 0.056604$.

$$S_\infty = \frac{1200v}{1-v} = \frac{1200 \times \frac{1}{1.06}}{\frac{0.06}{1.06}} = \frac{1200}{0.06} = \mathbf{\$20{,}000}$$

Matches the shortcut $PV = \dfrac{1200}{0.06} = 20{,}000$. ✓

---

**Problem 5.**

$a_1 = 3$, $r = 2$. $S_n = 3\cdot\dfrac{2^n - 1}{2-1} = 3(2^n - 1)$. Need $3(2^n-1) > 1500 \Rightarrow 2^n - 1 > 500 \Rightarrow 2^n > 501$.

$2^8 = 256$, $2^9 = 512 > 501$. So $n = 9$.

Check: $S_9 = 3(2^9 - 1) = 3(511) = 1533 > 1500$. ✓ $S_8 = 3(255) = 765 < 1500$.

**Answer: 9 terms.**

---

## Lesson 5 — Introduction to Limits and Continuity

**Date:** 2026-07-04

### 1. Concept Introduction

Today we cross from algebra into calculus, starting with the idea that makes calculus work: the **limit** — what a function's output approaches as its input approaches some value, whether or not it ever gets there exactly. This single idea underlies almost everything ahead:

- **Force of interest** ($\delta$, formally defined in Lesson 27) is the limit of the nominal interest rate as the compounding frequency grows without bound: $\delta = \lim_{m \to \infty} i^{(m)}$. Continuous compounding — the formula $A = Pe^{it}$ you've already glimpsed — *is* a limit.
- **Derivatives** (Lesson 6, tomorrow) are defined as a limit of a difference quotient. Every rate-of-change concept in this course — including the force of mortality/hazard rate you'll meet later — rests on this.
- **Continuity** determines whether a distribution's CDF has "jumps" (discrete random variables) or is perfectly smooth (continuous random variables) — the dividing line between the two branches of Exam 1 probability theory.

Limits let us make precise sense of "gets arbitrarily close to" without division by zero or infinity ever actually happening.

### 2. Mathematical Foundation

**Informal definition.** We write
$$\lim_{x \to a} f(x) = L$$
if $f(x)$ gets arbitrarily close to $L$ as $x$ gets arbitrarily close to $a$ (from either side), **regardless of whether $f(a)$ itself is defined or equals $L$.**

**One-sided limits.**
- Left-hand limit: $\displaystyle\lim_{x \to a^-} f(x)$ — approach $a$ from values less than $a$.
- Right-hand limit: $\displaystyle\lim_{x \to a^+} f(x)$ — approach $a$ from values greater than $a$.

$$\boxed{\lim_{x\to a} f(x) \text{ exists} \iff \lim_{x\to a^-}f(x) = \lim_{x\to a^+}f(x)}$$

**Limit laws.** If $\lim_{x\to a} f(x) = L$ and $\lim_{x\to a}g(x) = M$ (both finite):

| Rule | Statement |
|---|---|
| Sum | $\lim [f(x)+g(x)] = L + M$ |
| Constant multiple | $\lim [c\cdot f(x)] = cL$ |
| Product | $\lim [f(x)g(x)] = LM$ |
| Quotient | $\lim \dfrac{f(x)}{g(x)} = \dfrac{L}{M}$, provided $M \neq 0$ |

**Common techniques when direct substitution gives $\frac{0}{0}$:**
1. **Factor and cancel** — factor numerator/denominator, cancel the common term causing the zero.
2. **Rationalize** — multiply by a conjugate to clear a square root.
3. **Recognize a known limit** — e.g., the compounding limit below.

**A key limit for this course (stated without proof; you'll prove a version of it once derivatives are available):**
$$\boxed{\lim_{m \to \infty} \left(1 + \frac{x}{m}\right)^m = e^x}$$

This single limit is *the* bridge between periodic compound interest and continuous compounding — see Example 1.

**Continuity.** A function $f$ is **continuous at $x=a$** if all three conditions hold:
1. $f(a)$ is defined,
2. $\displaystyle\lim_{x\to a} f(x)$ exists,
3. $\displaystyle\lim_{x\to a} f(x) = f(a)$.

If $f$ is continuous at every point in its domain, we just say "$f$ is continuous." Polynomials, $e^x$, and $\ln(x)$ (on $x>0$) are continuous everywhere on their domains — you rarely need to check these directly, only piecewise-defined functions.

**Types of discontinuity:**

| Type | What happens | Actuarial relevance |
|---|---|---|
| Removable | Limit exists but $\neq f(a)$, or $f(a)$ undefined | A "hole" — rare in practice, mostly an algebra artifact |
| Jump | Left and right limits exist but differ | A discrete random variable's CDF jumps at each possible value |
| Infinite | $f(x) \to \pm\infty$ | E.g., a density blowing up at a boundary |

**Why this matters for distributions (preview):** A random variable is called **continuous** precisely when its CDF $F(x) = P(X \le x)$ is a continuous function — no jumps, meaning no single value carries positive probability. A **discrete** random variable's CDF is a step function, i.e., it has jump discontinuities exactly at the values the variable can take. You'll formalize this in Lessons 18–19.

### 3. Worked Examples

**Example 1 — Deriving continuous compounding from a limit.**

An account pays nominal annual rate $i$, compounded $m$ times per year, for $t$ years. The accumulated value of $P$ is $P\left(1+\frac{i}{m}\right)^{mt}$. Find what happens as compounding frequency $m \to \infty$ (i.e., "continuous compounding").

$$
\lim_{m\to\infty} P\left(1+\frac{i}{m}\right)^{mt} = P\lim_{m\to\infty}\left[\left(1+\frac{i}{m}\right)^{m}\right]^{t} = P\left[e^{i}\right]^t = Pe^{it}
$$

using the boxed limit above with $x = i$. This is exactly the continuous-compounding formula from Lesson 1 — now you can see *where it comes from*, not just what it looks like.

---

**Example 2 — Factor-and-cancel limit (a "$\frac{0}{0}$" form).**

Evaluate $\displaystyle\lim_{x\to 3} \frac{x^2 - 9}{x-3}$.

Direct substitution gives $\frac{0}{0}$ — indeterminate, not "the answer is zero." Factor:
$$
\frac{x^2-9}{x-3} = \frac{(x-3)(x+3)}{x-3} = x+3 \quad \text{(valid for all } x \neq 3\text{)}
$$
$$
\lim_{x\to 3}\frac{x^2-9}{x-3} = \lim_{x\to 3}(x+3) = 6
$$

Note: $f(x) = \frac{x^2-9}{x-3}$ is *undefined* at $x=3$ (a hole), but the limit still exists and equals 6 — the limit doesn't care what happens exactly at $x=3$, only nearby.

---

**Example 3 — Continuity check on a piecewise survival-type function.**

A model proposes the following function for $P(X > x)$ for a policy's claim-size random variable:
$$
S(x) = \begin{cases} 1 - 0.1x & 0 \le x < 5 \\ 0.6 - 0.05x & 5 \le x \le 12 \end{cases}
$$
Is $S(x)$ continuous at $x = 5$ (a requirement for $X$ to be treated as a continuous random variable there)?

Check the three conditions at $a=5$:
- $S(5) = 0.6 - 0.05(5) = 0.6-0.25 = 0.35$ (defined, using the second piece since $5$ falls in $[5,12]$).
- Left limit: $\displaystyle\lim_{x\to 5^-}(1-0.1x) = 1 - 0.1(5) = 0.5$.
- Right limit: $\displaystyle\lim_{x\to 5^+}(0.6-0.05x) = 0.6 - 0.05(5) = 0.35$.

Left limit ($0.5$) $\neq$ right limit ($0.35$), so $\lim_{x\to5} S(x)$ **does not exist** — $S$ has a **jump discontinuity** at $x=5$. This function is *not* continuous there, so as written it cannot be the survival function of a purely continuous random variable (it would imply a point mass, or simply an error in the model). Spotting this kind of flaw by checking continuity is a real skill you'll use when validating loss models later in this course.

### 4. Practice Problems

Attempt before checking solutions in Section 6.

**Problem 1.** Evaluate $\displaystyle\lim_{x\to 4}\frac{x^2-16}{x-4}$.

**Problem 2.** Evaluate $\displaystyle\lim_{x\to 0}\frac{\sqrt{x+9}-3}{x}$ (hint: rationalize by multiplying by $\frac{\sqrt{x+9}+3}{\sqrt{x+9}+3}$).

**Problem 3.** Using $\lim_{m\to\infty}\left(1+\frac{x}{m}\right)^m = e^x$, find $\displaystyle\lim_{m\to\infty}\left(1+\frac{0.08}{m}\right)^{5m}$, and interpret the result as an accumulated value of \$1 at nominal rate 8%, compounded continuously, over 5 years.

**Problem 4.** Let $f(x) = \begin{cases} x^2 & x < 2 \\ c & x = 2 \\ 3x - 2 & x > 2\end{cases}$. Find the value of $c$ that makes $f$ continuous at $x=2$.

**Problem 5.** A discrete random variable $X$ takes values $0, 1, 2$ with $P(X=0)=0.5$, $P(X=1)=0.3$, $P(X=2)=0.2$. Its CDF is $F(x) = P(X \le x)$. Without graphing, state at which values of $x$ the CDF $F$ has jump discontinuities, and what the size of each jump is.

### 5. Key Takeaway

> A limit describes what a function approaches — not necessarily what it equals — at a point; continuity is the special case where the limit *does* equal the function's actual value there, and it's exactly this distinction (smooth vs. jumpy) that separates continuous random variables from discrete ones later in this course.

---

### 6. Practice Problem Solutions

**Problem 1.**

$$
\frac{x^2-16}{x-4} = \frac{(x-4)(x+4)}{x-4} = x+4 \implies \lim_{x\to4}(x+4) = \mathbf{8}
$$

---

**Problem 2.**

$$
\frac{\sqrt{x+9}-3}{x}\cdot\frac{\sqrt{x+9}+3}{\sqrt{x+9}+3} = \frac{(x+9)-9}{x(\sqrt{x+9}+3)} = \frac{x}{x(\sqrt{x+9}+3)} = \frac{1}{\sqrt{x+9}+3}
$$

$$
\lim_{x\to0}\frac{1}{\sqrt{x+9}+3} = \frac{1}{\sqrt{9}+3} = \frac{1}{6}
$$

**Answer: $\dfrac{1}{6}$.**

---

**Problem 3.**

$$
\lim_{m\to\infty}\left(1+\frac{0.08}{m}\right)^{5m} = \lim_{m\to\infty}\left[\left(1+\frac{0.08}{m}\right)^m\right]^5 = \left(e^{0.08}\right)^5 = e^{0.4} \approx \mathbf{1.4918}
$$

Interpretation: \$1 invested at nominal annual rate 8%, compounded continuously, grows to about \$1.4918 after 5 years — matching $A = Pe^{\delta t}$ with $\delta = 0.08$, $t=5$.

---

**Problem 4.**

For continuity at $x=2$, need $\lim_{x\to2^-}f(x) = \lim_{x\to2^+}f(x) = f(2) = c$.

Left limit: $\lim_{x\to2^-} x^2 = 4$.
Right limit: $\lim_{x\to2^+} (3x-2) = 3(2)-2 = 4$.

Both equal 4, so set $c = \mathbf{4}$.

---

**Problem 5.**

$F(x)$ is a step function that jumps at each value $X$ can take: $x=0$, $x=1$, $x=2$.

- At $x=0$: jump of size $P(X=0) = 0.5$ (from $F=0$ to $F=0.5$).
- At $x=1$: jump of size $P(X=1) = 0.3$ (from $F=0.5$ to $F=0.8$).
- At $x=2$: jump of size $P(X=2) = 0.2$ (from $F=0.8$ to $F=1.0$).

This is the general rule: for a discrete random variable, the CDF jumps at every value with positive probability, and the jump size equals that probability.

---

## Lesson 6 — Derivatives: Definition and Basic Rules (Power, Product, Quotient)

**Date:** 2026-07-08

### 1. Concept Introduction

Yesterday's lesson built the limit; today we use it to define the single most important tool in continuous mathematics: the **derivative** — the instantaneous rate of change of a function. If a limit asks "what value are we approaching?", a derivative asks "how fast are we changing right now?"

Derivatives are everywhere in actuarial work:

- **Force of interest.** If $A(t)$ is an account balance at time $t$, then $A'(t)$ is how fast money is growing at instant $t$, and $\delta_t = A'(t)/A(t)$ is the *force of interest* — the relative growth rate. This is a core Exam 2 (FM) concept.
- **Force of mortality / hazard rate.** The instantaneous rate of death (or failure, or claim occurrence) at age $x$ is a derivative of survival probabilities — central to life contingencies and MAS-I survival models.
- **Densities from CDFs.** For a continuous random variable, the PDF is the derivative of the CDF: $f(x) = F'(x)$. You will differentiate CDFs constantly on Exam 1.
- **Sensitivity.** Duration of a bond (Phase 1, Exam 2) is essentially a derivative: how much price changes per unit change in interest rate.

Today: the definition, and the three workhorse rules — power, product, quotient. Tomorrow: chain rule.

### 2. Mathematical Foundation

**Definition.** The derivative of $f$ at $x$ is

$$
f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
$$

provided the limit exists. The fraction is the slope of a secant line through $(x, f(x))$ and $(x+h, f(x+h))$; the limit turns it into the slope of the *tangent* line. Notation: $f'(x)$, $\dfrac{df}{dx}$, $\dfrac{d}{dx}f(x)$ all mean the same thing.

**Differentiability implies continuity** (but not conversely — $f(x)=|x|$ is continuous at 0 yet has no derivative there, since the slope jumps from $-1$ to $+1$).

**Basic derivatives** (memorize cold):

| $f(x)$ | $f'(x)$ |
|---|---|
| $c$ (constant) | $0$ |
| $x^n$ (any real $n$) | $n\,x^{n-1}$ |
| $e^x$ | $e^x$ |
| $e^{kx}$ | $k\,e^{kx}$ |
| $\ln x$ | $1/x$ |
| $a^x$ | $a^x \ln a$ |

**Linearity.** $\dfrac{d}{dx}\left[a f(x) + b g(x)\right] = a f'(x) + b g'(x)$.

**Product rule.**

$$
(fg)' = f'g + fg'
$$

**Quotient rule.**

$$
\left(\frac{f}{g}\right)' = \frac{f'g - fg'}{g^2}, \qquad g(x) \neq 0
$$

*Sketch of the product rule proof* (worth seeing once): add and subtract $f(x+h)g(x)$ in the numerator of the difference quotient:

$$
\frac{f(x+h)g(x+h) - f(x)g(x)}{h}
= \frac{f(x+h)-f(x)}{h}\,g(x+h) + f(x)\,\frac{g(x+h)-g(x)}{h}
$$

As $h \to 0$, the two difference quotients become $f'(x)$ and $g'(x)$, and $g(x+h) \to g(x)$ by continuity. Hence $(fg)' = f'g + fg'$. ∎

**Two exam-critical shortcuts from the power rule** ($n$ can be negative or fractional):

$$
\frac{d}{dx}\,\frac{1}{x^2} = \frac{d}{dx}\,x^{-2} = -2x^{-3}, \qquad
\frac{d}{dx}\,\sqrt{x} = \frac{d}{dx}\,x^{1/2} = \frac{1}{2\sqrt{x}}
$$

### 3. Worked Examples

**Example 1 — from the definition.** Compute $f'(x)$ for $f(x) = x^2$ directly from the limit definition.

$$
f'(x) = \lim_{h\to 0}\frac{(x+h)^2 - x^2}{h}
= \lim_{h\to 0}\frac{2xh + h^2}{h}
= \lim_{h\to 0}\,(2x + h) = 2x
$$

This matches the power rule with $n=2$. Note how the troublesome $h$ in the denominator cancels *before* we take the limit — the same algebraic move as in Lesson 5.

---

**Example 2 — force of interest.** An account grows as $A(t) = 1000\,e^{0.05t}$ (continuous compounding at 5%). Find the instantaneous growth rate $A'(t)$ and the relative growth rate $A'(t)/A(t)$.

Using $\frac{d}{dx}e^{kx} = ke^{kx}$:

$$
A'(t) = 1000 \cdot 0.05\,e^{0.05t} = 50\,e^{0.05t}
$$

At $t=0$ the account grows at \$50/year; at $t=10$, at $50e^{0.5} \approx \$82.44$/year — the dollar growth accelerates. But the *relative* rate is constant:

$$
\frac{A'(t)}{A(t)} = \frac{50\,e^{0.05t}}{1000\,e^{0.05t}} = 0.05
$$

That constant, 5%, is the force of interest $\delta$. Continuous compounding means constant force of interest — a fact you'll use repeatedly on Exam 2.

---

**Example 3 — product and quotient rules.** Differentiate

(a) $p(x) = x^3 \ln x$

Product rule with $f = x^3$, $g = \ln x$:

$$
p'(x) = 3x^2 \cdot \ln x + x^3 \cdot \frac{1}{x} = 3x^2 \ln x + x^2 = x^2(3\ln x + 1)
$$

(b) $q(x) = \dfrac{e^x}{x^2 + 1}$

Quotient rule with $f = e^x$, $g = x^2+1$:

$$
q'(x) = \frac{e^x(x^2+1) - e^x(2x)}{(x^2+1)^2} = \frac{e^x(x^2 - 2x + 1)}{(x^2+1)^2} = \frac{e^x (x-1)^2}{(x^2+1)^2}
$$

Notice $q'(x) \ge 0$ everywhere (the square makes the numerator nonnegative), so $q$ is nondecreasing — reading qualitative behavior off a derivative like this is a habit worth building.

---

**Example 4 — PDF from a CDF (Exam 1 preview).** A random variable $X$ (a claim size, in thousands) has CDF

$$
F(x) = 1 - \frac{1}{(1+x)^2}, \qquad x \ge 0
$$

Find the PDF $f(x)$.

Write $F(x) = 1 - (1+x)^{-2}$ and differentiate with the power rule (the chain rule step here is gentle since the inner derivative is 1):

$$
f(x) = F'(x) = -(-2)(1+x)^{-3} = \frac{2}{(1+x)^3}, \qquad x \ge 0
$$

This is a **Pareto distribution** — one of the most common heavy-tailed claim-size models in casualty work, and a MAS-I regular. Differentiating a CDF to get a density is a mechanical skill you'll use on nearly every continuous-distribution problem.

### 4. Practice Problems

**Problem 1.** Using the *limit definition* (not the rules), find $f'(x)$ for $f(x) = \dfrac{1}{x}$.

**Problem 2.** Differentiate:
- (a) $g(x) = 4x^5 - \dfrac{3}{x} + 2\sqrt{x} - 7$
- (b) $h(x) = (x^2 + 1)e^x$
- (c) $k(x) = \dfrac{\ln x}{x}$

**Problem 3.** A fund's value is $V(t) = 500\,e^{0.04t} + 200$ (in dollars, $t$ in years). Find the force of interest $\delta_t = V'(t)/V(t)$ at $t = 0$, and explain briefly why it is *less* than 0.04.

**Problem 4.** A survival function is $S(x) = e^{-0.02x}$ for $x \ge 0$ (probability a machine survives past time $x$). The **hazard rate** is defined as $\mu(x) = -S'(x)/S(x)$. Compute $\mu(x)$ and interpret the result.

### 5. Key Takeaway

The derivative is a limit of slopes — master the power, product, and quotient rules now, because forces of interest, hazard rates, and PDFs are all just derivatives wearing actuarial clothing.

### 6. Practice Problem Solutions

**Problem 1.**

$$
f'(x) = \lim_{h\to0}\frac{\frac{1}{x+h} - \frac{1}{x}}{h}
= \lim_{h\to0}\frac{\frac{x - (x+h)}{x(x+h)}}{h}
= \lim_{h\to0}\frac{-h}{h\,x(x+h)}
= \lim_{h\to0}\frac{-1}{x(x+h)} = -\frac{1}{x^2}
$$

Consistent with the power rule: $\frac{d}{dx}x^{-1} = -x^{-2}$.

---

**Problem 2.**

(a) Rewrite: $g(x) = 4x^5 - 3x^{-1} + 2x^{1/2} - 7$.

$$
g'(x) = 20x^4 + 3x^{-2} + x^{-1/2} = 20x^4 + \frac{3}{x^2} + \frac{1}{\sqrt{x}}
$$

(b) Product rule:

$$
h'(x) = 2x\,e^x + (x^2+1)e^x = e^x(x^2 + 2x + 1) = e^x(x+1)^2
$$

(c) Quotient rule with $f = \ln x$, $g = x$:

$$
k'(x) = \frac{\frac{1}{x}\cdot x - \ln x \cdot 1}{x^2} = \frac{1 - \ln x}{x^2}
$$

(Positive for $x < e$, negative for $x > e$: the function $\frac{\ln x}{x}$ peaks at $x = e$.)

---

**Problem 3.**

$V'(t) = 500 \cdot 0.04\,e^{0.04t} = 20\,e^{0.04t}$. At $t=0$: $V'(0) = 20$ and $V(0) = 500 + 200 = 700$, so

$$
\delta_0 = \frac{20}{700} \approx 0.0286 \; (2.86\%)
$$

It is less than 4% because only the \$500 component earns interest; the idle \$200 inflates the denominator (total fund) without contributing to growth. The force of interest measures growth *relative to the whole fund*.

---

**Problem 4.**

$S'(x) = -0.02\,e^{-0.02x}$, so

$$
\mu(x) = -\frac{S'(x)}{S(x)} = \frac{0.02\,e^{-0.02x}}{e^{-0.02x}} = 0.02
$$

The hazard rate is **constant** at 0.02: the machine's instantaneous failure risk never changes with age. A constant hazard rate is the defining fingerprint of the **exponential distribution** (its "memoryless" property) — a fact you'll meet formally in Phase 1 and use on all three exams.

---

## Lesson 7 — Derivatives: Chain Rule and Applications (Rates of Change, Optimization)

**Date:** 2026-07-09

### 1. Concept Introduction

Yesterday you learned to differentiate basic functions and combine them with the product and quotient rules. But most functions in actuarial work are **compositions** — a function *inside* another function:

- Survival functions like $S(x) = e^{-0.001x^2}$ ($e^u$ with $u = -0.001x^2$ inside).
- The normal density $\frac{1}{\sqrt{2\pi}}e^{-x^2/2}$ — you cannot differentiate this without the chain rule.
- Pareto CDFs like $F(x) = 1 - \left(\frac{\theta}{\theta+x}\right)^\alpha$ — a power of a quotient. Differentiating CDFs to get PDFs is an everyday Exam 1 move.
- Present values like $v^t = (1+i)^{-t}$ viewed as functions of $i$ (this derivative *is* bond duration on Exam 2).

The chain rule is the tool for all of these. Today we also get our first payoff from calculus: **optimization** — finding where a function is maximized or minimized. Insurers optimize constantly: what premium maximizes expected profit? What retention level minimizes cost? On the exams, optimization appears directly (max/min problems) and indirectly (mode of a distribution = where the density peaks).

### 2. Mathematical Foundation

**The chain rule.** If $y = f(g(x))$, then

$$
\frac{dy}{dx} = f'(g(x)) \cdot g'(x)
$$

In Leibniz notation, with $u = g(x)$: $\dfrac{dy}{dx} = \dfrac{dy}{du}\cdot\dfrac{du}{dx}$ — "derivative of the outside (evaluated at the inside) times derivative of the inside."

**The three patterns you'll use constantly** (memorize these as templates, $u = u(x)$):

| Pattern | Derivative |
|---|---|
| $e^{u}$ | $e^{u}\cdot u'$ |
| $\ln(u)$ | $\dfrac{u'}{u}$ |
| $u^{n}$ | $n\,u^{n-1}\cdot u'$ |

The chain rule stacks with product/quotient rules and with itself (compositions of compositions): work from the outside in, one layer at a time.

**Optimization recipe.** To find extrema of $f$ on an interval:

1. Compute $f'(x)$ and solve $f'(x) = 0$ (and note points where $f'$ doesn't exist). These are the **critical points**.
2. Classify each: **first-derivative test** ($f'$ changes $+\to-$: local max; $-\to+$: local min) or **second-derivative test** ($f''(x_0) < 0$: local max; $f''(x_0) > 0$: local min; $=0$: inconclusive).
3. For a *global* max/min on a closed interval, also compare against the endpoint values.

**Relative rates of change.** A quantity's *relative* (percentage) rate of change is $\frac{f'(t)}{f(t)} = \frac{d}{dt}\ln f(t)$ — the chain rule in reverse. This identity is why the force of interest satisfies $\delta_t = \frac{d}{dt}\ln A(t)$: logs turn relative growth into a plain derivative. You'll use it constantly in FM.

### 3. Worked Examples

**Example 1 — Chain rule on a survival function (hazard rate).**
A survival model uses $S(x) = e^{-0.001x^2}$ (probability a life aged 0 survives past age $x$). Find the force of mortality $\mu(x) = -\dfrac{S'(x)}{S(x)}$.

Outside function $e^u$, inside $u = -0.001x^2$ with $u' = -0.002x$:

$$
S'(x) = e^{-0.001x^2}\cdot(-0.002x)
$$

$$
\mu(x) = -\frac{-0.002x\,e^{-0.001x^2}}{e^{-0.001x^2}} = 0.002x
$$

The hazard rate *increases linearly with age* — contrast with Lesson 6's constant-hazard example. Chain rule in, aging pattern out.

**Example 2 — From CDF to PDF (Pareto).**
Losses follow $F(x) = 1 - \left(\dfrac{100}{100+x}\right)^{3}$ for $x > 0$. Find the density $f(x) = F'(x)$.

Rewrite for clean differentiation: $F(x) = 1 - 100^3(100+x)^{-3}$. Apply the $u^n$ pattern with $u = 100+x$, $u' = 1$:

$$
f(x) = -100^3 \cdot (-3)(100+x)^{-4}\cdot 1 = \frac{3\cdot 100^3}{(100+x)^4}
$$

Sanity check: $f(0) = \dfrac{3\cdot100^3}{100^4} = \dfrac{3}{100} = 0.03 > 0$. ✓ This is the Pareto density with $\alpha = 3$, $\theta = 100$ — you will do this exact manipulation dozens of times on Exam 1.

**Example 3 — Optimization: premium that maximizes expected profit.**
An insurer estimates that at premium $p$, it sells $n(p) = 10{,}000\,e^{-0.02p}$ policies (higher price → fewer buyers), and each policy costs \$40 in expected claims and expenses. Total expected profit:

$$
G(p) = 10{,}000\,(p-40)\,e^{-0.02p}
$$

Maximize. Product rule + chain rule:

$$
G'(p) = 10{,}000\left[1\cdot e^{-0.02p} + (p-40)\cdot(-0.02)e^{-0.02p}\right] = 10{,}000\,e^{-0.02p}\left[1 - 0.02(p-40)\right]
$$

Since $e^{-0.02p} > 0$ always, $G'(p) = 0$ exactly when $1 - 0.02(p-40) = 0$, i.e. $p - 40 = 50$, so $p^* = 90$.

Classify: for $p < 90$ the bracket is positive ($G' > 0$); for $p > 90$ it's negative ($G' < 0$). Profit rises then falls → **global maximum at $p^* = \$90$**. There the insurer sells $10{,}000e^{-1.8} \approx 1{,}653$ policies at \$50 margin each: expected profit $\approx \$82{,}650$.

Note the structure of the answer: optimal price = cost + $1/0.02$. The markup is governed by how price-sensitive demand is — a genuine pricing insight, not just calculus practice.

### 4. Practice Problems

**Problem 1.** Differentiate:
(a) $f(x) = (3x^2+1)^5$
(b) $g(t) = e^{-t^2/2}$
(c) $h(x) = \ln(x^2+4)$

**Problem 2.** Losses follow a Pareto CDF $F(x) = 1 - \left(\dfrac{200}{200+x}\right)^{2}$, $x>0$. Find the density $f(x)$ and evaluate $f(0)$.

**Problem 3.** A machine's survival function is $S(t) = e^{-0.05\,t^{1.5}}$, $t \ge 0$. Find the hazard rate $\mu(t) = -S'(t)/S(t)$. Is the failure risk increasing or decreasing with age? How does this differ from Lesson 6, Problem 4?

**Problem 4.** An insurer's expected profit (in \$ millions) from a reinsurance arrangement with retention level $x$ (in \$ millions) is modeled as $g(x) = x\,e^{-x/10}$ for $x \ge 0$. Find the retention that maximizes expected profit, verify it is a maximum with the second-derivative test, and give the maximum profit.

### 5. Key Takeaway

The chain rule — "derivative of the outside times derivative of the inside" — unlocks every composite function in actuarial math, and setting $f'(x)=0$ turns those derivatives into optimal prices, retentions, and distribution modes.

### 6. Practice Problem Solutions

**Problem 1.**

(a) $u = 3x^2+1$, $u' = 6x$:

$$
f'(x) = 5(3x^2+1)^4\cdot 6x = 30x\,(3x^2+1)^4
$$

(b) $u = -t^2/2$, $u' = -t$:

$$
g'(t) = -t\,e^{-t^2/2}
$$

(This is, up to a constant, the derivative of the standard normal density — file it away for Phase 1.)

(c) $u = x^2+4$, $u' = 2x$:

$$
h'(x) = \frac{2x}{x^2+4}
$$

---

**Problem 2.**

$F(x) = 1 - 200^2(200+x)^{-2}$, so

$$
f(x) = -200^2\cdot(-2)(200+x)^{-3} = \frac{2\cdot 200^2}{(200+x)^3}
$$

$$
f(0) = \frac{2\cdot 40{,}000}{200^3} = \frac{80{,}000}{8{,}000{,}000} = 0.01
$$

---

**Problem 3.**

Chain rule with $u = -0.05t^{1.5}$, $u' = -0.075\,t^{0.5}$:

$$
S'(t) = -0.075\sqrt{t}\;e^{-0.05t^{1.5}}
\quad\Rightarrow\quad
\mu(t) = 0.075\sqrt{t}
$$

The hazard rate **increases** with age (wear-out behavior) — this is a Weibull survival model. In Lesson 6, Problem 4 the hazard was constant (exponential/memoryless); here the exponent $t^{1.5}$ (rather than $t^1$) is exactly what makes risk grow over time.

---

**Problem 4.**

Product + chain rule:

$$
g'(x) = e^{-x/10} + x\cdot\left(-\tfrac{1}{10}\right)e^{-x/10} = e^{-x/10}\left(1 - \tfrac{x}{10}\right)
$$

$g'(x) = 0 \Rightarrow x = 10$.

Second derivative:

$$
g''(x) = -\tfrac{1}{10}e^{-x/10}\left(1-\tfrac{x}{10}\right) + e^{-x/10}\left(-\tfrac{1}{10}\right) = e^{-x/10}\left(\tfrac{x}{100} - \tfrac{2}{10}\right)
$$

At $x=10$: $g''(10) = e^{-1}(0.1 - 0.2) = -0.1e^{-1} < 0$ → **maximum**. ✓

Maximum expected profit: $g(10) = 10\,e^{-1} \approx \$3.68$ million at a retention of \$10 million.

---

## Lesson 8 — Integrals: Antiderivatives and the Fundamental Theorem of Calculus

**Date:** 2026-07-09

### 1. Concept Introduction

You can now differentiate; today we learn to go backwards. **Integration** answers two linked questions: "what function has this derivative?" (the antiderivative) and "how much accumulates in total?" (the definite integral). The Fundamental Theorem of Calculus (FTC) says these are the same operation.

Integration is arguably used *more* than differentiation on the actuarial exams:

- **Probabilities from densities.** For a continuous loss $X$ with density $f$: $P(a \le X \le b) = \int_a^b f(x)\,dx$. Nearly every continuous-distribution question on Exam 1 is an integral.
- **Expected values.** $E[X] = \int x f(x)\,dx$ — coming in Lesson 23.
- **Accumulating a force of interest.** If the force of interest is $\delta_t$, a fund grows by the factor $\exp\left(\int_0^n \delta_t\,dt\right)$ — a staple Exam 2 formula.
- **Continuous cash flows.** Premiums arriving continuously are valued by integrating the payment stream.

Lesson 7 differentiated a CDF to get a density; today we integrate the density to recover probabilities — the round trip that FTC guarantees works.

### 2. Mathematical Foundation

**Antiderivatives.** $F$ is an antiderivative of $f$ if $F'(x) = f(x)$. Antiderivatives are unique only up to a constant: we write $\int f(x)\,dx = F(x) + C$ (the *indefinite integral*).

**Basic antiderivatives** (each just reverses a Lesson 6 derivative — memorize cold):

| $f(x)$ | $\int f(x)\,dx$ |
|---|---|
| $x^n$ ($n \ne -1$) | $\dfrac{x^{n+1}}{n+1} + C$ |
| $x^{-1} = \dfrac{1}{x}$ | $\ln\lvert x\rvert + C$ |
| $e^{kx}$ | $\dfrac{1}{k}e^{kx} + C$ |
| $c$ (constant) | $cx + C$ |

**Linearity:** $\int \left[a f(x) + b g(x)\right] dx = a\int f(x)\,dx + b\int g(x)\,dx$.

**Fundamental Theorem of Calculus.**

*Part 1 (evaluation).* If $F' = f$ on $[a,b]$:

$$
\int_a^b f(x)\,dx = F(b) - F(a) \equiv \Big[F(x)\Big]_a^b
$$

The definite integral — the signed area under $f$ from $a$ to $b$ — is computed by evaluating *any* antiderivative at the endpoints. The $+C$ cancels, which is why definite integrals need no constant.

*Part 2 (differentiating an integral).* If $G(x) = \displaystyle\int_a^x f(t)\,dt$, then $G'(x) = f(x)$. Accumulation functions have the integrand as their derivative — this is exactly why $\frac{d}{dx}F(x) = f(x)$ for a CDF built as $F(x) = \int_{-\infty}^x f(t)\,dt$. With a function in the upper limit, chain rule stacks on: $\frac{d}{dx}\int_a^{g(x)} f(t)\,dt = f(g(x))\cdot g'(x)$.

**Always check by differentiating.** Integration is error-prone; differentiation is mechanical. Differentiate your answer and confirm you recover the integrand — a 10-second insurance policy on exam day.

### 3. Worked Examples

**Example 1 — Warm-up evaluation.**

$$
\int_0^2 \left(3x^2 - 4x + e^{2x}\right) dx
= \Big[x^3 - 2x^2 + \tfrac{1}{2}e^{2x}\Big]_0^2
= \left(8 - 8 + \tfrac{1}{2}e^4\right) - \left(0 - 0 + \tfrac{1}{2}\right)
= \tfrac{1}{2}e^4 - \tfrac{1}{2} \approx 26.80
$$

Check: $\frac{d}{dx}\left(x^3 - 2x^2 + \tfrac{1}{2}e^{2x}\right) = 3x^2 - 4x + e^{2x}$. ✓

**Example 2 — Probability from a density (closing Lesson 7's loop).**
In Lesson 7 we differentiated the Pareto CDF and got the density $f(x) = \dfrac{3\cdot 100^3}{(100+x)^4}$, $x>0$. Compute $P(X \le 100)$ *by integration*.

With $u = 100+x$ (so $dx = du$ informally — formal substitution is tomorrow, but here the inside derivative is 1):

$$
P(X \le 100) = \int_0^{100} 3\cdot 100^3 (100+x)^{-4}\,dx
= \Big[-100^3(100+x)^{-3}\Big]_0^{100}
$$

$$
= -100^3\left(\frac{1}{200^3} - \frac{1}{100^3}\right) = -\frac{1}{8} + 1 = \frac{7}{8} = 0.875
$$

Cross-check against the CDF directly: $F(100) = 1 - \left(\frac{100}{200}\right)^3 = 1 - \frac{1}{8} = 0.875$. ✓ Differentiate-then-integrate returns you exactly where you started — FTC in action.

**Example 3 — Accumulating a time-varying force of interest.**
A fund earns force of interest $\delta_t = 0.03 + 0.002t$. What does \$10,000 grow to after 10 years?

$$
\int_0^{10} (0.03 + 0.002t)\,dt = \Big[0.03t + 0.001t^2\Big]_0^{10} = 0.3 + 0.1 = 0.4
$$

$$
A(10) = 10{,}000\,e^{0.4} \approx \$14{,}918.25
$$

The rising force of interest means the fund accelerates: the average force over the decade is $0.4/10 = 4\%$, higher than the starting 3%. This exact setup — integrate $\delta_t$, exponentiate — appears on virtually every FM exam.

### 4. Practice Problems

**Problem 1.** Find:
(a) $\displaystyle\int (6x^2 - 4x + 5)\,dx$
(b) $\displaystyle\int e^{-0.05t}\,dt$
(c) $\displaystyle\int \frac{2}{x}\,dx$

**Problem 2.** A random variable has density $f(x) = \dfrac{x}{50}$ on $[0, 10]$ (and 0 elsewhere).
(a) Verify $f$ is a valid density by showing $\int_0^{10} f(x)\,dx = 1$.
(b) Compute $P(4 \le X \le 8)$.

**Problem 3.** (FTC Part 2)
(a) If $G(x) = \displaystyle\int_0^x e^{-t^2}\,dt$, find $G'(x)$.
(b) Find $\dfrac{d}{dx}\displaystyle\int_0^{x^2} e^{-t}\,dt$. (Chain rule alert.)

**Problem 4.** A fund earns force of interest $\delta_t = \dfrac{0.05}{1 + 0.05t}$. Show that \$1,000 invested at time 0 grows to exactly \$1,500 at time 10, and identify what everyday interest pattern this force of interest secretly represents.

### 5. Key Takeaway

The Fundamental Theorem of Calculus makes integration the reverse of differentiation — so areas, probabilities, and accumulated interest are all computed by finding an antiderivative and evaluating it at the endpoints.

### 6. Practice Problem Solutions

**Problem 1.**

(a) $2x^3 - 2x^2 + 5x + C$

(b) $-\dfrac{1}{0.05}e^{-0.05t} + C = -20\,e^{-0.05t} + C$

(c) $2\ln\lvert x\rvert + C$

(Differentiate each to confirm. ✓)

---

**Problem 2.**

(a) $\displaystyle\int_0^{10} \frac{x}{50}\,dx = \Big[\frac{x^2}{100}\Big]_0^{10} = \frac{100}{100} = 1$ ✓ (and $f \ge 0$ on $[0,10]$).

(b) $\displaystyle P(4 \le X \le 8) = \Big[\frac{x^2}{100}\Big]_4^8 = \frac{64 - 16}{100} = 0.48$

---

**Problem 3.**

(a) FTC Part 2 directly: $G'(x) = e^{-x^2}$. (Note $e^{-t^2}$ has no elementary antiderivative — yet its accumulation function is perfectly differentiable. This integrand is the heart of the normal distribution.)

(b) Upper limit is $g(x) = x^2$, so

$$
\frac{d}{dx}\int_0^{x^2} e^{-t}\,dt = e^{-x^2}\cdot 2x = 2x\,e^{-x^2}
$$

---

**Problem 4.**

$$
\int_0^{10} \frac{0.05}{1+0.05t}\,dt = \Big[\ln(1+0.05t)\Big]_0^{10} = \ln(1.5) - \ln(1) = \ln 1.5
$$

(The integrand is $\frac{u'}{u}$ with $u = 1+0.05t$ — the $\ln(u)$ pattern from Lesson 7, run in reverse.)

$$
A(10) = 1000\,e^{\ln 1.5} = 1000 \times 1.5 = \$1{,}500 \;✓
$$

Accumulation factor $1 + 0.05t$ is **simple interest** at 5%: this force of interest is what simple interest looks like in continuous-growth language. Note it *decreases* over time — simple interest gets relatively weaker as the fund grows, because interest is earned only on the original principal.

---

## Lesson 9 — Integrals: Substitution and Area Under a Curve

**Date:** 2026-07-11

### 1. Concept Introduction

Lesson 8 gave you the Fundamental Theorem: to integrate, find an antiderivative. But most integrands you'll meet on the exams don't match the basic table directly — they're *composites*, like $x e^{-x^2}$ or $\frac{t}{1+t^2}$. Today's tool, **u-substitution**, is the chain rule run in reverse, and it unlocks the two integrals actuaries compute constantly:

- **Probabilities as areas.** For a continuous loss $X$ with density $f$, the probability $P(a \le X \le b)$ *is* the area under $f$ between $a$ and $b$. The exponential density $\lambda e^{-\lambda x}$ — the workhorse model for waiting times and claim sizes — requires a (small) substitution every time you integrate it.
- **Accumulating variable interest.** Exam 2's force-of-interest problems ask you to compute $\exp\left(\int_0^n \delta_t\,dt\right)$, and $\delta_t$ is usually engineered so the integral yields to substitution.

The second theme today is the **area interpretation** itself: a density's total area must equal 1 (this is how "find the constant $c$" problems work), and area below the axis counts as *negative* — which is why densities are never negative.

### 2. Mathematical Foundation

**Substitution rule.** If $u = g(x)$, then $du = g'(x)\,dx$, and

$$
\int f\big(g(x)\big)\,g'(x)\,dx = \int f(u)\,du
$$

You are hunting for a chunk $g(x)$ whose derivative $g'(x)$ also appears (up to a constant factor) in the integrand. Choose $u$ = the "inside function," compute $du$, and rewrite everything — no stray $x$'s may survive.

**Definite integrals: change the limits.** With $u = g(x)$:

$$
\int_a^b f\big(g(x)\big)\,g'(x)\,dx = \int_{g(a)}^{g(b)} f(u)\,du
$$

Converting the limits to $u$-values means you never substitute back — faster and less error-prone under exam time pressure.

**Three patterns to recognize on sight** (they cover most exam integrals):

| Pattern | Result |
|---|---|
| $\displaystyle\int u'\,u^n\,dx$ ($n \ne -1$) | $\dfrac{u^{n+1}}{n+1} + C$ |
| $\displaystyle\int \frac{u'}{u}\,dx$ | $\ln\lvert u\rvert + C$ |
| $\displaystyle\int u'\,e^{u}\,dx$ | $e^{u} + C$ |

**Area under a curve.** $\int_a^b f(x)\,dx$ is *signed* area: regions where $f < 0$ contribute negatively. For a probability density $f$:

- $f(x) \ge 0$ everywhere (no negative area), and
- total area over the support equals 1: $\int f(x)\,dx = 1$.

These two facts turn "find the normalizing constant" into a one-integral problem, and every probability statement about $X$ into an area computation.

### 3. Worked Examples

**Example 1 — Exponential probability (the exam classic).**

Claim waiting time $X$ (in years) has density $f(x) = 0.5\,e^{-0.5x}$ for $x \ge 0$. Find $P(1 \le X \le 3)$.

Substitute $u = -0.5x$, $du = -0.5\,dx$, i.e. $0.5\,dx = -du$. Limits: $x=1 \to u=-0.5$, $x=3 \to u=-1.5$.

$$
\int_1^3 0.5\,e^{-0.5x}\,dx = \int_{-0.5}^{-1.5} -e^{u}\,du = \int_{-1.5}^{-0.5} e^u\,du = e^{-0.5} - e^{-1.5}
$$

$$
P(1 \le X \le 3) = 0.6065 - 0.2231 = \boxed{0.3834}
$$

With practice you'll skip the substitution entirely: the antiderivative of $\lambda e^{-\lambda x}$ is $-e^{-\lambda x}$, so exponential probabilities are always $e^{-\lambda a} - e^{-\lambda b}$. Memorize that rhythm — it appears on every Exam 1 sitting.

**Example 2 — Changing limits with the $\frac{u'}{u}$ pattern.**

Compute $\displaystyle\int_0^3 \frac{t}{1+t^2}\,dt$.

The inside function is $u = 1 + t^2$ with $du = 2t\,dt$, so $t\,dt = \tfrac{1}{2}du$. Limits: $t=0 \to u=1$, $t=3 \to u=10$.

$$
\int_0^3 \frac{t}{1+t^2}\,dt = \frac{1}{2}\int_1^{10} \frac{du}{u} = \frac{1}{2}\Big[\ln u\Big]_1^{10} = \frac{\ln 10}{2} \approx 1.1513
$$

Check by differentiating: $\frac{d}{dt}\left[\tfrac{1}{2}\ln(1+t^2)\right] = \tfrac{1}{2}\cdot\frac{2t}{1+t^2} = \frac{t}{1+t^2}$ ✓

**Example 3 — Normalizing a density, then a probability.**

A loss $X$ (in \$000s) has density $f(x) = c\,(4 - x^2)$ on $0 \le x \le 2$ (and 0 elsewhere). Find $c$, then $P(X > 1)$.

*Step 1: total area = 1.*

$$
\int_0^2 c\,(4 - x^2)\,dx = c\Big[4x - \tfrac{x^3}{3}\Big]_0^2 = c\left(8 - \tfrac{8}{3}\right) = \tfrac{16}{3}c = 1
\quad\Rightarrow\quad c = \tfrac{3}{16}
$$

*Step 2: probability = area from 1 to 2.*

$$
P(X > 1) = \frac{3}{16}\Big[4x - \tfrac{x^3}{3}\Big]_1^2 = \frac{3}{16}\left(\tfrac{16}{3} - \tfrac{11}{3}\right) = \frac{3}{16}\cdot\frac{5}{3} = \frac{5}{16} = 0.3125
$$

This two-step pattern — normalize, then integrate over the event — is one of the most common Exam 1 question templates.

### 4. Practice Problems

**Problem 1.** Compute $\displaystyle\int (2x+1)\,(x^2 + x + 3)^4\,dx$.

**Problem 2.** Compute $\displaystyle\int_0^2 x\,\sqrt{x^2+1}\,dx$ by substitution, changing the limits to $u$-values.

**Problem 3.** A machine's time to failure $X$ (years) has density $f(x) = 2e^{-2x}$ for $x \ge 0$. Find the probability the machine fails between 6 months and 2 years, i.e. $P(0.5 \le X \le 2)$.

**Problem 4.** A fund earns a force of interest $\delta_t = \dfrac{t}{50 + t^2}$. Find the accumulated value at time 5 of \$10{,}000 invested at time 0. *(Recall: the accumulation factor is $\exp\left(\int_0^5 \delta_t\,dt\right)$.)*

### 5. Key Takeaway

Substitution reverses the chain rule — spot the inside function whose derivative is also present — and once you can integrate composites, every probability becomes an area under a density and every variable-interest fund becomes $e^{\int \delta_t\,dt}$.

### 6. Practice Problem Solutions

**Problem 1.**

Let $u = x^2 + x + 3$, so $du = (2x+1)\,dx$ — the other factor exactly.

$$
\int u^4\,du = \frac{u^5}{5} + C = \frac{(x^2+x+3)^5}{5} + C
$$

**Problem 2.**

Let $u = x^2 + 1$, $du = 2x\,dx \Rightarrow x\,dx = \tfrac{1}{2}du$. Limits: $x=0 \to u=1$, $x=2 \to u=5$.

$$
\frac{1}{2}\int_1^5 u^{1/2}\,du = \frac{1}{2}\cdot\frac{2}{3}\Big[u^{3/2}\Big]_1^5 = \frac{5\sqrt{5} - 1}{3} \approx 3.3934
$$

**Problem 3.**

$$
P(0.5 \le X \le 2) = \int_{0.5}^{2} 2e^{-2x}\,dx = \Big[-e^{-2x}\Big]_{0.5}^{2} = e^{-1} - e^{-4} = 0.3679 - 0.0183 = 0.3496
$$

About a 35% chance of failure in that window. Note the $e^{-\lambda a} - e^{-\lambda b}$ rhythm from Example 1.

**Problem 4.**

The integrand fits the $\frac{u'}{u}$ pattern up to a factor: $u = 50 + t^2$, $du = 2t\,dt$.

$$
\int_0^5 \frac{t}{50+t^2}\,dt = \frac{1}{2}\Big[\ln(50+t^2)\Big]_0^5 = \frac{1}{2}\ln\frac{75}{50} = \frac{1}{2}\ln 1.5
$$

Accumulation factor: $\exp\left(\tfrac{1}{2}\ln 1.5\right) = 1.5^{1/2} = \sqrt{1.5} \approx 1.224745$.

$$
10{,}000 \times \sqrt{1.5} \approx \boxed{\$12{,}247.45}
$$

---

---

## Lesson 10 — Improper Integrals (Needed Later for Continuous Distributions)

**Date:** 2026-08-04

### 1. Concept Introduction

Welcome back! Every integral so far ran between two finite numbers. But the distributions at the heart of Exam 1 live on *infinite* intervals: an exponential claim size can (in principle) be any positive number, a normal variable ranges over the whole real line, and a Pareto loss has no upper bound. To say "total probability equals 1" for these models, we need to integrate all the way to infinity:

$$
\int_0^\infty \lambda e^{-\lambda x}\,dx \stackrel{?}{=} 1
$$

An integral with an infinite limit (or an integrand that blows up inside the interval) is called an **improper integral**. It isn't computed directly — it's defined as a *limit* of ordinary integrals. Today you'll learn when these limits exist (**convergence**) and when they don't (**divergence**), and why that distinction matters:

- **Densities must converge to 1.** "Find $c$ so that $f(x) = c/x^5$ on $x \ge 1$ is a density" is an improper-integral problem.
- **Heavy tails.** Some loss models have tails so thick that the mean is *infinite* — the integral for $E[X]$ diverges. This is not a curiosity: it's the mathematical fingerprint of catastrophic risk, and Exam 1 tests whether you can spot it.
- **Continuous perpetuities.** In Exam 2, a payment stream that continues forever has present value $\int_0^\infty e^{-\delta t}\,dt$ — improper, but happily convergent.

### 2. Mathematical Foundation

**Type I — infinite limits of integration.** Define

$$
\int_a^\infty f(x)\,dx = \lim_{b \to \infty} \int_a^b f(x)\,dx
$$

If the limit is a finite number, the integral **converges** to that number; otherwise it **diverges**. Similarly $\int_{-\infty}^b f = \lim_{a \to -\infty}\int_a^b f$, and $\int_{-\infty}^{\infty} f$ requires splitting at any point and having *both* pieces converge.

**Type II — unbounded integrand.** If $f$ blows up at an endpoint, say at $x = a$:

$$
\int_a^b f(x)\,dx = \lim_{t \to a^+} \int_t^b f(x)\,dx
$$

**The two benchmark families.** Nearly every convergence question on the exams reduces to one of these:

| Integral | Converges when | Value (when convergent) |
|---|---|---|
| $\displaystyle\int_1^\infty \frac{dx}{x^p}$ | $p > 1$ | $\dfrac{1}{p-1}$ |
| $\displaystyle\int_0^\infty e^{-kx}\,dx$ | $k > 0$ | $\dfrac{1}{k}$ |

Quick derivations. For $p \ne 1$:

$$
\int_1^b x^{-p}\,dx = \frac{b^{1-p} - 1}{1-p} \xrightarrow{\;b \to \infty\;} \frac{1}{p-1} \text{ if } p > 1, \quad \text{diverges if } p < 1
$$

For $p = 1$: $\int_1^b \frac{dx}{x} = \ln b \to \infty$ — diverges. So $\frac{1}{x}$ shrinks to zero, yet its tail area is infinite: **going to zero is not enough; you must go to zero fast enough.**

For the exponential:

$$
\int_0^b e^{-kx}\,dx = \frac{1 - e^{-kb}}{k} \xrightarrow{\;b \to \infty\;} \frac{1}{k}
$$

Exponential decay beats every power: $e^{-kx}$ tails always converge, and they make the exponential and normal distributions "light-tailed." Power-function tails ($1/x^p$) are "heavy-tailed" — the domain of the Pareto distribution and large-loss reinsurance.

**Exam habit:** write the limit explicitly once ($\lim_{b\to\infty}[\cdots]_a^b$), evaluate, then let $b \to \infty$. Terms like $e^{-kb}$ and $b^{1-p}$ (for $p>1$) die; anything like $\ln b$ or $b^{1-p}$ (for $p<1$) signals divergence.

### 3. Worked Examples

**Example 1 — The exponential density really is a density.**

Show $\displaystyle\int_0^\infty \lambda e^{-\lambda x}\,dx = 1$ (for $\lambda > 0$), and find $P(X > a)$.

$$
\int_0^\infty \lambda e^{-\lambda x}\,dx = \lim_{b\to\infty} \Big[-e^{-\lambda x}\Big]_0^b = \lim_{b\to\infty}\left(1 - e^{-\lambda b}\right) = 1 \checkmark
$$

The tail probability is the same computation started at $a$:

$$
P(X > a) = \int_a^\infty \lambda e^{-\lambda x}\,dx = \lim_{b\to\infty}\Big[-e^{-\lambda x}\Big]_a^b = e^{-\lambda a}
$$

Memorize $P(X > a) = e^{-\lambda a}$ — it's the single most-used fact about the exponential distribution on Exam 1.

**Example 2 — A Pareto-type loss: converging density, finite mean.**

A loss $X$ has density $f(x) = \dfrac{3}{x^4}$ for $x \ge 1$. Verify it's a density and compute $E[X] = \int_1^\infty x\,f(x)\,dx$.

*Density check* ($p = 4 > 1$):

$$
\int_1^\infty 3x^{-4}\,dx = 3\cdot\frac{1}{4-1} = 1 \checkmark
$$

*Mean* — multiplying by $x$ thins the tail exponent from 4 to 3:

$$
E[X] = \int_1^\infty x\cdot\frac{3}{x^4}\,dx = \int_1^\infty 3x^{-3}\,dx = 3\cdot\frac{1}{3-1} = \frac{3}{2}
$$

Now watch what happens with a heavier tail: if instead $f(x) = 1/x^2$ on $x \ge 1$ (a valid density, since $p=2>1$ gives area 1), then $E[X] = \int_1^\infty x \cdot x^{-2}\,dx = \int_1^\infty \frac{dx}{x}$ — **divergent**. A perfectly legitimate loss model with *infinite expected loss*. Each power of $x$ you multiply in (for $E[X]$, $E[X^2]$, …) costs one power of tail decay, so heavy-tailed models can have some moments finite and higher ones infinite.

**Example 3 — A continuous perpetuity (Exam 2 preview).**

A trust pays continuously at a rate of \$100 per year forever. At a constant force of interest $\delta = 0.05$, the present value is

$$
PV = \int_0^\infty 100\,e^{-0.05t}\,dt = 100 \cdot \frac{1}{0.05} = \$2{,}000
$$

An infinite stream, a finite price — the exact continuous analogue of the geometric series from Lesson 4, where $\sum ar^n$ converged because $|r| < 1$. There, the ratio had to shrink the terms; here, the force of interest must be positive. Same idea, continuous clothing.

**Example 4 — Type II: an integrand that blows up.**

Compute $\displaystyle\int_0^1 \frac{dx}{\sqrt{x}}$.

The integrand $\to \infty$ as $x \to 0^+$, so:

$$
\lim_{t \to 0^+} \int_t^1 x^{-1/2}\,dx = \lim_{t \to 0^+} \Big[2\sqrt{x}\Big]_t^1 = \lim_{t \to 0^+}\left(2 - 2\sqrt{t}\right) = 2
$$

Infinite height, finite area. (By contrast $\int_0^1 \frac{dx}{x} = \lim_{t\to 0^+}(-\ln t)$ diverges.) You'll meet Type II integrals again with the beta distribution, whose density can spike at 0 or 1 yet still enclose area 1.

### 4. Practice Problems

**Problem 1.** Determine whether each integral converges, and evaluate the convergent ones:
(a) $\displaystyle\int_1^\infty \frac{dx}{x^3}$  (b) $\displaystyle\int_1^\infty \frac{dx}{\sqrt{x}}$  (c) $\displaystyle\int_0^\infty e^{-x/4}\,dx$

**Problem 2.** Find the constant $c$ that makes $f(x) = \dfrac{c}{x^5}$ for $x \ge 1$ a probability density, then compute $P(X > 2)$.

**Problem 3.** Claim waiting time $X$ (years) is exponential with $\lambda = 0.25$. Using $P(X > a) = e^{-\lambda a}$, find (a) $P(X > 3)$ and (b) the median waiting time, i.e. the value $m$ with $P(X > m) = 0.5$.

**Problem 4.** A pension obligation pays continuously at \$500 per year forever, at force of interest $\delta = 0.04$. Find the present value. What happens to the PV as $\delta \to 0^+$, and why does that make financial sense?

**Problem 5.** A loss has density $f(x) = \dfrac{2}{x^3}$ for $x \ge 1$. Show $E[X]$ is finite but $E[X^2]$ is infinite.

### 5. Key Takeaway

An improper integral is a limit of ordinary ones, and convergence hinges on tail speed — $e^{-kx}$ always converges, $1/x^p$ only for $p > 1$ — which is exactly what separates a well-defined density (area 1) and finite expected loss from the infinite-mean heavy tails of catastrophic risk.

### 6. Practice Problem Solutions

**Problem 1.**

(a) $p = 3 > 1$: converges to $\dfrac{1}{3-1} = \dfrac{1}{2}$.

(b) $p = \tfrac{1}{2} < 1$: $\Big[2\sqrt{x}\Big]_1^b = 2\sqrt{b} - 2 \to \infty$ — **diverges**.

(c) $k = \tfrac{1}{4} > 0$: converges to $\dfrac{1}{1/4} = 4$.

**Problem 2.**

$$
\int_1^\infty c\,x^{-5}\,dx = c\cdot\frac{1}{5-1} = \frac{c}{4} = 1 \quad\Rightarrow\quad c = 4
$$

$$
P(X > 2) = \int_2^\infty 4x^{-5}\,dx = \lim_{b\to\infty}\Big[-x^{-4}\Big]_2^b = 2^{-4} = \frac{1}{16} = 0.0625
$$

**Problem 3.**

(a) $P(X > 3) = e^{-0.25 \times 3} = e^{-0.75} \approx 0.4724$.

(b) Solve $e^{-0.25m} = 0.5$: $-0.25m = \ln 0.5$, so $m = \dfrac{\ln 2}{0.25} \approx 2.77$ years. (General fact worth keeping: exponential median $= \ln 2 / \lambda$, always *less* than the mean $1/\lambda$ — the distribution is right-skewed.)

**Problem 4.**

$$
PV = \int_0^\infty 500\,e^{-0.04t}\,dt = \frac{500}{0.04} = \$12{,}500
$$

As $\delta \to 0^+$, $PV = 500/\delta \to \infty$. Financially sensible: with no discounting, every future dollar counts at face value, and an infinite stream of undiscounted payments is worth an infinite amount. Discounting is precisely what tames a perpetuity to a finite price.

**Problem 5.**

Density check: $\int_1^\infty 2x^{-3}\,dx = 2 \cdot \tfrac{1}{2} = 1$ ✓.

$$
E[X] = \int_1^\infty x\cdot 2x^{-3}\,dx = \int_1^\infty 2x^{-2}\,dx = 2\cdot\frac{1}{1} = 2 \quad \text{(finite)}
$$

$$
E[X^2] = \int_1^\infty x^2\cdot 2x^{-3}\,dx = \int_1^\infty \frac{2}{x}\,dx = \lim_{b\to\infty} 2\ln b = \infty \quad \text{(diverges)}
$$

Finite mean, infinite second moment — so the variance is infinite too. This is the signature of a heavy-tailed loss model.

---

## Block Recap — Lessons 1–10

- **Algebra & precalculus toolkit (L1–4):** exponents, logs, and equation-solving; functions and composition; arithmetic and geometric sequences/series — with the geometric sum $\frac{a(1-r^n)}{1-r}$ flagged as the engine behind every annuity formula to come.
- **Differential calculus (L5–7):** limits and continuity, then derivatives from the definition through the power/product/quotient rules and the chain rule, applied to rates of change and optimization.
- **Integral calculus (L8–10):** antiderivatives and the Fundamental Theorem, u-substitution and probabilities as areas under densities, and finally improper integrals — convergence of $1/x^p$ vs. $e^{-kx}$ tails, normalizing constants, tail probabilities, and continuous perpetuities.
