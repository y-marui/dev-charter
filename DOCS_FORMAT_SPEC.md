---
description: "docs/ 配下の各ファイル（architecture.md・file-map.md・maintenance.md など）の書式。AI が全件探索せずに必要な情報へ届くよう、各ファイルの見出し・表・記載項目を定める。DOCS_STRUCTURE.md の分割ファイルで、docs/ のファイルを新設・書き直すときに読む"
read_when: "docs/ 配下の architecture.md・file-map.md などの書式を決める・確認するとき"
---

# docs/ File Format Specification

> Docs Structure（[DOCS_STRUCTURE.md](DOCS_STRUCTURE.md)）の「Format Specification」節を分離したファイル。

各ファイルのフォーマットを統一することで、AI が全件探索せずに必要な情報に直接アクセスできる。

## docs/architecture.md

```markdown
# Architecture

## Overview
<!-- プロジェクト全体像を3行以内で記述 -->

## Entry Points
- `パス/ファイル` — 説明

## Directory Structure
| ディレクトリ | 役割 |
|---|---|
| `src/` | ... |

## Key Dependencies
| ライブラリ / モジュール | 用途 |
|---|---|
| `requests` | HTTP クライアント |
```

- Overview は3行以内
- ファイルレベルの詳細は記載しない（`file-map.md` に委譲）
- 主要な依存のみ列挙し、全依存を網羅しない

## docs/file-map.md

```markdown
# File Map

_最終更新: YYYY-MM-DD_

## [モジュール / 機能名]
| ファイル | 役割 | 主な依存先 |
|---|---|---|
| `src/foo.py` | 説明 | `src/bar.py` |
```

- 全ファイルを網羅しなくてよい。AI が参照・編集したファイルを順次追記する
- 未探索ファイルは記載しない（不正確な記述を避ける）
- 更新のたびに `最終更新` 日付を更新する
