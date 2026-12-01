# 004 · Article Views I

**Pattern:** Select · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1148: Article Views I](https://leetcode.com/problems/article-views-i/), section "Select" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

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

- Problem: https://leetcode.com/problems/article-views-i/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
