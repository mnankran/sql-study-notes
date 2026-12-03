# 019 · Queries Quality and Percentage

**Pattern:** Basic Aggregate Functions · **Topic:** Aggregation · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-02

**Source:** [LeetCode 1211: Queries Quality and Percentage](https://leetcode.com/problems/queries-quality-and-percentage/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

Both solutions follow the same steps:

1. Group the rows by query name.
2. Quality: divide each row's rating by its position, then average those values.
3. Poor query percentage: find the share of the query's rows with a rating below 3 and multiply by 100.
4. Round both values to 2 decimals.

They differ in step 3: Solution 1 counts the poor rows and divides by all rows; Solution 2 averages the condition `rating < 3` directly.

## Query

### Solution 1: `COUNT` with `CASE`

```sql
-- -> GROUP BY: one row per query name
-- -> quality: average of rating / position
-- -> poor_query_percentage: rows with rating < 3 over all rows, times 100
SELECT
    query_name,
    ROUND(AVG(rating / position), 2) AS quality,
    ROUND(COUNT(CASE WHEN rating < 3 THEN 1 END) / COUNT(*) * 100, 2) AS poor_query_percentage
FROM Queries
GROUP BY query_name;
```

### Solution 2: `AVG` of the condition (recommended, not mine)

I did not write this one. It is another solution I found, and I documented it here.

```sql
-- rating < 3 is 1 or 0 in MySQL, so its average is the share of poor rows
SELECT
    query_name,
    ROUND(AVG(rating / position), 2) AS quality,
    ROUND(AVG(rating < 3) * 100, 2) AS poor_query_percentage
FROM Queries
GROUP BY query_name;
```

## How it works

### Solution 1

1. **`COUNT(CASE WHEN rating < 3 THEN 1 END)`** counts the poor rows. The `CASE` returns 1 when the rating is below 3 and `NULL` otherwise, and `COUNT` skips the `NULL`s. Dog has 1 poor row (Mule) and Cat has 1 (Shirazi).
2. **`/ COUNT(*) * 100`** turns that count into a percentage of all the query's rows: 1 / 3 * 100 = 33.33.

### Solution 2

1. **`rating < 3`** is a condition, and in MySQL a condition is a number: 1 when true, 0 when false. For Dog the three rows give 0, 0 and 1.
2. **`AVG(...)`** of those 0s and 1s is the share of poor rows: (0 + 0 + 1) / 3 = 0.3333. Multiplied by 100, that is 33.33. The average does the "poor rows / all rows" division in one step.
3. This only works where a condition is a number, as in MySQL and SQLite. PostgreSQL needs `AVG((rating < 3)::int)`; in SQL Server and BigQuery, use the `CASE` from Solution 1 (or `COUNTIF` in BigQuery).

### Both solutions

1. **`GROUP BY query_name`** makes one row per query: Dog and Cat.
2. **`AVG(rating / position)`** divides on each row first and then averages: for Dog, (5/1 + 5/2 + 1/200) / 3 = (5 + 2.5 + 0.005) / 3 = 2.50 (see Notes).
3. **`ROUND(..., 2)`** rounds both values. In MySQL, `ROUND` on exact values, such as the result of dividing integers, already rounds halves away from zero, as the rules ask.

## Result

Both solutions return the same output for the example input, matching the expected output:

| query_name | quality | poor_query_percentage |
|---|---|---|
| Dog | 2.50 | 33.33 |
| Cat | 0.66 | 33.33 |

## Notes

### 1. Average of the ratios, not ratio of the averages

"The average of the ratio between rating and position" means dividing on each row and then averaging. Averaging first and dividing after gives a different number:

| query_name | `AVG(rating / position)` | `AVG(rating) / AVG(position)` |
|---|---|---|
| Dog | 2.50 | 0.05 |
| Cat | 0.66 | 0.60 |

For Dog, the average rating is 3.67 and the average position is 67.67, because the Mule at position 200 pulls the position average up. The division has to happen on each row, inside the `AVG`.

## Mistakes I made

_None._

## What I learned

- "Ratio between A and B" means A / B, and "average of the ratio" means dividing on each row before averaging.
- To count rows that meet a condition in MySQL, use `COUNT(CASE WHEN ... THEN 1 END)`, with no `ELSE`, or `SUM(CASE WHEN ... THEN 1 ELSE 0 END)`.

## References

- Problem: https://leetcode.com/problems/queries-quality-and-percentage/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
