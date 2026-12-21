# claude-code-book-template

Claude Code を GitHub 上で活用するためのテンプレートリポジトリです。`@claude` メンションによる自動作業、PR の自動コードレビュー、Issue の自動ラベル付けを GitHub Actions で実現します。開発コンテナ(Dev Container)の設定も含まれています。

## 主な機能

| 機能 | 説明 | 定義ファイル |
| --- | --- | --- |
| Claude Code | Issue / PR のコメントや本文で `@claude` とメンションすると、回答・コード変更・PR 作成を行う | `.github/workflows/claude.yml` |
| Claude Code Review | PR の作成・更新時に自動でコードレビューを行い、インラインコメントを投稿する | `.github/workflows/claude-code-review.yml` |
| Claude Issue Triage | Issue 作成時に、リポジトリのラベル一覧から適切なラベルを自動で付与する | `.github/workflows/issue-triage.yml` |

いずれも [`anthropics/claude-code-action@v1`](https://github.com/anthropics/claude-code-action) を利用しています。

## ディレクトリ構成

```
.
├── .claude/
│   └── commands/
│       └── label-issue.md      # Issue ラベル付け用のカスタムスラッシュコマンド
├── .devcontainer/
│   ├── devcontainer.json       # Dev Container 設定(Node.js / GitHub CLI)
│   └── post_create.sh          # 作成後に Playwright (chromium) の依存関係をインストール
├── .github/
│   └── workflows/              # GitHub Actions ワークフロー
├── docs/
│   └── github-workflows.md     # ワークフローの詳細ドキュメント
├── LICENSE                     # MIT License
└── README.md
```

## セットアップ

1. このリポジトリをテンプレートとして利用、またはフォークします。
2. [Claude Code GitHub App](https://github.com/apps/claude) をリポジトリにインストールします。
3. `Settings > Secrets and variables > Actions` に、シークレット `CLAUDE_CODE_OAUTH_TOKEN` を登録します。

## 使い方

- **作業を依頼する**: Issue や PR のコメントに `@claude <依頼内容>` と記述します。
- **コードレビュー**: PR を作成・更新すると自動でレビューコメントが付きます。
- **ラベル付け**: Issue を作成すると自動でラベルが付与されます(コメントは投稿されません)。

## 開発環境

Dev Container(`mcr.microsoft.com/devcontainers/base:bookworm`)に Node.js と GitHub CLI が含まれます。コンテナ作成後、`post_create.sh` により Playwright 用の chromium 依存関係がインストールされます。

## 注意事項

- Claude(GitHub App)は `.github/workflows` 配下のファイルを変更できません。
- ワークフローの詳細は [docs/github-workflows.md](docs/github-workflows.md) を参照してください。

## ライセンス

[MIT License](LICENSE)
