# SAP④：ABAP 基礎

> **#5** ／ 講義6時間 + 課題2時間
> 前提知識: [SD・MM（販売管理・購買在庫管理）](03_SD_MM.md)（#4）

!!! env "この回の進め方（確認日：2026-12-09）"
    - この回は実行環境を使わず、**コードを読む・書く演習**で学びます。紙、またはテキストエディタを用意してください。
    - SAP BTP トライアル（ABAP 環境）が使える場合の手順は、公式チュートリアル [Create an SAP BTP ABAP Environment Trial User](https://developers.sap.com/tutorials/abap-environment-trial-onboarding.html) を参考にしてください（ハンズオンの対象外です）。確認日の時点で、SAP BTP トライアルは新規の受付が一時停止中です。
    - 章全体の環境の状況は [#2 SAP の全体像とモジュール](01_SAP_Overview.md) を参照してください。
    - ABAP の文法の正式な説明は、公式の [ABAP キーワードドキュメント](https://help.sap.com/doc/abapdocu_latest_index_htm/latest/en-US/index.htm) で確認できます。

## 今回のスケジュール（8時間）

| 時間 | 内容 | 対応セクション |
|---|---|---|
| **9:00-10:30** | ABAP の位置づけ、開発ツール（ADT）、ABAP Cloud とクリーンコア | セクション1 |
| **10:30-12:00** | データ型・変数・構造・内部テーブル | セクション2 |
| **12:00-13:00** | 昼休憩 | — |
| **13:00-14:30** | 制御構文、内部テーブルの操作、Open SQL（SELECT） | セクション3 |
| **14:30-16:00** | クラスとメソッド、例外処理、コードを読む演習 | セクション4 |
| **16:00-18:00** | 課題 | — |

## この回のゴール

- ABAP の位置づけ（SAP の上で動く業務ロジック）と、クラシック ABAP と ABAP Cloud の違いを説明できる
- データ型・変数・構造・内部テーブルを、表計算ソフトの表にたとえて説明できる
- 条件分岐・繰り返し・内部テーブルの操作（LOOP・READ TABLE・SORT）・SELECT を読み書きできる
- クラス・メソッド・例外処理を使ったコードを読み書きできる
- サンプルコードを読んで、出力を予測したり、バグを見つけたりできる

---

## はじめに：この回の進め方

#2〜#4 では、SAP の業務（会計・販売・購買）と設定を学びました。
今回から3回は、**SAP の上でプログラムを作る側**の話です。

SAP の導入や運用保守で、エンジニアが書くプログラムの多くは **ABAP（アバップ）** という SAP 独自の言語で書かれています。
今回は ABAP の文法の基本を、次の3つの形の演習で身につけます。

| 演習の形 | やること |
|---|---|
| 出力を予測する | コードを読み、実行したら何が表示されるかを書く |
| バグを探す | 仕様と違う動きをするコードから、原因の行を見つける |
| 仕様からコードを書く | 処理仕様を読んでコードを書き、解答例と見比べる |

実務でも、**既存のコードを読む時間は、書く時間よりずっと長い**です。運用保守で「このデータがおかしい」と言われたとき、まずやるのはコードを読んで動きを予測することです。

> **プログラミングが初めての人へ**：この回では、変数・条件分岐・繰り返しといった基本の考え方も、その場で説明します。ほかの言語を知っている必要はありません。

### この回で使う架空のテーブル

サンプル文具株式会社（架空）が、SAP の上に作った**独自のテーブル**を例にします。
SAP では、利用者が独自に作るものの名前を **Z** または **Y** で始めるルールがあります（標準の部品と名前がぶつからないようにするため）。

| テーブル | 意味 | 主な項目 |
|---|---|---|
| ZCUSTOMER | 得意先（研修用） | 得意先ID、得意先名、地域 |
| ZSALES_ORDER | 受注ヘッダ（研修用） | 受注番号、得意先ID、受注日、受注金額、通貨、状態 |

受注の **状態** は、次の1文字で表します。

| 値 | 意味 |
|---|---|
| A | 受付 |
| B | 出荷済 |
| C | 請求済 |
| X | 取消 |

> 実際の SAP には、受注ヘッダの標準テーブル（VBAK）や受注明細の標準テーブル（VBAP）があります。研修では、標準テーブルに直接触れずに文法を学ぶため、独自のテーブルを例にします。

---

## 【9:00-10:30】 セクション1: ABAP の位置づけと開発の考え方

### 1.1 ABAP とは（9:00-9:20）

**ABAP**（Advanced Business Application Programming）は、SAP のシステムの中で動くプログラミング言語です。
SAP の標準機能（会計・販売・購買など）の多くも ABAP で書かれています。

```mermaid
flowchart TB
  U["利用者<br>（ブラウザ・SAP GUI）"] --> APP
  subgraph SAP["SAP S/4HANA"]
    APP["アプリケーションサーバー<br>ABAP のプログラムが動く"] --> DB[("データベース<br>SAP HANA")]
  end
  STD["SAP の標準プログラム<br>（会計・販売・購買など）"] -.-> APP
  ADD["利用者が作るアドオン<br>（Z で始まるプログラム）"] -.-> APP
```

ABAP の特徴は、次の3つです。

| 特徴 | 説明 |
|---|---|
| SAP の中で動く | プログラムは SAP のシステムの中に保存され、SAP のサーバーで実行される。自分のパソコンにファイルとして置くのではない |
| データベースと一体 | SAP のテーブルを、プログラムの中から直接読み書きする文法（Open SQL）がある |
| 業務の計算に強い | 金額（小数点以下の桁が決まった数）や日付を正確に扱う型がそろっている |

ABAP で作る主なものは、次のとおりです（くわしい分類は #6 で学びます）。

| 作るもの | 例 |
|---|---|
| 帳票 | 得意先別の受注残の一覧 |
| インターフェース | 物流会社のシステムに出荷データを送る |
| データ変換 | 古いシステムのデータを取り込む |
| 拡張 | 受注を保存するときに、独自の入力チェックを追加する |

### 1.2 開発ツール（9:20-9:40）

ABAP の開発ツールは2種類あります。

| ツール | 説明 | 主に使う場面 |
|---|---|---|
| **ADT**（ABAP Development Tools） | Eclipse という開発ツールに組み込んで使う。新しい開発はこちら | ABAP Cloud の開発、CDS ビュー、RAP（#6） |
| **SAP GUI の ABAP エディタ** | SAP GUI の画面（トランザクションコード SE38、SE80 など）で使う | 古いシステムの保守、クラシック ABAP |

ADT では、次の流れで開発します。

```mermaid
flowchart LR
  A["プロジェクトを作る<br>（SAP システムに接続）"] --> B["パッケージを選ぶ<br>（部品をまとめる入れ物）"] --> C["クラスなどを作る"] --> D["コードを書いて<br>有効化する"] --> E["実行して確かめる"]
  D -- 文法エラー --> C
```

- **パッケージ**：プログラムやテーブルをまとめる入れ物です。移送（#2 で学んだ、開発環境から本番環境へ変更を運ぶ仕組み）の単位とも関係します
- **有効化**：保存したコードを、実行できる状態にする操作です。文法の誤りがあると有効化できません。**保存しただけでは、ほかのプログラムからは古いままに見える**ので注意します

!!! note "画面の操作手順について"
    ADT の画面操作は、この回の演習では使いません。操作の手順は、公式チュートリアル（[SAP Developers のチュートリアル一覧](https://developers.sap.com/tutorial-navigator.html)）で最新の手順を確認してください。

### 1.3 クラシック ABAP と ABAP Cloud（9:40-10:10）

ABAP は40年以上使われてきた言語で、古い書き方と新しい書き方が混在しています。
現在の SAP では、新しく作るものは **ABAP Cloud** という決まりに沿って書くことが推奨されています。

| | クラシック ABAP | ABAP Cloud |
|---|---|---|
| 使える文法 | すべての文法（古いものも含む） | 新しい文法だけ（古い文法の一部は使えない） |
| 使える SAP の部品 | どの標準テーブル・標準プログラムでも使える | SAP が「公開（リリース）」した部品だけ使える |
| 画面 | SAP GUI の画面（ダイナプロ）、WRITE 文の一覧 | Fiori（ブラウザの画面）。画面は RAP で作る（#6） |
| 開発ツール | SAP GUI、ADT | ADT だけ |
| バージョンアップの影響 | 受けやすい（標準の中身に依存するため） | 受けにくい |

```mermaid
flowchart TB
  subgraph CL["クラシック ABAP"]
    C1["独自プログラム"] --> C2["標準テーブルを直接読む<br>標準プログラムを直接呼ぶ"]
  end
  subgraph AC["ABAP Cloud"]
    A1["独自プログラム"] --> A2["公開された部品だけを使う<br>（公開 API・公開 CDS ビュー）"]
  end
  C2 -. "バージョンアップで<br>中身が変わると動かない" .-> X["影響あり"]
  A2 -. "SAP が互換性を約束" .-> Y["影響が小さい"]
```

#### クリーンコア

#1 で学んだとおり、**標準の部分には手を加えず、拡張は決められた仕組みの中だけで行う**考え方を、SAP では **クリーンコア** と呼びます。
ABAP Cloud は、このクリーンコアを ABAP のプログラムで実現するための決まりです。

- 「公開された部品だけを使う」ので、SAP がバージョンアップで内部を変えても、独自プログラムが壊れにくい
- クラウド版の S/4HANA では、ABAP Cloud の決まりに沿った開発が基本になる
- オンプレミス版でも、新しい開発は ABAP Cloud で書くことが推奨されている

> **実務では両方を読む必要があります。** 運用保守の現場では、10年以上前に書かれたクラシック ABAP のプログラムがたくさん動いています。この回は ABAP Cloud の書き方を中心に学びますが、クラシック限定の文法が出てきたときは、そのことを明記します。

#### クラシック ABAP のコードの例（読むだけ）

古いプログラムでは、次のような書き方をよく見かけます。**ABAP Cloud では使えない書き方**を含みます。

```abap
" クラシック ABAP の例（ABAP Cloud では使えない）
REPORT zsample_classic.

DATA: gv_count TYPE i.

START-OF-SELECTION.
  gv_count = 3.
  WRITE: / '件数:', gv_count.
```

| 書き方 | 意味 | ABAP Cloud では |
|---|---|---|
| `REPORT` | 実行できるプログラム（レポート）の始まり | 使えない。クラスで書く |
| `START-OF-SELECTION` | 実行が始まる場所（イベント） | 使えない |
| `WRITE` | 画面に一覧を出力する | 使えない。開発中の確認はコンソールへの出力を使う |

### 1.4 最初のプログラムを読む（10:10-10:30）

ABAP Cloud では、プログラムを**クラス**として書きます（クラスの詳しい説明はセクション4）。
ADT には、クラスを直接実行して、結果を**コンソール**（文字を表示する画面の領域）に出す仕組みがあります。この回の演習のコードは、すべてこの形で書きます。

```abap
CLASS zcl_hello_sample DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
ENDCLASS.


CLASS zcl_hello_sample IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.
    " 会社名を変数に入れて、あいさつを出力する
    DATA(lv_company) = `サンプル文具株式会社`.
    out->write( |こんにちは、{ lv_company }| ).
  ENDMETHOD.

ENDCLASS.
```

出力：

```text
こんにちは、サンプル文具株式会社
```

1行ずつ読んでみましょう。

| 行 | 意味 |
|---|---|
| `CLASS zcl_hello_sample DEFINITION` 〜 `ENDCLASS.` | クラスの**定義**部。どんなメソッドを持つかを宣言する |
| `INTERFACES if_oo_adt_classrun.` | 「ADT から実行できるクラス」にするための宣言 |
| `CLASS zcl_hello_sample IMPLEMENTATION` 〜 `ENDCLASS.` | クラスの**実装**部。処理の中身を書く |
| `METHOD if_oo_adt_classrun~main.` | 実行したときに最初に動くメソッド |
| `DATA(lv_company) = ...` | 変数 `lv_company` を作り、値を入れる |
| `out->write( ... )` | コンソールに出力する |
| `" ...` | コメント（プログラムの動きには影響しないメモ） |

ABAP の書き方の基本ルール：

- **1つの文はピリオド（.）で終わる**。ピリオドの付け忘れは最も多い文法エラーです
- **大文字・小文字は区別しない**（`DATA` と `data` は同じ）。この教材では、ABAP の命令を大文字、名前を小文字で書きます
- コメントは、行の途中からなら `"`、行の先頭なら `*`
- 文字列の書き方は3種類あります

| 書き方 | 例 | 意味 |
|---|---|---|
| シングルクォート | `'ABC'` | 固定長の文字（型 c）。後ろの空白は無視される |
| バッククォート | `` `ABC` `` | 可変長の文字列（型 string） |
| 縦棒（文字列テンプレート） | `|合計：{ lv_total }円|` | `{ }` の中に変数を埋め込める |

---

## 【10:30-12:00】 セクション2: データ型・変数・構造・内部テーブル

> セクション2・3 の短いコードは、1.4 のクラスの `if_oo_adt_classrun~main` メソッドの中に書く前提の抜粋です（`out->write( )` が使えるのはこのためです）。そのまま実行できる完全な形のコードは、各演習で示します。

### 2.1 変数と型（10:30-10:50）

**変数**は、値を入れておく「名前付きの箱」です。
ABAP では、箱に入れられる値の種類（**型**）を決めてから使います。

```abap
" 型を指定して宣言する
DATA lv_count TYPE i.            " 整数
DATA lv_name  TYPE string.       " 文字列

lv_count = 10.
lv_name  = `ボールペン`.

" インライン宣言：値を入れる場所で宣言する（型は右辺から決まる）
DATA(lv_price) = 120.            " 整数（型 i）になる
DATA(lv_item)  = `ノート`.        " 文字列（型 string）になる
```

**インライン宣言**（`DATA(名前) = 値`）は、新しい ABAP でよく使う書き方です。右辺の値から型が決まります。

!!! warning "インライン宣言の注意"
    `DATA(lv_code) = 'AB'.` のようにシングルクォートの値で宣言すると、型は「長さ2の固定長の文字（c LENGTH 2）」になります。あとで `lv_code = 'ABCDE'.` と入れると、**先頭の2文字 'AB' しか入りません**（エラーにならず、黙って切り捨てられる）。長さが変わる文字は、バッククォート（string 型）で宣言します。

#### 変数の名前の付け方

決まりではありませんが、多くの現場で次のような「接頭辞」を付けます。コードを読むときに、何の変数かがわかりやすくなります。

| 接頭辞 | 意味 | 例 |
|---|---|---|
| `lv_` | ローカルの変数（local variable） | `lv_total` |
| `ls_` | ローカルの構造（local structure） | `ls_order` |
| `lt_` | ローカルの内部テーブル（local table） | `lt_orders` |
| `iv_` / `rv_` | メソッドの入力 / 戻り値 | `iv_amount`、`rv_tax` |
| `lo_` | オブジェクトへの参照 | `lo_calculator` |

> 接頭辞を付けない書き方を推奨する考え方もあります。どちらにするかはプロジェクトの**コーディング規約**で決まっているので、規約に合わせます。

### 2.2 データ型（10:50-11:10）

よく使う型は次のとおりです。

| 型 | 意味 | 例 | 注意 |
|---|---|---|---|
| `i` | 整数 | 件数、数量 | 割り算の結果は**四捨五入**される |
| `p` | 小数点以下の桁数が決まった数（パック数） | 金額、単価 | `p LENGTH 15 DECIMALS 2` のように桁を指定する |
| `c` | 固定長の文字 | コード、区分 | 長さを超えると切り捨て |
| `n` | 数字だけの文字 | 受注番号、郵便番号 | 足りない桁は**先頭が0で埋まる** |
| `string` | 可変長の文字列 | メッセージ、メモ | |
| `d` | 日付（YYYYMMDD の8桁） | 受注日 | 日付どうしの引き算で日数が出る |
| `t` | 時刻（HHMMSS の6桁） | 登録時刻 | |
| `abap_bool` | 真偽（はい／いいえ） | フラグ | 値は `abap_true`（'X'）か `abap_false`（空白） |

業務のプログラムで特に大事なのが **p 型** です。
金額を小数で扱う型（浮動小数点数）は、計算の誤差が出ることがあるため、金額には使いません。

```abap
CLASS zcl_type_sample DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
ENDCLASS.


CLASS zcl_type_sample IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.
    DATA lv_price  TYPE p LENGTH 10 DECIMALS 2.
    DATA lv_code   TYPE c LENGTH 3.
    DATA lv_no     TYPE n LENGTH 5.
    DATA lv_date   TYPE d.
    DATA lv_a      TYPE i VALUE 7.
    DATA lv_b      TYPE i VALUE 2.

    lv_price = '100.555'.        " 小数第2位までに丸められる
    lv_code  = 'ABCDE'.          " 3文字までしか入らない
    lv_no    = '42'.             " 先頭が0で埋まる
    lv_date  = '20261209'.

    DATA(lv_div)  = lv_a / lv_b.     " 整数どうしの割り算
    DATA(lv_div2) = lv_a DIV lv_b.   " 割り算の整数部分
    DATA(lv_mod)  = lv_a MOD lv_b.   " 割り算の余り

    out->write( |価格：{ lv_price }| ).
    out->write( |コード：{ lv_code }| ).
    out->write( |番号：{ lv_no }| ).
    out->write( |日付：{ lv_date }／{ lv_date DATE = ISO }| ).
    out->write( |7 / 2 = { lv_div }| ).
    out->write( |7 DIV 2 = { lv_div2 }、7 MOD 2 = { lv_mod }| ).
  ENDMETHOD.

ENDCLASS.
```

出力：

```text
価格：100.56
コード：ABC
番号：00042
日付：20261209／2026-12-09
7 / 2 = 4
7 DIV 2 = 3、7 MOD 2 = 1
```

ポイント：

- ABAP には、小数点の付いた数をそのまま書く方法がありません。`'100.555'` のように**シングルクォートで囲んで**書き、p 型の変数に入れると数に変換されます
- **整数どうしの割り算は四捨五入**されます（7 / 2 = 3.5 → 4）。切り捨てたいときは `DIV` を使います。ほかの多くの言語では切り捨てになるので、間違えやすい点です
- 日付は内部では `20261209` の8桁で持っています。表示の形式は、文字列テンプレートの `DATE = ISO` などで指定します

!!! note "日付の取得について"
    今日の日付は、ABAP Cloud では `cl_abap_context_info=>get_system_date( )` で取得します。クラシック ABAP ではシステム変数 `sy-datum` を使ったコードをよく見かけます。

### 2.3 構造（11:10-11:25）

**構造**は、複数の項目をひとまとめにしたものです。表計算ソフトにたとえると、**表の1行**にあたります。

| 受注番号 | 得意先ID | 受注日 | 金額 | 状態 |
|---|---|---|---|---|
| 1000000001 | C001 | 2026-12-01 | 12,000.00 | A |

```abap
" 構造の型を定義する（TYPES は「型」を作る。まだ箱はできない）
TYPES: BEGIN OF ty_order,
         order_id    TYPE c LENGTH 10,
         customer_id TYPE c LENGTH 10,
         order_date  TYPE d,
         amount      TYPE p LENGTH 15 DECIMALS 2,
         status      TYPE c LENGTH 1,
       END OF ty_order.

" 型から構造の変数を作る
DATA ls_order TYPE ty_order.

" 項目には「構造名-項目名」でアクセスする
ls_order-order_id    = '1000000001'.
ls_order-customer_id = 'C001'.
ls_order-order_date  = '20261201'.
ls_order-amount      = '12000.00'.
ls_order-status      = 'A'.

" VALUE を使うと、まとめて値を入れられる
DATA(ls_order2) = VALUE ty_order( order_id    = '1000000002'
                                  customer_id = 'C002'
                                  order_date  = '20261202'
                                  amount      = '8500.00'
                                  status      = 'B' ).
```

- `TYPES` は**型（設計図）**を作る命令、`DATA` は**変数（実物の箱）**を作る命令です
- 項目へのアクセスは `ls_order-amount` のように**ハイフン（-）**でつなぎます。引き算と区別するため、引き算の記号の前後には必ず空白を入れます（`a - b`）
- `VALUE 型( 項目 = 値 ... )` は、値を組み立てる書き方です。インライン宣言と組み合わせるときは型名を書きます

### 2.4 内部テーブル（11:25-11:45）

**内部テーブル**は、同じ形の行をたくさん持てる「プログラムの中の表」です。表計算ソフトの**シート全体**にあたります。
データベースのテーブルとは違い、**プログラムの実行中だけメモリ上に存在**し、終わると消えます。

```mermaid
flowchart LR
  DB[("データベースの<br>テーブル<br>ZSALES_ORDER")] -- "SELECT で読む" --> IT["内部テーブル<br>（メモリ上の表）"]
  IT -- "LOOP で1行ずつ<br>取り出す" --> WA["構造<br>（1行分）"]
  WA -- "計算・加工" --> OUT["出力・更新"]
```

```abap
TYPES: BEGIN OF ty_order,
         order_id    TYPE c LENGTH 10,
         customer_id TYPE c LENGTH 10,
         order_date  TYPE d,
         amount      TYPE p LENGTH 15 DECIMALS 2,
         status      TYPE c LENGTH 1,
       END OF ty_order.

" 内部テーブルの型：ty_order の行を持つ表
TYPES tt_order TYPE STANDARD TABLE OF ty_order WITH EMPTY KEY.

" VALUE で行をまとめて作る。1行を ( ) で囲む
DATA(lt_orders) = VALUE tt_order(
  ( order_id = '1000000001' customer_id = 'C001' order_date = '20261201' amount = '12000.00' status = 'A' )
  ( order_id = '1000000002' customer_id = 'C002' order_date = '20261202' amount = '8500.00'  status = 'B' )
  ( order_id = '1000000003' customer_id = 'C001' order_date = '20261203' amount = '3000.00'  status = 'X' ) ).

" 1行追加する
APPEND VALUE #( order_id = '1000000004' customer_id = 'C003' order_date = '20261204' amount = '5000.00' status = 'A' )
  TO lt_orders.

" 行数を数える
DATA(lv_lines) = lines( lt_orders ).   " 4
```

- `VALUE #( ... )` の `#` は「型は書かなくても、入れる先から決まる」という意味です。`APPEND ... TO lt_orders` では、`lt_orders` の行の型が使われます
- `lines( )` は行数を返す関数です

#### 内部テーブルの種類

| 種類 | 特徴 | 向いている使い方 |
|---|---|---|
| STANDARD TABLE | 追加した順に並ぶ。重複も持てる | ほとんどの場面。迷ったらこれ |
| SORTED TABLE | キーの順に自動で並ぶ | キーで頻繁に探す、順番を保ちたい |
| HASHED TABLE | キーで一瞬で探せる。キーの重複は不可 | 大量のデータからキーで1件を探す |

```abap
" キーを指定した例
TYPES tt_order_sorted TYPE SORTED TABLE OF ty_order WITH UNIQUE KEY order_id.
TYPES tt_order_hashed TYPE HASHED TABLE OF ty_order WITH UNIQUE KEY order_id.
```

> `WITH EMPTY KEY` は「キーを持たない」という意味です。STANDARD TABLE で特にキーが必要ない場合に書きます。

### 2.5 演習：出力を予測する①（11:45-12:00）

次のメソッドを実行したときの出力を、すべて書いてください。

```abap
CLASS zcl_quiz_types DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
ENDCLASS.


CLASS zcl_quiz_types IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.
    TYPES: BEGIN OF ty_item,
             item_id  TYPE c LENGTH 5,
             quantity TYPE i,
             price    TYPE p LENGTH 10 DECIMALS 2,
           END OF ty_item.
    TYPES tt_item TYPE STANDARD TABLE OF ty_item WITH EMPTY KEY.

    DATA(lt_items) = VALUE tt_item(
      ( item_id = 'PEN01' quantity = 10 price = '120.00' )
      ( item_id = 'NOTEBOOK' quantity = 3 price = '250.50' ) ).

    DATA(lv_label) = 'No'.
    lv_label = 'Number'.

    DATA lv_avg TYPE i.
    lv_avg = 25 / 10.

    out->write( |行数：{ lines( lt_items ) }| ).
    out->write( |2行目の品目：{ lt_items[ 2 ]-item_id }| ).
    out->write( |ラベル：{ lv_label }| ).
    out->write( |平均：{ lv_avg }| ).
  ENDMETHOD.

ENDCLASS.
```

`lt_items[ 2 ]` は「2行目」を取り出す書き方です（**テーブル式**。セクション3で説明します）。

<details markdown>
<summary>解答例</summary>

```text
行数：2
2行目の品目：NOTEB
ラベル：Nu
平均：3
```

- 品目ID は `c LENGTH 5` なので、`'NOTEBOOK'` は先頭5文字の `NOTEB` になる
- `DATA(lv_label) = 'No'.` で長さ2の c 型になったため、`'Number'` は `Nu` に切り捨てられる
- `25 / 10 = 2.5` は四捨五入されて `3` になる

**確認ポイント**

- [ ] c 型の切り捨てに気づけたか（エラーにはならないので、本番で気づきにくい）
- [ ] 整数の割り算の四捨五入に気づけたか

</details>

---

## 【13:00-14:30】 セクション3: 制御構文・内部テーブルの操作・Open SQL

### 3.1 条件分岐（13:00-13:20）

**条件分岐**は、「もし〜なら、この処理をする」という書き方です。

```abap
DATA(lv_amount) = 120000.

IF lv_amount >= 100000.
  out->write( `部長の承認が必要です` ).
ELSEIF lv_amount >= 10000.
  out->write( `課長の承認が必要です` ).
ELSE.
  out->write( `承認は不要です` ).
ENDIF.
```

上から順に条件を調べ、**最初に当てはまった1つだけ**を実行します。この例では「部長の承認が必要です」だけが出力されます。

比較の書き方：

| 書き方 | 意味 | 別の書き方 |
|---|---|---|
| `a = b` | 等しい | `a EQ b` |
| `a <> b` | 等しくない | `a NE b` |
| `a > b` / `a >= b` | より大きい / 以上 | `GT` / `GE` |
| `a < b` / `a <= b` | より小さい / 以下 | `LT` / `LE` |
| `a IS INITIAL` | 初期値（数なら0、文字なら空白）である | |
| `条件1 AND 条件2` | 両方を満たす | |
| `条件1 OR 条件2` | どちらかを満たす | |
| `NOT 条件` | 条件を満たさない | |

値によって処理を分けるときは `CASE` が読みやすくなります。

```abap
DATA(lv_status) = 'B'.

CASE lv_status.
  WHEN 'A'.
    out->write( `受付` ).
  WHEN 'B'.
    out->write( `出荷済` ).
  WHEN 'C'.
    out->write( `請求済` ).
  WHEN 'X'.
    out->write( `取消` ).
  WHEN OTHERS.
    out->write( `不明な状態` ).
ENDCASE.
```

値を返すだけなら、`COND` や `SWITCH` を使って1つの式で書くこともできます。

```abap
DATA(lv_status_text) = SWITCH string( lv_status
                                      WHEN 'A' THEN `受付`
                                      WHEN 'B' THEN `出荷済`
                                      WHEN 'C' THEN `請求済`
                                      WHEN 'X' THEN `取消`
                                      ELSE `不明な状態` ).

DATA(lv_approver) = COND string( WHEN lv_amount >= 100000 THEN `部長`
                                 WHEN lv_amount >= 10000  THEN `課長`
                                 ELSE `不要` ).
```

### 3.2 繰り返しと LOOP（13:20-13:40）

**繰り返し**は、同じ処理を何度も行う書き方です。ABAP で最もよく使うのは、内部テーブルを1行ずつ処理する `LOOP AT` です。

```abap
" 全行を1行ずつ取り出す
LOOP AT lt_orders INTO DATA(ls_order).
  out->write( |{ ls_order-order_id }：{ ls_order-amount }| ).
ENDLOOP.

" 条件に合う行だけを取り出す
LOOP AT lt_orders INTO DATA(ls_open) WHERE status <> 'X'.
  out->write( |取消以外：{ ls_open-order_id }| ).
ENDLOOP.
```

- `INTO DATA(ls_order)` は、取り出した行を**コピー**して `ls_order` に入れます
- LOOP の中では、システム変数 `sy-tabix` に「今何行目か」が入っています

#### 行を書き換えたいとき

`INTO` で取り出した行は**コピー**なので、書き換えても内部テーブルは変わりません。
内部テーブルの行そのものを書き換えるには、**フィールドシンボル**（行そのものを指す目印）を使います。

```abap
" 状態が A の受注を、すべて B に変える
LOOP AT lt_orders ASSIGNING FIELD-SYMBOL(<ls_order>) WHERE status = 'A'.
  <ls_order>-status = 'B'.        " 内部テーブルの行が直接書き換わる
ENDLOOP.
```

```mermaid
flowchart LR
  subgraph INTO["INTO（コピー）"]
    T1["内部テーブルの行"] -- "コピー" --> W1["ls_order"]
    W1 -. "書き換えても<br>元の行は変わらない" .-> T1
  end
  subgraph ASSIGN["ASSIGNING（行そのもの）"]
    T2["内部テーブルの行"] <-- "指している" --> F2["フィールドシンボル"]
  end
```

フィールドシンボルの名前は、`<` と `>` で囲むルールです。

#### そのほかの繰り返し

```abap
" 決まった回数だけ繰り返す
DO 3 TIMES.
  out->write( |{ sy-index }回目| ).   " sy-index に何回目かが入る
ENDDO.

" 条件を満たす間、繰り返す
DATA(lv_stock) = 10.
WHILE lv_stock > 0.
  lv_stock = lv_stock - 4.
ENDWHILE.
" ここで lv_stock は -2
```

繰り返しの途中で抜けるには `EXIT`、その回の残りを飛ばして次の回に進むには `CONTINUE` を使います。

### 3.3 内部テーブルの操作（13:40-14:00）

#### 1行を探す：READ TABLE とテーブル式

```abap
" READ TABLE：見つかったかどうかは sy-subrc で判断する
READ TABLE lt_orders INTO DATA(ls_found) WITH KEY order_id = '1000000002'.
IF sy-subrc = 0.
  out->write( |見つかりました：{ ls_found-customer_id }| ).
ELSE.
  out->write( `見つかりません` ).
ENDIF.
```

**sy-subrc** は、直前の命令が成功したかどうかを表すシステム変数です。**0 なら成功**、それ以外（4 など）なら失敗です。
ABAP では、命令のあとに sy-subrc を確かめるのが基本です。**確かめ忘れは、最も多いバグの1つ**です。

新しい書き方の **テーブル式** では、`lt_orders[ 条件 ]` で1行を取り出せます。

```abap
" 存在するかだけを確かめる
IF line_exists( lt_orders[ order_id = '1000000002' ] ).
  DATA(ls_hit) = lt_orders[ order_id = '1000000002' ].
  out->write( |得意先：{ ls_hit-customer_id }| ).
ENDIF.
```

!!! warning "テーブル式で行が見つからないとき"
    テーブル式で行が見つからないと、**例外**（実行時のエラー。セクション4で説明）が発生し、処理が止まります。見つからない可能性があるときは、`line_exists( )` で先に確かめるか、READ TABLE を使います。

#### 並べ替え・削除・集計

```abap
" 金額の大きい順に並べ替える
SORT lt_orders BY amount DESCENDING.

" 得意先ID の順、同じ得意先の中では受注日の順に並べる
SORT lt_orders BY customer_id ASCENDING order_date ASCENDING.

" 取消の行を削除する
DELETE lt_orders WHERE status = 'X'.

" 合計金額を計算する
DATA lv_total TYPE p LENGTH 15 DECIMALS 2.
LOOP AT lt_orders INTO DATA(ls_sum).
  lv_total = lv_total + ls_sum-amount.
ENDLOOP.
```

| 命令 | 意味 |
|---|---|
| `APPEND 行 TO 表` | 最後に1行追加する |
| `INSERT 行 INTO TABLE 表` | 行を追加する（SORTED・HASHED では正しい位置に入る） |
| `MODIFY 表 FROM 行` | 行を書き換える |
| `DELETE 表 WHERE 条件` | 条件に合う行を削除する |
| `SORT 表 BY 項目` | 並べ替える（`DESCENDING` で大きい順） |
| `CLEAR 変数` | 初期値に戻す（内部テーブルなら全行を消す） |

> SORT は、同じ値どうしの順番を保証しません。元の順番を保ちたいときは `SORT 表 STABLE BY 項目` と書きます。

### 3.4 Open SQL：データベースから読む（14:00-14:30）

ABAP では、データベースのテーブルを **ABAP SQL**（以前は Open SQL と呼ばれていた）で読み書きします。
データベースの種類に関係なく同じ書き方で動くのが特徴です。

この回で使うテーブル ZSALES_ORDER の定義は、ADT では次のように書きます（読むだけで大丈夫です）。

```abap
@EndUserText.label : '受注ヘッダ（研修用）'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zsales_order {
  key client      : abap.clnt not null;
  key order_id    : abap.char(10) not null;
  customer_id     : abap.char(10);
  order_date      : abap.dats;
  @Semantics.amount.currencyCode : 'zsales_order.currency'
  net_amount      : abap.curr(15,2);
  currency        : abap.cuky;
  status          : abap.char(1);
}
```

| 項目 | 意味 |
|---|---|
| `client` | **クライアント**（1つの SAP システムの中を、会社やテスト用に区切る番号）。ABAP SQL は自動で今のクライアントのデータだけを読むので、SELECT の条件に書く必要はない |
| `abap.curr` と `abap.cuky` | 金額と通貨コード。金額は必ず通貨とセットで持つ（同じ 1,000 でも、円とドルでは意味が違う） |

#### SELECT の基本

```abap
DATA(lv_from) = CONV d( '20261201' ).

SELECT FROM zsales_order
  FIELDS order_id, customer_id, order_date, net_amount, currency, status
  WHERE status <> 'X'
    AND order_date >= @lv_from
  ORDER BY order_date DESCENDING
  INTO TABLE @DATA(lt_orders).

IF sy-subrc <> 0.
  out->write( `該当する受注はありません` ).
ENDIF.
```

| 部分 | 意味 |
|---|---|
| `FROM zsales_order` | 読むテーブル |
| `FIELDS ...` | 読む項目（カンマ区切り） |
| `WHERE ...` | 読む行の条件 |
| `@lv_from` | プログラムの変数（**ホスト変数**）。テーブルの項目と区別するため `@` を付ける |
| `ORDER BY` | 並び順 |
| `INTO TABLE @DATA(lt_orders)` | 結果を内部テーブルに入れる。型は自動で決まる |
| `CONV d( ... )` | 値を指定の型（ここでは日付）に変換する |

> 古いコードでは、`SELECT order_id customer_id FROM zsales_order INTO TABLE lt_orders WHERE ...` のように、カンマも `@` も使わない書き方を見かけます。意味は同じですが、新しく書くときはカンマと `@` を使う書き方にします。

#### 1件だけ読む・結合・集計

```abap
" 1件だけ読む
SELECT SINGLE FROM zcustomer
  FIELDS customer_name
  WHERE customer_id = 'C001'
  INTO @DATA(lv_customer_name).

" 2つのテーブルを結合する（受注に得意先名を付ける）
SELECT FROM zsales_order AS o
  INNER JOIN zcustomer AS c ON c~customer_id = o~customer_id
  FIELDS o~order_id, c~customer_name, o~net_amount, o~currency
  WHERE o~status = 'A'
  INTO TABLE @DATA(lt_with_name).

" 得意先ごとの件数と合計金額
SELECT FROM zsales_order
  FIELDS customer_id,
         COUNT( * ) AS order_count,
         SUM( net_amount ) AS total_amount,
         currency
  WHERE status <> 'X'
  GROUP BY customer_id, currency
  INTO TABLE @DATA(lt_summary).
```

- 結合するときは、テーブルに別名（`AS o`）を付け、項目は `o~order_id` のように**チルダ（~）**でつなぎます
- `GROUP BY` で集計すると、データベースの側で計算するので、たくさんのデータを読んで ABAP で足し算するより速くなります

#### SELECT で気をつけること

| 気をつけること | 理由 |
|---|---|
| 必要な項目だけを読む（`SELECT *` を避ける） | 使わない項目まで読むと遅くなる |
| 必ず WHERE で行を絞る | 全件読むと、本番の大量データで処理が終わらなくなる |
| **LOOP の中で SELECT しない** | 1件ずつデータベースに問い合わせると、件数の分だけ遅くなる。まとめて読んでから内部テーブルで探す |
| 読んだあと sy-subrc を確かめる | 0件のときの処理を忘れない |

データベースへの書き込みには `INSERT`、`UPDATE`、`MODIFY`、`DELETE` を使います。ただし、SAP の標準テーブルに直接書き込むことは**してはいけません**（標準の処理を通らないため、データの整合性が壊れます）。標準のデータを更新するときは、SAP が公開している API を使います。

---

## 【14:30-16:00】 セクション4: クラスとメソッド、例外処理

### 4.1 クラスとメソッド（14:30-14:55）

**クラス**は、関係するデータと処理をひとまとめにした部品です。
**メソッド**は、クラスの中の処理（ほかの言語の「関数」にあたる）です。入力を受け取り、結果を返します。

例として、消費税を計算するクラスを作ります。

```abap
CLASS zcl_tax_calculator DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    TYPES ty_amount TYPE p LENGTH 15 DECIMALS 2.

    METHODS constructor
      IMPORTING iv_tax_rate TYPE i.

    METHODS calc_tax
      IMPORTING iv_amount     TYPE ty_amount
      RETURNING VALUE(rv_tax) TYPE ty_amount.

    CLASS-METHODS round_down
      IMPORTING iv_value        TYPE ty_amount
      RETURNING VALUE(rv_value) TYPE ty_amount.

  PRIVATE SECTION.
    DATA mv_tax_rate TYPE i.
ENDCLASS.


CLASS zcl_tax_calculator IMPLEMENTATION.

  METHOD constructor.
    mv_tax_rate = iv_tax_rate.
  ENDMETHOD.

  METHOD calc_tax.
    " 税額は1円未満を切り捨てる
    rv_tax = round_down( iv_amount * mv_tax_rate / 100 ).
  ENDMETHOD.

  METHOD round_down.
    rv_value = floor( iv_value ).
  ENDMETHOD.

ENDCLASS.
```

| 書き方 | 意味 |
|---|---|
| `PUBLIC SECTION` | クラスの外から使える部分 |
| `PRIVATE SECTION` | クラスの中だけで使う部分。外から勝手に書き換えられない |
| `METHODS` | インスタンスメソッド（オブジェクトを作ってから呼ぶ） |
| `CLASS-METHODS` | 静的メソッド（オブジェクトを作らずに呼べる） |
| `IMPORTING` | 入力（パラメータ） |
| `RETURNING VALUE(...)` | 戻り値（1つだけ） |
| `constructor` | オブジェクトを作るときに自動で呼ばれるメソッド |
| `mv_tax_rate` | クラスが持つデータ（**属性**）。`m` は member（メンバー）の意味 |
| `floor( )` | 小数点以下を切り捨てる組み込み関数 |

使う側のコード：

```abap
CLASS zcl_tax_runner DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
ENDCLASS.


CLASS zcl_tax_runner IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.
    " オブジェクトを作る（このとき constructor が呼ばれる）
    DATA(lo_calc) = NEW zcl_tax_calculator( iv_tax_rate = 10 ).

    " インスタンスメソッドは -> で呼ぶ
    DATA(lv_tax) = lo_calc->calc_tax( iv_amount = '1234.00' ).
    out->write( |税額：{ lv_tax }| ).

    " 静的メソッドは => で呼ぶ
    DATA(lv_value) = zcl_tax_calculator=>round_down( iv_value = '99.99' ).
    out->write( |切り捨て：{ lv_value }| ).
  ENDMETHOD.

ENDCLASS.
```

出力：

```text
税額：123.00
切り捨て：99.00
```

- `NEW クラス名( )` でオブジェクト（クラスから作った実物）を作ります
- インスタンスメソッドは `->`、静的メソッドは `=>` で呼びます
- パラメータが1つだけのときは、名前を省略して `lo_calc->calc_tax( '1234.00' )` とも書けます

> **なぜクラスに分けるのか**：税率の計算が1か所にまとまっていれば、税率が変わったときに直す場所が1つで済みます。また、#7 で学ぶ単体テストもしやすくなります。

### 4.2 例外処理（14:55-15:15）

**例外**は、処理を続けられない問題が起きたことを知らせる仕組みです。
例外が起きると、普通の処理の流れが止まり、例外を受け止める場所（`CATCH`）に移ります。どこにも受け止める場所がないと、プログラムは**実行時エラー**（ショートダンプ）で異常終了します。

```abap
DATA lv_amount     TYPE p LENGTH 15 DECIMALS 2 VALUE '1200.00'.
DATA lv_quantity   TYPE i VALUE 0.
DATA lv_unit_price TYPE p LENGTH 15 DECIMALS 2.

TRY.
    lv_unit_price = lv_amount / lv_quantity.
    out->write( |単価：{ lv_unit_price }| ).
  CATCH cx_sy_zerodivide INTO DATA(lx_zero).
    out->write( |計算できません：{ lx_zero->get_text( ) }| ).
ENDTRY.
```

- `TRY` 〜 `ENDTRY` の中で例外が起きると、対応する `CATCH` に移ります
- `cx_sy_zerodivide` は「0で割った」ことを表す、SAP が用意した例外です
- `get_text( )` で、例外の説明文を取り出せます

#### 自分で例外を作る

業務のルールに反したときに、独自の例外を投げることもできます。

```abap
CLASS zcx_order_error DEFINITION
  PUBLIC
  INHERITING FROM cx_static_check
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    TYPES ty_order_id TYPE c LENGTH 10.

    DATA order_id TYPE ty_order_id READ-ONLY.

    METHODS constructor
      IMPORTING previous LIKE previous OPTIONAL
                order_id TYPE ty_order_id OPTIONAL.

    METHODS if_message~get_text REDEFINITION.
ENDCLASS.


CLASS zcx_order_error IMPLEMENTATION.

  METHOD constructor.
    super->constructor( previous = previous ).
    me->order_id = order_id.
  ENDMETHOD.

  METHOD if_message~get_text.
    result = |受注 { order_id } の金額が正しくありません|.
  ENDMETHOD.

ENDCLASS.
```

- `get_text` は、すべての例外が持っている「説明文を返す」メソッドです（もとは `if_message` というインターフェースのメソッドなので、`if_message~get_text` と書いて中身を置き換えます）

例外を投げる側と、受け止める側：

```abap
CLASS zcl_order_checker DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.

    TYPES: BEGIN OF ty_order,
             order_id TYPE zcx_order_error=>ty_order_id,
             amount   TYPE p LENGTH 15 DECIMALS 2,
           END OF ty_order.

    " 投げる側：メソッドの定義に RAISING を書く
    METHODS check_amount
      IMPORTING is_order TYPE ty_order
      RAISING   zcx_order_error.
ENDCLASS.


CLASS zcl_order_checker IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.
    DATA(ls_order) = VALUE ty_order( order_id = '1000000009' amount = '-500.00' ).

    " 受け止める側
    TRY.
        check_amount( ls_order ).
        out->write( `チェックOK` ).
      CATCH zcx_order_error INTO DATA(lx_order).
        out->write( lx_order->get_text( ) ).
    ENDTRY.
  ENDMETHOD.

  METHOD check_amount.
    IF is_order-amount <= 0.
      RAISE EXCEPTION NEW zcx_order_error( order_id = is_order-order_id ).
    ENDIF.
  ENDMETHOD.

ENDCLASS.
```

出力：

```text
受注 1000000009 の金額が正しくありません
```

金額がマイナスなので例外が投げられ、「チェックOK」は出力されずに `CATCH` に移ります。

| 例外の種類 | 意味 | 例 |
|---|---|---|
| `cx_static_check` を継承 | 呼ぶ側が**必ず**対応する（`CATCH` するか、自分の `RAISING` に書く）。対応しないと文法エラーになる | 業務ルールの違反 |
| `cx_dynamic_check` を継承 | 対応は任意。プログラムの誤りで起きるもの | 0で割る、テーブル式で行がない |
| `cx_no_check` を継承 | 対応は任意。どこでも起こりうるもの | メモリ不足など |

!!! note "クラシック ABAP の例外"
    古いコードでは、メソッドや関数モジュールの `EXCEPTIONS` に番号を割り当て、呼んだあとに sy-subrc で判断する書き方（クラシックな例外）をよく見かけます。新しく書くときは、例外クラスを使います。

### 4.3 演習：出力を予測する②（15:15-15:35）

次のメソッドの出力を予測してください。

```abap
CLASS zcl_quiz_loop DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
ENDCLASS.


CLASS zcl_quiz_loop IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.
    TYPES: BEGIN OF ty_order,
             order_id    TYPE c LENGTH 10,
             customer_id TYPE c LENGTH 10,
             amount      TYPE p LENGTH 15 DECIMALS 2,
             status      TYPE c LENGTH 1,
           END OF ty_order.
    TYPES tt_order TYPE STANDARD TABLE OF ty_order WITH EMPTY KEY.

    DATA(lt_orders) = VALUE tt_order(
      ( order_id = '1000000001' customer_id = 'C001' amount = '12000.00' status = 'A' )
      ( order_id = '1000000002' customer_id = 'C002' amount = '8500.00'  status = 'B' )
      ( order_id = '1000000003' customer_id = 'C001' amount = '3000.00'  status = 'X' )
      ( order_id = '1000000004' customer_id = 'C003' amount = '15000.00' status = 'A' ) ).

    " (1)
    LOOP AT lt_orders INTO DATA(ls_order) WHERE status = 'A'.
      ls_order-status = 'B'.
    ENDLOOP.
    out->write( |(1) 1行目の状態：{ lt_orders[ 1 ]-status }| ).

    " (2)
    DATA lv_total TYPE p LENGTH 15 DECIMALS 2.
    LOOP AT lt_orders INTO DATA(ls_sum) WHERE customer_id = 'C001'.
      IF ls_sum-status = 'X'.
        CONTINUE.
      ENDIF.
      lv_total = lv_total + ls_sum-amount.
    ENDLOOP.
    out->write( |(2) C001 の合計：{ lv_total }| ).

    " (3)
    SORT lt_orders BY amount DESCENDING.
    out->write( |(3) 先頭：{ lt_orders[ 1 ]-order_id }| ).

    " (4)
    READ TABLE lt_orders INTO DATA(ls_found) WITH KEY customer_id = 'C009'.
    out->write( |(4) sy-subrc：{ sy-subrc }／得意先：[{ ls_found-customer_id }]| ).
  ENDMETHOD.

ENDCLASS.
```

<details markdown>
<summary>解答例</summary>

```text
(1) 1行目の状態：A
(2) C001 の合計：12000.00
(3) 先頭：1000000004
(4) sy-subrc：4／得意先：[]
```

- (1) `INTO` はコピーなので、`ls_order-status` を書き換えても内部テーブルは変わらない。書き換えるなら `ASSIGNING FIELD-SYMBOL( )` を使う
- (2) C001 の受注は 12,000（状態 A）と 3,000（状態 X）。X は `CONTINUE` で飛ばすので 12,000.00
- (3) 金額の大きい順で先頭は 15,000 の 1000000004
- (4) 見つからないので sy-subrc は 4。`ls_found` には何も入らず、初期値（空白）のまま。**見つからなかったのに sy-subrc を確かめずに `ls_found` を使うと、空のデータで処理が進んでしまう**

</details>

### 4.4 演習：バグを探す（15:35-16:00）

次の処理仕様とコードを読み、**仕様どおりに動かない箇所**を3つ見つけて、直し方を書いてください。

**処理仕様**

- 状態が「取消（X）」以外の受注について、得意先名を付けて一覧にする
- 得意先がマスタに登録されていない受注は、得意先名を「（未登録）」とする
- 金額の大きい順に出力する

```abap
CLASS zcl_quiz_bug DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
ENDCLASS.


CLASS zcl_quiz_bug IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.
    SELECT FROM zsales_order
      FIELDS order_id, customer_id, net_amount, currency, status
      WHERE status = 'X'
      INTO TABLE @DATA(lt_orders).

    SORT lt_orders BY net_amount ASCENDING.

    LOOP AT lt_orders INTO DATA(ls_order).
      SELECT SINGLE FROM zcustomer
        FIELDS customer_name
        WHERE customer_id = @ls_order-customer_id
        INTO @DATA(lv_name).

      out->write( |{ ls_order-order_id } { lv_name } { ls_order-net_amount } { ls_order-currency }| ).
    ENDLOOP.
  ENDMETHOD.

ENDCLASS.
```

<details markdown>
<summary>解答例</summary>

| No | 問題の箇所 | 何が起きるか | 直し方 |
|---|---|---|---|
| 1 | `WHERE status = 'X'` | 取消の受注**だけ**を読んでしまう（逆） | `WHERE status <> 'X'` にする |
| 2 | `SORT ... ASCENDING` | 金額の小さい順になる | `DESCENDING` にする |
| 3 | SELECT SINGLE のあとに sy-subrc を確かめていない | 得意先が未登録のとき、`lv_name` に**前の受注の得意先名が残ったまま**出力される | sy-subrc が 0 以外なら「（未登録）」を入れる |

さらに、仕様には書かれていないが直したほうがよい点：

- **LOOP の中で SELECT している**。受注が1万件あれば、データベースに1万回問い合わせる。結合（JOIN）でまとめて読むほうがよい

直したコードの例：

```abap
CLASS zcl_quiz_bug DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
ENDCLASS.


CLASS zcl_quiz_bug IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.
    " 左外部結合：得意先が見つからなくても受注は残る
    SELECT FROM zsales_order AS o
      LEFT OUTER JOIN zcustomer AS c ON c~customer_id = o~customer_id
      FIELDS o~order_id, c~customer_name, o~net_amount, o~currency
      WHERE o~status <> 'X'
      ORDER BY o~net_amount DESCENDING
      INTO TABLE @DATA(lt_orders).

    LOOP AT lt_orders INTO DATA(ls_order).
      DATA(lv_name) = COND string( WHEN ls_order-customer_name IS INITIAL THEN `（未登録）`
                                   ELSE ls_order-customer_name ).
      out->write( |{ ls_order-order_id } { lv_name } { ls_order-net_amount } { ls_order-currency }| ).
    ENDLOOP.
  ENDMETHOD.

ENDCLASS.
```

- `LEFT OUTER JOIN`（左外部結合）は、右側のテーブル（得意先）に該当がなくても、左側（受注）の行を残す結合です。該当がない項目は初期値になります
- 並べ替えもデータベースの `ORDER BY` で行えます

</details>

> **バグを探すコツ**：①仕様の1文ずつに対応するコードの行を探す、②「0件のとき」「見つからないとき」「同じ値が複数あるとき」を考える、③LOOP の中の処理が何回動くかを数える。

---

## 【16:00-18:00】 課題

### 課題1: 処理仕様から ABAP のコードを書く（70分）

次の処理仕様を読んで、ABAP のクラスを書いてください。書き終えたら、解答例と見比べて、下の「セルフレビューの観点」で確認します。

**処理仕様：得意先別の受注集計**

| 項目 | 内容 |
|---|---|
| 目的 | 営業部長が、得意先ごとの受注の状況を確認する |
| 入力 | 受注データ（下の表。データベースは使わず、コードの中で内部テーブルとして作る） |
| 対象 | 状態が「取消（X）」以外の受注 |
| 集計 | 得意先ごとに、受注件数と受注金額の合計を計算する |
| 並び順 | 受注金額の合計の大きい順 |
| 出力 | 1得意先1行で「得意先ID：件数 件／合計 金額 円」。最後に全体の合計金額を出力する |
| 補足 | 合計金額が 20,000 円以上の得意先には、行の最後に「★重点」と付ける |

**入力データ**

| 受注番号 | 得意先ID | 金額 | 状態 |
|---|---|---|---|
| 1000000001 | C001 | 12,000.00 | A |
| 1000000002 | C002 | 8,500.00 | B |
| 1000000003 | C001 | 3,000.00 | X |
| 1000000004 | C003 | 15,000.00 | A |
| 1000000005 | C001 | 9,000.00 | C |
| 1000000006 | C003 | 7,000.00 | B |
| 1000000007 | C002 | 1,500.00 | X |

**ヒント**

- 集計結果を入れる内部テーブル（得意先ID・件数・合計）を作る
- 受注を1件ずつ読み、集計結果に同じ得意先の行があれば足し込み、なければ行を追加する
- 行を足し込むときは、`READ TABLE ... ASSIGNING FIELD-SYMBOL( )` を使うと、行を直接書き換えられる

<details markdown>
<summary>解答例</summary>

```abap
CLASS zcl_order_summary DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.

    TYPES ty_amount TYPE p LENGTH 15 DECIMALS 2.

    TYPES: BEGIN OF ty_order,
             order_id    TYPE c LENGTH 10,
             customer_id TYPE c LENGTH 10,
             amount      TYPE ty_amount,
             status      TYPE c LENGTH 1,
           END OF ty_order.
    TYPES tt_order TYPE STANDARD TABLE OF ty_order WITH EMPTY KEY.

    TYPES: BEGIN OF ty_summary,
             customer_id TYPE c LENGTH 10,
             order_count TYPE i,
             total       TYPE ty_amount,
           END OF ty_summary.
    TYPES tt_summary TYPE STANDARD TABLE OF ty_summary WITH EMPTY KEY.

    METHODS summarize
      IMPORTING it_orders         TYPE tt_order
      RETURNING VALUE(rt_summary) TYPE tt_summary.

  PRIVATE SECTION.
    CONSTANTS c_status_cancel   TYPE c LENGTH 1 VALUE 'X'.
    CONSTANTS c_focus_threshold TYPE ty_amount VALUE 20000.
ENDCLASS.


CLASS zcl_order_summary IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.
    DATA(lt_orders) = VALUE tt_order(
      ( order_id = '1000000001' customer_id = 'C001' amount = '12000.00' status = 'A' )
      ( order_id = '1000000002' customer_id = 'C002' amount = '8500.00'  status = 'B' )
      ( order_id = '1000000003' customer_id = 'C001' amount = '3000.00'  status = 'X' )
      ( order_id = '1000000004' customer_id = 'C003' amount = '15000.00' status = 'A' )
      ( order_id = '1000000005' customer_id = 'C001' amount = '9000.00'  status = 'C' )
      ( order_id = '1000000006' customer_id = 'C003' amount = '7000.00'  status = 'B' )
      ( order_id = '1000000007' customer_id = 'C002' amount = '1500.00'  status = 'X' ) ).

    DATA(lt_summary) = summarize( lt_orders ).

    DATA lv_grand_total TYPE ty_amount.
    LOOP AT lt_summary INTO DATA(ls_summary).
      DATA(lv_mark) = COND string( WHEN ls_summary-total >= c_focus_threshold THEN ` ★重点`
                                   ELSE `` ).
      out->write( |{ ls_summary-customer_id }：{ ls_summary-order_count } 件／合計 { ls_summary-total } 円{ lv_mark }| ).
      lv_grand_total = lv_grand_total + ls_summary-total.
    ENDLOOP.

    out->write( |全体の合計：{ lv_grand_total } 円| ).
  ENDMETHOD.

  METHOD summarize.
    LOOP AT it_orders INTO DATA(ls_order) WHERE status <> c_status_cancel.
      READ TABLE rt_summary ASSIGNING FIELD-SYMBOL(<ls_summary>)
        WITH KEY customer_id = ls_order-customer_id.
      IF sy-subrc = 0.
        " すでに集計結果に行がある：足し込む
        <ls_summary>-order_count = <ls_summary>-order_count + 1.
        <ls_summary>-total       = <ls_summary>-total + ls_order-amount.
      ELSE.
        " まだ行がない：追加する
        APPEND VALUE #( customer_id = ls_order-customer_id
                        order_count = 1
                        total       = ls_order-amount ) TO rt_summary.
      ENDIF.
    ENDLOOP.

    SORT rt_summary BY total DESCENDING.
  ENDMETHOD.

ENDCLASS.
```

出力：

```text
C003：2 件／合計 22000.00 円 ★重点
C001：2 件／合計 21000.00 円 ★重点
C002：1 件／合計 8500.00 円
全体の合計：51500.00 円
```

**別解：データベースのテーブルから読む場合**

入力がデータベースのテーブル ZSALES_ORDER なら、集計は SQL で行うほうが速く、コードも短くなります。

```abap
SELECT FROM zsales_order
  FIELDS customer_id,
         COUNT( * ) AS order_count,
         SUM( net_amount ) AS total,
         currency
  WHERE status <> 'X'
  GROUP BY customer_id, currency
  ORDER BY total DESCENDING
  INTO TABLE @DATA(lt_summary).
```

</details>

**セルフレビューの観点**

- [ ] 取消（X）の受注を除いているか
- [ ] 同じ得意先の受注が、1行にまとまっているか（C001 が2行に分かれていないか）
- [ ] 並び順は合計の大きい順か
- [ ] 「20,000 円以上」の境界（ちょうど 20,000 円）を正しく扱っているか（`>` ではなく `>=`）
- [ ] `'X'` や `20000` のような値を、意味のわかる定数にしているか
- [ ] 集計の処理を、出力の処理と別のメソッドに分けているか（あとでテストしやすい）

### 課題2: レビュー観点のチェックリストで問題点を指摘する（30分）

次のレビュー観点のチェックリストを使って、下のコードの問題点を指摘してください。指摘は「行の内容」「観点の番号」「どう直すか」の形で書きます。

**レビュー観点のチェックリスト**

| No | 観点 |
|---|---|
| 1 | 仕様どおりの条件・並び順になっているか |
| 2 | 命令のあとに sy-subrc（または例外）を確かめているか |
| 3 | LOOP の中で SELECT していないか |
| 4 | SELECT で必要な項目だけを読み、WHERE で絞っているか |
| 5 | 意味のわからない固定値（マジックナンバー）を直接書いていないか |
| 6 | 0で割る、行が見つからないなど、例外が起きる場合に備えているか |
| 7 | 変数名から中身がわかるか |

**仕様**：受付（A）の受注について、得意先ごとの平均金額を出力する。

```abap
CLASS zcl_review_target DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
ENDCLASS.


CLASS zcl_review_target IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.
    SELECT FROM zcustomer
      FIELDS *
      INTO TABLE @DATA(lt_a).

    LOOP AT lt_a INTO DATA(ls_a).
      SELECT FROM zsales_order
        FIELDS net_amount
        WHERE customer_id = @ls_a-customer_id
          AND status = 'A'
        INTO TABLE @DATA(lt_b).

      DATA lv_x TYPE p LENGTH 15 DECIMALS 2.
      CLEAR lv_x.
      LOOP AT lt_b INTO DATA(ls_b).
        lv_x = lv_x + ls_b-net_amount.
      ENDLOOP.

      DATA(lv_y) = lv_x / lines( lt_b ).
      out->write( |{ ls_a-customer_id }：{ lv_y }| ).
    ENDLOOP.
  ENDMETHOD.

ENDCLASS.
```

<details markdown>
<summary>解答例</summary>

| 行の内容 | 観点 | 指摘と直し方 |
|---|---|---|
| `SELECT FROM zcustomer FIELDS *`（WHERE なし） | 4 | すべての項目・すべての得意先を読んでいる。必要な項目（得意先ID）だけにする。そもそも受注側から集計すれば、得意先を全件読む必要はない |
| LOOP の中の `SELECT FROM zsales_order` | 3 | 得意先の数だけデータベースに問い合わせる。`SELECT ... AVG( net_amount ) ... GROUP BY customer_id` で1回にまとめる |
| `lv_x / lines( lt_b )` | 6 | 受付の受注が0件の得意先では、0で割って例外（cx_sy_zerodivide）になる。0件なら計算しない、または出力しない |
| `status = 'A'` | 5 | 'A' の意味がコードから読めない。`c_status_received` のような定数にする |
| `lt_a`、`lt_b`、`lv_x`、`lv_y` | 7 | 中身がわからない。`lt_customers`、`lt_amounts`、`lv_total`、`lv_average` などにする |
| 受注の SELECT のあと | 2 | 0件の場合の考慮がない（上の0で割る問題につながる） |

直したコードの例：

```abap
CLASS zcl_review_target DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.

  PRIVATE SECTION.
    CONSTANTS c_status_received TYPE c LENGTH 1 VALUE 'A'.
ENDCLASS.


CLASS zcl_review_target IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.
    SELECT FROM zsales_order
      FIELDS customer_id,
             AVG( net_amount AS DEC( 15, 2 ) ) AS average_amount,
             currency
      WHERE status = @c_status_received
      GROUP BY customer_id, currency
      ORDER BY customer_id
      INTO TABLE @DATA(lt_averages).

    IF sy-subrc <> 0.
      out->write( `受付の受注はありません` ).
      RETURN.
    ENDIF.

    LOOP AT lt_averages INTO DATA(ls_average).
      out->write( |{ ls_average-customer_id }：{ ls_average-average_amount } { ls_average-currency }| ).
    ENDLOOP.
  ENDMETHOD.

ENDCLASS.
```

- `AVG( 項目 AS DEC( 15, 2 ) )` は、平均の結果を小数第2位までの数で受け取る書き方です
- SQL で集計すると、受注が0件の得意先はそもそも結果に出てこないため、0で割る問題も起きません
- `RETURN` は、メソッドの処理をそこで終える命令です

</details>

### 課題3: 振り返り（20分）

次の3つを書いてください。

1. 今回の内容で、一番大事だと思ったことを3行でまとめる
2. ABAP の文法で、ほかの言語（知っていれば）や自分の予想と違って驚いたことを書き出す
3. 演習のバグ探しで、見落としたものと、次に見落とさないための自分なりのチェック方法

---

## 実務でどう使われるか

| よくある作業 | この回の内容との関係 |
|---|---|
| アドオン開発 | 帳票・インターフェースなどの処理は、SELECT で読み、内部テーブルで加工し、出力する流れが基本。クラスに分けて書く |
| 改修 | 既存のコードを読み、どの SELECT・どの LOOP を直せばよいかを特定する。クラシック ABAP のコードを読む場面も多い |
| コードレビュー | sy-subrc の確認漏れ、LOOP の中の SELECT、マジックナンバーなどを、チェックリストで確認する |
| テスト | 「0件」「見つからない」「境界の値」のケースを、テストの観点として洗い出す |
| 運用保守 | 「帳票の金額がおかしい」という問い合わせに対し、コードを読んで原因（条件の誤り、c 型の切り捨てなど）を推測する。実行時エラー（ショートダンプ）の内容から、例外の原因を調べる |

## スキルシートに書ける表現の例

> 研修で学んだ内容と、実務で経験した内容は区別して書きます。研修で学んだものは「（研修）」と書き添えるなど、読み手が区別できるようにしてください。

- ABAP の基本文法（データ型、構造、内部テーブル、LOOP・READ TABLE・SORT、ABAP SQL、クラス・例外処理）を理解（研修）
- クラシック ABAP と ABAP Cloud の違い、クリーンコアの考え方を理解（研修）
- 処理仕様（得意先別の受注集計）からの ABAP のコーディングと、セルフレビュー（研修での演習）
- レビュー観点のチェックリストを用いた ABAP のコードレビュー（研修での演習）

---

## 今回のまとめ

### 学習した内容

#### 位置づけ編
- ABAP は SAP の中で動く業務ロジックの言語。開発ツールは ADT（新しい開発）と SAP GUI のエディタ
- クラシック ABAP と ABAP Cloud の違い。ABAP Cloud は公開された部品だけを使い、クリーンコアを実現する

#### 文法編
- データ型（i、p、c、n、string、d、t）と、インライン宣言
- 構造（表の1行）と内部テーブル（表全体）、VALUE による値の組み立て
- 条件分岐（IF、CASE、COND、SWITCH）と繰り返し（LOOP、DO、WHILE）
- 内部テーブルの操作（READ TABLE、テーブル式、SORT、DELETE、APPEND）と sy-subrc
- ABAP SQL（SELECT、結合、集計、`@` のホスト変数）
- クラス・メソッド・例外処理（TRY・CATCH、例外クラス）

### 重要なポイント

1. **命令のあとは sy-subrc を確かめる** — 「見つからなかった」ことに気づかないと、前のデータが残ったまま処理が進む
2. **LOOP の中で SELECT しない** — まとめて読むか、SQL で結合・集計する
3. **型の切り捨て・丸めに注意** — c 型は黙って切り捨て、整数の割り算は四捨五入
4. **INTO はコピー、ASSIGNING は行そのもの** — 行を書き換えるときは ASSIGNING を使う
5. **新しく書くときは ABAP Cloud の書き方** — ただし実務ではクラシック ABAP も読めるようにしておく

### 初心者がつまずきやすいポイント

| つまずきポイント | 結論 |
|---|---|
| 文法エラーが消えない | まずピリオドの付け忘れを疑う。次に、引き算の `-` の前後の空白、`@` の付け忘れを確認する |
| 文字が途中で切れる | c 型の長さが足りない。インライン宣言で `'..'` を使うと、最初の値の長さで固定される |
| LOOP の中で書き換えたのに反映されない | `INTO` はコピー。`ASSIGNING FIELD-SYMBOL( )` を使うか、`MODIFY` で書き戻す |
| テーブル式でプログラムが止まる | 行が見つからないと例外になる。`line_exists( )` で先に確かめる |
| `'` と `` ` `` と `|` の違いがわからない | 固定長の文字、可変長の文字列、変数を埋め込める文字列テンプレート。迷ったらバッククォートかテンプレートを使う |
| クラスの `->` と `=>` の違い | オブジェクトを作ってから呼ぶものは `->`、作らずに呼ぶ（CLASS-METHODS）ものは `=>` |

### 次回の予告

次回（#6）は、ABAP の実践編です。

- CDS ビュー：データベースのデータを、業務の意味のある形で定義する仕組み
- RAP：CDS ビューから、Fiori の画面で使える Web API（OData サービス）までを作る仕組み
- 帳票とアドオンの種類、標準を変更しない拡張（BAdI）とクリーンコア
- アドオン設計書（機能設計書）の書き方

今回学んだ SELECT や内部テーブルの考え方が、CDS ビューや RAP の土台になります。
