# TaiwanStockInstitutionalInvestorsBuySell Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--in_progress">Being completed</span> |
| Check date | 2026-12-17 |
| Data type | Daily (trading days) |
| Data period | 2005-01-03 to 2026-12-16 |
| Scope of this run | 167 queries, 5,077,015 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-16, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--note">Coverage note</span> | 74 trading days sampled, 74 with data (100.0%); see coverage notes below |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--note">Coverage note</span> | All 23 Saturday make-up trading days checked, 23 with data (100.0%); see coverage notes below |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-02; 2026-11-30; 2021-11-15; 2016-11-15 — compared row by row with official public data: 4733 of 4733 match (100.00%); compared on 2026-12-03 |
| Cross-dataset consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 735,316 of 735,316 match (100.00%): Per-stock institutional × market total 36/36; Institutional long × wide table 630,240/630,240; Institutional trades × traded volume 105,040/105,040 |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 5,077,015 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--in_progress">Being completed</span> | Data for a few dates is being updated from official public data; this report will be updated when done. |

## Coverage notes

- Data for a few dates is being updated from official public data; this report will be updated when done.
- Before 2012-05-02 only OTC data is available and only stocks with institutional trades that day are listed; Saturday make-up trading days are thin, so fewer rows are expected. (Verified on 2026-11-12)
- On 2026-11-24 the official institutional trading report lists far fewer warrants with institutional trades than on adjacent trading days (about 6,400 listed warrants vs. about 10,700 on adjacent days; OTC likewise), so the day has fewer rows, consistent with the official data. (Verified on 2026-12-02)

## Data maintenance log

- 2026-09-20: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-09-20))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockInstitutionalInvestorsBuySell&start_date=2026-12-16&end_date=2026-12-16
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
