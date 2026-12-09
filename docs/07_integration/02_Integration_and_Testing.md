# 総合演習②：残りの連携と結合テスト

> **#22** ／ 講義6時間 + 課題2時間
> 前提知識: [総合演習①：要件確認・設計と最初の連携](01_Design_and_First_Integration.md)（#21）

!!! env "使用する環境（確認日：2026-12-09）"
    - #21 と同じ3つの環境を使います（[Salesforce Developer Edition](https://developer.salesforce.com/signup)、[ServiceNow PDI](https://developer.servicenow.com/dev.do)、[kintone 開発者ライセンス](https://cybozu.dev/ja/kintone/developer-license/)）。条件は #21 の冒頭を参照してください。
    - 今回は ServiceNow を使います。PDI が休止している場合は、ServiceNow Developer Program のサイトから起動してから始めてください。

## 今回のスケジュール（8時間）

| 時間 | 内容 | 対応セクション |
|---|---|---|
| **9:00-10:30** | 🖐 kintone → ServiceNow の連携（JavaScript カスタマイズ、kintone.proxy） | セクション1 |
| **10:30-12:00** | 🖐 ServiceNow → kintone の連携（Business Rule、REST メッセージ） | セクション2 |
| **12:00-13:00** | 昼休憩 | — |
| **13:00-14:30** | ✍ 結合テスト仕様書（正常系、エラー時、データの不整合） | セクション3 |
| **14:30-16:00** | 🖐 結合テストの実施、不具合の修正、証跡の整理 | セクション4 |
| **16:00-18:00** | 課題 | — |

## この回のゴール

- kintone の JavaScript カスタマイズから、kintone.proxy で ServiceNow の Table API を呼び出してインシデントを登録できる
- ServiceNow の Business Rule から、REST メッセージ（RESTMessageV2）で kintone の REST API を呼び出してレコードを更新できる
- 認証情報の置き場所と、プラグインを使わない kintone.proxy の注意点を説明できる
- 結合テスト仕様書（正常系、エラー時、データの不整合）を書き、テストを実施して証跡を残せる

---

## 【9:00-10:30】 セクション1: kintone → ServiceNow の連携（IF-02）

### 1.1 IF-02 の設計書（9:00-9:15）

#21 の IF-01 と同じ形で、IF-02 の設計書を書きます。

#### ① 概要

| 項目 | 内容 |
|---|---|
| IF番号・名前 | IF-02 インシデント登録 |
| 目的 | 作業中に見つかった不具合を、電話ではなく記録の残る形で情報システム部に伝える（P2、R5・R6） |
| 送る側 → 受け取る側 | kintone（作業アプリ）→ ServiceNow（インシデント） |
| きっかけ | 作業の編集画面で、不具合（`has_defect`）の「あり」にチェックを入れて保存したとき（インシデント番号がまだ空の場合だけ） |
| 方式 | 同期。保存のボタンを押したときに JavaScript が ServiceNow を呼び出し、返ってきたインシデント番号を同じ保存で作業に書き込む |
| API | 検索：`GET /api/now/table/incident`、登録：`POST /api/now/table/incident`（ServiceNow の Table API） |
| 認証 | Basic 認証。ServiceNow に研修用の連携専用ユーザーを作る |
| 呼び出しの仕組み | `kintone.proxy`（kintone のサーバーを経由して外部の API を呼ぶ） |

> **なぜ同期にするのか**：作業担当は、保存した直後にインシデント番号を見て、情報システム部への問い合わせに使います（R6）。また、登録に失敗したら**保存そのものを止めて**、作業担当にその場で気づいてもらえます。非同期にすると、失敗に気づく仕組みを別に作る必要があります。

#### ② 処理の流れ

```mermaid
sequenceDiagram
  participant U as 作業担当
  participant K as kintone（作業アプリの JavaScript）
  participant P as kintone のサーバー（proxy）
  participant S as ServiceNow
  U->>K: 不具合を「あり」にして保存
  K->>K: インシデント番号が空か、不具合の内容があるかを確認
  K->>P: kintone.proxy（GET 検索）
  P->>S: GET /api/now/table/incident?sysparm_query=correlation_id=…
  S-->>K: 検索結果
  alt すでにある
    K->>K: 見つかったインシデント番号を使う
  else まだない
    K->>P: kintone.proxy（POST 登録）
    P->>S: POST /api/now/table/incident
    S-->>K: 201 と、インシデント番号
  end
  K->>K: インシデント番号・状態を作業に書き込む
  K-->>U: 保存完了
  Note over K,U: 失敗したら event.error で保存を中止し、メッセージを表示
```

#### ③ 項目の対応表

| No | kintone（作業） | フィールドコード | ServiceNow（incident） | 列名 | 変換 |
|---|---|---|---|---|---|
| 1 | 作業名 | `task_name` | 簡単な説明（Short description） | `short_description` | 先頭に `[kintone作業] ` を付ける |
| 2 | 不具合の内容、受注番号、顧客名、担当者、作業のURL | `defect_detail`、`order_no`、`customer_name`、`assignee` | 説明（Description） | `description` | 改行でつなげて1つの文章にする |
| 3 | レコードID | （`$id`） | Correlation ID | `correlation_id` | そのまま |
| 4 | （固定値） | — | Correlation display | `correlation_display` | `kintone作業` |
| 5 | （固定値） | — | 緊急度・影響度 | `urgency`・`impact` | どちらも `2`（中） |
| 6 | インシデント番号 ← | `incident_number` | 番号（Number） | `number` | 応答の値を書き込む |
| 7 | インシデント状態 ← | `incident_state` | — | — | `未解決` を書き込む |
| — | 状態 | `ステータス` | — | — | **変えない**（プロセス管理のステータスは保存のイベントでは変えられないため。作業が止まっていることは、インシデント状態「未解決」で表す） |

#### ④ エラー時の動き

| No | 起きること | 動き | 作業担当がすること |
|---|---|---|---|
| E1 | 不具合の内容が空 | 「不具合の内容」の項目にエラーを表示し、保存しない | 内容を入力して保存し直す |
| E2 | ServiceNow のユーザー・パスワードが違う（401） | 画面の上にエラーを表示し、保存しない | 情報システム部に連絡する |
| E3 | ServiceNow が休止中・つながらない | 画面の上にエラーを表示し、保存しない | 時間をおいて保存し直す。急ぐ場合は不具合の「あり」を外して保存し、電話で連絡する |
| E4 | インシデントは登録されたが、kintone の保存が別の理由で失敗した | ServiceNow にインシデントだけが残る | 保存し直す。検索で同じインシデントが見つかるので、二重に登録されない |

#### ⑤ 再実行の方法

- 保存し直すだけでよい（保存が成功するまで、インシデント番号は空のまま）
- 登録の前に `correlation_id` で検索するので、何回保存し直してもインシデントは1件だけになる（冪等）

### 1.2 ServiceNow に連携専用のユーザーを作る（9:15-9:30）

kintone から ServiceNow を呼び出すときは、**連携専用のユーザー**を作り、そのユーザーで Basic 認証します。
自分の管理者（admin）のユーザーを使ってはいけません。理由は次のとおりです。

| 専用ユーザーにする理由 | 説明 |
|---|---|
| 権限を最小にできる | インシデントを登録できる権限（ロール）だけを与える。管理者の権限が漏れると、インスタンス全体を操作されてしまう |
| 画面にログインさせない | 「Web サービスアクセスのみ」にすると、API からしか使えない |
| 誰が登録したかわかる | インシデントの作成者が連携専用ユーザーになり、手で登録したものと区別できる |
| パスワードを変えやすい | 人の異動や退職と関係なく、連携のパスワードを管理できる |

!!! handson "ハンズオン：連携専用ユーザーを作る"
    1. ServiceNow の PDI に admin でログインする
    2. フィルターナビゲーター（左上の **All**）で `Users` と入力し、**User Administration** → **Users** を開く
    3. **New** をクリックし、次の値を入力する
        - User ID：`kintone.integration`
        - First name：`kintone`
        - Last name：`連携`
        - **Web service access only**：チェックを入れる
    4. **Submit** ではなく、フォームの上で右クリック → **Save** をクリックして、同じ画面にとどまる
    5. フォームの上の **Set Password** をクリックし、パスワードを入力して **Save Password** をクリックする（パスワードは英数字と記号だけにする。この後 JavaScript で使うため）
    6. フォームの下の **Roles** タブで **Edit...** をクリックし、`itil` を右側に移して **Save** する
    7. 設定したパスワードは、パスワードの管理と同じように扱う（設計書やチャットに書かない）

`itil` は、インシデントの登録・参照ができるロールです。画面の名前や、REST API に必要なロールは、ServiceNow のバージョンで変わることがあります。登録で 403 が返る場合は、[ServiceNow の公式ドキュメント](https://www.servicenow.com/docs/) で Table API に必要な権限を確認してください。

### 1.3 REST API Explorer で API の形を確かめる（9:30-9:40）

コードを書く前に、ServiceNow の **REST API Explorer** で、送る内容と返ってくる内容を確かめます。

!!! handson "ハンズオン：REST API Explorer でインシデントを登録してみる"
    1. フィルターナビゲーターで `REST API Explorer` と入力し、**System Web Services** → **REST** → **REST API Explorer** を開く
    2. Namespace が `now`、API Name が `Table API` になっていることを確認し、左の一覧から **Create a record (POST)** を選ぶ
    3. **tableName** に `incident` を選ぶ
    4. **Request Body** の **Raw** に次の JSON を入力する
    5. **Send** をクリックし、応答の **Status code** が `201 Created` であること、応答の本文の `result` の中に `number`（`INC` で始まる番号）があることを確認する
    6. 試しに作ったインシデントは、番号を控えておき、後でテストデータとして使う（または削除する）

```json
{
  "short_description": "[kintone作業] REST API Explorer からの確認",
  "urgency": "2",
  "impact": "2",
  "correlation_id": "999999",
  "correlation_display": "kintone作業"
}
```

REST API Explorer の画面の下には、同じ呼び出しをするためのコードの例（URL とヘッダー）も表示されます。この URL の形（`https://（インスタンス名）.service-now.com/api/now/table/incident`）を JavaScript で使います。

### 1.4 kintone の作業アプリに項目を追加する（9:40-9:50）

#21 のセクション2.4 で確定した表のとおりに、作業アプリに連携用のフィールドを追加します。#18 で作ったフィールド（`task_name`、`has_defect`、`defect_detail` など）は、そのまま使います。

!!! handson "ハンズオン：作業アプリに連携用のフィールドを追加する"
    1. kintone の **作業**アプリの設定画面を開き、**フォーム** タブを開く
    2. 次のフィールドを追加する
        - 文字列（1行）「インシデント番号」：フィールドコード `incident_number`
        - 文字列（1行）「インシデント状態」：`incident_state`
        - 日時「解決日時」：`incident_resolved_at`
    3. #18 のフィールドが、次のとおりになっていることを確認する
        - 「作業名」：`task_name`
        - 「不具合」：`has_defect`（チェックボックス、選択肢は `あり` の1つ）
        - 「不具合の内容」：`defect_detail`
    4. **フォームを保存** → **アプリを更新** をクリックする
    5. **設定** タブの **プロセス管理** で、アクション名が `作業を開始する`（未着手 → 作業中）になっていることを確認する（IF-03 で使う）

### 1.5 JavaScript を書く（9:50-10:15）

ファイルは2つに分けます。

| ファイル | 中身 |
|---|---|
| `sn_config.js` | ServiceNow の接続先と、連携専用ユーザーの認証情報（設定） |
| `work_incident.js` | 処理（イベント、検索、登録、エラー表示） |

#### 認証情報の置き場所と、プラグインを使わない kintone.proxy の注意点

R11（パスワードをプログラムに書かない）に対して、IF-01 では Salesforce の外部ログイン情報、IF-03 では ServiceNow の REST メッセージのレコードに認証情報を置きました。どちらも**サーバーの中に保存され、利用者のブラウザには届きません**。

ところが kintone の JavaScript カスタマイズは、**利用者のブラウザで動きます**。kintone.proxy は「kintone のサーバーを経由して外部を呼ぶ」仕組みですが、送るヘッダー（パスワード）を組み立てるのはブラウザの中の JavaScript です。

```mermaid
flowchart LR
  subgraph B["利用者のブラウザ"]
    J["作業アプリの JavaScript<br>（sn_config.js にパスワード）"]
  end
  subgraph K["kintone のサーバー"]
    P["proxy"]
  end
  S["ServiceNow"]
  J -- "パスワード入りのヘッダー" --> P --> S
  X["開発者ツールで<br>JavaScript を見られる人"] -. "パスワードが見える" .-> J
```

つまり、**プラグインを使わずに kintone.proxy でパスワードを送ると、そのアプリを開ける人は、ブラウザの開発者ツールでパスワードを見ることができます**。ファイルを分けても、この点は変わりません。そこで、研修では次の対策をとります。

| 対策 | 内容 |
|---|---|
| 処理のコードに書かない | 認証情報は `sn_config.js` に分け、`work_incident.js` には書かない。処理のコードを共有・レビューに出しても漏れない |
| 権限を絞った専用ユーザー | 漏れても、インシデントの登録・参照しかできない。画面にはログインできない（1.2） |
| 設定ファイルを広めない | `sn_config.js` は Git やチャット、設計書に貼らない。ファイルを渡すときは別の経路で |
| アプリを開ける人を絞る | 作業アプリのアクセス権を、作業担当と管理者だけにする |
| パスワードを定期的に変える | 運用手順書に、変える手順と時期を書く（#23） |

!!! note "参考：プラグインのプロキシ設定（実務での方法）"
    kintone では、**プラグイン**の設定画面で `kintone.plugin.app.setProxyConfig` を使ってヘッダー（パスワードなど）を保存し、JavaScript からは `kintone.plugin.app.proxy` で呼び出す方法があります。こうすると、保存したヘッダーは kintone のサーバーの中で付け加えられ、**利用者のブラウザにパスワードが届きません**。実務で外部の API の認証情報を扱うときは、この方法を使います。
    プラグインは、設定画面の HTML・JavaScript と設定ファイル（manifest）をまとめてパッケージにする必要があり、総合演習の範囲を超えるため紹介にとどめます。詳しくは公式の [kintone.plugin.app.setProxyConfig](https://cybozu.dev/ja/id/28058eda48d7908ac4edb765/) と [kintone.plugin.app.proxy](https://cybozu.dev/ja/id/bcbba33a205d0eaad724c342/) を参照してください。

#### sn_config.js

```javascript
// ServiceNow の接続設定（IF-02 インシデント登録）
// このファイルには認証情報が入るため、Git・チャット・設計書には貼らないこと。
// 処理は work_incident.js に書き、このファイルには設定だけを書く。
window.SAMPLE_SN_CONFIG = {
  // PDI の URL（末尾に / を付けない）
  instanceUrl: 'https://devXXXXX.service-now.com',
  // 1.2 で作った連携専用ユーザー
  user: 'kintone.integration',
  password: 'ここに連携専用ユーザーのパスワードを入れる'
};
```

#### work_incident.js

```javascript
(function () {
  'use strict';

  var DEFECT_OPTION = 'あり';           // 不具合（has_defect）のチェックボックスの選択肢（#18）
  var INCIDENT_OPEN = '未解決';         // インシデント状態
  var SOURCE_NAME = 'kintone作業';      // ServiceNow の correlation_display に入れる値

  // 不具合の「あり」にチェックが入っているか
  function hasDefect(record) {
    return record.has_defect.value.indexOf(DEFECT_OPTION) !== -1;
  }

  // 設定ファイル（sn_config.js）が読み込まれているかを確認して返す
  function getConfig() {
    var config = window.SAMPLE_SN_CONFIG;
    if (!config || !config.instanceUrl || !config.user || !config.password) {
      throw new Error('ServiceNow の接続設定（sn_config.js）が読み込まれていません。');
    }
    return config;
  }

  // ServiceNow に送るヘッダー（Basic 認証）
  function buildHeaders(config) {
    return {
      'Authorization': 'Basic ' + window.btoa(config.user + ':' + config.password),
      'Accept': 'application/json',
      'Content-Type': 'application/json'
    };
  }

  // 長いエラーの本文を、画面に出せる長さに切る
  function shorten(text) {
    var s = String(text);
    return s.length > 200 ? s.substring(0, 200) + '…' : s;
  }

  // 同じ作業のインシデントが、すでに ServiceNow にあるかを探す（二重登録を防ぐ）
  function findIncident(config, recordId) {
    var query = 'correlation_id=' + recordId + '^correlation_display=' + SOURCE_NAME;
    var url = config.instanceUrl + '/api/now/table/incident'
      + '?sysparm_query=' + encodeURIComponent(query)
      + '&sysparm_fields=number,sys_id'
      + '&sysparm_limit=1';

    return kintone.proxy(url, 'GET', buildHeaders(config), {}).then(function (resp) {
      var body = resp[0];
      var status = resp[1];
      if (status !== 200) {
        throw new Error('インシデントの検索に失敗しました（HTTP ' + status + '）: ' + shorten(body));
      }
      var results = JSON.parse(body).result;
      return results.length > 0 ? results[0] : null;
    });
  }

  // ServiceNow にインシデントを登録する
  function createIncident(config, record, recordId) {
    var assigneeNames = record.assignee.value.map(function (user) {
      return user.name;
    }).join('、');
    var recordUrl = location.origin + '/k/' + kintone.app.getId() + '/show#record=' + recordId;

    var description = [
      '不具合の内容: ' + record.defect_detail.value,
      '受注番号: ' + (record.order_no.value || '（なし）'),
      '顧客名: ' + (record.customer_name.value || '（なし）'),
      '担当者: ' + (assigneeNames || '（なし）'),
      'kintone の作業: ' + recordUrl
    ].join('\n');

    var body = {
      short_description: '[kintone作業] ' + record.task_name.value,
      description: description,
      urgency: '2',
      impact: '2',
      correlation_id: String(recordId),
      correlation_display: SOURCE_NAME
    };

    var url = config.instanceUrl + '/api/now/table/incident?sysparm_fields=number,sys_id';

    return kintone.proxy(url, 'POST', buildHeaders(config), JSON.stringify(body)).then(function (resp) {
      var resBody = resp[0];
      var status = resp[1];
      if (status !== 201) {
        throw new Error('インシデントの登録に失敗しました（HTTP ' + status + '）: ' + shorten(resBody));
      }
      return JSON.parse(resBody).result;
    });
  }

  // 新規作成の画面：不具合とインシデントの項目は入力できないようにする
  //（新規作成のときはレコードIDがまだないため、不具合の登録は編集画面で行う）
  kintone.events.on('app.record.create.show', function (event) {
    var record = event.record;
    record.has_defect.disabled = true;
    record.incident_number.disabled = true;
    record.incident_state.disabled = true;
    record.incident_resolved_at.disabled = true;
    return event;
  });

  // 編集画面：インシデントの項目は連携でだけ変える。登録済みなら不具合のチェックも外せない
  kintone.events.on('app.record.edit.show', function (event) {
    var record = event.record;
    record.incident_number.disabled = true;
    record.incident_state.disabled = true;
    record.incident_resolved_at.disabled = true;
    if (record.incident_number.value) {
      record.has_defect.disabled = true;
    }
    return event;
  });

  // 一覧画面での編集：不具合とインシデントの項目は変えられないようにする
  kintone.events.on('app.record.index.edit.show', function (event) {
    var record = event.record;
    record.has_defect.disabled = true;
    record.defect_detail.disabled = true;
    record.incident_number.disabled = true;
    record.incident_state.disabled = true;
    record.incident_resolved_at.disabled = true;
    return event;
  });

  // 編集画面で保存するとき：不具合が「あり」ならインシデントを登録する
  kintone.events.on('app.record.edit.submit', function (event) {
    var record = event.record;

    // 不具合なし、またはすでに登録済みなら何もしない
    if (!hasDefect(record) || record.incident_number.value) {
      return event;
    }

    // 不具合の内容は必須
    if (!record.defect_detail.value) {
      record.defect_detail.error = '不具合が「あり」のときは、不具合の内容を入力してください。';
      return event;
    }

    var config;
    try {
      config = getConfig();
    } catch (e) {
      event.error = e.message;
      return event;
    }

    var recordId = event.recordId;

    return findIncident(config, recordId).then(function (found) {
      // すでにあればそれを使い、なければ登録する
      return found ? found : createIncident(config, record, recordId);
    }).then(function (incident) {
      record.incident_number.value = incident.number;
      record.incident_state.value = INCIDENT_OPEN;
      // ステータス（プロセス管理）は、保存のイベントでは変えられないので変えない
      return event;
    }).catch(function (error) {
      var message = (error && error.message) ? error.message : shorten(error);
      event.error = 'ServiceNow へのインシデント登録に失敗したため、保存を中止しました。'
        + '時間をおいて保存し直してください。解決しない場合は情報システム部に連絡してください。（' + message + '）';
      return event;
    });
  });
})();
```

コードの要点を確認します。

| 箇所 | 説明 |
|---|---|
| `kintone.proxy(url, method, headers, data)` | 成功・失敗のコールバックを省略すると Promise が返り、`[本文, 状態コード, ヘッダー]` の配列で結果を受け取れる |
| `status !== 201` などの確認 | 公式の説明には、4xx・5xx の応答が成功・失敗のどちらで返るかが書かれていない。そのため、**成功で返ってきても状態コードを必ず確認し**、失敗で返ってきた場合も `catch` で受ける |
| 保存のイベントで Promise を返す | kintone は Promise が終わるまで保存を待つ。その間に項目の値を書き換えると、書き換えた値で保存される |
| `event.error` ／ `record.（項目）.error` | 画面の上、または項目にエラーを表示し、保存を中止する |
| `findIncident` を先に呼ぶ | E4（インシデントだけ登録されて kintone の保存が失敗した）のあとで保存し直しても、二重に登録しない |
| ステータスを変えていない | プロセス管理のステータスは、`event.record` を書き換えても変わらない（#19）。インシデント状態のフィールドで、不具合の対応中であることを表す |
| `window.btoa` | 「ユーザー名:パスワード」を Base64 という形に変える（Basic 認証の決まり）。英数字と記号だけの文字列にしか使えない |

#20 では、kintone.proxy で JSON を送る汎用の関数 `postJson` を作りました。ここでは検索（GET）と登録（POST）で応答の確かめ方が違うため、それぞれの関数に分けて書いています。kintone.proxy のくわしい仕様は、公式の [kintone.proxy の説明](https://cybozu.dev/ja/kintone/docs/js-api/proxy/kintone-proxy/) で確認してください。

### 1.6 適用と動作確認（10:15-10:30）

!!! handson "ハンズオン：JavaScript を適用して動かす"
    1. `sn_config.js` の `instanceUrl` と `password` を自分の値に書き換える
    2. 作業アプリの設定画面で **設定** タブ → **JavaScript / CSSでカスタマイズ** を開く
    3. **PC用のJavaScriptファイル** に、**`sn_config.js` → `work_incident.js` の順に**アップロードする（設定を先に読み込むため。順番が逆だと「接続設定が読み込まれていません」になる）
    4. **保存** → **アプリを更新** をクリックする
    5. 作業アプリで、作業を1件新規作成する（作業名 `中央オフィス 棚の設置`）。ステータスは **未着手** のままにする。新規作成の画面では「不具合」にチェックを入れられないことを確認する
    6. 保存した作業を **編集** し、「不具合」の **あり** にチェックを入れ、不具合の内容に `組立式の棚の部品が1つ足りない` と入力して **保存** する
    7. 保存した作業に、インシデント番号（`INC` で始まる）が入り、インシデント状態が `未解決` になったことを確認する（ステータスは **未着手** のまま）
    8. ServiceNow で **Incident** → **All** を開き、同じ番号のインシデントがあること、**Correlation ID** に作業のレコードIDが入っていることを確認する（Correlation ID がフォームにない場合は、一覧の列に追加して確認する）

インシデント番号が入らないときは、次の順で調べます。

| 確認する場所 | わかること |
|---|---|
| 画面の上のエラーメッセージ | HTTP の状態コード（401 ならユーザー・パスワード、403 なら権限、404 なら URL） |
| ブラウザの開発者ツールの **Console** | JavaScript のエラー（フィールドコードの誤りなど。`Cannot read properties of undefined` なら、フィールドコードがない） |
| ServiceNow の連携専用ユーザー | **Web service access only**、ロール `itil`、パスワード |

---

## 【10:30-12:00】 セクション2: ServiceNow → kintone の連携（IF-03）

### 2.1 IF-03 の設計書（10:30-10:40）

#### ① 概要

| 項目 | 内容 |
|---|---|
| IF番号・名前 | IF-03 作業状態更新 |
| 目的 | 不具合が解決したことを作業担当に自動で伝え、作業の開始・再開を早める（P3、R7） |
| 送る側 → 受け取る側 | ServiceNow（インシデント）→ kintone（作業アプリ） |
| きっかけ | インシデントの状態が「解決済み（Resolved）」に変わったとき。ただし Correlation display が `kintone作業` のものだけ |
| 方式 | 非同期。Business Rule（When：async）から REST メッセージを送る |
| API | ① `GET /k/v1/record.json`（今のステータスを調べる）② `PUT /k/v1/record.json`（フィールドを更新する）③ `PUT /k/v1/record/status.json`（ステータスが「未着手」のときだけ、アクション「作業を開始する」を実行する）。更新する相手は `correlation_id`（＝作業のレコードID）で決める |
| 認証 | kintone の作業アプリの API トークン（権限：レコード閲覧・レコード編集）。REST メッセージのレコードの HTTP ヘッダーに保存する |
| 設定値 | 作業アプリのアプリIDは、システムプロパティ `kintone.work_app_id` に保存する |

> **なぜ3回に分けて呼ぶのか**：作業の状態はプロセス管理のステータス（`ステータス`）なので、#19・#20 で学んだとおり、ふつうのレコードの更新（②）では変えられず、アクションを実行する API（③）を使います。また、アクションは**今のステータスで実行できるものしか実行できません**（「作業中」の作業に「作業を開始する」は実行できない）。そこで、まず①で今のステータスを調べ、「未着手」のときだけ③を実行します。

#### ② 処理の流れ

```mermaid
sequenceDiagram
  participant U as 情報システム部
  participant S as ServiceNow（インシデント）
  participant B as Business Rule（async）
  participant K as kintone 作業アプリ
  U->>S: 状態を「解決済み」にして保存
  S-->>U: 保存完了
  S->>B: 条件に合えば、裏で実行
  B->>K: ① GET /k/v1/record.json（id＝correlation_id）
  K-->>B: レコード（ステータスを含む）
  B->>K: ② PUT /k/v1/record.json（インシデント状態・解決日時）
  K-->>B: 200
  opt ステータスが「未着手」のとき
    B->>K: ③ PUT /k/v1/record/status.json（作業を開始する）
    K-->>B: 200
  end
  B->>S: 作業メモに結果を記録（失敗ならシステムログにも）
```

#### ③ 項目の対応表

| No | ServiceNow（incident） | kintone（作業） | フィールドコード | 変換 |
|---|---|---|---|---|
| 1 | Correlation ID（`correlation_id`） | レコードID | `id`（更新のキー） | そのまま |
| 2 | （固定値） | インシデント状態 | `incident_state` | `解決済み` |
| 3 | Resolved（`resolved_at`） | 解決日時 | `incident_resolved_at` | ServiceNow の内部の値（UTC の `YYYY-MM-DD hh:mm:ss`）を `YYYY-MM-DDThh:mm:ssZ` に変える。空なら今の日時 |
| 4 | （アクション） | 状態 | `ステータス` | 「未着手」なら アクション `作業を開始する` を実行して「作業中」にする。「作業中」「完了」なら変えない |

②で送る JSON の例：

```json
{
  "app": "6",
  "id": "12",
  "record": {
    "incident_state": { "value": "解決済み" },
    "incident_resolved_at": { "value": "2026-12-10T05:30:00Z" }
  }
}
```

③で送る JSON の例（作業アプリは「作業者なし」の設定なので、作業者の指定はいりません）：

```json
{
  "app": "6",
  "id": "12",
  "action": "作業を開始する"
}
```

#### ④ エラー時の動き

| No | 起きること | 動き | 誰が・どう対応するか |
|---|---|---|---|
| E1 | API トークンが違う・削除された・権限が足りない | 作業メモとシステムログにエラーを記録。kintone は変わらない | 情報システム部が REST メッセージのトークンを直し、再実行する |
| E2 | kintone の作業レコードが削除されている | 同上（①で kintone がレコードがないというエラーを返す） | 作業担当に確認し、必要なら手で対応する |
| E3 | kintone がメンテナンス中・つながらない | 同上 | 時間をおいて再実行する |
| E4 | アプリIDのシステムプロパティ、または Correlation ID が空 | 作業メモに「更新しなかった」と記録 | 設定を確認する |
| E5 | ②は成功したが③が失敗した（アクション名が違う など） | 作業メモに「フィールドは更新したが、ステータスは変えられなかった」と記録 | アクション名を確認する。作業担当が手で「作業を開始する」を実行してもよい |

#### ⑤ 再実行の方法

- インシデントの状態をいったん「対応中（In Progress）」に戻し、もう一度「解決済み」にして保存する
- ②は同じ値を書くだけ、③は「未着手」のときだけ実行するので、何回行っても結果は同じ（冪等）

> **ServiceNow で解決済みにするときの必須項目**：インシデントを解決済みにするには、通常 **Resolution code**（解決コード）と **Resolution notes**（解決メモ）の入力が必要です（#12）。テストの手順に入れておきましょう。

### 2.2 kintone の作業アプリの API トークンを発行する（10:40-10:45）

!!! handson "ハンズオン：作業アプリの API トークンを発行する"
    1. 作業アプリの設定画面で **設定** タブ → **API トークン** を開く
    2. **生成する** をクリックし、アクセス権は **レコード閲覧** と **レコード編集** にチェックを入れる（①でステータスを読むため閲覧も必要。追加・削除は付けない）
    3. **保存** → **アプリを更新** をクリックする
    4. 作業アプリのアプリID（ブラウザのアドレスの `/k/` の後ろの数字）を控える

### 2.3 REST メッセージを作る（10:45-11:10）

ServiceNow の **REST メッセージ**は、「外部の API の呼び出し方（URL、メソッド、ヘッダー、認証）」を保存しておくレコードです。
スクリプトからは名前で呼び出すだけにして、**URL やトークンをスクリプトに書かない**ようにします。
1つの REST メッセージの中に、①〜③に対応する3つの **HTTP メソッド**を作ります。

| HTTP メソッドの名前 | HTTP method | Endpoint | HTTP ヘッダー |
|---|---|---|---|
| `get_work` | GET | `https://（サブドメイン）.cybozu.com/k/v1/record.json` | `X-Cybozu-API-Token` |
| `update_work` | PUT | `https://（サブドメイン）.cybozu.com/k/v1/record.json` | `X-Cybozu-API-Token`、`Content-Type: application/json` |
| `run_action` | PUT | `https://（サブドメイン）.cybozu.com/k/v1/record/status.json` | `X-Cybozu-API-Token`、`Content-Type: application/json` |

!!! handson "ハンズオン：REST メッセージ kintone_work を作る"
    1. フィルターナビゲーターで `REST Message` と入力し、**System Web Services** → **Outbound** → **REST Message** を開く
    2. **New** をクリックし、次の値を入力する
        - Name：`kintone_work`
        - Description：`IF-03 kintone 作業アプリの更新`
        - Endpoint：`https://（自分のサブドメイン）.cybozu.com/k/v1/record.json`
        - **Authentication** タブの Authentication type：`No authentication`（kintone はヘッダーの API トークンで認証するため）
    3. 右クリック → **Save** をクリックする。下の **HTTP Methods** の一覧に、自動で作られた `Default GET` がある（使わないので削除してよい）
    4. **HTTP Methods** の一覧で **New** をクリックし、上の表の `get_work` を作る
        - Name：`get_work`、HTTP method：`GET`、Endpoint：表のとおり
        - **HTTP Request** タブの **HTTP Headers** に、Name `X-Cybozu-API-Token`、Value に 2.2 で発行した API トークンを追加する
        - 右クリック → **Save**
    5. 同じように `update_work` と `run_action` を作る。どちらも **HTTP Headers** に `X-Cybozu-API-Token`（2.2 のトークン）と `Content-Type`（`application/json`）の2行を追加する
    6. （送信のテスト）`get_work` を開き、**HTTP Query Parameters** に `app`（作業アプリのアプリID）と `id`（1.6 で作った作業のレコードID）を追加して **Test** をクリックする。応答の HTTP status が `200` で、本文に `"ステータス"` と `"incident_number"` があることを確認する
    7. テストが終わったら、6 で追加した **HTTP Query Parameters** を削除して **Save** する（スクリプトから毎回渡すため）

> **トークンを REST メッセージのレコードに置く理由**：REST メッセージは管理者だけが見られる設定のレコードで、利用者のブラウザには送られません。トークンを変えるときも、このレコードのヘッダーを直すだけで済みます（3つの HTTP メソッドに同じトークンを入れたので、変えるときは3か所。運用手順書に書いておきます）。実務では、さらに ServiceNow の認証情報の仕組み（Credential や接続の設定）を使って1か所にまとめることもあります。

### 2.4 システムプロパティにアプリIDを登録する（11:10-11:15）

!!! handson "ハンズオン：システムプロパティを作る"
    1. フィルターナビゲーターに `sys_properties.list` と入力して Enter キーを押す（システムプロパティの一覧が開く）
    2. **New** をクリックし、次の値を入力して **Submit** する
        - Name：`kintone.work_app_id`
        - Description：`IF-03 kintone 作業アプリのアプリID`
        - Type：`string`
        - Value：2.2 で控えた作業アプリのアプリID

### 2.5 Business Rule を書く（11:15-11:45）

#13 で学んだ Business Rule を使います。今回は **When を async（非同期）** にします。

| When | 動くタイミング | 今回使わない理由／使う理由 |
|---|---|---|
| before | 保存の前 | 外部の応答を待つと、保存が遅くなる |
| after | 保存の後（同じ処理の中） | 外部の応答を待つ間、インシデントを保存した人の画面が止まる |
| **async** | 保存の後、裏で | **保存した人を待たせない。外部の呼び出しに向いている** |

!!! handson "ハンズオン：Business Rule を作る"
    1. フィルターナビゲーターで `Business Rules` と入力し、**System Definition** → **Business Rules** を開く
    2. **New** をクリックし、次の値を入力する
        - Name：`kintone 作業状態更新（IF-03）`
        - Table：`Incident [incident]`
        - Active：チェックを入れる
        - Advanced：チェックを入れる
    3. **When to run** タブで、次のとおりに設定する
        - When：`async`
        - Update：チェックを入れる（Insert などは外す）
        - Filter Conditions：`State` `changes to` `Resolved`、**AND** `Correlation display` `is` `kintone作業`
    4. **Advanced** タブの **Script** を、次のスクリプトで置き換える
    5. **Submit** をクリックする

```javascript
(function executeRule(current, previous /* async の Business Rule では previous は使えない */) {

    var REST_MESSAGE = 'kintone_work';        // 2.3 で作った REST メッセージの名前
    var STATUS_NOT_STARTED = '未着手';          // このステータスのときだけアクションを実行する
    var ACTION_START = '作業を開始する';         // #18 で決めたアクション名（1文字でも違うと動かない）
    var INCIDENT_RESOLVED = '解決済み';         // kintone のインシデント状態に入れる値

    // インシデントに作業メモを残す
    function addWorkNote(text) {
        var inc = new GlideRecord('incident');
        if (inc.get(current.getUniqueValue())) {
            inc.work_notes = text;
            inc.update();
        }
    }

    // REST メッセージの HTTP メソッドを呼び出し、{ status: 状態コード, body: 本文 } を返す
    function callKintone(methodName, body, query) {
        var request = new sn_ws.RESTMessageV2(REST_MESSAGE, methodName);
        request.setHttpTimeout(20000); // 20秒
        if (query) {
            for (var key in query) {
                request.setQueryParameter(key, query[key]);
            }
        }
        if (body) {
            request.setRequestBody(JSON.stringify(body));
        }
        var response = request.execute();
        return {
            status: response.getStatusCode(),
            body: response.getBody(),
            error: response.getErrorMessage()
        };
    }

    // 失敗したときのメッセージを作り、システムログにも残す
    function failed(step, result) {
        var text = '[IF-03] ' + step + 'に失敗しました（HTTP ' + result.status + '）: '
            + result.body + ' ' + result.error;
        gs.error(text);
        return text;
    }

    var appId = gs.getProperty('kintone.work_app_id', '');
    var recordId = current.getValue('correlation_id');

    if (!appId || !recordId) {
        addWorkNote('[IF-03] kintone を更新しませんでした（アプリIDのシステムプロパティ、または Correlation ID が空です）');
        return;
    }

    // 解決日時（内部の値は UTC の "YYYY-MM-DD hh:mm:ss"）を kintone の形に変える
    var resolvedAt = current.getValue('resolved_at');
    if (!resolvedAt) {
        resolvedAt = new GlideDateTime().getValue();
    }
    var resolvedAtForKintone = resolvedAt.replace(' ', 'T') + 'Z';

    var message;
    try {
        // ① 今のステータスを調べる
        var got = callKintone('get_work', null, { app: appId, id: recordId });
        if (got.status != 200) {
            addWorkNote(failed('作業レコードの取得', got));
            return;
        }
        var currentStatus = JSON.parse(got.body).record['ステータス'].value;

        // ② フィールドを更新する
        var updated = callKintone('update_work', {
            app: appId,
            id: recordId,
            record: {
                incident_state: { value: INCIDENT_RESOLVED },
                incident_resolved_at: { value: resolvedAtForKintone }
            }
        }, null);
        if (updated.status != 200) {
            addWorkNote(failed('インシデント状態の更新', updated));
            return;
        }

        // ③ 「未着手」のときだけ、アクションを実行して「作業中」にする
        if (currentStatus == STATUS_NOT_STARTED) {
            var acted = callKintone('run_action', {
                app: appId,
                id: recordId,
                action: ACTION_START
            }, null);
            if (acted.status != 200) {
                message = failed('インシデント状態は更新しましたが、ステータスの変更', acted);
            } else {
                message = '[IF-03] kintone の作業（レコードID: ' + recordId + '）を更新し、「' + ACTION_START + '」を実行しました';
            }
        } else {
            message = '[IF-03] kintone の作業（レコードID: ' + recordId + '）を更新しました（ステータスは「'
                + currentStatus + '」のため変えていません）';
        }
    } catch (ex) {
        message = '[IF-03] kintone に接続できませんでした: ' + ex.message;
        gs.error(message);
    }

    addWorkNote(message);

})(current, previous);
```

| 箇所 | 説明 |
|---|---|
| `new sn_ws.RESTMessageV2('kintone_work', 'get_work')` | 2.3 で作った REST メッセージの HTTP メソッドを名前で呼び出す。URL・ヘッダー（トークン）はレコードから読み込まれる |
| `setQueryParameter('app', appId)` | URL の後ろに `?app=6&id=12` のような値を付ける（①の GET で使う） |
| `setRequestBody(JSON.stringify(body))` | 送る JSON を設定する。`JSON.stringify` は、オブジェクトを JSON の文字列にする |
| `JSON.parse(got.body).record['ステータス'].value` | kintone のレコードの JSON から、ステータスの値を取り出す。フィールドコードが日本語の `ステータス` なので、`record.ステータス` ではなく `record['ステータス']` の形で書く（#19 と同じ） |
| `response.getStatusCode()` ／ `getBody()` | 応答の状態コードと本文。つながらなかった場合は 0 などになることがある |
| `gs.getProperty('kintone.work_app_id', '')` | システムプロパティの値を読む。2つ目の引数は、ないときの値 |
| `gs.error(...)` | システムログにエラーとして記録する（**System Logs** → **Errors** で見られる） |
| `addWorkNote` | 結果を、インシデントの作業メモに残す。保存しても状態は変わらないので、この Business Rule がもう一度動くことはない |
| async では `previous` が使えない | async の Business Rule は保存が終わった後に動くため、変更前の値はない。「解決済みに変わったとき」の判定は、**Filter Conditions**（保存のときに判定される）に任せる |

ServiceNow の API のくわしい説明は、[ServiceNow Developer の API リファレンス](https://developer.servicenow.com/dev.do) で `RESTMessageV2` を検索して確認してください。kintone のステータスを変える API は、#20 の一覧（`/k/v1/record/status.json`）と、公式の [kintone REST API の一覧](https://cybozu.dev/ja/kintone/docs/rest-api/) で確認できます。

> **async の Business Rule の Filter Conditions に「changes to」を使えるか**は、ServiceNow のバージョンで扱いが変わることがあります。2.6 の動作確認で、**解決済みに変えたときだけ動き、解決済みのまま作業メモを追加しただけでは動かない**ことを必ず確かめてください。もし思ったとおりに動かない場合は、When を `after` にして、スクリプトの中で `current.state.changesTo(6)`（6 は解決済み）を確認する作りにします。

### 2.6 動作確認（11:45-12:00）

!!! handson "ハンズオン：インシデントを解決して kintone の作業を更新する"
    1. kintone で、1.6 で使った作業のステータスが **未着手** であることを確認する
    2. ServiceNow で、1.6 で登録したインシデントを開く
    3. State を **Resolved** にし、**Resolution Information** タブの **Resolution code** と **Resolution notes**（例：`部品を追加で手配した`）を入力して **Update** をクリックする
    4. 10秒ほど待ってからインシデントを開き直し、**Activity** に `[IF-03] kintone の作業（レコードID: …）を更新し、「作業を開始する」を実行しました` という作業メモがあることを確認する
    5. kintone の作業を開き、ステータスが **作業中**、インシデント状態が `解決済み`、解決日時が入っていることを確認する。解決日時が、日本時間で正しく表示されていることも確認する
    6. kintone の作業の **変更履歴**（レコードの右側のアイコン）で、連携用の API トークンによって更新されたことを確認する
    7. （ステータスを変えない場合の確認）別の作業で、ステータスを **作業中** にしてから不具合を「あり」にして保存し、インシデントを解決済みにする。作業メモが「ステータスは「作業中」のため変えていません」になり、kintone のステータスが作業中のままであることを確認する

作業メモが付かないときは、次の順で調べます。

| 確認する場所 | わかること |
|---|---|
| Business Rule の **When to run** の条件 | State と Correlation display の条件が正しいか |
| **System Logs** → **Errors** | `gs.error` の記録、スクリプトのエラー |
| **System Logs** → **Outbound HTTP Requests** | ServiceNow から外へ送った HTTP の記録（URL、状態コード、かかった時間）。記録されない場合は、公式ドキュメントでログの設定を確認する |
| REST メッセージの **Test** | REST メッセージだけで kintone を呼べるか（Business Rule と切り分ける） |
| kintone の作業アプリのプロセス管理の設定 | アクション名が `作業を開始する` と一字一句同じか |

---

## 【13:00-14:30】 セクション3: 結合テスト仕様書

### 3.1 結合テストとは（13:00-13:15）

#1 で学んだテストの種類を、総合演習に当てはめると次のようになります。

| テストの種類 | 総合演習での範囲 | 実施した回 |
|---|---|---|
| 単体テスト | 1つの連携を、相手を固定して確かめる（Apex のテストクラス、#21 の UT-01〜07、セクション1・2の動作確認） | #21・#22 午前 |
| **結合テスト** | **3つの連携をつないで、データが正しく受け渡されるか、エラーのときに設計どおりに動くか** | **#22 午後** |
| シナリオテスト | 業務の流れ（商談 → 受注 → 作業 → 不具合 → 解決 → 作業完了）を、業務の担当者の目で通す | 実務では結合テストの後に行う |

単体テストで1つずつ動いていても、つなぐと次のような問題が見つかります。

| つないで初めてわかる問題の例 | 原因 |
|---|---|
| 金額が空の商談を成立にすると、受注が登録されない | Salesforce では金額は空でもよいが、kintone の受注金額は必須 |
| 解決日時が9時間ずれる | 片方が UTC、片方が日本時間で扱っている |
| 解決済みにしても、kintone の作業が変わらない | IF-02 で `correlation_display` に入れた値と、IF-03 の条件の値が1文字違う |

### 3.2 テストの観点（13:15-13:35）

結合テスト仕様書は、次の3つの観点で作ります。

| 観点 | 確かめること | 例 |
|---|---|---|
| **正常系** | 業務で普通に使ったとき、データが正しく受け渡される | 成立 → 受注、不具合 → インシデント、解決 → 解決済み・作業中 |
| **エラー時** | 相手が止まっている、認証が違う、入力が足りないときに、設計書の「エラー時の動き」のとおりになる | パスワード違いで保存が止まる、トークン違いで作業メモにエラーが残る |
| **データの不整合** | 2つのシステムのデータが食い違う状況で、二重登録・更新漏れ・上書きが起きない、または起きたことに気づける | 片方だけ登録された、相手のレコードが削除された、同時に編集された |

> **データの不整合のテストが一番大事です。** 正常系とエラー時は、1つのシステムの中で完結することが多いのに対し、データの不整合は**2つのシステムの間でだけ起きる**ため、結合テストでしか見つけられません。そして本番で起きると、どちらが正しいのかを調べるのに時間がかかります。

### 3.3 結合テスト仕様書を書く（13:35-14:15）

次の表が、総合演習の結合テスト仕様書です。前提・手順・期待する結果を、**ほかの人が読んでも同じ操作ができるくらい具体的に**書きます。

**前提（すべてのテストに共通）**

- #21・#22 の設定がすべて終わっている（3つの連携が単体で動く）
- テストデータ：Salesforce に会社 `株式会社結合テスト文具（架空）` を作っておく
- 証跡のフォルダ `evidence/` を作っておく

#### 正常系

| No | 確認すること | 手順 | 期待する結果 |
|---|---|---|---|
| IT-01 | 3つの連携を通して、業務の流れが一巡する | ① Salesforce で商談 `IT-01 結合テスト` を作り成立にする ② kintone の受注を確認し、手で確定にする ③ 作業を作り、受注番号（`SF-` で始まる）を選ぶ。ステータスは未着手のまま ④ 作業の不具合を「あり」にし、内容を入れて保存する ⑤ ServiceNow でインシデントを解決済みにする | ① 商談が連携済み ② 受注が1件（未確定 → 確定） ④ インシデント番号が入り、インシデント状態が未解決。ステータスは未着手 ⑤ ステータスが作業中、インシデント状態が解決済み、解決日時あり |
| IT-02 | 項目が対応表どおりに受け渡される | IT-01 の各レコードを、IF-01〜03 の項目の対応表と1項目ずつ比べる | すべての項目が対応表どおり。金額は整数、日付・日時のずれがない |
| IT-03 | 不具合なしで保存しても、インシデントは登録されない | 作業の作業名を変えて保存する | インシデント番号は空のまま。ServiceNow のインシデントが増えない |
| IT-04 | 登録済みの作業をもう一度保存しても、二重に登録されない | IT-01 の作業の期限を変えて保存する | インシデント番号は変わらない。ServiceNow のインシデントが増えない |

#### エラー時

| No | 確認すること | 手順 | 期待する結果 |
|---|---|---|---|
| IT-05 | 不具合の内容が空だと保存できない | 不具合を「あり」にし、内容を空のまま保存する | 不具合の内容の項目にエラー。保存されない。ServiceNow は変わらない |
| IT-06 | ServiceNow のパスワードが違うと保存が止まる | `sn_config.js` のパスワードを1文字変えて適用し、不具合を「あり」にして保存する。確認後、元に戻して保存し直す | 画面の上に HTTP 401 を含むエラー。保存されない。元に戻した後の保存は成功する |
| IT-07 | ServiceNow につながらないと保存が止まる | `sn_config.js` の `instanceUrl` を存在しないインスタンス名に変えて保存する。確認後、元に戻す | 画面の上にエラー。保存されない |
| IT-08 | kintone のトークンが違うと、作業メモにエラーが残る。直して再実行すると更新される | REST メッセージ `kintone_work` の3つの HTTP メソッドのトークンを1文字変え、ステータスが未着手の作業のインシデントを解決済みにする。確認後、トークンを戻し、状態を In Progress → Resolved にする | 作業メモに HTTP 4xx の失敗の記録。kintone は変わらない。再実行で解決済み・作業中に更新される |
| IT-09 | Salesforce → kintone の失敗を再送できる | #21 の UT-04・UT-05 と同じ操作を、結合した状態で行う | 連携状態がエラー → 再送 → 連携済み。受注は1件だけ |

#### データの不整合

| No | 確認すること | 手順 | 期待する結果 |
|---|---|---|---|
| IT-10 | インシデントだけ登録され kintone に番号が保存されなかった場合、保存し直しても二重登録されない | ① ServiceNow でインシデントを手で作り、Correlation ID に作業のレコードID、Correlation display に `kintone作業` を入れる ② その作業の不具合を「あり」にして保存する | 作業には①のインシデント番号が入る。ServiceNow のインシデントは増えない |
| IT-11 | kintone の作業が削除された後に解決しても、エラーが記録される | 不具合が「あり」の作業でインシデントを登録した後、kintone の作業を削除する。インシデントを解決済みにする | 作業メモに kintone のエラー（レコードがない）が記録される。システムログにも残る |
| IT-12 | kintone から来ていないインシデントを解決しても、kintone を更新しない | ServiceNow で Correlation display が空のインシデントを作り、解決済みにする | Business Rule が動かない（作業メモに IF-03 の記録がない） |
| IT-13 | 一覧画面から不具合を「あり」にできない | 作業の一覧で行の編集（鉛筆のアイコン）を開く | 不具合・インシデントの項目が入力できない |
| IT-14 | 作業を開いている間に IF-03 で更新された場合、古い内容で上書きしない | ① 作業の編集画面を開いたままにする ② 別のタブで ServiceNow のインシデントを解決済みにする ③ ①の画面で保存する | ③で kintone が「ほかのユーザーが更新した」旨のエラーを表示し、保存されない。開き直すと IF-03 の内容が見える |
| IT-15 | 同じ商談を2回成立にしても、受注は1件 | 成立の商談をいったん別のフェーズに戻し、もう一度成立にする | 2回目の連携は「登録済みのため送信しませんでした」（kintone レコードIDがあるため送らない）。受注は1件だけ |
| IT-16 | 作業が「完了」のときに解決しても、ステータスを変えない | ステータスを完了にした作業のインシデントを解決済みにする | インシデント状態は解決済みになるが、ステータスは完了のまま。作業メモに「ステータスは「完了」のため変えていません」 |

> IT-14 は、kintone の編集画面が「開いたときのリビジョン番号」を覚えていて、保存のときに食い違いを検出する仕組みを確かめています。もし上書きされてしまう場合は、それが**不具合として見つかった**ということです。結果をそのまま記録し、対応を考えます（4.3）。

### 3.4 証跡の取り方を決める（14:15-14:30）

**証跡**は、テストを実施したこと、結果が期待どおりだったことを、後から第三者が確かめるための記録です。テストを始める前にルールを決めておきます。

| ルール | 内容 |
|---|---|
| ファイル名 | `（テスト番号）_（手順の番号）_（システム）_（何の画面）.png`。例：`IT-01_4_kt_work_after_save.png` |
| 写す範囲 | 確かめる項目の値と、**画面の時刻（またはレコードの更新日時）**が入るようにする |
| 写すタイミング | 操作の前と後の両方。エラーのテストは、エラーメッセージが出ている画面 |
| ログ | Apex ジョブ、作業メモ、システムログなど、画面以外の記録も写す |
| 写してはいけないもの | パスワード、API トークン（写ってしまったら、黒く塗りつぶすか撮り直す） |
| 結果の記入 | 「OK」「NG」だけでなく、NG のときは**実際に起きたこと**を書く |

---

## 【14:30-16:00】 セクション4: 結合テストの実施、不具合の修正、証跡の整理

### 4.1 テストデータの準備と実施の順番（14:30-14:40）

テストは、**前のテストの結果を次のテストで使う**ように順番を決めると、効率よく進められます。

```mermaid
flowchart LR
  A["IT-01〜02<br>一巡と項目の確認"] --> B["IT-03〜04<br>保存し直し"]
  B --> C["IT-05〜07<br>kintone 側のエラー"]
  C --> D["IT-08<br>ServiceNow 側のエラー"]
  D --> E["IT-10〜14・IT-16<br>データの不整合"]
  E --> F["IT-09・IT-15<br>Salesforce 側"]
```

> **エラーのテストのために変えた設定は、必ず元に戻します。** パスワードやトークンをわざと変えたテストの後は、戻したことを確かめるため、正常系のテスト（IT-03 など）をもう一度軽く通しておくと安心です。

### 4.2 結合テストを実施する（14:40-15:30）

!!! handson "ハンズオン：結合テストを実施する"
    1. 3.3 の仕様書を、結果を書き込める表（「結果」「実施日時」「証跡」「備考」の列を追加）にコピーする
    2. 4.1 の順番で、IT-01 から実施する。手順ごとに 3.4 のルールで証跡を残す
    3. 期待する結果と違ったら、**その場で直さずに**、まず「NG」として実際に起きたことと証跡を記録する
    4. NG のものは、4.3 の不具合管理表に1件ずつ書く
    5. 時間内に終わらなかったテストは「未実施」とし、課題の時間に続ける

実施中によく見る確認箇所を、システムごとにまとめます。#23 の運用手順書の元になるので、気づいたことは書き足しておきましょう。

| システム | 確認箇所 | 見るもの |
|---|---|---|
| Salesforce | 商談の「kintone 連携状態」「kintone 連携メッセージ」 | IF-01 の結果 |
| Salesforce | **設定** → **Apex ジョブ** | Queueable の実行の状況とエラー |
| kintone | 画面の上のエラー、ブラウザの開発者ツールの Console | IF-02 の結果と JavaScript のエラー |
| kintone | レコードの変更履歴 | IF-01・IF-03 で、いつ・どのトークンで変わったか |
| ServiceNow | インシデントの作業メモ（Activity） | IF-03 の結果 |
| ServiceNow | **System Logs** → **Errors**、**Outbound HTTP Requests** | IF-03 のエラーと、送った HTTP の記録 |

### 4.3 不具合を記録して直す（15:30-15:45）

結合テストで見つかった問題は、**不具合管理表**に記録してから直します。

| 項目 | 書くこと |
|---|---|
| 不具合番号 | BUG-01 など |
| 見つけたテスト | IT-xx |
| 現象 | 実際に起きたこと（証跡のファイル名） |
| 原因 | 調べてわかった原因 |
| 対応 | 直したこと（コード・設定・設計書のどれを直したか） |
| 再テスト | 直した後にもう一度実施したテストと結果 |

記録の例：

| 項目 | 内容 |
|---|---|
| 不具合番号 | BUG-01 |
| 見つけたテスト | IT-01 |
| 現象 | 解決済みにしても kintone の作業が変わらない。作業メモにも記録がない（`IT-01_5_sn_activity.png`） |
| 原因 | IF-02 の JavaScript では `correlation_display` に `kintone作業` を入れていたが、Business Rule の条件に `kintone 作業`（空白あり）と入力していた |
| 対応 | Business Rule の条件を `kintone作業` に直した。設計書 IF-03 の①の表記も統一した |
| 再テスト | IT-01 の⑤、IT-12 を再実施し OK |

もう1つ、**仕様の考え漏れ**が見つかることもあります。

| 項目 | 内容 |
|---|---|
| 不具合番号 | BUG-02 |
| 見つけたテスト | IT-04 の後の追加の確認 |
| 現象 | 不具合が解決した作業で、別の不具合がまた見つかった。不具合が「あり」のまま保存しても、インシデント番号が入っているため新しいインシデントが登録されない |
| 原因 | 設計で「1つの作業に不具合は1回」と想定していた（考え漏れ） |
| 対応 | 今回は仕様とし、**運用で対応する**（新しい不具合は、作業レコードを複製して登録する）。改善案（インシデント番号をサブテーブルで複数持つ）を、#23 の発表の「困ったこと・今後の改善」に書く |
| 再テスト | なし（運用手順書に追記） |

> **すべての不具合をその場で直す必要はありません。** 「直す」「仕様として運用で対応する」「次の改善に回す」を判断し、その理由を残すことが大切です。実務でも、リリースの日程と影響の大きさを見て判断します。

### 4.4 証跡を整理する（15:45-16:00）

!!! handson "ハンズオン：証跡を整理する"
    1. `evidence/` フォルダの中を、テスト番号ごとのフォルダ（`IT-01/` など）に分ける
    2. ファイル名が 3.4 のルールどおりかを確認し、違うものは直す
    3. パスワード・API トークンが写っている画像がないかを、すべて目で確かめる
    4. 結合テスト仕様書の「証跡」の列に、ファイル名を書き込む
    5. 仕様書の各行について、「証跡を見れば、期待どおりだったと第三者にわかるか」を確かめる

---

## 【16:00-18:00】 課題

### 課題1: 結合テストの残りを実施する（60分）

セクション4で終わらなかったテストを実施し、結合テスト仕様書の「結果」「証跡」をすべて埋めてください。NG のものは不具合管理表に記録し、直せるものは直して再テストしてください。

<details markdown>
<summary>確認ポイント</summary>

- [ ] IT-01〜IT-16 のすべてに、結果（OK／NG／未実施）が書かれているか
- [ ] NG のものに、実際に起きたことと証跡があるか
- [ ] 直したものについて、**再テスト**の結果があるか
- [ ] エラーのテストで変えた設定（パスワード、トークン、URL）を、すべて元に戻したか
- [ ] 直したときに、設計書も直したか（コードと設計書が食い違っていないか）

</details>

### 課題2: テスト結果報告書を書く（40分）

結合テストの結果を、次の形式の**テスト結果報告書**にまとめてください。

| 章 | 書くこと |
|---|---|
| 1. 概要 | テストの目的、対象（IF-01〜03）、実施日、実施した人、使った環境 |
| 2. 結果の集計 | 観点ごと（正常系・エラー時・データの不整合）の件数：全体、OK、NG、未実施 |
| 3. 不具合の一覧 | 不具合管理表の要約（番号、現象、対応、状況） |
| 4. 残っている課題 | 直していない不具合と、その理由・運用での対応 |
| 5. 判定 | 次の工程（シナリオテスト・本番）に進めるかの判断と理由 |

<details markdown>
<summary>解答例</summary>

**1. 概要**

| 項目 | 内容 |
|---|---|
| 目的 | Salesforce・kintone・ServiceNow の3つの連携（IF-01〜03）をつないだ状態で、データの受け渡し、エラー時の動き、データの不整合への対応が設計どおりかを確かめる |
| 対象 | IF-01 受注登録、IF-02 インシデント登録、IF-03 作業状態更新 |
| 実施日 | 2026-12-10 |
| 環境 | Salesforce Developer Edition、kintone 開発者ライセンス、ServiceNow PDI（いずれも研修用） |

**2. 結果の集計**

| 観点 | 全体 | OK | NG | 未実施 |
|---|---|---|---|---|
| 正常系 | 4 | 4 | 0 | 0 |
| エラー時 | 5 | 5 | 0 | 0 |
| データの不整合 | 7 | 7 | 0 | 0 |
| 合計 | 16 | 16 | 0 | 0 |

※ 初回の実施では IT-01 が NG（BUG-01）。修正後の再テストで OK。

**3. 不具合の一覧**

| 番号 | 現象 | 対応 | 状況 |
|---|---|---|---|
| BUG-01 | 解決しても kintone が更新されない | Business Rule の条件の表記を修正 | 完了 |
| BUG-02 | 同じ作業で2回目の不具合を登録できない | 仕様とし、運用で対応 | 運用手順書に記載 |

**4. 残っている課題**

- BUG-02：作業を複製して登録する運用で対応する。利用が増えたら、インシデントを複数持てる作りに改修する
- kintone.proxy の認証情報がブラウザから見える：研修では専用ユーザーで対策。実務ではプラグインのプロキシ設定に切り替える

**5. 判定**

すべてのテストが OK となり、残っている課題には運用での対応が決まっているため、次の工程に進めると判断する。

確認ポイント：

- [ ] 集計の数字と、仕様書の結果が一致しているか
- [ ] NG だったものが、修正・再テストを経てどうなったかがわかるか
- [ ] 判定に、理由（残っている課題への対応）が書かれているか

</details>

### 課題3: 振り返り（20分）

次の3つを書いてください。

1. 結合テストで初めて見つかった問題と、単体テストで見つけられなかった理由
2. 3つの連携で、認証情報の置き場所がそれぞれどこか。その安全性の違い
3. #23 の発表で話したい「工夫した点」と「困ったこと」を1つずつ

---

## 実務でどう使われるか

| よくある作業 | この回の内容との関係 |
|---|---|
| アドオン開発 | kintone の JavaScript から外部の API を呼ぶ処理、ServiceNow の Business Rule から REST メッセージを送る処理は、各製品の連携でよく作る形 |
| 設計レビュー | 認証情報の置き場所（ブラウザに届くか、サーバーの中か）と、専用ユーザー・最小権限は、セキュリティの確認で必ず聞かれる |
| 結合テスト | 正常系・エラー時・データの不整合の観点で仕様書を作り、証跡を残す。結果報告書で次の工程に進めるかを判断する |
| 不具合対応 | 不具合管理表で現象・原因・対応・再テストを記録する。「直す」「運用で対応」「次の改善」を判断する |
| 運用保守 | 「インシデントが登録されない」「作業が更新されない」という問い合わせで、どのシステムのどのログを見るかを決めておく |

## スキルシートに書ける表現の例

> 研修で学んだ内容と、実務で経験した内容は区別して書きます。研修で学んだものは「（研修）」と書き添えるなど、読み手が区別できるようにしてください。

- kintone の JavaScript カスタマイズ（kintone.proxy）による ServiceNow Table API へのインシデント登録の実装。二重登録を防ぐための事前検索を含む（研修）
- ServiceNow の Business Rule（async）と REST メッセージ（RESTMessageV2）による kintone REST API へのレコード更新の実装（研修）
- 3システム連携の結合テスト仕様書（正常系・エラー時・データの不整合 16項目）の作成、テストの実施、証跡の整理、テスト結果報告書の作成（研修での演習）
- 連携専用ユーザー・最小権限の API トークンなど、認証情報の管理を考慮した連携の設計（研修での演習）

---

## 今回のまとめ

### 学習した内容

#### 実装編
- ServiceNow：連携専用ユーザー（Web service access only、ロール）、REST API Explorer、Table API
- kintone：JavaScript を2つのファイルに分ける、保存のイベントで Promise を返す、kintone.proxy、`event.error`
- ServiceNow：REST メッセージ、システムプロパティ、async の Business Rule、RESTMessageV2、作業メモとシステムログ

#### テスト編
- 単体テスト・結合テスト・シナリオテストの違い
- 結合テストの観点（正常系、エラー時、データの不整合）
- 証跡のルール、不具合管理表、テスト結果報告書

### 重要なポイント

1. **認証情報がどこにあるかを説明できるようにする** — サーバーの中（外部ログイン情報、REST メッセージ）か、ブラウザに届くか（プラグインを使わない kintone.proxy）
2. **連携には専用のユーザー・トークンを使い、権限を最小にする**
3. **同期の連携は、失敗したら保存を止める。非同期の連携は、結果を記録して気づけるようにする**
4. **データの不整合のテストは、結合テストでしかできない** — 片方だけ登録、相手の削除、同時の編集を確かめる
5. **期待と違ったら、まず記録する** — その場で直すと、何が起きたのかが残らない

### 初心者がつまずきやすいポイント

| つまずきポイント | 結論 |
|---|---|
| kintone で「接続設定が読み込まれていません」になる | JavaScript ファイルの順番を `sn_config.js` → `work_incident.js` にする |
| kintone.proxy で 401 が返る | 連携専用ユーザーのパスワード、**Web service access only**、`btoa` に日本語が入っていないかを確認する |
| ServiceNow の Business Rule が動かない | When が async か、Filter Conditions の値（`kintone作業`）が JavaScript と一字一句同じかを確認する |
| async の Business Rule で `previous` がエラーになる | async では `previous` は使えない。変化の判定は Filter Conditions に任せる |
| 解決日時が9時間ずれる | ServiceNow の内部の値は UTC。kintone には末尾に `Z` を付けた UTC の形で送る |
| テストが「OK」ばかりになる | 期待する結果を先に書き、わざとエラーを起こすテストと、データの不整合のテストを入れる |

### 次回の予告

次回（#23）は総合演習の最後の回です。

- 運用手順書（障害時の確認箇所、連携が失敗したときの再実行、環境の期限・ライセンスの管理）
- 発表資料の作成と成果発表（構成、工夫した点、困ったこと）
- スキルシートの書き方（工程、使った環境、担当した範囲。研修と実務を区別して書く）

今回の結合テストで記録した確認箇所と不具合管理表を、運用手順書と発表に使います。
