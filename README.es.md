# AgentX — infraestructura de ejecución completa para agentes de IA en varios IDE

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Infraestructura de ejecución para hacer correr agentes de IA en varios IDE

> Reglas, flujos de trabajo, habilidades, sistema de memoria, cadenas de herramientas y configuraciones de automatización completos para agentes de codificación de IA.
> Organizados por IDE, autónomos, listos para soltar en su proyecto.
> Modelados a partir de las reglas de trabajo completas y el comportamiento en tiempo de ejecución de Devin AI.

[简体中文](README.md) · **English**

> Los propios archivos de reglas están escritos en chino.

## Capturas de pantalla

![`agentx list` mostrando los IDE compatibles](docs/screenshots/cli-list.png)

*`agentx list` mostrando los IDE compatibles*

![`agentx install` y `agentx doctor` para Claude Code](docs/screenshots/cli-install-doctor.png)

*`agentx install` y `agentx doctor` para Claude Code*

![`agentx --help`: comandos y opciones de la CLI (v1.0.0)](docs/screenshots/cli-help.png)

*`agentx --help`: comandos y opciones de la CLI (v1.0.0)*

## Instalación

[简体中文](README.md) · [English](README.en.md)

> Reglas completas de un agente de programación con IA, flujos de trabajo, habilidades, un sistema de memoria, una cadena de herramientas y configuración de automatización.
> Organizado por IDE, autónomo y listo para dejarlo en un proyecto.
> Recreado a partir de las reglas de trabajo completas y el comportamiento en ejecución de Devin AI.

## Uso

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # varios IDE a la vez

## Configuración

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # varios IDE a la vez

## Contribuir

Se aceptan incidencias y solicitudes de incorporación. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Si existe [SECURITY.md](SECURITY.md), informe los problemas de seguridad en privado según ese documento, y siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) al participar.

## Licencia

Este repositorio no incluye un archivo LICENSE, por lo que la licencia no está especificada.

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

