# 001 · Duplicate Record Identification

**Pattern:** Deduplication · **Topic:** Window functions · **Platform:** DataVidhya · **Status:** Solved · **Date:** 2026-11-30

**Source:** [DataVidhya: Duplicate Record Identification and Removal](https://datavidhya.com/coding-problems/questionDetails/question/duplicate-record-identification/) · Pattern 1 of the video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM&t=34s) (Darshil Parmar)

## Question

A customers table has duplicate rows: the same email address was registered more than once.

Return every original row and add a flag column, `is_duplicate`, that marks outdated copies:

- Within a group of rows with the same email, the most recent row (latest `updated_at`) is kept and gets `is_duplicate = 0`. Every older row with that email gets `is_duplicate = 1`.
- If two rows of the same email have the same `updated_at`, keep the one with the lowest `customer_id`.
- Rows without an email (NULL) are always unique and get `is_duplicate = 0`.
- Every row of the original table appears exactly once in the output.

**Output columns:** `customer_id`, `email`, `name`, `phone`, `updated_at`, `is_duplicate`, ordered by `customer_id`.

## Data

```sql
CREATE TABLE customers (
  customer_id INT PRIMARY KEY,
  email       VARCHAR(255),
  name        VARCHAR(255),
  phone       VARCHAR(50),
  updated_at  DATE
);
```

Sample input (my own example, built to cover every rule):

| customer_id | email | name | phone | updated_at |
|---|---|---|---|---|
| 1 | ana@mail.com | Ana | 555-0101 | 2024-01-10 |
| 2 | ana@mail.com | Ana Souza | 555-0101 | 2024-03-05 |
| 3 | NULL | Bruno | 555-0102 | 2024-02-01 |
| 4 | eva@mail.com | Eva | 555-0105 | 2024-04-01 |
| 5 | eva@mail.com | Eva L. | 555-0105 | 2024-04-01 |

## Approach

1. Number the rows inside each email group, newest first. On a tie in `updated_at`, the lowest `customer_id` comes first. The row numbered 1 is the one to keep.
2. Rows with a NULL email, and rows numbered 1, get `is_duplicate = 0`. Every other row is a duplicate and gets 1.

## Query

```sql
WITH ranked AS (
  SELECT
    customer_id,
    email,
    name,
    phone,
    updated_at,
    ROW_NUMBER() OVER (
      PARTITION BY email
      ORDER BY updated_at DESC, customer_id ASC
    ) AS rn
  FROM customers
)

SELECT
  customer_id,
  email,
  name,
  phone,
  updated_at,
  CASE
    WHEN email IS NULL OR rn = 1 THEN 0
    ELSE 1
  END AS is_duplicate
FROM ranked
ORDER BY customer_id;
```

## How it works

1. **`PARTITION BY email`** splits the table into one window per email. All NULL emails fall into the same window, which is why the CASE checks `email IS NULL` and does not rely on `rn` alone.
2. **`ORDER BY updated_at DESC, customer_id ASC`** puts the newest row first and breaks ties with the lowest ID, as the rules ask (see Notes).
3. **`ROW_NUMBER()`** numbers the rows 1, 2, 3… inside each email, so the row to keep is the one with `rn = 1` (see Notes).
4. **The CASE** returns 0 for rows with no email and for the newest row of each email, and 1 for everything else.

## Result

| customer_id | email | name | phone | updated_at | is_duplicate |
|---|---|---|---|---|---|
| 1 | ana@mail.com | Ana | 555-0101 | 2024-01-10 | 1 |
| 2 | ana@mail.com | Ana Souza | 555-0101 | 2024-03-05 | 0 |
| 3 | NULL | Bruno | 555-0102 | 2024-02-01 | 0 |
| 4 | eva@mail.com | Eva | 555-0105 | 2024-04-01 | 0 |
| 5 | eva@mail.com | Eva L. | 555-0105 | 2024-04-01 | 1 |

- Row 1 is older than row 2, so it is the duplicate.
- Rows 4 and 5 tie on date; row 4 has the lower ID and is kept.
- Row 3 has no email and is never flagged.

## Notes

### 1. `ROW_NUMBER()`, not `RANK()`, for deduplication

When deduplicating, `ROW_NUMBER()` is a better fit than `RANK()`. `RANK()` gives the same number to rows that tie on the window's `ORDER BY`. If two rows with the same email share the latest `updated_at`, both get rank 1, both are kept, and the duplicate isn't flagged. `ROW_NUMBER()` never repeats a number, so exactly one row per email gets 1.

`ROW_NUMBER()` alone picks one of the tied rows arbitrarily, though. That's why the window also orders by `customer_id ASC`: it breaks the tie predictably and follows the rule of keeping the lowest `customer_id`.

Rows 4 and 5 (same email, same `updated_at`) in the sample input:

| Window ORDER BY | Function | Row 4 | Row 5 | Outcome |
|---|---|---|---|---|
| `updated_at DESC` | `RANK()` | 1 | 1 | Both kept: no deduplication |
| `updated_at DESC` | `ROW_NUMBER()` | 1 | 2 | One flagged, but which one is arbitrary |
| `updated_at DESC, customer_id ASC` | `ROW_NUMBER()` | 1 | 2 | Row 5 flagged, as the rules ask |

With the `customer_id` tie-breaker, `RANK()` would return the same numbers, because `customer_id` is unique. `ROW_NUMBER()` is still the safer choice whenever the `ORDER BY` columns can tie completely.

## Mistakes I made

- **`update_at` instead of `updated_at`:** I misspelled the column name in both SELECTs and in the window ORDER BY, so the query failed. Fixed by using the exact name from the table.

## What I learned

- `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)` is the standard pattern to pick one row per group: the newest, the first, the cheapest.
- `PARTITION BY` groups NULLs together, so rows "without a key" need their own rule.
- The example on the problem page shows only part of the table, so an email that looks unique there may have newer copies in the full data. Write the query from the rules, not from the sample.

## References

- Problem: https://datavidhya.com/coding-problems/questionDetails/question/duplicate-record-identification/
- Video, pattern 1 (Deduplication): https://www.youtube.com/watch?v=cGtPup-EwrM&t=34s
- PostgreSQL window functions: https://www.postgresql.org/docs/current/tutorial-window.html
