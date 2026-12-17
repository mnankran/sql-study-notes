# 009 · Top 3 pages per country, every day

**Topic:** to fill after solving · **Platform:** Practice question · **Status:** Not solved · **Date:** —

**Source:** practice question, to solve on the GA4 sample in BigQuery.

## Question

Find the top 3 pages by unique users for each country, every day.

**Output columns:** the day, the country, the page, the number of unique users and the position.

**To decide before writing the query**

- What identifies a page: `page_location`, with or without the parameters after `?`, or `page_title`?
- In a tie for third place, should the result keep both pages or exactly three?
- What should happen to events without a country?
- What does one row of the result represent?

## Data

Public GA4 sample: `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`, one table per day from 2020-11-01 to 2021-01-31, one row per event.

Fields for this question: `event_date`, `geo.country`, `user_pseudo_id`, `event_name` and `event_params` (`page_location` and `page_title`).

While testing, read only a few days: `WHERE _TABLE_SUFFIX BETWEEN '20201101' AND '20201107'`.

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
