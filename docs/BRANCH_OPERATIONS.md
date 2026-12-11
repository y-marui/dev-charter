---
description: "dev-charter リポジトリのブランチ運用（main と develop の2ブランチモデル、develop をデフォルトブランチにする理由、main 起点の作業ブランチの乗せ替え、check-not-on-default-branch フックと既存 clone の origin/HEAD 更新）を定める。ブランチを切る・PR を出す・フックの挙動を確認するときに読む"
read_when: "dev-charter でブランチを作る・PR を develop 向けに出す、またはデフォルトブランチ判定のフックが想定外に動いたとき"
---

# Branch Operations

> [AI_CONTEXT.md](../AI_CONTEXT.md) の「Project-Specific Rules」から分割した詳細。

- **ブランチ運用は main + develop の2ブランチモデル**：通常の変更は `develop` 向け
  PR として作成する。ある程度まとまったタイミングで `develop` → `main` の PR を
  作成しマージする（main の更新頻度を抑え、採用先の `check-charter.yml` による
  割り込みを減らすため。`full`/`lite` 等の配布ブランチは `main` への push（`branches:
  [main]` 固定のトリガ。GitHub 上の「デフォルトブランチ」設定とは独立）で
  `scripts/publish-branch.sh` が再生成し、採用先はそのブランチ自身の VERSION を
  参照するため、develop 運用は採用先には一切見えない）。**作業ブランチが
  （ツールの自動作成等で）`main` 起点で切られていた場合は、`develop` 向け PR を
  開く前に `git rebase origin/develop` で乗せ替えること。** 乗せ替えないまま
  PR を開くと、GitHub の three-dot diff は `main`/`develop` 間の共通祖先まで
  遡って差分を計算するため、develop 側で既にマージ済みの過去コミット群が
  無関係な差分として PR に混入する
- **GitHub 上のデフォルトブランチは `develop`**（`main` ではない）。理由：GitHub は
  Issue を閉じるキーワード（`Closes #N` 等）を、コミット・PR がデフォルトブランチへ
  到達したときにしか自動クローズに反映しない。通常の変更は develop へ直接 PR
  するため、develop をデフォルトにしないと日常的な PR で自動クローズが機能しない。
  Ruleset（`main-protection`）は `main`・`develop` の両方を対象に含めており、
  develop も直接 push 禁止・PR 必須で保護されている
- **`check-not-on-default-branch.sh` フック**（`src/scripts/`）は `origin/HEAD` から
  動的にデフォルトブランチを判定する（`main` 固定のブロックではない）。ただし
  `refs/remotes/origin/HEAD` はリモート側の設定変更だけでは自動更新されない。
  **今回の変更前から存在する既存の clone では、`git remote set-head origin -a`
  を一度実行して `origin/HEAD` を `develop` に更新するまで、フックは旧デフォルト
  （`main`）のまま判定し続け `develop` への直接コミットを許してしまう。**
  変更後に新規 clone した場合は最初から `develop` を指すため対応不要
