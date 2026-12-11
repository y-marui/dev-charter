---
description: "AI_COLLABORATION_RULES.md の CLI ハンドオフ運用から、Claude Code と MCP の直結へ移行する方針。Codex の MCP サーバ化、GitHub MCP Server の認証、Copilot CLI・coding agent・Ollama の扱いを記す。AI ツールの連携方法を変更・確認するときに読む"
read_when: "Codex・GitHub・Copilot・Ollama を Claude Code から呼び出す方法を確認・変更するとき"
---

# Migration to Direct MCP Integration

> [AI_CONTEXT.md](../AI_CONTEXT.md) の「AI Tool Assignments」から分割した詳細。

`AI_COLLABORATION_RULES.md` は人間が CLI を個別に叩いてハンドオフする運用を前提に
書かれているが、CLI の対話待ち（stdin blocking）を避けるため、Claude Code から MCP
経由で Codex・GitHub 操作を直結する方向に移行中（本文はまだ更新されていない）。

`AI_COLLABORATION_RULES.md` は人間が CLI を個別に叩いてハンドオフする運用を前提に
書かれているが、CLI の対話待ち（stdin blocking）を避けるため、Claude Code から MCP
経由で Codex・GitHub 操作を直結する方向に移行中（本文はまだ更新されていない）。

- Codex: `codex mcp-server`（stdio）で MCP サーバ化できる
- GitHub 操作: 公式ホスト型 GitHub MCP Server（`https://api.githubcopilot.com/mcp/`）を使う。
  OAuth 動的クライアント登録に非対応のため、`gh auth token` の Bearer ヘッダーで認証する
  （`gh auth login` でトークンが失効・再発行されたら MCP サーバーの再登録が必要）
- GitHub Copilot CLI は「MCP サーバとして公開する」モードを持たない
  （`mcp` サブコマンドは外部サーバに繋ぐクライアント管理のみ）。ヘッドレス CLI 呼び出し
  （`copilot -p ... --allow-all-tools`）で運用する
- GitHub Copilot coding agent（非同期・クラウド実行）は GitHub MCP Server の
  `assign_copilot_to_issue` ツール、または `gh issue edit --add-assignee copilot-swe-agent`
  で起動する。投げた後は非同期で PR が立つのを待つ形で、Codex MCP のような同期応答ではない
- ローカル LLM（Ollama）は MCP 化不要。別 PC で動かし続け、`OLLAMA_HOST` をそのマシンに
  向ける運用のままでよい
- 「Codex による独立レビュー」「最終承認は人間」という原則は MCP 直結にしても維持できる
  （Codex には生の差分を渡し、生のレビュー結果をユーザーに見せる運用にすればよい）
