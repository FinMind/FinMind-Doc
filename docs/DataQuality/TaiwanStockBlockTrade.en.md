# TaiwanStockBlockTrade Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--ok">Validated · with coverage notes</span> |
| Check date | 2026-12-21 |
| Data type | Daily (trading days) |
| Data period | 2007-01-15 to 2026-12-18 |
| Scope of this run | 142 queries, 2,819 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-18, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--note">Coverage note</span> | 70 trading days sampled, 69 with data (98.6%); see coverage notes below |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--note">Coverage note</span> | All 22 Saturday make-up trading days checked, 17 with data (77.3%); see coverage notes below |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-02; 2026-11-16; 2026-11-30; 2021-11-15; 2016-11-15 — compared row by row with official public data: 201 of 201 match (100.00%) |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Planned for cross-dataset checks |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 2,819 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- There were no block trades in either the listed or the OTC market on 2007-04-14, 2007-09-29, 2009-01-10, 2009-01-17 and 2009-06-06 (Saturday make-up trading days), so there is no data for these dates. (Verified on 2026-11-12)
- From 2007 to 2009 block trades did not occur on every trading day (e.g. the official data show no listed-market block trades on 2007-10-18), so there is no data for those dates. (Verified on 2026-12-21)

## Data maintenance log

No recent maintenance notices for this dataset; see [What's New](https://finmind.github.io/en/WhatIsNew/) for all notices.

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockBlockTrade&start_date=2026-12-18&end_date=2026-12-18
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
