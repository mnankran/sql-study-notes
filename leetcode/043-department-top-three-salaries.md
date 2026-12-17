# 043 · Department Top Three Salaries

**Pattern:** Subqueries · **Topic:** Window functions · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-17

**Source:** [LeetCode 185: Department Top Three Salaries](https://leetcode.com/problems/department-top-three-salaries/), section "Subqueries" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Attach the department name to each employee.
2. Rank the salaries inside each department, highest first, with equal salaries sharing the rank.
3. Keep ranks 1 to 3.

## Query

```sql
-- -> JOIN: department name for each employee
-- -> DENSE_RANK: salary ranking inside each department, ties share the rank
WITH cte_highest_salary AS (
    SELECT
        d.name AS Department,
        e.name AS Employee,
        e.salary AS Salary,
        DENSE_RANK() OVER (PARTITION BY d.id ORDER BY e.salary DESC) AS dr
    FROM Employee AS e
    JOIN Department AS d
        ON e.departmentId = d.id
)

-- -> Keep the three highest distinct salaries of each department
SELECT
    Department,
    Employee,
    Salary
FROM cte_highest_salary
WHERE dr <= 3;
```

## How it works

1. **`JOIN Department ... ON e.departmentId = d.id`** adds the department name to each employee. Both tables have a `name` column, so the aliases `Department` and `Employee` tell them apart.
2. **`DENSE_RANK() OVER (PARTITION BY d.id ORDER BY e.salary DESC)`** ranks the salaries inside each department:

   | Department | Employee | Salary | dr |
   |---|---|---|---|
   | IT | Max | 90000 | 1 |
   | IT | Joe | 85000 | 2 |
   | IT | Randy | 85000 | 2 |
   | IT | Will | 70000 | 3 |
   | IT | Janet | 69000 | 4 |
   | Sales | Henry | 80000 | 1 |
   | Sales | Sam | 60000 | 2 |

3. **`WHERE dr <= 3`** removes Janet, the 4th highest salary in IT. Sales has only two salaries, so all its employees stay.
4. **The CTE** is needed because a window function cannot go in the `WHERE` of the same query: the `WHERE` runs before the `SELECT`, where the window function is calculated.

## Result

Output for the example input, matching the expected output:

| Department | Employee | Salary |
|---|---|---|
| IT | Max | 90000 |
| IT | Joe | 85000 |
| IT | Randy | 85000 |
| IT | Will | 70000 |
| Sales | Henry | 80000 |
| Sales | Sam | 60000 |

## Notes

### 1. Only `DENSE_RANK` counts distinct salaries

Joe and Randy both earn 85000. The position of the next salary, Will's 70000, depends on the function:

| Employee | Salary | `DENSE_RANK` | `RANK` | `ROW_NUMBER` |
|---|---|---|---|---|
| Max | 90000 | 1 | 1 | 1 |
| Joe | 85000 | 2 | 2 | 2 or 3 |
| Randy | 85000 | 2 | 2 | 2 or 3 |
| Will | 70000 | 3 | 4 | 4 |

`RANK` skips a position after a tie and `ROW_NUMBER` counts people, so with both of them `dr <= 3` would remove Will, who earns the 3rd highest distinct salary. In [052 · Department Highest Salary](052-department-highest-salary.md), `RANK` would also work, because rank 1 has nothing before it to skip.

### 2. Partition by the department id, not by its name

`d.id` is the primary key of `Department`, so it is different for each department; nothing guarantees the same for `d.name`. I tested it with a second department named Sales whose three employees earn more than Henry and Sam: with `d.name` the two departments are ranked together and Henry and Sam disappear, while with `d.id` each department keeps its own top three. My first version used `d.name`, which returns the right output for the example.

## Mistakes I made

_None._

## What I learned

- "Top N distinct values" per group is `DENSE_RANK` with `PARTITION BY`, filtered with `<= N` in the outer query.
- The choice between the ranking functions matters more from the 2nd position on, because that is where a tie before it changes the number.

## References

- Problem: https://leetcode.com/problems/department-top-three-salaries/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
