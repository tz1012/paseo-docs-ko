---
title: Providers
description: Run installed coding agents in Paseo with native integrations, the ACP catalog, custom providers, and provider plugins.
nav: Providers
order: 12
category: Features
---

# 제공자

Paseo는 데몬 호스트에 설치하고 로그인하는 코딩 에이전트를 실행합니다. 당신은 할 수 있습니다 [병렬 작업 실행](/docs/workspaces#run-parallel-tasks) 작업 공간 전반에 걸쳐 각 세션에 대한 공급자를 선택하고 기존 계정, 구독, API 키, 구성, 기술 및 MCP 서버를 그대로 유지하면서 하나의 앱에서 변경 사항을 검토하세요.

## 제공업체의 작동 방식

공급자는 Paseo와 외부 에이전트 CLI 간의 계약입니다. 즉, 데몬이 바이너리를 시작하고, 출력을 스트리밍하고, 후속 조치를 보내고, 권한 모드와 모델을 노출하는 방법입니다. CLI는 데몬 호스트에 상주하며 로컬 하위 프로세스로 실행됩니다.

Paseo는 세 가지 방법으로 코딩 에이전트에 연결됩니다.

- **기본 공급자**: Paseo는 권한 모드 메타데이터, 세션 가져오기 및 CLI가 지원하는 사용 보고를 포함하여 11개 에이전트에 대한 구조화된 통합을 제공합니다.
- **ACP 카탈로그 에이전트**: Paseo는 [에이전트 클라이언트 프로토콜](https://agentclientprotocol.com) (ACP) 일반 어댑터를 통해. 인앱 카탈로그에는 설정에서 추가할 수 있는 37개 이상의 ACP 에이전트가 나열되어 있습니다.
- **사용자 정의 공급자 및 공급자 플러그인**: 추가 공급자 항목, 대체 API 엔드포인트, 사용자 정의 바이너리 또는 목록에 없는 ACP 에이전트를 구성합니다. [맞춤 제공업체](/docs/providers/custom)또는 빌드 및 설치 [공급자 플러그인](/docs/plugins/providers).

모든 경우에 데몬 호스트에 기본 CLI를 설치하고 인증하면 Paseo가 이를 시작합니다. 재사용 가능한 공급자, 모델 및 권한 사전 설정을 저장합니다. [에이전트 프로필](/docs/agent-profiles). 설치된 CLI가 나타나지 않으면 데몬을 검사하십시오. `PATH` 진단 출력은 다음과 같습니다. [누락된 공급자 문제 해결](/docs/troubleshooting#paseo-cannot-find-a-provider).

## 네이티브 공급자

대부분의 기본 공급자는 데몬 호스트에 CLI를 설치하고 로그인한 후 Paseo에 자동으로 나타납니다. 설정 단계, 권한 모드 및 기본값을 보려면 공급자 페이지를 엽니다.

| 공급자                                         | CLI                         | 가용성       | 요약                                                           |
| ------------------------------------------------ | --------------------------- | ------------------ | ----------------------------------------------------------------- |
| [반중력](/docs/providers/antigravity)       | `agy` (`agy acp`)           | 기본적으로 활성화됨 | ACP를 통한 Google의 Antigravity CLI.                                |
| [클로드 코드](/docs/providers/claude-code)       | `claude`                    | 기본적으로 활성화됨 | Claude Agent SDK를 통한 Anthropic의 코딩 에이전트입니다.            |
| [코덱스](/docs/providers/codex)                   | `codex`                     | 기본적으로 활성화됨 | 앱 서버 인터페이스를 통한 OpenAI의 작업 공간 에이전트.        |
| [fx](/docs/providers/fx)                         | `fx` (`fx acp`)             | 설정에서 추가  | ACP를 통한 Vercel Labs의 코딩 에이전트.                               |
| [GitHub 코파일럿](/docs/providers/github-copilot) | `copilot` (`copilot --acp`) | 기본적으로 활성화됨 | ACP를 통한 GitHub의 AI 쌍 프로그래머.                             |
| [장갑보병](/docs/providers/hoplite)               | `hoplite` (`hoplite acp`)   | 설정에서 추가  | ACP를 통한 클라우드 코딩 에이전트.                                      |
| [미스트랄 바이브](/docs/providers/mistral-vibe)     | `vibe-acp`                  | 기본적으로 활성화됨 | ACP를 통한 Mistral의 코딩 에이전트.                                  |
| [뮤즈코드](/docs/providers/muse-code)           | `muse` (`muse serve`)       | 기본적으로 활성화됨 | MSP를 통한 Meta의 터미널 코딩 에이전트.                            |
| [Oh My Pi](/docs/providers/omp)                  | `omp`                       | 기본적으로 꺼짐     | 다중 공급자 코딩 에이전트. 설정에서 활성화하거나 `config.json`. |
| [오픈코드](/docs/providers/opencode)             | `opencode`                  | 기본적으로 활성화됨 | 오픈 소스 코딩 도우미.                                     |
| [Pi](/docs/providers/pi)                         | `pi`                        | 기본적으로 활성화됨 | 최소 터미널 코딩 에이전트.                                    |

## ACP 카탈로그 에이전트

Paseo는 다음을 말하는 에이전트를 운영합니다. [에이전트 클라이언트 프로토콜](https://agentclientprotocol.com) (ACP). 인앱 카탈로그에는 추가할 준비가 된 37개 이상의 에이전트가 나열되어 있습니다.

카탈로그에서 하나를 추가하려면:

1. 에이전트가 실행되지 않는 경우 `npx` or `uvx`, 데몬 호스트에 CLI를 설치합니다.
2. Paseo에서 **설정 → 호스트 → 공급자**를 엽니다.
3. **+ 공급자**를 선택하고 에이전트를 찾은 다음 **추가**를 선택합니다.

다음을 통해 실행되는 항목 `npx` or `uvx` 데몬 호스트에서는 해당 도구만 필요합니다. CLI가 누락된 경우 공급자 페이지에 **설치되지 않음**이 표시되고 **설치**에는 설치 지침이 열립니다.

- [앰프](https://github.com/tao12345666333/amp-acp), 프론티어 코딩 에이전트.
- [오기 CLI](https://www.augmentcode.com/), 컨텍스트 엔진의 지원을 받는 Augment Code의 에이전트입니다.
- [자동핸드코드](https://www.autohand.ai/cli/), Autohand AI의 코딩 에이전트입니다.
- [클라인](https://cline.bot/cli), 자율 코딩 에이전트.
- [코드버디 코드](https://www.codebuddy.cn/cli/), Tencent Cloud의 코딩 도구입니다.
- [CodeWhale](https://codewhale.net/), DeepSeek V4용 터미널 코딩 에이전트 및 개방형 모델.
- [피질 코드](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code-cli), Snowflake의 코딩 에이전트.
- [부식 에이전트](https://github.com/Corust-ai/corust-agent-release/releases), Rust 중심의 코딩 파트너.
- [까마귀 CLI](https://crow-ai.dev/), 최소 ACP 네이티브 코딩 에이전트.
- [커서](https://cursor.com/docs/cli/overview), 커서의 코딩 에이전트.
- [DeepAgent](https://docs.langchain.com/oss/javascript/deepagents/overview), LangChain 기반 코딩 에이전트.
- [데빈 CLI](https://cli.devin.ai/docs), 터미널에 대한 Cognition의 Devin.
- [DimCode](https://dimcode.dev/docs/acp.html), 다중 모델 코딩 에이전트.
- [디랙](https://dirac.run), 해시 앵커 병렬 편집 기능을 갖춘 오픈 소스 에이전트입니다.
- [팩토리 드로이드](https://factory.ai/product/cli), Factory AI의 코딩 에이전트입니다.
- [빠른 에이전트](https://fast-agent.ai/acp/), 다중 공급자 코딩 에이전트.
- [가재코드](https://gajae-code.com), 돌연변이 전 계획 워크플로를 갖춘 구독 기반 코딩 에이전트입니다.
- [제미니 CLI](https://geminicli.com), Google의 공식 Gemini CLI입니다.
- [GLM 에이전트](https://github.com/stefandevo/glm-acp-agent), Zhipu AI의 GLM 코딩 에이전트.
- [거위](https://block.github.io/goose/), Block의 로컬 오픈 소스 AI 에이전트. Paseo는 goose가 모델 인벤토리 검색을 지원할 때 goose에 구성된 모든 공급자의 모델을 나열합니다.
- [그록](https://docs.x.ai/build/overview), xAI의 Grok Build 에이전트 코딩 CLI.
- [헤르메스 에이전트](https://hermes-agent.nousresearch.com/docs/user-guide/features/acp), 누스리서치의 자기개선제입니다. Paseo는 각 터미널 호출의 전체 명령을 보여줍니다.
- [주니](https://junie.jetbrains.com/docs/junie-cli-acp.html), JetBrains의 코딩 에이전트.
- [킬로 코드](https://kilo.ai/docs/code-with-ai/platforms/cli), 오픈 소스 코딩 에이전트.
- [키미 코드 CLI](https://github.com/MoonshotAI/kimi-code), Moonshot AI의 코딩 도우미입니다.
- [키로 CLI](https://kiro.dev/docs/cli/acp/), Amazon의 코딩 에이전트.
- [미니맥스 코드](https://agent.minimax.io), MiniMax의 터미널 코딩 에이전트입니다.
- [미니언 코드](https://github.com/femto/minion-code), 미니언 프레임워크 코딩 에이전트.
- [노바](https://www.compassap.ai/portfolio/nova.html), Compass AI의 소프트웨어 엔지니어.
- [풀사이드](https://docs.poolside.ai/cli/pool), 풀사이드의 코딩 에이전트입니다.
- [코데르](https://qoder.com), 에이전트 코딩 도우미.
- [퀀 코드](https://qwenlm.github.io/qwen-code-docs/en/users/overview), Alibaba의 Qwen 코딩 도우미.
- [SiGit 코드](https://github.com/getsigit/sigit), 선택적 온디바이스 LLM을 갖춘 로컬 우선 코딩 에이전트입니다.
- [스택팩](https://stakpak.dev/), Rust 기반 DevOps 에이전트.
- [TRAE CLI](https://docs.trae.cn/cli_get-started-with-trae-cli), ByteDance의 공식 TRAE 코딩 에이전트입니다.
- [VT 코드](https://github.com/vinhnx/VTCode/blob/main/docs/guides/zed-acp.md), 오픈 소스 다중 공급자 코딩 에이전트.

인앱 카탈로그는 이 목록의 버전 고정 소스이며, [paseo.sh/agents](/agents) 지원되는 코딩 에이전트에 대한 전용 페이지를 제공합니다. 다음을 통해 목록에 없는 ACP 에이전트를 추가하세요. [맞춤형 ACP 제공업체](/docs/providers/custom#acp-providers).
