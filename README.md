# TechXDevHub 研修教材テンプレート

TechXDevHub の研修コース（GitHub Pages で公開する教材サイト）を作るためのテンプレートです。
見た目・ビルド・デプロイの設定は [フルスタックエンジニア研修](https://techxdevhub.github.io/engineer-lessons/) と共通です。

---

## このテンプレートから新しいコースを作る

1. GitHub でこのリポジトリを開き、**Use this template → Create a new repository** を選ぶ
   - Owner: `TechXDevHub` / Repository name: `〇〇-lessons` / 公開範囲: Public
2. 作成したリポジトリを clone し、`TODO` と書かれた箇所を書き換える
   - `mkdocs.yml` の `site_name` / `site_description` / `site_url` / `repo_url` / `repo_name` / `nav`
   - `docs/index.md`（研修スケジュール）
   - この `README.md`（コース用の内容に書き換える）
3. **Settings → Pages → Build and deployment の Source を「GitHub Actions」に変更する**
   （既定の「Deploy from a branch」のままだとワークフローが失敗します。この設定はテンプレートから引き継がれないため、リポジトリごとに必要です）
4. `main` ブランチに push すると、GitHub Actions がサイトをビルドして公開します（所要 1〜2分）

公開URLは `https://techxdevhub.github.io/〇〇-lessons/` になります。

---

## リポジトリ構成

```
〇〇-lessons/
├── docs/                         教材本体（ここが公開されます）
│   ├── index.md                  研修スケジュール（サイトのトップページ）
│   ├── stylesheets/extra.css     共通CSS（確認日・参考・ハンズオンの囲み）
│   └── NN_chapter/               章ごとのフォルダ
├── templates/
│   └── lesson_template.md        1回分の教材の雛形（公開されません）
├── mkdocs.yml                    サイト設定（メニュー・テーマ）
├── requirements.txt              ビルドに必要なパッケージ
└── .github/workflows/deploy.yml  push時に自動デプロイする設定
```

---

## 教材の書き方

- **1教材＝1回（1日）**：講義6時間＋課題2時間＝8時間。全20回（平日20日）
- 新しい回を書くときは `templates/lesson_template.md` をコピーして使う
- ページを追加したら **`mkdocs.yml` の `nav:` にも1行追加する**
- 教材どうしのリンクは **ファイルへの相対パス** で書く（例：`[#2](../01_chapter/02_Title.md)`）

### 使える囲み（共通CSS）

```markdown
!!! env "使用する環境（確認日：2026-12-09）"
    無料環境の条件と公式の登録ページへのリンク

!!! handson "ハンズオン：〇〇を作る"
    1. 番号付きの手順

!!! paid "参考：〇〇（有料の機能）"
    有料の機能は紹介のみ。ハンズオンには入れない
```

図は Mermaid で書けます（` ```mermaid ` のコードブロック）。

---

## ローカルでプレビューする

```bash
# 1. 仮想環境を作って有効化する（初回のみ）
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 2. 必要なパッケージを入れる（初回のみ）
pip install -r requirements.txt

# 3. プレビューサーバーを起動する
mkdocs serve
```

http://127.0.0.1:8000 を開きます。Markdownを保存すると自動で再読み込みされます。

### 公開前にリンク切れをチェックする

```bash
mkdocs build --strict
```

リンク切れや設定ミスがあるとエラーで停止します。GitHub Actions でも同じチェックが走ります。

---

## 公開範囲について

| 対象 | 公開範囲 |
|---|---|
| リポジトリ（Markdown・コミット履歴） | Public |
| 公開サイト（GitHub Pages） | インターネットに公開 |

社外に出せない情報（顧客名・社内URL・認証情報など）は書かないでください。
