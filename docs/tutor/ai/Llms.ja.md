# llms.txt / llms-full.txt

ChatGPT、Claude などの**ウェブ版** AI ツールで FinMind のデータセットや API を検索したい方へ。次のリンクを AI アシスタントに貼り付けるだけで会話を始められます。インストールも設定も不要です。AI が内容を読み込むと、FinMind のすべてのデータセット、API エンドポイント、使い方を理解し、データセットの検索、コードの作成、API リクエストの組み立てを手伝ってくれます。

- [llms.txt](https://finmind.github.io/llms.txt) — 簡易版。データセットの索引と API の概要（中国語）
- [llms-full.txt](https://finmind.github.io/llms-full.txt) — 完全版。全データセットのフィールド名、SDK メソッド、パラメータの例を収録（中国語）

[openapi.yaml](https://finmind.github.io/openapi.yaml)（OpenAPI 3.1 schema）も提供しており、GPTs、Dify、Coze などのプラットフォームで利用できます。

!!! tip "3 つの連携方法の違い"
    - **llms.txt（このページ）**：ウェブ版の ChatGPT / Claude に適しています。AI が API を理解し、**コードの生成、API リクエストの組み立て、データセットの説明**を行います。インストールは不要です。
    - **[Agent Skill](AgentSkill.md)**：Claude Code、Cursor などの CLI ツールに `/finmind` コマンドファイルをダウンロードし、**実際にデータを取得**します。
    - **[MCP Server](Mcp.md)**：MCP 対応のツールが公式 server を自動的に呼び出し、**実際にデータを取得**します。

## 使い方

1. 上記の `llms.txt`（または情報がより充実した `llms-full.txt`）のリンクをコピーします。
2. ChatGPT / Claude の入力欄にリンクを貼り付け、先に内容を読むよう AI に依頼します。例：
   > まずこのドキュメント https://finmind.github.io/llms-full.txt を読んでください。その後、FinMind のデータについて質問します。
3. あとは自然言語で質問するだけです。

## 使用例 { #examples }

> 以下の例は「**API の理解とコードの生成**」に重点を置いており、ウェブ版の AI に適しています。ツールにデータの取得やグラフの作成まで任せたい場合は、[Agent Skill](AgentSkill.md) または [MCP](Mcp.md) をご利用ください。

### データセットを知る

```
FinMind には台湾株の需給に関するデータセットとして何がありますか？それぞれの dataset 名は？
```

> 期待される結果：AI が llms.txt に基づき、TaiwanStockInstitutionalInvestorsBuySell（三大機関投資家の売買）、TaiwanStockShareholding（外国人持株）、TaiwanStockMarginPurchaseShortSale（信用取引）などの需給関連の dataset と用途を一覧にします。

### Python コードの生成

```
FinMind の Python SDK を使って、TSMC（2330）の直近1年の日次株価を取得するコードを書いてください。
```

> 期待される結果：AI が `DataLoader` を使ったコードを生成し、`taiwan_stock_daily(stock_id='2330', start_date=...)` を呼び出して token を指定します。

### API リクエストの組み立て

```
台湾加権指数先物（TX）の日次取引情報を検索する FinMind API のリクエスト URL を組み立て、必要なパラメータを挙げてください。
```

> 期待される結果：AI が `GET https://api.finmindtrade.com/api/v4/data?dataset=TaiwanFuturesDaily&data_id=TX&start_date=...&token=...` のリクエストの説明を生成します。

### 一括・非同期の検索

```
2330、2317、2454 の株価をまとめて取得したいです。FinMind SDK で非同期処理を使って高速化するには？
```

> 期待される結果：AI が `stock_id_list` と `use_async=True` を組み合わせた一括・並列の検索方法を説明し、対応するコードを生成します。
