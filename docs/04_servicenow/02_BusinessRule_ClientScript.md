# ServiceNow②：Business Rule・Client Script

> **#13** ／ 講義6時間 + 課題2時間
> 前提知識: [ServiceNow①：ITSM の基礎](01_ITSM_Basics.md)（#12）

!!! env "使用する環境（確認日：2026-12-09）"
    - 環境: ServiceNow Personal Developer Instance（PDI）。#12 で使ったものをそのまま使います
    - 公式の登録ページ: [ServiceNow Developer](https://developer.servicenow.com/)
    - 回収の条件など、詳しい注意は [#12 の冒頭](01_ITSM_Basics.md)を参照してください。**インスタンスに直接ログインしないと回収される**ので、こまめにログインします

## 今回のスケジュール（8時間）

| 時間 | 内容 | 対応セクション |
|---|---|---|
| **9:00-10:30** | スクリプトの種類と実行のタイミング、GlideRecord の基本、バックグラウンドスクリプトでの試し方 | セクション1 |
| **10:30-12:00** | Business Rule：貸出中にしたら機器を貸出中にする、二重の貸出を防ぐ | セクション2 |
| **12:00-13:00** | 昼休憩 | — |
| **13:00-14:30** | Client Script・UI Policy：返却予定日の入力チェック、状態による項目の表示切り替え | セクション3 |
| **14:30-16:00** | Script Include と GlideAjax：画面で機器を選んだときに貸出状況をサーバーから取得する | セクション4 |
| **16:00-18:00** | 課題 | — |

## この回のゴール

- サーバー側の処理（Business Rule）とブラウザ側の処理（Client Script、UI Policy）の違いと、使い分けを説明できる
- Business Rule の実行のタイミング（before／after／async／display）を説明し、目的に合わせて選べる
- GlideRecord でレコードを検索・登録・更新できる
- g_form で画面の入力チェックや表示の切り替えができる
- Script Include と GlideAjax で、画面からサーバーの処理を呼び出せる

---

## はじめに：この回で作るもの

#12 で作った「機器貸出管理」は、データを入れる箱（テーブル）ができただけで、**ルールが何もありません**。今のままでは、次のようなことが起きます。

- 貸出を「貸出中」にしても、機器の状態は「貸出可」のまま
- 同じプロジェクターに、2件の「貸出中」を登録できてしまう
- 返却予定日に、貸出日より前の日付を入れられてしまう

今回は、これらのルールを**スクリプト（プログラム）**で追加します。

| 作るもの | 種類 | 動く場所 |
|---|---|---|
| 貸出中にしたら、機器を「貸出中」にする | Business Rule（after） | サーバー |
| 二重の貸出と、日付の誤りを止める | Business Rule（before） | サーバー |
| 返却予定日の入力チェック、返却済みの貸出を読み取り専用にする | Client Script | ブラウザ |
| 状態が「返却済み」のときだけ返却日を表示・必須にする | UI Policy | ブラウザ |
| 機器を選んだら、その機器の貸出状況を表示する | Script Include ＋ GlideAjax | サーバー＋ブラウザ |

!!! warning "スコープ名の置き換え"
    この回のコードは、スコープ名を **`x_12345_eqloan`** として書いています。`12345` の部分を、**自分の PDI の会社コードに置き換えて**から保存してください（#12 で控えたスコープ名）。テーブルの内部名は `x_12345_eqloan_equipment`（機器）、`x_12345_eqloan_loan`（貸出）です。

---

## 【9:00-10:30】 セクション1: スクリプトの種類と GlideRecord

### 1.1 サーバーで動く処理と、ブラウザで動く処理（9:00-9:20）

ServiceNow のスクリプトは、**どこで動くか**で大きく2つに分かれます。

```mermaid
sequenceDiagram
  participant B as ブラウザ（利用者の画面）
  participant S as サーバー（ServiceNow のインスタンス）
  participant D as データベース
  Note over B: Client Script・UI Policy<br>入力中・画面を開いたとき・保存ボタンを押したとき
  B->>S: 保存（フォームの送信）
  Note over S: Business Rule（before）<br>保存の直前に値を直す・保存を止める
  S->>D: レコードを保存
  Note over S: Business Rule（after）<br>保存の直後にほかのレコードを更新する
  S-->>B: 保存後の画面を返す
  Note over S: Business Rule（async）<br>画面を返したあとで、時間のかかる処理をする
```

| | ブラウザ側（クライアント） | サーバー側 |
|---|---|---|
| 主な種類 | Client Script、UI Policy | Business Rule、Script Include、フロー（#14） |
| 動くとき | 利用者がフォームを操作しているとき | レコードが保存・読み込みされるとき（画面・連携・スクリプト・インポートのどれからでも） |
| 得意なこと | すぐに反応する（入力した瞬間にメッセージを出す、項目を隠す） | データの整合性を守る、ほかのテーブルを更新する、外部に送信する |
| 弱いところ | フォームを通らない登録（連携・インポート・スクリプト）では動かない | 画面の見た目は変えられない |
| 使う道具 | `g_form`（フォームの操作）、`g_user`（ログイン中のユーザー） | `current`（保存しようとしているレコード）、`GlideRecord`（データの読み書き）、`gs`（GlideSystem、便利な機能） |

> **一番大事な使い分け：守らなければならないルールは、必ずサーバー側に書く。** ブラウザ側のチェックは「利用者が早く間違いに気づくため」の親切な機能です。連携やインポートで登録されるデータはフォームを通らないので、ブラウザ側のチェックだけでは守れません。今回も、日付のチェックをブラウザとサーバーの両方に書きます。

### 1.2 スクリプトを読むための最低限の JavaScript（9:20-9:40）

ServiceNow のスクリプトは、**JavaScript** という言語で書きます。この回で使う範囲の書き方をまとめます。

```javascript
// 「//」から行の終わりまでは、説明のためのメモ（コメント）。実行されない

// 変数：値に名前を付けて入れておく箱。var で作る
var name = 'ノートパソコンA';   // 文字列は ' ' で囲む
var days = 7;                    // 数値

// 条件分岐：if（もし〜なら）
if (days > 30) {
    // days が 30 より大きいときだけ、ここが実行される
} else {
    // そうでないときは、ここが実行される
}

// 比較の書き方
//   ==  等しい     !=  等しくない
//   >   より大きい  <   より小さい
//   &&  かつ        ||  または     !  〜でない

// 繰り返し：while（〜の間、繰り返す）
var count = 0;
while (count < 3) {
    count = count + 1;   // count を 1 増やす
}

// 関数：処理にまとめて名前を付けたもの。function で作る
function addDays(base, n) {
    return base + n;     // return で結果を返す
}
var result = addDays(10, 5);   // result は 15

// オブジェクト：名前の付いた値のまとまり
var info = { name: 'モニターA', status: 'available' };
var s = info.status;    // 'available'
```

ServiceNow のスクリプトでは、ServiceNow が用意した**部品（API）**を呼び出して使います。部品の機能は「`部品.機能名(値)`」の形で呼び出します。たとえば `gs.info('こんにちは')` は、「`gs` という部品の `info` という機能を、`'こんにちは'` という値で呼ぶ」という意味です。

### 1.3 Business Rule の実行のタイミング（9:40-10:00）

**Business Rule（ビジネスルール）** は、**レコードが保存・削除・読み込みされるときに、サーバーで自動的に動くスクリプト**です。
いつ動くかを **When（タイミング）** で選びます。

| When | 動くとき | 主な用途 | この回の例 |
|---|---|---|---|
| **before** | 保存の**直前**（まだデータベースに書いていない） | 保存する値を直す・補う。条件を満たさなければ**保存を止める** | 二重の貸出を止める、日付の誤りを止める |
| **after** | 保存の**直後** | **ほかのレコード**を更新する（自分のレコードは保存済み） | 機器の状態を「貸出中」にする |
| **async** | 保存のあと、**利用者に画面を返してから**、裏で動く | 時間のかかる処理。外部のシステムへの送信 | （#22 で kintone に送信する） |
| **display** | フォームを開くとき（データを読んだあと、画面を表示する前） | 画面のスクリプトに、サーバーで調べた値を渡す（`g_scratchpad`） | 借りる人が今いくつ借りているかを画面に表示する（参考） |

あわせて、**どの操作で動くか**（Insert：登録、Update：更新、Delete：削除、Query：検索）と、**条件（Filter Conditions）**を指定します。

```mermaid
flowchart LR
  A["フォームの保存・連携・<br>スクリプトでの更新"] --> B["before の<br>Business Rule"]
  B -- "setAbortAction（中止）" --> X["保存しない<br>エラーを表示"]
  B --> C["データベースに保存"] --> D["after の<br>Business Rule"] --> E["画面を返す"] --> F["async の<br>Business Rule"]
```

Business Rule のスクリプトの中では、次の2つの変数が最初から使えます。

| 変数 | 中身 |
|---|---|
| `current` | 今、保存しようとしている（または保存した）レコード |
| `previous` | 更新の前のレコード（更新のときだけ。async では使えない） |

よく使う書き方：

| 書き方 | 意味 |
|---|---|
| `current.getValue('status')` | 項目の**値**（内部の値）を文字列で取り出す。例：`'on_loan'` |
| `current.getDisplayValue('status')` | 項目の**表示**を取り出す。例：`'貸出中'` |
| `current.setValue('status', 'on_loan')` | 項目に値を入れる（before では、そのまま保存される） |
| `current.status.changes()` | この保存で、その項目の値が変わったか（true／false） |
| `current.operation()` | 今の操作。`'insert'`（登録）、`'update'`（更新）、`'delete'`（削除） |
| `current.setAbortAction(true)` | 保存を中止する（before で使う） |
| `current.getUniqueValue()` | このレコードの sys_id |

> **before のスクリプトで `current.update()` を書いてはいけません。** before で入れた値は、そのあと自動で保存されます。`current.update()` を書くと、保存の中でさらに保存が起き、同じ Business Rule が何度も動く原因になります。after で自分自身を書き換えたいときも同じ理由で避け、before で値を入れる設計にします。

### 1.4 GlideRecord：データを読み書きする（10:00-10:15）

**GlideRecord** は、サーバーのスクリプトから**テーブルのデータを検索・登録・更新・削除する**ための部品です。

#### 検索して1件ずつ処理する

```javascript
var loan = new GlideRecord('x_12345_eqloan_loan');   // 貸出テーブルを扱う準備
loan.addQuery('status', 'on_loan');                  // 条件：状態が貸出中
loan.orderBy('due_date');                            // 並び：返却予定日の古い順
loan.query();                                        // 検索を実行
while (loan.next()) {                                // 1件ずつ取り出す（なくなったら終わり）
    gs.info(loan.getValue('number') + ' ' + loan.getValue('due_date'));
}
```

#### よく使う機能

| 書き方 | 意味 |
|---|---|
| `addQuery('項目', '値')` | 条件：項目が値と等しい |
| `addQuery('項目', '演算子', '値')` | 条件：演算子は `=`、`!=`、`>`、`<`、`>=`、`<=`、`IN`（いずれか）、`CONTAINS`（含む） など |
| `addEncodedQuery('status=on_loan^due_date<javascript:gs.beginningOfToday()')` | リストのフィルターと同じ形の条件をまとめて書く（リストのパンくずを右クリックして「Copy query」で取り出せる） |
| `orderBy('項目')` ／ `orderByDesc('項目')` | 並べ替え（昇順／降順） |
| `setLimit(件数)` | 取り出す最大の件数 |
| `query()` | 検索を実行する |
| `next()` | 次の1件に進む。あれば true |
| `get(sys_id)` | sys_id で1件を読む。見つかれば true |
| `getRowCount()` | 見つかった件数 |
| `insert()` | 新しいレコードとして登録する。登録したレコードの sys_id を返す |
| `update()` | 変更を保存する |
| `deleteRecord()` | 削除する |

#### 登録と更新

```javascript
// 登録
var eq = new GlideRecord('x_12345_eqloan_equipment');
eq.initialize();                         // 新しいレコードの準備（初期値が入る）
eq.setValue('name', 'プロジェクターB');
eq.setValue('asset_tag', 'PJ-0002');
eq.setValue('category', 'projector');
var newId = eq.insert();                 // 登録して sys_id を受け取る

// 更新
var eq2 = new GlideRecord('x_12345_eqloan_equipment');
if (eq2.get(newId)) {                    // さっき登録したものを読む
    eq2.setValue('location', '本社 3F 情報システム部');
    eq2.update();
}
```

#### gs（GlideSystem）

`gs` は、サーバーのスクリプトで使える便利な機能の集まりです。

| 書き方 | 意味 |
|---|---|
| `gs.info('文字')` ／ `gs.warn('文字')` ／ `gs.error('文字')` | ログ（記録）に書く。**All > System Logs > System Log > All** で見られる |
| `gs.addInfoMessage('文字')` ／ `gs.addErrorMessage('文字')` | 利用者の画面の上部にメッセージを出す |
| `gs.getUserID()` ／ `gs.getUserName()` | ログイン中のユーザーの sys_id ／ ユーザー名 |
| `gs.hasRole('ロール名')` | ログイン中のユーザーがそのロールを持っているか |
| `gs.getProperty('名前')` | システムプロパティ（設定値）を読む |

!!! warning "スコープ付きアプリで使えない書き方"
    スコープ付きアプリでは、安全のため、使える部品（API）が制限されています。インターネット上の古い例をそのまま使うと、エラーになることがあります。

    | 古い書き方（グローバル） | スコープ付きアプリでの書き方 |
    |---|---|
    | `gs.log('文字')`、`gs.print('文字')` | `gs.info('文字')`（`gs.warn`、`gs.error`、`gs.debug` も使える） |
    | `gs.now()`、`gs.nowDateTime()` | `new GlideDateTime()`（現在の日時）、`new GlideDate()`（今日） |
    | `Packages.` で始まる Java の呼び出し | 使えない |
    | 他のアプリやグローバルのテーブルの更新 | 相手のテーブルの設定（Application Access）で許可されている範囲だけ |

    スコープ付きアプリで使える部品は、公式の API リファレンス（[ServiceNow API reference](https://developer.servicenow.com/dev.do#!/reference)）で「Scoped」を選んで確認できます。

### 1.5 ハンズオン：バックグラウンドスクリプトで試す（10:15-10:30）

**バックグラウンドスクリプト（Scripts - Background）** は、スクリプトをその場で実行して結果を見られる画面です。GlideRecord の動きを確かめたり、データを調べたりするのに使います。

!!! handson "ハンズオン：GlideRecord を試す"
    1. **All > System Definition > Scripts - Background** を開く（ロールの昇格〈Elevate role〉を求められた場合は、画面の案内に従って昇格する）
    2. 実行するスコープを選ぶ欄（**in scope** など）で、**機器貸出管理**（`x_12345_eqloan`）を選ぶ
    3. 入力欄に次のスクリプトを貼り付け、`12345` を自分の会社コードに直す
    4. **Run script**（実行）をクリックし、結果の画面に、機器の件数と一覧が表示されることを確認する

```javascript
// 機器の一覧を、状態ごとに表示する
var eq = new GlideRecord('x_12345_eqloan_equipment');
eq.orderBy('asset_tag');
eq.query();
gs.info('機器の件数: ' + eq.getRowCount());
while (eq.next()) {
    gs.info(eq.getValue('asset_tag') + ' ' + eq.getValue('name') +
            ' 状態=' + eq.getValue('status') + '（' + eq.getDisplayValue('status') + '）');
}

// 貸出の一覧を、機器名と借りる人の名前付きで表示する（参照の表示はドットウォークでも取れる）
var loan = new GlideRecord('x_12345_eqloan_loan');
loan.orderBy('number');
loan.query();
gs.info('貸出の件数: ' + loan.getRowCount());
while (loan.next()) {
    gs.info(loan.getValue('number') + ' ' +
            loan.getDisplayValue('equipment') + ' ' +
            loan.borrower.name + ' ' +
            loan.getValue('status'));
}
```

> **バックグラウンドスクリプトは本番のデータを直接変えられる強力な道具です。** `update()` や `deleteRecord()` を含むスクリプトは、まず件数を表示するだけのスクリプトで対象を確かめてから実行します。実務の本番環境では、使える人と手順が決められていることがほとんどです。

---

## 【10:30-12:00】 セクション2: Business Rule

### 2.1 Business Rule の作り方（10:30-10:40）

Business Rule は、**All > System Definition > Business Rules** から作ります（ServiceNow Studio の中で、ファイルの種類 **Business Rule** を選んで作ってもかまいません）。作る前に、現在のアプリケーションが **機器貸出管理** になっていることを確認します。

| フォームの項目 | 意味 |
|---|---|
| Name | 名前。何をするルールかがわかる名前にする |
| Table | どのテーブルの保存で動くか |
| Active | 有効にするか |
| **Advanced** | チェックを入れると、スクリプトを書く欄（Advanced タブ）が表示される |
| When to run タブ：**When** | before／after／async／display |
| When to run タブ：**Insert／Update／Delete／Query** | どの操作で動くか |
| When to run タブ：**Filter Conditions** | 動く条件（条件ビルダーで指定） |
| When to run タブ：**Order** | 同じタイミングのルールが複数あるときの順番（小さいほうが先） |
| Advanced タブ：**Script** | スクリプト。最初から `(function executeRule(current, previous) { ... })(current, previous);` の形の枠が入っている |

スクリプトの枠の意味：

```javascript
(function executeRule(current, previous /*null when async*/) {

    // ここに処理を書く。current と previous が使える

})(current, previous);
```

処理全体を関数で包んでおくことで、中で作った変数がほかのスクリプトとぶつからないようにしています。枠は消さずに、中に書きます。

### 2.2 ハンズオン：貸出中にしたら機器を「貸出中」にする（10:40-11:10）

貸出の状態が「貸出中」になったら、その機器の状態も「貸出中」にします。**ほかのテーブル（機器）を更新する**ので、**after** を使います。

!!! handson "ハンズオン：Business Rule「貸出中にしたら機器を貸出中にする」"
    1. **All > System Definition > Business Rules** を開き、**New** をクリックする
    2. 次の値を入力する

        | 項目 | 値 |
        |---|---|
        | Name | 貸出中にしたら機器を貸出中にする |
        | Table | 貸出（`x_12345_eqloan_loan`） |
        | Advanced | チェックを入れる |
        | When | after |
        | Insert ／ Update | 両方にチェックを入れる |
        | Filter Conditions | `状態` `is` `貸出中` |

    3. **Advanced** タブの Script を、下のスクリプトに置き換え、`12345` を自分の会社コードに直す
    4. **Submit** をクリックして保存する

```javascript
(function executeRule(current, previous /*null when async*/) {

    // 更新のときは、状態が「この保存で」貸出中に変わったときだけ動かす
    // （貸出中のまま目的の欄だけ直した、などのときは何もしない）
    if (current.operation() == 'update' && !current.status.changes()) {
        return;
    }

    var equipmentId = current.getValue('equipment');
    if (!equipmentId) {
        gs.warn('貸出 ' + current.getValue('number') + ': 機器が入力されていません');
        return;
    }

    var equipment = new GlideRecord('x_12345_eqloan_equipment');
    if (!equipment.get(equipmentId)) {
        gs.warn('貸出 ' + current.getValue('number') + ': 機器が見つかりません（' + equipmentId + '）');
        return;
    }

    equipment.setValue('status', 'on_loan');
    equipment.update();

    gs.info('貸出 ' + current.getValue('number') + ': 機器 ' +
            equipment.getValue('name') + ' を貸出中にしました');

})(current, previous);
```

> **条件の書き方は2か所あります。** Filter Conditions（条件ビルダー）で「状態が貸出中」と大まかに絞り、スクリプトの中で「この保存で変わったか」を細かく判定しています。Filter Conditions には「changes to（〜に変わった）」という条件もありますが、「登録のときも、更新で変わったときも動く」ことをはっきりさせるため、ここではスクリプトで判定しています。どちらで書いたかは、設計書に残しておきます。

!!! handson "ハンズオン：動作を確認する"
    1. 機器のリストで、`プロジェクターA` の状態が **貸出可** であることを確認する
    2. 貸出を新規に作る。機器に `プロジェクターA`、借りる人に自分、貸出日・返却予定日に任意の日付、状態に **貸出中** を入れて保存する
    3. 機器のリストで、`プロジェクターA` の状態が **貸出中** に変わったことを確認する
    4. **All > System Logs > System Log > All** を開き、Message に「貸出中にしました」を含むログが出ていることを確認する（見つけにくいときは、Message の条件で絞り込む）

### 2.3 ハンズオン：二重の貸出と日付の誤りを止める（11:10-11:45）

同じ機器に、申請中・貸出中の貸出が2件あってはいけません。また、返却予定日が貸出日より前になってはいけません。
**保存そのものを止める**ので、**before** を使います。

!!! handson "ハンズオン：Business Rule「貸出の入力チェック」"
    1. **All > System Definition > Business Rules** で **New** をクリックする
    2. 次の値を入力する

        | 項目 | 値 |
        |---|---|
        | Name | 貸出の入力チェック |
        | Table | 貸出（`x_12345_eqloan_loan`） |
        | Advanced | チェックを入れる |
        | When | before |
        | Insert ／ Update | 両方にチェックを入れる |
        | Order | 100 |
        | Filter Conditions | （空のまま） |

    3. Advanced タブの Script を下のスクリプトに置き換え、`12345` を直して **Submit** をクリックする

```javascript
(function executeRule(current, previous /*null when async*/) {

    // 1. 返却予定日が貸出日より前になっていないか
    //    サーバーでは日付の値はいつも 'yyyy-MM-dd' の形（例：'2026-12-10'）なので、
    //    文字列のまま大小を比べられる。未入力のときは null になる
    var loanDate = current.getValue('loan_date');
    var dueDate = current.getValue('due_date');
    if (loanDate && dueDate && dueDate < loanDate) {
        gs.addErrorMessage('返却予定日は、貸出日（' + loanDate + '）以降の日付にしてください。');
        current.setAbortAction(true);
        return;
    }

    // 2. 二重の貸出のチェックは、申請中・貸出中のときだけ行う
    var status = current.getValue('status');
    if (status != 'requested' && status != 'on_loan') {
        return;
    }
    var equipmentId = current.getValue('equipment');
    if (!equipmentId) {
        return;
    }

    // 同じ機器で、申請中・貸出中の「ほかの」貸出があるか調べる
    var other = new GlideRecord('x_12345_eqloan_loan');
    other.addQuery('equipment', equipmentId);
    other.addQuery('status', 'IN', 'requested,on_loan');
    other.addQuery('sys_id', '!=', current.getUniqueValue());   // 自分自身は除く
    other.setLimit(1);
    other.query();
    if (other.next()) {
        gs.addErrorMessage(current.getDisplayValue('equipment') + ' は、' +
                           other.getValue('number') + '（' + other.getDisplayValue('status') +
                           '）で使われているため登録できません。');
        current.setAbortAction(true);
        return;
    }

    // 3. 修理中の機器は貸し出せない
    var equipment = new GlideRecord('x_12345_eqloan_equipment');
    if (equipment.get(equipmentId) && equipment.getValue('status') == 'repair') {
        gs.addErrorMessage(equipment.getValue('name') + ' は修理中のため貸し出せません。');
        current.setAbortAction(true);
    }

})(current, previous);
```

!!! handson "ハンズオン：動作を確認する"
    1. 2.2 で貸出中にした `プロジェクターA` に対して、もう1件、状態 **申請中** の貸出を作って保存する
    2. 画面の上部に「プロジェクターA は、LOAN000xxxx（貸出中）で使われているため登録できません。」と表示され、保存されないことを確認する
    3. 機器に `モニターA`、貸出日に `2026-12-20`、返却予定日に `2026-12-10` を入れて保存し、日付のエラーで止まることを確認する
    4. 返却予定日を `2026-12-27` に直して保存し、保存できることを確認する
    5. 機器 `ノートパソコンA` の状態を **修理中** にしてから、その機器で貸出を作り、止まることを確認する（確認したら状態を **貸出可** に戻す）

> **`gs.addErrorMessage` と `setAbortAction` は組で使います。** 保存を止めるだけだと、利用者は「なぜ保存できないのか」がわかりません。止める理由と、どうすればよいかを必ずメッセージで伝えます。

### 2.4 display と async の Business Rule（11:45-12:00）

#### display：サーバーで調べた値を画面に渡す（参考）

フォームを開いたときに、サーバーでしか調べられない情報（ほかのレコードの件数など）を画面で使いたい場合は、**display** の Business Rule で **`g_scratchpad`**（画面に渡すためのメモ帳）に値を入れておき、Client Script（onLoad）で読み出します。

```javascript
// Business Rule（Table: 貸出、When: display）
(function executeRule(current, previous /*null when async*/) {

    var borrowerId = current.getValue('borrower');
    g_scratchpad.activeLoanCount = 0;
    if (!borrowerId) {
        return;
    }
    var loan = new GlideRecord('x_12345_eqloan_loan');
    loan.addQuery('borrower', borrowerId);
    loan.addQuery('status', 'on_loan');
    loan.addQuery('sys_id', '!=', current.getUniqueValue());
    loan.query();
    g_scratchpad.activeLoanCount = loan.getRowCount();

})(current, previous);
```

```javascript
// Client Script（Table: 貸出、Type: onLoad）
function onLoad() {
    if (g_scratchpad.activeLoanCount > 0) {
        g_form.addInfoMessage('借りる人は、ほかに ' + g_scratchpad.activeLoanCount + ' 件の機器を借りています。');
    }
}
```

#### async：外部への送信（総合演習への準備）

**async** の Business Rule は、利用者に画面を返したあとで、裏で動きます。外部のシステムへの送信のように**時間がかかる処理・失敗する可能性のある処理**に使います。after で送信すると、相手の応答が遅いときに利用者の画面が固まってしまうためです。

総合演習（#22）では、次の流れを作ります。

```mermaid
sequenceDiagram
  participant U as 担当者
  participant SN as ServiceNow
  participant K as kintone
  U->>SN: インシデントを「解決済み」にして保存
  SN-->>U: 保存完了の画面
  Note over SN: Business Rule（async）<br>条件：状態が解決済みに変わった
  SN->>K: REST API でレコードを更新<br>（RESTMessageV2 で送信）
  K-->>SN: 結果（成功・失敗）
  Note over SN: 結果をログに記録する
```

今回作った Business Rule と同じく、「**どのテーブルの、どの操作で、どの条件のときに動くか**」を決めて、その中で `current` の値を読み、送信の部品（**RESTMessageV2**）に渡します。送信先の URL や認証の情報はスクリプトに直接書かず、ServiceNow の設定（REST メッセージ）に登録して使います。くわしい手順は #22 で扱います。

> **after と async のどちらにするか**：「保存の結果をすぐに画面で確認したい、同じインスタンスの中の更新」は after、「外部への送信、大量の更新、メールの作成など、少し遅れてもよい処理」は async、と覚えておくとよいでしょう。

---

## 【13:00-14:30】 セクション3: Client Script と UI Policy

### 3.1 Client Script の種類と g_form（13:00-13:20）

**Client Script（クライアントスクリプト）** は、**ブラウザで、フォームの操作に合わせて動くスクリプト**です。

| Type（種類） | 動くとき | 主な用途 |
|---|---|---|
| **onLoad** | フォームを開いたとき | 初期表示の調整、メッセージの表示 |
| **onChange** | 指定した項目の値が変わったとき | 入力チェック、ほかの項目の自動入力 |
| **onSubmit** | 保存ボタンを押したとき（送信の直前） | 最後の入力チェック。`false` を返すと送信を止める |
| onCellEdit | リストの上で値を直接編集したとき | リストでの編集のチェック |

Client Script では、フォームを操作する部品 **`g_form`** を使います。

| 書き方 | 意味 |
|---|---|
| `g_form.getValue('項目')` | 項目の値を取り出す（文字列） |
| `g_form.setValue('項目', '値')` | 項目に値を入れる |
| `g_form.clearValue('項目')` | 項目を空にする |
| `g_form.setMandatory('項目', true)` | 必須にする（false で必須を外す） |
| `g_form.setReadOnly('項目', true)` | 読み取り専用にする |
| `g_form.setDisplay('項目', false)` | 項目を隠す（詰めて表示する） |
| `g_form.showFieldMsg('項目', '文字', 'error')` | 項目の下にメッセージを出す（`'info'` は案内、`'error'` はエラー） |
| `g_form.hideFieldMsg('項目', true)` | 項目の下のメッセージを消す |
| `g_form.addInfoMessage('文字')` ／ `g_form.addErrorMessage('文字')` | フォームの上部にメッセージを出す |
| `g_form.isNewRecord()` | 新規のフォームか |
| `g_user.userID` | ログイン中のユーザーの sys_id |

!!! warning "Client Script で避けること"
    - **Client Script の中で GlideRecord を使わない**：ブラウザからサーバーへの問い合わせが同期で（待ち合わせて）行われ、画面が固まる原因になります。スコープ付きアプリでは使えません。サーバーのデータが必要なときは、セクション4の **GlideAjax** を使います
    - **画面の部品（HTML）を直接さわらない**：`document.getElementById` などで画面を直接いじると、バージョンアップで動かなくなります。`g_form` の機能だけを使います（そのため、Client Script には **Isolate script** という、画面を直接さわれないようにする設定が最初から入っています）

### 3.2 ハンズオン：返却予定日の入力チェック（onChange）（13:20-13:45）

返却予定日を入力したときに、貸出日より前ならエラー、貸出期間が30日を超えるなら注意のメッセージを出します。

!!! handson "ハンズオン：Client Script「返却予定日のチェック」"
    1. **All > System Definition > Client Scripts** を開き、**New** をクリックする
    2. 次の値を入力する

        | 項目 | 値 |
        |---|---|
        | Name | 返却予定日のチェック |
        | Table | 貸出（`x_12345_eqloan_loan`） |
        | UI Type | All |
        | Type | onChange |
        | Field name | 返却予定日（`due_date`） |

    3. Script を下のスクリプトに置き換えて **Submit** をクリックする
    4. 貸出の新規フォームで、貸出日を `2026-12-20`、返却予定日を `2026-12-10` にすると、返却予定日の下にエラーが出ることを確認する
    5. 返却予定日を `2027-02-01` にすると、30日を超える注意が出ることを確認する

```javascript
function onChange(control, oldValue, newValue, isLoading, isTemplate) {
    // 前に出したメッセージを消す
    g_form.hideFieldMsg('due_date', true);

    // フォームを開いたときの値の読み込み、または空にしたときは何もしない
    if (isLoading || newValue === '') {
        return;
    }

    var loanDate = g_form.getValue('loan_date');
    if (loanDate === '') {
        return;
    }

    // 画面の日付は、ユーザーの設定した表示形式で入っている。
    // ここでは PDI の初期設定の形式 'yyyy-MM-dd' のときだけ画面で確認し、
    // それ以外の形式のときはサーバー（Business Rule「貸出の入力チェック」）に任せる
    var pattern = /^\d{4}-\d{2}-\d{2}$/;
    if (!pattern.test(loanDate) || !pattern.test(newValue)) {
        return;
    }

    // 'yyyy-MM-dd' の文字列を日付に変える
    function toDate(text) {
        var parts = text.split('-');
        return new Date(Number(parts[0]), Number(parts[1]) - 1, Number(parts[2]));
    }

    var days = Math.round((toDate(newValue) - toDate(loanDate)) / (24 * 60 * 60 * 1000));

    if (days < 0) {
        g_form.showFieldMsg('due_date', '返却予定日は、貸出日以降の日付にしてください。', 'error');
    } else if (days > 30) {
        g_form.showFieldMsg('due_date', '貸出期間が ' + days + ' 日になります。30日を超える場合は、目的の欄に理由を書いてください。', 'info');
    }
}
```

> **onChange の `isLoading`** は、フォームを開いて値を読み込んだときに true になります。これを確かめないと、フォームを開いただけでチェックが動き、まだ何も操作していないのにメッセージが出てしまいます。onChange のスクリプトでは、最初に `isLoading` を確かめるのが決まりごとです。

### 3.3 ハンズオン：onLoad と onSubmit（13:45-14:05）

!!! handson "ハンズオン：Client Script「返却済みは読み取り専用」（onLoad）"
    1. Client Scripts で **New** をクリックし、Name `返却済みは読み取り専用`、Table `貸出`、UI Type `All`、Type **onLoad** にする
    2. 下のスクリプトを貼り付けて **Submit** をクリックする
    3. 状態が「返却済み」の貸出を開き、機器・借りる人・貸出日・返却予定日が変更できないこと、上部にメッセージが出ることを確認する

```javascript
function onLoad() {
    if (g_form.isNewRecord()) {
        g_form.addInfoMessage('借りたい機器、借りる人、貸出日、返却予定日を入力してください。');
        return;
    }

    if (g_form.getValue('status') == 'returned') {
        g_form.setReadOnly('equipment', true);
        g_form.setReadOnly('borrower', true);
        g_form.setReadOnly('loan_date', true);
        g_form.setReadOnly('due_date', true);
        g_form.addInfoMessage('この貸出は返却済みです。内容を変更する場合は、情報システム部に連絡してください。');
    }
}
```

!!! handson "ハンズオン：Client Script「貸出中の必須チェック」（onSubmit）"
    1. Client Scripts で **New** をクリックし、Name `貸出中の必須チェック`、Table `貸出`、UI Type `All`、Type **onSubmit** にする
    2. 下のスクリプトを貼り付けて **Submit** をクリックする
    3. 貸出の新規フォームで、状態を **貸出中** にし、返却予定日を空のまま保存しようとすると、止まることを確認する

```javascript
function onSubmit() {
    var status = g_form.getValue('status');

    if (status == 'on_loan' || status == 'requested') {
        var missing = [];
        if (g_form.getValue('equipment') === '') {
            missing.push('機器');
        }
        if (g_form.getValue('borrower') === '') {
            missing.push('借りる人');
        }
        if (g_form.getValue('due_date') === '') {
            missing.push('返却予定日');
        }
        if (missing.length > 0) {
            g_form.addErrorMessage('申請中・貸出中にするときは、次の項目を入力してください：' + missing.join('、'));
            return false;   // 送信を止める
        }
    }
    return true;
}
```

> **「必須」は、ほかの方法でもできます。** 項目の定義（Dictionary）で Mandatory にすると、いつでも必須になります。今回のように「状態によって必須にしたい」ときに、onSubmit の Client Script や、次の UI Policy を使います。

### 3.4 UI Policy：スクリプトを書かずに表示を切り替える（14:05-14:30）

**UI Policy（UI ポリシー）** は、**条件に合わせて、項目を表示・非表示・必須・読み取り専用にする**機能です。条件ビルダーと設定だけで作れ、スクリプトは不要です。

| | Client Script | UI Policy |
|---|---|---|
| 作り方 | スクリプトを書く | 条件と動作（Action）を設定する |
| できること | 何でもできる（計算、メッセージ、サーバーへの問い合わせ） | 表示・必須・読み取り専用の切り替え（スクリプトも書けるが、基本は設定） |
| 条件が外れたとき | 自分で元に戻す処理を書く | **Reverse if false** にチェックを入れると、自動で元に戻る |
| 使い分け | 計算・チェック・メッセージが必要なとき | **表示・必須・読み取り専用の切り替えだけなら、まず UI Policy** |

状態が「返却済み」のときだけ、返却日を表示して必須にします。それ以外の状態では、返却日を隠します。

!!! handson "ハンズオン：UI Policy「返却済みのときは返却日を必須」"
    1. **All > System UI > UI Policies** を開き、**New** をクリックする
    2. 次の値を入力する

        | 項目 | 値 |
        |---|---|
        | Table | 貸出（`x_12345_eqloan_loan`） |
        | Short description | 返却済みのときは返却日を必須 |
        | Conditions | `状態` `is` `返却済み` |
        | On load | チェックを入れる（フォームを開いたときにも判定する） |
        | Reverse if false | チェックを入れる（条件に合わないときは、逆の動作をする） |

    3. **Submit** ではなく、フォームのメニューから **Save**（保存してフォームに留まる）を選ぶ（下に **UI Policy Actions** の一覧が表示される）
    4. UI Policy Actions の一覧で **New** をクリックし、**Field name** に `返却日`、**Mandatory** を `True`、**Visible** を `True` にして **Submit** をクリックする
    5. 貸出のフォームを開き、状態を切り替えて、「返却済み」のときだけ返却日が表示され、必須（項目名の横に印が付く）になることを確認する

> **UI Policy も Client Script と同じくブラウザ側の機能**です。連携やスクリプトで「返却済み」にされた場合、返却日が空のまま保存されることがあります。それを補うのが、課題1で作る Business Rule（返却日が空なら今日の日付を入れる）です。

#### 処理をどこに書くかのまとめ

| やりたいこと | 書く場所 |
|---|---|
| 項目の表示・必須・読み取り専用を、条件で切り替える | UI Policy |
| 入力した瞬間にメッセージを出す、ほかの項目に値を入れる | Client Script（onChange） |
| 保存の直前に画面で確認する | Client Script（onSubmit） |
| どこから登録されても守るべきルール | Business Rule（before） |
| 保存をきっかけに、ほかのレコードを更新する | Business Rule（after） |
| 外部に送信する、時間のかかる処理 | Business Rule（async）、またはフロー（#14） |
| 承認・通知・タスク作成など、業務の流れ | フロー（#14） |

---

## 【14:30-16:00】 セクション4: Script Include と GlideAjax

### 4.1 Script Include とは（14:30-14:45）

**Script Include（スクリプトインクルード）** は、**いろいろな場所から呼び出せる、サーバー側のスクリプトの部品**です。
同じ処理を複数の Business Rule に書く代わりに、Script Include にまとめて呼び出すと、直すときに1か所で済みます。

Script Include には、使い方が2種類あります。

| 使い方 | 呼び出し元 | 設定 |
|---|---|---|
| サーバーの中で使う | Business Rule、フロー、ほかの Script Include | 通常の Script Include |
| **ブラウザから呼ぶ** | Client Script（GlideAjax を使う） | **Glide AJAX enabled**（以前のリリースでは **Client callable**）にチェックを入れる |

ブラウザからサーバーの処理を呼ぶ流れは、次のとおりです。

```mermaid
sequenceDiagram
  participant U as 利用者
  participant CS as Client Script（ブラウザ）
  participant SI as Script Include（サーバー）
  participant DB as データベース
  U->>CS: 機器を選ぶ（onChange）
  CS->>SI: GlideAjax で呼び出す<br>sysparm_name=getEquipmentInfo<br>sysparm_equipment_id=選んだ機器
  SI->>DB: GlideRecordSecure で機器と貸出を検索
  DB-->>SI: 検索結果
  SI-->>CS: 結果を JSON（文字列）で返す
  CS->>U: 機器の下にメッセージを表示
```

- 呼び出しは**非同期**（返事を待たずに画面の操作を続けられる）で行い、結果が届いたら指定した関数（コールバック）が呼ばれます
- 結果は文字列で受け渡しするので、複数の値を返すときは **JSON**（オブジェクトを文字列にした形）にします

> **JSON** は、`{"name":"モニターA","status":"available"}` のような、データを文字列で表す書き方です。サーバー側で `JSON.stringify(オブジェクト)` で文字列にし、ブラウザ側で `JSON.parse(文字列)` でオブジェクトに戻します。連携（#20〜#22）でも、データの受け渡しはほとんど JSON です。

### 4.2 ハンズオン：Script Include を作る（14:45-15:15）

!!! handson "ハンズオン：Script Include「LoanAjax」"
    1. 現在のアプリケーションが **機器貸出管理** であることを確認する
    2. **All > System Definition > Script Includes** を開き、**New** をクリックする
    3. **Name** に `LoanAjax` と入力する。**API Name** が `x_12345_eqloan.LoanAjax` の形で自動で入ることを確認する（この名前をブラウザから呼ぶときに使う）
    4. **Glide AJAX enabled**（リリースによっては **Client callable**）にチェックを入れる。スクリプトの枠が、ブラウザから呼べる形に変わる
    5. チェックを入れたときに**ロールを選ぶ画面**が表示された場合は、アプリのユーザーのロール（`x_12345_eqloan.user`）を選ぶ（このロールを持つ人だけが、ブラウザからこの処理を呼べるようにするアクセス制御が作られる）
    6. **Accessible from** は **This application scope only**（このアプリの中だけ）のままにする
    7. Script を下のスクリプトに置き換え、`12345` を直して **Submit** をクリックする

```javascript
var LoanAjax = Class.create();
LoanAjax.prototype = Object.extendsObject(global.AbstractAjaxProcessor, {

    // 機器の状態と、その機器の申請中・貸出中の貸出を返す
    // ブラウザから受け取る値: sysparm_equipment_id（機器の sys_id）
    getEquipmentInfo: function() {
        var equipmentId = this.getParameter('sysparm_equipment_id');

        var result = {
            found: false,
            name: '',
            status: '',
            statusLabel: '',
            loanId: '',
            loanNumber: '',
            borrowerName: '',
            dueDate: ''
        };

        // GlideRecordSecure は、呼び出した利用者のアクセス制御（ACL）を守って検索する
        var equipment = new GlideRecordSecure('x_12345_eqloan_equipment');
        if (!equipmentId || !equipment.get(equipmentId)) {
            return JSON.stringify(result);
        }
        result.found = true;
        result.name = equipment.getValue('name');
        result.status = equipment.getValue('status');
        result.statusLabel = equipment.getDisplayValue('status');

        var loan = new GlideRecordSecure('x_12345_eqloan_loan');
        loan.addQuery('equipment', equipmentId);
        loan.addQuery('status', 'IN', 'requested,on_loan');
        loan.orderBy('loan_date');
        loan.setLimit(1);
        loan.query();
        if (loan.next()) {
            result.loanId = loan.getUniqueValue();
            result.loanNumber = loan.getValue('number');
            result.borrowerName = loan.getDisplayValue('borrower');
            result.dueDate = loan.getDisplayValue('due_date');
        }

        return JSON.stringify(result);
    },

    type: 'LoanAjax'
});
```

| 部分 | 意味 |
|---|---|
| `Object.extendsObject(global.AbstractAjaxProcessor, { ... })` | ServiceNow が用意した「ブラウザから呼ばれる部品のひな形」を引き継ぐ。Glide AJAX enabled にすると自動で入る |
| `getEquipmentInfo: function() { ... }` | ブラウザから呼べる処理（メソッド）。名前は `sysparm_name` で指定される |
| `this.getParameter('sysparm_equipment_id')` | ブラウザから送られた値を受け取る。名前は `sysparm_` で始める決まり |
| `GlideRecordSecure` | GlideRecord と同じ使い方で、**呼び出した利用者の権限の範囲でしか**データを返さない |

!!! warning "ブラウザから呼べる処理は「誰でも呼べる入口」"
    Glide AJAX enabled にした Script Include は、ログインした利用者のブラウザから、決められた名前で呼び出せます。画面のボタンを経由しなくても呼べるため、**返してよいデータだけを返す**こと、**権限を確かめる**ことが大切です。

    - データの読み出しには `GlideRecord` ではなく `GlideRecordSecure` を使う（ACL が守られる）
    - Script Include 自体にも、呼び出せるロールを決めるアクセス制御を付ける（手順5の画面が出なかった場合、または利用者のユーザーで「アクセスが拒否された」となる場合は、ACL の Type を **client_callable_script_include** にして、このScript Include に対するアクセス制御を作る）
    - くわしくは [Script includes（公式ドキュメント）](https://www.servicenow.com/docs/r/api-reference/scripts/c_ScriptIncludes.html)で確認してください

### 4.3 ハンズオン：GlideAjax で呼び出す（15:15-15:45）

!!! handson "ハンズオン：Client Script「機器の貸出状況を表示」"
    1. **All > System Definition > Client Scripts** で **New** をクリックする
    2. Name `機器の貸出状況を表示`、Table `貸出`、UI Type `All`、Type **onChange**、Field name **機器**（`equipment`）にする
    3. Script を下のスクリプトに置き換え、`12345` を直して **Submit** をクリックする

```javascript
function onChange(control, oldValue, newValue, isLoading, isTemplate) {
    g_form.hideFieldMsg('equipment', true);

    if (isLoading || newValue === '') {
        return;
    }

    var ga = new GlideAjax('x_12345_eqloan.LoanAjax');    // Script Include の API Name
    ga.addParam('sysparm_name', 'getEquipmentInfo');      // 呼び出す処理の名前
    ga.addParam('sysparm_equipment_id', newValue);        // 選んだ機器の sys_id
    ga.getXMLAnswer(function(answer) {
        // ここは、サーバーから返事が届いたときに呼ばれる
        if (!answer) {
            g_form.showFieldMsg('equipment', '機器の情報を取得できませんでした。', 'error');
            return;
        }

        var info = JSON.parse(answer);
        if (!info.found) {
            g_form.showFieldMsg('equipment', '機器の情報を取得できませんでした（権限がない可能性があります）。', 'error');
            return;
        }

        var myId = g_form.getUniqueValue();   // 今開いている貸出の sys_id
        if (info.loanNumber && info.loanId != myId) {
            g_form.showFieldMsg('equipment',
                info.name + ' は ' + info.loanNumber + '（' + info.borrowerName +
                '、返却予定日 ' + info.dueDate + '）で使われています。ほかの機器を選んでください。',
                'error');
        } else if (info.status == 'repair') {
            g_form.showFieldMsg('equipment', info.name + ' は修理中のため貸し出せません。', 'error');
        } else {
            g_form.showFieldMsg('equipment', info.name + ' の状態：' + info.statusLabel, 'info');
        }
    });
}
```

!!! handson "ハンズオン：動作を確認する"
    1. 貸出の新規フォームを開き、機器に **貸出中** の `プロジェクターA` を選ぶ。機器の下に「…で使われています」のエラーが出ることを確認する
    2. 機器を `モニターA` に変えると、「モニターA の状態：貸出可」と表示されることを確認する
    3. うまく動かないときは、ブラウザの開発者ツール（F12 キー）の Console にエラーが出ていないか、Script Include の API Name と `sysparm_name` の綴りが合っているかを確認する

> **画面での確認と、サーバーでの確認の両方が必要です。** この Client Script は「早く気づくための案内」で、保存を止めているのは before の Business Rule（貸出の入力チェック）です。画面のメッセージを無視して保存しても、サーバー側で止まります。

### 4.4 スクリプトの調べ方と、作ったものの整理（15:45-16:00）

うまく動かないときの調べ方をまとめます。

| 調べたいこと | 方法 |
|---|---|
| サーバーのスクリプトの途中の値 | `gs.info()` でログに書き、**All > System Logs > System Log > All** で確認する |
| どの Business Rule が動いたか | **All > System Diagnostics > Session Debug > Debug Business Rule** などのデバッグ機能をオンにして、フォームを保存する（画面の下に、動いたルールの記録が出る。メニューの場所はリリースで異なることがある） |
| ブラウザのスクリプトのエラー | ブラウザの開発者ツール（F12）の Console |
| スクリプトの部品の動き | バックグラウンドスクリプトで小さく試す |

作ったものは、すべて**更新セット（アプリの Default）**に記録されています。**All > System Update Sets > Local Update Sets** でアプリの更新セットを開き、Business Rule・Client Script・UI Policy・Script Include が記録されていることを確認しておきましょう。

---

## 【16:00-18:00】 課題

### 課題1: 返却時の Business Rule を作る（60分）

貸出の状態が「返却済み」になったときに、次のことをする仕組みを作ってください。

1. 返却日が空なら、今日の日付を入れる
2. 返却日が返却予定日より後なら、「返却遅れ」として記録を残す（返却遅れのフラグと、遅れた日数を記録し、ログにも書く）
3. 機器の状態を「貸出可」に戻す

準備として、貸出テーブルに次の2つの項目を追加してください。

| 表示名 | 内部名 | 型 |
|---|---|---|
| 返却遅れ | `late` | True/False |
| 遅れ日数 | `late_days` | Integer |

ヒント：1と2は「自分のレコードの値を直す」ので before、3は「ほかのテーブルを更新する」ので after にします。Business Rule を2つに分けてかまいません。

<details markdown>
<summary>解答例</summary>

**Business Rule 1：返却時に返却日と返却遅れを記録する**

| 項目 | 値 |
|---|---|
| Name | 返却時に返却日と返却遅れを記録する |
| Table | 貸出（`x_12345_eqloan_loan`） |
| Advanced | チェック |
| When | before |
| Insert ／ Update | 両方にチェック |
| Order | 200（「貸出の入力チェック」より後） |
| Filter Conditions | `状態` `is` `返却済み` |

```javascript
(function executeRule(current, previous /*null when async*/) {

    // 状態がこの保存で「返却済み」に変わったときだけ動かす
    if (current.operation() == 'update' && !current.status.changes()) {
        return;
    }

    // 1. 返却日が空なら、今日の日付（ユーザーのタイムゾーンでの今日）を入れる
    if (!current.getValue('returned_date')) {
        var today = new GlideDateTime().getLocalDate();   // GlideDate
        current.setValue('returned_date', today.getValue()); // 'yyyy-MM-dd'
    }

    // 2. 返却遅れを判定する
    var returnedDate = current.getValue('returned_date');
    var dueDate = current.getValue('due_date');
    if (!dueDate) {
        current.setValue('late', false);
        current.setValue('late_days', 0);
        return;
    }

    if (returnedDate > dueDate) {
        var due = new GlideDateTime(dueDate + ' 00:00:00');
        var returned = new GlideDateTime(returnedDate + ' 00:00:00');
        var lateDays = Math.round((returned.getNumericValue() - due.getNumericValue()) / (24 * 60 * 60 * 1000));

        current.setValue('late', true);
        current.setValue('late_days', lateDays);
        gs.warn('返却遅れ: ' + current.getValue('number') +
                ' 機器=' + current.getDisplayValue('equipment') +
                ' 借りる人=' + current.getDisplayValue('borrower') +
                ' 返却予定日=' + dueDate + ' 返却日=' + returnedDate +
                ' 遅れ=' + lateDays + '日');
        gs.addInfoMessage('返却予定日を ' + lateDays + ' 日過ぎての返却として記録しました。');
    } else {
        current.setValue('late', false);
        current.setValue('late_days', 0);
    }

})(current, previous);
```

**Business Rule 2：返却したら機器を貸出可に戻す**

| 項目 | 値 |
|---|---|
| Name | 返却したら機器を貸出可に戻す |
| Table | 貸出（`x_12345_eqloan_loan`） |
| Advanced | チェック |
| When | after |
| Insert ／ Update | 両方にチェック |
| Filter Conditions | `状態` `is` `返却済み` |

```javascript
(function executeRule(current, previous /*null when async*/) {

    if (current.operation() == 'update' && !current.status.changes()) {
        return;
    }

    var equipmentId = current.getValue('equipment');
    if (!equipmentId) {
        return;
    }

    // 同じ機器に、ほかの貸出中の貸出が残っていないか確かめてから戻す
    var other = new GlideRecord('x_12345_eqloan_loan');
    other.addQuery('equipment', equipmentId);
    other.addQuery('status', 'on_loan');
    other.addQuery('sys_id', '!=', current.getUniqueValue());
    other.setLimit(1);
    other.query();
    if (other.next()) {
        gs.warn('貸出 ' + current.getValue('number') + ': 機器に貸出中の貸出 ' +
                other.getValue('number') + ' が残っているため、機器の状態を戻しません');
        return;
    }

    var equipment = new GlideRecord('x_12345_eqloan_equipment');
    if (equipment.get(equipmentId) && equipment.getValue('status') == 'on_loan') {
        equipment.setValue('status', 'available');
        equipment.update();
        gs.info('貸出 ' + current.getValue('number') + ': 機器 ' +
                equipment.getValue('name') + ' を貸出可に戻しました');
    }

})(current, previous);
```

**確認の手順**

1. 貸出中の貸出（返却予定日が今日より前のもの）を開き、返却日を空のまま、状態を「返却済み」にして保存する（UI Policy で返却日が必須になる場合は、今日の日付を入れる）
2. 返却日に日付が入り、返却遅れにチェック、遅れ日数に日数が入っていることを確認する
3. 機器のリストで、その機器が「貸出可」に戻っていることを確認する
4. System Log に「返却遅れ」のログが出ていることを確認する
5. バックグラウンドスクリプトで状態を「返却済み」に更新した場合（フォームを通らない場合）も、返却日が入ることを確認する

**確認ポイント**

- [ ] 自分のレコードの値を直す処理を before、ほかのテーブルを更新する処理を after に分けている
- [ ] before のスクリプトで `current.update()` を呼んでいない
- [ ] 「この保存で状態が変わったとき」だけ動くようになっている（返却済みの貸出の目的を直しただけで、機器の状態が変わらない）
- [ ] 日付の比較・計算を、サーバーの値（`yyyy-MM-dd`）で行っている

</details>

### 課題2: スクリプトの一覧表を書く（40分）

この回で作ったスクリプト（Business Rule、Client Script、UI Policy、Script Include）の一覧表を書いてください。運用保守の担当者が「この動きはどこで作られているか」を調べるときに使う資料です。

| 列 | 書くこと |
|---|---|
| 名前 | ServiceNow に登録した名前 |
| 種類 | Business Rule／Client Script／UI Policy／Script Include |
| テーブル | 対象のテーブル |
| タイミング | before／after／async／display、onLoad／onChange（項目）／onSubmit、条件 など |
| 処理内容 | 何をするか（1〜2行） |
| 関係するもの | 呼び出す・呼び出されるもの、同じルールを持つもの |

<details markdown>
<summary>解答例</summary>

| 名前 | 種類 | テーブル | タイミング | 処理内容 | 関係するもの |
|---|---|---|---|---|---|
| 貸出の入力チェック | Business Rule | 貸出 | before／登録・更新／Order 100 | 返却予定日が貸出日より前なら中止。同じ機器の申請中・貸出中の貸出があれば中止。修理中の機器なら中止 | 「返却予定日のチェック」「機器の貸出状況を表示」（画面側の同じ確認） |
| 貸出中にしたら機器を貸出中にする | Business Rule | 貸出 | after／登録・更新／状態が貸出中（この保存で変わったとき） | 機器の状態を「貸出中」にする | 「返却したら機器を貸出可に戻す」と対になる |
| 返却時に返却日と返却遅れを記録する | Business Rule | 貸出 | before／登録・更新／Order 200／状態が返却済み（この保存で変わったとき） | 返却日が空なら今日を入れる。返却遅れと遅れ日数を記録し、ログに書く | UI Policy「返却済みのときは返却日を必須」 |
| 返却したら機器を貸出可に戻す | Business Rule | 貸出 | after／登録・更新／状態が返却済み（この保存で変わったとき） | ほかの貸出中がなければ、機器の状態を「貸出可」に戻す | 「貸出中にしたら機器を貸出中にする」 |
| 返却予定日のチェック | Client Script | 貸出 | onChange（返却予定日） | 貸出日より前ならエラー、30日を超えるなら注意を表示 | 「貸出の入力チェック」（サーバー側の確認） |
| 返却済みは読み取り専用 | Client Script | 貸出 | onLoad | 新規なら案内を表示。返却済みなら主な項目を読み取り専用にする | — |
| 貸出中の必須チェック | Client Script | 貸出 | onSubmit | 申請中・貸出中で、機器・借りる人・返却予定日が空なら送信を止める | — |
| 機器の貸出状況を表示 | Client Script | 貸出 | onChange（機器） | GlideAjax で機器の状態と使用中の貸出を取得し、表示する | Script Include「LoanAjax」 |
| 返却済みのときは返却日を必須 | UI Policy | 貸出 | 状態が返却済み（On load、Reverse if false） | 返却日を表示・必須にする。それ以外の状態では隠す | 「返却時に返却日と返却遅れを記録する」 |
| LoanAjax | Script Include（Glide AJAX enabled） | 機器・貸出 | Client Script から呼ばれる | 機器の状態と、申請中・貸出中の貸出を JSON で返す（GlideRecordSecure） | 「機器の貸出状況を表示」 |

**確認ポイント**

- [ ] 画面側の確認と、サーバー側の確認の対応がわかるようになっている
- [ ] 同じテーブルの同じタイミングの Business Rule の順番（Order）が書かれている
- [ ] 対になる処理（貸出中にする／貸出可に戻す）が関係として書かれている

</details>

### 課題3: 振り返り（20分）

次の3つを書いてください。

1. 今回の内容で、一番大事だと思ったことを3行でまとめる
2. before と after の違いと、それぞれをどんなときに使うかを、自分の言葉で説明する
3. 「画面のチェックだけでは足りない」理由を、具体的な例を挙げて説明する

---

## 実務でどう使われるか

| よくある作業 | この回の内容との関係 |
|---|---|
| アドオン開発 | 要件の「〜したら〜する」を、Business Rule（サーバー）と Client Script・UI Policy（画面）に分けて設計する。設計書に、種類・テーブル・タイミング・条件を書く |
| 改修 | 「この項目が勝手に変わる」と言われたら、そのテーブルの Business Rule・フロー・Client Script を一覧で調べ、どれが動いているかを特定する |
| 連携の開発 | 「保存されたら外部に送る」処理は async の Business Rule やフローで作る（#22）。送信先や認証は設定に分ける |
| テスト | 画面からの登録だけでなく、スクリプトやインポートからの登録でもルールが守られるかを確認する。管理者以外のロールでも確認する |
| 運用保守 | System Log とデバッグ機能で原因を調べる。バックグラウンドスクリプトでのデータの修正は、件数を確かめてから手順どおりに行う |
| バージョンアップ対応 | 画面を直接さわるスクリプトや、使えなくなる部品を使っていないかを確認する（g_form だけを使っていれば影響を受けにくい） |

## スキルシートに書ける表現の例

> 研修で学んだ内容と、実務で経験した内容は区別して書きます。研修で学んだものは「（研修）」と書き添えるなど、読み手が区別できるようにしてください。

- ServiceNow のスコープ付きアプリケーションでの Business Rule（before／after）の実装（データの整合性チェック、関連レコードの更新）（研修）
- GlideRecord／GlideRecordSecure によるデータの検索・更新、バックグラウンドスクリプトでの検証（研修）
- Client Script（onLoad／onChange／onSubmit）と UI Policy による画面の入力チェック・表示制御（研修）
- Script Include と GlideAjax によるクライアントからのサーバー処理の呼び出し（研修）

---

## 今回のまとめ

### 学習した内容

#### サーバー側
- Business Rule のタイミング（before／after／async／display）と、操作（登録・更新・削除・検索）、条件
- `current`、`previous`、`changes()`、`operation()`、`setAbortAction()`
- GlideRecord（検索・登録・更新）と gs（ログ、メッセージ、ユーザー情報）
- スコープ付きアプリで使えない書き方（`gs.log` など）
- バックグラウンドスクリプトでの試し方

#### ブラウザ側
- Client Script（onLoad／onChange／onSubmit）と g_form
- UI Policy（条件で表示・必須・読み取り専用を切り替える、Reverse if false）

#### つなぐ仕組み
- Script Include（Glide AJAX enabled）と GlideAjax、JSON での受け渡し
- GlideRecordSecure と、ブラウザから呼べる処理のアクセス制御

### 重要なポイント

1. **守るべきルールはサーバー側（before の Business Rule）に書く** — 画面のチェックは案内、サーバーのチェックが最後の砦
2. **自分の値を直すのは before、ほかのレコードを更新するのは after、外部への送信は async**
3. **「この保存で変わったとき」だけ動かす** — `changes()` を使わないと、関係ない更新でも動いてしまう
4. **表示の切り替えだけなら UI Policy** — スクリプトは、必要なときだけ書く
5. **ブラウザから呼べる処理は、権限を確かめる** — GlideRecordSecure と ACL を使う

### 初心者がつまずきやすいポイント

| つまずきポイント | 結論 |
|---|---|
| スクリプトを保存したのに何も起きない | テーブル・When・Insert／Update のチェック・Filter Conditions・Active を確認する。`gs.info` でログを出して、動いているかを確かめる |
| `Invalid table name` などのエラーが出る | テーブル名の `12345` を自分の会社コードに置き換えていない |
| `gs.log is not allowed in scoped applications` のようなエラー | スコープ付きアプリでは `gs.info` を使う |
| 同じ Business Rule が何度も動く／画面が重くなる | before の中で `current.update()` を呼んでいる。before では `setValue` だけにする |
| 状態の比較がうまくいかない | 表示（`'貸出中'`）ではなく値（`'on_loan'`）で比べる |
| onChange のメッセージが、フォームを開いただけで出る | 最初に `if (isLoading ...) return;` を書いていない |
| GlideAjax の結果が null になる | API Name（`x_12345_eqloan.LoanAjax`）と `sysparm_name` の綴り、Glide AJAX enabled のチェック、呼び出すユーザーのロールを確認する |
| 管理者では動くのに、利用者では動かない | ACL（テーブル・Script Include）で、利用者のロールに権限がない。ユーザーの切り替え（Impersonate）でテストする |

### 次回の予告

次回（#14）は、スクリプトを書かずに業務の流れを自動化する **Flow Designer（Workflow Studio）** を学びます。

- トリガー（レコードの作成・更新、定期実行、サービスカタログ）とアクション
- サービスカタログの申請アイテム「機器の貸出申請」を作る
- 申請→上長の承認→貸出レコードの作成→担当者へのタスク→通知を、フローで作る
- 返却期限の前日のお知らせ、実行履歴の確認

今回作った Business Rule（貸出中にしたら機器を貸出中にする、二重の貸出を防ぐ）は、フローが貸出を作ったり更新したりしたときにも動きます。**スクリプトとフローが組み合わさって動く**様子を確認します。
