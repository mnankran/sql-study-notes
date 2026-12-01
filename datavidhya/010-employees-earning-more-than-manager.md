# 010 · Employees Earning More Than Their Manager

**Pattern:** Self-Joins · **Topic:** to fill after solving · **Platform:** DataVidhya · **Status:** Not solved · **Date:** —

**Source:** [DataVidhya: Employees Earning More Than Their Manager](https://datavidhya.com/coding-problems/questionDetails/question/joins-employees-earning-more-than-manager/) · Pattern 10 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=2437s) (Darshil Parmar)

## Question

A compensation review flags employees who earn more than the person they report to. Each row records who the employee reports to and their annual salary. Return the name of every employee whose salary is strictly greater than their direct manager's, paired with the manager's name.

**Output columns:** `employee_name`, `manager_name`, ordered by the employee's id, ascending.

**Rules**

- An employee with no manager (NULL `manager_id`) is never returned.
- The comparison is strict: the salary must be greater, not equal.

## Data

```sql
CREATE TABLE employees (
  employee_id INT,
  manager_id  INT,
  name        VARCHAR,
  salary      INT
);
```

Example input (from the problem page):

| employee_id | manager_id | name | salary |
|---|---|---|---|
| 101 | NULL | CEO | 100000 |
| 102 | 101 | Alice | 80000 |
| 103 | 101 | Bob | 110000 |
| 104 | 102 | Charlie | 85000 |
| 105 | 102 | Diana | 70000 |

Expected output:

| employee_name | manager_name |
|---|---|
| Bob | CEO |
| Charlie | Alice |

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

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/joins-employees-earning-more-than-manager/
- Video, pattern 10 (Self-Joins): https://www.youtube.com/watch?v=cGtPup-EwrM&t=2437s
