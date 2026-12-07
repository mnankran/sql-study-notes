# 006 · BigQuery cost: partitioning and clustering

**Topic:** Performance · **Platform:** Study plan task · **Status:** Solved · **Date:** 2026-12-07

**Source:** task from my study plan (week 5: cost in BigQuery, partitioning, clustering and the execution plan).

## Question

In BigQuery you pay for the bytes a query reads. Make a partitioned and clustered copy of November and compare the bytes processed by four versions of the same question, each one reading less than the one before.

**Output:** a comparison table with the bytes processed by each version.

**Hints from the task**

- Create a dataset called `ga4_lab`, with location US: the public data is in the US, and a dataset in another region makes the next step fail.
- Create a partitioned and clustered copy of November:

  ```sql
  CREATE OR REPLACE TABLE ga4_lab.events_nov
  PARTITION BY data
  CLUSTER BY event_name AS
  SELECT PARSE_DATE('%Y%m%d', event_date) AS data, *
  FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
  WHERE _TABLE_SUFFIX BETWEEN '20201101' AND '20201130'
  ```

- Compare the bytes (top right of the editor, before running) of these versions of the same question:
  1. `SELECT *` with no filter
  2. Only the columns needed
  3. The columns needed and a one-week filter on `data`
  4. The same, also filtering one `event_name`
- After running, open the Execution details tab and see how much was read in each stage.
- The public table is not partitioned: it is split into one table per day, and `_TABLE_SUFFIX` plays the role of the partition filter.
- `LIMIT` does not reduce the bytes read.

## Approach

1. Copy November into a table partitioned by date (`data`) and clustered by `event_name`. In the sandbox, the dates had to be shifted to the last 30 days (note 5).
2. Write the same question four times, each version reading less than the one before: every column; only the columns needed; plus one week on the partition column; plus one `event_name` on the clustering column.
3. For each version, note the estimate before running, and the bytes processed and billed after running (Job information tab).
4. Run the same queries on the public export, to compare one partitioned table with one table per day.

## Query

```sql
-- Version 1: every column, no filter
SELECT *
FROM `peak-sunset-378405.ga4_lab.events_nov`;

-- Version 2: only the columns needed
SELECT
  data,
  event_name,
  user_pseudo_id
FROM `peak-sunset-378405.ga4_lab.events_nov`;

-- Version 3: only the columns needed + one week on the partition column
SELECT
  data,
  event_name,
  user_pseudo_id
FROM `peak-sunset-378405.ga4_lab.events_nov`
WHERE data BETWEEN DATE '2026-11-08' AND DATE '2026-11-14';

-- Version 4: version 3 + one event_name (the clustering column)
SELECT
  data,
  event_name,
  user_pseudo_id
FROM `peak-sunset-378405.ga4_lab.events_nov`
WHERE data BETWEEN DATE '2026-11-08' AND DATE '2026-11-14'
  AND event_name = 'purchase';
```

The dates are the first week of the copy: 2020-11-01 to 2020-11-07, shifted to 2026-11-08 to 2026-11-14 (note 5).

## How it works

1. **`SELECT *`** reads every column of every partition: 1.11 GB, the whole table.
2. **Listing the columns** reads only those three. BigQuery stores each column separately (columnar storage), so the heavy GA4 columns (`event_params`, `items`, `device`...) are not read: 61.49 MB.
3. **`WHERE data BETWEEN DATE ... AND DATE ...`** filters the partition column, so BigQuery opens only 7 of the 30 daily partitions before reading anything: 13.1 MB.
4. **`AND event_name = 'purchase'`** filters the clustering column. Inside each of the 7 partitions the rows are stored sorted by `event_name`, so the blocks without `purchase` are skipped: 9.77 MB.

## Result

Table `ga4_lab.events_nov`: 1,472,712 rows, 30 daily partitions, 1.11 GB. The columns needed are `data` (or `event_date`), `event_name` and `user_pseudo_id`.

| Version | What changes | Estimate (before running) | Bytes processed | Bytes billed | Duration | Slot ms |
|---|---|---|---|---|---|---|
| 1 | `SELECT *`, no filter | 1.11 GB | 1.11 GB | 1.11 GB | 8.2 s | 119,402 |
| 2 | Only the columns needed | 61.49 MB | 61.49 MB | 62 MB | 1.9 s | 5,989 |
| 3 | Columns needed + one week of `data` | (not noted) | 13.1 MB | 14 MB | 1.0 s | 655 |
| 4 | Columns needed + one week + one `event_name` | 9.77 MB | 9.77 MB | 10 MB | 0.2 s | — |

- Version 2 reads about 5.5% of version 1 (18 times less), only by choosing columns.
- Version 3 reads about 21% of version 2: 7 of the 30 days.
- Version 4 reads 25% less than version 3. The saving is small because each partition here is small (about 2 MB a day in these three columns), with few blocks to skip. In billing it is even smaller, because of the 10 MB minimum: 14 MB to 10 MB.
- From version 1 to version 4: 1.11 GB to 9.77 MB, about 114 times less.

**Other measurements: the same queries on both tables**

Each cell shows bytes processed / bytes billed after running, or the estimate when it was not run. The public export has 92 daily tables (Nov 2020 to Jan 2021); `events_nov` has only November.

| Query | Public export (one table per day) | `events_nov` (partitioned) |
|---|---|---|
| `SELECT *`, the whole table | 3.34 GB / 3.34 GB (15.3 s) | 1.11 GB / 1.11 GB (version 1) |
| `SELECT *`, November (`_TABLE_SUFFIX`) | estimate 1.1 GB | (the whole table is November) |
| The 3 columns, the whole table | 179.02 MB / 180 MB (6.4 s) | 61.49 MB / 62 MB (version 2) |
| The 3 columns, November | estimate 61.49 MB | (the whole table is November) |
| The 3 columns, one week | 13.73 MB / 14 MB (1.0 s), `_TABLE_SUFFIX` | estimate 13.73 MB, filter on `event_date`; the run came from the cache (0 B) |
| Only `event_date`, one week | 3.13 MB / 10 MB (0.9 s), `_TABLE_SUFFIX` | 3.13 MB / 10 MB, filter on `event_date` |

On the same columns and days, both tables read the same bytes. Choosing columns and filtering days are what cut the cost, on either one.

The `data` column adds about 0.01 GB to `events_nov` (1.11 GB vs. 1.1 GB): a `DATE` takes 8 bytes, and 1,472,712 rows × 8 bytes ≈ 11.8 MB.

## Notes

### 1. Partitioning: one table split by date

Partitioning splits a table into chunks by one column, usually a date. Here `PARTITION BY data` makes one partition per day, created automatically for each day that appears in the column. The partition does not choose the data: the `WHERE` of the copy is what kept only November. The partition organizes whatever is in the table.

The saving comes later, in the queries. When a query filters on the partition column, BigQuery looks at the filter **before** reading and opens only the matching partitions (*partition pruning*). Since you pay for the bytes read, a one-week filter on a table with years of data costs one week:

| | Table without partitions | Table partitioned by `data` |
|---|---|---|
| What happens | Reads every day and only **then** drops the rows outside the filter | Reads only the partitions in the filter |
| What you pay | Every day | Only the days in the filter |

Details:

- The filter has to compare the partition column directly (`data BETWEEN ...`). With the column inside a calculation, BigQuery may not know which partitions to skip.
- Partitions can be by hour, day, month or year, up to 10,000 partitions per table. A partition is read whole: with yearly partitions, a filter from March 2022 to June 2023 reads all of 2022 and 2023.
- Partitioning is set when the table is created. To partition an existing table, create a new one from it, as this task does.

### 2. Partitioned table vs. one table per day (the GA4 export)

Both organize the data by day, in different ways:

- **The public export (*sharded*)** is 92 separate tables, one per day: `events_20201101`, `events_20201102`... `events_*` joins them, and `_TABLE_SUFFIX` picks which days to open.
- **`events_nov` (partitioned)** is one table, split inside into 30 partitions, one per day. The filter on `data` picks which partitions to open.

The card did not ask for this comparison; I ran the same queries on both tables to check it (see Other measurements in the Result):

| Query | Public export | `events_nov` |
|---|---|---|
| The 3 columns, one week | 13.73 MB | 13.73 MB (estimate) |
| Only `event_date`, one week | 3.13 MB | 3.13 MB |
| The 3 columns, November | 61.49 MB (estimate) | 61.49 MB |

**For the same columns and days, both read exactly the same bytes.** In cost, `_TABLE_SUFFIX` does on the daily tables what the partition does on the single table. Google still recommends partitioning, and the advantages are not in the price:

1. **One schema.** Each daily table has its own schema. When GA4 adds a column, the older tables do not have it, and `events_*` uses the schema of the most recent table.
2. **Less overhead.** A one-year query on the export opens 365 tables, each with its own metadata and permissions. The partitioned table is one table.
3. **A filter on a real date.** `_TABLE_SUFFIX` is text (`'20201101'`). `data` is a `DATE`, so it works with `BETWEEN`, `DATE_SUB`, `CURRENT_DATE()` and the other date functions.
4. **Clustering.** Only the partitioned table has it: version 4 (9.77 MB) does not exist on the public export.

GA4 keeps one table per day by inheritance from the older Universal Analytics export. Copying it into a partitioned table, as in this task, is a common first step.

In an interview: *"Sharded and partitioned tables cost the same when you filter the same days. Partitioning wins on everything else: one schema, less overhead, a real date filter, and clustering on top."*

### 3. Clustering: rows with the same value stored together

Clustering sorts the data inside each partition by up to four columns, like an `ORDER BY` stored on disk. With `CLUSTER BY event_name`, the rows of each day are stored by event name, so each storage block holds a narrow range of names. BigQuery keeps the lowest and highest `event_name` of each block, and a filter such as `event_name = 'purchase'` skips the blocks whose range does not include it.

```sql
WHERE data BETWEEN DATE 'YYYY-MM-DD' AND DATE 'YYYY-MM-DD'  -- one week: partitioning skips the other 23 days
  AND event_name = 'purchase'                                -- clustering skips the blocks without purchase
```

Differences from partitioning:

| | Partitioning | Clustering |
|---|---|---|
| Columns | 1 (date, timestamp or integer) | Up to 4, and their order matters |
| How it saves | Skips whole partitions | Skips blocks inside each partition |
| Estimate before running | Exact: the lower bytes show up in the editor | May not show: Google treats it as an upper bound. Here it did show (9.77 MB before and after running) |
| Good for | Filters by period | Filters, `GROUP BY` and `ORDER BY` on frequently used columns |

Clustering saves more on large partitions with many blocks. On small partitions, the difference between versions 3 and 4 is small: here it went from 13.1 MB to 9.77 MB.

### 4. `LIMIT` does not reduce the bytes read

`LIMIT` cuts the **result**, not the **reading**: BigQuery reads every requested column of every row and only then returns the first rows. To read less, select fewer columns and filter the partition.

### 5. In the sandbox, old partitions are deleted as soon as they are created

The first copy finished with 30 partitions and **0 rows**. The table details showed why: **Partition expiration: 60 days**. In the BigQuery sandbox (no billing account), partitions expire 60 days after the **partition date**, the value in the `data` column, not the day the table was created. November 2020 is years old, so every partition was born expired and deleted right away. The *physical bytes* (56.84 MB) were the deleted data, kept for a few days for time travel.

The fix was to shift the dates to the last 30 days in `data` and keep the original date in `event_date`:

```sql
CREATE OR REPLACE TABLE ga4_lab.events_nov
PARTITION BY data
CLUSTER BY event_name AS
SELECT
  -- Shifts Nov 2020 to the last 30 days: the sandbox deletes partitions older than 60 days
  DATE_ADD(
    PARSE_DATE('%Y%m%d', event_date),
    INTERVAL DATE_DIFF(CURRENT_DATE(), DATE '2020-11-30', DAY) DAY
  ) AS data,
  *
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
WHERE _TABLE_SUFFIX BETWEEN '20201101' AND '20201130';
```

The partitions still expire, one per day, so the exercise has to be done within about 30 days.

### 6. A filter on another column can also skip partitions

I expected a filter on `event_date` (not the partition column) to read every partition. It estimated 13.73 MB, the same as the week filter on the public export. BigQuery keeps the lowest and highest value of **every** column in each storage block, not only of the partition column. In `events_nov` each partition holds a single `event_date` value, so those values show which partitions are outside the filter.

| Filter | Skips partitions? |
|---|---|
| The partition column (`data`) | Always: this is what partitioning guarantees |
| Another column **aligned** with the partition (`event_date` here, one value per partition) | It can, because the lowest and highest values of each block give it away |
| Another column **spread** across partitions (e.g. `user_pseudo_id`) | No: every block has a bit of everything |

The middle row only worked because the table was built day by day. The reliable saving is the filter on the partition column.

### 7. The estimate, the cache and the 10 MB minimum

- **Estimate vs. job information.** The editor's estimate is calculated before running. After running, the Job information tab shows *Bytes processed* (what was read) and *Bytes billed* (what is charged). With clustering, the second can be lower than the estimate.
- **Cached results cost 0 B.** Running the exact same query again returns the stored result: *0 B (results cached)*. To measure a query again, turn off *Use cached results* in More › Query settings.
- **Minimum of 10 MB.** On-demand pricing charges at least 10 MB per table read in a query, and rounds up to the next MB: 3.13 MB processed were billed as 10 MB, and 61.49 MB as 62 MB.
- **The script estimate.** With more than one statement in the editor and nothing selected, the message says *This script will process*. Select one statement to see *This query will process*, the estimate of that query alone.
- **Slot ms** is the compute time: it fell 20 times from version 1 to version 2 (119,402 to 5,989). On-demand pricing charges bytes, not slots, but reading less also makes the query faster.

### 8. The explanation in English

> "Partitioning splits a table into chunks by one column, usually the date. When a query filters on that column, BigQuery only reads the matching partitions, and since you pay for bytes read, the query gets cheaper. GA4 exports one table per day, filtered with `_TABLE_SUFFIX`; copying it into one partitioned table gives a single schema, less overhead and a filter on a real date column.
>
> Clustering sorts the data inside each partition by up to four columns, like an ORDER BY stored on disk. Rows with the same value end up in the same blocks, so a filter on that column skips the blocks that don't match. Its savings may only show up after the query runs, and they're bigger on large tables. And LIMIT doesn't reduce the bytes read, because it only cuts the result."

## Mistakes I made

- I wrote `` `ga4_lab.events_nov_* `` without the closing backtick and with `_*`. The wildcard is for many daily tables; `events_nov` is one partitioned table, so it is `` `ga4_lab.events_nov` ``.
- I took the *script* estimate (1.1 GB) as version 1. It was the estimate of the `CREATE TABLE` in the same editor; the table itself was empty.
- The first copy came out empty: the sandbox deleted the 2020 partitions as soon as they were created (note 5).
- I used `data` in a query on the public export. The `data` column only exists in my copy; the export has `event_date`, a string.

## What I learned

- In BigQuery you pay for the bytes read. The order of the savings: choose the columns, filter the partition column, then filter the clustering column.
- `SELECT *` is the most expensive query there is, and `LIMIT` does not make it cheaper.
- Check the estimate before running; after running, Job information shows the bytes processed and billed. Billing has a 10 MB minimum and rounds up to the next MB.
- Only the partition column guarantees that partitions are skipped. Another column can skip them by luck, when its values line up with the partitions.
- For the same columns and days, a partitioned table and one table per day read the same bytes. Partitioning wins on schema, overhead and clustering.
- In the sandbox, partitions older than 60 days are deleted as soon as they are created.
- Cached results cost 0 B; changing the query text, even a comment, skips the cache.

## References

- Partitioned tables: https://cloud.google.com/bigquery/docs/partitioned-tables
- Clustered tables: https://cloud.google.com/bigquery/docs/clustered-tables
- Query performance best practices: https://cloud.google.com/bigquery/docs/best-practices-performance-compute
