# SQL Study Notes

Queries I write while studying SQL, each one documented with the problem it solves, my approach, the final query, the mistakes I made on the way and what I learned.

## Folders

Each folder holds the problems from one source, with its own numbering.

| Folder | What is inside |
|---|---|
| [`datavidhya/`](datavidhya/) | The 12 SQL patterns from Darshil Parmar's video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM), practiced on [DataVidhya](https://datavidhya.com), plus my own variants of them. |
| [`leetcode/`](leetcode/) | The 50 problems of LeetCode's [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan, numbered in the plan's order and solved in MySQL. The pattern is the plan's section. From 051 on, extra LeetCode problems outside the plan, with the pattern "(extra)". |
| [`ga4/`](ga4/) | My own questions, practice questions and study plan tasks on the public GA4 sample dataset in BigQuery (`bigquery-public-data.ga4_obfuscated_sample_ecommerce`), the same data behind my portfolio project [lead-to-revenue](https://github.com/mnankran/lead-to-revenue). |
| [`challenges/`](challenges/) | Business questions on small tables with made-up data, where the answer depends on how the rule is defined. |

## By topic

Every solved problem grouped by its topic (the main type of SQL function used), whatever the platform.

### Aggregation

| Exercise | Platform | Pattern | Date solved |
|---|---|---|---|
| [013 · Managers with at Least 5 Direct Reports](leetcode/013-managers-with-at-least-5-direct-reports.md) | LeetCode | Basic Joins | 2026-12-01 |
| [014 · Confirmation Rate](leetcode/014-confirmation-rate.md) | LeetCode | Basic Joins | 2026-12-01 |
| [016 · Average Selling Price](leetcode/016-average-selling-price.md) | LeetCode | Basic Aggregate Functions | 2026-12-01 |
| [017 · Project Employees I](leetcode/017-project-employees-i.md) | LeetCode | Basic Aggregate Functions | 2026-12-01 |
| [018 · Percentage of Users Attended a Contest](leetcode/018-percentage-of-users-attended-a-contest.md) | LeetCode | Basic Aggregate Functions | 2026-12-02 |
| [019 · Queries Quality and Percentage](leetcode/019-queries-quality-and-percentage.md) | LeetCode | Basic Aggregate Functions | 2026-12-02 |
| [020 · Monthly Transactions I](leetcode/020-monthly-transactions-i.md) | LeetCode | Basic Aggregate Functions | 2026-12-02 |
| [002 · Events per day](ga4/002-events-per-day.md) | Study plan task | — | 2026-12-02 |
| [003 · Sessions per channel](ga4/003-sessions-per-channel.md) | Study plan task | — | 2026-12-03 |
| [005 · E-commerce funnel by channel](ga4/005-ecommerce-funnel-by-channel.md) | Study plan task | — | 2026-12-07 |

### Filtering

| Exercise | Platform | Pattern | Date solved |
|---|---|---|---|
| [001 · Recyclable and Low Fat Products](leetcode/001-recyclable-and-low-fat-products.md) | LeetCode | Select | 2026-11-30 |
| [002 · Find Customer Referee](leetcode/002-find-customer-referee.md) | LeetCode | Select | 2026-11-30 |
| [003 · Big Countries](leetcode/003-big-countries.md) | LeetCode | Select | 2026-12-01 |
| [015 · Not Boring Movies](leetcode/015-not-boring-movies.md) | LeetCode | Basic Aggregate Functions | 2026-12-01 |

### Joins

| Exercise | Platform | Pattern | Date solved |
|---|---|---|---|
| [006 · Replace Employee ID With The Unique Identifier](leetcode/006-replace-employee-id-with-the-unique-identifier.md) | LeetCode | Basic Joins | 2026-12-01 |
| [007 · Product Sales Analysis I](leetcode/007-product-sales-analysis-i.md) | LeetCode | Basic Joins | 2026-12-01 |
| [008 · Customer Who Visited but Did Not Make Any Transactions](leetcode/008-customer-who-visited-but-did-not-make-any-transactions.md) | LeetCode | Basic Joins | 2026-12-01 |
| [009 · Rising Temperature](leetcode/009-rising-temperature.md) | LeetCode | Basic Joins | 2026-11-30 |
| [011 · Employee Bonus](leetcode/011-employee-bonus.md) | LeetCode | Basic Joins | 2026-12-01 |
| [012 · Students and Examinations](leetcode/012-students-and-examinations.md) | LeetCode | Basic Joins | 2026-12-01 |

### Performance

| Exercise | Platform | Pattern | Date solved |
|---|---|---|---|
| [006 · BigQuery cost: partitioning and clustering](ga4/006-bigquery-cost-partitioning-clustering.md) | Study plan task | — | 2026-12-07 |

### Query Basics

| Exercise | Platform | Pattern | Date solved |
|---|---|---|---|
| [004 · Article Views I](leetcode/004-article-views-i.md) | LeetCode | Select | 2026-12-01 |

### Subqueries & CTEs

| Exercise | Platform | Pattern | Date solved |
|---|---|---|---|
| [010 · Average Time of Process per Machine](leetcode/010-average-time-of-process-per-machine.md) | LeetCode | Basic Joins | 2026-12-01 |

### Text functions

| Exercise | Platform | Pattern | Date solved |
|---|---|---|---|
| [005 · Invalid Tweets](leetcode/005-invalid-tweets.md) | LeetCode | Select | 2026-12-01 |
| [001 · Extract the domain from a URL](ga4/001-extract-domain-from-url.md) | Own question | — | 2026-11-23 |

### Window functions

| Exercise | Platform | Pattern | Date solved |
|---|---|---|---|
| [001 · Duplicate Record Identification](datavidhya/001-duplicate-record-identification.md) | DataVidhya | Deduplication | 2026-11-30 |
| [002 · Running Total for Different Genders](datavidhya/002-running-total-for-different-genders.md) | DataVidhya | Running Totals | 2026-11-30 |
| [003 · Annual Host Growth Rate (YoY)](datavidhya/003-annual-host-growth-rate.md) | DataVidhya | MoM & YoY Growth | 2026-11-30 |
| [003.1 · Annual Host Growth Rate (YoY), calendar-year variant](datavidhya/003.1-annual-host-growth-rate-calendar-year.md) | DataVidhya (my variant) | MoM & YoY Growth | 2026-11-30 |
| [004 · Consecutive Login Days (3+ Streaks)](datavidhya/004-consecutive-login-streaks.md) | DataVidhya | Gaps and Islands | 2026-11-30 |
| [022 · Game Play Analysis IV](leetcode/022-game-play-analysis-iv.md) | LeetCode | Basic Aggregate Functions | 2026-12-04 |
| [033 · Consecutive Numbers](leetcode/033-consecutive-numbers.md) | LeetCode | Advanced Select and Joins | 2026-12-04 |
| [034 · Product Price at a Given Date](leetcode/034-product-price-at-a-given-date.md) | LeetCode | Advanced Select and Joins | 2026-12-16 |
| [035 · Last Person to Fit in the Bus](leetcode/035-last-person-to-fit-in-the-bus.md) | LeetCode | Advanced Select and Joins | 2026-12-16 |
| [039 · Movie Rating](leetcode/039-movie-rating.md) | LeetCode | Subqueries | 2026-12-16 |
| [040 · Restaurant Growth](leetcode/040-restaurant-growth.md) | LeetCode | Subqueries | 2026-12-17 |
| [043 · Department Top Three Salaries](leetcode/043-department-top-three-salaries.md) | LeetCode | Subqueries | 2026-12-17 |
| [046 · Delete Duplicate Emails](leetcode/046-delete-duplicate-emails.md) | LeetCode | Advanced String Functions / Regex / Clause | 2026-12-17 |
| [051 · Rank Scores](leetcode/051-rank-scores.md) | LeetCode | Window Functions (extra) | 2026-12-04 |
| [052 · Department Highest Salary](leetcode/052-department-highest-salary.md) | LeetCode | Window Functions (extra) | 2026-12-04 |
| [001 · Top 3 campaigns to renew](challenges/001-top-3-campaigns-to-renew.md) | Challenge | — | 2026-12-30 |

**Not solved yet:** 8 in DataVidhya, 22 in LeetCode, 4 in GA4, 1 in Challenges. The topic is set after solving, so each problem moves here once it is done. See the index by folder below.

## To review

Solved problems I still need to go back to.

| Exercise | Platform | Topic |
|---|---|---|
| [003.1 · Annual Host Growth Rate (YoY), calendar-year variant](datavidhya/003.1-annual-host-growth-rate-calendar-year.md) | DataVidhya (my variant) | Window functions |
| [004 · Consecutive Login Days (3+ Streaks)](datavidhya/004-consecutive-login-streaks.md) | DataVidhya | Window functions |
| [009 · Rising Temperature](leetcode/009-rising-temperature.md) | LeetCode | Joins |
| [010 · Average Time of Process per Machine](leetcode/010-average-time-of-process-per-machine.md) | LeetCode | Subqueries & CTEs |
| [012 · Students and Examinations](leetcode/012-students-and-examinations.md) | LeetCode | Joins |

## Index by folder

### DataVidhya

| # | Exercise | Pattern | Topic | Status | Date solved |
|---|---|---|---|---|---|
| 001 | [Duplicate Record Identification](datavidhya/001-duplicate-record-identification.md) | Deduplication | Window functions | Solved | 2026-11-30 |
| 002 | [Running Total for Different Genders](datavidhya/002-running-total-for-different-genders.md) | Running Totals | Window functions | Solved | 2026-11-30 |
| 003 | [Annual Host Growth Rate (YoY)](datavidhya/003-annual-host-growth-rate.md) | MoM & YoY Growth | Window functions | Solved | 2026-11-30 |
| 003.1 | [Annual Host Growth Rate (YoY), calendar-year variant](datavidhya/003.1-annual-host-growth-rate-calendar-year.md) | MoM & YoY Growth | Window functions | Solved, to review | 2026-11-30 |
| 004 | [Consecutive Login Days (3+ Streaks)](datavidhya/004-consecutive-login-streaks.md) | Gaps and Islands | Window functions | Solved, to review | 2026-11-30 |
| 005 | [Event Sessionization with Time Gaps](datavidhya/005-event-sessionization-time-gaps.md) | Sessionization | — | Not solved | — |
| 006 | [Product Usage Funnel Analysis](datavidhya/006-product-usage-funnel-analysis.md) | Funnel Analysis | — | Not solved | — |
| 007 | [Monthly Cohort Retention Analysis](datavidhya/007-monthly-cohort-retention.md) | Retention Cohorts | — | Not solved | — |
| 008 | [Get Top N Records per Group](datavidhya/008-top-n-records-per-group.md) | Top-N per Group | — | Not solved | — |
| 009 | [Pivot Sales by Region](datavidhya/009-pivot-sales-by-region.md) | Pivot / Cross-tab | — | Not solved | — |
| 010 | [Employees Earning More Than Their Manager](datavidhya/010-employees-earning-more-than-manager.md) | Self-Joins | — | Not solved | — |
| 011 | [All People Report to the Given Manager](datavidhya/011-all-people-report-to-the-given-manager.md) | Hierarchy Traversal | — | Not solved | — |
| 012 | [7-Day Restaurant Moving Average](datavidhya/012-7-day-restaurant-moving-average.md) | Moving Averages | — | Not solved | — |

### LeetCode

| # | Exercise | Section | Topic | Status | Date solved |
|---|---|---|---|---|---|
| 001 | [Recyclable and Low Fat Products](leetcode/001-recyclable-and-low-fat-products.md) | Select | Filtering | Solved | 2026-11-30 |
| 002 | [Find Customer Referee](leetcode/002-find-customer-referee.md) | Select | Filtering | Solved | 2026-11-30 |
| 003 | [Big Countries](leetcode/003-big-countries.md) | Select | Filtering | Solved | 2026-12-01 |
| 004 | [Article Views I](leetcode/004-article-views-i.md) | Select | Query Basics | Solved | 2026-12-01 |
| 005 | [Invalid Tweets](leetcode/005-invalid-tweets.md) | Select | Text functions | Solved | 2026-12-01 |
| 006 | [Replace Employee ID With The Unique Identifier](leetcode/006-replace-employee-id-with-the-unique-identifier.md) | Basic Joins | Joins | Solved | 2026-12-01 |
| 007 | [Product Sales Analysis I](leetcode/007-product-sales-analysis-i.md) | Basic Joins | Joins | Solved | 2026-12-01 |
| 008 | [Customer Who Visited but Did Not Make Any Transactions](leetcode/008-customer-who-visited-but-did-not-make-any-transactions.md) | Basic Joins | Joins | Solved | 2026-12-01 |
| 009 | [Rising Temperature](leetcode/009-rising-temperature.md) | Basic Joins | Joins | Solved, to review | 2026-11-30 |
| 010 | [Average Time of Process per Machine](leetcode/010-average-time-of-process-per-machine.md) | Basic Joins | Subqueries & CTEs | Solved, to review | 2026-12-01 |
| 011 | [Employee Bonus](leetcode/011-employee-bonus.md) | Basic Joins | Joins | Solved | 2026-12-01 |
| 012 | [Students and Examinations](leetcode/012-students-and-examinations.md) | Basic Joins | Joins | Solved, to review | 2026-12-01 |
| 013 | [Managers with at Least 5 Direct Reports](leetcode/013-managers-with-at-least-5-direct-reports.md) | Basic Joins | Aggregation | Solved | 2026-12-01 |
| 014 | [Confirmation Rate](leetcode/014-confirmation-rate.md) | Basic Joins | Aggregation | Solved | 2026-12-01 |
| 015 | [Not Boring Movies](leetcode/015-not-boring-movies.md) | Basic Aggregate Functions | Filtering | Solved | 2026-12-01 |
| 016 | [Average Selling Price](leetcode/016-average-selling-price.md) | Basic Aggregate Functions | Aggregation | Solved | 2026-12-01 |
| 017 | [Project Employees I](leetcode/017-project-employees-i.md) | Basic Aggregate Functions | Aggregation | Solved | 2026-12-01 |
| 018 | [Percentage of Users Attended a Contest](leetcode/018-percentage-of-users-attended-a-contest.md) | Basic Aggregate Functions | Aggregation | Solved | 2026-12-02 |
| 019 | [Queries Quality and Percentage](leetcode/019-queries-quality-and-percentage.md) | Basic Aggregate Functions | Aggregation | Solved | 2026-12-02 |
| 020 | [Monthly Transactions I](leetcode/020-monthly-transactions-i.md) | Basic Aggregate Functions | Aggregation | Solved | 2026-12-02 |
| 021 | [Immediate Food Delivery II](leetcode/021-immediate-food-delivery-ii.md) | Basic Aggregate Functions | — | Not solved | — |
| 022 | [Game Play Analysis IV](leetcode/022-game-play-analysis-iv.md) | Basic Aggregate Functions | Window functions | Solved | 2026-12-04 |
| 023 | [Number of Unique Subjects Taught by Each Teacher](leetcode/023-number-of-unique-subjects-taught-by-each-teacher.md) | Sorting and Grouping | — | Not solved | — |
| 024 | [User Activity for the Past 30 Days I](leetcode/024-user-activity-for-the-past-30-days-i.md) | Sorting and Grouping | — | Not solved | — |
| 025 | [Product Sales Analysis III](leetcode/025-product-sales-analysis-iii.md) | Sorting and Grouping | — | Not solved | — |
| 026 | [Classes With at Least 5 Students](leetcode/026-classes-with-at-least-5-students.md) | Sorting and Grouping | — | Not solved | — |
| 027 | [Find Followers Count](leetcode/027-find-followers-count.md) | Sorting and Grouping | — | Not solved | — |
| 028 | [Biggest Single Number](leetcode/028-biggest-single-number.md) | Sorting and Grouping | — | Not solved | — |
| 029 | [Customers Who Bought All Products](leetcode/029-customers-who-bought-all-products.md) | Sorting and Grouping | — | Not solved | — |
| 030 | [The Number of Employees Which Report to Each Employee](leetcode/030-the-number-of-employees-which-report-to-each-employee.md) | Advanced Select and Joins | — | Not solved | — |
| 031 | [Primary Department for Each Employee](leetcode/031-primary-department-for-each-employee.md) | Advanced Select and Joins | — | Not solved | — |
| 032 | [Triangle Judgement](leetcode/032-triangle-judgement.md) | Advanced Select and Joins | — | Not solved | — |
| 033 | [Consecutive Numbers](leetcode/033-consecutive-numbers.md) | Advanced Select and Joins | Window functions | Solved | 2026-12-04 |
| 034 | [Product Price at a Given Date](leetcode/034-product-price-at-a-given-date.md) | Advanced Select and Joins | Window functions | Solved | 2026-12-16 |
| 035 | [Last Person to Fit in the Bus](leetcode/035-last-person-to-fit-in-the-bus.md) | Advanced Select and Joins | Window functions | Solved | 2026-12-16 |
| 036 | [Count Salary Categories](leetcode/036-count-salary-categories.md) | Advanced Select and Joins | — | Not solved | — |
| 037 | [Employees Whose Manager Left the Company](leetcode/037-employees-whose-manager-left-the-company.md) | Subqueries | — | Not solved | — |
| 038 | [Exchange Seats](leetcode/038-exchange-seats.md) | Subqueries | — | Not solved | — |
| 039 | [Movie Rating](leetcode/039-movie-rating.md) | Subqueries | Window functions | Solved | 2026-12-16 |
| 040 | [Restaurant Growth](leetcode/040-restaurant-growth.md) | Subqueries | Window functions | Solved | 2026-12-17 |
| 041 | [Friend Requests II: Who Has the Most Friends](leetcode/041-friend-requests-ii-who-has-the-most-friends.md) | Subqueries | — | Not solved | — |
| 042 | [Investments in 2016](leetcode/042-investments-in-2016.md) | Subqueries | — | Not solved | — |
| 043 | [Department Top Three Salaries](leetcode/043-department-top-three-salaries.md) | Subqueries | Window functions | Solved | 2026-12-17 |
| 044 | [Fix Names in a Table](leetcode/044-fix-names-in-a-table.md) | Advanced String Functions / Regex / Clause | — | Not solved | — |
| 045 | [Patients With a Condition](leetcode/045-patients-with-a-condition.md) | Advanced String Functions / Regex / Clause | — | Not solved | — |
| 046 | [Delete Duplicate Emails](leetcode/046-delete-duplicate-emails.md) | Advanced String Functions / Regex / Clause | Window functions | Solved | 2026-12-17 |
| 047 | [Second Highest Salary](leetcode/047-second-highest-salary.md) | Advanced String Functions / Regex / Clause | — | Not solved | — |
| 048 | [Group Sold Products By The Date](leetcode/048-group-sold-products-by-the-date.md) | Advanced String Functions / Regex / Clause | — | Not solved | — |
| 049 | [List the Products Ordered in a Period](leetcode/049-list-the-products-ordered-in-a-period.md) | Advanced String Functions / Regex / Clause | — | Not solved | — |
| 050 | [Find Users With Valid E-Mails](leetcode/050-find-users-with-valid-e-mails.md) | Advanced String Functions / Regex / Clause | — | Not solved | — |
| 051 | [Rank Scores](leetcode/051-rank-scores.md) | Window Functions (extra) | Window functions | Solved | 2026-12-04 |
| 052 | [Department Highest Salary](leetcode/052-department-highest-salary.md) | Window Functions (extra) | Window functions | Solved | 2026-12-04 |

### GA4

| # | Query | Topic | Status | Date solved |
|---|---|---|---|---|
| 001 | [Extract the domain from a URL](ga4/001-extract-domain-from-url.md) | Text functions | Solved | 2026-11-23 |
| 002 | [Events per day](ga4/002-events-per-day.md) | Aggregation | Solved | 2026-12-02 |
| 003 | [Sessions per channel](ga4/003-sessions-per-channel.md) | Aggregation | Solved | 2026-12-03 |
| 004 | [Most viewed pages](ga4/004-top-pages.md) | — | Not solved | — |
| 005 | [E-commerce funnel by channel](ga4/005-ecommerce-funnel-by-channel.md) | Aggregation | Solved | 2026-12-07 |
| 006 | [BigQuery cost: partitioning and clustering](ga4/006-bigquery-cost-partitioning-clustering.md) | Performance | Solved | 2026-12-07 |
| 007 | [Most active users](ga4/007-most-active-users.md) | — | Not solved | — |
| 008 | [First and last event of each session](ga4/008-first-and-last-event-per-session.md) | — | Not solved | — |
| 009 | [Top 3 pages per country, every day](ga4/009-top-3-pages-per-country-per-day.md) | — | Not solved | — |

### Challenges

| # | Challenge | Topic | Status | Date solved |
|---|---|---|---|---|
| 001 | [Top 3 campaigns to renew](challenges/001-top-3-campaigns-to-renew.md) | Window functions | Solved | 2026-12-30 |
| 002 | [Deduplicate leads](challenges/002-deduplicate-leads.md) | — | Not solved | — |

## How each note is organized

Every note follows [TEMPLATE.md](TEMPLATE.md). The header shows the pattern, the topic (the main type of SQL function used), the platform the problem comes from, the status (Not solved, Solved, or Solved, to review) and the date solved. Then come the source, question, data, approach, query, how it works, result, notes (important observations, when there are any), cost (for BigQuery), mistakes I made and what I learned.

A variant of an exercise keeps the original number plus a decimal (003.1, 003.2...), so it sits right after the original. It changes one part of the question and links back to it.

Each note links to the original problem.
