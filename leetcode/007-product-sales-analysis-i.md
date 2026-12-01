# 007 · Product Sales Analysis I

**Pattern:** Basic Joins · **Topic:** Joins · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 1068: Product Sales Analysis I](https://leetcode.com/problems/product-sales-analysis-i/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

One table records each sale (product, year, quantity and unit price); another has each product's name. For every sale, return the product name, the year and the price.

**Output columns:** `product_name`, `year`, `price`, in any order.

**Rules**

- One output row per sale.
- `price` is the price per unit.

## Data

```sql
CREATE TABLE Sales (
  sale_id    INT,
  product_id INT,
  year       INT,
  quantity   INT,
  price      INT,
  PRIMARY KEY (sale_id, year)
);

CREATE TABLE Product (
  product_id   INT PRIMARY KEY,
  product_name VARCHAR
);
```

Example input (from the problem page):

**Sales**

| sale_id | product_id | year | quantity | price |
|---|---|---|---|---|
| 1 | 100 | 2008 | 10 | 5000 |
| 2 | 100 | 2009 | 12 | 5000 |
| 7 | 200 | 2011 | 15 | 9000 |

**Product**

| product_id | product_name |
|---|---|
| 100 | Nokia |
| 200 | Apple |
| 300 | Samsung |

Expected output:

| product_name | year | price |
|---|---|---|
| Nokia | 2008 | 5000 |
| Nokia | 2009 | 5000 |
| Apple | 2011 | 9000 |

## Approach

1. Join each sale to its product, so the product name sits next to the sale.
2. Return the product name, the year and the price of every sale.

## Query

```sql
-- Join each sale to its product to get the product name (one row per sale)
SELECT
    p.product_name,
    s.year,
    s.price
FROM Product AS p
JOIN Sales AS s
    USING (product_id);
```

## How it works

1. **`Product AS p` and `Sales AS s`** give each table a short alias, so the columns can be written as `p.product_name` and `s.year`.
2. **`JOIN ... USING (product_id)`** pairs each sale with the product that has the same `product_id`. The result has one row per sale (see Notes).
3. **`SELECT p.product_name, s.year, s.price`** returns the three columns the problem asks for, in any order.

## Result

Output for the example input, matching the expected output:

| product_name | year | price |
|---|---|---|
| Nokia | 2008 | 5000 |
| Nokia | 2009 | 5000 |
| Apple | 2011 | 9000 |

## Notes

### 1. A `JOIN` returns one row per matching pair

Before selecting the columns, the join of the example looks like this:

| sale_id | product_id | year | quantity | price | product_name |
|---|---|---|---|---|---|
| 1 | 100 | 2008 | 10 | 5000 | Nokia |
| 2 | 100 | 2009 | 12 | 5000 | Nokia |
| 7 | 200 | 2011 | 15 | 9000 | Apple |

- **Product 100 has two sales,** so it appears twice and "Nokia" repeats. This is a one-to-many relationship: one product, many sales.
- **Product 300 (Samsung) has no sales,** so it does not appear. An inner `JOIN` only returns rows with a match in both tables.
- **The number of rows depends on how many pairs match.** If one table had 2 rows for a product and the other also had 2, the result would have 2 × 2 = 4 rows for it. Keep this in mind when a join seems to "duplicate" data.

With an inner `JOIN`, the order of the tables does not change the result: `FROM Sales JOIN Product` returns the same rows. The order only matters for `LEFT JOIN` and `RIGHT JOIN`.

## Mistakes I made

_None._

## What I learned

- A `JOIN` returns one row for each matching pair, so the "one" side of a one-to-many relationship repeats.

## References

- Problem: https://leetcode.com/problems/product-sales-analysis-i/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
