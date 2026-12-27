# TaiwanStockBrokerDailyConcentration Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--in_progress">Being completed</span> |
| Check date | 2026-12-22 |
| Data type | Daily (trading days) |
| Data period | 2021-06-28 to 2026-12-21 |
| Scope of this run | 88 queries, 111,305 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-21, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 42 trading days sampled, 42 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--na">N/A</span> | Not applicable to this type of data |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-02; 2026-11-30; 2021-11-15 — recomputed from official public data and compared row by row: 58 of 58 match (100.00%) |
| Cross-dataset consistency | <span class="dq-pill dq-pill--in_progress">Being completed</span> | Early broker-branch data for some ETFs, REITs and depositary receipts is being added progressively. |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 111,305 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Early broker-branch data for some ETFs, REITs and depositary receipts is being added progressively.

## Data maintenance log

- 2026-12-09: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-12-09))
- 2026-12-07: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-12-07))
- 2026-10-23: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-10-23))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockBrokerDailyConcentration&start_date=2026-12-21&end_date=2026-12-21
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
