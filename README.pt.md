# AgentX — infraestrutura de execução completa para agentes de IA em vários IDE

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Русский](README.ru.md)

Infraestrutura de execução para correr agentes de IA em vários IDE

> Regras, fluxos de trabalho, competências, sistema de memória, cadeias de ferramentas e configurações de automação completos para agentes de codificação de IA.
> Organizados por IDE, autónomos, prontos a colocar no seu projeto.
> Modelados nas regras de trabalho completas e no comportamento em tempo de execução do Devin AI.

[简体中文](README.md) · **English**

> Os próprios ficheiros de regras estão escritos em chinês.

## Capturas de ecrã

![`agentx list` a mostrar os IDEs suportados](docs/screenshots/cli-list.png)

*`agentx list` a mostrar os IDEs suportados*

![`agentx install` e `agentx doctor` para Claude Code](docs/screenshots/cli-install-doctor.png)

*`agentx install` e `agentx doctor` para Claude Code*

![`agentx --help`: comandos e opções da CLI (v1.0.0)](docs/screenshots/cli-help.png)

*`agentx --help`: comandos e opções da CLI (v1.0.0)*

## Instalação

[简体中文](README.md) · [English](README.en.md)

> Regras completas de um agente de programação com IA, fluxos de trabalho, competências, um sistema de memória, uma cadeia de ferramentas e configuração de automatização.
> Organizado por IDE, autónomo e pronto a colocar num projeto.
> Recriado a partir das regras de trabalho completas e do comportamento em execução do Devin AI.

## Utilização

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # vários IDE de uma vez

## Configuração

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # vários IDE de uma vez

## Contribuir

Issues e pull requests são bem-vindos. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Se existir [SECURITY.md](SECURITY.md), reporte problemas de segurança em privado conforme esse ficheiro, e siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) ao participar.

## Licença

Este repositório não inclui um ficheiro LICENSE, pelo que a licença não está especificada.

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

