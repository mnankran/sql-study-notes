# 018 · Percentage of Users Attended a Contest

**Pattern:** Basic Aggregate Functions · **Topic:** Aggregation · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-02

**Source:** [LeetCode 1633: Percentage of Users Attended a Contest](https://leetcode.com/problems/percentage-of-users-attended-a-contest/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

One table lists the users of a platform and another records which users registered in which contest. For each contest, return the percentage of all users who registered in it.

**Output columns:** `contest_id`, `percentage`, ordered by `percentage` descending, then `contest_id` ascending.

**Rules**

- The percentage is over all users in `Users`.
- Round `percentage` to 2 decimal places.

## Data

```sql
CREATE TABLE Users (
  user_id   INT PRIMARY KEY,
  user_name VARCHAR
);

CREATE TABLE Register (
  contest_id INT,
  user_id    INT,
  PRIMARY KEY (contest_id, user_id)
);
```

Example input (from the problem page):

**Users**

| user_id | user_name |
|---|---|
| 6 | Alice |
| 2 | Bob |
| 7 | Alex |

**Register**

| contest_id | user_id |
|---|---|
| 215 | 6 |
| 209 | 2 |
| 208 | 2 |
| 210 | 6 |
| 208 | 6 |
| 209 | 7 |
| 209 | 6 |
| 215 | 7 |
| 208 | 7 |
| 210 | 2 |
| 207 | 2 |
| 210 | 7 |

Expected output:

| contest_id | percentage |
|---|---|
| 208 | 100.0 |
| 209 | 100.0 |
| 210 | 100.0 |
| 215 | 66.67 |
| 207 | 33.33 |

## Approach

Both solutions follow the same steps:

1. Count the users registered in each contest.
2. Divide each count by the total number of users, multiply by 100 and round to 2 decimals.
3. Order by percentage, highest first, and break ties by contest id.

They differ in step 1: Solution 1 counts in a CTE and calculates the percentage in a second query; Solution 2 counts and calculates in the same query.

## Query

### Solution 1: CTE

```sql
-- -> CTE: number of users registered in each contest
WITH cte_user_per_contest AS (
    SELECT
        contest_id,
        COUNT(user_id) AS user_per_contest
    FROM Register
    GROUP BY contest_id
)

-- -> Divide by the total number of users (subquery on Users) to get the percentage
SELECT
    contest_id,
    ROUND(user_per_contest / (SELECT COUNT(user_id) FROM Users) * 100, 2) AS percentage
FROM cte_user_per_contest
ORDER BY
    percentage DESC,
    contest_id ASC;
```

### Solution 2: no CTE (recommended, not mine)

I did not write this one. It is another solution I found, and I documented it here.

```sql
-- Count per contest and divide by the total number of users in the same query
SELECT
    contest_id,
    ROUND(COUNT(user_id) * 100 / (SELECT COUNT(*) FROM Users), 2) AS percentage
FROM Register
GROUP BY contest_id
ORDER BY
    percentage DESC,
    contest_id;
```

## How it works

### Solution 1

1. **The CTE** groups `Register` by `contest_id` and counts the users of each contest: 3 for 208, 209 and 210, 2 for 215, and 1 for 207.
2. **`/ ... * 100`** turns each count into a percentage: 2 / 3 * 100 = 66.666..., and **`ROUND(..., 2)`** gives 66.67.

### Solution 2

1. **`GROUP BY contest_id`** lets the `SELECT` use `COUNT(user_id)` directly inside the calculation, so there is no need for a CTE.
2. **`* 100` comes before the division:** 2 * 100 / 3 = 66.666..., rounded to 66.67. In MySQL the order makes no difference, but in databases that truncate integer division (PostgreSQL, SQL Server, SQLite), `2 / 3 * 100` gives 0 and `2 * 100 / 3` gives 66. To keep the decimals there too, use `100.0`.
3. **`contest_id` has no `ASC`**, because ascending is the default in `ORDER BY`.

### Both solutions

1. **`(SELECT COUNT(...) FROM Users)`** is a subquery that returns a single value, the total number of users (3). It is the same for every row, so it can sit inside the calculation like a constant, and the database runs it only once.
2. **`ORDER BY percentage DESC, contest_id`** sorts by percentage, and contests 208, 209 and 210, tied at 100, come out in id order. It uses the alias `percentage` instead of repeating the calculation (see Notes).

## Result

Both solutions return the same output for the example input, matching the expected output:

| contest_id | percentage |
|---|---|
| 208 | 100.00 |
| 209 | 100.00 |
| 210 | 100.00 |
| 215 | 66.67 |
| 207 | 33.33 |

## Notes

### 1. When I can use an alias, and when I can't

An alias is the name given with `AS` in the `SELECT`, like `percentage` here. Whether I can use it depends on the clause, because the database does not run a query in the order it is written. It runs it in this order:

1. `FROM` and `JOIN`
2. `WHERE`
3. `GROUP BY`
4. `HAVING`
5. `SELECT`, which is where the alias is created
6. `ORDER BY`
7. `LIMIT`

The alias only exists after step 5. `ORDER BY` runs after it, so it can use `percentage`. The clauses that run before it do not know the name yet. In the databases I use (MySQL, PostgreSQL, SQL Server and BigQuery):

| Where I use the alias | Works? |
|---|---|
| `ORDER BY` | Yes, in all four |
| `WHERE` | No, in all four |
| Another column of the same `SELECT` | No, in all four |
| `GROUP BY` | Depends: yes in MySQL, PostgreSQL and BigQuery, no in SQL Server |
| `HAVING` | Depends: yes in MySQL, no in PostgreSQL and SQL Server |

So `WHERE percentage > 50` fails, and I have to repeat the calculation or put the query in a CTE and filter on the CTE. In `GROUP BY` and `HAVING` the alias works only because some databases add that as an extra. By the order above it shouldn't, so I shouldn't count on it when I switch databases.

## Mistakes I made

_None._

## What I learned

- A subquery that returns a single value can be used inside a calculation, for example as the total in a percentage.
- Before dividing, check which table holds the total the question asks for.
- `ORDER BY` takes a comma-separated list of columns.
- An alias from the `SELECT` can always be used in `ORDER BY`, not in `WHERE` (see Notes).

## References

- Problem: https://leetcode.com/problems/percentage-of-users-attended-a-contest/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
