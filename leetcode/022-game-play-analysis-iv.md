# 022 · Game Play Analysis IV

**Pattern:** Basic Aggregate Functions · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 550: Game Play Analysis IV](https://leetcode.com/problems/game-play-analysis-iv/), section "Basic Aggregate Functions" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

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

- Problem: https://leetcode.com/problems/game-play-analysis-iv/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
