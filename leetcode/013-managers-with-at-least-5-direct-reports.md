# 013 · Managers with at Least 5 Direct Reports

**Pattern:** Basic Joins · **Topic:** Aggregation · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 570: Managers with at Least 5 Direct Reports](https://leetcode.com/problems/managers-with-at-least-5-direct-reports/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

Each employee row points to their manager through `managerId`. Return the names of the managers who have at least five direct reports.

**Output columns:** `name`, in any order.

**Rules**

- `managerId` NULL means the employee has no manager.
- No employee is their own manager.

## Data

```sql
CREATE TABLE Employee (
  id         INT PRIMARY KEY,
  name       VARCHAR,
  department VARCHAR,
  managerId  INT
);
```

Example input (from the problem page):

**Employee**

| id | name | department | managerId |
|---|---|---|---|
| 101 | John | A | NULL |
| 102 | Dan | A | 101 |
| 103 | James | A | 101 |
| 104 | Amy | A | 101 |
| 105 | Anne | A | 101 |
| 106 | Ron | B | 101 |

Expected output:

| name |
|---|
| John |

## Approach

Both solutions follow the same steps:

1. Count the direct reports of each manager.
2. Keep only the managers with 5 or more.
3. Look up the name of each of those managers.

They differ in step 2: Solution 1 filters the counts with `HAVING`, in the same CTE; Solution 2 filters them with `WHERE`, in a second CTE.

## Query

### Solution 1: `HAVING`

```sql
-- -> count_managerid: managers with 5 or more direct reports
WITH count_managerid AS (
    SELECT managerId
    FROM Employee
    GROUP BY managerId
    HAVING COUNT(managerId) >= 5
)

-- -> JOIN: find the name of each of those managers by their id
SELECT
    e.name
FROM Employee AS e
JOIN count_managerid AS c
    ON e.id = c.managerId;
```

### Solution 2: two CTEs

```sql
-- -> count_managerid: number of direct reports per manager
WITH count_managerid AS (
    SELECT
        managerId,
        COUNT(managerId) AS count_managerid
    FROM Employee
    GROUP BY managerId
),

-- -> managerid_5: only the managers with 5 or more direct reports
managerid_5 AS (
    SELECT managerId
    FROM count_managerid
    WHERE count_managerid >= 5
)

-- -> JOIN: find the name of each of those managers by their id
SELECT
    e.name
FROM Employee AS e
JOIN managerid_5 AS m
    ON e.id = m.managerId;
```

## How it works

### Solution 1

1. **`GROUP BY managerId`** with **`COUNT(managerId)`** counts the direct reports of each manager. In the example, manager 101 has 5.
2. **`HAVING COUNT(managerId) >= 5`** keeps only the managers whose count is 5 or more, right after the grouping (see Notes). The `SELECT` returns only `managerId`: `HAVING` can use `COUNT` without the count being a column of the result.

### Solution 2

1. **`count_managerid`** counts the direct reports of each manager, as in Solution 1, but keeps every manager.
2. **`managerid_5`** keeps only the managers whose count is 5 or more. It needs its own CTE because `WHERE` cannot filter a count in the same query as the `GROUP BY` (see Notes).

### Both solutions

1. **`JOIN ... ON e.id = <cte>.managerId`** matches each manager id that is left with the employee who has that `id`, which gives the manager's name.

## Result

Both solutions return the same output for the example input, matching the expected output:

| name |
|---|
| John |

## Notes

### 1. `WHERE` filters rows, `HAVING` filters groups

`WHERE` runs before `GROUP BY`, so the count does not exist yet when it runs, and it cannot filter it. That is why Solution 2 needs a second CTE: there, the count is already a column, and `WHERE` can filter it. `HAVING` runs after `GROUP BY` and filters the groups directly, so Solution 1 does the same in one step. It is the usual way to filter an aggregate.

### 2. The match uses `id`, not `name`

The count and the join both use the manager's `id`. Two managers can have the same name, and grouping or joining by `name` would merge them into one. The `id` is unique, so each manager is counted separately.

The employees with no manager form a group with `managerId` NULL. That group never reaches the result: `COUNT(managerId)` gives it 0, and `NULL = e.id` is never true in the join.

## Mistakes I made

_None._

## What I learned

- To count rows per value of a column, `GROUP BY` that column and `COUNT`; here, the direct reports per manager.
- `WHERE` filters rows before the grouping and `HAVING` filters groups after it: to filter a count, use `HAVING` (or a later step, such as a CTE).
- When a column points to the `id` of the same table (`managerId` → `id`), a join on that pair turns the id into the row's other columns, such as the name.

## References

- Problem: https://leetcode.com/problems/managers-with-at-least-5-direct-reports/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
