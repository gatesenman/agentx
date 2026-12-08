# AgentX — полная инфраструктура выполнения для ИИ-агентов в разных IDE

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · **Русский**

Инфраструктура выполнения для запуска ИИ-агентов в разных IDE

> Полные правила, рабочие процессы, навыки, система памяти, цепочки инструментов и конфигурации автоматизации для ИИ-агентов программирования.
> Организованы по IDE, самодостаточны, можно сразу положить в проект.
> Смоделированы по полным рабочим правилам и поведению во время выполнения Devin AI.

[简体中文](README.md) · **English**

> Сами файлы правил написаны на китайском.

## Снимки экрана

![`agentx list`: список поддерживаемых IDE](docs/screenshots/cli-list.png)

*`agentx list`: список поддерживаемых IDE*

![`agentx install` и `agentx doctor` для Claude Code](docs/screenshots/cli-install-doctor.png)

*`agentx install` и `agentx doctor` для Claude Code*

![`agentx --help`: команды и параметры CLI (v1.0.0)](docs/screenshots/cli-help.png)

*`agentx --help`: команды и параметры CLI (v1.0.0)*

## Установка

[简体中文](README.md) · [English](README.en.md)

> Полные правила ИИ-агента для программирования, рабочие процессы, навыки, система памяти, цепочка инструментов и конфигурация автоматизации.
> Разложено по IDE, самодостаточно и готово к помещению в проект.
> Воспроизведено по полным рабочим правилам и поведению во время выполнения Devin AI.

## Использование

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # несколько IDE сразу

## Конфигурация

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # несколько IDE сразу

## Участие

Приветствуются обращения и запросы на слияние. См. [CONTRIBUTING.md](CONTRIBUTING.md). Если есть [SECURITY.md](SECURITY.md), сообщайте о проблемах безопасности конфиденциально по описанной там процедуре и соблюдайте [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Лицензия

В этом репозитории нет файла LICENSE, поэтому лицензия не указана.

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

