# TaiwanFuturesTick Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--ok">Validated · with coverage notes</span> |
| Check date | 2026-12-20 |
| Data type | Tick / minute |
| Data period | 2011-01-03 to 2026-12-18 |
| Scope of this run | 185 queries, 9,716,290 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-18, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 197 id-days sampled, 197 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | Checked by data characteristics |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-27; 2026-11-30 — compared row by row with official public data: 70 of 70 match (100.00%) |
| Cross-dataset consistency | <span class="dq-pill dq-pill--note">Coverage note</span> | 1,122 of 1,122 match (100.00%): Stratified futures tick rules 764/764; Futures daily × ticks 358/358; see coverage notes below |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 9,716,290 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Tick data does not include block trades (negotiated trades). When a contract has only block trades on a day (e.g. CGF 201312 on 2013-08-08), the daily quotes show volume but there is no tick data; for contracts with regular trades, summed tick volume equals daily volume minus block trades. (Verified on 2026-12-20)

## Data maintenance log

- 2026-12-22: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-12-22))
- 2026-09-20: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-20))
- 2026-09-19: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-19))
- 2026-09-17: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-17))
- 2026-09-02: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-02))
- 2026-09-01: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-01))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanFuturesTick&start_date=2026-12-18&end_date=2026-12-18
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
