# TaiwanFuturesSpreadTrading Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--under_review">Under review</span> |
| Check date | 2026-12-16 |
| Data type | Daily (trading days) |
| Data period | 2007-11-30 to 2026-12-15 |
| Scope of this run | 149 queries, 2,522 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-15, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--under_review">Under review</span> | The number of records for 2007-12-24 is under review; this report will be updated afterwards. |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--note">Coverage note</span> | All 18 Saturday make-up trading days checked, 17 with data (94.4%); see coverage notes below |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-26; 2026-11-27; 2026-11-30; 2021-11-30; 2016-11-30 — compared row by row with official public data: 167 of 167 match (100.00%); compared on 2026-12-03 |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Planned for cross-dataset checks |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 2,522 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- The number of records for 2007-12-24 is under review; this report will be updated afterwards.
- There were no spread-order trades on 2012-12-22 (a Saturday make-up trading day); the public market report lists no spread trades, so there is no data for that date. (Verified on 2026-11-12)

## Data maintenance log

No recent maintenance notices for this dataset; see [What's New](https://finmind.github.io/en/WhatIsNew/) for all notices.

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanFuturesSpreadTrading&start_date=2026-12-15&end_date=2026-12-15
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
