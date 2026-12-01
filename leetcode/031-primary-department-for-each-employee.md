# 031 · Primary Department for Each Employee

**Pattern:** Advanced Select and Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1789: Primary Department for Each Employee](https://leetcode.com/problems/primary-department-for-each-employee/), section "Advanced Select and Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

An employee can belong to several departments, and marks one of them as primary with `primary_flag = 'Y'`. An employee in only one department has the flag 'N'. Return every employee with their primary department; for an employee in only one department, return that department.

**Output columns:** `employee_id`, `department_id`, in any order.

**Rules**

- `primary_flag` only holds 'Y' or 'N'.
- Every employee appears exactly once.

## Data

```sql
CREATE TABLE Employee (
  employee_id   INT,
  department_id INT,
  primary_flag  ENUM('Y', 'N'),
  PRIMARY KEY (employee_id, department_id)
);
```

Example input (from the problem page):

**Employee**

| employee_id | department_id | primary_flag |
|---|---|---|
| 1 | 1 | N |
| 2 | 1 | Y |
| 2 | 2 | N |
| 3 | 3 | N |
| 4 | 2 | N |
| 4 | 3 | Y |
| 4 | 4 | N |

Expected output:

| employee_id | department_id |
|---|---|
| 1 | 1 |
| 2 | 1 |
| 3 | 3 |
| 4 | 3 |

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

- Problem: https://leetcode.com/problems/primary-department-for-each-employee/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
