# 040 · Restaurant Growth

**Pattern:** Subqueries · **Topic:** Window functions · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-17

**Source:** [LeetCode 1321: Restaurant Growth](https://leetcode.com/problems/restaurant-growth/), section "Subqueries" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

A restaurant records what each customer paid on each visit date, and there is at least one customer every day. For each day, return the total paid over a seven-day window (the day itself plus the six days before) and the average daily amount in that window.

**Output columns:** `visited_on`, `amount`, `average_amount`, ordered by `visited_on` ascending.

**Rules**

- The window is the current day plus the 6 days before it.
- Only days with a complete 7-day window appear.
- Several customers can visit on the same day.
- Round `average_amount` to 2 decimal places.

## Data

```sql
CREATE TABLE Customer (
  customer_id INT,
  name        VARCHAR,
  visited_on  DATE,
  amount      INT,
  PRIMARY KEY (customer_id, visited_on)
);
```

Example input (from the problem page):

**Customer**

| customer_id | name | visited_on | amount |
|---|---|---|---|
| 1 | Jhon | 2019-01-01 | 100 |
| 2 | Daniel | 2019-01-02 | 110 |
| 3 | Jade | 2019-01-03 | 120 |
| 4 | Khaled | 2019-01-04 | 130 |
| 5 | Winston | 2019-01-05 | 110 |
| 6 | Elvis | 2019-01-06 | 140 |
| 7 | Anna | 2019-01-07 | 150 |
| 8 | Maria | 2019-01-08 | 80 |
| 9 | Jaze | 2019-01-09 | 110 |
| 1 | Jhon | 2019-01-10 | 130 |
| 3 | Jade | 2019-01-10 | 150 |

Expected output:

| visited_on | amount | average_amount |
|---|---|---|
| 2019-01-07 | 860 | 122.86 |
| 2019-01-08 | 840 | 120 |
| 2019-01-09 | 840 | 120 |
| 2019-01-10 | 1000 | 142.86 |

## Approach

1. Add up the amounts of each day, so that each day becomes a single row.
2. For each day, sum and average the period from 6 days before up to that day.
3. Number the days and keep them from the 7th on, the first one with a complete window.

Both solutions follow these steps. They differ only in how step 2 defines the window: Solution 1 counts 7 rows with `ROWS`, Solution 2 measures 7 days with `RANGE`.

## Query

### Solution 1: `ROWS`

```sql
-- -> One row per day: total paid by all the customers of that day
WITH cte_group_amount AS (
    SELECT
        visited_on,
        SUM(amount) AS amount
    FROM Customer
    GROUP BY visited_on
),

-- -> 7-day window: the current day plus the 6 rows before it; dr numbers the days
cte_moving_avg_sum AS (
    SELECT
        *,
        SUM(amount) OVER (ORDER BY visited_on ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS sum_amount,
        ROUND(AVG(amount) OVER (ORDER BY visited_on ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 2) AS average_amount,
        DENSE_RANK() OVER (ORDER BY visited_on) AS dr
    FROM cte_group_amount
)

-- -> From the 7th day on, the window is complete
SELECT
    visited_on,
    sum_amount AS amount,
    average_amount
FROM cte_moving_avg_sum
WHERE
    dr >= 7
ORDER BY visited_on;
```

### Solution 2: `RANGE`

```sql
-- -> One row per day: total paid by all the customers of that day
WITH cte_group_amount AS (
    SELECT
        visited_on,
        SUM(amount) AS amount
    FROM Customer
    GROUP BY visited_on
),

-- -> 7-day window: from 6 days before up to the current day; dr numbers the days
cte_moving_avg_sum AS (
    SELECT
        *,
        SUM(amount) OVER (ORDER BY visited_on RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW) AS sum_amount,
        ROUND(AVG(amount) OVER (ORDER BY visited_on RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW), 2) AS average_amount,
        DENSE_RANK() OVER (ORDER BY visited_on) AS dr
    FROM cte_group_amount
)

-- -> From the 7th day on, the window is complete
SELECT
    visited_on,
    sum_amount AS amount,
    average_amount
FROM cte_moving_avg_sum
WHERE
    dr >= 7
ORDER BY visited_on;
```

## How it works

1. **`cte_group_amount`** leaves one row per day. January 10 had two customers, 130 and 150, and becomes a single row with 280.
2. **The window frame**, the third part of the `OVER`, limits which rows enter the calculation. Without it, the `SUM` would add everything from the first day.
   - Solution 1: **`ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`** takes the current row and the 6 before it. With one row per day, 7 rows are 7 days.
   - Solution 2: **`RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW`** takes the dates from 6 days before up to the current one.
3. **`DENSE_RANK() OVER (ORDER BY visited_on)`** numbers the days. There are no repeated dates after the `GROUP BY`, so `ROW_NUMBER` would give the same numbers.

   | visited_on | amount | sum_amount | average_amount | dr |
   |---|---|---|---|---|
   | 2019-01-01 | 100 | 100 | 100.00 | 1 |
   | ... | ... | ... | ... | ... |
   | 2019-01-06 | 140 | 710 | 118.33 | 6 |
   | 2019-01-07 | 150 | 860 | 122.86 | 7 |
   | 2019-01-08 | 80 | 840 | 120.00 | 8 |
   | 2019-01-09 | 110 | 840 | 120.00 | 9 |
   | 2019-01-10 | 280 | 1000 | 142.86 | 10 |

4. **`WHERE dr >= 7`** removes the first 6 days, whose windows are incomplete. It has to come after the window is calculated: filtering earlier would remove the rows that January 7 needs.

## Result

Both solutions return the same output for the example input, matching the expected output:

| visited_on | amount | average_amount |
|---|---|---|
| 2019-01-07 | 860 | 122.86 |
| 2019-01-08 | 840 | 120.00 |
| 2019-01-09 | 840 | 120.00 |
| 2019-01-10 | 1000 | 142.86 |

## Notes

### 1. `ROWS` counts rows, `RANGE` measures days

- `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` takes 7 rows, whatever their dates.
- `RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW` takes the rows dated within the last 7 days, however many there are.

Here both give the same result, because after the `GROUP BY` there is one row per day and the question guarantees at least one customer every day. `RANGE` says exactly what the question asks, a period in days, and would still take the right dates if a day were missing.

### 2. Both solutions need the `GROUP BY` first

January 10 has two rows in the `Customer` table, so without the `GROUP BY` the day would appear twice, and the numbers would be wrong:

- With `ROWS`, the 7 rows would cover fewer than 7 days: the two rows would show 850 and 870 instead of 1000.
- With `RANGE`, the sum would be right, but the window would have 8 rows: `AVG` would divide by 8 and return 125.00 instead of 142.86.

## Mistakes I made

_None._

## What I learned

- A moving sum or average is a window function with a frame, the third part of the `OVER`.
- `6 PRECEDING` plus the current row makes 7: the current row also counts.
- `ROWS` counts rows and `RANGE` measures a period. They match only when there is one row per day and no day is missing.
- `AVG` divides by the number of rows. For an average per day, leave one row per day first.

## References

- Problem: https://leetcode.com/problems/restaurant-growth/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
