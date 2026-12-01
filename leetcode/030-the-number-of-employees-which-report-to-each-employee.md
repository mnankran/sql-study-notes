# 030 · The Number of Employees Which Report to Each Employee

**Pattern:** Advanced Select and Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1731: The Number of Employees Which Report to Each Employee](https://leetcode.com/problems/the-number-of-employees-which-report-to-each-employee/), section "Advanced Select and Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

Each employee row has the id of the manager they report to (`reports_to`). A manager is an employee with at least one direct report. For each manager, return their id and name, how many employees report directly to them and the average age of those employees.

**Output columns:** `employee_id`, `name`, `reports_count`, `average_age`, ordered by `employee_id`.

**Rules**

- `reports_to` NULL means the employee reports to no one.
- Round `average_age` to the nearest integer.

## Data

```sql
CREATE TABLE Employees (
  employee_id INT PRIMARY KEY,
  name        VARCHAR,
  reports_to  INT,
  age         INT
);
```

Example input (from the problem page):

**Employees**

| employee_id | name | reports_to | age |
|---|---|---|---|
| 9 | Hercy | NULL | 43 |
| 6 | Alice | 9 | 41 |
| 4 | Bob | 9 | 36 |
| 2 | Winston | NULL | 37 |

Expected output:

| employee_id | name | reports_count | average_age |
|---|---|---|---|
| 9 | Hercy | 2 | 39 |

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

- Problem: https://leetcode.com/problems/the-number-of-employees-which-report-to-each-employee/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
