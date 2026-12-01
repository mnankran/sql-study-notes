# 011 · Employee Bonus

**Pattern:** Basic Joins · **Topic:** Joins · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 577: Employee Bonus](https://leetcode.com/problems/employee-bonus/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

One table lists the employees and another lists the bonus some of them received. Return the name and bonus of every employee whose bonus is less than 1000 or who received no bonus at all.

**Output columns:** `name`, `bonus`, in any order.

**Rules**

- An employee with no bonus is returned with `bonus` NULL.

## Data

```sql
CREATE TABLE Employee (
  empId      INT PRIMARY KEY,
  name       VARCHAR,
  supervisor INT,
  salary     INT
);

CREATE TABLE Bonus (
  empId INT PRIMARY KEY,
  bonus INT
);
```

Example input (from the problem page):

**Employee**

| empId | name | supervisor | salary |
|---|---|---|---|
| 3 | Brad | NULL | 4000 |
| 1 | John | 3 | 1000 |
| 2 | Dan | 3 | 2000 |
| 4 | Thomas | 3 | 4000 |

**Bonus**

| empId | bonus |
|---|---|
| 2 | 500 |
| 4 | 2000 |

Expected output:

| name | bonus |
|---|---|
| Brad | NULL |
| John | NULL |
| Dan | 500 |

## Approach

1. Keep every employee, with or without a bonus.
2. Keep only the employees whose bonus is under 1000 or who have no bonus.

## Query

```sql
-- -> LEFT JOIN: keep every employee, with or without a bonus
-- -> WHERE: keep the bonuses under 1000 and the employees with no bonus
SELECT
    e.name,
    b.bonus
FROM Employee AS e
LEFT JOIN Bonus AS b
    USING (empId)
WHERE
    b.bonus < 1000
    OR b.bonus IS NULL;
```

## How it works

1. **`LEFT JOIN Bonus USING (empId)`** keeps every employee. An employee with no bonus gets NULL in `b.bonus`.
2. **`b.bonus < 1000`** keeps the employees with a bonus under 1000.
3. **`OR b.bonus IS NULL`** also keeps the employees with no bonus (see Notes).

## Result

Output for the example input, matching the expected output:

| name | bonus |
|---|---|
| Brad | NULL |
| John | NULL |
| Dan | 500 |

## Notes

### 1. `NULL < 1000` is not true

A comparison with NULL returns unknown, and `WHERE` keeps only the rows where the condition is true. With only `WHERE b.bonus < 1000`, Brad and John (no bonus) are dropped and the query returns just Dan. The `OR b.bonus IS NULL` brings them back.

### 2. The filter goes in the `WHERE`, not in the `ON`

With a `LEFT JOIN`, a condition in the `ON` only decides which bonus rows match; it never removes an employee. Writing `ON e.empId = b.empId AND b.bonus < 1000` keeps Thomas too: his 2000 bonus does not match, so he comes back with `bonus` NULL, and the result has 4 rows instead of 3. To remove rows from the result, the filter has to be in the `WHERE`.

## Mistakes I made

_None._

## What I learned

- After a `LEFT JOIN`, rows with no match have NULL in the right table's columns, and a comparison like `< 1000` never keeps them: add `OR ... IS NULL` to include them.
- With a `LEFT JOIN`, a filter in the `ON` changes which rows match, while a filter in the `WHERE` changes which rows are returned.

## References

- Problem: https://leetcode.com/problems/employee-bonus/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
