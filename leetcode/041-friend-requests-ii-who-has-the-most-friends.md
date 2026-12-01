# 041 · Friend Requests II: Who Has the Most Friends

**Pattern:** Subqueries · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 602: Friend Requests II: Who Has the Most Friends](https://leetcode.com/problems/friend-requests-ii-who-has-the-most-friends/), section "Subqueries" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

Each row is an accepted friend request between a requester and an accepter, which makes the two of them friends. Return the person with the most friends and their number of friends.

**Output columns:** `id`, `num`, a single row.

**Rules**

- A friendship counts for both people, whether they sent or accepted the request.
- Only one person has the most friends.

## Data

```sql
CREATE TABLE RequestAccepted (
  requester_id INT,
  accepter_id  INT,
  accept_date  DATE,
  PRIMARY KEY (requester_id, accepter_id)
);
```

Example input (from the problem page):

**RequestAccepted**

| requester_id | accepter_id | accept_date |
|---|---|---|
| 1 | 2 | 2016-06-03 |
| 1 | 3 | 2016-06-08 |
| 2 | 3 | 2016-06-08 |
| 3 | 4 | 2016-06-09 |

Expected output:

| id | num |
|---|---|
| 3 | 3 |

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

- Problem: https://leetcode.com/problems/friend-requests-ii-who-has-the-most-friends/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
