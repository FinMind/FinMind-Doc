# TaiwanStockTotalInstitutionalInvestorsTPEx Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--ok">Validated</span> |
| Check date | 2026-12-12 |
| Data type | Daily (trading days) |
| Data period | 2007-01-02 to 2026-12-11 |
| Scope of this run | 36 queries, 24,697 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-11, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | All 4,899 trading days in the period checked, 4,899 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | All 22 Saturday make-up trading days checked, 22 with data (100.0%) |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 21 trading days (including representative dates such as 2007-01-02, 2014-12-01, 2017-01-03, 2018-01-12 and 2026-12-11) — compared field by field with official public data: 200 of 200 match (100.00%) |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Cross-dataset checks planned for a later edition |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day and range queries return the same data: 10 sampled single days and 4 yearly ranges match the full-period query row by row |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years; investor categories follow the official report for each period |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 24,697 rows checked, all rules passed: values are non-negative, and total equals the sum of foreign investors (excluding foreign dealers), investment trusts and dealers — all 9,798 buy and sell totals match |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

No coverage notes for this dataset in this edition.

## Data maintenance log

No recent maintenance notices for this dataset; see [What's New](https://finmind.github.io/en/WhatIsNew/) for all notices.

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockTotalInstitutionalInvestorsTPEx&start_date=2026-12-11&end_date=2026-12-11
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
