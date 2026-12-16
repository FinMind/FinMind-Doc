# TaiwanStockSecuritiesLending Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--ok">Validated · with coverage notes</span> |
| Check date | 2026-12-17 |
| Data type | Daily (trading days) |
| Data period | 2004-01-07 to 2026-12-16 |
| Scope of this run | 148 queries, 49,417 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-16, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--note">Coverage note</span> | 76 trading days sampled, 75 with data (98.7%); see coverage notes below |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--note">Coverage note</span> | All 23 Saturday make-up trading days checked, 21 with data (91.3%); see coverage notes below |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-02; 2026-11-30; 2021-11-15; 2016-11-15 — compared row by row with official public data: 3618 of 3618 match (100.00%); compared on 2026-12-03 |
| Cross-dataset consistency | <span class="dq-pill dq-pill--planned">Planned</span> | Planned for cross-dataset checks |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--note">Coverage note</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--note">Coverage note</span> | 49,417 rows checked, consistent with the coverage notes below |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- The number of decimal places in fee rates depends on the trades of the day. On some dates most rates are whole numbers or have 1 decimal place, so the maximum seen in each year's sample can differ. (Verified on 2026-12-17)
- In the early years of securities lending (2003-07 to 2007-06) there were trading days with no lending trades at all; the official daily detail is empty, so there is no data for those dates. (Verified on 2026-11-13)
- Securities lending trades on Saturday make-up trading days are usually far fewer than on regular trading days; there were no lending trades on 2007-03-03 and 2007-06-23, so there is no data for those dates. (Verified on 2026-11-12)
- Up to 2005-08-12, the official securities lending trade details do not provide an agreed return date (agreed lending period 0); for that period original_return_date is an empty string and original_lending_period is 0. (Verified on 2026-12-02)

## Data maintenance log

No recent maintenance notices for this dataset; see [What's New](https://finmind.github.io/en/WhatIsNew/) for all notices.

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/data` to verify on your own (your own token is required):

```text
dataset=TaiwanStockSecuritiesLending&start_date=2026-12-16&end_date=2026-12-16
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
