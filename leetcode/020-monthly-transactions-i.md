# 020 · Monthly Transactions I

**Pattern:** Basic Aggregate Functions · **Topic:** Aggregation · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-02

**Source:** [LeetCode 1193: Monthly Transactions I](https://leetcode.com/problems/monthly-transactions-i/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Turn each date into its year and month, as `YYYY-MM`.
2. Group the transactions by month and country.
3. In each group, count all transactions and sum all amounts.
4. Count and sum again, but only the approved transactions.

## Query

```sql
-- -> DATE_FORMAT: year and month of each transaction
-- -> GROUP BY: one row per month and country
-- -> COUNT/SUM: all transactions; COUNT(CASE)/SUM(IF): only the approved ones
SELECT
    DATE_FORMAT(trans_date, '%Y-%m') AS month,
    country,
    COUNT(*) AS trans_count,
    COUNT(CASE WHEN state = 'approved' THEN 1 END) AS approved_count,
    SUM(amount) AS trans_total_amount,
    SUM(IF(state = 'approved', amount, 0)) AS approved_total_amount
FROM Transactions
GROUP BY month, country;
```

## How it works

1. **`DATE_FORMAT(trans_date, '%Y-%m')`** turns 2018-12-18 into `2018-12`: `%Y` is the 4-digit year and `%m` the 2-digit month. In other databases: `FORMAT_DATE('%Y-%m', ...)` in BigQuery, `TO_CHAR(..., 'YYYY-MM')` in PostgreSQL.
2. **`GROUP BY month, country`** makes one row per month and country. It uses the alias `month`, which MySQL accepts in `GROUP BY` (see Note 1 of problem 018 for where an alias works).
3. **`COUNT(*)`** and **`SUM(amount)`** count and sum every transaction of the group: in 2018-12 for US, 2 transactions and 1000 + 2000 = 3000.
4. **`COUNT(CASE WHEN state = 'approved' THEN 1 END)`** counts only the approved ones: the `CASE` gives `NULL` for the others, and `COUNT` skips `NULL`s.
5. **`SUM(IF(state = 'approved', amount, 0))`** sums only the approved amounts: the `IF` gives the amount when the state is approved and 0 otherwise. In 2018-12 for US, that is 1000 + 0 = 1000.

## Result

Output for the example input, matching the expected output:

| month | country | trans_count | approved_count | trans_total_amount | approved_total_amount |
|---|---|---|---|---|---|
| 2018-12 | US | 2 | 1 | 3000 | 1000 |
| 2019-01 | US | 1 | 1 | 2000 | 2000 |
| 2019-01 | DE | 1 | 1 | 2000 | 2000 |

## Notes

### 1. A group with no approved transactions shows 0, not `NULL`

The example has no such group, so I added one to test: a transaction from FR in 2019-01, declined. The query returns `2019-01 | FR | 1 | 0 | 500 | 0`, as the rules ask.

- `COUNT` never returns `NULL`: with nothing to count, it returns 0.
- `SUM` returns `NULL` when every value it gets is `NULL`. The `0` in the `IF` avoids that: the declined row adds 0, so the sum is 0. Without it (`CASE WHEN state = 'approved' THEN amount END`), the FR row would show `NULL` for `approved_total_amount`.

## Mistakes I made

_None._

## What I learned

- `DATE_FORMAT(date, '%Y-%m')` gives the year and month of a date in MySQL.
- A conditional sum puts the value to sum inside the `CASE` or `IF`, with 0 for the other rows: `SUM(IF(condition, value, 0))`.
- In a conditional count the `ELSE 0` is wrong, but in a conditional sum it is what keeps the result at 0 instead of `NULL`.

## References

- Problem: https://leetcode.com/problems/monthly-transactions-i/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
