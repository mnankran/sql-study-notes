# 018 · Percentage of Users Attended a Contest

**Pattern:** Basic Aggregate Functions · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1633: Percentage of Users Attended a Contest](https://leetcode.com/problems/percentage-of-users-attended-a-contest/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

One table lists the users of a platform and another records which users registered in which contest. For each contest, return the percentage of all users who registered in it.

**Output columns:** `contest_id`, `percentage`, ordered by `percentage` descending, then `contest_id` ascending.

**Rules**

- The percentage is over all users in `Users`.
- Round `percentage` to 2 decimal places.

## Data

```sql
CREATE TABLE Users (
  user_id   INT PRIMARY KEY,
  user_name VARCHAR
);

CREATE TABLE Register (
  contest_id INT,
  user_id    INT,
  PRIMARY KEY (contest_id, user_id)
);
```

Example input (from the problem page):

**Users**

| user_id | user_name |
|---|---|
| 6 | Alice |
| 2 | Bob |
| 7 | Alex |

**Register**

| contest_id | user_id |
|---|---|
| 215 | 6 |
| 209 | 2 |
| 208 | 2 |
| 210 | 6 |
| 208 | 6 |
| 209 | 7 |
| 209 | 6 |
| 215 | 7 |
| 208 | 7 |
| 210 | 2 |
| 207 | 2 |
| 210 | 7 |

Expected output:

| contest_id | percentage |
|---|---|
| 208 | 100.0 |
| 209 | 100.0 |
| 210 | 100.0 |
| 215 | 66.67 |
| 207 | 33.33 |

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

- Problem: https://leetcode.com/problems/percentage-of-users-attended-a-contest/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
