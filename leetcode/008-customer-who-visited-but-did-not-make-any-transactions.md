# 008 · Customer Who Visited but Did Not Make Any Transactions

**Pattern:** Basic Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1581: Customer Who Visited but Did Not Make Any Transactions](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A mall records every customer visit, and a second table records the transactions made during some of those visits. Return each customer who had visits with no transaction, and how many such visits they had.

**Output columns:** `customer_id`, `count_no_trans`, in any order.

**Rules**

- A visit counts only if it has no transaction at all.
- One visit can have several transactions.

## Data

```sql
CREATE TABLE Visits (
  visit_id    INT PRIMARY KEY,
  customer_id INT
);

CREATE TABLE Transactions (
  transaction_id INT PRIMARY KEY,
  visit_id       INT,
  amount         INT
);
```

Example input (from the problem page):

**Visits**

| visit_id | customer_id |
|---|---|
| 1 | 23 |
| 2 | 9 |
| 4 | 30 |
| 5 | 54 |
| 6 | 96 |
| 7 | 54 |
| 8 | 54 |

**Transactions**

| transaction_id | visit_id | amount |
|---|---|---|
| 2 | 5 | 310 |
| 3 | 5 | 300 |
| 9 | 5 | 200 |
| 12 | 1 | 910 |
| 13 | 2 | 970 |

Expected output:

| customer_id | count_no_trans |
|---|---|
| 54 | 2 |
| 30 | 1 |
| 96 | 1 |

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

- Problem: https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
