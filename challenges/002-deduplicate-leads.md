# 002 · Deduplicate leads

**Topic:** to fill after solving · **Platform:** Challenge · **Status:** Not solved · **Date:** —

**Source:** business case on a small table with made-up data, to solve in BigQuery.

## Question

A launch collected leads from several forms. The same person can sign up more than once, with the email typed in a different way, another email, or the phone in another format.

Return **one row per person**, so nobody is counted or contacted twice.

**Part 1.** Normalize the email and the phone. The phone key is its last 8 digits.

**Output columns:** `id`, `email_norm`, `phone_last8`.

**Part 2.** Keep one row per normalized email, the most recent one.

**Output columns:** `id`, `email_norm`, `phone_last8`, `created_at`.

**Part 3.** Do the same by the last 8 digits of the phone, to find people who signed up with different emails.

**Output columns:** the same as Part 2.

**Part 4.** Write the version I would deliver to the business: one row per person, with a rule for test leads, missing phones and which record survives.

**Output columns:** `id`, `email_norm`, `phone`, `created_at`.

**To decide along the way**

- What happens to a test lead such as `teste@teste`?
- What happens to a lead with no phone?
- Which record survives: the most recent or the most complete?
- When two rows share the last 8 digits, is that enough to say they are the same person?

## Data

One row per signup, as it arrived from the form. The data is made up for this challenge.

```sql
CREATE OR REPLACE TABLE sql_study.chl002_leads AS
SELECT *
FROM UNNEST([
  STRUCT(1 AS id, ' Joao@Example.com ' AS email, '(21) 99876-5432' AS phone, TIMESTAMP '2026-10-01 10:00:00' AS created_at),
  (2,  'joao@example.com',        '+55 21 998765432', TIMESTAMP '2026-10-05 09:00:00'),
  (3,  'maria@example.com',       '11 91234-5678',    TIMESTAMP '2026-10-02 08:00:00'),
  (4,  'maria.silva@example.com', '5511912345678',    TIMESTAMP '2026-10-07 15:00:00'),
  (5,  'teste@teste',             NULL,               TIMESTAMP '2026-10-03 12:00:00'),
  (6,  'joao@example.com',        '5555219987654',    TIMESTAMP '2026-10-06 11:00:00'),
  (7,  'ana@example.com',         '(31) 98765-1234',  TIMESTAMP '2026-10-04 14:00:00'),
  (8,  'ANA@example.com',         NULL,               TIMESTAMP '2026-10-08 16:00:00'),
  (9,  'carlos@example.com',      NULL,               TIMESTAMP '2026-10-06 18:00:00'),
  (10, 'sofia@example.com',       '+351 912 345 678', TIMESTAMP '2026-10-09 10:00:00')
]);
```

## Approach

_To fill after solving._

## Query

### Part 1

```sql
-- my solution
```

### Part 2

```sql
-- my solution
```

### Part 3

```sql
-- my solution
```

### Part 4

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

- BigQuery string functions: https://cloud.google.com/bigquery/docs/reference/standard-sql/string_functions
- BigQuery numbering functions: https://cloud.google.com/bigquery/docs/reference/standard-sql/numbering_functions
