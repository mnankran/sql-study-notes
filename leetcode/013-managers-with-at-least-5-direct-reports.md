# 013 · Managers with at Least 5 Direct Reports

**Pattern:** Basic Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 570: Managers with at Least 5 Direct Reports](https://leetcode.com/problems/managers-with-at-least-5-direct-reports/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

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

- Problem: https://leetcode.com/problems/managers-with-at-least-5-direct-reports/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
