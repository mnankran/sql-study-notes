# 005 · E-commerce funnel by channel

**Topic:** Aggregation · **Platform:** Study plan task · **Status:** Solved · **Date:** 2026-12-07

**Source:** task from my study plan (week 4: GA4 event funnel in SQL).

## Question

The GA4 e-commerce funnel: out of every 100 people who arrive, how many view a product, add it to the cart, begin the checkout and buy? Break it down by channel.

**Output columns:** `channel`, the number of users at each step, and the conversion rate of each step.

**Hints from the task**

- The funnel events are `session_start`, `view_item`, `add_to_cart`, `begin_checkout` and `purchase`.
- Count distinct users at each step, one column per step, for example with `COUNT(DISTINCT IF(event_name = 'view_item', user_pseudo_id, NULL))`.
- Calculate the rate of each step over the previous one with `SAFE_DIVIDE`, which does not fail when the divisor is zero.
- Break it down by `traffic_source.medium`.
- Write one sentence about what the result shows.
- This is an open funnel: it counts who did each step, even out of order. The closed funnel requires the order and uses `event_timestamp` with window functions; it is a bonus.

## Approach

1. Group the events by channel and count the distinct users who had each funnel event.
2. Use the users with `session_start` as the base: they are the people who arrived.
3. For each step, calculate two rates: over the base (out of every 100 who arrived) and over the step right before it (where the funnel loses people).

I used the whole dataset (2020-11-01 to 2021-01-31).

## Query

```sql
-- Open funnel by channel: session, product, cart, checkout, purchase
-- Unit: users. Base: users with session_start. Channel: the user's first source / medium.
-- Two rates per step: pct_* is over the base (session_start);
-- pct_*_of_previous is over the step right before it.

-- -> Count the distinct users who reached each step of the funnel, per channel
WITH funnel_users_by_channel AS (
  SELECT
    -- traffic_source is the channel of the user's first visit, not of each session
    CONCAT(traffic_source.source, ' / ', traffic_source.medium) AS channel,
    COUNT(DISTINCT IF(event_name = 'session_start', user_pseudo_id, NULL)) AS users_session_start,
    COUNT(DISTINCT IF(event_name = 'view_item', user_pseudo_id, NULL)) AS users_view_item,
    COUNT(DISTINCT IF(event_name = 'add_to_cart', user_pseudo_id, NULL)) AS users_add_to_cart,
    COUNT(DISTINCT IF(event_name = 'begin_checkout', user_pseudo_id, NULL)) AS users_begin_checkout,
    COUNT(DISTINCT IF(event_name = 'purchase', user_pseudo_id, NULL)) AS users_purchase
FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
GROUP BY channel
)

-- -> Conversion rates as percentages: over the base and over the previous step
-- -> pct_view_item has no _of_previous: its previous step is the base itself
SELECT
  channel,
  users_session_start,
  users_view_item,
  ROUND(SAFE_DIVIDE(users_view_item, users_session_start) * 100, 2) AS pct_view_item,
  users_add_to_cart,
  ROUND(SAFE_DIVIDE(users_add_to_cart, users_session_start) * 100, 2) AS pct_add_to_cart,
  ROUND(SAFE_DIVIDE(users_add_to_cart, users_view_item) * 100, 2) AS pct_add_to_cart_of_previous,
  users_begin_checkout,
  ROUND(SAFE_DIVIDE(users_begin_checkout, users_session_start) * 100, 2) AS pct_begin_checkout,
  ROUND(SAFE_DIVIDE(users_begin_checkout, users_add_to_cart) * 100, 2) AS pct_begin_checkout_of_previous,
  users_purchase,
  ROUND(SAFE_DIVIDE(users_purchase, users_session_start) * 100, 2) AS pct_purchase,
  ROUND(SAFE_DIVIDE(users_purchase, users_begin_checkout) * 100, 2) AS pct_purchase_of_previous
FROM funnel_users_by_channel
-- -> Largest channels first
ORDER BY users_session_start DESC;
```

## How it works

1. **`CONCAT(traffic_source.source, ' / ', traffic_source.medium)`** builds the channel, such as `google / organic`. `traffic_source` is the channel of the user's first visit (see Notes).
2. **`COUNT(DISTINCT IF(event_name = '...', user_pseudo_id, NULL))`** counts, in each channel, the users who had that event. The `IF` returns the user id on rows of that event and `NULL` on the others; `COUNT(DISTINCT ...)` skips the `NULL`s and counts each user once, however many times they did the event. One column per step turns the funnel into one row per channel.
3. **`SAFE_DIVIDE(a, b)`** divides `a` by `b` and returns `NULL` instead of an error when `b` is 0. It happens here: `(data deleted) / referral` has no user in `add_to_cart`, so its checkout rate over the cart is `NULL`.
4. **`* 100`** and **`ROUND(..., 2)`** turn each rate into a percentage with 2 decimals.
5. **`ORDER BY users_session_start DESC`** puts the channels with the most users first.

## Result

Users at each step:

| channel | session_start | view_item | add_to_cart | begin_checkout | purchase |
|---|---|---|---|---|---|
| google / organic | 102,530 | 22,203 | 4,150 | 3,065 | 1,229 |
| (direct) / (none) | 75,025 | 16,492 | 3,338 | 2,430 | 1,054 |
| `<Other>` / `<Other>` | 50,776 | 10,439 | 1,962 | 1,368 | 499 |
| `<Other>` / referral | 32,362 | 7,164 | 1,420 | 1,050 | 468 |
| shop.googlemerchandisestore.com / referral | 25,350 | 6,180 | 1,392 | 1,091 | 568 |
| (data deleted) / (data deleted) | 16,969 | 4,923 | 1,349 | 1,123 | 680 |
| google / cpc | 15,449 | 3,155 | 560 | 390 | 152 |
| `<Other>` / organic | 10,012 | 2,063 | 392 | 245 | 97 |
| `<Other>` / (data deleted) | 372 | 99 | 21 | 19 | 9 |
| (data deleted) / referral | 2 | 1 | 0 | 1 | 0 |
| google / `<Other>` | 1 | 0 | 0 | 0 | 0 |
| `<Other>` / cpc | 1 | 1 | 1 | 0 | 0 |

Rate over the base, in % (out of every 100 users with `session_start`):

| channel | view_item | add_to_cart | begin_checkout | purchase |
|---|---|---|---|---|
| google / organic | 21.66 | 4.05 | 2.99 | 1.20 |
| (direct) / (none) | 21.98 | 4.45 | 3.24 | 1.40 |
| `<Other>` / `<Other>` | 20.56 | 3.86 | 2.69 | 0.98 |
| `<Other>` / referral | 22.14 | 4.39 | 3.24 | 1.45 |
| shop.googlemerchandisestore.com / referral | 24.38 | 5.49 | 4.30 | 2.24 |
| (data deleted) / (data deleted) | 29.01 | 7.95 | 6.62 | 4.01 |
| google / cpc | 20.42 | 3.62 | 2.52 | 0.98 |
| `<Other>` / organic | 20.61 | 3.92 | 2.45 | 0.97 |
| `<Other>` / (data deleted) | 26.61 | 5.65 | 5.11 | 2.42 |
| (data deleted) / referral | 50.00 | 0.00 | 50.00 | 0.00 |
| google / `<Other>` | 0.00 | 0.00 | 0.00 | 0.00 |
| `<Other>` / cpc | 100.00 | 100.00 | 0.00 | 0.00 |

Rate over the previous step, in % (`view_item` is over `session_start`, the cart over `view_item`, and so on):

| channel | view_item | add_to_cart | begin_checkout | purchase |
|---|---|---|---|---|
| google / organic | 21.66 | 18.69 | 73.86 | 40.10 |
| (direct) / (none) | 21.98 | 20.24 | 72.80 | 43.37 |
| `<Other>` / `<Other>` | 20.56 | 18.79 | 69.72 | 36.48 |
| `<Other>` / referral | 22.14 | 19.82 | 73.94 | 44.57 |
| shop.googlemerchandisestore.com / referral | 24.38 | 22.52 | 78.38 | 52.06 |
| (data deleted) / (data deleted) | 29.01 | 27.40 | 83.25 | 60.55 |
| google / cpc | 20.42 | 17.75 | 69.64 | 38.97 |
| `<Other>` / organic | 20.61 | 19.00 | 62.50 | 39.59 |
| `<Other>` / (data deleted) | 26.61 | 21.21 | 90.48 | 47.37 |
| (data deleted) / referral | 50.00 | 0.00 | NULL | 0.00 |
| google / `<Other>` | 0.00 | NULL | NULL | NULL |
| `<Other>` / cpc | 100.00 | 100.00 | 0.00 | NULL |

### Reading the result

Among the real channels, `shop.googlemerchandisestore.com / referral` converts the most at every step (2.24% of its users buy), and `google / cpc` converts the least (0.98%), below `google / organic` (1.20%), although paid search is the channel the store pays for. In every channel, the biggest loss is between viewing a product and adding it to the cart: only about 1 in 5 does it (but see Note 3).

## Notes

### 1. Funnel by user, with `session_start` as the base

Two separate decisions:

- **Unit: users, not sessions.** The question is about people ("out of every 100 people"), and `traffic_source` is the user's first channel, so each person falls in one channel only and nobody is counted twice. A funnel by session would count visits: one person with 3 visits would count 3 times, and it would show how many visits it takes to buy, which this query does not.
- **Base: users with `session_start`.** It counts the people who started a session in the period, not those who already had a session open before the data begins. 267,116 of the 270,154 users have a `session_start`.

### 2. `traffic_source` is the user's first channel, not the session's

As in [003 · Sessions per channel](003-sessions-per-channel.md), `traffic_source` is the channel that brought the user on their first visit and stays the same on later events. So the result answers "how do users first acquired by each channel convert", not "how does each visit convert by the channel that started it".

### 3. `add_to_cart` is missing on some dates

On some dates of the dataset `add_to_cart` is barely recorded: in the week of 2020-11-01 to 2020-11-07 it has only 4 events, against 1,411 for `begin_checkout`. Over the whole period it looks consistent (12,545 users, between `view_item` and `begin_checkout`), but the missing dates still lower it. So `pct_add_to_cart` and the rate from product to cart are **underestimated**, and the rate from cart to checkout is **overestimated**. In a period where the cart fails, the checkout rate over the cart would go above 100%, because this is an open funnel: a user can reach `begin_checkout` without a recorded `add_to_cart`.

### 4. Masked values and tiny channels

- `<Other>` and `(data deleted)` are values Google masked in this obfuscated sample, not real channels. `(data deleted) / (data deleted)` has the highest rates, but nothing can be concluded about a channel whose name is hidden.
- The last three channels have 1 or 2 users, so their 0%, 50% and 100% are noise, not conversion.

## Cost

| Query | Bytes processed |
|---|---|
| Funnel by channel (whole dataset) | 222.96 MB |

The query reads only `event_name`, `user_pseudo_id` and `traffic_source`, no `event_params`, so it costs less than reading `event_params` would, even over the whole dataset.

## Mistakes I made

1. **I counted events instead of users.** My first version counted every row of each event, so a user who viewed 5 products counted 5 times, and `view_item` came out larger than `session_start`. `COUNT(DISTINCT IF(...))` counts each user once.

## What I learned

- A funnel is one row per group with one column per step: `COUNT(DISTINCT IF(event = '...', user, NULL))` for each step.
- A funnel has two rates per step: over the base shows the share of people who get there; over the previous step shows where the funnel loses people.
- `SAFE_DIVIDE` avoids the division-by-zero error in BigQuery.
- Before choosing the period, check every event of the funnel by date: a tracking gap in one event changes the rates around it.
- "Funnel by user" and "funnel by session" are about the unit of the count; the event used as the base is a separate decision.

## References

- Dataset page: https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset
- GA4 BigQuery export schema: https://support.google.com/analytics/answer/7029846
- GA4 recommended e-commerce events: https://developers.google.com/analytics/devguides/collection/ga4/ecommerce
