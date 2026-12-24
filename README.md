# template.development

アプリケーション開発向けのテンプレートリポジトリ。`template.utils` の土台（`mise` によるツール・タスク管理、CI、APM 構成）に、DevContainer・Docker Compose テンプレート、ドキュメント駆動の開発フロー、および開発用スキル群を加えている。

## ディレクトリ構成

```text
.
├── app/                # アプリケーションソースコード・Docker Compose テンプレート
├── docs/               # プロジェクトドキュメント（仕様・設計・タスク・開発ログ）
├── .apm/skills/        # 開発用スキルのソース（apm install で各ターゲットへ展開）
├── .devcontainer/      # DevContainer 設定テンプレート
├── .github/            # GitHub Actions、Issue / PR テンプレート、Dependabot 設定
├── .vscode/            # VS Code 設定
├── AGENTS.md           # プロジェクト共通のエージェント向け指示
├── apm.yml             # APM 設定（対応ターゲット・依存・MCP 管理）
└── mise.toml           # 開発ツールとタスク定義
```

## クイックスタート

1. GitHub の「Use this template」から新規リポジトリを作成し、クローンする

   ```bash
   git clone <repo-url> <project-name>
   cd <project-name>
   ```

2. ツールとエージェント設定をセットアップする

   ```bash
   mise trust
   mise install
   apm install
   ```

3. AI エージェントで `/setup` を実行し、プロジェクト情報・`apm.yml`・`mise.toml`・`README.md` を初期化する

## 開発フローとスキル

4つのドキュメントを中心にした開発フローを採用している。各工程に対応するスキルは `.apm/skills/` に定義されている。

```mermaid
graph TD
  REQ["REQUIREMENTS.md\n仕様書"]
  DES["DESIGN.md\n設計書"]
  TASK["TASK.md\nタスクリスト"]
  CODE["ソースコード"]
  LOG["LOG.md\n開発ログ"]

  REQ -->|"設計（/design）"| DES
  DES -->|"タスク分解（/task）"| TASK
  TASK -->|"実装（/impl）"| CODE

  CODE -->|"設計との乖離を記録（/impl）"| LOG
  CODE -->|"フィードバック（/log）"| LOG
  CODE -.->|"差分チェック（/diff）"| LOG

  LOG -->|"AI 分析・コメント付与（/log）"| LOG

  LOG -.->|"軽微: タスク追加（/task）"| TASK
  LOG -.->|"中程度: 設計変更（/design）"| DES
  LOG -.->|"大きい: 仕様変更（/req）"| REQ

  REQ -->|"連鎖更新（/design）"| DES
  DES -->|"連鎖更新（/task）"| TASK
```

### 基本の流れ

- **新規開始**: `/setup` → `/req` → `/design` → `/task` → `/impl` → `/test` → `/review` → `/pr`
- **セッション開始**: `/init` でプロジェクトの現状を把握
- **フィードバック対応**: `/log` に記録し、影響範囲に応じて `/task`・`/design`・`/req` へ反映（`/o-dev`・`/o-fix` で連続実行も可能）

## スキルの編集

スキルは `.apm/skills/` で編集し、変更後にリポジトリルートで `apm install` を実行する。生成されたファイルと `apm.lock.yaml` もあわせてコミットする。

## コマンド

利用可能なタスクは [mise.toml](mise.toml) を参照（`mise tasks` でも一覧表示可能）。

```bash
mise run format
mise run lint
```

## ライセンス

[LICENSE](LICENSE) を参照。
