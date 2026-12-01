# 014 · Confirmation Rate

**Pattern:** Basic Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1934: Confirmation Rate](https://leetcode.com/problems/confirmation-rate/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

Users sign up and then request confirmation messages, which end up either 'confirmed' or 'timeout'. A user's confirmation rate is the number of confirmed messages divided by the number of requested messages. Return every user's confirmation rate.

**Output columns:** `user_id`, `confirmation_rate`, in any order.

**Rules**

- A user who never requested a confirmation has a rate of 0.
- Round the rate to 2 decimal places.
- Every user in `Signups` appears in the output.

## Data

```sql
CREATE TABLE Signups (
  user_id    INT PRIMARY KEY,
  time_stamp DATETIME
);

CREATE TABLE Confirmations (
  user_id    INT,
  time_stamp DATETIME,
  action     ENUM('confirmed', 'timeout'),
  PRIMARY KEY (user_id, time_stamp)
);
```

Example input (from the problem page):

**Signups**

| user_id | time_stamp |
|---|---|
| 3 | 2020-03-21 10:16:13 |
| 7 | 2020-01-04 13:57:59 |
| 2 | 2020-07-29 23:09:44 |
| 6 | 2020-12-09 10:39:37 |

**Confirmations**

| user_id | time_stamp | action |
|---|---|---|
| 3 | 2021-01-06 03:30:46 | timeout |
| 3 | 2021-07-14 14:00:00 | timeout |
| 7 | 2021-06-12 11:57:29 | confirmed |
| 7 | 2021-06-13 12:58:28 | confirmed |
| 7 | 2021-06-14 13:59:27 | confirmed |
| 2 | 2021-01-22 00:00:00 | confirmed |
| 2 | 2021-02-28 23:59:59 | timeout |

Expected output:

| user_id | confirmation_rate |
|---|---|
| 6 | 0.00 |
| 3 | 0.00 |
| 7 | 1.00 |
| 2 | 0.50 |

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

- Problem: https://leetcode.com/problems/confirmation-rate/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
