# 039 · Movie Rating

**Pattern:** Subqueries · **Topic:** Window functions · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-16

**Source:** [LeetCode 1341: Movie Rating](https://leetcode.com/problems/movie-rating/), section "Subqueries" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

Users rate movies, and each rating has a date. Return two answers stacked in one column: the name of the user who rated the most movies, and the title of the movie with the highest average rating in February 2020.

**Output columns:** `results`, two rows: first the user name, then the movie title.

**Rules**

- On a tie for the user, return the name that comes first alphabetically.
- On a tie for the movie, return the title that comes first alphabetically.
- The movie average only uses ratings created in February 2020.

## Data

```sql
CREATE TABLE Movies (
  movie_id INT PRIMARY KEY,
  title    VARCHAR
);

CREATE TABLE Users (
  user_id INT PRIMARY KEY,
  name    VARCHAR
);

CREATE TABLE MovieRating (
  movie_id   INT,
  user_id    INT,
  rating     INT,
  created_at DATE,
  PRIMARY KEY (movie_id, user_id)
);
```

Example input (from the problem page):

**Movies**

| movie_id | title |
|---|---|
| 1 | Avengers |
| 2 | Frozen 2 |
| 3 | Joker |

**Users**

| user_id | name |
|---|---|
| 1 | Daniel |
| 2 | Monica |
| 3 | Maria |
| 4 | James |

**MovieRating**

| movie_id | user_id | rating | created_at |
|---|---|---|---|
| 1 | 1 | 3 | 2020-01-12 |
| 1 | 2 | 4 | 2020-02-11 |
| 1 | 3 | 2 | 2020-02-12 |
| 1 | 4 | 1 | 2020-01-01 |
| 2 | 1 | 5 | 2020-02-17 |
| 2 | 2 | 2 | 2020-02-01 |
| 2 | 3 | 2 | 2020-03-01 |
| 3 | 1 | 3 | 2020-02-22 |
| 3 | 2 | 4 | 2020-02-25 |

Expected output:

| results |
|---|
| Daniel |
| Frozen 2 |

## Approach

The two answers are independent, so each one is its own query, and `UNION ALL` stacks them:

1. User: count the ratings of each user, sort by the count (highest first) and then by name, and keep the first row.
2. Movie: keep only the ratings from February 2020, average them per movie, sort by the average (highest first) and then by title, and keep the first row.

The solutions differ in how they count and average: Solution 1 with window functions, Solution 2 with `GROUP BY`.

## Query

### Solution 1: window functions

```sql
-- -> User with the most ratings; on a tie, the first name alphabetically
(
WITH cte_count_rating AS (
    SELECT
        u.name,
        COUNT(*) OVER (PARTITION BY u.user_id) AS count_rating
    FROM Users AS u
    JOIN MovieRating AS mr
        USING (user_id)
)

SELECT
    name AS results
FROM cte_count_rating
ORDER BY
    count_rating DESC,
    name
LIMIT 1
)

UNION ALL

-- -> Movie with the highest average in February 2020; on a tie, the first title alphabetically
(
WITH cte_avg_rating AS (
    SELECT
        m.title,
        AVG(rating) OVER (PARTITION BY movie_id) AS avg_rating
    FROM Movies AS m
    JOIN MovieRating AS mr
        USING (movie_id)
    WHERE
        created_at >= '2020-02-01'
        AND created_at < '2020-03-01'
)

SELECT
    title AS results
FROM cte_avg_rating
ORDER BY
    avg_rating DESC,
    title
LIMIT 1
);
```

### Solution 2: `GROUP BY` (recommended, not mine)

I did not write this one. It is another solution I found, and I documented it here.

```sql
-- -> One row per user, sorted by the number of ratings
(
SELECT
    u.name AS results
FROM Users AS u
JOIN MovieRating AS mr
    USING (user_id)
GROUP BY u.user_id, u.name
ORDER BY COUNT(*) DESC, u.name
LIMIT 1
)

UNION ALL

-- -> One row per movie, sorted by its average in February 2020
(
SELECT
    m.title AS results
FROM Movies AS m
JOIN MovieRating AS mr
    USING (movie_id)
WHERE
    mr.created_at >= '2020-02-01'
    AND mr.created_at < '2020-03-01'
GROUP BY m.movie_id, m.title
ORDER BY AVG(mr.rating) DESC, m.title
LIMIT 1
);
```

## How it works

### Solution 1

1. **`COUNT(*) OVER (PARTITION BY u.user_id)`** writes the user's total on each of their ratings, without collapsing the rows: Daniel appears 3 times, always with 3. **`AVG(rating) OVER (PARTITION BY movie_id)`** does the same with the average of each movie.
2. The repeated rows do no harm, because **`LIMIT 1`** keeps only the first.

### Solution 2

1. **`GROUP BY`** leaves one row per user or per movie, with no repeated rows to discard.
2. **`ORDER BY COUNT(*) DESC`** sorts by the aggregate directly. It does not need to be in the `SELECT`, so no CTE is needed.

### Both solutions

1. **The tie-break** is the second column of the `ORDER BY`. Daniel and Monica both have 3 ratings, and Daniel comes first alphabetically. Frozen 2 and Joker both average 3.5, and Frozen 2 comes first.
2. **The date filter** takes the whole month: from February 1 up to, but not including, March 1. It only applies to the movie; the user count uses every rating.
3. **`UNION ALL`** stacks the two rows. The column name comes from the first `SELECT`.

## Result

Both solutions return the same output for the example input, matching the expected output:

| results |
|---|
| Daniel |
| Frozen 2 |

## Notes

### 1. `UNION` with `ORDER BY` and `LIMIT` needs parentheses

Each `SELECT` with its own `ORDER BY` and `LIMIT` goes inside parentheses. Without them, MySQL raises a syntax error at the `UNION`. Inside the parentheses, each part can also have its own `WITH`.

### 2. `UNION ALL`, not `UNION`

`UNION` removes repeated rows. If the user and the movie had the same name, only one row would come out instead of two.

### 3. `DISTINCT` does not go with an `ORDER BY` on a column outside the `SELECT`

`SELECT DISTINCT name ... ORDER BY count_rating` fails in MySQL's default mode (`ONLY_FULL_GROUP_BY`) with error 3065. `DISTINCT` merges the rows with the same name, and MySQL no longer knows which `count_rating` to sort by. Here it is not needed: `LIMIT 1` already returns a single row.

### 4. Group by the id, not by the name

With `PARTITION BY name`, two users with the same name would have their ratings added together and could win by mistake. The id is unique, so each person is counted on their own. It is the same point as in [052](052-department-highest-salary.md).

## Mistakes I made

_None._

## What I learned

- "Lexicographically smaller" means first in alphabetical order, not the shortest name.
- To break a tie, add a second column to the `ORDER BY`.
- When the output needs one row per group, `GROUP BY` is simpler; a window function is for keeping every row next to the group's value.

## References

- Problem: https://leetcode.com/problems/movie-rating/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
