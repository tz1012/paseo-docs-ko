---
title: Related projects
description: Community-built plugins, integrations, and hosting setups for Paseo.
nav: Related projects
order: 91
category: Community
---

# 관련 프로젝트

Paseo를 확장하는 커뮤니티 기반 플러그인, 편집기 통합 및 호스팅 설정입니다.

## 플러그인

검토된 커뮤니티 플러그인을 찾아보세요. [플러그인 레지스트리](/plugins). 직접 빌드하고 게시하려면 다음을 참조하세요. [플러그인](/docs/plugins).

플러그인은 전체 로컬 액세스로 샌드박스 처리되지 않은 상태로 실행됩니다. 플러그인을 설치하기 전에 플러그인 목록과 소스 코드를 검토하세요.

## 도구 및 통합

| 프로젝트                                                                                      | 기능                                                                                                                         |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| [VS Code용 Paseo](https://marketplace.visualstudio.com/items?itemName=hinnes.paseo-vscode) | VS Code에서 일치하는 Paseo 프로젝트 또는 작업 트리를 열고 에이전트 채팅, 파일 언급 및 편집기 링크를 추가합니다.                        |
| [VS Code 웹 플러그인](https://github.com/itsjustanks/paseo-plugin-vscode-web)                 | 라이브 Paseo 작업 트리를 엽니다. `vscode.dev` 헤드리스 호스트의 작업공간을 포함하여 VS Code 터널을 통해.                        |
| [Paseo 아이콘](https://github.com/gpambrozio/paseo-menubar)                                    | macOS 메뉴 표시줄에 Paseo 호스트 전체의 작업 공간 상태를 표시하고 한 번의 클릭으로 작업 공간을 엽니다.                                |
| [Paseo 크로스 데몬 통신](https://github.com/xpufx/paseo-cross-daemon-comms)                | 에이전트가 MCP 서버를 통해 다른 Paseo 데몬의 에이전트와 통신할 수 있도록 합니다.                                                   |
| [Paseo 반중력 ACP](https://github.com/tiezbro/paseo-agy-acp)                            | Paseo 관련 컨텍스트, 권한 및 동시성 처리를 사용하여 ACP를 통해 Google Antigravity CLI를 Paseo에 연결합니다.            |
| [데스비오](https://github.com/cleiter/desvio)                                                  | 에이전트를 사용하여 새로운 충돌을 해결하고 Git rerere를 사용하여 알려진 해결 방법을 재생하여 일련의 분기에서 개인 포크를 다시 빌드합니다. |

## 호스팅 및 인프라

| 프로젝트                                                                     | 기능                                                                                                                                                             |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Paseo 자체 호스팅](https://github.com/blockfeed/paseo-selfhosted)          | Paseo 웹 UI와 로컬 데몬을 Docker 배포로 패키징합니다.                                                                                                     |
| [Devbox 함대](https://github.com/omrihaviv/devbox-fleet)                   | Paseo, 코딩 에이전트, Tailscale 액세스를 통해 개발자별 GCP devbox를 프로비저닝하고 유지관리합니다.                                                                     |
| [Paseo Vercel 샌드박스](https://github.com/vercel-labs/paseo-vercel-sandbox) | Vercel AI Gateway를 통해 Codex, Claude Code, OpenCode 또는 Pi를 사용하여 Paseo 데몬을 실행하는 영구 Vercel Sandbox를 생성합니다. 각 샌드박스를 원격 Paseo 호스트로 연결합니다. |
