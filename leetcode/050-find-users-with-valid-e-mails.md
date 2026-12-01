# 050 · Find Users With Valid E-Mails

**Pattern:** Advanced String Functions / Regex / Clause · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1517: Find Users With Valid E-Mails](https://leetcode.com/problems/find-users-with-valid-e-mails/), section "Advanced String Functions / Regex / Clause" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

A website stores each user's email, and some emails are invalid. Return the users with a valid email.

**Output columns:** `user_id`, `name`, `mail`, in any order.

**Rules**

- A valid email is a prefix followed by the domain.
- The prefix starts with a letter and can only have letters (upper or lower case), digits, underscore `_`, period `.` and dash `-`.
- The domain must be exactly `@leetcode.com`, in lowercase.

## Data

```sql
CREATE TABLE Users (
  user_id INT PRIMARY KEY,
  name    VARCHAR,
  mail    VARCHAR
);
```

Example input (from the problem page):

**Users**

| user_id | name | mail |
|---|---|---|
| 1 | Winston | winston@leetcode.com |
| 2 | Jonathan | jonathanisgreat |
| 3 | Annabelle | bella-@leetcode.com |
| 4 | Sally | sally.come@leetcode.com |
| 5 | Marwan | quarz#2020@leetcode.com |
| 6 | David | david69@gmail.com |
| 7 | Shapiro | .shapo@leetcode.com |

Expected output:

| user_id | name | mail |
|---|---|---|
| 1 | Winston | winston@leetcode.com |
| 3 | Annabelle | bella-@leetcode.com |
| 4 | Sally | sally.come@leetcode.com |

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

- Problem: https://leetcode.com/problems/find-users-with-valid-e-mails/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
