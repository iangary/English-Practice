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

# Set 2

**Timer: 21 minutes total, same rules as Set 1 — read every problem
twice before calculating.**

## Quantitative Comparison

**1.** x and y are integers such that x + y = 10 and x > y.

Quantity A: x
Quantity B: 6

**2.** Quantity A: The number of distinct prime factors of 60
Quantity B: The number of distinct prime factors of 90

**3.** A rectangle has a perimeter of 28. Quantity A: The maximum
possible area of the rectangle. Quantity B: 50.

## Problem Solving

**4.** A recipe requires flour, sugar, and butter in the ratio 5:2:1 by
weight. If a baker uses 350 grams of flour, how many total grams of all
three ingredients combined does the recipe require?

**5.** The population of a town increased by 20% in the first year and
then decreased by 20% in the second year. What was the net percent
change in population over the two years?

**6.** If (x − 3)(x + 5) = 0 and (x − 3)(x − 7) = 0 must both be
considered, what is the value of x that satisfies both equations
simultaneously?

**7.** A train travels from City A to City B, a distance of 240 miles, in
4 hours. If it had traveled 15 mph faster, how many fewer hours would the
trip have taken (rounded to the nearest tenth)?

**8.** Six friends want to split a restaurant bill of $138 plus an 18%
tip on the pre-tip amount, divided equally. How much does each friend
pay, to the nearest cent?

**9.** In a group of 50 students, every student takes at least one of
two electives: Art or Music. 32 students take Art and 28 take Music. How
many students take both?

**10.** A bag contains 4 red, 3 green, and 5 blue marbles. If two marbles
are drawn at random without replacement, what is the probability that
both are the same color?

**11.** If the average (arithmetic mean) of 8 numbers is 15, and one of
the numbers is removed, the average of the remaining 7 numbers is 14,
what was the value of the number removed?

**12.** A cylindrical tank has a radius of 3 feet and a height of 10
feet. If water is poured into the tank at a rate of 6 cubic feet per
minute, how many minutes will it take to fill the tank completely?
(Use π ≈ 22/7, and express the answer to the nearest whole minute.)

---

## Worked Solutions

**1. Answer: (D).** x + y = 10 with x > y and both integers allows many
solutions: x=6,y=4 (x=6, equal to B); x=9,y=1 (x=9 > B); x=5.5 isn't
valid since integers required, but x=5,y=5 fails x>y — try x=5... must
have x>y so smallest valid gap is x=6,y=4 giving equality, but x=7,y=3
gives x>6. Since x can equal 6 or exceed it depending on the pair chosen,
the relationship cannot be determined. (Trap: assuming the "middle"
split is the only option — integers allow many unequal splits.)

**2. Answer: (C).** 60 = 2²×3×5 → 3 distinct primes (2, 3, 5). 90 =
2×3²×5 → 3 distinct primes (2, 3, 5). Equal.

**3. Answer: (B).** Perimeter 28 means length + width = 14. Area is
maximized when the rectangle is a square: 7×7 = 49. Since 49 < 50,
Quantity B is greater. (Trap: it's easy to stop as soon as you recall
"a square maximizes area" and assume Quantity A wins — always finish the
arithmetic and check it against the actual comparison value given.)

**4. Answer: 560 grams.** Ratio 5:2:1 means flour is 5 parts. 350g ÷ 5 =
70g per part. Total parts = 5+2+1 = 8. Total = 8 × 70 = 560 grams.

**5. Answer: −4%.** Let original population = 100. After +20%: 120.
After −20% of 120 (not of the original 100): 120 × 0.8 = 96. Net change
= 96 − 100 = −4, i.e., a 4% decrease. (Trap: +20% then −20% does NOT
cancel to 0% — the second percentage applies to a different base.)

**6. Answer: x = 3.** The first equation is satisfied by x=3 or x=−5;
the second is satisfied by x=3 or x=7. The only value satisfying both
simultaneously is the one common to both solution sets: x=3.

**7. Answer: 0.8 hours fewer.** Original speed = 240/4 = 60 mph. New
speed = 60+15 = 75 mph. New time = 240/75 = 3.2 hours. Difference =
4 − 3.2 = 0.8 hours. (Trap: don't round the speed difference's effect
intuitively — compute the new time exactly, then subtract.)

**8. Answer: $27.14 per person.** Tip = 138 × 0.18 = 24.84. Total =
138 + 24.84 = 162.84. Per person = 162.84 / 6 = 27.14.

**9. Answer: 10 students.** Art or Music (or both) = all 50 students (since
everyone takes at least one). 32 + 28 = 60. Both = 60 − 50 = 10.

**10. Answer: 19/66.** Total marbles = 12, total ways to draw 2 = C(12,2)
= 66. Same color: red pair = C(4,2)=6, green pair = C(3,2)=3, blue pair =
C(5,2)=10. Total same-color ways = 6+3+10 = 19. Probability = 19/66.

**11. Answer: 22.** Sum of 8 numbers = 8×15 = 120. Sum of remaining 7 =
7×14 = 98. Removed number = 120 − 98 = 22.

**12. Answer: 47 minutes.** Volume = πr²h ≈ (22/7)(3²)(10) = (22/7)(90) =
1980/7 ≈ 282.857 cubic feet. Time = 282.857 / 6 ≈ 47.14, rounds to 47
minutes.

### Scoring
11–12/12 = Q165+ pace · 9–10 = Q160–164 · below 9: as with Set 1, sort
misses into careless vs. conceptual in `PROGRESS_LOG.md`.
