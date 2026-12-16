# TaiwanStockConvertibleBondDailyOverview 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> |
| 檢測日期 | 2026-12-16 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 2010-01-04 ～ 2026-12-15 |
| 本期驗證規模 | 查詢 140 次、檢查 24,605 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-15，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 64 個交易日，有資料 64（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--note">資料特性說明</span> | 期間內 15 個週六補行交易日全數查核，有資料 13（86.7%）；差異日期屬資料特性，見下方說明 |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 上個月最後 3 個交易日；5、10 年前同月最後交易日，逐筆對照官方公開資料：交叉核對 1722 筆，一致 1722 筆（100.00%）；比對日期 2026-12-03 |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--note">資料特性說明</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> | 大額發行餘額位數補上中，完成後更新本報告。 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

- 大額發行餘額位數補上中，完成後更新本報告。
- 2026-12-03 起賣回價、強制贖回價提供至小數 4 位，之前為小數 2 位。（說明查證日期 2026-12-17）
- 2010-02-06、2014-12-27（週六補行交易日）公開資料未提供當日可轉債每日總覽，因此這兩天沒有資料。（說明查證日期 2026-11-12）

## 資料維護紀錄

本資料集近期沒有資料維護公告；所有公告見[更新公告](https://finmind.github.io/WhatIsNew/)。

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockConvertibleBondDailyOverview&start_date=2026-12-15&end_date=2026-12-15
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
