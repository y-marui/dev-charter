---
description: "CI Policy（full 版）の Draft PRs 節を分離したファイル。draft PR で実処理の job をスキップする条件、集約の gate を意図的に失敗させる理由、ready_for_review の扱いを定める。CI に draft PR の扱いを入れるときに読む"
read_when: "CI のワークフローに draft PR の扱い（job のスキップ・gate の失敗）を組み込むとき"
---

# Draft PRs

> CI Policy（[CI_POLICY.md](CI_POLICY.md)）の「Draft PRs」節を分離したファイル（full 版）。

`ready_for_review` を `on.pull_request.types` に加えた上で、`security`・`lint`/`test`/`build`
に draft スキップの `if:` を付ける（`if: github.event_name != 'pull_request' || github.event.pull_request.draft == false`）。**`gate` だけはスキップせず、draft では実行して失敗させる**（後述）。デフォルトの `pull_request` トリガーは `opened`/`synchronize`/`reopened`
のみで `ready_for_review` を含まないため、これを忘れると draft 解除時に再実行されず、
古い（未評価の）ステータスのまま残ってしまう。

**`gate` を draft でスキップしてはいけない理由：** GitHub は skipped の必須チェックを合格と
同じに扱う。draft のままなら PR はそもそもマージできないが、draft への push と `gh pr ready`
が同じ秒に重なると、`synchronize`（draft）と `ready_for_review` の 2 つの実行が同じ
`concurrency` グループで競合し、片方が取り消される。このとき draft 時の実行で `gate` が
skipped のまま最新の判定として残ると、実際のテスト（取り消された実行の再実行分）がまだ
待機中でも、必須チェックが「合格」になり、マージのボタンが有効になる
（2026-11 に `python-preprint-publish-tracker` の PR で実際に発生。[Issue #209](https://github.com/y-marui/dev-charter/issues/209)）。
[§ `gate` Is a Gate, Not Just a `needs` Aggregation](CI_POLICY.md#gate-is-a-gate-not-just-a-needs-aggregation)
と同じ種類の問題である。

そのため `gate` は `if: always()` で draft でも実行し、draft では先頭の step で `exit 1` して
**失敗させる**。ready 後の新しい実行の `gate` が、その失敗を上書きする。draft の間は `gate` が
失敗するが、draft はマージ不可なので実害はない。`security`・`lint`/`test`/`build`
は従来どおり draft でスキップする。

draft への push と ready 化が重なって ready 側の実行が取り消された場合は、`gate` が失敗の
まま残る。安全側の挙動で、`gh run rerun` か draft に戻して再度 ready にすると解消する。

`.github/workflows/dev-charter-check.yml` も同様に、`check` は draft でスキップし、`gate`
は draft で失敗させる（[Version Check (CI)](../README.md#version-check-ci) 参照）。

`check-charter.yml` が作成する `update-charter` PR も Draft で始まるため、この
`ready_for_review` は更新 PR にも必須である。`gh pr ready` で Draft を解除した時点で
CI と Dev Charter チェックが再実行され、更新内容を含む状態で Ruleset の判定を受ける。
テンプレートからこのイベントを除外してはいけない。
