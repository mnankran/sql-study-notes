# 004 · Consecutive Login Days (3+ Streaks)

**Pattern:** Gaps and Islands · **Topic:** Window functions · **Platform:** DataVidhya · **Status:** Solved, to review · **Date:** 2026-11-30

**Source:** [DataVidhya: Consecutive Login Days (3+ Streaks)](https://datavidhya.com/coding-problems/questionDetails/question/window-functions-consecutive-login-streaks/) · Pattern 4 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=828s) (Darshil Parmar)

## Question

Find every user login streak that lasts at least three distinct consecutive calendar days. Several logins on the same date count as one day.

**Output columns:** `user_id`, `streak_start`, `streak_end`, `streak_days`, ordered by user and streak start.

**Rules**

- Only streaks of 3 days or more are returned.
- Repeated logins on the same date count once.

## Data

```sql
CREATE TABLE logins (
  login_id   INT,
  user_id    INT,
  login_date DATE
);
```

Example input (from the problem page):

| user_id | login_id | login_date |
|---|---|---|
| 1 | 1 | 2024-01-01 |
| 1 | 2 | 2024-01-02 |
| 1 | 3 | 2024-01-03 |
| 2 | 4 | 2024-01-01 |
| 2 | 5 | 2024-01-02 |
| 3 | 6 | 2024-01-05 |
| 3 | 7 | 2024-01-06 |
| 3 | 8 | 2024-01-07 |

Expected output:

| user_id | streak_start | streak_end | streak_days |
|---|---|---|---|
| 1 | 2024-01-01 | 2024-01-03 | 3 |
| 3 | 2024-01-05 | 2024-01-07 | 3 |

I solved it in BigQuery, with the example input loaded as `sql_study.ex004_logins`.

## Approach

1. Keep one row per user per day, so repeated logins on the same date count once.
2. Give each streak its own group id: number each user's days in date order and subtract that number from the date.
3. Group by user and group id to get the start, the end and the length of each streak, and keep only the streaks of 3 days or more.

## Query

```sql
-- -> CTE 1: keep one row per user per day, so several logins on the same date count once
WITH login_days AS (
    SELECT DISTINCT
        user_id,
        login_date
    FROM sql_study.ex004_logins
),

-- -> CTE 2: number each user's login days in date order and subtract that number from the date.
--    Consecutive days get the same result (grp), so each streak gets its own group id.
grouped AS (
    SELECT
        user_id,
        login_date,
        login_date - ROW_NUMBER() OVER (
            PARTITION BY user_id
            ORDER BY login_date
        ) AS grp
    FROM login_days
)

SELECT
    user_id,
    MIN(login_date) AS streak_start,
    MAX(login_date) AS streak_end,
    COUNT(*) AS streak_days
FROM grouped
GROUP BY user_id, grp
HAVING COUNT(*) >= 3
ORDER BY user_id, streak_start;
```

## How it works

1. **`login_days`** removes repeated logins on the same date. `DISTINCT` applies to the combination of `user_id` and `login_date` (see Notes).
2. **`grouped`** numbers each user's days with `ROW_NUMBER()` and subtracts the number from the date. Consecutive days get the same `grp` (see Notes).
3. **`GROUP BY user_id, grp`** turns each streak into one row: `MIN` is the first day, `MAX` the last day and `COUNT(*)` the number of days.
4. **`HAVING COUNT(*) >= 3`** keeps only the streaks of 3 days or more. It is `HAVING`, not `WHERE`, because it filters on an aggregate.
5. **The final `ORDER BY`** returns the rows by user and streak start.

## Result

Output for the example input, matching the expected output:

| user_id | streak_start | streak_end | streak_days |
|---|---|---|---|
| 1 | 2024-01-01 | 2024-01-03 | 3 |
| 3 | 2024-01-05 | 2024-01-07 | 3 |

## Notes

### 1. Date minus row number: the gaps-and-islands trick

Inside a streak, the date and the row number both go up by 1 each day, so their difference stays the same. When a day is missing, the date jumps by 2 or more while the row number still goes up by 1, so the difference changes and a new group starts.

| user_id | login_date | row number | grp |
|---|---|---|---|
| 1 | 2024-01-01 | 1 | 2023-12-31 |
| 1 | 2024-01-02 | 2 | 2023-12-31 |
| 1 | 2024-01-03 | 3 | 2023-12-31 |
| 3 | 2024-01-05 | 1 | 2024-01-04 |
| 3 | 2024-01-06 | 2 | 2024-01-04 |
| 3 | 2024-01-07 | 3 | 2024-01-04 |

The `grp` date itself means nothing. It only works as a label that is the same for every day of one streak.

### 2. Remove repeated dates before numbering

`ROW_NUMBER()` gives a different number to every row, even when two rows have the same date. With two logins on the same day, the number goes up while the date does not, and a real streak breaks in two. For example, a user who logs in on Jan 1, twice on Jan 2, and on Jan 3:

| login_date | Without `DISTINCT`: row number → grp | With `DISTINCT`: row number → grp |
|---|---|---|
| 2024-01-01 | 1 → 2023-12-31 | 1 → 2023-12-31 |
| 2024-01-02 | 2 → 2023-12-31 | 2 → 2023-12-31 |
| 2024-01-02 | 3 → 2023-12-30 | (removed) |
| 2024-01-03 | 4 → 2023-12-30 | 3 → 2023-12-31 |

Without `DISTINCT`, the 3-day streak becomes two groups of 2 and is not returned. The example input has no repeated dates, so a query without `DISTINCT` would still pass it. Another way to handle repeats is `DENSE_RANK()` on the raw table, which gives the same number to rows with the same date.

### 3. Date minus integer depends on the database

| Database | `login_date - 3` | Safe form |
|---|---|---|
| BigQuery | A date, 3 days earlier | `DATE_SUB(login_date, INTERVAL 3 DAY)` |
| PostgreSQL | A date, 3 days earlier | `login_date - 3` |
| MySQL | No error, but a wrong number: the date becomes 20240103 - 3 | `DATE_SUB(login_date, INTERVAL 3 DAY)` |

## Cost

The table has 8 rows, so the query reads almost nothing. On-demand pricing still bills a minimum of 10 MB per table referenced.

## Mistakes I made

- **`WITH login_days (` without `AS`:** BigQuery read the parenthesis as the start of a column list and returned `Expected ")" but got keyword SELECT`. Fixed with `WITH login_days AS (`.
- **`DISTINCT` on the wrong columns:** my first CTE was `SELECT DISTINCT user_id, login_id`. `DISTINCT` applies to the whole row, and every `login_id` is unique, so it removed nothing. It also left out `login_date`, which the next step needed. Fixed with `SELECT DISTINCT user_id, login_date`.
- **`::INT` cast:** `::` is PostgreSQL syntax, and BigQuery returned `CAST operators are not supported`. `ROW_NUMBER()` already returns an integer, so I removed it. In BigQuery a cast is `CAST(x AS INT64)`.
- **No comma between the CTEs:** BigQuery returned `Unexpected identifier "grouped"`. Same mistake as in 003: several CTEs share one `WITH` and are separated by commas.
- **`=>` instead of `>=`:** "greater than or equal" is `>=`. In BigQuery, `=>` passes named arguments to functions.

## What I learned

- Gaps and islands: date minus `ROW_NUMBER()` gives the same value for consecutive days, then `GROUP BY` that value to get each streak.
- When repeated events count once, remove the repeats before numbering the rows.
- Comments should say what the code is for, not repeat what it does.

## References

- BigQuery numbering functions (`ROW_NUMBER`, `DENSE_RANK`): https://cloud.google.com/bigquery/docs/reference/standard-sql/numbering_functions
- BigQuery `DATE_SUB`: https://cloud.google.com/bigquery/docs/reference/standard-sql/date_functions#date_sub
- Problem: https://datavidhya.com/coding-problems/questionDetails/question/window-functions-consecutive-login-streaks/
- Video, pattern 4 (Gaps and Islands): https://www.youtube.com/watch?v=cGtPup-EwrM&t=828s
