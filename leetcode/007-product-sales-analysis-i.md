# 007 · Product Sales Analysis I

**Pattern:** Basic Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1068: Product Sales Analysis I](https://leetcode.com/problems/product-sales-analysis-i/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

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

- Problem: https://leetcode.com/problems/product-sales-analysis-i/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
