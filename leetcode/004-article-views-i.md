# 004 · Article Views I

**Pattern:** Select · **Topic:** Query Basics · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 1148: Article Views I](https://leetcode.com/problems/article-views-i/), section "Select" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

A table logs every time a viewer read an article written by an author. When `author_id` equals `viewer_id`, the author read their own article. Return every author who read at least one of their own articles.

**Output columns:** `id` (the author's id), ordered by `id` ascending.

**Rules**

- The table has no primary key and may have duplicate rows.
- Each author appears only once in the output.

## Data

```sql
CREATE TABLE Views (
  article_id INT,
  author_id  INT,
  viewer_id  INT,
  view_date  DATE
);
```

Example input (from the problem page):

**Views**

| article_id | author_id | viewer_id | view_date |
|---|---|---|---|
| 1 | 3 | 5 | 2019-08-01 |
| 1 | 3 | 6 | 2019-08-02 |
| 2 | 7 | 7 | 2019-08-01 |
| 2 | 7 | 6 | 2019-08-02 |
| 4 | 7 | 1 | 2019-07-22 |
| 3 | 4 | 4 | 2019-07-21 |
| 3 | 4 | 4 | 2019-07-21 |

Expected output:

| id |
|---|
| 4 |
| 7 |

## Approach

1. Keep the views where the author is also the viewer.
2. Return each of those authors once, ordered by id.

## Query

```sql
SELECT DISTINCT
    author_id AS id
FROM Views
WHERE
    author_id = viewer_id
ORDER BY id;
```

## How it works

1. **`WHERE author_id = viewer_id`** keeps the views where the author read their own article.
2. **`DISTINCT`** returns each author once, even if they read their own articles several times (see Notes).
3. **`AS id`** renames the column to the name the problem asks for.
4. **`ORDER BY id`** sorts the authors in ascending order. It can use the alias `id` (see Notes).

## Result

Output for the example input, matching the expected output:

| id |
|---|
| 4 |
| 7 |

## Notes

### 1. Why `DISTINCT` is needed

The table has no primary key and repeats rows: author 4 viewed article 3 twice on the same day. Without `DISTINCT`, author 4 appears twice:

| Query | Result |
|---|---|
| without `DISTINCT` | 4, 4, 7 |
| with `DISTINCT` | 4, 7 |

`DISTINCT` applies to the whole row of the `SELECT`, not only the first column. Here the row has a single column, so it removes repeated ids. Writing it on the `SELECT` line makes that clear.

### 2. `ORDER BY` can use an alias, `WHERE` cannot

SQL runs the clauses in this order: `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`. The alias `id` is created in `SELECT`, so `ORDER BY` already knows it, but `WHERE` runs before and does not. `WHERE id = viewer_id` would fail; `WHERE author_id = viewer_id` works.

## Mistakes I made

_None._

## What I learned

- When a table can have repeated rows, check whether the output needs `DISTINCT`.
- An alias created in `SELECT` can be used in `ORDER BY`, but not in `WHERE`.

## References

- Problem: https://leetcode.com/problems/article-views-i/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
