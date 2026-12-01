# 003 · Big Countries

**Pattern:** Select · **Topic:** Filtering · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 595: Big Countries](https://leetcode.com/problems/big-countries/), section "Select" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Keep the countries with an area of at least 3,000,000 or a population of at least 25,000,000.
2. Return their name, population and area.

## Query

```sql
SELECT
    name, population, area
FROM World
WHERE
    area >= 3000000
    OR population >= 25000000;
```

## How it works

1. **`area >= 3000000`** keeps the countries with a big area. "At least" includes the limit, so the operator is `>=`, not `>`.
2. **`OR population >= 25000000`** also keeps the countries with a big population. `OR` returns a row when at least one condition is true, so a country that meets both appears only once.
3. **`SELECT name, population, area`** returns the columns in the order the problem asks for.

## Result

Output for the example input, matching the expected output:

| name | population | area |
|---|---|---|
| Afghanistan | 25500100 | 652230 |
| Algeria | 37100000 | 2381741 |

## Notes

### 1. `OR` vs `UNION` (a common follow-up)

The same result can be written with `UNION`:

```sql
SELECT name, population, area FROM World WHERE area >= 3000000
UNION
SELECT name, population, area FROM World WHERE population >= 25000000;
```

`UNION` removes the duplicates, so a country that meets both conditions still appears once (`UNION ALL` would repeat it). In MySQL, if `area` and `population` each have their own index, an `OR` across the two columns can lead to a full table scan, while each half of the `UNION` can use its own index. On a small table, `OR` is simpler and fast enough.

## Mistakes I made

_None._

## What I learned

- "At least" means `>=`; "more than" means `>`.

## References

- Problem: https://leetcode.com/problems/big-countries/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
