# AgentX — 多 IDE AI 智能體完整運行基礎設施

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

多 IDE AI 智能體運行基礎設施

> 完整的 AI 編程智能體規則、工作流、技能、記憶系統、工具鏈、自動化配置。
> 按 IDE 分類，自包含，直接放進項目即可使用。
> 復刻自 Devin AI 的完整工作規則和運行時行爲。

| 目錄 | IDE / 工具 | 核心文件 | 安裝方式 |
|------|-----------|---------|---------|
| `claude-code/` | Claude Code (Anthropic) | `CLAUDE.md` | 複製到項目根目錄 |
| `cursor/` | Cursor IDE | `.cursorrules` + `.cursor/rules/` | 複製到項目根目錄 |
| `windsurf/` | Windsurf (Cascade) | `.windsurfrules` + `.windsurf/rules/` | 複製到項目根目錄 |
| `copilot/` | GitHub Copilot | `AGENTS.md` + `.github/` | 複製到項目根目錄 |
| `codex/` | OpenAI Codex CLI | `AGENTS.md` | 複製到項目根目錄或 `~/.codex/` |
| `devin/` | Devin 平臺 | `.devin/skills/` | 複製到倉庫，git push |
| `cline/` | Cline (VS Code) | `.clinerules/` | 複製到項目根目錄 |
| `codebuddy/` | CodeBuddy (騰訊雲) | `CODEBUDDY.md` + `.codebuddy/rules/` | 複製到項目根目錄 |
| `augment/` | Augment Code | `.augment/rules/` | 複製到項目根目錄 |
| `aider/` | Aider | `.aider.conf.yml` + `CONVENTIONS.md` | 複製到項目根目錄 |
| `roo-code/` | Roo Code | `.roo/rules/` | 複製到項目根目錄 |
| `amazon-q/` | Amazon Q Developer | `.amazonq/rules/` | 複製到項目根目錄 |
| `qodo/` | Qodo (原 Qodo Gen) | `AGENTS.md` + `.qodo/agents/` | 複製到項目根目錄 |

```bash
curl -fsSL https://raw.githubusercontent.com/gatesenman/agentx/main/cli/install.sh | bash

agentx list

```

## 介面截圖

![`agentx list`：已支持的 IDE 列表](docs/screenshots/cli-list.png)

*`agentx list`：已支持的 IDE 列表*

![`agentx install` 與 `agentx doctor`（Claude Code）](docs/screenshots/cli-install-doctor.png)

*`agentx install` 與 `agentx doctor`（Claude Code）*

![`agentx --help`：命令與選項（v1.0.0）](docs/screenshots/cli-help.png)

*`agentx --help`：命令與選項（v1.0.0）*

## 安裝

[簡體中文](README.md) · [English](README.en.md)

> 完整的 AI 編程智能體規則、工作流、技能、記憶系統、工具鏈、自動化配置。
> 按 IDE 分類，自包含，直接放進項目即可使用。
> 復刻自 Devin AI 的完整工作規則和運行時行爲。

## 使用說明

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # several IDEs at once

## 設定

```bash
cd /你的項目
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # 同時安裝多個 IDE

## 貢獻

歡迎透過 Issue 和 Pull Request 參與，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。安全問題請按 [SECURITY.md](SECURITY.md) 私下回報。參與時請遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全性

請透過 [GitHub Security Advisories](https://github.com/gatesenman/agentx/security/advisories/new) 私下回報安全漏洞，不要在公開 Issue 中回報。詳見 [SECURITY.md](SECURITY.md)。

## 授權條款

本專案使用 MIT 授權條款。詳見 [LICENSE](LICENSE) 檔案。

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

