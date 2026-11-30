# 003 · Annual Host Growth Rate (YoY)

**Pattern:** MoM & YoY Growth · **Topic:** to fill after solving · **Status:** Not solved · **Date:** —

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

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/window-functions-annual-host-growth-rate/
- Video, pattern 3 (MoM & YoY Growth): https://www.youtube.com/watch?v=cGtPup-EwrM&t=567s
