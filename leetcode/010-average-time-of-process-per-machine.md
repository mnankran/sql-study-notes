# 010 · Average Time of Process per Machine

**Pattern:** Basic Joins · **Topic:** Subqueries & CTEs · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-01

**Source:** [LeetCode 1661: Average Time of Process per Machine](https://leetcode.com/problems/average-time-of-process-per-machine/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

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

1. Build one row per process, with its start time and its end time side by side.
2. Subtract start from end to get the time of each process.
3. Average those times per machine and round to 3 decimals.

## Query

```sql
WITH process_start_end_time AS (
    SELECT DISTINCT
        process_id,
        machine_id,
        (
            SELECT a2.timestamp
            FROM Activity AS a2
            WHERE
                a2.activity_type = 'start'
                AND a1.process_id = a2.process_id
                AND a1.machine_id = a2.machine_id
        ) AS start_time,
        (
            SELECT a3.timestamp
            FROM Activity AS a3
            WHERE
                a3.activity_type = 'end'
                AND a1.process_id = a3.process_id
                AND a1.machine_id = a3.machine_id
        ) AS end_time
    FROM Activity AS a1
)

SELECT
    machine_id,
    ROUND(AVG(end_time - start_time), 3) AS processing_time
FROM process_start_end_time
GROUP BY machine_id;
```

## How it works

1. **The two subqueries** are correlated: for each row of `a1`, they look for the start and the end of the same process on the same machine (see Notes).
2. **`SELECT DISTINCT`** keeps one row per process. Without it, each process would appear twice, once for its start row and once for its end row.
3. **`end_time - start_time`** is the time of each process. `timestamp` is a number of seconds, so a plain subtraction works (see Notes).
4. **`GROUP BY machine_id`** with **`AVG(...)`** averages the process times of each machine, and **`ROUND(..., 3)`** rounds the average to 3 decimals.

## Result

Output for the example input, matching the expected output:

| machine_id | processing_time |
|---|---|
| 0 | 0.894 |
| 1 | 0.995 |
| 2 | 1.456 |

## Notes

### 1. `timestamp` is a number, not a time

The column is a `FLOAT` with a number of seconds (0.712, 1.520), so the time of a process is a plain subtraction. `TIMEDIFF` and `TIMESTAMPDIFF` only work on `TIME`, `DATE` or `DATETIME` values. Before choosing a date function, check the column type in the schema.

### 2. Correlated subquery

A subquery in the `SELECT` must return one value per row. A subquery that is not linked to the outer query (`SELECT timestamp FROM Activity WHERE activity_type = 'start'`) returns every start of the table, and MySQL fails with "Subquery returns more than 1 row". Comparing the inner columns with the outer row (`a1.process_id = a2.process_id AND a1.machine_id = a2.machine_id`) makes it return only the value of that process. The subquery runs once for each outer row, which can be slow on large tables.

### 3. The same result with a self-join

Joining the table with itself puts the start and the end of each process on the same row, in one pass:

```sql
SELECT
    s.machine_id,
    ROUND(AVG(e.timestamp - s.timestamp), 3) AS processing_time
FROM Activity AS s
JOIN Activity AS e
    ON  s.machine_id = e.machine_id
    AND s.process_id = e.process_id
    AND s.activity_type = 'start'
    AND e.activity_type = 'end'
GROUP BY s.machine_id;
```

Joining only on `machine_id` is not enough: each row would pair with every row of the same machine (4 × 4 = 16 pairs for machine 0). The `ON` needs the same machine, the same process, `start` on one side and `end` on the other.

## Mistakes I made

- **`DISTINCT` in the middle of the `SELECT` list:** I wrote `SELECT machine_id, DISTINCT process_id, ...`, which is a syntax error. `DISTINCT` goes right after `SELECT` and applies to the whole row.
- **Subqueries not linked to the outer row:** my first subqueries had no condition on the machine and the process, so they returned every start and every end of the table (see Notes).
- **`'start'` in both subqueries:** after linking them, the `end_time` subquery still filtered `activity_type = 'start'`, so `end_time - start_time` was always 0.
- **No rounding:** my first full version returned the average without `ROUND(..., 3)`.

## What I learned

- A subquery in the `SELECT` must return one value; to get the value of the current row, link it to the outer query (correlated subquery).
- Check the column type before using a date function: a time stored as a number is just a subtraction.

## References

- Problem: https://leetcode.com/problems/average-time-of-process-per-machine/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
