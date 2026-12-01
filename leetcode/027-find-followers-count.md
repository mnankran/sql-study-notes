# 027 · Find Followers Count

**Pattern:** Sorting and Grouping · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1729: Find Followers Count](https://leetcode.com/problems/find-followers-count/), section "Sorting and Grouping" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

In a social media app, each row says that one user (`follower_id`) follows another (`user_id`). Return how many followers each user has.

**Output columns:** `user_id`, `followers_count`, ordered by `user_id` ascending.

**Rules**

- Each (user, follower) pair appears only once.

## Data

```sql
CREATE TABLE Followers (
  user_id     INT,
  follower_id INT,
  PRIMARY KEY (user_id, follower_id)
);
```

Example input (from the problem page):

**Followers**

| user_id | follower_id |
|---|---|
| 0 | 1 |
| 1 | 0 |
| 2 | 0 |
| 2 | 1 |

Expected output:

| user_id | followers_count |
|---|---|
| 0 | 1 |
| 1 | 1 |
| 2 | 2 |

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

- Problem: https://leetcode.com/problems/find-followers-count/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
