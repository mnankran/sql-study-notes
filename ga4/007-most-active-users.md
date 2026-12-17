# 007 · Most active users

**Topic:** to fill after solving · **Platform:** Practice question · **Status:** Not solved · **Date:** —

**Source:** practice question, to solve on the GA4 sample in BigQuery.

## Question

"Find the most active users." That was the whole question.

The question is open on purpose: part of the exercise is to define what it means before writing SQL.

**Output columns:** to define, at least the user and the measure of activity.

**To decide before writing the query**

- What does "active" mean: events, sessions, days with activity, time of engagement or purchases?
- Over which period?
- How many users should be returned, and what happens in a tie?
- Do all events count, including the automatic ones?
- Which question would I ask the person who requested it?

## Data

Public GA4 sample: `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`, one table per day from 2020-11-01 to 2021-01-31, one row per event.

Fields for this question: `user_pseudo_id`, `event_name`, `event_date`, `event_timestamp` and `event_params`.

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
