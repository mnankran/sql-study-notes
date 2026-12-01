# SQL Study Notes

Queries I write while studying SQL, each one documented with the problem it solves, my approach, the final query, the mistakes I made on the way and what I learned.

## Folders

Each folder holds the problems from one source, with its own numbering.

| Folder | What is inside |
|---|---|
| [`datavidhya/`](datavidhya/) | The 12 SQL patterns from Darshil Parmar's video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM), practiced on [DataVidhya](https://datavidhya.com), plus my own variants of them. |
| [`leetcode/`](leetcode/) | Problems from LeetCode's [Top SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan, solved in MySQL. |
| [`ga4/`](ga4/) | My own questions on the public GA4 sample dataset in BigQuery (`bigquery-public-data.ga4_obfuscated_sample_ecommerce`), the same data behind my portfolio project [lead-to-revenue](https://github.com/mnankran/lead-to-revenue). |

## By topic

Every solved problem grouped by its topic (the main type of SQL function used), whatever the platform.

### Joins

| Exercise | Platform | Pattern | Date solved |
|---|---|---|---|
| [001 · Rising Temperature](leetcode/001-rising-temperature.md) | LeetCode | Self-Joins | 2026-11-30 |

### Text functions

| Exercise | Platform | Pattern | Date solved |
|---|---|---|---|
| [001 · Extract the domain from a URL](ga4/001-extract-domain-from-url.md) | Own question | — | 2026-11-23 |

### Window functions

| Exercise | Platform | Pattern | Date solved |
|---|---|---|---|
| [001 · Duplicate Record Identification](datavidhya/001-duplicate-record-identification.md) | DataVidhya | Deduplication | 2026-11-30 |
| [002 · Running Total for Different Genders](datavidhya/002-running-total-for-different-genders.md) | DataVidhya | Running Totals | 2026-11-30 |
| [003 · Annual Host Growth Rate (YoY)](datavidhya/003-annual-host-growth-rate.md) | DataVidhya | MoM & YoY Growth | 2026-11-30 |
| [003.1 · Annual Host Growth Rate (YoY), calendar-year variant](datavidhya/003.1-annual-host-growth-rate-calendar-year.md) | DataVidhya (my variant) | MoM & YoY Growth | 2026-11-30 |
| [004 · Consecutive Login Days (3+ Streaks)](datavidhya/004-consecutive-login-streaks.md) | DataVidhya | Gaps and Islands | 2026-11-30 |

### Not solved yet

The topic is set after solving, so these move to their topic once they are done.

| Exercise | Platform | Pattern |
|---|---|---|
| [005 · Event Sessionization with Time Gaps](datavidhya/005-event-sessionization-time-gaps.md) | DataVidhya | Sessionization |
| [006 · Product Usage Funnel Analysis](datavidhya/006-product-usage-funnel-analysis.md) | DataVidhya | Funnel Analysis |
| [007 · Monthly Cohort Retention Analysis](datavidhya/007-monthly-cohort-retention.md) | DataVidhya | Retention Cohorts |
| [008 · Get Top N Records per Group](datavidhya/008-top-n-records-per-group.md) | DataVidhya | Top-N per Group |
| [009 · Pivot Sales by Region](datavidhya/009-pivot-sales-by-region.md) | DataVidhya | Pivot / Cross-tab |
| [010 · Employees Earning More Than Their Manager](datavidhya/010-employees-earning-more-than-manager.md) | DataVidhya | Self-Joins |
| [011 · All People Report to the Given Manager](datavidhya/011-all-people-report-to-the-given-manager.md) | DataVidhya | Hierarchy Traversal |
| [012 · 7-Day Restaurant Moving Average](datavidhya/012-7-day-restaurant-moving-average.md) | DataVidhya | Moving Averages |

## Index by folder

### DataVidhya

| # | Exercise | Pattern | Topic | Status | Date solved |
|---|---|---|---|---|---|
| 001 | [Duplicate Record Identification](datavidhya/001-duplicate-record-identification.md) | Deduplication | Window functions | Solved | 2026-11-30 |
| 002 | [Running Total for Different Genders](datavidhya/002-running-total-for-different-genders.md) | Running Totals | Window functions | Solved | 2026-11-30 |
| 003 | [Annual Host Growth Rate (YoY)](datavidhya/003-annual-host-growth-rate.md) | MoM & YoY Growth | Window functions | Solved | 2026-11-30 |
| 003.1 | [Annual Host Growth Rate (YoY), calendar-year variant](datavidhya/003.1-annual-host-growth-rate-calendar-year.md) | MoM & YoY Growth | Window functions | Solved | 2026-11-30 |
| 004 | [Consecutive Login Days (3+ Streaks)](datavidhya/004-consecutive-login-streaks.md) | Gaps and Islands | Window functions | Solved | 2026-11-30 |
| 005 | [Event Sessionization with Time Gaps](datavidhya/005-event-sessionization-time-gaps.md) | Sessionization | — | Not solved | — |
| 006 | [Product Usage Funnel Analysis](datavidhya/006-product-usage-funnel-analysis.md) | Funnel Analysis | — | Not solved | — |
| 007 | [Monthly Cohort Retention Analysis](datavidhya/007-monthly-cohort-retention.md) | Retention Cohorts | — | Not solved | — |
| 008 | [Get Top N Records per Group](datavidhya/008-top-n-records-per-group.md) | Top-N per Group | — | Not solved | — |
| 009 | [Pivot Sales by Region](datavidhya/009-pivot-sales-by-region.md) | Pivot / Cross-tab | — | Not solved | — |
| 010 | [Employees Earning More Than Their Manager](datavidhya/010-employees-earning-more-than-manager.md) | Self-Joins | — | Not solved | — |
| 011 | [All People Report to the Given Manager](datavidhya/011-all-people-report-to-the-given-manager.md) | Hierarchy Traversal | — | Not solved | — |
| 012 | [7-Day Restaurant Moving Average](datavidhya/012-7-day-restaurant-moving-average.md) | Moving Averages | — | Not solved | — |

### LeetCode

| # | Exercise | Pattern | Topic | Status | Date solved |
|---|---|---|---|---|---|
| 001 | [Rising Temperature](leetcode/001-rising-temperature.md) | Self-Joins | Joins | Solved | 2026-11-30 |

### GA4

| # | Query | Topic | Status | Date solved |
|---|---|---|---|---|
| 001 | [Extract the domain from a URL](ga4/001-extract-domain-from-url.md) | Text functions | Solved | 2026-11-23 |

## How each note is organized

Every note follows [TEMPLATE.md](TEMPLATE.md). The header shows the pattern, the topic (the main type of SQL function used), the platform the problem comes from, the status and the date solved. Then come the source, question, data, approach, query, how it works, result, notes (important observations, when there are any), cost (for BigQuery), mistakes I made and what I learned.

A variant of an exercise keeps the original number plus a decimal (003.1, 003.2...), so it sits right after the original. It changes one part of the question and links back to it.

Each note links to the original problem.
