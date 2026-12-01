# 020 · Monthly Transactions I

**Pattern:** Basic Aggregate Functions · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1193: Monthly Transactions I](https://leetcode.com/problems/monthly-transactions-i/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A table records incoming transactions with country, state ('approved' or 'declined'), amount and date. For each month and country, return the number of transactions and their total amount, plus the number of approved transactions and their total amount.

**Output columns:** `month` (formatted `YYYY-MM`), `country`, `trans_count`, `approved_count`, `trans_total_amount`, `approved_total_amount`, in any order.

**Rules**

- `month` is the year and month of `trans_date`, as `YYYY-MM`.
- A month and country with no approved transactions still appears, with 0 approved.

## Data

```sql
CREATE TABLE Transactions (
  id         INT PRIMARY KEY,
  country    VARCHAR,
  state      ENUM('approved', 'declined'),
  amount     INT,
  trans_date DATE
);
```

Example input (from the problem page):

**Transactions**

| id | country | state | amount | trans_date |
|---|---|---|---|---|
| 121 | US | approved | 1000 | 2018-12-18 |
| 122 | US | declined | 2000 | 2018-12-19 |
| 123 | US | approved | 2000 | 2019-01-01 |
| 124 | DE | approved | 2000 | 2019-01-07 |

Expected output:

| month | country | trans_count | approved_count | trans_total_amount | approved_total_amount |
|---|---|---|---|---|---|
| 2018-12 | US | 2 | 1 | 3000 | 1000 |
| 2019-01 | US | 1 | 1 | 2000 | 2000 |
| 2019-01 | DE | 1 | 1 | 2000 | 2000 |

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

- Problem: https://leetcode.com/problems/monthly-transactions-i/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
