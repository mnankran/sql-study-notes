# 046 · Delete Duplicate Emails

**Pattern:** Advanced String Functions / Regex / Clause · **Topic:** Window functions · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-17

**Source:** [LeetCode 196: Delete Duplicate Emails](https://leetcode.com/problems/delete-duplicate-emails/), section "Advanced String Functions / Regex / Clause" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

A table of people has some repeated emails. Delete the duplicate rows so that each email stays only once, keeping the row with the smallest id.

**Output columns:** the `Person` table after the change, in any order.

**Rules**

- Write a `DELETE` statement, not a `SELECT`. LeetCode shows the table after your statement runs.
- Emails have no uppercase letters.

## Data

```sql
CREATE TABLE Person (
  id    INT PRIMARY KEY,
  email VARCHAR
);
```

Example input (from the problem page):

**Person**

| id | email |
|---|---|
| 1 | john@example.com |
| 2 | bob@example.com |
| 3 | john@example.com |

Expected output:

| id | email |
|---|---|
| 1 | john@example.com |
| 2 | bob@example.com |

## Approach

1. Number the rows of each email, from the smallest id to the largest.
2. The row numbered 1 is the one to keep; every row after it is a duplicate.
3. Delete from the table the ids of the duplicates.

## Query

```sql
-- -> Number the rows of each email: the smallest id gets 1
WITH cte_rn AS (
    SELECT
        *,
        ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM Person
)

-- -> Delete the duplicates: every row after the first of each email
DELETE FROM Person
WHERE id IN (
    SELECT id
    FROM cte_rn
    WHERE rn > 1
);
```

## How it works

1. **`ROW_NUMBER() OVER (PARTITION BY email ORDER BY id)`** restarts the count for each email and gives 1 to the smallest id:

   | id | email | rn |
   |---|---|---|
   | 2 | bob@example.com | 1 |
   | 1 | john@example.com | 1 |
   | 3 | john@example.com | 2 |

2. **The subquery** returns the ids with `rn > 1`, the rows to delete: only id 3.
3. **`DELETE FROM Person WHERE id IN (...)`** removes those rows from the table. `DELETE` has no column list, because it removes whole rows.

## Result

The `Person` table after the statement, matching the expected output:

| id | email |
|---|---|
| 1 | john@example.com |
| 2 | bob@example.com |

I also tested it with an email repeated three times and ids inserted out of order: the smallest id of each email stayed.

## Notes

### 1. The `DELETE` is on the table, not on the CTE

The CTE is a temporary result, used only to find the rows. In MySQL, deleting from the CTE fails with error 1288 (the target table is not updatable). `id` is the primary key, so it links each row of the CTE to exactly one row of `Person`.

### 2. Check with a `SELECT` before deleting

A `DELETE` without `WHERE` removes every row of the table, and a wrong filter removes the wrong ones. Replacing `DELETE` with `SELECT *` and keeping the same `WHERE` shows the rows that would be deleted.

## Mistakes I made

_None._

## What I learned

- `DELETE FROM table WHERE ...` removes whole rows from a table.
- To remove duplicates, number the rows of each group with `ROW_NUMBER` and delete the ones with `rn > 1`. The `ORDER BY` decides which row stays.
- `rn = 1` returns the rows to keep, and `rn > 1` the rows to delete.

## References

- Problem: https://leetcode.com/problems/delete-duplicate-emails/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
