# 001 · Recyclable and Low Fat Products

**Pattern:** Select · **Topic:** Filtering · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-11-30

**Source:** [LeetCode 1757: Recyclable and Low Fat Products](https://leetcode.com/problems/recyclable-and-low-fat-products/), section "Select" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

A store lists its products with two Y/N flags: whether each one is low fat and whether it is recyclable. Return the ids of the products that are both low fat and recyclable.

**Output columns:** `product_id`, in any order.

**Rules**

- `low_fats` and `recyclable` only hold 'Y' or 'N'.

## Data

```sql
CREATE TABLE Products (
  product_id INT PRIMARY KEY,
  low_fats   ENUM('Y', 'N'),
  recyclable ENUM('Y', 'N')
);
```

Example input (from the problem page):

**Products**

| product_id | low_fats | recyclable |
|---|---|---|
| 0 | Y | N |
| 1 | Y | Y |
| 2 | N | Y |
| 3 | Y | Y |
| 4 | N | N |

Expected output:

| product_id |
|---|
| 1 |
| 3 |

## Approach

1. Keep only the products where both flags are 'Y'.
2. Return their ids.

## Query

```sql
SELECT
    product_id
FROM Products
WHERE low_fats = 'Y' AND recyclable = 'Y';
```

## How it works

1. **`WHERE low_fats = 'Y'`** keeps the low-fat products.
2. **`AND recyclable = 'Y'`** keeps, among those, only the recyclable ones. `AND` returns a row only when both conditions are true.
3. **`SELECT product_id`** returns only the id. The problem accepts any order, so there is no `ORDER BY`.

## Result

Output for the example input, matching the expected output:

| product_id |
|---|
| 1 |
| 3 |

## Notes

_None._

## Mistakes I made

_None._

## What I learned

- `AND` keeps a row only when every condition is true; `OR` keeps it when at least one is.

## References

- Problem: https://leetcode.com/problems/recyclable-and-low-fat-products/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
