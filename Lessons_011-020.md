# Lessons 11–20: Foundations (Counting & Probability Basics)

*Part of the 8-month Actuarial Study Plan — see `Actuarial_Curriculum_Syllabus.md`.*

---

## Lesson 11 — Counting Methods: Permutations

**Date:** 2026-08-05

### 1. Concept Introduction

Welcome to the counting portion of Phase 0. Probability at its most basic is a ratio:

$$P(\text{event}) = \frac{\text{number of favorable outcomes}}{\text{total number of outcomes}}$$

That formula only works if you can *count* both numbers — and outcomes multiply fast. A claims department assigning 8 open files to 8 adjusters has 40,320 possible assignments. An auditor picking which 3 of 12 branch offices to visit first, second, and third has 1,320 possible orderings. Nobody lists these by hand; we count them with structured rules.

Today's tool is the **permutation**: counting *ordered* arrangements. (Tomorrow: combinations, where order doesn't matter.) On Exam 1, counting questions appear directly and also hide inside harder problems — you can't compute a probability if you can't count the sample space.

The single idea underneath everything today:

> **Multiplication principle:** if a task happens in stages, and stage 1 has $n_1$ ways, stage 2 has $n_2$ ways (regardless of what happened in stage 1), and so on, the total number of ways is $n_1 \times n_2 \times \cdots \times n_k$.

Everything else in this lesson is the multiplication principle wearing different outfits.

### 2. Mathematical Foundation

**Factorials.** The number of ways to arrange $n$ distinct objects in a row:

$$n! = n \times (n-1) \times (n-2) \times \cdots \times 2 \times 1, \qquad 0! = 1 \text{ (by convention)}$$

*Why:* the first position has $n$ choices, the second has $n-1$ remaining, ..., the last has 1. Multiplication principle.

First few values (worth knowing cold): $1! = 1$, $2!=2$, $3!=6$, $4!=24$, $5!=120$, $6!=720$, $7!=5040$, $8!=40320$.

**Permutations of $r$ objects chosen from $n$.** When you fill only $r$ ordered slots from $n$ distinct objects:

$${}_nP_r = n \times (n-1) \times \cdots \times (n-r+1) = \frac{n!}{(n-r)!}$$

*Why the formula works:* $n!$ arranges all $n$ objects; dividing by $(n-r)!$ removes the orderings of the $n-r$ objects you never used.

**Permutations with repetition allowed.** If each of $r$ slots can independently take any of $n$ symbols (reuse allowed — think PIN codes):

$$n^r$$

**Permutations with indistinguishable objects.** Arranging $n$ objects where $n_1$ are identical of type 1, $n_2$ of type 2, ..., $n_k$ of type $k$:

$$\frac{n!}{n_1!\, n_2! \cdots n_k!}$$

*Why:* start with $n!$ as if everything were distinct, then divide out the internal shuffles of identical items, which don't produce new arrangements. Classic example: arrangements of the letters in MISSISSIPPI.

**Quick decision guide:**

| Situation | Count |
|---|---|
| Arrange all $n$ distinct objects | $n!$ |
| Arrange $r$ of $n$ distinct objects, order matters, no reuse | $n!/(n-r)!$ |
| Fill $r$ slots from $n$ symbols, reuse allowed | $n^r$ |
| Arrange $n$ objects with identical groups | $n!/(n_1!\cdots n_k!)$ |

**Computation tip:** never expand big factorials. Cancel first:
$$\frac{10!}{7!} = 10 \times 9 \times 8 = 720$$

### 3. Worked Examples

**Example 1 — Straight permutation.**
An actuarial team must schedule interviews with 5 candidates, one per time slot, in a single afternoon. How many possible interview orders are there?

All 5 candidates are distinct and every one gets a slot, so:
$$5! = 5 \times 4 \times 3 \times 2 \times 1 = \mathbf{120}$$

**Example 2 — Partial permutation ($_nP_r$).**
A regional insurer has 12 branch offices. The audit team will visit exactly 3 of them this quarter — one in July, one in August, one in September. How many distinct audit schedules are possible?

Order matters (July ≠ September) and offices aren't reused:
$${}_{12}P_3 = \frac{12!}{9!} = 12 \times 11 \times 10 = \mathbf{1{,}320}$$

**Example 3 — A probability from counting.**
Claim files numbered 1 through 6 are processed in a random order (all orders equally likely). What is the probability that file 1 is processed first *and* file 2 is processed second?

Total orderings: $6! = 720$.
Favorable orderings: files 1 and 2 are pinned to positions 1 and 2, and the remaining 4 files can be in any order: $4! = 24$.

$$P = \frac{4!}{6!} = \frac{24}{720} = \frac{1}{30} \approx \mathbf{0.0333}$$

Notice the pattern: fix what the event requires, count the free arrangements of everything else, divide by the total. This is the template for a huge share of Exam 1 counting problems.

**Example 4 — Identical objects.**
A quality reviewer will file 9 claim outcomes on a shelf: 4 identical "approved" folders, 3 identical "denied" folders, and 2 identical "pending" folders. How many visually distinct arrangements are there?

$$\frac{9!}{4!\,3!\,2!} = \frac{362{,}880}{24 \times 6 \times 2} = \frac{362{,}880}{288} = \mathbf{1{,}260}$$

### 4. Practice Problems

Try these before checking the solutions at the end.

**Problem 1.** A company assigns a 4-character access code to each employee. Each character is a digit 0–9, and digits **may repeat**. (a) How many codes are possible? (b) How many codes are possible if digits may **not** repeat?

**Problem 2.** Eight actuarial students sit in a row for a study session. Two of them, A and B, insist on sitting next to each other. How many seating arrangements satisfy them? *(Hint: glue A and B together into one "block," count arrangements of the block with the other 6 people, then count the arrangements inside the block.)*

**Problem 3.** How many distinct arrangements are there of the letters in **ACTUARY**? *(Careful: one letter repeats.)*

**Problem 4.** From a pool of 10 analysts, a manager selects a lead, a reviewer, and a backup for a pricing project (three different roles, no analyst holds two roles). How many ways can the roles be filled?

**Problem 5 (probability).** Five distinct policy files, one of which is flagged "urgent," are stacked in a random order. What is the probability the urgent file ends up on top of the stack? Answer using a counting argument, then sanity-check it with symmetry.

---

### Solutions

**Problem 1.**
(a) Repetition allowed, 4 slots, 10 symbols: $10^4 = \mathbf{10{,}000}$.
(b) No repetition: $10 \times 9 \times 8 \times 7 = {}_{10}P_4 = \mathbf{5{,}040}$.

**Problem 2.**
Glue A and B into one block → 7 units to arrange: $7! = 5{,}040$.
Inside the block, A and B can sit in 2 orders: $2! = 2$.
Total: $7! \times 2 = \mathbf{10{,}080}$.

**Problem 3.**
ACTUARY has 7 letters with **A** appearing twice (A, C, T, U, A, R, Y):
$$\frac{7!}{2!} = \frac{5040}{2} = \mathbf{2{,}520}$$

**Problem 4.**
Ordered selection of 3 from 10 (roles are distinct):
$${}_{10}P_3 = 10 \times 9 \times 8 = \mathbf{720}$$

**Problem 5.**
Total orderings: $5! = 120$. Favorable: urgent file fixed on top, other 4 free: $4! = 24$.
$$P = \frac{24}{120} = \mathbf{\frac{1}{5}}$$
Symmetry check: each of the 5 files is equally likely to be on top, so the probability must be $1/5$. ✓ When a counting answer has a symmetry shortcut, use it to verify.

### 5. Key Takeaway

Every permutation formula is the multiplication principle in disguise: count the choices slot by slot, multiply, and divide out any shuffles of identical objects — and for probabilities, count the favorable arrangements over the total.

**Next (Lesson 12):** combinations — counting selections where order *doesn't* matter, and the binomial coefficient $\binom{n}{r}$.

---

## Lesson 12 — Counting Methods: Combinations and the Binomial Coefficient

**Date:** 2026-08-05

### 1. Concept Introduction

Yesterday's permutations counted *ordered* arrangements. But often order is irrelevant: if an auditor samples 3 claim files out of 20 to review, the *set* of files matters, not the sequence in which they were pulled. A **combination** counts selections where order doesn't matter.

The bridge between the two: every unordered selection of $r$ objects corresponds to exactly $r!$ ordered ones. So to count combinations, count permutations and divide out the redundant orderings.

Combinations are arguably the single most-used counting tool on Exam 1 — they power the binomial and hypergeometric distributions you'll meet in Tier 2.

### 2. Mathematical Foundation

**The binomial coefficient** ("n choose r"):

$$\binom{n}{r} = {}_nC_r = \frac{{}_nP_r}{r!} = \frac{n!}{r!\,(n-r)!}$$

**Key properties:**

- **Symmetry:** $\binom{n}{r} = \binom{n}{n-r}$ — choosing which 3 to include is the same as choosing which $n-3$ to exclude.
- **Boundary values:** $\binom{n}{0} = \binom{n}{n} = 1$, $\binom{n}{1} = n$.
- **Pascal's rule:** $\binom{n}{r} = \binom{n-1}{r-1} + \binom{n-1}{r}$ (either the first object is in your selection, or it isn't).

**The Binomial Theorem** (why it's called the *binomial* coefficient):

$$(a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^k b^{n-k}$$

**Sampling probabilities.** If a group of $n$ objects contains $m$ "special" ones and you select $r$ at random (all $\binom{n}{r}$ selections equally likely), then

$$P(\text{exactly } k \text{ special}) = \frac{\binom{m}{k}\binom{n-m}{r-k}}{\binom{n}{r}}$$

This is the **hypergeometric pattern**: choose the special ones and the non-special ones separately, multiply (multiplication principle), divide by the total.

**Order matters or not? The test:** ask whether swapping two selected items produces a different outcome. Different roles/positions/times → permutation. Same team/sample/subset → combination.

### 3. Worked Examples

**Example 1 — Basic combination.**
A pricing committee of 4 must be formed from 10 analysts. How many committees are possible?

Order doesn't matter (no distinct roles):
$$\binom{10}{4} = \frac{10 \times 9 \times 8 \times 7}{4!} = \frac{5040}{24} = \mathbf{210}$$

Contrast with Lesson 11's role-based version (${}_{10}P_3 = 720$ for 3 *distinct* roles): the word "roles" vs. "committee" is what flips the formula.

**Example 2 — Hypergeometric-style probability.**
A batch of 20 policy applications contains 5 with data errors. An auditor randomly selects 3 to review. What is the probability exactly 1 of the reviewed applications has an error?

$$P = \frac{\binom{5}{1}\binom{15}{2}}{\binom{20}{3}} = \frac{5 \times 105}{1140} = \frac{525}{1140} \approx \mathbf{0.4605}$$

**Example 3 — Binomial theorem.**
Find the coefficient of $x^3$ in $(x + 2)^5$.

The $x^3$ term is $\binom{5}{3} x^3 \cdot 2^{2} = 10 \cdot 4 \cdot x^3$, so the coefficient is $\mathbf{40}$.

### 4. Practice Problems

**Problem 1.** Compute $\binom{12}{5}$ without expanding full factorials.

**Problem 2.** A team of 4 is chosen from 6 actuaries and 5 underwriters. How many teams contain exactly 2 underwriters?

**Problem 3.** From the batch in Example 2 (20 applications, 5 with errors), find the probability that a random sample of 3 contains **no** errors.

**Problem 4.** Verify Pascal's rule for $n=5$, $r=2$: show $\binom{5}{2} = \binom{4}{1} + \binom{4}{2}$.

**Problem 5.** An insurer offers 8 optional coverage riders. A policyholder may select any subset of them (including none). How many distinct rider packages are possible? *(Hint: sum $\binom{8}{k}$ over all $k$ — or think of each rider as an independent yes/no choice.)*

---

### Solutions

**Problem 1.** $\binom{12}{5} = \frac{12 \times 11 \times 10 \times 9 \times 8}{120} = \frac{95040}{120} = \mathbf{792}$

**Problem 2.** Choose 2 of 5 underwriters and 2 of 6 actuaries:
$\binom{5}{2}\binom{6}{2} = 10 \times 15 = \mathbf{150}$

**Problem 3.** $P = \dfrac{\binom{5}{0}\binom{15}{3}}{\binom{20}{3}} = \dfrac{455}{1140} \approx \mathbf{0.3991}$

**Problem 4.** $\binom{5}{2} = 10$; $\binom{4}{1} + \binom{4}{2} = 4 + 6 = 10$. ✓

**Problem 5.** Each rider is an independent include/exclude decision: $2^8 = \mathbf{256}$.
(Equivalently $\sum_{k=0}^{8}\binom{8}{k} = 2^8$ — a useful identity from the binomial theorem with $a=b=1$.)

### 5. Key Takeaway

Use $\binom{n}{r} = \frac{n!}{r!(n-r)!}$ when order doesn't matter, and for "exactly $k$ special items in a sample" problems, build the answer as $\binom{\text{special}}{k}\binom{\text{rest}}{r-k}$ over $\binom{\text{total}}{r}$.

---

## Lesson 13 — Set Theory and Venn Diagrams for Probability

**Date:** 2026-08-05

### 1. Concept Introduction

Probability is built on sets: an **event** is just a set of outcomes. Before stating the probability axioms (next lesson), we need fluency in the language of sets — unions, intersections, complements — and the Venn diagram, which turns word problems about overlapping groups ("60 have auto coverage, 45 have home, 25 have both...") into pictures you can solve mechanically.

Exam 1 loves these: nearly every sitting includes at least one problem that is pure inclusion–exclusion.

### 2. Mathematical Foundation

**Notation.** Sample space $S$ (all possible outcomes); events $A, B \subseteq S$.

| Symbol | Meaning | Reads as |
|---|---|---|
| $A \cup B$ | outcomes in $A$ **or** $B$ (or both) | union |
| $A \cap B$ | outcomes in **both** $A$ and $B$ | intersection |
| $A^c$ (or $A'$) | outcomes **not** in $A$ | complement |
| $A \setminus B = A \cap B^c$ | in $A$ but not $B$ | difference |
| $A \cap B = \emptyset$ | no shared outcomes | mutually exclusive (disjoint) |

**De Morgan's laws** (memorize both):

$$(A \cup B)^c = A^c \cap B^c \qquad (A \cap B)^c = A^c \cup B^c$$

"Not (A or B)" = "neither A nor B". "Not (A and B)" = "missing at least one".

**Inclusion–exclusion — two sets:**

$$|A \cup B| = |A| + |B| - |A \cap B|$$

(Adding $|A|$ and $|B|$ double-counts the overlap; subtract it once.)

**Inclusion–exclusion — three sets:**

$$|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|$$

Pattern: add singles, subtract pairs, add back the triple.

**Venn diagram strategy:** always fill in from the **inside out** — start with the triple intersection, then the pairwise-only regions, then the "only" regions, and let "neither" absorb what's left.

### 3. Worked Examples

**Example 1 — Two sets.**
Among 100 policyholders: 60 have auto coverage ($A$), 45 have home coverage ($H$), 25 have both. How many have (a) auto or home, (b) neither, (c) auto only?

(a) $|A \cup H| = 60 + 45 - 25 = \mathbf{80}$
(b) Neither $= 100 - 80 = \mathbf{20}$
(c) Auto only $= |A| - |A \cap H| = 60 - 25 = \mathbf{35}$

**Example 2 — Three sets, inside out.**
Among 200 customers: 120 have auto ($A$), 80 have home ($H$), 60 have life ($L$); 40 have auto+home, 30 have auto+life, 20 have home+life; 10 have all three. How many have at least one product? Exactly one? None?

**At least one (inclusion–exclusion):**
$$|A \cup H \cup L| = 120 + 80 + 60 - 40 - 30 - 20 + 10 = \mathbf{180}$$

**Fill in the diagram from the inside out:**
- All three: 10
- Auto+home only: $40 - 10 = 30$; auto+life only: $30 - 10 = 20$; home+life only: $20 - 10 = 10$
- Auto only: $120 - 30 - 20 - 10 = 60$; home only: $80 - 30 - 10 - 10 = 30$; life only: $60 - 20 - 10 - 10 = 20$

**Exactly one:** $60 + 30 + 20 = \mathbf{110}$
**None:** $200 - 180 = \mathbf{20}$
*(Check: $60+30+20+30+20+10+10 = 180$ ✓)*

**Example 3 — De Morgan in action.**
In Example 1, "the set of policyholders with neither auto nor home" is $(A \cup H)^c = A^c \cap H^c$ — the complement of the union, which is exactly the 20 we found in (b).

### 4. Practice Problems

**Problem 1.** $|S| = 50$, $|A| = 28$, $|B| = 23$, $|A \cap B| = 12$. Find $|A \cup B|$, $|A^c \cap B^c|$, and $|A \cap B^c|$.

**Problem 2.** Express "exactly one of $A$ or $B$ occurs" in set notation, and find its size using Problem 1's numbers.

**Problem 3.** A survey of 150 employees: 90 hold Exam 1 credit, 70 hold Exam 2 credit, 30 hold both. How many hold at least one? How many hold exactly one?

**Problem 4.** Using De Morgan, simplify $(A^c \cup B^c)^c$.

**Problem 5.** Three events with $|A|=35$, $|B|=40$, $|C|=30$, $|A\cap B|=15$, $|A\cap C|=10$, $|B\cap C|=12$, $|A\cap B\cap C|=5$, in a sample space of 100. How many outcomes are in none of the three?

---

### Solutions

**Problem 1.**
$|A \cup B| = 28 + 23 - 12 = \mathbf{39}$
$|A^c \cap B^c| = |(A\cup B)^c| = 50 - 39 = \mathbf{11}$
$|A \cap B^c| = 28 - 12 = \mathbf{16}$

**Problem 2.** $(A \cap B^c) \cup (A^c \cap B)$ — the symmetric difference.
Size $= (28-12) + (23-12) = 16 + 11 = \mathbf{27}$

**Problem 3.** At least one: $90 + 70 - 30 = \mathbf{130}$. Exactly one: $(90-30)+(70-30) = 60+40 = \mathbf{100}$.

**Problem 4.** $(A^c \cup B^c)^c = (A^c)^c \cap (B^c)^c = \mathbf{A \cap B}$

**Problem 5.** $|A\cup B\cup C| = 35+40+30-15-10-12+5 = 73$. None: $100 - 73 = \mathbf{27}$.

### 5. Key Takeaway

Translate word problems into sets, apply inclusion–exclusion (add singles, subtract pairs, add back triples), and fill Venn diagrams from the innermost region outward — the arithmetic then does itself.

---

## Lesson 14 — Probability Axioms and Basic Rules

**Date:** 2026-08-05

### 1. Concept Introduction

Everything in probability — every distribution, every actuarial model — rests on three short axioms written down by Kolmogorov in 1933. Today we state them and derive the working rules you'll use on every single exam problem: the complement rule, the union rule, and their consequences.

The payoff for an actuary: these rules let you compute the probability of complicated events ("at least one claim", "neither policy lapses") from simple pieces.

### 2. Mathematical Foundation

**The three axioms.** A probability function $P$ assigns numbers to events such that:

1. **Non-negativity:** $P(A) \ge 0$ for every event $A$
2. **Normalization:** $P(S) = 1$ (something in the sample space must happen)
3. **Countable additivity:** if $A_1, A_2, \ldots$ are mutually exclusive, then $P(A_1 \cup A_2 \cup \cdots) = P(A_1) + P(A_2) + \cdots$

**Everything else follows.** Derived rules (each is a one-line proof from the axioms):

- **Complement rule:** $P(A^c) = 1 - P(A)$
  *(since $A$ and $A^c$ are disjoint and their union is $S$)*
- **Empty set:** $P(\emptyset) = 0$
- **Monotonicity:** $A \subseteq B \Rightarrow P(A) \le P(B)$
- **Range:** $0 \le P(A) \le 1$
- **Union rule (two events):**
$$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$
- **Union rule (three events):**
$$P(A \cup B \cup C) = P(A)+P(B)+P(C) - P(A\cap B) - P(A\cap C) - P(B\cap C) + P(A\cap B\cap C)$$

These mirror the counting versions from Lesson 13 — probability inherits inclusion–exclusion directly.

**The "at least one" trick** (used constantly):

$$P(\text{at least one}) = 1 - P(\text{none})$$

Whenever a problem says "at least," reflexively consider the complement first — it's almost always easier.

### 3. Worked Examples

**Example 1 — Union and complements.**
For a randomly selected policyholder: $P(A) = 0.5$ (has auto), $P(B) = 0.4$ (has home), $P(A \cap B) = 0.2$.

(a) $P(A \cup B) = 0.5 + 0.4 - 0.2 = \mathbf{0.7}$
(b) $P(\text{neither}) = P(A^c \cap B^c) = 1 - P(A \cup B) = \mathbf{0.3}$ *(De Morgan + complement rule)*
(c) $P(\text{auto only}) = P(A) - P(A \cap B) = 0.5 - 0.2 = \mathbf{0.3}$
(d) $P(\text{exactly one}) = P(A \cup B) - P(A \cap B) = 0.7 - 0.2 = \mathbf{0.5}$

**Example 2 — Solving for an unknown piece.**
$P(A \cup B) = 0.8$, $P(A) = 0.6$, $P(B) = 0.5$. Are $A$ and $B$ mutually exclusive? Find $P(A \cap B)$.

$$P(A \cap B) = P(A) + P(B) - P(A \cup B) = 0.6 + 0.5 - 0.8 = \mathbf{0.3}$$

Not mutually exclusive ($P(A\cap B) \neq 0$). Note also the sanity bound: $P(A)+P(B) = 1.1 > 1$ forces an overlap of at least 0.1 — two events with probabilities summing past 1 *cannot* be disjoint.

**Example 3 — Three events.**
$P(A)=0.3$, $P(B)=0.4$, $P(C)=0.2$; each pairwise intersection is 0.1; $P(A\cap B\cap C)=0.05$. Find the probability at least one occurs, and the probability none occurs.

$$P(A\cup B\cup C) = 0.3+0.4+0.2 - 0.1-0.1-0.1 + 0.05 = \mathbf{0.65}$$
$$P(\text{none}) = 1 - 0.65 = \mathbf{0.35}$$

### 4. Practice Problems

**Problem 1.** $P(A) = 0.45$, $P(B) = 0.35$, $P(A \cap B) = 0.15$. Find $P(A \cup B)$, $P(A^c \cap B^c)$, and $P(\text{exactly one of } A, B)$.

**Problem 2.** An insurer finds $P(\text{claim on policy X}) = 0.25$ and $P(\text{claim on policy Y}) = 0.30$, with $P(\text{claim on both}) = 0.10$. Find the probability of a claim on at least one policy, and on exactly one.

**Problem 3.** If $P(A) = 0.7$ and $P(B) = 0.6$, what is the *smallest possible* value of $P(A \cap B)$?

**Problem 4.** True or false: if $P(A) = 0$ then $A = \emptyset$. Explain briefly.

**Problem 5.** Using Example 3's numbers, find the probability that *exactly one* of $A, B, C$ occurs. *(Hint: from each single, subtract the pairwise overlaps it participates in, add back the triple twice... or compute each "only" region as in Lesson 13.)*

---

### Solutions

**Problem 1.**
$P(A\cup B) = 0.45+0.35-0.15 = \mathbf{0.65}$
$P(A^c\cap B^c) = 1 - 0.65 = \mathbf{0.35}$
Exactly one: $0.65 - 0.15 = \mathbf{0.50}$

**Problem 2.** At least one: $0.25+0.30-0.10 = \mathbf{0.45}$. Exactly one: $0.45 - 0.10 = \mathbf{0.35}$.

**Problem 3.** $P(A\cup B) \le 1$, so $P(A\cap B) = P(A)+P(B)-P(A\cup B) \ge 0.7+0.6-1 = \mathbf{0.3}$.

**Problem 4.** **False** in general. For continuous models, individual points have probability 0 without being impossible (e.g., a loss being *exactly* \$1,000.000... in a continuous model). $P(A)=0$ means probability-zero, not logically empty.

**Problem 5.** Only-$A$: $0.3 - 0.1 - 0.1 + 0.05 = 0.15$. Only-$B$: $0.4 - 0.1 - 0.1 + 0.05 = 0.25$. Only-$C$: $0.2 - 0.1 - 0.1 + 0.05 = 0.05$.
Exactly one: $0.15+0.25+0.05 = \mathbf{0.45}$.

### 5. Key Takeaway

Three axioms generate everything: in practice you'll live on $P(A\cup B) = P(A)+P(B)-P(A\cap B)$ and $P(\text{at least one}) = 1 - P(\text{none})$ — reach for the complement whenever you see "at least."

---

## Lesson 15 — Conditional Probability

**Date:** 2026-08-05

### 1. Concept Introduction

Insurance pricing *is* conditional probability. An insurer never asks "what's the probability of a claim?" in a vacuum — it asks "what's the probability of a claim *given* the driver is under 25?", "*given* the building is wood-frame?", "*given* a claim was already filed this year?". Information changes probabilities, and conditioning is the machinery for updating them.

### 2. Mathematical Foundation

**Definition.** For $P(B) > 0$:

$$P(A \mid B) = \frac{P(A \cap B)}{P(B)}$$

Intuition: conditioning on $B$ shrinks the sample space to just $B$. Within that smaller world, the share belonging to $A$ is $P(A\cap B)$ rescaled by $P(B)$.

**Multiplication rule** (the definition rearranged — used to build joint probabilities):

$$P(A \cap B) = P(B)\,P(A \mid B) = P(A)\,P(B \mid A)$$

**Chain rule for three events:**

$$P(A \cap B \cap C) = P(A)\,P(B \mid A)\,P(C \mid A \cap B)$$

**Conditional probabilities are real probabilities.** For fixed $B$, the function $P(\cdot \mid B)$ satisfies all three axioms. So every rule from Lesson 14 works after conditioning, e.g. $P(A^c \mid B) = 1 - P(A \mid B)$.

**Caution:** $P(A \mid B) \ne P(B \mid A)$ in general. The probability a claimant is high-risk given they crashed is *not* the probability of crashing given high-risk. Confusing these is the most common conditional-probability error (and the subject of tomorrow's lesson, Bayes' theorem).

### 3. Worked Examples

**Example 1 — From a table.**
A portfolio of 1,000 policies, classified by risk class and claim status this year:

| | Claim | No claim | Total |
|---|---|---|---|
| High-risk | 60 | 240 | 300 |
| Standard | 35 | 665 | 700 |
| **Total** | **95** | **905** | **1000** |

(a) $P(\text{claim}) = 95/1000 = \mathbf{0.095}$
(b) $P(\text{claim} \mid \text{high-risk}) = 60/300 = \mathbf{0.20}$
(c) $P(\text{high-risk} \mid \text{claim}) = 60/95 \approx \mathbf{0.6316}$

Note (b) ≠ (c): high-risk drivers claim 20% of the time, but among claims, 63% come from high-risk drivers. Same intersection (60), different denominators — that's all conditioning is.

**Example 2 — Sequential draws (multiplication rule).**
A stack of 10 claim files contains 4 flagged for review. Two files are pulled at random without replacement. Find the probability both are flagged.

$$P(F_1 \cap F_2) = P(F_1)\,P(F_2 \mid F_1) = \frac{4}{10} \times \frac{3}{9} = \frac{12}{90} = \frac{2}{15} \approx \mathbf{0.1333}$$

**Example 3 — Conditional complement.**
From Example 1: given a policyholder is high-risk, the probability of *no* claim is
$$P(\text{no claim} \mid \text{high-risk}) = 1 - 0.20 = \mathbf{0.80}$$

### 4. Practice Problems

**Problem 1.** $P(A) = 0.6$, $P(B) = 0.5$, $P(A \cap B) = 0.3$. Find $P(A \mid B)$ and $P(B \mid A)$.

**Problem 2.** From Example 1's table, find $P(\text{no claim} \mid \text{standard})$ and $P(\text{standard} \mid \text{no claim})$.

**Problem 3.** Three files are drawn without replacement from the stack of 10 (4 flagged). Use the chain rule to find the probability all three are flagged.

**Problem 4.** An insurer knows 40% of its policyholders are urban, and 15% of all policyholders are urban *and* filed a claim. What fraction of urban policyholders filed a claim?

**Problem 5.** If $P(A \mid B) = P(A)$, what does this say about how $B$ affects $A$? (One sentence — this previews Lesson 17.)

---

### Solutions

**Problem 1.** $P(A \mid B) = 0.3/0.5 = \mathbf{0.6}$; $P(B \mid A) = 0.3/0.6 = \mathbf{0.5}$.

**Problem 2.** $P(\text{no claim} \mid \text{standard}) = 665/700 = \mathbf{0.95}$.
$P(\text{standard} \mid \text{no claim}) = 665/905 \approx \mathbf{0.7348}$.

**Problem 3.** $\dfrac{4}{10}\times\dfrac{3}{9}\times\dfrac{2}{8} = \dfrac{24}{720} = \dfrac{1}{30} \approx \mathbf{0.0333}$.

**Problem 4.** $P(\text{claim} \mid \text{urban}) = 0.15/0.40 = \mathbf{0.375}$.

**Problem 5.** Knowing $B$ occurred doesn't change the probability of $A$ — the events are **independent** (Lesson 17 makes this precise).

### 5. Key Takeaway

$P(A \mid B) = P(A \cap B)/P(B)$: conditioning shrinks the world to $B$ and rescales — and always keep straight *which* event you're conditioning on, because $P(A\mid B) \ne P(B\mid A)$.

---

## Lesson 16 — Bayes' Theorem and the Law of Total Probability

**Date:** 2026-08-05

### 1. Concept Introduction

Yesterday's warning — don't confuse $P(A\mid B)$ with $P(B\mid A)$ — becomes today's tool. **Bayes' theorem** is the formula for *reversing* a conditional probability, and the **law of total probability** is its indispensable partner: it assembles an overall probability from conditional pieces.

Actuarial uses are everywhere: given a claim was filed, which risk class did it likely come from? Given a claim is flagged by a fraud model, what's the chance it's actually fraudulent? This pair of theorems is among the most reliably tested material on Exam 1.

### 2. Mathematical Foundation

**Partition.** Events $B_1, B_2, \ldots, B_k$ partition the sample space if they are mutually exclusive and their union is $S$ (every outcome falls in exactly one $B_i$). The simplest partition: $B$ and $B^c$.

**Law of Total Probability (LTP):**

$$P(A) = \sum_{i=1}^{k} P(A \mid B_i)\,P(B_i)$$

Weighted average of the conditional probabilities, weighted by how likely each scenario is.

**Bayes' theorem:**

$$P(B_j \mid A) = \frac{P(A \mid B_j)\,P(B_j)}{\sum_{i=1}^{k} P(A \mid B_i)\,P(B_i)}$$

Numerator: the path to $A$ *through* $B_j$. Denominator: all paths to $A$ (that's just LTP). So Bayes' theorem reads: *the share of $A$'s probability that flows through $B_j$*.

**Recipe (works every time):**
1. List the partition (risk classes, machines, test outcomes...) with their prior probabilities.
2. Write the conditional probability of the observed event under each scenario.
3. Multiply down each branch (prior × conditional) — these are the joint probabilities.
4. Bayes = (branch of interest) ÷ (sum of all branches).

A tree diagram makes steps 3–4 mechanical.

### 3. Worked Examples

**Example 1 — LTP then Bayes (risk classes).**
30% of policyholders are high-risk; the rest are standard. In a given year, $P(\text{claim} \mid \text{high}) = 0.20$ and $P(\text{claim} \mid \text{standard}) = 0.05$.

**(a) Overall claim probability (LTP):**
$$P(C) = (0.20)(0.30) + (0.05)(0.70) = 0.060 + 0.035 = \mathbf{0.095}$$

**(b) Given a claim occurred, probability the insured is high-risk (Bayes):**
$$P(\text{high} \mid C) = \frac{0.060}{0.095} \approx \mathbf{0.6316}$$

High-risk insureds are 30% of the book but generate ~63% of claims. (Matches the table in Lesson 15, Example 1 — same numbers, now derived without the table.)

**Example 2 — Fraud detection (the classic "base rate" problem).**
2% of claims are fraudulent. A fraud model flags 90% of fraudulent claims, but also (falsely) flags 5% of legitimate ones. A claim is flagged. What's the probability it's actually fraudulent?

Branches to "flagged":
- Fraud path: $0.02 \times 0.90 = 0.018$
- Legit path: $0.98 \times 0.05 = 0.049$

$$P(\text{fraud} \mid \text{flag}) = \frac{0.018}{0.018 + 0.049} = \frac{0.018}{0.067} \approx \mathbf{0.2687}$$

Despite a "90% accurate" model, a flagged claim is fraudulent only ~27% of the time — because fraud is rare, the false positives from the huge legitimate pool swamp the true positives. This **base-rate effect** is a favorite exam trap and a real phenomenon in medical testing, underwriting, and fraud analytics.

### 4. Practice Problems

**Problem 1.** Urn framing for practice: Box 1 (chosen with prob. 0.6) contains 3 red, 7 blue chips; Box 2 (prob. 0.4) contains 6 red, 4 blue. A box is chosen and one chip drawn. Find $P(\text{red})$, then $P(\text{Box 2} \mid \text{red})$.

**Problem 2.** An insurer writes three classes: preferred (50% of book, claim prob. 0.02), standard (40%, claim prob. 0.05), substandard (10%, claim prob. 0.12). Find the overall claim probability, and $P(\text{substandard} \mid \text{claim})$.

**Problem 3.** In Example 2, suppose the fraud rate rises to 10% (all else equal). Recompute $P(\text{fraud} \mid \text{flag})$ and compare.

**Problem 4.** A diagnostic underwriting test correctly identifies smokers 80% of the time and correctly identifies non-smokers 90% of the time. 25% of applicants smoke. An applicant tests as a smoker. What's the probability they actually smoke?

---

### Solutions

**Problem 1.** $P(R) = 0.6(0.3) + 0.4(0.6) = 0.18 + 0.24 = \mathbf{0.42}$.
$P(\text{Box 2} \mid R) = 0.24/0.42 = \mathbf{4/7 \approx 0.5714}$.

**Problem 2.** $P(C) = 0.5(0.02) + 0.4(0.05) + 0.1(0.12) = 0.010+0.020+0.012 = \mathbf{0.042}$.
$P(\text{sub} \mid C) = 0.012/0.042 = \mathbf{2/7 \approx 0.2857}$ — 10% of the book, ~29% of the claims.

**Problem 3.** Branches: fraud $0.10 \times 0.90 = 0.09$; legit $0.90 \times 0.05 = 0.045$.
$P(\text{fraud}\mid\text{flag}) = 0.09/0.135 = \mathbf{2/3 \approx 0.6667}$. Same model, higher base rate → flag is far more informative.

**Problem 4.** Branches to "tests smoker": $0.25 \times 0.80 = 0.20$; $0.75 \times 0.10 = 0.075$.
$P(\text{smoker} \mid \text{test+}) = 0.20/0.275 = \mathbf{8/11 \approx 0.7273}$.

### 5. Key Takeaway

Multiply down every branch (prior × conditional), then Bayes is simply *one branch divided by the sum of all branches* — and never forget the base rate: a rare condition stays fairly unlikely even after a positive signal.

---

## Lesson 17 — Independence of Events

**Date:** 2026-08-05

### 1. Concept Introduction

Two events are **independent** when knowing one occurred tells you nothing about the other. Independence is the assumption that makes insurance *work*: one policyholder's house fire doesn't change another's fire risk, so pooling many independent risks produces stable, predictable totals. (When independence fails — hurricanes, pandemics, financial crashes hitting everyone at once — is precisely when insurers get into trouble. Knowing when the assumption breaks is as important as using it.)

### 2. Mathematical Foundation

**Definition.** $A$ and $B$ are independent iff

$$P(A \cap B) = P(A)\,P(B)$$

Equivalently (when $P(B)>0$): $P(A \mid B) = P(A)$ — conditioning on $B$ changes nothing.

**Useful facts:**

- If $A, B$ are independent, so are $A, B^c$; also $A^c, B$; also $A^c, B^c$.
- **Independence ≠ mutually exclusive — they're near opposites.** If $A$ and $B$ are mutually exclusive (and both have positive probability), then knowing $A$ occurred *guarantees* $B$ didn't: maximally informative, hence dependent. Disjoint events satisfy $P(A\cap B)=0 \ne P(A)P(B)$.
- **Mutual independence of several events** requires the product rule for *every* subset, e.g. for three events: all three pairwise conditions *plus* $P(A\cap B\cap C) = P(A)P(B)P(C)$. Pairwise independence alone is not enough (exam trivia that occasionally appears).

**The workhorse application — "at least one" with independent events:**

$$P(\text{at least one of } n \text{ independent events}) = 1 - \prod_{i=1}^{n} \bigl(1 - P(A_i)\bigr)$$

### 3. Worked Examples

**Example 1 — Checking independence.**
$P(A) = 0.5$, $P(B) = 0.4$, $P(A \cap B) = 0.2$. Independent?

$P(A)P(B) = 0.5 \times 0.4 = 0.2 = P(A\cap B)$. **Yes — independent.**
(Check via conditioning: $P(A \mid B) = 0.2/0.4 = 0.5 = P(A)$ ✓)

**Example 2 — At least one claim.**
Three independent policies each have claim probability 0.1 this year. Find the probability of at least one claim.

$$P(\text{at least one}) = 1 - (0.9)^3 = 1 - 0.729 = \mathbf{0.271}$$

Note it's *not* $0.1 \times 3 = 0.3$ — adding overcounts the overlaps (that shortcut is only an upper bound).

**Example 3 — Complements stay independent.**
Policies X and Y have independent claim events, $P(X) = 0.25$, $P(Y) = 0.30$. Probability that X has a claim but Y does not:

$$P(X \cap Y^c) = P(X)\,P(Y^c) = 0.25 \times 0.70 = \mathbf{0.175}$$

### 4. Practice Problems

**Problem 1.** $P(A) = 0.3$, $P(B) = 0.6$, $P(A \cup B) = 0.72$. Show whether $A$ and $B$ are independent.

**Problem 2.** Five independent policies each have claim probability 0.05. Find the probability of (a) no claims, (b) at least one claim.

**Problem 3.** A system fails only if both of its two independent backup generators fail; each fails with probability 0.02. Find the probability the system fails, and compare with a single generator.

**Problem 4.** $A$ and $B$ are independent with $P(A) = 0.4$ and $P(B) = 0.5$. Find $P(A \cup B)$ and $P(\text{exactly one})$.

**Problem 5.** Give a one-sentence real-world example of insurance risks that are *not* independent, and why it matters.

---

### Solutions

**Problem 1.** $P(A\cap B) = 0.3+0.6-0.72 = 0.18 = 0.3 \times 0.6$. **Independent.** ✓

**Problem 2.** (a) $(0.95)^5 \approx \mathbf{0.7738}$. (b) $1 - 0.7738 = \mathbf{0.2262}$.

**Problem 3.** $P(\text{both fail}) = 0.02^2 = \mathbf{0.0004}$ — redundancy cuts failure risk from 2% to 0.04%, a 50-fold improvement. (This exact logic prices reinsurance layers and engineering redundancy.)

**Problem 4.** $P(A\cap B) = 0.4 \times 0.5 = 0.2$. $P(A\cup B) = 0.4+0.5-0.2 = \mathbf{0.7}$.
Exactly one: $0.7 - 0.2 = \mathbf{0.5}$.

**Problem 5.** Example: coastal homes in the same hurricane path — one claim signals many simultaneous claims, so pooled losses don't stabilize and the insurer needs reinsurance or geographic diversification.

### 5. Key Takeaway

Independence means multiply: $P(A\cap B) = P(A)P(B)$ — verify it rather than assume it, remember disjoint events are *dependent*, and use $1 - \prod(1-p_i)$ for "at least one."

---

## Lesson 18 — Introduction to Random Variables: Discrete vs. Continuous

**Date:** 2026-08-05

### 1. Concept Introduction

So far, events have been qualitative ("a claim occurs"). But actuarial questions are numeric: *how many* claims? *how large* a loss? A **random variable** attaches a number to each outcome of a random experiment — and once outcomes are numbers, we can compute averages, spreads, premiums, and reserves.

This lesson is conceptual scaffolding: what a random variable is, and the crucial split between **discrete** (countable values) and **continuous** (values on a continuum), which determines all the machinery — sums vs. integrals — for the rest of the course.

### 2. Mathematical Foundation

**Definition.** A random variable (r.v.) $X$ is a function from the sample space to the real numbers: $X: S \to \mathbb{R}$. We write events like $\{X = 2\}$ or $\{X > 1000\}$, meaning "the set of outcomes mapped to those values."

Convention: capital letters ($X, Y, N$) for random variables; lowercase ($x, y, n$) for particular values they might take.

**Discrete r.v.** — takes countably many values (often $0, 1, 2, \ldots$). Its **support** is the set of values with positive probability.

*Actuarial examples:* number of claims filed by a policyholder in a year; number of policies that lapse out of 500; number of hurricanes making landfall.

**Continuous r.v.** — takes values in an interval; $P(X = x) = 0$ for every single point (recall Lesson 14, Problem 4), and probability lives on *ranges*, computed as areas under a density curve (Lesson 22).

*Actuarial examples:* size of a loss in dollars; time until a machine fails; return on an asset portfolio.

**Mixed r.v.** — some of each. The canonical actuarial example: the insurer's *payment* on a policy with a deductible is 0 with positive probability (a point mass — most policyholders never claim) but continuously distributed when positive. Flagging this now; the tools come later.

**The classification test:** *Can you list the possible values?* If yes (even an infinite list like $0,1,2,\ldots$) → discrete. If the values fill out an interval → continuous.

Counting things → discrete. Measuring things → continuous.

### 3. Worked Examples

**Example 1 — Building a random variable from scratch.**
Toss a fair coin twice; let $X$ = number of heads. The sample space is $\{HH, HT, TH, TT\}$, each with probability $1/4$.

| Outcome | HH | HT | TH | TT |
|---|---|---|---|---|
| $X$ | 2 | 1 | 1 | 0 |

So: $P(X=0) = 1/4$, $P(X=1) = 2/4 = 1/2$, $P(X=2) = 1/4$. Probabilities sum to 1. ✓

**Example 2 — An insurance version of the same structure.**
An insurer covers 2 independent policies, each with claim probability 0.3. Let $N$ = number of policies with a claim.

Using independence (Lesson 17):
- $P(N=0) = (0.7)(0.7) = \mathbf{0.49}$
- $P(N=1) = (0.3)(0.7) + (0.7)(0.3) = \mathbf{0.42}$
- $P(N=2) = (0.3)(0.3) = \mathbf{0.09}$

Sum: $0.49+0.42+0.09 = 1$ ✓. (You've just built a Binomial(2, 0.3) distribution by hand — the general family arrives in Tier 2.)

**Example 3 — Classify each r.v.**
(a) Number of claims from 1,000 policies → **discrete** (values $0,\ldots,1000$)
(b) Dollar amount of a fire loss → **continuous** (any amount in $(0, \text{policy limit}]$... in models, treated as continuous)
(c) Time until the first claim arrives → **continuous**
(d) Insurer's payment with a \$500 deductible → **mixed** (point mass at 0, continuous above)

### 4. Practice Problems

**Problem 1.** A fair six-sided die is rolled once; $X$ = the number shown. List the support of $X$ and $P(X = x)$ for each value. Is $X$ discrete or continuous?

**Problem 2.** Two fair dice are rolled; $Y$ = the sum. Find $P(Y = 7)$ and $P(Y = 12)$, and state the support of $Y$.

**Problem 3.** Three independent policies each have claim probability 0.2. Let $N$ = number with claims. Compute the full distribution of $N$ and verify it sums to 1.

**Problem 4.** Classify as discrete, continuous, or mixed: (a) number of typhoons next year; (b) annual rainfall in inches; (c) an insurer's payment under a policy where 92% of insureds claim nothing; (d) number of exam attempts before passing.

**Problem 5.** For the r.v. in Problem 2, express the event "the sum exceeds 10" as a set of values of $Y$ and find its probability.

---

### Solutions

**Problem 1.** Support $\{1,2,3,4,5,6\}$, $P(X=x) = 1/6$ each. **Discrete** (the uniform discrete distribution).

**Problem 2.** 36 equally likely pairs. $P(Y=7) = 6/36 = \mathbf{1/6}$; $P(Y=12) = 1/36$. Support: $\{2, 3, \ldots, 12\}$.

**Problem 3.**
$P(N=0) = 0.8^3 = \mathbf{0.512}$
$P(N=1) = 3(0.2)(0.8^2) = \mathbf{0.384}$
$P(N=2) = 3(0.2^2)(0.8) = \mathbf{0.096}$
$P(N=3) = 0.2^3 = \mathbf{0.008}$
Sum $= 1.000$ ✓ *(The factor 3 counts which policy — a $\binom{3}{1}$ from Lesson 12.)*

**Problem 4.** (a) discrete; (b) continuous; (c) **mixed** — point mass at 0 plus a continuous part; (d) discrete.

**Problem 5.** $\{Y = 11\} \cup \{Y = 12\}$: $P = 2/36 + 1/36 = \mathbf{3/36 = 1/12}$.

### 5. Key Takeaway

A random variable turns outcomes into numbers; count-type quantities are discrete, measure-type quantities are continuous — and this single classification decides whether you'll be summing or integrating for the rest of the syllabus.

---

## Lesson 19 — PMFs and CDFs

**Date:** 2026-08-05

### 1. Concept Introduction

Yesterday we listed probabilities case by case. Today we package them into the two standard functions that describe a discrete random variable completely:

- the **probability mass function (PMF)** — how much probability sits *at* each value, and
- the **cumulative distribution function (CDF)** — how much probability has accumulated *up to* each value.

Exam problems freely convert between the two, and hand you whichever one makes the problem harder. Fluency in both directions is the skill.

### 2. Mathematical Foundation

**PMF.** For discrete $X$: $\;p(x) = P(X = x)$.

Validity requirements:
1. $p(x) \ge 0$ for all $x$
2. $\sum_{x} p(x) = 1$

**CDF.** For *any* random variable:

$$F(x) = P(X \le x)$$

Properties (all types of r.v.):
- Non-decreasing
- $\lim_{x \to -\infty} F(x) = 0$, $\lim_{x \to +\infty} F(x) = 1$
- For a discrete r.v., $F$ is a **step function**: it jumps by $p(x)$ at each support point and is flat in between.

**Conversions (the exam skill):**

- PMF → CDF: accumulate: $F(x) = \sum_{t \le x} p(t)$
- CDF → PMF: difference the jumps: $p(x) = F(x) - F(x^-)$ (the jump size at $x$)
- **Interval probabilities** (watch the endpoints — the #1 source of errors):

$$P(a < X \le b) = F(b) - F(a)$$
$$P(X > a) = 1 - F(a)$$
$$P(a \le X \le b) = F(b) - F(a^-) = F(b) - F(a) + p(a)$$

For discrete r.v.s, "<" vs "≤" matters. Re-read the inequality every time.

### 3. Worked Examples

**Example 1 — Find the constant, then the CDF.**
A claim-count distribution: $p(x) = c\,x$ for $x = 1, 2, 3, 4$ (0 otherwise). Find $c$, then $F(x)$.

**Normalize:** $c(1+2+3+4) = 10c = 1 \Rightarrow c = \mathbf{1/10}$.

**CDF (accumulate):**

| $x$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $p(x)$ | 0.1 | 0.2 | 0.3 | 0.4 |
| $F(x)$ | 0.1 | 0.3 | 0.6 | 1.0 |

As a function: $F(x) = 0$ for $x<1$; $0.1$ for $1 \le x < 2$; $0.3$ for $2 \le x < 3$; $0.6$ for $3 \le x < 4$; $1$ for $x \ge 4$.

**Example 2 — Recover the PMF from a CDF.**
A discrete r.v. has CDF: $F(x) = 0$ for $x < 0$; $0.35$ for $0 \le x < 1$; $0.60$ for $1 \le x < 3$; $1$ for $x \ge 3$.

Jumps: at 0: $0.35$; at 1: $0.60 - 0.35 = 0.25$; at 3: $1 - 0.60 = 0.40$.

$$p(0) = 0.35, \quad p(1) = 0.25, \quad p(3) = 0.40 \quad (\text{note: no mass at } 2)$$

**Example 3 — Endpoint care.**
Using Example 1's distribution, find $P(2 \le X \le 3)$ and $P(2 < X \le 3)$.

$P(2 \le X \le 3) = p(2) + p(3) = 0.2 + 0.3 = \mathbf{0.5}$
$P(2 < X \le 3) = p(3) = \mathbf{0.3}$ — dropping "=" at 2 removes 0.2 of probability. Endpoints matter.

### 4. Practice Problems

**Problem 1.** $p(x) = c/2^x$ for $x = 1, 2, 3$ (0 otherwise). Find $c$ and $P(X \ge 2)$.

**Problem 2.** For Example 1's distribution, compute $P(X > 1)$ two ways: directly, and via $1 - F(1)$.

**Problem 3.** A CDF satisfies $F(x) = 0$ for $x<1$; $0.2$ for $1\le x<2$; $0.5$ for $2\le x<4$; $0.9$ for $4\le x<7$; $1$ for $x\ge7$. Find the PMF and $P(2 \le X < 7)$.

**Problem 4.** Claim counts: $p(0)=0.6$, $p(1)=0.25$, $p(2)=0.10$, $p(3)=0.05$. An insurer wants $P(N \ge 2)$ (the probability of multiple claims). Compute it two ways: by adding, and by complement.

**Problem 5.** True or false: a valid CDF can decrease over some interval. One sentence why.

---

### Solutions

**Problem 1.** $c(1/2 + 1/4 + 1/8) = c \cdot 7/8 = 1 \Rightarrow c = \mathbf{8/7}$.
$P(X \ge 2) = 1 - p(1) = 1 - (8/7)(1/2) = 1 - 4/7 = \mathbf{3/7 \approx 0.4286}$.

**Problem 2.** Directly: $0.2+0.3+0.4 = 0.9$. Via CDF: $1 - F(1) = 1 - 0.1 = \mathbf{0.9}$ ✓

**Problem 3.** Jumps: $p(1)=0.2$, $p(2)=0.3$, $p(4)=0.4$, $p(7)=0.1$.
$P(2 \le X < 7) = p(2)+p(4) = \mathbf{0.7}$. *(Excludes the jump at 7 — strict inequality.)*

**Problem 4.** Adding: $0.10+0.05 = \mathbf{0.15}$. Complement: $1 - (0.6+0.25) = 1 - 0.85 = \mathbf{0.15}$ ✓

**Problem 5.** **False** — $F(x) = P(X \le x)$, and enlarging the interval $(-\infty, x]$ can only add probability (monotonicity, Lesson 14).

### 5. Key Takeaway

PMF gives probability *at* points, CDF accumulates it *up to* points; convert by summing or differencing the jumps — and treat every "<" vs. "≤" as a trap until proven otherwise.

---

## Lesson 20 — Expectation (Mean) of a Discrete Random Variable

**Date:** 2026-08-05

### 1. Concept Introduction

The **expected value** is the center of gravity of a distribution — the long-run average per trial if the experiment repeats many times. It is *the* foundational quantity of actuarial work: the pure premium (expected loss) is where every insurance price starts. Charge less than the expected loss and ruin is a matter of time; the loadings for expenses, risk, and profit all sit on top of $E[X]$.

### 2. Mathematical Foundation

**Definition.** For discrete $X$ with PMF $p(x)$:

$$E[X] = \sum_{x} x \, p(x)$$

Each value, weighted by its probability. Also written $\mu$ or $\mu_X$.

**Interpretations:**
- *Long-run average:* over many independent repetitions, the sample mean converges to $E[X]$ (the Law of Large Numbers — proved much later, used forever).
- *Center of gravity:* if you place mass $p(x)$ at each point $x$ on a ruler, $E[X]$ is where it balances.
- *Fair price:* the break-even premium for taking on the random loss $X$.

**Properties:**

- **Linearity (no independence needed — ever):**
$$E[aX + b] = a\,E[X] + b \qquad E[X + Y] = E[X] + E[Y]$$
- $E[c] = c$ for a constant $c$.
- $E[X]$ need not be a possible value of $X$ (a family "expects" 2.3 children).
- $E[X]$ can fail to exist if the sum diverges (heavy tails — the St. Petersburg paradox; you met the continuous analog with $E[X^2]=\infty$ in Lesson 10).

**Functions of $X$ (preview of Lesson 21's variance):**

$$E[g(X)] = \sum_x g(x)\,p(x)$$

Plug $g(x)$ in where $x$ was; keep the same weights. Note $E[g(X)] \ne g(E[X])$ in general.

### 3. Worked Examples

**Example 1 — Pure premium.**
A one-year policy has annual loss $X$ (in dollars):

| $x$ | 0 | 1,000 | 10,000 |
|---|---|---|---|
| $p(x)$ | 0.90 | 0.08 | 0.02 |

$$E[X] = 0(0.90) + 1000(0.08) + 10000(0.02) = 0 + 80 + 200 = \mathbf{\$280}$$

The pure premium is \$280 — even though 90% of policyholders cost nothing, and *no one* has a loss of exactly \$280. If the insurer charges \$350, the expected margin is \$70 per policy for expenses and profit.

**Example 2 — Linearity in action.**
Suppose next year's losses will be 5% higher, plus a fixed \$50 claim-handling cost per policy *when any claim occurs*... Simplify: let total cost $Y = 1.05X + 30$ (5% inflation plus a flat \$30 admin cost per policy). Then, with no new computation:

$$E[Y] = 1.05\,E[X] + 30 = 1.05(280) + 30 = \mathbf{\$324}$$

**Example 3 — Expected value of a function.**
For the die roll $X$ (uniform on $1,\ldots,6$, $E[X] = 3.5$), find $E[X^2]$.

$$E[X^2] = \frac{1+4+9+16+25+36}{6} = \frac{91}{6} \approx \mathbf{15.17}$$

Note $E[X^2] = 15.17 \ne (E[X])^2 = 12.25$. The gap between them is the *variance* — tomorrow's topic.

### 4. Practice Problems

**Problem 1.** A fair die is rolled; verify $E[X] = 3.5$ from the definition.

**Problem 2.** A raffle sells 500 tickets at \$10 each; one ticket wins \$2,000 and two tickets win \$500. Find the expected net gain of buying one ticket.

**Problem 3.** Claim counts: $p(0) = 0.5$, $p(1) = 0.3$, $p(2) = 0.15$, $p(3) = 0.05$. Find $E[N]$. If each claim costs exactly \$800, find the expected annual claim cost. *(Hint: cost $= 800N$; use linearity.)*

**Problem 4.** For Problem 3's $N$, compute $E[N^2]$. Is it equal to $(E[N])^2$?

**Problem 5.** An insurer offers a policy paying \$5,000 with probability 0.03 and \$0 otherwise. What is the pure premium, and what does the insurer collect per policy if it adds a 40% loading on the pure premium?

---

### Solutions

**Problem 1.** $E[X] = \frac{1+2+3+4+5+6}{6} = \frac{21}{6} = \mathbf{3.5}$ ✓

**Problem 2.** Expected winnings: $2000 \cdot \frac{1}{500} + 500 \cdot \frac{2}{500} = 4 + 2 = \$6$. Net of the \$10 ticket: $6 - 10 = \mathbf{-\$4}$. (Raffles are fundraisers, not investments.)

**Problem 3.** $E[N] = 0(0.5)+1(0.3)+2(0.15)+3(0.05) = 0.3+0.3+0.15 = \mathbf{0.75}$ claims.
Expected cost $= E[800N] = 800(0.75) = \mathbf{\$600}$.

**Problem 4.** $E[N^2] = 0(0.5) + 1(0.3) + 4(0.15) + 9(0.05) = 0.3+0.6+0.45 = \mathbf{1.35}$.
$(E[N])^2 = 0.5625 \ne 1.35$. As always, $E[N^2] > (E[N])^2$ (unless $N$ is constant).

**Problem 5.** Pure premium $= 5000(0.03) = \mathbf{\$150}$. With 40% loading: $150 \times 1.4 = \mathbf{\$210}$.

### 5. Key Takeaway

$E[X] = \sum x\,p(x)$ is the probability-weighted average — the insurer's break-even price — and linearity ($E[aX+b] = aE[X]+b$, $E[X+Y]=E[X]+E[Y]$) works unconditionally, no independence required.

---

## Block Recap — Lessons 11–20

- **Counting (L11–12):** the multiplication principle drives everything — $n!$ and ${}_nP_r$ for ordered arrangements, $\binom{n}{r}$ for unordered selections, with the hypergeometric pattern $\binom{m}{k}\binom{n-m}{r-k}/\binom{n}{r}$ for sampling probabilities.
- **Events and probability rules (L13–17):** sets and Venn diagrams, inclusion–exclusion, the Kolmogorov axioms and the complement/"at least one" trick, conditional probability $P(A|B) = P(A\cap B)/P(B)$, the law of total probability and Bayes' theorem (branch ÷ all branches, beware base rates), and independence ($P(A\cap B)=P(A)P(B)$ — not the same as mutually exclusive).
- **Random variables (L18–20):** discrete vs. continuous classification, PMFs and step-function CDFs (convert by accumulating or differencing jumps, watch endpoints), and expectation $E[X]=\sum x\,p(x)$ — the pure premium — with unconditional linearity.

**Next block (Lessons 21–24):** variance and standard deviation, PDFs for continuous random variables, continuous expectation and variance, and the Phase 0 capstone review — completing Foundations before the three-exam rotation begins at Lesson 25.
