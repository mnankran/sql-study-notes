# 003 · Sessions per channel

**Topic:** to fill after solving · **Platform:** Study plan task · **Status:** Not solved · **Date:** —

**Source:** task from my study plan (week 2: explore the GA4 sample in the BigQuery console, nested schema and `UNNEST`).

## Question

How many sessions came from each channel? Return one row per channel (source and medium), with the number of sessions, from the most sessions to the fewest.

**Output columns:** `source`, `medium`, `sessions`.

**Hints from the task**

- In GA4, a session is the combination of `user_pseudo_id` and `ga_session_id`. `ga_session_id` is a key inside `event_params`, and its value is in `int_value`. Count the distinct combinations.
- For the channel, use `traffic_source.source` and `traffic_source.medium`.
- Watch out: `traffic_source` is the channel that brought the user on their first visit, not the channel of that session. Write down what this means for the result.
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
