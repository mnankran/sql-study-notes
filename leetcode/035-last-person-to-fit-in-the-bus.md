# 035 · Last Person to Fit in the Bus

**Pattern:** Advanced Select and Joins · **Topic:** Window functions · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-16

**Source:** [LeetCode 1204: Last Person to Fit in the Bus](https://leetcode.com/problems/last-person-to-fit-in-the-bus/), section "Advanced Select and Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

People wait in a queue to board a bus, one per turn. The bus holds at most 1000 kg. Return the name of the last person who can board without the total weight going over the limit.

**Output columns:** `person_name`, a single row.

**Rules**

- `turn` sets the boarding order, from 1 to n.
- The first person always fits.
- A total of exactly 1000 kg is still allowed.

## Data

```sql
CREATE TABLE Queue (
  person_id   INT PRIMARY KEY,
  person_name VARCHAR,
  weight      INT,
  turn        INT
);
```

Example input (from the problem page):

**Queue**

| person_id | person_name | weight | turn |
|---|---|---|---|
| 5 | Alice | 250 | 1 |
| 4 | Bob | 175 | 5 |
| 3 | Alex | 350 | 2 |
| 6 | John Cena | 400 | 3 |
| 1 | Winston | 500 | 6 |
| 2 | Marie | 200 | 4 |

Expected output:

| person_name |
|---|
| John Cena |

## Approach

1. Add up the weights in boarding order, so each person has the total weight on the bus right after they board.
2. Keep the people whose total is at most 1000 kg: they are the ones who fit.
3. The last one to board is the one with the highest total: sort by it and keep the first row.

## Query

```sql
-- -> sum_weight: running total, the weight on the bus after each person boards
WITH cte_sum_weight AS (
    SELECT
        *,
        SUM(weight) OVER (ORDER BY turn) AS sum_weight
    FROM Queue
)

-- -> WHERE keeps who fits; the highest total among them is the last person to board
SELECT
    person_name
FROM cte_sum_weight
WHERE
    sum_weight <= 1000
ORDER BY sum_weight DESC
LIMIT 1;
```

## How it works

### The CTE: a running total

`SUM(weight) OVER (ORDER BY turn)` is a `SUM` used as a window function. Each part has a job:

1. **`SUM(weight)`** adds up weights, as usual.
2. **`OVER`** makes it a window function: the rows are not collapsed as in a `GROUP BY`. Every person keeps their own row and gets the sum in a new column.
3. **`ORDER BY turn`**, inside the `OVER`, makes the sum cumulative. For each row it adds the weights from the first turn up to the current one. Without it, every row would show the total of the whole queue, 1875.

There is no `PARTITION BY` because there is only one bus, so the whole table is a single queue. This is what the CTE returns, in turn order:

| turn | person_name | weight | sum_weight | How it adds up |
|---|---|---|---|---|
| 1 | Alice | 250 | 250 | 250 |
| 2 | Alex | 350 | 600 | 250 + 350 |
| 3 | John Cena | 400 | 1000 | 600 + 400 |
| 4 | Marie | 200 | 1200 | 1000 + 200 |
| 5 | Bob | 175 | 1375 | 1200 + 175 |
| 6 | Winston | 500 | 1875 | 1375 + 500 |

The CTE is needed because the next step filters on `sum_weight`, and a window function cannot go in the `WHERE` of the query that calculates it. In the CTE it is already a regular column.

### The final query

1. **`WHERE sum_weight <= 1000`** keeps Alice, Alex and John Cena. The `<=` accepts a total of exactly 1000.
2. **`ORDER BY sum_weight DESC`** puts the highest total first, and **`LIMIT 1`** keeps only that row (see Notes). The column used to sort does not have to be in the `SELECT`.

## Result

Output for the example input, matching the expected output:

| person_name |
|---|
| John Cena |

## Notes

### 1. The row with the highest value is not the same as the highest value

`MAX(sum_weight)` returns the number 1000, not the person. To get **the row** that holds the highest value, sort by it in descending order and keep one row: `ORDER BY ... DESC LIMIT 1`.

Two limits of this shortcut:

- **Ties:** `LIMIT 1` returns a single row even when two share the highest value. Here it cannot happen: every person adds weight, so the running total never repeats.
- **One row per group:** `LIMIT` cuts the whole result, not each group. For the highest row of each group, use `ROW_NUMBER` with `PARTITION BY`, as in [034](034-product-price-at-a-given-date.md).

## Mistakes I made

_None._

## What I learned

- An `ORDER BY` inside the `OVER` of a `SUM` turns it into a running total.
- "The last one that still fits a limit" means: running total, filter by the limit, take the highest.

## References

- Problem: https://leetcode.com/problems/last-person-to-fit-in-the-bus/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
