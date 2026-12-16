# TaiwanStockBalanceSheet Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--in_progress">Being completed</span> |
| Check date | 2026-12-16 |
| Data type | Weekly / monthly / quarterly |
| Data period | 2011-12-31 to 2026-09-30 |
| Scope of this run | 50 queries, 3,537,704 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest period 2026-09-30, updated on the publication schedule |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 23 periods sampled, 23 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--na">N/A</span> | Not applicable to this type of data |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026 Q3; 2021/2016 (same quarter) — compared row by row with official public data: 48422 of 48422 match (100.00%); compared on 2026-12-03 |
| Cross-dataset consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 15,337 of 15,337 match (100.00%): Balance-sheet identities 15,337/15,337 |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--in_progress">Being completed</span> | Data for a few periods is being updated from official public data; this report will be updated when done. |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Data for a few periods is being updated from official public data; this report will be updated when done.
- Historical periods follow the figures as restated in later reports: when a company restates prior-period figures in the following year's report, this dataset uses the restated figures, which can differ from the summary originally filed for that period; the official cross-check uses the prior-period column of the same quarter's report one year later. (Verified on 2026-11-12)

## Data maintenance log

No recent maintenance notices for this dataset; see [What's New](https://finmind.github.io/en/WhatIsNew/) for all notices.

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockBalanceSheet&start_date=2026-09-30&end_date=2026-09-30
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
