# 015 · Not Boring Movies

**Pattern:** Basic Aggregate Functions · **Topic:** Filtering · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 620: Not Boring Movies](https://leetcode.com/problems/not-boring-movies/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Keep the movies with an odd id and a description other than "boring".
2. Sort them by rating, highest first.

## Query

```sql
SELECT *
FROM Cinema
WHERE
    id % 2 = 1
    AND description <> 'boring'
ORDER BY rating DESC;
```

## How it works

1. **`SELECT *`** returns every column, which is what the output asks for (`id`, `movie`, `description`, `rating`, in the table's order).
2. **`id % 2 = 1`** keeps the odd ids: `%` is the remainder of the division, and an odd number divided by 2 leaves 1 (see Notes).
3. **`AND description <> 'boring'`** removes the boring movies. Both conditions must be true, so they are joined with `AND`.
4. **`ORDER BY rating DESC`** puts the highest rating first.

## Result

Output for the example input, matching the expected output:

| id | movie | description | rating |
|---|---|---|---|
| 5 | House card | Interesting | 9.1 |
| 1 | War | great 3D | 8.9 |

## Notes

### 1. `%` and `MOD` depend on the dialect

`id % 2` and `MOD(id, 2)` both give the remainder in MySQL and PostgreSQL. BigQuery has only `MOD(id, 2)`, and SQL Server has only `%`. `MOD` is the safer one to remember for BigQuery.

### 2. `<>` drops NULLs, and the text comparison may ignore case

`<>` and `!=` mean the same. A movie with `description` NULL would not be returned: `NULL <> 'boring'` is unknown, not true, so `WHERE` drops it (the same reason as Note 1 of note 011). If those movies should be kept, add `OR description IS NULL` in parentheses.

In MySQL, text comparisons usually ignore case, so `'Boring'` is also removed. In PostgreSQL and BigQuery they are case-sensitive, and `'Boring'` would stay; there, `LOWER(description) <> 'boring'` handles both.

## Mistakes I made

_None._

## What I learned

- `column % 2 = 1` (or `MOD(column, 2) = 1`) keeps the odd numbers, and `= 0` keeps the even ones.
- `<>` never keeps NULLs, and whether it ignores case depends on the dialect.

## References

- Problem: https://leetcode.com/problems/not-boring-movies/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
