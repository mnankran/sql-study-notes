# 008 · Customer Who Visited but Did Not Make Any Transactions

**Pattern:** Basic Joins · **Topic:** Joins · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 1581: Customer Who Visited but Did Not Make Any Transactions](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Keep every visit, with or without a transaction.
2. Keep only the visits that have no transaction.
3. Count those visits per customer.

## Query

```sql
-- -> LEFT JOIN: keep every visit, with or without a transaction
-- -> WHERE: keep only the visits with no transaction
-- -> GROUP BY: count those visits per customer
SELECT
    v.customer_id,
    COUNT(v.visit_id) AS count_no_trans
FROM Visits AS v
LEFT JOIN Transactions AS t
    USING (visit_id)
WHERE t.transaction_id IS NULL
GROUP BY v.customer_id;
```

## How it works

1. **`LEFT JOIN Transactions USING (visit_id)`** keeps every visit. A visit with no transaction gets NULL in the columns of `Transactions`.
2. **`WHERE t.transaction_id IS NULL`** keeps only those visits with no transaction (see Notes).
3. **`GROUP BY v.customer_id`** makes one row per customer, and **`COUNT(v.visit_id)`** counts their visits with no transaction.

## Result

Output for the example input, matching the expected output:

| customer_id | count_no_trans |
|---|---|
| 54 | 2 |
| 30 | 1 |
| 96 | 1 |

## Notes

### 1. `LEFT JOIN` + `IS NULL` finds the rows with no match

This pattern is called an anti-join: it returns the rows of the left table that have no match in the right table. The filter has to use a column that is never NULL in the right table, such as its primary key (`transaction_id`). Then a NULL can only mean "no match".

The same visits can be found with `NOT IN` or `NOT EXISTS`:

```sql
SELECT customer_id, COUNT(visit_id) AS count_no_trans
FROM Visits
WHERE visit_id NOT IN (SELECT visit_id FROM Transactions)
GROUP BY customer_id;
```

`NOT IN` returns nothing if the subquery has a NULL, so `NOT EXISTS` or the `LEFT JOIN` is safer when the column can be NULL.

### 2. `DISTINCT` is not needed with `GROUP BY`

My first version had `SELECT DISTINCT v.customer_id, ...`. `GROUP BY v.customer_id` already returns one row per customer, so `DISTINCT` changes nothing: both versions return the same result. I removed it to keep the query clean.

## Mistakes I made

_None._

## What I learned

- To find rows with no match in another table, use `LEFT JOIN` and filter the right table's key with `IS NULL`.

## References

- Problem: https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
