# 005 · Invalid Tweets

**Pattern:** Select · **Topic:** Text functions · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 1683: Invalid Tweets](https://leetcode.com/problems/invalid-tweets/), section "Select" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Measure the number of characters in each tweet.
2. Keep the tweets with more than 15 characters and return their ids.

## Query

```sql
SELECT
    tweet_id
FROM Tweets
WHERE
    LENGTH(content) > 15;
```

## How it works

1. **`LENGTH(content)`** measures the content of each tweet. Tweet 1 has 11, tweet 2 has 33 (see Notes on bytes vs characters).
2. **`> 15`** keeps only the tweets above the limit. The limit is strict, so a tweet with exactly 15 characters stays valid.
3. **`SELECT tweet_id`** returns the ids, in any order.

## Result

Output for the example input, matching the expected output:

| tweet_id |
|---|
| 2 |

## Notes

### 1. In MySQL, `LENGTH` counts bytes, not characters

| Database | Characters | Bytes |
|---|---|---|
| MySQL | `CHAR_LENGTH(x)` | `LENGTH(x)` |
| PostgreSQL | `LENGTH(x)` or `CHAR_LENGTH(x)` | `OCTET_LENGTH(x)` |
| BigQuery | `LENGTH(x)` or `CHAR_LENGTH(x)` | `BYTE_LENGTH(x)` |
| SQLite | `LENGTH(x)` | `LENGTH(CAST(x AS BLOB))` |

Letters without accents, digits, '!' and spaces take 1 byte each, so here bytes and characters are the same and `LENGTH` works. A letter with an accent (é) takes 2 bytes, and an emoji takes 4. With text like that, `LENGTH` in MySQL returns more than the real number of characters: `LENGTH('café')` is 5, while `CHAR_LENGTH('café')` is 4. To count characters in MySQL, use `CHAR_LENGTH`.

## Mistakes I made

_None._

## What I learned

- In MySQL, `CHAR_LENGTH` counts characters and `LENGTH` counts bytes.

## References

- Problem: https://leetcode.com/problems/invalid-tweets/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
