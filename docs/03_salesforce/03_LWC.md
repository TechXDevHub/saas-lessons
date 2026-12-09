# Salesforce③：Lightning Web Components（LWC）

> **#10** ／ 講義6時間 + 課題2時間
> 前提知識: [Salesforce②：Apex・SOQL・テストクラス](02_Apex_SOQL_Testing.md)（#9）

!!! env "使用する環境（確認日：2026-12-09）"
    - 環境: #8 で取得した Salesforce Developer Edition（取得方法と無効になる条件は [Salesforce①](01_Admin_Objects_Flow.md) を参照）
    - この回で新しく入れるもの（どれも無料）
        - Visual Studio Code（VS Code）: [公式サイト](https://code.visualstudio.com/)
        - Salesforce Extension Pack（VS Code の拡張機能）: [公式の説明ページ](https://developer.salesforce.com/tools/vscode)
        - Salesforce CLI（`sf` コマンド）: [公式のダウンロードページ](https://developer.salesforce.com/tools/salesforcecli)
    - Apex の入力補完など一部の機能には Java（JDK）が必要です。必要な版と入れ方は [公式の Java の設定ページ](https://developer.salesforce.com/tools/vscode/en/vscode-desktop/java-setup) で確認してください。
    - 古い `sfdx` コマンドは使いません。この教材のコマンドはすべて `sf` で始まります。
    - 条件や手順は変わることがあります。受講前に公式ページで最新の内容を確認してください。

## 今回のスケジュール（8時間）

| 時間 | 内容 | 対応セクション |
|---|---|---|
| **9:00-10:30** | 開発環境の準備（VS Code・Salesforce CLI・組織の認証・プロジェクトの作成） | セクション1 |
| **10:30-12:00** | LWC の基本と、この回で使う HTML・JavaScript の基礎 | セクション2 |
| **12:00-13:00** | 昼休憩 | — |
| **13:00-14:30** | 研修一覧コンポーネント（Apex から取得して表示）と Lightning ページへの配置 | セクション3 |
| **14:30-16:00** | 親子コンポーネントとイベント、Lightning Data Service | セクション4 |
| **16:00-18:00** | 課題 | — |

## この回のゴール

- LWC の構成（HTML・JavaScript・設定ファイル）を説明できる
- VS Code と Salesforce CLI でプロジェクトを作り、組織を認証し、LWC を作成・デプロイできる
- `@wire` と命令的な呼び出しの2つの方法で、Apex のメソッドを LWC から呼び出せる
- `@api` とカスタムイベントで、親子のコンポーネントの間でデータを受け渡せる
- Lightning Data Service（`lightning-record-form` など）でレコードを表示・編集できる
- 作ったコンポーネントを Lightning アプリケーションビルダーでページに配置できる

---

## はじめに：この回で作るもの

#8 では画面の設定だけで「研修申込管理」アプリを作り、#9 では Apex でトリガーとテストクラスを書きました。
今回は、**画面の部品（コンポーネント）を自分で作ります**。標準の画面でできないこと（研修を選びやすく並べる、申込の入力チェックを工夫する など）を、LWC で補います。

| コンポーネント | 内容 | セクション |
|---|---|---|
| helloTraining | 最初の練習。入力した名前でメッセージを出す | 2 |
| trainingList | Apex から研修の一覧を取得して表で表示する | 3 |
| trainingBrowser / trainingTile | 研修をカードで並べ、選んだ研修の詳細を表示・編集する（親子） | 4 |
| trainingCapacity | 研修のレコードページに「残りの席数」を表示する | 4 |
| applicationForm | 研修を選んで申し込むフォーム（課題） | 課題 |

> **#8・#9 で作ったものを使います。** 研修（Training__c）・申込（Application__c）のオブジェクトと項目、#9 のトリガーが組織に入っていることを確認してください。申込の受講者名は、#8 のとおり標準の名前の項目（`Name`）を使います。

---

## 【9:00-10:30】 セクション1: 開発環境の準備

### 1.1 設定画面での開発と、手元のパソコンでの開発（9:00-9:15）

#8・#9 では、ブラウザの設定画面や開発者コンソールで作業しました。
LWC は、**手元のパソコンでファイルを書き、組織に送る（デプロイする）** 形で開発します。

```mermaid
flowchart LR
  subgraph PC["手元のパソコン"]
    V["VS Code<br>（ファイルを書く）"] --> F["プロジェクトのフォルダ<br>（HTML・JS・XML・Apex）"]
    C["Salesforce CLI<br>（sf コマンド）"]
  end
  subgraph ORG["Salesforce の組織（Developer Edition）"]
    M["メタデータ<br>（オブジェクト・Apex・LWC など）"]
  end
  F -- "デプロイ（sf project deploy start）" --> M
  M -- "取得（sf project retrieve start）" --> F
```

| 用語 | 意味 |
|---|---|
| **メタデータ** | 組織の「設定や部品」の情報。オブジェクト、項目、Apex クラス、LWC、権限セットなど。レコード（データそのもの）は含まない |
| **デプロイ** | 手元のファイルを組織に送り、反映すること |
| **取得（リトリーブ）** | 組織のメタデータを手元のファイルとして取り出すこと |
| **プロジェクト** | メタデータのファイルをまとめて置くフォルダ。決まった構成がある |
| **Salesforce CLI** | コマンドで組織を操作する道具。コマンドは `sf` で始まる |

手元で開発すると、ファイルとして残るので、**変更の履歴を残す・複数の組織に同じ内容を反映する・レビューする**ことができます。実務の開発は、ほとんどがこの形です。

### 1.2 ツールのインストール（9:15-9:40）

!!! handson "ハンズオン：VS Code と Salesforce CLI を入れる"
    1. [VS Code の公式サイト](https://code.visualstudio.com/) から、自分の OS 用のインストーラーをダウンロードして実行する
    2. [Salesforce CLI のダウンロードページ](https://developer.salesforce.com/tools/salesforcecli) から、自分の OS 用のインストーラーをダウンロードして実行する
    3. ターミナル（Windows は PowerShell、macOS は「ターミナル」）を新しく開き、次のコマンドで版が表示されることを確認する（表示されないときは、ターミナルを開き直すか、パソコンを再起動する）
    4. VS Code を起動し、左の **拡張機能**（四角が4つのアイコン）を開く
    5. 検索欄に `Salesforce Extension Pack` と入力し、提供元が Salesforce のものを **インストール** する
    6. VS Code を再起動する
    7. Apex の入力補完を使う場合は、[公式の Java の設定ページ](https://developer.salesforce.com/tools/vscode/en/vscode-desktop/java-setup) に従って JDK を入れる（入れなくても、この回のデプロイは行えます）

```bash
sf --version
```

表示の例（版の数字は時期によって変わります）：

```text
@salesforce/cli/2.x.x darwin-arm64 node-v22.x.x
```

> **表示に `node` と出ますが、Node.js を自分で入れる必要はありません。** Salesforce CLI のインストーラーには、動かすのに必要なものが含まれています。

よく使うコマンドの調べ方も覚えておきます。

```bash
# コマンドの一覧
sf commands
# 特定のコマンドの使い方（例：デプロイ）
sf project deploy start --help
```

### 1.3 プロジェクトの作成（9:40-9:55）

!!! handson "ハンズオン：プロジェクトを作る"
    1. 作業用のフォルダ（例：ホームフォルダの下の `salesforce`）をターミナルで開く
    2. 次のコマンドでプロジェクトを作る
    3. VS Code で **ファイル → フォルダーを開く** から、できた `training-app` フォルダを開く
    4. 左のエクスプローラーで、下の表のフォルダとファイルがあることを確認する

```bash
mkdir -p ~/salesforce
cd ~/salesforce
sf project generate --name training-app --manifest
```

`--manifest` を付けると、取得・デプロイの対象を書く `manifest/package.xml` も作られます（#11 で使います）。

できるフォルダの主なもの：

```text
training-app/
├── sfdx-project.json          ← プロジェクトの設定（どのフォルダにソースがあるか、API の版）
├── manifest/
│   └── package.xml            ← 取得・デプロイの対象の一覧（#11 で使う）
├── scripts/
│   ├── apex/hello.apex        ← 匿名 Apex のサンプル
│   └── soql/account.soql      ← SOQL のサンプル
└── force-app/
    └── main/
        └── default/
            ├── classes/       ← Apex クラス
            ├── lwc/           ← Lightning Web Components
            ├── objects/       ← オブジェクトと項目
            ├── triggers/      ← Apex トリガー
            └── ...（ほかのメタデータの種類ごとのフォルダ）
```

| ファイル・フォルダ | 役割 |
|---|---|
| `sfdx-project.json` | ソースを置くフォルダ（`force-app`）と、API の版（`sourceApiVersion`）を決める |
| `force-app/main/default/` | メタデータの種類ごとにフォルダが分かれている。この形を **ソース形式** と呼ぶ |
| `.forceignore` | 組織に送らない・取得しないファイルを書く |

### 1.4 組織の認証（9:55-10:10）

CLI が組織を操作するには、**「この CLI はあなたの組織を操作してよい」という許可（認証）** が必要です。
ブラウザでログインして許可する方法を使います。仕組み（OAuth 2.0）は #11 でくわしく学びます。

!!! handson "ハンズオン：Developer Edition を認証する"
    1. VS Code で **ターミナル → 新しいターミナル** を開く（プロジェクトのフォルダで開く）
    2. 次のコマンドを実行する。`--alias` は組織に付ける呼び名、`--set-default` は「以降のコマンドの対象をこの組織にする」指定
    3. ブラウザが開くので、#8 の Developer Edition のユーザー名とパスワードでログインする
    4. 「アクセスを許可しますか？」の画面が出たら **許可** をクリックする
    5. ターミナルに `Successfully authorized ...` と表示されたら完了
    6. 続けて、下の確認用のコマンドを実行する

```bash
sf org login web --alias training-dev --set-default
```

```bash
# 認証済みの組織の一覧（training-dev に印が付いていれば既定の組織）
sf org list
# 組織の情報（ユーザー名、インスタンスの URL など）
sf org display --target-org training-dev
# ブラウザで組織を開く（パスワードの入力なしで開ける）
sf org open --target-org training-dev
```

> **`--target-org` は、操作する組織を指定するオプションです。** `--set-default` で既定にした組織を操作するときは省略できます。この教材では、どの組織を操作しているかがわかるように付けて書くことがあります。

### 1.5 #8・#9 で作ったものを取得する（10:10-10:30）

組織にある研修・申込のオブジェクトと、#9 の Apex を手元に取り出します。LWC から Apex を呼ぶときに、手元にも同じものがあると見通しがよくなります。

!!! handson "ハンズオン：メタデータを取得して、デプロイを試す"
    1. 次の取得のコマンドを実行する
    2. `force-app/main/default/objects/Training__c/` を開き、`fields/` の下に項目ごとの XML（例：`Capacity__c.field-meta.xml`）があることを確認する
    3. `force-app/main/default/classes/` に #9 の Apex クラスがあることを確認する
    4. #9 のトリガーのハンドラークラスを開き、先頭のコメントに1行追記して保存する（例：`// #10 で取得を確認`）
    5. 次のデプロイのコマンドで、そのクラスだけを組織に送る
    6. 組織の **設定 → Apex クラス** でそのクラスを開き、追記したコメントが反映されていることを確認する

```bash
# オブジェクト2つと、Apex クラス・トリガーのすべてを取得する
sf project retrieve start --metadata CustomObject:Training__c CustomObject:Application__c ApexClass ApexTrigger --target-org training-dev
```

```bash
# ファイルを指定してデプロイする（クラス名は自分のものに置き換える）
sf project deploy start --source-dir force-app/main/default/classes/ApplicationTriggerHandler.cls --target-org training-dev
```

VS Code の画面からも同じことができます。

| やりたいこと | VS Code での操作 |
|---|---|
| ファイル・フォルダをデプロイする | エクスプローラーで右クリック → **SFDX: Deploy This Source to Org** |
| 組織から取り直す | エクスプローラーで右クリック → **SFDX: Retrieve This Source from Org** |
| コマンドを探して実行する | `Ctrl + Shift + P`（macOS は `Cmd + Shift + P`）でコマンドパレットを開き、`SFDX` と入力する |

> **デプロイは「上書き」です。** 組織で誰かが画面から変えた内容は、手元の古いファイルをデプロイすると消えてしまいます。作業を始めるときは、まず組織から取得して手元を最新にする習慣を付けてください。

---

## 【10:30-12:00】 セクション2: LWC の基本と、HTML・JavaScript の基礎

### 2.1 LWC とは（10:30-10:45）

**Lightning Web Components（LWC）** は、Salesforce の画面に置く部品を作る仕組みです。
Lightning ページ（ホーム、アプリケーションページ、レコードページ）に、標準の部品と同じように並べて使えます。

1つのコンポーネントは、**同じ名前のフォルダに入った3つのファイル** でできています。

```text
force-app/main/default/lwc/
└── helloTraining/
    ├── helloTraining.html          ← 見た目（何をどこに表示するか）
    ├── helloTraining.js            ← 動き（データを持つ、ボタンが押されたら何をするか）
    └── helloTraining.js-meta.xml   ← 設定（どのページに置けるか、表示名、API の版）
```

| ファイル | 役割 | 書く言語 |
|---|---|---|
| `.html` | 画面に出すものを、部品（タグ）の組み合わせで書く | HTML |
| `.js` | 画面に出すデータと、操作されたときの処理を書く | JavaScript |
| `.js-meta.xml` | ページに置けるかどうか、どの種類のページに置けるかを書く | XML |

```mermaid
flowchart LR
  H["HTML<br>表示する"] -- "{greeting} などで<br>JS の値を表示" --> J["JavaScript<br>値と処理"]
  J -- "値が変わると<br>自動で表示し直す" --> H
  H -- "ボタンのクリックなど<br>（イベント）" --> J
  X["js-meta.xml<br>置き場所の設定"] -.-> P["Lightning ページ"]
```

名前の付け方にはルールがあります。

| 場所 | 書き方 | 例 |
|---|---|---|
| フォルダ名・ファイル名 | 先頭は小文字、単語の区切りを大文字（キャメルケース） | `trainingList` |
| HTML の中で別のコンポーネントを使うとき | `c-` を付け、区切りをハイフンにする（ケバブケース） | `<c-training-list>` |
| JavaScript のクラス名 | 先頭も大文字 | `TrainingList` |

### 2.2 この回で使う HTML の基礎（10:45-11:00）

HTML は、画面に出すものを **タグ** で囲んで書きます。

```html
<p class="message">こんにちは</p>
```

| 部分 | 意味 |
|---|---|
| `<p>` と `</p>` | 開始タグと終了タグ。`p` は段落を表す |
| `class="message"` | **属性**。タグに追加の情報を付ける。`class` は見た目の指定（デザインのクラス）に使う |
| `こんにちは` | タグの中身 |

LWC の HTML は、必ず `<template>` で全体を囲みます。そのうえで、次の書き方を使います。

| 書き方 | 意味 | 例 |
|---|---|---|
| `{プロパティ名}` | JavaScript の値を表示する | `<p>{greeting}</p>` |
| `onイベント名={メソッド名}` | 操作されたときに JavaScript のメソッドを呼ぶ | `<lightning-button onclick={handleClick}>` |
| `lwc:if` ／ `lwc:elseif` ／ `lwc:else` | 条件によって表示を切り替える | `<template lwc:if={isFull}>…</template>` |
| `for:each` と `for:item` | 配列の要素の数だけ繰り返して表示する。各要素に `key` が必要 | 下の例 |
| `lightning-` で始まるタグ | Salesforce が用意した **基本コンポーネント**（ボタン、入力欄、表など） | `<lightning-input label="お名前">` |

```html
<template>
    <template for:each={trainings} for:item="training">
        <p key={training.Id}>{training.Name}</p>
    </template>
</template>
```

> **`{ }` の中には計算式を書けません。** `{count + 1}` や `{a == b}` は書けないので、計算は JavaScript の **ゲッター**（2.3 で説明）で行い、その結果を `{ }` で表示します。

見た目は、Salesforce の画面と同じデザインの仕組み **SLDS（Salesforce Lightning Design System）** のクラスを `class` 属性に書いて整えます。

| クラス | 意味 |
|---|---|
| `slds-p-horizontal_small` | 左右に小さい余白 |
| `slds-m-top_small` | 上に小さい間隔 |
| `slds-text-color_error` | エラーの色（赤） |
| `slds-box` | 枠線で囲む |

クラスの一覧は [SLDS の公式サイト](https://www.lightningdesignsystem.com/) で確認できます。

### 2.3 この回で使う JavaScript の基礎（11:00-11:25）

JavaScript は、#9 の Apex と書き方が似ている部分が多い言語です。違うところを中心に見ていきます。

#### 変数

```javascript
const companyName = 'サンプル文具株式会社'; // const：あとから値を変えない変数
let count = 0;                              // let：あとから値を変える変数
count = count + 1;
```

Apex と違い、変数に **型（String、Integer など）を書きません**。

#### 文字列の組み立て

```javascript
const name = '山田';
// バッククォート（`）で囲むと、${ } の中に変数を埋め込める（テンプレートリテラル）
const message = `${name} さん、ようこそ。`;
```

#### オブジェクトと配列

```javascript
// オブジェクト：名前と値の組をまとめたもの
const training = { Id: 'a01xx0000000001', Name: 'ビジネスマナー研修', Capacity__c: 20 };
console.log(training.Name); // → ビジネスマナー研修

// 配列：値を順番に並べたもの
const trainings = [training, { Id: 'a01xx0000000002', Name: 'Excel 入門', Capacity__c: 15 }];
console.log(trainings.length); // → 2

// map：配列の要素を1つずつ変換して、新しい配列を作る
const names = trainings.map((t) => t.Name); // → ['ビジネスマナー研修', 'Excel 入門']
```

Apex から受け取ったレコードは、この **オブジェクトの配列** の形で JavaScript に届きます。項目は `training.Name` のように API 参照名で読みます。

#### 関数（アロー関数）

```javascript
// (引数) => 戻り値 の形で、短く関数を書ける
const double = (n) => n * 2;
double(3); // → 6
```

#### クラス・import・export

```javascript
// 別のファイルの部品を読み込む
import { LightningElement } from 'lwc';

// このファイルの中心となるクラスを外から使えるようにする
export default class HelloTraining extends LightningElement {
    count = 0;              // プロパティ（このコンポーネントが持つ値）

    handleClick() {         // メソッド（処理）
        this.count = this.count + 1; // 自分のプロパティは this. を付けて読み書きする
    }

    get isMany() {          // ゲッター：値のように読める計算結果
        return this.count >= 3;
    }
}
```

| 書き方 | 意味 |
|---|---|
| `import { A } from 'B'` | B という部品から A を読み込む |
| `export default class` | このクラスをコンポーネントとして外に出す |
| `extends LightningElement` | LWC の基本の部品を引き継ぐ（Apex の `extends` と同じ考え方） |
| `this.プロパティ名` | 自分のプロパティ。値を変えると **画面が自動で表示し直される** |
| `get 名前()` | ゲッター。HTML から `{isMany}` のように値として読める |

#### 非同期処理（async と await）

サーバー（Salesforce の組織）にデータを問い合わせると、答えが返るまで少し時間がかかります。
JavaScript では、待っている間も画面が固まらないように **非同期** で処理します。

```javascript
async handleSave() {               // async：中で await を使う関数に付ける
    try {
        const result = await saveData(); // await：答えが返るまで待つ（画面は固まらない）
        console.log(result);
    } catch (error) {
        console.log(error);        // 失敗したときはここに来る（Apex の try-catch と同じ）
    }
}
```

この回では、命令的な Apex の呼び出し（セクション3と課題）でこの書き方を使います。

#### デコレーター（LWC だけの書き方）

プロパティやメソッドの前に `@` で始まる印を付けると、特別な意味を持ちます。

| デコレーター | 意味 | 使うセクション |
|---|---|---|
| `@api` | 外（親のコンポーネントや、ページの設定画面）から値を渡せるプロパティにする | 2.4、4.2 |
| `@wire` | Salesforce のデータを自動で取得して、プロパティやメソッドに届ける | 3.3、4.5 |

### 2.4 ハンズオン：最初のコンポーネント（11:25-12:00）

名前を入力するとメッセージが変わり、ボタンで人数を数えるコンポーネントを作ります。

!!! handson "ハンズオン：helloTraining を作ってデプロイする"
    1. VS Code のターミナルで、下のコンポーネント作成のコマンドを実行する（コマンドパレットの **SFDX: Create Lightning Web Component** でも作れる）
    2. `force-app/main/default/lwc/helloTraining/` にできた3つのファイルを、下のコードで置き換えて保存する
    3. 下のデプロイのコマンドを実行し、`Status: Succeeded` と表示されることを確認する
    4. 組織で **設定 → クイック検索に「Lightning アプリケーションビルダー」と入力 → Lightning アプリケーションビルダー** を開く
    5. **新規** をクリックし、**アプリケーションページ** を選んで **次へ**
    6. 表示ラベルに `研修ポータル` と入力して **次へ**、テンプレートは **1つの領域** を選んで **完了**
    7. 左の部品の一覧の **カスタム** の下にある **研修のあいさつ** を、中央の領域にドラッグする
    8. 右側のプロパティで、タイトルや定員を変えられることを確認する
    9. **保存** → **有効化** をクリックし、表示される画面でこのページを **研修申込管理** アプリのナビゲーションに追加して保存する
    10. 研修申込管理アプリを開き、**研修ポータル** タブで動きを確認する（名前を入力する、ボタンを押す）

```bash
sf lightning generate component --name helloTraining --type lwc --output-dir force-app/main/default/lwc
```

**helloTraining.html**

```html
<template>
    <lightning-card title={title} icon-name="standard:event">
        <div class="slds-p-horizontal_small">
            <lightning-input
                label="お名前"
                value={attendeeName}
                onchange={handleNameChange}
            ></lightning-input>
            <p class="slds-m-top_small">{greeting}</p>

            <lightning-button
                class="slds-m-top_small"
                label="申込人数を1増やす"
                onclick={handleCountUp}
                disabled={isFull}
            ></lightning-button>
            <p class="slds-m-top_small">現在の申込人数：{count} 人</p>

            <template lwc:if={isFull}>
                <p class="slds-text-color_error">定員（{capacity} 人）に達しました。</p>
            </template>
        </div>
    </lightning-card>
</template>
```

**helloTraining.js**

```javascript
import { LightningElement, api } from 'lwc';

export default class HelloTraining extends LightningElement {
    // ページの設定画面（Lightning アプリケーションビルダー）から変えられる値
    @api title = '研修申込のお知らせ';
    @api capacity = 3;

    // このコンポーネントの中だけで使う値
    attendeeName = '';
    count = 0;

    // 入力欄の値が変わったときに呼ばれる
    handleNameChange(event) {
        // event.target は、操作された部品（ここでは lightning-input）
        this.attendeeName = event.target.value;
    }

    // ボタンが押されたときに呼ばれる
    handleCountUp() {
        if (!this.isFull) {
            this.count = this.count + 1;
        }
    }

    get greeting() {
        if (this.attendeeName) {
            return `${this.attendeeName} さん、ようこそ。`;
        }
        return 'お名前を入力してください。';
    }

    get isFull() {
        return this.count >= this.capacity;
    }
}
```

**helloTraining.js-meta.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>66.0</apiVersion>
    <isExposed>true</isExposed>
    <masterLabel>研修のあいさつ</masterLabel>
    <description>名前の入力と人数の数え方を練習するコンポーネント</description>
    <targets>
        <target>lightning__AppPage</target>
        <target>lightning__HomePage</target>
    </targets>
    <targetConfigs>
        <targetConfig targets="lightning__AppPage,lightning__HomePage">
            <property name="title" type="String" label="タイトル" default="研修申込のお知らせ"/>
            <property name="capacity" type="Integer" label="定員" default="3"/>
        </targetConfig>
    </targetConfigs>
</LightningComponentBundle>
```

```bash
sf project deploy start --source-dir force-app/main/default/lwc/helloTraining --target-org training-dev
```

設定ファイルの主な項目：

| 項目 | 意味 |
|---|---|
| `apiVersion` | このコンポーネントが使う API の版。コマンドで作ったときの値のままでよい |
| `isExposed` | `true` にすると、Lightning アプリケーションビルダーの部品の一覧に出る。ほかのコンポーネントの中だけで使う部品は `false` |
| `masterLabel` | 部品の一覧に表示される名前 |
| `targets` | 置けるページの種類。`lightning__AppPage`（アプリケーションページ）、`lightning__HomePage`（ホーム）、`lightning__RecordPage`（レコードページ） |
| `targetConfigs` | ページの種類ごとの追加の設定。`property` で、`@api` のプロパティを設定画面から変えられるようにする |

> **変更が画面に出ないときは、ブラウザを再読み込みしてください。** Salesforce の画面は部品を一時的に保存（キャッシュ）しているため、デプロイ直後は古い表示のままのことがあります。

---

## 【13:00-14:30】 セクション3: 研修一覧コンポーネントと Lightning ページへの配置

### 3.1 LWC から Apex を呼ぶ2つの方法（13:00-13:15）

LWC は画面の部品なので、データベースのデータは、**サーバー側の Apex** に取ってきてもらいます。

```mermaid
sequenceDiagram
  participant U as 利用者のブラウザ（LWC）
  participant A as Apex（TrainingController）
  participant D as データベース（研修）
  U->>A: getTrainings() を呼ぶ
  A->>D: SOQL で研修を検索
  D-->>A: 研修のレコード
  A-->>U: 研修のリスト（オブジェクトの配列）
  U->>U: 表に表示する
```

LWC から呼べる Apex のメソッドには、次の条件があります。

- `public` または `global` の **static** メソッドである
- `@AuraEnabled` が付いている
- データを読むだけのメソッドは `@AuraEnabled(cacheable=true)` にする。ブラウザに結果を一時保存（キャッシュ）して速く表示でき、`@wire` で呼べるようになる

呼び出し方は2つあります。

| | `@wire`（ワイヤー） | 命令的な呼び出し |
|---|---|---|
| いつ呼ばれるか | コンポーネントが表示されたとき、引数が変わったとき、**自動で** | ボタンのクリックなど、**呼びたいときに自分で** |
| Apex 側の条件 | `cacheable=true` が必要 | どちらでもよい |
| データの登録・更新 | できない（読むだけ） | できる（`cacheable=true` を付けないメソッドを呼ぶ） |
| 使う場面 | 一覧や詳細の表示 | 登録ボタン、検索ボタン |

命令的な呼び出しは、`import` したメソッドを普通の関数のように呼び、`await` で結果を待ちます。

```javascript
import applyForTraining from '@salesforce/apex/ApplicationController.applyForTraining';

// メソッドの引数は、Apex の引数名をキーにしたオブジェクトで渡す
const newId = await applyForTraining({ trainingId: this.trainingId, attendeeName: '山田 太郎', email: 'yamada@example.com' });
```

課題では、この命令的な呼び出しで申込を登録します。

### 3.2 ハンズオン：Apex コントローラーを作る（13:15-13:35）

LWC から呼ばれる Apex クラスを **コントローラー** と呼びます。研修を取得するメソッドを2つ用意します。

!!! handson "ハンズオン：TrainingController を作る"
    1. 下のコマンドで、Apex クラスとテストクラスの雛形を作る
    2. 2つのファイルを下のコードで置き換えて保存する
    3. 下のデプロイのコマンドを実行する
    4. 下のテストのコマンドを実行し、テストが成功し、カバレッジが 100% であることを確認する

```bash
sf apex generate class --name TrainingController --output-dir force-app/main/default/classes
sf apex generate class --name TrainingControllerTest --output-dir force-app/main/default/classes
```

**TrainingController.cls**

```apex
public with sharing class TrainingController {

    // すべての研修を開催日の順に返す（一覧表示用）
    @AuraEnabled(cacheable=true)
    public static List<Training__c> getTrainings() {
        return [
            SELECT Id, Name, Date__c, Capacity__c, Status__c, Application_Count__c
            FROM Training__c
            ORDER BY Date__c ASC
            LIMIT 200
        ];
    }

    // 今日以降に開催される「募集中」の研修を返す（申込フォーム用）
    @AuraEnabled(cacheable=true)
    public static List<Training__c> getOpenTrainings() {
        return [
            SELECT Id, Name, Date__c, Capacity__c, Application_Count__c
            FROM Training__c
            WHERE Status__c = '募集中' AND Date__c >= TODAY
            ORDER BY Date__c ASC
            LIMIT 200
        ];
    }
}
```

**TrainingControllerTest.cls**

```apex
@IsTest
private class TrainingControllerTest {

    @TestSetup
    static void setup() {
        insert new List<Training__c>{
            new Training__c(Name = 'ビジネスマナー研修', Date__c = Date.today().addDays(10), Capacity__c = 20, Status__c = '募集中'),
            new Training__c(Name = 'Excel 入門', Date__c = Date.today().addDays(20), Capacity__c = 15, Status__c = '確定'),
            new Training__c(Name = '終了した研修', Date__c = Date.today().addDays(-5), Capacity__c = 10, Status__c = '募集中')
        };
    }

    @IsTest
    static void getTrainingsReturnsAll() {
        Test.startTest();
        List<Training__c> results = TrainingController.getTrainings();
        Test.stopTest();

        Assert.areEqual(3, results.size(), 'すべての研修が返ること');
        Assert.areEqual('終了した研修', results[0].Name, '開催日の古い順に並ぶこと');
    }

    @IsTest
    static void getOpenTrainingsReturnsOnlyOpenAndFuture() {
        Test.startTest();
        List<Training__c> results = TrainingController.getOpenTrainings();
        Test.stopTest();

        Assert.areEqual(1, results.size(), '今日以降の募集中の研修だけが返ること');
        Assert.areEqual('ビジネスマナー研修', results[0].Name);
    }
}
```

```bash
sf project deploy start --source-dir force-app/main/default/classes --target-org training-dev
sf apex run test --class-names TrainingControllerTest --result-format human --code-coverage --wait 10 --target-org training-dev
```

> **#8 の入力規則や #9 のトリガーで、テストデータの登録が失敗する場合があります。** たとえば「開催日は今日以降」という入力規則を作っていたら、3件目（過去の日付）は登録できません。その場合は、エラーの内容を読んで、自分の組織のルールに合うようにテストデータを直してください。

### 3.3 ハンズオン：研修一覧コンポーネントを作る（13:35-14:05）

`@wire` で `getTrainings` を呼び、結果を表（`lightning-datatable`）で表示します。

!!! handson "ハンズオン：trainingList を作る"
    1. 下のコマンドでコンポーネントを作る
    2. 3つのファイルを下のコードで置き換えて保存する
    3. デプロイする

```bash
sf lightning generate component --name trainingList --type lwc --output-dir force-app/main/default/lwc
```

**trainingList.html**

```html
<template>
    <lightning-card title="研修一覧" icon-name="standard:event">
        <lightning-button
            slot="actions"
            label="最新の情報に更新"
            onclick={handleRefresh}
        ></lightning-button>

        <div class="slds-p-horizontal_small">
            <template lwc:if={errorMessage}>
                <p class="slds-text-color_error">{errorMessage}</p>
            </template>
            <template lwc:elseif={hasTrainings}>
                <lightning-datatable
                    key-field="Id"
                    data={trainings}
                    columns={columns}
                    hide-checkbox-column
                ></lightning-datatable>
            </template>
            <template lwc:else>
                <p>表示できる研修はありません。</p>
            </template>
        </div>
    </lightning-card>
</template>
```

**trainingList.js**

```javascript
import { LightningElement, wire } from 'lwc';
import { refreshApex } from '@salesforce/apex';
import getTrainings from '@salesforce/apex/TrainingController.getTrainings';

// 表の列の定義。fieldName は Apex から届くレコードの項目の API 参照名
const COLUMNS = [
    { label: '研修名', fieldName: 'Name', type: 'text' },
    { label: '開催日', fieldName: 'Date__c', type: 'date-local' },
    { label: '定員', fieldName: 'Capacity__c', type: 'number' },
    { label: '申込数', fieldName: 'Application_Count__c', type: 'number' },
    { label: '状態', fieldName: 'Status__c', type: 'text' }
];

export default class TrainingList extends LightningElement {
    columns = COLUMNS;
    trainings = [];
    errorMessage;
    wiredResult; // 再取得（refreshApex）のために、@wire の結果をそのまま取っておく

    // コンポーネントが表示されると自動で getTrainings が呼ばれ、結果がこのメソッドに届く
    @wire(getTrainings)
    wiredTrainings(result) {
        this.wiredResult = result;
        const { data, error } = result; // result.data と result.error を取り出す
        if (data) {
            this.trainings = data;
            this.errorMessage = undefined;
        } else if (error) {
            this.trainings = [];
            this.errorMessage = this.reduceError(error);
        }
    }

    get hasTrainings() {
        return this.trainings.length > 0;
    }

    // キャッシュを捨てて、Apex をもう一度呼ぶ
    handleRefresh() {
        return refreshApex(this.wiredResult);
    }

    // Apex のエラーから、利用者に見せるメッセージを取り出す
    reduceError(error) {
        if (error && error.body && error.body.message) {
            return error.body.message;
        }
        return '研修の取得に失敗しました。';
    }
}
```

**trainingList.js-meta.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>66.0</apiVersion>
    <isExposed>true</isExposed>
    <masterLabel>研修一覧</masterLabel>
    <description>研修を開催日の順に表で表示する</description>
    <targets>
        <target>lightning__AppPage</target>
        <target>lightning__HomePage</target>
    </targets>
</LightningComponentBundle>
```

```bash
sf project deploy start --source-dir force-app/main/default/lwc/trainingList --target-org training-dev
```

コードのポイント：

| 箇所 | 説明 |
|---|---|
| `import getTrainings from '@salesforce/apex/TrainingController.getTrainings'` | `@salesforce/apex/クラス名.メソッド名` の形で Apex のメソッドを読み込む |
| `@wire(getTrainings)` | 自動で呼び、結果を `{ data, error }` の形で届ける。成功なら `data`、失敗なら `error` に値が入る |
| `type: 'date-local'` | 日付の項目を、利用者の地域の書き方（例：2027/01/20）で表示する |
| `slot="actions"` | `lightning-card` の右上（操作のボタンを置く場所）に表示する |
| `refreshApex` | `cacheable=true` の結果はキャッシュされるため、ほかの画面で研修を追加しても自動では変わらない。再取得したいときに使う |

### 3.4 ハンズオン：Lightning ページに配置する（14:05-14:20）

!!! handson "ハンズオン：研修ポータルに研修一覧を置く"
    1. 研修申込管理アプリの **研修ポータル** タブを開く
    2. 右上の歯車のアイコン → **編集ページ** をクリックする（Lightning アプリケーションビルダーが開く）
    3. 左の **カスタム** の下の **研修一覧** を、研修のあいさつの上にドラッグする
    4. 研修のあいさつを選び、右上のごみ箱のアイコン（または Delete キー）でページから外す
    5. **保存** をクリックし、**戻る** でアプリに戻る
    6. 研修一覧が表示されることを確認する
    7. 別のタブで研修を1件追加し、研修ポータルに戻って **最新の情報に更新** を押すと、追加した研修が表に出ることを確認する

Lightning アプリケーションビルダーで作れるページの種類は次のとおりです。

| ページの種類 | 置く場所 | meta.xml の target |
|---|---|---|
| アプリケーションページ | アプリのタブとして表示する独立したページ | `lightning__AppPage` |
| ホームページ | アプリのホーム | `lightning__HomePage` |
| レコードページ | レコードの詳細画面（研修1件の画面 など） | `lightning__RecordPage` |

> **ページは「有効化」しないと利用者に表示されません。** 保存しただけでは、作った人の編集画面にしか出ません。どのアプリ・どのプロファイルに表示するかは、有効化の画面で決めます。

### 3.5 Apex を呼ぶときの注意（14:20-14:30）

| 注意点 | 内容 |
|---|---|
| 共有のルールを守る | コントローラーは `with sharing` にする。利用者が見てよいレコードだけを返すため |
| 件数を絞る | 画面に何万件も返さない。`LIMIT` を付け、必要なら検索条件や「次のページ」の仕組みを作る |
| 項目の権限 | 利用者に見る権限がない項目を返さないようにする。SOQL に `WITH USER_MODE` を付けると、利用者の権限で検索できる（[公式の説明](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_enforce_usermode.htm)） |
| エラーの伝え方 | Apex で `AuraHandledException` を投げると、そのメッセージが LWC の `error.body.message` に届く（課題で使う） |
| テスト | LWC から呼ばれる Apex にも、#9 と同じようにテストクラスが必要 |

---

## 【14:30-16:00】 セクション4: 親子コンポーネントとイベント、Lightning Data Service

### 4.1 コンポーネントを分ける（14:30-14:45）

画面が大きくなると、1つのコンポーネントにすべてを書くと読みにくくなります。
**役割ごとに小さな部品に分け、組み合わせて使う** のが LWC の基本の考え方です。

この節では、研修をカードで並べ、選んだ研修の詳細を右に出す画面を作ります。

```mermaid
flowchart LR
  subgraph P["trainingBrowser（親）"]
    direction TB
    L["研修の一覧を持つ<br>選ばれた研修の ID を持つ"]
    T1["trainingTile（子）<br>研修1件"]
    T2["trainingTile（子）<br>研修1件"]
    R["lightning-record-form<br>選んだ研修の詳細"]
  end
  L -- "@api で研修を渡す（親→子）" --> T1
  L -- "@api で研修を渡す（親→子）" --> T2
  T1 -- "select イベント（子→親）" --> L
  L -- "ID を渡す" --> R
```

| 向き | 方法 |
|---|---|
| 親 → 子 | 子のプロパティに `@api` を付け、親の HTML で属性として値を渡す |
| 子 → 親 | 子が **カスタムイベント** を発生させ、親がそれを受け取る |

> **子は、親から受け取った値を書き換えません。** `@api` のプロパティは親の持ち物です。子は「選ばれました」とイベントで知らせ、値を変えるのは親の仕事にします。データの持ち主を1か所にすると、不具合の原因を追いやすくなります。

### 4.2 ハンズオン：子のコンポーネント（14:45-15:05）

研修1件をカードで表示する `trainingTile` を作ります。ほかのコンポーネントの中だけで使うので、ページには置きません（`isExposed` は `false`）。

```bash
sf lightning generate component --name trainingTile --type lwc --output-dir force-app/main/default/lwc
```

**trainingTile.html**

```html
<template>
    <div class={tileClass}>
        <p class="slds-text-heading_small">{training.Name}</p>
        <p>開催日：{training.Date__c}</p>
        <p>申込：{applicationCount} ／ 定員 {training.Capacity__c} 人</p>
        <lightning-button
            class="slds-m-top_x-small"
            label="詳細を見る"
            onclick={handleSelect}
        ></lightning-button>
    </div>
</template>
```

**trainingTile.js**

```javascript
import { LightningElement, api } from 'lwc';

export default class TrainingTile extends LightningElement {
    // 親から受け取る値
    @api training;          // 研修のレコード1件
    @api selected = false;  // 選ばれているかどうか

    get applicationCount() {
        // 申込数が空のときは 0 と表示する
        return this.training.Application_Count__c ? this.training.Application_Count__c : 0;
    }

    get tileClass() {
        // 選ばれているカードは背景に色を付ける
        return this.selected
            ? 'slds-box slds-theme_shade slds-m-bottom_x-small'
            : 'slds-box slds-m-bottom_x-small';
    }

    handleSelect() {
        // 「select」という名前のイベントを発生させ、選ばれた研修の ID を detail に入れて親に知らせる
        const selectEvent = new CustomEvent('select', {
            detail: { trainingId: this.training.Id }
        });
        this.dispatchEvent(selectEvent);
    }
}
```

**trainingTile.js-meta.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>66.0</apiVersion>
    <isExposed>false</isExposed>
</LightningComponentBundle>
```

カスタムイベントの書き方：

| 部分 | 意味 |
|---|---|
| `new CustomEvent('select', …)` | `select` という名前のイベントを作る。名前は小文字だけにする（ハイフンや大文字は使わない） |
| `detail: { … }` | 親に渡したいデータを入れる |
| `this.dispatchEvent(…)` | イベントを発生させる |
| 親の HTML の `onselect={…}` | 親は `on` + イベント名 の属性で受け取る |

### 4.3 ハンズオン：親のコンポーネントと Lightning Data Service（15:05-15:35）

親の `trainingBrowser` は、研修の一覧を `@wire` で取得し、子を並べます。子から `select` イベントを受けたら、選ばれた研修を右側に **`lightning-record-form`** で表示します。

#### Lightning Data Service（LDS）とは

**Lightning Data Service** は、Apex を書かずにレコード1件を表示・編集・作成できる仕組みです。

| 部品・機能 | できること |
|---|---|
| `lightning-record-form` | 項目を指定するだけで、表示・編集の画面を自動で作る |
| `lightning-record-view-form` / `lightning-record-edit-form` | 項目の並べ方を自分で決めて、表示・編集の画面を作る |
| `getRecord`（`lightning/uiRecordApi`） | レコード1件の項目の値を `@wire` で取得する（4.5 で使う） |
| `createRecord` / `updateRecord` | JavaScript からレコードを作成・更新する |

LDS には、次の良い点があります。

- 項目の権限・共有のルールを自動で守る（見られない項目は表示されない）
- 同じレコードを表示している部品どうしで、キャッシュを共有する（片方で更新すると、もう片方も新しい値になる）
- Apex のテストクラスがいらない

**1件のレコードの表示・編集は LDS、複数件の検索や複雑な処理は Apex** と使い分けるのが基本です。

```bash
sf lightning generate component --name trainingBrowser --type lwc --output-dir force-app/main/default/lwc
```

**trainingBrowser.html**

```html
<template>
    <lightning-card title="研修を探す" icon-name="standard:event">
        <div class="slds-grid slds-wrap slds-gutters slds-p-horizontal_small">
            <!-- 左：研修のカードの一覧 -->
            <div class="slds-col slds-size_1-of-1 slds-medium-size_1-of-2">
                <template lwc:if={errorMessage}>
                    <p class="slds-text-color_error">{errorMessage}</p>
                </template>
                <template for:each={tiles} for:item="tile">
                    <c-training-tile
                        key={tile.key}
                        training={tile.training}
                        selected={tile.selected}
                        onselect={handleSelect}
                    ></c-training-tile>
                </template>
            </div>

            <!-- 右：選んだ研修の詳細（Lightning Data Service） -->
            <div class="slds-col slds-size_1-of-1 slds-medium-size_1-of-2">
                <template lwc:if={selectedTrainingId}>
                    <lightning-record-form
                        record-id={selectedTrainingId}
                        object-api-name={objectApiName}
                        fields={fields}
                        columns="1"
                        mode="view"
                        onsuccess={handleSuccess}
                    ></lightning-record-form>
                </template>
                <template lwc:else>
                    <p>左の一覧から研修を選んでください。</p>
                </template>
            </div>
        </div>
    </lightning-card>
</template>
```

**trainingBrowser.js**

```javascript
import { LightningElement, wire } from 'lwc';
import { refreshApex } from '@salesforce/apex';
import getTrainings from '@salesforce/apex/TrainingController.getTrainings';

// オブジェクトと項目を import しておくと、項目の削除や名前の変更をデプロイ時に検出できる
import TRAINING_OBJECT from '@salesforce/schema/Training__c';
import NAME_FIELD from '@salesforce/schema/Training__c.Name';
import DATE_FIELD from '@salesforce/schema/Training__c.Date__c';
import CAPACITY_FIELD from '@salesforce/schema/Training__c.Capacity__c';
import STATUS_FIELD from '@salesforce/schema/Training__c.Status__c';
import COUNT_FIELD from '@salesforce/schema/Training__c.Application_Count__c';

export default class TrainingBrowser extends LightningElement {
    objectApiName = TRAINING_OBJECT;
    fields = [NAME_FIELD, DATE_FIELD, CAPACITY_FIELD, STATUS_FIELD, COUNT_FIELD];

    trainings = [];
    selectedTrainingId;
    errorMessage;
    wiredResult;

    @wire(getTrainings)
    wiredTrainings(result) {
        this.wiredResult = result;
        const { data, error } = result;
        if (data) {
            this.trainings = data;
            this.errorMessage = undefined;
        } else if (error) {
            this.trainings = [];
            this.errorMessage = error.body ? error.body.message : '研修の取得に失敗しました。';
        }
    }

    // 子に渡すための形に変換する（選ばれているかどうかを付け足す）
    get tiles() {
        return this.trainings.map((training) => ({
            key: training.Id,
            training: training,
            selected: training.Id === this.selectedTrainingId
        }));
    }

    // 子の select イベントを受け取る
    handleSelect(event) {
        this.selectedTrainingId = event.detail.trainingId;
    }

    // 右側のフォームで研修を編集・保存したら、左の一覧も取り直す
    handleSuccess() {
        return refreshApex(this.wiredResult);
    }
}
```

**trainingBrowser.js-meta.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>66.0</apiVersion>
    <isExposed>true</isExposed>
    <masterLabel>研修を探す</masterLabel>
    <description>研修をカードで並べ、選んだ研修の詳細を表示・編集する</description>
    <targets>
        <target>lightning__AppPage</target>
        <target>lightning__HomePage</target>
    </targets>
</LightningComponentBundle>
```

!!! handson "ハンズオン：trainingBrowser をデプロイして動かす"
    1. 下のコマンドで、子と親をまとめてデプロイする（`lwc` フォルダごと送る）
    2. 研修ポータルの **編集ページ** を開き、**研修を探す** をページに追加して保存する
    3. カードの **詳細を見る** を押すと、右側に研修の詳細が出て、押したカードの背景の色が変わることを確認する
    4. 右側の詳細で鉛筆のアイコンを押し、定員を変えて **保存** する
    5. 左のカードの定員の表示も変わることを確認する（`handleSuccess` で一覧を取り直しているため）

```bash
sf project deploy start --source-dir force-app/main/default/lwc --target-org training-dev
```

> **`for:each` の `key` には、重ならない値を使います。** LWC は `key` で「どの要素が変わったか」を見分けて、変わった所だけを表示し直します。レコードの ID が最適です。

### 4.4 イベントの伝わり方（15:35-15:45）

カスタムイベントは、初期の設定では **すぐ上の親にだけ** 伝わります。孫から祖父母に知らせたいときは、途中の親が受け取って、もう一度イベントを発生させるのが基本です。

```mermaid
flowchart BT
  G["孫"] -- "イベント" --> C["子"]
  C -- "受け取って、改めて<br>イベントを発生させる" --> P["親"]
```

| オプション | 意味 |
|---|---|
| `bubbles: true` | イベントが親のさらに親へと伝わっていく |
| `composed: true` | コンポーネントの境界を越えて伝わる |

どちらも、意図しない所までイベントが届く原因になるので、必要なときだけ使います。
コンポーネントどうしが親子の関係にないとき（ページ上で別々に置いた部品どうし）は、**Lightning Message Service** という仕組みで知らせ合います。くわしくは [LWC の公式ドキュメント](https://developer.salesforce.com/docs/platform/lwc/guide) を参照してください。

### 4.5 ハンズオン：レコードページに置くコンポーネント（15:45-16:00）

研修のレコードページに、「残りの席数」を表示する部品を置きます。
レコードページに置いたコンポーネントは、`@api recordId` と書くだけで、**表示中のレコードの ID** を受け取れます。

```bash
sf lightning generate component --name trainingCapacity --type lwc --output-dir force-app/main/default/lwc
```

**trainingCapacity.html**

```html
<template>
    <lightning-card title="申込の状況" icon-name="standard:event">
        <div class="slds-p-horizontal_small">
            <template lwc:if={training.data}>
                <p>定員：{capacity} 人 ／ 申込：{count} 人</p>
                <template lwc:if={isFull}>
                    <p class="slds-text-color_error slds-text-heading_small">満席です</p>
                </template>
                <template lwc:else>
                    <p class="slds-text-heading_small">残り {remaining} 席</p>
                </template>
            </template>
            <template lwc:elseif={training.error}>
                <p class="slds-text-color_error">研修の情報を取得できませんでした。</p>
            </template>
        </div>
    </lightning-card>
</template>
```

**trainingCapacity.js**

```javascript
import { LightningElement, api, wire } from 'lwc';
import { getRecord, getFieldValue } from 'lightning/uiRecordApi';
import CAPACITY_FIELD from '@salesforce/schema/Training__c.Capacity__c';
import COUNT_FIELD from '@salesforce/schema/Training__c.Application_Count__c';

const FIELDS = [CAPACITY_FIELD, COUNT_FIELD];

export default class TrainingCapacity extends LightningElement {
    // レコードページに置くと、表示中のレコードの ID が自動で入る
    @api recordId;

    // '$recordId' のように $ を付けると、recordId が変わったときに自動で取り直す
    @wire(getRecord, { recordId: '$recordId', fields: FIELDS })
    training;

    get capacity() {
        const value = getFieldValue(this.training.data, CAPACITY_FIELD);
        return value ? value : 0;
    }

    get count() {
        const value = getFieldValue(this.training.data, COUNT_FIELD);
        return value ? value : 0;
    }

    get remaining() {
        return Math.max(this.capacity - this.count, 0);
    }

    get isFull() {
        return this.capacity > 0 && this.count >= this.capacity;
    }
}
```

**trainingCapacity.js-meta.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>66.0</apiVersion>
    <isExposed>true</isExposed>
    <masterLabel>申込の状況</masterLabel>
    <description>研修の定員と申込数から、残りの席数を表示する</description>
    <targets>
        <target>lightning__RecordPage</target>
    </targets>
    <targetConfigs>
        <targetConfig targets="lightning__RecordPage">
            <objects>
                <object>Training__c</object>
            </objects>
        </targetConfig>
    </targetConfigs>
</LightningComponentBundle>
```

!!! handson "ハンズオン：研修のレコードページに置く"
    1. `trainingCapacity` をデプロイする
    2. 研修のレコードを1件開き、歯車のアイコン → **編集ページ** をクリックする
    3. **申込の状況** を、右側の列の一番上にドラッグする
    4. **保存** をクリックする。初めて編集したときは **有効化** を求められるので、**組織のデフォルトとして割り当て** を選んで進める
    5. レコードページに戻り、残りの席数が表示されることを確認する
    6. 関連リストから申込を1件追加し、残りの席数が変わることを確認する（変わらないときはページを再読み込みする）

`objects` で `Training__c` を指定したので、この部品は研修のレコードページの編集画面にだけ表示されます。ほかのオブジェクトのページには置けません。

---

## 【16:00-18:00】 課題

### 課題1: 研修を選んで申込できるフォームを作る（80分）

次の仕様で、申込フォームのコンポーネント `applicationForm` を作り、研修ポータルに置いてください。

| 仕様 | 内容 |
|---|---|
| 研修の選択 | 「今日以降に開催される、募集中の研修」を選択リスト（`lightning-combobox`）で選ぶ。選択肢は「研修名（開催日）」と表示する |
| 入力項目 | 受講者名、メール（どちらも必須） |
| 入力チェック | 未入力の項目、メールの形式の誤りは、入力欄の下にメッセージを出し、登録しない |
| 登録 | **申し込む** ボタンで、Apex を命令的に呼び出して申込（Application__c）を1件作る |
| 成功したとき | 画面の上部に完了のメッセージ（トースト）を出し、入力欄を空にする |
| 失敗したとき | #9 のトリガーの「定員を超える申込は拒否」などのエラーメッセージを、フォームの上に赤字で表示する |
| 二重登録の防止 | 登録の処理中は **申し込む** ボタンを押せないようにする |

ヒント：

- 研修の選択肢は、セクション3で作った `TrainingController.getOpenTrainings` を `@wire` で使う
- 入力欄の `required` 属性と `reportValidity()` で入力チェックをする
- トーストは `lightning/platformShowToastEvent` の `ShowToastEvent` を使う
- Apex のテストクラスも書く

<details markdown>
<summary>解答例</summary>

**ApplicationController.cls**

```apex
public with sharing class ApplicationController {

    // 申込を1件作り、作った申込の ID を返す（LWC から命令的に呼ぶので cacheable は付けない）
    @AuraEnabled
    public static Id applyForTraining(Id trainingId, String attendeeName, String email) {
        if (trainingId == null || String.isBlank(attendeeName) || String.isBlank(email)) {
            throw newError('研修・受講者名・メールはすべて入力してください。');
        }

        Application__c application = new Application__c(
            Training__c = trainingId,
            Name = attendeeName.trim(),
            Email__c = email.trim()
        );

        try {
            insert application;
        } catch (DmlException e) {
            // 入力規則やトリガーの addError のメッセージを、そのまま画面に伝える
            throw newError(e.getDmlMessage(0));
        }
        return application.Id;
    }

    // LWC にメッセージを届けるための例外を作る
    private static AuraHandledException newError(String message) {
        AuraHandledException error = new AuraHandledException(message);
        error.setMessage(message); // テストで getMessage() を確認できるようにする
        return error;
    }
}
```

**ApplicationControllerTest.cls**

```apex
@IsTest
private class ApplicationControllerTest {

    @TestSetup
    static void setup() {
        insert new Training__c(
            Name = 'ビジネスマナー研修',
            Date__c = Date.today().addDays(10),
            Capacity__c = 20,
            Status__c = '募集中'
        );
    }

    @IsTest
    static void applyCreatesApplication() {
        Training__c training = [SELECT Id FROM Training__c LIMIT 1];

        Test.startTest();
        Id applicationId = ApplicationController.applyForTraining(training.Id, '  山田 太郎 ', 'yamada@example.com');
        Test.stopTest();

        Application__c created = [
            SELECT Training__c, Name, Email__c
            FROM Application__c
            WHERE Id = :applicationId
        ];
        Assert.areEqual(training.Id, created.Training__c);
        Assert.areEqual('山田 太郎', created.Name, '前後の空白が除かれること');
        Assert.areEqual('yamada@example.com', created.Email__c);
    }

    @IsTest
    static void applyWithBlankNameThrowsError() {
        Training__c training = [SELECT Id FROM Training__c LIMIT 1];

        Test.startTest();
        try {
            ApplicationController.applyForTraining(training.Id, ' ', 'yamada@example.com');
            Assert.fail('例外が発生するはず');
        } catch (AuraHandledException e) {
            Assert.areEqual('研修・受講者名・メールはすべて入力してください。', e.getMessage());
        }
        Test.stopTest();

        Assert.areEqual(0, [SELECT COUNT() FROM Application__c], '申込は作られないこと');
    }

    @IsTest
    static void applyWithInvalidEmailThrowsError() {
        Training__c training = [SELECT Id FROM Training__c LIMIT 1];

        Test.startTest();
        try {
            // メール型の項目に形式の誤った値を入れると、insert が DmlException になる
            ApplicationController.applyForTraining(training.Id, '山田 太郎', 'not-an-email');
            Assert.fail('例外が発生するはず');
        } catch (AuraHandledException e) {
            Assert.isTrue(String.isNotBlank(e.getMessage()), 'エラーメッセージが返ること');
        }
        Test.stopTest();
    }
}
```

> 3つ目のテストは、#8 でメール（Email__c）を **メール** 型の項目で作った場合のものです。テキスト型で作った場合は、このテストを外してください。

**applicationForm.html**

```html
<template>
    <lightning-card title="研修申込フォーム" icon-name="standard:event">
        <div class="slds-p-horizontal_small">
            <template lwc:if={errorMessage}>
                <div class="slds-box slds-theme_error slds-m-bottom_small" role="alert">
                    <p>{errorMessage}</p>
                </div>
            </template>

            <lightning-combobox
                name="training"
                label="研修"
                placeholder="研修を選んでください"
                options={trainingOptions}
                value={trainingId}
                onchange={handleTrainingChange}
                required
                message-when-value-missing="研修を選んでください。"
            ></lightning-combobox>

            <lightning-input
                name="attendeeName"
                label="受講者名"
                value={attendeeName}
                onchange={handleNameChange}
                max-length="80"
                required
                message-when-value-missing="受講者名を入力してください。"
            ></lightning-input>

            <lightning-input
                name="email"
                type="email"
                label="メール"
                value={email}
                onchange={handleEmailChange}
                required
                message-when-value-missing="メールを入力してください。"
                message-when-type-mismatch="メールアドレスの形式で入力してください。"
            ></lightning-input>

            <lightning-button
                class="slds-m-top_medium"
                variant="brand"
                label="申し込む"
                onclick={handleSubmit}
                disabled={isSubmitting}
            ></lightning-button>
        </div>
    </lightning-card>
</template>
```

**applicationForm.js**

```javascript
import { LightningElement, wire } from 'lwc';
import { ShowToastEvent } from 'lightning/platformShowToastEvent';
import getOpenTrainings from '@salesforce/apex/TrainingController.getOpenTrainings';
import applyForTraining from '@salesforce/apex/ApplicationController.applyForTraining';

export default class ApplicationForm extends LightningElement {
    trainingOptions = [];
    trainingId = '';
    attendeeName = '';
    email = '';
    errorMessage;
    isSubmitting = false;

    // 募集中の研修を取得し、選択リストの形（label と value）に変換する
    @wire(getOpenTrainings)
    wiredTrainings({ data, error }) {
        if (data) {
            this.trainingOptions = data.map((training) => ({
                label: `${training.Name}（${training.Date__c}）`,
                value: training.Id
            }));
        } else if (error) {
            this.errorMessage = this.reduceError(error);
        }
    }

    handleTrainingChange(event) {
        // lightning-combobox は、選ばれた値を event.detail.value で渡す
        this.trainingId = event.detail.value;
    }

    handleNameChange(event) {
        this.attendeeName = event.target.value;
    }

    handleEmailChange(event) {
        this.email = event.target.value;
    }

    async handleSubmit() {
        this.errorMessage = undefined;

        // すべての入力欄でチェックを行い、エラーがあれば入力欄の下にメッセージを出す
        let allValid = true;
        this.template.querySelectorAll('lightning-combobox, lightning-input').forEach((input) => {
            if (!input.reportValidity()) {
                allValid = false;
            }
        });
        if (!allValid) {
            this.errorMessage = '入力内容を確認してください。';
            return;
        }

        this.isSubmitting = true; // 処理中はボタンを押せなくする
        try {
            await applyForTraining({
                trainingId: this.trainingId,
                attendeeName: this.attendeeName,
                email: this.email
            });
            this.dispatchEvent(
                new ShowToastEvent({
                    title: '申込が完了しました',
                    message: `${this.attendeeName} さんの申込を受け付けました。`,
                    variant: 'success'
                })
            );
            this.resetForm();
        } catch (error) {
            this.errorMessage = this.reduceError(error);
        } finally {
            this.isSubmitting = false; // 成功しても失敗しても、ボタンを元に戻す
        }
    }

    resetForm() {
        this.trainingId = '';
        this.attendeeName = '';
        this.email = '';
    }

    reduceError(error) {
        if (error && error.body && error.body.message) {
            return error.body.message;
        }
        return '申込に失敗しました。時間をおいてもう一度お試しください。';
    }
}
```

**applicationForm.js-meta.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>66.0</apiVersion>
    <isExposed>true</isExposed>
    <masterLabel>研修申込フォーム</masterLabel>
    <description>募集中の研修を選んで申し込むフォーム</description>
    <targets>
        <target>lightning__AppPage</target>
        <target>lightning__HomePage</target>
    </targets>
</LightningComponentBundle>
```

デプロイとテストのコマンド：

```bash
sf project deploy start --source-dir force-app/main/default/classes force-app/main/default/lwc/applicationForm --target-org training-dev
sf apex run test --class-names ApplicationControllerTest --result-format human --code-coverage --wait 10 --target-org training-dev
```

動作の確認：

| 操作 | 期待する結果 |
|---|---|
| 何も入力せずに **申し込む** | 3つの入力欄の下にメッセージ、上部に「入力内容を確認してください。」 |
| メールに `abc` と入力して **申し込む** | メールの欄の下に「メールアドレスの形式で入力してください。」 |
| 正しく入力して **申し込む** | トーストが出て、入力欄が空になる。研修の関連リストに申込が増える |
| 定員に達した研修に申し込む | #9 のトリガーのエラーメッセージが上部に赤字で出る |

</details>

### 課題2: 振り返り（40分。コードの説明を書く）

課題1のコードについて、次の問いに答える形で説明を書いてください（各2〜4行）。

1. `getOpenTrainings` を `@wire` で、`applyForTraining` を命令的に呼んでいるのはなぜか
2. `applyForTraining` に `cacheable=true` を付けないのはなぜか
3. トリガーの `addError` のメッセージは、どのような経路で画面の赤字に表示されるか（Apex → LWC の流れで）
4. `isSubmitting` がないと、どのような問題が起きるか
5. Lightning Data Service（`lightning-record-edit-form`）で申込フォームを作るとしたら、今回の作り方と比べて何が楽になり、何が難しくなるか

<details markdown>
<summary>確認ポイント</summary>

- [ ] 1：`@wire` は表示したときに自動で読む処理向け、命令的な呼び出しはボタンを押したときなど、タイミングを自分で決める処理向けであることを書けている
- [ ] 2：`cacheable=true` のメソッドはデータを変更できない（DML を行うとエラーになる）こと、結果がキャッシュされる前提の「読むだけ」の印であることを書けている
- [ ] 3：トリガーの `addError` → `insert` が `DmlException` → `getDmlMessage(0)` で取り出す → `AuraHandledException` で投げる → LWC の `catch` で `error.body.message` → `errorMessage` に入れて表示、の流れを書けている
- [ ] 4：処理中にボタンを何度も押すと、同じ申込が複数件登録されることを書けている
- [ ] 5：楽になる点（項目の権限を自動で守る、Apex とテストクラスがいらない）と、難しくなる点（選択肢を「募集中だけ」に絞る、独自の入力チェックやメッセージ、複数のオブジェクトをまとめて処理する）を書けている

</details>

---

## 実務でどう使われるか

| よくある作業 | この回の内容との関係 |
|---|---|
| アドオン開発 | 標準の画面で足りない部分（入力しやすい申込画面、一覧と詳細を並べた画面など）を LWC で作る。表示・編集は LDS、複雑な検索や登録は Apex と使い分ける |
| 改修 | 「この画面に項目を1つ足したい」などの依頼で、LWC の HTML・JS と、呼んでいる Apex の SOQL の両方を直す。項目を `@salesforce/schema` で import していると、影響する箇所を探しやすい |
| テスト | LWC から呼ばれる Apex のテストクラスを書く。画面の動きは、入力チェック・エラー時・権限の弱い利用者での表示を確認する |
| 運用保守 | 「画面に古いデータが出る」はキャッシュ（`cacheable=true`、`refreshApex`）を、「一部の人だけエラー」は項目の権限や共有を疑う |
| 開発の進め方 | 組織から取得 → 手元で修正 → デプロイ、の流れを CLI で行う。設定画面での変更を手元に取り込み忘れると、デプロイで上書きしてしまう |

## スキルシートに書ける表現の例

> 研修で学んだ内容と、実務で経験した内容は区別して書きます。研修で学んだものは「（研修）」と書き添えるなど、読み手が区別できるようにしてください。

- Lightning Web Components による画面部品の開発（Apex の `@wire`・命令的な呼び出し、親子コンポーネントとカスタムイベント）（研修）
- Lightning Data Service（`lightning-record-form`、`getRecord`）を用いたレコードの表示・編集（研修）
- Salesforce CLI（`sf` コマンド）と VS Code による開発環境の構築、メタデータの取得・デプロイ（研修）
- 入力チェックとエラー表示を備えた申込フォームの開発と、Apex のテストクラスの作成（研修での演習）

---

## 今回のまとめ

### 学習した内容

#### 開発環境
- VS Code・Salesforce Extension Pack・Salesforce CLI の導入
- プロジェクトの作成（`sf project generate`）、組織の認証（`sf org login web`）
- メタデータの取得（`sf project retrieve start`）とデプロイ（`sf project deploy start`）

#### LWC の基本
- 3つのファイル（HTML・JavaScript・js-meta.xml）の役割
- HTML の書き方（`{ }`、`on…`、`lwc:if`、`for:each`、基本コンポーネント）
- JavaScript の基礎（変数、オブジェクトと配列、アロー関数、クラス、ゲッター、`async` と `await`）
- `@api`、Lightning アプリケーションビルダーでの配置と有効化

#### データの扱い
- Apex の呼び出し（`@AuraEnabled(cacheable=true)` と `@wire`、命令的な呼び出し、`refreshApex`）
- 親子のコンポーネント（`@api` で親→子、カスタムイベントで子→親）
- Lightning Data Service（`lightning-record-form`、`getRecord` と `@api recordId`）

### 重要なポイント

1. **作業の前に組織から取得する** — デプロイは上書き。手元を最新にしてから直す
2. **読むだけは `@wire`、変更はボタンから命令的に** — 変更する Apex には `cacheable=true` を付けない
3. **1件の表示・編集は LDS、それ以外は Apex** — LDS は権限を自動で守り、テストクラスもいらない
4. **データの持ち主は親** — 子は `@api` の値を書き換えず、イベントで知らせる
5. **エラーは利用者がわかる言葉で出す** — Apex では `AuraHandledException`、LWC では `error.body.message`

### 初心者がつまずきやすいポイント

| つまずきポイント | 結論 |
|---|---|
| `sf` コマンドが見つからないと言われる | インストール後にターミナルを開き直す。それでもだめならパソコンを再起動する |
| デプロイが「No local changes to deploy」や対象なしで終わる | `--source-dir` のパスを確認する。プロジェクトのフォルダ（`sfdx-project.json` がある場所）で実行しているかも確認する |
| 部品の一覧にコンポーネントが出ない | js-meta.xml の `isExposed` が `true` か、`targets` にそのページの種類があるかを確認する |
| デプロイしたのに画面が変わらない | ブラウザを再読み込みする。キャッシュが残っていることが多い |
| HTML で `{count + 1}` と書いてエラーになる | `{ }` に計算は書けない。JavaScript のゲッターで計算する |
| 研修を追加したのに一覧に出ない | `cacheable=true` の結果はキャッシュされる。`refreshApex` で取り直す |
| `cacheable=true` のメソッドで登録するとエラーになる | キャッシュする（読むだけの）メソッドでは DML ができない。登録用のメソッドは `@AuraEnabled` だけにする |
| 子のイベントを親が受け取れない | イベント名は小文字だけにする。親の HTML は `on` + イベント名（`onselect`） |
| Apex のエラーが「An internal server error has occurred」としか出ない | Apex で例外をそのまま投げている。`AuraHandledException` に、見せたいメッセージを入れて投げる |

### 次回の予告

次回（#11）は、Salesforce の章の最後として、**ほかのシステムとのつなぎ方** と **リリースの方法** を学びます。

- 連携の方式（REST API、外部への呼び出し、プラットフォームイベント）と、OAuth 2.0 による認証の流れ
- Salesforce CLI のコマンドで REST API を呼び出し、レコードを取得・登録する。CSV のデータの一括登録
- Apex から外部の REST API を呼び出す（指定ログイン情報・外部ログイン情報）
- package.xml を使ったメタデータの取得・デプロイと、リリース手順の考え方

今回使った `sf project deploy start` を、本番へのリリースを想定した手順に広げていきます。
