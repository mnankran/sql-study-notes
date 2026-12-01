# 012 · Students and Examinations

**Pattern:** Basic Joins · **Topic:** to fill after solving · **Platform:** LeetCode · **Status:** Not solved · **Date:** —

**Source:** [LeetCode 1280: Students and Examinations](https://leetcode.com/problems/students-and-examinations/), section "Basic Joins" of the [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. LeetCode runs it in MySQL.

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

- Problem: https://leetcode.com/problems/students-and-examinations/
- LeetCode Top SQL 50 study plan: https://leetcode.com/studyplan/top-sql-50/
