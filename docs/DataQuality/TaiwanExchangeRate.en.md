# TaiwanExchangeRate Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--ok">Validated · with coverage notes</span> |
| Check date | 2026-12-21 |
| Data type | Time series |
| Data period | 2006-01-02 to 2026-12-18 |
| Scope of this run | 19 queries, 10,450 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-18 |
| Trading-day coverage | <span class="dq-pill dq-pill--note">Coverage note</span> | Checked day by day against the source's published dates: 73,458 id-days, 73,422 with data (100.0%); see coverage notes below |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | Checked by data characteristics |
| Match rate vs. official sources | <span class="dq-pill dq-pill--note">Coverage note</span> | Full history (2006-01-02 to 2026-11-30) compared row by row with official public data: 73,115 of 73,458 match (99.53%) |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Planned for cross-dataset checks |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 10,450 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--na">N/A</span> | Not applicable to this type of data |

## Coverage notes

- When the source provides no cash or spot rate for a currency on a given day, that field is 0. (Verified on 2026-12-01)
- Board rates are the bank's posted rates for the day and differ in timing and market from closing reference rates: during periods of sharp market moves (2007-07 to 2009-02, 2015-08 to 2016-01, and AUD on 2016-05-03 to 05-04) the board midpoint of some currencies differs from the closing reference rate by more than 1%; in 2007-2008 the onshore and offshore Thai baht rates diverged, so the board rate and the closing reference rate are on different bases; on 2006-12-27 to 12-29 and 2007-12-27, 12-28 and 12-31 the official board did not quote KRW, CNY, IDR, MYR, PHP or VND, so these six currencies have no data on those dates; in historical board rates before 2008-11, cash and spot rates were recorded separately and on a few days were taken from different postings within the day, so the JPY cash selling rate can be slightly below the spot selling rate (by about 0.2% or less). During mainland China's long holidays (e.g. 2020-05-04, 2020-10-07, 2022-05-03) the onshore renminbi market is closed, so the CNY board rate and the closing reference rate are taken at different times and can differ by more than 1%. (Verified on 2026-12-21)
- On 2006-12-27 to 12-29 and 2007-12-27, 12-28 and 12-31 the official board did not quote KRW, CNY, IDR, MYR, PHP or VND, so these six currencies have no data on those dates. (Verified on 2026-12-03)

## Data maintenance log

- 2026-12-03: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-12-03))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanExchangeRate&start_date=2026-12-18&end_date=2026-12-18
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
