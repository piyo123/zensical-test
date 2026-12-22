# Zensical 導入ガイド — GitHub Pages による技術ドキュメント公開

<sub>Created: 2026-12-22 · Last updated: 2026-12-22</sub>

## 00. Overview

### 00-1. 目的

長い README.md を複数の Markdown に分け、HTML を直接管理せずに、階層構造を持つ技術ドキュメントサイトとして GitHub Pages に公開する。README.md はリポジトリの概要とドキュメントへの入口とし、詳細な内容は `docs/` を唯一の原本（Single Source of Truth）として管理する。

Zensical は Material for MkDocs の開発チームによる静的サイトジェネレーター（Static Site Generator）。現時点で Material for MkDocs はメンテナンスモードにあり、終了予定日は 2027-05-05。新規構築にはその後継である Zensical を利用する。  

今回使用したのは Version: 0.1.7 である。

```bash
(.venv-docs) PS C:\zensical-test> python -m pip show zensical
Name: zensical
Version: 0.1.7
Summary: A modern static site generator built by the creators of Material for MkDocs
Home-page: https://github.com/zensical/zensical
Author:
Author-email: Zensical <contributors@zensical.org>
License-Expression: MIT
Location: C:\KazumaPublic\zensical-test\.venv-docs\Lib\site-packages
Requires: click, jinja2, markdown, pathspec, pygments, pymdown-extensions, pyyaml, tomli, zensical-ui
Required-by:
```

### 00-2. 全体構成

```mermaid
flowchart LR
    A[Markdown を編集] --> B[Git commit / push]
    B --> C[GitHub Actions]
    C --> D[Zensical build]
    D --> E[Pages artifact]
    E --> F[GitHub Pages]
```

| コンポーネント | 役割 |
| --- | --- |
| Markdown | ドキュメントの原本 |
| Zensical | Markdown から HTML・CSS・JavaScript を生成 |
| GitHub Actions | ビルドとデプロイを自動化 |
| GitHub Pages | 静的サイトを公開 |
| README.md | 概要と公開サイトへのリンク |

公開先で Python サーバーを実行する必要はない。

### 00-3. 検証結果

2026-12-22 に検証用リポジトリ [piyo123/zensical-test](https://github.com/piyo123/zensical-test) でビルドおよびデプロイに成功し、階層ナビゲーション、パンくず、ページ間リンク、見出し名の統一を確認した。公開サイトは [Zensical Test](https://piyo123.github.io/zensical-test/)。

サンプル Markdown は本リポジトリの [docs/](docs/) に保存している。Mermaid やコード例も含む。以下の手順は新規の検証用リポジトリのルートで実行する想定。

## 01. 準備

### 01-1. 前提条件

- Windows / PowerShell、Python、Git、GitHub アカウント
- GitHub Pages が利用できるリポジトリ
- GitHub Free では公開リポジトリが必要。プライベートリポジトリでの利用は契約プランによる。
- GitHub Pages の公開範囲は元リポジトリの非公開設定と必ずしも同じではない。API キー、認証情報、内部ログなどを公開しない。

### 01-2. 仮想環境とインストール

アプリケーション本体の Python 環境とは分離する。

```powershell
python -m venv .venv-docs
.\.venv-docs\Scripts\Activate.ps1
python -m pip install zensical
python -m pip show zensical
```

### 01-3. プロジェクトの初期化

新しいリポジトリのルートで実行する。

```powershell
zensical new .
```

`zensical new` は既存ファイルを上書きしない。`zensical.toml` が既に存在する場合にはエラーになるため、初期化は一度だけ行う。生成される `docs/markdown.md` はサンプルページなので、不要であれば削除する。

最終的な構成例：

```text
zensical-test/
├── README.md
├── .gitignore
├── zensical.toml
├── .github/
│   └── workflows/
│       └── docs.yml
└── docs/
    ├── index.md
    ├── overview.md
    ├── getting-started/
    │   ├── index.md
    │   ├── environment.md
    │   └── basic-usage.md
    ├── agent-basics/
    │   ├── index.md
    │   ├── architecture.md
    │   └── tool-calling/
    │       ├── index.md
    │       └── sequence.md
    └── references.md
```

`.gitignore` に以下を追記する。

```gitignore
.venv-docs/
site/
```

## 02. Zensical の設定

### 02-1. サイト名と公開 URL

自動生成された `zensical.toml` を編集する。以下は検証用サイトの実際の URL。

```toml
[project]
site_name = "Zensical Test"
site_url = "https://piyo123.github.io/zensical-test/"
```

別のリポジトリでは実際に公開する URL に置き換える。サンプルのプレースホルダーを URL にそのまま残さないこと。

> **重要:** `[project]`、`[project.theme]`、`nav`、`features` 等を新たに重複定義しない。既存のセクション・キーを編集する。

### 02-2. ナビゲーション構造

`[project]` 内の既存の `nav` を以下のように置換する。パスは `docs/` を起点とした相対パス。

```toml
nav = [
    { "Home" = "index.md" },
    { "00. Overview" = "overview.md" },
    { "01. Getting Started" = [
        "getting-started/index.md",
        "getting-started/environment.md",
        "getting-started/basic-usage.md",
    ] },
    { "02. AI Agent Basics" = [
        "agent-basics/index.md",
        "agent-basics/architecture.md",
        { "02-2. Tool Calling" = [
            "agent-basics/tool-calling/index.md",
            "agent-basics/tool-calling/sequence.md",
        ] },
    ] },
    { "03. References" = "references.md" },
]
```

```text
Home
00. Overview
01. Getting Started
    01-1. 検証環境
    01-2. 基本操作
02. AI Agent Basics
    02-1. アーキテクチャ
    02-2. Tool Calling
        02-2-1. 実行フロー
03. References
```

### 02-3. テーマと機能

既存の `[project.theme]` 内の `features` を編集する。下記は関連項目だけの例であり、生成済みのその他の機能設定は必要に応じて残す。

```toml
[project.theme]
features = [
    "navigation.expand",
    "navigation.footer",
    "navigation.indexes",
    "navigation.path",
    "navigation.top",
    "navigation.tracking",
    "search.highlight",
    "toc.follow",
    # "navigation.sections",
    # "navigation.instant",
    # "navigation.instant.prefetch",
]
```

| 機能 | 意味 |
| --- | --- |
| `navigation.expand` | ツリーを初期状態で展開 |
| `navigation.indexes` | セクション先頭の index.md を親ノードのリンクとして利用 |
| `navigation.path` | パンくずリスト |
| `navigation.footer` | 前後のページへのリンク |
| `navigation.top` | ページ上部へ戻るボタン |
| `navigation.tracking` | スクロールに対応して URL のアンカーを更新 |
| `toc.follow` | ページ内目次のアクティブな見出しに追従 |
| `search.highlight` | 検索結果の強調表示 |
| `navigation.sections` | 最上位階層をグループ表示する。ツリー表示では無効化 |
| `navigation.instant` | ページ全体を再読み込みせず内部リンクを切り替える |
| `navigation.instant.prefetch` | 内部リンクにカーソルを重ねた際に先読みする実験的機能 |

今回の最終検証時には Instant Navigation と Prefetch を無効にした。表示不整合がこれらの機能に起因していたとは断定できない。

### 02-4. Home と Overview の分離

Zensicalでは、`docs/index.md` がサイト全体のホームページとして扱われ、パンくずリストの起点となる。

このファイルを `00. Overview` として使用すると、`00. Overview`、`01. Getting Started`、`02. AI Agent Basics` が同じ階層にあるにもかかわらず、他の章が `00. Overview` の配下にあるように表示されてしまう。

**変更前のパンくずリスト**

```text
00. Overview > 01. Getting Started
```

そこで、サイト全体のホームページと第0章の概要ページを別々のMarkdownファイルとして管理する。

| ファイル | 役割 |
| --- | --- |
| `docs/index.md` | Home：サイト全体の入口 |
| `docs/overview.md` | 00. Overview：ドキュメントの概要 |

**変更後のパンくずリスト**

```text
Home > 01. Getting Started
```

これにより、ナビゲーションの階層構造とパンくずリストの意味が一致し、ドキュメント全体における現在の位置を正しく把握できる。

### 02-5. 見出し・リンク名の統一

`nav` に名称を明示すると、その名称がサイドバーに表示される。省略した場合は Markdown からタイトルが取得されるため、最上位見出し（H1）を一致させる。

例：`agent-basics/tool-calling/index.md` の H1 は以下の通り。

```markdown
# 02-2. Tool Calling

## ツールの役割

## コード例
```

章番号はページの階層に付与し、同一番号が別ページの見出しに重複しないようにする。ページ間のリンク名もページタイトルに合わせ、リンク先は Markdown への相対パスとする。

### 02-6. Mermaid

生成済みの設定に Mermaid のカスタムフェンスがあることを確認する。

```toml
[project.markdown_extensions]
pymdownx.superfences.custom_fences = [
    { name = "mermaid", class = "mermaid", format = "pymdownx.superfences.fence_code_format" },
]
```

既にこのキーが存在する場合は追記不要。Mermaid のコードフェンスを使えばフローチャートやシーケンス図を Markdown に直接記述できる。

## 03. ローカルでの確認

```powershell
zensical serve
```

ブラウザで [http://localhost:8000](http://localhost:8000) を開き、左側のナビゲーション、右側の目次、パンくず、リンク、コード、Mermaid を確認する。

公開前に静的ファイルの生成を確認する。

```powershell
zensical build --clean
```

生成物は `site/` に出力される。設定ファイルのエラーやリンク警告がないか確認する。

## 04. GitHub Pages と GitHub Actions

### 04-1. Pages の有効化

GitHub リポジトリの **Settings → Pages → Build and deployment → Source** で **GitHub Actions** を選択する。

Next.js、Jekyll、Static HTML 等の Configure ボタンが表示されても選択する必要はない。Zensical が生成したワークフローを利用する。

### 04-2. docs.yml

`zensical new` で生成された `.github/workflows/docs.yml` は、リポジトリのルートでビルドする場合そのまま利用できる。

今回の実行で使用した設定に、任意の手動実行（`workflow_dispatch`）を加えた例：

```yaml
name: Documentation
on:
  push:
    branches:
      - master
      - main
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/configure-pages@v6
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v6
        with:
          python-version: 3.x
      - run: pip install zensical
      - run: zensical build --clean
      - uses: actions/upload-pages-artifact@v5
        with:
          path: site
      - uses: actions/deploy-pages@v5
        id: deployment
```

| ステップ | 処理 |
| --- | --- |
| configure-pages | Pages の設定を取得 |
| checkout | リポジトリをチェックアウト |
| setup-python | Python を用意 |
| pip install | Zensical をインストール |
| zensical build | 静的サイトをビルド |
| upload-pages-artifact | site/ を artifact にまとめる |
| deploy-pages | Pages に公開 |

| 権限 | 用途 |
| --- | --- |
| contents: read | リポジトリの読み取り |
| pages: write | Pages へのデプロイ |
| id-token: write | OIDC トークンの取得 |

GitHub が提供する `GITHUB_TOKEN` と OIDC を利用するため、個別の PAT は不要。安定した再現性が必要な本番環境では、動作確認後に Python と Zensical のバージョンを固定することを検討する。上記は検証で使用した生成時設定のため、固定していない。

### 04-3. 初回公開

```powershell
git add docs/ zensical.toml .github/workflows/docs.yml .gitignore
git commit -m "Add documentation site with Zensical"
git push origin main
```

GitHub の **Actions** タブで Documentation ワークフローの結果を確認する。成功すればデプロイ結果や **Settings → Pages** に公開 URL が表示される。

以降は Markdown の編集、commit、push により自動的に更新される。手動トリガーを追加している場合は **Actions → Documentation → Run workflow** でも実行できる。

## 05. トラブルシューティング

今回の検証で実際に遭遇した問題と対応を整理する。

| 現象 | 原因・確認事項 | 対応 |
| --- | --- | --- |
| TOMLDecodeError: Cannot overwrite a value | nav が二重定義されていた | 古い nav を削除し、1つに統合 |
| base URL is a valid IRI: ParseError / UnexpectedChar | site_url にリポジトリ名のプレースホルダーが残っていた | 正しい公開 URL に置換 |
| Warning: page does not exist | URL 解析エラーに伴うページ生成失敗の可能性もある | URL 修正後に再ビルドし、残る場合はファイル配置と相対パスを確認 |
| No artifacts named "github-pages" were found | ビルドおよびアップロードは成功しており、後から API で artifact の存在を確認できた。正確な原因は未確定 | 失敗した実行から Re-run jobs → Re-run all jobs。今回の検証では再実行で解消 |
| DEP0040: punycode is deprecated | Node.js による非推奨警告 | 単独では今回のデプロイ失敗の直接原因ではない |
| ナビゲーションの階層が分かりにくい | navigation.sections が有効 | 無効にしてツリー表示。navigation.expand を有効化 |
| パンくずが 00. Overview > 01. になる | ルート index.md を 00. Overview としていた | Home と overview.md を分離 |
| ページ遷移で古いナビゲーションが表示される | 配信・ブラウザキャッシュの可能性（未確定） | 強制再読み込み（Ctrl+F5）、プライベートウィンドウ、公開先の再確認。必要なら Instant Navigation を一時無効化 |
| サイドメニューと本文タイトルの表記が違う | nav と Markdown の H1 が不一致 | 章番号・名称・リンク名を同じ規則に統一 |

## 06. README.md の例

```markdown
# Learning Microsoft Agent Framework

<sub>Created: 2026-12-22 · Last updated: 2026-12-22</sub>

Microsoft Agent Framework の機能をサンプルコードを通じて学ぶためのリポジトリです。

## Documentation

詳細な解説、アーキテクチャ図、シーケンス図、実装のポイント、
検証結果は、以下のドキュメントをご参照ください。

[Learning Microsoft Agent Framework](https://piyo123.github.io/zensical-test/)
```

上記リンクは検証サイトの例。本番のリポジトリでは実際の公開 URL に置き換える。

## 参考 URL

- [Zensical – Get started](https://zensical.org/docs/get-started/)
- [Zensical – New project](https://zensical.org/docs/usage/new/)
- [Zensical – Create your site](https://zensical.org/docs/create-your-site/)
- [Zensical – Publish your site](https://zensical.org/docs/publish-your-site/)
- [Zensical – Navigation](https://zensical.org/docs/setup/navigation/)
- [Zensical – Homepage resolution](https://zensical.org/docs/setup/navigation/#homepage-resolution)
- [Zensical – Diagrams](https://zensical.org/docs/authoring/diagrams/)
- [Material for MkDocs – Changelog](https://squidfunk.github.io/mkdocs-material/changelog/)
- [GitHub Docs – Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub Docs – Re-running workflows and jobs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)
- [GitHub – actions/deploy-pages](https://github.com/actions/deploy-pages)
- [TOML Specification](https://toml.io/en/v1.1.0)
