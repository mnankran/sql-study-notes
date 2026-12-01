# 001 · Extract the domain from a URL

**Topic:** Text functions · **Platform:** Own question · **Status:** Solved · **Date:** 2026-11-23

**Source:** my own question while exploring the GA4 sample dataset

## Question

Given a full page URL such as
`https://shop.googlemerchandisestore.com/Google+Redesign/Apparel/Google+Dino+Game+Tee`,
how do I keep only the domain, `https://shop.googlemerchandisestore.com`?

## Data

- Table: `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*` (one table per day, Nov 2020 to Jan 2021)
- Columns used: `event_params`, a repeated record. The URL lives in the `page_location` key.

## Query

```sql
WITH pages AS (
  SELECT
    (SELECT value.string_value
     FROM UNNEST(event_params)
     WHERE key = 'page_location') AS page_location
  FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
  WHERE _TABLE_SUFFIX BETWEEN '20210101' AND '20210107'
)

SELECT
  page_location,
  NET.HOST(page_location)                         AS host,
  REGEXP_EXTRACT(page_location, r'^https?://[^/]+') AS domain_with_protocol
FROM pages
WHERE page_location IS NOT NULL
LIMIT 10;
```

## How it works

1. The scalar subquery `(SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'page_location')` opens the list of parameters of each event and returns only the URL.
2. `_TABLE_SUFFIX BETWEEN ...` reads one week of daily tables instead of all of them.
3. `NET.HOST()` returns only the host, without the protocol.
4. `REGEXP_EXTRACT()` with `^https?://[^/]+` keeps everything from the start of the URL up to the first `/` after `//`, so the protocol stays.

### Same idea without regex

A URL split by `/` gives `https:`, an empty part, the host, and then the path. Joining parts 1 and 3 rebuilds the domain:

```sql
-- PostgreSQL
SELECT SPLIT_PART(url, '/', 1) || '//' || SPLIT_PART(url, '/', 3) AS domain
FROM pages;

-- PostgreSQL, with regex
SELECT SUBSTRING(url FROM '^https?://[^/]+') AS domain
FROM pages;
```

## Result

| page_location | host | domain_with_protocol |
|---|---|---|
| https://shop.googlemerchandisestore.com/Google+Redesign/Apparel/Google+Dino+Game+Tee | shop.googlemerchandisestore.com | https://shop.googlemerchandisestore.com |

## Cost

- Without a date filter, the query reads every daily table: the estimate was **1.26 GB**.
- `event_params` is one of the heaviest columns in the dataset, because BigQuery reads the whole list of parameters of every event to find one key.
- Filtering `_TABLE_SUFFIX` to one week cuts the bytes read. `LIMIT` does not: it only shortens the output, after the full scan.

## Mistakes I made

- `NET.HOST(SELECT value.string_value FROM ...)` fails. A subquery used as a value needs its own parentheses, so the function call needs two: `NET.HOST((SELECT ...))`.

## What I learned

- Pick the function by where the piece of text is: fixed position (`SUBSTRING`, `LEFT`, `RIGHT`), between separators (`SPLIT_PART`, `SPLIT`), or defined by a pattern (`REGEXP_EXTRACT`).
- In BigQuery, the cost depends on the columns and tables read, not on the rows returned.

## References

- BigQuery `NET.HOST`: https://cloud.google.com/bigquery/docs/reference/standard-sql/net_functions
- BigQuery `REGEXP_EXTRACT`: https://cloud.google.com/bigquery/docs/reference/standard-sql/string_functions
