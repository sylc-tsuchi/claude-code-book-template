# claude-code-book-template

Claude Code を GitHub 上で活用するためのテンプレートリポジトリです。`@claude` メンションによる Issue / PR の自動対応、PR の自動コードレビュー、Issue の自動ラベル付けを GitHub Actions で実現し、Dev Container による開発環境も同梱しています。

## 主な機能

- **`@claude` メンション対応** — Issue・PR のコメントや本文で `@claude` と呼びかけると、Claude が回答・コード変更・PR 作成を行います。
- **PR 自動コードレビュー** — PR の作成・更新時に Claude がレビューし、インラインコメントを投稿します。
- **Issue 自動トリアージ** — Issue 作成時に Claude が内容を分析し、適切なラベルを付与します。
- **Dev Container** — Node.js と GitHub CLI を含む開発環境をすぐに構築できます。

## ディレクトリ構成

```
.
├── .claude/
│   └── commands/
│       └── label-issue.md        # Issue ラベル付け用のカスタムスラッシュコマンド
├── .devcontainer/
│   ├── devcontainer.json         # Dev Container 設定 (Debian bookworm + Node + GitHub CLI)
│   └── post_create.sh            # 作成後に Playwright (chromium) の依存をインストール
├── .github/
│   └── workflows/
│       ├── claude.yml            # Claude Code (@claude 対応)
│       ├── claude-code-review.yml# PR 自動コードレビュー
│       └── issue-triage.yml      # Issue 自動ラベル付け
├── docs/
│   └── github-workflows.md       # ワークフローの詳細ドキュメント
├── LICENSE                       # MIT License
└── README.md
```

## GitHub Actions ワークフロー

いずれも [`anthropics/claude-code-action@v1`](https://github.com/anthropics/claude-code-action) を利用しています。

| ファイル | 名前 | トリガー | 内容 |
| --- | --- | --- | --- |
| `claude.yml` | Claude Code | Issue / PR のコメント・レビュー、Issue の opened / assigned に `@claude` を含む場合 | 指示に従い回答・実装を行う |
| `claude-code-review.yml` | Claude Code Review | PR の opened / synchronize / ready_for_review / reopened | `code-review` プラグインで自動レビュー |
| `issue-triage.yml` | Claude Issue Triage | Issue の opened | `/label-issue` コマンドでラベルを付与 |

詳細は [docs/github-workflows.md](docs/github-workflows.md) を参照してください。

## セットアップ

1. このリポジトリをテンプレートとして利用、またはフォークします。
2. **Settings > Secrets and variables > Actions** に `CLAUDE_CODE_OAUTH_TOKEN` を登録します。
3. リポジトリに [Claude GitHub App](https://github.com/apps/claude) をインストールします。
4. Issue や PR で `@claude` とメンションして動作を確認します。

## Dev Container

VS Code や GitHub Codespaces でリポジトリを開くと、`.devcontainer/devcontainer.json` に基づき環境が構築されます。作成後に `post_create.sh` が実行され、Playwright (chromium) の依存パッケージがインストールされます。

## 注意事項

- Claude (GitHub App) は `.github/workflows` 配下のファイルを変更できません。
- `issue-triage.yml` のコメントにある `scripts/edit-issue-labels.sh` は本リポジトリには含まれておらず、現状の `label-issue.md` は `gh` コマンドを直接利用します。

## ライセンス

[MIT License](LICENSE)
