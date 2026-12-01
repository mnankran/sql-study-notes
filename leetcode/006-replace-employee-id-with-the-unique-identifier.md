# 006 · Replace Employee ID With The Unique Identifier

**Pattern:** Basic Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1378: Replace Employee ID With The Unique Identifier](https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

One table has each employee's id and name; another maps some employee ids to a unique id. Return every employee's name with their unique id, showing NULL when the employee has no unique id.

**Output columns:** `unique_id`, `name`, in any order.

**Rules**

- Every employee appears in the output, even without a unique id.

## Data

```sql
CREATE TABLE Employees (
  id   INT PRIMARY KEY,
  name VARCHAR
);

CREATE TABLE EmployeeUNI (
  id        INT,
  unique_id INT,
  PRIMARY KEY (id, unique_id)
);
```

Example input (from the problem page):

**Employees**

| id | name |
|---|---|
| 1 | Alice |
| 7 | Bob |
| 11 | Meir |
| 90 | Winston |
| 3 | Jonathan |

**EmployeeUNI**

| id | unique_id |
|---|---|
| 3 | 1 |
| 11 | 2 |
| 90 | 3 |

Expected output:

| unique_id | name |
|---|---|
| NULL | Alice |
| NULL | Bob |
| 2 | Meir |
| 3 | Winston |
| 1 | Jonathan |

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

- Problem: https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
