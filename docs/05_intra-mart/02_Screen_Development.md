# intra-mart②：Java での画面開発

> **#16** ／ 講義6時間 + 課題2時間
> 前提知識: [intra-mart①：共通基盤と開発の全体像](01_Platform_Overview.md)（#15）

!!! env "使用する環境（確認日：2026-12-09）"
    - 今回も環境は使いません（座学と設計演習）。評価キットについては [#15](01_Platform_Overview.md) の冒頭を参照してください
    - Java 開発の公式の資料：[TERASOLUNA Server Framework for Java (5.x) プログラミングガイド](https://document.intra-mart.jp/library/iap/public/development/tgfw_programming_guide/index.html)、[IM-Workflow TERASOLUNA Server Framework プログラミングガイド](https://document.intra-mart.jp/library/iap/public/im_workflow/im_workflow_tgfw_programming_guide/index.html)

## 今回のスケジュール（8時間）

| 時間 | 内容 | 対応セクション |
|---|---|---|
| **9:00-10:30** | Java での画面開発の構成（コントローラー、サービス、画面テンプレート、データアクセス） | セクション1 |
| **10:30-12:00** | ✍ サンプルコードを読み、リクエストが画面に表示されるまでの流れを図にする | セクション2 |
| **12:00-13:00** | 昼休憩 | — |
| **13:00-14:30** | 画面に関わる共通の仕組み（認可、入力チェック、メッセージ、ログ） | セクション3 |
| **14:30-16:00** | ✍ 画面設計書の書き方（画面項目定義、入力チェック、画面遷移、権限） | セクション4 |
| **16:00-18:00** | 課題 | — |

## この回のゴール

- Java での画面開発の構成（画面・処理・データの役割分担）を説明できる
- サンプルコードを読んで、ブラウザからのリクエストが画面に表示されるまでの流れを図にできる
- 画面に関わる共通の仕組み（認可、入力チェック、メッセージ、ログ）の役割と、どこに書くかを説明できる
- 画面設計書（項目定義・入力チェック・画面遷移・権限）とクラス設計を書ける

---

## はじめに：今回の題材

#15 の課題1で作った機能一覧のうち、**F01 経費精算申請画面** を、Java 開発で作る前提で設計します。
今回は、Java のプログラムを**書く**のではなく、**読んで、構成を理解し、設計書に落とす**ことが目標です。

> **Java を知らなくても大丈夫です。** この回では、プログラムの1行1行の意味よりも、「どのファイルが、どの役割を持っているか」を理解することを優先します。必要な文法は、その場で説明します。

> この回のコードは、Spring MVC（TERASOLUNA Server Framework for Java の土台）の**一般的な構成**で書いています。intra-mart の製品が用意する独自の機能（ログイン中のユーザの取得、ワークフローの申請、画面の部品 など）は、名前を断定できないため、コードには入れずに説明で補います。実際に開発するときは、お客様の環境のバージョンのプログラミングガイドで確認してください。

---

## 【9:00-10:30】 セクション1: Java での画面開発の構成

### 1.1 Web アプリケーションの基本（9:00-9:20）

ブラウザで画面を使うとき、裏では次のやり取りが起きています。

```mermaid
sequenceDiagram
  participant B as ブラウザ
  participant S as サーバー
  B->>S: リクエスト（この画面を見せて／このデータを登録して）
  S->>S: 処理する（データベースを読む・書く）
  S-->>B: レスポンス（画面の HTML）
  B->>B: 画面を表示する
```

| 用語 | 意味 |
|---|---|
| リクエスト | ブラウザからサーバーへのお願い。URL と、送るデータ（入力した値）を持つ |
| レスポンス | サーバーからブラウザへの返事。多くの場合は画面の HTML |
| GET | 「見せて」のリクエスト。画面を表示するときに使う |
| POST | 「受け取って」のリクエスト。入力した値を送って登録するときに使う |
| URL | 画面や処理の住所。例：`/expense/input`（経費精算の入力画面） |

経費精算の申請なら、次の流れになります。

1. 社員がメニューから「経費精算の申請」を選ぶ → **GET** `/expense/input` → 入力画面が表示される
2. 社員が利用日・費目・金額・内容を入力し、「申請する」を押す → **POST** `/expense/apply` → サーバーが入力をチェックし、データベースに登録する
3. 登録できたら、完了画面を表示する（入力に誤りがあれば、入力画面にエラーメッセージを付けて戻す）

### 1.2 役割分担：4つの部品（9:20-9:50）

画面と処理を1つのファイルにすべて書くと、どこに何が書いてあるかわからなくなり、直すのが難しくなります。
そこで、Java の画面開発では、**役割ごとにファイル（クラス）を分けます**。

```mermaid
flowchart LR
  B["ブラウザ"] -- "① リクエスト" --> C["コントローラー<br>（受付係）"]
  C -- "② 入力を渡す" --> F["フォーム<br>（入力用紙）"]
  C -- "③ 業務の処理を頼む" --> SV["サービス<br>（担当者）"]
  SV -- "④ データの読み書きを頼む" --> R["リポジトリ<br>（書庫係）"]
  R -- "⑤ SQL" --> DB[("データベース")]
  C -- "⑥ 表示する画面を選ぶ" --> V["画面テンプレート<br>（JSP）"]
  V -- "⑦ HTML" --> B
```

役所の窓口にたとえると、次のようになります。

| 部品 | たとえ | 役割 | やってはいけないこと |
|---|---|---|---|
| **コントローラー** | 受付係 | リクエストを受け取り、入力チェックの結果を見て、サービスに処理を頼み、次に表示する画面を決める | 業務の計算やデータベースの操作を直接書く |
| **フォーム** | 入力用紙 | 画面で入力された値を入れておく入れ物。入力チェックのルールも書く | 業務の処理を書く |
| **サービス** | 担当者 | 業務の処理（申請の登録、状態の変更 など）を行う。処理の途中で失敗したら、全部を取り消す（トランザクション） | 画面のことを知っている（画面の名前を返す など） |
| **リポジトリ** | 書庫係 | データベースの読み書きだけを行う。SQL はここ（または SQL 用のファイル）に書く | 業務の判断をする |
| **画面テンプレート（JSP）** | 窓口の表示板 | 表示する HTML のひな形。コントローラーが渡したデータを埋め込んで画面にする | データベースを直接読む |

この分け方には、次のよい点があります。

- **直す場所がすぐわかる**：「画面の見た目」は JSP、「チェックのルール」はフォーム、「業務のルール」はサービス
- **部品を使い回せる**：サービスは、画面からも、夜間の処理（ジョブ）からも呼べる
- **テストしやすい**：サービスだけを取り出してテストできる

> **層（レイヤ）という言い方もします。** 公式の TERASOLUNA のガイドでは、アプリケーション層（コントローラー・フォーム・画面：Spring MVC と Bean Validation）、ドメイン層（サービス：Spring Framework）、インフラストラクチャ層（データベースの操作：MyBatis）の3つに分けています（[プログラミングガイドの「リファレンス」](https://document.intra-mart.jp/library/iap/public/development/tgfw_programming_guide/texts/reference/index.html)）。この回の4つの部品は、これを言い換えたものです。

### 1.3 コードを読むための Java の最小限の知識（9:50-10:15）

サンプルコードを読むために、次のことだけ押さえてください。

| 書き方 | 意味 | 例 |
|---|---|---|
| `package` | ファイルの置き場所（フォルダのようなもの） | `package jp.co.sample.expense.app;` |
| `import` | 他の場所にある部品を使う宣言 | `import java.util.Date;` |
| `class` | 部品の設計図。1つのファイルに1つ | `public class ExpenseForm { … }` |
| フィールド | クラスが持つデータ（変数） | `private Integer amount;`（金額。整数） |
| メソッド | クラスができること（関数） | `public String input() { … }` |
| 型 | データの種類 | `String`（文字）、`Integer`（整数）、`Date`（日付）、`Long`（大きな整数） |
| `@…`（アノテーション） | 部品に付ける「札」。フレームワークが札を見て動きを決める | `@Controller`（この部品は受付係です） |
| `return` | メソッドの結果を返す | `return "expense/input";` |
| `if (条件) { … }` | 条件分岐 | `if (result.hasErrors()) { … }` |

特に大事なのが **アノテーション** です。Spring MVC では、札を付けるだけで、フレームワークが次のことをしてくれます。

| アノテーション | 付ける場所 | フレームワークがしてくれること |
|---|---|---|
| `@Controller` | クラス | このクラスを「受付係」として登録する |
| `@RequestMapping` | クラス・メソッド | 指定した URL と GET／POST のリクエストを、このメソッドに届ける |
| `@Service` | クラス | このクラスを「担当者（サービス）」として登録する |
| `@Transactional` | クラス・メソッド | メソッドの中のデータベースの更新を、まとめて確定する（途中で失敗したら全部取り消す） |
| `@Autowired` | コンストラクタ | 必要な部品（サービスやリポジトリ）を、フレームワークが自動で用意して渡す |
| `@Validated` | メソッドの引数 | フォームに書いた入力チェックのルールで、入力をチェックする |
| `@NotNull`、`@Size`、`@Min`、`@Max` | フォームのフィールド | 入力チェックのルール（必須、文字数、最小値、最大値） |

> **「部品を自動で用意して渡す」仕組み**を、DI（依存性の注入）と言います。コントローラーは、サービスを自分で作らず、フレームワークから受け取ります。こうしておくと、テストのときに本物のサービスの代わりにテスト用の部品を渡せます。

### 1.4 intra-mart の上で動くときの違い（10:15-10:30）

intra-mart Accel Platform の Java 開発（TERASOLUNA Server Framework for Java を使う方式）では、Spring MVC の構成をそのまま使いつつ、次の点が intra-mart の仕組みに組み込まれています（公式のプログラミングガイドのリファレンスより。この教材の言葉でまとめたもの）。

| 項目 | intra-mart の上での扱い |
|---|---|
| リクエストの受け付け | intra-mart のルーティング（URL と処理の対応付け）の仕組みを通って、コントローラーが呼ばれる |
| 画面テンプレート | JSP を使う。画面の見た目は intra-mart のテーマ（共通のデザイン）に合わせる。intra-mart 用の画面部品（タグ）も用意されている |
| 入力チェック | Bean Validation（`@NotNull` などの札）を使う。エラーメッセージは intra-mart のメッセージの仕組みから取り出す |
| データベース | MyBatis を使う |
| 認可・ログ・メッセージ（国際化）・エラー処理・CSRF 対策 | intra-mart の共通の仕組みを使う（セクション3） |
| ログイン中のユーザ | intra-mart が用意する API で取得する |
| ワークフローとの連携 | IM-Workflow が用意する仕組みで、作った画面を「ワークフローの申請画面」として登録する（#17） |

> **REST API（他のシステムから呼ばれる窓口）を作るとき**は、Spring MVC の `@RestController` ではなく、intra-mart が用意する別の仕組みを使うよう案内されています。今回は画面だけを扱います。

---

## 【10:30-12:00】 セクション2: サンプルコードを読む

### 2.1 サンプルの全体像（10:30-10:40）

「経費精算の申請」を、明細1行だけの簡単な形にしたサンプルです。入力項目は、利用日・費目・金額・内容の4つです。

| ファイル | 部品 | 置き場所の例 |
|---|---|---|
| `ExpenseForm.java` | フォーム | `jp/co/sample/expense/app/` |
| `ExpenseController.java` | コントローラー | `jp/co/sample/expense/app/` |
| `Expense.java` | データの入れ物（業務のデータ） | `jp/co/sample/expense/domain/model/` |
| `ExpenseService.java` | サービス | `jp/co/sample/expense/domain/service/` |
| `LoginUserService.java` | ログイン中のユーザを取得する部品（窓口だけ） | `jp/co/sample/expense/domain/service/` |
| `ExpenseRepository.java` | リポジトリ | `jp/co/sample/expense/domain/repository/` |
| `ExpenseRepository.xml` | SQL | リポジトリと同じパッケージに対応する場所 |
| `input.jsp`、`complete.jsp` | 画面テンプレート | `WEB-INF/views/expense/` |
| `create_expense.sql` | テーブルを作る SQL | — |

```mermaid
flowchart TB
  subgraph APPL["アプリケーション層（app）"]
    C["ExpenseController"]
    F["ExpenseForm"]
    J["input.jsp / complete.jsp"]
  end
  subgraph DOM["ドメイン層（domain）"]
    S["ExpenseService"]
    L["LoginUserService"]
    M["Expense"]
    R["ExpenseRepository"]
  end
  subgraph INF["インフラストラクチャ層"]
    X["ExpenseRepository.xml（SQL）"]
    DB[("expense テーブル")]
  end
  C --> F
  C --> J
  C --> S
  C --> L
  S --> M
  S --> R
  R --> X --> DB
```

### 2.2 テーブル（10:40-10:45）

データを入れるテーブルです（PostgreSQL の例）。

```sql
CREATE TABLE expense (
    expense_id        SERIAL        PRIMARY KEY,
    applicant_user_cd VARCHAR(100)  NOT NULL,
    usage_date        DATE          NOT NULL,
    expense_item_code VARCHAR(10)   NOT NULL,
    amount            INTEGER       NOT NULL,
    description       VARCHAR(200)  NOT NULL,
    status            VARCHAR(20)   NOT NULL,
    created_at        TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

| 列 | 意味 |
|---|---|
| expense_id | 申請の番号。登録するたびに自動で1ずつ増える（SERIAL） |
| applicant_user_cd | 申請者のユーザコード |
| usage_date | 利用日 |
| expense_item_code | 費目コード（TRAVEL＝交通費、MEETING＝会議費 など） |
| amount | 金額（円） |
| description | 内容 |
| status | 状態（APPLIED＝申請中 など） |

### 2.3 フォーム（10:45-10:55）

画面で入力された値の入れ物と、入力チェックのルールです。

```java
package jp.co.sample.expense.app;

import java.io.Serializable;
import java.util.Date;

import javax.validation.constraints.Max;
import javax.validation.constraints.Min;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;

import org.springframework.format.annotation.DateTimeFormat;

public class ExpenseForm implements Serializable {

    private static final long serialVersionUID = 1L;

    // 利用日：必須。画面からは「2026-12-09」の形で送られてくる
    @NotNull
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private Date usageDate;

    // 費目コード：必須。1〜10文字
    @NotNull
    @Size(min = 1, max = 10)
    private String expenseItemCode;

    // 金額：必須。1円以上、100万円以下
    @NotNull
    @Min(1)
    @Max(1000000)
    private Integer amount;

    // 内容：必須。1〜200文字
    @NotNull
    @Size(min = 1, max = 200)
    private String description;

    public Date getUsageDate() {
        return usageDate;
    }

    public void setUsageDate(Date usageDate) {
        this.usageDate = usageDate;
    }

    public String getExpenseItemCode() {
        return expenseItemCode;
    }

    public void setExpenseItemCode(String expenseItemCode) {
        this.expenseItemCode = expenseItemCode;
    }

    public Integer getAmount() {
        return amount;
    }

    public void setAmount(Integer amount) {
        this.amount = amount;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }
}
```

読み方：

- 4つのフィールド（利用日・費目コード・金額・内容）と、それぞれの入力チェックの札が並んでいる
- `get…` と `set…` は、値を取り出す・入れるためのメソッド（ゲッター・セッター）。フレームワークは、これを使って画面の値をフォームに入れる
- `@Size(min = 1, …)` は「空文字（何も入力していない）」を防ぐために付けている

> 画面で何も入力せずに送ると、値が空文字になるか、何も入っていない状態（`null`）になるかは、フレームワークの設定で変わります。`@NotNull` と `@Size(min = 1)` を組み合わせると、どちらの場合もエラーにできます。

### 2.4 コントローラー（10:55-11:10）

```java
package jp.co.sample.expense.app;

import java.util.Date;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.validation.BindingResult;
import org.springframework.validation.annotation.Validated;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.servlet.mvc.support.RedirectAttributes;

import jp.co.sample.expense.domain.model.Expense;
import jp.co.sample.expense.domain.service.ExpenseService;
import jp.co.sample.expense.domain.service.LoginUserService;

@Controller
@RequestMapping("expense")
public class ExpenseController {

    private final ExpenseService expenseService;

    private final LoginUserService loginUserService;

    @Autowired
    public ExpenseController(ExpenseService expenseService, LoginUserService loginUserService) {
        this.expenseService = expenseService;
        this.loginUserService = loginUserService;
    }

    // 画面で使うフォームを用意する（名前は "expenseForm" になる）
    @ModelAttribute
    public ExpenseForm setUpForm() {
        return new ExpenseForm();
    }

    // GET /expense/input ：入力画面を表示する
    @RequestMapping(value = "input", method = RequestMethod.GET)
    public String input() {
        return "expense/input";
    }

    // POST /expense/apply ：入力をチェックして登録する
    @RequestMapping(value = "apply", method = RequestMethod.POST)
    public String apply(@Validated ExpenseForm form, BindingResult result,
            RedirectAttributes redirectAttributes) {

        // 相関チェック：利用日に未来の日付は指定できない
        if (form.getUsageDate() != null && form.getUsageDate().after(new Date())) {
            result.rejectValue("usageDate", "expense.usageDate.future");
        }

        // エラーがあれば、入力画面に戻す
        if (result.hasErrors()) {
            return "expense/input";
        }

        // フォームの値を、業務のデータの入れ物に移す
        Expense expense = new Expense();
        expense.setApplicantUserCd(loginUserService.getUserCd());
        expense.setUsageDate(form.getUsageDate());
        expense.setExpenseItemCode(form.getExpenseItemCode());
        expense.setAmount(form.getAmount());
        expense.setDescription(form.getDescription());

        // サービスに登録を頼む
        Expense saved = expenseService.apply(expense);

        // 完了画面に、登録した申請番号を渡す
        redirectAttributes.addFlashAttribute("expenseId", saved.getExpenseId());
        return "redirect:/expense/complete";
    }

    // GET /expense/complete ：完了画面を表示する
    @RequestMapping(value = "complete", method = RequestMethod.GET)
    public String complete() {
        return "expense/complete";
    }
}
```

読み方：

| 部分 | 意味 |
|---|---|
| `@RequestMapping("expense")` ＋ `value = "input"` | URL `expense/input` への GET が、`input()` メソッドに届く |
| `return "expense/input";` | 画面テンプレート `WEB-INF/views/expense/input.jsp` を表示する（前後の決まった文字はフレームワークが付ける） |
| `@Validated ExpenseForm form, BindingResult result` | フォームの札のルールでチェックした結果が `result` に入る |
| `result.rejectValue(…)` | 札では書けないチェック（2つ以上の値や、今日の日付を使うチェック）のエラーを追加する |
| `result.hasErrors()` | エラーが1つでもあれば `true` |
| `return "redirect:/expense/complete";` | 「完了画面の URL を開き直して」とブラウザに返す（リダイレクト） |

> **登録のあとにリダイレクトする理由**：登録の POST のあとにそのまま完了画面を返すと、ブラウザの「再読み込み」で同じ POST がもう一度送られ、**同じ申請が二重に登録される**ことがあります。リダイレクトして GET で完了画面を開き直すと、再読み込みしても登録は起きません。この書き方を PRG（Post-Redirect-Get）と言います。

> **URL の決まり**：intra-mart の上で動かすときの URL の形（先頭に付く文字など）は、intra-mart のルーティングの決まりに従います。ここでは一般的な Spring MVC の書き方で示しています。

### 2.5 データの入れ物・サービス・リポジトリ（11:10-11:30）

**Expense.java**（業務のデータの入れ物）

```java
package jp.co.sample.expense.domain.model;

import java.io.Serializable;
import java.util.Date;

public class Expense implements Serializable {

    private static final long serialVersionUID = 1L;

    private Long expenseId;
    private String applicantUserCd;
    private Date usageDate;
    private String expenseItemCode;
    private Integer amount;
    private String description;
    private String status;

    public Long getExpenseId() {
        return expenseId;
    }

    public void setExpenseId(Long expenseId) {
        this.expenseId = expenseId;
    }

    public String getApplicantUserCd() {
        return applicantUserCd;
    }

    public void setApplicantUserCd(String applicantUserCd) {
        this.applicantUserCd = applicantUserCd;
    }

    public Date getUsageDate() {
        return usageDate;
    }

    public void setUsageDate(Date usageDate) {
        this.usageDate = usageDate;
    }

    public String getExpenseItemCode() {
        return expenseItemCode;
    }

    public void setExpenseItemCode(String expenseItemCode) {
        this.expenseItemCode = expenseItemCode;
    }

    public Integer getAmount() {
        return amount;
    }

    public void setAmount(Integer amount) {
        this.amount = amount;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public String getStatus() {
        return status;
    }

    public void setStatus(String status) {
        this.status = status;
    }
}
```

**ExpenseService.java**（サービス）

```java
package jp.co.sample.expense.domain.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import jp.co.sample.expense.domain.model.Expense;
import jp.co.sample.expense.domain.repository.ExpenseRepository;

@Service
@Transactional
public class ExpenseService {

    private final ExpenseRepository expenseRepository;

    @Autowired
    public ExpenseService(ExpenseRepository expenseRepository) {
        this.expenseRepository = expenseRepository;
    }

    // 経費精算を「申請中」で登録する
    public Expense apply(Expense expense) {
        expense.setStatus("APPLIED");
        expenseRepository.insert(expense);
        return expense;
    }
}
```

**LoginUserService.java**（ログイン中のユーザを取得する部品の窓口）

```java
package jp.co.sample.expense.domain.service;

public interface LoginUserService {

    // ログイン中のユーザのユーザコードを返す
    String getUserCd();
}
```

`interface`（インタフェース）は、「この部品は、こういうメソッドを持つ」という**約束だけ**を書いたものです。中身（実装クラス）は別に作ります。
ログイン中のユーザを取得する方法は intra-mart が用意する API を使うため、この教材ではその部分を窓口だけにしています。こうしておくと、コントローラーは製品の API を直接知らなくてよくなり、テストのときは決まったユーザコードを返す部品に差し替えられます。

**ExpenseRepository.java**（リポジトリ）と **ExpenseRepository.xml**（SQL）

```java
package jp.co.sample.expense.domain.repository;

import jp.co.sample.expense.domain.model.Expense;

public interface ExpenseRepository {

    // 経費精算を1件登録する。登録後、expenseId に採番された番号が入る
    void insert(Expense expense);
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
    "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="jp.co.sample.expense.domain.repository.ExpenseRepository">

    <insert id="insert" useGeneratedKeys="true" keyProperty="expenseId" keyColumn="expense_id">
        INSERT INTO expense (
            applicant_user_cd,
            usage_date,
            expense_item_code,
            amount,
            description,
            status
        ) VALUES (
            #{applicantUserCd},
            #{usageDate},
            #{expenseItemCode},
            #{amount},
            #{description},
            #{status}
        )
    </insert>

</mapper>
```

読み方：

- リポジトリは `interface` だけで、中身は書いていない。MyBatis が、XML の SQL を使って中身を自動で用意する
- XML の `namespace` と `id` が、インタフェースの名前とメソッド名に対応している
- `#{applicantUserCd}` は、Expense の同じ名前のフィールドの値が入る場所。値を SQL に直接つなげないので、**SQL インジェクション（入力に SQL を混ぜる攻撃）を防げる**
- `useGeneratedKeys` は、データベースが自動で振った番号（expense_id）を Expense に戻す設定

### 2.6 画面テンプレート（11:30-11:40）

**input.jsp**（入力画面）

```jsp
<%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
<h1>経費精算の申請</h1>
<form:form modelAttribute="expenseForm" action="apply" method="post">
  <div>
    <label for="usageDate">利用日</label>
    <form:input path="usageDate" type="date" />
    <form:errors path="usageDate" />
  </div>
  <div>
    <label for="expenseItemCode">費目</label>
    <form:select path="expenseItemCode">
      <form:option value="">選択してください</form:option>
      <form:option value="TRAVEL">交通費</form:option>
      <form:option value="MEETING">会議費</form:option>
      <form:option value="SUPPLIES">消耗品費</form:option>
    </form:select>
    <form:errors path="expenseItemCode" />
  </div>
  <div>
    <label for="amount">金額（円）</label>
    <form:input path="amount" />
    <form:errors path="amount" />
  </div>
  <div>
    <label for="description">内容</label>
    <form:textarea path="description" rows="3" cols="40" />
    <form:errors path="description" />
  </div>
  <button type="submit">申請する</button>
</form:form>
```

**complete.jsp**（完了画面）

```jsp
<%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<h1>経費精算の申請</h1>
<p>申請しました。申請番号：<c:out value="${expenseId}" /></p>
<a href="input">続けて申請する</a>
```

読み方：

- `<form:form modelAttribute="expenseForm" …>` で、コントローラーが用意したフォームと画面の入力欄を結び付ける
- `path="amount"` は、フォームの `amount` フィールドと対応する入力欄
- `<form:errors path="amount" />` は、`amount` にエラーがあるときだけ、エラーメッセージを表示する
- `<c:out value="${expenseId}" />` は、コントローラーが渡した値を表示する。`c:out` は、値に HTML の記号が含まれていても無害な文字に変えて表示する（**XSS＝画面に不正なスクリプトを埋め込む攻撃** を防ぐ）

> intra-mart では、画面の見た目を共通のテーマに合わせるため、intra-mart が用意する画面部品（タグやデザインの部品）を使うのが一般的です。ここでは仕組みを理解するため、Spring の標準のタグだけで書いています。

### 2.7 演習: リクエストが画面に表示されるまでの流れを図にする（11:40-12:00）

次の2つの場合について、ブラウザ・コントローラー・フォーム・サービス・リポジトリ・データベース・画面テンプレートの間のやり取りを、順番に図にしてください（Mermaid の sequenceDiagram でも、紙でもかまいません）。

1. 正しく入力して「申請する」を押した場合
2. 金額を空にして「申請する」を押した場合

<details markdown>
<summary>解答例</summary>

**1. 正しく入力した場合**

```mermaid
sequenceDiagram
  participant B as ブラウザ
  participant C as ExpenseController
  participant F as ExpenseForm
  participant L as LoginUserService
  participant S as ExpenseService
  participant R as ExpenseRepository
  participant D as データベース
  participant V as JSP
  B->>C: POST expense/apply（入力した値）
  C->>F: 入力した値を入れる・札のルールでチェック
  F-->>C: エラーなし
  C->>C: 相関チェック（利用日が未来でないか）
  C->>L: ログイン中のユーザコードは?
  L-->>C: yamada01
  C->>S: apply（Expense）
  S->>S: 状態を APPLIED にする
  S->>R: insert（Expense）
  R->>D: INSERT INTO expense …
  D-->>R: 採番した expense_id
  R-->>S: 完了
  S-->>C: 登録した Expense
  C-->>B: リダイレクト（expense/complete を開き直して）
  B->>C: GET expense/complete
  C->>V: complete.jsp を表示
  V-->>B: 完了画面の HTML（申請番号つき）
```

**2. 金額を空にした場合**

```mermaid
sequenceDiagram
  participant B as ブラウザ
  participant C as ExpenseController
  participant F as ExpenseForm
  participant V as JSP
  B->>C: POST expense/apply（金額が空）
  C->>F: 入力した値を入れる・札のルールでチェック
  F-->>C: エラーあり（amount：必須）
  C->>V: input.jsp を表示
  V-->>B: 入力画面の HTML（入力した値と、金額のエラーメッセージ）
```

**確認ポイント**

- [ ] エラーがあるときは、サービスもデータベースも呼ばれないことがわかるか
- [ ] 登録のあとにリダイレクトが入り、完了画面は GET で開き直していることが書けたか
- [ ] エラーのときに、入力した値が画面に残る（フォームが入力画面に渡される）ことがわかるか

</details>

---

## 【13:00-14:30】 セクション3: 画面に関わる共通の仕組み

画面を1つ作るたびに、「権限の確認」「入力チェック」「メッセージの表示」「ログの出力」が必要になります。これらは画面ごとに作らず、**共通の仕組みを使う**のが基本です。

| 共通の仕組み | 何を防ぐ・何をするか | どこに書く・設定するか |
|---|---|---|
| 認可 | 権限のない人が画面や処理を使うことを防ぐ | 認可の設定（テナント管理者の画面）。画面を認可の対象として登録する |
| 入力チェック | 誤ったデータの登録を防ぐ | フォームの札（単項目）、コントローラー（相関）、サービス（業務） |
| メッセージ | 利用者に、何が起きたか・何をすればよいかを伝える | メッセージのファイル（メッセージコードと文言の対応） |
| ログ | あとから「何が起きたか」を調べられるようにする | 処理の要所に、ログを出すコードを書く |

### 3.1 認可（13:00-13:25）

#15 で学んだとおり、画面の権限は「メニュー」と「画面・処理」の両方に設定します。プログラムで作った画面の場合、次の流れになります。

```mermaid
flowchart LR
  A["画面を作る<br>（コントローラーの URL）"] --> B["画面・処理を<br>認可の対象（リソース）として登録"]
  B --> C["認可の設定で<br>どのロールに許可するか決める"]
  C --> D["メニューに登録し<br>メニューにも認可を設定"]
```

- 公式の TERASOLUNA のプログラミングガイドには「認可」の章があり、作った画面を intra-mart の認可の対象にする方法が説明されています。登録の書き方（設定ファイルの名前や形式）は、バージョンのガイドで確認してください
- 認可の設定を変えるだけで「どのロールが使えるか」を変えられるように、**プログラムの中に「経理担当なら」のような判定を直接書かない**のが原則です

> **画面の中の一部だけ権限で変えたい**（例：経理担当にだけ「差し戻し理由」の欄を表示する）こともあります。その場合も、まず認可の仕組みで判定できるかを確認し、プログラムに直接ロールの名前を書くのは避けます。ロールの名前を変えたときに、プログラムまで直す必要が出るからです。

#### データの範囲の権限

認可で決まるのは「画面を使えるか」です。「**どのデータを見てよいか**」は別に考える必要があります。

| 例 | どこで制御するか |
|---|---|
| 一般社員は、自分が申請した経費だけを一覧で見られる | リポジトリの SQL で「申請者＝ログイン中のユーザ」の条件を付ける |
| 申請番号を URL に入れて、他人の申請を開こうとした | 画面を開くときに、サービスで「その申請を見てよい人か」を確認する |

> 「一覧に表示しないから大丈夫」ではありません。番号を変えて直接開こうとする操作を想定し、**データを取り出すときに必ず権限を確認**します。

### 3.2 入力チェック（13:25-13:50）

入力チェックは、3つの段階に分けて考えます。

| 段階 | 意味 | 例 | 書く場所 |
|---|---|---|---|
| 単項目チェック | 1つの項目だけで判断できる | 必須、文字数、数値の範囲、日付の形式 | フォームの札（`@NotNull`、`@Size`、`@Min`、`@Max` など） |
| 相関チェック | 2つ以上の項目や、今日の日付を使って判断する | 利用日が未来でない、開始日が終了日より前 | コントローラー（または専用のチェックの部品） |
| 業務チェック | データベースの情報や業務のルールを使って判断する | 費目がマスタに存在し、有効である。会議費は1人5,000円まで | サービス |

```mermaid
flowchart LR
  I["入力"] --> A{"単項目チェック"}
  A -- エラー --> E["入力画面に戻す<br>（エラーメッセージ）"]
  A -- OK --> B{"相関チェック"}
  B -- エラー --> E
  B -- OK --> C{"業務チェック<br>（サービス）"}
  C -- エラー --> E
  C -- OK --> D["登録"]
```

**ブラウザ側のチェックとの違い**

画面の JavaScript でも入力チェック（例：必須の欄が空なら「申請する」を押せない）ができます。これは利用者の使いやすさのためのもので、**サーバー側のチェックの代わりにはなりません**。ブラウザ側のチェックは、利用者が自由に外せるからです。サーバー側のチェックは必ず作ります。

### 3.3 メッセージ（13:50-14:05）

エラーメッセージや完了メッセージは、プログラムに文章を直接書かず、**メッセージコード**（メッセージの番号や名前）と文言の対応をファイルにまとめます。

```properties
# 入力チェックのメッセージ（例）
javax.validation.constraints.NotNull.message=入力してください。
javax.validation.constraints.Size.message={min}文字以上{max}文字以下で入力してください。
javax.validation.constraints.Min.message={value}以上の値を入力してください。
javax.validation.constraints.Max.message={value}以下の値を入力してください。

# 業務のメッセージ（例）
expense.usageDate.future=利用日に未来の日付は指定できません。
```

| よい点 | 説明 |
|---|---|
| 文言をそろえられる | 同じエラーには、どの画面でも同じ文言が出る |
| 直しやすい | 文言を変えるとき、プログラムを直さなくてよい |
| 多言語にできる | 言語ごとのファイルを用意すれば、英語の画面も作れる（国際化） |

- intra-mart では、メッセージはプラットフォームのメッセージの仕組みから取り出す設定になっています。**メッセージのファイルの置き場所と名前は、製品の決まりに従う**ので、プログラミングガイドの「国際化」の章で確認してください
- 設計書には、画面ごとに「どのメッセージを出すか」をメッセージ一覧として書きます（セクション4）

**よいメッセージの書き方**

| 悪い例 | よい例 | 理由 |
|---|---|---|
| エラーが発生しました | 金額は100万円以下で入力してください | 何をすればよいかがわかる |
| 不正な値です | 利用日に未来の日付は指定できません | どの項目の、どんな誤りかがわかる |
| SQLException: … | システムエラーが発生しました。情報システム部に連絡してください（エラー番号：E-1234） | 利用者に内部の情報を見せない。問い合わせの手がかりを出す |

### 3.4 ログ（14:05-14:30）

ログは、あとから「いつ・誰が・何をして・何が起きたか」を調べるための記録です。運用保守で障害を調べるときに、最初に見るのがログです。

| ログのレベル | 使いどころ | 例 |
|---|---|---|
| ERROR | 処理を続けられない異常 | データベースにつながらない |
| WARN | 処理は続けたが、注意が必要 | 外部サービスの応答が遅く、再実行した |
| INFO | 業務の大事な出来事 | 経費精算 No.123 を申請した（申請者：yamada01） |
| DEBUG | 開発時の調査用（本番では通常出さない） | SQL に渡した値 |

ログを出すコードの例（SLF4J という、Java でよく使われるログの部品を使った例）：

```java
package jp.co.sample.expense.domain.service;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import jp.co.sample.expense.domain.model.Expense;
import jp.co.sample.expense.domain.repository.ExpenseRepository;

@Service
@Transactional
public class ExpenseService {

    private static final Logger logger = LoggerFactory.getLogger(ExpenseService.class);

    private final ExpenseRepository expenseRepository;

    @Autowired
    public ExpenseService(ExpenseRepository expenseRepository) {
        this.expenseRepository = expenseRepository;
    }

    public Expense apply(Expense expense) {
        expense.setStatus("APPLIED");
        expenseRepository.insert(expense);
        logger.info("経費精算を申請しました。expenseId={}, applicant={}",
                expense.getExpenseId(), expense.getApplicantUserCd());
        return expense;
    }
}
```

`{}` の部分に、後ろに書いた値が順番に入ります。

> intra-mart のログの仕組み（出力先のファイル、ログの種類、設定のしかた）は、公式の TERASOLUNA のプログラミングガイドの「ログ」の章と、製品のログの仕様書で確認してください。どのログの部品を使うかも、製品の決まりに合わせます。

**ログに出してはいけないもの**

- パスワード、個人の口座番号、マイナンバーなどの個人情報
- 申請の内容そのもの（必要なら番号だけ出し、内容はデータベースで確認する）

**ログに出すべきもの**

- 申請番号、ユーザコードなど、**データを特定できる情報**（ログからデータベースのデータにたどり着けるように）
- エラーのときは、エラーの内容と、どの処理の途中だったか

#### その他の共通の仕組み

| 仕組み | 何を防ぐか | 説明 |
|---|---|---|
| エラー処理 | 予期しないエラーで、内部の情報が画面に出ること | 共通のエラー画面を表示し、詳細はログに出す |
| CSRF 対策 | 利用者が気づかないうちに、別のサイトから申請を送らされること | 画面に「合言葉（トークン）」を埋め込み、送られてきたリクエストの合言葉を確認する。共通の仕組みで行う |
| 二重送信の防止 | 「申請する」を2回押して、2件登録されること | PRG（セクション2.4）や、トークンを使った二重送信の防止 |

公式のプログラミングガイドには、これらの章（認可、ログ、国際化、エラー処理、CSRF 対策 など）があります。実務で画面を作るときは、まずガイドの該当の章を読んでから作り始めてください。

---

## 【14:30-16:00】 セクション4: 画面設計書の書き方

### 4.1 画面設計書の構成（14:30-14:45）

画面設計書は、「この画面は、何を表示し、何を入力させ、何をチェックし、ボタンを押すと何が起きるか」を決める設計書です。プログラムを作る人とテストをする人の両方が使います。

| 章 | 書くこと |
|---|---|
| 1. 画面の概要 | 画面ID、画面名、目的、使う人（ロール）、URL |
| 2. 画面レイアウト | 画面の見た目（手書き・表計算ソフト・作図ツールでよい） |
| 3. 画面項目定義 | 項目ごとの名前、種類（入力欄・選択・表示のみ）、必須、桁数、初期値、データの出どころ |
| 4. 入力チェック | 単項目・相関・業務のチェックと、エラーメッセージ |
| 5. イベント（ボタン）と画面遷移 | ボタンを押したときの処理と、次に表示する画面 |
| 6. 権限 | 誰が使えるか、データの範囲 |
| 7. メッセージ一覧 | この画面で出すメッセージのコードと文言 |

### 4.2 書き方の例：費目マスタ保守画面（14:45-15:20）

#15 の機能一覧の **F07 費目マスタ保守画面** のうち、「費目の登録画面」を例に書きます。

#### 1. 画面の概要

| 項目 | 内容 |
|---|---|
| 画面ID | EXP-M01 |
| 画面名 | 費目登録 |
| 目的 | 経費精算で使う費目（費目コード・費目名・上限金額）を登録する |
| 使う人 | 経理管理者（ROLE_ACC_MGR） |
| URL | expense/item/input（入力）、expense/item/register（登録）、expense/item/complete（完了） |

#### 2. 画面レイアウト

```text
+----------------------------------------------------+
| 費目登録                                           |
+----------------------------------------------------+
| 費目コード  [__________]  ※英大文字・数字10文字以内 |
| 費目名      [______________________]               |
| 上限金額    [________] 円  （空欄＝上限なし）       |
| 上限の単位  ( ) 1件あたり  ( ) 1人あたり           |
| 有効        [x]                                    |
|                                                    |
|                     [ 登録する ]  [ 一覧に戻る ]   |
+----------------------------------------------------+
```

#### 3. 画面項目定義

| No | 項目名 | 物理名 | 種類 | 必須 | 桁・形式 | 初期値 | 備考 |
|---|---|---|---|---|---|---|---|
| 1 | 費目コード | itemCode | 入力欄 | ○ | 英大文字・数字、10文字以内 | 空 | 登録後は変更不可 |
| 2 | 費目名 | itemName | 入力欄 | ○ | 50文字以内 | 空 | |
| 3 | 上限金額 | limitAmount | 入力欄 | — | 整数、1〜1,000,000 | 空 | 空は「上限なし」 |
| 4 | 上限の単位 | limitUnit | 選択（ラジオボタン） | 条件付き | PER_ITEM／PER_PERSON | 1件あたり | 上限金額を入れたときは必須 |
| 5 | 有効 | active | チェックボックス | — | — | チェックあり | |

#### 4. 入力チェック

| No | 種類 | 対象 | チェック内容 | メッセージ |
|---|---|---|---|---|
| C1 | 単項目 | 費目コード | 必須 | MSG-E001 |
| C2 | 単項目 | 費目コード | 英大文字・数字のみ、10文字以内 | MSG-E002 |
| C3 | 単項目 | 費目名 | 必須、50文字以内 | MSG-E001、MSG-E003 |
| C4 | 単項目 | 上限金額 | 整数、1〜1,000,000 | MSG-E004 |
| C5 | 相関 | 上限金額・上限の単位 | 上限金額を入れたときは、上限の単位が必須 | MSG-E005 |
| C6 | 業務 | 費目コード | 同じ費目コードがすでに登録されていない | MSG-E006 |

#### 5. イベントと画面遷移

| ボタン | 処理 | 成功したとき | 失敗したとき |
|---|---|---|---|
| 登録する | C1〜C6 のチェックをして、費目を登録する | 完了画面（EXP-M02）へ。完了メッセージ MSG-I001 | 入力画面に戻り、エラーメッセージを表示 |
| 一覧に戻る | 何もしない | 費目一覧（EXP-M03）へ | — |

```mermaid
flowchart LR
  L["EXP-M03<br>費目一覧"] -- 新規登録 --> I["EXP-M01<br>費目登録"]
  I -- "登録する（OK）" --> C["EXP-M02<br>登録完了"]
  I -- "登録する（エラー）" --> I
  I -- 一覧に戻る --> L
  C -- 一覧へ --> L
```

#### 6. 権限

| ロール | できること |
|---|---|
| 経理管理者 | この画面を使える |
| 上記以外 | 使えない（メニューに表示しない。URL を直接開いてもエラー画面） |

#### 7. メッセージ一覧

| コード | 種類 | 文言 |
|---|---|---|
| MSG-E001 | エラー | {0}を入力してください。 |
| MSG-E002 | エラー | {0}は英大文字と数字で、{1}文字以内で入力してください。 |
| MSG-E003 | エラー | {0}は{1}文字以内で入力してください。 |
| MSG-E004 | エラー | {0}は{1}〜{2}の範囲で入力してください。 |
| MSG-E005 | エラー | 上限金額を入力したときは、上限の単位を選択してください。 |
| MSG-E006 | エラー | 費目コード{0}はすでに登録されています。 |
| MSG-I001 | 情報 | 費目{0}を登録しました。 |

> `{0}` の部分には、項目名などが入ります。メッセージの文言を項目ごとに作らず、共通の形にしておくと数が減らせます。

### 4.3 クラス設計の書き方（15:20-15:40）

画面設計書が決まったら、それを作るためのクラス（部品）を決めます。これが**クラス設計**です。

| 列 | 書くこと |
|---|---|
| クラス名 | `ExpenseItemController` など |
| 種類 | コントローラー／フォーム／サービス／リポジトリ／データの入れ物 |
| メソッド | メソッド名 |
| 入力 | 受け取るもの |
| 出力 | 返すもの（画面の名前、データ） |
| 処理概要 | 何をするか（チェックの番号、呼ぶ部品） |

費目登録画面のクラス設計の例：

| クラス名 | 種類 | メソッド | 入力 | 出力 | 処理概要 |
|---|---|---|---|---|---|
| ExpenseItemController | コントローラー | input | — | 画面：費目登録 | 入力画面を表示する |
| ExpenseItemController | コントローラー | register | ExpenseItemForm、チェック結果 | 画面：費目登録（エラー時）／完了へのリダイレクト | C1〜C4（札）の結果を確認、C5 を行う。エラーがなければ ExpenseItemService.register を呼ぶ。C6 のエラーを受け取ったら入力画面に戻す |
| ExpenseItemController | コントローラー | complete | — | 画面：登録完了 | 完了画面を表示する |
| ExpenseItemForm | フォーム | — | — | — | 画面項目1〜5を持つ。C1〜C4 の札を付ける |
| ExpenseItemService | サービス | register | ExpenseItem | ExpenseItem | C6（重複の確認）を行い、登録する。重複していればエラーを返す |
| ExpenseItemRepository | リポジトリ | findByCode | 費目コード | ExpenseItem（なければ空） | 費目コードで1件取得する |
| ExpenseItemRepository | リポジトリ | insert | ExpenseItem | — | 1件登録する |
| ExpenseItem | データの入れ物 | — | — | — | 費目コード、費目名、上限金額、上限の単位、有効 |

> **チェックの番号（C1〜C6）を、クラス設計にも書く**のがポイントです。画面設計書のチェックが、どのクラスで実装されるかが追えるようになり、テストの漏れも防げます。

### 4.4 演習: 画面設計書の読み合わせ（15:40-16:00）

4.2 の費目登録画面の設計書を読み、次の質問に答えてください。

1. 上限金額に「0」を入力した場合、どのチェックでエラーになるか。そのとき何というメッセージが出るか
2. 一般社員が URL `expense/item/input` を直接開いたら、どうなるか
3. 費目コード「TRAVEL」がすでにある状態で、もう一度「TRAVEL」を登録しようとした。どのクラスのどのメソッドでエラーを見つけるか
4. この設計書に足りないと思うことを1つ挙げる

<details markdown>
<summary>解答例</summary>

1. C4（上限金額は1〜1,000,000）。メッセージは MSG-E004「上限金額は1〜1,000,000の範囲で入力してください。」
2. 認可の設定で許可されていないため、エラー画面が表示される（6. 権限）
3. ExpenseItemService の register（C6 の業務チェック）。中で ExpenseItemRepository の findByCode を使う
4. 例：
    - 費目コードの前後に空白が入った場合の扱い（取り除くか、エラーにするか）
    - 2人が同時に同じ費目コードを登録した場合の扱い（データベースの一意制約でも防ぐか）
    - 無効にした費目を、経費精算の画面でどう扱うか（選択肢に出さない など）
    - 登録した人・日時を記録するか（監査のため）

**確認ポイント**

- [ ] 画面設計書のチェック番号から、メッセージとクラスにたどれたか
- [ ] 「書かれていないこと」を見つける視点（空白、同時実行、関連する画面への影響）を持てたか

</details>

---

## 【16:00-18:00】 課題

### 課題1: 「経費精算の申請画面」の画面設計書を書く（70分）

#15 の機能一覧の **F01 経費精算申請画面** の画面設計書を書いてください。セクション2のサンプル（明細1行）を、次の要件に広げます。

**要件**

- ヘッダ（1申請に1つ）：申請日（自動で今日）、申請者（ログイン中のユーザ。表示のみ）、所属組織（表示のみ）、件名、合計金額（自動計算・表示のみ）
- 明細（1行以上、最大20行）：利用日、費目、金額、人数（会議費のときだけ入力）、内容
- 費目は、費目マスタ（F07）で有効なものを選択肢に出す
- 費目に上限金額がある場合、明細ごとにチェックする（1件あたり、または1人あたり）
- 利用日は未来の日付を入れられない。また、3か月より前の日付は申請できない
- ボタン：「一時保存」「申請する」「行を追加」「行を削除」
- 「申請する」を押すと、確認画面を表示し、確認画面の「申請する」でワークフローに申請する（ワークフローは #17 で設計する）

**書くもの**：1. 画面の概要、3. 画面項目定義、4. 入力チェック、5. イベントと画面遷移、6. 権限、7. メッセージ一覧（2. 画面レイアウトは簡単なものでよい）

<details markdown>
<summary>解答例</summary>

**1. 画面の概要**

| 項目 | 内容 |
|---|---|
| 画面ID | EXP-A01（入力）、EXP-A02（確認）、EXP-A03（完了） |
| 画面名 | 経費精算申請 |
| 目的 | 社員が立て替えた経費を、明細を付けて申請する |
| 使う人 | 全社員（ROLE_EMP） |
| URL | expense/apply/input、expense/apply/confirm、expense/apply/submit、expense/apply/complete |

**2. 画面レイアウト（概略）**

```text
+------------------------------------------------------------------+
| 経費精算申請                                                     |
| 申請日 2026-12-09   申請者 山田 一郎   所属 第一営業課           |
| 件名 [______________________________]                            |
+------------------------------------------------------------------+
| No | 利用日      | 費目       | 人数 | 金額    | 内容          | |
|  1 | [________]  | [会議費 v] | [_4] | [_8000] | [___________] |削除|
|  2 | [________]  | [交通費 v] | [__] | [__560] | [___________] |削除|
|                                                  [ 行を追加 ]     |
|                                     合計金額  8,560 円            |
+------------------------------------------------------------------+
|                         [ 一時保存 ]  [ 申請する ]               |
+------------------------------------------------------------------+
```

**3. 画面項目定義**

| No | 区分 | 項目名 | 物理名 | 種類 | 必須 | 桁・形式 | 初期値・出どころ |
|---|---|---|---|---|---|---|---|
| 1 | ヘッダ | 申請日 | applyDate | 表示のみ | — | yyyy-MM-dd | 今日の日付 |
| 2 | ヘッダ | 申請者 | applicantName | 表示のみ | — | — | ログイン中のユーザ |
| 3 | ヘッダ | 所属組織 | orgName | 表示のみ | — | — | ログイン中のユーザの主の所属 |
| 4 | ヘッダ | 件名 | title | 入力欄 | ○ | 100文字以内 | 空 |
| 5 | ヘッダ | 合計金額 | totalAmount | 表示のみ | — | 整数、3桁区切り | 明細の金額の合計（画面で計算して表示。登録時はサーバーで計算し直す） |
| 6 | 明細 | 行番号 | lineNo | 表示のみ | — | 1〜20 | 自動 |
| 7 | 明細 | 利用日 | usageDate | 日付入力 | ○ | yyyy-MM-dd | 空 |
| 8 | 明細 | 費目 | expenseItemCode | 選択 | ○ | — | 費目マスタの有効な費目 |
| 9 | 明細 | 人数 | personCount | 入力欄 | 条件付き | 整数、1〜99 | 空。上限の単位が「1人あたり」の費目のときだけ入力可 |
| 10 | 明細 | 金額 | amount | 入力欄 | ○ | 整数、1〜1,000,000 | 空 |
| 11 | 明細 | 内容 | description | 入力欄 | ○ | 200文字以内 | 空 |

**4. 入力チェック**

| No | 種類 | 対象 | チェック内容 | メッセージ |
|---|---|---|---|---|
| C1 | 単項目 | 件名 | 必須、100文字以内 | MSG-E001、MSG-E003 |
| C2 | 単項目 | 利用日 | 必須、日付の形式 | MSG-E001、MSG-E007 |
| C3 | 単項目 | 費目 | 必須 | MSG-E001 |
| C4 | 単項目 | 人数 | 整数、1〜99 | MSG-E004 |
| C5 | 単項目 | 金額 | 必須、整数、1〜1,000,000 | MSG-E001、MSG-E004 |
| C6 | 単項目 | 内容 | 必須、200文字以内 | MSG-E001、MSG-E003 |
| C7 | 相関 | 明細 | 明細が1行以上、20行以下 | MSG-E010 |
| C8 | 相関 | 利用日 | 今日より後でない | MSG-E011 |
| C9 | 相関 | 利用日 | 今日の3か月前の日付より前でない | MSG-E012 |
| C10 | 業務 | 費目 | 費目マスタに存在し、有効である | MSG-E013 |
| C11 | 業務 | 人数 | 上限の単位が「1人あたり」の費目では必須 | MSG-E014 |
| C12 | 業務 | 金額 | 費目の上限金額以下（1件あたり：金額 ≦ 上限、1人あたり：金額 ≦ 上限 × 人数） | MSG-E015 |

**5. イベントと画面遷移**

| 画面 | ボタン | 処理 | 成功したとき | 失敗したとき |
|---|---|---|---|---|
| EXP-A01 | 行を追加 | 明細を1行追加する（20行まで） | 同じ画面 | 20行のときはボタンを押せない |
| EXP-A01 | 行を削除 | その行を削除する | 同じ画面 | 1行しかないときは押せない |
| EXP-A01 | 一時保存 | C1〜C6 の形式のチェックだけ行い、下書きとして保存する | 同じ画面に MSG-I002 | エラーメッセージ |
| EXP-A01 | 申請する | C1〜C12 のチェック | 確認画面 EXP-A02 | 入力画面にエラーメッセージ |
| EXP-A02 | 戻る | — | 入力画面（入力した値を保持） | — |
| EXP-A02 | 申請する | C1〜C12 をもう一度チェックし、経費精算のデータを登録して、ワークフローに申請する（#17） | 完了画面 EXP-A03（申請番号を表示） | 確認画面にエラーメッセージ |

```mermaid
flowchart LR
  M["メニュー"] --> A1["EXP-A01<br>入力"]
  A1 -- 申請する（OK） --> A2["EXP-A02<br>確認"]
  A1 -- "申請する（エラー）／一時保存" --> A1
  A2 -- 戻る --> A1
  A2 -- 申請する --> A3["EXP-A03<br>完了"]
```

**6. 権限**

| ロール | できること |
|---|---|
| 一般社員（全社員） | 自分の経費精算を入力・一時保存・申請できる |
| 上記以外 | — （全社員が一般社員のロールを持つため、該当なし） |

- データの範囲：一時保存した下書きを開けるのは、作った本人だけ

**7. メッセージ一覧（追加分）**

| コード | 種類 | 文言 |
|---|---|---|
| MSG-E007 | エラー | {0}は日付の形式（例：2026-12-09）で入力してください。 |
| MSG-E010 | エラー | 明細は1行以上、20行以下で入力してください。 |
| MSG-E011 | エラー | {0}行目：利用日に未来の日付は指定できません。 |
| MSG-E012 | エラー | {0}行目：3か月より前の経費は申請できません。経理部に相談してください。 |
| MSG-E013 | エラー | {0}行目：選択した費目は現在使えません。 |
| MSG-E014 | エラー | {0}行目：この費目では人数を入力してください。 |
| MSG-E015 | エラー | {0}行目：{1}の上限（{2}円）を超えています。 |
| MSG-I002 | 情報 | 一時保存しました。 |
| MSG-I003 | 情報 | 申請しました。申請番号：{0} |

**確認ポイント**

- [ ] 合計金額を、画面の計算だけに任せず、サーバーで計算し直すことが書かれているか
- [ ] 一時保存と申請で、チェックの範囲を変えることを決められたか
- [ ] 明細のエラーメッセージに、何行目かがわかる工夫があるか
- [ ] 確認画面の「申請する」で、もう一度チェックすることが書かれているか（確認画面を表示している間に、費目が無効になることもある）

</details>

### 課題2: コントローラーとサービスのクラス設計（30分）

課題1の画面設計書をもとに、コントローラーとサービスのクラス設計を書いてください。セクション4.3の表の形で、チェックの番号（C1〜C12）がどのクラスで実装されるかがわかるようにします。

<details markdown>
<summary>解答例</summary>

| クラス名 | 種類 | メソッド | 入力 | 出力 | 処理概要 |
|---|---|---|---|---|---|
| ExpenseApplyController | コントローラー | input | — | 画面：EXP-A01 | ログイン中のユーザの名前・所属と、有効な費目の一覧を用意して入力画面を表示する |
| ExpenseApplyController | コントローラー | saveDraft | ExpenseApplyForm、チェック結果 | 画面：EXP-A01 | C1〜C6 の結果を確認し、ExpenseApplyService.saveDraft を呼ぶ |
| ExpenseApplyController | コントローラー | confirm | ExpenseApplyForm、チェック結果 | 画面：EXP-A02 または EXP-A01 | C1〜C6（札）、C7〜C9（相関）を確認し、ExpenseApplyService.check（C10〜C12）を呼ぶ。エラーがなければ確認画面 |
| ExpenseApplyController | コントローラー | back | ExpenseApplyForm | 画面：EXP-A01 | 入力した値を保ったまま入力画面に戻す |
| ExpenseApplyController | コントローラー | submit | ExpenseApplyForm、チェック結果 | 完了へのリダイレクト または 画面：EXP-A02 | confirm と同じチェックをもう一度行い、ExpenseApplyService.apply を呼ぶ |
| ExpenseApplyController | コントローラー | complete | — | 画面：EXP-A03 | 申請番号を表示する |
| ExpenseApplyForm | フォーム | — | — | — | ヘッダの項目と、明細（ExpenseLineForm）のリスト。C1、C7 の札 |
| ExpenseLineForm | フォーム | — | — | — | 明細1行の項目。C2〜C6 の札 |
| ExpenseApplyService | サービス | check | Expense（明細つき） | エラーの一覧 | C10〜C12 を行う。ExpenseItemRepository で費目を取得する |
| ExpenseApplyService | サービス | saveDraft | Expense | Expense | 状態「下書き」で登録・更新する |
| ExpenseApplyService | サービス | apply | Expense | Expense（申請番号つき） | check を行い、合計金額を計算し直し、状態「申請中」で登録する。そのあとワークフローの申請を行う（IM-Workflow の仕組みを使う。#17）。全体を1つのトランザクションにする |
| ExpenseRepository | リポジトリ | insert／update | Expense | — | 経費精算のヘッダを登録・更新する |
| ExpenseLineRepository | リポジトリ | insertAll／deleteByExpenseId | 明細のリスト、申請番号 | — | 明細を登録する。更新のときは一度削除して登録し直す |
| ExpenseItemRepository | リポジトリ | findActiveAll／findByCode | —／費目コード | 費目の一覧／1件 | 有効な費目を取得する |

**確認ポイント**

- [ ] C1〜C12 のすべてが、どこかのクラスに割り当てられているか
- [ ] 業務チェック（C10〜C12）がサービスにあり、画面からも他の処理からも同じチェックが使えるか
- [ ] 申請（データの登録とワークフローの申請）を1つのトランザクションにする、と書けたか（片方だけ成功するとデータが食い違う）

</details>

### 課題3: 振り返り（20分）

次の3つを書いてください。

1. コントローラー・サービス・リポジトリ・画面テンプレートの役割を、それぞれ1行で説明する
2. 単項目チェック・相関チェック・業務チェックの違いを、例を挙げて説明する
3. 画面設計書を書いていて、決められなかったこと（お客様に確認したいこと）

---

## 実務でどう使われるか

| よくある作業 | この回の内容との関係 |
|---|---|
| アドオン開発 | 画面設計書とクラス設計をもとに、コントローラー・フォーム・サービス・リポジトリ・JSP を作る。共通の仕組み（認可、メッセージ、ログ）を使う |
| 改修 | 「チェックを1つ足したい」という依頼で、そのチェックが単項目・相関・業務のどれかを判断し、直す場所（フォーム・コントローラー・サービス）を決める |
| テスト | 画面設計書の入力チェックの表から、テストケース（正しい値、境界の値、誤った値）を作る。権限の表から、使える人・使えない人のテストを作る |
| 運用保守 | 「申請できない」という問い合わせで、表示されたメッセージのコードから原因のチェックを特定する。ログから申請番号とユーザコードをたどって調べる |
| コードを読む | 保守を引き継いだとき、URL からコントローラーを探し、サービス、リポジトリ、SQL の順にたどって処理を理解する |

## スキルシートに書ける表現の例

> 研修で学んだ内容と、実務で経験した内容は区別して書きます。

- Spring MVC（TERASOLUNA Server Framework for Java）の構成（コントローラー・サービス・リポジトリ・JSP）と、intra-mart Accel Platform 上での画面開発の流れを理解（研修）
- 入力チェック（単項目・相関・業務）、認可、メッセージ、ログなど、画面の共通の仕組みの設計を理解（研修）
- 経費精算申請画面（明細つき）の画面設計書（項目定義・入力チェック・画面遷移・権限・メッセージ）の作成（研修での演習）
- 画面設計書に対応するクラス設計の作成（研修での演習）

---

## 今回のまとめ

### 学習した内容

#### 構成編
- リクエストとレスポンス、GET と POST
- コントローラー・フォーム・サービス・リポジトリ・画面テンプレートの役割分担
- アノテーション（札）と DI（部品を自動で用意して渡す）
- intra-mart の上で動くときの違い（ルーティング、JSP とテーマ、MyBatis、共通の仕組み）

#### 共通の仕組み編
- 認可（画面・処理の登録と設定）と、データの範囲の権限
- 入力チェックの3つの段階（単項目・相関・業務）と、サーバー側のチェックが必須な理由
- メッセージ（メッセージコードと文言、国際化）
- ログ（レベル、出すもの・出してはいけないもの）、エラー処理、CSRF 対策、二重送信の防止

#### 設計編
- 画面設計書の構成（概要、レイアウト、項目定義、入力チェック、イベントと画面遷移、権限、メッセージ）
- クラス設計と、チェック番号でのつながり

### 重要なポイント

1. **役割ごとに部品を分ける** — 業務のルールはサービス、データベースの操作はリポジトリ、見た目は JSP
2. **入力チェックはサーバーで必ず行う** — ブラウザ側のチェックは使いやすさのためのもの
3. **登録のあとはリダイレクト** — 再読み込みで二重に登録されないようにする
4. **画面の権限と、データの範囲の権限は別** — 一覧に出さないだけでは不十分
5. **設計書の番号でつなぐ** — チェック番号・メッセージコードで、設計書・コード・テストをたどれるようにする

### 初心者がつまずきやすいポイント

| つまずきポイント | 結論 |
|---|---|
| どのファイルから読めばよいかわからない | URL → コントローラー → サービス → リポジトリ → SQL の順にたどる。画面は、コントローラーが返す名前から JSP を探す |
| アノテーションの意味がわからない | 「フレームワークへの札」と考える。札の一覧（セクション1.3）を見ながら読む |
| チェックをどこに書くか迷う | 1つの項目だけで決まる→フォーム、複数の項目や今日の日付→コントローラー、データベースやマスタが必要→サービス |
| サービスに画面のことを書いてしまう | サービスは画面を知らない。画面の名前を返したり、画面の文言を組み立てたりしない |
| メッセージをプログラムに直接書いてしまう | メッセージコードを使い、文言はファイルにまとめる |
| intra-mart 独自の API の名前がわからない | バージョンに合った公式のプログラミングガイドで確認する。わからないものを推測で書かない |

### 次回の予告

次回（#17）は、今回設計した経費精算の申請を、**ワークフロー**につなぎます。

- ワークフローの基本（申請、承認、差戻し、引戻し、代理、合議）
- 承認ルートの決め方（組織・役職・金額による分岐）
- IM-Workflow の構成（フロー定義、ルート、ノード）
- 承認のときに独自の処理を動かす仕組み（ユーザプログラム）
- ワークフロー定義書とテストケースの書き方

この章の最後に、3回分の設計書がそろいます。
