# GRE Quant — Drill Set 2 (harder, tighter timing)

**Prerequisite:** Score 9+/12 on `quant_drills.md` Set 1 before starting
this set — if you're still below that, redo Set 1 instead of adding new
material on a shaky foundation.

**Timer: 1:30/question average (tighter than Set 1's 1:45) — give
yourself 18 minutes total for these 12, no calculator beyond the
on-screen one the real test provides.**

This set leans harder into exponent manipulation, combinatorics, and
multi-step word problems — the question types that cost the most time
when you're not fluent with the underlying shortcut.

## Quantitative Comparison (compare Quantity A and Quantity B)

Options are always: (A) A is greater, (B) B is greater, (C) they're
equal, (D) relationship cannot be determined from the information given.

**1.** y = x² − 4x + 7, where x can be any real number.

Quantity A: y
Quantity B: 3

**2.** Set S consists of every multiple of 3 from 3 through 99, inclusive.

Quantity A: the median of set S
Quantity B: 51

**3.** A jar contains 4 red marbles and 6 blue marbles. Two marbles are
drawn at random, without replacement.

Quantity A: the probability both marbles drawn are red
Quantity B: 1/9

## Problem Solving

**4.** A committee of 4 people is to be chosen from 6 men and 5 women.
How many different committees can be formed that include **at least 2
women**?

**5.** Machine A can complete a job alone in 6 hours; Machine B can
complete the same job alone in 8 hours. Machine A works alone for the
first 2 hours, then Machine B joins it and they work together until the
job is finished. How many hours, total, from the start, does the job
take?

**6.** In right triangle ABC, the right angle is at A, AB = 9, and
AC = 12. What is the length of the altitude from A to the hypotenuse BC?

**7.** If 4^x · 2^(x+3) = 2^18, what is the value of x?

**8.** The average (arithmetic mean) of 8 numbers is 15. When one of the
numbers is removed, the average of the remaining 7 numbers is 14. What
number was removed?

**9.** A solution is 40% acid and 60% water by volume. How many liters of
pure acid must be added to 20 liters of this solution to produce a new
solution that is 50% acid?

**10.** A sequence is defined by a₁ = 3 and a(n+1) = 2a(n) − 1 for n ≥ 1.
What is a₅?

**11.** A committee of 3 people is selected at random from a group of 5
men and 4 women. What is the probability that the committee includes
exactly 1 woman?

**12.** What is the remainder when 7^100 is divided by 5?

---

## Worked Solutions

**1. Answer: (D).** Complete the square: y = (x−2)² + 3. The minimum
value of y is 3, occurring only at x = 2; for every other value of x,
y > 3. So the relationship is sometimes "equal" (x = 2) and sometimes
"A greater" (every other x) — it is never constant across all permitted
values, so it cannot be determined. (Trap: it's tempting to see "y ≥ 3
always" and jump to answer A, but QC requires one single relationship to
hold in *every* case, and "always greater-or-equal" isn't one of the four
options — equal-sometimes-and-greater-otherwise is exactly what D is for.)

**2. Answer: (C).** Multiples of 3 from 3 to 99 inclusive: 99/3 = 33
terms. The median of 33 ordered terms is the 17th term: 3 × 17 = 51. Both
quantities equal 51.

**3. Answer: (A).** P(both red) = (4/10)(3/9) = 12/90 = 2/15 ≈ 0.1333.
1/9 ≈ 0.1111. Since 2/15 > 1/9 (cross-multiply: 2×9=18 vs 1×15=15, 18>15
confirms it), Quantity A is greater.

**4. Answer: 215 committees.** Split by number of women (must be 2, 3, or
4, since the committee has 4 people total):
- 2 women, 2 men: C(5,2)×C(6,2) = 10 × 15 = 150
- 3 women, 1 man: C(5,3)×C(6,1) = 10 × 6 = 60
- 4 women, 0 men: C(5,4)×C(6,0) = 5 × 1 = 5
Total = 150 + 60 + 5 = **215**. (Trap: "at least 2" means you must sum
three separate cases, not just compute one combination and stop.)

**5. Answer: 30/7 hours (≈ 4 hours 17 minutes).** Rate A = 1/6 job/hr,
Rate B = 1/8 job/hr. After working alone 2 hours, Machine A has completed
2 × (1/6) = 1/3 of the job, leaving 2/3 remaining. Combined rate once B
joins = 1/6 + 1/8 = 4/24 + 3/24 = 7/24 job/hr. Time to finish the
remaining 2/3: (2/3) ÷ (7/24) = (2/3) × (24/7) = 48/21 = 16/7 hours. Total
time from start = 2 + 16/7 = 14/7 + 16/7 = **30/7 hours**.

**6. Answer: 7.2.** First find BC via Pythagorean theorem:
BC = √(9² + 12²) = √(81+144) = √225 = 15. Area of the triangle using the
legs = (1/2)(9)(12) = 54. The same area, using the hypotenuse as base and
the altitude h as height = (1/2)(15)(h). Setting them equal: 54 =
(1/2)(15)(h) → h = 108/15 = **7.2**. (Trap: don't try to find h using the
legs directly as if they were a base/height pair for the hypotenuse —
area must be computed one way and then re-used, not re-derived.)

**7. Answer: x = 5.** Rewrite 4^x as 2^(2x), so the left side becomes
2^(2x) · 2^(x+3) = 2^(2x + x + 3) = 2^(3x+3). Setting exponents equal:
3x + 3 = 18 → 3x = 15 → **x = 5**.

**8. Answer: 22.** Sum of original 8 numbers = 8 × 15 = 120. Sum of
remaining 7 numbers = 7 × 14 = 98. The removed number = 120 − 98 = **22**.

**9. Answer: 4 liters.** Acid currently present = 0.40 × 20 = 8 liters.
Let x = liters of pure acid added. New total volume = 20 + x; new acid
amount = 8 + x. Set up the target concentration: (8+x)/(20+x) = 0.50 →
8 + x = 10 + 0.5x → 0.5x = 2 → **x = 4**. (Trap: adding pure acid changes
both the numerator *and* the denominator — a common error is to add x only
to the acid amount while forgetting it also increases total volume.)

**10. Answer: 33.** a₁=3 → a₂=2(3)−1=5 → a₃=2(5)−1=9 → a₄=2(9)−1=17 →
a₅=2(17)−1=**33**.

**11. Answer: 10/21.** Total ways to choose 3 from 9 people: C(9,3) = 84.
Favorable (exactly 1 woman, 2 men): C(4,1) × C(5,2) = 4 × 10 = 40.
Probability = 40/84 = **10/21**.

**12. Answer: 1.** 7 mod 5 = 2, so 7^100 mod 5 = 2^100 mod 5. Powers of 2
mod 5 cycle with period 4: 2¹=2, 2²=4, 2³=3, 2⁴=1, then repeats. 100 is
exactly divisible by 4 (100 = 4×25), placing it at the 4th position in
the cycle, which is 1. Remainder = **1**. (Trap: don't try to compute
7^100 directly or even estimate its size — modular arithmetic problems on
the GRE are always solved by finding the cycle length, never by brute
force.)

### Habit to keep

Three of these problems (4, 9, 11) were solvable faster by first asking
"how many distinct cases/variables does this actually have?" before
writing any arithmetic. On word problems specifically, spend the first
15 seconds categorizing the problem type (work-rate, mixture, combinatorics,
sequence) before reaching for a formula — misidentifying the type is a
bigger time sink than any individual calculation.

### Scoring
11–12/12 in 18 min = Q165+ pace · 9–10 = Q160–164 · below 9: note whether
you ran out of time or got stuck conceptually — if you ran out of time
despite knowing every method, the fix is more reps at this exact timing,
not more content review.
