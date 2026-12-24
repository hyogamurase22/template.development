---
name: setup
description: テンプレートから新規プロジェクトを初期化する。README、AGENTS.md、apm.yml、mise.toml、docs を更新する。
disable-model-invocation: true
argument-hint: "[プロジェクト名 (optional、git remote から自動検出)]"
---

# プロジェクト初期化

テンプレートリポジトリから新規プロジェクトをセットアップする。

## Procedure

### 1. プロジェクト情報の収集

git remote から自動検出し、不足分はユーザーに確認する:

```bash
gh repo view --json name,description,url 2>/dev/null
git remote get-url origin 2>/dev/null
```

`$ARGUMENTS` が指定されている場合は、プロジェクト名として使用する。

自動検出された値はユーザーが上書き可能。検出できなかった項目は確認する:

- **プロジェクト名** — GitHub リポジトリ名、`$ARGUMENTS`、または確認
- **簡単な説明** — GitHub リポジトリの説明、または確認
- **技術スタック**（例: Next.js + FastAPI + PostgreSQL）— 必ず確認する
- **リポジトリ URL** — git remote から取得、または確認

### 2. ツールとエージェント設定のセットアップ

```bash
mise trust
mise install
apm install
```

### 3. apm.yml の更新

- `name` → プロジェクト名に更新
- 必要に応じて `dependencies`（パッケージ・MCP）を更新

### 4. README.md の更新

新規プロジェクトの情報で書き換える:

- プロジェクト名と概要
- 実際の技術スタックとディレクトリ構成
- クイックスタート手順の更新
- テンプレート固有の内容を削除

### 5. AGENTS.md の更新

- プロジェクト固有のルール・前提・ディレクトリ構成を追記する

### 6. mise.toml の更新

技術スタックに基づいてツールとタスクを追加・調整する:

- 必要な言語ランタイムやツールを `[tools]` に追加
- `format`, `lint`, `build`, `up`, `down`, `logs`, `clean` を必要に応じて調整
- テストや開発サーバー起動タスク（`dev`, `test` 等）を追加

### 7. 任意: 環境設定テンプレートの有効化

必要に応じて以下をコピーして初期化する:

- `.devcontainer/devcontainer.example.json` → `.devcontainer/devcontainer.json`（`name` をプロジェクト名に更新）
- `app/docker-compose.example.yml` → `app/docker-compose.yml`

### 8. 完了報告

```text
プロジェクト初期化完了: <project-name>
═══════════════════════════════════════
更新済み:
  - apm.yml (name)
  - README.md (プロジェクト情報)
  - AGENTS.md (プロジェクト固有ルール)
  - mise.toml (ツール・タスク)

次のステップ:
  1. 変更内容をレビューする
  2. /req で仕様書（docs/REQUIREMENTS.md）を作成する
  3. 開発を開始する
═══════════════════════════════════════
```
