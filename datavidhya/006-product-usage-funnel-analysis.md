# 006 · Product Usage Funnel Analysis

**Pattern:** Funnel Analysis · **Topic:** to fill after solving · **Platform:** DataVidhya · **Status:** Not solved · **Date:** —

**Source:** [DataVidhya: Product Usage Funnel Analysis](https://datavidhya.com/coding-problems/questionDetails/question/product-usage-funnel-analysis/) · Pattern 6 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=1393s) (Darshil Parmar)

## Question

Slack wants an adoption funnel that shows how many users reach each stage of the product journey and where they drop off. Every registered user starts at `signup`. A user reaches:

- `activate` with at least one logged event;
- `engage` with 5 or more logged events;
- `convert` with at least one event of type `purchase`.

Each stage is counted independently across the full user base. Return one row per stage:

- `users_count`: the number of users at that stage;
- `conversion_from_prev`: that count as a percentage of the previous stage (0.0 for `signup`);
- `cumulative_conversion`: that count as a percentage of the `signup` count.

**Output columns:** `funnel_stage`, `users_count`, `conversion_from_prev`, `cumulative_conversion`, in stage order: signup, activate, engage, convert.

**Rules**

- Each stage counts distinct users independently across all registered users.
- Percentages are rounded to 2 decimals; `conversion_from_prev` is 0.0 for signup.
- Rows are ordered signup, activate, engage, convert.

## Data

```sql
CREATE TABLE events (
  event_id   VARCHAR,
  user_id    VARCHAR,
  event_type VARCHAR,
  event_date DATE
);

CREATE TABLE users (
  user_id     VARCHAR,
  signup_date DATE
);
```

Example input (from the problem page):

`events`

| event_id | user_id | event_type | event_date |
|---|---|---|---|
| E001 | U001 | login | 2024-01-02 |
| E002 | U001 | view | 2024-01-05 |
| E003 | U001 | view | 2024-01-08 |
| E004 | U001 | view | 2024-01-12 |
| E005 | U001 | purchase | 2024-01-20 |
| E006 | U002 | login | 2024-01-03 |
| E007 | U002 | view | 2024-01-06 |
| E008 | U002 | view | 2024-01-08 |
| E009 | U002 | view | 2024-01-10 |
| E010 | U002 | view | 2024-01-12 |
| E011 | U003 | purchase | 2024-01-07 |

`users`

| user_id | signup_date |
|---|---|
| U001 | 2024-01-01 |
| U002 | 2024-01-02 |
| U003 | 2024-01-03 |
| U004 | 2024-01-05 |

Expected output:

| funnel_stage | users_count | conversion_from_prev | cumulative_conversion |
|---|---|---|---|
| signup | 4 | 0.0 | 100.00 |
| activate | 3 | 75.00 | 75.00 |
| engage | 2 | 66.67 | 50.00 |
| convert | 2 | 100.00 | 50.00 |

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

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/product-usage-funnel-analysis/
- Video, pattern 6 (Funnel Analysis): https://www.youtube.com/watch?v=cGtPup-EwrM&t=1393s
