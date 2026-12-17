---
description: "dev-charter リポジトリ自体を編集する AI 向けのコンテキスト。参照順、リポジトリの概要、適用する憲章の原則、ドキュメント同期ルール、プロジェクト固有の規則（新規文書の登録、見出しの言語、ブランチ運用）、CI とフックの検証、AI ツールの担当、禁止事項を定める。このリポジトリで作業を始めるときに読む"
---

## Reference Order

AI はタスク開始時に以下の順で参照する：

1. `README-jp.md`（このリポジトリの概要・導入・更新方法）
2. `src/CHARTER_INDEX.md`（タスクに関係する憲章ファイルの特定）
3. `src/CHARTER_INDEX.md` で特定したファイル（原則 1〜2 件）

## Project Overview

dev-charter の本体。他プロジェクトが `git subtree` で取り込む共有開発憲章。
ドキュメントのみのリポジトリ（ソースコードなし）。

このファイルは **dev-charter リポジトリ自体を作業する AI 向け**のコンテキスト。
採用先プロジェクトへの導入手順は `README-jp.md` を参照すること。

`src/` 配下が採用先へ配布される憲章コンテンツの実体で、`full`/`lite` ブランチは
`main` への push をきっかけに `scripts/publish-branch.sh` が `src/` から自動生成
する（各ブランチへの分類ルールは `scripts/charter-manifest.txt` を参照）。
リポジトリルート直下の `AI_CONTEXT.md`・`CLAUDE.md`・`AGENTS.md`・
`SECURITY.md`・`README.md`/`README-jp.md` は dev-charter 自体の編集専用で、配布対象には含まれない。

`src/scripts/*.ps1` は同名の `.sh` の Windows 向け並行実装で、CI では使わない（#57 参照）。

## Applied Charter Principles

- コンテキストが競合する場合は `AI_CONTEXT_HIERARCHY.md` の優先順位に従う
- 重複の抽象化は3回目から、TODO は issue へ、など `PRINCIPLES.md` の設計原則に従う
- シークレット管理と検証は `SECURITY_POLICY.md` に従う

## Document Sync Rule

仕様・ルール・構成に変更が生じたとき、変更と同じ作業内で関連ドキュメントを更新する。
対象は docs/ 内のファイルに限らず、AI_CONTEXT.md・README.md 等のルートファイルも含む。

## Project-Specific Rules

- **正本は日本語**。英語版（README.md）は翻訳。日本語版と英語版は同一コミットで更新する（`LANGUAGE_POLICY.md` 参照）
- **Conventional Commits**（feat/fix/docs/chore）でコミットする
- **`VERSION` は UTC の時間単位（`YYYY-MM-DDThhZ`）で管理する**。同じ日に複数回の意味のある更新が
  あっても、時間が違えば別バージョンとして区別できる（分単位にしないのは、pre-commit フックが
  書き込む時刻と実際の `git commit` 時刻が数秒ズレることがあり、分単位だと境界を跨いで
  マージ時に CI が失敗するリスクがあるため）
  - pre-commit フックが `end-of-file-fixer` と同様に**自動で書き換える**（コミット前に手動で
    更新する必要はない。フックが未ステージの変更を作った場合は `git add VERSION` して
    コミットし直す）
  - **クラウド/エージェント環境**：ローカルの pre-commit フックが動作しない。CI の自動更新ワークフロー（`.github/workflows/update-version.yml`）が `VERSION` を自動的に更新してコミットするため、漏れた場合は CI が補完する。手動で更新する場合は `UPDATE=1 bash scripts/check-version-date.sh`
- **新規ドキュメントを追加するとき**は正本の索引である `src/CHARTER_INDEX.md` を更新し、
  `scripts/charter-manifest.txt` の `[tags]` にも分類を追記する（未分類は `check-charter-manifest`
  フックが pre-commit で検出する）
- **技術スタック別の `*_DEV_ENV.md`（および付随する `*_CLI.md` 等）**は `topics/<スタック名>/`
  サブフォルダに配置する（例: `topics/python/PYTHON_DEV_ENV.md`、`topics/alfred/ALFRED_DEV_ENV.md`）。
  ファイル名自体は既存の UPPER_SNAKE_CASE 規則を維持し、パスのみでカテゴリ分けする
- **憲章に追加できる原則・ルール**は複数の異なるプロジェクトに適用できるものに限る（1プロジェクト固有のルールは不可）。
  特定の採用先テンプレートリポジトリ名など 1 プロジェクト固有の固有名詞は憲章側に含めない
  （[topics/TEMPLATE_README_GUIDELINES.md](src/topics/TEMPLATE_README_GUIDELINES.md) の
  「Relationship to dev-charter Dev-Env Topics」参照）
- **dev-charter 全ドキュメントのセクションヘッダ**：日本語ドキュメントでも英語で記載する
- **ブランチ運用は main + develop の2ブランチモデル**：通常の変更は `develop` 向け PR として作り、
  まとまったら `develop` → `main` の PR を作る（`main` の更新頻度を抑え、採用先の
  `check-charter.yml` による割り込みを減らすため。`full`/`lite` は `main` への push で再生成され、
  採用先は各ブランチの VERSION を見るので、develop 運用は採用先には見えない）
  - 作業ブランチが `main` 起点だった場合は、PR を開く前に `git rebase origin/develop` で乗せ替える。
    乗せ替えないと、develop でマージ済みのコミットが無関係な差分として PR に混入する
  - GitHub のデフォルトブランチは `develop`。Issue の自動クローズ（`Closes #N`）は、デフォルト
    ブランチへ到達したときにしか効かないため。Ruleset（`main-protection`）は `main`・`develop`
    の両方を直接 push 禁止・PR 必須で保護する
  - `check-not-on-default-branch.sh` は `origin/HEAD` からデフォルトブランチを判定する。
    `origin/HEAD` はリモート設定の変更だけでは更新されないため、デフォルトブランチ変更前の
    clone では `git remote set-head origin -a` を一度実行する
- **`develop` という名前は2ブランチ恒久運用の統合ブランチ専用の予約語**。単発の
  作業ブランチには `work/`・`feat/` 等の既存プレフィックスを使う

## CI and Hooks

- `ci.yml` の `CI` ジョブ（gate）が Branch Protection の必須ステータスチェック。
  `check-charter.yml` は採用先から呼び出す再利用可能ワークフローで、dev-charter 本体の CI ではない
- コミット前に `pre-commit run --all-files` で動作確認する（`core.hooksPath` が未設定なら先に
  `pre-commit install`）。日英文書の意味的一致など判断を要する項目は AI または人間がレビューする

## AI Tool Assignments

- **使用ツール**：Claude Code、Codex、GitHub Copilot、ローカル LLM（Ollama）
- **標準担当の正本**：`AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **このリポジトリ固有の上書き**：なし

### MCP Integration

Codex・GitHub・Copilot・Ollama を Claude Code から呼び出す方法は
[docs/MCP_INTEGRATION.md](docs/MCP_INTEGRATION.md) を参照する。

## Prohibited Actions

- 未完成・曖昧な原則のコミット（issue で管理する）
- プロジェクト固有のルールを憲章に追加すること
- ソースコード・ビルド成果物・ログのコミット
