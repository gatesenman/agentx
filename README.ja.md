# AgentX — 複数 IDE にわたる AI エージェント向けの完全な実行基盤

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

複数 IDE で AI エージェントを動かす実行基盤

> AI コーディングエージェント向けの、完全な規則、ワークフロー、スキル、記憶システム、ツールチェーン、自動化設定。
> IDE ごとに整理され、自己完結で、プロジェクトにそのまま置けます。
> Devin AI の完全な作業規則と実行時の振る舞いに倣っています。

[简体中文](README.md) · **English**

> 規則ファイル自体は中国語で書かれています。

## スクリーンショット

![`agentx list`：対応 IDE の一覧](docs/screenshots/cli-list.png)

*`agentx list`：対応 IDE の一覧*

![Claude Code 向けの `agentx install` と `agentx doctor`](docs/screenshots/cli-install-doctor.png)

*Claude Code 向けの `agentx install` と `agentx doctor`*

![`agentx --help`：CLI のコマンドとオプション（v1.0.0）](docs/screenshots/cli-help.png)

*`agentx --help`：CLI のコマンドとオプション（v1.0.0）*

## インストール

[简体中文](README.md) · [English](README.en.md)

> AI コーディングエージェントの完全なルール、ワークフロー、スキル、記憶システム、ツールチェーン、自動化設定。
> IDE 別に整理され、自己完結しており、プロジェクトに置くだけで使えます。
> Devin AI の完全な作業ルールと実行時の振る舞いを再現しています。

## 使い方

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # 複数の IDE を一度に

## 設定

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # 複数の IDE を一度に

## 貢献

Issue とプルリクエストを歓迎します。詳細は [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。 [SECURITY.md](SECURITY.md) がある場合は、その手順に従ってセキュリティ問題を非公開で報告し、参加時は [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) を守ってください。

## ライセンス

このリポジトリには LICENSE ファイルがなく、ライセンスは未指定です。

## 版本检查与更新

- **当前版本**：见本仓库 `package.json` / `VERSION` / 应用关于对话框中的版本号。
- **检查最新版**：打开 [GitHub Releases](https://github.com/gatesenman/agentx/releases/latest)，或在桌面应用中使用 **帮助 → 检查更新…**（若提供）。
- **在线更新**：桌面安装版可从关于/帮助入口下载最新 Release 安装包并打开安装；库与 CLI 请使用对应包管理器或 `git pull` 后按文档重新安装。
- **命令行检查（可选）**：

```bash
curl -s https://api.github.com/repos/gatesenman/agentx/releases/latest | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tag_name'), d.get('html_url'))"
```

## 版权说明

Copyright © 2026 gaosichun540（ken · https://x.com/gaosichun540）

