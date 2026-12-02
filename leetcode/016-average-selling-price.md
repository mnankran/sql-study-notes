# 016 · Average Selling Price

**Pattern:** Basic Aggregate Functions · **Topic:** Aggregation · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 1251: Average Selling Price](https://leetcode.com/problems/average-selling-price/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Match each sale with the price of the period that contains its date.
2. Compute the revenue of each sale: units × price.
3. For each product, divide the total revenue by the total units, with 0 for a product with no sales.

## Query

```sql
-- -> cte_total_revenue: each sale with the price of its period, and its revenue
WITH cte_total_revenue AS (
    SELECT
        p.product_id,
        u.units,
        u.units * p.price AS total_revenue
    FROM Prices AS p
    LEFT JOIN UnitsSold AS u
        ON  p.product_id = u.product_id
        AND u.purchase_date BETWEEN p.start_date AND p.end_date
)

-- -> total revenue / total units = average price weighted by units
-- -> IFNULL: a product with no sales gets 0 instead of NULL
SELECT
    product_id,
    IFNULL(ROUND(SUM(total_revenue) / SUM(units), 2), 0) AS average_price
FROM cte_total_revenue
GROUP BY product_id;
```

## How it works

1. **`LEFT JOIN UnitsSold`** starts from `Prices`, so every product is kept, even one with no sales. The `ON` matches a sale with a price period only when it is the same product and the purchase date is inside the period (see Notes).
2. **`u.units * p.price`** is the revenue of each sale. A price period with no sale gets NULL in `units` and `total_revenue`.
3. **`SUM(total_revenue) / SUM(units)`** is the average price weighted by units. `SUM` skips the NULLs of the periods with no sale.
4. **`IFNULL(..., 0)`**: for a product with no sales at all, both sums are NULL, so the division is NULL, and `IFNULL` turns it into 0 (the same as Note 2 of note 014).

## Result

Output for the example input, matching the expected output:

| product_id | average_price |
|---|---|
| 1 | 6.96 |
| 2 | 16.96 |

## Notes

### 1. The date filter goes in the `ON`, not in the `WHERE`

With a `LEFT JOIN`, a condition in the `ON` only decides which sales match each price period; a condition in the `WHERE` removes rows from the result.

I tested with an extra product 3 that has a price but no sales. With the date filter in the `ON`, product 3 is kept and gets 0, as the rules ask. With the same filter in the `WHERE`, its row has NULL in `purchase_date`, `NULL BETWEEN ...` is not true, and product 3 disappears from the result.

It is the opposite of note 011: there, the filter had to remove employees, so it went in the `WHERE`. Here, every product must stay, so the filter goes in the `ON`.

## Mistakes I made

_None._

## What I learned

- A weighted average is `SUM(value * weight) / SUM(weight)`, not `AVG(value)`.
- A `JOIN` can match on a range: `BETWEEN` in the `ON` pairs each sale with the price period that contains its date.
- With a `LEFT JOIN`, put in the `ON` the conditions that decide the match, and in the `WHERE` the ones that remove rows from the result.

## References

- Problem: https://leetcode.com/problems/average-selling-price/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
