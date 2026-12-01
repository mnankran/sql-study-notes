# 003 · Annual Host Growth Rate (YoY)

**Pattern:** MoM & YoY Growth · **Topic:** Window functions · **Platform:** DataVidhya · **Status:** Solved · **Date:** 2026-11-30

**Source:** [DataVidhya: Annual Host Growth Rate (YoY)](https://datavidhya.com/coding-problems/questionDetails/question/window-functions-annual-host-growth-rate/) · Pattern 3 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=567s) (Darshil Parmar)

## Question

Measure the annual growth in new Airbnb hosts. Return the signup year, the number of new hosts, the number from the previous available year and the percentage change between them. The first year has empty comparison values.

**Output columns:** `signup_year`, `new_hosts`, `prev_year_hosts`, `growth_pct`, ordered by year.

**Rules**

- Use only the records in the table.
- Round to the precision shown in the expected output (2 decimals for `growth_pct`).

## Data

```sql
CREATE TABLE hosts (
  host_id     INT,
  host_name   VARCHAR,
  signup_date DATE,
  country     VARCHAR
);
```

Example input (from the problem page):

| country | host_id | host_name | signup_date |
|---|---|---|---|
| USA | 1 | Alice Johnson | 2020-01-15 |
| USA | 2 | Bob Smith | 2020-03-22 |
| Canada | 3 | Carol Davis | 2020-06-10 |
| USA | 4 | David Wilson | 2021-02-14 |
| UK | 5 | Emma Brown | 2021-05-20 |
| USA | 6 | Frank Miller | 2021-08-30 |
| Canada | 7 | Grace Lee | 2021-11-05 |
| USA | 8 | Henry Jones | 2022-01-10 |

Expected output:

| signup_year | new_hosts | prev_year_hosts | growth_pct |
|---|---|---|---|
| 2020 | 3 |  |  |
| 2021 | 4 | 3 | 33.33 |
| 2022 | 1 | 4 | -75.00 |

I solved it in BigQuery, with the example input loaded as `sql_study.ex003_hosts`.

## Approach

1. Count the new hosts per signup year.
2. For each year, bring the count from the previous year onto the same row.
3. Calculate the percentage change between the two counts.

## Query

```sql
WITH new_hosts_per_year AS (
    SELECT
        EXTRACT(YEAR FROM signup_date) AS signup_year,
        COUNT(host_id) AS new_hosts
    FROM sql_study.ex003_hosts
    GROUP BY signup_year
),

host_growth AS (
    SELECT
        signup_year,
        new_hosts,
        LAG(new_hosts, 1) OVER (ORDER BY signup_year) AS prev_year_hosts
    FROM new_hosts_per_year
)

SELECT
    signup_year,
    new_hosts,
    prev_year_hosts,
    ROUND(
        (new_hosts - prev_year_hosts) * 100.0
        / NULLIF(prev_year_hosts, 0),
        2
    ) AS growth_pct
FROM host_growth
ORDER BY signup_year;
```

## How it works

1. **`new_hosts_per_year`** extracts the year from `signup_date` and counts the hosts in each year.
2. **`LAG(new_hosts, 1) OVER (ORDER BY signup_year)`** takes the count from the previous row in year order. The first year has no previous row, so it gets `NULL` (see Notes).
3. **`growth_pct`** is `(current - previous) * 100.0 / previous`, rounded to 2 decimals. The `100.0` keeps the decimals in any database (see Notes). `NULLIF(prev_year_hosts, 0)` turns a zero into `NULL`, so a year with no previous hosts returns `NULL` instead of a division-by-zero error. In the first year `prev_year_hosts` is already `NULL`, so the result is `NULL` too.
4. **The final `ORDER BY`** returns the years in order.

## Result

Output for the example input, matching the expected output:

| signup_year | new_hosts | prev_year_hosts | growth_pct |
|---|---|---|---|
| 2020 | 3 |  |  |
| 2021 | 4 | 3 | 33.33 |
| 2022 | 1 | 4 | -75.0 |

BigQuery shows `-75.0` because the result is a `FLOAT64`, and it does not pad decimals. The value is the same as `-75.00`.

## Notes

### 1. `LAG` takes the previous row, not the previous calendar year

`LAG` looks at the row before, whatever year it has. If a year had no new hosts, it would not appear in `new_hosts_per_year`, and the next year would be compared with the last year that had hosts. That is what this problem asks for ("the previous available year"). If the question asked for the previous calendar year, the missing years would have to appear with 0. See the variant [003.1 · calendar-year variant](003.1-annual-host-growth-rate-calendar-year.md).

### 2. Division between integers depends on the database

`new_hosts` and `prev_year_hosts` are integers. The result of dividing them changes by database:

| Database | `(4 - 3) * 100 / 3` | Why |
|---|---|---|
| BigQuery | 33.33 | `/` always returns `FLOAT64` |
| MySQL | 33.33 | `/` returns a decimal |
| PostgreSQL, SQLite | 33 | integer division drops the decimals |

That is why the query uses `* 100.0` instead of `* 100`: one decimal side makes the whole division decimal, so the answer is 33.33 in every database.

## Cost

The table has 8 rows, so the query reads almost nothing. On-demand pricing still bills a minimum of 10 MB per table referenced in the query.

## Mistakes I made

- **Two `WITH` keywords:** I started the second CTE with another `WITH host_growth AS (`. BigQuery returned `Syntax error: Expected keyword DEPTH but got identifier "host_growth"`, because after a CTE it only expects a comma, the main query, or the recursive-CTE option `WITH DEPTH`. Several CTEs share one `WITH` and are separated by commas. Fixed by adding a comma after the first CTE and removing the second `WITH`.

## What I learned

- `LAG(column, 1) OVER (ORDER BY ...)` puts the previous row's value next to the current one, which is the base of any period-over-period comparison.
- `NULLIF(x, 0)` protects a division from a zero denominator.
- Several CTEs go under a single `WITH`, separated by commas.

## References

- BigQuery `LAG`: https://cloud.google.com/bigquery/docs/reference/standard-sql/navigation_functions#lag
- BigQuery arithmetic operators (division returns `FLOAT64`): https://cloud.google.com/bigquery/docs/reference/standard-sql/operators#arithmetic_operators
- Problem: https://datavidhya.com/coding-problems/questionDetails/question/window-functions-annual-host-growth-rate/
- Video, pattern 3 (MoM & YoY Growth): https://www.youtube.com/watch?v=cGtPup-EwrM&t=567s
