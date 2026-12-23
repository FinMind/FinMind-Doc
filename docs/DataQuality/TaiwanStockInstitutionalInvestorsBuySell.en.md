# TaiwanStockInstitutionalInvestorsBuySell Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--ok">Validated · with coverage notes</span> |
| Check date | 2026-12-21 |
| Data type | Daily (trading days) |
| Data period | 2005-01-03 to 2026-12-18 |
| Scope of this run | 164 queries, 4,957,777 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-18, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--pass">Passed</span> | 72 trading days sampled, 72 with data (100.0%) |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--note">Coverage note</span> | All 23 Saturday make-up trading days checked, 23 with data (100.0%); see coverage notes below |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-02; 2026-11-30; 2021-11-15; 2016-11-15 — compared row by row with official public data: 4733 of 4733 match (100.00%) |
| Cross-dataset consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 735,316 of 735,316 match (100.00%): Per-stock institutional × market total 36/36; Institutional long × wide table 630,240/630,240; Institutional trades × traded volume 105,040/105,040 |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 4,957,777 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Institutional trading data list only stocks with institutional trades that day. Saturday make-up trading days are thin, with far fewer such stocks than the previous trading day (e.g. 439 listed stocks in the official data on 2017-06-03 vs. 802 the day before), so fewer rows are expected. Before 2012-05-02 only OTC-market data is available. (Verified on 2026-12-21)

## Data maintenance log

- 2026-12-22: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-12-22))
- 2026-09-20: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-20))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockInstitutionalInvestorsBuySell&start_date=2026-12-18&end_date=2026-12-18
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
