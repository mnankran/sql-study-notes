# 008 · Get Top N Records per Group

**Pattern:** Top-N per Group · **Topic:** to fill after solving · **Platform:** DataVidhya · **Status:** Not solved · **Date:** —

**Source:** [DataVidhya: Get Top N Records per Group](https://datavidhya.com/coding-problems/questionDetails/question/top-n-records-per-group/) · Pattern 8 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=1982s) (Darshil Parmar)

## Question

A regional sales team wants the products in the three highest revenue levels of each region. Sum revenue by region and product, give equal totals the same `region_rank`, and keep ranks 1 to 3.

**Output columns:** `region`, `product_name`, `total_revenue`, `region_rank`, ordered by region and rank.

**Rules**

- Equal totals share the same rank.
- Use every input row.

## Data

```sql
CREATE TABLE sales (
  sale_id      INT,
  region       VARCHAR,
  product_name VARCHAR,
  sale_date    DATE,
  revenue      INT
);
```

Example input (from the problem page):

| sale_id | region | product_name | revenue | sale_date |
|---|---|---|---|---|
| 1 | North | Laptop | 1000 | 2024-01-01 |
| 2 | North | Laptop | 500 | 2024-01-02 |
| 3 | North | Monitor | 800 | 2024-01-01 |
| 4 | North | Tablet | 800 | 2024-01-01 |
| 5 | North | Mouse | 200 | 2024-01-01 |
| 6 | South | Phone | 900 | 2024-01-01 |
| 7 | South | Tablet | 700 | 2024-01-01 |
| 8 | South | Watch | 600 | 2024-01-01 |

Expected output:

| region | product_name | total_revenue | region_rank |
|---|---|---|---|
| North | Laptop | 1500 | 1 |
| North | Monitor | 800 | 2 |
| North | Tablet | 800 | 2 |
| North | Mouse | 200 | 3 |
| South | Phone | 900 | 1 |
| South | Tablet | 700 | 2 |
| South | Watch | 600 | 3 |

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

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/top-n-records-per-group/
- Video, pattern 8 (Top-N per Group): https://www.youtube.com/watch?v=cGtPup-EwrM&t=1982s
