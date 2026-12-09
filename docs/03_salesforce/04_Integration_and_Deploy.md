# Salesforce④：外部連携とデプロイ（Salesforce CLI）

> **#11** ／ 講義6時間 + 課題2時間
> 前提知識: [Salesforce③：Lightning Web Components（LWC）](03_LWC.md)（#10）

!!! env "使用する環境（確認日：2026-12-09）"
    - 環境: #8 で取得した Salesforce Developer Edition（[Salesforce①](01_Admin_Objects_Flow.md) を参照）と、#10 で準備した VS Code・Salesforce CLI・プロジェクト `training-app`（[Salesforce③](03_LWC.md) を参照）
    - テスト用の公開 API: [JSONPlaceholder](https://jsonplaceholder.typicode.com/guide/)（無料・登録不要・認証不要。送ったデータは実際には保存されない、練習用の API）
    - Salesforce CLI のコマンドの一覧: [Salesforce CLI コマンドリファレンス](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/)
    - 条件や画面の名前は変わることがあります。受講前に公式ページで最新の内容を確認してください。

## 今回のスケジュール（8時間）

| 時間 | 内容 | 対応セクション |
|---|---|---|
| **9:00-10:30** | 連携の方式と、OAuth 2.0 による認証の流れ | セクション1 |
| **10:30-12:00** | Salesforce CLI で REST API を試す、データの一括登録 | セクション2 |
| **12:00-13:00** | 昼休憩 | — |
| **13:00-14:30** | Apex から外部の REST API を呼び出す（指定ログイン情報・外部ログイン情報）、独自の REST API の概要 | セクション3 |
| **14:30-16:00** | メタデータの取得・デプロイ、package.xml、リリース手順の考え方 | セクション4 |
| **16:00-18:00** | 課題 | — |

## この回のゴール

- Salesforce の主な連携の方式（REST API、外部への呼び出し、プラットフォームイベント）と使い分けを説明できる
- OAuth 2.0 による認証の流れと、外部クライアントアプリケーション（接続アプリケーション）の役割を説明できる
- Salesforce CLI のコマンドで REST API を呼び出し、レコードを取得・登録できる。CSV のデータを一括登録できる
- 指定ログイン情報・外部ログイン情報を設定し、Apex から外部の REST API を呼び出せる。`HttpCalloutMock` でテストを書ける
- package.xml でメタデータを取得・デプロイでき、リリース手順（検証、反映、確認、元に戻す方法）を説明できる

---

## はじめに：この回の位置付け

#8〜#10 で、「研修申込管理」アプリを Salesforce の中で作り上げました。
実際の業務では、Salesforce だけで仕事が終わることはほとんどありません。**ほかのシステムとデータをやり取りする（連携する）** ことと、**作ったものを安全に本番の組織へ反映する（リリースする）** ことが必要です。

| この回で作るもの・行うこと | セクション |
|---|---|
| CLI から REST API を呼んで研修を登録・更新する | 2 |
| CSV で研修・申込を一括登録する | 2、課題1 |
| Apex から外部の API にお知らせを送る（`TrainingNoticeService`） | 3 |
| 研修が「確定」になったら、自動でお知らせを送る | 課題2 |
| package.xml を使って取得・検証・デプロイする | 4、課題3 |

> **この回で作る「Apex から外部の API を呼ぶ」仕組みは、総合演習（#21）でそのまま使います。** 総合演習では、送り先を練習用の API から kintone に変え、商談が成立したら kintone にレコードを作ります。設定の手順とコードの形は同じなので、「どこを変えれば送り先を変えられるか」を意識して進めてください。

---

## 【9:00-10:30】 セクション1: 連携の方式と OAuth 2.0

### 1.1 システム連携とは（9:00-9:20）

**システム連携** とは、別々のシステムの間でデータをやり取りし、同じ情報を二度入力しなくて済むようにすることです。

```mermaid
flowchart LR
  SF["Salesforce<br>（研修申込管理）"]
  HR["人事システム<br>（社員の情報）"]
  NT["お知らせの仕組み<br>（チャット・メール）"]
  KT["kintone<br>（受注・作業）"]
  HR -- "社員の情報を<br>受け取る（受信）" --> SF
  SF -- "研修の確定を<br>知らせる（送信）" --> NT
  SF -- "商談の成立を<br>伝える（#21）" --> KT
```

連携を考えるときは、次の観点で整理します。

| 観点 | 選択肢 | 例 |
|---|---|---|
| 向き | **受信**（外から Salesforce へ）／**送信**（Salesforce から外へ） | 人事システムが社員を登録する／Salesforce が確定を知らせる |
| タイミング | **リアルタイム**（その都度）／**バッチ**（夜間にまとめて） | 申込のたびに送る／毎晩 0 時に CSV をまとめて取り込む |
| 待ち方 | **同期**（相手の返事を待つ）／**非同期**（送ったら先に進む） | 画面で「送信中…」と待つ／裏で送っておき、結果はあとで確認 |
| 件数 | 1件ずつ／大量（数万件） | 申込1件／移行データ10万件 |

### 1.2 Salesforce の連携の方式（9:20-9:45）

Salesforce には、連携のための仕組みが最初から用意されています。

| 方式 | 向き | 内容 | この回 |
|---|---|---|---|
| **REST API** | 受信 | 外のシステムが、HTTP でレコードの取得・登録・更新・削除を行う | 🖐 セクション2 |
| **Bulk API 2.0** | 受信 | CSV で数万〜数百万件をまとめて登録・取得する | 🖐 セクション2 |
| SOAP API | 受信 | XML でやり取りする古くからの API。新しく作る連携では REST API が多い | 紹介のみ |
| **Apex のコールアウト** | 送信 | Apex から外のシステムの API を呼ぶ | 🖐 セクション3 |
| **Apex REST** | 受信 | Apex で独自の API を作り、外から呼べるようにする | 概要のみ（3.6） |
| **プラットフォームイベント** | 受信・送信 | 「研修が確定した」などの出来事（イベント）を発行し、受け取りたい仕組みが受け取る | 紹介のみ |
| 変更データキャプチャ | 送信 | レコードの変更を、外の仕組みに自動で知らせる | 紹介のみ |

#### プラットフォームイベントの考え方

コールアウトは「Salesforce が相手を直接呼ぶ」方式です。相手が増えるたびに Apex を直す必要があります。
プラットフォームイベントは「Salesforce は出来事を発行するだけで、受け取る側が自分で取りに来る」方式です。

```mermaid
flowchart LR
  subgraph A["コールアウト（直接呼ぶ）"]
    A1["Salesforce"] --> A2["システムA"]
    A1 --> A3["システムB"]
  end
  subgraph B["プラットフォームイベント（発行して、受け取ってもらう）"]
    B1["Salesforce"] -- "発行" --> B2["イベント<br>（研修確定）"]
    B2 -- "受け取る" --> B3["システムA"]
    B2 -- "受け取る" --> B4["Flow・Apex"]
  end
```

相手が1つで、すぐに結果を知りたいときはコールアウト、受け取る側が複数・あとから増える可能性があるときはプラットフォームイベントが向いています。くわしくは [プラットフォームイベントの開発者ガイド](https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/) を参照してください。

> **Flow からも外部の API を呼べます。** Flow の「HTTP コールアウト」の機能を使うと、プログラムを書かずに簡単な呼び出しができます。設定の考え方（指定ログイン情報を使う）はこの回の Apex と同じです。条件が複雑な場合やテストを自動で行いたい場合は Apex を使います。

### 1.3 REST API の仕組み（9:45-10:05）

**REST API** は、HTTP（Web ページを見るときと同じ通信の決まり）でデータをやり取りする API です。
「どのデータに（URL）」「何をするか（メソッド）」を指定して送り、結果を **JSON** という形式で受け取ります。

| メソッド | 意味 | Salesforce の URL の例 |
|---|---|---|
| GET | 取得する | `/services/data/v66.0/sobjects/Training__c/レコードID` |
| POST | 新しく作る | `/services/data/v66.0/sobjects/Training__c` |
| PATCH | 一部を更新する | `/services/data/v66.0/sobjects/Training__c/レコードID` |
| DELETE | 削除する | `/services/data/v66.0/sobjects/Training__c/レコードID` |
| GET | SOQL で検索する | `/services/data/v66.0/query?q=SOQLの文` |

URL の `v66.0` は **API の版** です。Salesforce は年に3回、新しい版を出します。古い版も一定の期間は使えるので、連携の仕組みは「どの版で作ったか」を決めて記録しておきます。

結果の **ステータスコード**（3けたの数字）で、成功か失敗かがわかります。

| ステータスコード | 意味 |
|---|---|
| 200 | 成功（取得・検索） |
| 201 | 成功（作成した） |
| 204 | 成功（返す内容はない。更新・削除） |
| 400 | 送った内容が正しくない（項目名の誤り、必須項目がない など） |
| 401 | 認証されていない（アクセストークンがない・期限切れ） |
| 403 | 権限がない |
| 404 | 指定した URL・レコードが見つからない |
| 500 番台 | 相手のシステムの中でエラーが起きた |

#### JSON の読み方

JSON は、#10 の JavaScript のオブジェクトと同じ書き方で、データを文字で表す形式です。

```json
{
  "Name": "情報セキュリティ研修",
  "Date__c": "2027-02-10",
  "Capacity__c": 30,
  "Status__c": "募集中",
  "Tags": ["必須", "全社員"]
}
```

| 書き方 | 意味 |
|---|---|
| `{ }` | オブジェクト（名前と値の組の集まり） |
| `"名前": 値` | 名前は必ずダブルクォートで囲む |
| `"文字列"`、`30`、`true` | 文字列、数値、真偽値 |
| `[ ]` | 配列（値の並び） |

### 1.4 OAuth 2.0 による認証（10:05-10:30）

REST API を呼ぶには、「誰が」「どの権限で」呼んでいるかを Salesforce に証明する必要があります。
Salesforce は **OAuth 2.0** という決まりで認証し、成功すると **アクセストークン**（一定の時間だけ使える通行証）を発行します。API を呼ぶときは、このアクセストークンを付けて送ります。

#### パスワードを相手に渡さない仕組み

OAuth 2.0 の特徴は、**連携するアプリにパスワードを渡さない** ことです。利用者は Salesforce のログイン画面で直接ログインし、「このアプリに、自分の権限での操作を許可する」と承認します。アプリが受け取るのはアクセストークンだけです。

#10 で使った `sf org login web` は、まさにこの流れです。

```mermaid
sequenceDiagram
  participant U as 利用者
  participant C as Salesforce CLI（アプリ）
  participant L as Salesforce のログイン画面
  participant A as Salesforce の API
  U->>C: sf org login web を実行
  C->>L: ブラウザでログイン画面を開く
  U->>L: ユーザー名・パスワードでログインし「許可」
  L-->>C: 認可コード（一度だけ使える引換券）
  C->>L: 認可コードをアクセストークンに引き換え
  L-->>C: アクセストークン（と更新用のトークン）
  C->>A: アクセストークンを付けて API を呼ぶ
  A-->>C: 結果（JSON）
```

この流れを **認可コードフロー（Web サーバーフロー）** と呼びます。CLI は、更新用のトークン（リフレッシュトークン）を手元に保存しているので、次回からはログインし直さずに API を呼べます。

#### 人が介在しない連携の場合

夜間の自動処理など、ブラウザでログインする人がいない連携では、**クライアントクレデンシャルフロー** などを使います。
あらかじめ「このアプリは、この連携用ユーザーの権限で動く」と Salesforce に設定しておき、アプリは自分の ID と秘密の値（コンシューマー鍵・コンシューマーの秘密）でアクセストークンを受け取ります。

| フロー | 使う場面 | ログインする人 |
|---|---|---|
| 認可コードフロー（Web サーバーフロー） | 利用者が自分の権限でアプリを使う（CLI、Web アプリ） | 利用者 |
| クライアントクレデンシャルフロー | システム間の自動連携 | いない（連携用ユーザーの権限で動く） |
| JWT ベアラーフロー | システム間の自動連携（証明書で認証する）。CI/CD でのデプロイにも使う | いない |

#### 外部クライアントアプリケーションと接続アプリケーション

外のシステムが OAuth 2.0 で Salesforce に接続するには、Salesforce 側に **「どのアプリに、どのフロー・どの範囲で接続を許可するか」** を登録します。

| 名前 | 状況（2026-12-09 時点） |
|---|---|
| **外部クライアントアプリケーション**（External Client App） | 新しい仕組み。**新しく連携を作るときはこちらを使う**。設定 → クイック検索「外部クライアントアプリケーションマネージャー」から作る |
| **接続アプリケーション**（Connected App） | 従来の仕組み。Spring '26 から、新しく作ることが初期設定で制限された。既にあるものは引き続き動く |

古い資料や記事では「接続アプリケーションを作る」と書かれていることが多いので注意してください。最新の作り方は Trailhead の [外部クライアントアプリケーションで連携を作るプロジェクト](https://trailhead.salesforce.com/content/learn/projects/build-integrations-with-external-client-apps) などで確認してください。

> **Salesforce CLI は、Salesforce が用意したアプリとして既に登録されています。** そのため `sf org login web` では、自分で外部クライアントアプリケーションを作る必要はありません。この回のハンズオンでも作りません。外のシステム（自社の Web システムなど）から Salesforce の API を呼ぶ仕組みを作るときに必要になります。

#### 受信と送信で、認証の向きが逆になる

| 向き | 認証の考え方 | 設定する場所 |
|---|---|---|
| 受信（外 → Salesforce） | 外のシステムが **Salesforce に** 認証する | 外部クライアントアプリケーション |
| 送信（Salesforce → 外） | Salesforce が **外のシステムに** 認証する | 外部ログイン情報・指定ログイン情報（セクション3） |

---

## 【10:30-12:00】 セクション2: Salesforce CLI で REST API を試す、データの一括登録

### 2.1 REST API を呼ぶコマンド（10:30-10:40）

Salesforce CLI の **`sf api request rest`** コマンドを使うと、#10 で認証した組織に対して、REST API を直接呼べます。アクセストークンは CLI が自動で付けてくれます。

```bash
sf api request rest '呼ぶURL' --method メソッド --body '送る内容' --target-org 組織の別名
```

| オプション | 意味 |
|---|---|
| `--method`（`-X`） | GET・POST・PATCH・DELETE など。省略すると GET |
| `--body`（`-b`） | 送る内容。`@ファイル名` と書くと、ファイルの中身を送る |
| `--header`（`-H`） | HTTP ヘッダーを付ける（例：`'Content-Type: application/json'`） |
| `--include`（`-i`） | 結果に、ステータスコードとヘッダーも表示する |
| `--target-org`（`-o`） | 操作する組織 |

!!! handson "ハンズオン：使える API の版を確認する"
    1. VS Code で `training-app` を開き、ターミナルを開く
    2. 次のコマンドを実行し、使える API の版の一覧が JSON で表示されることを確認する（一覧の最後が最新の版）
    3. 初めて実行したときに、ベータ版である旨のメッセージや、必要な部品の自動インストールの確認が出ることがあります。表示に従って進めてください

```bash
sf api request rest '/services/data/' --target-org training-dev
```

この教材では `v66.0` で書きます。一覧にもっと新しい版があれば、その版に置き換えても動きます。

> **`sf api request rest` は比較的新しいコマンドです。** 使い方が変わることがあるので、うまく動かないときは `sf api request rest --help` で最新の使い方を確認してください。

### 2.2 ハンズオン：レコードを取得する（10:40-10:55）

!!! handson "ハンズオン：REST API で研修を取得する"
    1. SOQL で研修を検索する（下の1つ目のコマンド）。空白は `+` に置き換えて書く
    2. 結果の `records` の中から、研修を1件選び、`Id` の値をコピーする
    3. 2つ目のコマンドの `レコードID` をコピーした値に置き換えて実行し、研修1件のすべての項目が返ることを確認する
    4. 3つ目のコマンドで、取得する項目を絞れることを確認する
    5. 同じ検索を `sf data query` でも実行し、結果の表示の違いを比べる

```bash
# 1. SOQL で検索する
sf api request rest '/services/data/v66.0/query?q=SELECT+Id,Name,Date__c,Status__c+FROM+Training__c+ORDER+BY+Date__c' --target-org training-dev

# 2. ID を指定して1件取得する
sf api request rest '/services/data/v66.0/sobjects/Training__c/レコードID' --target-org training-dev

# 3. 項目を絞って取得する
sf api request rest '/services/data/v66.0/sobjects/Training__c/レコードID?fields=Name,Capacity__c,Status__c' --target-org training-dev
```

```bash
# 5. 同じ検索を、データ操作用のコマンドで行う（表の形で見やすく表示される）
sf data query --query "SELECT Id, Name, Date__c, Status__c FROM Training__c ORDER BY Date__c" --target-org training-dev
```

検索の結果は、次のような JSON です（値は例）。

```json
{
  "totalSize": 2,
  "done": true,
  "records": [
    {
      "attributes": {
        "type": "Training__c",
        "url": "/services/data/v66.0/sobjects/Training__c/a01xx0000000001AAA"
      },
      "Id": "a01xx0000000001AAA",
      "Name": "ビジネスマナー研修",
      "Date__c": "2027-01-20",
      "Status__c": "募集中"
    },
    {
      "attributes": {
        "type": "Training__c",
        "url": "/services/data/v66.0/sobjects/Training__c/a01xx0000000002AAA"
      },
      "Id": "a01xx0000000002AAA",
      "Name": "Excel 入門",
      "Date__c": "2027-01-27",
      "Status__c": "確定"
    }
  ]
}
```

| 項目 | 意味 |
|---|---|
| `totalSize` | 条件に合う件数 |
| `done` | すべて返したか。件数が多いと `false` になり、`nextRecordsUrl` で続きを取りに行く |
| `records` | レコードの配列 |

### 2.3 ハンズオン：レコードを登録・更新・削除する（10:55-11:15）

!!! handson "ハンズオン：REST API で研修を登録・更新・削除する"
    1. プロジェクトの直下に `data` フォルダを作り、下の `training.json` と `training-update.json` を保存する
    2. 登録のコマンドを実行し、`"success": true` と、作られた `id` が返ることを確認する
    3. 返った `id` を使って、更新のコマンドを実行する。`--include` を付けているので、`204` と表示されることを確認する
    4. 組織の研修タブで、定員が 40 に変わっていることを確認する
    5. 削除のコマンドを実行し、`204` が返ることと、研修タブからなくなったことを確認する
    6. わざと誤った内容を送ってみる（下の「エラーを確かめる」）

**data/training.json**

```json
{
  "Name": "情報セキュリティ研修",
  "Date__c": "2027-02-10",
  "Capacity__c": 30,
  "Status__c": "募集中"
}
```

**data/training-update.json**

```json
{
  "Capacity__c": 40
}
```

```bash
# 登録（POST）
sf api request rest '/services/data/v66.0/sobjects/Training__c' --method POST --header 'Content-Type: application/json' --body '@data/training.json' --target-org training-dev

# 更新（PATCH）。レコードID は登録で返った id に置き換える
sf api request rest '/services/data/v66.0/sobjects/Training__c/レコードID' --method PATCH --header 'Content-Type: application/json' --body '@data/training-update.json' --include --target-org training-dev

# 削除（DELETE）
sf api request rest '/services/data/v66.0/sobjects/Training__c/レコードID' --method DELETE --include --target-org training-dev
```

登録の結果の例：

```json
{
  "id": "a01xx0000000003AAA",
  "success": true,
  "errors": []
}
```

> **`'@data/training.json'` はシングルクォートで囲んでください。** Windows の PowerShell では、`@` で始まる値をそのまま書くと別の意味に解釈されることがあります。

#### エラーを確かめる

`data/training-error.json` を次の内容で作り、登録のコマンドの `--body` をこのファイルに変えて、`--include` を付けて実行します。

```json
{
  "Name": "項目名を間違えた研修",
  "Capasity__c": 30
}
```

`400` が返り、次のようなエラーの JSON が表示されます（文言は例）。

```json
[
  {
    "message": "No such column 'Capasity__c' on sobject of type Training__c",
    "errorCode": "INVALID_FIELD"
  }
]
```

連携の不具合を調べるときは、**ステータスコード** と **errorCode** を最初に見ます。

#### データ操作用のコマンドとの関係

CLI には、REST API を意識せずにデータを操作するコマンドもあります。中では同じ API を使っています。

| やりたいこと | REST API を直接呼ぶ | データ操作用のコマンド |
|---|---|---|
| 検索 | `sf api request rest '/services/data/v66.0/query?q=…'` | `sf data query --query "…"` |
| 1件登録 | `sf api request rest '…/sobjects/Training__c' --method POST` | `sf data create record --sobject Training__c --values "Name='研修名' Capacity__c=30"` |
| 1件更新 | `sf api request rest '…/sobjects/Training__c/ID' --method PATCH` | `sf data update record --sobject Training__c --record-id ID --values "Capacity__c=40"` |
| 大量の登録 | （Bulk API 2.0 を直接使う） | `sf data import bulk`（2.5） |

ふだんのデータ確認には `sf data` のコマンドが便利です。`sf api request rest` は、**外のシステムが送ってくるのと同じ形で API を試したいとき**（連携の設計・不具合の調査）に使います。

### 2.4 ハンズオン：データインポートウィザードで一括登録する（11:15-11:35）

画面から CSV を取り込む標準の機能が **データインポートウィザード** です。プログラムやツールを入れずに、管理者が数万件までのレコードを取り込めます。

まず、取り込む CSV を作ります。**1行目は項目名、2行目からがデータ** です。文字コードは **UTF-8** で保存します（Excel で作る場合は「CSV UTF-8」形式で保存します）。

**data/trainings-wizard.csv**

```text
研修名,開催日,定員,状態
コンプライアンス研修,2027-03-03,50,募集中
新任管理職研修,2027-03-10,12,募集中
プレゼンテーション研修,2027-03-17,20,募集中
```

!!! handson "ハンズオン：研修を3件取り込む"
    1. 設定 → クイック検索に「データインポートウィザード」と入力 → **データインポートウィザード** を開く
    2. **ウィザードを起動する** をクリックする
    3. **カスタムオブジェクト** のタブで **研修** を選ぶ
    4. **新規レコードを追加** を選ぶ
    5. 右側に `trainings-wizard.csv` をドラッグし、文字コードが UTF-8 になっていることを確認して **次へ**
    6. 項目の対応付けの画面で、CSV の列（研修名・開催日・定員・状態）が研修の項目に対応付いていることを確認する。対応付いていない列は **対応付け** をクリックして項目を選ぶ
    7. **次へ** → 内容を確認して **インポートを開始**
    8. 完了の画面の案内に従い、設定 → クイック検索「一括データ読み込みジョブ」で、このジョブの **処理済みレコード数** と **失敗したレコード数** を確認する
    9. 研修タブで、3件が登録されたことを確認する

| | データインポートウィザード | CLI の一括登録コマンド |
|---|---|---|
| 操作 | 画面で行う | コマンドで行う |
| 件数の目安 | 5万件まで | 数百万件まで（Bulk API 2.0） |
| 重複のチェック | 取り込み時に設定できる（標準オブジェクトの一部など） | なし（必要なら事前に確認する） |
| 繰り返し | 毎回、画面を操作する | 同じコマンドを何度でも実行できる。手順書に書きやすい |
| 使う人 | 管理者、業務の担当者 | 開発者、移行の担当者 |

対応しているオブジェクトや件数の上限は、[Salesforce ヘルプ](https://help.salesforce.com/) で「データインポートウィザード」を検索して最新の情報を確認してください。

### 2.5 ハンズオン：CLI で一括登録する（11:35-12:00）

CLI の **`sf data import bulk`** は、Bulk API 2.0 を使って CSV を一括登録します。
ここでは、研修1件に対して申込を3件まとめて登録します。申込は研修と主従関係なので、CSV に **親の研修の ID** を入れます。

!!! handson "ハンズオン：申込を CSV で一括登録する"
    1. 下の検索のコマンドで、「コンプライアンス研修」の ID を調べる
    2. 下の `applications.csv` を作り、`研修ID` を調べた ID に置き換えて保存する（1行目は **API 参照名** で書く）
    3. 一括登録のコマンドを実行する。`--wait 10` は「最大10分、終わるまで待つ」という意味
    4. 表示された結果で、処理した件数・成功した件数・失敗した件数を確認する。**ジョブ ID**（`750` で始まる値）をメモしておく
    5. 結果のコマンドで、もう一度件数を確認する。失敗したレコードがあれば、失敗の理由が書かれた CSV が作られるので開いてみる
    6. 研修「コンプライアンス研修」のレコードページで、申込が3件増え、#10 で置いた「申込の状況」の残りの席数が減ったことを確認する

```bash
# 1. 研修の ID を調べる
sf data query --query "SELECT Id, Name FROM Training__c WHERE Name = 'コンプライアンス研修'" --target-org training-dev
```

**data/applications.csv**

```text
Training__c,Name,Email__c
研修ID,佐藤 花子,sato@example.com
研修ID,鈴木 一郎,suzuki@example.com
研修ID,高橋 次郎,takahashi@example.com
```

```bash
# 3. 一括登録する
sf data import bulk --file data/applications.csv --sobject Application__c --wait 10 --target-org training-dev

# 5. ジョブの結果を確認する（ジョブID は 4. でメモした値）
sf data bulk results --job-id ジョブID --target-org training-dev
```

> **CSV の1行目は API 参照名です。** データインポートウィザードは画面で対応付けをしますが、CLI の一括登録は1行目の名前でそのまま項目を探します。#8 で受講者名を `Name` 項目にした場合は、`Name` を `Name` にしてください。

> **改行コードに注意してください。** CLI は、Windows では CRLF、macOS では LF の改行を前提に CSV を読みます。別の OS で作った CSV を使うときは `--line-ending CRLF` または `--line-ending LF` で指定します。

| 関連するコマンド | 用途 |
|---|---|
| `sf data import resume --job-id ジョブID` | `--wait` の時間内に終わらなかったジョブの完了を待つ |
| `sf data export bulk --query "…" --output-file 出力ファイル.csv --result-format csv` | 大量のレコードを CSV に書き出す（移行前のバックアップなどに使う） |
| `sf data upsert bulk` | 外部 ID の項目を使って、あれば更新・なければ登録する |
| `sf data import tree` | 親子のレコードを JSON でまとめて登録する（開発用のサンプルデータの準備に便利） |

---

## 【13:00-14:30】 セクション3: Apex から外部の REST API を呼び出す

### 3.1 コールアウトの全体像（13:00-13:15）

Apex から外のシステムの API を呼ぶことを **コールアウト** と呼びます。
呼び出し先の URL や認証の情報は、コードに直接書かず、設定画面の **指定ログイン情報** と **外部ログイン情報** に登録します。

```mermaid
flowchart LR
  subgraph SF["Salesforce"]
    AP["Apex<br>callout:Training_Notice_API/posts"]
    NC["指定ログイン情報<br>Training_Notice_API<br>（URL）"]
    EC["外部ログイン情報<br>Training_Notice_EC<br>（認証の方法・秘密の値）"]
    PS["権限セット<br>（誰が使えるか）"]
  end
  EXT["外部の API<br>（今回は JSONPlaceholder）"]
  AP --> NC
  NC --> EC
  PS -. "使ってよい" .-> EC
  NC -- "HTTPS で送信" --> EXT
```

| 設定 | 何を持つか | 例 |
|---|---|---|
| **指定ログイン情報**（Named Credential） | 呼び出し先の URL。どの外部ログイン情報を使うか | `https://jsonplaceholder.typicode.com` |
| **外部ログイン情報**（External Credential） | 認証の方法（OAuth 2.0、独自のヘッダーなど）と、パスワードや API キーなどの秘密の値 | 「認証なし」に近い独自（Custom）の方法 |
| **プリンシパル** | 外部ログイン情報の中の「認証の情報の1セット」。全員で共有する（指定ユーザー）か、利用者ごとか | 全員で共有する1セット |
| **権限セット** | どのユーザーがそのプリンシパルを使えるか | 「研修お知らせ API 利用」 |

こうしておく理由：

- **URL や秘密の値を変えても、コードを直さなくてよい**（テスト用の送り先から本番の送り先に切り替える、API キーを更新する）
- **秘密の値がコードやソース管理に残らない**
- **誰が外部に送れるかを、権限セットで管理できる**

> **#21 の kintone への連携でも同じ形を使います。** kintone の場合は、指定ログイン情報の URL を kintone の環境の URL にし、外部ログイン情報に kintone の API トークンを登録して、HTTP ヘッダーで送ります（3.5 で考え方を説明します）。Apex のコードは、`callout:` のあとの名前と、送る JSON の形を変えるだけです。

### 3.2 テスト用の公開 API（13:15-13:20）

この回では、練習用の公開 API **[JSONPlaceholder](https://jsonplaceholder.typicode.com/guide/)** を使います。登録や認証なしで、無料で使えます。

| 呼び方 | 返るもの |
|---|---|
| `GET https://jsonplaceholder.typicode.com/todos/1` | 練習用のデータ1件（JSON） |
| `POST https://jsonplaceholder.typicode.com/posts` | 送った JSON に `"id": 101` を付けて返す（ステータスコード 201） |

> **JSONPlaceholder は、送ったデータを実際には保存しません。** 何度送っても同じ結果が返る練習用の API です。業務のデータ（個人の名前やメールアドレス）は送らないでください。このハンズオンでも、研修名と開催日だけを送ります。

### 3.3 ハンズオン：外部ログイン情報・指定ログイン情報・権限セットを作る（13:20-13:40）

!!! handson "ハンズオン：外部ログイン情報を作る"
    1. 設定 → クイック検索に「指定ログイン情報」と入力 → **指定ログイン情報** を開く
    2. **外部ログイン情報** のタブを開き、**新規** をクリックする
    3. 次の値を入力して **保存** する
        - 表示ラベル：`研修お知らせ API 外部ログイン情報`
        - 名前：`Training_Notice_EC`
        - 認証プロトコル：**カスタム**（Custom）
    4. 保存後の画面の **プリンシパル** の欄で **新規** をクリックする
    5. パラメーター名に `NoticePrincipal` と入力し、種別が **指定ユーザー**（Named Principal）であることを確認して **保存** する

!!! handson "ハンズオン：指定ログイン情報を作る"
    1. **指定ログイン情報** のタブに戻り、**新規** をクリックする
    2. 次の値を入力する
        - 表示ラベル：`研修お知らせ API`
        - 名前：`Training_Notice_API`
        - URL：`https://jsonplaceholder.typicode.com`
        - 外部ログイン情報：`研修お知らせ API 外部ログイン情報`
    3. 「コールアウトに有効」（Enabled for Callouts）のような項目があれば、オンになっていることを確認する
    4. **保存** する

!!! handson "ハンズオン：権限セットで使えるようにする"
    1. 設定 → クイック検索「権限セット」→ **新規** をクリックする
    2. 表示ラベルに `研修お知らせ API 利用`、API 参照名に `Training_Notice_API_User` と入力して **保存** する
    3. 権限セットの画面の **外部ログイン情報プリンシパルアクセス** を開き、**編集** をクリックする
    4. `Training_Notice_EC - NoticePrincipal` を「有効化された外部ログイン情報プリンシパル」に移して **保存** する
    5. **割り当ての管理** → **割り当てを追加** で、自分のユーザーに割り当てる

> **3.4 のコールアウトで「ユーザー外部ログイン情報」の参照権限がないというエラーが出るときは、** 同じ権限セットの **オブジェクト設定** で **ユーザー外部ログイン情報**（User External Credentials）を開き、参照の権限を付けてください。組織の設定や版によって必要な場合があります。最新の設定方法は [指定ログイン情報の用語集](https://developer.salesforce.com/docs/platform/named-credentials/references/named-credentials-reference/nc-glossary.html) や、Trailhead の [ログイン情報を作るプロジェクト](https://trailhead.salesforce.com/content/learn/projects/quick-start-create-http-callouts-with-flow-builder/create-the-credentials) で確認してください。

> **以前は「リモートサイトの設定」も必要でした。** 指定ログイン情報を使う呼び出しでは、リモートサイトの設定は不要です。古い資料で `req.setEndpoint('https://…')` と URL を直接書いている例は、この回の方法に置き換えて考えてください。

### 3.4 ハンズオン：HttpRequest・Http・HttpResponse で呼び出す（13:40-14:00）

コールアウトには、次の3つのクラスを使います。

| クラス | 役割 | 主なメソッド |
|---|---|---|
| `HttpRequest` | 送る内容（URL、メソッド、ヘッダー、本文）を組み立てる | `setEndpoint`、`setMethod`、`setHeader`、`setBody`、`setTimeout` |
| `Http` | 実際に送る | `send(リクエスト)` → `HttpResponse` を返す |
| `HttpResponse` | 返ってきた結果 | `getStatusCode`、`getBody`、`getHeader` |

URL は `callout:指定ログイン情報の名前` で始めます。その後ろに、API ごとのパス（`/posts` など）を付けます。

!!! handson "ハンズオン：TrainingNoticeService を作って動かす"
    1. 下のコマンドでクラスを作り、`TrainingNoticeService.cls` を下のコードで置き換えて保存する
    2. デプロイする
    3. `scripts/apex/notice.apex` を下の内容で作り、匿名 Apex として実行する
    4. 結果のログに、GET の結果（`"title"` を含む JSON）と、POST で返った番号 `101` が表示されることを確認する

```bash
sf apex generate class --name TrainingNoticeService --output-dir force-app/main/default/classes
```

**TrainingNoticeService.cls**

```apex
public with sharing class TrainingNoticeService {

    // 指定ログイン情報の名前。URL や認証の情報は設定画面で管理し、コードには書かない
    private static final String NAMED_CREDENTIAL = 'callout:Training_Notice_API';
    // 相手が返事をするまで待つ最大の時間（ミリ秒）
    private static final Integer TIMEOUT_MS = 20000;

    // 呼び出しに失敗したときに投げる例外
    public class NoticeException extends Exception {}

    // 練習用：GET でデータを1件取得し、本文をそのまま返す
    public static String getSample() {
        HttpRequest request = new HttpRequest();
        request.setEndpoint(NAMED_CREDENTIAL + '/todos/1');
        request.setMethod('GET');
        request.setTimeout(TIMEOUT_MS);

        HttpResponse response = new Http().send(request);
        if (response.getStatusCode() != 200) {
            throw new NoticeException('取得に失敗しました。ステータス：' + response.getStatusCode());
        }
        return response.getBody();
    }

    // 研修のお知らせを POST で送り、相手が付けた番号を返す
    public static Integer sendNotice(Training__c training) {
        // 送る内容を Map で組み立てて、JSON の文字列に変換する
        Map<String, Object> payload = new Map<String, Object>{
            'title' => '研修確定のお知らせ：' + training.Name,
            'body' => training.Name + ' は ' + String.valueOf(training.Date__c) + ' に開催が確定しました。',
            'userId' => 1
        };

        HttpRequest request = new HttpRequest();
        request.setEndpoint(NAMED_CREDENTIAL + '/posts');
        request.setMethod('POST');
        request.setHeader('Content-Type', 'application/json; charset=UTF-8');
        request.setBody(JSON.serialize(payload));
        request.setTimeout(TIMEOUT_MS);

        HttpResponse response = new Http().send(request);

        // 201（作成した）以外は失敗として扱う
        if (response.getStatusCode() != 201) {
            throw new NoticeException(
                'お知らせの送信に失敗しました。ステータス：' + response.getStatusCode() + ' 内容：' + response.getBody()
            );
        }

        // 返ってきた JSON を Map に変換して、id を取り出す
        Map<String, Object> result = (Map<String, Object>) JSON.deserializeUntyped(response.getBody());
        return (Integer) result.get('id');
    }
}
```

```bash
sf project deploy start --source-dir force-app/main/default/classes/TrainingNoticeService.cls --target-org training-dev
```

**scripts/apex/notice.apex**

```apex
// GET を試す
System.debug('GET の結果：' + TrainingNoticeService.getSample());

// POST を試す（研修はデータベースに保存しなくても、項目に値を入れれば送れる）
Training__c training = new Training__c(Name = 'ビジネスマナー研修', Date__c = Date.newInstance(2027, 1, 20));
Integer noticeId = TrainingNoticeService.sendNotice(training);
System.debug('お知らせの番号：' + noticeId);
```

```bash
sf apex run --file scripts/apex/notice.apex --target-org training-dev
```

出力の中に、次のような行があれば成功です（前後に多くのログが出ます）。

```text
USER_DEBUG [2]|DEBUG|GET の結果：{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
USER_DEBUG [7]|DEBUG|お知らせの番号：101
```

よくあるエラー：

| エラーの内容 | 原因と対処 |
|---|---|
| `We couldn't access the credential(s)` など、ログイン情報にアクセスできない | 権限セットの割り当て、外部ログイン情報プリンシパルアクセス、ユーザー外部ログイン情報の参照権限を確認する |
| `The callout couldn't access the endpoint` など、送り先がない | 指定ログイン情報の名前のつづり（`callout:` のあと）と URL を確認する |
| `You have uncommitted work pending` | 同じ処理の中で、DML（insert など）のあとにコールアウトしている。3.6 を参照 |
| `Read timed out` | 相手の返事が遅い。`setTimeout` の値を見直す。相手のシステムの状態を確認する |

### 3.5 認証が必要な API を呼ぶとき（14:00-14:05）

JSONPlaceholder は認証が不要ですが、業務で使う API のほとんどは認証が必要です。よくある形と、外部ログイン情報での設定の考え方は次のとおりです。

| API の認証の形 | 外部ログイン情報の設定 |
|---|---|
| HTTP ヘッダーで API キー・API トークンを送る（kintone の API トークンなど） | 認証プロトコルを **カスタム** にし、プリンシパルに **認証パラメーター**（例：`ApiToken`）として秘密の値を登録する。**カスタムヘッダー** で、ヘッダー名と値（`{!$Credential.外部ログイン情報の名前.ApiToken}` の形の数式）を指定する |
| OAuth 2.0 | 認証プロトコルを **OAuth 2.0** にし、相手のシステムから発行されたクライアント ID・秘密の値などを登録する |
| ユーザー名とパスワード（Basic 認証） | カスタムの認証パラメーターとヘッダーで組み立てる、などの方法がある |

どの場合も、**Apex のコードは変わりません**（URL が `callout:名前` のまま）。秘密の値は設定画面だけで管理します。
設定の画面や数式の書き方は変わることがあるため、実際に設定するときは [指定ログイン情報の公式ドキュメント](https://developer.salesforce.com/docs/platform/named-credentials/references/named-credentials-reference/nc-glossary.html) で最新の情報を確認してください。

### 3.6 HttpCalloutMock でテストする（14:05-14:20）

**テストクラスでは、実際の外部の API を呼べません。** 呼ぼうとするとテストが失敗します。
代わりに **`HttpCalloutMock`**（モック＝本物の代わりをする偽物）を用意し、「この内容を送ったら、この結果が返る」ことにしてテストします。

```mermaid
sequenceDiagram
  participant T as テストクラス
  participant S as TrainingNoticeService
  participant M as モック（HttpCalloutMock）
  T->>T: Test.setMock で偽物を登録
  T->>S: sendNotice() を呼ぶ
  S->>M: new Http().send()（本物の代わりに偽物に届く）
  M-->>S: 決めておいた結果（201 と JSON）
  S-->>T: 番号 101
  T->>T: 結果と、送った内容を確認する
```

!!! handson "ハンズオン：モックとテストクラスを作る"
    1. 下の2つのクラスを作る（`sf apex generate class` を使うか、`classes` フォルダにファイルを作る。ファイルを手で作るときは、既存のクラスの `.cls-meta.xml` をコピーして名前を変える）
    2. デプロイし、テストを実行する
    3. 3つのテストが成功し、`TrainingNoticeService` のカバレッジが 100% になることを確認する

**TrainingNoticeMock.cls**

```apex
@IsTest
public class TrainingNoticeMock implements HttpCalloutMock {

    // テストで「何が送られたか」を確認できるように、最後のリクエストを取っておく
    public static HttpRequest lastRequest;

    private Integer statusCode;
    private String body;

    public TrainingNoticeMock(Integer statusCode, String body) {
        this.statusCode = statusCode;
        this.body = body;
    }

    // コールアウトが行われると、本物の代わりにこのメソッドが呼ばれる
    public HttpResponse respond(HttpRequest request) {
        lastRequest = request;

        HttpResponse response = new HttpResponse();
        response.setStatusCode(statusCode);
        response.setHeader('Content-Type', 'application/json');
        response.setBody(body);
        return response;
    }
}
```

**TrainingNoticeServiceTest.cls**

```apex
@IsTest
private class TrainingNoticeServiceTest {

    private static Training__c newTraining() {
        return new Training__c(Name = 'ビジネスマナー研修', Date__c = Date.newInstance(2027, 1, 20));
    }

    @IsTest
    static void sendNoticeSucceeds() {
        Test.setMock(HttpCalloutMock.class, new TrainingNoticeMock(201, '{"id": 101}'));

        Test.startTest();
        Integer noticeId = TrainingNoticeService.sendNotice(newTraining());
        Test.stopTest();

        Assert.areEqual(101, noticeId, '相手が付けた番号が返ること');

        // 送った内容を確認する
        HttpRequest sent = TrainingNoticeMock.lastRequest;
        Assert.areEqual('POST', sent.getMethod());
        Assert.areEqual('callout:Training_Notice_API/posts', sent.getEndpoint());
        Assert.isTrue(sent.getBody().contains('ビジネスマナー研修'), '研修名が送られること');
        Assert.isTrue(sent.getBody().contains('2027-01-20'), '開催日が送られること');
    }

    @IsTest
    static void sendNoticeFailsWhenServerError() {
        Test.setMock(HttpCalloutMock.class, new TrainingNoticeMock(500, '{"error": "server error"}'));

        Test.startTest();
        try {
            TrainingNoticeService.sendNotice(newTraining());
            Assert.fail('例外が発生するはず');
        } catch (TrainingNoticeService.NoticeException e) {
            Assert.isTrue(e.getMessage().contains('500'), 'ステータスコードがメッセージに含まれること');
        }
        Test.stopTest();
    }

    @IsTest
    static void getSampleReturnsBody() {
        Test.setMock(HttpCalloutMock.class, new TrainingNoticeMock(200, '{"id": 1, "title": "sample"}'));

        Test.startTest();
        String body = TrainingNoticeService.getSample();
        Test.stopTest();

        Assert.isTrue(body.contains('sample'));
        Assert.areEqual('GET', TrainingNoticeMock.lastRequest.getMethod());
    }
}
```

```bash
sf project deploy start --source-dir force-app/main/default/classes --target-org training-dev
sf apex run test --class-names TrainingNoticeServiceTest --result-format human --code-coverage --wait 10 --target-org training-dev
```

> **失敗した場合のテストも必ず書きます。** 外部のシステムは、止まっている・遅い・想定外の値を返す、といったことが必ず起きます。「失敗したときにどうなるか」を決めてテストしておくことが、連携の品質を左右します。

### 3.7 コールアウトの制限と、トリガーから呼ぶとき（14:20-14:25）

| 制限・ルール | 内容 |
|---|---|
| DML のあとにコールアウトできない | 同じ処理（トランザクション）の中で、insert・update などのあとにコールアウトすると `You have uncommitted work pending` のエラーになる |
| トリガーの中から直接呼べない | トリガーはレコードの保存の途中で動くため、コールアウトできない。**非同期の処理**（Queueable など）に任せる |
| 回数と時間 | 1つの処理の中で呼べる回数と、待てる時間に上限がある（ガバナ制限。#9 を参照）。最新の値は [Apex の開発者ガイドのコールアウトの説明](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts.htm) で確認する |

トリガーから外部に送るときは、次の形にします（課題2で作ります）。

```mermaid
flowchart LR
  A["研修の状態を<br>確定に更新"] --> B["トリガー<br>確定になった研修を集める"]
  B -- "System.enqueueJob" --> C["Queueable<br>（非同期・あとで実行）<br>Database.AllowsCallouts"]
  C --> D["TrainingNoticeService<br>.sendNotice()"]
  D --> E["外部の API"]
```

> **非同期の処理は、トリガーを動かしたユーザーの権限で動きます。** そのユーザーにも「研修お知らせ API 利用」の権限セットが必要です。研修を確定にする担当者全員に割り当てるか、権限セットグループにまとめて割り当てます。

### 3.8 Apex で独自の REST API を作る（概要）（14:25-14:30）

外のシステムに「研修申込管理の都合に合わせた API」を提供したいときは、**Apex REST** で独自の API を作れます。

```apex
@RestResource(urlMapping='/trainings/*')
global with sharing class TrainingRestResource {

    // GET /services/apexrest/trainings で、募集中の研修を返す
    @HttpGet
    global static List<Training__c> getOpenTrainings() {
        return [
            SELECT Id, Name, Date__c, Capacity__c, Status__c
            FROM Training__c
            WHERE Status__c = '募集中'
            ORDER BY Date__c ASC
            LIMIT 100
        ];
    }
}
```

デプロイすると、次のコマンドで呼べます。

```bash
sf api request rest '/services/apexrest/trainings' --target-org training-dev
```

| ポイント | 内容 |
|---|---|
| `@RestResource(urlMapping=…)` | `/services/apexrest/` のあとの URL を決める |
| `@HttpGet`・`@HttpPost` など | どのメソッドで呼ばれたときに動くかを決める |
| `global` | 組織の外から呼べるようにするため、クラスとメソッドは `global` にする |
| 認証 | 呼ぶ側は、標準の REST API と同じく OAuth 2.0 でアクセストークンを取得して呼ぶ |

標準の REST API で足りる場合（1件の登録・更新、SOQL の検索）は、独自の API を作る必要はありません。**複数のオブジェクトをまとめて登録する・業務のルールを確認してから登録する** など、標準の API では1回で済まない処理を提供したいときに作ります。くわしくは [Apex REST の開発者ガイド](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_rest.htm) を参照してください。

---

## 【14:30-16:00】 セクション4: メタデータの取得・デプロイとリリース手順

### 4.1 組織から組織へ、変更を運ぶ（14:30-14:45）

実際のプロジェクトでは、開発する組織と、利用者が使う **本番の組織** は別です。開発・テストした変更を、本番に **リリース** します。

```mermaid
flowchart LR
  D["開発用の組織<br>（Developer Edition・Sandbox）"] -- "取得" --> G["手元のプロジェクト<br>（ソース管理）"]
  G -- "デプロイ" --> T["テスト用の組織<br>（Sandbox）"]
  T -- "受入テストが<br>終わったら" --> V["本番に検証<br>（テストだけ実行）"]
  V -- "反映" --> P["本番の組織"]
```

| 運び方 | 内容 | 使える組織 |
|---|---|---|
| **Salesforce CLI**（この回） | package.xml やフォルダを指定して、取得・デプロイする | どの組織でも |
| 変更セット | 画面から、送る部品を選んで送る | 同じ本番組織につながる Sandbox と本番の間だけ |
| DevOps Center | ソース管理（Git）とつないで、画面からリリースを管理する | 本番組織で有効にして使う |

!!! paid "参考：Sandbox と変更セット"
    **Sandbox** は、本番の組織の複製を作る機能で、有料の組織（Enterprise Edition など）に含まれます。Developer Edition には Sandbox がないため、この回では1つの Developer Edition を「本番」に見立てて、検証とデプロイの流れを練習します。
    変更セットも Sandbox と本番の間で使う機能のため、紹介のみとします。

**データはメタデータに含まれません。** 研修や申込のレコードは、セクション2の方法（一括登録など）で別に移します。

### 4.2 package.xml（14:45-15:00）

**package.xml**（マニフェスト）は、「どのメタデータを取得・デプロイするか」の一覧です。リリースの対象を明確にし、手順書に添付する資料にもなります。

**manifest/package.xml**（この章で作ったもの）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>Training__c</members>
        <members>Application__c</members>
        <name>CustomObject</name>
    </types>
    <types>
        <members>*</members>
        <name>ApexClass</name>
    </types>
    <types>
        <members>*</members>
        <name>ApexTrigger</name>
    </types>
    <types>
        <members>*</members>
        <name>LightningComponentBundle</name>
    </types>
    <types>
        <members>Training_Notice_EC</members>
        <name>ExternalCredential</name>
    </types>
    <types>
        <members>Training_Notice_API</members>
        <name>NamedCredential</name>
    </types>
    <version>66.0</version>
</Package>
```

| 部分 | 意味 |
|---|---|
| `<types>` | メタデータの種類ごとのまとまり |
| `<name>` | メタデータの種類（`CustomObject`、`ApexClass`、`LightningComponentBundle` など） |
| `<members>` | 対象の名前。`*` は「その種類のすべて」（`CustomObject` など一部の種類では、標準オブジェクトが含まれないなどの違いがある） |
| `<version>` | 使う API の版 |

package.xml は手で書くこともできますが、コマンドで作るのが確実です。

```bash
# 手元の force-app フォルダにあるものから作る
sf project generate manifest --source-dir force-app --output-dir manifest

# 組織にあるものすべてから作る（どんな種類と名前があるかを調べるのに便利）
sf project generate manifest --from-org training-dev --output-dir manifest --name org-all
```

> **外部ログイン情報をデプロイしても、秘密の値（パスワードや API トークン）は運ばれません。** 秘密の値は、リリース先の組織で設定画面から登録します。この作業はリリース手順書の「事後作業」に必ず書きます。権限セットの割り当て（どのユーザーに付けるか）も、メタデータではないので同じく手作業です。

### 4.3 ハンズオン：package.xml で取得・検証・デプロイする（15:00-15:30）

1つの Developer Edition を本番に見立てて、**取得 → 修正 → 検証 → 反映 → 確認** の流れを通します。

!!! handson "ハンズオン：リリースの流れを通す"
    1. `manifest/package.xml` を上の内容で保存する
    2. 下の 1. のコマンドで、package.xml の対象をすべて取得する（手元を組織と同じにする）
    3. 下の 2. のコマンドで、**リリース前の状態を別のフォルダに保存** する（元に戻すときに使う）
    4. `force-app/main/default/lwc/trainingList/trainingList.js-meta.xml` の `masterLabel` を `研修一覧（開催日順）` に変えて保存する
    5. 下の 3. のコマンドで **検証**（実際には反映せず、デプロイできるか・テストが通るかだけを確認）する。最後に表示される **ジョブ ID** をメモする
    6. 下の 4. のコマンドで、検証済みの内容を **反映** する
    7. Lightning アプリケーションビルダーで研修ポータルを開き、部品の名前が「研修一覧（開催日順）」に変わったことを確認する
    8. 下の 5. のコマンドで、デプロイの結果をもう一度確認する

```bash
# 1. 取得する
sf project retrieve start --manifest manifest/package.xml --target-org training-dev

# 2. リリース前の状態をバックアップのフォルダに保存する（日付は実施日にする）
sf project retrieve start --manifest manifest/package.xml --output-dir backup/2027-01-20 --target-org training-dev

# 3. 検証する（ローカルのテストをすべて実行する）
sf project deploy validate --manifest manifest/package.xml --test-level RunLocalTests --target-org training-dev

# 4. 検証済みの内容を反映する（ジョブID は 3. で表示された値）
sf project deploy quick --job-id ジョブID --target-org training-dev

# 5. 結果を確認する
sf project deploy report --job-id ジョブID --target-org training-dev
```

> **組織によっては、検証済みの内容をすぐに反映する機能（クイックデプロイ）が使えない場合があります。** 4. でエラーになったときは、`sf project deploy start --manifest manifest/package.xml --test-level RunLocalTests --target-org training-dev` で反映してください。

テストの実行の指定（`--test-level`）：

| 値 | 意味 | 使う場面 |
|---|---|---|
| `NoTestRun` | テストを実行しない | 開発用の組織での試し。本番では Apex を含むデプロイには使えない |
| `RunSpecifiedTests` | `--tests` で指定したテストだけ実行する | 変更に関係するテストだけで短時間に確認したいとき |
| `RunLocalTests` | 組織にある自分たちのテストをすべて実行する | 本番へのリリース。影響の見落としを防ぐ |
| `RunAllTestsInOrg` | インストールしたパッケージのテストも含めてすべて実行する | 特別な確認が必要なとき |

本番の組織に Apex をデプロイするときは、**テストがすべて成功し、組織全体のコードカバレッジが 75% 以上** であることが必要です（#9 を参照）。

#### デプロイの前に差分を見る

```bash
# 何がデプロイされるか（追加・変更・競合）を、実際には送らずに表示する
sf project deploy preview --manifest manifest/package.xml --target-org training-dev
```

### 4.4 リリース手順の考え方（15:30-15:50）

リリースは、**誰がやっても同じ結果になるように手順書にして** 行います。手順書には、次の内容を書きます。

| 項目 | 書くこと | 研修申込管理での例 |
|---|---|---|
| 目的・対象 | 何をリリースするか。package.xml を添付する | 研修確定のお知らせ機能（Apex 4本、トリガー1本、指定ログイン情報） |
| 日時・担当 | 実施日時、作業者、確認者、連絡先 | 業務時間外に作業、作業者と確認者の2人で行う |
| 事前作業 | バックアップ、利用者への連絡、検証 | `retrieve start --output-dir` で保存、`deploy validate` を前日までに成功させる |
| 作業手順 | コマンドや画面の操作を、番号付きで1つずつ | `deploy quick --job-id …` |
| 事後作業 | メタデータで運べない設定 | 外部ログイン情報の秘密の値、権限セットの割り当て、Lightning ページの有効化 |
| 確認方法 | リリースが成功したと判断する基準 | テストの研修を確定にして、お知らせが送られることを確認する |
| 元に戻す方法 | 問題が起きたときの戻し方と、判断の基準 | バックアップのフォルダをデプロイし直す。追加したものは削除する |

#### 元に戻す方法

Salesforce のデプロイは **すべて成功するか、すべて取り消されるか** のどちらかです（途中まで反映されることはない）。
問題は「デプロイは成功したが、業務で不具合が見つかった」場合です。そのときは次の方法で戻します。

| 変更の種類 | 戻し方 |
|---|---|
| 既にあったものを変更した | バックアップのフォルダ（`backup/2027-01-20`）に保存したファイルで `force-app` の該当ファイルを上書きし、`sf project deploy start --manifest manifest/package.xml` でデプロイし直す（ソース管理を使っている場合は、前の版を取り出してデプロイする） |
| 新しく追加した | 削除する。削除する対象を `destructiveChanges.xml` に書き、デプロイと一緒に送る（`sf project generate manifest --type destroy` で作れる） |
| トリガーの動きを止めたい | トリガーを無効（`Inactive`）にしてデプロイする。本番の組織では、画面からトリガーを直接編集できない |

> **戻す手順も、本番の前に一度試しておきます。** 「戻せるはず」は、実際に試すまでわかりません。

### 4.5 ソース管理（概要）（15:50-16:00）

手元のプロジェクトのフォルダを **Git** などのソース管理の仕組みで管理すると、次のことができます。

- いつ・誰が・何を変えたかの履歴が残る
- 複数の人の変更を、レビューしてからまとめられる
- 「本番に入っているのはこの版」と特定できる（リリースのたびに印（タグ）を付ける）

```mermaid
flowchart LR
  A["開発者A<br>作業用のブランチ"] -- "レビュー" --> M["main ブランチ<br>（リリースする内容）"]
  B["開発者B<br>作業用のブランチ"] -- "レビュー" --> M
  M -- "CLI でデプロイ" --> P["本番の組織"]
```

実務では、この流れを自動で行う仕組み（CI/CD）を作ることもあります。その場合、デプロイを行うプログラムは、1.4 の JWT ベアラーフローなどで組織に認証します。
Salesforce が提供する [DevOps Center](https://developer.salesforce.com/docs/atlas.en-us.devops_center.meta/devops_center/) を使うと、Git とつないだリリースの管理を画面から行えます。

---

## 【16:00-18:00】 課題

### 課題1: CSV の研修データを一括登録し、結果を確認する（40分）

次の CSV を `data/trainings.csv` として保存し、`sf data import bulk` で研修（Training__c）に一括登録してください。
そのうえで、**処理した件数・成功した件数・失敗した件数** と、失敗したレコードの理由を確認し、表にまとめてください。

```text
Name,Date__c,Capacity__c,Status__c
Excel 中級,2027-04-07,20,募集中
ロジカルシンキング研修,2027-04-14,25,募集中
メンタルヘルス研修,2027-04-21,40,募集中
文書作成の基礎,2027-04-28,30,募集中
クレーム対応研修,2027-05-12,15,募集中
物流の基礎,2027-05-19,20,募集中
会計の基礎,2027-05-26,25,募集中
新入社員フォロー研修,2027-06-02,60,募集中
タイムマネジメント研修,2027-06-09,二十,募集中
,2027-06-16,20,募集中
```

<details markdown>
<summary>解答例</summary>

```bash
sf data import bulk --file data/trainings.csv --sobject Training__c --wait 10 --target-org training-dev
sf data bulk results --job-id ジョブID --target-org training-dev
```

| 項目 | 結果 |
|---|---|
| 処理した件数 | 10 件 |
| 成功した件数 | 8 件 |
| 失敗した件数 | 2 件 |

| 行 | 失敗の理由 | 直し方 |
|---|---|---|
| タイムマネジメント研修 | 定員（数値の項目）に「二十」という文字が入っている（数値に変換できない） | `20` にする |
| 研修名が空の行 | 研修名（Name）は必須なので、空では登録できない（必須項目の不足） | 研修名を入れる |

- 失敗したレコードは、`sf data bulk results` で作られる失敗のレコードの CSV に、理由と一緒に書き出される。直してから、失敗した行だけを登録し直す
- #8 の入力規則（例：開催日の条件）によっては、ほかの行も失敗することがある。その場合は、失敗の理由に入力規則のエラーメッセージが出る
- 実際の移行では、登録の前に「件数」「必須項目」「型」「選択リストの値」を確認し、登録のあとに件数を照合する（#1 の移行の考え方）

</details>

### 課題2: 研修が「確定」になったら、外部の API にお知らせを送る（30分）

研修の状態（Status__c）が「確定」以外から「確定」に変わったとき、セクション3の `TrainingNoticeService.sendNotice` で外部の API にお知らせを送る仕組みを作ってください。

- トリガーからは直接コールアウトできないので、Queueable（`Database.AllowsCallouts`）で非同期に送る
- 1回の更新で複数の研修が確定になっても動くように（バルク化）する
- 送信に失敗しても、研修の更新は取り消さない（ログに残す）
- テストクラスを書く

<details markdown>
<summary>解答例</summary>

> #9 で作ったのは申込（Application__c）のトリガーなので、研修（Training__c）のトリガーはここで新しく作ります。1つのオブジェクトにトリガーは1つにするのが基本です。研修に別の処理を足すときは、このトリガーから呼び出す形にします。

**TrainingTrigger.trigger**

```apex
trigger TrainingTrigger on Training__c (after update) {
    TrainingTriggerHandler.afterUpdate(Trigger.new, Trigger.oldMap);
}
```

トリガーは `sf apex generate trigger --name TrainingTrigger --sobject Training__c --event "after update" --output-dir force-app/main/default/triggers` で作れます。

**TrainingTriggerHandler.cls**

```apex
public with sharing class TrainingTriggerHandler {

    public static void afterUpdate(List<Training__c> newList, Map<Id, Training__c> oldMap) {
        List<Id> confirmedIds = new List<Id>();
        for (Training__c training : newList) {
            Training__c before = oldMap.get(training.Id);
            // 「確定」以外から「確定」に変わったものだけを集める
            if (training.Status__c == '確定' && before.Status__c != '確定') {
                confirmedIds.add(training.Id);
            }
        }
        if (!confirmedIds.isEmpty()) {
            // コールアウトは非同期の処理に任せる
            System.enqueueJob(new TrainingNoticeJob(confirmedIds));
        }
    }
}
```

**TrainingNoticeJob.cls**

```apex
public with sharing class TrainingNoticeJob implements Queueable, Database.AllowsCallouts {

    private List<Id> trainingIds;

    public TrainingNoticeJob(List<Id> trainingIds) {
        this.trainingIds = trainingIds;
    }

    public void execute(QueueableContext context) {
        // 1回の処理で呼べるコールアウトの回数には上限があるため、件数を絞る
        List<Training__c> trainings = [
            SELECT Id, Name, Date__c
            FROM Training__c
            WHERE Id IN :trainingIds
            LIMIT 50
        ];
        for (Training__c training : trainings) {
            try {
                Integer noticeId = TrainingNoticeService.sendNotice(training);
                System.debug('お知らせを送信しました。研修：' + training.Name + ' 番号：' + noticeId);
            } catch (Exception e) {
                // 送信に失敗しても、ほかの研修の送信は続ける。失敗はログに残す
                System.debug(LoggingLevel.ERROR, 'お知らせの送信に失敗しました。研修：' + training.Name + ' 理由：' + e.getMessage());
            }
        }
    }
}
```

**TrainingNoticeJobTest.cls**

```apex
@IsTest
private class TrainingNoticeJobTest {

    @TestSetup
    static void setup() {
        insert new List<Training__c>{
            new Training__c(Name = 'ビジネスマナー研修', Date__c = Date.today().addDays(10), Capacity__c = 20, Status__c = '募集中'),
            new Training__c(Name = 'Excel 入門', Date__c = Date.today().addDays(20), Capacity__c = 15, Status__c = '募集中')
        };
    }

    // 確定に変えると、非同期の処理が1つ登録されること
    @IsTest
    static void confirmEnqueuesJob() {
        List<Training__c> trainings = [SELECT Id FROM Training__c];
        for (Training__c training : trainings) {
            training.Status__c = '確定';
        }
        Test.setMock(HttpCalloutMock.class, new TrainingNoticeMock(201, '{"id": 101}'));

        Test.startTest();
        update trainings; // 2件まとめて確定にする（バルク化の確認）
        Test.stopTest();   // ここで Queueable が実行される

        Integer jobs = [
            SELECT COUNT() FROM AsyncApexJob
            WHERE JobType = 'Queueable' AND ApexClass.Name = 'TrainingNoticeJob'
        ];
        Assert.areEqual(1, jobs, '2件まとめて1つの処理で送ること');
    }

    // 確定以外の変更では、非同期の処理が登録されないこと
    @IsTest
    static void otherChangeDoesNotEnqueue() {
        Training__c training = [SELECT Id FROM Training__c WHERE Name = 'ビジネスマナー研修'];
        training.Capacity__c = 30;

        Test.startTest();
        update training;
        Test.stopTest();

        Integer jobs = [
            SELECT COUNT() FROM AsyncApexJob
            WHERE JobType = 'Queueable' AND ApexClass.Name = 'TrainingNoticeJob'
        ];
        Assert.areEqual(0, jobs, 'お知らせは送らないこと');
    }

    // 処理の中身：研修の情報が送られること
    @IsTest
    static void jobSendsNotice() {
        Training__c training = [SELECT Id FROM Training__c WHERE Name = 'ビジネスマナー研修'];
        Test.setMock(HttpCalloutMock.class, new TrainingNoticeMock(201, '{"id": 101}'));

        Test.startTest();
        new TrainingNoticeJob(new List<Id>{ training.Id }).execute(null);
        Test.stopTest();

        Assert.isNotNull(TrainingNoticeMock.lastRequest, 'お知らせが送られること');
        Assert.isTrue(TrainingNoticeMock.lastRequest.getBody().contains('ビジネスマナー研修'));
    }

    // 送信に失敗しても、例外で止まらないこと
    @IsTest
    static void jobContinuesWhenServerError() {
        Training__c training = [SELECT Id FROM Training__c WHERE Name = 'ビジネスマナー研修'];
        Test.setMock(HttpCalloutMock.class, new TrainingNoticeMock(500, '{"error": "server error"}'));

        Test.startTest();
        new TrainingNoticeJob(new List<Id>{ training.Id }).execute(null);
        Test.stopTest();

        Assert.isNotNull(TrainingNoticeMock.lastRequest, '送信は試みること');
    }
}
```

```bash
sf project deploy start --source-dir force-app/main/default/classes force-app/main/default/triggers --target-org training-dev
sf apex run test --class-names TrainingNoticeJobTest --result-format human --code-coverage --wait 10 --target-org training-dev
```

動作の確認：研修を1件開いて状態を「確定」に変えて保存し、設定 → クイック検索「Apex ジョブ」で `TrainingNoticeJob` が完了していることを確認します。送信の内容は、開発者コンソールのログ（`USER_DEBUG`）で確認できます。

- #8 の Flow や #9 のトリガーで状態を自動で変えている場合も、このトリガーが動くことを確認する
- 実務では、`System.debug` ではなく、送信の結果を記録するオブジェクト（連携ログ）を作って残すことが多い。失敗したものを後から送り直せるようにするため

</details>

### 課題3: デプロイ手順書を書く（30分）

課題2で作った「研修確定のお知らせ」機能を、別の組織（本番）にリリースするための手順書を書いてください。次の見出しを含めます。

1. 対象のメタデータ（package.xml）
2. 事前作業
3. 作業手順（コマンド）
4. 事後作業（メタデータで運べない設定）
5. 確認方法
6. 元に戻す方法

<details markdown>
<summary>解答例</summary>

**1. 対象のメタデータ**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>TrainingNoticeService</members>
        <members>TrainingNoticeMock</members>
        <members>TrainingNoticeServiceTest</members>
        <members>TrainingTriggerHandler</members>
        <members>TrainingNoticeJob</members>
        <members>TrainingNoticeJobTest</members>
        <name>ApexClass</name>
    </types>
    <types>
        <members>TrainingTrigger</members>
        <name>ApexTrigger</name>
    </types>
    <types>
        <members>Training_Notice_EC</members>
        <name>ExternalCredential</name>
    </types>
    <types>
        <members>Training_Notice_API</members>
        <name>NamedCredential</name>
    </types>
    <types>
        <members>Training_Notice_API_User</members>
        <name>PermissionSet</name>
    </types>
    <version>66.0</version>
</Package>
```

（権限セットの API 参照名は、自分の組織で作ったものに合わせる）

**2. 事前作業**

| No | 作業 | 確認 |
|---|---|---|
| 1 | 本番の組織を認証する（`sf org login web --alias training-prod`） | `sf org list` に表示される |
| 2 | リリース前の状態を保存する（`sf project retrieve start --manifest manifest/release-notice.xml --output-dir backup/リリース日 --target-org training-prod`） | フォルダにファイルができる |
| 3 | 前日までに検証する（`sf project deploy validate --manifest manifest/release-notice.xml --test-level RunLocalTests --target-org training-prod`）。ジョブ ID を記録する | テストがすべて成功、カバレッジ 75% 以上 |
| 4 | 送り先の API の担当者に、リリース日時を連絡する | 返信がある |

**3. 作業手順**

| No | 作業 | 確認 |
|---|---|---|
| 1 | `sf project deploy quick --job-id 検証のジョブID --target-org training-prod` | `Status: Succeeded` |
| 2 | `sf project deploy report --job-id 検証のジョブID --target-org training-prod` | 対象の件数が package.xml と一致 |

（クイックデプロイが使えない場合は `sf project deploy start --manifest manifest/release-notice.xml --test-level RunLocalTests --target-org training-prod`）

**4. 事後作業**

| No | 作業 |
|---|---|
| 1 | 指定ログイン情報の URL が本番の送り先になっていることを確認する（テスト用の送り先のままなら画面で変更する） |
| 2 | 外部ログイン情報に秘密の値（API キーなど）が必要な場合は、画面で登録する |
| 3 | 権限セット「研修お知らせ API 利用」を、研修を確定にする担当者に割り当てる |

**5. 確認方法**

| No | 確認すること | 期待する結果 |
|---|---|---|
| 1 | 確認用の研修を作り、状態を「確定」に変える | 設定 → Apex ジョブで `TrainingNoticeJob` が「完了」 |
| 2 | 送り先の API 側で受信を確認する | お知らせが1件届いている |
| 3 | 確認用の研修を削除する | — |

**6. 元に戻す方法**

| 状況 | 戻し方 |
|---|---|
| お知らせが大量に送られる、研修の更新でエラーが出る など、業務に影響がある | トリガー `TrainingTrigger` を無効（`TrainingTrigger.trigger-meta.xml` の `status` を `Inactive`）にしてデプロイする |
| 機能そのものを取り消す | `destructiveChanges.xml` に追加したクラス・トリガーを書き、削除のデプロイを行う。変更した既存のものは `backup/リリース日` のファイルで手元を上書きしてデプロイし直す |
| 判断の基準 | 確認方法の1〜2が失敗し、30分以内に原因がわからない場合は戻す |

</details>

### 課題4: 振り返り（20分）

- 今回学んだことを3行でまとめる
- 「受信の連携（外 → Salesforce）」と「送信の連携（Salesforce → 外）」で、認証の設定をする場所の違いを説明する
- #21 で、送り先を kintone に変えるとき、指定ログイン情報・外部ログイン情報・Apex のどこを変えるかを書き出す

<details markdown>
<summary>確認ポイント</summary>

- [ ] 受信は外部クライアントアプリケーション（外のシステムが Salesforce に OAuth 2.0 で認証する）、送信は外部ログイン情報・指定ログイン情報（Salesforce が外のシステムに認証する）と書けている
- [ ] 指定ログイン情報：URL を kintone の環境の URL に変える
- [ ] 外部ログイン情報：認証の方法をカスタムにし、kintone の API トークンを認証パラメーターに登録し、カスタムヘッダーで送る
- [ ] Apex：`callout:` のあとの名前、パス（kintone のレコード登録の API）、送る JSON の形を変える。HttpRequest・Http・HttpResponse の使い方とテストの書き方（HttpCalloutMock）は同じ

</details>

---

## 実務でどう使われるか

| よくある作業 | この回の内容との関係 |
|---|---|
| アドオン開発（連携） | 送信の連携は、指定ログイン情報＋Apex のコールアウト＋Queueable で作る。受信の連携は、外部クライアントアプリケーションを作り、標準の REST API か Apex REST を使ってもらう |
| 連携の設計 | 向き・タイミング・同期／非同期・件数・認証の方法・エラー時の扱い（送り直し）を、連携インターフェース設計書に書く（#21） |
| データ移行 | CSV を整え、Bulk API（`sf data import bulk`）で登録し、成功・失敗の件数を照合する。失敗の CSV を直して再登録する |
| リリース作業 | package.xml で対象を決め、検証 → 反映 → 確認 の手順書を作る。秘密の値や権限セットの割り当てなど、メタデータで運べない作業を漏らさない |
| テスト | コールアウトは HttpCalloutMock で、成功・失敗の両方をテストする。結合テストでは、相手のシステムのテスト環境に実際に送る |
| 運用保守 | 「連携されていない」という問い合わせでは、Apex ジョブの状態、デバッグログ、ステータスコード・エラーコード、ログイン情報の権限を順に確認する。API キーの更新は外部ログイン情報だけを変える |

## スキルシートに書ける表現の例

> 研修で学んだ内容と、実務で経験した内容は区別して書きます。研修で学んだものは「（研修）」と書き添えるなど、読み手が区別できるようにしてください。

- Salesforce REST API の仕組み（OAuth 2.0、外部クライアントアプリケーション）の理解と、Salesforce CLI によるレコードの取得・登録（研修）
- 指定ログイン情報・外部ログイン情報を用いた Apex からの外部 REST API の呼び出しと、HttpCalloutMock によるテストクラスの作成（研修）
- トリガーと Queueable による非同期の外部連携の実装（研修での演習）
- Bulk API（`sf data import bulk`）・データインポートウィザードによる CSV の一括登録と、結果の照合（研修での演習）
- package.xml を用いたメタデータの取得・検証・デプロイと、デプロイ手順書（事前・事後作業、確認方法、切り戻し）の作成（研修での演習）

---

## 今回のまとめ

### 学習した内容

#### 連携の基礎
- 連携の観点（向き、タイミング、同期／非同期、件数）
- Salesforce の連携の方式（REST API、Bulk API、Apex のコールアウト、Apex REST、プラットフォームイベント）
- REST API の仕組み（メソッド、URL、ステータスコード、JSON）
- OAuth 2.0 の流れ（認可コードフロー、クライアントクレデンシャルフロー）と、外部クライアントアプリケーション

#### CLI での操作
- `sf api request rest` による REST API の呼び出し（取得・登録・更新・削除）
- `sf data query`・`sf data create record` などのデータ操作のコマンド
- データインポートウィザードと `sf data import bulk` による一括登録、`sf data bulk results` による結果の確認

#### 外部への呼び出し
- 指定ログイン情報・外部ログイン情報・プリンシパル・権限セットの関係
- HttpRequest・Http・HttpResponse によるコールアウトと、HttpCalloutMock によるテスト
- トリガーから呼ぶときの Queueable（`Database.AllowsCallouts`）
- Apex REST の概要

#### リリース
- package.xml、取得（`retrieve start`）、検証（`deploy validate`）、反映（`deploy quick`・`deploy start`）
- リリース手順書の項目と、元に戻す方法（バックアップ、destructiveChanges.xml、トリガーの無効化）

### 重要なポイント

1. **URL と秘密の値はコードに書かない** — 指定ログイン情報と外部ログイン情報に登録し、Apex は `callout:名前` で呼ぶ
2. **トリガーから外部を呼ぶときは非同期にする** — Queueable に任せ、失敗しても業務の処理を止めない
3. **連携は失敗する前提で作る** — ステータスコードを確認し、失敗した場合のテストを書き、ログを残す
4. **受信と送信で認証の設定場所が違う** — 受信は外部クライアントアプリケーション、送信は外部ログイン情報
5. **リリースは検証してから反映し、戻し方を用意する** — メタデータで運べない事後作業も手順書に書く

### 初心者がつまずきやすいポイント

| つまずきポイント | 結論 |
|---|---|
| `sf api request rest` で 404 になる | URL のつづり（`/services/data/v66.0/…`）と、オブジェクト名・項目名の API 参照名（`__c`）を確認する |
| SOQL を URL に入れるとエラーになる | 空白を `+` に置き換える。`'` などの記号を含むときは `sf data query` を使うほうが簡単 |
| 一括登録で全件失敗する | CSV の1行目が API 参照名になっているか、文字コードが UTF-8 か、改行コード（`--line-ending`）が合っているかを確認する |
| コールアウトでログイン情報にアクセスできないと言われる | 権限セットの「外部ログイン情報プリンシパルアクセス」と割り当て、必要に応じて「ユーザー外部ログイン情報」の参照権限を確認する |
| テストで `Methods defined as TestMethod do not support Web service callouts` になる | `Test.setMock(HttpCalloutMock.class, …)` を、コールアウトの前に呼んでいない |
| `You have uncommitted work pending` になる | DML のあとにコールアウトしている。Queueable などの非同期の処理に分ける。テストでは、データの準備を `Test.startTest()` の前に済ませる |
| 古い資料のとおりに接続アプリケーションを作れない | 新しく作るときは外部クライアントアプリケーションを使う |
| デプロイ後に動かない | 事後作業（秘密の値の登録、権限セットの割り当て、ページの有効化）が漏れていないかを確認する |

### 次回の予告

次回（#12）から、ServiceNow の章に入ります。

- ITSM（IT サービスマネジメント）の考え方と、インシデント・問題・変更などの業務
- ServiceNow の基本の構造（インスタンス、テーブル、レコード、フォーム、リスト、ロール）
- インシデントの起票から解決・クローズまでの操作
- カスタムテーブル「機器」「貸出」の作成

Salesforce で学んだ「オブジェクト・項目・権限・自動化」の考え方が、ServiceNow ではどのような名前と仕組みになっているかを比べながら進めます。
