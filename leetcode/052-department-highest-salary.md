# 052 · Department Highest Salary

**Pattern:** Window Functions (extra) · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 184: Department Highest Salary](https://leetcode.com/problems/department-highest-salary/). It is not part of the Top SQL 50: it is one of the extra window function problems in my study plan. LeetCode runs it in MySQL.

## Question

One table lists employees with their salary and department; another gives the name of each department. For each department, return the employees with the highest salary.

**Output columns:** `Department`, `Employee`, `Salary`, in any order.

**Rules**

- If several employees share the highest salary of a department, return all of them.
- `Department` and `Employee` are names, not ids.

## Data

```sql
CREATE TABLE Employee (
  id           INT PRIMARY KEY,
  name         VARCHAR,
  salary       INT,
  departmentId INT
);

CREATE TABLE Department (
  id   INT PRIMARY KEY,
  name VARCHAR
);
```

Example input (from the problem page):

**Employee**

| id | name | salary | departmentId |
|---|---|---|---|
| 1 | Joe | 70000 | 1 |
| 2 | Jim | 90000 | 1 |
| 3 | Henry | 80000 | 2 |
| 4 | Sam | 60000 | 2 |
| 5 | Max | 90000 | 1 |

**Department**

| id | name |
|---|---|
| 1 | IT |
| 2 | Sales |

Expected output:

| Department | Employee | Salary |
|---|---|---|
| IT | Jim | 90000 |
| Sales | Henry | 80000 |
| IT | Max | 90000 |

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

- Problem: https://leetcode.com/problems/department-highest-salary/
