# 022 · Game Play Analysis IV

**Pattern:** Basic Aggregate Functions · **Topic:** Window functions · **Platform:** LeetCode · **Status:** Solved · **Date:** 2026-12-04

**Source:** [LeetCode 550: Game Play Analysis IV](https://leetcode.com/problems/game-play-analysis-iv/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

Each row records a day a player logged in to a game. Return the fraction of players who logged in again on the day right after their first login.

**Output columns:** `fraction`, a single row.

**Rules**

- The fraction is the number of players who logged in on the day after their first login, divided by the total number of players.
- Round `fraction` to 2 decimal places.

## Data

```sql
CREATE TABLE Activity (
  player_id    INT,
  device_id    INT,
  event_date   DATE,
  games_played INT,
  PRIMARY KEY (player_id, event_date)
);
```

Example input (from the problem page):

**Activity**

| player_id | device_id | event_date | games_played |
|---|---|---|---|
| 1 | 2 | 2016-03-01 | 5 |
| 1 | 2 | 2016-03-02 | 6 |
| 2 | 3 | 2017-06-25 | 1 |
| 3 | 1 | 2016-03-02 | 0 |
| 3 | 4 | 2018-07-03 | 5 |

Expected output:

| fraction |
|---|
| 0.33 |

## Approach

Both solutions follow the same steps:

1. Next to each login, bring the date of the player's first login.
2. Calculate how many days each login is after that first login.
3. Count the players with a login exactly 1 day after the first one, divide by the total number of players and round to 2 decimals.

They differ in steps 1 and 2: Solution 1 does them in two CTEs; Solution 2 does them in one, with the window function inside `DATEDIFF`.

## Query

### Solution 1: two CTEs

```sql
-- -> MIN OVER: date of each player's first login, on every row of the player
WITH cte_first_login AS (
    SELECT
        *,
        MIN(event_date) OVER (PARTITION BY player_id) AS first_login
    FROM Activity
),

-- -> DATEDIFF: days between each login and the first one
cte_login_difference AS (
    SELECT
        *,
        DATEDIFF(event_date, first_login) AS login_difference
    FROM cte_first_login
)

-- -> Players back on the day after their first login, over all players
SELECT
    ROUND(COUNT(CASE WHEN login_difference = 1 THEN 1 END) / COUNT(DISTINCT player_id), 2) AS fraction
FROM cte_login_difference;
```

### Solution 2: one CTE

```sql
-- -> Days between each login and the player's first login, in one step
WITH cte_login_difference AS (
    SELECT
        *,
        DATEDIFF(event_date, MIN(event_date) OVER (PARTITION BY player_id)) AS login_difference
    FROM Activity
)

-- -> Players back on the day after their first login, over all players
SELECT
    ROUND(COUNT(CASE WHEN login_difference = 1 THEN 1 END) / COUNT(DISTINCT player_id), 2) AS fraction
FROM cte_login_difference;
```

## How it works

### Solution 1

1. **`MIN(event_date) OVER (PARTITION BY player_id)`** writes each player's first login on all of their rows, without grouping them, as the column `first_login`.
2. **`DATEDIFF(event_date, first_login)`**, in the second CTE, gives the days between each login and the first one.

### Solution 2

1. **`DATEDIFF(event_date, MIN(event_date) OVER (PARTITION BY player_id))`** does both steps in one line. A window function can be used inside another expression in the `SELECT`, so there is no need for a separate CTE to calculate the first login before the difference.

### Both solutions

1. **`login_difference`** is 0 for the first login itself and 1 for a login on the next day:

   | player_id | event_date | first login | login_difference |
   |---|---|---|---|
   | 1 | 2016-03-01 | 2016-03-01 | 0 |
   | 1 | 2016-03-02 | 2016-03-01 | 1 |
   | 2 | 2017-06-25 | 2017-06-25 | 0 |
   | 3 | 2016-03-02 | 2016-03-02 | 0 |
   | 3 | 2018-07-03 | 2016-03-02 | 853 |

2. **`COUNT(CASE WHEN login_difference = 1 THEN 1 END)`** counts the players who came back the next day: only player 1. Each player has at most one row with a difference of 1, because the table has one row per player and date (its primary key), so no player is counted twice.
3. **`COUNT(DISTINCT player_id)`** counts all players: 3. The fraction is 1 / 3 = 0.33.

## Result

Both solutions return the same output for the example input, matching the expected output:

| fraction |
|---|
| 0.33 |

## Notes

### 1. Compare with the first login, not with the previous one

"The day after their first login" is a fixed date for each player. Comparing each login with the previous one (`LAG`) finds any two days in a row, which is a different question. I tested both with two cases the example does not cover:

| Case | Expected | With `LAG` | With `MIN OVER` |
|---|---|---|---|
| Example | 0.33 | 0.33 | 0.33 |
| A 4th player logs in on days 1, 5 and 6 | 0.25 | 0.50 | 0.25 |
| Player 1 logs in 3 days in a row; player 2 only once | 0.50 | 1.00 | 0.50 |

With `LAG`, the 4th player counts because days 5 and 6 are in a row, although that player did not come back on day 2; and player 1 counts twice, for days 1→2 and 2→3.

## Mistakes I made

- **Previous login instead of the first:** my first version calculated the difference with `LAG(event_date)`, so it compared each login with the one before it. It matched the example but failed the other cases (see Notes).

## What I learned

- An aggregate such as `MIN` used as a window function puts the group's value on every row, which makes it easy to compare each row with it.
- Read exactly which date the question compares with: "the day after the first login" is not the same as "two days in a row".
- An example that passes is not proof: test cases that the example does not cover.

## References

- Problem: https://leetcode.com/problems/game-play-analysis-iv/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
