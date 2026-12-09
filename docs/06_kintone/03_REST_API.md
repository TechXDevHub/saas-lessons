# kintone③：REST API 連携

> **#20** ／ 講義6時間 + 課題2時間
> 前提知識: [kintone②：JavaScript カスタマイズ](02_JavaScript_Customize.md)（#19）

!!! env "使用する環境（確認日：2026-12-09）"
    - 環境: kintone 開発者ライセンス（#18 で取得したもの）。条件と規約は [#18 の冒頭](01_App_Basics.md) と [公式の申込ページ](https://cybozu.dev/ja/kintone/developer-license/) を参照
    - **cli-kintone**（kintone の公式のコマンドラインのツール。無料）: [ドキュメント](https://cli.kintone.dev/)、[ダウンロード（GitHub の Releases）](https://github.com/kintone/cli-kintone/releases)。ダウンロードして展開するだけで使える（ほかのソフトは不要）
    - 外部の API: [zipcloud 郵便番号検索API](https://zipcloud.ibsnet.co.jp/doc/api)（無料、登録・認証は不要）。使う前に、ページからリンクされている利用規約を読むこと
    - 公式のドキュメント: [kintone REST API](https://cybozu.dev/ja/kintone/docs/rest-api/)

!!! handson "事前準備：cli-kintone をダウンロードする"
    1. [cli-kintone の Releases のページ](https://github.com/kintone/cli-kintone/releases) を開き、一番上（最新）のバージョンの **Assets** を開く
    2. 自分のパソコンに合うファイルをダウンロードする
        - Windows：`cli-kintone_（バージョン）_win.zip`
        - Mac：`cli-kintone_（バージョン）_macos.zip`
    3. ダウンロードした zip ファイルを展開し、中のファイル（Windows は `cli-kintone.exe`、Mac は `cli-kintone`）を、作業用のフォルダ（例：ドキュメントの中の `kintone-work`）に移す
    4. コマンドを入力する画面を開き、作業用のフォルダに移動する
        - Windows：**コマンド プロンプト** を開き、`cd %USERPROFILE%\Documents\kintone-work` と入力する（この回では PowerShell ではなくコマンド プロンプトを使う。理由は 3.2 で説明する）
        - Mac：**ターミナル** を開き、`cd ~/Documents/kintone-work` と入力する
    5. 次のコマンドで、使い方の説明が表示されることを確認する
        - Windows：`cli-kintone.exe --help`
        - Mac：`./cli-kintone --help`
    6. Mac で「開発元が未確認のため開けません」のような警告が表示された場合は、**システム設定** → **プライバシーとセキュリティ** で、このファイルを開くことを許可してから、もう一度実行する

    インストールの最新の手順は、[cli-kintone のインストールの説明](https://cli.kintone.dev/guide/installation) で確認してください。

## 今回のスケジュール（8時間）

| 時間 | 内容 | 対応セクション |
|---|---|---|
| **9:00-10:30** | REST API の基本（API トークン、エンドポイント、クエリの書き方、一度に取得できる件数の上限） | セクション1 |
| **10:30-12:00** | JavaScript からの呼び出し：受注が「確定」になったら作業アプリにレコードを作る | セクション2 |
| **12:00-13:00** | 昼休憩 | — |
| **13:00-14:30** | cli-kintone で CSV の一括登録・更新・出力。kintone.proxy で外部の REST API を呼び出す | セクション3 |
| **14:30-16:00** | Webhook の考え方、エラー処理と再実行、連携の設計書 | セクション4 |
| **16:00-18:00** | 課題 | — |

## この回のゴール

- kintone の REST API（認証方式、レコードの取得・登録・更新、クエリ、件数の上限）を説明できる
- JavaScript カスタマイズの中から、別のアプリの REST API を呼び出せる
- cli-kintone で、CSV のデータを一括登録・更新・出力できる
- kintone から外部の REST API を呼び出せる（`kintone.proxy`）
- Webhook の仕組みと、連携のエラー処理・再実行の考え方を説明できる

---

## 【9:00-10:30】 セクション1: REST API の基本

### 1.1 REST API とは（9:00-9:20）

**REST API** は、プログラムどうしが、Web の通信（HTTP）でデータをやり取りするための決まりです。
#18・#19 では人が画面を操作しましたが、REST API を使うと、**プログラムが kintone のレコードを読んだり、登録したりできます**。

```mermaid
sequenceDiagram
  participant P as プログラム（cli-kintone、JavaScript、他のシステム）
  participant K as kintone
  P->>K: リクエスト<br>GET https://（サブドメイン）.cybozu.com/k/v1/records.json?app=2<br>＋ 認証の情報
  K-->>P: レスポンス<br>ステータスコード 200 ＋ レコードの JSON
```

| 言葉 | 意味 | 例 |
|---|---|---|
| **エンドポイント** | 呼び出す先の URL。何を操作するかを表す | `https://（サブドメイン）.cybozu.com/k/v1/record.json` |
| **メソッド** | 何をするか | `GET`（取得）、`POST`（登録）、`PUT`（更新）、`DELETE`（削除） |
| **リクエスト** | プログラムから送る内容 | メソッド、エンドポイント、認証の情報（ヘッダー）、送るデータ（ボディ） |
| **レスポンス** | kintone から返ってくる内容 | ステータスコード、結果のデータ |
| **ステータスコード** | 結果を表す3桁の数字 | `200`（成功）、`400`（送った内容の誤り）、`401`（認証の失敗）、`403`（権限がない）、`404`（見つからない）、`429`（リクエストが多すぎる）、`500` 番台（サーバー側の問題） |
| **JSON** | データを書く形式。#19 のオブジェクトとほぼ同じ書き方 | `{"app": 2, "id": 1}` |

kintone のレコードを JSON で書くと、次のようになります。#19 の `event.record` と同じ形です。

```json
{
  "app": 2,
  "record": {
    "order_no": { "value": "SO-2026-010" },
    "customer_code": { "value": "C001" },
    "order_date": { "value": "2026-12-09" },
    "amount": { "value": "250000" }
  }
}
```

### 1.2 認証：誰として呼び出すか（9:20-9:40）

REST API を呼ぶときは、**誰として（どの権限で）操作するか** を kintone に伝えます。

| 認証の方式 | 送り方 | 権限 | 主な使いどころ |
|---|---|---|---|
| **API トークン** | ヘッダー `X-Cybozu-API-Token: （トークン）` | アプリごとに作ったトークンに付けた権限（閲覧・追加・編集・削除 など） | cli-kintone、他のシステムからの連携（総合演習） |
| **パスワード認証** | ヘッダー `X-Cybozu-Authorization: （ログイン名:パスワード を Base64 という形式に変換した文字列）` | そのユーザーの権限 | アプリの設定を変えるなど、API トークンではできない操作 |
| **セッション認証** | （送らなくてよい。ログイン中のブラウザの情報が使われる） | ログインしているユーザーの権限 | kintone の画面の JavaScript からの `kintone.api` |

!!! warning "API トークンとパスワードの扱い"
    - API トークンは、**パスワードと同じように扱います**。メール・チャット・ソースコードに書いて共有しない
    - **画面の JavaScript のファイルに、API トークンやパスワードを書かない**。JavaScript のファイルは、アプリを使う人なら誰でも中身を見られる。画面の JavaScript から kintone を呼ぶときは、セッション認証の `kintone.api` を使う
    - API トークンには、**必要な権限だけ** を付ける（読むだけなら閲覧だけ）
    - 漏れたと思ったら、すぐにアプリの設定でトークンを削除し、作り直す

!!! handson "ハンズオン：顧客アプリの API トークンを作る"
    1. 顧客アプリの **アプリの設定** → **設定** のタブ → **カスタマイズ／サービス連携** の欄の **APIトークン** を開く
    2. **生成する** をクリックする
    3. 作られたトークンの **アクセス権** で、**レコード閲覧**、**レコード追加**、**レコード編集** にチェックを入れる（削除は付けない）
    4. **保存** → **アプリを更新** をクリックする（更新しないとトークンが使えない）
    5. 表示されたトークンを、自分だけが見られるメモ（作業用のフォルダのテキストファイルなど）に控える
    6. 同じ画面で、顧客アプリの **アプリ ID** を確認する（アプリを開いたときの URL の `/k/1/` の数字）

### 1.3 主なエンドポイント（9:40-10:00）

レコードを扱う主なエンドポイントは次のとおりです。URL の前には `https://（サブドメイン）.cybozu.com` が付きます。

| メソッド | エンドポイント | すること | 一度に扱える件数 |
|---|---|---|---|
| GET | `/k/v1/record.json` | 1件のレコードを取得する（`app` と `id` を指定） | 1件 |
| GET | `/k/v1/records.json` | 条件（`query`）に合うレコードを取得する | 最大 **500件** |
| POST | `/k/v1/record.json` | 1件のレコードを登録する | 1件 |
| POST | `/k/v1/records.json` | 複数のレコードを登録する | 最大 100件 |
| PUT | `/k/v1/record.json` | 1件のレコードを更新する（`id`、または重複禁止のフィールドの値 `updateKey` で指定） | 1件 |
| PUT | `/k/v1/records.json` | 複数のレコードを更新する | 最大 100件 |
| DELETE | `/k/v1/records.json` | 複数のレコードを削除する | 最大 100件 |
| PUT | `/k/v1/record/status.json` | プロセス管理のアクションを実行する（#19 の課題2で使った） | 1件 |
| POST / GET / DELETE | `/k/v1/records/cursor.json` | **カーソル**：大量のレコードを、続けて少しずつ取得するための仕組み | — |

> **ゲストスペース** のアプリは、URL が `/k/guest/（ゲストスペースの ID）/v1/...` に変わります。画面の JavaScript では、1.4 で説明する `kintone.api.url` を使うと、自動で正しい URL になります。

> 件数などの上限は変わることがあります。各エンドポイントの最新の仕様は、[kintone REST API のドキュメント](https://cybozu.dev/ja/kintone/docs/rest-api/) で確認してください。

#### その他の制限

- **同時に処理できるリクエストの数** には、ドメイン（環境）ごとに上限があります。超えると `429` のエラーになり、そのアプリだけでなく **同じ環境のすべての REST API の呼び出しがエラー** になることがあります
- **1日あたりのリクエストの数** には、アプリごとに上限があります
- 具体的な数値と、数え方の対象になる API は、[kintone REST API の共通仕様](https://cybozu.dev/ja/kintone/docs/rest-api/overview/kintone-rest-api-overview/) と、そこからリンクされている制限値のページで確認してください

> **ループの中で1件ずつ呼ばない**：100件のレコードを1件ずつ `POST /k/v1/record.json` で登録すると、リクエストが100回になります。まとめて登録できる `POST /k/v1/records.json` を使えば1回で済みます。上限に早く達しないよう、**まとめて扱える API を使う** のが基本です。

### 1.4 クエリの書き方と、件数の上限（10:00-10:30）

`GET /k/v1/records.json` では、**クエリ**（`query`）で取得するレコードの条件・並び順・件数を指定します。

```text
フィールドコード 演算子 値  and/or  …  order by フィールドコード asc/desc  limit 件数  offset 飛ばす件数
```

#18 のアプリでの例：

| クエリ | 意味 |
|---|---|
| `customer_code = "C001"` | 顧客コードが C001 |
| `amount >= 1000000 order by order_date desc` | 受注金額が100万円以上を、受注日の新しい順に |
| `ステータス = "未確定"` | 状態が未確定 |
| `due_date < TODAY() and ステータス != "完了"` | 期限が今日より前で、完了していない（期限切れの作業） |
| `customer_name like "株式会社"` | 顧客名に「株式会社」を含む |
| `has_defect in ("あり")` | 不具合に「あり」のチェックがある（チェックボックスは `in` を使う） |
| `order_date = THIS_MONTH() limit 100 offset 100` | 今月の受注の、101件目から200件目 |

| ルール | 内容 |
|---|---|
| 文字列の値 | `"` で囲む。値の中に `"` や `\` があるときは、前に `\` を付ける |
| 使える演算子 | フィールドの種類で違う。チェックボックス・ドロップダウンは `in` / `not in`、文字列（1行）は `=`・`like` など |
| 関数 | `TODAY()`、`THIS_MONTH()`、`LOGINUSER()`、`FROM_TODAY(7, DAYS)` など |
| 並び順 | `order by` を書かないと、レコード番号の降順 |
| `limit` | 省略すると **100件**。指定できるのは **最大500件** |
| `offset` | 最大 **10,000** |

> クエリの演算子と関数の一覧は、[クエリの書き方（公式）](https://cybozu.dev/ja/kintone/docs/overview/query/) で確認してください。

!!! warning "件数の上限に注意する"
    - `limit` を書かないと、**100件しか返ってきません**。「全件取ったつもりが100件だけだった」は、連携の不具合で最も多い原因の1つです
    - 1回で取れるのは最大500件です。それより多いときは、`offset` をずらして何回かに分けて取ります。ただし `offset` は10,000までです
    - 1万件を超えるような大量のデータは、**カーソル**（`/k/v1/records/cursor.json`）を使って取得します
    - cli-kintone の `record export` は、この分割の取得を自動で行ってくれます

!!! handson "ハンズオン：ブラウザのコンソールから REST API を呼ぶ"
    1. 受注アプリの一覧画面を開き、開発者ツールの **Console** を開く（#19 の 4.2）
    2. 次の1行を入力して Enter を押し、受注のレコードが返ってくることを確認する（`records` の中に、レコードが配列で入っている）

        ```javascript
        await kintone.api(kintone.api.url('/k/v1/records.json', true), 'GET', { app: kintone.app.getId(), query: 'amount >= 100000 order by order_date desc limit 10' });
        ```

    3. `query` の部分を、上の表の別のクエリ（例：`ステータス = "未確定"`）に変えて試す
    4. わざと `query: 'amout >= 100000'`（フィールドコードの誤り）にして実行し、エラーのメッセージを確認する
    5. 開発者ツールの **Network** のタブを開いてからもう一度実行し、`records.json` の通信の、リクエストとレスポンスの中身を確認する

> `kintone.app.getId()` は、今開いているアプリの ID を返す関数です。コンソールの中では、`await` をそのまま使えます。

---

## 【10:30-12:00】 セクション2: JavaScript から別のアプリを呼び出す

### 2.1 kintone.api と kintone.api.url（10:30-10:50）

画面の JavaScript から kintone の REST API を呼ぶには、`kintone.api` を使います。ログイン中のユーザーとして呼ばれるので（セッション認証）、**API トークンは不要** です。

```javascript
const response = await kintone.api(
  kintone.api.url('/k/v1/records.json', true),   // エンドポイントの URL
  'GET',                                          // メソッド
  { app: 3, query: 'order_no = "SO-2026-001"' }   // 送るデータ（オブジェクトで書く）
);
console.log(response.records);
```

| 書き方 | 意味 |
|---|---|
| `kintone.api.url('/k/v1/records.json', true)` | 今の環境の、正しい URL を作る。2つ目の `true` は「ゲストスペースなら、ゲストスペース用の URL にする」 |
| `kintone.api(url, method, data)` | REST API を呼び出す。結果は「約束（Promise）」で返るので、`await` で待つ |
| 成功したとき | レスポンスの JSON が、オブジェクトになって返る |
| 失敗したとき | エラーになる（`try` / `catch` の `catch` に進む）。`error.message` に kintone からのメッセージが入る |

> `kintone.api` の詳しい仕様は、[kintone.api の公式ドキュメント](https://cybozu.dev/ja/id/84b51223dd9e63a226e3e985/) と [kintone.api.url の公式ドキュメント](https://cybozu.dev/ja/id/cfcc7df6983c232a20afb4ca/) で確認してください。

### 2.2 ハンズオン：受注が「確定」になったら作業を作る（10:50-11:40）

受注のステータスを「確定」に進めたときに、**作業アプリに、その受注の作業を2件、自動で登録** します。

```mermaid
sequenceDiagram
  participant U as 利用者
  participant O as 受注アプリ（ブラウザの JavaScript）
  participant T as 作業アプリ（REST API）
  U->>O: 「確定する」を押す
  Note over O: app.record.detail.process.proceed<br>（次のステータスが「確定」か確認）
  O->>T: GET records.json<br>order_no = "SO-2026-001" の作業はあるか
  T-->>O: 0件
  O->>T: POST records.json<br>作業2件（納品物の準備、配送の手配）
  T-->>O: 登録した作業の ID
  O-->>U: ステータスが「確定」になる
  Note over O,T: 作業の登録に失敗したら、<br>event.error でアクションを取り消す
```

設計のポイント：

| ポイント | どうするか | 理由 |
|---|---|---|
| どのイベントで動かすか | `app.record.detail.process.proceed`（アクションを実行したとき）。`event.nextStatus.value` が「確定」のときだけ動く | 「確定を取り消す」のときには作らない |
| 失敗したら | `event.error` を入れて返し、**アクションを取り消す**（ステータスは未確定のまま） | 「確定したのに作業がない」状態を作らない。利用者がもう一度押せば再実行できる |
| 二重に作らない | 作る前に、同じ受注番号の作業がすでにあるかを調べる。あれば作らない | 「確定を取り消す」→「確定する」を繰り返したときに、作業が増えないようにする |
| まとめて登録 | `POST /k/v1/records.json` で2件を1回で登録する | リクエストの回数を減らす |
| ルックアップ | 作業の `order_no`（ルックアップ）に受注番号を入れる | REST API でルックアップのフィールドに値を入れると、ルックアップが実行され、顧客名もコピーされる |

**ファイル名：`order_confirm.js`**（受注アプリに適用する）

```javascript
(() => {
  'use strict';

  // ▼ 自分の環境に合わせて書き換える：作業アプリのアプリ ID（作業アプリの URL の /k/3/ の数字）
  const TASK_APP_ID = 3;

  const CONFIRMED_STATUS = '確定';

  // 受注番号をクエリの値に入れられるように、" と \ の前に \ を付ける
  const escapeQueryValue = (value) => {
    return value.replace(/\\/g, '\\\\').replace(/"/g, '\\"');
  };

  // 同じ受注番号の作業が、作業アプリにすでにあるかを調べる
  const hasTasks = async (orderNo) => {
    const response = await kintone.api(kintone.api.url('/k/v1/records.json', true), 'GET', {
      app: TASK_APP_ID,
      query: 'order_no = "' + escapeQueryValue(orderNo) + '" limit 1',
      fields: ['$id']
    });
    return response.records.length > 0;
  };

  // 作業1件分のデータを作る
  const buildTask = (taskName, orderRecord) => {
    const task = {
      task_name: { value: taskName },
      order_no: { value: orderRecord.order_no.value }   // ルックアップ：顧客名も自動でコピーされる
    };
    // 納期が入っていれば、作業の期限にする
    if (orderRecord.delivery_date.value) {
      task.due_date = { value: orderRecord.delivery_date.value };
    }
    return task;
  };

  // 作業アプリに、作業を2件まとめて登録する
  const createTasks = async (orderRecord) => {
    const response = await kintone.api(kintone.api.url('/k/v1/records.json', true), 'POST', {
      app: TASK_APP_ID,
      records: [
        buildTask('納品物の準備（' + orderRecord.order_no.value + '）', orderRecord),
        buildTask('配送の手配（' + orderRecord.order_no.value + '）', orderRecord)
      ]
    });
    return response.ids;   // 登録された作業のレコード ID の配列
  };

  // プロセス管理のアクションを実行したとき
  kintone.events.on('app.record.detail.process.proceed', async (event) => {
    // 次のステータスが「確定」でなければ何もしない
    if (event.nextStatus.value !== CONFIRMED_STATUS) {
      return event;
    }

    const record = event.record;
    try {
      if (await hasTasks(record.order_no.value)) {
        console.log('作業はすでに登録されているため、作りませんでした');
        return event;
      }
      const ids = await createTasks(record);
      console.log('作業を登録しました。レコード ID：', ids);
    } catch (error) {
      // 作業を作れなかったら、アクションを取り消す（ステータスは未確定のまま）
      event.error = '作業アプリへの登録に失敗したため、確定できませんでした：' + error.message;
    }
    return event;
  });
})();
```

| 書き方 | 意味 |
|---|---|
| `fields: ['$id']` | 取得するフィールドを、レコード ID だけにする。あるかどうかを調べるだけなので、余計なデータを取らない |
| `value.replace(/"/g, '\\"')` | 文字列の中の `"` を、すべて `\"` に置き換える（`/"/g` は「`"` をすべて」という意味の書き方） |
| `records: [ ..., ... ]` | 複数のレコードを配列で送る |
| `response.ids` | `POST /k/v1/records.json` のレスポンス。登録されたレコードの ID が配列で入っている |
| `event.error = '...'` | アクションを取り消し、画面の上部にメッセージを出す |

!!! handson "ハンズオン：確定のときに作業を自動で作る"
    1. 作業アプリを開き、URL の `/k/（数字）/` から **作業アプリのアプリ ID** を確認する
    2. `order_confirm.js` の `TASK_APP_ID` を、その数字に書き換えて保存する
    3. 受注アプリに `order_confirm.js` を追加でアップロードし、**保存** → **アプリを更新** をクリックする
    4. 新しい受注（例：受注番号 `SO-2026-020`、顧客コード C002、納期は1週間後）を登録する
    5. 詳細画面で **確定する** を押す
    6. 作業アプリを開き、「納品物の準備（SO-2026-020）」「配送の手配（SO-2026-020）」の2件が登録され、**顧客名と期限が入っている** ことを確認する
    7. 受注アプリに戻り、作業一覧（関連レコード一覧）に2件が表示されることを確認する
    8. **確定を取り消す** → **確定する** を押し、作業が増えない（2件のまま）ことを確認する

### 2.3 失敗のときの動きを確かめる（11:40-12:00）

連携は、**失敗したときにどうなるか** を確かめることが大切です。

!!! handson "ハンズオン：わざと失敗させる"
    1. `order_confirm.js` の `TASK_APP_ID` を、存在しない番号（例：`9999`）に書き換えて、ファイルを入れ替える
    2. 新しい受注を登録し、**確定する** を押す
    3. 画面の上部に「作業アプリへの登録に失敗したため、確定できませんでした：…」と表示され、**ステータスが未確定のまま** であることを確認する
    4. 開発者ツールの **Network** のタブで、失敗した `records.json` の通信のステータスコードとレスポンスの中身（`code`、`message`）を確認する
    5. `TASK_APP_ID` を正しい番号に戻してファイルを入れ替え、同じ受注で **確定する** を押すと、今度は成功することを確認する（**利用者がもう一度押すだけで再実行できる**）

kintone の REST API のエラーのレスポンスは、次のような JSON です。

```json
{
  "code": "GAIA_AP01",
  "id": "1505999166-897850006",
  "message": "指定したアプリ（id: 9999）が見つかりません。削除されている可能性があります。"
}
```

| 項目 | 意味 | 使い方 |
|---|---|---|
| `code` | エラーの種類を表すコード | プログラムで「どの失敗か」を見分ける |
| `id` | このエラーの1回ごとの番号 | 問い合わせのときに伝えると、調べてもらいやすい |
| `message` | 人が読むための説明 | 画面やログに出す |
| `errors` | （入力の誤りのとき）どのフィールドの何が誤りか | 項目ごとのエラーを表示する |

> 上の `code` と `message` は例です。実際の値は、Network のタブで自分の目で確認してください。

---

## 【13:00-14:30】 セクション3: cli-kintone と kintone.proxy

### 3.1 cli-kintone とは（13:00-13:15）

**cli-kintone** は、kintone のレコードを、**コマンドで CSV に書き出したり、CSV から登録・更新したりする** 公式のツールです。
#18 の画面からの CSV の読み込み・書き出しと同じことを、コマンドで行えます。

| | 画面からの CSV（#18） | cli-kintone |
|---|---|---|
| 操作 | 画面で毎回ファイルを選ぶ | コマンド1行 |
| 繰り返し | 毎回手で行う | 同じコマンドを何度でも実行できる。手順書に書ける |
| 自動化 | できない | パソコンの「タスク スケジューラ」などで決まった時刻に実行できる |
| 大量のデータ | 画面の上限に注意 | 件数の上限を気にせず書き出せる（分割の取得を自動で行う） |
| 認証 | ログインしたユーザー | API トークン（またはパスワード） |

主なコマンド：

| コマンド | すること |
|---|---|
| `record export` | レコードを CSV に書き出す |
| `record import` | CSV からレコードを登録する。`--update-key` を付けると、キーが一致するレコードは更新する |
| `record delete` | レコードを削除する |
| `customize apply` | JavaScript / CSS のファイルをアプリに適用する（#19 の 4.3） |

> コマンドとオプションの最新の一覧は、[cli-kintone のドキュメント](https://cli.kintone.dev/) で確認してください。

### 3.2 ハンズオン：cli-kintone で書き出す・登録する・更新する（13:15-13:55）

ここからのコマンドでは、次の部分を自分の環境の値に置き換えてください。

| 書いてある値 | 置き換えるもの |
|---|---|
| `https://example.cybozu.com` | 自分の kintone の URL（末尾の `/` は付けない） |
| `1` | 顧客アプリのアプリ ID |
| `API_TOKEN` | 1.2 で作った顧客アプリの API トークン |

!!! warning "Windows ではコマンド プロンプトを使う"
    書き出しでは、`>`（結果をファイルに書き込む記号）を使います。Windows の PowerShell で `>` を使うと、バージョンによっては kintone で読めない文字コードでファイルが作られることがあります。この回の手順は **コマンド プロンプト** で行ってください。

#### 書き出す（export）

=== "Windows（コマンド プロンプト）"

    ```bat
    cli-kintone.exe record export --base-url https://example.cybozu.com --api-token API_TOKEN --app 1 > customers_export.csv
    ```

=== "Mac（ターミナル）"

    ```bash
    ./cli-kintone record export --base-url https://example.cybozu.com --api-token API_TOKEN --app 1 > customers_export.csv
    ```

作業用のフォルダに `customers_export.csv` ができます。テキストエディタで開くと、1行目が **フィールドコード** の見出しになっています。

よく使うオプション：

| オプション | 意味 | 例 |
|---|---|---|
| `--condition` | 書き出すレコードの条件（1.4 のクエリの条件の部分） | `--condition "customer_code like \"C00\""` |
| `--order-by` | 並び順 | `--order-by "customer_code asc"` |
| `--fields` | 書き出すフィールド（カンマ区切り） | `--fields customer_code,customer_name,phone` |
| `--encoding` | 文字コード。`utf8`（初期値）か `sjis` | 表計算ソフトで開くなら `--encoding sjis` |

#### 登録する（import）

作業用のフォルダに、次の内容で `customers_new.csv` を作ります（文字コードは UTF-8）。**見出しの行は、フィールド名ではなくフィールドコード** で書きます。

```csv
customer_code,customer_name,zip_code,address,phone
C101,桜坂デザイン株式会社,1500002,東京都渋谷区渋谷1-10,03-0000-0101
C102,株式会社みなみ物流,3330801,埼玉県川口市東川口2-20,048-000-0102
C103,つばさ会計事務所,1010021,東京都千代田区外神田3-30,03-0000-0103
C104,株式会社かもめ工房,2310023,神奈川県横浜市中区山下町4-40,045-000-0104
C105,ひなた保育園,3360017,埼玉県さいたま市南区南浦和5-50,048-000-0105
```

> 会社名・住所・電話番号はすべて架空のものです。

=== "Windows（コマンド プロンプト）"

    ```bat
    cli-kintone.exe record import --base-url https://example.cybozu.com --api-token API_TOKEN --app 1 --file-path customers_new.csv
    ```

=== "Mac（ターミナル）"

    ```bash
    ./cli-kintone record import --base-url https://example.cybozu.com --api-token API_TOKEN --app 1 --file-path customers_new.csv
    ```

顧客アプリの一覧を開き、5件が追加されたことを確認します。

#### 更新する（import と --update-key）

`customers_new.csv` を次のように書き換えて、`customers_update.csv` という名前で保存します（C101 と C102 の電話番号を変え、C106 を新しく足しています）。

```csv
customer_code,customer_name,zip_code,address,phone
C101,桜坂デザイン株式会社,1500002,東京都渋谷区渋谷1-10,03-1111-0101
C102,株式会社みなみ物流,3330801,埼玉県川口市東川口2-20,048-111-0102
C106,あおぞら歯科クリニック,1300001,東京都墨田区吾妻橋6-60,03-0000-0106
```

=== "Windows（コマンド プロンプト）"

    ```bat
    cli-kintone.exe record import --base-url https://example.cybozu.com --api-token API_TOKEN --app 1 --file-path customers_update.csv --update-key customer_code
    ```

=== "Mac（ターミナル）"

    ```bash
    ./cli-kintone record import --base-url https://example.cybozu.com --api-token API_TOKEN --app 1 --file-path customers_update.csv --update-key customer_code
    ```

| 行 | 結果 |
|---|---|
| C101、C102 | 顧客コードが一致するレコードがあるので、**更新** される |
| C106 | 一致するレコードがないので、**追加** される |

このように、「あれば更新、なければ追加」する動きを **アップサート**（upsert）と言います。`--update-key` に指定できるのは、**レコード番号** か、**値の重複を禁止した** 文字列（1行）・数値のフィールドです。

!!! note "ルックアップのあるアプリに読み込むとき"
    受注アプリのように、ほかのアプリを参照するルックアップがあるアプリに API トークンで読み込むときは、**参照先のアプリ（顧客）のトークンも必要** になります。トークンはカンマでつないで、`--api-token 受注のトークン,顧客のトークン` のように指定します。
    くわしくは [cli-kintone のドキュメント](https://cli.kintone.dev/) の認証のオプションの説明で確認してください。

### 3.3 kintone.proxy で外部の REST API を呼ぶ（13:55-14:30）

kintone の画面の JavaScript から、**kintone 以外のサービスの REST API** を呼ぶときは、`kintone.proxy` を使います。

#### なぜ kintone.proxy を使うのか

ブラウザには、**表示しているページと違うドメインへの通信を制限する仕組み**（CORS と呼ばれる決まり）があります。kintone の画面（`（サブドメイン）.cybozu.com`）から、別のドメインの API を直接呼ぶと、相手のサービスが許可していない限り、ブラウザが結果を受け取らせません。
`kintone.proxy` を使うと、**kintone のサーバーが代わりに外部の API を呼び**、結果をブラウザに返してくれるので、この制限を受けません。

```mermaid
sequenceDiagram
  participant B as ブラウザ（kintone の画面の JavaScript）
  participant K as kintone のサーバー
  participant X as 外部の API
  B->>K: kintone.proxy(URL, メソッド, ヘッダー, データ)
  K->>X: 代わりにリクエストを送る
  X-->>K: レスポンス
  K-->>B: [ボディ（文字列）, ステータスコード, ヘッダー]
```

#### 書き方

```javascript
const [body, status, headers] = await kintone.proxy(url, method, requestHeaders, data);
```

| 引数・戻り値 | 意味 |
|---|---|
| `url` | 呼び出す外部の API の URL |
| `method` | `'GET'`、`'POST'`、`'PUT'`、`'DELETE'` |
| `requestHeaders` | 送るヘッダーのオブジェクト。なければ `{}` |
| `data` | 送るデータ（POST・PUT のとき）。GET・DELETE では URL の `?` の後ろに書き、ここは `{}` |
| `body` | レスポンスのボディ。**文字列** で返るので、JSON なら `JSON.parse(body)` でオブジェクトにする |
| `status` | ステータスコード（数値）。**200 以外でもエラーにはならない** ので、自分で確かめる |
| `headers` | レスポンスのヘッダー |

`const [body, status, headers] = ...` は、配列の1つ目・2つ目・3つ目を、それぞれの変数に入れる書き方です。

> 主な制限：レスポンスは文字列（テキスト）だけで、画像などは受け取れない。レスポンスのボディは10MBまで。最新の仕様は [kintone.proxy の公式ドキュメント](https://cybozu.dev/ja/id/c9377c4b54b8cf6acca21283/) で確認してください。

#### POST で JSON を送るときの形

総合演習（#22）では、`kintone.proxy` で外部のサービスにデータを登録します。JSON を POST で送る処理は、次の形の関数にしておくと、どのサービスにも使い回せます。

```javascript
// 外部の API に JSON を POST し、結果をオブジェクトで返す
// 成功（200 番台）でなければ、エラーにする
const postJson = async (url, extraHeaders, data) => {
  const requestHeaders = Object.assign({ 'Content-Type': 'application/json' }, extraHeaders);
  const [body, status] = await kintone.proxy(url, 'POST', requestHeaders, data);
  if (status < 200 || status >= 300) {
    throw new Error('外部の API の呼び出しに失敗しました（ステータスコード ' + status + '）：' + body);
  }
  return body === '' ? {} : JSON.parse(body);
};
```

| 書き方 | 意味 |
|---|---|
| `Object.assign({ ... }, extraHeaders)` | 共通のヘッダー（`Content-Type`）に、呼び出す側が渡したヘッダー（認証の情報など）を足す |
| `throw new Error('...')` | エラーを起こす。呼び出した側の `catch` に進む |
| `body === '' ? {} : JSON.parse(body)` | ボディが空なら空のオブジェクト、そうでなければ JSON をオブジェクトにする（`条件 ? A : B` は「条件が成り立てば A、でなければ B」） |

!!! warning "外部のサービスの認証情報を JavaScript に書かない"
    外部のサービスの API キーやパスワードを画面の JavaScript に書くと、アプリを使う人なら誰でも見られます。
    この研修の環境で試すときは、試したあとにすぐ認証情報を無効にするなど、扱いに注意してください。実務では、プラグインの設定に認証情報を保存し、利用者に見せずに外部の API を呼ぶ仕組み（`kintone.plugin.app.proxy`）などを使います。

#### ハンズオン：郵便番号から住所を調べる

無料で使える公開の API [zipcloud 郵便番号検索API](https://zipcloud.ibsnet.co.jp/doc/api) を使って、顧客の詳細画面に、**登録されている郵便番号で住所を調べ、登録されている住所と比べて表示するボタン** を追加します。

zipcloud の API は、次の URL を GET で呼ぶと、JSON で住所を返します。

```text
https://zipcloud.ibsnet.co.jp/api/search?zipcode=1000001
```

```json
{
  "message": null,
  "results": [
    {
      "address1": "東京都",
      "address2": "千代田区",
      "address3": "千代田",
      "kana1": "ﾄｳｷｮｳﾄ",
      "kana2": "ﾁﾖﾀﾞｸ",
      "kana3": "ﾁﾖﾀﾞ",
      "prefcode": "13",
      "zipcode": "1000001"
    }
  ],
  "status": 200
}
```

| 項目 | 意味 |
|---|---|
| `status` | 200 なら成功。400 は入力の誤り、500 は API の内部の問題 |
| `message` | エラーのときの説明。成功のときは `null` |
| `results` | 見つかった住所の配列。見つからないときは `null` |
| `address1`・`address2`・`address3` | 都道府県・市区町村・町域 |

> 上のレスポンスは形の例です。実際の値は、ブラウザで URL を開いて確認してください。

**ファイル名：`customer_zip_check.js`**（顧客アプリに適用する）

```javascript
(() => {
  'use strict';

  const BUTTON_ID = 'zip-check-button';
  const ZIP_API_URL = 'https://zipcloud.ibsnet.co.jp/api/search';

  // 郵便番号から住所（都道府県＋市区町村＋町域）を調べる。見つからなければ null を返す
  const searchAddress = async (zipCode) => {
    const url = ZIP_API_URL + '?zipcode=' + encodeURIComponent(zipCode);
    const [body, status] = await kintone.proxy(url, 'GET', {}, {});
    if (status !== 200) {
      throw new Error('郵便番号の検索に失敗しました（ステータスコード ' + status + '）');
    }
    const result = JSON.parse(body);
    if (result.status !== 200) {
      throw new Error(result.message);
    }
    if (result.results === null) {
      return null;
    }
    const first = result.results[0];
    return first.address1 + first.address2 + first.address3;
  };

  kintone.events.on('app.record.detail.show', (event) => {
    if (document.getElementById(BUTTON_ID) !== null) {
      return event;
    }

    const button = document.createElement('button');
    button.id = BUTTON_ID;
    button.textContent = '郵便番号で住所を確認';
    button.style.marginLeft = '16px';

    button.addEventListener('click', async () => {
      const zipCode = event.record.zip_code.value;
      if (!zipCode) {
        alert('郵便番号が登録されていません。');
        return;
      }
      try {
        const found = await searchAddress(zipCode);
        if (found === null) {
          alert('郵便番号 ' + zipCode + ' に当てはまる住所は見つかりませんでした。');
          return;
        }
        const registered = event.record.address.value || '';
        if (registered.startsWith(found)) {
          alert('登録されている住所は、郵便番号と一致しています。\n郵便番号の住所：' + found);
        } else {
          alert('登録されている住所が、郵便番号と一致しません。確認してください。\n郵便番号の住所：' + found + '\n登録されている住所：' + registered);
        }
      } catch (error) {
        alert('住所を確認できませんでした。\n' + error.message);
      }
    });

    kintone.app.record.getHeaderMenuSpaceElement().appendChild(button);
    return event;
  });
})();
```

!!! handson "ハンズオン：郵便番号で住所を確認するボタンを作る"
    1. `customer_zip_check.js` を作り、**顧客アプリ** にアップロードして、**保存** → **アプリを更新** をクリックする
    2. 顧客 C001（郵便番号 1000001）の詳細画面を開き、**郵便番号で住所を確認** を押して、結果が表示されることを確認する
    3. 開発者ツールの **Network** のタブで、ブラウザが通信している相手が **kintone のサーバー**（`proxy.json` のような名前）であり、zipcloud に直接通信していないことを確認する
    4. 顧客の郵便番号を、存在しない番号（例：`0000000`）に変えて試し、「見つかりませんでした」と表示されることを確認する（確認したら元に戻す）

---

## 【14:30-16:00】 セクション4: Webhook、エラー処理と再実行、連携の設計

### 4.1 Webhook の考え方（14:30-15:00）

ここまでの連携は、**こちらから相手を呼びに行く** 形でした。**Webhook**（ウェブフック）は逆に、**kintone でできごとが起きたときに、kintone のほうから、決めておいた URL にデータを送る** 仕組みです。

```mermaid
sequenceDiagram
  participant U as 利用者
  participant K as kintone
  participant R as 受け取り側のシステム（公開された URL）
  U->>K: レコードを登録・編集・ステータスを更新
  K->>R: POST（できごとの種類とレコードの内容を JSON で送る）
  R-->>K: 200（受け取った）
  Note over R: 受け取った内容で処理する<br>（例：別のシステムに登録する）
```

| | こちらから定期的に問い合わせる（ポーリング） | Webhook |
|---|---|---|
| 仕組み | 外のシステムが、数分ごとに REST API で「変わったレコードはあるか」を取得する | kintone が、できごとが起きたときにすぐ送る |
| 速さ | 問い合わせの間隔だけ遅れる | ほぼすぐ |
| リクエストの数 | 変化がなくても問い合わせる | できごとがあったときだけ |
| 受け取り側 | 不要（呼ぶ側だけでよい） | **インターネットから届く、公開された URL（HTTPS）が必要** |
| 送り損ねたとき | 次の問い合わせで拾える | 受け取り側が止まっていると、取りこぼすことがある |

kintone の Webhook は、アプリの **アプリの設定** → **設定** のタブ → **カスタマイズ／サービス連携** の欄の **Webhook** で設定します。送る先の URL と、どのできごと（レコードの追加・編集・削除、コメントの書き込み、ステータスの更新）で送るかを選びます。

!!! note "この研修では Webhook を設定しない"
    Webhook を試すには、インターネットから届く **受け取り側の URL** を用意する必要があります。外部のプログラムを動かすサーバーを用意しないこのコースでは、仕組みの理解にとどめます。
    実務で動作を確かめるときは、受け取り側のシステムのログで、届いたデータを確認します。設定画面にある送信の状況の確認のしかた、送られる JSON の形、送信に失敗したときの扱いは、[kintone ヘルプ](https://jp.cybozu.help/k/ja/) で「Webhook」を検索して確認してください。

> 総合演習（#22）の「ServiceNow でインシデントが解決したら、kintone の作業を更新する」は、**ServiceNow の側から kintone の REST API を呼ぶ** 形で作ります。受け取り側の公開が必要な Webhook を使わずに、こちらから呼びに行く形にしている、ということです。

### 4.2 エラー処理と再実行（15:00-15:40）

連携は、いつか必ず失敗します。ネットワークの一時的な問題、相手のサービスの停止、権限の変更、入力の誤り などです。大事なのは、**失敗したときに、データが中途半端な状態で残らないこと** と、**あとから安全にやり直せること** です。

#### 失敗の種類と対応

| 失敗の種類 | ステータスコードの例 | 再実行して直るか | 対応 |
|---|---|---|---|
| 入力の誤り | 400 | **直らない** | データを直してから実行する。エラーの内容を利用者に伝える |
| 認証・権限 | 401、403 | **直らない** | API トークンの権限・ユーザーの権限を直す |
| 見つからない | 404 | **直らない** | アプリ ID・URL・レコード ID を確認する |
| リクエストが多すぎる | 429 | 時間をおけば直る | 少し待ってから再実行する。リクエストの数を減らす（まとめて扱う API を使う） |
| 相手のサービスの問題・通信の問題 | 500 番台、通信の失敗 | 時間をおけば直ることが多い | 少し待ってから再実行する。続くときは相手のサービスの状況を確認する |

> **何度も自動でやり直さない**：失敗したらすぐに何度も再実行すると、相手のサービスに負担をかけ、429 のエラーを増やします。自動で再実行するなら、回数の上限（例：3回）を決め、間隔を空けます（例：1秒、2秒、4秒 と延ばす）。

#### 安全にやり直せる作りにする（冪等性）

**同じ処理を何回実行しても、結果が1回実行したときと同じになる** ことを、**冪等性（べきとうせい）** と言います。再実行を安全にするための、最も大事な考え方です。

| 作り方 | 冪等か | 今回の例 |
|---|---|---|
| 毎回「登録」する | **冪等ではない**（実行した回数だけ増える） | — |
| 登録する前に、あるかどうかを調べる | 冪等 | 2.2 の `hasTasks`（同じ受注番号の作業があれば作らない） |
| キーで「あれば更新、なければ追加」する | 冪等 | 3.2 の `--update-key customer_code`（アップサート） |
| 「値を設定する」更新（例：状態を「完了」にする） | 冪等 | 何回実行しても「完了」 |
| 「値を足す」更新（例：在庫に +1） | **冪等ではない** | — |

#### 同時の更新を防ぐ（リビジョン）

kintone のレコードには、更新のたびに増える **リビジョン**（版の番号）があります。
`PUT /k/v1/record.json` に `revision` を付けると、**自分が読んだときから、ほかの人がレコードを更新していた場合はエラー（409）にして、上書きを防げます**。連携で、人の操作とプログラムの更新がぶつかる可能性があるときに使います。

#### 失敗を記録する

連携の失敗は、あとから調べられるように記録します。

| 記録すること | 例 |
|---|---|
| いつ | 2026-12-09 10:15:30 |
| どのデータで | 受注番号 SO-2026-020 |
| 何をしようとして | 作業アプリへの登録 |
| どうなったか | ステータスコード 403、`code`、`id`、`message` |
| 再実行したか | 未実施 ／ 済み（誰が、いつ） |

今回の 2.2 では、失敗したらアクションを取り消して利用者に知らせ、利用者が押し直すことで再実行する形にしました。画面のない連携（総合演習の Salesforce・ServiceNow からの呼び出し）では、失敗を **ログやエラー用のレコード** に残し、運用の担当者が確認して再実行します。

### 4.3 連携インターフェース設計書（15:40-16:00）

連携を作るときは、**連携インターフェース設計書**（IF 設計書）を書きます。作る人・テストする人・運用保守する人が、同じ理解で作業するための資料です。

| 章 | 書くこと |
|---|---|
| 概要 | 何のための連携か。どのシステムからどのシステムへ、どのタイミングで |
| 方式 | REST API、CSV、Webhook など。認証の方式（API トークン、セッション） |
| 項目の対応表 | 送る側のフィールドと、受け取る側のフィールドの対応。変換のルール |
| 処理の流れ | 図（sequenceDiagram）と、手順 |
| エラー時の動き | 失敗の種類ごとの動き、再実行の方法、二重登録の防ぎ方、記録の残し方 |
| 制限 | 件数、リクエストの数、同時の実行など |

2.2 の連携を例にすると、項目の対応表は次のようになります。

| No | 受注アプリ（送る側） | 作業アプリ（受け取る側） | 変換のルール |
|---|---|---|---|
| 1 | — | 作業名（`task_name`） | 「納品物の準備（受注番号）」「配送の手配（受注番号）」の2件を作る |
| 2 | 受注番号（`order_no`） | 受注番号（`order_no`、ルックアップ） | そのまま |
| 3 | 顧客名（`customer_name`） | 顧客名（`customer_name`） | 送らない。作業アプリのルックアップで自動でコピーされる |
| 4 | 納期（`delivery_date`） | 期限（`due_date`） | 納期が空なら、期限も空 |
| 5 | — | 担当者（`assignee`） | 設定しない（作業アプリで人が決める） |

---

## 【16:00-18:00】 課題

### 課題1: cli-kintone で顧客データを一括登録・更新し、結果を確認する（40分）

次の手順を行い、結果を記録してください。

1. 顧客を10件（C201〜C210）登録する CSV を作り、cli-kintone で登録する
2. そのうち3件の住所と、新しい顧客2件（C211、C212）を含む CSV を作り、`--update-key customer_code` で読み込む
3. cli-kintone で、`customer_code` が `C2` で始まる顧客だけを、顧客コードの順に、`customer_code,customer_name,address` の3つのフィールドで書き出す
4. 書き出した CSV を開き、12件あること、3件の住所が更新されていることを確認する
5. わざと、重複禁止の顧客コードがすでにある C201 を含む CSV を、`--update-key` を **付けずに** 読み込み、どんなエラーになるかを記録する

<details markdown>
<summary>解答例（3. のコマンド）</summary>

**Windows（コマンド プロンプト）**

```bat
cli-kintone.exe record export --base-url https://example.cybozu.com --api-token API_TOKEN --app 1 --condition "customer_code like \"C2\"" --order-by "customer_code asc" --fields customer_code,customer_name,address > customers_c2.csv
```

**Mac（ターミナル）**

```bash
./cli-kintone record export --base-url https://example.cybozu.com --api-token API_TOKEN --app 1 --condition 'customer_code like "C2"' --order-by "customer_code asc" --fields customer_code,customer_name,address > customers_c2.csv
```

> `like` は「含む」なので、厳密には「C2 を含む」顧客が対象になります。この課題のデータでは「C2 で始まる」と同じ結果になります。kintone のクエリには「〜で始まる」の演算子がなく、文字列（1行）のフィールドでは大小の比較（`>=` など）も使えません。厳密に絞りたいときは、`customer_code in ("C201", "C202", "C203")` のように値を並べる、顧客の区分を表すフィールドを用意する、などの方法を検討します。

**確認ポイント**

- [ ] 1. のあと、顧客アプリに C201〜C210 の10件がある
- [ ] 2. で、3件が更新され、2件が追加された（合計で12件。重複していない）
- [ ] 3. の CSV の見出しが `customer_code,customer_name,address` の3列になっている
- [ ] 5. で、「値が重複している」という内容のエラーになり、**そのファイルの行が登録されなかった** ことを確認した（cli-kintone は、エラーのときにどこまで登録されたかを表示する。表示された内容を記録する）

</details>

### 課題2: ボタンを押すと外部の API から住所を取得して項目に入れる（30分）

顧客アプリの **追加・編集画面** に「郵便番号から住所を入力」ボタンを置き、押したら zipcloud の API で住所を調べて、**住所（`address`）に入れる** JavaScript（`customer_zip_fill.js`）を書いてください。

条件：

- 顧客アプリのフォームに **スペース** のフィールドを、郵便番号の右に置き、**要素 ID** を `zip_button_space` にする。ボタンはこの場所に置く（`kintone.app.record.getSpaceElement('zip_button_space')`）
- ボタンが押されたときは、イベントの中ではないので、`event.record` ではなく `kintone.app.record.get()` で今の画面のレコードを取得し、値を入れたら `kintone.app.record.set()` で画面に反映する
- 郵便番号が7桁の数字でなければ、`alert` で知らせて API を呼ばない
- 住所が見つからないときは、`alert` で知らせる。住所の欄は変えない

```javascript
// ヒント：画面のレコードを取得して、値を入れて、反映する
const current = kintone.app.record.get();     // { record: { ... } } の形で返る
current.record.address.value = '東京都千代田区千代田';
kintone.app.record.set(current);
```

<details markdown>
<summary>解答例</summary>

**ファイル名：`customer_zip_fill.js`**（顧客アプリに適用する）

```javascript
(() => {
  'use strict';

  const SPACE_ID = 'zip_button_space';
  const BUTTON_ID = 'zip-fill-button';
  const ZIP_API_URL = 'https://zipcloud.ibsnet.co.jp/api/search';

  // 郵便番号から住所を調べる。見つからなければ null を返す
  const searchAddress = async (zipCode) => {
    const url = ZIP_API_URL + '?zipcode=' + encodeURIComponent(zipCode);
    const [body, status] = await kintone.proxy(url, 'GET', {}, {});
    if (status !== 200) {
      throw new Error('郵便番号の検索に失敗しました（ステータスコード ' + status + '）');
    }
    const result = JSON.parse(body);
    if (result.status !== 200) {
      throw new Error(result.message);
    }
    if (result.results === null) {
      return null;
    }
    const first = result.results[0];
    return first.address1 + first.address2 + first.address3;
  };

  // 7桁の数字かどうかを調べる（/^[0-9]{7}$/ は「0〜9 の数字がちょうど7つ」という意味の書き方）
  const isValidZipCode = (zipCode) => {
    return /^[0-9]{7}$/.test(zipCode);
  };

  kintone.events.on(['app.record.create.show', 'app.record.edit.show'], (event) => {
    const space = kintone.app.record.getSpaceElement(SPACE_ID);
    if (space === null || document.getElementById(BUTTON_ID) !== null) {
      return event;
    }

    const button = document.createElement('button');
    button.id = BUTTON_ID;
    button.type = 'button';
    button.textContent = '郵便番号から住所を入力';

    button.addEventListener('click', async () => {
      const current = kintone.app.record.get();
      const zipCode = current.record.zip_code.value || '';

      if (!isValidZipCode(zipCode)) {
        alert('郵便番号は、ハイフンなしの7桁の数字で入力してください。');
        return;
      }

      try {
        button.disabled = true;   // 押している間は、もう一度押せないようにする
        const found = await searchAddress(zipCode);
        if (found === null) {
          alert('郵便番号 ' + zipCode + ' に当てはまる住所は見つかりませんでした。');
          return;
        }
        // API を待っている間に画面が変わっているかもしれないので、もう一度取得してから入れる
        const latest = kintone.app.record.get();
        latest.record.address.value = found;
        kintone.app.record.set(latest);
      } catch (error) {
        alert('住所を取得できませんでした。\n' + error.message);
      } finally {
        button.disabled = false;   // 成功しても失敗しても、ボタンを押せる状態に戻す
      }
    });

    space.appendChild(button);
    return event;
  });
})();
```

**確認ポイント**

- [ ] 追加画面と編集画面の両方に、ボタンが表示される（詳細画面には表示されない）
- [ ] 郵便番号 `1000001` でボタンを押すと、住所に「東京都千代田区千代田」が入る（番地は自分で続けて入力する）
- [ ] 郵便番号が `100-0001`（ハイフンあり）や6桁のときは、API を呼ばずに `alert` が出る
- [ ] 存在しない郵便番号のときは「見つかりませんでした」と表示され、住所の欄は変わらない
- [ ] 住所を入れたあと、**保存** して詳細画面で住所が保存されていることを確認した

**考え方のポイント**：住所の欄にすでに番地まで入っているとき、ボタンを押すと上書きされます。上書きの前に確認の画面（`confirm`）を出すかどうかは、利用者の使い方を聞いて決めます。

</details>

### 課題3: 連携インターフェース設計書を書く（30分）

課題2の「郵便番号から住所を入力」の連携について、4.3 の章立てで、連携インターフェース設計書を書いてください。少なくとも次の内容を含めます。

- 概要（どの画面で、誰が、何のために使うか）
- 方式（`kintone.proxy`、GET、認証なし）
- 項目の対応表（送る値・受け取る値と、kintone のフィールドの対応）
- エラー時の動き（郵便番号の形式の誤り、見つからない、API の失敗、通信の失敗）

<details markdown>
<summary>解答例（項目の対応表とエラー時の動き）</summary>

**項目の対応表**

| No | kintone（顧客アプリ） | zipcloud の API | 方向 | 変換のルール |
|---|---|---|---|---|
| 1 | 郵便番号（`zip_code`） | `zipcode`（URL のパラメータ） | kintone → API | 7桁の数字のみ。ハイフンは受け付けない |
| 2 | 住所（`address`） | `results[0].address1` + `address2` + `address3` | API → kintone | 3つをつなげる。複数見つかったときは1件目を使う |

**エラー時の動き**

| No | 状況 | 判定 | 動き | 住所の欄 |
|---|---|---|---|---|
| E1 | 郵便番号が7桁の数字ではない | 画面のプログラムで判定 | API を呼ばず、`alert` で形式を知らせる | 変えない |
| E2 | 住所が見つからない | `results` が `null` | `alert` で知らせる | 変えない |
| E3 | API が入力の誤りを返した | `status` が 400 | `alert` で `message` を表示する | 変えない |
| E4 | API の問題・通信の失敗 | `status` が 200 以外、または `kintone.proxy` が失敗 | `alert` で知らせる。利用者は時間をおいてもう一度押す | 変えない |

**補足として書くとよいこと**

- 二重の実行：API を待っている間はボタンを押せないようにする
- 制限：レスポンスは10MBまで（郵便番号の検索では問題にならない）
- 外部のサービスの利用規約を確認したこと、サービスが止まったときは手で入力する運用とすること

</details>

### 課題4: 振り返り（20分）

次の3つを書いてください。

1. 「API トークン」「セッション認証（`kintone.api`）」「`kintone.proxy`」の使い分けを、自分の言葉で3行で説明する
2. 2.2 の「確定で作業を作る」連携を、もし「保存が終わったあと（`submit.success`）」で作っていたら、失敗のときに何が起きるかを考える
3. 総合演習（#21〜#23）で、kintone と Salesforce・ServiceNow をつなぐときに、今回のどの内容が使えそうかを書き出す

---

## 実務でどう使われるか

| よくある作業 | この回の内容との関係 |
|---|---|
| アドオン開発（連携） | アプリどうしの自動登録（`kintone.api`）、外部のサービスの呼び出し（`kintone.proxy`）は、kintone の開発でよく頼まれる内容。冪等性とエラー時の動きを設計してから作る |
| 移行 | 表計算ソフトや古いシステムのデータを CSV にして、cli-kintone で読み込む。`--update-key` でやり直しのできる手順にし、手順書にコマンドを書く |
| 定期的なデータの受け渡し | cli-kintone の書き出し・読み込みを、手順書やスケジュールの仕組みに組み込む |
| 設計 | 連携インターフェース設計書（項目の対応表、エラー時の動き、制限）を書く。件数の上限・リクエストの数の上限を確認する |
| テスト | 正常な場合に加えて、権限がない・相手が止まっている・二重に実行した、などの失敗の場合を試す |
| 運用保守 | 「連携が止まった」という問い合わせで、ステータスコードとエラーの `code`・`id`・`message` から原因を切り分ける。API トークンの権限の変更や削除が原因のことも多い |

## スキルシートに書ける表現の例

> 研修で学んだ内容と、実務で経験した内容は区別して書きます。研修で学んだものは「（研修）」と書き添えるなど、読み手が区別できるようにしてください。

- kintone REST API（レコードの取得・一括登録・更新、プロセス管理のアクションの実行、クエリ）を用いたアプリ間連携の実装（研修）
- kintone.proxy を用いた外部の REST API（郵便番号の検索）との連携（研修）
- cli-kintone を用いた CSV でのデータの一括登録・更新（アップサート）・書き出し（研修）
- 連携インターフェース設計書（項目の対応表、エラー時の動き、再実行の方針）の作成（研修）

---

## 今回のまとめ

### 学習した内容

#### REST API の基本
- エンドポイント・メソッド・ステータスコード・JSON
- 認証の方式：API トークン、パスワード認証、セッション認証（`kintone.api`）
- 主なエンドポイント：`record.json`、`records.json`、`record/status.json`、カーソル
- クエリ：条件、`order by`、`limit`（省略で100件、最大500件）、`offset`（最大10,000）

#### 3つの連携の方法
- `kintone.api`：画面の JavaScript から kintone の別のアプリを操作する（確定で作業を作る）
- cli-kintone：コマンドで CSV の書き出し・登録・更新（`--update-key` でアップサート）
- `kintone.proxy`：kintone のサーバーを通して、外部の REST API を呼ぶ（郵便番号の検索）

#### 連携の設計
- Webhook（kintone から送る）と、ポーリング（こちらから問い合わせる）の違い
- 失敗の種類ごとの対応、冪等性、リビジョン、失敗の記録
- 連携インターフェース設計書の章立てと、項目の対応表

### 重要なポイント

1. **API トークン・パスワードを、画面の JavaScript に書かない** — 画面の JavaScript から kintone を呼ぶときは `kintone.api`（セッション認証）を使う
2. **`limit` を書かないと100件しか返らない** — 最大500件、`offset` は10,000まで。大量のデータはカーソルか cli-kintone で
3. **まとめて扱える API を使う** — リクエストの数の上限に早く達しないように
4. **やり直せる作りにする（冪等性）** — 登録の前に調べる、キーでアップサートする
5. **`kintone.proxy` は 200 以外でもエラーにならない** — ステータスコードを自分で確かめる

### 初心者がつまずきやすいポイント

| つまずきポイント | 結論 |
|---|---|
| API トークンで呼んだら、権限のエラーになる | トークンの権限（閲覧・追加・編集）が足りない、またはトークンを作ったあと **アプリを更新** していない |
| 全件を取ったはずが100件しかない | `limit` の初期値は100件。500件ずつ `offset` をずらすか、cli-kintone やカーソルを使う |
| クエリがエラーになる | フィールドコードの誤り、文字列を `"` で囲んでいない、フィールドの種類に合わない演算子（チェックボックスに `=` など） |
| cli-kintone で書き出した CSV が文字化けする | 表計算ソフトで開くなら `--encoding sjis` を付ける。Windows は PowerShell ではなくコマンド プロンプトで `>` を使う |
| ルックアップのあるアプリに cli-kintone で読み込めない | 参照先のアプリのトークンも、カンマでつないで指定する |
| `kintone.proxy` の結果がオブジェクトとして使えない | ボディは文字列で返る。`JSON.parse(body)` でオブジェクトにする |
| 確定を押し直したら、作業が増えた | 登録の前に、同じキーのレコードがあるかを調べていない（冪等ではない） |

### 次回の予告

次回（#21）から、**総合演習** に入ります。

- これまでに作った Salesforce・ServiceNow・kintone を、1つの業務の流れとしてつなぐ
- 要件の確認と、連携インターフェース設計書の作成
- Salesforce の商談が「成立」になったら、kintone の受注アプリにレコードを作る

今回学んだ REST API の考え方（認証、エンドポイント、エラー処理、冪等性）と `kintone.proxy` を、ほかの製品とつなぐときに使います。
