# 046 · Delete Duplicate Emails

**Pattern:** Advanced String Functions / Regex / Clause · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 196: Delete Duplicate Emails](https://leetcode.com/problems/delete-duplicate-emails/), section "Advanced String Functions / Regex / Clause" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A table of people has some repeated emails. Delete the duplicate rows so that each email stays only once, keeping the row with the smallest id.

**Output columns:** the `Person` table after the change, in any order.

**Rules**

- Write a `DELETE` statement, not a `SELECT`. LeetCode shows the table after your statement runs.
- Emails have no uppercase letters.

## Data

```sql
CREATE TABLE Person (
  id    INT PRIMARY KEY,
  email VARCHAR
);
```

Example input (from the problem page):

**Person**

| id | email |
|---|---|
| 1 | john@example.com |
| 2 | bob@example.com |
| 3 | john@example.com |

Expected output:

| id | email |
|---|---|
| 1 | john@example.com |
| 2 | bob@example.com |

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

- Problem: https://leetcode.com/problems/delete-duplicate-emails/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
