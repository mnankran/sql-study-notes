# 051 · Rank Scores

**Pattern:** Window Functions (extra) · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 178: Rank Scores](https://leetcode.com/problems/rank-scores/). It is not part of the Top SQL 50: it is one of the extra window function problems in my study plan. LeetCode runs it in MySQL.

## Question

A table holds the score of each game. Rank the scores from highest to lowest.

**Output columns:** `score`, `rank`, ordered by `score` descending.

**Rules**

- Equal scores get the same rank.
- After a tie, the next rank is the next integer, with no gaps: 1, 1, 2, not 1, 1, 3.
- `score` is a decimal with two places.

## Data

```sql
CREATE TABLE Scores (
  id    INT PRIMARY KEY,
  score DECIMAL(3, 2)
);
```

Example input (from the problem page):

**Scores**

| id | score |
|---|---|
| 1 | 3.50 |
| 2 | 3.65 |
| 3 | 4.00 |
| 4 | 3.85 |
| 5 | 4.00 |
| 6 | 3.65 |

Expected output:

| score | rank |
|---|---|
| 4.00 | 1 |
| 4.00 | 1 |
| 3.85 | 2 |
| 3.65 | 3 |
| 3.65 | 3 |
| 3.50 | 4 |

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

- Problem: https://leetcode.com/problems/rank-scores/
