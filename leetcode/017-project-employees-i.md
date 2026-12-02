# 017 · Project Employees I

**Pattern:** Basic Aggregate Functions · **Topic:** Aggregation · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 1075: Project Employees I](https://leetcode.com/problems/project-employees-i/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Attach each employee's years of experience to the projects they work on.
2. Average those years per project and round to 2 decimals.

## Query

```sql
-- -> JOIN: attach each employee's experience to their projects
-- -> GROUP BY: average the experience of the employees of each project
SELECT
    p.project_id,
    ROUND(AVG(e.experience_years), 2) AS average_years
FROM Project AS p
JOIN Employee AS e
    USING (employee_id)
GROUP BY p.project_id;
```

## How it works

1. **`JOIN Employee USING (employee_id)`** adds the years of experience to each project-employee row. Khaled works on projects 1 and 2, so his 3 years appear in both.
2. **`GROUP BY p.project_id`** makes one row per project, and **`AVG(e.experience_years)`** averages the years of its employees.
3. **`ROUND(..., 2)`** rounds the average to 2 decimals (see Notes).

## Result

Output for the example input, matching the expected output:

| project_id | average_years |
|---|---|
| 1 | 2.00 |
| 2 | 2.50 |

## Notes

### 1. `ROUND` is needed even when the example looks right

In MySQL, `AVG` of an `INT` column returns a decimal with 4 places: 2.0000 and 2.5000 here. Those happen to match 2.00 and 2.50, but a project whose employees have 3, 2 and 2 years averages 7 / 3 = 2.3333, and the expected answer is 2.33. When the rules ask for rounding, add `ROUND`, even if the example output already looks right.

## Mistakes I made

- **No rounding:** my first version returned `AVG(e.experience_years)` without `ROUND(..., 2)`. It matched the example, but not the rule (see Notes).

## What I learned

- To average a value per group from another table, join the tables and use `AVG` with `GROUP BY`.
- Check every rule of the problem, not only the example output: an answer can match the example and still miss a rule, such as the rounding.

## References

- Problem: https://leetcode.com/problems/project-employees-i/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
