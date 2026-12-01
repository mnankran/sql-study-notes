# 003 · Big Countries

**Pattern:** Select · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 595: Big Countries](https://leetcode.com/problems/big-countries/), section "Select" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A country counts as big when its area is at least 3,000,000 km² or its population is at least 25,000,000. Return the name, population and area of every big country.

**Output columns:** `name`, `population`, `area`, in any order.

**Rules**

- Either condition is enough: area of at least 3,000,000 or population of at least 25,000,000.

## Data

```sql
CREATE TABLE World (
  name       VARCHAR PRIMARY KEY,
  continent  VARCHAR,
  area       INT,
  population INT,
  gdp        BIGINT
);
```

Example input (from the problem page):

**World**

| name | continent | area | population | gdp |
|---|---|---|---|---|
| Afghanistan | Asia | 652230 | 25500100 | 20343000000 |
| Albania | Europe | 28748 | 2831741 | 12960000000 |
| Algeria | Africa | 2381741 | 37100000 | 188681000000 |
| Andorra | Europe | 468 | 78115 | 3712000000 |
| Angola | Africa | 1246700 | 20609294 | 100990000000 |

Expected output:

| name | population | area |
|---|---|---|
| Afghanistan | 25500100 | 652230 |
| Algeria | 37100000 | 2381741 |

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

- Problem: https://leetcode.com/problems/big-countries/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
