# 003 · Sessions per channel

**Topic:** Aggregation · **Platform:** Study plan task · **Status:** Solved · **Date:** 2026-12-03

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

1. Build a session ID: in GA4, a session is one `user_pseudo_id` plus one `ga_session_id`. `ga_session_id` sits inside the `event_params` array, so I take it out with a subquery over `UNNEST(event_params)`.
2. Join the two values with `CONCAT`, so each session becomes a single value.
3. Group by channel (`traffic_source.source` and `traffic_source.medium`) and count the **distinct** session IDs: each row is an event, and one session has many events.
4. Sort from the most sessions to the fewest.

I used the first week of the dataset (2020-11-01 to 2020-11-07), filtered with `_TABLE_SUFFIX` to read less data.

## Query

```sql
SELECT
  traffic_source.source,
  traffic_source.medium,
  COUNT(DISTINCT
    CONCAT(
      user_pseudo_id,
      (SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'ga_session_id')
    )
  ) AS sessions
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
WHERE _TABLE_SUFFIX BETWEEN '20201101' AND '20201107'
GROUP BY traffic_source.source, traffic_source.medium
ORDER BY sessions DESC;
```

## How it works

1. **`(SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'ga_session_id')`** runs once per event. `UNNEST` turns that event's `event_params` array into rows (one per key), `WHERE key = 'ga_session_id'` keeps the one I need, and `value.int_value` returns its number.
2. **`CONCAT(user_pseudo_id, ...)`** joins the user and the session number into one text value, the session ID (see Notes on the number inside `CONCAT`).
3. **`WHERE _TABLE_SUFFIX BETWEEN ...`** reads only the 7 daily tables of the first week.
4. **`GROUP BY source, medium`** makes one row per channel, and **`COUNT(DISTINCT ...)`** counts each session once, however many events it has.
5. **`ORDER BY sessions DESC`** puts the channels with the most sessions first.

## Result

First rows (week of 2020-11-01 to 2020-11-07):

| source | medium | sessions |
|---|---|---|
| google | organic | 7,839 |
| (direct) | (none) | 5,839 |
| `<Other>` | `<Other>` | 3,477 |
| `<Other>` | referral | 2,442 |
| shop.googlemerchandisestore.com | referral | 2,189 |
| (data deleted) | (data deleted) | 1,842 |

## Notes

### 1. `traffic_source` is the user's first channel, not the session's

`traffic_source` stores the channel that brought the user on their **first visit**, and it stays the same on every later event of that user. So this query answers "how many sessions came from users first acquired by each channel", not "which channel started each session".

Example: a user first arrives from google / organic, and comes back two days later by typing the URL. Both sessions count under google / organic, and the direct visit never shows up as direct.

Newer GA4 exports add session-level source fields (`collected_traffic_source`, `session_traffic_source_last_click`), but this 2020–2021 sample does not have them.

### 2. `<Other>` and `(data deleted)` come from the obfuscation

This is an obfuscated sample: Google replaced some values on purpose, so `<Other>` and `(data deleted)` are not real channels. In a real GA4 export these rows would show real sources.

### 3. Why the session ID needs both columns

`ga_session_id` is the time the session started (a Unix timestamp), so two different users can have the same number. Only the pair `user_pseudo_id` + `ga_session_id` is unique. That is why `COUNT(DISTINCT ga_session_id)` alone would undercount.

### 4. A number inside `CONCAT`

`ga_session_id` is an `INT64`, and `user_pseudo_id` is a `STRING`. BigQuery's `CONCAT` converts the number to text by itself, so the query works. Other databases may not, and writing the conversion makes the intention clear:

```sql
CONCAT(user_pseudo_id, CAST(ga_session_id AS STRING))
```

### 5. Why `event_params` needs `UNNEST` and `traffic_source` does not

In the schema, both show up as `RECORD`, but the **Mode** column is different:

| Column | Type | Mode | What one row holds | How to read it |
|---|---|---|---|---|
| `traffic_source` | `RECORD` | `NULLABLE` | **one** record, with fixed fields (`source`, `medium`, `name`) | dot: `traffic_source.source` |
| `event_params` | `RECORD` | `REPEATED` | a **list** of records, one per parameter, a different number in each event | `UNNEST(event_params)`, then filter by `key` |

- **One record** (a `STRUCT`) works like a folder with fixed, named fields. `traffic_source.source` points to exactly one value, so the dot is enough.
- **A repeated record** (an `ARRAY` of `STRUCT`) is a list. `event_params.key` would not say which item of the list to read, so BigQuery returns an error. `UNNEST` turns the list into rows, and `WHERE key = 'ga_session_id'` picks the item.
- The same query uses both: inside each item of `event_params`, `value` is a single record (`NULLABLE`), so after the `UNNEST` it is read with the dot: `value.int_value`.

Rule: look at the Mode in the schema. `NULLABLE` or `REQUIRED` means use the dot; `REPEATED` means use `UNNEST` first.

## Cost

| Query | Bytes processed |
|---|---|
| Sessions per channel (7 days) | 75.69 MB |

It costs about 10 times more than [002 · Events per day](002-events-per-day.md) (7.25 MB), for the same 7 tables. The difference is the columns: here the query reads `event_params`, a large nested column with every parameter of every event, plus `user_pseudo_id` and `traffic_source`.

## Mistakes I made

1. **I counted events instead of sessions.** My first version used `COUNT(CONCAT(...))`, without `DISTINCT`. Each row is an event, so a session with 20 events was counted 20 times. `COUNT(DISTINCT ...)` counts each session ID once.

## What I learned

- To read one key from `event_params`, use a subquery with `UNNEST` in the `SELECT`: `(SELECT value.int_value FROM UNNEST(event_params) WHERE key = '...')`.
- A GA4 session is `user_pseudo_id` + `ga_session_id`, counted with `COUNT(DISTINCT ...)`.
- `traffic_source` is the user's first channel, so a "sessions per channel" report built on it credits every return visit to the channel that first brought the user.
- A `RECORD` with Mode `REPEATED` is a list and needs `UNNEST`; a single `RECORD` is read with the dot.
- Reading `event_params` makes a query much more expensive than reading flat columns.

## References

- Dataset page: https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset
- GA4 BigQuery export schema: https://support.google.com/analytics/answer/7029846
- Google's basic query examples (compare after trying): https://developers.google.com/analytics/bigquery/basic-queries
