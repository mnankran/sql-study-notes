# 010 · Average Time of Process per Machine

**Pattern:** Basic Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1661: Average Time of Process per Machine](https://leetcode.com/problems/average-time-of-process-per-machine/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A factory logs when each machine starts and ends each process, in seconds. The time of a process is its end timestamp minus its start timestamp. For each machine, return the average time it takes to complete a process.

**Output columns:** `machine_id`, `processing_time`, in any order.

**Rules**

- Every (machine, process) pair has exactly one 'start' and one 'end' row, and start is never after end.
- The average is the total time of all processes on the machine divided by the number of processes.
- Round `processing_time` to 3 decimal places.

## Data

```sql
CREATE TABLE Activity (
  machine_id    INT,
  process_id    INT,
  activity_type ENUM('start', 'end'),
  timestamp     FLOAT,
  PRIMARY KEY (machine_id, process_id, activity_type)
);
```

Example input (from the problem page):

**Activity**

| machine_id | process_id | activity_type | timestamp |
|---|---|---|---|
| 0 | 0 | start | 0.712 |
| 0 | 0 | end | 1.520 |
| 0 | 1 | start | 3.140 |
| 0 | 1 | end | 4.120 |
| 1 | 0 | start | 0.550 |
| 1 | 0 | end | 1.550 |
| 1 | 1 | start | 0.430 |
| 1 | 1 | end | 1.420 |
| 2 | 0 | start | 4.100 |
| 2 | 0 | end | 4.512 |
| 2 | 1 | start | 2.500 |
| 2 | 1 | end | 5.000 |

Expected output:

| machine_id | processing_time |
|---|---|
| 0 | 0.894 |
| 1 | 0.995 |
| 2 | 1.456 |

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

- Problem: https://leetcode.com/problems/average-time-of-process-per-machine/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
