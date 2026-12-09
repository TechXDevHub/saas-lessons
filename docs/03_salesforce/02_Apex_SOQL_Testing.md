# Salesforce②：Apex・SOQL・テストクラス

> **#9** ／ 講義6時間 + 課題2時間
> 前提知識: [Salesforce①：管理者機能（オブジェクト・権限・Flow）](01_Admin_Objects_Flow.md)（#8）

!!! env "使用する環境（確認日：2026-12-09）"
    - 環境: Salesforce Developer Edition（#8 で取得した組織をそのまま使う）
    - 登録ページ: [https://developer.salesforce.com/signup](https://developer.salesforce.com/signup)
    - 無料の条件・ログインしないと無効になる点は、[#8 の冒頭](01_Admin_Objects_Flow.md)を参照してください
    - #8 で作った **研修（Training__c）**・**申込（Application__c）** のオブジェクト、入力規則、フロー「申込の初期設定」を使います

## 今回のスケジュール（8時間）

| 時間 | 内容 | 対応セクション |
|---|---|---|
| **9:00-10:30** | Apex の基本（プログラミングの基礎）、開発者コンソールでの実行、SOQL・SOSL | セクション1 |
| **10:30-12:00** | DML、ガバナ制限、トリガーとハンドラークラスの分け方 | セクション2 |
| **12:00-13:00** | 昼休憩 | — |
| **13:00-14:30** | 定員を超える申込を拒否するトリガー（バルク化した書き方） | セクション3 |
| **14:30-16:00** | テストクラス（テストデータ、開始と終了、アサーション）、カバレッジの確認 | セクション4 |
| **16:00-18:00** | 課題 | — |

## この回のゴール

- Apex の基本的な文法（変数、条件分岐、繰り返し、コレクション、クラス、メソッド）を使える
- SOQL でデータを取得し、DML でデータを登録・更新・削除できる
- ガバナ制限を説明し、トリガーを一括処理（バルク化）できる
- トリガーとハンドラークラスに分けて処理を書ける
- テストクラスを書き、コードカバレッジを確認できる

---

## はじめに：この回で作るもの

#8 では、プログラムを書かずに「研修申込管理」アプリを作りました。今回は、設定だけでは作れない次の2つの処理を **Apex** で作ります。

| 処理 | 内容 | 作る時間 |
|---|---|---|
| 定員のチェック | 研修の定員を超える申込を保存させない | セクション3 |
| 申込数・出席率の集計 | 研修ごとに申込の件数と出席率を数えて、研修に書き込む | 課題 |

自動化の担当は、#8 で決めたとおりに分けます。

| 項目 | 書き換える仕組み |
|---|---|
| 申込の申込状態（Status__c）・出席（Attended__c） | フロー「申込の初期設定」（#8） |
| 研修の申込数（Application_Count__c）・出席率（Attendance_Rate__c） | Apex のトリガー（今回） |

**Apex はフローが担当する項目を書き換えず、フローは Apex が担当する項目を書き換えません。** こうしておくと、どちらの値が正しいのかで迷うことがありません。

---

## 【9:00-10:30】 セクション1: Apex の基本と SOQL

### 1.1 Apex とは（9:00-9:10）

**Apex** は、Salesforce のサーバーの上で動くプログラミング言語です。

| 特徴 | 内容 |
|---|---|
| Salesforce のサーバーで動く | 自分のパソコンに何もインストールしなくてよい。ブラウザで書いて、その場で動かせる |
| データベースと一体になっている | `[SELECT … FROM Training__c]` のように、データの検索をそのままコードに書ける |
| 型がある | 変数には「数」「文字列」などの種類（型）を決めて使う |
| 上限（ガバナ制限）がある | 1回の処理で使える検索の回数などに上限がある（セクション2） |
| テストが必須 | 本番の組織に移すには、テストで75%以上の行を通す必要がある（セクション4） |

Apex が動くタイミングは、主に次のとおりです。

| 動くタイミング | この章で扱う回 |
|---|---|
| **トリガー**：レコードの保存の前後 | #9（今回） |
| **匿名実行**：開発者がその場で書いて実行 | #9（今回） |
| 画面（LWC）からの呼び出し | #10 |
| 外部のシステムからの呼び出し、外部への呼び出し | #11 |

### 1.2 ハンズオン：開発者コンソールと匿名実行（9:10-9:25）

**開発者コンソール**（Developer Console）は、ブラウザの中で Apex を書いて実行できる開発の画面です。

!!! handson "ハンズオン：開発者コンソールで最初のコードを実行する"
    1. 右上の **歯車のアイコン** → **開発者コンソール** をクリックする（別のウィンドウで開く）
    2. メニューの **Debug** → **Open Execute Anonymous Window** をクリックする（キーボードでは Ctrl+E）
    3. 下のコードを貼り付け、**Open Log** にチェックを入れて **Execute** をクリックする
    4. ログが開いたら、下の **Debug Only** にチェックを入れる。`USER_DEBUG` の行に「こんにちは、Apex」と出ていれば成功

```apex
System.debug('こんにちは、Apex');
```

`System.debug(…)` は、括弧の中の値をログに出す命令です。プログラムの途中の値を確かめるときに使います。
このように、その場でコードを書いて実行することを **匿名実行**（Execute Anonymous）と言います。保存されないので、試したいことをすぐ確かめるのに向いています。

> **開発者コンソールが歯車のメニューに出ないとき**：Salesforce は、ブラウザで使う新しい開発の画面（**Web Console**）を用意しており、組織によっては開発者コンソールが初期状態で表示されないことがあります。その場合は、設定 → クイック検索「Web Console」で設定の画面を開き、開発者コンソールを有効にする設定（Enable Developer Console）があれば有効にしてください。Web Console でも匿名実行や SOQL の実行ができます。画面とメニューの名前は変わることがあるため、最新の手順は公式の [Salesforce Developers](https://developer.salesforce.com/) のドキュメントで確認してください。この教材の手順は開発者コンソールで書きますが、書くコードは同じです。

### 1.3 変数と型（9:25-9:45）

**変数**は、値を入れておく名前付きの箱です。Apex では、箱に入れる値の種類（**型**）を先に決めます。

```apex
String trainingName = 'Excel 基礎研修';   // 文字列
Integer capacity = 20;                    // 整数
Integer applied = 18;                     // 整数
Decimal fee = 5000.5;                     // 小数を含む数（お金や割合）
Boolean isOpen = true;                    // 真（true）か偽（false）
Date heldOn = Date.today().addDays(30);   // 日付（今日の30日後）

Integer remaining = capacity - applied;   // 計算の結果を入れる

System.debug('研修名：' + trainingName);
System.debug('残りの席：' + remaining);
System.debug('受講料：' + fee);
System.debug('募集中か：' + isOpen);
System.debug('開催日：' + heldOn);
```

| 書き方 | 意味 |
|---|---|
| `型 変数名 = 値;` | 変数を作って、値を入れる |
| `;`（セミコロン） | 1つの命令の終わり。忘れるとエラーになる |
| `//` | ここから行の終わりまではコメント（説明のメモ）。実行されない |
| `'…'` | 文字列は**シングルクォート**で囲む（ダブルクォートは使えない） |
| `+` | 数なら足し算、文字列ならつなげる |

よく使う型：

| 型 | 入るもの | 例 |
|---|---|---|
| `String` | 文字列 | `'山田 太郎'` |
| `Integer` | 整数 | `20` |
| `Decimal` | 小数を含む数。Salesforce の数値・通貨・パーセントの項目はこの型 | `33.3` |
| `Boolean` | `true` または `false` | `true` |
| `Date`、`Datetime` | 日付、日時 | `Date.today()` |
| `Id` | レコードの ID（18桁の英数字） | `training.Id` |
| `Training__c` など | 1件のレコード（**sObject** と呼ぶ） | `new Training__c(Name = '…')` |

> 変数に何も入れていないときの値は `null`（空）です。`null` の変数で計算や比較をするとエラー（`System.NullPointerException`）になることがあります。Apex で一番よく見るエラーの1つです。

#### 演算子

| 種類 | 演算子 | 例 |
|---|---|---|
| 計算 | `+` `-` `*` `/` | `capacity - applied` |
| 比較 | `==`（等しい）、`!=`（等しくない）、`>`、`>=`、`<`、`<=` | `remaining == 0` |
| 論理 | `&&`（かつ）、`||`（または）、`!`（でない） | `isOpen && remaining > 0` |
| 増やす | `++`（1増やす） | `count++` |

> 比較の「等しい」は `==`（イコール2つ）です。`=` は「値を入れる」の意味なので、間違えないようにします。

### 1.4 条件分岐・繰り返し・コレクション（9:45-10:05）

#### 条件分岐（if）

「もし〜なら、こうする」を書きます。上から順に条件を調べ、最初に当てはまったところだけを実行します。

```apex
Integer capacity = 20;
Integer applied = 18;
Integer remaining = capacity - applied;

if (remaining <= 0) {
    System.debug('満席です');
} else if (remaining <= 3) {
    System.debug('残りわずかです（あと ' + remaining + ' 席）');
} else {
    System.debug('空きがあります');
}
```

#### リスト（List）と繰り返し（for）

**リスト**は、複数の値を順番に並べて持つ入れ物です。**for** で1つずつ取り出して処理します。

```apex
List<String> names = new List<String>{ '山田 太郎', '佐藤 花子', '鈴木 一郎' };
names.add('田中 次郎');                  // 最後に追加する
System.debug('人数：' + names.size());   // 件数：4

// リストの中身を1つずつ取り出す
for (String name : names) {
    System.debug(name + ' さん');
}

// 番号を使って繰り返す（番号は 0 から始まる）
for (Integer i = 0; i < names.size(); i++) {
    System.debug((i + 1) + '人目：' + names[i]);
}
```

#### マップ（Map）とセット（Set）

| 入れ物 | 特徴 | 使いどころ |
|---|---|---|
| `List<型>` | 順番がある。同じ値が何度入ってもよい | レコードの一覧 |
| `Set<型>` | 順番がない。**同じ値は1つだけ** | 研修の ID を重複なく集める |
| `Map<キーの型, 値の型>` | **キー**を指定して値を取り出せる | 研修の ID から、その研修の申込数を取り出す |

```apex
// マップ：研修名 → 定員
Map<String, Integer> capacityByTraining = new Map<String, Integer>();
capacityByTraining.put('Excel 基礎研修', 20);
capacityByTraining.put('ビジネスマナー研修', 30);

System.debug(capacityByTraining.get('Excel 基礎研修'));          // 20
System.debug(capacityByTraining.containsKey('簿記研修'));          // false

for (String key : capacityByTraining.keySet()) {
    System.debug(key + ' の定員は ' + capacityByTraining.get(key) + ' 名');
}

// セット：同じ値は1つにまとまる
Set<String> emails = new Set<String>{ 'a@example.com', 'a@example.com', 'b@example.com' };
System.debug('メールアドレスの数：' + emails.size());               // 2
```

**マップとセットは、トリガーを書くときに必ず使います**（セクション3）。ここでしっかり覚えてください。

### 1.5 クラスとメソッド（10:05-10:15）

同じ処理を何度も書かずに済むように、処理に名前を付けてまとめたものを **メソッド** と言います。メソッドをまとめる入れ物が **クラス** です。

!!! handson "ハンズオン：クラスを作って呼び出す"
    1. 開発者コンソールの **File** → **New** → **Apex Class** をクリックする
    2. 名前に `SeatHelper` と入力して **OK**
    3. 表示された中身をすべて消して、下のコードを貼り付ける
    4. **File** → **Save**（Ctrl+S）で保存する。画面の下の **Problems** タブにエラーが出ていないことを確認する
    5. 匿名実行のウィンドウで、その下のコードを実行し、ログを確認する

```apex
public with sharing class SeatHelper {

    // 残りの席の数を返す。定員が決まっていない（null）ときは null を返す
    public static Integer remainingSeats(Integer capacity, Integer applied) {
        if (capacity == null) {
            return null;
        }
        Integer remaining = capacity - applied;
        if (remaining < 0) {
            return 0;
        }
        return remaining;
    }

    // 残りの席の数から、画面に出す文言を返す
    public static String seatLabel(Integer capacity, Integer applied) {
        Integer remaining = remainingSeats(capacity, applied);
        if (remaining == null) {
            return '定員なし';
        }
        if (remaining == 0) {
            return '満席';
        }
        if (remaining <= 3) {
            return '残りわずか';
        }
        return '空きあり';
    }
}
```

```apex
System.debug(SeatHelper.seatLabel(20, 18));    // 残りわずか
System.debug(SeatHelper.seatLabel(20, 5));     // 空きあり
System.debug(SeatHelper.seatLabel(20, 25));    // 満席
System.debug(SeatHelper.seatLabel(null, 5));   // 定員なし
```

| 書き方 | 意味 |
|---|---|
| `public` | ほかのクラスや匿名実行から使える |
| `with sharing` | このクラスの検索・更新に、実行した人のレコードの共有設定（#8）を適用する（セクション3で詳しく） |
| `static` | クラスの名前で直接呼び出せるメソッド（`SeatHelper.seatLabel(…)`） |
| `Integer remainingSeats(Integer capacity, Integer applied)` | 戻り値の型、メソッド名、受け取る値（引数）とその型 |
| `return 値;` | 値を返して、メソッドを終わる |

> `new Training__c(Name = '…')` のように `new` で作ったものは **インスタンス**（クラスから作った実物）と言います。レコード1件を表す sObject も、インスタンスの一種です。この回では、メソッドは `static` だけを使います。

### 1.6 SOQL と SOSL（10:15-10:30）

**SOQL**（Salesforce Object Query Language）は、Salesforce のデータを検索する言語です。Apex の中では `[ ]` で囲んで、そのまま書けます。

```apex
// 募集中の研修を、開催日の順に10件まで取得する
List<Training__c> trainings = [
    SELECT Id, Name, Date__c, Capacity__c, Status__c
    FROM Training__c
    WHERE Status__c = '募集中'
    ORDER BY Date__c
    LIMIT 10
];
System.debug('件数：' + trainings.size());
for (Training__c t : trainings) {
    System.debug(t.Name + '　開催日：' + t.Date__c + '　定員：' + t.Capacity__c);
}
```

| 句 | 意味 |
|---|---|
| `SELECT 項目` | 取得する項目（API 参照名）。**指定しなかった項目は使えない** |
| `FROM オブジェクト` | 検索するオブジェクト |
| `WHERE 条件` | 絞り込みの条件 |
| `ORDER BY 項目` | 並べ替え（`DESC` を付けると逆順） |
| `LIMIT 件数` | 取得する最大の件数 |

よく使う書き方：

```apex
// 変数を条件に使う（:変数名 で埋め込む。これを「バインド変数」と言う）
Date fromDate = Date.today();
List<Training__c> upcoming = [
    SELECT Id, Name FROM Training__c WHERE Date__c >= :fromDate
];
System.debug('今日以降の研修：' + upcoming.size() + ' 件');

// 子から親の項目を取得する（__r でたどる）
List<Application__c> apps = [
    SELECT Name, Email__c, Training__r.Name
    FROM Application__c
    LIMIT 5
];
for (Application__c a : apps) {
    System.debug(a.Name + ' → ' + a.Training__r.Name);
}

// 親と一緒に子の一覧を取得する（子リレーション名 Applications__r を使う）
List<Training__c> withApps = [
    SELECT Name, (SELECT Name, Status__c FROM Applications__r)
    FROM Training__c
    LIMIT 5
];
for (Training__c t : withApps) {
    System.debug(t.Name + ' の申込：' + t.Applications__r.size() + ' 件');
}

// 件数だけを数える
Integer total = [SELECT COUNT() FROM Application__c];
System.debug('申込の総数：' + total);

// 研修ごとに件数を数える（集計関数。結果は AggregateResult 型）
for (AggregateResult ar : [
    SELECT Training__c trainingId, COUNT(Id) cnt
    FROM Application__c
    GROUP BY Training__c
]) {
    System.debug(ar.get('trainingId') + '：' + ar.get('cnt') + ' 件');
}
```

!!! handson "ハンズオン：クエリエディタで SOQL を試す"
    1. 開発者コンソールの下の **Query Editor** タブを開く
    2. `SELECT Id, Name, Capacity__c, Status__c FROM Training__c` と入力して **Execute** をクリックする
    3. #8 で登録した研修が表で表示されることを確認する
    4. `SELECT Name, Status__c, Training__r.Name FROM Application__c` も実行してみる

**SOSL**（Salesforce Object Search Language）は、**複数のオブジェクトをまとめて文字で検索する**言語です。画面上部の検索窓と同じ仕組みです。

```apex
List<List<SObject>> results = [
    FIND 'Excel' IN NAME FIELDS
    RETURNING Training__c(Id, Name), Application__c(Id, Name)
];
List<Training__c> foundTrainings = (List<Training__c>) results[0];
List<Application__c> foundApps = (List<Application__c>) results[1];
System.debug('研修：' + foundTrainings.size() + ' 件、申込：' + foundApps.size() + ' 件');
```

| | SOQL | SOSL |
|---|---|---|
| 検索する範囲 | 1つのオブジェクト（と、その親・子） | 複数のオブジェクトをまとめて |
| 条件 | 項目の値で正確に絞り込む | 文字（キーワード）で探す |
| 使いどころ | ほとんどの処理 | 「キーワードで探す」画面 |

> SOSL は検索用の索引を使うため、登録した直後のレコードはすぐには見つからないことがあります。

SOQL・SOSL の詳しい書き方は、公式の [SOQL and SOSL Reference](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/) で確認できます。

---

## 【10:30-12:00】 セクション2: DML・ガバナ制限・トリガー

### 2.1 DML（10:30-10:50）

**DML**（Data Manipulation Language）は、データを登録・更新・削除する命令です。

| 命令 | 意味 |
|---|---|
| `insert` | 登録する |
| `update` | 更新する（Id が入っているレコードが対象） |
| `upsert` | あれば更新、なければ登録する |
| `delete` | 削除する（ごみ箱に入る） |
| `undelete` | ごみ箱から元に戻す |

!!! handson "ハンズオン：匿名実行でデータを登録・更新・削除する"
    1. 匿名実行のウィンドウで、下のコードを実行する
    2. ログで、作成した研修の ID と、申込の件数が出ていることを確認する
    3. 「研修申込管理」アプリで「Apex 入門研修」を開き、申込が3件あり、申込状態が **受付** になっていることを確認する（#8 のフローが動いている）

```apex
// 研修を1件登録する
Training__c training = new Training__c(
    Name = 'Apex 入門研修',
    Date__c = Date.today().addDays(30),
    Deadline__c = Date.today().addDays(20),
    Capacity__c = 5,
    Status__c = '募集中'
);
insert training;
System.debug('作成した研修の ID：' + training.Id);

// 申込を3件まとめて登録する（リストを1回の insert で）
List<Application__c> apps = new List<Application__c>();
for (Integer i = 1; i <= 3; i++) {
    apps.add(new Application__c(
        Training__c = training.Id,
        Name = 'テスト受講者' + i,
        Email__c = 'test' + i + '@example.com'
    ));
}
insert apps;
System.debug('登録した申込：' + apps.size() + ' 件');

// 1件目の申込に出席を付ける
apps[0].Attended__c = true;
update apps[0];

// 3件目の申込を削除する
delete apps[2];
System.debug('完了');
```

#### エラーになったときの動き

`insert` などは、1件でもエラーがあると**すべてが取り消され**、例外（エラー）が発生します。
一部が失敗しても残りを保存したいときは、`Database` クラスのメソッドを使います。

```apex
Training__c training = [SELECT Id FROM Training__c WHERE Name = 'Apex 入門研修' LIMIT 1];

List<Application__c> apps = new List<Application__c>{
    new Application__c(Training__c = training.Id, Name = '正しい申込', Email__c = 'ok@example.com'),
    new Application__c(Training__c = training.Id, Name = 'メールなし')   // メールは必須なのでエラー
};

// 第2引数の false：一部が失敗しても、成功したものは保存する
List<Database.SaveResult> results = Database.insert(apps, false);
for (Integer i = 0; i < results.size(); i++) {
    if (results[i].isSuccess()) {
        System.debug(apps[i].Name + '：成功');
    } else {
        System.debug(apps[i].Name + '：失敗　' + results[i].getErrors()[0].getMessage());
    }
}
```

#### 例外を受け止める（try-catch）

```apex
try {
    insert new Application__c(Name = '研修なしの申込', Email__c = 'x@example.com');  // 研修は必須
    System.debug('ここは実行されない');
} catch (DmlException e) {
    System.debug('保存できませんでした：' + e.getDmlMessage(0));
}
```

`try { … }` の中でエラーが起きると、残りの処理を飛ばして `catch { … }` に移ります。`catch` で受け止めないと、処理全体が止まり、それまでの変更はすべて取り消されます。

### 2.2 ガバナ制限（10:50-11:15）

Salesforce は、1つのサーバーを多くの会社で共有しています（マルチテナント）。1つの会社の処理がサーバーを使いすぎないように、**1回の処理（トランザクション）で使える量に上限**があります。これを **ガバナ制限** と言います。

主な上限（同期処理の場合）：

| 項目 | 上限 |
|---|---|
| SOQL の発行回数 | 100回 |
| SOQL で取得できるレコードの合計 | 50,000件 |
| DML の発行回数 | 150回 |
| DML で処理できるレコードの合計 | 10,000件 |
| CPU の使用時間 | 10,000ミリ秒（10秒） |

上限の最新の値は、公式の [Execution Governors and Limits](https://developer.salesforce.com/docs/atlas.en-us.salesforce_app_limits_cheatsheet.meta/salesforce_app_limits_cheatsheet/salesforce_app_limits_platform_apexgov.htm) で確認してください。

上限を超えると、`System.LimitException` という**受け止められない例外**が発生し、処理全体が取り消されます。

!!! handson "ハンズオン：ガバナ制限に引っかかるコードを実行する"
    1. 匿名実行で、下の「悪い例」を実行する
    2. 実行に失敗し、ログに `System.LimitException: Too many SOQL queries: 101` が出ることを確認する
    3. 次に「良い例」を実行し、成功することを確認する

```apex
// 悪い例：ループの中で SOQL を発行している（101回目でエラーになる）
for (Integer i = 1; i <= 101; i++) {
    Integer n = [SELECT COUNT() FROM Application__c];
    System.debug(i + '回目：' + n + ' 件　（使った SOQL の回数：' + Limits.getQueries() + '）');
}
```

```apex
// 良い例：SOQL は1回だけ。結果をマップに入れて、ループの中ではマップから取り出す
Map<Id, Integer> countByTraining = new Map<Id, Integer>();
for (AggregateResult ar : [
    SELECT Training__c trainingId, COUNT(Id) cnt
    FROM Application__c
    GROUP BY Training__c
]) {
    countByTraining.put((Id) ar.get('trainingId'), (Integer) ar.get('cnt'));
}

for (Training__c t : [SELECT Id, Name FROM Training__c]) {
    Integer n = countByTraining.containsKey(t.Id) ? countByTraining.get(t.Id) : 0;
    System.debug(t.Name + '：' + n + ' 件');
}
System.debug('使った SOQL の回数：' + Limits.getQueries() + ' ／ 上限：' + Limits.getLimitQueries());
```

> `条件 ? 値1 : 値2` は、条件が真なら値1、偽なら値2 になる書き方です（三項演算子）。

**ガバナ制限を守るための鉄則**

1. **ループの中で SOQL・DML を書かない**
2. 必要なデータは**最初にまとめて1回で取得**し、マップに入れておく
3. 更新するレコードは**リストにためて、最後に1回で DML** する

この「何件のデータが来ても、SOQL・DML の回数が増えないように書く」ことを **バルク化**（一括処理化）と言います。

### 2.3 トリガーの基本（11:15-11:40）

**トリガー**は、レコードが保存される前後に自動で動く Apex です。#8 のレコードトリガーフローと同じ役割を、プログラムで書くものです。

```apex
trigger トリガー名 on オブジェクト (イベント, イベント, …) {
    // 処理
}
```

| イベント | 動くタイミング | 主な用途 |
|---|---|---|
| `before insert`、`before update` | 保存の**前** | 入力のチェック（エラーにする）、そのレコード自身の項目の値を変える |
| `after insert`、`after update` | 保存の**後** | **ほかのレコード**の作成・更新（保存後なので ID が決まっている） |
| `before delete`、`after delete` | 削除の前・後 | 削除のチェック、削除に合わせた集計 |
| `after undelete` | ごみ箱から戻した後 | 元に戻したことに合わせた集計 |

トリガーの中で使える変数（トリガーコンテキスト変数）：

| 変数 | 内容 |
|---|---|
| `Trigger.new` | 保存しようとしている新しい値のリスト（insert・update・undelete） |
| `Trigger.old` | 変更前の値のリスト（update・delete） |
| `Trigger.newMap`、`Trigger.oldMap` | ID をキーにしたマップ（`Trigger.newMap` は before insert では使えない） |
| `Trigger.isBefore`、`Trigger.isAfter` | 保存の前か後か |
| `Trigger.isInsert`、`Trigger.isUpdate`、`Trigger.isDelete`、`Trigger.isUndelete` | どの操作か |

**トリガーには、1回に最大200件のレコードがまとめて渡されます。** 画面から1件ずつ保存したときは1件ですが、データの一括登録（#11）や Apex からの登録では、200件ずつまとめて来ます。だから、**トリガーは必ずバルク化して書きます**。

!!! handson "ハンズオン：最初のトリガーを作る"
    1. 開発者コンソールの **File** → **New** → **Apex Trigger** をクリックする
    2. Name に `ApplicationTrigger`、sObject に **Application__c** を選んで **Submit**
    3. 中身をすべて消して、下のコードを貼り付けて保存する
    4. 「研修申込管理」アプリで、「Apex 入門研修」に申込を1件作る（申込状態は空のまま）
    5. 開発者コンソールの下の **Logs** タブに新しいログが出るので、ダブルクリックして開き、**Debug Only** で確認する
    6. ログに「申込状態：受付」と出ていることを確認する

```apex
trigger ApplicationTrigger on Application__c (before insert) {
    System.debug('before insert：' + Trigger.new.size() + ' 件');
    for (Application__c app : Trigger.new) {
        System.debug(app.Name + '　申込状態：' + app.Status__c);
    }
}
```

申込状態を空のまま保存したのに、トリガーの中では「受付」になっています。これは、**#8 で作った保存前のフローが、before トリガーより先に動いた**からです。

### 2.4 実行順序とハンドラークラス（11:40-12:00）

#### 保存するときの実行順序（主なもの）

レコードを保存すると、Salesforce は決まった順番で処理を行います。

```mermaid
flowchart TB
  A["1. 保存前のレコードトリガーフロー（#8 の「申込の初期設定」）"] --> B["2. before トリガー（定員のチェック）"]
  B --> C["3. 入力規則（#8 の締切・中止のチェック）"]
  C --> D["4. データベースに保存（まだ確定しない）"]
  D --> E["5. after トリガー（申込数の集計。課題）"]
  E --> F["6. 保存後のレコードトリガーフロー（#8 課題のアンケート依頼 など）"]
  F --> G["7. 確定（コミット）"]
```

実際の順番はもっと細かく決まっています。公式の [Triggers and Order of Execution](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_triggers_order_of_execution.htm) で確認してください。途中のどこかでエラーになると、**それまでの変更はすべて取り消されます**。

#### トリガーとハンドラークラスに分ける

トリガーに処理を直接書くこともできますが、実務では次のように分けます。

```mermaid
flowchart LR
  T["ApplicationTrigger<br>（トリガー）<br>いつ動くかだけを書く"] --> H["ApplicationTriggerHandler<br>（ハンドラークラス）<br>何をするかを書く"]
  H --> Q["SOQL・DML"]
```

| ルール | 理由 |
|---|---|
| **1つのオブジェクトにトリガーは1つ** | 同じオブジェクトに複数のトリガーがあると、どの順番で動くか決められない |
| **トリガーには、イベントの振り分けだけを書く** | トリガーは短く保ち、処理はクラスのメソッドに書く |
| **処理はハンドラークラスのメソッドに書く** | メソッドごとにテストしやすく、ほかの場所からも呼び出せる |

---

## 【13:00-14:30】 セクション3: 定員を超える申込を拒否するトリガー

### 3.1 処理の設計（13:00-13:20）

#### 要件

- 申込を保存するとき、その研修の申込の件数（キャンセルを除く）が定員を超えるなら、保存させない
- 定員が空の研修は、件数を制限しない
- 1回の保存で、同じ研修に複数の申込が来ることもある（一括登録）
- 「キャンセル」から「受付」に戻すときも、定員のチェックをする

#### 処理の流れ（バルク化した形）

```mermaid
flowchart TB
  S["Trigger.new（最大200件）"] --> A["① チェックが必要な申込を、研修ごとに分ける<br>（キャンセルのもの、もともと数えられているものは除く）"]
  A --> B["② 対象の研修の定員を、SOQL 1回で取得"]
  B --> C["③ 対象の研修の今の申込数を、SOQL 1回で集計"]
  C --> D["④ 研修ごとに、申込を1件ずつ数えて、定員を超えたものに addError"]
```

SOQL は、何件の申込が来ても **2回だけ** です。

#### 設計のポイント

| ポイント | 内容 |
|---|---|
| before トリガーで行う | 保存の前にエラーにすれば、データベースに書き込まれない |
| `addError` でエラーにする | `レコード.addError('メッセージ')` で、そのレコードだけを保存させない。画面にはメッセージが表示される |
| 申込状態は書き換えない | 申込状態はフローの担当。トリガーは**チェックだけ**を行う |
| `without sharing` にする | 定員のチェックでは、操作した人に見えない申込も含めて、**全件を数える必要がある**。そのため、このクラスには共有設定を適用しない |

> **with sharing と without sharing**：`with sharing` のクラスでは、SOQL で取得できるのは実行した人が見られるレコードだけになります。セキュリティのため、**クラスは `with sharing` を基本**にし、全件の集計のように理由があるときだけ `without sharing` を使います。その理由はコメントに書いておきます。

### 3.2 ハンズオン：ハンドラークラスを作る（13:20-13:50）

!!! handson "ハンズオン：ApplicationTriggerHandler を作る"
    1. 開発者コンソールの **File** → **New** → **Apex Class** で、名前 `ApplicationTriggerHandler` のクラスを作る
    2. 中身をすべて消して、下のコードを貼り付けて保存する
    3. **Problems** タブにエラーが出ていないことを確認する

```apex
/**
 * 申込（Application__c）のトリガーの処理をまとめたクラス。
 * 定員のチェックでは、操作した人が見られない申込も含めて全件を数える必要があるため、
 * without sharing にしている。
 */
public without sharing class ApplicationTriggerHandler {

    public static final String STATUS_CANCEL = 'キャンセル';

    /**
     * 定員を超える申込をエラーにする（before insert / before update）
     * @param newList 保存しようとしている申込（Trigger.new）
     * @param oldMap  変更前の申込（Trigger.oldMap）。insert のときは null
     */
    public static void checkCapacity(List<Application__c> newList, Map<Id, Application__c> oldMap) {

        // ① チェックが必要な申込を、研修ごとに分ける
        Map<Id, List<Application__c>> targetsByTraining = new Map<Id, List<Application__c>>();
        for (Application__c app : newList) {
            // キャンセルの申込は数えない。研修が空の申込は、Salesforce の必須チェックに任せる
            if (app.Status__c == STATUS_CANCEL || app.Training__c == null) {
                continue;
            }
            // 更新のときは、キャンセルから戻したものだけが対象
            // （それ以外は、すでにデータベースで数えられている）
            if (oldMap != null) {
                Application__c oldApp = oldMap.get(app.Id);
                if (oldApp.Status__c != STATUS_CANCEL) {
                    continue;
                }
            }
            if (!targetsByTraining.containsKey(app.Training__c)) {
                targetsByTraining.put(app.Training__c, new List<Application__c>());
            }
            targetsByTraining.get(app.Training__c).add(app);
        }

        if (targetsByTraining.isEmpty()) {
            return;
        }

        // ② 対象の研修の定員を取得する（SOQL 1回）
        Map<Id, Training__c> trainings = new Map<Id, Training__c>([
            SELECT Id, Capacity__c
            FROM Training__c
            WHERE Id IN :targetsByTraining.keySet()
        ]);

        // ③ 対象の研修の、今の申込数（キャンセルを除く）を集計する（SOQL 1回）
        Map<Id, Integer> currentCounts = new Map<Id, Integer>();
        for (AggregateResult ar : [
            SELECT Training__c trainingId, COUNT(Id) cnt
            FROM Application__c
            WHERE Training__c IN :targetsByTraining.keySet()
              AND Status__c != :STATUS_CANCEL
            GROUP BY Training__c
        ]) {
            currentCounts.put((Id) ar.get('trainingId'), (Integer) ar.get('cnt'));
        }

        // ④ 研修ごとに1件ずつ数えて、定員を超えたものをエラーにする
        for (Id trainingId : targetsByTraining.keySet()) {
            Training__c training = trainings.get(trainingId);
            if (training.Capacity__c == null) {
                continue;   // 定員が空の研修は制限しない
            }
            Integer currentCount = currentCounts.containsKey(trainingId) ? currentCounts.get(trainingId) : 0;
            for (Application__c app : targetsByTraining.get(trainingId)) {
                if (currentCount + 1 > training.Capacity__c) {
                    app.addError('定員（' + training.Capacity__c.intValue() + '名）に達しているため、申し込めません。');
                } else {
                    currentCount++;
                }
            }
        }
    }
}
```

コードの読み方：

| 部分 | 説明 |
|---|---|
| `public static final String STATUS_CANCEL` | `final` は「あとから変えない値（定数）」。同じ文字列を何度も書かずに済み、打ち間違いを防げる |
| `continue;` | for の残りを飛ばして、次の1件に進む |
| `Map<Id, List<Application__c>>` | 研修の ID → その研修への申込のリスト |
| `new Map<Id, Training__c>([SELECT …])` | SOQL の結果を、ID をキーにしたマップにする書き方 |
| `WHERE Id IN :targetsByTraining.keySet()` | 対象の研修の ID をまとめて条件にする（1回の SOQL で済む） |
| `Status__c != :STATUS_CANCEL` | キャンセル以外。SOQL の `!=` は、**値が空（null）のレコードも含む**（フローを有効にしていない組織でも、空の申込を数えられる） |
| `currentCount + 1 > training.Capacity__c` | この申込を入れると定員を超えるか |

> 更新のとき、データベースの中の申込状態はまだ「キャンセル」のままです（before トリガーは保存の前に動くため）。だから、③の集計にはこの申込は含まれず、二重に数えることはありません。

### 3.3 ハンズオン：トリガーを書き換える（13:50-14:00）

2.3 で作った `ApplicationTrigger` を、ハンドラークラスを呼び出す形に書き換えます。

!!! handson "ハンズオン：ApplicationTrigger を書き換える"
    1. 開発者コンソールの **File** → **Open** で、Entity Type **Triggers** から `ApplicationTrigger` を開く
    2. 中身をすべて消して、下のコードを貼り付けて保存する

```apex
trigger ApplicationTrigger on Application__c (before insert, before update) {
    if (Trigger.isBefore) {
        if (Trigger.isInsert) {
            ApplicationTriggerHandler.checkCapacity(Trigger.new, null);
        } else if (Trigger.isUpdate) {
            ApplicationTriggerHandler.checkCapacity(Trigger.new, Trigger.oldMap);
        }
    }
}
```

トリガーには「いつ、どのメソッドを呼ぶか」だけを書いています。課題で after のイベントを足すときも、この形のまま広げます。

### 3.4 ハンズオン：動作を確かめる（14:00-14:30）

#### 画面で確かめる

!!! handson "ハンズオン：画面で定員のチェックを確かめる"
    1. 研修を1件作る：研修名 `定員テスト研修`、開催日 1か月後、申込締切日 3週間後、定員 `2`、状態 `募集中`
    2. この研修に申込を2件作る（どちらも保存できる）
    3. 3件目の申込を作ろうとして、「定員（2名）に達しているため、申し込めません。」と表示されることを確認する
    4. 1件目の申込の申込状態を **キャンセル** にして保存する
    5. 3件目の申込を作り直し、今度は保存できることを確認する
    6. キャンセルした1件目を **受付** に戻そうとして、定員のエラーが出ることを確認する

#### 一括登録で確かめる

画面からは1件ずつしか保存できないので、一括の動きは匿名実行で確かめます。

```apex
// 定員3名の研修に、5件の申込を一度に登録する
Training__c training = new Training__c(
    Name = '一括テスト研修',
    Date__c = Date.today().addDays(30),
    Deadline__c = Date.today().addDays(20),
    Capacity__c = 3,
    Status__c = '募集中'
);
insert training;

List<Application__c> apps = new List<Application__c>();
for (Integer i = 1; i <= 5; i++) {
    apps.add(new Application__c(
        Training__c = training.Id,
        Name = '一括受講者' + i,
        Email__c = 'bulk' + i + '@example.com'
    ));
}

List<Database.SaveResult> results = Database.insert(apps, false);
for (Integer i = 0; i < results.size(); i++) {
    if (results[i].isSuccess()) {
        System.debug(apps[i].Name + '：成功');
    } else {
        System.debug(apps[i].Name + '：失敗　' + results[i].getErrors()[0].getMessage());
    }
}
System.debug('使った SOQL の回数：' + Limits.getQueries());
```

ログで、1〜3件目が成功、4〜5件目が「定員（3名）に達しているため」で失敗していることを確認します。

> `Database.insert(apps, false)` で一部が失敗したとき、Salesforce は成功したレコードだけでもう一度保存をやり直します。そのため、トリガーが2回動いたようなログになることがあります。トリガーは何度動いても同じ結果になるように書いておく必要があり、今回のコードはそうなっています。

---

## 【14:30-16:00】 セクション4: テストクラス

### 4.1 テストクラスの考え方（14:30-14:45）

Apex には、**テストのためのクラス（テストクラス）** を書く仕組みが組み込まれています。

| ルール | 内容 |
|---|---|
| 本番の組織に移すには、テストが必要 | 組織全体の Apex の行の **75%以上** がテストで実行され、すべてのテストが成功すること。トリガーは1行以上実行されること |
| テストのデータは、テストの中で作る | テストからは、組織の既存のデータは見えない（初期設定）。テストで作ったデータは、テストが終わると消える |
| 結果を確かめる | 「実行できた」だけでなく、**アサーション**（期待した値になっているかの確認）を書く |

> **カバレッジ（コードカバレッジ）** は「テストで実行された行の割合」です。75%は**最低限の条件**であり、目的ではありません。大事なのは、正しい場合・エラーになる場合・一括の場合など、**業務上の条件を確かめること**です。実務では、80〜90%以上を目標にするチームが多くあります。

テストクラスの形：

```apex
@isTest
private class 〇〇Test {

    @isTest
    static void テストの名前() {
        // 1. 準備：テストデータを作る
        // 2. 実行：Test.startTest() と Test.stopTest() の間で、確かめたい処理を動かす
        // 3. 確認：Assert クラスで、結果が期待どおりかを確かめる
    }
}
```

| 書き方 | 意味 |
|---|---|
| `@isTest`（クラスの前） | テストクラスであることを示す。テストクラスの行はカバレッジの計算に含まれない |
| `@isTest`（メソッドの前） | テストメソッドであることを示す |
| `Test.startTest()`、`Test.stopTest()` | この間の処理には、ガバナ制限が新しく数え直される。準備で使った SOQL の回数に影響されずに確かめられる |
| `Assert.areEqual(期待する値, 実際の値, メッセージ)` | 2つが等しいことを確かめる。違えばテストは失敗 |
| `Assert.isTrue(条件, メッセージ)`、`Assert.isFalse(…)` | 条件が真（偽）であることを確かめる |

> 以前からある `System.assertEquals(期待する値, 実際の値)` も使えます。新しく書くときは、何を確かめているかが読みやすい `Assert` クラスがおすすめです。詳しくは公式の [Assert Class](https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_System_Assert.htm) を参照してください。

### 4.2 ハンズオン：テストクラスを書く（14:45-15:25）

#### 練習：SeatHelper のテスト

まず、1.5 で作った `SeatHelper` のテストを書きます。

!!! handson "ハンズオン：SeatHelperTest を作る"
    1. **File** → **New** → **Apex Class** で、名前 `SeatHelperTest` のクラスを作る
    2. 中身をすべて消して、下のコードを貼り付けて保存する

```apex
@isTest
private class SeatHelperTest {

    @isTest
    static void seatLabel_returnsLabelByRemainingSeats() {
        Assert.areEqual('空きあり', SeatHelper.seatLabel(20, 5), '残り15席');
        Assert.areEqual('残りわずか', SeatHelper.seatLabel(20, 17), '残り3席');
        Assert.areEqual('満席', SeatHelper.seatLabel(20, 20), '残り0席');
        Assert.areEqual('満席', SeatHelper.seatLabel(20, 25), '定員を超えている');
        Assert.areEqual('定員なし', SeatHelper.seatLabel(null, 5), '定員が空');
    }

    @isTest
    static void remainingSeats_neverNegative() {
        Assert.areEqual(0, SeatHelper.remainingSeats(10, 12), '残りの席はマイナスにならない');
        Assert.isNull(SeatHelper.remainingSeats(null, 3), '定員が空なら null');
    }
}
```

#### 定員のチェックのテスト

確かめる条件を、先に表にします。**テストの観点を先に書き出す**のが、テストを書くときの基本です。

| No | 条件 | 期待する結果 |
|---|---|---|
| 1 | 定員3名の研修に3件申し込む | 3件とも保存される |
| 2 | 定員2名の研修に2件申し込んだあと、3件目を申し込む | 3件目はエラー（メッセージに「定員」を含む） |
| 3 | 定員150名の研修に、200件を一度に申し込む | 150件が成功、50件が失敗 |
| 4 | 定員が空の研修に5件申し込む | 5件とも保存される |
| 5 | 定員1名の研修で、申込をキャンセルしたあと別の人が申し込む | 保存される（キャンセルは数えない） |
| 6 | No.5 のあと、キャンセルした申込を受付に戻す | エラー（定員を超える） |

!!! handson "ハンズオン：ApplicationTriggerHandlerTest を作る"
    1. **File** → **New** → **Apex Class** で、名前 `ApplicationTriggerHandlerTest` のクラスを作る
    2. 中身をすべて消して、下のコードを貼り付けて保存する

```apex
@isTest
private class ApplicationTriggerHandlerTest {

    // テスト用の研修を登録する。申込締切日は未来にする（#8 の入力規則でエラーにならないように）
    private static Training__c createTraining(String name, Integer capacity) {
        Training__c training = new Training__c(
            Name = name,
            Date__c = Date.today().addDays(30),
            Deadline__c = Date.today().addDays(20),
            Capacity__c = capacity,
            Status__c = '募集中'
        );
        insert training;
        return training;
    }

    // テスト用の申込を、保存せずに作って返す
    private static List<Application__c> buildApplications(Id trainingId, Integer count) {
        List<Application__c> apps = new List<Application__c>();
        for (Integer i = 1; i <= count; i++) {
            apps.add(new Application__c(
                Training__c = trainingId,
                Name = 'テスト受講者' + i,
                Email__c = 'attendee' + i + '@example.com'
            ));
        }
        return apps;
    }

    // No.1 定員ちょうどまでは保存できる
    @isTest
    static void insertWithinCapacity_succeeds() {
        Training__c training = createTraining('定員3名の研修', 3);

        Test.startTest();
        insert buildApplications(training.Id, 3);
        Test.stopTest();

        Integer saved = [SELECT COUNT() FROM Application__c WHERE Training__c = :training.Id];
        Assert.areEqual(3, saved, '定員ちょうどの3件は保存される');
    }

    // No.2 定員を超える申込はエラーになる
    @isTest
    static void insertOverCapacity_isRejected() {
        Training__c training = createTraining('定員2名の研修', 2);
        insert buildApplications(training.Id, 2);
        Application__c extra = new Application__c(
            Training__c = training.Id,
            Name = '3人目の受講者',
            Email__c = 'third@example.com'
        );

        Test.startTest();
        Database.SaveResult result = Database.insert(extra, false);
        Test.stopTest();

        Assert.isFalse(result.isSuccess(), '3件目は保存されない');
        Assert.isTrue(result.getErrors()[0].getMessage().contains('定員'), 'エラーメッセージに「定員」を含む');
    }

    // No.3 一括登録でも、定員までしか保存されない
    @isTest
    static void bulkInsert_acceptsOnlyUpToCapacity() {
        Training__c training = createTraining('一括登録の研修', 150);

        Test.startTest();
        List<Database.SaveResult> results = Database.insert(buildApplications(training.Id, 200), false);
        Test.stopTest();

        Integer successCount = 0;
        Integer failureCount = 0;
        for (Database.SaveResult result : results) {
            if (result.isSuccess()) {
                successCount++;
            } else {
                failureCount++;
            }
        }
        Assert.areEqual(150, successCount, '定員の150件だけ成功する');
        Assert.areEqual(50, failureCount, '超えた50件は失敗する');
    }

    // No.4 定員が空なら制限しない
    @isTest
    static void noCapacity_acceptsAll() {
        Training__c training = createTraining('定員なしの研修', null);

        Test.startTest();
        insert buildApplications(training.Id, 5);
        Test.stopTest();

        Integer saved = [SELECT COUNT() FROM Application__c WHERE Training__c = :training.Id];
        Assert.areEqual(5, saved, '定員が空なら全件保存される');
    }

    // No.5・No.6 キャンセルは数えない。キャンセルから戻すときはチェックする
    @isTest
    static void cancelAndRestore_isCheckedAgain() {
        Training__c training = createTraining('定員1名の研修', 1);
        Application__c first = buildApplications(training.Id, 1)[0];
        insert first;

        first.Status__c = 'キャンセル';
        update first;

        Application__c second = new Application__c(
            Training__c = training.Id,
            Name = '2人目の受講者',
            Email__c = 'second@example.com'
        );
        insert second;   // キャンセルは数えないので保存できる

        first.Status__c = '受付';

        Test.startTest();
        Database.SaveResult result = Database.update(first, false);
        Test.stopTest();

        Assert.isFalse(result.isSuccess(), 'キャンセルから戻すと定員を超えるのでエラー');
    }
}
```

> テストの中でも、#8 で作った**入力規則とフローは動きます**。テストデータの申込締切日を未来にしているのはそのためです。テストが入力規則のエラーで失敗したときは、テストデータが業務のルールに合っているかを確認します。

### 4.3 ハンズオン：テストを実行してカバレッジを確認する（15:25-15:45）

!!! handson "ハンズオン：テストを実行する"
    1. 開発者コンソールの **Test** → **New Run** をクリックする
    2. 左の一覧で `ApplicationTriggerHandlerTest` と `SeatHelperTest` を選び、**Add Selected** → **Run**
    3. 下の **Tests** タブで、すべてのテストに緑のチェックが付くことを確認する。赤い印のテストは、ダブルクリック（または展開）して失敗の理由を読む
    4. 右下の **Overall Code Coverage** で、`ApplicationTriggerHandler`、`ApplicationTrigger`、`SeatHelper` の割合を確認する
    5. 開発者コンソールで `ApplicationTriggerHandler` を開き、上の **Code Coverage** の選択肢から結果を選ぶ。テストで実行された行は青、実行されなかった行は赤で表示される

> テストは、設定 → クイック検索「Apex テスト実行」→ **Apex テスト実行** → **テストを選択** からも実行できます。開発者コンソールが使えないときはこちらを使ってください。

**テストが失敗したとき**の確認の順番：

| 確認すること | よくある原因 |
|---|---|
| エラーメッセージ | `FIELD_CUSTOM_VALIDATION_EXCEPTION`：入力規則に引っかかった（締切日が過去 など）。`REQUIRED_FIELD_MISSING`：必須項目が足りない |
| どのアサーションで失敗したか | 期待する値と実際の値が違う。メッセージ（第3引数）を書いておくと、どれが失敗したかすぐわかる |
| 項目の API 参照名 | `Variable does not exist` などのエラーは、#8 で作った項目の名前の違いが原因のことが多い |

### 4.4 リリースとカバレッジ（15:45-16:00）

今回は Developer Edition の組織で直接コードを書きましたが、実務では次のように進めます。

```mermaid
flowchart LR
  D["開発用の組織<br>（Sandbox・Developer Edition など）<br>コードとテストを書く"] --> T["テスト用の組織<br>（Sandbox）<br>結合テスト・受入テスト"]
  T --> P["本番の組織<br>リリース時にテストが実行され<br>75%未満や失敗があれば止まる"]
```

- 本番の組織では、開発者コンソールで Apex を直接書き換えることはできません。開発用の組織で作り、テストを通してからリリース（デプロイ）します。デプロイの方法は #11 で学びます
- リリースのときに**すべてのテストが成功し、カバレッジの条件を満たしている**必要があります。テストクラスはリリースの「通行証」でもあります

!!! paid "参考：Sandbox"
    Sandbox は、本番の組織をコピーして作る開発・テスト用の組織です。有料の組織（Enterprise Edition など）に付いてくる機能のため、この研修では扱わず、Developer Edition で代わりに練習します。

---

## 【16:00-18:00】 課題

### 課題1: 申込数と出席率を集計して研修に書き込むトリガー（60分）

研修のページで、申込の状況がひと目でわかるようにします。次の仕様で、申込のトリガーに処理を追加してください。

**準備**：研修オブジェクトに、次の項目を追加します。

| データ型 | 表示ラベル | 項目名 | 設定 |
|---|---|---|---|
| パーセント | 出席率 | `Attendance_Rate` | 長さ 3、小数点の位置 1 |

追加したら、#8 と同じように、研修のページレイアウトに置いて **読み取り専用** にし、権限セット「研修_管理者」に **参照** の権限を付けてください（API 参照名は `Attendance_Rate__c`）。

**仕様**

- 研修の **申込数（Application_Count__c）** ＝ その研修の申込のうち、申込状態が「キャンセル」でないものの件数
- 研修の **出席率（Attendance_Rate__c）** ＝ 上の申込のうち、出席にチェックがあるものの割合（%、小数第1位で四捨五入）。申込が0件なら 0
- 申込の **登録・更新・削除・ごみ箱からの復元** のたびに、関係する研修の値を計算し直す
- 更新のときは、**申込状態・出席・研修** のどれかが変わったときだけ計算し直す
- バルク化すること（SOQL・DML をループの中に書かない）
- フローが担当する申込の項目（申込状態・出席）は書き換えない

<details markdown>
<summary>解答例</summary>

**ApplicationTriggerHandler に追加するメソッド**

3.2 で作った `ApplicationTriggerHandler` の `checkCapacity` メソッドはそのまま残し、クラスの最後の `}` の**直前**に、次の2つのメソッドを貼り付けて保存します（クラスの先頭のコメントも「定員のチェックと申込数の集計では、全件を数える必要があるため without sharing にしている」と直しておきます）。

```apex
    /**
     * 申込数と出席率を計算し直す対象の研修を集めて、計算する
     * （after insert / after update / after delete / after undelete）
     * @param records insert・undelete・update は Trigger.new、delete は Trigger.old
     * @param oldMap  update のときだけ Trigger.oldMap。それ以外は null
     */
    public static void updateTrainingSummary(List<Application__c> records, Map<Id, Application__c> oldMap) {
        Set<Id> trainingIds = new Set<Id>();
        for (Application__c app : records) {
            if (oldMap == null) {
                // 登録・削除・復元は、必ず計算し直す
                trainingIds.add(app.Training__c);
                continue;
            }
            Application__c oldApp = oldMap.get(app.Id);
            Boolean changed = app.Status__c != oldApp.Status__c
                || app.Attended__c != oldApp.Attended__c
                || app.Training__c != oldApp.Training__c;
            if (changed) {
                trainingIds.add(app.Training__c);
                trainingIds.add(oldApp.Training__c);   // 研修が付け替えられたときは、元の研修も
            }
        }
        recalculate(trainingIds);
    }

    /**
     * 指定された研修の申込数と出席率を計算して、研修に書き込む
     */
    public static void recalculate(Set<Id> trainingIds) {
        trainingIds.remove(null);
        if (trainingIds.isEmpty()) {
            return;
        }

        // 研修ごとの件数を 0 で用意しておく（申込が0件になった研修も 0 に戻すため）
        Map<Id, Integer> totalCounts = new Map<Id, Integer>();
        Map<Id, Integer> attendedCounts = new Map<Id, Integer>();
        for (Id trainingId : trainingIds) {
            totalCounts.put(trainingId, 0);
            attendedCounts.put(trainingId, 0);
        }

        // 対象の研修の申込を1回の SOQL で取得して数える
        for (Application__c app : [
            SELECT Training__c, Attended__c
            FROM Application__c
            WHERE Training__c IN :trainingIds
              AND Status__c != :STATUS_CANCEL
        ]) {
            totalCounts.put(app.Training__c, totalCounts.get(app.Training__c) + 1);
            if (app.Attended__c) {
                attendedCounts.put(app.Training__c, attendedCounts.get(app.Training__c) + 1);
            }
        }

        // 更新する研修をリストにためて、最後に1回で update する
        List<Training__c> trainingsToUpdate = new List<Training__c>();
        for (Id trainingId : trainingIds) {
            Integer total = totalCounts.get(trainingId);
            Integer attended = attendedCounts.get(trainingId);
            Decimal rate = 0;
            if (total > 0) {
                rate = (Decimal.valueOf(attended) * 100 / total).setScale(1, System.RoundingMode.HALF_UP);
            }
            trainingsToUpdate.add(new Training__c(
                Id = trainingId,
                Application_Count__c = total,
                Attendance_Rate__c = rate
            ));
        }
        update trainingsToUpdate;
    }
```

**ApplicationTrigger（全体）**

```apex
trigger ApplicationTrigger on Application__c (
    before insert, before update,
    after insert, after update, after delete, after undelete
) {
    if (Trigger.isBefore) {
        if (Trigger.isInsert) {
            ApplicationTriggerHandler.checkCapacity(Trigger.new, null);
        } else if (Trigger.isUpdate) {
            ApplicationTriggerHandler.checkCapacity(Trigger.new, Trigger.oldMap);
        }
    } else if (Trigger.isAfter) {
        if (Trigger.isInsert || Trigger.isUndelete) {
            ApplicationTriggerHandler.updateTrainingSummary(Trigger.new, null);
        } else if (Trigger.isUpdate) {
            ApplicationTriggerHandler.updateTrainingSummary(Trigger.new, Trigger.oldMap);
        } else if (Trigger.isDelete) {
            ApplicationTriggerHandler.updateTrainingSummary(Trigger.old, null);
        }
    }
}
```

**設計のポイント**

| ポイント | 説明 |
|---|---|
| after トリガーで行う | 研修（ほかのレコード）を更新するので、申込の保存が終わったあとに行う。削除・復元も after で数え直す |
| 足し引きせず、毎回数え直す | 「1件増えたら +1」のように足し引きすると、エラーや一括処理でずれたときに直らない。毎回 SOQL で数え直せば、いつも正しい値になる |
| 申込が0件の研修も更新する | 最初に 0 を入れたマップを用意しているので、最後の1件を削除したときも 0 に戻る |
| 申込の項目は書き換えない | 申込状態・出席はフローの担当。トリガーは研修の項目だけを書き換えるので、フローと競合しない |
| ループの中に SOQL・DML がない | SOQL 1回、DML 1回。200件の申込が来ても回数は変わらない |
| パーセントの値 | パーセント項目には、50% なら `50` を入れる（`0.5` ではない） |

**確かめ方**

1. 定員10名の研修に申込を3件作る → 研修の申込数が `3`、出席率が `0%` になる
2. 1件に出席を付ける → 出席率が `33.3%` になる
3. 出席を付けた申込をキャンセルにする → フローで出席が外れ、申込数 `2`、出席率 `0%` になる
4. 申込を1件削除する → 申込数 `1` になる。ごみ箱から戻すと `2` に戻る

> 主従関係なので、申込数は **積み上げ集計項目**（COUNT）でも、出席の件数は条件付きの積み上げ集計と数式項目の組み合わせでも作れます。実務では、まず設定（積み上げ集計）で作れないかを検討し、条件が複雑な場合や、主従関係でない場合に Apex を使います。

</details>

### 課題2: テストクラスを書き、カバレッジを90%以上にする（40分）

`ApplicationTriggerHandlerTest` に、課題1の集計のテストを追加し、`ApplicationTriggerHandler` と `ApplicationTrigger` のカバレッジを **90%以上** にしてください。

テストの観点の例：登録・出席の更新・キャンセル・削除・復元・関係のない項目だけの更新・申込が0件になったとき。

<details markdown>
<summary>解答例</summary>

**ApplicationTriggerHandlerTest に追加するメソッド**

4.2 で作った `ApplicationTriggerHandlerTest` の既存のメソッド（定員のチェックのテスト）はそのまま残し、クラスの最後の `}` の**直前**に、次のメソッドを貼り付けて保存します。

```apex
    // 研修の集計の項目を取得し直す
    private static Training__c reloadTraining(Id trainingId) {
        return [
            SELECT Application_Count__c, Attendance_Rate__c
            FROM Training__c
            WHERE Id = :trainingId
        ];
    }

    // ===== 申込数・出席率の集計 =====

    @isTest
    static void summary_isCalculatedOnInsertAndAttendance() {
        Training__c training = createTraining('集計の研修', 10);
        List<Application__c> apps = buildApplications(training.Id, 3);

        Test.startTest();
        insert apps;
        apps[0].Attended__c = true;
        update apps[0];
        Test.stopTest();

        Training__c result = reloadTraining(training.Id);
        Assert.areEqual(3, result.Application_Count__c.intValue(), '申込数は3');
        Assert.isTrue(result.Attendance_Rate__c == 33.3, '出席率は33.3%（実際：' + result.Attendance_Rate__c + '）');
    }

    @isTest
    static void summary_excludesCancelled() {
        Training__c training = createTraining('キャンセルの研修', 10);
        List<Application__c> apps = buildApplications(training.Id, 3);
        insert apps;
        apps[0].Attended__c = true;
        update apps[0];

        Test.startTest();
        apps[0].Status__c = 'キャンセル';
        update apps[0];
        Test.stopTest();

        Training__c result = reloadTraining(training.Id);
        Assert.areEqual(2, result.Application_Count__c.intValue(), 'キャンセルは数えない');
        Assert.isTrue(result.Attendance_Rate__c == 0, '出席した人がキャンセルしたので出席率は0%');
    }

    @isTest
    static void summary_isRecalculatedOnDeleteAndUndelete() {
        Training__c training = createTraining('削除の研修', 10);
        List<Application__c> apps = buildApplications(training.Id, 2);
        insert apps;

        Test.startTest();
        delete apps[0];
        Assert.areEqual(1, reloadTraining(training.Id).Application_Count__c.intValue(), '削除すると1');
        undelete apps[0];
        Test.stopTest();

        Assert.areEqual(2, reloadTraining(training.Id).Application_Count__c.intValue(), '復元すると2');
    }

    @isTest
    static void summary_becomesZeroWhenAllDeleted() {
        Training__c training = createTraining('0件になる研修', 10);
        List<Application__c> apps = buildApplications(training.Id, 1);
        apps[0].Attended__c = true;
        insert apps;

        Test.startTest();
        delete apps;
        Test.stopTest();

        Training__c result = reloadTraining(training.Id);
        Assert.areEqual(0, result.Application_Count__c.intValue(), '申込数は0に戻る');
        Assert.isTrue(result.Attendance_Rate__c == 0, '申込が0件なら出席率は0%');
    }

    @isTest
    static void summary_isNotRecalculatedForUnrelatedChange() {
        Training__c training = createTraining('関係のない更新の研修', 10);
        List<Application__c> apps = buildApplications(training.Id, 2);
        insert apps;

        // 集計の値をわざと変えておき、関係のない更新で計算し直されないことを確かめる
        update new Training__c(Id = training.Id, Application_Count__c = 99);

        Test.startTest();
        apps[0].Email__c = 'changed@example.com';
        update apps[0];
        Test.stopTest();

        Assert.areEqual(99, reloadTraining(training.Id).Application_Count__c.intValue(), 'メールの変更では計算し直さない');
    }
```

**確認ポイント**

- [ ] すべてのテストが成功しているか
- [ ] `ApplicationTriggerHandler` と `ApplicationTrigger` のカバレッジが90%以上か（このテストでは、ほぼすべての行が実行される）
- [ ] 正常な場合だけでなく、エラーになる場合・一括の場合・0件になる場合を確かめているか
- [ ] アサーションに、何を確かめているかのメッセージを書いているか
- [ ] 数値の項目（Decimal）と整数の比較で、`intValue()` などで型をそろえているか

> テストデータの研修の申込数は、#8 で既定値 0 にしてありますが、テストの中で `update` で 99 を入れることができます。Apex のテストは、ページレイアウトの「読み取り専用」に関係なく項目を書き換えられるためです。

</details>

### 課題3: 振り返り（20分）

次の3つを書いてください。

1. 今回の内容で、一番大事だと思ったことを3行でまとめる
2. 課題1のトリガーを、ループの中に SOQL と DML を書く形で作ったとすると、200件の申込を一度に登録したときに何が起きるか。理由とあわせて書く
3. 申込数の集計を「Apex のトリガー」で作る場合と「積み上げ集計項目」で作る場合の良い点・悪い点を、それぞれ1つ以上書く

<details markdown>
<summary>解答例（2・3）</summary>

**2.** 200件の申込は1回のトリガーにまとめて渡されるため、ループの中の SOQL が200回発行され、101回目で `System.LimitException: Too many SOQL queries: 101` が発生する。受け止められない例外なので、200件すべての登録が取り消される。画面から1件ずつ保存するテストでは見つからず、データの一括登録のときに初めて発覚する。

**3.**

| 方法 | 良い点 | 悪い点 |
|---|---|---|
| Apex のトリガー | 出席率の計算や、複雑な条件でも作れる。参照関係でも使える | コードとテストの保守が必要。バグがあると値がずれる |
| 積み上げ集計項目 | 設定だけで作れ、テストも不要。値が常に正しい | 主従関係でしか使えない。条件や計算の自由度が低い |

</details>

---

## 実務でどう使われるか

| よくある作業 | この回の内容との関係 |
|---|---|
| アドオン開発 | 入力規則やフローでは足りない業務ルール（複数のレコードにまたがるチェック、集計、外部連携）を Apex で作る。トリガーとハンドラークラスに分け、バルク化して書くのが基本 |
| 改修 | 既存のトリガーに処理を足すときは、1つのオブジェクトに1つのトリガーの形を守り、ハンドラークラスにメソッドを追加する。フローと同じ項目を書き換えていないかを確認する |
| テスト | 単体テストはテストクラスで書く。正常・エラー・一括（200件）・境界（定員ちょうど）の観点で書く。リリースにはカバレッジ75%以上が必要 |
| 運用保守 | 「データの一括登録でエラーになった」という問い合わせは、ガバナ制限（ループの中の SOQL など）が原因のことが多い。デバッグログで SOQL の回数や例外を確認して切り分ける |
| データの調査 | 開発者コンソールのクエリエディタで SOQL を実行し、データの状態を確認する |

## スキルシートに書ける表現の例

> 研修で学んだ内容と、実務で経験した内容は区別して書きます。研修で学んだものは「（研修）」と書き添えるなど、読み手が区別できるようにしてください。

- Apex によるトリガー開発（トリガーとハンドラークラスの分離、ガバナ制限を考慮したバルク化）（研修）
- SOQL（リレーションの参照、集計関数）・DML（部分成功の処理を含む）によるデータの取得と更新（研修）
- Apex テストクラスの作成（テストデータの作成、Test.startTest／stopTest、Assert クラスによる検証、一括処理のテスト）とコードカバレッジ90%以上の達成（研修）
- 保存時の実行順序を踏まえた、フローと Apex の役割分担の設計（研修）

---

## 今回のまとめ

### 学習した内容

#### プログラミングの基礎（Apex）
- 変数と型（String、Integer、Decimal、Boolean、Date、Id、sObject）、null
- 条件分岐（if）、繰り返し（for）、コレクション（List、Set、Map）
- クラスとメソッド（public、static、with sharing／without sharing）

#### データの操作
- SOQL（WHERE、ORDER BY、LIMIT、バインド変数、親・子のリレーション、集計関数）と SOSL
- DML（insert、update、delete、undelete）、`Database.insert(…, false)` による部分成功、try-catch

#### トリガー
- ガバナ制限とバルク化（ループの中で SOQL・DML を書かない）
- before／after のトリガーとトリガーコンテキスト変数
- 保存時の実行順序（保存前フロー → before トリガー → 入力規則 → after トリガー → 保存後フロー）
- トリガーとハンドラークラスの分け方、`addError` によるエラー

#### テスト
- テストクラス（@isTest、テストデータの作成、Test.startTest／stopTest、Assert クラス）
- コードカバレッジの確認と、リリースに必要な条件（75%以上）

### 重要なポイント

1. **トリガーは必ずバルク化する** — 1回に最大200件が来る。ループの中で SOQL・DML を書かない
2. **マップとセットを使いこなす** — まとめて取得し、ID をキーにして取り出す
3. **1つのオブジェクトにトリガーは1つ、処理はハンドラークラスに** — 動く順番を決められ、テストしやすい
4. **フローと Apex で、書き換える項目を分ける** — 申込状態はフロー、申込数・出席率は Apex
5. **テストは「業務の条件」を確かめるために書く** — カバレッジは結果であって目的ではない

### 初心者がつまずきやすいポイント

| つまずきポイント | 結論 |
|---|---|
| `Variable does not exist: Capacity__c` のようなエラーが出る | 項目の API 参照名が #8 で作ったものと違う。設定のオブジェクトマネージャーで API 参照名を確認する |
| `SObject row was retrieved via SOQL without querying the requested field` | SOQL の SELECT に書いていない項目を使っている。SELECT に項目を追加する |
| `System.NullPointerException` が出る | 値が null の変数・項目を使っている。`if (x != null)` で確かめてから使う |
| 画面からは動くのに、一括登録で失敗する | ループの中に SOQL・DML がある（ガバナ制限）。バルク化して書き直す |
| 文字列を `"…"` で書いてエラーになる | Apex の文字列はシングルクォート `'…'` で囲む |
| テストが入力規則のエラーで失敗する | テストでも入力規則とフローは動く。テストデータを業務のルールに合わせる（締切日を未来にする など） |
| `Assert.areEqual(3, 研修.Application_Count__c)` が失敗する | 数値の項目は Decimal 型。`intValue()` で整数にしてから比べる |
| 開発者コンソールが見つからない | 組織によっては初期状態で表示されない。設定の「Web Console」で有効にするか、Web Console を使う |

### 次回の予告

次回（#10）は、**Lightning Web Components（LWC）** で、研修の一覧と申込の画面を作ります。
VS Code と Salesforce CLI を準備し、今回作った Apex のクラスに画面から呼び出すメソッドを追加して、画面にデータを表示します。
今回学んだ SOQL・クラス・テストクラスの書き方は、次回もそのまま使います。
