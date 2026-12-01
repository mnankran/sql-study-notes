# 042 · Investments in 2016

**Pattern:** Subqueries · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 585: Investments in 2016](https://leetcode.com/problems/investments-in-2016/), section "Subqueries" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

Each row is an insurance policy with its total investment value in 2015 and 2016 and the location (latitude and longitude) of the policyholder's city. Return the sum of the 2016 values for the policyholders who share their 2015 value with at least one other policyholder and whose location is not shared with anyone else.

**Output columns:** `tiv_2016`, a single row.

**Rules**

- Both conditions must hold: same `tiv_2015` as someone else, and a unique (`lat`, `lon`) pair.
- Round the sum to 2 decimal places.
- `lat` and `lon` are never NULL.

## Data

```sql
CREATE TABLE Insurance (
  pid      INT PRIMARY KEY,
  tiv_2015 FLOAT,
  tiv_2016 FLOAT,
  lat      FLOAT,
  lon      FLOAT
);
```

Example input (from the problem page):

**Insurance**

| pid | tiv_2015 | tiv_2016 | lat | lon |
|---|---|---|---|---|
| 1 | 10 | 5 | 10 | 10 |
| 2 | 20 | 20 | 20 | 20 |
| 3 | 10 | 30 | 20 | 20 |
| 4 | 10 | 40 | 40 | 40 |

Expected output:

| tiv_2016 |
|---|
| 45.00 |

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

- Problem: https://leetcode.com/problems/investments-in-2016/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
