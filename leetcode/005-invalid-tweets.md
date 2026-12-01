# 005 · Invalid Tweets

**Pattern:** Select · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1683: Invalid Tweets](https://leetcode.com/problems/invalid-tweets/), section "Select" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A tweet is invalid when its content has more than 15 characters. Return the ids of the invalid tweets.

**Output columns:** `tweet_id`, in any order.

**Rules**

- The limit is strict: exactly 15 characters is still valid.
- The content only has letters, digits, '!' and spaces.

## Data

```sql
CREATE TABLE Tweets (
  tweet_id INT PRIMARY KEY,
  content  VARCHAR
);
```

Example input (from the problem page):

**Tweets**

| tweet_id | content |
|---|---|
| 1 | Let us Code |
| 2 | More than fifteen chars are here! |

Expected output:

| tweet_id |
|---|
| 2 |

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

- Problem: https://leetcode.com/problems/invalid-tweets/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
