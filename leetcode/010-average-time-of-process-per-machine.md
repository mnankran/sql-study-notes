# 010 · Average Time of Process per Machine

**Pattern:** Basic Joins · **Topic:** Subqueries & CTEs · **Platform:** LeetCode · **Status:** Solved, to review · **Date:** 2026-12-01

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

Both solutions follow the same idea:

1. Put the start time and the end time of each process on the same row.
2. Subtract start from end to get the time of each process.
3. Average those times per machine and round to 3 decimals.

They differ in step 1: Solution 1 looks up each time with a correlated subquery; Solution 2 joins the table with itself.

## Query

### Solution 1: correlated subqueries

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

### Solution 2: self-join

```sql
WITH time_process AS (
    SELECT
        a1.machine_id,
        a1.process_id,
        a1.timestamp AS start_time,
        a2.timestamp AS end_time
    FROM Activity AS a1          -- start time
    JOIN Activity AS a2          -- end time
        ON  a1.machine_id = a2.machine_id
        AND a1.process_id = a2.process_id
        AND a1.activity_type = 'start'
        AND a2.activity_type = 'end'
)

SELECT
    machine_id,
    ROUND(AVG(end_time - start_time), 3) AS processing_time
FROM time_process
GROUP BY machine_id;
```

## How it works

### Solution 1

1. **The two subqueries** are correlated: for each row of `a1`, they look for the start and the end of the same process on the same machine (see Notes).
2. **`SELECT DISTINCT`** keeps one row per process. Without it, each process would appear twice, once for its start row and once for its end row.

### Solution 2

1. **`Activity AS a1` and `Activity AS a2`** are two copies of the same table: `a1` plays the start row and `a2` plays the end row.
2. **The `ON`** keeps only the pairs with the same machine, the same process, `start` on the left and `end` on the right. Each process becomes exactly one row, so there is no need for `DISTINCT` (see Notes).

### Both solutions

1. **`end_time - start_time`** is the time of each process. `timestamp` is a number of seconds, so a plain subtraction works (see Notes).
2. **`GROUP BY machine_id`** with **`AVG(...)`** averages the process times of each machine, and **`ROUND(..., 3)`** rounds the average to 3 decimals.

## Result

Both solutions return the same output for the example input, matching the expected output:

| machine_id | processing_time |
|---|---|
| 0 | 0.894 |
| 1 | 0.995 |
| 2 | 1.456 |

## Notes

### 1. `timestamp` is a number, not a time

The column is a `FLOAT` with a number of seconds (0.712, 1.520), so the time of a process is a plain subtraction. `TIMEDIFF` and `TIMESTAMPDIFF` only work on `TIME`, `DATE` or `DATETIME` values. Before choosing a date function, check the column type in the schema.

### 2. Correlated subquery (Solution 1)

A subquery in the `SELECT` must return one value per row. A subquery that is not linked to the outer query (`SELECT timestamp FROM Activity WHERE activity_type = 'start'`) returns every start of the table, and MySQL fails with "Subquery returns more than 1 row". Comparing the inner columns with the outer row (`a1.process_id = a2.process_id AND a1.machine_id = a2.machine_id`) makes it return only the value of that process.

### 3. Self-join: two copies side by side (Solution 2)

A self-join puts two copies of the table side by side and keeps only the pairs that match. The conditions that a subquery would have in its `WHERE` go in the `ON`, and the `ON` can take as many as needed, joined with `AND` (or `OR`, in parentheses).

Every condition matters. Without `a1.process_id = a2.process_id`, each start pairs with every end of the same machine: the join returns 12 rows instead of 6, and machine 0 gets pairs like "start of process 1, end of process 0".

### 4. Which solution to choose

| | Solution 1: correlated subqueries | Solution 2: self-join |
|---|---|---|
| How it finds the times | Runs two subqueries for every row of `a1` | Matches the rows once, in the join |
| Extra steps | `DISTINCT` to remove the repeated processes | None: each pair is already one row |
| On large tables | Slower | Faster |
| Length | Longer | Shorter |

The self-join is the better fit here. Solution 2 also works without the CTE, with the calculation in the same `SELECT` as the join (`ROUND(AVG(a2.timestamp - a1.timestamp), 3)` and `GROUP BY a1.machine_id`). The CTE only splits it into two readable steps.

## Mistakes I made

### Solution 1

- **`DISTINCT` in the middle of the `SELECT` list:** I wrote `SELECT machine_id, DISTINCT process_id, ...`, which is a syntax error. `DISTINCT` goes right after `SELECT` and applies to the whole row.
- **Subqueries not linked to the outer row:** my first subqueries had no condition on the machine and the process, so they returned every start and every end of the table (see Notes).
- **`'start'` in both subqueries:** after linking them, the `end_time` subquery still filtered `activity_type = 'start'`, so `end_time - start_time` was always 0.
- **No rounding:** my first full version returned the average without `ROUND(..., 3)`.

### Solution 2

- **Missing the process condition:** my first join only matched `machine_id` and the activity types, so it returned 12 rows instead of 6, pairing starts and ends of different processes (see Notes).
- **Missing `AND`:** when I added `a1.process_id = a2.process_id`, I forgot the `AND` before it, which is a syntax error. Every condition in the `ON` after the first one needs `AND` (or `OR`).

## What I learned

- A subquery in the `SELECT` must return one value; to get the value of the current row, link it to the outer query (correlated subquery).
- A self-join puts two copies of the table side by side; giving each copy a role (start, end) makes the `ON` easy to write.
- The `ON` can hold several conditions, not only the key: equality, filters on one side, `BETWEEN`, `OR`.
- Check the column type before using a date function: a time stored as a number is just a subtraction.

## References

- Problem: https://leetcode.com/problems/average-time-of-process-per-machine/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
