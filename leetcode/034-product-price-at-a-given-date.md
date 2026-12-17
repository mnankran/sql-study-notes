# 034 · Product Price at a Given Date

**Pattern:** Advanced Select and Joins · **Topic:** Window functions · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-16

**Source:** [LeetCode 1164: Product Price at a Given Date](https://leetcode.com/problems/product-price-at-a-given-date/), section "Advanced Select and Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

Each row records that a product's price changed to a new value on a date. Every product starts with a price of 10. Return the price of every product on 2019-08-16.

**Output columns:** `product_id`, `price`, in any order.

**Rules**

- A change made on 2019-08-16 already counts.
- A product with no change up to that date keeps the initial price of 10.
- Every product in the table appears in the output.

## Data

```sql
CREATE TABLE Products (
  product_id  INT,
  new_price   INT,
  change_date DATE,
  PRIMARY KEY (product_id, change_date)
);
```

Example input (from the problem page):

**Products**

| product_id | new_price | change_date |
|---|---|---|
| 1 | 20 | 2019-08-14 |
| 2 | 50 | 2019-08-14 |
| 1 | 30 | 2019-08-15 |
| 1 | 35 | 2019-08-16 |
| 2 | 65 | 2019-08-17 |
| 3 | 20 | 2019-08-18 |

Expected output:

| product_id | price |
|---|---|
| 2 | 50 |
| 1 | 35 |
| 3 | 10 |

## Approach

1. Keep only the price changes made up to 2019-08-16.
2. Number the changes of each product from the most recent to the oldest, and keep the first: it is the price in effect on that date.
3. Start from the full list of products, so the ones with no change up to that date also appear, and give them the initial price of 10.

Both solutions follow these steps. They differ only in how they fill in the 10: Solution 1 with `CASE`, Solution 2 with `COALESCE`.

## Query

### Solution 1: `CASE`

```sql
-- -> Price changes up to the target date, numbered from the most recent to the oldest
WITH cte_ranked_prices AS (
    SELECT
        *,
        ROW_NUMBER() OVER (PARTITION BY product_id ORDER BY change_date DESC) AS rn
    FROM Products
    WHERE
        change_date <= '2019-08-16'
),

-- -> rn = 1: the last change of each product up to the target date
cte_latest_price AS (
    SELECT
        *
    FROM cte_ranked_prices
    WHERE rn = 1
)

-- -> Every product once; those with no change up to the date keep the initial price of 10
SELECT DISTINCT
    p.product_id,
    CASE
        WHEN lp.new_price IS NOT NULL THEN lp.new_price
        ELSE 10
    END AS price
FROM Products AS p
LEFT JOIN cte_latest_price AS lp
    USING (product_id);
```

### Solution 2: `COALESCE` (recommended, not mine)

I did not write this one. It is another solution I found, and I documented it here.

```sql
-- -> Price changes up to the target date, numbered from the most recent to the oldest
WITH cte_ranked_prices AS (
    SELECT
        *,
        ROW_NUMBER() OVER (PARTITION BY product_id ORDER BY change_date DESC) AS rn
    FROM Products
    WHERE
        change_date <= '2019-08-16'
),

-- -> rn = 1: the last change of each product up to the target date
cte_latest_price AS (
    SELECT
        *
    FROM cte_ranked_prices
    WHERE rn = 1
)

-- -> Every product once; those with no change up to the date keep the initial price of 10
SELECT DISTINCT
    p.product_id,
    COALESCE(lp.new_price, 10) AS price
FROM Products AS p
LEFT JOIN cte_latest_price AS lp
    USING (product_id);
```

## How it works

1. **`WHERE change_date <= '2019-08-16'`** drops the changes made after the target date. The `<=` keeps a change made on the day itself.
2. **`ROW_NUMBER() OVER (PARTITION BY product_id ORDER BY change_date DESC)`** restarts the count for each product and gives 1 to the most recent change:

   | product_id | new_price | change_date | rn |
   |---|---|---|---|
   | 1 | 35 | 2019-08-16 | 1 |
   | 1 | 30 | 2019-08-15 | 2 |
   | 1 | 20 | 2019-08-14 | 3 |
   | 2 | 50 | 2019-08-14 | 1 |

3. **`WHERE rn = 1`** keeps one row per product. It needs a second step because a window function cannot go in the `WHERE` of the query that calculates it.
4. **`LEFT JOIN`** from `Products` brings back product 3, which the date filter had removed. It finds no match, so its `new_price` is `NULL`, and the **`CASE`** (Solution 1) or the **`COALESCE`** (Solution 2) turns that into 10 (see Notes).
5. **`SELECT DISTINCT`** is needed because `Products` has one row per price change, not per product. Product 1 would appear 3 times, always with the same price, so `DISTINCT` leaves one row.

## Result

Both solutions return the same output for the example input, matching the expected output:

| product_id | price |
|---|---|
| 2 | 50 |
| 1 | 35 |
| 3 | 10 |

## Notes

### 1. `COALESCE` is a shorter `CASE` for `NULL`

`COALESCE(a, b, ...)` returns the first value that is not `NULL`, so these two do the same thing:

```sql
CASE WHEN lp.new_price IS NOT NULL THEN lp.new_price ELSE 10 END
COALESCE(lp.new_price, 10)
```

| product_id | `lp.new_price` | `COALESCE(lp.new_price, 10)` |
|---|---|---|
| 1 | 35 | 35 |
| 2 | 50 | 50 |
| 3 | NULL | 10 |

`COALESCE` only replaces `NULL`. For any other condition, such as "if the price is 0, use 10", the `CASE` is still needed. It takes two or more values and is standard SQL, so it works in MySQL, PostgreSQL, SQL Server and BigQuery. MySQL and BigQuery also have `IFNULL(a, b)`, limited to two values.

## Mistakes I made

_None._

## What I learned

- "The value in effect on a date" means: filter up to the date, number from the most recent to the oldest, keep the first row.
- A filter can remove a whole group, not only some of its rows. When every group must appear in the output, start from the full list and use a `LEFT JOIN`.
- Before a join, check what one row of the left table represents: here it is a price change, not a product.

## References

- Problem: https://leetcode.com/problems/product-price-at-a-given-date/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
