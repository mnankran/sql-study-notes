# 021 · Immediate Food Delivery II

**Pattern:** Basic Aggregate Functions · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1174: Immediate Food Delivery II](https://leetcode.com/problems/immediate-food-delivery-ii/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

Customers order food on a date and choose a preferred delivery date. An order is immediate when the preferred date is the same as the order date; otherwise it is scheduled. Looking only at each customer's first order, return the percentage of those orders that are immediate.

**Output columns:** `immediate_percentage`, a single row.

**Rules**

- A customer's first order is the one with the earliest `order_date`. Each customer has exactly one first order.
- Round the percentage to 2 decimal places.

## Data

```sql
CREATE TABLE Delivery (
  delivery_id                 INT PRIMARY KEY,
  customer_id                 INT,
  order_date                  DATE,
  customer_pref_delivery_date DATE
);
```

Example input (from the problem page):

**Delivery**

| delivery_id | customer_id | order_date | customer_pref_delivery_date |
|---|---|---|---|
| 1 | 1 | 2019-08-01 | 2019-08-02 |
| 2 | 2 | 2019-08-02 | 2019-08-02 |
| 3 | 1 | 2019-08-11 | 2019-08-12 |
| 4 | 3 | 2019-08-24 | 2019-08-24 |
| 5 | 3 | 2019-08-21 | 2019-08-22 |
| 6 | 2 | 2019-08-11 | 2019-08-13 |
| 7 | 4 | 2019-08-09 | 2019-08-09 |

Expected output:

| immediate_percentage |
|---|
| 50.00 |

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

- Problem: https://leetcode.com/problems/immediate-food-delivery-ii/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
