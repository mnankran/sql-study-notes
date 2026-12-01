# 009 · Pivot Sales by Region

**Pattern:** Pivot / Cross-tab · **Topic:** to fill after solving · **Platform:** DataVidhya · **Status:** Not solved · **Date:** —

**Source:** [DataVidhya: Pivot Sales by Region](https://datavidhya.com/coding-problems/questionDetails/question/pivoting-sales-by-region/) · Pattern 9 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=2216s) (Darshil Parmar)

## Question

A sales table records individual sales, each with a product, a region (North, South, East or West) and an amount. Reshape it into one row per product with four amount columns, `north`, `south`, `east` and `west`, each holding the product's total sales in that region. If a product had no sales in a region, that column is 0.0.

**Output columns:** `product`, `north`, `south`, `east`, `west`, ordered by product alphabetically.

**Rules**

- One row per product.
- The region columns are exactly `north`, `south`, `east`, `west`.
- A region with no sales for a product shows 0.0.
- Amounts are rounded to 2 decimals.

## Data

```sql
CREATE TABLE sales (
  sale_id INT,
  product VARCHAR,
  region  VARCHAR,
  amount  INT
);
```

Example input (from the problem page):

| sale_id | product | region | amount |
|---|---|---|---|
| 1 | Apple | North | 100 |
| 2 | Apple | South | 200 |
| 3 | Orange | North | 150 |
| 4 | Orange | East | 250 |
| 5 | Apple | North | 50 |
| 6 | Banana | West | 75 |
| 7 | Banana | North | 25 |
| 8 | Orange | South | 100 |

Expected output:

| product | north | south | east | west |
|---|---|---|---|---|
| Apple | 150.00 | 200.00 | 0.00 | 0.00 |
| Banana | 25.00 | 0.00 | 0.00 | 75.00 |
| Orange | 150.00 | 100.00 | 250.00 | 0.00 |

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

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/pivoting-sales-by-region/
- Video, pattern 9 (Pivot / Cross-tab): https://www.youtube.com/watch?v=cGtPup-EwrM&t=2216s
