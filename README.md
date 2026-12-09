# SaaS・業務パッケージ開発コース 教材

業務知識・SAP・Salesforce・ServiceNow・intra-mart・kintone を **全20回＋総合演習3回** で学ぶ研修教材です。
教材は **実施順ではなく章（トピック）単位** で管理しており、`docs/` 配下にあります。

**公開サイト:** <https://techxdevhub.github.io/saas-lessons/>

このリポジトリは [lessons-template](https://github.com/TechXDevHub/lessons-template) から作成しています。
見た目・ビルド・デプロイの設定は [フルスタックエンジニア研修](https://techxdevhub.github.io/engineer-lessons/) と共通です。

---

## リポジトリ構成

```
saas-lessons/
├── docs/                         教材本体（ここが公開されます）
│   ├── index.md                  研修スケジュール（サイトのトップページ）
│   ├── stylesheets/extra.css     共通CSS（確認日・参考・ハンズオンの囲み）
│   ├── 01_introduction/          導入（#1）
│   ├── 02_sap/                   SAP（#2〜#7）
│   ├── 03_salesforce/            Salesforce（#8〜#11）
│   ├── 04_servicenow/            ServiceNow（#12〜#14）
│   ├── 05_intra-mart/            intra-mart（#15〜#17）
│   ├── 06_kintone/               kintone（#18〜#20）
│   └── 07_integration/           総合演習（#21〜#23）
├── planning/curriculum.md        詳細カリキュラム（公開されません）
├── templates/lesson_template.md  1回分の教材の雛形（公開されません）
├── mkdocs.yml                    サイト設定（メニュー・テーマ）
├── requirements.txt              ビルドに必要なパッケージ
└── .github/workflows/deploy.yml  push時に自動デプロイする設定
```

---

## 更新のしかた

`main` ブランチに push すると、GitHub Actions が自動でサイトをビルドし直して公開します（所要 1〜2分）。
デプロイの成否は **Actions** タブで確認できます。

> **リンク切れがあるとデプロイは中止されます**（`mkdocs build --strict`）。

<details>
<summary>初回のセットアップ（リポジトリ作成時に1回だけ）</summary>

**Settings → Pages → Build and deployment の Source を「GitHub Actions」に変更する**
（既定の「Deploy from a branch」のままだとワークフローが失敗します）

</details>

---

## ローカルでプレビューする

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve                     # → http://127.0.0.1:8000
```

公開前のリンク切れチェック：

```bash
mkdocs build --strict
```

---

## 教材を追加・変更するときは

| やりたいこと | 操作 |
|---|---|
| 内容を直す | `docs/` 配下の `.md` を編集して push するだけ |
| **ページを追加する** | `templates/lesson_template.md` をコピーして書き、**`mkdocs.yml` の `nav:` にも1行追加する** |
| メニューの並び順・名前を変える | `mkdocs.yml` の `nav:` を編集 |

### 書き方のルール

- 日本語で書く。対象は実務経験の浅いエンジニア
- 使う環境は無料のものだけ。有料の機能は `!!! paid` で紹介するだけにし、ハンズオンに入れない
- 各章の冒頭に **確認日** と公式の登録ページへのリンクを書く（`!!! env`）
- 公式ドキュメントの文章・画像を転載しない。手順は自分の言葉で書き、公式ページへのリンクで補う
- 教材どうしのリンクは **ファイルへの相対パス** で書く

---

## 公開範囲について

| 対象 | 公開範囲 |
|---|---|
| リポジトリ（Markdown・コミット履歴） | Public |
| 公開サイト（GitHub Pages） | インターネットに公開 |

社外に出せない情報（顧客名・社内URL・認証情報など）は書かないでください。
