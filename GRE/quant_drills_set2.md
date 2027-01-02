# GRE Quant — Drill Set 2

**Timer: 21 minutes total for these 12 questions, no exceptions.
If you finish early, do not "check your work" by staring at the same
steps again — re-derive the answer a different way as your check, since
re-reading a flawed solution usually just re-confirms the same error.**

## Quantitative Comparison

**1.** x and y are integers such that x > y > 0 and x + y = 10.

Quantity A: The greatest possible value of x − y
Quantity B: 8

**2.** Set T = {3, 5, 5, 8, 9, 20}.

Quantity A: The median of T
Quantity B: The mean of T

**3.** A square has area 64. A circle has the same circumference as the square's perimeter.

Quantity A: The circle's area
Quantity B: 64

## Problem Solving

**4.** A company's revenue increased by 20% in Year 1 and then decreased
by 20% in Year 2, relative to each preceding year. What was the net
percent change in revenue from the start of Year 1 to the end of Year 2?

**5.** If (x − 3)(x + 5) = 0 and x ≠ −5, what is the value of x² − 2x?

**6.** Máté can paint a room in 6 hours. Working together, Máté and Elena
can paint the same room in 4 hours. How many hours would it take Elena
to paint the room alone?

**7.** A list of 7 numbers has an average of 15. When one number is
removed, the average of the remaining 6 numbers is 14. What was the
value of the number removed?

**8.** In a class of 30 students, 18 take French, 15 take Spanish, and 6
take both. How many students take neither language?

**9.** A bag contains 4 red, 3 green, and 5 blue marbles. One marble is
drawn at random and not replaced, then a second is drawn. What is the
probability that both marbles drawn are green?

**10.** The ratio of a rectangle's length to its width is 5:3. If the
perimeter is 64, what is the area?

**11.** If n is a positive integer and 3ⁿ = 243, what is the value of
2ⁿ⁺¹?

**12.** A car rental company charges a flat fee of $40 plus $0.25 per
mile driven. If a customer's total charge was $90, how many miles did
they drive?

---

## Worked Solutions

**1. Answer: (C), the quantities are equal.** x + y = 10, x > y > 0,
both integers. To maximize x − y, make x as large and y as small as
possible while keeping y > 0: y = 1, x = 9 (check: 9 > 1 > 0, sum = 10
✓). Max x − y = 9 − 1 = 8, so Quantity A = 8 = Quantity B. (Trap: it's
tempting to eyeball a "greatest possible value" question instead of
actually solving for the extreme case — always construct the boundary
example explicitly.)

**2. Answer: (B) is greater.** Median of {3,5,5,8,9,20} (already sorted,
n=6) = (5+8)/2 = 6.5. Mean = (3+5+5+8+9+20)/6 = 50/6 ≈ 8.33. The high
outlier (20) pulls the mean above the median — this is the general
pattern for right-skewed data: outliers move the mean more than the
median, so whenever a set has one unusually large value, expect mean >
median.

**3. Answer: (A) is greater.** Square area 64 → side = 8 → perimeter =
32. Circle circumference = 32 = 2πr → r = 16/π ≈ 5.09. Circle area =
πr² = π(16/π)² = 256/π ≈ 81.5. Quantity A (≈81.5) > Quantity B (64).

**4. Answer: −4%.** Let revenue start at 100. After +20%: 120. After
−20% of 120 (not of the original 100): 120 × 0.8 = 96. Net change from
100 to 96 = −4%. (Trap: percent increase/decrease of the *same*
magnitude never cancels out — always apply the second percentage to the
new base, not the original.)

**5. Answer: 3.** (x−3)(x+5) = 0 means x = 3 or x = −5. Since x ≠ −5,
x = 3. x² − 2x = 3² − 2(3) = 9 − 6 = 3.

**6. Answer: 12 hours.** Máté's rate = 1/6 room/hour. Combined rate =
1/4 room/hour. Elena's rate = 1/4 − 1/6 = 3/12 − 2/12 = 1/12 room/hour.
So Elena alone takes 12 hours.

**7. Answer: 21.** Sum of 7 numbers = 7×15 = 105. Sum of remaining 6 =
6×14 = 84. Removed number = 105 − 84 = 21.

**8. Answer: 3 students.** French or Spanish (or both) = 18+15−6 = 27.
Neither = 30 − 27 = 3.

**9. Answer: 1/22.** P(first green) = 3/12. P(second green | first
green) = 2/11. P(both) = (3/12)×(2/11) = 6/132 = 1/22.

**10. Answer: 240.** Length = 5k, width = 3k. Perimeter = 2(5k+3k) =
16k = 64 → k = 4. Length = 20, width = 12. Area = 20×12 = 240.

**11. Answer: 64.** 3ⁿ = 243 = 3⁵, so n = 5. 2ⁿ⁺¹ = 2⁶ = 64.

### Habit to keep
Questions 1 and 2 above are the ones most likely to trip up a fast but
careless solver: QC problems with "greatest/least possible value"
language (Q1) or mixed mean/median questions with an outlier (Q2) punish
eyeballing. If you missed either, the fix is a verification habit —
explicitly construct the boundary case or compute both statistics —
not more content review.

### Scoring
11–12/12 = Q165+ pace · 9–10 = Q160–164 · below 9: as with Set 1, sort
misses into careless vs. conceptual before doing anything else.
