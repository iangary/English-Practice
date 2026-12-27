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

# GRE Quant — Drill Set 2 (Harder Tier)

**Timer: 1:30/question average — 18 minutes for this set of 12. This is
tighter than Set 1 on purpose: Q165+ requires finishing with time to
spot-check, not finishing exactly at the buzzer.**

## Quantitative Comparison

**1.** x and y are positive integers and x/y = 0.375.

Quantity A: The smallest possible value of x + y
Quantity B: 11

**2.** Set T consists of 7 consecutive even integers. The median of T is 20.

Quantity A: The standard deviation of T
Quantity B: The standard deviation of {18, 20, 22}

**3.** n is a positive integer greater than 1.

Quantity A: (n!)²
Quantity B: (n²)!

## Problem Solving

**4.** A committee of 4 people must be chosen from a group of 6 men and 5
women. What is the probability that the committee contains exactly 2 men
and 2 women?

**5.** Machine A can complete a job in 6 hours working alone. Machine B
can complete the same job in 10 hours working alone. If Machine A works
alone for 2 hours before Machine B joins it, how many additional hours
will it take both machines working together to finish the job?

**6.** A sequence is defined by a₁ = 3 and aₙ = 2aₙ₋₁ − 1 for n > 1. What
is a₅?

**7.** The table below shows annual revenue (in $ millions) for a company:

| Year | Revenue |
|---|---|
| 2021 | 40 |
| 2022 | 50 |
| 2023 | 60 |
| 2024 | 75 |

What was the percent increase in revenue from 2022 to 2024?

**8.** If x² − 6x + k = 0 has exactly one real solution, what is the
value of k?

**9.** A box contains only triangular and square tiles. There are 50
tiles total with 164 total edges. How many triangular tiles are there?

**10.** What is the greatest value of n for which 3ⁿ is a factor of
18¹⁰?

**11.** Rectangle ABCD has a diagonal of length 13 and a width of 5.
A second rectangle is similar to ABCD with a diagonal of length 39. What
is the area of the second rectangle?

**12.** A data set of 9 distinct integers has a median of 15. If the
largest value is removed, the median of the remaining 8 integers is 14.
Which of the following must be true? Indicate all that apply:
(A) The removed value was greater than 15
(B) At least four of the remaining values are less than 15
(C) The mean of the data set decreased when the value was removed

---

## Worked Solutions

**1. Answer: (C).** x/y = 0.375 = 3/8, so x:y = 3:8 in lowest terms. The
smallest positive integer pair with this ratio is x=3, y=8 (any other
valid pair is a multiple of this one, e.g. 6:16, giving a larger sum), so
the smallest possible x+y is 3+8=11 — equal to Quantity B. (Trap: it's
tempting to assume a variable quantity described as "smallest possible"
must come out less than a fixed number — check the actual arithmetic
before assuming the comparison's direction.)

**2. Answer: (A).** T = {14,16,18,20,22,24,26} (7 consecutive evens
centered on 20) — much more spread out than {18,20,22}, so its standard
deviation is larger. Quantity A > Quantity B.

**3. Answer: (B).** Test n=2: (2!)²=4, (2²)!=4!=24. Already B > A, and
the gap only widens as n grows since (n²)! multiplies many more terms
than squaring n!. Quantity B is greater for all valid n.

**4. Answer: 10/21.** Ways to choose 2 men from 6: C(6,2)=15. Ways to
choose 2 women from 5: C(5,2)=10. Favorable = 15×10=150. Total ways to
choose any 4 from 11: C(11,4)=330. Probability = 150/330 = 15/33 = 10/21.

**5. Answer: 2.5 hours.** Machine A's rate = 1/6 job/hr, B's rate = 1/10
job/hr. After A works alone 2 hours: completed = 2/6 = 1/3. Remaining =
2/3. Combined rate = 1/6+1/10 = 5/30+3/30 = 8/30 = 4/15 job/hr. Time =
(2/3)/(4/15) = (2/3)×(15/4) = 30/12 = 2.5 hours.

**6. Answer: 33.** a₁=3. a₂=2(3)−1=5. a₃=2(5)−1=9. a₄=2(9)−1=17.
a₅=2(17)−1=33.

**7. Answer: 50%.** (75−50)/50 = 25/50 = 0.50 = 50%. (Trap: using 2021 as
the base, or computing the total increase 2021→2024, answers a different
question than the one asked — read which two years are being compared.)

**8. Answer: k = 9.** Exactly one real solution means the discriminant
is 0: b²−4ac=0 → (−6)²−4(1)(k)=0 → 36−4k=0 → k=9. (Equivalent check:
x²−6x+9=(x−3)², a perfect square with one repeated root.)

**9. Answer: 36 triangular tiles.** Let t = triangles (3 edges each), s =
squares (4 edges each). t+s=50 and 3t+4s=164. From the first equation,
s=50−t. Substitute: 3t+4(50−t)=164 → 3t+200−4t=164 → −t=−36 → t=36.
Check: 36 triangles + 14 squares = 50 ✓; 3(36)+4(14)=108+56=164 ✓. (Trap:
it's easy to solve correctly and then report the *other* variable, s=14,
instead of the one asked for — always re-read which quantity the
question wants before writing your final answer.)

**10. Answer: n = 20.** 18 = 2×3², so 18¹⁰ = 2¹⁰×3²⁰. The greatest power
of 3 dividing this is 3²⁰, so n=20.

**11. Answer: 540.** Original rectangle: diagonal 13, width 5, so by the
Pythagorean theorem the length = √(13²−5²) = √(169−25) = √144 = 12.
Original area = 5×12 = 60. The second rectangle is similar with a
diagonal 3× as long (39/13=3), so every linear dimension scales by 3,
meaning area scales by 3²=9. New area = 60×9 = 540.

**12. Answer: (A) and (B) only.** The original median (15) is the middle
value of 9 sorted numbers (5th position). Removing the largest value
necessarily removes a value that was at or above the median position,
confirming (A) — the removed value, being the maximum, was indeed
greater than 15. After removal, 8 values remain and the new median (14)
is the average of the 4th and 5th values, meaning at least 4 of the 8
remaining values are ≤14 <15, confirming (B). (C) is not necessarily
true: removing the single largest value from a data set can either
raise, lower, or (in an edge case) leave the mean unchanged relative to
the rest, depending on how far above the mean that largest value sat
relative to the new mean — it is not guaranteed to decrease just because
a large value was removed if the remaining values' own average shifts;
treat (C) as unprovable from the given information alone.

### Habit to keep
Note how many of these you got "arithmetically right but answered the
wrong quantity" (see #9) or misjudged a comparison's direction (see #1)
versus genuinely didn't know how to start. The former is a
reading-under-pressure problem — practice stating out loud what the
final answer represents before you circle it.

### Scoring
11–12/12 at this tier = genuinely Q168+ pace · 8–10 = Q163–167 ·
below 8: this tier is intentionally harder than Set 1 — don't panic, but
do re-run Set 1 at full speed before returning here to confirm the gap
is about difficulty, not a regression.
