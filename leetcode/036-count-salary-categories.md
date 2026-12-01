# 036 · Count Salary Categories

**Pattern:** Advanced Select and Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1907: Count Salary Categories](https://leetcode.com/problems/count-salary-categories/), section "Advanced Select and Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A table has the monthly income of each bank account. Accounts fall into three categories: "Low Salary" (below 20000), "Average Salary" (20000 to 50000, inclusive) and "High Salary" (above 50000). Return how many accounts are in each category.

**Output columns:** `category`, `accounts_count`, in any order.

**Rules**

- All three categories must appear, with 0 when a category has no accounts.
- Low is strictly below 20000, High is strictly above 50000, and both limits belong to Average.

## Data

```sql
CREATE TABLE Accounts (
  account_id INT PRIMARY KEY,
  income     INT
);
```

Example input (from the problem page):

**Accounts**

| account_id | income |
|---|---|
| 3 | 108939 |
| 2 | 12747 |
| 8 | 87709 |
| 6 | 91796 |

Expected output:

| category | accounts_count |
|---|---|
| Low Salary | 1 |
| Average Salary | 0 |
| High Salary | 3 |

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

- Problem: https://leetcode.com/problems/count-salary-categories/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
