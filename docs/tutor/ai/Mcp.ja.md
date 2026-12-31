# MCP Server

お使いの AI ツールが [MCP（Model Context Protocol）](https://modelcontextprotocol.io/)に対応している場合は、FinMind 公式の MCP server [`finmind-mcp`](https://pypi.org/project/finmind-mcp/) を利用できます。ツールが自動的に呼び出して**実際にデータを取得**するため、skill ファイルを手動でダウンロードする必要はありません。複数回のやり取りを伴う agentic な検索や分析に適しています。

!!! tip "その他の連携方法"
    - ウェブ版の ChatGPT / Claude：[llms.txt](Llms.md) を使います。インストールは不要です。
    - CLI ツールでコマンドファイルを使いたい場合：[Agent Skill](AgentSkill.md) をご利用ください。

## インストール { #install }

先に [FinMind](https://finmindtrade.com/analysis/#/account/register) で会員登録し、Token を取得してください。

**Claude Desktop（ワンクリックインストール。Python のインストールや設定ファイルの編集は不要）：** [finmind.mcpb](https://github.com/FinMind/FinMind-MCP/releases/latest/download/finmind.mcpb) をダウンロードし、ファイルをダブルクリックして、インストール画面に Token を貼り付けるだけです。ダブルクリックしても反応がない場合は、Claude Desktop の「設定 → 拡張機能（Extensions）」を開き、ファイルをウィンドウにドラッグしてください。

**Claude Code（ワンクリックインストール）：** 先に `export FINMIND_TOKEN=your_token_here` を実行し、Claude Code 内で次のように入力します：

```
/plugin marketplace add FinMind/FinMind-MCP
/plugin install finmind-mcp@finmind-official
```

インストール後、`/reload-plugins` で接続し、`/mcp` で確認します。（plugin は環境変数 `${FINMIND_TOKEN}` を読み込むため、Claude Code を起動する前に export しておく必要があります。）

**その他のツール（Cursor / Windsurf / Gemini CLI、または手動で設定する Claude Desktop）：** 先に [uv](https://docs.astral.sh/uv/) をインストールし、そのツールの MCP 設定ファイルに次の内容を追加します：

```json
{
  "mcpServers": {
    "finmind": {
      "command": "uvx",
      "args": ["finmind-mcp"],
      "env": { "FINMIND_TOKEN": "your_token_here" }
    }
  }
}
```

**Codex CLI** は設定形式が異なります（`~/.codex/config.toml` の `[mcp_servers]` を使用）。または `codex mcp add finmind --env FINMIND_TOKEN=... -- uvx finmind-mcp` の 1 行で追加できます。

!!! tip "Windows をお使いの方へ"
    Claude Desktop は上記のワンクリックインストールを使えば、以下の手順は不要です。その他のツールのコマンドは macOS / Linux の例のため、Windows では **PowerShell** で次のように操作してください：

    - uv のインストール：`winget install --id astral-sh.uv -e`（完了後、PATH を反映させるため PowerShell を閉じて新しいウィンドウを開いてください）。確認：`uvx finmind-mcp --help`。
    - Token の設定：`$env:FINMIND_TOKEN = "your_token_here"`（現在のウィンドウのみ）または `setx FINMIND_TOKEN "your_token_here"`（永続的、アプリの再起動後に有効）。上記の設定ファイルの `env` ブロックに直接記入することもでき、この方法が最も確実です。
    - ツール（Claude Desktop など）でコマンドが見つからない、または接続に失敗すると表示される場合：GUI アプリが読み込む PATH はターミナルと異なります。まずそのツールを**完全に終了してから再起動**すると、多くの場合は解決します。それでも解決しない場合は、`where.exe uvx` で完全なパスを確認し（winget でインストールした場合は通常 `C:\Users\<ユーザー名>\AppData\Local\Microsoft\WinGet\Links\uvx.exe` です。実際に表示された 1 行目を使ってください）、設定ファイルの `command` に記入します。JSON ではバックスラッシュを 1 つずつ `\\` と書く必要があります（またはスラッシュ `/` を使用）。単一のバックスラッシュをそのまま貼り付けると、設定ファイルが不正な JSON になります。

    詳しい手順（pipx を使う方法、各 host の Windows での設定ファイルのパス、よくある質問）は [Windows インストールガイド](https://github.com/FinMind/FinMind-MCP/blob/master/install/windows.md)をご覧ください。

各 host の設定ファイルの場所、`claude mcp add` / `gemini mcp add` / `codex mcp add` コマンド、確認方法は [FinMind-MCP インストールガイド](https://github.com/FinMind/FinMind-MCP/tree/master/install)をご覧ください。

## 利用できるツール { #tools }

バージョン 0.1.0 から、MCP server は 1 日分の市場全体のダウンロード（storage_objects）を含む FinMind のすべての公開データと endpoint にアクセスできます。0.1.1 では財務報告・年次報告書 PDF（`download_financial_report`）が追加されました。全 8 個のツールがあり、AI ツールが質問に応じて自動的に選びます：

| ツール | 用途 |
|---|---|
| `query_dataset` | 汎用検索：dataset、コード、日付の範囲を指定（`/api/v4/data` の全データセット） |
| `list_datasets` | 全データセットと必要な会員ランク、説明の一覧（Token 不要） |
| `get_stock_info` | 台湾株のコード、名称、業種 |
| `query_trading_daily_report` | 1 日分の支店別（分点）売買。個別銘柄または証券会社支店で検索できます |
| `query_endpoint` | その他の専用 endpoint：証券会社支店別の当日統計（SecIdAgg）、ワラントの分点、株式／先物／オプションのリアルタイムスナップショット、`datalist`、`translation` |
| `download_storage_object` | 1 日分の市場全体のデータ（ティック、分足、分点など）をローカルにダウンロードし、ファイルのパス、件数、フィールド、先頭の数行を返します。コード／支店で絞り込めます |
| `download_financial_report` | 上場・店頭企業の[財務報告書・株主総会年次報告書 PDF](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#pdf-taiwanstockfinancialreportfilesponsor-pro) をダウンロードし、目次、指定ページ、またはキーワードを含むページを直接読み取ります（例：注記の売上高の内訳、棚卸資産の内訳） |
| `get_pricing` | 会員プランの価格とライセンスの説明（Token 不要） |

権限はお客様の会員ランクによります。プランの範囲を超える検索の場合、ツールが必要なプラン（Backer / Sponsor / Sponsor Pro）を説明し、[アップグレードのリンク](https://finmindtrade.com/analysis/#/Sponsor/sponsor)を案内します。

??? note "1 日分のダウンロード（`download_storage_object`）の注意事項"
    - 1 日分のダウンロードは [Sponsor Pro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定です。
    - 1 日分のファイルは数十 MB になることが多いため、ツールは概要（最大 500 行）のみを返します。完全なデータはローカルに保存され、`pandas.read_parquet(パス)` で読み込めます。
    - ファイルはデフォルトで、ユーザーのキャッシュディレクトリ下の `finmind-mcp/storage_objects/` に保存されます。環境変数 `FINMIND_DOWNLOAD_DIR` で場所を指定できます。同じ日・同じデータセットを再度検索すると、ローカルのファイルを直接使います。
    - 概要を返すには `pyarrow` が必要です。Claude Desktop のワンクリックインストールには含まれています。その他のツールではデフォルトでインストールされません（未インストールでもダウンロードとファイルのパスの返却は行われます）。概要が必要な場合は、設定ファイルの `args` を `["--from", "finmind-mcp[parquet]", "finmind-mcp"]` に変更してください。

??? note "財務報告 PDF（`download_financial_report`）の注意事項"
    - バージョン 0.1.1 以上に更新してください（`uvx` は自動的に新しいバージョンを取得します。Claude Desktop では finmind.mcpb を再度ダウンロードしてください）。
    - [Sponsor Pro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定です。
    - ご自身でファイルをダウンロードしたり、PDF を読むツールを別途インストールしたりする必要はありません。ツールが先に表紙と目次を返し、AI がページ番号に従って注記を読むか、キーワードでページを探します。
    - 1 回に返せるのは最大で約 30,000 文字です。ファイルはローカルにキャッシュされ、同じ報告書を再度検索しても再ダウンロードは行いません。
    - 一部の PDF では主要財務諸表のページが画像であったり、一部の年次報告書ではテキスト層が破損していたりします。ツールはこれらのページを明示し、文字化けしたテキストは返しません。損益、資産・負債、キャッシュフローの数値は、財務三表のデータセットで検索してください。

## 使用例 { #examples }

> MCP はツールが自動的に呼び出すため、自然言語で質問するだけです。**`/finmind` を付ける必要はありません**。連続した質問や、データセットをまたぐ agentic な分析に最適です。

### 直接質問する

```
TSMC の直近1か月の株価の推移は？
```

> 期待される結果：ツールが `query_dataset`（TaiwanStockPrice）を自動的に呼び出し、TSMC（2330）の直近 1 か月の日次株価を返して推移を要約します。


### 続けて質問する

```
2330 の三大機関投資家の直近1週間の売買差引は？外国人投資家は買い越し傾向ですか、売り越し傾向ですか？
続けて、2317 と同じ期間で比較してください。
```

> 期待される結果：まず TSMC の三大機関投資家の売買差引を返して外国人投資家の方向を判断し、続いて同じ会話の中で鴻海（Foxconn）を検索して比較します。条件を入力し直す必要はありません。

### データセットをまたぐ分析

```
TSMC の直近1年の株価リターンを分析し、同じ期間の月次売上高の成長傾向と照らし合わせて、結論を教えてください。
```

> 期待される結果：ツールが株価と月次売上高のデータをそれぞれ取得し、リターンと売上高の前年同月比を計算して、分析の結論をまとめます。

### 条件による絞り込み

```
本日、三大機関投資家の買い越し金額が最も大きい上位5銘柄は？
```

> 期待される結果：ツールが当日の三大機関投資家の売買データを検索し、並べ替えたうえで、買い越し金額の上位 5 銘柄の一覧を返します。

### 支店別（分点）統計（Sponsor）

```
合庫（1020）は 7/1~7/5 に TSMC を毎日何張（1張＝1,000株）売買しましたか？
```

> 期待される結果：ツールが `query_endpoint`（TaiwanStockTradingDailyReportSecIdAgg）を呼び出し、その期間に合庫（合作金庫系の証券会社）が TSMC を売買した日次の株数と平均価格を返します。

### 1 日分の市場全体のダウンロード（Sponsor Pro）

```
10/16 の市場全体の分足ファイルをダウンロードして、TSMC の分を見せてください。
```

> 期待される結果：ツールが `download_storage_object` を呼び出して 1 日分のファイルをローカルに保存し、ファイルのパスを返して、TSMC の分足を絞り込みます。

### 財務諸表注記を読む（Sponsor Pro）

```
TSMC の 2026 年第2四半期に棚卸資産が大きく増えたのは、製品が売れ残っているためですか？財務諸表注記を確認してください。
```

> 期待される結果：ツールがまず `query_dataset` で貸借対照表を検索して棚卸資産の変化を確認し、次に `download_financial_report` を呼び出して財務諸表注記の「存貨」（棚卸資産）のページを探し、製品・仕掛品・原材料の構成に基づいて回答します。

## データフィールドの注意事項 { #caveats }

以下は、AI agent が検索結果を解釈する際によく見られるフィールド定義の違いです（台湾株の株価、先物／オプションのティック）。データの誤りではありませんので、分析の際に考慮してください。

??? warning "興櫃銘柄：`open` は「前日の平均価格」のため、当日の高値・安値の範囲外になることがあります（データの誤りではありません）"
    興櫃株式は**相対交渉取引で、始値がありません**。そのため本データでは、興櫃銘柄の `open` には当日の始値ではなく**「前日の平均価格」**を入れています。`max` / `min` / `close` は当日の高値 / 安値 / 最終約定価格で、いずれも正しく利用できます。

    このため、興櫃銘柄の値動きが大きいときは `open` が `max` より高い、または `min` より低いことがよくありますが、これは**フィールド定義の違いであり、データの誤りではありません**。ローソク足を描く際は `max` / `min` / `close` を使うか、`open` を前日の平均価格として扱ってください。

    **例**：6515 穎崴 2020-03-19（当時は興櫃）→ `open=218.06`、`max=200`、`min=170`、`close=174.9`。このうち 218.06 が当日の「前日の平均価格」です。この銘柄はその後上場し、上場後のデータは通常どおりです。

??? note "先物ティック（TaiwanFuturesTick）の出来高（volume）の数え方"
    ティックの出来高は「双方向」で数えます。1 件の約定について、買い手と売り手をそれぞれ 1 回ずつ記録します。そのためティックの volume を合計すると、日次取引データ TaiwanFuturesDaily（片側の枚数）の約 **2 倍**になります。スプレッド／コンビネーション注文は 2 つのレッグ（leg）を含むため、ティックの数量は日次の約 **4 倍**です。ティックと日次の出来高を比較するときは、この比率で換算してください。

    **限月別の照合式**：ある限月（例：202606）について、同じ取引時間帯では、

    `単一限月の行（contract_date = 202606）の volume 合計 ＋ その限月を含むスプレッドの行（例：202606/202607）の volume 合計 ÷ 2 ＝ 2 × TaiwanFuturesDaily のその限月の volume − 2 × その限月の相対交渉申告による大口取引の枚数`

    - スプレッドの行の volume は、TaiwanFuturesDaily のそのスプレッド契約（contract_date に 2 つの限月を含む）の volume のちょうど 4 倍です。スプレッドの約定は 1 枚ごとに 2 つの限月の日次出来高へそれぞれ計上されるため、単一限月に換算するときは 2 で割る必要があり、全量をそのまま足すことはできません。
    - **相対交渉申告（議價申報）による大口取引はティックデータには現れませんが、日次の出来高には計上されます**。この種の約定は決済週の前のロールオーバー（期近と翌限月の枚数が同じ）で多く発生し、決済週の前後にティックの数量が日次の 2 倍を明らかに下回る主な原因です。ティックデータの欠落ではありません。約定明細は台湾先物取引所のウェブサイトの「交易資訊 > 鉅額交易 > 每日成交資訊 > 議價申報成交」で確認できます。取引時間帯が「一般」のものは通常取引時間帯（position）、「盤後」のものはその取引日の夜間取引（after_market）に計上されます。

??? note "先物の夜間取引のティックがどの取引日に属するか"
    夜間取引（盤後交易）は台湾先物取引所の規則により「翌営業日を取引日」とします。ある取引日 D の夜間取引（after_market）とは、「前営業日の 15:00 から D 当日の 05:00 まで」の区間を指します。
    したがって、ティックファイルでは次のようになります：

    - **00:00–05:00** のティックは、TaiwanFuturesDaily の**取引日 D（当日）**の夜間取引（after_market）に属します。
    - **08:45–13:45** のティックは、取引日 D の通常取引時間帯（position）に属します。
    - **15:00–24:00** のティックは、**翌取引日**の夜間取引に属します。

??? note "オプションティック（TaiwanOptionTick）の出来高（volume）の数え方"
    先物ティックと同じく、オプションティックの出来高も「双方向」で数えます。1 件の約定について買い手と売り手をそれぞれ 1 回ずつ記録するため、内容が同じ記録が 2 件並ぶことがよくありますが、重複データではありません。ティックの volume を合計すると、日次取引データ TaiwanOptionDaily（片側の枚数）の約 **2 倍**になります。

    **銘柄別の照合式**：ある銘柄（contract_date、権利行使価格、コール／プットが同じもの）について、同じ取引時間帯では、

    `その銘柄のティックの volume 合計 ＝ 2 × TaiwanOptionDaily のその銘柄の volume − 2 × その銘柄の相対交渉申告による大口取引の枚数`

    - 相対交渉申告（議價申報）による大口取引はティックデータには現れませんが、日次の出来高には計上されます。ティックデータの欠落ではありません。
    - ティックデータには**買い手主導／売り手主導（約定の方向）を示すフィールドはありません**。
    - 夜間取引のティックが属する取引日は先物と同じです：00:00–05:00 は当日の取引日の夜間取引（after_market）、15:00–24:00 は翌取引日の夜間取引に属します。
