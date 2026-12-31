# Quick start with FinMind Finance data API

このページでは、FinMind data api の使い方を手早く紹介します

* :warning: note リクエスト数の制限

    リクエストの上限：600/hour。token なしの場合は 300/hour。<br>
    [FinMind](https://finmindtrade.com/analysis/#/account/register) で会員登録してメールアドレスを認証した後、API のリクエストに `token` パラメータを付けると、上限を 600/hr に引き上げられます。<br>
    token は、[公式サイト](https://finmindtrade.com/analysis/#/account/login)にログインすると取得できます。

## FinMind data api の 4 種類の API

- ログイン API

    ログインして token を取得します。データ取得時に token を付けると、使用上限が引き上げられます
    
    ```
    https://api.finmindtrade.com/api/v4/login
    ```

- データ取得 API

    使いたいデータセットを指定してデータを取得します。たとえば台湾株の個別銘柄の価格を調べるには、TaiwanStockPrice データセットを使います
    
    ```
    https://api.finmindtrade.com/api/v4/data
    ```

- データパラメータ一覧を取得する API

    データセットによっては、選択が必要なパラメータがあります。指定できる値がわからない場合は、
    この API で確認できます。たとえば為替データにどの通貨があるかわからないときは、
    データセットに TaiwanExchangeRate を指定すると、台湾ドルとの交換レートがある通貨の一覧を取得できます

    ```
    https://api.finmindtrade.com/api/v4/datalist
    ```

- フィールド名の中国語・英語対照を取得する API

    データセットによっては、フィールド名が英語のみでわかりにくいことがあります。この API で中国語の名称を調べられます。
    たとえば貸借対照表の **AccountsPayable** は、この API で調べると中国語で **應付帳款**（買掛金）であることがわかり、データを理解する助けになります 

    ```
    https://api.finmindtrade.com/api/v4/translation
    ```

## API の説明

#### login

```
POST: https://api.finmindtrade.com/api/v4/login

```

リクエストパラメータ:

パラメータ名       | 型  | 必須	| 説明
--------------|:-----:|-----:|------------------------
user_id       | str |  N | ユーザー id。アカウントを登録すると使用上限が増えます。ぜひ[ご登録](https://finmindtrade.com/analysis/#/account/register)ください
password      | str |  N | ユーザーのパスワード。アカウントを登録すると使用上限が増えます。ぜひ[ご登録](https://finmindtrade.com/analysis/#/account/register)ください

```
response: token
```


#### データ取得 API

```
GET: https://api.finmindtrade.com/api/v4/data

```

リクエストパラメータ:

パラメータ名       | 型  | 必須	| 説明
--------------|:-----:|-----:|------------------------
dataset       | str |  Y | データセット名
data_id       | str |  N | データコード
start_date    | str |  N | 開始日。end_date と一緒に指定すると start_date から end_date までのデータを返し、単独で指定すると最新のデータまでを返します。start_date と end_date の少なくとも一方を指定してください
end_date      | str |  N | 終了日。start_date と一緒に指定すると start_date から end_date までのデータを返し、単独で指定すると end_date までのデータを返します。start_date と end_date の少なくとも一方を指定してください
token         | str |  N | ユーザーの token。先に[ログイン](https://finmind.github.io/ja/login/)して token を取得してください

#### データパラメータ一覧を取得する API

```
GET: https://api.finmindtrade.com/api/v4/datalist?
```

リクエストパラメータ:

パラメータ名       | 型  | 必須	| 説明
--------------|:-----:|-----:|------------------------
dataset       | str |  Y | データセット名
user_id       | str |  N | ユーザー id。アカウントを登録すると使用上限が増えます。ぜひ[ご登録](https://finmindtrade.com/analysis/#/account/register)ください
password      | str |  N | ユーザーのパスワード。アカウントを登録すると使用上限が増えます。ぜひ[ご登録](https://finmindtrade.com/analysis/#/account/register)ください

#### フィールド名の中国語・英語対照を取得する API

```
GET: https://api.finmindtrade.com/api/v4/translation?
```

リクエストパラメータ:

パラメータ名       | 型  | 必須	| 説明
--------------|:-----:|-----:|------------------------
dataset       | str |  Y | データセット名
user_id       | str |  N | ユーザー id。アカウントを登録すると使用上限が増えます。ぜひ[ご登録](https://finmindtrade.com/analysis/#/account/register)ください
password      | str |  N | ユーザーのパスワード。アカウントを登録すると使用上限が増えます。ぜひ[ご登録](https://finmindtrade.com/analysis/#/account/register)ください


