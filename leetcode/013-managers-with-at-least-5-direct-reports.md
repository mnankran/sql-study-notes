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

1. Count the direct reports of each manager.
2. Keep only the managers with 5 or more.
3. Look up the name of each of those managers.

## Query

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

1. **`count_managerid`** groups the employees by `managerId` and counts each group: the number of direct reports of each manager. In the example, manager 101 has 5.
2. **`managerid_5`** keeps only the managers whose count is 5 or more. It is a separate step because the count only exists after the `GROUP BY` (see Notes).
3. **`JOIN ... ON e.id = m.managerId`** matches each of those manager ids with the employee who has that `id`, which gives the manager's name.

## Result

Output for the example input, matching the expected output:

| name |
|---|
| John |

## Notes

### 1. `HAVING` filters the groups in the same query

`WHERE` runs before `GROUP BY`, so it cannot filter a count. That is why the filter needs its own CTE here. `HAVING` runs after `GROUP BY` and filters the groups directly, so the two CTEs can be one subquery:

```sql
SELECT e.name
FROM Employee AS e
JOIN (
    SELECT managerId
    FROM Employee
    GROUP BY managerId
    HAVING COUNT(*) >= 5
) AS m
    ON e.id = m.managerId;
```

### 2. The match uses `id`, not `name`

The count and the join both use the manager's `id`. Two managers can have the same name, and grouping or joining by `name` would merge them into one. The `id` is unique, so each manager is counted separately.

The employees with no manager form a group with `managerId` NULL. That group never reaches the result: `COUNT(managerId)` gives it 0, and `NULL = e.id` is never true in the join.

## Mistakes I made

_None._

## What I learned

- To count rows per value of a column, `GROUP BY` that column and `COUNT`; here, the direct reports per manager.
- `WHERE` cannot filter an aggregate: filter it in a later step (a CTE) or with `HAVING`.
- When a column points to the `id` of the same table (`managerId` → `id`), a join on that pair turns the id into the row's other columns, such as the name.

## References

- Problem: https://leetcode.com/problems/managers-with-at-least-5-direct-reports/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
