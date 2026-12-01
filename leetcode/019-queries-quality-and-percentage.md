# 019 · Queries Quality and Percentage

**Pattern:** Basic Aggregate Functions · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1211: Queries Quality and Percentage](https://leetcode.com/problems/queries-quality-and-percentage/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

Each row is a result returned by a search query, with its position in the results (1 to 500) and a rating (1 to 5). For each query name, return its quality and its poor query percentage.

**Output columns:** `query_name`, `quality`, `poor_query_percentage`, in any order.

**Rules**

- Quality is the average of `rating / position`.
- A poor result has a rating below 3; the poor query percentage is the share of the query's rows that are poor.
- Round both values to 2 decimal places, with halves rounded away from zero (0.125 becomes 0.13).
- The table may have duplicate rows.

## Data

```sql
CREATE TABLE Queries (
  query_name VARCHAR,
  result     VARCHAR,
  position   INT,
  rating     INT
);
```

Example input (from the problem page):

**Queries**

| query_name | result | position | rating |
|---|---|---|---|
| Dog | Golden Retriever | 1 | 5 |
| Dog | German Shepherd | 2 | 5 |
| Dog | Mule | 200 | 1 |
| Cat | Shirazi | 5 | 2 |
| Cat | Siamese | 3 | 3 |
| Cat | Sphynx | 7 | 4 |

Expected output:

| query_name | quality | poor_query_percentage |
|---|---|---|
| Dog | 2.50 | 33.33 |
| Cat | 0.66 | 33.33 |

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

## Mistakes I made

_To fill after solving._

## What I learned

_To fill after solving._

## References

- Problem: https://leetcode.com/problems/queries-quality-and-percentage/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
