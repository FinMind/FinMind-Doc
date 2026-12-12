# TaiwanStockTotalMarginPurchaseShortSaleTPEx Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--ok">Validated · with coverage notes</span> |
| Check date | 2026-12-12 |
| Data type | Daily (trading days) |
| Data period | 2003-08-01 to 2026-12-11 |
| Scope of this run | 34 queries, 17,253 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-11, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | All 5,751 trading days in the period checked, 5,751 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | All 23 Saturday make-up trading days checked, 23 with data (100.0%) |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 19 trading days (including representative dates such as 2003-08-01, 2004-10-27, 2007-01-02, 2013-07-03, 2018-01-12, 2023-12-19 and 2026-12-11) — compared field by field with official public data: 285 of 285 match (100.00%) |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Cross-dataset checks planned for a later edition |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day and range queries return the same data: 10 sampled single days and 4 yearly ranges match the full-period query row by row |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--note">Coverage note</span> | 17,253 rows checked: values are non-negative with one row each for margin purchase, short sale and margin purchase amount per day; share balances reconcile in full, and margin purchase amounts are published by the official source in thousands of NT$ (see notes below) |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Margin purchase amounts are published by the official source in thousands of NT$. When reconciling "previous balance + buy − sell − cash redemption = today's balance", a few dates show a rounding difference of ±NT$1 thousand; the values match the official public data.
- The "previous balance" in the official report is the officially adjusted figure and may differ slightly from the previous trading day's "today's balance"; FinMind records the values as published.

## Data maintenance log

No recent maintenance notices for this dataset; see [What's New](https://finmind.github.io/en/WhatIsNew/) for all notices.

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockTotalMarginPurchaseShortSaleTPEx&start_date=2026-12-11&end_date=2026-12-11
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
