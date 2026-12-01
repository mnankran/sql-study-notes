# 023 · Number of Unique Subjects Taught by Each Teacher

**Pattern:** Sorting and Grouping · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 2356: Number of Unique Subjects Taught by Each Teacher](https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/), section "Sorting and Grouping" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

## Question

Each row says that a teacher teaches a subject in a department. The same subject can appear in more than one department. Return how many different subjects each teacher teaches.

**Output columns:** `teacher_id`, `cnt`, in any order.

**Rules**

- A subject taught in two departments counts once.

## Data

```sql
CREATE TABLE Teacher (
  teacher_id INT,
  subject_id INT,
  dept_id    INT,
  PRIMARY KEY (subject_id, dept_id)
);
```

Example input (from the problem page):

**Teacher**

| teacher_id | subject_id | dept_id |
|---|---|---|
| 1 | 2 | 3 |
| 1 | 2 | 4 |
| 1 | 3 | 3 |
| 2 | 1 | 1 |
| 2 | 2 | 1 |
| 2 | 3 | 1 |
| 2 | 4 | 1 |

Expected output:

| teacher_id | cnt |
|---|---|
| 1 | 2 |
| 2 | 4 |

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

- Problem: https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
