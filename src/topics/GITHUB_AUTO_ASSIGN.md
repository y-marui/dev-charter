---
description: "GitHub Repository Settings の Issue / PR Auto-assign 節を分離したファイル。Issue・PR の担当者を自動で割り当てるワークフロー（AUTO_ASSIGN_USER 変数）と、その設定・検証を定める。GITHUB_SETTINGS.md の分割ファイルで、自動アサインを導入・変更するときに読む"
read_when: "採用先に Issue / PR の自動アサインのワークフローを導入・変更するとき"
---

# Issue / PR Auto-assign

> GitHub Repository Settings（[GITHUB_SETTINGS.md](GITHUB_SETTINGS.md)）の「Issue / PR Auto-assign」節を分離したファイル。

リポジトリオーナーが Issue を作成したとき、および他者・bot が PR を作成したときに、自動で自分に
アサインする。GitHub Dashboard の "Assigned to me" に即座に表示されるようになる。
オーナー自身が作る PR は対象外（作成者として Dashboard や `author:@me` で追えるため）。
Dependabot の PR も対象にするため、`pull_request` ではなく `pull_request_target` を使う
（`pull_request` だと Dependabot 起動の `GITHUB_TOKEN` は読み取り専用になりアサインできない）。

**ファイルパス:** `.github/workflows/auto-assign-self.yml`

```yaml
name: Assign maintainer

on:
  issues:
    types: [opened, reopened]
  # Dependabot の PR でも書き込みトークンを得るため pull_request_target を使う
  pull_request_target:
    types: [opened, reopened, ready_for_review]

jobs:
  assign:
    # Issue: オーナー本人または bot が作成したもの。PR: オーナー本人以外が作成したもの
    if: >-
      (github.event_name == 'issues'
      && (github.actor == (vars.AUTO_ASSIGN_USER || github.repository_owner)
      || endsWith(github.actor, '[bot]')))
      || (github.event_name == 'pull_request_target'
      && github.event.pull_request.user.login
      != (vars.AUTO_ASSIGN_USER || github.repository_owner))
    runs-on: ubuntu-latest
    permissions:
      issues: write
      pull-requests: write
    steps:
      - uses: actions/github-script@v9
        env:
          ASSIGNEE: ${{ vars.AUTO_ASSIGN_USER || github.repository_owner }}
        with:
          script: |
            await github.rest.issues.addAssignees({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              assignees: [process.env.ASSIGNEE],
            })
```

アサイン先はリポジトリ変数 `AUTO_ASSIGN_USER` があればその値、なければ `github.repository_owner`。
組織所有のリポジトリでは `repository_owner` が組織名になるため、Variables に `AUTO_ASSIGN_USER` を設定する。
レビュー依頼は CODEOWNERS が担当する（Free プランの private リポジトリでは CODEOWNERS による自動レビュー依頼が効かないため、必要なら手動で依頼する）。

この workflow は PR のコードをチェックアウトしないため `pull_request_target` でも安全。
チェックアウトするステップを足す場合は、この前提が崩れるため再検討すること。
