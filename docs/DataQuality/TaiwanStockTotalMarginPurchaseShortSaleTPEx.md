# TaiwanStockTotalMarginPurchaseShortSaleTPEx 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--ok">已驗證・附資料特性說明</span> |
| 檢測日期 | 2026-12-12 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 2003-08-01 ～ 2026-12-11 |
| 本期驗證規模 | 查詢 34 次、檢查 17,253 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-11，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 全期 5,751 個交易日逐日查核，有資料 5,751（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--pass">通過</span> | 期間內 23 個週六補行交易日全數查核，有資料 23（100.0%） |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 19 個交易日（含 2003-08-01、2004-10-27、2007-01-02、2013-07-03、2018-01-12、2023-12-19、2026-12-11 等各時期代表日），逐欄對照官方公開資料：交叉核對 285 欄，一致 285 欄（100.00%） |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間查詢結果一致：抽樣 10 個單日、4 個年度區間，與全期查詢同日資料逐列相同 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--note">資料特性說明</span> | 檢查 17,253 列：數值非負、每日融資、融券、融資金額各一列；融資與融券張數餘額勾稽全數相符，融資金額依官方仟元單位發布，見下方說明 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

- 融資金額官方以仟元為單位發布，以「前日餘額＋買進−賣出−現金償還＝今日餘額」勾稽時，少數日期會有 ±1 仟元的進位差，數值與官方公開資料一致。
- 官方報表的「前日餘額」為官方調整後的數值，可能與前一交易日的「今日餘額」略有不同，FinMind 依官方發布數值收錄。

## 資料維護紀錄

本資料集近期沒有資料維護公告；所有公告見[更新公告](https://finmind.github.io/WhatIsNew/)。

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockTotalMarginPurchaseShortSaleTPEx&start_date=2026-12-11&end_date=2026-12-11
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
