# 040 · Restaurant Growth

**Pattern:** Subqueries · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1321: Restaurant Growth](https://leetcode.com/problems/restaurant-growth/), section "Subqueries" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A restaurant records what each customer paid on each visit date, and there is at least one customer every day. For each day, return the total paid over a seven-day window (the day itself plus the six days before) and the average daily amount in that window.

**Output columns:** `visited_on`, `amount`, `average_amount`, ordered by `visited_on` ascending.

**Rules**

- The window is the current day plus the 6 days before it.
- Only days with a complete 7-day window appear.
- Several customers can visit on the same day.
- Round `average_amount` to 2 decimal places.

## Data

```sql
CREATE TABLE Customer (
  customer_id INT,
  name        VARCHAR,
  visited_on  DATE,
  amount      INT,
  PRIMARY KEY (customer_id, visited_on)
);
```

Example input (from the problem page):

**Customer**

| customer_id | name | visited_on | amount |
|---|---|---|---|
| 1 | Jhon | 2019-01-01 | 100 |
| 2 | Daniel | 2019-01-02 | 110 |
| 3 | Jade | 2019-01-03 | 120 |
| 4 | Khaled | 2019-01-04 | 130 |
| 5 | Winston | 2019-01-05 | 110 |
| 6 | Elvis | 2019-01-06 | 140 |
| 7 | Anna | 2019-01-07 | 150 |
| 8 | Maria | 2019-01-08 | 80 |
| 9 | Jaze | 2019-01-09 | 110 |
| 1 | Jhon | 2019-01-10 | 130 |
| 3 | Jade | 2019-01-10 | 150 |

Expected output:

| visited_on | amount | average_amount |
|---|---|---|
| 2019-01-07 | 860 | 122.86 |
| 2019-01-08 | 840 | 120 |
| 2019-01-09 | 840 | 120 |
| 2019-01-10 | 1000 | 142.86 |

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

- Problem: https://leetcode.com/problems/restaurant-growth/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
