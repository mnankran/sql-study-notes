# 017 · Project Employees I

**Pattern:** Basic Aggregate Functions · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1075: Project Employees I](https://leetcode.com/problems/project-employees-i/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

One table links employees to the projects they work on; another has each employee's years of experience. For each project, return the average experience of its employees.

**Output columns:** `project_id`, `average_years`, in any order.

**Rules**

- Round `average_years` to 2 decimal places.
- `experience_years` is never NULL.

## Data

```sql
CREATE TABLE Project (
  project_id  INT,
  employee_id INT,
  PRIMARY KEY (project_id, employee_id)
);

CREATE TABLE Employee (
  employee_id      INT PRIMARY KEY,
  name             VARCHAR,
  experience_years INT
);
```

Example input (from the problem page):

**Project**

| project_id | employee_id |
|---|---|
| 1 | 1 |
| 1 | 2 |
| 1 | 3 |
| 2 | 1 |
| 2 | 4 |

**Employee**

| employee_id | name | experience_years |
|---|---|---|
| 1 | Khaled | 3 |
| 2 | Ali | 2 |
| 3 | John | 1 |
| 4 | Doe | 2 |

Expected output:

| project_id | average_years |
|---|---|
| 1 | 2.00 |
| 2 | 2.50 |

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

- Problem: https://leetcode.com/problems/project-employees-i/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
