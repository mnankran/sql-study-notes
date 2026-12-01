# 016 · Average Selling Price

**Pattern:** Basic Aggregate Functions · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1251: Average Selling Price](https://leetcode.com/problems/average-selling-price/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A product's price changes over time and is stored by period (start and end date). A second table records the units sold of each product on each date. For each product, return the average selling price, weighted by the units sold.

**Output columns:** `product_id`, `average_price`, in any order.

**Rules**

- The average price is the total revenue (price × units) divided by the total units sold.
- Each sale uses the price of the period that contains the purchase date. Periods of the same product never overlap.
- A product with no units sold has an average price of 0.
- Round `average_price` to 2 decimal places.
- `UnitsSold` may have duplicate rows.

## Data

```sql
CREATE TABLE Prices (
  product_id INT,
  start_date DATE,
  end_date   DATE,
  price      INT,
  PRIMARY KEY (product_id, start_date, end_date)
);

CREATE TABLE UnitsSold (
  product_id    INT,
  purchase_date DATE,
  units         INT
);
```

Example input (from the problem page):

**Prices**

| product_id | start_date | end_date | price |
|---|---|---|---|
| 1 | 2019-02-17 | 2019-02-28 | 5 |
| 1 | 2019-03-01 | 2019-03-22 | 20 |
| 2 | 2019-02-01 | 2019-02-20 | 15 |
| 2 | 2019-02-21 | 2019-03-31 | 30 |

**UnitsSold**

| product_id | purchase_date | units |
|---|---|---|
| 1 | 2019-02-25 | 100 |
| 1 | 2019-03-01 | 15 |
| 2 | 2019-02-10 | 200 |
| 2 | 2019-03-22 | 30 |

Expected output:

| product_id | average_price |
|---|---|
| 1 | 6.96 |
| 2 | 16.96 |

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

- Problem: https://leetcode.com/problems/average-selling-price/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
