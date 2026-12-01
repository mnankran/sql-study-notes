# 034 · Product Price at a Given Date

**Pattern:** Advanced Select and Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1164: Product Price at a Given Date](https://leetcode.com/problems/product-price-at-a-given-date/), section "Advanced Select and Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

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

- Problem: https://leetcode.com/problems/product-price-at-a-given-date/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
