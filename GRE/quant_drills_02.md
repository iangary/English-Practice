# GRE Quant — Drill Set 2 (Advanced + Data Interpretation)

**Timer: 30 minutes total for all 14 questions, no calculator beyond the
on-screen basic one.** This set is longer than Set 1 and includes Data
Interpretation, which the real test always presents as a set rather than
standalone questions — expect to spend more time orienting to a table
once and less time per question after that, not equal time on every
question.

Read every problem twice before calculating, and for quantitative
comparison items specifically: before picking an answer, check whether the
relationship could flip (or become equal) under different valid values —
that check, not more arithmetic, is what separates a 165+ scorer from a
160 scorer on QC.

## Quantitative Comparison

**1.** n is a positive integer and n³ < 1000.

Quantity A: n
Quantity B: 9

**2.** S is a set of 10 distinct even integers.

Quantity A: the median of S
Quantity B: the average (arithmetic mean) of S

**3.** For any integer n, let n\* denote the greatest even integer less
than or equal to n.

Quantity A: 7\*
Quantity B: (−7)\*

**4.** Data set X = {10, 10, 10, 10, 10}. Data set Y = {2, 6, 10, 14, 18}.
Both sets have a mean of 10.

Quantity A: the standard deviation of X
Quantity B: the standard deviation of Y

## Problem Solving

**5.** A jar contains candy A and candy B in a ratio of 3:5 by weight. If
4 pounds of candy A (and no candy B) is added to the jar, the new ratio of
A to B becomes 1:1. How many pounds of candy B are in the jar?

**6.** Working alone, Pump A fills a tank in 6 hours; Pump B fills the
same tank in 4 hours. Both pumps work together for 1 hour, after which
Pump B is shut off. How much additional time, in hours, does Pump A need
working alone to finish filling the tank?

**7.** At a conference, the ratio of men to women is 5:7. If there are 8
more women than men, how many people total are at the conference?

**8.** A committee of 4 people is chosen from a group of 6 men and 5
women. How many different committees are possible if the committee must
include at least 2 women?

**9.** A store sold 60% of its inventory (by cost) in week 1 at a 20%
profit margin, and the remaining 40% in week 2 at a 5% profit margin.
(Profit margin = profit ÷ cost, for the portion sold.) What was the
store's overall profit margin on its total inventory?

**10.** The sum of 5 consecutive even integers is 100. What is the
greatest of these integers?

## Data Interpretation (use the table for questions 11–14)

**Company Z — Revenue by product line ($ millions)**

| Product Line | 2019 | 2020 |
|---|---|---|
| Software | 120 | 150 |
| Hardware | 80 | 60 |
| Services | 40 | 70 |
| **Total** | **240** | **280** |

**11.** By approximately what percent did Software revenue increase from
2019 to 2020?

**12.** In 2020, Services revenue represented approximately what percent
of total 2020 revenue?

**13.** Which product line had the greatest percent *decrease* from 2019
to 2020, and what was that percent decrease?

**14 (QC).**

Quantity A: the percent increase in Software revenue, 2019 to 2020
Quantity B: the percent decrease in Hardware revenue, 2019 to 2020

---

## Worked Solutions

**1. Answer: (D).** n³ < 1000 means n ≤ 9 (since 9³ = 729 < 1000 but
10³ = 1000, not less than). So n can be any integer from 1 to 9. When
n = 9, Quantity A equals Quantity B; when n = 1 through 8, Quantity A is
less than Quantity B. Because the comparison itself changes (equal in one
valid case, less-than in another), the relationship cannot be determined
from the information given — note this is different from "B is always
greater or equal," which isn't one of the four answer choices.

**2. Answer: (D).** Nothing constrains how the 10 distinct even integers
are distributed. {2, 4, 6, 8, 10, 12, 14, 16, 18, 20} has median = mean.
But {−100, 2, 4, 6, 8, 10, 12, 14, 16, 18} is skewed by the extreme low
value, pulling the mean well below the median. Both are valid sets of 10
distinct even integers, so the relationship cannot be determined.

**3. Answer: (A).** 7\* = 6 (the greatest even integer ≤ 7). For (−7)\*,
the trap is answering −6 — but −6 > −7, so it is *not* ≤ −7 and doesn't
qualify. The greatest even integer that is actually ≤ −7 is −8. So
Quantity A = 6, Quantity B = −8, and A is greater.

**4. Answer: (B).** Standard deviation measures spread around the mean.
X has zero spread (every value is 10), so its standard deviation is 0.
Y's values are spread out around the same mean of 10, so its standard
deviation is a positive number. B is greater. (You never need to compute
an exact standard deviation on the GRE — recognizing "no spread vs. some
spread" is the entire skill being tested.)

**5. Answer: 10 pounds.** Let candy A = 3k, candy B = 5k. After adding 4
lbs of A: (3k + 4) = 5k (since the new ratio is 1:1, meaning the amounts
are equal) → 4 = 2k → k = 2. Candy B = 5k = 10 lbs. Check: A = 6, B = 10
originally; after adding 4 lbs of A, A = 10 = B. ✓

**6. Answer: 3.5 hours (7/2).** Combined rate for the first hour:
1/6 + 1/4 = 2/12 + 3/12 = 5/12 of the tank filled. Remaining:
1 − 5/12 = 7/12. Pump A alone fills at 1/6 tank/hour, so time needed =
(7/12) ÷ (1/6) = (7/12) × 6 = 7/2 = 3.5 hours.

**7. Answer: 48 people.** Let men = 5k, women = 7k. 7k − 5k = 8 → 2k = 8
→ k = 4. Men = 20, women = 28, total = 48.

**8. Answer: 215 committees.** Sum the cases with exactly 2, 3, and 4
women: C(5,2)·C(6,2) + C(5,3)·C(6,1) + C(5,4)·C(6,0)
= (10)(15) + (10)(6) + (5)(1) = 150 + 60 + 5 = 215.
Check via complement: total committees C(11,4) = 330; committees with 0
or 1 women = C(5,0)C(6,4) + C(5,1)C(6,3) = 15 + 100 = 115;
330 − 115 = 215. ✓ Always sanity-check a "sum of cases" combinatorics
answer against its complement when you have time — they're independent
calculations that should agree.

**9. Answer: 14%.** Let total cost = 100 units. Week 1: cost = 60,
profit = 20% × 60 = 12. Week 2: cost = 40, profit = 5% × 40 = 2. Total
profit = 14 on total cost of 100 → overall margin = 14%. (Trap: the
overall margin is *not* the simple average of 20% and 5%, i.e., not
12.5% — it must be weighted by how much inventory (cost) each margin
applied to, and here the weights happen to be unequal.)

**10. Answer: 24.** Let the integers be n−4, n−2, n, n+2, n+4 (n = the
middle value). Their sum is 5n = 100 → n = 20. The greatest is
n + 4 = 24. Check: 16+18+20+22+24 = 100. ✓

**11. Answer: 25%.** (150 − 120) / 120 = 30/120 = 0.25 = 25%.

**12. Answer: 25%.** 70 / 280 = 0.25 = 25%.

**13. Answer: Hardware, a 25% decrease.** Hardware is the only line that
decreased (80 → 60). Percent decrease = (80 − 60)/80 = 20/80 = 25%.

**14. Answer: (C), they are equal.** From #11 and #13, both percentages
are exactly 25% — a deliberately placed trap in the other direction from
most QC items: here, two different-looking quantities from the same table
turn out to be numerically identical, and the only way to know that is to
actually compute both rather than assume a software increase and a
hardware decrease must differ.

### Scoring

12–14/14 = Q165+ pace · 10–11 = Q160–164 · below 10: split your misses
into "didn't finish the calculation" (timing/execution issue — redo under
time pressure) vs. "set up the wrong equation or read the table wrong"
(conceptual — review that specific problem type) in `PROGRESS_LOG.md`.
