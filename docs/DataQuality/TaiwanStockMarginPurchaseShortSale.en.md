# TaiwanStockMarginPurchaseShortSale Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--ok">Validated · with coverage notes</span> |
| Check date | 2026-12-20 |
| Data type | Daily (trading days) |
| Data period | 2001-01-05 to 2026-12-18 |
| Scope of this run | 174 queries, 169,139 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-18, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 82 trading days sampled, 82 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | All 23 Saturday make-up trading days checked, 23 with data (100.0%) |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-02; 2026-11-30; 2021-11-15; 2016-11-15 — compared row by row with official public data: 4645 of 4645 match (100.00%) |
| Cross-dataset consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 12,660 of 12,660 match (100.00%): Per-stock margin × market total 30/30; Margin balance roll-forward 12,630/12,630 |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--note">Coverage note</span> | 169,139 rows checked, consistent with the coverage notes below |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- On 2019-02-11 (the first trading day after a long holiday) and 2004-10-19, the previous-day balance of some stocks differs from the prior trading day's closing balance. Listed and OTC stocks on 2019-02-11 and listed stocks on 2004-10-19 were checked stock by stock and match official public data. OTC stocks on 2004-10-19 match, stock by stock, the historical data the exchange publishes for that date, whose content is identical to that of 2004-10-27. OTC stocks on 2008-08-29 match, stock by stock, the data the exchange publishes for that date, in which about 120 stocks show the same figures as on 2008-08-28. (Verified on 2026-12-17)

## Data maintenance log

- 2026-12-22: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-12-22))
- 2026-09-01: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-01))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockMarginPurchaseShortSale&start_date=2026-12-18&end_date=2026-12-18
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
