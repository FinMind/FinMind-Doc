# TaiwanStockTradingDailyReportSecIdAgg Data Quality Report (2026-12)

[← Back to overview](index.md)　|　[Methodology](Methodology.md)

| Item | Value |
|---|---|
| Result | <span class="dq-pill dq-pill--in_progress">Being completed</span> |
| Check date | 2026-12-17 |
| Data type | Tick / minute |
| Data period | 2021-06-30 to 2026-12-16 |
| Scope of this run | 73 queries, 40 rows checked |

## Key indicators

| Check | Result | Details |
|---|---|---|
| Update timeliness | <span class="dq-pill dq-pill--pass">Passed</span> | Latest date 2026-12-16, in sync with the most recent trading day |
| Trading-day coverage | <span class="dq-pill dq-pill--in_progress">Being completed</span> | Some earlier stock-days are being added in batches. |
| Make-up trading-day coverage | <span class="dq-pill dq-pill--na">N/A</span> | Not applicable to this type of data |
| Match rate vs. official sources | <span class="dq-pill dq-pill--pass">Passed</span> | Sampled 2026-11-02; 2026-11-30; 2021-11-15 — recomputed from official public data and compared row by row: 143 of 143 match (100.00%); compared on 2026-12-16 |
| Cross-dataset consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 221 of 221 match (100.00%): Broker-branch totals × daily bars 221/221 |

## Additional checks

| Check | Result | Details |
|---|---|---|
| Consistency across query styles | <span class="dq-pill dq-pill--pass">Passed</span> | Single-day, range and per-id queries return the same data |
| Field format consistency | <span class="dq-pill dq-pill--pass">Passed</span> | Field formats consistent across years |
| Value and key consistency | <span class="dq-pill dq-pill--pass">Passed</span> | 40 rows checked, all rules passed |
| Day-level content uniqueness | <span class="dq-pill dq-pill--pass">Passed</span> | Each day's content is distinct |

## Coverage notes

- Some earlier stock-days are being added in batches.
- Recommending brokers on the Emerging Stock Board provide only total shares bought and sold per stock, without individual trade prices, so the average price fields are 0. (Verified on 2026-12-17)

## Data maintenance log

- 2026-12-09: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-12-09))
- 2026-12-07: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-12-07))
- 2026-10-23: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-10-23))
- 2026-10-19: updated from official sources (see [What's New](https://finmind.github.io/en/WhatIsNew/#2026-10-19))

## Reproduce this check

Send these parameters to `https://api.finmindtrade.com/api/v4/taiwan_stock_trading_daily_report_secid_agg` to verify on your own (your own token is required):

```text
data_id=2330&securities_trader_id=9800&start_date=2026-12-16&end_date=2026-12-16
```

---

All figures were obtained through the public FinMind API and official public data. Checks are sample-based and the conclusions apply to the sampled scope of this edition. See [Methodology](Methodology.md) for how each check works.
