# TaiwanStockPriceLimit Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--under_review">Under review</span> |
| Check date | 2026-12-17 |
| Data type | Daily (trading days) |
| Data period | 2000-01-04 to 2026-12-16 |
| Scope of this run | 198 queries, 227,808 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-16, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 84 trading days sampled, 84 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | All 49 Saturday make-up trading days checked, 49 with data (100.0%) |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-27; 2026-11-30; 2021-11-30 — compared row by row with official public data: 20823 of 20823 match (100.00%); compared on 2026-12-03 |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Planned for cross-dataset checks |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--under_review">Under review</span> | Price limits for a few stocks between 2004-08 and 2005-11 and on individual dates are under review; this report will be updated afterwards. |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Price limits for a few stocks between 2004-08 and 2005-11 and on individual dates are under review; this report will be updated afterwards.

## Data maintenance log

- 2026-10-19: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-10-19))
- 2026-10-18: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-10-18))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockPriceLimit&start_date=2026-12-16&end_date=2026-12-16
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
