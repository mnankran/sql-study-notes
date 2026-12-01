# 011 · All People Report to the Given Manager

**Pattern:** Hierarchy Traversal · **Topic:** to fill after solving · **Platform:** DataVidhya · **Status:** Not solved · **Date:** —

**Source:** [DataVidhya: All People Report to the Given Manager](https://datavidhya.com/coding-problems/questionDetails/question/all-people-report-to-the-given-manager/) · Pattern 11 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=2676s) (Darshil Parmar)

## Question

An organization wants every employee who reports to its top-level manager, directly or through any number of intermediate managers. The top-level manager is the employee whose `manager_id` is NULL; do not include that manager in the result.

**Output columns:** `employee_id`, ordered ascending.

**Rules**

- Exactly one employee has a NULL `manager_id`.
- Include direct and indirect reports, but exclude the top-level manager.

## Data

```sql
CREATE TABLE employees (
  employee_id INT,
  manager_id  INT,
  name        VARCHAR
);
```

Example input (from the problem page):

| employee_id | manager_id | name |
|---|---|---|
| 101 | NULL | CEO |
| 102 | 101 | Alice |
| 103 | 101 | Bob |
| 104 | 102 | Charlie |
| 105 | 102 | Diana |

Expected output:

| employee_id |
|---|
| 102 |
| 103 |
| 104 |
| 105 |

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

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/all-people-report-to-the-given-manager/
- Video, pattern 11 (Hierarchy Traversal): https://www.youtube.com/watch?v=cGtPup-EwrM&t=2676s
