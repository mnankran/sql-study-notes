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

| Version | What changes | Bytes processed |
|---|---|---|
| 1 | `SELECT *`, no filter | |
| 2 | Only the columns needed | |
| 3 | Columns needed + one week of `data` | |
| 4 | Columns needed + one week + one `event_name` | |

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
- a filter on a real date column, instead of a text suffix (a filter on `event_date` does not skip any daily table);
- clustering, and an exact estimate of the bytes before running.

GA4 keeps one table per day by inheritance from the older Universal Analytics export. Copying it into a partitioned table, as in this task, is a common first step.

### 3. Clustering: rows with the same value stored together

Clustering sorts the data inside each partition by up to four columns, like an `ORDER BY` stored on disk. With `CLUSTER BY event_name`, the rows of each day are stored by event name, so each storage block holds a narrow range of names. BigQuery keeps the lowest and highest `event_name` of each block, and a filter such as `event_name = 'purchase'` skips the blocks whose range does not include it.

```sql
WHERE data BETWEEN '2020-11-01' AND '2020-11-07'   -- partitioning skips the other 23 days
  AND event_name = 'purchase'                      -- clustering skips the blocks without purchase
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

### 5. The explanation in English

> "Partitioning splits a table into chunks by one column, usually the date. When a query filters on that column, BigQuery only reads the matching partitions, and since you pay for bytes read, the query gets cheaper. GA4 exports one table per day, filtered with `_TABLE_SUFFIX`; copying it into one partitioned table gives a single schema, less overhead and a filter on a real date column.
>
> Clustering sorts the data inside each partition by up to four columns, like an ORDER BY stored on disk. Rows with the same value end up in the same blocks, so a filter on that column skips the blocks that don't match. Its savings only show up after the query runs, and they're bigger on large tables. And LIMIT doesn't reduce the bytes read, because it only cuts the result."

## Mistakes I made

_To fill after solving._

## What I learned

_To fill after solving._

## References

- Partitioned tables: https://cloud.google.com/bigquery/docs/partitioned-tables
- Clustered tables: https://cloud.google.com/bigquery/docs/clustered-tables
- Query performance best practices: https://cloud.google.com/bigquery/docs/best-practices-performance-compute
