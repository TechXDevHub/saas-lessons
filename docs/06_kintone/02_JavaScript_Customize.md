# kintone②：JavaScript カスタマイズ

> **#19** ／ 講義6時間 + 課題2時間
> 前提知識: [kintone①：アプリ作成と業務の設計](01_App_Basics.md)（#18）

!!! env "使用する環境（確認日：2026-12-09）"
    - 環境: kintone 開発者ライセンス（#18 で取得したもの）。条件と規約は [#18 の冒頭](01_App_Basics.md) と [公式の申込ページ](https://cybozu.dev/ja/kintone/developer-license/) を参照
    - ほかに使うもの: テキストエディタ（Windows はメモ帳、Mac はテキストエディット。#10 で入れた VS Code があれば、それを使うと便利）、ブラウザ（Google Chrome または Microsoft Edge）
    - 公式のドキュメント: [kintone JavaScript API](https://cybozu.dev/ja/kintone/docs/js-api/)

## 今回のスケジュール（8時間）

| 時間 | 内容 | 対応セクション |
|---|---|---|
| **9:00-10:30** | JavaScript の基礎、カスタマイズの仕組み、ファイルの適用方法 | セクション1 |
| **10:30-12:00** | 入力チェックと金額の自動計算（追加・編集画面のイベント） | セクション2 |
| **12:00-13:00** | 昼休憩 | — |
| **13:00-14:30** | 条件で項目の表示を切り替える、詳細画面にボタンを追加する | セクション3 |
| **14:30-16:00** | 一覧画面の色分け、エラーの調べ方（ブラウザの開発者ツール）、開発の進め方 | セクション4 |
| **16:00-18:00** | 課題 | — |

## この回のゴール

- JavaScript カスタマイズの仕組み（イベント、レコードの取得と変更、ファイルの適用）を説明できる
- この回で使う範囲の JavaScript（変数、関数、条件分岐、オブジェクト、配列）を読み書きできる
- イベントに応じた入力チェック・自動計算・表示の切り替えができる
- 画面にボタンを追加し、一覧の行を条件で色分けできる
- ブラウザの開発者ツールで、エラーの場所を調べられる

---

## 【9:00-10:30】 セクション1: JavaScript の基礎とカスタマイズの仕組み

### 1.1 JavaScript カスタマイズとは（9:00-9:15）

#18 では、画面の操作だけでアプリを作りました。しかし、次のようなことは標準の設定ではできません。

| やりたいこと | 標準の設定 | JavaScript カスタマイズ |
|---|---|---|
| 納期が受注日より前なら保存させない | できない（必須・重複禁止などの決まったチェックだけ） | できる |
| 単価と数量を入れたら、受注金額を入れる（あとで外から書き換えられるように） | 計算フィールドならできるが、外から書き込めない | できる |
| 不具合にチェックを入れたときだけ「不具合の内容」を表示する | できない | できる |
| 画面にボタンを追加する | できない | できる |
| 期限切れの作業を赤く表示する | できない | できる |

**JavaScript**（ジャバスクリプト）は、ブラウザの中で動くプログラムの言語です。
kintone では、アプリの設定画面から JavaScript のファイルをアップロードすると、利用者がアプリの画面を開いたときに、そのプログラムがブラウザの中で動きます。

```mermaid
sequenceDiagram
  participant U as 利用者のブラウザ
  participant K as kintone
  U->>K: 受注アプリの追加画面を開く
  K-->>U: 画面 ＋ アップロードされた JavaScript のファイル
  Note over U: JavaScript が読み込まれ、<br>「どのイベントで何をするか」を登録する
  U->>U: 利用者が「保存」を押す
  Note over U: 「保存するとき」のイベントが起きる<br>→ 登録しておいた処理（入力チェック）が動く
  U->>K: チェックに通ったら、レコードを保存する
```

ポイントは、**JavaScript は利用者のブラウザで動く** ことです。そのため、次のことに注意します。

- REST API や CSV の読み込みでレコードを登録したときは、**画面を通らないので JavaScript は動かない**（入力チェックも動かない）
- 利用者の操作によって動くので、**見た目や操作を助ける処理** に向いている。必ず守らなければならないルール（例：金額の上限）は、標準の設定（必須、アクセス権、プロセス管理の条件）と組み合わせる

### 1.2 この回で使う JavaScript の基礎（9:15-9:55）

この回のプログラムを読み書きするのに必要な範囲だけを説明します。ブラウザの開発者ツールの **Console**（コンソール）で、実際に入力しながら確かめられます（開き方は 4.2 で説明します。先に試したい場合は、kintone の画面で **F12** キー（Mac は **Command + Option + I**）を押し、**Console** のタブを開いてください）。

#### 変数：値に名前を付けて覚えておく

```javascript
const taxRate = 1.1;        // const：あとで変えない値
let total = 0;              // let：あとで変える値
total = 120000 * taxRate;   // let で作った変数は、値を入れ直せる
console.log(total);         // コンソールに値を表示する → 132000
```

- `//` から行の終わりまでは **コメント**（プログラムとしては無視される説明）
- 文の終わりには `;`（セミコロン）を付ける
- **基本は `const` を使い、値を入れ直す必要があるときだけ `let` を使う**

#### 値の種類：文字列と数値

```javascript
const orderNo = 'SO-2026-001';   // 文字列（' か " で囲む）
const quantity = 100;            // 数値
const price = '1200';            // これは「文字列の 1200」

console.log(quantity * 2);        // 200
console.log(price + 1);           // '12001'（文字列をつなげてしまう）
console.log(Number(price) + 1);   // 1201（Number() で数値に変換してから計算する）
console.log(String(quantity));    // '100'（String() で文字列に変換する）
```

> **kintone のフィールドの値は、数値のフィールドでも「文字列」で入っています。** 計算するときは必ず `Number()` で数値にし、値を入れるときは `String()` で文字列に戻します。これを忘れるのが、kintone のカスタマイズで最も多い間違いです。

#### オブジェクト：名前の付いた値のまとまり

```javascript
const customer = {
  code: 'C001',
  name: '青葉オフィス株式会社'
};
console.log(customer.name);       // '青葉オフィス株式会社'（. で中の値を取り出す）
console.log(customer['code']);    // 'C001'（['名前'] でも取り出せる）
customer.name = '青葉オフィス株式会社（本社）';   // 中の値を書き換える
```

kintone のレコードは、この **オブジェクト** の形で渡されます。#18 で決めたフィールドコードが、オブジェクトの名前になります。

```javascript
// kintone から渡されるレコードのイメージ（一部）
const record = {
  order_no: { type: 'SINGLE_LINE_TEXT', value: 'SO-2026-001' },
  amount: { type: 'NUMBER', value: '120000' },
  order_date: { type: 'DATE', value: '2026-12-09' },
  'ステータス': { type: 'STATUS', value: '未確定' }
};
console.log(record.order_no.value);       // 'SO-2026-001'
console.log(record.amount.value);         // '120000'（文字列）
console.log(record['ステータス'].value);  // '未確定'（日本語の名前は ['...'] で書く）
```

> 日付のフィールドの値は `'2026-12-09'` のような「年-月-日」の文字列です。この形の文字列は、`<` や `>` で比べると日付の前後を正しく比べられます。

#### 条件分岐：条件によって処理を変える

```javascript
const amount = 1500000;
if (amount >= 1000000) {
  console.log('大口の受注です');
} else if (amount > 0) {
  console.log('通常の受注です');
} else {
  console.log('金額が入っていません');
}
```

| 書き方 | 意味 |
|---|---|
| `a === b` | a と b が等しい（`==` ではなく `===` を使う） |
| `a !== b` | a と b が等しくない |
| `a > b`、`a >= b`、`a < b`、`a <= b` | 大小の比較 |
| `条件1 && 条件2` | 両方が成り立つ（かつ） |
| `条件1 || 条件2` | どちらかが成り立つ（または） |
| `!条件` | 条件が成り立たない |

空の文字列 `''` は、`if` の中では「成り立たない」として扱われます。`if (record.delivery_date.value)` と書くと、「納期が入っているとき」という意味になります。

#### 関数：処理に名前を付けて、何度も使えるようにする

```javascript
// 関数を作る（引数 price と quantity を受け取り、計算結果を返す）
const calcAmount = (price, quantity) => {
  return price * quantity;
};

// 関数を使う（呼び出す）
const result = calcAmount(1200, 100);
console.log(result);   // 120000
```

`(引数) => { 処理 }` は **アロー関数** と呼ばれる関数の書き方です。kintone のカスタマイズでは、「イベントが起きたときに動かす処理」をこの形で書いて kintone に渡します。

#### 配列：値を順番に並べたもの

```javascript
const statuses = ['未着手', '作業中', '完了'];
console.log(statuses[0]);         // '未着手'（0 から数える）
console.log(statuses.length);     // 3（要素の数）

// forEach：配列の要素を1つずつ取り出して処理する
statuses.forEach((status, index) => {
  console.log(index + ': ' + status);   // 0: 未着手、1: 作業中、2: 完了
});

// includes：配列に値が含まれているか
console.log(statuses.includes('完了'));   // true
```

一覧画面のレコードや、チェックボックスの値は、配列で渡されます。

#### 即時関数と strict mode：kintone のファイルの決まった書き方

kintone のカスタマイズのファイルは、**必ず次の形で書きます**。

```javascript
(() => {
  'use strict';

  // ここにプログラムを書く

})();
```

| 部分 | 意味 | なぜ必要か |
|---|---|---|
| `(() => { ... })();` | **即時関数**。関数を作って、その場ですぐに実行する | ファイルの中で作った変数を、このファイルの中だけで使えるようにする。同じアプリに複数のファイルを入れたときに、変数の名前がぶつからない |
| `'use strict';` | **strict mode**（厳格モード）。間違いやすい書き方をエラーにする | 変数の名前の打ち間違いなどを、エラーとして早く見つけられる |

### 1.3 kintone のイベントと event.record（9:55-10:10）

kintone のカスタマイズは、**「どの画面で、何が起きたときに（イベント）」「何をするか（処理）」** を登録する形で書きます。登録には `kintone.events.on` を使います。

```javascript
kintone.events.on('イベントの名前', (event) => {
  // event.record に、画面のレコードが入っている
  return event;   // 変更を反映するときは event を返す
});
```

主なイベントは次のとおりです（PC の画面の場合）。

| 画面 | イベントの名前 | 起きるとき | よく使う処理 |
|---|---|---|---|
| 一覧 | `app.record.index.show` | 一覧を表示したとき | 行の色分け、一覧の上にボタンを置く |
| 詳細 | `app.record.detail.show` | 詳細画面を表示したとき | ボタンの追加、項目の表示・非表示 |
| 詳細 | `app.record.detail.process.proceed` | プロセス管理のアクションを実行したとき | アクションの前のチェック（#20 で使う） |
| 追加 | `app.record.create.show` | 追加画面を表示したとき | 初期値の設定、項目の表示・非表示、編集の禁止 |
| 追加 | `app.record.create.change.フィールドコード` | そのフィールドの値を変えたとき | 自動計算、表示の切り替え |
| 追加 | `app.record.create.submit` | 保存ボタンを押したとき（保存の前） | 入力チェック |
| 追加 | `app.record.create.submit.success` | 保存が終わったあと | 保存後の追加の処理 |
| 編集 | `app.record.edit.show` / `.change.フィールドコード` / `.submit` / `.submit.success` | 追加画面と同じ | 追加画面と同じ |

> イベントの一覧と、それぞれのイベントでできることは、[イベントの公式ドキュメント](https://cybozu.dev/ja/kintone/docs/js-api/events/) で確認してください。スマートフォンの画面には `mobile.` で始まる別のイベントがあります。

イベントの名前は、配列にして **まとめて登録** できます。追加画面と編集画面で同じ処理をするときに使います。

```javascript
kintone.events.on(['app.record.create.submit', 'app.record.edit.submit'], (event) => {
  // 追加でも編集でも、保存するときに動く
  return event;
});
```

#### event.record の読み書き

| やりたいこと | 書き方 | 使えるイベントの例 |
|---|---|---|
| 値を読む | `event.record.amount.value` | すべて |
| 値を書き換える | `event.record.amount.value = '120000';` のあと `return event;` | show（追加・編集）、change、submit |
| 編集できなくする | `event.record.amount.disabled = true;` のあと `return event;` | show（追加・編集）、change |
| フィールドにエラーを出す | `event.record.amount.error = 'メッセージ';` のあと `return event;` | change、submit |
| 画面の上部にエラーを出す | `event.error = 'メッセージ';` のあと `return event;` | submit、process.proceed など |

> **詳細画面（`detail.show`）では、`event.record` を書き換えても保存されません。** 詳細画面で値を変えるには、#20 で学ぶ REST API を使います。どのイベントで何ができるかは、イベントごとの公式ドキュメントのページに書かれています。

### 1.4 ハンズオン：最初のカスタマイズを適用する（10:10-10:30）

受注アプリの詳細画面を開いたときに、コンソールにレコードの中身を表示し、画面の上部に受注番号を表示するプログラムを作ります。

**ファイル名：`order_hello.js`**

```javascript
(() => {
  'use strict';

  kintone.events.on('app.record.detail.show', (event) => {
    // レコードの中身をコンソールに表示する（フィールドコードの確認に使う）
    console.log(event.record);

    // 画面の上部（ヘッダーのメニューの横）の場所を取得する
    const space = kintone.app.record.getHeaderMenuSpaceElement();

    // 文字を表示する部品を作って、その場所に置く
    const label = document.createElement('span');
    label.textContent = '受注番号 ' + event.record.order_no.value + ' を表示しています';
    label.style.marginLeft = '16px';
    space.appendChild(label);

    return event;
  });
})();
```

| 書き方 | 意味 |
|---|---|
| `kintone.app.record.getHeaderMenuSpaceElement()` | 詳細画面の上部の、部品を置ける場所を取得する |
| `document.createElement('span')` | 画面の部品（HTML の要素）を1つ作る。`span` は文字、`button` はボタン |
| `label.textContent = ...` | 部品に表示する文字を決める |
| `label.style.marginLeft = '16px'` | 部品の見た目（左の余白）を決める |
| `space.appendChild(label)` | 作った部品を、その場所に追加する |

!!! handson "ハンズオン：JavaScript のファイルをアプリに適用する"
    1. テキストエディタで上のプログラムをそのまま入力し、`order_hello.js` という名前で、文字コード **UTF-8** で保存する（Mac のテキストエディットは、先に **フォーマット → 標準テキストにする** を選ぶ）
    2. 受注アプリの **アプリの設定** → **設定** のタブ → **カスタマイズ／サービス連携** の欄の **JavaScript / CSSでカスタマイズ** を開く
    3. **カスタマイズの適用範囲** が **すべてのユーザーに適用** になっていることを確認する
    4. **PC用のJavaScriptファイル** の **アップロードして追加** をクリックし、`order_hello.js` を選ぶ
    5. **保存** → **アプリを更新** をクリックする
    6. 受注のレコードを1件開き、画面上部に「受注番号 SO-2026-001 を表示しています」のように表示されることを確認する
    7. **F12** キー（Mac は **Command + Option + I**）で開発者ツールを開き、**Console** のタブに表示されたレコードの中身を開いて、フィールドコード（`order_no`、`amount` など）と、状態のフィールドの名前（`ステータス`）を確認する

!!! warning "ファイルを直したら、入れ替える"
    kintone にアップロードしたファイルは、パソコンのファイルを直しても自動では変わりません。直したら、設定画面で古いファイルを削除（×）し、新しいファイルをアップロードして、**保存** → **アプリを更新** します。
    同じ名前のファイルを何度もアップロードすると、どれが新しいかわからなくなります。**1つのアプリに同じ役割のファイルは1つだけ** にしてください。

> 設定画面の場所と名前は、kintone のバージョンによって変わることがあります。最新の手順は [kintone ヘルプ](https://jp.cybozu.help/k/ja/) で「JavaScript / CSSでカスタマイズ」を検索して確認してください。

---

## 【10:30-12:00】 セクション2: 入力チェックと自動計算

### 2.1 入力チェック：保存のときに確かめる（10:30-11:00）

受注アプリに、次の入力チェックを付けます。

| チェック | エラーの出し方 |
|---|---|
| 受注番号が `SO-` で始まっていない | 受注番号の欄にエラー |
| 納期が受注日より前になっている | 納期の欄にエラー |
| 受注金額が 0 以下 | 受注金額の欄にエラー |
| 上のどれかでエラーがある | 画面の上部にもまとめてエラー |

`app.record.create.submit` と `app.record.edit.submit` のイベントで、フィールドに `error` を入れて `event` を返すと、**保存が取り消され**、エラーが表示されます。

**ファイル名：`order_validate.js`**

```javascript
(() => {
  'use strict';

  // 保存するとき（追加・編集）に、入力の内容を確かめる
  kintone.events.on(['app.record.create.submit', 'app.record.edit.submit'], (event) => {
    const record = event.record;
    let hasError = false;

    // 1. 受注番号は「SO-」で始まること
    const orderNo = record.order_no.value || '';
    if (!orderNo.startsWith('SO-')) {
      record.order_no.error = '受注番号は「SO-」で始めてください（例：SO-2026-001）';
      hasError = true;
    }

    // 2. 納期は受注日と同じか、それより後の日付であること
    const orderDate = record.order_date.value;
    const deliveryDate = record.delivery_date.value;
    if (orderDate && deliveryDate && deliveryDate < orderDate) {
      record.delivery_date.error = '納期は受注日（' + orderDate + '）以降の日付にしてください';
      hasError = true;
    }

    // 3. 受注金額は 1 円以上であること
    if (record.amount.value !== '' && Number(record.amount.value) <= 0) {
      record.amount.error = '受注金額は1円以上にしてください';
      hasError = true;
    }

    // どれかでエラーがあれば、画面の上部にもメッセージを出す
    if (hasError) {
      event.error = '入力内容に誤りがあります。赤く表示された項目を確認してください。';
    }
    return event;
  });
})();
```

| 書き方 | 意味 |
|---|---|
| `record.order_no.value || ''` | 値が空（`undefined` など）のときは `''` を使う。`startsWith` をエラーにしないため |
| `orderNo.startsWith('SO-')` | 文字列が `SO-` で始まっていれば `true` |
| `deliveryDate < orderDate` | 「年-月-日」の文字列どうしの比較。納期のほうが前なら `true` |
| `record.amount.error = '...'` | 受注金額の欄の下に、赤いエラーメッセージを出す |

!!! handson "ハンズオン：入力チェックを適用して試す"
    1. `order_validate.js` を作り、1.4 と同じ手順で受注アプリにアップロードする（`order_hello.js` は削除してよい）
    2. **保存** → **アプリを更新** をクリックする
    3. 受注を追加し、次の入力で **保存** を押して、エラーになることを確認する
        - 受注番号を `2026-010` にする → 受注番号の欄にエラー
        - 受注日を今日、納期を昨日にする → 納期の欄にエラー
        - 受注金額を `0` にする → 受注金額の欄にエラー
    4. すべて正しく直すと、保存できることを確認する
    5. 既存の受注を **編集** して、同じチェックが動くことを確認する

> 必須項目のチェック（受注日が空 など）は、kintone の標準の機能が行います。**標準でできるチェックは、JavaScript で書かない** のが基本です。

### 2.2 自動計算：値を変えたときに動かす（11:00-11:20）

単価と数量を入れたら、受注金額を「単価 × 数量」で自動で入れます。#18 で説明したとおり、受注金額は外から書き込めるように **数値** フィールドにしているので、計算は JavaScript で行います。

| 状況 | 動き |
|---|---|
| 単価と数量の両方が入っている | 受注金額 ＝ 単価 × 数量。受注金額は手で変えられないようにする |
| どちらかが空 | 受注金額は手で入力できるようにする（値引きの受注や、Salesforce から来た受注のため） |

使うイベント：

- `app.record.create.change.unit_price`、`app.record.edit.change.unit_price`：単価を変えたとき
- `app.record.create.change.quantity`、`app.record.edit.change.quantity`：数量を変えたとき
- `app.record.create.show`、`app.record.edit.show`：画面を開いたとき（編集を開いたときにも、手で変えられるかどうかをそろえる）

**ファイル名：`order_calc.js`**

```javascript
(() => {
  'use strict';

  // 単価と数量から受注金額を計算する
  // 両方が入っていれば計算して編集できないようにし、どちらかが空なら手で入力できるようにする
  const updateAmount = (record) => {
    const unitPrice = record.unit_price.value;
    const quantity = record.quantity.value;

    if (unitPrice === '' || unitPrice === undefined || quantity === '' || quantity === undefined) {
      record.amount.disabled = false;
      return;
    }

    const amount = Number(unitPrice) * Number(quantity);
    record.amount.value = String(amount);
    record.amount.disabled = true;
  };

  const events = [
    'app.record.create.show',
    'app.record.edit.show',
    'app.record.create.change.unit_price',
    'app.record.edit.change.unit_price',
    'app.record.create.change.quantity',
    'app.record.edit.change.quantity'
  ];

  kintone.events.on(events, (event) => {
    updateAmount(event.record);
    return event;
  });
})();
```

!!! handson "ハンズオン：自動計算を適用して試す"
    1. `order_calc.js` を作り、受注アプリに **追加で** アップロードする（`order_validate.js` と両方が入っている状態にする）
    2. **保存** → **アプリを更新** をクリックする
    3. 受注を追加し、単価に `1500`、数量に `20` を入れる。受注金額に `30000` が入り、受注金額の欄が灰色（編集できない）になることを確認する
    4. 税込金額（計算フィールド）が `33,000` になることを確認する
    5. 数量を消すと、受注金額を手で入力できるようになることを確認する
    6. 単価と数量を入れずに受注金額だけを入れて保存できることを確認する

> **1つのアプリに複数のファイルを入れられます。** ファイルは一覧の上から順に読み込まれます。役割ごとにファイルを分けておくと、あとで「入力チェックだけ止めたい」ときに、そのファイルだけを外せます。

### 2.3 ハンズオン：動きを確かめる観点（11:20-12:00）

作ったカスタマイズは、**動くことだけでなく、動かないこと** も確認します。次の表を、自分のプログラムで1つずつ試してください。

| No | 操作 | 期待する動き | 結果 |
|---|---|---|---|
| 1 | 追加画面で単価 1500、数量 20 を入れる | 受注金額 30000、編集できない | |
| 2 | 1 のあと数量を消す | 受注金額が編集できるようになる（値は 30000 のまま） | |
| 3 | 編集画面を開く（単価・数量あり） | 受注金額が最初から編集できない | |
| 4 | 編集画面を開く（単価・数量なし） | 受注金額が編集できる | |
| 5 | 受注番号 `SO2026-001`（ハイフンなし）で保存 | 受注番号の欄にエラー、保存されない | |
| 6 | 納期を受注日と同じ日にする | エラーにならない（同じ日は許可） | |
| 7 | 納期を空にして保存 | エラーにならない（納期は必須ではない） | |
| 8 | 一覧画面で受注金額をインライン編集（一覧で直接編集）して 0 にする | **チェックが動かない**（一覧の編集のイベントは登録していない） | |
| 9 | CSV の読み込みで受注金額 0 の受注を登録する | **チェックが動かない**（画面を通らない） | |

!!! note "No.8・9 がチェックをすり抜けることの意味"
    JavaScript の入力チェックは、**登録したイベントの画面でしか動きません**。一覧の画面で直接編集する（インライン編集）には `app.record.index.edit.submit` のイベントを、CSV や REST API で入るデータには、受け取る側の仕組み（連携のプログラム側でのチェック）や、標準の設定（必須、重複禁止、プロセス管理の条件）を使います。
    実務では、設計書に **「このチェックは、どの経路で入るデータに効くか」** を書いておきます。一覧のインライン編集を使わせない場合は、一覧の設定で無効にする方法もあります。

---

## 【13:00-14:30】 セクション3: 表示の切り替えとボタンの追加

### 3.1 条件で項目の表示を切り替える（13:00-13:40）

作業アプリで、**不具合に「あり」のチェックが入っているときだけ、「不具合の内容」を表示** します。あわせて、不具合ありのときは不具合の内容を入力しないと保存できないようにします。

| 書き方 | 意味 |
|---|---|
| `kintone.app.record.setFieldShown('defect_detail', true)` | フィールドを表示する（`false` で隠す） |
| `record.has_defect.value` | チェックボックスの値。チェックされた選択肢の **配列**（例：`['あり']`、何もなければ `[]`） |
| `record.has_defect.value.includes('あり')` | 「あり」にチェックが入っていれば `true` |

**ファイル名：`task_defect.js`**（作業アプリに適用する）

```javascript
(() => {
  'use strict';

  // 不具合に「あり」のチェックが入っているかを返す
  const hasDefect = (record) => {
    return record.has_defect.value.includes('あり');
  };

  // 画面を開いたとき・不具合のチェックを変えたときに、不具合の内容の表示を切り替える
  const showEvents = [
    'app.record.detail.show',
    'app.record.create.show',
    'app.record.edit.show',
    'app.record.create.change.has_defect',
    'app.record.edit.change.has_defect'
  ];

  kintone.events.on(showEvents, (event) => {
    kintone.app.record.setFieldShown('defect_detail', hasDefect(event.record));
    return event;
  });

  // 保存するとき：不具合ありなら、不具合の内容を必須にする
  kintone.events.on(['app.record.create.submit', 'app.record.edit.submit'], (event) => {
    const record = event.record;
    const detail = (record.defect_detail.value || '').trim();
    if (hasDefect(record) && detail === '') {
      record.defect_detail.error = '不具合ありの場合は、不具合の内容を入力してください';
    }
    return event;
  });
})();
```

> `trim()` は、文字列の前後の空白や改行を取り除きます。空白だけを入れて保存されるのを防ぎます。

!!! handson "ハンズオン：不具合の内容の表示を切り替える"
    1. `task_defect.js` を作り、**作業アプリ** にアップロードして、**保存** → **アプリを更新** をクリックする
    2. 作業を追加する画面を開き、「不具合の内容」が表示されていないことを確認する
    3. 不具合の「あり」にチェックを入れると「不具合の内容」が表示され、外すと隠れることを確認する
    4. 「あり」にチェックを入れたまま、不具合の内容を空にして保存し、エラーになることを確認する
    5. 不具合の内容を入れて保存し、詳細画面でも「不具合の内容」が表示されることを確認する。不具合なしの作業の詳細画面では、表示されないことを確認する

!!! warning "隠したフィールドの値は消えない"
    `setFieldShown` は **見た目を隠すだけ** です。不具合の内容を入れたあとでチェックを外して保存すると、不具合の内容の値は残ったまま保存されます。
    値も消したい場合は、保存のイベントで `record.defect_detail.value = '';` を入れる処理を足します。どちらにするかは、業務で「チェックを外したら内容も消すべきか」を確認して決めます。

### 3.2 詳細画面にボタンを追加する（13:40-14:30）

受注の詳細画面に、**受注の内容を、お客様へのメールに貼り付けられる文章にしてコピーするボタン** を追加します。

```mermaid
flowchart LR
  A["詳細画面を表示<br>（detail.show）"] --> B["ボタンを作って<br>画面の上部に置く"]
  B --> C["利用者がボタンを押す"]
  C --> D["レコードの値から<br>文章を組み立てる"]
  D --> E["クリップボードにコピー<br>ボタンの文字を<br>「コピーしました」に変える"]
```

**ファイル名：`order_button.js`**（受注アプリに適用する）

```javascript
(() => {
  'use strict';

  const BUTTON_ID = 'order-copy-button';

  // 数値の文字列を「1,200,000」のような桁区切りの形にする
  const formatYen = (value) => {
    if (value === '' || value === undefined) {
      return '（未入力）';
    }
    return Number(value).toLocaleString('ja-JP') + ' 円';
  };

  // レコードから、メールに貼り付ける文章を組み立てる
  const buildText = (record) => {
    const lines = [
      record.customer_name.value + ' 御中',
      '',
      'ご注文の内容を、次のとおり承りました。',
      '',
      '受注番号：' + record.order_no.value,
      '受注日　：' + record.order_date.value,
      '納期　　：' + (record.delivery_date.value || '（調整中）'),
      '金額　　：' + formatYen(record.amount.value) + '（税抜）',
      '　　　　　' + formatYen(record.amount_with_tax.value) + '（税込）',
      '',
      'サンプル文具株式会社'
    ];
    return lines.join('\n');   // 配列の要素を改行でつなげて、1つの文字列にする
  };

  kintone.events.on('app.record.detail.show', (event) => {
    // 同じボタンがすでにあれば、作らない（画面の表示が繰り返されたときの二重の追加を防ぐ）
    if (document.getElementById(BUTTON_ID) !== null) {
      return event;
    }

    const button = document.createElement('button');
    button.id = BUTTON_ID;
    button.textContent = '受注内容をコピー';
    button.style.marginLeft = '16px';
    button.style.padding = '4px 12px';

    // ボタンが押されたときの処理を登録する
    button.addEventListener('click', () => {
      const text = buildText(event.record);
      navigator.clipboard.writeText(text).then(() => {
        button.textContent = 'コピーしました';
        // 2秒後に、ボタンの文字を元に戻す
        setTimeout(() => {
          button.textContent = '受注内容をコピー';
        }, 2000);
      }).catch(() => {
        alert('コピーできませんでした。ブラウザの設定を確認してください。');
      });
    });

    kintone.app.record.getHeaderMenuSpaceElement().appendChild(button);
    return event;
  });
})();
```

| 書き方 | 意味 |
|---|---|
| `document.getElementById(BUTTON_ID)` | 指定した ID の部品が画面にあれば、それを返す。なければ `null` |
| `button.addEventListener('click', () => { ... })` | ボタンが押されたときに動く処理を登録する |
| `lines.join('\n')` | 配列の要素を、改行（`\n`）でつなげる |
| `Number(value).toLocaleString('ja-JP')` | 数値を、日本の形式の桁区切り（1,200,000）にする |
| `navigator.clipboard.writeText(text)` | 文字列をクリップボードにコピーする。終わったら `.then(...)` の中が動き、失敗したら `.catch(...)` の中が動く |
| `setTimeout(() => { ... }, 2000)` | 2000ミリ秒（2秒）後に、中の処理を動かす |

!!! handson "ハンズオン：詳細画面にボタンを追加する"
    1. `order_button.js` を作り、受注アプリに追加でアップロードして、**保存** → **アプリを更新** をクリックする
    2. 受注の詳細画面を開き、上部に **受注内容をコピー** のボタンが表示されることを確認する
    3. ボタンを押し、ボタンの文字が「コピーしました」に変わり、2秒後に戻ることを確認する
    4. テキストエディタに貼り付けて、受注の内容の文章になっていることを確認する
    5. 前後のレコードへの移動（画面上部の矢印）をしても、ボタンが2つにならないことを確認する

> **ボタンの見た目**：今回はブラウザの標準のボタンを使いました。kintone の画面になじむ見た目の部品を作るためのライブラリ（kintone UI Component）も公式に用意されていますが、使うには追加のファイルの読み込みが必要なため、このコースでは扱いません。

---

## 【14:30-16:00】 セクション4: 一覧の色分け・エラーの調べ方・開発の進め方

### 4.1 一覧画面の色分け（14:30-15:10）

受注の一覧で、**ステータスが「未確定」の行はステータスの欄を黄色に、受注金額が100万円以上の行は金額を赤い太字に** します。

一覧画面では、`app.record.index.show` のイベントで、表示しているレコードが **配列** `event.records` で渡されます。
画面の各行のセル（欄）は、`kintone.app.getFieldElements('フィールドコード')` で取得します。この2つは **同じ順番** に並んでいます。

```mermaid
flowchart LR
  subgraph R["event.records（データ）"]
    R0["0: SO-2026-003<br>未確定"]
    R1["1: SO-2026-002<br>確定"]
  end
  subgraph E["getFieldElements('ステータス')（画面のセル）"]
    E0["0 行目のセル"]
    E1["1 行目のセル"]
  end
  R0 --- E0
  R1 --- E1
```

**ファイル名：`order_list.js`**（受注アプリに適用する）

```javascript
(() => {
  'use strict';

  const STATUS_FIELD = 'ステータス';     // プロセス管理の状態のフィールドコード
  const LARGE_AMOUNT = 1000000;          // 大口とする受注金額

  kintone.events.on('app.record.index.show', (event) => {
    // 一覧の各行の「ステータス」と「受注金額」のセルを取得する
    const statusCells = kintone.app.getFieldElements(STATUS_FIELD);
    const amountCells = kintone.app.getFieldElements('amount');

    // 一覧にその列がない場合（または表の形の一覧ではない場合）は null になる
    if (statusCells === null || amountCells === null) {
      return event;
    }

    event.records.forEach((record, index) => {
      // 未確定の受注は、ステータスの欄を黄色にする
      if (record[STATUS_FIELD].value === '未確定') {
        statusCells[index].style.backgroundColor = '#fff3cd';
      }

      // 大口の受注は、受注金額を赤い太字にする
      if (Number(record.amount.value) >= LARGE_AMOUNT) {
        amountCells[index].style.color = '#c62828';
        amountCells[index].style.fontWeight = 'bold';
      }
    });

    return event;
  });
})();
```

!!! handson "ハンズオン：受注の一覧を色分けする"
    1. 受注アプリの一覧「受注一覧（新しい順）」に、**ステータス** と **受注金額** の列があることを確認する（#18 で追加していなければ追加する）
    2. `order_list.js` を作り、受注アプリに追加でアップロードして、**保存** → **アプリを更新** をクリックする
    3. 一覧画面を開き、未確定の受注のステータスの欄が黄色に、100万円以上の受注金額が赤い太字になることを確認する
    4. 一覧の並び順を変えたり、次のページに移ったりしても、正しい行に色が付くことを確認する
    5. ステータスの列がない一覧（例：「今月の受注」で列を外す）に切り替えて、エラーにならないことを確認する

> **色だけで意味を伝えない**：色の区別がしにくい人もいます。実務では、色に加えて太字や記号（例：「★」を付ける）を組み合わせることがあります。

### 4.2 エラーの調べ方：ブラウザの開発者ツール（15:10-15:40）

JavaScript が思ったとおりに動かないとき、kintone の画面には何も表示されないことがほとんどです。原因は **ブラウザの開発者ツール** で調べます。

| 開き方 | Windows | Mac |
|---|---|---|
| キーボード | **F12** または **Ctrl + Shift + I** | **Command + Option + I** |
| メニュー | 画面の上で右クリック → **検証** | 画面の上で右クリック → **検証** |

| タブ | 使い方 |
|---|---|
| **Console**（コンソール） | エラーのメッセージと、`console.log` で表示した値を見る。JavaScript を直接入力して試す |
| **Sources**（ソース） | 読み込まれたファイルの中身を見る。行番号をクリックして **ブレークポイント**（そこで止める印）を置き、1行ずつ動かす |
| **Network**（ネットワーク） | ファイルが読み込まれたか、REST API の通信の中身（#20 で使う）を見る |

!!! handson "ハンズオン：わざとエラーを起こして調べる"
    1. `order_list.js` の `record.amount.value` を、わざと `record.amout.value`（m と o の間の u が抜けている）に書き換えて、ファイルを入れ替える
    2. 受注の一覧を開き、色分けがされないことを確認する
    3. 開発者ツールの **Console** を開き、赤い文字のエラーを確認する。次のような内容が表示される
        - `Uncaught TypeError: Cannot read properties of undefined (reading 'value')`
        - 右端に、ファイル名と行番号（例：`order_list.js:24`）
    4. ファイル名と行番号をクリックし、**Sources** のタブでエラーの起きた行が表示されることを確認する
    5. その行の行番号をクリックしてブレークポイントを置き、ページを再読み込みする。処理が止まったら、右側の **Scope**（変数の一覧）で `record` の中身を開き、`amout` という名前がないことを確認する
    6. ブレークポイントを外し、ファイルを正しい内容に戻して入れ替える

#### よくあるエラーと原因

| Console のエラー | 意味 | よくある原因 |
|---|---|---|
| `Cannot read properties of undefined (reading 'value')` | ないものの `.value` を読もうとした | **フィールドコードの打ち間違い**。または、そのイベントでは使えないフィールド（一覧に表示していない列 など） |
| `Cannot read properties of null (reading 'appendChild')` | 部品を置く場所がなかった | そのイベントの画面に、その場所がない（例：一覧画面で詳細画面用の関数を使った） |
| `XXX is not defined` | 変数・関数が見つからない | 名前の打ち間違い、大文字・小文字の違い |
| `Unexpected token` / `SyntaxError` | 書き方の誤り | かっこ・引用符の閉じ忘れ、`,` や `;` の抜け。**ファイル全体が動かなくなる** |
| エラーは出ないが、何も起きない | イベントが起きていない | イベントの名前の誤り（例：`app.record.create.change.unitprice`）。ファイルのアップロード後に **アプリを更新** していない |

!!! tip "console.log で「どこまで動いたか」を確かめる"
    エラーが出ないのに動かないときは、処理の途中に `console.log('ここまで動いた', event.record);` を入れて、どこまで動いているかを確かめます。
    確認が終わったら、`console.log` は消してからファイルを入れ替えます。利用者の画面のコンソールに、不要な情報を残さないためです。

### 4.3 開発の進め方（15:40-16:00）

#### 開発用のアプリと、利用者が使うアプリを分ける

実務では、利用者が使っているアプリのファイルを、いきなり入れ替えることはしません。

| 方法 | 内容 |
|---|---|
| 開発用のアプリで試す | アプリの設定の **アプリを複製**（または、アプリのテンプレートを作って読み込む）で、同じ設定のアプリを作り、そこで動作を確かめてから本番のアプリに入れる |
| 適用範囲を「アプリ管理者のみ」にする | **カスタマイズの適用範囲** を **アプリ管理者のみに適用** にすると、管理者の画面でだけ JavaScript が動く。確認が終わったら **すべてのユーザーに適用** に戻す |
| ファイルの版を管理する | ファイル名に日付を入れない。版の管理は git などのバージョン管理で行い、「いつ、何を、なぜ変えたか」を残す |
| アプリの ID を書かない | アプリの ID（URL の `/k/3/` の数字）は、開発用と本番で変わる。プログラムの先頭に定数としてまとめ、入れ替えるときに直す |

#### ファイルを効率よく適用する開発ツール

アプリの設定画面からのアップロードは、ファイルが増えると手間がかかります。公式では、コマンドで JavaScript のファイルを適用するツールが案内されています。

- 以前は **customize-uploader** というツールが案内されていましたが、**現在は非推奨** となり、同じ機能が **cli-kintone**（`cli-kintone customize apply` コマンド）に移っています（2026-12-09 時点）
- cli-kintone は #20 で導入します。`customize apply` は、設定ファイル（マニフェスト）に書いたファイルを、まとめてアプリに適用するコマンドです
- 最新の案内は [kintoneカスタマイズファイルのアップロード方法まとめ（cybozu developer network）](https://cybozu.dev/ja/kintone/tips/development/development-productivity/customize/file-upload-methods-summary/) と [cli-kintone のドキュメント](https://cli.kintone.dev/) で確認してください。開発ツールの推奨は変わることがあります

このコースでは、仕組みを理解するために、**アプリの設定画面からのアップロード** で進めます。

!!! note "kintone のアップデートとカスタマイズ"
    kintone は定期的にアップデートされ、画面の部品の構造（HTML）が変わることがあります。`document.querySelector` などで **kintone の画面の部品を直接さがして書き換える** プログラムは、アップデートで動かなくなることがあります。
    この回で使った `kintone.app.record.getHeaderMenuSpaceElement` や `kintone.app.getFieldElements` のような、**公式の JavaScript API を通して画面を扱う** のが基本です。アップデートの予定と影響は、cybozu developer network のお知らせで公開されています。

---

## 【16:00-18:00】 課題

### 課題1: 作業の状態に応じた色分けと、期限切れの強調（60分）

作業アプリの一覧に、次の色分けをする JavaScript（`task_list.js`）を書いてください。

| 条件 | 色を付ける欄 | 色 |
|---|---|---|
| ステータスが「未着手」 | ステータス | 灰色の背景（`#eeeeee`） |
| ステータスが「作業中」 | ステータス | 青の背景（`#e3f2fd`） |
| ステータスが「完了」 | ステータス | 緑の背景（`#e8f5e9`） |
| 期限が今日より前で、ステータスが「完了」ではない（期限切れ） | 期限 | 赤い太字の文字（`#c62828`）と、薄い赤の背景（`#ffebee`） |

条件：

- 作業アプリの一覧に、ステータスと期限の列を表示しておく
- 今日の日付は、`new Date()` から「年-月-日」の文字列を作って比べる（ヒント：下のコード）
- 期限が空の作業は、期限切れにしない

```javascript
// ヒント：今日の日付を「2026-12-09」の形の文字列にする
const now = new Date();
const today = now.getFullYear() + '-' +
  String(now.getMonth() + 1).padStart(2, '0') + '-' +   // 月は 0 から始まるので +1
  String(now.getDate()).padStart(2, '0');              // padStart(2, '0')：1桁なら前に 0 を付ける
console.log(today);
```

<details markdown>
<summary>解答例</summary>

**ファイル名：`task_list.js`**（作業アプリに適用する）

```javascript
(() => {
  'use strict';

  const STATUS_FIELD = 'ステータス';

  // ステータスごとの背景の色
  const STATUS_COLORS = {
    '未着手': '#eeeeee',
    '作業中': '#e3f2fd',
    '完了': '#e8f5e9'
  };

  // 今日の日付を「年-月-日」の文字列で返す
  const getToday = () => {
    const now = new Date();
    return now.getFullYear() + '-' +
      String(now.getMonth() + 1).padStart(2, '0') + '-' +
      String(now.getDate()).padStart(2, '0');
  };

  kintone.events.on('app.record.index.show', (event) => {
    const statusCells = kintone.app.getFieldElements(STATUS_FIELD);
    const dueDateCells = kintone.app.getFieldElements('due_date');

    if (statusCells === null || dueDateCells === null) {
      return event;
    }

    const today = getToday();

    event.records.forEach((record, index) => {
      const status = record[STATUS_FIELD].value;
      const dueDate = record.due_date.value;

      // ステータスごとに背景の色を付ける
      if (STATUS_COLORS[status] !== undefined) {
        statusCells[index].style.backgroundColor = STATUS_COLORS[status];
      }

      // 期限切れ：期限が入っていて、今日より前で、完了していない
      if (dueDate && dueDate < today && status !== '完了') {
        dueDateCells[index].style.color = '#c62828';
        dueDateCells[index].style.fontWeight = 'bold';
        dueDateCells[index].style.backgroundColor = '#ffebee';
      }
    });

    return event;
  });
})();
```

**確認ポイント**

- [ ] 期限が昨日で「作業中」の作業 → 期限が赤くなる
- [ ] 期限が昨日で「完了」の作業 → 期限は赤くならない
- [ ] 期限が今日の作業 → 赤くならない（今日はまだ期限内）
- [ ] 期限が空の作業 → エラーにならず、赤くならない
- [ ] ステータスや期限の列がない一覧に切り替えても、Console にエラーが出ない
- [ ] 色の対応を、`if` を並べるのではなく、オブジェクト（`STATUS_COLORS`）で表している（ステータスが増えたときに1行足すだけで済む）

</details>

### 課題2: 完了日を入れたら、状態を自動で「完了」にする（40分）

作業の完了日を入れて保存したら、ステータスを自動で「完了」に進める JavaScript（`task_complete.js`）を書いてください。

**大事な前提**：プロセス管理のステータスは、`event.record` を書き換えても変えられません。ステータスを変えるには、**アクションを実行する REST API**（`/k/v1/record/status.json`）を呼びます。REST API のくわしい説明は #20 で行うので、ここでは次の使い方だけ覚えてください。

```javascript
// レコードのアクションを実行する（ステータスを進める）
// kintone.api の結果を待つために、関数の前に async、呼び出しの前に await を付ける
const proceed = async (appId, recordId, actionName) => {
  await kintone.api(kintone.api.url('/k/v1/record/status.json', true), 'PUT', {
    app: appId,          // アプリの ID
    id: recordId,        // レコードの ID（レコード番号）
    action: actionName   // 実行するアクションの名前（#18 の課題2で決めた名前）
  });
};
```

| 書き方 | 意味 |
|---|---|
| `async` | この関数の中で `await`（待つ）を使う、という印。この関数は、終わるまで待てる「約束（Promise）」を返す |
| `await` | サーバーからの返事が来るまで、次の行に進まずに待つ |
| `try { ... } catch (error) { ... }` | `try` の中で失敗（エラー）が起きたら、`catch` の中に進む |

条件：

- 使うイベントは、保存が終わったあとの `app.record.create.submit.success` と `app.record.edit.submit.success`（レコードの ID は `event.recordId`、アプリの ID は `event.appId` で取得できる）
- 完了日が入っていて、ステータスが「作業中」なら、アクション「**完了にする**」を実行する
- ステータスが「未着手」なら、「**作業を開始する**」→「**完了にする**」の順に実行する
- すでに「完了」なら何もしない
- 失敗したときは、`alert` でメッセージを出す（保存そのものは終わっているので、取り消さない）
- kintone のイベントの処理に `async` の関数を渡すと、kintone は処理が終わるのを待ってから次の画面を表示する

<details markdown>
<summary>解答例</summary>

**ファイル名：`task_complete.js`**（作業アプリに適用する）

```javascript
(() => {
  'use strict';

  const STATUS_FIELD = 'ステータス';

  // レコードのアクションを実行する（ステータスを進める）
  const proceed = async (appId, recordId, actionName) => {
    await kintone.api(kintone.api.url('/k/v1/record/status.json', true), 'PUT', {
      app: appId,
      id: recordId,
      action: actionName
    });
  };

  // 保存が終わったあと：完了日が入っていれば、ステータスを「完了」まで進める
  const events = [
    'app.record.create.submit.success',
    'app.record.edit.submit.success'
  ];

  kintone.events.on(events, async (event) => {
    const record = event.record;
    const status = record[STATUS_FIELD].value;

    // 完了日が空、またはすでに完了なら何もしない
    if (!record.completed_date.value || status === '完了') {
      return event;
    }

    try {
      if (status === '未着手') {
        await proceed(event.appId, event.recordId, '作業を開始する');
      }
      await proceed(event.appId, event.recordId, '完了にする');
    } catch (error) {
      // kintone.api の失敗では、error.message に kintone からのメッセージが入る
      alert('ステータスを「完了」にできませんでした。\n' + error.message);
    }

    return event;
  });
})();
```

**確認ポイント**

- [ ] 「作業中」の作業に完了日を入れて保存 → 詳細画面のステータスが「完了」になっている
- [ ] 新しい作業を、完了日を入れて登録 → 「未着手」→「作業中」→「完了」と進み、ステータスの履歴に2つのアクションが残っている
- [ ] 完了日が空のまま保存 → ステータスは変わらない
- [ ] 「完了」の作業を編集して保存 → エラーにならない
- [ ] わざとアクション名を「完了する」に変えて試すと、`alert` でエラーのメッセージが表示される（確認したら元に戻す）

**考え方のポイント**：この処理は「保存が終わったあと」に動くので、ステータスの変更に失敗しても、完了日は保存されたままになります。「完了日はあるのにステータスが作業中」という状態が起きうることを、利用者に伝えるか、一覧で見つけられるようにしておく（例：完了日が入っていて完了でない作業の一覧を作る）のが、実務での考え方です。

</details>

### 課題3: 振り返り（20分）

次の3つを書いてください。

1. 今回作ったファイル（`order_validate.js`、`order_calc.js`、`order_button.js`、`order_list.js`、`task_defect.js`、`task_list.js`、`task_complete.js`）について、「どのアプリの」「どのイベントで」「何をするか」を表にまとめる
2. 2.3 の表の No.8・9 のように、**JavaScript のチェックが効かない経路** を、今回のプログラムについて書き出す
3. 開発者ツールで調べたエラーと、その原因

---

## 実務でどう使われるか

| よくある作業 | この回の内容との関係 |
|---|---|
| アドオン開発 | 入力チェック・自動計算・表示の切り替え・ボタンの追加は、kintone のカスタマイズで最もよく頼まれる内容。イベントとフィールドコードで設計する |
| 改修 | 「チェックを1つ足したい」「色の条件を変えたい」などの依頼で、既存のファイルを読んで直す。役割ごとにファイルが分かれていると、影響の範囲を小さくできる |
| テスト | 2.3 の表のように、動くことと **動かないこと**（効かない経路）を確認する。一覧のインライン編集・CSV・REST API の経路を忘れない |
| 運用保守 | 「ボタンが出ない」「急に動かなくなった」という問い合わせで、開発者ツールの Console を見てエラーを調べる。kintone のアップデートの前に、カスタマイズが動くかを確かめる |
| 設計 | 「標準の設定で守るルール」と「JavaScript で補う操作の助け」を分けて設計書に書く |

## スキルシートに書ける表現の例

> 研修で学んだ内容と、実務で経験した内容は区別して書きます。研修で学んだものは「（研修）」と書き添えるなど、読み手が区別できるようにしてください。

- kintone の JavaScript カスタマイズ（入力チェック、自動計算、項目の表示制御、ボタンの追加、一覧の色分け）の実装（研修）
- kintone の JavaScript API（kintone.events.on、kintone.app.record、kintone.app.getFieldElements）を用いた画面の拡張（研修）
- ブラウザの開発者ツール（Console、ブレークポイント）を用いた JavaScript の不具合の調査（研修）

---

## 今回のまとめ

### 学習した内容

#### JavaScript の基礎
- 変数（`const` / `let`）、文字列と数値（`Number()` / `String()`）
- オブジェクト（`.` で取り出す）、配列（`forEach`、`includes`）
- 条件分岐（`if`、`===`、`&&`、`||`）、関数（アロー関数）
- 即時関数と `'use strict';` で包む、kintone のファイルの書き方

#### kintone のカスタマイズ
- `kintone.events.on` でイベントに処理を登録する
- `event.record.フィールドコード.value` で読み書きし、`return event;` で反映する
- `error`（フィールド）と `event.error`（画面の上部）で保存を止める
- `disabled` で編集を禁止、`setFieldShown` で表示を切り替える
- `getHeaderMenuSpaceElement` で詳細画面にボタンを置く
- `getFieldElements` と `event.records` で一覧のセルを色分けする

#### 開発の進め方
- アプリの設定画面からのファイルの適用と入れ替え、適用範囲
- 開発者ツールの Console と Sources でのエラーの調べ方
- ファイルを適用する開発ツールは、cli-kintone の `customize apply` が公式で案内されている（2026-12-09 時点）

### 重要なポイント

1. **ファイルは即時関数と strict mode で包む** — ほかのファイルと変数がぶつからず、間違いが早く見つかる
2. **フィールドの値は文字列** — 計算の前に `Number()`、入れるときに `String()`
3. **変更は `return event;` で反映される** — 返し忘れると何も変わらない
4. **JavaScript は画面でしか動かない** — CSV や REST API で入るデータには効かない。必ず守るルールは標準の設定と組み合わせる
5. **動かないときは Console を見る** — 多くはフィールドコードやイベントの名前の打ち間違い

### 初心者がつまずきやすいポイント

| つまずきポイント | 結論 |
|---|---|
| ファイルを直したのに動きが変わらない | kintone にアップロードしたファイルは変わらない。古いファイルを削除し、新しいファイルをアップロードして **アプリを更新** する |
| 受注金額が「150020」のようになった | 文字列どうしを `+` でつなげている。`Number()` で数値にしてから計算する |
| 値を書き換えたのに画面に反映されない | `return event;` を書いていない。または、そのイベントでは書き換えられない（詳細画面など） |
| `Cannot read properties of undefined (reading 'value')` | フィールドコードの打ち間違い。`console.log(event.record)` で本当の名前を確認する |
| ステータスを `record['ステータス'].value = '完了'` で変えられない | ステータスはアクションでしか変わらない。REST API（`/k/v1/record/status.json`）でアクションを実行する |
| ボタンが2つ表示される | 表示のイベントが繰り返し起きている。`document.getElementById` で、すでにあるかを確かめてから作る |
| 一覧の色がずれる・付かない | 一覧にその列がない、または表の形の一覧ではない（`getFieldElements` が `null`） |

### 次回の予告

次回（#20）は、kintone の **REST API** を使って、アプリの外とデータをやり取りします。

- REST API の基本（API トークン、エンドポイント、クエリの書き方、一度に取得できる件数の上限）
- JavaScript から別のアプリにレコードを作る：受注が「確定」になったら、作業アプリに作業を自動で作る
- cli-kintone（公式のコマンドラインのツール）で、CSV のデータを一括登録・更新・出力する
- `kintone.proxy` で、外部の REST API（郵便番号の検索）を呼び出す
- Webhook の考え方、エラー処理と再実行

今回の課題2で使った `kintone.api` を、くわしく学びます。
