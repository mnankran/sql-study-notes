# 045 · Patients With a Condition

**Pattern:** Advanced String Functions / Regex / Clause · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1527: Patients With a Condition](https://leetcode.com/problems/patients-with-a-condition/), section "Advanced String Functions / Regex / Clause" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

Each patient has a `conditions` field with zero or more condition codes separated by spaces. Type I Diabetes codes always start with the prefix DIAB1. Return the patients who have Type I Diabetes.

**Output columns:** `patient_id`, `patient_name`, `conditions`, in any order.

**Rules**

- A code counts only if the code itself starts with DIAB1; it can be anywhere in the list.
- `conditions` can be empty.

## Data

```sql
CREATE TABLE Patients (
  patient_id   INT PRIMARY KEY,
  patient_name VARCHAR,
  conditions   VARCHAR
);
```

Example input (from the problem page):

**Patients**

| patient_id | patient_name | conditions |
|---|---|---|
| 1 | Daniel | YFEV COUGH |
| 2 | Alice | |
| 3 | Bob | DIAB100 MYOP |
| 4 | George | ACNE DIAB100 |
| 5 | Alain | DIAB201 |

Expected output:

| patient_id | patient_name | conditions |
|---|---|---|
| 3 | Bob | DIAB100 MYOP |
| 4 | George | ACNE DIAB100 |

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

- Problem: https://leetcode.com/problems/patients-with-a-condition/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
