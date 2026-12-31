# Agent Skill（CLI ツール）

FinMind の `/finmind` コマンドファイルを [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview)、[Codex](https://github.com/openai/codex)、[Cursor](https://www.cursor.com/)、[Windsurf](https://windsurf.com/)、[Gemini](https://gemini.google.com/) などの CLI / エディタツールにダウンロードすると、75 種類以上の FinMind データセットを自然言語で検索し、**実際にデータを取得**できます。API パラメータを自分で組み立てる必要はありません。

!!! tip "その他の連携方法"
    - ウェブ版の ChatGPT / Claude：[llms.txt](Llms.md) を使います。インストールは不要です。
    - MCP 対応のツール：[MCP Server](Mcp.md) を使います。ツールが自動的に呼び出します。

!!! abstract "このページの目次"
    - [インストール](#install)：[① Skill のダウンロード](#download) · [② Token の設定](#token) · [③ 使い方](#usage)
    - [使用例](#examples)：株価、需給、ファンダメンタル、先物・オプション、マクロ経済、チャート、高度な分析

## インストール { #install }

### ステップ 1: Skill のダウンロード { #download }

??? note "🍎 macOS / Linux のインストールコマンド"
    === "Claude Code"
        ```bash
        mkdir -p ~/.claude/commands
        curl -o ~/.claude/commands/finmind.md https://raw.githubusercontent.com/FinMind/FinMind/master/.claude/commands/finmind.md
        ```
    === "Codex"
        ```bash
        curl -o AGENTS.md https://raw.githubusercontent.com/FinMind/FinMind/master/.claude/commands/finmind.md
        ```
    === "Cursor"
        ```bash
        mkdir -p .cursor/rules
        curl -o .cursor/rules/finmind.mdc https://raw.githubusercontent.com/FinMind/FinMind/master/.claude/commands/finmind.md
        ```
    === "Windsurf"
        ```bash
        curl -o .windsurfrules https://raw.githubusercontent.com/FinMind/FinMind/master/.claude/commands/finmind.md
        ```
    === "Gemini"
        ```bash
        curl -o GEMINI.md https://raw.githubusercontent.com/FinMind/FinMind/master/.claude/commands/finmind.md
        ```

??? note "🪟 Windows（PowerShell）のインストールコマンド"
    Windows 10/11 には `curl.exe` が標準で入っています。上記のコマンドの代わりに、次の PowerShell 版を使ってください（必ず `curl.exe` と入力してください。PowerShell の `curl` は `Invoke-WebRequest` のエイリアスで、構文が異なります）。
    === "Claude Code"
        ```powershell
        mkdir $HOME\.claude\commands -Force
        curl.exe -o $HOME\.claude\commands\finmind.md https://raw.githubusercontent.com/FinMind/FinMind/master/.claude/commands/finmind.md
        ```
    === "Codex"
        ```powershell
        curl.exe -o AGENTS.md https://raw.githubusercontent.com/FinMind/FinMind/master/.claude/commands/finmind.md
        ```
    === "Cursor"
        ```powershell
        mkdir .cursor\rules -Force
        curl.exe -o .cursor\rules\finmind.mdc https://raw.githubusercontent.com/FinMind/FinMind/master/.claude/commands/finmind.md
        ```
    === "Windsurf"
        ```powershell
        curl.exe -o .windsurfrules https://raw.githubusercontent.com/FinMind/FinMind/master/.claude/commands/finmind.md
        ```
    === "Gemini"
        ```powershell
        curl.exe -o GEMINI.md https://raw.githubusercontent.com/FinMind/FinMind/master/.claude/commands/finmind.md
        ```

    > **WSL** または **Git Bash** をお使いの場合は、上記の macOS / Linux のコマンドをそのまま使えます。

### ステップ 2: Token の設定 { #token }

[FinMind](https://finmindtrade.com/analysis/#/account/register) で会員登録してメールアドレスを認証すると、Token を取得できます。

??? note "🍎 macOS / Linux で Token を設定"
    ```bash
    export FINMIND_TOKEN="your_token_here"
    ```

    `~/.bashrc` または `~/.zshrc` に追加しておくと、ターミナルを開くたびに自動で読み込まれるのでおすすめです。

??? note "🪟 Windows（PowerShell）で Token を設定"
    PowerShell では `export` ではなく、次のように設定します：

    ```powershell
    $env:FINMIND_TOKEN="your_token_here"   # 現在のターミナルでのみ有効
    setx FINMIND_TOKEN "your_token_here"   # 永続的に保存（ターミナルを開き直すと有効になります）
    ```

    **WSL** または **Git Bash** の場合、`export` と `~/.bashrc` の書き方は macOS / Linux と同じです。

### ステップ 3: 使い方 { #usage }

Claude Code で `/finmind` と入力し、続けて検索したい内容を入力します：

```
/finmind TSMC の直近1か月の株価
```

## 使用例 { #examples }

> 以下の検索では、先頭に `/finmind` を付けてください。[MCP](Mcp.md) をお使いの場合は、そのまま自然言語で質問できます。

### 株価の検索

```
/finmind TSMC の直近1か月の株価
```

> 期待される結果：TSMC（2330）の直近 1 か月の日次株価を表で返します。日付、始値、高値、安値、終値、出来高などのフィールドを含みます。

![TSMC の直近 1 か月の株価](../../img/tsmc_1m_price.png)

```
/finmind 2330 と 2317 の直近3か月の株価を比較
```

> 期待される結果：TSMC と鴻海（Foxconn）の直近 3 か月の株価をそれぞれ検索し、2 銘柄の終値の推移を表で比較します。

![2330 と 2317 の直近 3 か月の株価比較](../../img/compare_2330_2317.png)

### 需給

```
/finmind 2330 の三大機関投資家の直近1週間の売買
```

> 期待される結果：TSMC の直近 1 週間について、外国人投資家、投資信託、自己売買部門の日次の売買差引（単位：張、1張＝1,000株）を返します。

![2330 の三大機関投資家の直近 1 週間の売買](../../img/institutional_2330.png)

```
/finmind TSMC の外国人持株比率の推移
```

> 期待される結果：TSMC の外国人持株数（単位：張）と持株比率の過去データを表で返します。

![TSMC の外国人持株比率の推移](../../img/tsmc_foreign_shareholding.png)

### ファンダメンタル

```
/finmind TSMC の今年の月次売上高
```

> 期待される結果：TSMC の今年度の各月の売上高を返します。

![TSMC の今年の月次売上高](../../img/tsmc_monthly_revenue.png)

```
/finmind 2330 の過去5年の PER の推移
```

> 期待される結果：TSMC の過去 5 年間の株価収益率（PER）、株価純資産倍率（PBR）、配当利回りの履歴を返します。

### 先物・オプション

```
/finmind 台湾加権指数先物の期近限月の直近1週間の取引情報
```

> 期待される結果：台湾加権指数先物（TX）の直近 1 週間の日次の四本値、出来高、建玉などのデータを返します。

![台湾加権指数先物の期近限月の直近 1 週間の取引情報](../../img/taiex_futures_weekly.png)

```
/finmind 台湾加権指数オプションの三大機関投資家の本日の売買
```

> 期待される結果：台湾加権指数オプション（TXO）の本日の三大機関投資家の買い方・売り方の取引枚数と金額を返します。

### マクロ経済

```
/finmind 米ドル／台湾ドルの直近半年の為替レートの推移
```

> 期待される結果：直近半年間の USD/TWD の日次の直物買相場・売相場を返します。

![米ドル／台湾ドルの直近半年の為替レートの推移](../../img/usd_twd_exchange_rate.png)

```
/finmind FRB の過去10年の金利の推移
```

> 期待される結果：FED の過去 10 年間の金利調整の履歴を返します。

```
/finmind 直近1年の金価格の推移
```

> 期待される結果：直近 1 年間の日次の金価格を返します。

### チャート

```
/finmind TSMC の直近3か月のローソク足チャート
```

> 期待される結果：TSMC の直近 3 か月のローソク足チャートを作成し（四本値、移動平均線、出来高を含む）、画像ファイルとして保存します。

![TSMC 2330 Candlestick Chart](../../img/tsmc_3m_kbar.png)

```
/finmind 2330 と 2317 の直近半年の株価を比較してグラフを作成
```

> 期待される結果：2 銘柄の終値を比較する折れ線グラフを作成し、画像ファイルとして保存します。

![2330 vs 2317 Stock Comparison](../../img/stock_comparison_2330_2317.png)

```
/finmind 米ドルの直近1年の為替レートのグラフ
```

> 期待される結果：USD/TWD の為替レートの折れ線グラフを作成し、画像ファイルとして保存します。

### 高度な分析

```
/finmind TSMC と MediaTek の直近1年の株価リターンを比較
```

> 期待される結果：2 銘柄の直近 1 年間の累積リターンを計算し、表またはグラフで比較します。

```
/finmind 2330 の過去3年の配当方針をまとめて
```

> 期待される結果：TSMC の過去 3 年間の現金配当、株式配当、配当落ち日、支払日などの情報をまとめます。

```
/finmind 台湾加権指数の本日の5秒ごとの推移
```

> 期待される結果：本日の台湾加権指数の 5 秒ごとのリアルタイム値を返し、取引時間中の推移を示します。
