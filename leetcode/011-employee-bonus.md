# 011 · Employee Bonus

**Pattern:** Basic Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 577: Employee Bonus](https://leetcode.com/problems/employee-bonus/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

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

- Problem: https://leetcode.com/problems/employee-bonus/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
