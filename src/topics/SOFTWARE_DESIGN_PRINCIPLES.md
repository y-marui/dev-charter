---
description: "ソフトウェア・製品の設計原則。開発哲学（小さなツール、ローカルファースト、依存最小化、オフライン優先）、CLI に最低限必要なユーザビリティ（--help・--version・シェル補完）、エクスポート・バックアップファイルの既定名を定める。アプリや CLI を設計するときに読む"
---

# Software Design Principles

ソフトウェア・製品を設計するときに適用する原則。プロジェクト種別を問わない
変更の原則は [PRINCIPLES.md](../PRINCIPLES.md) を参照。

## Development Philosophy
- まず小さなツールを構築する
- ローカルファーストのデザインを優先する
- インフラストラクチャを最小限に保つ
- 依存関係を最小限にし、オフラインで使えることを優先する

## CLI Usability

言語・フレームワークによらず、CLIコマンドを実装する場合の最低限のユーザビリティ方針。実装の詳細は言語別のtopicsファイル（Pythonは[PYTHON_CLI.md](python/PYTHON_CLI.md)）を参照。

- **MUST**：`--help` を実装する
- **MUST**：`--version` を実装する
- **SHOULD**：短縮形 `-h`（help）を提供する
- **SHOULD**：version の短縮形は `-V`（大文字）を標準とする。`-v` は verbose 等と衝突しやすいため避ける。フレームワーク・既存慣習と明確に衝突する場合のみ例外とする
- **SHOULD**：少なくとも zsh 向けの shell completion を提供する。bash/fish 等もフレームワーク側で容易に提供できる場合は併せて検討する

## Backup File Naming

エクスポート・バックアップの既定ファイル名は `<アプリ名>-<YYYY-MM-DD>.<拡張子>` とする
（例：`steady-loop-2026-07-22.json`）。アプリ名はリポジトリ名から技術スタックの接頭語
（`swift-`・`chrome-` 等）を除いた小文字のケバブケース、日付は書き出し時のローカル日付とする。
`backup`・`export` などの用途語は名前に足さない。
