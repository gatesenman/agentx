# AgentX — 여러 IDE에 걸친 AI 에이전트를 위한 완전한 런타임 기반

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

여러 IDE에서 AI 에이전트를 실행하기 위한 런타임 기반

> AI 코딩 에이전트를 위한 완전한 규칙, 워크플로, 기술, 메모리 시스템, 도구 체인, 자동화 구성.
> IDE별로 정리되어 있고, 자급적이며, 프로젝트에 바로 넣을 수 있습니다.
> Devin AI의 전체 작업 규칙과 런타임 동작을 본떴습니다.

[简体中文](README.md) · **English**

> 규칙 파일 자체는 중국어로 작성되어 있습니다.

## 스크린샷

![`agentx list`: 지원 IDE 목록](docs/screenshots/cli-list.png)

*`agentx list`: 지원 IDE 목록*

![Claude Code용 `agentx install`과 `agentx doctor`](docs/screenshots/cli-install-doctor.png)

*Claude Code용 `agentx install`과 `agentx doctor`*

![`agentx --help`: CLI 명령과 옵션(v1.0.0)](docs/screenshots/cli-help.png)

*`agentx --help`: CLI 명령과 옵션(v1.0.0)*

## 설치

[简体中文](README.md) · [English](README.en.md)

> AI 코딩 에이전트의 완전한 규칙, 워크플로, 스킬, 메모리 시스템, 도구 체인, 자동화 구성.
> IDE별로 나뉘어 있고, 자체 완결이며, 프로젝트에 넣으면 바로 쓸 수 있습니다.
> Devin AI의 완전한 작업 규칙과 런타임 동작을 재현합니다.

## 사용 방법

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # 여러 IDE를 한 번에

## 구성

```bash
cd /your/project
```
agentx install claude-code           # Claude Code
agentx install cursor                # Cursor
agentx install claude-code cursor    # 여러 IDE를 한 번에

## 기여

이슈와 풀 리퀘스트를 환영합니다. 자세한 내용은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요. [SECURITY.md](SECURITY.md)가 있으면 그 안내에 따라 보안 문제를 비공개로 보고하고, 참여 시 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)를 지켜 주세요.

## 라이선스

이 저장소에는 LICENSE 파일이 없어 라이선스가 지정되지 않았습니다.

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

