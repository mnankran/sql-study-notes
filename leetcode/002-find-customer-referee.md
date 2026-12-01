# 002 · Find Customer Referee

**Pattern:** Select · **Topic:** Filtering · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-11-30

**Source:** [LeetCode 584: Find Customer Referee](https://leetcode.com/problems/find-customer-referee/), section "Select" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

Each customer may have been referred by another customer, identified by `referee_id`. Return the names of the customers who were not referred by the customer with id 2, including the customers who were not referred by anyone.

**Output columns:** `name`, in any order.

**Rules**

- A customer with no referrer has `referee_id` NULL and must be returned.

## Data

```sql
CREATE TABLE Customer (
  id         INT PRIMARY KEY,
  name       VARCHAR,
  referee_id INT
);
```

Example input (from the problem page):

**Customer**

| id | name | referee_id |
|---|---|---|
| 1 | Will | NULL |
| 2 | Jane | NULL |
| 3 | Alex | 2 |
| 4 | Bill | NULL |
| 5 | Zack | 1 |
| 6 | Mark | 2 |

Expected output:

| name |
|---|
| Will |
| Jane |
| Bill |
| Zack |

## Approach

1. Keep the customers referred by anyone other than customer 2.
2. Also keep the customers with no referrer, whose `referee_id` is NULL.
3. Return their names.

## Query

```sql
SELECT
    name
FROM Customer
WHERE
    referee_id != 2
    OR referee_id IS NULL;
```

## How it works

1. **`referee_id != 2`** keeps the customers referred by someone other than customer 2. It does not keep the rows where `referee_id` is NULL (see Notes).
2. **`OR referee_id IS NULL`** adds the customers who were not referred by anyone.
3. **`SELECT name`** returns only the name, in any order.

## Result

Output for the example input, matching the expected output:

| name |
|---|
| Will |
| Jane |
| Bill |
| Zack |

## Notes

### 1. A comparison with NULL is never true

NULL means "unknown", so `NULL != 2` is not true or false: it is unknown, and `WHERE` only keeps rows where the condition is true. Without `OR referee_id IS NULL`, the customers with no referrer disappear:

| Filter | Result |
|---|---|
| `referee_id != 2` | Zack |
| `referee_id != 2 OR referee_id IS NULL` | Will, Jane, Bill, Zack |

To test for NULL, always use `IS NULL` or `IS NOT NULL`. `referee_id = NULL` is never true either. Another way to write this filter is `COALESCE(referee_id, 0) != 2`, which replaces NULL with 0 before comparing.

`!=` and `<>` mean the same thing in MySQL, PostgreSQL, SQLite and BigQuery. `<>` is the SQL standard.

## Mistakes I made

_None._

## What I learned

- Before filtering with `!=`, check whether the column can be NULL: those rows need `IS NULL`.

## References

- Problem: https://leetcode.com/problems/find-customer-referee/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
