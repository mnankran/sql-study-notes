# 002 · Running Total for Different Genders

**Pattern:** Running Totals · **Topic:** Window functions · **Platform:** DataVidhya · **Status:** Solved · **Date:** 2026-11-30

**Source:** [DataVidhya: Running Total for Different Genders](https://datavidhya.com/coding-problems/questionDetails/question/running-total-for-different-genders/) · Pattern 2 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=312s) (Darshil Parmar)

## Question

A game tracks points scored by players on successive days. For each gender, calculate `total` as the cumulative score through the current day, keeping the input order when several scores fall on the same day.

**Output columns:** `gender`, `day`, `total`, ordered by gender and day.

**Rules**

- Use every input row in the calculation.
- Follow the calculation, tie handling and ordering described in the problem.

## Data

```sql
CREATE TABLE scores (
  player_name  VARCHAR,
  gender       VARCHAR,
  day          INT,
  score_points INT
);
```

Example input (from the problem page):

| day | gender | player_name | score_points |
|---|---|---|---|
| 1 | F | Alice | 10 |
| 1 | M | Bob | 15 |
| 1 | M | Charlie | 12 |
| 2 | F | Diana | 20 |
| 3 | F | Eve | 15 |
| 2 | M | Frank | 18 |
| 4 | F | Grace | 25 |
| 3 | M | Henry | 22 |

Expected output:

| gender | day | total |
|---|---|---|
| F | 1 | 10 |
| F | 2 | 30 |
| F | 3 | 45 |
| F | 4 | 70 |
| M | 1 | 15 |
| M | 1 | 27 |
| M | 2 | 45 |
| M | 3 | 67 |

## Approach

1. Split the rows by gender, so each gender has its own running total.
2. Order the rows inside each gender by day. Two scores on the same day tie, so add a second column that keeps the input order.
3. Sum the points from the first row up to the current row, one row at a time.

## Query

```sql
SELECT
    gender,
    day,
    SUM(score_points) OVER (
        PARTITION BY gender
        ORDER BY day, ctid
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS total
FROM scores
ORDER BY gender, day, ctid;
```

## How it works

1. **`PARTITION BY gender`** restarts the sum for each gender.
2. **`ORDER BY day, ctid`** orders the rows by day and breaks ties with `ctid`, so scores on the same day keep the input order (see Notes).
3. **`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`** sums from the first row of the window up to the current row, one row at a time (see Notes).
4. **The final `ORDER BY`** returns the rows in the order the problem asks for.

## Result

Output for the example input, matching the expected output:

| gender | day | total |
|---|---|---|
| F | 1 | 10 |
| F | 2 | 30 |
| F | 3 | 45 |
| F | 4 | 70 |
| M | 1 | 15 |
| M | 1 | 27 |
| M | 2 | 45 |
| M | 3 | 67 |

## Notes

### 1. `ROWS` vs `RANGE` when the window's ORDER BY has ties

Use `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` when rows can tie on the window's `ORDER BY`, such as two scores on the same day. When the window has an `ORDER BY` and no frame is specified, the default frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. `RANGE` treats tied rows as peers and sums them together, so each tied row gets the same total. `ROWS` adds one row at a time.

| Frame | M, day 1 (Bob) | M, day 1 (Charlie) |
|---|---|---|
| `RANGE` (default) | 27 | 27 |
| `ROWS` | 15 | 27 |

### 2. `ctid` is a PostgreSQL workaround

`ctid` is a hidden system column in PostgreSQL that stores the physical location of each row. I used it as a workaround to keep the insertion order, because the table has no column that records it. It only exists in PostgreSQL, and it is not a reliable order: it can change after an `UPDATE` or `VACUUM FULL`. In an interview, I would ask whether there is a column that defines the order, such as an id or a timestamp. If there isn't one, I would state my assumption before using a workaround.

## Mistakes I made

- **No final `ORDER BY`:** my first version ended at `FROM scores`. The output came in the right order because the window function had already sorted the rows, but SQL does not guarantee the output order without an `ORDER BY`, and the problem asks for gender and day. Fixed by adding `ORDER BY gender, day, ctid`.

## What I learned

- A running total is `SUM() OVER (PARTITION BY ... ORDER BY ...)`.
- The order of the window and the order of the output are separate: the final result still needs its own `ORDER BY`.

## References

- PostgreSQL window function frames: https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS
- PostgreSQL system columns (`ctid`): https://www.postgresql.org/docs/current/ddl-system-columns.html
- Problem: https://datavidhya.com/coding-problems/questionDetails/question/running-total-for-different-genders/
- Video, pattern 2 (Running Totals): https://www.youtube.com/watch?v=cGtPup-EwrM&t=312s
