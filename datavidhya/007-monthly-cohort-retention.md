# 007 · Monthly Cohort Retention Analysis

**Pattern:** Retention Cohorts · **Topic:** to fill after solving · **Platform:** DataVidhya · **Status:** Not solved · **Date:** —

**Source:** [DataVidhya: Monthly Cohort Retention Analysis](https://datavidhya.com/coding-problems/questionDetails/question/monthly-cohort-retention/) · Pattern 7 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=1686s) (Darshil Parmar)

## Question

A product team wants to measure how well it keeps customers over time. Put every user in a cohort based on the calendar month of their first transaction. Then, for each later month, count how many users from that cohort transacted again. Return one row per cohort and month offset:

- `cohort_month`: the cohort's first-purchase month, formatted `YYYY-MM`;
- `month_number`: the whole number of months between the activity month and the cohort month (0 for the cohort's own month);
- `active_users`: distinct users from the cohort who transacted in that month;
- `retention_rate`: `active_users` as a percentage of the cohort's original size, rounded to 2 decimals.

**Output columns:** `cohort_month`, `month_number`, `active_users`, `retention_rate`, ordered by the first column, ascending.

**Rules**

- A user's cohort is the month of their earliest transaction; month 0 always shows 100% retention.
- Each user counts at most once per month, however many transactions they make.

## Data

```sql
CREATE TABLE transactions (
  user_id          INT,
  transaction_date DATE,
  amount           DECIMAL
);
```

Example input (from the problem page):

| user_id | transaction_date | amount |
|---|---|---|
| 20240100 | 2024-01-08 | 88.28 |
| 20240100 | 2024-02-08 | 21.66 |
| 20240100 | 2024-03-12 | 95.95 |
| 20240101 | 2024-01-21 | 56.86 |
| 20240101 | 2024-01-31 | 70.68 |
| 20240101 | 2024-03-25 | 73.34 |
| 20240102 | 2024-01-07 | 62.99 |
| 20240200 | 2024-02-25 | 49.5 |
| 20240200 | 2024-03-09 | 27.74 |
| 20240201 | 2024-02-27 | 31.53 |

Expected output:

| cohort_month | month_number | active_users | retention_rate |
|---|---|---|---|
| 2024-01 | 0 | 3 | 100.00 |
| 2024-01 | 1 | 1 | 33.33 |
| 2024-01 | 2 | 2 | 66.67 |
| 2024-02 | 0 | 2 | 100.00 |
| 2024-02 | 1 | 1 | 50.00 |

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

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/monthly-cohort-retention/
- Video, pattern 7 (Retention Cohorts): https://www.youtube.com/watch?v=cGtPup-EwrM&t=1686s
