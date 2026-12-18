# GitHub Workflows ドキュメント

`.github/workflows` 以下に定義されているワークフローの説明です。

| ファイル | ワークフロー名 | 目的 |
| --- | --- | --- |
| `claude.yml` | Claude Code | `@claude` メンションに応答して Issue / PR の作業を行う |
| `claude-code-review.yml` | Claude Code Review | PR に対して自動でコードレビューを行う |

どちらも [`anthropics/claude-code-action@v1`](https://github.com/anthropics/claude-code-action) を利用しており、
リポジトリシークレット `CLAUDE_CODE_OAUTH_TOKEN` が必要です。

---

## 1. Claude Code (`claude.yml`)

### 概要
Issue や PR のコメント等で `@claude` とメンションすると、Claude が指示に従って回答・コード変更・PR 作成などを行います。

### トリガー

| イベント | タイプ | 起動条件 |
| --- | --- | --- |
| `issue_comment` | `created` | コメント本文に `@claude` を含む |
| `pull_request_review_comment` | `created` | コメント本文に `@claude` を含む |
| `pull_request_review` | `submitted` | レビュー本文に `@claude` を含む |
| `issues` | `opened`, `assigned` | Issue 本文またはタイトルに `@claude` を含む |

条件は `jobs.claude.if` で判定されます。

### 権限 (`permissions`)

| 権限 | レベル | 用途 |
| --- | --- | --- |
| `contents` | read | リポジトリの読み取り |
| `pull-requests` | read | PR 情報の読み取り |
| `issues` | read | Issue 情報の読み取り |
| `id-token` | write | OIDC トークンの取得 |
| `actions` | read | PR 上の CI 結果の読み取り |

### ステップ
1. **Checkout repository** — `actions/checkout@v4`(`fetch-depth: 1`)
2. **Run Claude Code** — `anthropics/claude-code-action@v1` を実行
   - `claude_code_oauth_token`: シークレット `CLAUDE_CODE_OAUTH_TOKEN`
   - `additional_permissions`: `actions: read`(CI 結果の参照を許可)

### カスタマイズ(コメントアウト中のオプション)
- `prompt`: 固定プロンプトを指定(未指定ならコメントの指示に従う)
- `claude_args`: 追加の CLI 引数(例: `--allowed-tools Bash(gh pr *)`)

---

## 2. Claude Code Review (`claude-code-review.yml`)

### 概要
PR の作成・更新時に、Claude が自動でコードレビューを行い、インラインコメントを投稿します。

### トリガー

| イベント | タイプ |
| --- | --- |
| `pull_request` | `opened`, `synchronize`, `ready_for_review`, `reopened` |

特定ファイルの変更時のみ実行したい場合は、`paths` フィルタ(コメントアウト例あり)を有効化します。

### 権限 (`permissions`)

| 権限 | レベル |
| --- | --- |
| `contents` | read |
| `pull-requests` | read |
| `issues` | read |
| `id-token` | write |

### ステップ
1. **Checkout repository** — `actions/checkout@v4`(`fetch-depth: 1`)
2. **Run Claude Code Review** — `anthropics/claude-code-action@v1` を実行
   - `plugin_marketplaces`: `https://github.com/anthropics/claude-code.git`
   - `plugins`: `code-review@claude-code-plugins`
   - `prompt`: `/code-review:code-review --comment <repo>/pull/<PR番号>`
   - `claude_args`: `--allowedTools "mcp__github_inline_comment__create_inline_comment"`(インラインコメント投稿のみ許可)

### カスタマイズ(コメントアウト中のオプション)
- `paths`: 対象ファイルを限定
- `if`: PR 作成者での絞り込み(外部コントリビューター・初回投稿者のみ等)

---

## 注意事項
- Claude(GitHub App)は `.github/workflows` 配下のファイルを変更できません。
- 利用には `CLAUDE_CODE_OAUTH_TOKEN` を Settings > Secrets and variables > Actions に登録してください。
- 詳細: [usage.md](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md)
