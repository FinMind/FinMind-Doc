# TaiwanStockPriceLimit Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--ok">Validated</span> |
| Check date | 2026-12-20 |
| Data type | Daily (trading days) |
| Data period | 2000-01-04 to 2026-12-18 |
| Scope of this run | 198 queries, 227,957 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-18, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 84 trading days sampled, 84 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | All 49 Saturday make-up trading days checked, 49 with data (100.0%) |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-27; 2026-11-30; 2021-11-30 — compared row by row with official public data: 20823 of 20823 match (100.00%) |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Planned for cross-dataset checks |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 227,957 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Before November 2005, on a stock's first listing day or its first day back after a trading suspension, the official daily quotes for some stocks show no price change (not comparable to a previous price), so the reference price for that day is unknown: these stock-days have no price-limit record, or their limit prices remain 0 (e.g. 2326 on 2004-11-18, 3079 on 2004-07-19). (Verified on 2026-12-20)

## Data maintenance log

- 2026-12-22: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-12-22))
- 2026-10-19: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-10-19))
- 2026-10-18: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-10-18))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockPriceLimit&start_date=2026-12-18&end_date=2026-12-18
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
