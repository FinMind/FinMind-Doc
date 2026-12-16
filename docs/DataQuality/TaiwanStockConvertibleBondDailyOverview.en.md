# TaiwanStockConvertibleBondDailyOverview Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--in_progress">Being completed</span> |
| Check date | 2026-12-16 |
| Data type | Daily (trading days) |
| Data period | 2010-01-04 to 2026-12-15 |
| Scope of this run | 140 queries, 24,605 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-15, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 64 trading days sampled, 64 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--note">Coverage note</span> | All 15 Saturday make-up trading days checked, 13 with data (86.7%); see coverage notes below |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled last 3 trading days of the previous month; last trading day of the same month 5 and 10 years earlier — compared row by row with official public data: 1722 of 1722 match (100.00%); compared on 2026-12-03 |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Planned for cross-dataset checks |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--note">Coverage note</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--in_progress">Being completed</span> | Digits of large outstanding amounts are being completed; this report will be updated when done. |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Digits of large outstanding amounts are being completed; this report will be updated when done.
- Put prices and early redemption prices are provided to 4 decimal places from 2026-12-03, and to 2 decimal places before that. (Verified on 2026-12-17)
- The public source does not provide the convertible bond daily overview for 2010-02-06 and 2014-12-27 (Saturday make-up trading days), so there is no data for these dates. (Verified on 2026-11-12)

## Data maintenance log

No recent maintenance notices for this dataset; see [What's New](https://finmind.github.io/en/WhatIsNew/) for all notices.

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockConvertibleBondDailyOverview&start_date=2026-12-15&end_date=2026-12-15
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
