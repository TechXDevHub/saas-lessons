# 総合演習①：要件確認・設計と最初の連携

> **#21** ／ 講義6時間 + 課題2時間
> 前提知識: [kintone③：REST API 連携](../06_kintone/03_REST_API.md)（#20）

!!! env "使用する環境（確認日：2026-12-09）"
    総合演習では、これまでの章で用意した3つの環境をつなぎます。新しく申し込む環境はありません。

    | 環境 | 使う章 | 公式ページ | 注意 |
    |---|---|---|---|
    | Salesforce Developer Edition ＋ VS Code・Salesforce CLI | #8〜#11 | [Developer Edition の申し込み](https://developer.salesforce.com/signup) | しばらくログインしないと無効になることがある |
    | ServiceNow Personal Developer Instance（PDI） | #12〜#14 | [ServiceNow Developer Program](https://developer.servicenow.com/dev.do) | 使わない日が続くと休止し、さらに続くと回収される。総合演習の間はこまめにログインする |
    | kintone 開発者ライセンス | #18〜#20 | [kintone 開発者ライセンス](https://cybozu.dev/ja/kintone/developer-license/) | 無料。申し込み日から12か月で、更新の申請をしないと使えなくなる |

    - 3つとも無料の範囲で使えます。有料の機能はハンズオンに入れていません。
    - 条件は変わることがあります。受講前に各公式ページで最新の内容を確認してください。
    - #21 で使うのは Salesforce と kintone です。ServiceNow は #22 で使います（#21 の前に一度ログインして、休止していないかを確認しておきましょう）。

## 今回のスケジュール（8時間）

| 時間 | 内容 | 対応セクション |
|---|---|---|
| **9:00-10:30** | ✍ 要件の確認、Fit & Gap、システム構成図 | セクション1 |
| **10:30-12:00** | ✍ 連携インターフェース設計書、各システムで追加する項目の設計 | セクション2 |
| **12:00-13:00** | 昼休憩 | — |
| **13:00-14:30** | 🖐 Salesforce → kintone の連携①（項目の追加、API トークン、指定ログイン情報） | セクション3 |
| **14:30-16:00** | 🖐 Salesforce → kintone の連携②（Apex、テストクラス、動作確認） | セクション4 |
| **16:00-18:00** | 課題 | — |

## この回のゴール

- 要件を読み、各システムの標準機能で対応できる範囲を判断できる（Fit to Standard）
- システム構成図と、システム間の連携インターフェース設計書（項目の対応表、エラー時の動き、再実行）を書ける
- 連携のために各システムへ追加する項目を設計できる
- Salesforce の商談が「成立」になったら、Apex で kintone の受注アプリにレコードを作る連携を作れる
- 認証情報をコードに書かずに、指定ログイン情報（Named Credential）で外部の API を呼び出せる

---

## はじめに：総合演習で作るもの

総合演習（#21〜#23）では、これまでの章で別々に触ってきた Salesforce・kintone・ServiceNow を**1つの業務の流れとしてつなぎます**。
3回の流れは次のとおりです。

| 回 | やること | 主な成果物 |
|---|---|---|
| #21（今回） | 要件の確認、設計、1つ目の連携（Salesforce → kintone） | Fit & Gap 一覧、システム構成図、連携インターフェース設計書、Apex、単体テストの記録 |
| #22 | 残りの連携（kintone → ServiceNow、ServiceNow → kintone）、結合テスト | kintone の JavaScript、Business Rule、結合テスト仕様書・結果報告書、証跡 |
| #23 | 運用設計、発表、スキルシート | 運用手順書、発表資料、スキルシート |

#1 で学んだ導入プロジェクトの流れ（要件定義 → 設定・開発 → テスト → 運用保守）を、小さな規模で一通り体験するのがねらいです。
今回だけでも「設計と1つ目の連携」まで完成させられるように作っています。

> **この回の作業は、すべての成果物をテキストファイル（Markdown）で残します。** #22・#23 で何度も見直すので、`integration/` のようなフォルダを1つ作り、設計書・テストの記録・コードをまとめておきましょう。

---

## 【9:00-10:30】 セクション1: 要件の確認、Fit & Gap、システム構成図

### 1.1 題材：サンプル文具株式会社の「受注から作業・問い合わせ対応まで」（9:00-9:20）

#1 から使ってきた架空の会社、**サンプル文具株式会社**（文房具の卸売。本社 東京、物流倉庫 埼玉、約300名）が題材です。
この会社は最近、大口のお客様向けに「オフィスの文具の一括納品と、棚への設置作業」をセットで請け負うサービスを始めました。

今の業務は次のように行われています（As-Is）。

```mermaid
flowchart LR
  A["営業<br>Salesforce で商談を管理"] -- "成立したら<br>メールで連絡" --> B["業務担当<br>kintone に受注を手入力"]
  B --> C["作業担当<br>kintone で作業を管理"]
  C -- "不具合があったら<br>電話・メール" --> D["情報システム部<br>ServiceNow に手入力"]
  D -- "解決したら<br>電話・メール" --> C
```

困っていることは、次の3つです。

| No | 困っていること |
|---|---|
| P1 | 営業から業務担当への連絡が漏れ、受注の登録が遅れる。手入力で金額を間違えることもある |
| P2 | 作業中に見つかった不具合（届いた什器が組み立てられない、ラベルプリンターが動かない など）の連絡が電話中心で、記録が残らない |
| P3 | 不具合が解決したことが作業担当に伝わらず、作業の再開が遅れる |

これを、システム同士をつないで解決します（To-Be）。

```mermaid
flowchart LR
  A["営業<br>Salesforce で商談を成立にする"] -- "自動で連携" --> B["kintone<br>受注レコードができる"]
  B --> C["作業担当<br>kintone で作業を管理"]
  C -- "不具合ありで保存すると<br>自動で連携" --> D["ServiceNow<br>インシデントができる"]
  D -- "解決済みにすると<br>自動で連携" --> C
```

### 1.2 要件の確認（9:20-9:45）

業務の担当者へのヒアリングで、次の要件が挙がりました。これが総合演習の要件一覧です。

| No | 要件 | 出した人 |
|---|---|---|
| R1 | Salesforce の商談のフェーズが「成立」になったら、kintone の受注アプリに受注を自動で登録したい | 営業部 |
| R2 | 受注には、商談名・お客様の会社名・金額・受注日・営業担当を引き継ぎたい | 業務担当 |
| R3 | 同じ商談の受注が二重に登録されないようにしたい | 業務担当 |
| R4 | 連携に失敗したら、営業担当が Salesforce の画面で気づけるようにし、もう一度送れるようにしたい | 営業部 |
| R5 | kintone の作業で不具合を「あり」にして保存したら、ServiceNow にインシデントを自動で登録したい | 作業担当 |
| R6 | 登録されたインシデントの番号を、kintone の作業から見られるようにしたい | 作業担当 |
| R7 | ServiceNow でインシデントを「解決済み」にしたら、kintone の作業の状態を自動で更新したい | 作業担当 |
| R8 | 受注は「未確定」で登録し、業務担当が内容を確認してから「確定」にしたい | 業務担当 |
| R9 | 大きな値引きをする商談は、成立にする前に上長の承認を受けたい | 営業部長 |
| R10 | 作業が完了した受注の売上を、会計システム（SAP）に計上したい | 経理部 |
| R11 | 連携に使うパスワードや API トークンは、プログラムに書かないでほしい | 情報システム部 |
| R12 | 連携が止まったときに、どこを見ればよいかがわかるようにしたい | 情報システム部 |

要件を読むときは、次の3つを確認します。

| 確認すること | R1 の場合 |
|---|---|
| **きっかけ（いつ）** | 商談のフェーズが「成立」に**変わったとき**（もともと成立の商談を編集したときは対象外） |
| **何を（どのデータを）** | 商談の名前・金額・成立予定日（受注日として使う）・会社名・営業担当 |
| **どこへ（どうなる）** | kintone の受注アプリに、1件の受注レコードができる |

あいまいな所は、質問の形で書き出しておきます。実際のプロジェクトでは、この質問を業務の担当者に確認します。
総合演習では、次のように回答をもらったことにします。

| 質問 | 回答（決定事項） |
|---|---|
| 成立にした商談を、あとで「失注」に戻すことはあるか | 原則ない。戻した場合は、業務担当が kintone の受注を手で削除する |
| 受注金額は税込か税抜か | 税抜。Salesforce の金額をそのまま使う |
| 会社名は kintone の顧客アプリと一致しているか | 一致していないことがある（表記ゆれ）。受注には Salesforce の会社名をそのまま入れ、顧客アプリとのひも付けは業務担当が確定のときに行う |
| 受注番号はどう付けるか | kintone の受注番号は必須で重複禁止。連携で作る受注は `SF-`＋商談ID とする（人が付ける `SO-2026-001` の形と区別できる） |
| 不具合が解決したら、作業の状態は何にするか | 不具合は作業を始める前の準備で見つかることが多い。作業が「未着手」なら「作業中」に進める（アクション「作業を開始する」）。「作業中」「完了」ならそのままにする |
| インシデントの優先度は | 一律で「中」。情報システム部が受け付けてから見直す |

### 1.3 Fit & Gap（9:45-10:10）

#1 で学んだ Fit to Standard の考え方で、要件を1つずつ判定します。
連携は、どのシステムの標準機能にも「この3つをこの形でつなぐ」機能はないので、**連携そのものは Gap（アドオンで作る）**になります。
大事なのは、**連携の中で使う部品は、なるべく各システムの標準の仕組み（指定ログイン情報、REST API、プロセス管理など）を使う**ことです。

| No | 判定 | 対応する仕組み | 対応方針 |
|---|---|---|---|
| R1 | Gap | Salesforce の Apex（トリガー＋非同期処理）、kintone の REST API | アドオン（Apex）で作る |
| R2 | Fit（設計） | kintone のフィールド | 受注アプリに連携用の項目を追加する（設定） |
| R3 | Fit | kintone のフィールドの「値の重複を禁止する」 | 商談ID の項目を重複禁止にする（設定） |
| R4 | Gap | Salesforce のカスタム項目＋Apex | 商談に連携の状態の項目を追加し、Apex で結果を書く。再送は状態を「再送」にすると動く |
| R5 | Gap | kintone の JavaScript カスタマイズ（kintone.proxy）、ServiceNow の Table API | アドオン（JavaScript）で作る |
| R6 | Fit（設計） | kintone のフィールド | 作業アプリに「インシデント番号」を追加する |
| R7 | Gap | ServiceNow の Business Rule、REST メッセージ、kintone の REST API | アドオン（Business Rule）で作る |
| R8 | Fit | kintone のプロセス管理 | 受注のプロセス管理の最初のステータス「未確定」で登録される。設定のみ |
| R9 | Gap（ほかの仕組み） | intra-mart のワークフロー | 値引きの承認は intra-mart で行う。総合演習では**設計書の上だけ**で扱う |
| R10 | Gap（ほかの仕組み） | SAP（FI・SD） | kintone から SAP への売上データの連携。総合演習では**設計書の上だけ**で扱う |
| R11 | Fit | 指定ログイン情報（Salesforce）、REST メッセージのレコード（ServiceNow） | 標準の仕組みに認証情報を置く。kintone の JavaScript は注意点あり（#22 で説明） |
| R12 | Fit（運用） | 各システムのログ・履歴 | 運用手順書に確認箇所をまとめる（#23） |

> **「連携が Gap」でも、作り込みは最小にします。** たとえば R3（二重登録の防止）を Apex で「登録前に kintone を検索する」処理で作ることもできますが、kintone の「重複禁止」の設定を使えば、コードを書かずに確実に防げます。**標準の仕組みでできることを、コードで作り直さない**のが Fit to Standard の考え方です。

### 1.4 システム構成図（10:10-10:30）

要件と Fit & Gap をもとに、システム構成図を描きます。
システム構成図は「どのシステムが、どの方向に、何を使ってつながるか」を1枚で表す図です。設計書の最初のページに置きます。

```mermaid
flowchart LR
  subgraph SF["Salesforce（Developer Edition）"]
    SF1["商談<br>Opportunity"]
    SF2["Apex トリガー<br>＋Queueable"]
    SF3["指定ログイン情報<br>Kintone_Order_API"]
    SF1 --> SF2 --> SF3
  end
  subgraph KT["kintone（開発者ライセンス）"]
    KT1["受注アプリ"]
    KT2["作業アプリ"]
    KT3["JavaScript カスタマイズ<br>kintone.proxy"]
    KT2 --> KT3
  end
  subgraph SN["ServiceNow（PDI）"]
    SN1["インシデント<br>incident"]
    SN2["Business Rule<br>（async）"]
    SN3["REST メッセージ<br>kintone 作業更新"]
    SN1 --> SN2 --> SN3
  end
  subgraph DOC["設計書の上だけで扱う"]
    IM["intra-mart<br>値引き承認ワークフロー"]
    SAP["SAP<br>売上の計上（FI・SD）"]
  end
  SF3 -- "IF-01 受注登録<br>POST /k/v1/record.json" --> KT1
  KT3 -- "IF-02 インシデント登録<br>POST /api/now/table/incident" --> SN1
  SN3 -- "IF-03 作業状態更新<br>PUT /k/v1/record.json" --> KT2
  SF1 -. "IF-05 値引き承認<br>（設計のみ）" .-> IM
  KT1 -. "IF-04 売上データ<br>（設計のみ）" .-> SAP
```

構成図には、次の情報を必ず入れます。

| 入れる情報 | 理由 |
|---|---|
| システム名と、使う環境（本番・検証・研修用など） | どの環境の話かを取り違えないため |
| 連携の番号（IF-01 など） | 設計書・テスト仕様書・運用手順書で同じ番号を使い、話がずれないようにする |
| 矢印の向き（どちらが呼び出すか） | 障害のとき、どちらのログを見ればよいかが決まる |
| 使う仕組み（API、トリガー、Business Rule など） | 担当者や必要な知識がわかる |

> **矢印の向きは「データの流れ」ではなく「呼び出す側 → 呼び出される側」で描きます。** IF-03 は、データは ServiceNow から kintone に流れ、呼び出すのも ServiceNow なので向きが一致しています。もし kintone が定期的に ServiceNow を見に行く作りにすると、データの流れは同じでも呼び出す側が逆になり、ログを見る場所が変わります。

---

## 【10:30-12:00】 セクション2: 連携インターフェース設計書、各システムで追加する項目の設計

### 2.1 連携を設計するときの考え方（10:30-10:50）

システム同士の連携を設計するときは、次の5つを必ず決めます。

| 観点 | 決めること | 総合演習での決定 |
|---|---|---|
| **きっかけ** | 何が起きたら連携するか（イベント）／決まった時刻にまとめて送るか（バッチ） | すべてイベント（保存したとき） |
| **同期か非同期か** | 画面の保存と同時に送るか（同期）、保存のあとに裏で送るか（非同期） | IF-01・IF-03 は非同期、IF-02 は同期 |
| **キー** | 相手のどのレコードと対応させるか | 商談ID、kintone のレコードID |
| **エラー時の動き** | 失敗したら、どこに記録し、誰が気づくか | 送った側のレコードに結果を書く |
| **再実行** | もう一度送ったときに、二重に登録されないか（**冪等性（べきとうせい）**） | キーで重複を防ぐ |

#### 同期と非同期

```mermaid
sequenceDiagram
  participant U as 利用者
  participant A as 送る側のシステム
  participant B as 受け取る側のシステム
  Note over U,B: 同期（保存と同時に送る）
  U->>A: 保存
  A->>B: API 呼び出し
  B-->>A: 結果
  A-->>U: 保存完了（失敗なら保存しない）
  Note over U,B: 非同期（保存のあとに裏で送る）
  U->>A: 保存
  A-->>U: 保存完了
  A->>B: API 呼び出し（裏で）
  B-->>A: 結果を記録
```

| | 同期 | 非同期 |
|---|---|---|
| 利用者の待ち時間 | 相手の応答まで待つ | 待たない |
| 失敗したとき | その場でエラーを表示できる | 利用者は気づかない。結果を記録して知らせる仕組みが必要 |
| 向いている場面 | 利用者がその場で結果（インシデント番号など）を見たいとき | 利用者を待たせたくないとき、システムの決まりで同期にできないとき |

Salesforce では、**トリガー（保存の処理）の中から直接 外部の API を呼び出すことはできません**。保存の途中で外部の応答を待つと、データベースの処理が長く止まってしまうためです。そのため IF-01 は、トリガーから**非同期の処理（Queueable）**を予約し、その中で呼び出します。

#### 冪等性と再実行

連携は必ず失敗することがあります（相手のシステムのメンテナンス、ネットワークの不調、トークンの期限切れなど）。
失敗したら「もう一度送る」ことになりますが、**実は相手には届いていたのに、応答だけが返ってこなかった**ということも起きます。このとき、もう一度送ると二重に登録されてしまいます。

そこで、「**同じ内容を何回送っても、結果が1回送ったときと同じになる**」ように作ります。これを冪等性と言います。

| 連携 | 冪等にする方法 |
|---|---|
| IF-01 受注登録 | kintone の「商談ID」を重複禁止にする。2回目の登録は kintone がエラーで止め、Apex はそれを「登録済み」と判断する |
| IF-02 インシデント登録 | 登録の前に、同じ作業のインシデントが ServiceNow にあるかを検索する（#22） |
| IF-03 作業状態更新 | 「インシデント状態を解決済みにする」更新は何回行っても同じ。ステータスは「未着手」のときだけ「作業を開始する」を実行するので、2回目は何もしない |

#### 連携の実装が難しい場合の代わりの方法

連携は、相手のシステムの設定や環境の都合で、どうしても動かないことがあります。
その場合は、**各ツールの標準機能の CSV の出力・取り込み**で代わりにしてかまいません。実際のプロジェクトでも、「連携を作るまでのつなぎ」や「連携が止まったときの回避策」として使われる方法です。

| 連携 | CSV で代わりにする方法 |
|---|---|
| IF-01 | Salesforce で成立した商談のレポートを作って CSV で出力 → kintone の受注アプリで「ファイルから読み込む」 |
| IF-02 | kintone の作業アプリで「不具合あり」の一覧を CSV で出力 → ServiceNow のインシデントにインポート（Import Sets） |
| IF-03 | ServiceNow のインシデントの一覧を CSV で出力 → kintone の作業アプリで「ファイルから読み込む」（レコードIDをキーにして更新） |

CSV で代わりにした場合も、**設計書の項目の対応表はそのまま使えます**。対応表があれば、CSV の列をどの項目に取り込むかが決まるからです。

### 2.2 連携の一覧（10:50-11:05）

連携インターフェース設計書の最初には、**連携の一覧**を置きます。

| IF番号 | 名前 | 送る側 → 受け取る側 | きっかけ | 方式 | 作る仕組み | 扱う回 |
|---|---|---|---|---|---|---|
| IF-01 | 受注登録 | Salesforce → kintone 受注 | 商談のフェーズが「成立」に変わったとき | 非同期・1件ずつ | Apex トリガー＋Queueable、指定ログイン情報 | #21 |
| IF-02 | インシデント登録 | kintone 作業 → ServiceNow | 作業を「不具合あり」にして保存したとき | 同期・1件 | JavaScript カスタマイズ（kintone.proxy） | #22 |
| IF-03 | 作業状態更新 | ServiceNow → kintone 作業 | インシデントが「解決済み」に変わったとき | 非同期・1件 | Business Rule（async）、REST メッセージ | #22 |
| IF-04 | 売上データ | kintone 受注 → SAP | 毎日の夜（作業が完了した受注） | バッチ・CSV | 設計のみ | #21〜#22 の課題 |
| IF-05 | 値引き承認 | Salesforce → intra-mart | 値引き率が20%以上の商談を成立にする前 | 同期・承認後に戻す | 設計のみ | #21〜#22 の課題 |

#### IF-04・IF-05 の設計の要点（設計書の上だけで扱う）

IF-04 と IF-05 は実際には作りませんが、全体の業務を考えるうえで欠かせないため、設計の要点だけを決めておきます。

| 観点 | IF-04 売上データ（kintone → SAP） | IF-05 値引き承認（Salesforce → intra-mart） |
|---|---|---|
| 目的 | 作業が完了した受注の売上を、会計に計上する（#1 で学んだ「お金の動きは会計に集まる」） | 大きな値引きの商談を、成立前に上長が承認する |
| きっかけ | 毎日 21:00 に、前日までに作業が完了した受注をまとめる | 営業が「承認申請」ボタンを押したとき |
| 受け取る側の処理 | SAP で請求伝票と会計伝票（売掛金 / 売上）を作る（#3・#4） | intra-mart のワークフローで、営業課長 → 営業部長の順に承認する（#17） |
| 主な項目 | お客様のコード、受注番号、売上日、金額、税区分 | 商談ID、商談名、金額、値引き率、申請者 |
| 注意点 | kintone の顧客と SAP の得意先マスタのコードを合わせる必要がある（マスタの整備）。月末の締めに間に合わない場合の手順 | 承認の結果を Salesforce に戻す方法（承認済みでないと成立にできない入力規則） |

### 2.3 連携インターフェース設計書：IF-01 受注登録（11:05-11:30）

IF-01 の設計書を書きます。この形を、#22 の IF-02・IF-03 でも使います。

#### ① 概要

| 項目 | 内容 |
|---|---|
| IF番号・名前 | IF-01 受注登録 |
| 目的 | 成立した商談を、kintone の受注アプリに自動で登録し、手入力の漏れと誤りをなくす（P1） |
| 送る側 | Salesforce（商談 Opportunity） |
| 受け取る側 | kintone（受注アプリ） |
| きっかけ | 商談のフェーズが「成立（API 参照名：Closed Won）」に変わったとき。新規作成のときに最初から成立の場合も含む |
| 方式 | Apex トリガーから Queueable を予約し、その中で kintone の REST API を1件ずつ呼び出す |
| API | `POST /k/v1/record.json`（1件のレコードを登録する） |
| 認証 | kintone の API トークン（権限：レコード追加）。Salesforce の外部ログイン情報に保存し、カスタムヘッダー `X-Cybozu-API-Token` で送る |
| 件数の想定 | 1日に最大20件程度 |

#### ② 処理の流れ

```mermaid
sequenceDiagram
  participant U as 営業
  participant T as Apex トリガー
  participant Q as Queueable（非同期）
  participant K as kintone 受注アプリ
  U->>T: 商談のフェーズを「成立」にして保存
  T->>T: 成立に変わった商談だけを選ぶ
  T->>Q: 商談IDを渡して予約（enqueueJob）
  T-->>U: 保存完了
  Q->>Q: 商談の内容を取得（SOQL）
  Q->>K: POST /k/v1/record.json
  alt 成功（200）
    K-->>Q: レコードID
    Q->>Q: 連携状態＝連携済み、kintone レコードIDを保存
  else 商談IDが重複（400）
    K-->>Q: 重複のエラー
    Q->>Q: 連携状態＝連携済み（登録済みのため送らなかった）
  else その他のエラー
    K-->>Q: エラー
    Q->>Q: 連携状態＝エラー、メッセージを保存
  end
```

#### ③ 項目の対応表

| No | Salesforce（商談） | API 参照名 | kintone（受注） | フィールドコード | 変換 |
|---|---|---|---|---|---|
| 1 | 商談ID | `Id` | 商談ID | `sf_opportunity_id` | そのまま（18桁） |
| 2 | 商談ID | `Id` | 受注番号 | `order_no` | 先頭に `SF-` を付ける（例：`SF-006dM00000AbCdEQAZ`） |
| 3 | 商談名 | `Name` | 商談名 | `sf_opportunity_name` | そのまま |
| 4 | 会社名（Account の名前） | `Account.Name` | 顧客名（Salesforce） | `sf_customer_name` | そのまま。会社が空なら空文字 |
| 5 | 金額 | `Amount` | 受注金額 | `amount` | 小数点以下を四捨五入して整数にする。空なら空（kintone では必須なのでエラーになる：E3） |
| 6 | 完了予定日 | `CloseDate` | 受注日 | `order_date` | `YYYY-MM-DD` |
| 7 | 所有者（営業担当）の名前 | `Owner.Name` | 営業担当（Salesforce） | `sf_owner` | そのまま |
| — | （送らない） | — | 顧客コード・顧客名 | `customer_code`・`customer_name` | 業務担当が確定のときにルックアップで選ぶ |
| — | （送らない） | — | 状態（プロセス管理） | `ステータス` | kintone のプロセス管理で、最初のステータス「未確定」になる |

送る JSON の例（kintone のアプリIDが 5 の場合）：

```json
{
  "app": "5",
  "record": {
    "sf_opportunity_id": { "value": "006dM00000AbCdEQAZ" },
    "order_no": { "value": "SF-006dM00000AbCdEQAZ" },
    "sf_opportunity_name": { "value": "中央オフィス 文具一括納品" },
    "sf_customer_name": { "value": "株式会社中央オフィス（架空）" },
    "amount": { "value": "1250000" },
    "order_date": { "value": "2026-12-20" },
    "sf_owner": { "value": "山田 太郎" }
  }
}
```

kintone の REST API では、**フィールドコードごとに `{ "value": 値 }` の形で書く**のが決まりです。数値も文字列で送れます。

#### ④ エラー時の動き

| No | 起きること | kintone の応答 | Salesforce での記録 | 誰が・どう対応するか |
|---|---|---|---|---|
| E1 | 商談ID がすでに登録されている（二重送信） | 400（重複のエラー） | 連携状態＝連携済み、メッセージ「登録済み」 | 対応不要 |
| E2 | API トークンが間違っている・削除された | 401 または 403 など | 連携状態＝エラー、応答の本文を記録 | 情報システム部がトークンを確認し、外部ログイン情報を直してから再送 |
| E3 | フィールドコードが違う・必須の項目が空（金額が空の商談など） | 400 | 連携状態＝エラー、応答の本文を記録 | 開発者が設計と設定の違いを調べる |
| E4 | kintone がメンテナンス中・つながらない | 5xx、または例外 | 連携状態＝エラー、例外のメッセージを記録 | 時間をおいて再送 |
| E5 | 指定ログイン情報の権限がない（実行した人に権限セットがない） | （送信前に例外） | 連携状態＝エラー | 情報システム部が権限セットを割り当ててから再送 |

#### ⑤ 再実行の方法

| 項目 | 内容 |
|---|---|
| 再実行のしかた | 商談の「kintone 連携状態」を **「再送」** に変えて保存する |
| 再実行の対象 | フェーズが成立で、連携状態が「再送」に変わった商談 |
| 二重登録しない理由 | kintone レコードIDが入っている商談は送らない。送っても商談ID の重複禁止で止まる |
| まとめて再実行したいとき | 一覧ビューで「連携状態＝エラー」の商談を選び、連携状態を一括で「再送」に変える（#23 の運用手順書に書く） |

### 2.4 各システムで追加する項目の設計（11:30-11:50）

連携のために、各システムに項目を追加します。**kintone のフィールドコードは、この表で確定させます**。
#18〜#20 で作ったアプリのフィールドコードがこの表と違う場合は、**この表に合わせて変更してください**（フィールドコードは、フィールドの設定画面で変えられます）。総合演習の中では、すべてこの表のフィールドコードを使います。

#### kintone 受注アプリ

#18 で作ったフィールドはそのまま使い、連携用のフィールドを4つ追加します。追加するフィールドコードは、#18 のフィールドコードと重ならないように、すべて `sf_` で始めます。

| フィールド名 | フィールドコード | 種類 | 連携での使い方 | 追加／既存 |
|---|---|---|---|---|
| 受注番号 | `order_no` | 文字列（1行）、必須、重複禁止 | IF-01 で `SF-`＋商談ID を入れる | 既存（#18） |
| 顧客コード | `customer_code` | ルックアップ（顧客アプリ） | 連携では送らない。業務担当が確定のときに選ぶ | 既存（#18） |
| 顧客名 | `customer_name` | 文字列（1行）、ルックアップでコピー | 同上 | 既存（#18） |
| 受注日 | `order_date` | 日付、必須 | IF-01 で入れる | 既存（#18） |
| 受注金額 | `amount` | 数値、必須（計算フィールドではない） | IF-01 で入れる | 既存（#18） |
| 状態 | `ステータス` | プロセス管理 | 連携では送らない。最初のステータス「未確定」になる | 既存（#18） |
| 商談ID | `sf_opportunity_id` | 文字列（1行） | **値の重複を禁止する**にチェック。二重登録を防ぐキー | **追加** |
| 商談名 | `sf_opportunity_name` | 文字列（1行） | | **追加** |
| 顧客名（Salesforce） | `sf_customer_name` | 文字列（1行） | Salesforce の会社名をそのまま入れる | **追加** |
| 営業担当（Salesforce） | `sf_owner` | 文字列（1行） | 商談の所有者の名前を入れる（#18 の `sales_rep` はユーザー選択なので、Salesforce の名前は入れられない） | **追加** |

#### kintone 作業アプリ

| フィールド名 | フィールドコード | 種類 | 連携での使い方 | 追加／既存 |
|---|---|---|---|---|
| 作業名 | `task_name` | 文字列（1行）、必須 | IF-02 でインシデントの件名に使う | 既存（#18） |
| 受注番号 | `order_no` | ルックアップ（受注アプリ） | IF-02 でインシデントの説明に使う | 既存（#18） |
| 顧客名 | `customer_name` | 文字列（1行） | 同上 | 既存（#18） |
| 担当者 | `assignee` | ユーザー選択 | 同上 | 既存（#18） |
| 不具合 | `has_defect` | チェックボックス（選択肢は「あり」） | IF-02 のきっかけ | 既存（#18） |
| 不具合の内容 | `defect_detail` | 文字列（複数行） | IF-02 でインシデントの説明に使う | 既存（#18） |
| 状態 | `ステータス` | プロセス管理（未着手→作業中→完了） | IF-03 でアクション「作業を開始する」を実行する | 既存（#18） |
| インシデント番号 | `incident_number` | 文字列（1行） | IF-02 で ServiceNow の番号を入れる | **追加** |
| インシデント状態 | `incident_state` | 文字列（1行） | IF-02 で `未解決`、IF-03 で `解決済み` を入れる | **追加** |
| 解決日時 | `incident_resolved_at` | 日時 | IF-03 で入れる | **追加** |

> **プロセス管理のステータスは、ふつうのレコードの更新では変えられません**（#19・#20 で学んだとおり）。`event.record` を書き換えても、`PUT /k/v1/record.json` で値を送っても変わらず、**アクションを実行する API（`PUT /k/v1/record/status.json`）**を使います。そのため IF-02（JavaScript）では作業のステータスを変えず、インシデント状態のフィールドに「未解決」と書くだけにします。IF-03（ServiceNow）では、フィールドの更新とアクションの実行を、2回に分けて呼び出します（#22）。

#### Salesforce 商談（Opportunity）

| 項目の表示ラベル | API 参照名 | データ型 | 設定 |
|---|---|---|---|
| kintone 連携状態 | `Kintone_Sync_Status__c` | 選択リスト | 値（API 参照名／表示ラベル）：`Synced`／連携済み、`Error`／エラー、`Retry`／再送 |
| kintone 連携メッセージ | `Kintone_Sync_Message__c` | テキスト（255） | |
| kintone レコードID | `Kintone_Record_Id__c` | テキスト（20） | |

> **選択リストの値の API 参照名は英数字にします。** Apex のコードは API 参照名で値を比べるため、表示ラベルを日本語にしても、API 参照名を英数字にしておけば、表示ラベルを変えてもコードに影響しません。

#### ServiceNow インシデント（incident）

ServiceNow 側では**項目を追加しません**。インシデントの標準の項目のうち、次の2つを連携に使います。

| 項目 | 名前（列名） | 使い方 |
|---|---|---|
| Correlation ID | `correlation_id` | kintone の作業のレコードID を入れる（IF-03 で更新する相手を決めるキー） |
| Correlation display | `correlation_display` | `kintone作業` と入れる（どのシステムから来たかの目印） |

`correlation_id` は、もともと「外部のシステムのどのデータと対応しているか」を入れるために用意された項目です。**標準に用意された項目を使えば、項目を増やさずに済みます**（Fit to Standard）。

### 2.5 設計のふりかえり（11:50-12:00）

午前の成果物を確認します。次の4つがそろっていれば、午後の実装に進めます。

- [ ] 要件一覧と、あいまいな所への回答（1.2）
- [ ] Fit & Gap 一覧（1.3）
- [ ] システム構成図（1.4）
- [ ] 連携の一覧と、IF-01 の設計書（概要・処理の流れ・項目の対応表・エラー時の動き・再実行）（2.2〜2.3）
- [ ] 追加する項目の表（2.4）

> **設計書は、作りながら直してかまいません。** 実装してみて「この項目が足りない」「このエラーは別の扱いが必要」とわかったら、コードだけでなく**設計書も同時に直します**。設計書とコードが食い違ったまま残ると、運用保守の担当者が困ります（#1 の「設定書は、なぜその値にしたかまで書く」と同じ考え方です）。

---

## 【13:00-14:30】 セクション3: Salesforce → kintone の連携①（受け入れ準備と認証）

### 3.1 kintone の受注アプリに項目を追加する（13:00-13:20）

!!! handson "ハンズオン：受注アプリに連携用のフィールドを追加する"
    1. kintone にログインし、**受注**アプリを開く
    2. 画面右上の歯車のアイコン（**アプリを設定する**）をクリックする
    3. **フォーム** タブで、次のフィールドを追加する。追加したら、フィールドの右上の歯車から **設定** を開き、**フィールドコード** を表のとおりに入力する
        - 文字列（1行）「商談ID」：フィールドコード `sf_opportunity_id`、**値の重複を禁止する** にチェック
        - 文字列（1行）「商談名」：`sf_opportunity_name`
        - 文字列（1行）「顧客名（Salesforce）」：`sf_customer_name`
        - 文字列（1行）「営業担当（Salesforce）」：`sf_owner`
    4. 既存のフィールドのフィールドコードが #18 のとおり（`order_no`、`order_date`、`amount`）になっていることを確認する
    5. 「受注金額」が **数値** フィールドであることを確認する（計算フィールドには API から値を書き込めない）
    6. 画面右上の **フォームを保存** をクリックする
    7. **アプリを更新** をクリックし、確認のダイアログで **アプリを更新** をクリックする

!!! warning "「アプリを更新」を忘れない"
    kintone のアプリの設定は、**アプリを更新**するまで本番の画面にも API にも反映されません。フィールドを追加したのに API から「フィールドが見つからない」というエラーになるときは、まずこれを確認します。

アプリIDも確認しておきます。受注アプリを開いたときのブラウザのアドレスが `https://（サブドメイン）.cybozu.com/k/5/` なら、アプリIDは **5** です。

### 3.2 kintone の API トークンを発行する（13:20-13:35）

#20 で学んだとおり、API トークンはアプリごとに発行し、できることを権限で絞ります。IF-01 では**レコードの追加だけ**ができればよいので、それ以外の権限は付けません。

!!! handson "ハンズオン：受注アプリの API トークンを発行する"
    1. 受注アプリの設定画面で、**設定** タブを開く
    2. **カスタマイズ/サービス連携** の **API トークン** をクリックする
    3. **生成する** をクリックする
    4. 生成されたトークンの行で、アクセス権の **レコード追加** だけにチェックを入れる（**レコード閲覧** などはチェックを外す）
    5. **保存** をクリックする
    6. **アプリを更新** をクリックする
    7. 表示されたトークンを、パスワードの管理と同じように扱う（チャットやメール、設計書に貼らない）。この後の手順で Salesforce に登録するまで、手元に控えておく

手順の名前が変わっている場合は、[kintone の認証の説明](https://cybozu.dev/ja/kintone/docs/rest-api/overview/authentication/) で最新の内容を確認してください。

> **トークンの権限は最小にします（最小権限の原則）。** 万が一トークンが漏れても、「受注を追加する」以外のことはできないので、被害を小さくできます。

### 3.3 Salesforce の商談に項目を追加する（13:35-13:50）

!!! handson "ハンズオン：商談に連携用の項目を追加する"
    1. Salesforce の Developer Edition にログインし、右上の歯車から **設定** を開く
    2. **オブジェクトマネージャー** → **商談** → **項目とリレーション** を開く
    3. **新規** をクリックし、**選択リスト** を選んで **次へ**
        - 項目の表示ラベル：`kintone 連携状態`、項目名：`Kintone_Sync_Status`
        - 値は **「値を改行で区切って入力」** を選び、`Synced`、`Error`、`Retry` を1行ずつ入力する
        - **次へ** を2回押し、ページレイアウトに追加して **保存**
    4. 作った選択リストの項目を開き、値の一覧で各値の **編集** から、表示ラベルを `連携済み`、`エラー`、`再送` に変える（API 参照名は英数字のまま）
    5. 同じ手順で、次の2つを追加する
        - **テキスト**、表示ラベル `kintone 連携メッセージ`、項目名 `Kintone_Sync_Message`、文字数 255
        - **テキスト**、表示ラベル `kintone レコードID`、項目名 `Kintone_Record_Id`、文字数 20
    6. **オブジェクトマネージャー** → **商談** → **項目とリレーション** で **フェーズ** を開き、「成立」の値の **API 参照名** が `Closed Won` であることを確認する

### 3.4 指定ログイン情報と外部ログイン情報を設定する（13:50-14:30）

#11 で学んだ**指定ログイン情報（Named Credential）**の形を、kintone 用にもう1組作ります。
#11 では外部ログイン情報 `Training_Notice_EC`・指定ログイン情報 `Training_Notice_API`・権限セット `Training_Notice_API_User` を作りました。今回は同じ形で、名前と接続先だけを kintone 用にします。#11 の 3.5 で考え方を説明した「API トークンをカスタムヘッダーで送る」設定を、ここで実際に行います。

```mermaid
flowchart LR
  A["Apex<br>callout:Kintone_Order_API/k/v1/record.json"] --> B["指定ログイン情報<br>Kintone_Order_API<br>（接続先のURL）"]
  B --> C["外部ログイン情報<br>Kintone_Order_EC<br>（認証の方法・カスタムヘッダー）"]
  C --> D["プリンシパル<br>KintonePrincipal<br>（API トークンの値）"]
  E["権限セット<br>Kintone_Order_API_User"] -- "使ってよい人を決める" --> D
```

| 設定 | #11 で作ったもの | 今回作るもの | 今回の値 |
|---|---|---|---|
| 外部ログイン情報（External Credential） | `Training_Notice_EC` | `Kintone_Order_EC` | 認証プロトコル：カスタム。カスタムヘッダー `X-Cybozu-API-Token` |
| プリンシパル | `NoticePrincipal` | `KintonePrincipal` | 指定ユーザー。認証パラメーター `ApiToken` ＝ kintone の API トークン |
| 指定ログイン情報（Named Credential） | `Training_Notice_API` | `Kintone_Order_API` | URL：`https://（サブドメイン）.cybozu.com` |
| 権限セット | `Training_Notice_API_User` | `Kintone_Order_API_User` | 連携を動かすユーザー（商談を保存する人）全員に割り当てる |

!!! handson "ハンズオン：外部ログイン情報を作る"
    1. 設定 → クイック検索に「指定ログイン情報」と入力 → **指定ログイン情報** を開く
    2. **外部ログイン情報** のタブを開き、**新規** をクリックする
    3. 次の値を入力して **保存** する
        - 表示ラベル：`kintone 受注 API 外部ログイン情報`
        - 名前：`Kintone_Order_EC`
        - 認証プロトコル：**カスタム**（Custom）
    4. 保存後の画面の **プリンシパル** の欄で **新規** をクリックする
        - パラメーター名：`KintonePrincipal`
        - 種別：**指定ユーザー**（Named Principal）
        - **認証パラメーター** の **追加** をクリックし、名前に `ApiToken`、値に 3.2 で発行した API トークンを入力する
        - **保存** する
    5. 同じ画面の **カスタムヘッダー**（Custom Headers）の欄で **新規** をクリックする
        - 名前：`X-Cybozu-API-Token`
        - 値：`{!$Credential.Kintone_Order_EC.ApiToken}`
        - **保存** する

値の `{!$Credential.Kintone_Order_EC.ApiToken}` は、「外部ログイン情報 `Kintone_Order_EC` の認証パラメーター `ApiToken` の値」を意味する数式です（#11 の 3.5 で説明した形）。コールアウトのときに Salesforce が本物のトークンに置き換えて送るので、**Apex のコードにはトークンが一切出てきません**。

!!! handson "ハンズオン：指定ログイン情報を作る"
    1. **指定ログイン情報** のタブに戻り、**新規** をクリックする
    2. 次の値を入力する
        - 表示ラベル：`kintone 受注 API`
        - 名前：`Kintone_Order_API`
        - URL：`https://（自分のサブドメイン）.cybozu.com`（末尾に `/` を付けない）
        - 外部ログイン情報：`kintone 受注 API 外部ログイン情報`
        - **認証ヘッダーを生成**（Generate Authorization Header）：**チェックを外す**（kintone は `Authorization` ヘッダーではなく独自のヘッダーで認証するため）
        - **HTTP ヘッダーの数式を許可**（Allow Formulas in HTTP Header）：**チェックを入れる**（`{!$Credential...}` の数式を使うため）
    3. 「コールアウトに有効」（Enabled for Callouts）のような項目があれば、オンになっていることを確認する
    4. **保存** する

!!! handson "ハンズオン：権限セットで使えるようにする"
    1. 設定 → クイック検索「権限セット」→ **新規** をクリックする
    2. 表示ラベルに `kintone 受注 API 利用`、API 参照名に `Kintone_Order_API_User` と入力して **保存** する
    3. 権限セットの画面の **外部ログイン情報プリンシパルアクセス** を開き、**編集** をクリックする
    4. `Kintone_Order_EC - KintonePrincipal` を「有効化された外部ログイン情報プリンシパル」に移して **保存** する
    5. **割り当ての管理** → **割り当てを追加** で、自分のユーザーに割り当てる

画面の名前は、Salesforce のバージョンアップで変わることがあります。見つからないときは、Salesforce ヘルプの [Use API Keys in Custom Headers with Named Credentials](https://help.salesforce.com/s/articleView?id=sf.nc_custom_headers_and_api_keys.htm&type=5) で最新の手順を確認してください。

> **権限セットは「商談を保存する人」全員に必要です。** #11 と同じく、Queueable はトリガーを動かしたユーザー（商談を保存したユーザー）の権限で動きます。営業担当者に `Kintone_Order_API_User` が割り当てられていないと、その人が商談を成立にしたときだけ連携が失敗します（設計書の E5）。システム管理者だけでテストしていると見落としやすい点です。「ユーザー外部ログイン情報」の参照権限がないというエラーが出るときは、#11 と同じく、権限セットの **オブジェクト設定** で **ユーザー外部ログイン情報**（User External Credentials）に参照の権限を付けてください。

最後に、Apex から参照する **kintone の受注アプリのアプリID** を、コードに書かずに設定として持たせます。ここでは**カスタム表示ラベル**を使います。

!!! handson "ハンズオン：アプリIDをカスタム表示ラベルに登録する"
    1. **設定** のクイック検索で「カスタム表示ラベル」を開き、**新規カスタム表示ラベル** をクリックする
    2. 次の値を入力して **保存** する
        - 簡単な説明：`kintone 受注アプリのアプリID`
        - 名前：`Kintone_Order_App_Id`
        - 値：3.1 で確認した受注アプリのアプリID（例：`5`）

> 接続先の URL（指定ログイン情報）、トークン（外部ログイン情報）、アプリID（カスタム表示ラベル）をコードの外に出しておくと、**検証環境と本番環境でコードを変えずに、設定だけを変えれば済みます**。

---

## 【14:30-16:00】 セクション4: Salesforce → kintone の連携②（Apex、テスト、動作確認）

### 4.1 Apex の全体の作り（14:30-14:40）

作るファイルは3つです。#10〜#11 と同じく、VS Code と Salesforce CLI のプロジェクトで作ります。

| ファイル | 種類 | 役割 |
|---|---|---|
| `OpportunityKintoneTrigger.trigger` | Apex トリガー | 商談の保存のたびに動き、連携の対象を選んで Queueable を予約する |
| `KintoneOrderSync.cls` | Apex クラス（Queueable） | 商談の内容を取得し、kintone の API を呼び出し、結果を商談に書く |
| `KintoneOrderSyncTest.cls` | テストクラス | HttpCalloutMock を使い、kintone を呼ばずに動きを確認する |

!!! handson "ハンズオン：ファイルを作る"
    1. VS Code で、#10〜#11 で使った Salesforce の プロジェクトを開く（Developer Edition の組織に接続済みであること）
    2. コマンドパレット（Windows は `Ctrl`+`Shift`+`P`、Mac は `Cmd`+`Shift`+`P`）で **SFDX: Create Apex Class** を実行し、名前に `KintoneOrderSync` を入力する（保存先は `force-app/main/default/classes`）
    3. 同じく **SFDX: Create Apex Class** で `KintoneOrderSyncTest` を作る
    4. **SFDX: Create Apex Trigger** を実行し、名前に `OpportunityKintoneTrigger` を入力する（保存先は `force-app/main/default/triggers`）
    5. 作られた3つのファイルの中身を、この後のコードで置き換える（`-meta.xml` のファイルはそのまま使う）

> カスタム表示ラベル `Kintone_Order_App_Id` と商談の3つの項目を**先に組織に作っておかないと、デプロイのときにエラーになります**（コードが存在しない項目を参照しているため）。セクション3を終えてから進めてください。

### 4.2 トリガー（14:40-14:50）

```apex
trigger OpportunityKintoneTrigger on Opportunity (after insert, after update) {
    // 連携の対象になった商談のIDを集める
    List<Id> targetIds = new List<Id>();

    for (Opportunity opp : Trigger.new) {
        // 新規作成のときは変更前の値がないので null を渡す
        Opportunity oldOpp = Trigger.isUpdate ? Trigger.oldMap.get(opp.Id) : null;
        if (KintoneOrderSync.isTarget(opp, oldOpp)) {
            targetIds.add(opp.Id);
        }
    }

    // 対象があるときだけ、非同期の処理を予約する
    if (!targetIds.isEmpty()) {
        KintoneOrderSync.enqueue(targetIds);
    }
}
```

| ポイント | 説明 |
|---|---|
| `after insert, after update` | 保存が終わった後に動く。商談のIDが決まっているので、そのまま非同期の処理に渡せる |
| 判定はクラスに任せる | 「対象かどうか」の判定を `isTarget` にまとめると、テストクラスから直接確かめられる |
| まとめて保存されても動く | データローダーなどで200件まとめて成立にしても、ループで全件を判定する（#9 のバルク処理） |

### 4.3 Queueable のクラス（14:50-15:15）

```apex
public with sharing class KintoneOrderSync implements Queueable, Database.AllowsCallouts {

    // 「成立」の API 参照名
    public static final String WON_STAGE = 'Closed Won';
    // 連携状態の選択リストの値（API 参照名）
    public static final String STATUS_SYNCED = 'Synced';
    public static final String STATUS_ERROR = 'Error';
    public static final String STATUS_RETRY = 'Retry';
    // 1つの Queueable で扱う件数（1回の処理で呼び出せる外部 API は100回まで）
    public static final Integer CHUNK_SIZE = 50;
    // kintone の受注番号の先頭に付ける文字（人が付ける SO-... と区別する）
    public static final String ORDER_NO_PREFIX = 'SF-';
    // 指定ログイン情報を使った kintone の API の URL
    public static final String ENDPOINT = 'callout:Kintone_Order_API/k/v1/record.json';

    private List<Id> opportunityIds;

    public KintoneOrderSync(List<Id> opportunityIds) {
        this.opportunityIds = opportunityIds;
    }

    // 連携の対象かどうかを判定する
    public static Boolean isTarget(Opportunity opp, Opportunity oldOpp) {
        // 成立でない商談は対象外
        if (opp.StageName != WON_STAGE) {
            return false;
        }
        // 新規作成で最初から成立の場合は対象
        if (oldOpp == null) {
            return true;
        }
        // 成立に変わった場合は対象
        if (oldOpp.StageName != WON_STAGE) {
            return true;
        }
        // すでに成立の商談で、連携状態が「再送」に変わった場合は対象
        return opp.Kintone_Sync_Status__c == STATUS_RETRY
            && oldOpp.Kintone_Sync_Status__c != STATUS_RETRY;
    }

    // 商談IDを CHUNK_SIZE 件ずつに分けて、Queueable を予約する
    public static void enqueue(List<Id> ids) {
        List<Id> chunk = new List<Id>();
        for (Id oppId : ids) {
            chunk.add(oppId);
            if (chunk.size() == CHUNK_SIZE) {
                System.enqueueJob(new KintoneOrderSync(chunk));
                chunk = new List<Id>();
            }
        }
        if (!chunk.isEmpty()) {
            System.enqueueJob(new KintoneOrderSync(chunk));
        }
    }

    // 非同期で実行される本体
    public void execute(QueueableContext context) {
        List<Opportunity> opps = [
            SELECT Id, Name, Amount, CloseDate, Account.Name, Owner.Name, Kintone_Record_Id__c
            FROM Opportunity
            WHERE Id IN :opportunityIds
        ];

        // 先に外部 API をすべて呼び出し、結果を集めてから最後にまとめて更新する
        // （データを更新した後に外部 API を呼び出すとエラーになるため）
        List<Opportunity> results = new List<Opportunity>();

        for (Opportunity opp : opps) {
            Opportunity result = new Opportunity(Id = opp.Id);

            if (String.isNotBlank(opp.Kintone_Record_Id__c)) {
                // すでに kintone のレコードIDがある＝登録済みなので送らない
                result.Kintone_Sync_Status__c = STATUS_SYNCED;
                result.Kintone_Sync_Message__c = '登録済みのため送信しませんでした（kintone レコードID: '
                    + opp.Kintone_Record_Id__c + '）';
                results.add(result);
                continue;
            }

            try {
                HttpResponse res = new Http().send(buildRequest(opp));
                applyResponse(result, res);
            } catch (Exception e) {
                result.Kintone_Sync_Status__c = STATUS_ERROR;
                result.Kintone_Sync_Message__c = truncate('送信できませんでした: ' + e.getMessage());
            }
            results.add(result);
        }

        update results;
    }

    // kintone に送るリクエストを作る
    @TestVisible
    private static HttpRequest buildRequest(Opportunity opp) {
        Map<String, Object> record = new Map<String, Object>{
            'sf_opportunity_id'   => fieldValue(String.valueOf(opp.Id)),
            'order_no'            => fieldValue(ORDER_NO_PREFIX + String.valueOf(opp.Id)),
            'sf_opportunity_name' => fieldValue(opp.Name),
            'sf_customer_name'    => fieldValue(opp.Account == null ? '' : opp.Account.Name),
            'amount'              => fieldValue(opp.Amount == null
                                        ? '' : opp.Amount.setScale(0, System.RoundingMode.HALF_UP).toPlainString()),
            'order_date'          => fieldValue(opp.CloseDate == null ? '' : String.valueOf(opp.CloseDate)),
            'sf_owner'            => fieldValue(opp.Owner == null ? '' : opp.Owner.Name)
        };

        Map<String, Object> body = new Map<String, Object>{
            'app'    => System.Label.Kintone_Order_App_Id,
            'record' => record
        };

        HttpRequest req = new HttpRequest();
        req.setEndpoint(ENDPOINT);
        req.setMethod('POST');
        req.setHeader('Content-Type', 'application/json');
        req.setTimeout(20000); // 20秒
        req.setBody(JSON.serialize(body));
        return req;
    }

    // kintone の応答を見て、商談に書く結果を決める
    @TestVisible
    private static void applyResponse(Opportunity result, HttpResponse res) {
        Integer statusCode = res.getStatusCode();
        String body = res.getBody();

        if (statusCode == 200) {
            Map<String, Object> json = (Map<String, Object>) JSON.deserializeUntyped(body);
            String recordId = String.valueOf(json.get('id'));
            result.Kintone_Record_Id__c = recordId;
            result.Kintone_Sync_Status__c = STATUS_SYNCED;
            result.Kintone_Sync_Message__c = 'kintone に登録しました（kintone レコードID: ' + recordId + '）';
        } else if (statusCode == 400 && isDuplicateError(body)) {
            result.Kintone_Sync_Status__c = STATUS_SYNCED;
            result.Kintone_Sync_Message__c = '商談IDが kintone に登録済みのため、登録しませんでした';
        } else {
            result.Kintone_Sync_Status__c = STATUS_ERROR;
            result.Kintone_Sync_Message__c = truncate('kintone がエラーを返しました（HTTP ' + statusCode + '）: ' + body);
        }
    }

    // 400 の応答が「商談IDの重複」によるものかを判定する
    @TestVisible
    private static Boolean isDuplicateError(String body) {
        if (String.isBlank(body)) {
            return false;
        }
        try {
            Map<String, Object> json = (Map<String, Object>) JSON.deserializeUntyped(body);
            Object errors = json.get('errors');
            if (errors instanceof Map<String, Object>) {
                return ((Map<String, Object>) errors).containsKey('record.sf_opportunity_id.value');
            }
        } catch (Exception e) {
            // JSON でない応答は重複ではない
        }
        return false;
    }

    // kintone のフィールドの形 { "value": 値 } にする
    private static Map<String, Object> fieldValue(String value) {
        return new Map<String, Object>{ 'value' => value };
    }

    // テキスト（255）に入るように切り詰める
    private static String truncate(String message) {
        return message == null ? null : message.abbreviate(255);
    }
}
```

コードの要点を、設計書と対応させて確認します。

| コードの箇所 | 設計書のどこに対応するか |
|---|---|
| `isTarget` | ① 概要の「きっかけ」、⑤ 再実行の「対象」 |
| `buildRequest` の `record` | ③ 項目の対応表 |
| `callout:Kintone_Order_API/...` | ① 概要の「認証」（トークンは指定ログイン情報が付ける） |
| `applyResponse` の3つの分岐 | ④ エラー時の動き（E1、E2〜E4） |
| `catch (Exception e)` | ④ エラー時の動き（E4、E5：送信前・送信中の例外） |
| `Kintone_Record_Id__c` が入っていたら送らない | ⑤ 再実行の「二重登録しない理由」 |

> **重複かどうかの判定は、実際の応答を見て決めます。** kintone は、重複禁止のフィールドに同じ値を登録しようとすると、400 の応答の `errors` に `record.（フィールドコード）.value` という形でエラーを返します。エラーメッセージの文章は表示の言語の設定で変わることがあるため、**文章ではなくキー（フィールドコード）で判定**しています。4.6 の動作確認で、実際の応答を自分の目で確かめてください。

| Apex の用語 | 意味 |
|---|---|
| `Queueable` | 非同期の処理を作るためのインターフェース。`System.enqueueJob` で予約すると、少し後に `execute` が動く |
| `Database.AllowsCallouts` | この Queueable の中で外部の API を呼び出してよい、という印 |
| `@TestVisible` | `private` のメソッドを、テストクラスからだけ呼べるようにする |
| `JSON.serialize` ／ `JSON.deserializeUntyped` | Apex の Map を JSON の文字列にする／JSON の文字列を Map にする |

> **@future(callout=true) でも作れます。** `@future` は、引数に ID のリストなどの単純な値しか渡せず、処理の状態を確認しにくいため、今回は Queueable を使いました。どちらも「トリガーから外部 API を呼ぶための非同期処理」という役割は同じです。

### 4.4 テストクラス（15:15-15:35）

#9・#11 で学んだとおり、本番の組織にデプロイするには、Apex のテストでコードの75%以上を通す必要があります。
テストの中では本物の kintone を呼び出せないので、**HttpCalloutMock** で「kintone の代わりに決まった応答を返す相手」を用意します。

```apex
@IsTest
private class KintoneOrderSyncTest {

    // 最後に受け取ったリクエスト（テストで中身を確かめるため）
    private static HttpRequest lastRequest;

    // kintone の代わりに、決まった応答を返すモック
    private class KintoneMock implements HttpCalloutMock {
        private Integer statusCode;
        private String body;

        KintoneMock(Integer statusCode, String body) {
            this.statusCode = statusCode;
            this.body = body;
        }

        public HttpResponse respond(HttpRequest req) {
            lastRequest = req;
            HttpResponse res = new HttpResponse();
            res.setStatusCode(statusCode);
            res.setHeader('Content-Type', 'application/json');
            res.setBody(body);
            return res;
        }
    }

    // テスト用の商談を作る（フェーズは「成立」の前）
    private static Opportunity createOpportunity() {
        Account acc = new Account(Name = '株式会社テスト文具店');
        insert acc;
        Opportunity opp = new Opportunity(
            Name = 'テスト商談 文具一括納品',
            AccountId = acc.Id,
            StageName = 'Prospecting',
            CloseDate = Date.newInstance(2026, 12, 20),
            Amount = 1250000.40
        );
        insert opp;
        return opp;
    }

    private static Opportunity reload(Id oppId) {
        return [
            SELECT Kintone_Sync_Status__c, Kintone_Sync_Message__c, Kintone_Record_Id__c
            FROM Opportunity WHERE Id = :oppId
        ];
    }

    @IsTest
    static void wonOpportunityIsSentToKintone() {
        Opportunity opp = createOpportunity();
        Test.setMock(HttpCalloutMock.class, new KintoneMock(200, '{"id":"101","revision":"1"}'));

        Test.startTest();
        opp.StageName = KintoneOrderSync.WON_STAGE;
        update opp;
        Test.stopTest(); // ここで Queueable が実行される

        Opportunity result = reload(opp.Id);
        Assert.areEqual(KintoneOrderSync.STATUS_SYNCED, result.Kintone_Sync_Status__c);
        Assert.areEqual('101', result.Kintone_Record_Id__c);

        // 送ったリクエストの中身を確かめる
        Assert.areEqual('POST', lastRequest.getMethod());
        Assert.areEqual(KintoneOrderSync.ENDPOINT, lastRequest.getEndpoint());
        Map<String, Object> body = (Map<String, Object>) JSON.deserializeUntyped(lastRequest.getBody());
        Map<String, Object> record = (Map<String, Object>) body.get('record');
        Map<String, Object> oppIdField = (Map<String, Object>) record.get('sf_opportunity_id');
        Map<String, Object> amountField = (Map<String, Object>) record.get('amount');
        Map<String, Object> dateField = (Map<String, Object>) record.get('order_date');
        Map<String, Object> orderNoField = (Map<String, Object>) record.get('order_no');
        Assert.areEqual(String.valueOf(opp.Id), oppIdField.get('value'));
        Assert.areEqual('SF-' + String.valueOf(opp.Id), orderNoField.get('value'));
        Assert.areEqual('1250000', amountField.get('value'));
        Assert.areEqual('2026-12-20', dateField.get('value'));
    }

    @IsTest
    static void duplicateIsTreatedAsSynced() {
        Opportunity opp = createOpportunity();
        String duplicateBody = '{"code":"CB_VA01","id":"x","message":"入力内容が正しくありません。",'
            + '"errors":{"record.sf_opportunity_id.value":{"messages":["値がほかのレコードと重複しています。"]}}}';
        Test.setMock(HttpCalloutMock.class, new KintoneMock(400, duplicateBody));

        Test.startTest();
        opp.StageName = KintoneOrderSync.WON_STAGE;
        update opp;
        Test.stopTest();

        Opportunity result = reload(opp.Id);
        Assert.areEqual(KintoneOrderSync.STATUS_SYNCED, result.Kintone_Sync_Status__c);
        Assert.isNull(result.Kintone_Record_Id__c);
    }

    @IsTest
    static void serverErrorIsRecordedAsError() {
        Opportunity opp = createOpportunity();
        Test.setMock(HttpCalloutMock.class, new KintoneMock(503, '{"message":"maintenance"}'));

        Test.startTest();
        opp.StageName = KintoneOrderSync.WON_STAGE;
        update opp;
        Test.stopTest();

        Opportunity result = reload(opp.Id);
        Assert.areEqual(KintoneOrderSync.STATUS_ERROR, result.Kintone_Sync_Status__c);
        Assert.isTrue(result.Kintone_Sync_Message__c.contains('503'));
    }

    @IsTest
    static void otherValidationErrorIsNotDuplicate() {
        String body = '{"code":"CB_VA01","errors":{"record.amount.value":{"messages":["数値でありません。"]}}}';
        Assert.isFalse(KintoneOrderSync.isDuplicateError(body));
        Assert.isFalse(KintoneOrderSync.isDuplicateError('not json'));
        Assert.isFalse(KintoneOrderSync.isDuplicateError(''));
    }

    @IsTest
    static void isTargetJudgesStageAndRetry() {
        Opportunity open = new Opportunity(StageName = 'Prospecting');
        Opportunity won = new Opportunity(StageName = KintoneOrderSync.WON_STAGE);
        Opportunity wonError = new Opportunity(
            StageName = KintoneOrderSync.WON_STAGE,
            Kintone_Sync_Status__c = KintoneOrderSync.STATUS_ERROR);
        Opportunity wonRetry = new Opportunity(
            StageName = KintoneOrderSync.WON_STAGE,
            Kintone_Sync_Status__c = KintoneOrderSync.STATUS_RETRY);

        Assert.isTrue(KintoneOrderSync.isTarget(won, null), '最初から成立なら対象');
        Assert.isTrue(KintoneOrderSync.isTarget(won, open), '成立に変わったら対象');
        Assert.isFalse(KintoneOrderSync.isTarget(open, null), '成立でなければ対象外');
        Assert.isFalse(KintoneOrderSync.isTarget(won, won), '成立のまま編集しただけなら対象外');
        Assert.isTrue(KintoneOrderSync.isTarget(wonRetry, wonError), '再送に変わったら対象');
        Assert.isFalse(KintoneOrderSync.isTarget(wonRetry, wonRetry), '再送のまま編集しただけなら対象外');
    }

    @IsTest
    static void alreadySyncedOpportunityIsNotSentAgain() {
        Opportunity opp = createOpportunity();
        opp.Kintone_Record_Id__c = '55';
        update opp;

        // 外部 API を呼ばない経路なので、モックは設定しない
        Test.startTest();
        new KintoneOrderSync(new List<Id>{ opp.Id }).execute(null);
        Test.stopTest();

        Opportunity result = reload(opp.Id);
        Assert.areEqual(KintoneOrderSync.STATUS_SYNCED, result.Kintone_Sync_Status__c);
        Assert.areEqual('55', result.Kintone_Record_Id__c);
        Assert.isNull(lastRequest, 'kintone を呼んでいないこと');
    }
}
```

| テストメソッド | 確かめること | 設計書との対応 |
|---|---|---|
| `wonOpportunityIsSentToKintone` | 成立にすると送られ、レコードIDが保存される。送る中身（項目の対応表）が正しい | ③、④ 正常 |
| `duplicateIsTreatedAsSynced` | 重複のエラーを「連携済み」として扱う | ④ E1 |
| `serverErrorIsRecordedAsError` | その他のエラーを「エラー」として記録する | ④ E4 |
| `otherValidationErrorIsNotDuplicate` | 重複以外の 400 を重複と取り違えない | ④ E3 |
| `isTargetJudgesStageAndRetry` | 対象の判定（成立に変わった、再送に変わった） | ①、⑤ |
| `alreadySyncedOpportunityIsNotSentAgain` | レコードIDがある商談は送らない | ⑤ |

> **`Test.startTest()` と `Test.stopTest()` の間で予約した非同期処理は、`Test.stopTest()` のところで実行されます。** そのため、`stopTest` の後で結果を確かめれば、非同期の処理の結果をテストできます。

### 4.5 デプロイとテストの実行（15:35-15:45）

!!! handson "ハンズオン：デプロイしてテストを実行する"
    1. VS Code のターミナルを開き、プロジェクトのフォルダで次のコマンドを実行してデプロイする
    2. デプロイが成功したら、テストを実行する
    3. 結果の **Outcome** が `Passed`、`KintoneOrderSync` と `OpportunityKintoneTrigger` のカバー率が 75% 以上であることを確認する
    4. 結果の画面をスクリーンショットで保存する（課題で使う）

```bash
sf project deploy start --source-dir force-app
sf apex run test --class-names KintoneOrderSyncTest --result-format human --code-coverage --wait 10
```

デプロイでエラーになったときは、エラーメッセージに出ている項目名・表示ラベル名が、セクション3で作ったものと一字一句同じかを確認してください。

### 4.6 動作確認（15:45-16:00）

テストクラスは「kintone の代わり」を相手にした確認でした。最後に、**本物の kintone を相手に**動かします。これを**単体での動作確認**として記録します。

!!! handson "ハンズオン：本物の kintone に連携する"
    1. Salesforce で **商談** タブを開き、**新規** をクリックする
    2. 次の値で保存する：商談名 `中央オフィス 文具一括納品`、会社名（Account）は任意の会社（なければ `株式会社中央オフィス（架空）` を作る）、完了予定日 `2026-12-20`、フェーズ `Prospecting`（見込み）、金額 `1250000`
    3. 保存した商談のフェーズを **成立**（Closed Won）に変えて保存する
    4. 数秒〜1分ほど待ってから画面を再読み込みし、**kintone 連携状態** が「連携済み」、**kintone レコードID** に数字が入ったことを確認する
    5. kintone の受注アプリを開き、レコードができていること、受注番号が `SF-` で始まること、状態が **未確定** であること、各項目の値が対応表どおりであることを確認する
    6. （二重登録の確認）Salesforce で、同じ商談の **kintone レコードID** を空にし、**kintone 連携状態** を **再送** にして保存する。しばらく待って、連携状態が「連携済み」、メッセージが「登録済みのため、登録しませんでした」になり、kintone のレコードが増えていないことを確認する
    7. （エラーの確認）外部ログイン情報のプリンシパルの `ApiToken` の値を、わざと1文字変えて保存する。別の商談を成立にし、連携状態が「エラー」になり、メッセージに kintone の応答が記録されることを確認する。確認したら、トークンを正しい値に戻す

連携状態が変わらないときは、次の順で調べます。

| 確認する場所 | 見方 | わかること |
|---|---|---|
| **設定** → **Apex ジョブ** | `KintoneOrderSync` の行の状況と、エラーの内容 | Queueable が動いたか、例外で止まったか |
| **設定** → **デバッグログ** | 自分のユーザーにトレースフラグを付けてから、もう一度成立にする | どこまで処理が進んだか、kintone の応答 |
| kintone 受注アプリの設定 | **アプリを更新** したか、フィールドコードが表どおりか | 400 エラーの原因 |

> **ステップ6・7のように、わざとエラーを起こして確かめることが大切です。** 正常に動くことだけを確かめても、エラーのときに設計どおりの記録が残るかはわかりません。運用で役に立つのは、エラーのときの記録のほうです。

---

## 【16:00-18:00】 課題

### 課題1: 単体での動作確認の記録（60分）

4.6 の動作確認を、次の形式の**単体テスト結果**として記録してください。証跡（スクリーンショット）のファイル名も書きます。

| No | 確認すること | 手順 | 期待する結果 | 結果 | 証跡 |
|---|---|---|---|---|---|
| UT-01 | 成立にすると受注が登録される | 4.6 の1〜5 | 連携済み・レコードIDあり。kintone に未確定の受注が1件 | | |
| UT-02 | 項目の値が対応表どおり | 4.6 の5 | 7項目が対応表どおり。受注番号は `SF-`＋商談ID、金額は整数 | | |
| UT-03 | 再送しても二重登録されない | 4.6 の6 | 連携済み・「登録しませんでした」。件数が増えない | | |
| UT-04 | トークンが誤っているとエラーが記録される | 4.6 の7 | 連携状態＝エラー。メッセージに HTTP の状態コード | | |
| UT-05 | エラーのあと再送すると登録される | UT-04 の後、トークンを戻し、連携状態を「再送」にする | 連携済み・レコードIDあり | | |
| UT-06 | 成立のまま別の項目を編集しても送られない | 成立の商談の説明を変えて保存 | 連携状態・kintone の件数が変わらない | | |
| UT-07 | Apex テストがすべて成功し、カバー率が75%以上 | 4.5 | Passed、75%以上 | | |

<details markdown>
<summary>確認ポイント</summary>

- [ ] 「期待する結果」を、**実行する前に**書いているか（実行した結果を見てから書くと、テストにならない）
- [ ] 結果が期待と違ったものを、「不具合」として原因と対応を書いているか
- [ ] 証跡が、どのテストのものかわかる名前になっているか（例：`UT-03_sf_after_retry.png`）
- [ ] UT-04 のメッセージから、kintone の応答の状態コード（401 など）と本文を読み取れているか
- [ ] UT-06 のように「**動いてはいけないときに動かない**」ことも確かめているか

</details>

### 課題2: IF-04・IF-05 の設計書を書く（40分）

2.2 の要点の表をもとに、IF-04（kintone → SAP 売上データ）と IF-05（Salesforce → intra-mart 値引き承認）の連携インターフェース設計書を、IF-01 と同じ形（①概要 ②処理の流れ ③項目の対応表 ④エラー時の動き ⑤再実行）で書いてください。
実際には作らないので、項目名は #3〜#4（SAP）、#15〜#17（intra-mart）で学んだ範囲で、わかりやすい名前でかまいません。

<details markdown>
<summary>解答例（IF-04 の一部）</summary>

**① 概要**

| 項目 | 内容 |
|---|---|
| IF番号・名前 | IF-04 売上データ |
| 目的 | 作業が完了した受注の売上を SAP に計上し、手入力をなくす（R10） |
| 送る側 → 受け取る側 | kintone 受注アプリ → SAP（SD の請求、FI の会計伝票） |
| きっかけ | 毎日 21:00。前日までに作業がすべて完了し、まだ送っていない受注 |
| 方式 | バッチ。kintone から CSV を作り、SAP の取り込みの仕組みで登録する |

**③ 項目の対応表（抜粋）**

| kintone（受注） | SAP | 変換 |
|---|---|---|
| 顧客名（ルックアップ）の顧客コード | 得意先コード | kintone の顧客アプリに、SAP の得意先コードの項目を持たせて対応させる |
| 受注番号 | 参照（お客様の注文番号など） | そのまま |
| 受注金額 | 正味価額 | 税抜。税は SAP の税コードで計算する |
| 作業の完了日（最後の作業） | 請求日・転記日付 | `YYYYMMDD` |

**④ エラー時の動き（抜粋）**

| 起きること | 対応 |
|---|---|
| 得意先コードが SAP にない | その行だけ取り込まず、エラーの一覧を経理に送る。kintone の受注に「売上連携：エラー」を記録 |
| 締め日を過ぎてから届いた | 翌月の計上にするか、経理の判断で当月に入れるかを、運用のルールとして決めておく |

**⑤ 再実行**

- 受注に「売上連携済み」の項目を持たせ、済みのものは CSV に含めない
- SAP 側でも受注番号で重複を確認する（二重計上を防ぐ）

確認ポイント：

- [ ] お金に関わる連携なので、**二重計上を防ぐ仕組み**が書けているか
- [ ] マスタ（得意先コード）の対応が書けているか（#1 の「マスタの誤りはすべてに広がる」）
- [ ] IF-05 で、承認の結果を Salesforce にどう戻すか（成立にできる条件）が書けているか

</details>

### 課題3: 振り返り（20分）

次の3つを書いてください。

1. 今日作ったものを、システム構成図を見せながら30秒で説明する文章
2. 設計書と実装で食い違いが出た所と、どちらに合わせたか
3. #22 に向けて、ServiceNow の PDI が休止していないか、ログインして確認した結果

---

## 実務でどう使われるか

| よくある作業 | この回の内容との関係 |
|---|---|
| 要件定義 | 要件を「きっかけ・何を・どこへ」に分け、あいまいな所を質問にして確認する。Fit & Gap で、連携の中でも標準の仕組み（重複禁止、プロセス管理など）を使える所を探す |
| 基本設計・詳細設計 | システム構成図と連携インターフェース設計書（項目の対応表、エラー時の動き、再実行）は、システム連携のプロジェクトで必ず作る成果物 |
| アドオン開発 | Apex のトリガー＋非同期処理＋指定ログイン情報で外部の API を呼ぶ形は、Salesforce と他システムの連携で最もよく使われる形の1つ |
| テスト | HttpCalloutMock を使ったテストクラスと、本物の相手を使った動作確認の両方を行う。わざとエラーを起こして記録を確かめる |
| 運用保守 | 「連携されていない」という問い合わせに対して、連携状態の項目、Apex ジョブ、デバッグログの順に調べる。トークンの更新は外部ログイン情報だけを直せばよい |

## スキルシートに書ける表現の例

> 研修で学んだ内容と、実務で経験した内容は区別して書きます。研修で学んだものは「（研修）」と書き添えるなど、読み手が区別できるようにしてください。

- Salesforce・kintone・ServiceNow の3システム連携の要件確認、Fit & Gap、システム構成図・連携インターフェース設計書の作成（研修での演習）
- Apex（トリガー＋Queueable）と指定ログイン情報・外部ログイン情報（カスタムヘッダー）による kintone REST API への連携の実装（研修）
- HttpCalloutMock を使った Apex のテストクラスの作成と、正常系・エラー時の単体テストの実施（研修での演習）
- 冪等性（重複禁止の項目による二重登録の防止）と再実行の方法を考慮した連携の設計（研修での演習）

---

## 今回のまとめ

### 学習した内容

#### 設計編
- 要件を「きっかけ・何を・どこへ」に分けて読み、あいまいな所を質問にする
- 連携そのものは Gap でも、部品には標準の仕組みを使う（Fit to Standard）
- システム構成図（矢印は呼び出す側 → 呼び出される側、IF番号を付ける）
- 連携インターフェース設計書（概要、処理の流れ、項目の対応表、エラー時の動き、再実行）
- 同期と非同期、冪等性、CSV による代わりの方法

#### 実装編
- kintone：連携用のフィールドの追加、重複禁止、最小の権限の API トークン
- Salesforce：外部ログイン情報（カスタム、プリンシパル、カスタムヘッダー）、指定ログイン情報、権限セット、カスタム表示ラベル
- Apex：トリガー、Queueable と `Database.AllowsCallouts`、HttpRequest、JSON、HttpCalloutMock を使ったテスト

### 重要なポイント

1. **連携の設計は「失敗したとき」から考える** — エラー時の動きと再実行の方法がない連携は、運用で必ず困る
2. **冪等にする** — 何回送っても結果が同じになる作りにすれば、迷わず再実行できる
3. **認証情報はコードの外に置く** — トークンは外部ログイン情報、URL は指定ログイン情報、アプリIDはカスタム表示ラベル
4. **トリガーから直接 外部 API は呼べない** — 非同期（Queueable）にして、結果を記録する
5. **設計書とコードを同時に直す** — 食い違いを残さない

### 初心者がつまずきやすいポイント

| つまずきポイント | 結論 |
|---|---|
| kintone がフィールドが見つからないというエラーを返す | フィールドコードが表と一字一句同じかと、**アプリを更新**したかを確認する |
| 指定ログイン情報を使うと 401 になる | カスタムヘッダーの数式の名前（`Kintone_Order_EC`、`ApiToken`）と、**HTTP ヘッダーの数式を許可**のチェックを確認する |
| 管理者では動くのに、ほかのユーザーでは失敗する | 権限セット（外部ログイン情報プリンシパルアクセス）がそのユーザーに割り当てられているかを確認する |
| `You have uncommitted work pending` というエラーになる | データを更新した後に外部 API を呼んでいる。呼び出しを先に済ませ、更新は最後にまとめる |
| 連携状態がいつまでも変わらない | **Apex ジョブ** で Queueable が動いたか、例外で止まっていないかを見る |
| テストで外部 API を呼ぶとエラーになる | テストでは本物の外部 API は呼べない。`Test.setMock` で HttpCalloutMock を設定する |

### 次回の予告

次回（#22）は、残りの2つの連携を作り、3つの連携をつないだ結合テストを行います。

- kintone → ServiceNow：作業の不具合を「あり」にして保存したら、JavaScript（kintone.proxy）でインシデントを登録する
- ServiceNow → kintone：インシデントを解決済みにしたら、Business Rule（REST メッセージ）で kintone の作業の状態を更新する
- 結合テスト仕様書（正常系、エラー時、データの不整合）と、テストの実施・証跡の整理

ServiceNow の PDI を使うので、事前にログインして、インスタンスが起動していることを確認しておきましょう。
