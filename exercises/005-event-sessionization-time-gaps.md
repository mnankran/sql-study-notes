# 005 · Event Sessionization with Time Gaps

**Pattern:** Sessionization · **Topic:** to fill after solving · **Platform:** DataVidhya · **Status:** Not solved · **Date:** —

**Source:** [DataVidhya: Event Sessionization with Time Gaps](https://datavidhya.com/coding-problems/questionDetails/question/event-sessionization-time-gaps/) · Pattern 5 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=1084s) (Darshil Parmar)

## Question

A product team wants to group each user's activity into sessions. Order every user's events by time; whenever more than 30 minutes pass between one event and the next, the next event starts a new session. For every session, return:

- `session_id`: the session's sequence number within the user, starting at 1, in time order;
- `session_start` and `session_end`: the timestamps of the first and last events, as strings formatted `YYYY-MM-DD HH24:MI:SS`;
- `event_count`: how many events the session has.

**Output columns:** `user_id`, `session_id`, `session_start`, `session_end`, `event_count`, ordered by `user_id`, then `session_id`.

**Rules**

- A new session starts only when the gap is strictly greater than 30 minutes (1,800 seconds). A gap of exactly 30 minutes stays in the same session.
- `session_id` restarts at 1 for every user.
- A session with a single event is valid; its start equals its end.
- `session_start` and `session_end` are strings formatted `YYYY-MM-DD HH24:MI:SS`.

## Data

```sql
CREATE TABLE events (
  event_id        INT,
  user_id         INT,
  event_type      VARCHAR,
  event_timestamp TIMESTAMP
);
```

Example input (from the problem page):

| event_id | user_id | event_type | event_timestamp |
|---|---|---|---|
| 40001 | 2001 | view | 2024-01-01 10:00:00 |
| 40002 | 2001 | click | 2024-01-01 10:31:00 |
| 40003 | 2001 | view | 2024-01-01 10:55:00 |
| 40004 | 2001 | view | 2024-01-01 11:06:00 |
| 40005 | 2001 | view | 2024-01-01 11:12:00 |
| 40006 | 2001 | view | 2024-01-01 11:44:00 |
| 40015 | 2004 | view | 2024-01-01 10:00:00 |
| 40016 | 2004 | click | 2024-01-01 10:30:00 |
| 40017 | 2004 | purchase | 2024-01-01 10:43:00 |

Expected output:

| user_id | session_id | session_start | session_end | event_count |
|---|---|---|---|---|
| 2001 | 1 | 2024-01-01 10:00:00 | 2024-01-01 10:00:00 | 1 |
| 2001 | 2 | 2024-01-01 10:31:00 | 2024-01-01 11:12:00 | 4 |
| 2001 | 3 | 2024-01-01 11:44:00 | 2024-01-01 11:44:00 | 1 |
| 2004 | 1 | 2024-01-01 10:00:00 | 2024-01-01 10:43:00 | 3 |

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

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/event-sessionization-time-gaps/
- Video, pattern 5 (Sessionization): https://www.youtube.com/watch?v=cGtPup-EwrM&t=1084s
