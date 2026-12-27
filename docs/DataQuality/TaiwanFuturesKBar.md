# TaiwanFuturesKBar 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--ok">已驗證・附資料特性說明</span> |
| 檢測日期 | 2026-12-20 |
| 資料類型 | 逐筆／分鐘 |
| 資料期間 | 2011-01-03 ～ 2026-12-18 |
| 本期驗證規模 | 查詢 183 次、檢查 171,448 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-18，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 192 個代號-交易日，有資料 192（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--pass">通過</span> | 依資料特性查核 |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 2026-11-27、2026-11-30，逐筆對照官方公開資料：交叉核對 10768 筆，一致 10768 筆（100.00%） |
| 跨資料集一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 交叉核對 1,477 筆，一致 1,477 筆（100.00%）：期貨逐筆規則分層抽樣 764/764；期貨分 K × 日行情 × 逐筆 713/713 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--note">資料特性說明</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 171,448 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

- 分 K 的開高低收以浮點數輸出，部分商品會帶較長的小數（例：368.6000061035），四捨五入到小數第 4 位即為實際成交價位。（說明查證日期 2026-12-17）

## 資料維護紀錄

- 2026-12-22：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-12-22)）
- 2026-09-20：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-09-20)）
- 2026-09-19：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-09-19)）
- 2026-09-17：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-09-17)）

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanFuturesKBar&start_date=2026-12-18&end_date=2026-12-18
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
