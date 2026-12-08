# AgentX — infrastructure d'exécution complète pour les agents IA à travers les IDE

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Infrastructure d'exécution pour faire tourner des agents IA à travers les IDE

> Règles, flux de travail, compétences, système de mémoire, chaînes d'outils et configurations d'automatisation complets pour les agents de codage IA.
> Organisés par IDE, autonomes, à déposer directement dans votre projet.
> Modelés sur les règles de travail complètes et le comportement d'exécution de Devin AI.

[简体中文](README.md) · **English**

> Les fichiers de règles eux-mêmes sont rédigés en chinois.

## Captures d'écran

![`agentx list` affichant les IDE pris en charge](docs/screenshots/cli-list.png)

*`agentx list` affichant les IDE pris en charge*

![`agentx install` et `agentx doctor` pour Claude Code](docs/screenshots/cli-install-doctor.png)

*`agentx install` et `agentx doctor` pour Claude Code*

![`agentx --help` : commandes et options de la CLI (v1.0.0)](docs/screenshots/cli-help.png)

*`agentx --help` : commandes et options de la CLI (v1.0.0)*

## Installation

[简体中文](README.md) · [English](README.en.md)

> Règles complètes d'un agent de programmation IA, flux de travail, compétences, un système de mémoire, une chaîne d'outils et une configuration d'automatisation.
> Organisé par IDE, autonome, et prêt à être déposé dans un projet.
> Recréé à partir des règles de travail complètes et du comportement d'exécution de Devin AI.

## Utilisation

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # plusieurs IDE à la fois

## Configuration

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # plusieurs IDE à la fois

## Contribution

Les issues et les pull requests sont les bienvenues. Voir [CONTRIBUTING.md](CONTRIBUTING.md). Si [SECURITY.md](SECURITY.md) existe, signalez les problèmes de sécurité en privé selon ce document, et respectez [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) lorsque vous participez.

## Licence

Ce dépôt n'inclut pas de fichier LICENSE ; la licence n'est donc pas spécifiée.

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

