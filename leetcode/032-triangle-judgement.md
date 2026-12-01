# 032 · Triangle Judgement

**Pattern:** Advanced Select and Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 610: Triangle Judgement](https://leetcode.com/problems/triangle-judgement/), section "Advanced Select and Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

Each row holds the lengths of three line segments. For every row, report whether the three segments can form a triangle.

**Output columns:** `x`, `y`, `z`, `triangle` ('Yes' or 'No'), in any order.

**Rules**

- Every row of the input appears in the output.

## Data

```sql
CREATE TABLE Triangle (
  x INT,
  y INT,
  z INT,
  PRIMARY KEY (x, y, z)
);
```

Example input (from the problem page):

**Triangle**

| x | y | z |
|---|---|---|
| 13 | 15 | 30 |
| 10 | 20 | 15 |

Expected output:

| x | y | z | triangle |
|---|---|---|---|
| 13 | 15 | 30 | No |
| 10 | 20 | 15 | Yes |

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

## Notes

_To fill after solving, only if there is something important to know._

## Mistakes I made

_To fill after solving._

## What I learned

_To fill after solving._

## References

- Problem: https://leetcode.com/problems/triangle-judgement/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
