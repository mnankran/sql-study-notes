# 025 · Product Sales Analysis III

**Pattern:** Sorting and Grouping · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1070: Product Sales Analysis III](https://leetcode.com/problems/product-sales-analysis-iii/), section "Sorting and Grouping" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A table records product sales by year; a product can have several sales in the same year. For each product, find the first year it was sold and return all of its sales from that year.

**Output columns:** `product_id`, `first_year`, `quantity`, `price`, in any order.

**Rules**

- Return every sale of the first year, not just one.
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
```

Example input (from the problem page):

**Sales**

| sale_id | product_id | year | quantity | price |
|---|---|---|---|---|
| 1 | 100 | 2008 | 10 | 5000 |
| 2 | 100 | 2009 | 12 | 5000 |
| 7 | 200 | 2011 | 15 | 9000 |

Expected output:

| product_id | first_year | quantity | price |
|---|---|---|---|
| 100 | 2008 | 10 | 5000 |
| 200 | 2011 | 15 | 9000 |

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

- Problem: https://leetcode.com/problems/product-sales-analysis-iii/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
