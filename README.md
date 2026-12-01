# SQL Study Notes

Queries I write while studying SQL, each one documented with the problem it solves, my approach, the final query, the mistakes I made on the way and what I learned.

## Folders

| Folder | What is inside |
|---|---|
| [`exercises/`](exercises/) | General SQL exercises: practice problems on filtering, aggregation, joins, window functions and more. |
| [`ga4/`](ga4/) | Queries on the public GA4 sample dataset in BigQuery (`bigquery-public-data.ga4_obfuscated_sample_ecommerce`), the same data behind my portfolio project [lead-to-revenue](https://github.com/mnankran/lead-to-revenue). |

## Index

### Exercises

| # | Exercise | Platform | Pattern | Topic | Status | Date solved |
|---|---|---|---|---|---|---|
| 001 | [Duplicate Record Identification](exercises/001-duplicate-record-identification.md) | DataVidhya | Deduplication | Window functions | Solved | 2026-11-30 |
| 002 | [Running Total for Different Genders](exercises/002-running-total-for-different-genders.md) | DataVidhya | Running Totals | Window functions | Solved | 2026-11-30 |
| 003 | [Annual Host Growth Rate (YoY)](exercises/003-annual-host-growth-rate.md) | DataVidhya | MoM & YoY Growth | Window functions | Solved | 2026-11-30 |
| 003.1 | [Annual Host Growth Rate (YoY), calendar-year variant](exercises/003.1-annual-host-growth-rate-calendar-year.md) | Own variant of 003 | MoM & YoY Growth | Window functions | Solved | 2026-11-30 |
| 004 | [Consecutive Login Days (3+ Streaks)](exercises/004-consecutive-login-streaks.md) | DataVidhya | Gaps and Islands | Window functions | Solved | 2026-11-30 |
| 005 | [Event Sessionization with Time Gaps](exercises/005-event-sessionization-time-gaps.md) | DataVidhya | Sessionization | — | Not solved | — |
| 006 | [Product Usage Funnel Analysis](exercises/006-product-usage-funnel-analysis.md) | DataVidhya | Funnel Analysis | — | Not solved | — |
| 007 | [Monthly Cohort Retention Analysis](exercises/007-monthly-cohort-retention.md) | DataVidhya | Retention Cohorts | — | Not solved | — |
| 008 | [Get Top N Records per Group](exercises/008-top-n-records-per-group.md) | DataVidhya | Top-N per Group | — | Not solved | — |
| 009 | [Pivot Sales by Region](exercises/009-pivot-sales-by-region.md) | DataVidhya | Pivot / Cross-tab | — | Not solved | — |
| 010 | [Employees Earning More Than Their Manager](exercises/010-employees-earning-more-than-manager.md) | DataVidhya | Self-Joins | — | Not solved | — |
| 011 | [All People Report to the Given Manager](exercises/011-all-people-report-to-the-given-manager.md) | DataVidhya | Hierarchy Traversal | — | Not solved | — |
| 012 | [7-Day Restaurant Moving Average](exercises/012-7-day-restaurant-moving-average.md) | DataVidhya | Moving Averages | — | Not solved | — |
| 013 | [Rising Temperature](exercises/013-rising-temperature.md) | LeetCode | Self-Joins | Joins | Solved | 2026-11-30 |

### GA4

| # | Query | Platform | Topic | Status | Date solved |
|---|---|---|---|---|---|
| 001 | [Extract the domain from a URL](ga4/001-extract-domain-from-url.md) | Own question | Text functions | Solved | 2026-11-23 |

## How each note is organized

Every note follows [TEMPLATE.md](TEMPLATE.md). The header shows the pattern, the topic (the main type of SQL function used), the platform the problem comes from, the status and the date solved. Then come the source, question, data, approach, query, how it works, result, notes (important observations, when there are any), cost (for BigQuery), mistakes I made and what I learned.

A variant of an exercise keeps the original number plus a decimal (003.1, 003.2...), so it sits right after the original. It changes one part of the question and links back to it.

The exercises in `exercises/` come from interview practice platforms, mainly the 12 SQL patterns from Darshil Parmar's video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM), practiced on [DataVidhya](https://datavidhya.com), and LeetCode's [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan. Each note links to the original problem.
