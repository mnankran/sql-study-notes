# 012 · Students and Examinations

**Pattern:** Basic Joins · **Topic:** Joins · **Platform:** LeetCode · **Status:** Solved, to review · **Date:** 2026-12-01

**Source:** [LeetCode 1280: Students and Examinations](https://leetcode.com/problems/students-and-examinations/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Solved in MySQL, the dialect LeetCode uses for this problem.

## Question

A school has a list of students, a list of subjects and a log of exam attendances. Every student takes every subject. Return how many times each student attended the exam of each subject, including the pairs with zero attendances.

**Output columns:** `student_id`, `student_name`, `subject_name`, `attended_exams`, ordered by `student_id`, then `subject_name`.

**Rules**

- Every student-subject pair appears in the output, even with 0 exams.
- `Examinations` has no primary key and may have duplicate rows; each row is one attendance.

## Data

```sql
CREATE TABLE Students (
  student_id   INT PRIMARY KEY,
  student_name VARCHAR
);

CREATE TABLE Subjects (
  subject_name VARCHAR PRIMARY KEY
);

CREATE TABLE Examinations (
  student_id   INT,
  subject_name VARCHAR
);
```

Example input (from the problem page):

**Students**

| student_id | student_name |
|---|---|
| 1 | Alice |
| 2 | Bob |
| 13 | John |
| 6 | Alex |

**Subjects**

| subject_name |
|---|
| Math |
| Physics |
| Programming |

**Examinations**

| student_id | subject_name |
|---|---|
| 1 | Math |
| 1 | Physics |
| 1 | Programming |
| 2 | Programming |
| 1 | Physics |
| 1 | Math |
| 13 | Math |
| 13 | Programming |
| 13 | Physics |
| 2 | Math |
| 1 | Math |

Expected output:

| student_id | student_name | subject_name | attended_exams |
|---|---|---|---|
| 1 | Alice | Math | 3 |
| 1 | Alice | Physics | 2 |
| 1 | Alice | Programming | 1 |
| 2 | Bob | Math | 1 |
| 2 | Bob | Physics | 0 |
| 2 | Bob | Programming | 1 |
| 6 | Alex | Math | 0 |
| 6 | Alex | Physics | 0 |
| 6 | Alex | Programming | 0 |
| 13 | John | Math | 1 |
| 13 | John | Physics | 1 |
| 13 | John | Programming | 1 |

## Approach

1. Build every student-subject pair, even the ones with no exam.
2. Attach the exams of each pair.
3. Count the exams per pair, with 0 for the pairs that have none.

## Query

```sql
-- -> CROSS JOIN: every student with every subject (all the pairs)
-- -> LEFT JOIN: attach the exams of each pair, keeping the pairs with none
-- -> COUNT(e.subject_name): count only the exams, so a pair with none gets 0
SELECT
    s.student_id,
    s.student_name,
    su.subject_name,
    COUNT(e.subject_name) AS attended_exams
FROM Students AS s
CROSS JOIN Subjects AS su
LEFT JOIN Examinations AS e
    ON  s.student_id = e.student_id
    AND su.subject_name = e.subject_name
GROUP BY
    s.student_id,
    s.student_name,
    su.subject_name
ORDER BY
    s.student_id,
    su.subject_name;
```

## How it works

1. **`CROSS JOIN Subjects`** pairs every student with every subject: 4 students × 3 subjects = 12 rows (see Notes).
2. **`LEFT JOIN Examinations`** attaches the exams of each pair. The `ON` needs both conditions: the same student and the same subject as the pair. A pair with no exam is kept, with NULL in the columns of `Examinations`. A pair with several exams becomes several rows.
3. **`GROUP BY`** brings each pair back to one row, and **`COUNT(e.subject_name)`** counts its exams. It skips the NULLs, so a pair with no exam gets 0 (see Notes).
4. **`ORDER BY s.student_id, su.subject_name`** sorts the result as the problem asks.

## Result

Output for the example input, matching the expected output:

| student_id | student_name | subject_name | attended_exams |
|---|---|---|---|
| 1 | Alice | Math | 3 |
| 1 | Alice | Physics | 2 |
| 1 | Alice | Programming | 1 |
| 2 | Bob | Math | 1 |
| 2 | Bob | Physics | 0 |
| 2 | Bob | Programming | 1 |
| 6 | Alex | Math | 0 |
| 6 | Alex | Physics | 0 |
| 6 | Alex | Programming | 0 |
| 13 | John | Math | 1 |
| 13 | John | Physics | 1 |
| 13 | John | Programming | 1 |

## Notes

### 1. `CROSS JOIN` returns every combination

A `CROSS JOIN` has no `ON`: it pairs every row of one table with every row of the other, so the result has (rows of A) × (rows of B) rows. Here it builds the full list of student-subject pairs. Without it, a pair with no exam (Alex and Math, Bob and Physics) would not exist in any table, and the query could not return it with 0.

### 2. `COUNT(column)` skips NULLs

`COUNT(*)` counts rows, and `COUNT(column)` counts only the rows where that column is not NULL. After the `LEFT JOIN`, a pair with no exam is still one row, but its `Examinations` columns are NULL. To get 0 for that pair, the count must use a column of `Examinations`, the right table of the `LEFT JOIN`. A column of `Students` or `Subjects` is never NULL here, so counting it gives 1 for a pair with no exam, the same as `COUNT(*)`.

## Mistakes I made

- **Counting the wrong table:** my first version used `COUNT(su.subject_name)`. `su` comes from the `CROSS JOIN`, so it has a value in every pair, and the pairs with no exam got 1 instead of 0 (see Notes). Counting `e.subject_name` fixed it.

## What I learned

- `CROSS JOIN` builds every combination of two tables, which is the way to list pairs that may have no data yet.
- `CROSS JOIN` + `LEFT JOIN` + `COUNT` of a right-table column returns every combination with its count, including the zeros.
- `COUNT(column)` skips NULLs; after a `LEFT JOIN`, count a column of the right table to get 0 for the rows with no match.

## References

- Problem: https://leetcode.com/problems/students-and-examinations/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
