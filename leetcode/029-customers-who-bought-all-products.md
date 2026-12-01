# 029 · Customers Who Bought All Products

**Pattern:** Sorting and Grouping · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1045: Customers Who Bought All Products](https://leetcode.com/problems/customers-who-bought-all-products/), section "Sorting and Grouping" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

One table records which customer bought which product, and another lists all the products. Return the customers who bought every product in the product table.

**Output columns:** `customer_id`, in any order.

**Rules**

- `Customer` may have duplicate rows.
- `customer_id` is never NULL.

## Data

```sql
CREATE TABLE Customer (
  customer_id INT,
  product_key INT
);

CREATE TABLE Product (
  product_key INT PRIMARY KEY
);
```

Example input (from the problem page):

**Customer**

| customer_id | product_key |
|---|---|
| 1 | 5 |
| 2 | 6 |
| 3 | 5 |
| 3 | 6 |
| 1 | 6 |

**Product**

| product_key |
|---|
| 5 |
| 6 |

Expected output:

| customer_id |
|---|
| 1 |
| 3 |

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

- Problem: https://leetcode.com/problems/customers-who-bought-all-products/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
