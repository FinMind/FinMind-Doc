# TaiwanStockDividend 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--under_review">資料確認中</span> |
| 檢測日期 | 2026-12-16 |
| 資料類型 | 事件日 |
| 資料期間 | 2005-05-27 ～ 2026-12-16 |
| 本期驗證規模 | 查詢 72 次、檢查 639 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新事件日 2026-12-16 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--na">不適用</span> | 此類資料不適用 |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--na">不適用</span> | 此類資料不適用 |
| 與官方來源一致率 | <span class="dq-pill dq-pill--under_review">資料確認中</span> | 不動產投資信託（01001T～01010T）的股利資料確認中，確認後更新本報告。 |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 639 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--na">不適用</span> | 此類資料不適用 |

## 資料特性說明

- 不動產投資信託（01001T～01010T）的股利資料確認中，確認後更新本報告。
- 股利資料不含部分存託憑證的除息事件（例：910322 於 2021-11-05），官方公開資料未提供這些事件的基準日。（說明查證日期 2026-12-16）

## 資料維護紀錄

- 2026-10-22：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-10-22)）

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockDividend&start_date=2026-12-16&end_date=2026-12-16
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
