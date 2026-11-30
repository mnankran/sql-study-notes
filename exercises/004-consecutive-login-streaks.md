# 004 · Consecutive Login Days (3+ Streaks)

**Pattern:** Gaps and Islands · **Topic:** to fill after solving · **Status:** Not solved · **Date:** —

**Source:** [DataVidhya: Consecutive Login Days (3+ Streaks)](https://datavidhya.com/coding-problems/questionDetails/question/window-functions-consecutive-login-streaks/) · Pattern 4 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=828s) (Darshil Parmar)

## Question

Find every user login streak that lasts at least three distinct consecutive calendar days. Several logins on the same date count as one day.

**Output columns:** `user_id`, `streak_start`, `streak_end`, `streak_days`, ordered by user and streak start.

**Rules**

- Only streaks of 3 days or more are returned.
- Repeated logins on the same date count once.

## Data

```sql
CREATE TABLE logins (
  login_id   INT,
  user_id    INT,
  login_date DATE
);
```

Example input (from the problem page):

| user_id | login_id | login_date |
|---|---|---|
| 1 | 1 | 2024-01-01 |
| 1 | 2 | 2024-01-02 |
| 1 | 3 | 2024-01-03 |
| 2 | 4 | 2024-01-01 |
| 2 | 5 | 2024-01-02 |
| 3 | 6 | 2024-01-05 |
| 3 | 7 | 2024-01-06 |
| 3 | 8 | 2024-01-07 |

Expected output:

| user_id | streak_start | streak_end | streak_days |
|---|---|---|---|
| 1 | 2024-01-01 | 2024-01-03 | 3 |
| 3 | 2024-01-05 | 2024-01-07 | 3 |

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

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/window-functions-consecutive-login-streaks/
- Video, pattern 4 (Gaps and Islands): https://www.youtube.com/watch?v=cGtPup-EwrM&t=828s
