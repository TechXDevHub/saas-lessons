# SAP⑤：ABAP 実践（CDS・RAP・帳票・アドオン設計書）

> **#6** ／ 講義6時間 + 課題2時間
> 前提知識: [ABAP 基礎](04_ABAP_Basics.md)（#5）

!!! env "この回の進め方（確認日：2026-12-09）"
    - この回も実行環境を使わず、**定義を読む・設計書を書く演習**で学びます。環境の状況は [#5](04_ABAP_Basics.md) の冒頭と [#2](01_SAP_Overview.md) を参照してください。
    - CDS ビューと RAP の正式な説明は、公式の [ABAP Cloud のドキュメント](https://help.sap.com/docs/abap-cloud)（[CDS ビューエンティティ](https://help.sap.com/docs/abap-cloud/abap-data-models/cds-view-entities)、[RAP](https://help.sap.com/docs/abap-cloud/abap-rap/abap-restful-application-programming-model)）で確認できます。

## 今回のスケジュール（8時間）

| 時間 | 内容 | 対応セクション |
|---|---|---|
| **9:00-10:30** | CDS ビュー：SQL との違い、関連付け、アノテーション | セクション1 |
| **10:30-12:00** | RAP：ビジネスオブジェクトから OData サービスまでの流れ | セクション2 |
| **12:00-13:00** | 昼休憩 | — |
| **13:00-14:30** | 帳票とアドオンの種類、拡張ポイント（BAdI）、クリーンコア | セクション3 |
| **14:30-16:00** | アドオン設計書の書き方 | セクション4 |
| **16:00-18:00** | 課題 | — |

## この回のゴール

- CDS ビューの役割を説明でき、定義（関連付け、アノテーション）を読める
- RAP の構成（CDS → 振る舞い定義 → サービス定義 → サービスバインディング → OData → Fiori Elements）を図で説明できる
- アドオンの種類（帳票・インターフェース・データ変換・拡張・フォーム・ワークフロー）を説明し、要望を分類できる
- BAdI とクリーンコアの考え方を説明できる
- アドオン設計書（機能設計書）を書ける

---

## はじめに：今回の位置づけ

#5 では ABAP の文法を学びました。今回は、それを使って**実際のアドオンがどんな部品でできているか**と、**作る前に何を決めて設計書に書くか**を学びます。

```mermaid
flowchart LR
  R["要件定義<br>Gap への対応方針<br>（#1）"] --> D["アドオン設計書<br>（今回のセクション4）"] --> B["開発<br>CDS・RAP・ABAP<br>（今回のセクション1・2）"] --> T["テスト<br>（#7）"]
```

実務では、**設計書を書く仕事**と**設計書を読んで作る仕事**の両方があります。設計書の書き方を知っていると、作る側に回ったときも「設計書に何が足りないか」に気づけます。

### この回で使う架空のテーブル

#5 の ZCUSTOMER（得意先）、ZSALES_ORDER（受注ヘッダ）に加えて、受注明細のテーブルを使います。

```abap
@EndUserText.label : '受注明細（研修用）'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zsales_item {
  key client           : abap.clnt not null;
  key order_id         : abap.char(10) not null;
  key item_no          : abap.numc(4) not null;
  material_id          : abap.char(18);
  requested_date       : abap.dats;
  order_quantity       : abap.int4;
  delivered_quantity   : abap.int4;
  @Semantics.amount.currencyCode : 'zsales_item.currency'
  unit_price           : abap.curr(15,2);
  currency             : abap.cuky;
}
```

| 項目 | 意味 |
|---|---|
| item_no | 明細番号（0010、0020 …） |
| material_id | 品目（商品）のID |
| requested_date | 納期（お客様の希望日） |
| order_quantity / delivered_quantity | 受注数量 / 出荷済みの数量（研修では、文房具を個数で数えるので整数にしている） |
| unit_price | 単価 |

> 実務の SAP では、数量は「数量の型（QUAN）」と「単位（個、箱、ダース など）」をセットで持ちます。研修では計算を簡単にするため整数にしています。

---

## 【9:00-10:30】 セクション1: CDS ビュー

### 1.1 CDS ビューとは（9:00-9:20）

**CDS ビュー**（Core Data Services のビュー）は、データベースのテーブルを**業務の意味がわかる形**に定義し直す仕組みです。
S/4HANA では、画面・帳票・API のほとんどが CDS ビューの上に作られています。

```mermaid
flowchart TB
  subgraph DBL["データベース（テーブル）"]
    T1[("zsales_order")]
    T2[("zsales_item")]
    T3[("zcustomer")]
  end
  subgraph CDSL["CDS ビュー（業務の意味）"]
    V1["ZI_SalesOrder<br>受注"]
    V2["ZI_SalesOrderItem<br>受注明細"]
    V3["ZI_Customer<br>得意先"]
  end
  T1 --> V1
  T2 --> V2
  T3 --> V3
  V1 -. 関連付け .-> V3
  V1 -. 関連付け .-> V2
  V1 --> U1["Fiori の画面"]
  V1 --> U2["帳票・分析"]
  V1 --> U3["API（OData）"]
  V1 --> U4["ABAP のプログラム"]
```

#5 の SELECT と比べると、次の違いがあります。

| | ABAP の SELECT 文 | CDS ビュー |
|---|---|---|
| どこに書くか | プログラムの中 | 独立した部品として定義する（何度でも使い回せる） |
| 名前 | テーブルの項目名（`order_id`） | 業務の言葉に近い名前を付けられる（`OrderId`） |
| テーブルのつながり | 毎回 JOIN を書く | **関連付け（association）**として定義しておき、必要なときだけたどる |
| 追加の情報 | 持てない | **アノテーション**で「金額の通貨」「画面での表示順」「権限チェック」などを書き添えられる |
| 使う側 | そのプログラムだけ | 画面、帳票、API、ほかの CDS ビュー、ABAP |

> SAP は標準でも大量の CDS ビューを用意しています（例：受注の標準 CDS ビュー）。ABAP Cloud では、#5 で学んだとおり、SAP が**公開した**標準 CDS ビューを読むのが基本です。標準テーブル（VBAK など）を直接読むのではなく、公開された CDS ビューを探すのが最初の作業になります。

#### CDS ビューの名前の付け方

多くのプロジェクトで、役割によって接頭辞を変えます（SAP の標準にならった命名です）。

| 接頭辞 | 役割 | 例 |
|---|---|---|
| `ZI_` | 基本となるビュー（Interface）。いろいろな用途から使い回す | ZI_SalesOrder |
| `ZR_` | RAP のビジネスオブジェクトの土台になるビュー | ZR_SalesOrder |
| `ZC_` | 特定の画面や用途のためのビュー（Consumption） | ZC_SalesOrder |

### 1.2 CDS ビューの定義の書き方（9:20-9:45）

CDS ビューは、ADT で **define view entity**（ビューエンティティ）という形で定義します。

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '得意先（研修用）'
define view entity ZI_Customer
  as select from zcustomer
{
  key customer_id   as CustomerId,
      customer_name as CustomerName,
      region        as Region
}
```

| 部分 | 意味 |
|---|---|
| `@...` | アノテーション（ビューに付ける追加の情報） |
| `define view entity ZI_Customer` | ビューの名前 |
| `as select from zcustomer` | 元にするテーブル（またはほかの CDS ビュー） |
| `{ ... }` | ビューの項目の一覧（カンマ区切り） |
| `key` | キー項目（1行を特定する項目） |
| `customer_id as CustomerId` | テーブルの項目に、ビューでの名前を付ける |

> 古いシステムでは `define view`（ビューエンティティではない、古い形式の CDS ビュー）で書かれたものも見かけます。古い形式は `@AbapCatalog.sqlViewName` というアノテーションを必ず持っているのが見分け方です。新しく作るときは `define view entity` を使います。

受注ヘッダのビューは、計算した項目や条件付きの項目も持てます。

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '受注（研修用）'
define view entity ZI_SalesOrder
  as select from zsales_order
  association [0..1] to ZI_Customer       as _Customer on $projection.CustomerId = _Customer.CustomerId
  association [0..*] to ZI_SalesOrderItem as _Item     on $projection.OrderId = _Item.OrderId
{
  key order_id    as OrderId,
      customer_id as CustomerId,
      order_date  as OrderDate,
      @Semantics.amount.currencyCode: 'Currency'
      net_amount  as NetAmount,
      currency    as Currency,
      status      as Status,
      case status
        when 'X' then 'X'
        else ' '
      end         as IsCancelled,

      _Customer,
      _Item
}
```

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '受注明細（研修用）'
define view entity ZI_SalesOrderItem
  as select from zsales_item
  association [1..1] to ZI_SalesOrder as _Order on $projection.OrderId = _Order.OrderId
{
  key order_id                              as OrderId,
  key item_no                               as ItemNo,
      material_id                           as MaterialId,
      requested_date                        as RequestedDate,
      order_quantity                        as OrderQuantity,
      delivered_quantity                    as DeliveredQuantity,
      order_quantity - delivered_quantity   as OpenQuantity,
      @Semantics.amount.currencyCode: 'Currency'
      unit_price                            as UnitPrice,
      currency                              as Currency,

      _Order
}
```

- `order_quantity - delivered_quantity as OpenQuantity` のように、**計算した項目**を定義できます（受注残数量）
- `case ... end` で、条件によって値を変える項目を定義できます
- `_Customer`、`_Item`、`_Order` は関連付けです（次の 1.3 で説明します）

### 1.3 関連付け（association）（9:45-10:05）

**関連付け**は、「このビューは、あのビューとこの条件でつながっている」という**つながりの定義**です。

```abap
association [0..1] to ZI_Customer as _Customer on $projection.CustomerId = _Customer.CustomerId
```

| 部分 | 意味 |
|---|---|
| `[0..1]` | 相手が何件あるか（**多重度**）。0件か1件 |
| `to ZI_Customer` | つながる相手のビュー |
| `as _Customer` | 関連付けの名前。アンダースコア（_）で始めるのが慣習 |
| `on $projection.CustomerId = _Customer.CustomerId` | つなぐ条件。`$projection` は「このビューの項目」という意味 |

多重度の読み方：

| 書き方 | 意味 | 例 |
|---|---|---|
| `[0..1]` | 0件か1件 | 受注 → 得意先（得意先が未登録のこともある） |
| `[1..1]` | 必ず1件 | 受注明細 → 受注ヘッダ |
| `[0..*]` | 0件以上 | 受注ヘッダ → 受注明細 |

```mermaid
flowchart LR
  C["ZI_Customer<br>得意先"]
  O["ZI_SalesOrder<br>受注"]
  I["ZI_SalesOrderItem<br>受注明細"]
  O -- "_Customer [0..1]" --> C
  O -- "_Item [0..*]" --> I
  I -- "_Order [1..1]" --> O
```

#### JOIN との違い

関連付けは、定義しただけでは結合されません。**使う側が「たどった」ときに初めて結合**されます。

```abap
" ABAP から CDS ビューを読み、関連付けをたどって得意先名を取る
SELECT FROM zi_salesorder
  FIELDS OrderId,
         CustomerId,
         \_Customer-CustomerName AS CustomerName,
         NetAmount,
         Currency
  WHERE Status = 'A'
  INTO TABLE @DATA(lt_orders).
```

- `\_Customer-CustomerName` のように、`\関連付けの名前-項目名` でたどります（**パス式**）
- 得意先名が必要ない処理では、得意先のテーブルは読まれません。JOIN を毎回書くより無駄がありません

CDS ビューの定義の中でもたどれます。

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '受注（得意先名つき・研修用）'
define view entity ZI_SalesOrderWithName
  as select from ZI_SalesOrder
{
  key OrderId,
      CustomerId,
      _Customer.CustomerName as CustomerName,
      OrderDate,
      @Semantics.amount.currencyCode: 'Currency'
      NetAmount,
      Currency
}
```

### 1.4 アノテーション（10:05-10:20）

**アノテーション**は、`@` で始まる「追加の情報」です。CDS ビューの動きや、画面での見え方を決めます。

| アノテーション | 意味 |
|---|---|
| `@EndUserText.label: '...'` | ビューや項目の説明（画面の見出しにも使われる） |
| `@AccessControl.authorizationCheck: #CHECK` | 権限チェックを行う。`#NOT_REQUIRED` は「不要」 |
| `@Semantics.amount.currencyCode: 'Currency'` | この項目は金額で、通貨は Currency 項目である |
| `@UI.lineItem: [ { position: 10 } ]` | 一覧画面の列として、10番目の位置に表示する |
| `@UI.selectionField: [ { position: 10 } ]` | 一覧画面の検索条件として表示する |
| `@UI.identification: [ { position: 10 } ]` | 詳細画面に表示する |
| `@Consumption.valueHelpDefinition` | 入力欄の候補（入力ヘルプ）を、どのビューから出すか |
| `@Metadata.allowExtensions: true` | アノテーションを別ファイル（メタデータ拡張）に分けて書けるようにする |

アノテーションには、大きく2種類の役割があります。

```mermaid
flowchart LR
  A["アノテーション"] --> B["データの意味<br>@Semantics<br>@EndUserText"]
  A --> C["権限<br>@AccessControl"]
  A --> D["画面の見え方<br>@UI<br>@Consumption"]
  D --> F["Fiori Elements が<br>読み取って画面を作る<br>（セクション2）"]
```

**画面の見え方（@UI）をアノテーションで書く**のが、S/4HANA の画面開発の大きな特徴です。画面のプログラムを書かなくても、アノテーションから一覧画面や詳細画面が自動で作られます（セクション2 と #7 で説明します）。

#### 権限チェック（アクセス制御）

`@AccessControl.authorizationCheck: #CHECK` にすると、**アクセス制御**（DCL）という別の定義で、「どの利用者がどの行を見られるか」を決められます。
たとえば「営業担当者は、自分の担当地域の得意先の受注だけを見られる」といった制御です。
定義は `define role` で書き、SAP の権限の仕組み（権限オブジェクト）と結びつけます。研修では書き方の詳細は扱いませんが、**帳票の設計書では「誰がどのデータを見られるか」を必ず決める**（セクション4）ことを覚えておいてください。

### 1.5 演習：CDS の定義を読む（10:20-10:30）

次の CDS ビューの定義を読んで、質問に答えてください。

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '納期遅れの受注明細（研修用）'
define view entity ZI_OverdueItem
  as select from ZI_SalesOrderItem
{
  key OrderId,
  key ItemNo,
      _Order.CustomerId  as CustomerId,
      MaterialId,
      RequestedDate,
      OpenQuantity,
      dats_days_between( RequestedDate, $session.system_date ) as DaysOverdue
}
where OpenQuantity > 0
  and RequestedDate < $session.system_date
  and _Order.Status <> 'X'
```

1. このビューには、どんな行が含まれますか（日本語で説明する）
2. `DaysOverdue` は何を表しますか
3. 取消（X）の受注の明細は含まれますか。その理由は
4. 得意先名を追加したいとき、どう書けばよいですか

<details markdown>
<summary>解答例</summary>

1. 受注残（まだ出荷していない数量）があり、納期が今日より前で、受注が取消ではない明細。つまり「**納期遅れの受注明細**」
2. 納期から今日までの日数（何日遅れているか）。`dats_days_between( 日付1, 日付2 )` は2つの日付の間の日数を返す関数、`$session.system_date` は今日の日付
3. 含まれない。`_Order.Status <> 'X'` で、関連付けをたどった先の受注ヘッダの状態で絞り込んでいるため
4. 受注ヘッダからさらに得意先をたどる。`_Order._Customer.CustomerName as CustomerName,` を項目の一覧に加える

</details>

---

## 【10:30-12:00】 セクション2: RAP

### 2.1 OData とは（10:30-10:45）

Fiori の画面は、ブラウザの中で動きます。ブラウザの画面が SAP のデータを読んだり更新したりするには、**Web API**（ネットワーク越しにデータをやりとりする窓口）が必要です。
SAP では、この Web API に **OData**（オーデータ）という標準の形式を使います。

```mermaid
sequenceDiagram
  participant B as ブラウザ（Fiori の画面）
  participant S as SAP（OData サービス）
  participant D as データベース
  B->>S: 受注の一覧をください（HTTP の GET）
  S->>D: SELECT
  D-->>S: 受注のデータ
  S-->>B: 受注の一覧（JSON 形式）
  B->>S: この受注の状態を変えて（HTTP の PATCH）
  S->>S: チェック（得意先は存在するか など）
  S->>D: UPDATE
  S-->>B: 結果（成功、またはエラーメッセージ）
```

OData の特徴：

| 特徴 | 説明 |
|---|---|
| URL でデータを指定する | `.../SalesOrder` で一覧、`.../SalesOrder('1000000001')` で1件 |
| 条件・並び順も URL で指定する | `?$filter=Status eq 'A'&$orderby=OrderDate desc` |
| 読む・作る・変える・消すの操作が決まっている | HTTP の GET・POST・PATCH・DELETE |
| データの形（メタデータ）を公開する | 画面の側が、どんな項目があるかを自動で知ることができる |

> OData の仕様は [OData の公式サイト](https://www.odata.org/) で公開されています。SAP の新しい開発では OData V4 が主に使われます。

### 2.2 RAP の全体像（10:45-11:05）

**RAP**（ABAP RESTful Application Programming Model）は、CDS ビューを土台にして、**OData サービスと Fiori の画面までを一続きで作る**ための仕組みです。ABAP Cloud での画面・API の開発は RAP で行います。

```mermaid
flowchart TB
  T[("テーブル<br>zsales_order")] --> R["① CDS ビュー（土台）<br>ZR_SalesOrder<br>define root view entity"]
  R --> BD["② 振る舞い定義<br>ZR_SalesOrder<br>作成・更新・削除、チェック"]
  BD --> BP["振る舞いの実装<br>ABAP クラス ZBP_R_SalesOrder<br>チェックの中身"]
  R --> C["③ 投影ビュー<br>ZC_SalesOrder<br>画面用の項目と @UI"]
  BD --> CB["投影の振る舞い定義<br>ZC_SalesOrder<br>画面で使う操作を選ぶ"]
  C --> SD["④ サービス定義<br>ZUI_SalesOrder<br>公開するビューを選ぶ"]
  SD --> SB["⑤ サービスバインディング<br>ZUI_SALESORDER_O4<br>OData V4・画面用"]
  SB --> OD["OData サービス<br>（URL）"]
  OD --> FE["⑥ Fiori Elements<br>一覧画面・詳細画面"]
```

| 番号 | 部品 | 役割 | たとえると |
|---|---|---|---|
| ① | CDS ビュー（ルート） | 業務データの形を決める。**ビジネスオブジェクト**（受注などの業務のまとまり）の土台 | データの設計図 |
| ② | 振る舞い定義 | 作成・更新・削除ができるか、保存前のチェック、ボタンで動く処理（アクション）を決める | 業務のルール |
| ③ | 投影ビュー | 画面に見せる項目を選び、@UI で見え方を決める | 画面ごとの窓 |
| ④ | サービス定義 | どのビューを外に公開するかを決める | 公開する窓の一覧 |
| ⑤ | サービスバインディング | 公開の形式（OData V4、画面用か API 用か）を決め、URL を作る | 窓口の住所 |
| ⑥ | Fiori Elements | アノテーションを読んで、画面を自動で作る | 自動で作られる画面 |

#### managed と unmanaged

| | managed（マネージド） | unmanaged（アンマネージド） |
|---|---|---|
| 保存の処理 | RAP が自動で行う（テーブルへの書き込みを書かなくてよい） | 自分で書く |
| 向いている場面 | 新しく作る独自のデータ | すでにある処理（既存の保存プログラム）を使いたいとき |

この回では、新規の開発でよく使う **managed** の構成を読みます。

### 2.3 ① ルートの CDS ビュー（11:05-11:15）

ビジネスオブジェクトの土台になるビューは、`define root view entity` で定義します。**root**（ルート）は「この業務のまとまりの一番上」という意味です。

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '受注（RAP 研修用）'
define root view entity ZR_SalesOrder
  as select from zsales_order
  association [0..1] to ZI_Customer as _Customer on $projection.CustomerId = _Customer.CustomerId
{
  key order_id    as OrderId,
      customer_id as CustomerId,
      order_date  as OrderDate,
      @Semantics.amount.currencyCode: 'Currency'
      net_amount  as NetAmount,
      currency    as Currency,
      status      as Status,

      _Customer
}
```

> 研修では、受注ヘッダだけのビジネスオブジェクトにしています。実務では、受注ヘッダ（親）と受注明細（子）を **composition**（親子の関係）でつなぎ、1つのビジネスオブジェクトとして扱います。また、同時に2人が更新したときの衝突を防ぐため、「最終更新日時」の項目をテーブルに持たせるのが一般的です。

### 2.4 ② 振る舞い定義と実装（11:15-11:35）

**振る舞い定義**（Behavior Definition）は、ビジネスオブジェクトに「何ができるか」「どんなルールがあるか」を書く定義です。

```abap
managed implementation in class zbp_r_salesorder unique;
strict ( 2 );

define behavior for ZR_SalesOrder alias SalesOrder
persistent table zsales_order
lock master
authorization master ( instance )
{
  create;
  update;
  delete;

  field ( mandatory : create, readonly : update ) OrderId;
  field ( mandatory ) CustomerId, OrderDate;

  validation validateCustomer on save { create; field CustomerId; }

  mapping for zsales_order
  {
    OrderId    = order_id;
    CustomerId = customer_id;
    OrderDate  = order_date;
    NetAmount  = net_amount;
    Currency   = currency;
    Status     = status;
  }
}
```

| 行 | 意味 |
|---|---|
| `managed implementation in class zbp_r_salesorder unique;` | managed で作る。独自の処理は ZBP_R_SalesOrder クラスに書く |
| `strict ( 2 );` | 新しい厳しめの文法チェックを使う |
| `alias SalesOrder` | このビジネスオブジェクトを、コードの中では SalesOrder と呼ぶ |
| `persistent table zsales_order` | 保存先のテーブル |
| `lock master` | 更新中は、ほかの人が同じ受注を更新できないようにロックする |
| `authorization master ( instance )` | 1件ごとに権限をチェックする |
| `create; update; delete;` | 作成・更新・削除ができる |
| `field ( mandatory : create, readonly : update ) OrderId;` | 受注番号は、作成時は必須、作成後は変更できない |
| `field ( mandatory ) CustomerId, OrderDate;` | 得意先と受注日は必須 |
| `validation validateCustomer on save { ... }` | 保存するときに、得意先をチェックする（作成時と、得意先が変わったとき） |
| `mapping for zsales_order { ... }` | ビューの項目名と、テーブルの項目名の対応 |

振る舞い定義に書いた独自の処理（ここではチェックと権限）の中身は、ABAP のクラスに書きます。
このクラスは**振る舞いの実装**（ビヘイビアプール）と呼ばれ、クラス本体は空で、中に**ローカルクラス**を書くのが決まりです。

```abap
CLASS zbp_r_salesorder DEFINITION
  PUBLIC
  ABSTRACT
  FINAL
  FOR BEHAVIOR OF zr_salesorder.
ENDCLASS.


CLASS zbp_r_salesorder IMPLEMENTATION.
ENDCLASS.
```

同じクラスの「ローカル型」（Local Types）の部分に、処理の中身を書きます。

```abap
CLASS lhc_salesorder DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    METHODS get_instance_authorizations FOR INSTANCE AUTHORIZATION
      IMPORTING keys REQUEST requested_authorizations FOR SalesOrder RESULT result.

    METHODS validateCustomer FOR VALIDATE ON SAVE
      IMPORTING keys FOR SalesOrder~validateCustomer.
ENDCLASS.


CLASS lhc_salesorder IMPLEMENTATION.

  METHOD get_instance_authorizations.
    " 研修用のため、権限チェックは行わない（すべて許可する）
  ENDMETHOD.

  METHOD validateCustomer.
    " 保存しようとしている受注の得意先IDを読む
    READ ENTITIES OF zr_salesorder IN LOCAL MODE
      ENTITY SalesOrder
        FIELDS ( CustomerId )
        WITH CORRESPONDING #( keys )
      RESULT DATA(lt_orders).

    IF lt_orders IS INITIAL.
      RETURN.
    ENDIF.

    " 得意先マスタにあるかを、まとめて調べる（LOOP の中で SELECT しない）
    SELECT FROM zcustomer
      FIELDS customer_id
      FOR ALL ENTRIES IN @lt_orders
      WHERE customer_id = @lt_orders-CustomerId
      INTO TABLE @DATA(lt_customers).

    LOOP AT lt_orders INTO DATA(ls_order).
      IF NOT line_exists( lt_customers[ customer_id = ls_order-CustomerId ] ).
        " 保存を止める
        APPEND VALUE #( %tky = ls_order-%tky ) TO failed-salesorder.
        " 画面に出すエラーメッセージ
        APPEND VALUE #( %tky = ls_order-%tky
                        %msg = new_message_with_text(
                                 severity = if_abap_behv_message=>severity-error
                                 text     = |得意先 { ls_order-CustomerId } は登録されていません| )
                        %element-CustomerId = if_abap_behv=>mk-on )
          TO reported-salesorder.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.

ENDCLASS.
```

読むときのポイント：

| 書き方 | 意味 |
|---|---|
| `READ ENTITIES OF ... IN LOCAL MODE` | ビジネスオブジェクトのデータを読む（**EML**：RAP のデータを操作する ABAP の文法）。保存前のデータも読める |
| `keys` | チェックの対象になった受注のキーの一覧 |
| `%tky` | 1件を特定するキー（RAP が自動で用意する項目） |
| `FOR ALL ENTRIES IN @lt_orders` | 内部テーブルの各行を条件にして、まとめて SELECT する。**内部テーブルが空だと全件読んでしまう**ので、その前に空かどうかを確かめている |
| `failed-salesorder` | 失敗した受注を入れる。ここに入ると保存されない |
| `reported-salesorder` | 画面に返すメッセージを入れる。`%element-CustomerId` で、得意先の入力欄にエラーの印が付く |

> 保存前の処理には、**validation**（チェック。データは変えない）のほかに、**determination**（値を自動で決める。例：受注日が空なら今日を入れる）と、**action**（画面のボタンで動く処理。例：「出荷済にする」）があります。

### 2.5 ③〜⑤ 投影・サービス定義・サービスバインディング（11:35-11:50）

#### ③ 投影ビューと投影の振る舞い定義

**投影ビュー**（projection view）は、ビジネスオブジェクトのうち、**この画面で使う項目**を選び、画面の見え方（@UI）を書くビューです。
1つのビジネスオブジェクトから、用途の違う複数の画面（営業向け、経理向け など）を作れるように、層を分けています。

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '受注（画面用・研修用）'
@UI.headerInfo: { typeName: '受注',
                  typeNamePlural: '受注',
                  title: { type: #STANDARD, value: 'OrderId' } }
define root view entity ZC_SalesOrder
  provider contract transactional_query
  as projection on ZR_SalesOrder
{
      @UI.facet: [ { id: 'General',
                     purpose: #STANDARD,
                     type: #IDENTIFICATION_REFERENCE,
                     label: '基本情報',
                     position: 10 } ]
      @UI.lineItem: [ { position: 10 } ]
      @UI.identification: [ { position: 10 } ]
      @UI.selectionField: [ { position: 10 } ]
      @EndUserText.label: '受注番号'
  key OrderId,

      @UI.lineItem: [ { position: 20 } ]
      @UI.identification: [ { position: 20 } ]
      @UI.selectionField: [ { position: 20 } ]
      @EndUserText.label: '得意先'
      @Consumption.valueHelpDefinition: [ { entity: { name: 'ZI_Customer', element: 'CustomerId' } } ]
      CustomerId,

      @UI.lineItem: [ { position: 30 } ]
      @UI.identification: [ { position: 30 } ]
      @EndUserText.label: '受注日'
      OrderDate,

      @UI.lineItem: [ { position: 40 } ]
      @UI.identification: [ { position: 40 } ]
      @EndUserText.label: '受注金額'
      NetAmount,

      @UI.identification: [ { position: 50 } ]
      @EndUserText.label: '通貨'
      Currency,

      @UI.lineItem: [ { position: 60 } ]
      @UI.identification: [ { position: 60 } ]
      @UI.selectionField: [ { position: 30 } ]
      @EndUserText.label: '状態'
      Status,

      _Customer
}
```

| アノテーション | 画面での意味 |
|---|---|
| `@UI.headerInfo` | 詳細画面の見出し（「受注」と、受注番号をタイトルにする） |
| `@UI.lineItem` | 一覧画面の列と、その並び順（position の小さい順に左から） |
| `@UI.selectionField` | 一覧画面の上の検索条件 |
| `@UI.facet` と `@UI.identification` | 詳細画面に「基本情報」のまとまりを作り、その中に表示する項目 |
| `@Consumption.valueHelpDefinition` | 得意先の入力欄に、ZI_Customer から候補を出す |
| `provider contract transactional_query` | この投影ビューを、更新もできる画面（トランザクション用）として使う |

投影の振る舞い定義では、土台の振る舞いのうち、この画面で使うものを選びます。

```abap
projection;
strict ( 2 );

define behavior for ZC_SalesOrder alias SalesOrder
{
  use create;
  use update;
  use delete;
}
```

たとえば照会専用の画面なら、`use` を書かなければ作成・更新・削除のボタンは出ません。

#### ④ サービス定義

公開するビューを選びます。入力ヘルプに使う得意先のビューも公開します。

```abap
@EndUserText.label: '受注管理（研修用）'
define service ZUI_SalesOrder {
  expose ZC_SalesOrder as SalesOrder;
  expose ZI_Customer   as Customer;
}
```

#### ⑤ サービスバインディング

サービスバインディングはコードではなく、ADT の**設定の画面**で作ります。決めることは次の3つです。

| 決めること | この例での値 |
|---|---|
| 名前 | ZUI_SALESORDER_O4（`_O4` は OData V4 の意味で付けることが多い） |
| バインディングの種類 | OData V4 - UI（画面用）。外部のシステムに公開するなら Web API 用を選ぶ |
| 元にするサービス定義 | ZUI_SalesOrder |

作成して**公開（Publish）**すると、OData サービスの URL ができます。ADT にはプレビューの機能があり、Fiori Elements の画面をその場で確認できます。操作の手順は [RAP のドキュメント](https://help.sap.com/docs/abap-cloud/abap-rap/abap-restful-application-programming-model) で最新の内容を確認してください。

### 2.6 演習：要望から変える場所を答える（11:50-12:00）

ZC_SalesOrder の画面を使っている営業部から、次の要望が来ました。それぞれ、**どの部品（①〜⑤）を変えればよいか**を答えてください。

1. 一覧画面に、受注日の列を表示したくない
2. 受注金額が0円以下なら保存できないようにしたい
3. 一覧画面の検索条件に、受注日を追加したい
4. この画面からは削除できないようにしたい（ほかの画面では削除できるままにする）
5. 外部の物流システムから、同じ受注データを API で読めるようにしたい

<details markdown>
<summary>解答例</summary>

| No | 変える部品 | 内容 |
|---|---|---|
| 1 | ③ 投影ビュー | OrderDate の `@UI.lineItem` を外す |
| 2 | ② 振る舞い定義と実装 | 金額のチェック（validation）を追加し、実装クラスに中身を書く |
| 3 | ③ 投影ビュー | OrderDate に `@UI.selectionField` を付ける |
| 4 | ③ 投影の振る舞い定義 | `use delete;` を消す。土台の振る舞い定義（②）は変えないので、ほかの画面には影響しない |
| 5 | ④⑤（③も） | API 用の投影ビュー・サービス定義を作り、Web API 用のサービスバインディングで公開する。画面用と分けることで、画面の変更が API に影響しない |

</details>

---

## 【13:00-14:30】 セクション3: 帳票・アドオンの種類と拡張の考え方

### 3.1 帳票の種類（13:00-13:20）

SAP の「帳票」には、画面で見る一覧と、印刷・送付する書類の2種類があります。

| 種類 | 説明 | 例 | 作り方 |
|---|---|---|---|
| **一覧帳票** | 条件を指定して、データを表形式で画面に出す。並べ替え・絞り込み・表計算ソフトへの出力ができる | 得意先別の受注残一覧、日別の出荷実績 | クラシック：ALV。新しい作り方：CDS ＋ Fiori Elements の一覧画面 |
| **フォーム（書類）** | 決まったレイアウトで印刷・PDF にする | 納品書、請求書、注文書 | SAPscript、Smart Forms、SAP Forms by Adobe |

#### ALV

**ALV**（ABAP List Viewer）は、クラシック ABAP で一覧帳票を作るための標準の部品です。内部テーブルを渡すと、並べ替え・合計・表計算ソフトへの出力などの機能を持った一覧を表示します。
古いシステムには ALV の帳票がたくさんあり、運用保守では今もよく触れます。クラス `CL_SALV_TABLE` や、関数モジュール `REUSE_ALV_GRID_DISPLAY` を使ったコードを見かけたら、ALV の帳票です（いずれも SAP GUI の画面で動くクラシック ABAP の仕組みで、ABAP Cloud では使えません）。

S/4HANA の新しい一覧帳票は、**CDS ビュー ＋ Fiori Elements** で作るのが基本です。セクション2 の画面から作成・更新・削除をなくしたものが、そのまま一覧帳票になります。

#### フォーム

| 技術 | 説明 |
|---|---|
| SAPscript | 最も古い仕組み。古いシステムに残っている |
| Smart Forms | SAP GUI でレイアウトを作る仕組み。多くの既存の帳票で使われている |
| SAP Forms by Adobe | Adobe の技術でレイアウトを作り、PDF を出力する。S/4HANA で推奨される |

!!! paid "参考：フォームの出力サービス"
    SAP Forms by Adobe で PDF を作るには、レイアウトを PDF にするサービス（オンプレミスの Adobe Document Services、またはクラウドの SAP Forms Service by Adobe）が必要です。クラウドのサービスは有料の契約が必要なため、この研修では紹介のみとします。

> **フォームのアドオンは手間がかかります。** 1ミリ単位のレイアウト調整、改ページ、複数ページにまたがる明細、プリンタごとの違いなど、確認することが多いためです。#1 で学んだとおり、まず標準のフォームのレイアウト変更で済まないかを検討します。

### 3.2 アドオンの種類（13:20-13:40）

SAP のアドオンは、次の6種類に分けて管理するのが一般的です。頭文字をとって **WRICEF**（リセフ）と呼ばれます。

| 頭文字 | 種類 | 説明 | サンプル文具株式会社の例 |
|---|---|---|---|
| W | Workflow（ワークフロー） | 申請・承認の流れを自動で回す | 一定金額以上の発注に、部長の承認を必須にする |
| R | Report（帳票） | データを抽出して一覧にする | 得意先別の受注残一覧 |
| I | Interface（インターフェース） | ほかのシステムとデータをやりとりする | 物流倉庫のシステムに出荷指示を送る |
| C | Conversion（データ変換） | 古いシステムのデータを変換して取り込む（主に移行のとき） | 旧システムの得意先マスタを取り込む |
| E | Enhancement（拡張） | 標準の処理に独自の処理を追加する | 受注の保存時に、独自のチェックを追加する |
| F | Form（フォーム） | 印刷・送付する書類 | 独自レイアウトの納品書 |

この分類は、プロジェクトの**アドオン一覧**（開発対象の一覧表）でよく使われます。種類ごとに設計書のひな形や、開発の見積もりの目安が決まっていることが多いです。

```mermaid
flowchart LR
  G["Fit & Gap 一覧<br>（Gap と判定）"] --> P{"対応方針"}
  P -- "業務を変える・設定" --> N["アドオンにしない"]
  P -- "アドオン" --> L["アドオン一覧<br>ID・種類（WRICEF）・<br>優先度・規模"]
  L --> D["アドオン設計書<br>（1本ごと）"]
```

### 3.3 拡張の仕組みと BAdI（13:40-14:05）

「標準の処理に独自の処理を追加したい」（WRICEF の E）とき、標準のプログラムを書き換える（**モディフィケーション**）のではなく、**SAP があらかじめ用意した差し込み口**を使います。

```mermaid
flowchart LR
  S1["標準の処理<br>（受注を保存する）"] --> P1{"差し込み口<br>（BAdI）"}
  P1 --> S2["標準の処理の続き"]
  P1 -. "実装があれば呼ぶ" .-> Z["独自の処理<br>（Z のクラス）"]
```

**BAdI**（Business Add-In、バディ）は、SAP の標準のプログラムの中に用意された、独自の処理を差し込むための口です。

| 用語 | 意味 |
|---|---|
| BAdI 定義 | SAP が用意した差し込み口。「ここで、このパラメータを渡して、このメソッドを呼ぶ」という約束（インターフェース） |
| BAdI 実装 | 利用者が作る、差し込む処理。インターフェースを実装した Z のクラス |
| 拡張スポット | 関係する BAdI 定義をまとめた入れ物 |
| フィルタ | 「会社コードが 1000 のときだけ実装を呼ぶ」のように、実装を呼ぶ条件 |

BAdI 実装のクラスは、たとえば次のような形になります（インターフェース名とメソッドは、実際の BAdI ごとに違います。ここでは架空の BAdI の例です）。

```abap
CLASS zcl_sd_order_check_badi DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES zif_sample_order_check.   " 架空の BAdI のインターフェース
ENDCLASS.


CLASS zcl_sd_order_check_badi IMPLEMENTATION.

  METHOD zif_sample_order_check~check.
    " 標準の処理から呼ばれ、独自のチェックを行う
    IF is_order-net_amount > 1000000 AND is_order-customer_id IS INITIAL.
      ev_error_message = `100万円を超える受注は、得意先の指定が必須です`.
    ENDIF.
  ENDMETHOD.

ENDCLASS.
```

上の例の架空のインターフェースは、次のように定義されているものとします。BAdI のインターフェースは、必ず `if_badi_interface` を含みます。

```abap
INTERFACE zif_sample_order_check PUBLIC.
  INTERFACES if_badi_interface.

  TYPES: BEGIN OF ty_order,
           order_id    TYPE c LENGTH 10,
           customer_id TYPE c LENGTH 10,
           net_amount  TYPE p LENGTH 15 DECIMALS 2,
         END OF ty_order.

  METHODS check
    IMPORTING is_order         TYPE ty_order
    EXPORTING ev_error_message TYPE string.
ENDINTERFACE.
```

> BAdI を呼ぶ側（標準のプログラム）は、`GET BADI` と `CALL BADI` という文で実装を呼び出します。利用者が自分で書くのは実装の側だけです。

#### 拡張の方法の一覧

| 方法 | 説明 | 推奨度 |
|---|---|---|
| キーユーザー拡張 | Fiori の画面で、項目の追加や簡単なロジックの追加を行う（プログラミングの知識が少なくてよい） | 推奨 |
| 公開された BAdI（ABAP Cloud で使えるもの） | SAP が公開し、互換性を約束している差し込み口 | 推奨 |
| BTP 上の拡張（サイドバイサイド） | S/4HANA の外（SAP BTP）にアプリを作り、公開 API でつなぐ | 推奨 |
| クラシックな BAdI、ユーザーエグジット | 古くからある差し込み口。公開 API がない場合に使う | 条件付き |
| 暗黙の拡張（標準プログラムの任意の場所に差し込む） | どこにでも差し込めるが、標準の変更の影響を受けやすい | 避ける |
| モディフィケーション（標準の書き換え） | 標準のプログラムを直接変える | 原則行わない |

### 3.4 クリーンコア（14:05-14:20）

#1・#5 で学んだ **クリーンコア** は、拡張の方法を選ぶときの判断の軸です。

SAP は、拡張がどれくらいクリーンコアに沿っているかを、**A〜D のレベル**で示す考え方を公表しています（2025年に、以前の3段階の考え方から改められました）。

| レベル | おおまかな内容 | クリーンコアか |
|---|---|---|
| A | ABAP Cloud（公開された部品だけ）で作る拡張、BTP 上の拡張 | はい（新しい開発の基本） |
| B | 公開 API がない場合に、クラシックな API や BAdI など安定した仕組みを使う拡張 | はい |
| C | SAP の内部の部品（公開されていないテーブルなど）を使う拡張 | 条件付き（バージョンアップのたびに影響を確認する） |
| D | モディフィケーション、標準テーブルへの直接の書き込み、暗黙の拡張など | いいえ |

拡張は、**使っている技術のうち一番低いレベル**で評価されます。たとえば、ほとんどを ABAP Cloud で書いても、1か所で標準テーブルに直接書き込んでいれば D です。

> レベルの定義の詳細は、SAP の資料（[Clean core extensibility for SAP S/4HANA Cloud](https://www.sap.com/documents/2024/09/20aece06-d87e-0010-bca6-c68f7e60039b.html) など）で最新の内容を確認してください。

設計書では、**どの拡張の方法を使うか、そのレベルと理由**を書いておくと、レビューやバージョンアップのときに判断しやすくなります。

### 3.5 演習：要望を分類する（14:20-14:30）

次の要望を WRICEF のどれに当たるか分類し、拡張の場合は使う方法の候補を書いてください。

1. 毎朝、物流倉庫のシステムに、当日出荷分の受注データを送りたい
2. 得意先マスタに「主要取引品目」という項目を追加したい
3. 旧販売管理システムの未出荷の受注を、S/4HANA に取り込みたい
4. 請求書に、得意先ごとの振込先口座を印字したい（標準のレイアウトにはない）
5. 地域別・月別の売上を一覧で見たい
6. 値引き率が20%を超える受注は、営業部長の承認を必要にしたい

<details markdown>
<summary>解答例</summary>

| No | 分類 | 補足 |
|---|---|---|
| 1 | I（インターフェース） | 公開 API や標準の連携の仕組みで送れないかを先に確認する |
| 2 | E（拡張） | まずキーユーザー拡張（Fiori の画面での項目追加）でできるかを確認する |
| 3 | C（データ変換） | 標準の移行ツール（#7）で取り込めるかを先に確認する |
| 4 | F（フォーム） | 標準のフォームのレイアウト変更で済まないかを先に確認する |
| 5 | R（帳票） | 標準の分析アプリや CDS ビューで足りないかを確認する |
| 6 | W（ワークフロー） | 標準のワークフロー・承認の設定でできるかを確認する |

</details>

---

## 【14:30-16:00】 セクション4: アドオン設計書の書き方

### 4.1 アドオン設計書とは（14:30-14:40）

**アドオン設計書**（機能設計書）は、作るアドオン1本ごとに、「**何のために、何を入力して、何をして、何を出すか**」を決めて書く文書です。

| 読む人 | 設計書から知りたいこと |
|---|---|
| 業務の担当者 | 要望どおりのものができるか（目的、画面・帳票のイメージ） |
| 開発者 | 何を作ればよいか（入出力、処理、エラー時の動き） |
| テスト担当 | 何を確かめればよいか（条件、計算、エラー） |
| 運用保守の担当 | なぜこう作ったのか、どこを直せばよいか（数年後に読む） |

> **設計書は「プログラムを読まなくても動きがわかる」ように書きます。** 運用保守の担当が問い合わせを受けたとき、最初に読むのは設計書です。設計書とプログラムが食い違っていると、誰も正しい動きがわからなくなるため、改修のときは設計書も必ず直します。

プロジェクトによっては、業務の視点の **機能設計書**（Functional Specification、FS）と、プログラムの作りを書く **技術設計書**（Technical Specification、TS）に分けます。この回では機能設計書を扱います。

### 4.2 設計書の構成（14:40-15:00）

帳票（R）のアドオン設計書の、一般的な構成です。

| No | 章 | 書くこと |
|---|---|---|
| 1 | 基本情報 | アドオンID、名称、種類（WRICEF）、関連する Gap の番号、作成者、版、更新履歴 |
| 2 | 目的・背景 | 誰が、どんな業務で、何のために使うか。なぜ標準では足りないか |
| 3 | 前提・対象範囲 | 対象の会社・組織、対象のデータ、対象外のもの |
| 4 | 起動方法 | 誰がどこから実行するか（Fiori のタイル、定期実行 など）、実行の頻度 |
| 5 | 入力（選択条件） | 検索条件の項目、必須か、初期値、入力チェック |
| 6 | 出力（レイアウト） | 出力する項目の一覧（項目名、取得元、桁、並び順）、画面・帳票のイメージ |
| 7 | 処理概要 | 抽出の条件、計算式、並べ替え、集計。処理の流れの図 |
| 8 | エラー処理・メッセージ | どんなときに、どのメッセージを出し、処理をどうするか（止める／続ける） |
| 9 | 権限 | 誰が実行できるか、誰がどのデータを見られるか |
| 10 | 性能・件数 | データの件数の見込み、処理時間の目標 |
| 11 | 実装方式 | CDS ビュー・RAP・Fiori Elements など、使う技術と拡張のレベル |
| 12 | 未決事項 | まだ決まっていないこと、確認先、期限 |

種類によって、重点が変わります。

| 種類 | 特に詳しく書くこと |
|---|---|
| R 帳票 | 出力項目の取得元と計算式、抽出条件、並び順、合計・小計 |
| I インターフェース | 相手のシステム、ファイルの形式（項目・桁・文字コード）、送る頻度とタイミング、失敗したときの再送の方法 |
| C データ変換 | 旧システムの項目と新しい項目の対応表（マッピング）、値の変換ルール、エラーデータの扱い |
| E 拡張 | 差し込む場所（どの BAdI か）、どんな条件で動くか、標準の処理への影響 |
| F フォーム | レイアウト（位置・フォント・改ページ）、印字する項目の取得元、出力のタイミング |
| W ワークフロー | 承認の流れ（誰から誰へ）、承認・差し戻し・代理の扱い、通知 |

### 4.3 書き方の例：拡張の設計書（15:00-15:30）

セクション2 で読んだ「受注保存時の得意先チェック」を、設計書にした例です。帳票ではなく拡張（E）の例ですが、書き方の考え方は同じです。

---

**アドオン設計書（機能設計書）**

**1. 基本情報**

| 項目 | 内容 |
|---|---|
| アドオンID | ZSD_E001 |
| 名称 | 受注保存時の得意先チェック |
| 種類 | E（拡張） |
| 関連する Gap | GAP-SD-012（未登録の得意先で受注が登録されてしまう） |
| 作成者／版／日付 | 研修 太郎／1.0／2026-12-09 |

**2. 目的・背景**

営業事務が受注を登録するとき、得意先IDの入力誤りにより、得意先マスタにない得意先で受注が登録されることがある。この受注は出荷・請求ができず、後から経理が気づいて修正している（月に10件程度）。
受注の保存時に得意先マスタを確認し、未登録なら保存できないようにする。

**3. 前提・対象範囲**

- 対象：受注管理アプリ（ZC_SalesOrder）からの受注の新規作成と、得意先の変更
- 対象外：インターフェース（EDI）で取り込む受注（取り込み側で別にチェックする。ZSD_I003 を参照）

**4. 起動方法**

受注の保存時に自動で動く（利用者の操作は不要）。

**5. 入力**

| 項目 | 取得元 | 説明 |
|---|---|---|
| 得意先ID | 保存しようとしている受注の得意先ID | |

**6. 出力**

チェックに失敗した場合のエラーメッセージ（8. を参照）。チェックに成功した場合は何も出力しない。

**7. 処理概要**

```mermaid
flowchart TB
  A["受注の保存"] --> B["得意先IDを読む"]
  B --> C{"得意先マスタ<br>（ZCUSTOMER）に<br>あるか"}
  C -- ある --> D["保存する"]
  C -- ない --> E["保存を止めて<br>エラーメッセージを表示"]
```

1. 保存しようとしている受注（複数件の場合はすべて）の得意先IDを読む
2. 得意先マスタ（ZCUSTOMER）に、その得意先IDがあるかを調べる。複数件の場合は、まとめて1回で調べる
3. ない場合は、その受注の保存を止め、メッセージ E001 を表示する。得意先の入力欄にエラーの印を付ける

**8. エラー処理・メッセージ**

| No | 条件 | メッセージ | 種類 | 処理 |
|---|---|---|---|---|
| E001 | 得意先IDが得意先マスタにない | 得意先 &1 は登録されていません（&1 は得意先ID） | エラー | 保存しない |

**9. 権限**

チェック自体に権限は不要。受注の作成・更新の権限は、受注管理アプリの権限設計（ロール ZSD_ORDER_EDIT）に従う。

**10. 性能・件数**

1回の保存は1件。チェックによる保存時間の増加は、体感できない程度（0.5秒以内）とする。

**11. 実装方式**

RAP の振る舞い定義に validation（validateCustomer）を追加する。ABAP Cloud で実装する（クリーンコアのレベル A）。

**12. 未決事項**

| No | 内容 | 確認先 | 期限 |
|---|---|---|---|
| 1 | 取引停止の得意先（マスタにはあるが停止中）も止めるか | 営業部 | 2026-12-16 |

---

### 4.4 よくある書き漏れ（15:30-15:45）

レビューで指摘されることが多いのは、次のような点です。

| 書き漏れ | 何が困るか | 書き方の例 |
|---|---|---|
| 目的が「〇〇を出力する」だけ | なぜ必要かがわからず、Fit to Standard の検討ができない | 「誰が、どの業務で、何を判断するために使うか」まで書く |
| 項目の**取得元**がない | 開発者が、どのテーブル・ビューのどの項目かを推測で選ぶ | 「受注残数量＝受注明細の受注数量 − 出荷済数量」のように書く |
| 0件のときの動きがない | 画面が空のまま、利用者が「壊れた」と問い合わせる | 「該当するデータがありません」と表示する |
| 境界の値があいまい | 「1万円以上」が「以上」か「超」かで実装が分かれる | 「10,000円以上（10,000円を含む）」 |
| 取消・削除されたデータの扱いがない | 取消の受注が集計に入ってしまう | 「状態が取消（X）の受注は対象外」 |
| 権限がない | 全員が全データを見られる帳票ができてしまう | 「営業担当者は、自分の地域の得意先だけ」 |
| 日付の基準がない | 「今月」が受注日か納期かわからない | 「受注日が指定期間内」 |
| 件数の見込みがない | 本番の大量データで遅くて使えない | 「対象の明細は最大で約5万件」 |

### 4.5 設計書のレビューの観点（15:45-16:00）

書き終えたら、次の観点で読み直します。

- [ ] 業務の担当者が読んで、要望どおりかを判断できるか（専門用語ばかりになっていないか）
- [ ] 開発者が読んで、質問せずに作れるか（取得元、計算式、条件がすべて書かれているか）
- [ ] テスト担当が読んで、テストケースを作れるか（条件の境界、エラーの条件がはっきりしているか）
- [ ] 標準機能やほかのアドオンとの関係（対象外のもの、影響するもの）が書かれているか
- [ ] 決まっていないことが、未決事項として見える形で残っているか

---

## 【16:00-18:00】 課題

### 課題1: 「得意先別の受注残一覧」のアドオン設計書を書く（70分）

サンプル文具株式会社の営業部から、次の要望が来ています。セクション4.2 の構成で、アドオン設計書を書いてください。

**要望（ワークショップの議事録より）**

- 営業部長と営業担当者が、毎朝、**まだ出荷していない受注（受注残）**を得意先ごとに確認したい
- 特に、**納期を過ぎているのに出荷していないもの**を見つけて、物流倉庫に確認したい
- 今は、旧システムの受注一覧を表計算ソフトに出力し、手作業で得意先ごとに並べ替えている（毎朝30分かかる）
- 取消になった受注は見なくてよい
- 営業担当者は、自分の担当地域の得意先だけを見られればよい。営業部長はすべて見たい
- 受注明細は全体で約30万件、そのうち受注残は常時2,000件程度
- 標準の受注一覧のアプリも確認したが、「受注残の金額」と「納期遅れの日数」が表示できないため、Gap（GAP-SD-021）と判定した

使うテーブル・ビューは、この回の ZSALES_ORDER、ZSALES_ITEM、ZCUSTOMER（ZI_Customer）とします。得意先の地域は、ZCUSTOMER の region に入っています。

<details markdown>
<summary>解答例</summary>

**1. 基本情報**

| 項目 | 内容 |
|---|---|
| アドオンID | ZSD_R005 |
| 名称 | 得意先別の受注残一覧 |
| 種類 | R（帳票） |
| 関連する Gap | GAP-SD-021 |
| 作成者／版／日付 | （自分の名前）／1.0／2026-12-09 |

**2. 目的・背景**

営業部長・営業担当者が、毎朝、得意先ごとの受注残（未出荷の数量・金額）と納期遅れの明細を確認し、物流倉庫への確認や得意先への連絡を行うために使う。
現在は、旧システムの受注一覧を表計算ソフトに出力して手作業で並べ替えており、毎朝30分かかっている。
標準の受注一覧アプリでは、受注残の金額と納期遅れの日数が表示できないため、アドオンで作成する。

**3. 前提・対象範囲**

- 対象：受注残がある受注明細（受注数量が出荷済数量より多い明細）
- 対象外：状態が取消（X）の受注の明細、受注残が0の明細（すべて出荷済み）
- 受注残は、明細の受注数量と出荷済数量から計算する（出荷伝票は読まない）

**4. 起動方法**

- Fiori ランチャーのタイル「得意先別の受注残一覧」から、利用者が画面で実行する
- 想定する頻度：毎朝（営業部 約20名）

**5. 入力（選択条件）**

| 項目 | 必須 | 初期値 | 説明 |
|---|---|---|---|
| 得意先ID | 任意 | なし | 複数指定できる。入力ヘルプは得意先マスタ |
| 地域 | 任意 | なし | 得意先の地域 |
| 納期 | 任意 | なし | 範囲で指定する |
| 納期遅れのみ | 任意 | オフ | オンにすると、納期遅れの明細だけを表示する |

**6. 出力（レイアウト）**

1行＝受注明細1件。

| No | 項目名 | 取得元・計算式 | 備考 |
|---|---|---|---|
| 1 | 得意先ID | ZSALES_ORDER-customer_id | |
| 2 | 得意先名 | ZCUSTOMER-customer_name | 得意先が未登録の場合は空欄 |
| 3 | 地域 | ZCUSTOMER-region | |
| 4 | 受注番号 | ZSALES_ITEM-order_id | |
| 5 | 明細番号 | ZSALES_ITEM-item_no | |
| 6 | 受注日 | ZSALES_ORDER-order_date | |
| 7 | 品目 | ZSALES_ITEM-material_id | |
| 8 | 納期 | ZSALES_ITEM-requested_date | |
| 9 | 受注数量 | ZSALES_ITEM-order_quantity | |
| 10 | 出荷済数量 | ZSALES_ITEM-delivered_quantity | |
| 11 | 受注残数量 | 受注数量 − 出荷済数量 | |
| 12 | 単価 | ZSALES_ITEM-unit_price | |
| 13 | 受注残金額 | 受注残数量 × 単価 | 小数第2位まで |
| 14 | 通貨 | ZSALES_ITEM-currency | |
| 15 | 納期遅れ | 納期が実行日より前なら「遅れ」 | 実行日当日が納期のものは遅れにしない |
| 16 | 遅れ日数 | 実行日 − 納期（日数） | 納期遅れでない場合は空欄 |

- 並び順：得意先ID の昇順 → 納期の昇順 → 受注番号 → 明細番号
- 得意先ごとに、受注残金額の小計を表示する。最後に総合計を表示する（通貨ごと）
- 納期遅れの行は、利用者が一目でわかるように強調する（色または記号）
- 表計算ソフトへの出力ができること

**7. 処理概要**

```mermaid
flowchart TB
  A["選択条件を受け取る"] --> B["受注明細と受注ヘッダを結合して読む"]
  B --> C["対象外を除く<br>・取消の受注<br>・受注残が0の明細"]
  C --> D["得意先の名前・地域を付ける"]
  D --> E["受注残数量・受注残金額・<br>納期遅れ・遅れ日数を計算する"]
  E --> F["権限で絞る<br>（担当地域）"]
  F --> G["並べ替え・小計・合計"]
  G --> H{"1件以上あるか"}
  H -- ある --> I["一覧を表示する"]
  H -- ない --> J["メッセージ I001 を表示する"]
```

**8. エラー処理・メッセージ**

| No | 条件 | メッセージ | 種類 | 処理 |
|---|---|---|---|---|
| I001 | 該当するデータが0件 | 条件に該当する受注残はありません | 情報 | 空の一覧を表示する |
| E001 | 納期の範囲で、開始日が終了日より後 | 納期の範囲が正しくありません | エラー | 検索しない |

**9. 権限**

| 利用者 | 実行 | 見られるデータ |
|---|---|---|
| 営業部長 | できる | すべての得意先 |
| 営業担当者 | できる | 自分の担当地域の得意先だけ |
| それ以外 | できない | — |

担当地域による絞り込みは、CDS ビューのアクセス制御で行う。

**10. 性能・件数**

- 受注明細は全体で約30万件、受注残は常時約2,000件
- 抽出の条件（受注残あり・取消以外）はデータベース側で絞り込む。表示までの時間は3秒以内を目標とする

**11. 実装方式**

- CDS ビュー（ZI_OpenOrderItem：受注残の明細）を作り、投影ビュー（@UI）と Fiori Elements の一覧画面（照会のみ）で表示する
- ABAP Cloud で実装する（クリーンコアのレベル A）

**12. 未決事項**

| No | 内容 | 確認先 | 期限 |
|---|---|---|---|
| 1 | 得意先ごとの小計を、一覧の中に表示するか、別の集計画面にするか | 営業部長 | 2026-12-16 |
| 2 | 通貨が円以外の受注があるか（総合計を通貨ごとに分ける必要があるか） | 営業部 | 2026-12-16 |

**確認ポイント**

- [ ] 目的に「誰が・何のために」が書かれているか
- [ ] 受注残数量・受注残金額・納期遅れの**計算式**と、当日を含むかどうかの**境界**が書かれているか
- [ ] 取消の受注と、受注残0の明細を除くことが書かれているか
- [ ] 担当地域による権限の制御が書かれているか
- [ ] 0件のときの動きが書かれているか
- [ ] 決めきれないことを未決事項にしているか

</details>

### 課題2: その帳票で使う CDS ビューの定義を書く（30分）

課題1 の設計書の「6. 出力」の項目（No.1〜16 のうち、遅れ日数以外）を持つ CDS ビュー **ZI_OpenOrderItem** を、`define view entity` で書いてください。
取消の受注と、受注残が0の明細は含めないようにします。

**ヒント**

- 受注明細（zsales_item）と受注ヘッダ（zsales_order）は、受注番号で結合（`inner join`）する
- 得意先は、関連付け（association）でつなぎ、得意先名と地域はパス式で取る
- 今日の日付は `$session.system_date`
- 金額（CURR）と数量（整数）の掛け算は、金額を `cast( 項目 as abap.dec( 15, 2 ) )` で数の型に変えてから行う

<details markdown>
<summary>解答例</summary>

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: '受注残の明細（研修用）'
define view entity ZI_OpenOrderItem
  as select from zsales_item  as Item
    inner join   zsales_order as Header on Header.order_id = Item.order_id
  association [0..1] to ZI_Customer as _Customer on $projection.CustomerId = _Customer.CustomerId
{
  key Item.order_id                                          as OrderId,
  key Item.item_no                                           as ItemNo,
      Header.customer_id                                     as CustomerId,
      _Customer.CustomerName                                 as CustomerName,
      _Customer.Region                                       as Region,
      Header.order_date                                      as OrderDate,
      Item.material_id                                       as MaterialId,
      Item.requested_date                                    as RequestedDate,
      Item.order_quantity                                    as OrderQuantity,
      Item.delivered_quantity                                as DeliveredQuantity,
      Item.order_quantity - Item.delivered_quantity          as OpenQuantity,
      @Semantics.amount.currencyCode: 'Currency'
      Item.unit_price                                        as UnitPrice,
      cast( Item.unit_price as abap.dec( 15, 2 ) )
        * ( Item.order_quantity - Item.delivered_quantity )  as OpenAmount,
      Item.currency                                          as Currency,
      case
        when Item.requested_date < $session.system_date then 'X'
        else ' '
      end                                                    as IsOverdue,

      _Customer
}
where Header.status          <> 'X'
  and Item.order_quantity    >  Item.delivered_quantity
```

読み方のポイント：

| 部分 | 設計書との対応 |
|---|---|
| `inner join zsales_order` | 受注日・得意先・状態は受注ヘッダにあるため結合する |
| `_Customer.CustomerName`、`_Customer.Region` | 得意先名・地域（No.2、3）。関連付け `[0..1]` なので、得意先が未登録でも明細は残る |
| `OpenQuantity` | 受注残数量（No.11） |
| `OpenAmount` | 受注残金額（No.13） |
| `IsOverdue` | 納期遅れ（No.15）。`<` なので、納期が今日のものは遅れにならない |
| `where Header.status <> 'X'` | 取消の受注を除く |
| `where Item.order_quantity > Item.delivered_quantity` | 受注残が0の明細を除く |

- 遅れ日数（No.16）を加えるなら、`dats_days_between( Item.requested_date, $session.system_date )` を使う（1.5 の演習）。ただし納期遅れでない行にも値が入るので、表示側で空欄にするか、`case` で分ける
- 実務では、ここに `@AccessControl.authorizationCheck: #CHECK` を付け、担当地域で絞るアクセス制御を定義する
- 画面用には、このビューの上に投影ビュー（@UI.lineItem など）を作る

**確認ポイント**

- [ ] 取消と受注残0の除外が `where` に書かれているか
- [ ] 得意先を関連付けでつなぎ、未登録でも明細が消えない作りになっているか
- [ ] 金額の項目に通貨のアノテーションが付いているか
- [ ] 納期が今日のものを、遅れに含めていないか

</details>

### 課題3: 振り返り（20分）

次の3つを書いてください。

1. 今回の内容で、一番大事だと思ったことを3行でまとめる
2. RAP の部品（①〜⑥）のうち、役割がよくわからなかったものと、その理由
3. 課題1 の設計書で、自分では書けなかった（解答例を見て気づいた）項目と、なぜ書き漏れたか

---

## 実務でどう使われるか

| よくある作業 | この回の内容との関係 |
|---|---|
| アドオン開発 | 設計書を読み、CDS ビュー → 振る舞い定義 → 投影 → サービス定義・バインディングの順に作る。一覧帳票は CDS ＋ Fiori Elements で作る |
| 設計書の作成・レビュー | WRICEF の種類ごとの構成で設計書を書く。取得元・計算式・境界・0件・権限の書き漏れをレビューで指摘する |
| 改修 | 「一覧の列を増やしたい」「チェックを追加したい」という依頼を、どの部品（投影ビュー、振る舞い定義など）を変えればよいかに置き換える。設計書も合わせて直す |
| 標準の調査 | 公開された標準 CDS ビューや BAdI を探し、アドオンを作らずに済むか、どの差し込み口を使うかを調べる |
| 運用保守・バージョンアップ | 古い ALV や Smart Forms の帳票を読んで直す。クリーンコアのレベルの低い拡張（C・D）を、バージョンアップのときの確認対象として洗い出す |

## スキルシートに書ける表現の例

> 研修で学んだ内容と、実務で経験した内容は区別して書きます。研修で学んだものは「（研修）」と書き添えるなど、読み手が区別できるようにしてください。

- CDS ビュー（define view entity、関連付け、アノテーション）の定義の読解と作成（研修）
- RAP（managed）の構成と、CDS から OData サービス・Fiori Elements までのつながりを理解（研修）
- アドオンの分類（WRICEF）、BAdI による拡張、クリーンコアの考え方を理解（研修）
- 帳票アドオン（得意先別の受注残一覧）の機能設計書の作成（研修での演習）

---

## 今回のまとめ

### 学習した内容

#### CDS 編
- CDS ビューは、テーブルを業務の意味のある形に定義し直す部品。画面・帳票・API・ABAP から使い回す
- `define view entity` の書き方、計算項目、`case`
- 関連付け（association）と多重度、パス式
- アノテーション（@Semantics、@AccessControl、@UI など）

#### RAP 編
- OData：ブラウザの画面と SAP をつなぐ Web API の形式
- RAP の構成：ルートの CDS ビュー → 振る舞い定義と実装 → 投影ビュー → サービス定義 → サービスバインディング → OData → Fiori Elements
- validation・determination・action

#### 帳票・アドオン編
- 一覧帳票（ALV、CDS ＋ Fiori Elements）とフォーム（SAPscript、Smart Forms、SAP Forms by Adobe）
- WRICEF（ワークフロー・帳票・インターフェース・データ変換・拡張・フォーム）
- BAdI と拡張の方法、クリーンコアの A〜D のレベル

#### 設計書編
- アドオン設計書の構成（目的、入出力、処理概要、エラー処理、権限、性能、実装方式、未決事項）
- よくある書き漏れと、レビューの観点

### 重要なポイント

1. **CDS ビューが土台** — 画面も帳票も API も、CDS ビューの上に作る
2. **画面の見え方はアノテーションで書く** — Fiori Elements が @UI を読んで画面を作る
3. **層を分けると、変更の影響が小さくなる** — 画面ごとの違いは投影、業務のルールは振る舞い定義
4. **標準を書き換えず、差し込み口を使う** — BAdI などの決められた仕組みを使い、クリーンコアのレベルを意識する
5. **設計書は、数年後の保守担当が読んでもわかるように** — 目的、取得元、計算式、境界、0件、権限を書く

### 初心者がつまずきやすいポイント

| つまずきポイント | 結論 |
|---|---|
| 関連付けと JOIN の違いがわからない | 関連付けは「つながりの定義」。使う側がたどったときだけ結合される |
| RAP の部品が多くて覚えられない | 「データの形（CDS）→ ルール（振る舞い）→ 画面用の窓（投影）→ 公開（サービス定義・バインディング）」の4段階で覚える |
| `ZI_`・`ZR_`・`ZC_` の違い | 基本のビュー、ビジネスオブジェクトの土台、画面・用途ごとのビュー。プロジェクトの命名規約を確認する |
| 何でもアドオンで作ろうとしてしまう | 標準の CDS ビュー・アプリ・キーユーザー拡張で足りないかを先に確認する（#1 の Fit to Standard） |
| 設計書に何をどこまで書けばよいかわからない | 「開発者が質問せずに作れるか」「テスト担当がテストケースを作れるか」を基準にする |
| 「以上」と「超」、「当日を含むか」で迷う | 設計書に必ず明記する。迷ったら業務の担当者に確認し、未決事項に入れる |

### 次回の予告

次回（#7）は、SAP の章の最終回です。

- S/4HANA への移行の方式（新規構築・システム変換・選択的移行）
- データ移行の対象・順序・検証の方法
- テストの種類と、シナリオテスト仕様書の書き方
- Fiori の画面の考え方と、今回の RAP とのつながり

今回作った「受注保存時の得意先チェック」や「受注残一覧」が、テストではどのように確認されるのかも見ていきます。
