---
description: "開発者側のセキュリティ対策の規約。二層構成（個人のグローバル git フックと、リポジトリごとの pre-commit・CI）、シークレット管理と AI 利用時の注意、各設定ファイルとスクリプトの役割を定める（導入手順は SECURITY_HOOK_SETUP.md に分割）。シークレット・フック・pre-commit を設定するときに読む"
---

# Security Policy

> このファイルはシークレット管理・git フック・pre-commit など、開発者側の予防策を定める。
> リポジトリ自身の脆弱性報告の受付（`SECURITY.md`）は別の話で、
> [topics/GITHUB_CONTRIBUTING.md](https://github.com/y-marui/dev-charter/blob/full/topics/GITHUB_CONTRIBUTING.md) の「SECURITY.md」を参照する。

## Two-Layer Security Architecture

このプロジェクトのセキュリティは以下の二層で構成される。

### Layer 1: Personal Global Git Hooks (dotfiles, personal only)

`~/.gitconfig` に `core.hooksPath = ~/.config/git/hooks` を設定することで、
開発者個人のマシン上の**全リポジトリに自動適用**される安全網。
チームメンバー全員が持つ前提ではない。

`~/.config/git/hooks/pre-commit` は、`user.name`/`user.email` が `anonymous` のままのコミット、
`.env` や SSH 秘密鍵のステージ、`.pre-commit-config.yaml` の欠如・必須フックの不足、
`pre-commit install` の未実行をブロックする。他人管理リポジトリでは
`git config hooks.skip-policy-check true` でスキップできる。

### Layer 2: Per-Repo Pre-commit Hooks (team-enforced, runs in CI)

`.pre-commit-config.yaml` をリポジトリにコミットし `pre-commit install` することで有効になる。
**チームとしての実際の強制手段**であり、CI でも必ず動作させる。

---

## Automated Enforcement Policy

各フックがブロックする内容は、下の「Configuration Files」の表を正とする。そのほか、次は
層1または層2のフックで自動的にブロックされる。

- `.env` ファイルのコミット（層1 + 層2）。`.env` は絶対にコミットせず、ダミー値のみの `.env.example` をコミットする
- SSH 秘密鍵・クラウドトークンのコミット（層1 + 層2、gitleaks）
- ローカル絶対パスのハードコード、500 KB を超えるファイル（層2）
- Markdown の H2〜H6 への日本語の使用（層2）

層2のうち `docs/dev-charter/` の直接編集と日英ペアの片側のみの更新の検出は、ローカルのみで動作する
（CI の `pre-commit run --all-files` はステージ済み差分が空になるため）。

---

## Manual Compliance Policy

自動化できないため、開発者が自ら守ること。

### Secret Management

- API キー・パスワード・トークンを絶対にコードに書かない。環境変数または Secret Manager（AWS Secrets Manager、HashiCorp Vault 等）を使う。
- 誤ってコミットしたシークレットは、履歴から削除した上で即座にローテーションする。

### AI Collaboration

- **シークレットを含むファイルやコードを AI に渡さない**（プロンプト・コンテキストファイル・スクリーンショット含む）。
- **AI が生成したコードは必ずレビューしてからコミットする**。SQLインジェクション・ハードコードされた認証情報・安全でない逆シリアライズ等を含む可能性がある。
- **AI との会話ログをリポジトリにコミットしない**。

### Code Review

- `main` に到達するコミットは [AI_COLLABORATION_RULES.md](AI_COLLABORATION_RULES.md) のレビュー経路に従って独立した確認を受ける。複数人開発では別の開発者の承認を必須とし、個人開発では実装担当と異なる AI によるレビューとオーナーの最終確認で代替できる。
- 認証・認可・暗号化・データアクセスに関わる変更はセキュリティレビューを必須とする。

## Setup Steps

pre-commit 設定と検証スクリプトを採用先へ導入する手順（lite 版での代替、新規導入、既存設定への統合、CI での実行例）は
[SECURITY_HOOK_SETUP.md](SECURITY_HOOK_SETUP.md) を参照する。

---

## Configuration Files

| ファイル | 用途 |
|---|---|
| `.pre-commit-config.yaml` | pre-commit フック定義（セキュリティ＋品質） |
| `.gitleaks.toml` | gitleaks カスタムルール設定 |
| `scripts/check-markdown-heading-language.sh` | Markdown セクションヘッダの言語検証 |
| `scripts/check-local-charter-version.sh` | ローカルの `../dev-charter` チェックアウトとの VERSION 差分をチェック（sibling が新しい場合も古い場合も警告のみ。ブロックしない） |
| `scripts/check-charter-ci-template.sh` | `.github/workflows/dev-charter-check.yml` を README-jp.md の CI テンプレートと比較（不一致ならブロック） |
| `scripts/check-charter-subtree-edit.sh` | `docs/dev-charter/` 配下がステージされていればブロック。ただし `MERGE_HEAD` が `git-subtree-dir` トレーラーを持つ場合（`git subtree add`/`pull`/`merge` が競合し手動コミットで完了させる場合）は誤検知しないよう除外する。別の subtree も守る場合は `CHARTER_PREFIX` を変えてもう1回呼び、`SUBTREE_UPSTREAM`・`SUBTREE_UPDATE_HINT` で案内文だけ差し替えられる |
| `scripts/check-update-checklist.sh` | `docs/dev-charter/` のみを変更する差分（`origin/<default>` との差分全体）に、`Update-Checklist: done` trailer の commit も `docs/dev-charter/` 以外の変更も無ければブロック（pre-push ステージ。`pre-commit install --hook-type pre-push` が必要。commit 時は `git subtree pull` を止めないため検査しない。CI は `check-charter.yml` が同じ判定を行う） |
| `scripts/check-language-pair-sync.sh` | `<name>-jp.<ext>` / `<name>.<ext>` ペアが片側のみステージされていればブロック。ただし変更が冒頭の正本/参照宣言と末尾の編集ルールフッターだけの場合は除く（`LANGUAGE_POLICY.md` の Editing Rules 参照） |
| `scripts/check-license-exists.sh` | リポジトリルートに `LICENSE*` が無ければブロック |
| `scripts/check-dotenv-gitignore.sh` | `.env.example` 等があるのに `.gitignore` が `.env` を無視していなければブロック |
| `scripts/check-conventional-commit.sh` | コミットメッセージが Conventional Commits 形式でなければブロック（commit-msg ステージ、merge/squash コミットは対象外） |
| `scripts/check-language-pair-footer.sh` | 日英ペアドキュメントの冒頭宣言・末尾フッターの有無をキーワードベースで検証（ペアが両方存在する場合のみ） |
| `scripts/check-ai-context-reference.sh` | `AI_CONTEXT.md` があるのに CLAUDE.md 等がそれを参照していなければブロック |
| `scripts/check-charter-doc-links.sh` | 自分の Markdown が参照する `docs/dev-charter/...` パスが実在しなければブロック（`git subtree pull` 前に参照だけ先行更新するとリンク切れになるケースを検出） |
| `scripts/check-python-package-management.sh` | `pyproject.toml` があるのに `requirements.txt` が存在する、または `uv.lock` が無ければブロック |
| `scripts/check-readme-placeholders.sh` | `LICENSE`/`.github/FUNDING.yml`/`README` のプレースホルダ残留を検知（テンプレートリポジトリは対象外） |
| `scripts/check-not-on-default-branch.sh` | デフォルトブランチ（`main`/`master`、または `origin/HEAD` が指す既定ブランチ）への直接コミットをブロック（CI ではスキップ） |
| `scripts/new-branch.sh` | `check-not-on-default-branch.sh` にブロックされた際に使う補助スクリプト。ブランチを作成してそちらに移動する（ステージ済み・未ステージの変更は引き継がれる） |
| `scripts/check-hook-scripts.sh` | `.pre-commit-config.yaml` の `entry` が指すスクリプトが実在し実行可能か、`check-not-on-default-branch.sh` と `new-branch.sh` のように対で導入する補助スクリプトが揃っているかを検証（欠けていればブロック） |
| `SECURITY_POLICY.md` | このドキュメント |

---

*[dev-charter](README-jp.md) の一部。関連: [PRINCIPLES.md](PRINCIPLES.md)、[AI_COLLABORATION_RULES.md](AI_COLLABORATION_RULES.md)*
