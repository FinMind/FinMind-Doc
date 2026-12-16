# TaiwanStockDividend Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--under_review">Under review</span> |
| Check date | 2026-12-16 |
| Data type | Event-based |
| Data period | 2005-05-27 to 2026-12-16 |
| Scope of this run | 72 queries, 639 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest event date 2026-12-16 |
| Trading-day coverage | <span class="dq-pill dq-pill--na">N/A</span> | Not applicable to this type of data |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--na">N/A</span> | Not applicable to this type of data |
| Match rate vs. official sources | <span class="dq-pill dq-pill--under_review">Under review</span> | Dividend data for real estate investment trusts (01001T to 01010T) is under review; this report will be updated afterwards. |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Planned for cross-dataset checks |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 639 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--na">N/A</span> | Not applicable to this type of data |

## Coverage notes

- Dividend data for real estate investment trusts (01001T to 01010T) is under review; this report will be updated afterwards.
- Dividend data does not include ex-dividend events of some depositary receipts (e.g. 910322 on 2021-11-05), because official public data does not provide record dates for those events. (Verified on 2026-12-16)

## Data maintenance log

- 2026-10-22: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-10-22))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockDividend&start_date=2026-12-16&end_date=2026-12-16
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
