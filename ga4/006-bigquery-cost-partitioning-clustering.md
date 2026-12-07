# 006 · BigQuery cost: partitioning and clustering

**Topic:** to fill after solving · **Platform:** Study plan task · **Status:** Not solved · **Date:** —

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

_To fill after solving._

## Query

```sql
-- my solution
```

## How it works

_To fill after solving._

## Result

Table `ga4_lab.events_nov`: 1,472,712 rows, 30 daily partitions, 1.11 GB. The columns needed are `data` (or `event_date`), `event_name` and `user_pseudo_id`.

| Version | What changes | Estimate (before running) | Bytes processed | Bytes billed | Duration | Slot ms |
|---|---|---|---|---|---|---|
| 1 | `SELECT *`, no filter | 1.11 GB | 1.11 GB | 1.11 GB | 8.2 s | 119,402 |
| 2 | Only the columns needed | 61.49 MB | 61.49 MB | 62 MB | 1.9 s | 5,989 |
| 3 | Columns needed + one week of `data` | | | | | |
| 4 | Columns needed + one week + one `event_name` | | | | | |

Version 2 reads about 5.5% of version 1 (18 times less), only by choosing columns.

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

The public GA4 table is not partitioned: it is *sharded*, one table per day (`events_20201101`, `events_20201102`...), and `_TABLE_SUFFIX` picks which ones to read. A filter on `_TABLE_SUFFIX` also avoids reading everything, so the bytes are similar. Google still recommends partitioning, because one partitioned table has:

- a single schema, while each daily table has its own, and `events_*` uses the schema of the most recent one;
- less overhead, since BigQuery does not have to open the metadata and permissions of dozens of tables;
- a filter on a real date column, instead of a text suffix;
- clustering, and an exact estimate of the bytes before running.

GA4 keeps one table per day by inheritance from the older Universal Analytics export. Copying it into a partitioned table, as in this task, is a common first step.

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
| Estimate before running | Exact: the lower bytes show up in the editor | Does not show: the saving only appears after running |
| Good for | Filters by period | Filters, `GROUP BY` and `ORDER BY` on frequently used columns |

Clustering saves more on large partitions with many blocks. On small partitions, the difference between versions 3 and 4 may be small.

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
> Clustering sorts the data inside each partition by up to four columns, like an ORDER BY stored on disk. Rows with the same value end up in the same blocks, so a filter on that column skips the blocks that don't match. Its savings only show up after the query runs, and they're bigger on large tables. And LIMIT doesn't reduce the bytes read, because it only cuts the result."

## Mistakes I made

- I wrote `` `ga4_lab.events_nov_* `` without the closing backtick and with `_*`. The wildcard is for many daily tables; `events_nov` is one partitioned table, so it is `` `ga4_lab.events_nov` ``.
- I took the *script* estimate (1.1 GB) as version 1. It was the estimate of the `CREATE TABLE` in the same editor; the table itself was empty.
- The first copy came out empty: the sandbox deleted the 2020 partitions as soon as they were created (note 5).
- I used `data` in a query on the public export. The `data` column only exists in my copy; the export has `event_date`, a string.

## What I learned

_To fill after solving._

## References

- Partitioned tables: https://cloud.google.com/bigquery/docs/partitioned-tables
- Clustered tables: https://cloud.google.com/bigquery/docs/clustered-tables
- Query performance best practices: https://cloud.google.com/bigquery/docs/best-practices-performance-compute
