# 002 · Events per day

**Topic:** Aggregation · **Platform:** Study plan task · **Status:** Solved · **Date:** 2026-12-02

**Source:** task from my study plan (week 2: explore the GA4 sample in the BigQuery console, nested schema and `UNNEST`).

## Question

How many events happen on each day? Return one row per day, ordered by date.

**Output columns:** `event_day` (a real `DATE`), `events`. Bonus: also split by `event_name`.

**Hints from the task**

- `event_date` is text in the format `20201201`. Turn it into a date with `PARSE_DATE('%Y%m%d', event_date)`, group by the date and count.
- While testing, read only a few days: `WHERE _TABLE_SUFFIX BETWEEN '20201101' AND '20201107'`.

## Approach

1. Turn `event_date` (text) into a real date.
2. Group by that date and count the rows: each row is one event.
3. Bonus: also group by `event_name`, to see which events make up each day.

I used the first week of the dataset (2020-11-01 to 2020-11-07), filtered with `_TABLE_SUFFIX` to read less data.

## Query

### Events per day

```sql
SELECT
  PARSE_DATE('%Y%m%d', event_date) AS event_day,
  COUNT(event_name) AS events
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
WHERE _TABLE_SUFFIX BETWEEN '20201101' AND '20201107'
GROUP BY event_day
ORDER BY event_day;
```

### Bonus: events per day and event name

```sql
SELECT
  PARSE_DATE('%Y%m%d', event_date) AS event_day,
  event_name,
  COUNT(event_name) AS events
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
WHERE _TABLE_SUFFIX BETWEEN '20201101' AND '20201107'
GROUP BY event_day, event_name
ORDER BY event_day, event_name;
```

## How it works

1. **`PARSE_DATE('%Y%m%d', event_date)`** turns the text `20201101` into the date `2020-11-01` (see Notes).
2. **`WHERE _TABLE_SUFFIX BETWEEN '20201101' AND '20201107'`** reads only the 7 daily tables of the first week.
3. **`GROUP BY event_day`** makes one row per day, and **`COUNT(event_name)`** counts the events of each day (see Notes on `COUNT(*)`).
4. **In the bonus**, `GROUP BY event_day, event_name` makes one row per day and event type.
5. **`ORDER BY event_day`** returns the days in order.

## Result

One row per day, from 2020-11-01 to 2020-11-07 (7 rows). The bonus returns one row per day and event name.

## Notes

### 1. `event_date` is text, not a date

In the GA4 export, `event_date` is a `STRING` like `20201101`. It sorts correctly as text, but date functions (`DATE_TRUNC`, `DATE_DIFF`, `EXTRACT`) need a real `DATE`. `PARSE_DATE` takes the format of the text and returns a date:

| Database | Text `20201101` to date |
|---|---|
| BigQuery | `PARSE_DATE('%Y%m%d', event_date)` |
| PostgreSQL | `TO_DATE(event_date, 'YYYYMMDD')` |
| MySQL | `STR_TO_DATE(event_date, '%Y%m%d')` |

### 2. `COUNT(*)` vs `COUNT(column)`

`COUNT(*)` counts rows; `COUNT(column)` counts only the rows where that column is not NULL. Here they return the same number, because `event_name` is never NULL. To count events (rows), `COUNT(*)` states the intention more clearly, and it does not undercount if the column has NULLs.

### 3. Alias in `GROUP BY`

`GROUP BY event_day` uses the alias created in the `SELECT`. BigQuery, PostgreSQL and MySQL accept it; SQL Server does not, and there the expression has to be repeated (`GROUP BY PARSE_DATE(...)`).

## Cost

| Query | Bytes processed |
|---|---|
| Events per day (7 days) | 7.25 MB |
| Bonus (7 days) | 7.25 MB |
| Warm-up: `SELECT * FROM events_* LIMIT 5` (estimate, not run) | 3.34 GB |

- BigQuery stores data by column and charges for the bytes it reads. These queries read only 2 columns (`event_date` and `event_name`) from 7 tables, so they cost 7.25 MB. The bonus reads the same columns, so it costs the same.
- The warm-up `SELECT *` on `events_*` would read every column of all 92 tables. `LIMIT 5` does not reduce the bytes read: it only shortens the output, after the full scan.
- To look at the data for free, use the table's **Preview** tab.

## Mistakes I made

_None._

## What I learned

- In BigQuery, cost depends on the columns and tables read, not on the rows returned: pick only the needed columns and filter `_TABLE_SUFFIX`.
- A date stored as text has to be converted (`PARSE_DATE`) before using date functions.

## References

- Dataset page: https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset
- GA4 BigQuery export schema: https://support.google.com/analytics/answer/7029846
- Google's basic query examples (compare after trying): https://developers.google.com/analytics/bigquery/basic-queries
