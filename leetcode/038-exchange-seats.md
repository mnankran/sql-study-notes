# 038 · Exchange Seats

**Pattern:** Subqueries · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 626: Exchange Seats](https://leetcode.com/problems/exchange-seats/), section "Subqueries" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

Students sit in seats numbered from 1 with no gaps. Swap the seats of every two consecutive students (1 with 2, 3 with 4, and so on). If the number of students is odd, the last one keeps their seat.

**Output columns:** `id`, `student`, ordered by `id` ascending.

**Rules**

- The ids start at 1 and go up by 1 with no gaps.

## Data

```sql
CREATE TABLE Seat (
  id      INT PRIMARY KEY,
  student VARCHAR
);
```

Example input (from the problem page):

**Seat**

| id | student |
|---|---|
| 1 | Abbot |
| 2 | Doris |
| 3 | Emerson |
| 4 | Green |
| 5 | Jeames |

Expected output:

| id | student |
|---|---|
| 1 | Doris |
| 2 | Abbot |
| 3 | Green |
| 4 | Emerson |
| 5 | Jeames |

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

- Problem: https://leetcode.com/problems/exchange-seats/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
