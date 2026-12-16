# TaiwanStockWeekPrice Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--in_progress">Being completed</span> |
| Check date | 2026-12-17 |
| Data type | Weekly / monthly / quarterly |
| Data period | 1999-12-20 to 2026-12-07 |
| Scope of this run | 75 queries, 1,272,617 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest period 2026-12-07, updated on the publication schedule |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 54 periods sampled, 54 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--na">N/A</span> | Not applicable to this type of data |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11; same month 5 and 10 years earlier — recomputed from official public data and compared row by row: 55 of 55 match (100.00%); compared on 2026-12-03 |
| Cross-dataset consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 1,064 of 1,064 match (100.00%): Weekly bars × daily bars 1,064/1,064 |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--in_progress">Being completed</span> | Volume and value of OTC stocks for a few early dates are being updated from official public data; this report will be updated when done. |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Volume and value of OTC stocks for a few early dates are being updated from official public data; this report will be updated when done.
- For Emerging Stock Board stocks, the opening reference price is the previous trading day's average trade price, so it can fall outside the day's high/low range. (Verified on 2026-11-12)
- Weekly/monthly bars are aggregated from daily bars. When a stock has no regular-session trade during the whole week (month) and only odd-lot, after-hours fixed-price, or block trades, the daily open/high/low/close are all 0, so the weekly/monthly price fields are 0 as well; trading volume and value are the sums of the daily figures, which include odd-lot, after-hours fixed-price, and block trades. (Verified on 2026-11-14)

## Data maintenance log

- 2026-09-25: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-25))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockWeekPrice&start_date=2026-12-07&end_date=2026-12-07
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
