# 009 · Rising Temperature

**Pattern:** Basic Joins · **Topic:** Joins · **Platform:** LeetCode · **Status:** Solved, to review · **Date:** 2026-11-30

**Source:** [LeetCode 197: Rising Temperature](https://leetcode.com/problems/rising-temperature/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

A table stores one temperature reading per day. Return the `id` of every date whose temperature is higher than the temperature of the previous day (yesterday).

**Output columns:** `id`, in any order.

**Rules**

- Compare each date with the calendar day right before it. If yesterday has no reading, the date is not returned.
- Each date appears only once in the table.

## Data

```sql
CREATE TABLE Weather (
  id          INT PRIMARY KEY,
  recordDate  DATE,
  temperature INT
);
```

Example input (from the problem page):

| id | recordDate | temperature |
|---|---|---|
| 1 | 2015-01-01 | 10 |
| 2 | 2015-01-02 | 25 |
| 3 | 2015-01-03 | 20 |
| 4 | 2015-01-04 | 30 |

Expected output:

| id |
|---|
| 2 |
| 4 |

## Approach

1. Put each day next to the day before it, by joining the table with itself.
2. Keep the pairs where the first date is exactly one day after the second.
3. Keep the pairs where today is warmer than yesterday, and return today's `id`.

## Query

```sql
SELECT w1.id
FROM Weather AS w1
JOIN Weather AS w2
    ON DATEDIFF(w1.recordDate, w2.recordDate) = 1
WHERE w1.temperature > w2.temperature;
```

## How it works

1. **`Weather AS w1` and `Weather AS w2`** are two copies of the same table, a self-join. `w1` is "today" and `w2` is "yesterday".
2. **`ON DATEDIFF(w1.recordDate, w2.recordDate) = 1`** pairs each date with the date one day before it. In MySQL, `DATEDIFF(a, b)` returns `a - b` in days (see Notes).
3. **`WHERE w1.temperature > w2.temperature`** keeps the pairs where today is warmer.
4. **`SELECT w1.id`** returns today's id.

## Result

Output for the example input, matching the expected output:

| id |
|---|
| 2 |
| 4 |

Only three pairs are one day apart: (2, 1), (3, 2) and (4, 3). Day 3 (20) is colder than day 2 (25), so it is not returned.

## Notes

### 1. Self-join compares with the previous day; `LAG` compares with the previous row

`LAG(temperature) OVER (ORDER BY recordDate)` returns the temperature of the row before, whatever date it has. If a day is missing, `LAG` compares with the last day that exists:

| id | recordDate | temperature | `LAG` (previous row) | `LAG` only | Correct |
|---|---|---|---|---|---|
| 1 | 2015-01-01 | 10 | — | not returned | not returned |
| 2 | 2015-01-03 | 20 | 10 (Jan 1) | **returned** | **not returned** |

The self-join with `DATEDIFF = 1` finds no pair for Jan 3, because Jan 2 does not exist. Same idea as the difference between DataVidhya [003](../datavidhya/003-annual-host-growth-rate.md) (previous available year) and [003.1](../datavidhya/003.1-annual-host-growth-rate-calendar-year.md) (previous calendar year).

My first attempt used `LAG` and fell into this. See Mistakes I made for what was wrong and how to fix that version.

### 2. `DATEDIFF` changes by database

| Database | "`w1` is one day after `w2`" |
|---|---|
| MySQL | `DATEDIFF(w1.recordDate, w2.recordDate) = 1` |
| BigQuery | `DATE_DIFF(w1.recordDate, w2.recordDate, DAY) = 1` |
| PostgreSQL | `w1.recordDate - w2.recordDate = 1` |
| SQL Server | `DATEDIFF(day, w2.recordDate, w1.recordDate) = 1` (the start date comes first) |

## Mistakes I made

### My first attempt

```sql
WITH temperature_higher AS (
SELECT *,
    LAG(temperature, 1) OVER(ORDER BY recordDate) AS temp_prev_day,
    CASE
        WHEN temperature > LAG(temperature, 1) OVER(ORDER BY recordDate) THEN 1
        ELSE 0
    END AS today_hotter
FROM Weather
)
SELECT
    id
FROM temperature_higher
WHERE today_hotter = 1
```

It returns the right answer for the example input, because the example has every day in a row.

### What was wrong

1. **It compared with the previous row, not the previous day.** The problem asks for yesterday. When a day is missing, the query compares with the wrong date and can return a day it should not (see Notes for an example). This is the mistake that makes the answer wrong.
2. **It calculated `LAG` twice.** `temp_prev_day` already had yesterday's temperature, but the `CASE` called `LAG` again instead of using it. An alias cannot be used in the same `SELECT` where it is created, but it can be used in the outer query, after the CTE.
3. **The 1/0 flag was not needed.** The outer query could filter directly with `WHERE temperature > temp_prev_day`. The first day, where `temp_prev_day` is `NULL`, drops out on its own, because a comparison with `NULL` is never true.

### How to fix my version

Keep `LAG`, but also bring the previous row's date and check that it is exactly one day before:

```sql
WITH weather_with_prev AS (
    SELECT
        id,
        recordDate,
        temperature,
        LAG(temperature) OVER (ORDER BY recordDate) AS prev_temp,
        LAG(recordDate)  OVER (ORDER BY recordDate) AS prev_date
    FROM Weather
)

SELECT id
FROM weather_with_prev
WHERE temperature > prev_temp
  AND DATEDIFF(recordDate, prev_date) = 1;
```

What changed:

- **`LAG(recordDate)`** brings the previous row's date, and **`DATEDIFF(recordDate, prev_date) = 1`** keeps only the rows whose previous row is really yesterday. This fixes mistake 1.
- **Each `LAG` is calculated once** in the CTE, and the outer query uses the aliases. This fixes mistake 2.
- **The filter goes straight in the `WHERE`**, with no flag. This fixes mistake 3.
- **`LAG(temperature)`** without `, 1` is the same as `LAG(temperature, 1)`: the default is one row back.

### Why I kept the self-join

Both versions now return the same result. The self-join is shorter and compares with the calendar day without an extra check. The fixed `LAG` version reads the table only once, which is usually faster on large tables. In an interview, either works if I show that days can be missing.

## What I learned

- A self-join puts a row next to another row of the same table, such as today next to yesterday.
- Before using `LAG` for "the previous day", check whether days can be missing.

## References

- Problem: https://leetcode.com/problems/rising-temperature/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
- MySQL `DATEDIFF`: https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html#function_datediff
