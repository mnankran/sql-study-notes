# 004 · Most viewed pages

**Topic:** to fill after solving · **Platform:** Study plan task · **Status:** Not solved · **Date:** —

**Source:** task from my study plan (week 2: explore the GA4 sample in the BigQuery console, nested schema and `UNNEST`).

## Question

Which pages are viewed the most? Return the 10 pages with the most page views, from the most to the fewest.

**Output columns:** `page` (`page_location` or `page_title`), `views`.

**Hints from the task**

- Keep only `event_name = 'page_view'`.
- Pull `page_location` (or `page_title`) out of `event_params` with a subquery on `UNNEST(event_params)`. These keys are in `string_value`.
- Count, order from the most to the fewest and keep the first 10.
- While testing, read only a few days: `WHERE _TABLE_SUFFIX BETWEEN '20201101' AND '20201107'`.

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

## Cost

_To fill after solving: bytes processed, from the BigQuery editor._

## Mistakes I made

_To fill after solving._

## What I learned

_To fill after solving._

## References

- Dataset page: https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset
- GA4 BigQuery export schema: https://support.google.com/analytics/answer/7029846
- Google's basic query examples (compare after trying): https://developers.google.com/analytics/bigquery/basic-queries
