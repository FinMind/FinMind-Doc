# TaiwanStockHoldingSharesPer Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--in_progress">Being completed</span> |
| Check date | 2026-12-17 |
| Data type | Weekly / monthly / quarterly |
| Data period | 2010-01-29 to 2026-12-11 |
| Scope of this run | 46 queries, 1,343,212 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest period 2026-12-11, updated on the publication schedule |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 28 periods sampled, 28 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--na">N/A</span> | Not applicable to this type of data |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled latest open-data week; 2026-12-11; last week of the previous month — compared row by row with official public data: 71248 of 71248 match (100.00%); compared on 2026-12-16 |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Planned for cross-dataset checks |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 1,343,212 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--in_progress">Being completed</span> | Data for a few dates is being updated from official public data; this report will be updated when done. |

## Coverage notes

- Data for a few dates is being updated from official public data; this report will be updated when done.

## Data maintenance log

No recent maintenance notices for this dataset; see [What's New](https://finmind.github.io/en/WhatIsNew/) for all notices.

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockHoldingSharesPer&start_date=2026-12-11&end_date=2026-12-11
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
