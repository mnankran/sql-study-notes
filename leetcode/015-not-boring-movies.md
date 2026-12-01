# 015 · Not Boring Movies

**Pattern:** Basic Aggregate Functions · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 620: Not Boring Movies](https://leetcode.com/problems/not-boring-movies/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A cinema table lists movies with a description and a rating. Return the movies that have an odd id and a description different from "boring".

**Output columns:** `id`, `movie`, `description`, `rating`, ordered by `rating` descending.

**Rules**

- Both conditions must hold: odd id and description not equal to "boring".

## Data

```sql
CREATE TABLE Cinema (
  id          INT PRIMARY KEY,
  movie       VARCHAR,
  description VARCHAR,
  rating      FLOAT
);
```

Example input (from the problem page):

**Cinema**

| id | movie | description | rating |
|---|---|---|---|
| 1 | War | great 3D | 8.9 |
| 2 | Science | fiction | 8.5 |
| 3 | irish | boring | 6.2 |
| 4 | Ice song | Fantacy | 8.6 |
| 5 | House card | Interesting | 9.1 |

Expected output:

| id | movie | description | rating |
|---|---|---|---|
| 5 | House card | Interesting | 9.1 |
| 1 | War | great 3D | 8.9 |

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

- Problem: https://leetcode.com/problems/not-boring-movies/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
