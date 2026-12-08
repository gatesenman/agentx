# AgentX — vollständige Laufzeitinfrastruktur für KI-Agenten über IDEs hinweg

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt.md) · [Русский](README.ru.md)

Laufzeitinfrastruktur zum Ausführen von KI-Agenten über IDEs hinweg

> Vollständige Regeln, Arbeitsabläufe, Fähigkeiten, Gedächtnissystem, Werkzeugketten und Automatisierungskonfigurationen für KI-Codierungsagenten.
> Nach IDE geordnet, in sich geschlossen, direkt in Ihr Projekt einfügbar.
> An den vollständigen Arbeitsregeln und dem Laufzeitverhalten von Devin AI orientiert.

[简体中文](README.md) · **English**

> Die Regeldateien selbst sind auf Chinesisch geschrieben.

## Screenshots

![`agentx list` mit unterstützten IDEs](docs/screenshots/cli-list.png)

*`agentx list` mit unterstützten IDEs*

![`agentx install` und `agentx doctor` für Claude Code](docs/screenshots/cli-install-doctor.png)

*`agentx install` und `agentx doctor` für Claude Code*

![`agentx --help`: CLI-Befehle und Optionen (v1.0.0)](docs/screenshots/cli-help.png)

*`agentx --help`: CLI-Befehle und Optionen (v1.0.0)*

## Installation

[简体中文](README.md) · [English](README.en.md)

> Vollständige Regeln eines KI-Programmieragenten, Arbeitsabläufe, Fähigkeiten, ein Gedächtnissystem, eine Werkzeugkette und Automatisierungskonfiguration.
> Nach IDE gegliedert, in sich geschlossen und bereit, in ein Projekt gelegt zu werden.
> Nachgebildet nach den vollständigen Arbeitsregeln und dem Laufzeitverhalten von Devin AI.

## Verwendung

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # mehrere IDEs auf einmal

## Konfiguration

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # mehrere IDEs auf einmal

## Mitwirken

Issues und Pull Requests sind willkommen. Siehe [CONTRIBUTING.md](CONTRIBUTING.md). Falls [SECURITY.md](SECURITY.md) vorhanden ist, melden Sie Sicherheitsprobleme vertraulich gemäß dieser Datei, und halten Sie sich beim Mitwirken an [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Lizenz

Dieses Repository enthält keine LICENSE-Datei; die Lizenz ist daher nicht angegeben.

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

