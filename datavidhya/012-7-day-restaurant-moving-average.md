# 012 · 7-Day Restaurant Moving Average

**Pattern:** Moving Averages · **Topic:** to fill after solving · **Platform:** DataVidhya · **Status:** Not solved · **Date:** —

**Source:** [DataVidhya: 7-Day Restaurant Moving Average](https://datavidhya.com/coding-problems/questionDetails/question/window-functions-7day-restaurant-moving-avg/) · Pattern 12 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=2926s) (Darshil Parmar)

## Question

First total all restaurant visit amounts for each date. Starting with the seventh available date, return the date, that date's `daily_total` and `avg_amount`: the average of the daily totals for that date and the six preceding dates, rounded to 2 decimals.

**Output columns:** `visit_date`, `daily_total`, `avg_amount`, ordered by `visit_date`.

**Rules**

- Only dates from the seventh one onwards are returned, when 7 days are available for the average.
- Round to the precision shown in the expected output.

## Data

```sql
CREATE TABLE customer_visits (
  customer_id INT,
  visit_date  DATE,
  amount      INT
);
```

Example input (from the problem page):

| amount | visit_date | customer_id |
|---|---|---|
| 50 | 2024-01-01 | 1 |
| 60 | 2024-01-02 | 1 |
| 70 | 2024-01-03 | 1 |
| 90 | 2024-01-04 | 2 |
| 85 | 2024-01-05 | 3 |
| 100 | 2024-01-06 | 1 |
| 95 | 2024-01-07 | 2 |

Expected output:

| visit_date | daily_total | avg_amount |
|---|---|---|
| 2024-01-07 | 95 | 78.57 |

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

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/window-functions-7day-restaurant-moving-avg/
- Video, pattern 12 (Moving Averages): https://www.youtube.com/watch?v=cGtPup-EwrM&t=2926s
