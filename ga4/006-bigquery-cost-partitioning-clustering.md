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

_To fill after solving, only if there is something important to know._

## Mistakes I made

_To fill after solving._

## What I learned

_To fill after solving._

## References

- Partitioned tables: https://cloud.google.com/bigquery/docs/partitioned-tables
- Clustered tables: https://cloud.google.com/bigquery/docs/clustered-tables
- Query performance best practices: https://cloud.google.com/bigquery/docs/best-practices-performance-compute
