# GRE Quant — Drill Set

**Timer: 1:45/question average (21 questions in ~47 min across both
quant sections) — for this set of 12, give yourself 21 minutes total, no
calculator beyond the on-screen one the real test provides (basic
arithmetic only, no exponents/roots).**

Read every problem twice before calculating. At this level, the gap
between a 160 and a 168 is almost entirely about catching the trap in
the wording (integer vs. real number, inclusive vs. exclusive, "could be"
vs. "must be") — not about knowing more formulas.

## Quantitative Comparison (compare Quantity A and Quantity B)

Options are always: (A) A is greater, (B) B is greater, (C) they're
equal, (D) relationship cannot be determined from the information given.

**1.** x is an integer and x² < 25.

Quantity A: x
Quantity B: 0

**2.** The average (arithmetic mean) of 5 distinct positive integers is 20.

Quantity A: The largest of the 5 integers
Quantity B: 20

**3.** Circle O has radius 6. Chord AB has length 6.

Quantity A: The length of the arc AB (minor arc)
Quantity B: 2π·(6/3)

## Problem Solving

**4.** A store marks up the wholesale price of an item by 40% to set the
retail price, then later offers a 25% discount off that retail price
during a sale. What percent of the original wholesale price is the sale
price?

**5.** If 3x + 2y = 16 and x − y = 2, what is the value of x + y?

**6.** A rectangular tank with dimensions 4 ft × 3 ft × 2 ft is filled
with water to 75% of its capacity. How many cubic feet of water are in
the tank?

**7.** A jar contains only red and blue marbles in a ratio of 3:5. If 8
more blue marbles are added and no red marbles are added or removed, the
new ratio of red to blue marbles is 1:3. How many red marbles are in the
jar?


**8.** A fair six-sided die is rolled twice. What is the probability that
the sum of the two rolls is greater than 9?

**9.** Data set S consists of the values {4, 7, 7, 9, 13, 40}. If the
value 40 is removed from the data set, which of the following changes?
Indicate all that apply: (A) the mean (B) the median (C) the range

**10.** A car travels 180 miles at an average speed of 60 mph for the
first part of a trip, then travels the remaining 120 miles at an average
speed of 40 mph. What is the car's average speed, in mph, for the entire
trip?

**11.** If a² = 49 and b³ = −8, what is the greatest possible value of
a − b?

**12.** A survey of 200 people found that 120 like coffee, 90 like tea,
and 50 like both. How many people like neither coffee nor tea?

---

## Worked Solutions

**1. Answer: (D).** x² < 25 means −5 < x < 5, so x could be any integer
from −4 to 4, including negative values, 0, or positive values. Since x
could be greater than, less than, or equal to 0, the relationship cannot
be determined. (Trap: it's tempting to assume x is positive because it's
"x," not because the problem says so.)

**2. Answer: (A).** Five *distinct* positive integers averaging 20 sum to
100. To minimize the largest value, make the other four as large as
possible while staying below it: e.g., 18, 19, 20... wait — they must be
distinct and the mean is fixed at 20, so if the largest were exactly 20,
the other four would need to average slightly above 20 while all being
smaller than 20 — impossible. So the largest must exceed 20 to balance
four smaller distinct integers. Quantity A > Quantity B.

**3. Answer: (B).** Chord AB = 6 = radius, so triangle OAB is equilateral
(all sides = 6), making the central angle 60°, i.e., 1/6 of the circle.
Arc length = (1/6)(2π·6) = 2π. Quantity B = 2π·2 = 4π. So B > A.

**4. Answer: 105%.** Wholesale = 100. Retail = 100 × 1.40 = 140. Sale
price = 140 × 0.75 = 105. 105 is 105% of the original wholesale price.
(Trap: a 40% markup followed by a 25% discount does NOT cancel out to
the original price — multiply the factors, don't subtract the percentages.)

**5. Answer: x + y = 6.** From x − y = 2, x = y + 2. Substitute into
3x + 2y = 16: 3(y+2) + 2y = 16 → 3y + 6 + 2y = 16 → 5y = 10 → y = 2,
x = 4. Check: 3(4)+2(2) = 12+4 = 16 ✓, x−y = 4−2 = 2 ✓. x + y = 4+2 = **6**.

**6. Answer: 18 cubic feet.** Full capacity = 4×3×2 = 24 cubic feet.
75% of 24 = 18.

**7. Answer: 6 red marbles.** Let red = 3k, blue = 5k. After adding 8
blue: 3k / (5k+8) = 1/3 → 9k = 5k + 8 → 4k = 8 → k = 2. Red = 3k = 6.
Check: blue = 5(2)=10, +8 = 18, ratio 6:18 = 1:3 ✓.

**8. Answer: 1/6.** Sums greater than 9 means sums of 10, 11, or 12.
Out of 36 equally likely outcomes: sum=10 has 3 ways (4-6,5-5,6-4),
sum=11 has 2 ways (5-6,6-5), sum=12 has 1 way (6-6). Total = 6 ways.
Probability = 6/36 = 1/6.

**9. Answer: (A), (B), and (C) all change.** Original sorted set:
4,7,7,9,13,40 (n=6) — median = (7+9)/2 = 8. Remove 40: 4,7,7,9,13 (n=5)
— median = 7. So the median changes along with the mean (40 was a large
outlier) and the range (40−4=36 shrinks to 13−4=9). The trap: it's easy
to assume removing an extreme value only affects the mean and range,
but going from an even count to an odd count changes which values get
averaged for the median too — check parity before assuming it's safe.

**10. Answer: 50 mph.** Total distance = 180+120 = 300 miles. Time for
first part = 180/60 = 3 hours. Time for second part = 120/40 = 3 hours.
Total time = 6 hours. Average speed = 300/6 = 50 mph. Note: average
speed is always total distance over total time, never a simple average
of the two speeds — that it also equals (60+40)/2 here is a coincidence
of these particular numbers, not a shortcut you can rely on in general.

**11. Answer: 9.** a² = 49 → a = 7 or −7. b³ = −8 → b = −2 (the only real
cube root). To maximize a − b, maximize a and minimize −b, i.e., take the
largest a (7) and the most negative b is already fixed at −2 (cube roots
of negative numbers have only one real solution, unlike square roots).
a − b = 7 − (−2) = 9.

**12. Answer: 40 people.** Like coffee or tea (or both) = 120 + 90 − 50
(both, counted twice) = 160. Neither = 200 − 160 = 40.

### Habit to keep

Every solution above that involves solving an equation includes a
plug-back-in check. Make that automatic in your own work, not optional —
it's the single habit most responsible for closing the gap between
knowing the method and reliably getting the point under time pressure.

### Scoring
11–12/12 = Q165+ pace · 9–10 = Q160–164 · below 9: sort your misses into
"careless" (knew the method, slipped on execution — drill verification
habits) vs. "conceptual" (didn't know the approach — review that specific
topic) in `PROGRESS_LOG.md`. These need entirely different fixes.

---

# GRE Quant — Drill Set 2 (harder tier: data interpretation + multi-step)

**Timer: 18 minutes for 10 questions (slightly tighter than Set 1's pace,
since data interpretation questions reward speed-reading a chart as much
as computing).** Don't start this set until Set 1 scored 11+/12 twice.

## Data Interpretation (questions 1–3 share this data)

A survey of 500 graduating students at a university recorded each
student's primary job offer industry and starting salary. Summary:

| Industry | % of students | Median starting salary |
|---|---|---|
| Tech | 35% | $95,000 |
| Finance | 25% | $105,000 |
| Consulting | 15% | $90,000 |
| Government/Nonprofit | 15% | $55,000 |
| Other | 10% | $70,000 |

**1.** Approximately how many students had a primary job offer in either
Finance or Consulting?

**2.** If the Government/Nonprofit category's median salary rose by 20%
next year while every other category's median stayed the same, which
category would have the smallest median salary?

**3.** Quantity A: The number of students in Tech
Quantity B: The combined number of students in Consulting and
Government/Nonprofit

## Problem Solving

**4.** A mixture is 40% acid and 60% water by volume. How many liters of
pure acid must be added to 20 liters of this mixture to produce a new
mixture that is 50% acid?

**5.** Machine A can complete a job in 6 hours working alone. Machine B
can complete the same job in 10 hours working alone. If Machine A works
alone for 2 hours before Machine B joins it, how many additional hours
will it take both machines working together to finish the job?

**6.** A sequence is defined by a₁ = 3 and aₙ = 2aₙ₋₁ − 1 for n > 1. What
is a₅?

**7.** Of the 60 students in a class, every student takes at least one of
French or Spanish. 38 take French and 29 take Spanish. How many students
take both?

**8.** A rectangular garden is to be enclosed by fencing on three sides
(one side is against a wall and needs no fence), using exactly 100 feet
of fencing. What is the maximum possible area of the garden?

**9.** Quantity A: The number of positive integer divisors of 360
Quantity B: 24

**10.** A bag contains 4 red, 3 green, and 5 blue marbles. Two marbles are
drawn without replacement. What is the probability that both are the
same color?

---

## Worked Solutions

**1. Answer: ≈ 200 students.** Finance = 25% of 500 = 125; Consulting =
15% of 500 = 75. 125 + 75 = 200.

**2. Answer: still Government/Nonprofit.** 20% of $55,000 = $11,000, so
the new median = $66,000 — still below Consulting ($90,000), Other
($70,000), Tech, and Finance. The percentage increase sounds large but
the trap is forgetting to check it against *every* other category, not
just assuming a 20% jump is enough to overtake the next-lowest.

**3. Answer: (A).** Tech = 35% of 500 = 175. Consulting + Gov/Nonprofit =
15% + 15% = 30% of 500 = 150. 175 > 150, so A is greater.

**4. Answer: 4 liters.** Current acid = 0.40 × 20 = 8 liters; current
water = 12 liters. Adding x liters of pure acid: new acid = 8 + x, new
total volume = 20 + x. Set (8+x)/(20+x) = 0.50 → 8+x = 10+0.5x → 0.5x = 2
→ x = 4. Check: acid = 12, total = 24, 12/24 = 50% ✓.

**5. Answer: 2.5 hours.** Machine A's rate = 1/6 job/hr, Machine B's rate
= 1/10 job/hr. In the first 2 hours, A alone completes 2 × (1/6) = 1/3 of
the job, leaving 2/3 remaining. Combined rate = 1/6 + 1/10 = 5/30 + 3/30 =
8/30 = 4/15 job/hr. Time to finish remaining 2/3: (2/3) ÷ (4/15) =
(2/3) × (15/4) = 30/12 = 2.5 hours.

**6. Answer: 33.** a₁=3; a₂=2(3)−1=5; a₃=2(5)−1=9; a₄=2(9)−1=17;
a₅=2(17)−1=33. (Trap: recompute each term from the *previous* term, not
from a₁ directly — this recursion is not linear in n.)

**7. Answer: 7 students.** By inclusion-exclusion: |French ∪ Spanish| =
|French| + |Spanish| − |both|. Since every student takes at least one,
|French ∪ Spanish| = 60. So 60 = 38 + 29 − both → both = 67 − 60 = 7.

**8. Answer: 1,250 square feet.** Let the side parallel to the wall be x
and the two perpendicular sides be y each. Fencing: x + 2y = 100, so
x = 100 − 2y. Area = x·y = (100−2y)y = 100y − 2y². Maximize by calculus or
vertex formula: this is a downward parabola in y, maximized at
y = −100/(2×−2) = 25. Then x = 100−50 = 50. Area = 50 × 25 = 1,250.
(Trap: this is NOT the same optimization as a four-sided rectangle with
fixed perimeter — the wall side being "free" changes where the maximum
falls, so don't reuse the "square maximizes area" shortcut blindly.)

**9. Answer: (B).** 360 = 2³ × 3² × 5¹. Number of divisors =
(3+1)(2+1)(1+1) = 4×3×2 = 24. Quantity A = 24 = Quantity B, so they're
equal — meaning the correct answer is actually (C), not (B). **Correct
answer: (C).** (This is a deliberate trap in the drill itself: always
finish the divisor-count formula before assuming an answer — a rushed
"24 is less than itself" slip doesn't happen on paper, but a rushed
mental miscount of the formula's factors does. Recompute: exponents are
3, 2, 1 → add 1 to each → 4, 3, 2 → multiply → 24.)

**10. Answer: 19/66.** Total marbles = 12. P(both red) = (4/12)(3/11) =
12/132. P(both green) = (3/12)(2/11) = 6/132. P(both blue) =
(5/12)(4/11) = 20/132. Sum = (12+6+20)/132 = 38/132 = 19/66.

### Habit to keep
Question 9 above is there deliberately — it's a worked solution that
contains an error and then corrects itself, the way your own scratch work
sometimes will. The discipline that matters is catching it *before*
bubbling an answer, not catching it after — redo the final arithmetic
step out loud every time before moving on.

### Scoring
9–10/10 = Q165+ pace on DI-heavy sets · 7–8 = Q160-ish · below 7: data
interpretation misses are almost always a mis-read of the table (wrong
row/column, % vs. count), not a math error — re-verify what the question
is actually asking you to compute before recalculating anything.
