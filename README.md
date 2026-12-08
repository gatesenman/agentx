# AgentX — complete runtime infrastructure for AI agents across IDEs

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Runtime infrastructure for running AI agents across IDEs

> Complete rules, workflows, skills, memory system, tool chains and automation configs for AI coding agents.
> Organized per IDE, self-contained, drop straight into your project.
> Modeled on Devin AI's full working rules and runtime behaviour.

[简体中文](README.md) · **English**

> The rule files themselves are written in Chinese.

## Screenshots

![`agentx list` showing supported IDEs](docs/screenshots/cli-list.png)

*`agentx list` showing supported IDEs*

![`agentx install` and `agentx doctor` for Claude Code](docs/screenshots/cli-install-doctor.png)

*`agentx install` and `agentx doctor` for Claude Code*

![`agentx --help` showing CLI commands and options (v1.0.0)](docs/screenshots/cli-help.png)

*`agentx --help` showing CLI commands and options (v1.0.0)*

## Installation

[简体中文](README.md) · [English](README.en.md)

> Complete AI coding-agent rules, workflows, skills, a memory system, a toolchain, and automation configuration.
> Organized by IDE, self-contained, and ready to drop into a project.
> Recreated from Devin AI’s full working rules and runtime behavior.

## Usage

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # several IDEs at once

## Configuration

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # several IDEs at once

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Please report security issues privately as described in [SECURITY.md](SECURITY.md), and follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) when participating.

## Security

Please report vulnerabilities privately via [GitHub Security Advisories](https://github.com/gatesenman/agentx/security/advisories/new). Do not open public issues for security reports. See [SECURITY.md](SECURITY.md).

## License

This project is licensed under the MIT license. See the [LICENSE](LICENSE) file for details.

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

