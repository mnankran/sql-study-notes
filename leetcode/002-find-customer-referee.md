# 002 · Find Customer Referee

**Pattern:** Select · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 584: Find Customer Referee](https://leetcode.com/problems/find-customer-referee/), section "Select" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

Each customer may have been referred by another customer, identified by `referee_id`. Return the names of the customers who were not referred by the customer with id 2, including the customers who were not referred by anyone.

**Output columns:** `name`, in any order.

**Rules**

- A customer with no referrer has `referee_id` NULL and must be returned.

## Data

```sql
CREATE TABLE Customer (
  id         INT PRIMARY KEY,
  name       VARCHAR,
  referee_id INT
);
```

Example input (from the problem page):

**Customer**

| id | name | referee_id |
|---|---|---|
| 1 | Will | NULL |
| 2 | Jane | NULL |
| 3 | Alex | 2 |
| 4 | Bill | NULL |
| 5 | Zack | 1 |
| 6 | Mark | 2 |

Expected output:

| name |
|---|
| Will |
| Jane |
| Bill |
| Zack |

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

- Problem: https://leetcode.com/problems/find-customer-referee/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
