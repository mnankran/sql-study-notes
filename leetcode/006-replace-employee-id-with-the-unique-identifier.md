# 006 · Replace Employee ID With The Unique Identifier

**Pattern:** Basic Joins · **Topic:** Joins · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 1378: Replace Employee ID With The Unique Identifier](https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Start from the table that has every employee.
2. Bring each employee's unique id from the second table, keeping the employees who have none.
3. Return the unique id and the name.

## Query

```sql
SELECT
    EmployeeUNI.unique_id,
    Employees.name
FROM Employees
LEFT JOIN EmployeeUNI
    USING (id);
```

## How it works

1. **`FROM Employees`** starts from the table with every employee, so it is the left side of the join.
2. **`LEFT JOIN EmployeeUNI`** keeps every employee and brings the unique id when there is one. Employees with no match get NULL (see Notes).
3. **`USING (id)`** joins on the `id` column, which has the same name in both tables. It is the same as `ON Employees.id = EmployeeUNI.id`.
4. **`SELECT EmployeeUNI.unique_id, Employees.name`** returns the two columns in the order the problem asks for.

## Result

Output for the example input, matching the expected output:

| unique_id | name |
|---|---|
| NULL | Alice |
| NULL | Bob |
| 2 | Meir |
| 3 | Winston |
| 1 | Jonathan |

## Notes

### 1. `LEFT JOIN` keeps the rows with no match; `JOIN` drops them

`JOIN` (an inner join) only returns rows that have a match in both tables. `LEFT JOIN` returns every row of the left table and fills the columns of the right table with NULL when there is no match.

| Join | Result |
|---|---|
| `JOIN` | Meir, Winston, Jonathan |
| `LEFT JOIN` | Alice (NULL), Bob (NULL), Meir, Winston, Jonathan |

The order of the tables matters: the table that must keep every row goes in the `FROM`, on the left. `FROM EmployeeUNI LEFT JOIN Employees` would keep every unique id instead, and Alice and Bob would still be missing.

## Mistakes I made

My first attempt:

```sql
SELECT EmployeeUNI.unique_id, Employees.name
FROM Employees
LEFT JOIN EmployeeUNI
USING id
```

- **`USING id` without parentheses:** MySQL returns a syntax error. `USING` always takes the column list in parentheses: `USING (id)`.

## What I learned

- When the output must keep every row of one table, even without a match, use `LEFT JOIN` with that table on the left.
- `USING` always takes parentheses: `USING (id)`.

## References

- Problem: https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
