# 048 · Group Sold Products By The Date

**Pattern:** Advanced String Functions / Regex / Clause · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1484: Group Sold Products By The Date](https://leetcode.com/problems/group-sold-products-by-the-date/), section "Advanced String Functions / Regex / Clause" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A market logs each product sold and the date it was sold. For each date, return how many different products were sold and their names, joined in one text field.

**Output columns:** `sell_date`, `num_sold`, `products`, ordered by `sell_date`.

**Rules**

- `products` lists the different product names of the date in alphabetical order, separated by commas with no spaces.
- The table may have duplicate rows; a product counts once per date.

## Data

```sql
CREATE TABLE Activities (
  sell_date DATE,
  product   VARCHAR
);
```

Example input (from the problem page):

**Activities**

| sell_date | product |
|---|---|
| 2020-05-30 | Headphone |
| 2020-06-01 | Pencil |
| 2020-06-02 | Mask |
| 2020-05-30 | Basketball |
| 2020-06-01 | Bible |
| 2020-06-02 | Mask |
| 2020-05-30 | T-Shirt |

Expected output:

| sell_date | num_sold | products |
|---|---|---|
| 2020-05-30 | 3 | Basketball,Headphone,T-Shirt |
| 2020-06-01 | 2 | Bible,Pencil |
| 2020-06-02 | 1 | Mask |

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

- Problem: https://leetcode.com/problems/group-sold-products-by-the-date/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
