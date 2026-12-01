# 001 · Recyclable and Low Fat Products

**Pattern:** Select · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1757: Recyclable and Low Fat Products](https://leetcode.com/problems/recyclable-and-low-fat-products/), section "Select" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A store lists its products with two Y/N flags: whether each one is low fat and whether it is recyclable. Return the ids of the products that are both low fat and recyclable.

**Output columns:** `product_id`, in any order.

**Rules**

- `low_fats` and `recyclable` only hold 'Y' or 'N'.

## Data

```sql
CREATE TABLE Products (
  product_id INT PRIMARY KEY,
  low_fats   ENUM('Y', 'N'),
  recyclable ENUM('Y', 'N')
);
```

Example input (from the problem page):

**Products**

| product_id | low_fats | recyclable |
|---|---|---|
| 0 | Y | N |
| 1 | Y | Y |
| 2 | N | Y |
| 3 | Y | Y |
| 4 | N | N |

Expected output:

| product_id |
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

- Problem: https://leetcode.com/problems/recyclable-and-low-fat-products/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
