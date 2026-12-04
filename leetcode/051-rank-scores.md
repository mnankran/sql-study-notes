# 051 · Rank Scores

**Pattern:** Window Functions (extra) · **Topic:** Window functions · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-04

**Source:** [LeetCode 178: Rank Scores](https://leetcode.com/problems/rank-scores/). It is not part of the Top SQL 50: it is one of the extra window function problems in my study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Number the scores from highest to lowest, giving equal scores the same rank and leaving no gaps after a tie.
2. Order the result by score, highest first.

## Query

```sql
-- -> DENSE_RANK: same rank for ties, no gaps after them
-- -> ORDER BY at the end: the order of the result
SELECT
    score,
    DENSE_RANK() OVER (ORDER BY score DESC) AS `rank`
FROM Scores
ORDER BY score DESC;
```

## How it works

1. **`DENSE_RANK()`** gives equal scores the same rank and continues with the next integer, as the rules ask. The three ranking functions only differ on ties:

   | score | `ROW_NUMBER` | `RANK` | `DENSE_RANK` |
   |---|---|---|---|
   | 4.00 | 1 | 1 | 1 |
   | 4.00 | 2 | 1 | 1 |
   | 3.85 | 3 | 3 | 2 |
   | 3.65 | 4 | 4 | 3 |
   | 3.65 | 5 | 4 | 3 |
   | 3.50 | 6 | 6 | 4 |

   `ROW_NUMBER` breaks ties arbitrarily, `RANK` repeats the rank and then skips (1, 1, 3), and `DENSE_RANK` repeats it without skipping (1, 1, 2).
2. **`OVER (ORDER BY score DESC)`** sets the order in which the ranks are given: the highest score gets 1.
3. **`` `rank` ``** is in backticks because `RANK` is a reserved word in MySQL 8. Without them, `AS rank` is a syntax error.
4. **`ORDER BY score DESC`** at the end orders the result (see Notes).

## Result

Output for the example input, matching the expected output:

| score | rank |
|---|---|
| 4.00 | 1 |
| 4.00 | 1 |
| 3.85 | 2 |
| 3.65 | 3 |
| 3.65 | 3 |
| 3.50 | 4 |

## Notes

### 1. The `ORDER BY` inside `OVER` does not order the result

The query has two `ORDER BY`s, and they do different things:

- **`OVER (ORDER BY score DESC)`** tells `DENSE_RANK` in which order to number the rows. It does not decide the order in which the rows come out.
- **`ORDER BY score DESC` at the end** is what orders the result.

Without the final `ORDER BY`, the ranks are still right, but the database may return the rows in any order. MySQL usually returns them in the order of the window function, so the query may even pass without it, but that is internal behavior, not a guarantee. When the order of the result matters, the query needs an `ORDER BY` at the end, even if it looks redundant.

## Mistakes I made

_None._

## What I learned

- `ROW_NUMBER`, `RANK` and `DENSE_RANK` only differ on ties: 1, 2, 3 / 1, 1, 3 / 1, 1, 2.
- The `ORDER BY` inside `OVER` sets the order of the calculation; only the `ORDER BY` at the end sets the order of the result.
- A column name that is a reserved word, such as `rank`, goes in backticks in MySQL.

## References

- Problem: https://leetcode.com/problems/rank-scores/
