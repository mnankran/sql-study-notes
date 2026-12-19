# 001 · Top 3 campaigns to renew

**Topic:** to fill after solving · **Platform:** Challenge · **Status:** Not solved · **Date:** —

**Source:** business case on a small table with made-up data, to solve in BigQuery.

## Question

A product launch is over. The rule for the next one is: **the top 3 campaigns by revenue get their budget renewed**, each with the same amount it spent this time.

Which campaigns are renewed, and how much budget does that take?

**Part 1.** Rank the campaigns by revenue, from highest to lowest, with `ROW_NUMBER`, `RANK` and `DENSE_RANK` side by side in the same query.

**Output columns:** `campaign`, `spend`, `revenue`, `row_number_position`, `rank_position`, `dense_rank_position`.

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

_To fill after solving._

## Query

### Part 1

```sql
-- my solution
```

### Part 2

```sql
-- my solution
```

### Part 3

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

- BigQuery numbering functions: https://cloud.google.com/bigquery/docs/reference/standard-sql/numbering_functions
