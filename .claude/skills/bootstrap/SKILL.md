---
name: bootstrap
description: テンプレートから作成したリポジトリの基本情報と GitHub 設定を初期化する。
disable-model-invocation: true
argument-hint: "[プロジェクト名]"
---

# プロジェクト初期化

オペレータが明示的に呼んだときだけ、新規リポジトリで一度実行する。
技術スタックや開発環境の選定・設定は行わず、質問もしない。

## 1. プロジェクト名と概要を取得する

```bash
git remote get-url origin
gh repo view --json name,description,url
```

- プロジェクト名は `$ARGUMENTS` を優先し、指定がなければリポジトリ名を使う。
- 概要は GitHub の説明を使う。名前と概要のうち不足している項目だけを番号付きで確認する。
- 取得先が意図したリポジトリか確認できない場合は、GitHub への書き込みを保留する。

## 2. リポジトリに基本情報を反映する

- `README.md` のタイトルと冒頭の説明をプロジェクト名と概要に置き換える。テンプレートからの作成手順と `/bootstrap` の案内を削除し、クローン手順には取得した URL を使う。既存のセットアップ手順とプロジェクト固有の記述は残す。
- `apm.yml` の `name` だけをプロジェクト名に更新し、`apm install` で生成物に反映する。生成物は手で編集しない。

## 3. GitHub の初期設定を行う

説明が空の場合だけ、確認した概要を `gh repo edit --description "<概要>"` で設定する。
マージ後のブランチ自動削除と Dependabot のセキュリティ更新を有効にする。監視対象はテンプレートの設定を維持する。

```bash
gh repo edit --delete-branch-on-merge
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

プランや権限の制約で設定できない項目は、理由とともに保留として記録する。

## 4. 変更を確認し、初期化用スキルを削除する

ローカルの変更と GitHub の設定結果、保留項目を提示し、後片付けの承認を得る。
承認後にのみ、以下を実行する。

```bash
rm -rf .apm/skills/bootstrap
apm install
rm -rf .claude/skills/bootstrap .agents/skills/bootstrap
```

スキルが削除されたことを確認し、実際に完了した項目と保留項目を報告する。
