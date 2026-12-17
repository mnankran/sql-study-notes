# 008 · First and last event of each session

**Topic:** to fill after solving · **Platform:** Practice question · **Status:** Not solved · **Date:** —

**Source:** practice question, to solve on the GA4 sample in BigQuery.

## Question

Find the first and the last event of each session, where a session ends after 30 minutes of silence.

**Output columns:** the user, the session, the first event and its time, the last event and its time.

**To decide before writing the query**

- Where does a new session start, if it is defined by the silence between events and not by the `ga_session_id` that GA4 already provides?
- Does a gap of exactly 30 minutes end the session?
- What happens when two events of the same user have the same `event_timestamp`?
- What should a session with only one event return?
- Can a session continue past midnight, into the next day's table?

## Data

Public GA4 sample: `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`, one table per day from 2020-11-01 to 2021-01-31, one row per event.

Fields for this question: `user_pseudo_id`, `event_name` and `event_timestamp` (in microseconds).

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
