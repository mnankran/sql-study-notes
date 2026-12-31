# 001 · Top 3 campaigns to renew

**Topic:** Window functions · **Platform:** Challenge · **Status:** Solved · **Date:** 2026-12-30

**Source:** business case on a small table with made-up data, to solve in BigQuery.

## Question

A product launch is over. The rule for the next one is: **the top 3 campaigns by revenue get their budget renewed**, each with the same amount it spent this time.

Which campaigns are renewed, and how much budget does that take?

**Part 1.** Rank the campaigns by revenue, from highest to lowest, with `ROW_NUMBER`, `RANK` and `DENSE_RANK` side by side in the same query.

**Output columns:** `campaign`, `spend`, `revenue`, `row_number`, `rank`, `dense_rank`.

**Part 2.** Keep the top 3 according to each function. For each one, return how many campaigns are renewed and the total budget.

**Output columns:** `ranking_function`, `campaigns_renewed`, `budget_to_renew`.

**Part 3.** Choose the version I would deliver to the business, and change the query if the rule needs to be more precise.

**To decide along the way**

- What does "top 3" mean when two campaigns have the same revenue?
- Is the limit the number of campaigns, the budget or the revenue level?
- If only one of two tied campaigns can be renewed, what decides between them?
- Would the query return the same campaigns every time it runs?

## Data

One row per campaign, with what it spent and the revenue it brought in. The data is made up for this challenge.

```sql
CREATE OR REPLACE TABLE sql_study.chl001_post_campaign_results AS
SELECT *
FROM UNNEST([
  STRUCT('search_brand' AS campaign, 1500 AS spend, 5000 AS revenue),
  ('meta_lookalike',   2500, 5000),
  ('youtube_video',    3200, 4000),
  ('meta_retargeting', 1600, 4000),
  ('tiktok_video',     1800, 1500),
  ('display_banner',   1200,  800)
]);
```

## Approach

1. **Part 1:** number the campaigns by revenue with the three functions side by side, to see where they differ.
2. **Part 2:** put the Part 1 query in a CTE, so the positions are calculated once. Then write one summary per function, each with its own `<= 3` filter, and stack them with `UNION ALL`. The budget is the sum of `spend`, because each campaign is renewed with the amount it spent.
3. **Part 3:** two campaigns tie at 4,000 for the last place, so the rule needs one more criterion, agreed with the team before the query runs. I chose ROAS (revenue / spend). When revenue is equal, the campaign that spent less has the higher ROAS, so the second ordering column is `spend`, from lowest to highest.

## Query

### Part 1

```sql
SELECT
  *,
  ROW_NUMBER() OVER (ORDER BY revenue DESC) AS `row_number`,
  RANK()       OVER (ORDER BY revenue DESC) AS `rank`,
  DENSE_RANK() OVER (ORDER BY revenue DESC) AS `dense_rank`
FROM sql_study.chl001_post_campaign_results
ORDER BY revenue DESC;
```

### Part 2

```sql
WITH cte_window_function AS (
  SELECT
    *,
    ROW_NUMBER() OVER (ORDER BY revenue DESC) AS `row_number`,
    RANK()       OVER (ORDER BY revenue DESC) AS `rank`,
    DENSE_RANK() OVER (ORDER BY revenue DESC) AS `dense_rank`
  FROM sql_study.chl001_post_campaign_results
)

(
  SELECT
    'row_number' AS ranking_function,
    COUNT(*) AS campaigns_renewed,
    SUM(spend) AS budget_to_renew
  FROM cte_window_function
  WHERE `row_number` <= 3
)

UNION ALL

(
  SELECT
    'rank' AS ranking_function,
    COUNT(*) AS campaigns_renewed,
    SUM(spend) AS budget_to_renew
  FROM cte_window_function
  WHERE `rank` <= 3
)

UNION ALL

(
  SELECT
    'dense_rank' AS ranking_function,
    COUNT(*) AS campaigns_renewed,
    SUM(spend) AS budget_to_renew
  FROM cte_window_function
  WHERE `dense_rank` <= 3
)

ORDER BY campaigns_renewed;
```

### Part 3

```sql
SELECT
  *,
  ROUND(revenue / spend, 2) AS roas,
  -- same revenue: the lower spend (higher ROAS) comes first
  ROW_NUMBER() OVER (ORDER BY revenue DESC, spend) AS `row_number`,
  RANK()       OVER (ORDER BY revenue DESC, spend) AS `rank`,
  DENSE_RANK() OVER (ORDER BY revenue DESC, spend) AS `dense_rank`
FROM sql_study.chl001_post_campaign_results
ORDER BY revenue DESC, spend;
```

## How it works

1. **`ROW_NUMBER()`** never repeats a number, so tied campaigns get different positions.
2. **`RANK()`** gives tied campaigns the same position and skips the next ones (1, 1, 3, 3, 5).
3. **`DENSE_RANK()`** gives tied campaigns the same position and skips nothing (1, 1, 2, 2, 3).
4. **`UNION ALL`** (Part 2) stacks the three summaries, one row per function. Each needs its own filter, because the same campaign can be in the top 3 of one function and out of another: `tiktok_video` is 3 in `DENSE_RANK` and 5 in `RANK`.
5. **`ORDER BY revenue DESC, spend`** inside each window (Part 3) breaks the ties on revenue, so the three functions return the same positions.
6. **The last `ORDER BY`** sets the order of the rows on screen. The one inside `OVER` only sets the numbers.

## Result

### Part 1

| campaign | spend | revenue | row_number | rank | dense_rank |
|---|---|---|---|---|---|
| search_brand | 1500 | 5000 | 1 | 1 | 1 |
| meta_lookalike | 2500 | 5000 | 2 | 1 | 1 |
| youtube_video | 3200 | 4000 | 3 | 3 | 2 |
| meta_retargeting | 1600 | 4000 | 4 | 3 | 2 |
| tiktok_video | 1800 | 1500 | 5 | 5 | 3 |
| display_banner | 1200 | 800 | 6 | 6 | 4 |

`row_number` can swap inside each tie: 1 with 2, and 3 with 4 (see Notes).

### Part 2

| ranking_function | campaigns_renewed | budget_to_renew |
|---|---|---|
| row_number | 3 | 7200 or 5600 |
| rank | 4 | 8800 |
| dense_rank | 5 | 10600 |

The `row_number` budget depends on which tied campaign gets position 3: 7,200 with `youtube_video`, 5,600 with `meta_retargeting`.

### Part 3

| campaign | spend | revenue | roas | row_number | rank | dense_rank |
|---|---|---|---|---|---|---|
| search_brand | 1500 | 5000 | 3.33 | 1 | 1 | 1 |
| meta_lookalike | 2500 | 5000 | 2.0 | 2 | 2 | 2 |
| meta_retargeting | 1600 | 4000 | 2.5 | 3 | 3 | 3 |
| youtube_video | 3200 | 4000 | 1.25 | 4 | 4 | 4 |
| tiktok_video | 1800 | 1500 | 0.83 | 5 | 5 | 5 |
| display_banner | 1200 | 800 | 0.67 | 6 | 6 | 6 |

**Answer:** `search_brand`, `meta_lookalike` and `meta_retargeting` are renewed, and the budget is 1,500 + 2,500 + 1,600 = **5,600**.

## Notes

### 1. `LIMIT 3` hides the tie

`LIMIT 3` always returns three rows. With `ORDER BY revenue DESC` alone, the third one is `youtube_video` or `meta_retargeting`, and nothing in the query decides which. The result can change between runs, and so can the budget, as with `row_number` in Part 2.

`RANK()` and `DENSE_RANK()` always give each campaign the same number. What can change with `LIMIT 3` is which of the tied rows is returned.

### 2. The tie-breaker can tie too

`revenue DESC, spend` leaves no tie in this data. If two campaigns had the same revenue and the same spend, their ROAS would be equal as well, and the team would need a next criterion, such as new customers, refunds or room to grow.

## Mistakes I made

_None._

## What I learned

- "Top 3" is a business rule: decide what a tie means before choosing the function.
- Once the order has no ties, `ROW_NUMBER`, `RANK` and `DENSE_RANK` return the same numbers.

## References

- BigQuery numbering functions: https://cloud.google.com/bigquery/docs/reference/standard-sql/numbering_functions
