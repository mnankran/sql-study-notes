# 033 · Consecutive Numbers

**Pattern:** Advanced Select and Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 180: Consecutive Numbers](https://leetcode.com/problems/consecutive-numbers/), section "Advanced Select and Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A log table stores numbers with an auto-increment id that starts at 1. Return every number that appears at least three times in a row.

**Output columns:** `ConsecutiveNums`, in any order.

**Rules**

- "In a row" means consecutive ids.
- Each number appears only once in the output.

## Data

```sql
CREATE TABLE Logs (
  id  INT PRIMARY KEY,
  num VARCHAR
);
```

Example input (from the problem page):

**Logs**

| id | num |
|---|---|
| 1 | 1 |
| 2 | 1 |
| 3 | 1 |
| 4 | 2 |
| 5 | 1 |
| 6 | 2 |
| 7 | 2 |

Expected output:

| ConsecutiveNums |
|---|
| 1 |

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

- Problem: https://leetcode.com/problems/consecutive-numbers/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
