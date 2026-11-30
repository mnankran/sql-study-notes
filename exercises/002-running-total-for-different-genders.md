# 002 · Running Total for Different Genders

**Pattern:** Running Totals · **Topic:** to fill after solving · **Status:** Not solved · **Date:** —

**Source:** [DataVidhya: Running Total for Different Genders](https://datavidhya.com/coding-problems/questionDetails/question/running-total-for-different-genders/) · Pattern 2 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=312s) (Darshil Parmar)

## Question

A game tracks points scored by players on successive days. For each gender, calculate `total` as the cumulative score through the current day, keeping the input order when several scores fall on the same day.

**Output columns:** `gender`, `day`, `total`, ordered by gender and day.

**Rules**

- Use every input row in the calculation.
- Follow the calculation, tie handling and ordering described in the problem.

## Data

```sql
CREATE TABLE scores (
  player_name  VARCHAR,
  gender       VARCHAR,
  day          INT,
  score_points INT
);
```

Example input (from the problem page):

| day | gender | player_name | score_points |
|---|---|---|---|
| 1 | F | Alice | 10 |
| 1 | M | Bob | 15 |
| 1 | M | Charlie | 12 |
| 2 | F | Diana | 20 |
| 3 | F | Eve | 15 |
| 2 | M | Frank | 18 |
| 4 | F | Grace | 25 |
| 3 | M | Henry | 22 |

Expected output:

| gender | day | total |
|---|---|---|
| F | 1 | 10 |
| F | 2 | 30 |
| F | 3 | 45 |
| F | 4 | 70 |
| M | 1 | 15 |
| M | 1 | 27 |
| M | 2 | 45 |
| M | 3 | 67 |

## Approach

_To fill after solving._

## Query

```sql
-- my solution
```

## How it works

_To fill after solving._

## Result

_To fill after solving._

## Mistakes I made

_To fill after solving._

## What I learned

_To fill after solving._

## References

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/running-total-for-different-genders/
- Video, pattern 2 (Running Totals): https://www.youtube.com/watch?v=cGtPup-EwrM&t=312s
