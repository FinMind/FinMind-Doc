# TaiwanFuturesKBar Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--ok">Validated · with coverage notes</span> |
| Check date | 2026-12-20 |
| Data type | Tick / minute |
| Data period | 2011-01-03 to 2026-12-18 |
| Scope of this run | 183 queries, 171,448 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-18, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 192 id-days sampled, 192 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | Checked by data characteristics |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-27; 2026-11-30 — compared row by row with official public data: 10768 of 10768 match (100.00%) |
| Cross-dataset consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 1,477 of 1,477 match (100.00%): Stratified futures tick rules 764/764; Futures minute bars × daily × ticks 713/713 |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--note">Coverage note</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 171,448 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Minute-K open, high, low and close are output as floating-point numbers, so some products show long decimals (e.g. 368.6000061035); rounding to 4 decimal places gives the actual trade price. (Verified on 2026-12-17)

## Data maintenance log

- 2026-12-22: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-12-22))
- 2026-09-20: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-20))
- 2026-09-19: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-19))
- 2026-09-17: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-17))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanFuturesKBar&start_date=2026-12-18&end_date=2026-12-18
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
