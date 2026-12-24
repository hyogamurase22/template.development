# template.development

アプリケーション開発向けのテンプレートリポジトリ。`template.utils` の土台（`mise` によるツール・タスク管理、CI、APM 構成）に、DevContainer・Docker Compose テンプレート、および開発用プラグイン・ローカルスキルを加えている。

## ディレクトリ構成

```text
.
├── app/                # アプリケーションソースコード・Docker Compose テンプレート
├── docs/               # プロジェクトドキュメント置き場
├── .apm/skills/        # このテンプレート固有のローカルスキル
├── .devcontainer/      # DevContainer 設定テンプレート
├── .github/            # GitHub Actions、Issue / PR テンプレート、Dependabot 設定
├── .vscode/            # VS Code 設定
├── AGENTS.md           # プロジェクト共通のエージェント向け指示
├── apm.yml             # APM 設定（対応ターゲット・依存プラグイン・MCP 管理）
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

3. AI エージェントで `/bootstrap` を実行し、プロジェクト情報・`apm.yml`・`mise.toml`・`README.md` を初期化する

## APM

開発用プラグインとローカルスキルは [apm.yml](apm.yml) と `.apm/skills/` で管理している。変更後にリポジトリルートで `apm install` を実行し、生成されたファイルと `apm.lock.yaml` もあわせてコミットする。

## コマンド

利用可能なタスクは [mise.toml](mise.toml) を参照（`mise tasks` でも一覧表示可能）。

```bash
mise run format
mise run lint
```

## ライセンス

[LICENSE](LICENSE) を参照。
