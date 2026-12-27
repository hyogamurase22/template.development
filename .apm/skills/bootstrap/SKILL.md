---
name: bootstrap
description: テンプレートから新規プロジェクトを初期化する。開発環境・ドキュメント・GitHub 設定をプロジェクトに合わせて更新する。
disable-model-invocation: true
argument-hint: "[プロジェクト名 (optional、git remote から自動検出)]"
---

# プロジェクト初期化

テンプレートリポジトリから新規プロジェクトをセットアップする（1回きり）。

## 実行条件・原則

- **オペレータが明示的に呼んだときだけ実行する。** 会話の流れから推測して自動で始めない（`disable-model-invocation: true` が効かないエージェントでも同様）。
- 質問は番号付きリストで出し、不明・保留の項目は推測で埋めない。
- `.apm/` と `apm.yml` を正とし、生成物（`.agents/skills/`、`.claude/skills/`、`apm.lock.yaml` 等）は手で直さず `apm install` で反映する。
- 承認前に `bootstrap` スキルを削除しない。

## Procedure

### 1. プロジェクト情報の収集

git remote から自動検出し、不足分は番号付きリストでオペレータに確認する:

```bash
gh repo view --json name,description,url 2>/dev/null
git remote get-url origin 2>/dev/null
```

`$ARGUMENTS` が指定されている場合は、プロジェクト名として使用する。

自動検出された値は上書き可能。検出できなかった項目は確認する:

1. **プロジェクト名** — GitHub リポジトリ名、`$ARGUMENTS`、または確認
2. **簡単な説明** — GitHub リポジトリの説明、または確認
3. **技術スタック**（例: Next.js + FastAPI + PostgreSQL）— 必ず確認する
4. **リポジトリ URL** — git remote から取得、または確認

### 2. apm.yml の更新

- `name` → プロジェクト名に更新
- 必要に応じて `dependencies`（パッケージ・MCP）を更新

### 3. ツールとエージェント設定のセットアップ

`apm.yml` 更新後に実行し、生成物へ反映する:

```bash
mise trust
mise install
apm install
```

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

### 7. GitHub リポジトリ設定の初期化

リポジトリの基本設定・最小限のブランチ保護・Dependabot 設定を行う:

```bash
gh repo edit --description "<簡単な説明>" --delete-branch-on-merge
gh label create dependabot-security \
  --color "d73a4a" \
  --description "Security updates managed by Dependabot" \
  --force
gh api --method PUT "repos/{owner}/{repo}/vulnerability-alerts"
gh api --method PUT "repos/{owner}/{repo}/automated-security-fixes"
```

デフォルトブランチと `main` の削除・force push を禁止する Ruleset を作成する（同名の Ruleset が既にある場合はスキップする）:

```bash
gh api "repos/{owner}/{repo}/rulesets" --jq '.[].name' | grep -Fxq "Restrict Dangerous Operation in Branch" || \
gh api --method POST "repos/{owner}/{repo}/rulesets" --input - <<'EOF'
{
  "name": "Restrict Dangerous Operation in Branch",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": {
      "exclude": [],
      "include": ["~DEFAULT_BRANCH", "refs/heads/main"]
    }
  },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" }
  ]
}
EOF
```

- GitHub 側に既に説明が設定されている場合は、変更があるときのみ上書き確認する
- 手順 1 で確認した技術スタックのエコシステム（npm、pip、docker 等）も自動マージ対象に含めるか確認し、対象にする場合は `.github/dependabot.yml` の既存設定に倣ってエントリを追記する

### 8. 任意: 環境設定テンプレートの有効化

必要に応じて以下をコピーして初期化する:

- `.devcontainer/devcontainer.example.json` → `.devcontainer/devcontainer.json`（`name` をプロジェクト名に更新）
- `app/docker-compose.example.yml` → `app/docker-compose.yml`

### 9. 変更内容の確認と bootstrap スキルの後片付け

ここまでの変更内容をオペレータに提示して確認を取る。修正があれば反映する（`apm.yml` や `.apm/` を直した場合は `apm install` を再実行）。

承認されたら、1回きりの `bootstrap` スキルを削除し、生成側も同期する:

```bash
rm -rf .apm/skills/bootstrap
apm install
rm -rf .claude/skills/bootstrap .agents/skills/bootstrap
```

### 10. 完了報告

```text
プロジェクト初期化完了: <project-name>
═══════════════════════════════════════
更新済み:
  - apm.yml (name)
  - README.md (プロジェクト情報)
  - AGENTS.md (プロジェクト固有ルール)
  - mise.toml (ツール・タスク)
  - GitHub 設定 (リポジトリ説明・ブランチ自動削除・ブランチ保護・Dependabot)
  - bootstrap スキル削除済み

次のステップ:
  1. 変更内容をレビューする
  2. 開発を開始する
═══════════════════════════════════════
```
