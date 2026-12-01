# 035 · Last Person to Fit in the Bus

**Pattern:** Advanced Select and Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1204: Last Person to Fit in the Bus](https://leetcode.com/problems/last-person-to-fit-in-the-bus/), section "Advanced Select and Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

People wait in a queue to board a bus, one per turn. The bus holds at most 1000 kg. Return the name of the last person who can board without the total weight going over the limit.

**Output columns:** `person_name`, a single row.

**Rules**

- `turn` sets the boarding order, from 1 to n.
- The first person always fits.
- A total of exactly 1000 kg is still allowed.

## Data

```sql
CREATE TABLE Queue (
  person_id   INT PRIMARY KEY,
  person_name VARCHAR,
  weight      INT,
  turn        INT
);
```

Example input (from the problem page):

**Queue**

| person_id | person_name | weight | turn |
|---|---|---|---|
| 5 | Alice | 250 | 1 |
| 4 | Bob | 175 | 5 |
| 3 | Alex | 350 | 2 |
| 6 | John Cena | 400 | 3 |
| 1 | Winston | 500 | 6 |
| 2 | Marie | 200 | 4 |

Expected output:

| person_name |
|---|
| John Cena |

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

- Problem: https://leetcode.com/problems/last-person-to-fit-in-the-bus/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
