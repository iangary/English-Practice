# GRE Quant — Drill Set 2 (harder)

**Timer: 1:40/question average for this set — 20 minutes total for 12
questions, no calculator beyond the on-screen one.** This set leans
harder on combinatorics, rates, and exponent traps than Set 1. If Set 1
felt comfortable, this is where you find out whether that comfort holds
up when the arithmetic gets uglier and the traps get quieter.

## Quantitative Comparison (compare Quantity A and Quantity B)

Options are always: (A) A is greater, (B) B is greater, (C) they're
equal, (D) relationship cannot be determined from the information given.

**1.** x and y are positive integers, and x > y.

Quantity A: x^y
Quantity B: y^x

**2.** Set S contains all multiples of 6 between 1 and 100, inclusive.
Set T contains all multiples of 9 between 1 and 100, inclusive.

Quantity A: The number of elements in S ∪ T (the union of S and T)
Quantity B: 20

**3.** Data set A: {10, 10, 10, 10, 10}. Data set B: {8, 9, 10, 11, 12}.

Quantity A: The standard deviation of data set A
Quantity B: The standard deviation of data set B

## Problem Solving

**4.** A committee of 4 people is to be chosen from a pool of 6 men and
5 women. How many distinct committees include **at least 2 women**?

**5.** Pipe A alone fills a tank in 6 hours. Pipe B alone fills the same
tank in 8 hours. Pipe C alone *drains* a full tank in 12 hours. If all
three pipes operate simultaneously on an empty tank, how long will it
take to fill the tank?

**6.** If 2^(x+3) = 4^(x−1), what is the value of x?

**7.** A square is inscribed in a circle of radius r (all four corners of
the square touch the circle). What is the ratio of the square's area to
the circle's area, in terms of π?

**8.** A company's revenue was $200,000. It grew by 20% in Year 1, then
declined by 15% in Year 2 (relative to Year 1's revenue). What was the
revenue at the end of Year 2?

**9.** A bag contains 4 red, 3 blue, and 5 green marbles. Two marbles are
drawn at random without replacement. What is the probability that both
marbles are green?

**10.** For how many integer values of x is |2x − 5| < 9 true?

**11.** A chemist has a 10% acid solution and a 40% acid solution. How
many liters of the 40% solution must be mixed with some amount of the
10% solution to produce 30 liters of a 25% acid solution?

**12.** x is a positive integer less than 200, and √x is also an
integer. How many possible values of x are there?

---

## Worked Solutions

**1. Answer: (D).** Test cases. x=3, y=2: x^y=9, y^x=8 → A bigger. But
x=4, y=3: x^y = 4³ = 64, y^x = 3⁴ = 81 → **B bigger**. Since the
relationship flips depending on which integers you pick (even with
x > y > 0 holding both times), the relationship cannot be determined.
This is the classic trap of assuming "bigger base, smaller exponent" is
always bigger — it depends on exactly which numbers, not just the
inequality between them.

**2. Answer: (A).** Multiples of 6 from 1–100: ⌊100/6⌋ = 16. Multiples
of 9: ⌊100/9⌋ = 11. Multiples of both (i.e., multiples of lcm(6,9)=18):
⌊100/18⌋ = 5. |S ∪ T| = 16 + 11 − 5 = 22. Quantity A (22) > Quantity B
(20). The trap here is forgetting to subtract the overlap — adding 16+11
directly gives 27 and leads you to the wrong comparison for the wrong
reason even though 27 > 20 too; always know *why* your number is right,
not just whether it clears the bar.

**3. Answer: (B).** Data set A is five identical values, so its standard
deviation is exactly 0 — there is no spread. Data set B has values spread
around a mean of 10, so its standard deviation is positive. Any positive
number is greater than 0, so Quantity B > Quantity A. You don't need to
actually compute B's SD — recognizing "zero spread vs. nonzero spread"
settles it immediately.

**4. Answer: 215 committees.** Total ways to choose 4 from 11 people:
C(11,4) = 330. Subtract the complement (fewer than 2 women, i.e., 0 or 1
woman): 0 women = C(5,0)·C(6,4) = 1·15 = 15. 1 woman = C(5,1)·C(6,3) =
5·20 = 100. At least 2 women = 330 − 15 − 100 = **215**. Complement
counting is almost always faster than directly summing the "exactly 2,
exactly 3, exactly 4 women" cases — use it whenever the phrase "at least"
appears with more than one case to otherwise enumerate.

**5. Answer: 4.8 hours (4 hours 48 minutes).** Rates: A = 1/6 tank/hr,
B = 1/8 tank/hr, C = −1/12 tank/hr (draining is negative). Common
denominator 24: A = 4/24, B = 3/24, C = −2/24. Combined rate = 5/24
tank/hr. Time = 1 ÷ (5/24) = 24/5 = **4.8 hours**. The only new idea
versus a standard combined-work problem is that a drain is a *negative*
rate — treat it exactly like a negative velocity in a distance problem.

**6. Answer: x = 5.** Rewrite 4^(x−1) with base 2: 4 = 2², so
4^(x−1) = 2^(2(x−1)) = 2^(2x−2). Since the bases now match, set exponents
equal: x + 3 = 2x − 2 → x = **5**. Check: 2^8 = 256, 4^4 = 256 ✓.

**7. Answer: 2/π.** If the square's diagonal equals the circle's
diameter, diagonal = 2r. For a square with diagonal d, side = d/√2, so
side = 2r/√2 = r√2, and area = (r√2)² = 2r². Circle's area = πr². Ratio
of square's area to circle's area = 2r² / πr² = **2/π**.

**8. Answer: $204,000.** $200,000 × 1.20 = $240,000 (end of Year 1).
$240,000 × 0.85 = **$204,000** (end of Year 2). Trap: a 20% gain followed
by a 15% loss does not net to a simple +5% — you must apply each
percentage to the *new* base, not the original $200,000.

**9. Answer: 5/33.** Total marbles = 12. P(first green) = 5/12.
Given the first was green, 4 green remain out of 11 total.
P(both green) = (5/12)·(4/11) = 20/132 = **5/33**.

**10. Answer: 8 integer values.** |2x − 5| < 9 means −9 < 2x − 5 < 9 →
−4 < 2x < 14 → −2 < x < 7. Integers strictly between −2 and 7:
−1, 0, 1, 2, 3, 4, 5, 6 — that's **8 values**. Trap: it's easy to
accidentally include −2 or 7 themselves; the inequality is strict, so
both endpoints are excluded.

**11. Answer: 15 liters.** Let x = liters of the 40% solution, so
(30 − x) liters of the 10% solution. Acid balance:
0.40x + 0.10(30 − x) = 0.25(30) → 0.40x + 3 − 0.10x = 7.5 →
0.30x = 4.5 → x = **15**. Check: 15 L at 40% + 15 L at 10% → average
(40+10)/2 = 25% exactly, which makes sense since the two volumes came out
equal.

**12. Answer: 14 values.** Perfect squares less than 200: 1² through
14² (14² = 196; 15² = 225, which exceeds 200). So x ∈ {1, 4, 9, ...,
196}, which is **14** values. Trap: it's tempting to say "less than 200"
means you should round √200 ≈ 14.14 down to 14 — that shortcut happens
to work here, but only check it against the actual squares, don't trust
the rounded estimate blindly on a question with a less forgiving cutoff.

### Habit to keep

Every QC question above was solvable faster by recognizing a *pattern*
(zero spread, union overlap, exponent base-matching) than by brute-force
computing both quantities fully. On the real test, spend the first 10–15
seconds of every QC question actively hunting for that shortcut before
you start calculating — calculating first and looking for the pattern
second is the single biggest cause of running out of time on Quant.

### Scoring
11–12/12 = Q165+ pace · 9–10 = Q160–164 · below 9: as with Set 1, sort
every miss into "careless" vs. "conceptual" in `PROGRESS_LOG.md`, and
note specifically whether this set's harder combinatorics/exponent
questions are your actual gap — if so, that's a topic review, not more
timed drilling (timed drilling fixes pacing and carelessness, not gaps in
method you never learned).
