# 043 · Department Top Three Salaries

**Pattern:** Subqueries · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 185: Department Top Three Salaries](https://leetcode.com/problems/department-top-three-salaries/), section "Subqueries" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A company wants to see the high earners in each department. A high earner is an employee whose salary is among the three highest distinct salaries of their department. Return the department name, the employee name and the salary of every high earner.

**Output columns:** `Department`, `Employee`, `Salary`, in any order.

**Rules**

- "Top three" is over distinct salaries: two employees with the same salary share a position, so a department can return more than three people.
- A department with fewer than three distinct salaries returns all its employees.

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
| 1 | Joe | 85000 | 1 |
| 2 | Henry | 80000 | 2 |
| 3 | Sam | 60000 | 2 |
| 4 | Max | 90000 | 1 |
| 5 | Janet | 69000 | 1 |
| 6 | Randy | 85000 | 1 |
| 7 | Will | 70000 | 1 |

**Department**

| id | name |
|---|---|
| 1 | IT |
| 2 | Sales |

Expected output:

| Department | Employee | Salary |
|---|---|---|
| IT | Max | 90000 |
| IT | Joe | 85000 |
| IT | Randy | 85000 |
| IT | Will | 70000 |
| Sales | Henry | 80000 |
| Sales | Sam | 60000 |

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

- Problem: https://leetcode.com/problems/department-top-three-salaries/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
