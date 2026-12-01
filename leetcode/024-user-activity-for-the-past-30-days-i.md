# 024 · User Activity for the Past 30 Days I

**Pattern:** Sorting and Grouping · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1141: User Activity for the Past 30 Days I](https://leetcode.com/problems/user-activity-for-the-past-30-days-i/), section "Sorting and Grouping" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A social media site logs every user activity (open session, end session, scroll down, send message) with its date. A user is active on a day if they did at least one activity that day. Return the number of active users per day for the 30-day period ending on 2019-07-27, inclusive.

**Output columns:** `day`, `active_users`, in any order.

**Rules**

- The 30 days end on 2019-07-27 and include that day.
- Any activity type counts.
- The table may have duplicate rows; a user counts once per day.
- Days with no active users do not appear.

## Data

```sql
CREATE TABLE Activity (
  user_id       INT,
  session_id    INT,
  activity_date DATE,
  activity_type ENUM('open_session', 'end_session', 'scroll_down', 'send_message')
);
```

Example input (from the problem page):

**Activity**

| user_id | session_id | activity_date | activity_type |
|---|---|---|---|
| 1 | 1 | 2019-07-20 | open_session |
| 1 | 1 | 2019-07-20 | scroll_down |
| 1 | 1 | 2019-07-20 | end_session |
| 2 | 4 | 2019-07-20 | open_session |
| 2 | 4 | 2019-07-21 | send_message |
| 2 | 4 | 2019-07-21 | end_session |
| 3 | 2 | 2019-07-21 | open_session |
| 3 | 2 | 2019-07-21 | send_message |
| 3 | 2 | 2019-07-21 | end_session |
| 4 | 3 | 2019-06-25 | open_session |
| 4 | 3 | 2019-06-25 | end_session |

Expected output:

| day | active_users |
|---|---|
| 2019-07-20 | 2 |
| 2019-07-21 | 2 |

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

- Problem: https://leetcode.com/problems/user-activity-for-the-past-30-days-i/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
