---
title: MCP server
description: Configure built-in Paseo agent tools, provider tool policies, and the external HTTP MCP server with Bearer tokens, OAuth 2.1, and isolated tunnels.
nav: MCP server
order: 33
category: Automate
---

# MCP 서버

Paseo는 Paseo 내부에서 실행되는 에이전트를 위한 내장 Paseo 도구와 Paseo 외부 클라이언트를 위한 선택적 외부 HTTP MCP 서버라는 두 위치에 자동화 표면을 노출합니다. 사용 [MCP 도구 참조](/docs/reference/mcp) 모든 도구 이름, 범위, 매개변수 및 권한 요구 사항에 대해

## 내장된 Paseo 도구

Paseo가 시작한 에이전트는 Paseo의 내장 도구 카탈로그를 자동으로 수신합니다(`daemon.tools.enabled: true` 기본적으로). 카탈로그에는 4개 그룹에 걸쳐 71개의 내장 도구와 설치된 플러그인에 등록된 모든 도구가 포함되어 있습니다.

| 설정                              | 기본값 | 포함된 도구                                                                                                                          |
| ------------------------------------ | ------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `daemon.tools.enabled`               | `true`  | Paseo 실행 에이전트에 내장된 Paseo 도구 및 플러그인 도구를 위한 마스터 스위치입니다.                                                       |
| `daemon.tools.groups.orchestration`  | `true`  | 호스트, 제공업체, 프로필, [작업 공간](/docs/reference/mcp#workspaces), [대리인](/docs/reference/mcp#agents), 스크립트 및 터미널. |
| `daemon.tools.groups.schedules`      | `true`  | [일정 및 하트비트](/docs/reference/mcp#schedules-and-heartbeats).                                                               |
| `daemon.tools.groups.changeRequests` | `true`  | 풀 요청 및 병합 요청 감시.                                                                                                 |
| `daemon.tools.groups.browser`        | `false` | [브라우저 도구](/docs/reference/mcp#browser-tools) (요구 [브라우저 자동화](/docs/browser)).                                      |

**설정 → 호스트 → 도구 및 프롬프트** **도구 활성화** 또는 아래에서 이러한 토글을 관리하세요. `daemon.tools` in [`config.json`](/docs/reference/configuration#configjson). If `daemon.tools` 결석, Paseo는 오래된 것을 읽습니다 `daemon.mcp.injectIntoAgents` 그리고 `daemon.browserTools.enabled` 설정. 도구 설정을 변경한 후 새 에이전트를 시작하거나 기존 에이전트를 다시 로드하세요.

Paseo는 Claude, Pi, OpenCode 및 Oh My Pi를 위해 기본적으로 프로세스 내 도구를 제공합니다. 다른 공급자는 데몬의 내부 HTTP 끝점(`/_internal/mcp/agents`)는 에이전트별 256비트 기능 토큰으로 인증됩니다. Claude는 Claude Agent SDK를 통해 프로세스 내 내장 도구를 받기 때문에 내장 도구는 추가 구성 없이 이전 Claude Code 바이너리에서 작동합니다. Paseo에서 삽입한 외부 HTTP 또는 stdio MCP 서버(예: 사용자 정의 또는 플러그인 MCP 서버)에는 Claude Code가 필요합니다. `2.1.326` 또는 나중에. 이전 바이너리에서 Paseo는 내장된 도구와 기능을 유지하면서 세션 경고가 있는 외부 서버를 건너뜁니다. `.mcp.json` 활동적입니다.

작업 공간은 작업이 실행되는 위치를 결정하고 친자 관계는 작업을 소유할 사람을 결정합니다.

- 에이전트가 전화함 `create_agent` 없이 `workspaceId` 자체 작업 영역에서 하위 에이전트를 시작합니다.
- 합격 `workspaceId` 상위 에이전트에서 분리하지 않고 해당 하위 에이전트를 다른 작업 영역에 배치합니다.
- 외부 MCP 호출자 `workspaceId` 새로운 로컬 작업 공간을 얻습니다.

## Paseo 도구를 공급자별로 제한

사용 `agents.providers.<id>.paseoTools` 서로 다른 공급자 구성이 내장 도구 카탈로그의 서로 다른 하위 집합을 받아야 하는 경우. 유지하다 `daemon.tools.enabled` 로 설정 `true`, 첨부 `paseoTools` 귀하가 실행하는 정확한 공급자 ID:

```json
{
  "$schema": "https://paseo.sh/schemas/paseo.config.v1.json",
  "version": 1,
  "daemon": {
    "tools": {
      "enabled": true
    }
  },
  "agents": {
    "providers": {
      "codex-lead": {
        "extends": "codex",
        "label": "Codex Lead"
      },
      "codex-worker": {
        "extends": "codex",
        "label": "Codex Worker",
        "paseoTools": {
          "disabledTools": ["create_agent", "send_agent_prompt", "kill_agent"]
        }
      },
      "codex-isolated": {
        "extends": "codex",
        "label": "Codex Isolated",
        "paseoTools": {
          "enabled": false
        }
      }
    }
  }
}
```

실행 `paseo reload` 편집 후 [`config.json`](/docs/reference/configuration#configjson)을 클릭한 다음 새 에이전트를 시작하거나 기존 에이전트를 다시 로드하세요. 실행 중인 세션은 시작 시 받은 카탈로그를 유지합니다.

- 생략 `paseoTools` 전체 활성화된 카탈로그를 노출합니다.
- 설정 `enabled: false` 해당 공급자 ID에 대해 내장된 Paseo 도구를 제거합니다.
- 정확한 도구 ID 나열 `disabledTools` 해당 도구만 숨깁니다.
- 사용자 지정 공급자 정의는 상속되지 않습니다. `paseoTools` 통해 `extends`. 각 사용자 정의 공급자 ID를 별도로 구성합니다.
- 브라우저 도구에는 여전히 필요합니다. `daemon.tools.groups.browser: true` 연결된 브라우저 호스트. 음성 전용 `speak` 도구는 이 정책과 별개입니다.

이 설정은 에이전트에 제공되는 도구 카탈로그를 제한합니다. 셸을 통해 호스트에 액세스할 수 있는 에이전트에 대한 보안 경계가 아닙니다.

## 외부 MCP 서버

외부 MCP 서버는 상태 비저장 JSON-RPC HTTP를 통해 Paseo의 최상위 도구를 노출하므로 Paseo 외부 클라이언트(예: Claude, ChatGPT, Claude Code, Codex, Cursor 또는 사용자 정의 스크립트)가 상태를 읽고 에이전트를 오케스트레이션할 수 있습니다. 기본적으로 꺼져 있습니다(`daemon.mcpServer.enabled: false`).

활성화되면 서버가 마운트됩니다. `POST /mcp` 데몬의 HTTP 주소(`http://127.0.0.1:6767/mcp` 기본적으로 `/mcp/agents` 별칭으로 `/mcp` 이전 클라이언트 구성의 경우 데몬 포트에 있음). 비`POST` 반환 요청 `405`. 요청사항 `/mcp` 브라우저를 들고 `Origin` 헤더는 다음과 같이 거부됩니다. `403` 인증이 꺼져 있어도 웹 페이지가 엔드포인트를 호출할 수 없습니다.

외부 서버는 호출자 권한에 따라 엄격하게 필터링된 최대 40개의 최상위 도구를 노출합니다. 그것은 의존하지 않습니다 `daemon.tools.enabled` 다음과 같은 에이전트 전용 도구를 노출하지 않습니다. `browser_*`, 하트비트, 지속 가능한 에이전트 구독, `speak`, 또는 플러그인 도구.

없다 `paseo mcp` CLI 명령. **설정 → 호스트 → MCP 서버**에서 외부 서버를 구성하거나 편집하세요. `daemon.mcpServer` in [`config.json`](/docs/reference/configuration#configjson) 그리고 달리다 `paseo reload`.

### 격리된 임시 터널 및 맞춤 URL

**설정 → 호스트 → MCP 서버**의 **URL** 아래에 표시된 모든 활성 URL은 동시에 작동합니다.

- **로컬 및 네트워크 주소:** 데몬에서 직접 제공됩니다. `daemon.listen` 주소.
- **터널:** **터널 추가**를 선택하고 터널 공급자를 선택하여 클라우드 클라이언트용 HTTPS URL을 게시합니다. 터널을 활성화하려면 **Bearer 토큰** 또는 **OAuth**가 켜져 있어야 합니다. Paseo는 다음에서 전용 루프백 HTTP 서버를 시작합니다. `127.0.0.1:0` (OS 할당 임시 포트)만 노출 `/mcp` 및 OAuth 경로. 다른 모든 경로는 반환됩니다. `404`, 따라서 웹 UI는 `/ws`, `/api/*`, 그리고 `/_internal/*` 터널을 통해 노출되지 않습니다. 임시 터널 URL은 다시 시작되면 변경되므로 클라우드 클라이언트는 터널을 다시 시작한 후 다시 연결해야 합니다.
- **맞춤 URL:** 설정 `daemon.mcpServer.publicUrl` (반드시 사용해야 함 `https`, or `http` 루프백의 경우) 자체 역방향 프록시를 통해 전달할 때. 프록시의 호스트 이름을 다음에 추가하십시오. `daemon.hostnames` in `config.json` 따라서 DNS 리바인딩 검사가 이를 허용합니다.

### 인증

`daemon.mcpServer.auth` 두 개의 독립적인 인증 스위치를 제공합니다.

- **전달자 토큰** (`daemon.mcpServer.auth.bearerTokens`, 기본값 `true`): 클라이언트가 보냅니다. `Authorization: Bearer <token>`. 토큰은 `pmcp_...` 형식이며 생성 시 한 번 표시되며 SHA-256 해시로만 저장됩니다. `$PASEO_HOME/paseo.db`. 토큰을 취소하면 다음 요청 시 액세스가 종료됩니다.
- **PKCE가 포함된 OAuth 2.1(`S256`)** (`daemon.mcpServer.auth.oauth`, 기본값 `false`): OAuth 검색 메타데이터를 다음 위치에 노출합니다. `/.well-known/oauth-protected-resource` 그리고 `/.well-known/oauth-authorization-server` 무상태 RFC 7591 동적 클라이언트 등록 `POST /oauth/register`. 클라이언트가 열리면 `/oauth/authorize`, 브라우저에 6자리 인증 코드(`ddd-ddd`, 3분 동안 보류) 소유자가 **승인 대기 중** 아래에 연결된 Paseo 클라이언트에서 일치하고 승인합니다. 또는 일회용 10자리 승인 코드(`XXXXX-XXXXX`, 10분 TTL) **OAuth → 승인 코드 생성**에서 브라우저 로그인 페이지에 입력하세요. 토큰 교환은 갱신 토큰 없이 만료되지 않는 Bearer 토큰을 발행합니다. 액세스를 종료하려면 로그인을 취소하세요.
- **기본 액세스**(`daemon.mcpServer.auth.defaultPermissions`): 둘 다인 경우에만 적용됩니다. `bearerTokens` 그리고 `oauth` 이다 `false`, 빈 상태로 시작됩니다(도구가 노출되지 않음). 이 모드에서는 제시된 토큰이 무시되며 두 스위치가 모두 꺼져 있는 동안에는 터널을 실행할 수 없습니다.

언제 `bearerTokens` or `oauth` 켜져 있거나, 누락되었거나, 알 수 없거나 취소된 토큰 반환 `401` 그리고 절대로 다시 돌아가지 마세요 `defaultPermissions`. 데몬은 Bearer 토큰과 OAuth 로그인을 합쳐 최대 200개의 자격 증명을 저장합니다. 스위치를 끄면 저장된 자격 증명이 유지되므로 해당 스위치를 다시 활성화하면 다시 작동합니다.

### 액세스 사전 설정

토큰, OAuth 승인 및 승인 코드는 명시적으로 저장됩니다. [데몬 권한](/docs/server/access-and-permissions) 생성 시 확장되므로 나중에 사전 설정을 업데이트해도 기존 자격 증명이 확장되지 않습니다.

| 프리셋      | 열쇠           | 허가된 권한                          | 노출된 도구 |
| ----------- | ------------- | -------------------------------------------- | ------------- |
| 읽기 전용   | `read`        | `daemon.read`, `workspace.read`              | 14            |
| 오케스트레이션 | `orchestrate` | 추가 `workspace.write`                       | 27            |
| 전체        | `full`        | 추가 `workspace.manage`, `automation.manage` | 40            |

### 클라이언트 연결

1. **설정 → 호스트 → MCP 서버**를 열고 **MCP 서버 활성화**를 켭니다.
2. **클라이언트 연결**을 선택하고 앱을 선택합니다. 로컬 앱에 **Bearer 토큰**이 켜져 있으면 가이드에서 토큰을 생성하여 설정 스니펫에 삽입합니다.

지원되는 설정 가이드는 다음과 같습니다.

- **클라우드 클라이언트(OAuth, 터널 또는 사용자 정의 URL 필요):** Claude, ChatGPT, Poke 및 Grok Bot.
- **로컬 클라이언트(Bearer 토큰 또는 OAuth):** Claude Code, Codex, Cursor, OpenClaw, Hermes Agent 및 기타 MCP 클라이언트.

Bearer 토큰이 있는 Claude Code의 경우:

```bash
claude mcp add --transport http paseo http://127.0.0.1:6767/mcp --header 'Authorization: Bearer <token>'
```

Codex의 경우 토큰을 환경 변수에 저장하여 `config.toml` (또한 추가 `PASEO_MCP_TOKEN` 쉘 프로필에):

```bash
export PASEO_MCP_TOKEN='<token>'
codex mcp add paseo --url http://127.0.0.1:6767/mcp --bearer-token-env-var PASEO_MCP_TOKEN
```
