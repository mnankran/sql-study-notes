# 033 · Consecutive Numbers

**Pattern:** Advanced Select and Joins · **Topic:** Window functions · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-04

**Source:** [LeetCode 180: Consecutive Numbers](https://leetcode.com/problems/consecutive-numbers/), section "Advanced Select and Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Next to each row, bring the number of the row before it and of the row two before it, in id order.
2. Keep the rows whose number is equal to both: they close a run of three.
3. Return each of those numbers once.

## Query

```sql
-- -> LAG: number of the previous row (num_1) and of the row before that (num_2)
WITH cte_num_1_2 AS (
    SELECT
        *,
        LAG(num, 1) OVER (ORDER BY id) AS num_1,
        LAG(num, 2) OVER (ORDER BY id) AS num_2
    FROM Logs
)

-- -> Rows equal to the two before them close a run of three; DISTINCT returns each number once
SELECT DISTINCT
    num AS ConsecutiveNums
FROM cte_num_1_2
WHERE
    num_1 = num
    AND num_2 = num;
```

## How it works

1. **`LAG(num, 1) OVER (ORDER BY id)`** puts the number of the previous row next to each row, and **`LAG(num, 2)`** the number of the row two positions back. `ORDER BY id` defines which row comes before:

   | id | num | num_1 | num_2 |
   |---|---|---|---|
   | 1 | 1 | NULL | NULL |
   | 2 | 1 | 1 | NULL |
   | 3 | 1 | 1 | 1 |
   | 4 | 2 | 1 | 1 |
   | 5 | 1 | 2 | 1 |
   | 6 | 2 | 1 | 2 |
   | 7 | 2 | 2 | 1 |

   The first rows have no row before them, so `LAG` returns `NULL`.
2. **`WHERE num_1 = num AND num_2 = num`** keeps only id 3, where the number equals the two before it. A comparison with `NULL` is never true, so the first two rows drop out on their own.
3. **The CTE** is needed because a window function cannot go in the `WHERE`: the `WHERE` runs before the `SELECT`, where `LAG` is calculated.
4. **`DISTINCT`** returns each number once. A number repeated 5 times in a row closes three runs (rows 3, 4 and 5 of the sequence), so without `DISTINCT` it would appear 3 times.

## Result

Output for the example input, matching the expected output:

| ConsecutiveNums |
|---|
| 1 |

## Notes

### 1. `LAG` looks at the previous row, not at the previous id

`LAG(num, 1) OVER (ORDER BY id)` returns the number of the row that comes before in id order, whatever its id is. If an id were missing, the rows before and after the gap would count as neighbors. I tested ids 1, 2 and 4, all with the number 7: the query returns 7, although ids 2 and 4 are not consecutive. Here the rules say the id is an auto-increment that starts at 1, so there are no gaps and the query is right. If there could be gaps, the query would also need to check the ids, for example with `id - LAG(id, 2) OVER (ORDER BY id) = 2`.

## Mistakes I made

_None._

## What I learned

- `LAG(col, n)` brings the value from n rows before, and `LEAD(col, n)` from n rows after, in the order of the `OVER`.
- "In a row" problems compare each row with its neighbors, not count over the whole table: `COUNT(*) OVER (PARTITION BY num)` counts every appearance, consecutive or not.
- A window function cannot be filtered in the `WHERE` of the same query; calculate it in a CTE first.

## References

- Problem: https://leetcode.com/problems/consecutive-numbers/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
