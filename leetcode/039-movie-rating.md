# 039 · Movie Rating

**Pattern:** Subqueries · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1341: Movie Rating](https://leetcode.com/problems/movie-rating/), section "Subqueries" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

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

- Problem: https://leetcode.com/problems/movie-rating/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
