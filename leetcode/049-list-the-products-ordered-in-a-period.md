# 049 · List the Products Ordered in a Period

**Pattern:** Advanced String Functions / Regex / Clause · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1327: List the Products Ordered in a Period](https://leetcode.com/problems/list-the-products-ordered-in-a-period/), section "Advanced String Functions / Regex / Clause" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

One table lists the products and another records the units ordered of each product on each date. Return the names of the products with at least 100 units ordered in February 2020, and the total units.

**Output columns:** `product_name`, `unit`, in any order.

**Rules**

- Only orders from February 2020 count.
- The limit includes 100: exactly 100 units is returned.
- `Orders` may have duplicate rows.

## Data

```sql
CREATE TABLE Products (
  product_id       INT PRIMARY KEY,
  product_name     VARCHAR,
  product_category VARCHAR
);

CREATE TABLE Orders (
  product_id INT,
  order_date DATE,
  unit       INT
);
```

Example input (from the problem page):

**Products**

| product_id | product_name | product_category |
|---|---|---|
| 1 | Leetcode Solutions | Book |
| 2 | Jewels of Stringology | Book |
| 3 | HP | Laptop |
| 4 | Lenovo | Laptop |
| 5 | Leetcode Kit | T-shirt |

**Orders**

| product_id | order_date | unit |
|---|---|---|
| 1 | 2020-02-05 | 60 |
| 1 | 2020-02-10 | 70 |
| 2 | 2020-01-18 | 30 |
| 2 | 2020-02-11 | 80 |
| 3 | 2020-02-17 | 2 |
| 3 | 2020-02-24 | 3 |
| 4 | 2020-03-01 | 20 |
| 4 | 2020-03-04 | 30 |
| 4 | 2020-03-04 | 60 |
| 5 | 2020-02-25 | 50 |
| 5 | 2020-02-27 | 50 |
| 5 | 2020-03-01 | 50 |

Expected output:

| product_name | unit |
|---|---|
| Leetcode Solutions | 130 |
| Leetcode Kit | 100 |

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

- Problem: https://leetcode.com/problems/list-the-products-ordered-in-a-period/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
