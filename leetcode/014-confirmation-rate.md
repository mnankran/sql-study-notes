# 014 · Confirmation Rate

**Pattern:** Basic Joins · **Topic:** Aggregation · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 1934: Confirmation Rate](https://leetcode.com/problems/confirmation-rate/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Count the confirmed requests and all the requests of each user.
2. Keep every user who signed up, even the ones with no request.
3. Divide confirmed by total and round to 2 decimals, with 0 for the users with no request.

## Query

```sql
-- -> number_action: confirmed requests and all requests per user
WITH number_action AS (
    SELECT
        user_id,
        COUNT(CASE WHEN action = 'confirmed' THEN 1 END) AS request_confirmed,
        COUNT(action) AS requests
    FROM Confirmations
    GROUP BY user_id
)

-- -> LEFT JOIN: keep every user, even the ones with no request
-- -> IFNULL: a user with no request gets 0 instead of NULL
SELECT
    user_id,
    IFNULL(ROUND(request_confirmed / requests, 2), 0) AS confirmation_rate
FROM Signups AS s
LEFT JOIN number_action AS n
    USING (user_id);
```

## How it works

1. **`COUNT(CASE WHEN action = 'confirmed' THEN 1 END)`** counts only the confirmed requests of each user, and **`COUNT(action)`** counts all of them (see Notes).
2. **`LEFT JOIN number_action USING (user_id)`** starts from `Signups`, so every user is kept. A user with no request (user 6) gets NULL in both counts.
3. **`ROUND(request_confirmed / requests, 2)`** is the rate, rounded to 2 decimals. For user 6 it is NULL, and **`IFNULL(..., 0)`** turns it into 0 (see Notes).

## Result

Output for the example input, matching the expected output:

| user_id | confirmation_rate |
|---|---|
| 6 | 0.00 |
| 3 | 0.00 |
| 7 | 1.00 |
| 2 | 0.50 |

## Notes

### 1. `CASE` inside `COUNT`: no `ELSE 0`

`COUNT(column)` counts every value that is not NULL, and 0 is not NULL. Without an `ELSE`, the `CASE` returns NULL for the other rows, so `COUNT` skips them and counts only the confirmed ones. With `ELSE 0`, it counts every row.

User 2 has one confirmed and one timeout:

| action | `CASE ... THEN 1 END` | `CASE ... THEN 1 ELSE 0 END` |
|---|---|---|
| confirmed | 1 | 1 |
| timeout | NULL | 0 |
| `COUNT` | 1 | 2 |
| `SUM` | 1 | 1 |

`ELSE 0` is right with `SUM`, which adds the values: `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` gives the same result as the `COUNT` without `ELSE`. MySQL has other ways to write the same count (`COUNT(IF(action = 'confirmed', 1, NULL))`, `SUM(action = 'confirmed')`); BigQuery has `COUNTIF(action = 'confirmed')`; PostgreSQL and SQLite have `COUNT(*) FILTER (WHERE action = 'confirmed')`, which MySQL does not support. The `CASE` works in every dialect.

### 2. `IFNULL` for the users with no request

After the `LEFT JOIN`, a user with no request has NULL in both counts, and any calculation with NULL returns NULL. `IFNULL(value, 0)` returns 0 when the value is NULL. `COALESCE(value, 0)` does the same and works in every dialect; `IFNULL` is MySQL (and SQLite and BigQuery).

### 3. Dividing two integers depends on the dialect

Both counts are integers. In MySQL, `/` always returns a decimal, so 1 / 2 = 0.5. In PostgreSQL, SQL Server and SQLite, an integer divided by an integer drops the decimals, so 1 / 2 = 0, and user 2 would get 0.00. There, multiply by 1.0 or `CAST` one side to a decimal first. In BigQuery, `/` returns a `FLOAT64`, so it works like MySQL.

## Mistakes I made

- **`ELSE 0` inside `COUNT`:** I first wrote `COUNT(CASE WHEN action = 'confirmed' THEN 1 ELSE 0 END)`. `COUNT` counted the zeros too, so `request_confirmed` was the same as the total of requests, and every user with a request got 1.00 (see Notes).

## What I learned

- To count only the rows that meet a condition, use `COUNT(CASE WHEN ... THEN 1 END)` with no `ELSE`, or `SUM(CASE WHEN ... THEN 1 ELSE 0 END)`.
- After a `LEFT JOIN`, use `IFNULL` or `COALESCE` to turn the NULLs of the rows with no match into a value, such as 0.
- Integer division is not the same in every dialect: MySQL and BigQuery return decimals, PostgreSQL, SQL Server and SQLite drop them.

## References

- Problem: https://leetcode.com/problems/confirmation-rate/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
