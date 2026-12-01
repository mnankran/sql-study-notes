# 037 · Employees Whose Manager Left the Company

**Pattern:** Subqueries · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1978: Employees Whose Manager Left the Company](https://leetcode.com/problems/employees-whose-manager-left-the-company/), section "Subqueries" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

When a manager leaves the company, their row is deleted, but their reports keep the old `manager_id`. Return the ids of the employees who earn less than 30000 and whose manager left the company.

**Output columns:** `employee_id`, ordered by `employee_id`.

**Rules**

- The salary limit is strict: less than 30000.
- `manager_id` NULL means the employee has no manager; that is not a manager who left.

## Data

```sql
CREATE TABLE Employees (
  employee_id INT PRIMARY KEY,
  name        VARCHAR,
  manager_id  INT,
  salary      INT
);
```

Example input (from the problem page):

**Employees**

| employee_id | name | manager_id | salary |
|---|---|---|---|
| 3 | Mila | 9 | 60301 |
| 12 | Antonella | NULL | 31000 |
| 13 | Emery | NULL | 67084 |
| 1 | Kalel | 11 | 21241 |
| 9 | Mikaela | NULL | 50937 |
| 11 | Joziah | 6 | 28485 |

Expected output:

| employee_id |
|---|
| 11 |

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

- Problem: https://leetcode.com/problems/employees-whose-manager-left-the-company/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
