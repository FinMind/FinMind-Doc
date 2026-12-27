# TaiwanStockPriceLimit 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--ok">已驗證</span> |
| 檢測日期 | 2026-12-20 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 2000-01-04 ～ 2026-12-18 |
| 本期驗證規模 | 查詢 198 次、檢查 227,957 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-18，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 84 個交易日，有資料 84（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--pass">通過</span> | 期間內 49 個週六補行交易日全數查核，有資料 49（100.0%） |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 2026-11-27、2026-11-30、2021-11-30，逐筆對照官方公開資料：交叉核對 20823 筆，一致 20823 筆（100.00%） |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 227,957 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

- 2005 年 10 月以前，少數股票在掛牌首日或停止買賣後恢復交易的第一天，官方當日收盤行情不比價、沒有提供漲跌，無法得知當天的參考價：這些股票日沒有漲跌停資料，或漲跌停價維持為 0（例：2326 於 2004-11-18、3079 於 2004-07-19）。（說明查證日期 2026-12-20）

## 資料維護紀錄

- 2026-12-22：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-12-22)）
- 2026-10-19：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-10-19)）
- 2026-10-18：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-10-18)）

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockPriceLimit&start_date=2026-12-18&end_date=2026-12-18
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
