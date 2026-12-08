# AgentX — 多 IDE AI 智能体完整运行基础设施

[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

多 IDE AI 智能体运行基础设施

> 完整的 AI 编程智能体规则、工作流、技能、记忆系统、工具链、自动化配置。
> 按 IDE 分类，自包含，直接放进项目即可使用。
> 复刻自 Devin AI 的完整工作规则和运行时行为。

| 目录 | IDE / 工具 | 核心文件 | 安装方式 |
|------|-----------|---------|---------|
| `claude-code/` | Claude Code (Anthropic) | `CLAUDE.md` | 复制到项目根目录 |
| `cursor/` | Cursor IDE | `.cursorrules` + `.cursor/rules/` | 复制到项目根目录 |
| `windsurf/` | Windsurf (Cascade) | `.windsurfrules` + `.windsurf/rules/` | 复制到项目根目录 |
| `copilot/` | GitHub Copilot | `AGENTS.md` + `.github/` | 复制到项目根目录 |
| `codex/` | OpenAI Codex CLI | `AGENTS.md` | 复制到项目根目录或 `~/.codex/` |
| `devin/` | Devin 平台 | `.devin/skills/` | 复制到仓库，git push |
| `cline/` | Cline (VS Code) | `.clinerules/` | 复制到项目根目录 |
| `codebuddy/` | CodeBuddy (腾讯云) | `CODEBUDDY.md` + `.codebuddy/rules/` | 复制到项目根目录 |
| `augment/` | Augment Code | `.augment/rules/` | 复制到项目根目录 |
| `aider/` | Aider | `.aider.conf.yml` + `CONVENTIONS.md` | 复制到项目根目录 |
| `roo-code/` | Roo Code | `.roo/rules/` | 复制到项目根目录 |
| `amazon-q/` | Amazon Q Developer | `.amazonq/rules/` | 复制到项目根目录 |
| `qodo/` | Qodo (原 Qodo Gen) | `AGENTS.md` + `.qodo/agents/` | 复制到项目根目录 |

```bash
curl -fsSL https://raw.githubusercontent.com/gatesenman/agentx/main/cli/install.sh | bash

agentx list

```

## 界面截图

![`agentx list`：已支持的 IDE 列表](docs/screenshots/cli-list.png)

*`agentx list`：已支持的 IDE 列表*

![`agentx install` 与 `agentx doctor`（Claude Code）](docs/screenshots/cli-install-doctor.png)

*`agentx install` 与 `agentx doctor`（Claude Code）*

![`agentx --help`：命令与选项（v1.0.0）](docs/screenshots/cli-help.png)

*`agentx --help`：命令与选项（v1.0.0）*

## 安装

[简体中文](README.md) · [English](README.en.md)

> 完整的 AI 编程智能体规则、工作流、技能、记忆系统、工具链、自动化配置。
> 按 IDE 分类，自包含，直接放进项目即可使用。
> 复刻自 Devin AI 的完整工作规则和运行时行为。

## 使用说明

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # several IDEs at once

## 配置

```bash
cd /你的项目
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # 同时安装多个 IDE

## 贡献

欢迎通过 Issue 和 Pull Request 参与，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。参与时请遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全

请通过 [GitHub Security Advisories](https://github.com/gatesenman/agentx/security/advisories/new) 私下报告安全漏洞，不要在公开 Issue 中报告。详见 [SECURITY.md](SECURITY.md)。

## 许可证

本项目使用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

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

