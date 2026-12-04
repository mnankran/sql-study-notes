# 052 · Department Highest Salary

**Pattern:** Window Functions (extra) · **Topic:** Window functions · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-04

**Source:** [LeetCode 184: Department Highest Salary](https://leetcode.com/problems/department-highest-salary/). It is not part of the Top SQL 50: it is one of the extra window function problems in my study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

Both solutions follow the same steps:

1. Attach the department name to each employee.
2. Inside each department, find which employees have the highest salary, ties included.
3. Keep only those employees.

They differ in step 2: Solution 1 ranks the salaries with `DENSE_RANK` and keeps rank 1; Solution 2 puts the department's highest salary next to each employee with `MAX` and keeps the employees who earn it.

## Query

### Solution 1: `DENSE_RANK`

```sql
-- -> JOIN: department name for each employee
-- -> DENSE_RANK: salary ranking inside each department, ties share the rank
WITH cte_rank_salary AS (
    SELECT
        d.name AS Department,
        e.name AS Employee,
        salary,
        DENSE_RANK() OVER (PARTITION BY d.id ORDER BY salary DESC) AS ranking
    FROM Employee AS e
    JOIN Department AS d
        ON e.departmentId = d.id
)

-- -> Keep the highest salary of each department
SELECT
    Department,
    Employee,
    salary
FROM cte_rank_salary
WHERE ranking = 1;
```

### Solution 2: `MAX` as a window function

```sql
-- -> JOIN: department name for each employee
-- -> MAX OVER: the highest salary of the department, on every employee's row
WITH cte_max_salary AS (
    SELECT
        d.name AS Department,
        e.name AS Employee,
        salary AS Salary,
        MAX(salary) OVER (PARTITION BY d.id) AS max_salary
    FROM Employee AS e
    JOIN Department AS d
        ON e.departmentId = d.id
)

-- -> Keep the employees who earn their department's highest salary
SELECT
    Department,
    Employee,
    Salary
FROM cte_max_salary
WHERE Salary = max_salary;
```

## How it works

### Solution 1

1. **`DENSE_RANK() OVER (PARTITION BY d.id ORDER BY salary DESC)`** ranks the salaries inside each department, highest first. In IT, Jim and Max (90000) both get 1 and Joe (70000) gets 2; in Sales, Henry (80000) gets 1.
2. **`WHERE ranking = 1`** keeps the top salary of each department, ties included.

### Solution 2

1. **`MAX(salary) OVER (PARTITION BY d.id)`** calculates the highest salary of each department and writes it on every row of that department, without grouping the rows:

   | Department | Employee | Salary | max_salary |
   |---|---|---|---|
   | IT | Joe | 70000 | 90000 |
   | IT | Jim | 90000 | 90000 |
   | IT | Max | 90000 | 90000 |
   | Sales | Henry | 80000 | 80000 |
   | Sales | Sam | 60000 | 80000 |

   A `GROUP BY` with `MAX` would squeeze each department into one row and lose the names; the window function keeps every employee.
2. **`WHERE Salary = max_salary`** keeps Jim, Max and Henry. Ties work on their own, because every employee who earns the maximum matches it. The `OVER` has no `ORDER BY`, because the maximum of a department does not depend on any order.

### Both solutions

1. **`JOIN Department ... ON e.departmentId = d.id`** adds the department name to each employee. Both tables have a `name` column, so the aliases `Department` and `Employee` tell them apart.
2. **`PARTITION BY d.id`** restarts the calculation in each department (see Notes).
3. **The CTE** is needed because a window function cannot go in the `WHERE` of the same query: the `WHERE` runs before the `SELECT`, where the window function is calculated.

## Result

Both solutions return the same output for the example input, matching the expected output:

| Department | Employee | Salary |
|---|---|---|
| IT | Jim | 90000 |
| IT | Max | 90000 |
| Sales | Henry | 80000 |

## Notes

### 1. `ROW_NUMBER` would lose a tie

Jim and Max share the highest salary in IT, and both must be returned. `DENSE_RANK` and `RANK` give both of them 1, so `ranking = 1` keeps both. `ROW_NUMBER` gives 1 to one of them and 2 to the other, so the query would return only Jim or only Max. For "the highest" with ties, use `RANK` or `DENSE_RANK`; for exactly one row per group, use `ROW_NUMBER`.

### 2. Partition by the department id, not by its name

`d.id` is the primary key of `Department`, so each department has a different id. Nothing guarantees the same for `d.name`: if two departments had the same name, `PARTITION BY d.name` would rank their employees together, and only the highest salary of the two would be ranked 1. I tested it with a second department named IT (id 3) whose only employee, Ana, earns 50000: with `d.id` Ana is returned as the top salary of her department; with `d.name` she is ranked below Jim and Max and disappears. My first version used `d.name`. It passes on LeetCode, but `d.id` is the column that really identifies the group. The name is still the one shown in the output.

## Mistakes I made

_None._

## What I learned

- `PARTITION BY` restarts a window function for each group, like a `GROUP BY` that keeps all the rows.
- To filter on a window function, calculate it in a CTE and filter in the outer query.
- When ties must all be returned, rank with `RANK` or `DENSE_RANK`, not `ROW_NUMBER`.
- An aggregate such as `MAX` can also be a window function: with `OVER (PARTITION BY ...)` it puts the group's value on every row instead of grouping them.

## References

- Problem: https://leetcode.com/problems/department-highest-salary/
