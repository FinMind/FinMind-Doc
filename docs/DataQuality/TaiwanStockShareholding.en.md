# TaiwanStockShareholding Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--under_review">Under review</span> |
| Check date | 2026-12-20 |
| Data type | Daily (trading days) |
| Data period | 2004-02-12 to 2026-12-18 |
| Scope of this run | 163 queries, 178,854 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-18, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 76 trading days sampled, 76 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | All 23 Saturday make-up trading days checked, 23 with data (100.0%) |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled last 3 trading days of the previous month; last trading day of the same month 5 and 10 years earlier — compared row by row with official public data: 6225 of 6225 match (100.00%) |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Planned for cross-dataset checks |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--under_review">Under review</span> | Historical shareholding records of some OTC companies that later moved to the main board or were delisted are being completed, and the note field on some dates and records on a few individual dates are under review; this report will be updated afterwards. |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Historical shareholding records of some OTC companies that later moved to the main board or were delisted are being completed, and the note field on some dates and records on a few individual dates are under review; this report will be updated afterwards.
- For some OTC stocks in 2004 and from 2005-01-03 to 2007-04-30, foreign ownership ratios are not provided in the official public data; ratios for these periods are calculated from foreign-held shares and issued shares. (Verified on 2026-12-21)

## Data maintenance log

No recent maintenance notices for this dataset; see [What's New](https://finmind.github.io/en/WhatIsNew/) for all notices.

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockShareholding&start_date=2026-12-18&end_date=2026-12-18
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
