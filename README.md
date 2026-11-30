# SQL Study Notes

Queries I write while studying SQL, each one documented with the problem it solves, my approach, the final query, the mistakes I made on the way and what I learned.

## Folders

| Folder | What is inside |
|---|---|
| [`exercises/`](exercises/) | General SQL exercises: practice problems on filtering, aggregation, joins, window functions and more. |
| [`ga4/`](ga4/) | Queries on the public GA4 sample dataset in BigQuery (`bigquery-public-data.ga4_obfuscated_sample_ecommerce`), the same data behind my portfolio project [lead-to-revenue](https://github.com/mnankran/lead-to-revenue). |

## Index

### Exercises

| # | Exercise | Pattern | Status | Date solved |
|---|---|---|---|---|
| 001 | [Duplicate Record Identification](exercises/001-duplicate-record-identification.md) | Deduplication | Solved | 2026-11-30 |
| 002 | [Running Total for Different Genders](exercises/002-running-total-for-different-genders.md) | Running Totals | Solved | 2026-11-30 |
| 003 | [Annual Host Growth Rate (YoY)](exercises/003-annual-host-growth-rate.md) | MoM & YoY Growth | Solved | 2026-11-30 |
| 003.1 | [Annual Host Growth Rate (YoY), calendar-year variant](exercises/003.1-annual-host-growth-rate-calendar-year.md) | MoM & YoY Growth | Solved | 2026-11-30 |
| 004 | [Consecutive Login Days (3+ Streaks)](exercises/004-consecutive-login-streaks.md) | Gaps and Islands | Solved | 2026-11-30 |
| 005 | [Event Sessionization with Time Gaps](exercises/005-event-sessionization-time-gaps.md) | Sessionization | Not solved | — |
| 006 | [Product Usage Funnel Analysis](exercises/006-product-usage-funnel-analysis.md) | Funnel Analysis | Not solved | — |
| 007 | [Monthly Cohort Retention Analysis](exercises/007-monthly-cohort-retention.md) | Retention Cohorts | Not solved | — |
| 008 | [Get Top N Records per Group](exercises/008-top-n-records-per-group.md) | Top-N per Group | Not solved | — |
| 009 | [Pivot Sales by Region](exercises/009-pivot-sales-by-region.md) | Pivot / Cross-tab | Not solved | — |
| 010 | [Employees Earning More Than Their Manager](exercises/010-employees-earning-more-than-manager.md) | Self-Joins | Not solved | — |
| 011 | [All People Report to the Given Manager](exercises/011-all-people-report-to-the-given-manager.md) | Hierarchy Traversal | Not solved | — |
| 012 | [7-Day Restaurant Moving Average](exercises/012-7-day-restaurant-moving-average.md) | Moving Averages | Not solved | — |

### GA4

| # | Query | Topic | Status | Date solved |
|---|---|---|---|---|
| 001 | [Extract the domain from a URL](ga4/001-extract-domain-from-url.md) | Text functions | Solved | 2026-11-23 |

## How each note is organized

Every note follows [TEMPLATE.md](TEMPLATE.md): source, question, data, approach, query, how it works, result, notes (important observations, when there are any), cost (for BigQuery), mistakes I made and what I learned.

A variant of an exercise keeps the original number plus a decimal (003.1, 003.2...), so it sits right after the original. It changes one part of the question and links back to it.

The exercises in `exercises/` come from interview practice platforms, mainly the 12 SQL patterns from Darshil Parmar's video [SQL was HARD until I Learned these 12 Patterns](https://www.youtube.com/watch?v=cGtPup-EwrM), practiced on [DataVidhya](https://datavidhya.com). Each note links to the original problem.
