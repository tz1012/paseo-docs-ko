---
title: Configuration reference
description: Complete schema for config.json, paseo.json, live-reload behavior, and environment variables.
nav: Configuration
order: 72
category: References
---

# 구성 참조

데몬 구성을 위한 전체 스키마(`config.json`), 프로젝트별 구성(`paseo.json`), 라이브 다시 로드 동작 및 환경 변수. 설정 워크플로 및 CLI 편집 명령은 다음을 참조하세요. [구성](/docs/configuration).

편집기 자동 완성 및 유효성 검사의 경우 `config.json`, 설정 `$schema` to `https://paseo.sh/schemas/paseo.config.v1.json`.

## config.json {#configjson}

저장 위치 `$PASEO_HOME/config.json` (`~/.paseo/config.json` 기본적으로). 데몬이 유효성을 검사합니다. `config.json` 엄격하게 로드하고 알 수 없는 키를 거부합니다.

### 최상위 필드 {#top-level-fields}

| 열쇠                         | 유형                                                                                           | 기본값                  | 설명                                                                                                                         |
| --------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| `$schema`                   | `string`                                                                                       | —                        | 편집기 유효성 검사를 위한 선택적 JSON 스키마 URL입니다.                                                                                     |
| `version`                   | `1`                                                                                            | `1`                      | 스키마 버전 마커.                                                                                                              |
| `app.baseUrl`               | `string`                                                                                       | `"https://app.paseo.sh"` | 링크와 앱 리디렉션을 페어링하는 데 사용되는 기본 URL입니다.                                                                                  |
| `providers.local.modelsDir` | `string`                                                                                       | `$PASEO_HOME/models`     | 로컬 음성 모델이 저장되는 디렉터리입니다.                                                                                     |
| `pluginRegistries`          | `Record<string, { authorization: string }>`                                                    | —                        | 사용자 정의 플러그인 레지스트리 출처로 입력된 인증 헤더입니다.                                                                      |
| `pluginsEnabled`            | `boolean`                                                                                      | `false`                  | 호스트에서 플러그인을 활성화하거나 비활성화하는 마스터 스위치입니다. 다음으로 설정할 수 없습니다. `false` 활성화된 플러그인이 있는 동안 `required: true`. |
| `plugins`                   | `Record<string, { source: "directory", path: string, enabled?: boolean, required?: boolean }>` | `{}`                     | 플러그인 ID로 키가 지정된 설치된 플러그인 소스(`^[a-z][a-z0-9-]*$`).                                                                  |

### 데몬 {#daemon}

| 열쇠                                        | 유형                 | 기본값                                        | 설명                                                                                                                                                   |
| ------------------------------------------ | -------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `daemon.listen`                            | `string`             | `"127.0.0.1:6767"`                             | 기본 수신 주소 또는 쉼표로 구분된 TCP 목록 `host:port` 주소. Unix 소켓 또는 명명된 파이프 경로는 항상 단일 주소입니다.                  |
| `daemon.hostnames`                         | `true \| string[]`   | —                                              | 허용됨 `Host` 헤더 값(`true` 모든 호스트를 허용합니다. 선도하는 `.` 하위 도메인과 일치). 더 이상 사용되지 않는 것을 대체합니다. `daemon.allowedHosts` 별칭.                   |
| `daemon.trustedProxies`                    | `true \| string[]`   | `["loopback"]`                                 | 익스프레스 `trust proxy` 설정 `X-Forwarded-*` 헤더. 세트 `true` 신뢰할 수 있는 최종 프록시가 클라이언트가 제공한 전달 헤더를 덮어쓰는 경우에만 가능합니다.         |
| `daemon.tools.enabled`                     | `boolean`            | `true`                                         | Paseo 내장 도구를 출시된 에이전트에 주입합니다. 더 이상 사용되지 않는 대체 `daemon.mcp.enabled` 그리고 `daemon.mcp.injectIntoAgents`.                                 |
| `daemon.tools.groups.orchestration`        | `boolean`            | `true`                                         | 에이전트를 위한 조정 도구를 활성화합니다.                                                                                                                        |
| `daemon.tools.groups.schedules`            | `boolean`            | `true`                                         | 에이전트에 대한 일정 및 하트비트 도구를 활성화합니다.                                                                                                               |
| `daemon.tools.groups.changeRequests`       | `boolean`            | `true`                                         | 에이전트를 위한 변경 요청(PR/MR) 도구를 활성화합니다.                                                                                                               |
| `daemon.tools.groups.browser`              | `boolean`            | `false`                                        | 에이전트를 위한 브라우저 자동화 도구를 활성화합니다. 더 이상 사용되지 않는 대체 `daemon.browserTools.enabled`.                                                                |
| `daemon.usage.enabled`                     | `boolean`            | `true`                                         | 호스트 전체 계획 사용량 검색 및 공급업체 확인을 활성화합니다.                                                                                                      |
| `daemon.git.maxProcessesPerSecond`         | `number`             | `64`                                           | 초당 시작되는 Git 프로세스에 대한 양의 정수 제한입니다.                                                                                                   |
| `daemon.git.maxProcessConcurrency`         | `number`             | `8`                                            | 동시 Git 프로세스에 대한 양의 정수 제한입니다.                                                                                                           |
| `daemon.autoArchiveAfterMerge`             | `boolean`            | `false`                                        | 해당 분기가 병합된 후 안전한 작업 트리 작업 공간을 자동으로 보관합니다.                                                                                  |
| `daemon.enableTerminalAgentHooks`          | `boolean`            | `false`                                        | 지원되는 공급자에 대한 터미널 에이전트 활동 후크를 설치하고 보고합니다.                                                                                     |
| `daemon.appendSystemPrompt`                | `string`             | `""`                                           | 시작된 에이전트의 시스템 프롬프트에 추가 텍스트가 추가됩니다.                                                                                                  |
| `daemon.terminalProfiles`                  | `TerminalProfile[]`  | 내장된 기본값                              | 명명된 터미널 실행 명령. 각 품목은 받아들입니다 `{ id, name, command, args?, icon? }`. 명시적인 `[]` 내장된 기본값을 제거합니다.                          |
| `daemon.agentProfiles`                     | `AgentProfile[]`     | —                                              | 명명된 에이전트 실행 번들. 각 품목은 받아들입니다 `{ id, name, provider, icon?, color?, model?, modeId?, thinkingOptionId?, options?, systemPrompt?, notes? }`.   |
| `daemon.cors.allowedOrigins`               | `string[]`           | `["https://app.paseo.sh"]`                     | 브라우저 요청에 대해 CORS 원본이 허용됩니다.                                                                                                                    |
| `daemon.relay.enabled`                     | `boolean`            | `false` (새 집)                            | Paseo 릴레이에 대한 아웃바운드 연결을 활성화합니다. 시작 시 이 필드를 생략한 이전 주택은 명시적으로 설정될 때까지 기본적으로 활성화된 레거시 동작을 유지합니다. |
| `daemon.relay.requireProtectedSecurity`    | `boolean`            | `true`                                         | 보호된 엔드포인트 보안(재생 보호)을 협상하는 릴레이 클라이언트만 허용합니다. 세트 `false` 레거시 릴레이 클라이언트에만 해당됩니다.                           |
| `daemon.relay.endpoint`                    | `string`             | `"relay.paseo.sh:443"`                       | 데몬이 연결되는 릴레이 서버입니다. `host`, `host:port` 또는 `wss://`, `https://`, `ws://` 또는 `http://` 주소를 허용합니다.                                   |
| `daemon.relay.publicEndpoint`              | `string`             | `daemon.relay.endpoint`                      | 클라이언트가 데몬과 다른 주소로 릴레이에 도달할 때 페어링 데이터에서 클라이언트에게 제공되는 릴레이 주소입니다. 동일한 양식을 허용합니다.                |
| `daemon.relay.useTls` | `boolean` | 주소에서 추론 | 데몬이 `daemon.relay.endpoint`에 연결할 때 TLS를 사용합니다. 설정하지 않으면 스킴으로 결정하며, 스킴도 없으면 443 포트에서만 TLS를 사용합니다. |
| `daemon.relay.publicUseTls` | `boolean` | 주소에서 추론한 값, 그다음 `daemon.relay.useTls` | 클라이언트가 `daemon.relay.publicEndpoint`에 연결할 때 TLS를 사용할지를 지정합니다. |
| `daemon.auth.password`                     | `string`             | —                                              | Bcrypt 해시(`$2a$`, `$2b$`, or `$2y$`) 네트워크 HTTP 및 WebSocket 액세스를 보호합니다. 관리하다 `paseo daemon set-password`.                                |
| `daemon.mcpServer.enabled`                 | `boolean`            | `false`                                        | HTTP를 통해 Paseo 도구 제공 `/mcp` 외부 MCP 클라이언트의 경우.                                                                                               |
| `daemon.mcpServer.tunnelProviderId`        | `string \| null`     | `null`                                         | 노출에 사용되는 터널 제공업체 ID `/mcp` HTTPS를 통해. 필요하다 `auth.bearerTokens` or `auth.oauth` 머무르다 `true`.                                             |
| `daemon.mcpServer.publicUrl`               | `string \| null`     | `null`                                         | 앞에 있는 역방향 프록시 또는 사용자 정의 도메인의 공개 URL `/mcp`.                                                                                           |
| `daemon.mcpServer.auth.bearerTokens`       | `boolean`            | `true`                                         | Paseo에서 생성된 Bearer 토큰을 수락합니다. 둘 다일 때 `bearerTokens` 그리고 `oauth` 이다 `false`, `/mcp` 인증되지 않은 요청을 수락합니다. `defaultPermissions`.   |
| `daemon.mcpServer.auth.oauth`              | `boolean`            | `false`                                        | 연결된 장치에서 승인된 OAuth 2.1 로그인을 수락합니다.                                                                                                   |
| `daemon.mcpServer.auth.defaultPermissions` | `DaemonPermission[]` | —                                              | 인증되지 않은 사용자에게 부여된 권한 `/mcp` 둘 다일 때 요청 `bearerTokens` 그리고 `oauth` 이다 `false`.                                                      |

### 작업 트리 {#worktrees}

| 열쇠                                 | 유형     | 기본값                 | 설명                                                                                                                                          |
| ----------------------------------- | -------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `worktrees.root`                    | `string` | `$PASEO_HOME/worktrees` | 새로 생성된 Paseo 관리 작업 트리의 루트 디렉터리입니다. 지원 `~`; 상대 경로는 다음을 기준으로 해결됩니다. `PASEO_HOME`.                                 |
| `worktrees.servicePorts.range`      | `string` | 동적 OS 포트         | 포괄적인 TCP 포트 범위 `"<start>-<end>"` 이내에 `1-65535` 업무공간 서비스 할당을 위해                                                        |
| `worktrees.servicePorts.portScript` | `string` | —                       | stdout에서 사용 가능한 TCP 포트 하나를 인쇄하는 실행 가능한 명령입니다. 다음 중 적어도 하나 `range` or `portScript` 다음과 같은 경우에 필요합니다. `servicePorts` 존재합니다. |

### 에이전트 {#agents}

| 열쇠                                      | 유형                                                                     | 기본값             | 설명                                                                                                                               |
| ---------------------------------------- | ------------------------------------------------------------------------ | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `agents.providers`                       | `Record<string, ProviderOverride>`                                       | —                   | 기본 제공 공급자 재정의 및 사용자 지정 공급자 정의. 참조 [맞춤 제공업체](/docs/providers/custom).                              |
| `agents.idleRuntimeCleanup`              | `boolean`                                                                | `true`              | 1시간 동안 활동이 없으면 재개 가능한 유휴 에이전트 런타임을 해제합니다.                                                                       |
| `agents.resumeOnStartup`                 | `boolean`                                                                | `false`             | 데몬이 시작되면 중단된 에이전트를 자동으로 재개합니다.                                                                           |
| `agents.resumePrompt`                    | `string`                                                                 | `"Resume working."` | 다음에 의해 재개된 에이전트에게 프롬프트가 전송되었습니다. `agents.resumeOnStartup`.                                                                                |
| `agents.catalogRefreshTimeoutMs`         | `number`                                                                 | 공급자 기본값    | 양의 정수 시간 초과(ms, 최대 `2147483647`) 공급자 모델 카탈로그를 새로 고치는 데 사용됩니다.                                                   |
| `agents.metadataGeneration.providers`    | `Array<{ provider: string, model?: string, thinkingOptionId?: string }>` | `[]` (자동)    | 작업 공간 제목, 분기 이름, 커밋 메시지 및 PR 텍스트를 생성하기 위한 정렬된 모델 목록입니다. 비어 있거나 생략되면 자동 모드가 사용됩니다. |
| `agents.metadataGeneration.instructions` | `string`                                                                 | —                   | 생성된 모든 메타데이터에 호스트 전체 지침이 적용됩니다. 프로젝트별 `paseo.json` 지침이 충돌할 경우 지침이 우선 적용됩니다.       |
| `agents.skills.selection`                | `{ mode: "all" } \| { mode: "custom", skills: string[] }`                | `{ mode: "all" }`   | 호스트에서 활성화되는 검색된 에이전트 기술을 제어합니다.                                                                           |

### 기능 {#features}

| 열쇠                                         | 유형                  | 기본값                    | 설명                                                                                                                                                                       |
| ------------------------------------------- | --------------------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `features.dictation.enabled`                | `boolean`             | `false`                    | 음성 받아쓰기를 활성화합니다.                                                                                                                                                           |
| `features.dictation.stt`                    | `SpeechSttConfig`     | —                          | 받아쓰기 음성을 텍스트로 변환하는 구성입니다. 지역: `{ provider: "local", model?, language? }`. 오픈AI: `{ provider: "openai", apiKey?, baseUrl?, model?, language?, confidenceThreshold? }`. |
| `features.voiceMode.enabled`                | `boolean`             | `false`                    | 대화형 음성 모드를 활성화합니다.                                                                                                                                                    |
| `features.voiceMode.llm.provider`           | `string`              | —                          | 음성 모드에서 사용되는 에이전트 공급자 ID입니다.                                                                                                                                             |
| `features.voiceMode.llm.model`              | `string`              | —                          | 음성 모드에서 사용되는 모델 ID입니다.                                                                                                                                                      |
| `features.voiceMode.stt`                    | `SpeechSttConfig`     | —                          | 음성 모드 음성-텍스트 구성(동일한 모양) `features.dictation.stt`).                                                                                                        |
| `features.voiceMode.turnDetection.provider` | `"local" \| "openai"` | —                          | 음성 모드용 회전 감지 제공자입니다.                                                                                                                                           |
| `features.voiceMode.tts`                    | `SpeechTtsConfig`     | —                          | 음성 모드 텍스트 음성 변환 구성. 로컬: `{ provider: "local", model?, speakerId?, speed? }`. OpenAI 호환: `{ provider: "openai", apiKey?, baseUrl?, model?, voice? }`(여기에서 또는 `OPENAI_TTS_BASE_URL`/`OPENAI_BASE_URL`를 통해 사용자 정의 비OpenAI `baseUrl`가 필요하며 호스팅된 `api.openai.com` TTS는 2027년 1월 6일에 중단되었습니다.) |
| `features.webUi.enabled`                    | `boolean`             | `false` (`true` 도커에서) | 데몬 HTTP 서버에서 번들 브라우저 웹 클라이언트를 제공합니다.                                                                                                                 |
| `features.webUi.distDir`                    | `string`              | 번들 웹 UI             | 정적 웹 UI 자산이 포함된 디렉터리입니다. 상대 경로는 다음을 기준으로 해결됩니다. `PASEO_HOME`.                                                                                           |

### 로그 {#log}

| 열쇠                        | 유형                                                           | 기본값                    | 설명                                                                       |
| -------------------------- | -------------------------------------------------------------- | -------------------------- | --------------------------------------------------------------------------------- |
| `log.console.level`        | `"trace" \| "debug" \| "info" \| "warn" \| "error" \| "fatal"` | `"info"`                   | 콘솔 출력을 위한 최소 로그 수준입니다.                                             |
| `log.console.format`       | `"json" \| "pretty"`                                           | `"json"`                   | 콘솔 출력 형식.                                                            |
| `log.file.level`           | `"trace" \| "debug" \| "info" \| "warn" \| "error" \| "fatal"` | `"info"`                   | 파일 출력을 위한 최소 로그 수준 `log.file` 구성되어 있습니다.                  |
| `log.file.path`            | `string`                                                       | `"$PASEO_HOME/daemon.log"` | 로그 파일 경로. 상대 경로는 다음을 기준으로 해결됩니다. `PASEO_HOME`.                       |
| `log.file.rotate.maxSize`  | `string`                                                       | `"10m"`                    | 회전 전 로그 파일의 최대 크기입니다.                                       |
| `log.file.rotate.maxFiles` | `number`                                                       | `3`                        | 활성 파일과 함께 보관할 회전된 로그 파일의 양의 정수입니다. |
| `log.level`                | `LogLevel`                                                     | —                          | 콘솔 및 파일 싱크에 대한 레거시 글로벌 로그 수준 대체입니다.                      |
| `log.format`               | `"json" \| "pretty"`                                           | —                          | 레거시 콘솔 형식 대체.                                                   |

## 다시 로드 가능 및 다시 시작 필수 설정 {#reloadable-settings}

달리기 `paseo reload` (or `paseo daemon config set`) 전체를 검증합니다. `config.json` 변경 사항을 적용하기 전에. 세 가지 경로 목록을 반환합니다.

- `appliedPaths`: 실행 중인 데몬에 변경 사항이 즉시 적용됩니다.
- `restartRequiredPaths`: 이후에 적용되는 지속적인 변경 사항 `paseo daemon restart`.
- `overrideControlledPaths`: 배포 환경 변수 또는 레거시 감독자 플래그에 의해 차단된 지속적인 변경 사항입니다.

### 실시간 적용 `paseo reload` {#applied-live-by-paseo-reload}

- `daemon.auth.password` (에 의해 제어되지 않는 한 `PASEO_PASSWORD`)
- `daemon.listen` — 첫 번째 주소 뒤에 추가 TCP 리스너를 추가하거나 제거합니다.
- `daemon.tools.enabled` 그리고 `daemon.tools.groups.{orchestration,schedules,changeRequests,browser}`
- `daemon.relay.*` — 릴레이를 끄거나 주소를 변경하면 이를 통해 연결된 클라이언트의 연결이 끊어집니다.
- `daemon.usage.enabled`
- `daemon.git.maxProcessesPerSecond` 그리고 `daemon.git.maxProcessConcurrency`
- `daemon.autoArchiveAfterMerge`
- `daemon.enableTerminalAgentHooks`
- `daemon.appendSystemPrompt`
- `daemon.hostnames`, `daemon.cors.allowedOrigins`, 그리고 `daemon.trustedProxies`
- `daemon.agentProfiles` 그리고 `daemon.terminalProfiles`
- `agents.providers`
- `agents.idleRuntimeCleanup`
- `agents.resumeOnStartup` 그리고 `agents.resumePrompt`
- `agents.catalogRefreshTimeoutMs`
- `agents.metadataGeneration`
- `agents.skills.selection`
- `features.dictation.*` 그리고 `features.voiceMode.*`
- `app.baseUrl`
- `pluginsEnabled`

### 재시작 필요(`paseo daemon restart`) {#require-restart}

- `daemon.listen` — 첫 번째(기본) 청취 주소 변경
- `daemon.mcpServer.*` (MCP 서버 설정 및 RPC를 통해 실시간으로 관리되며 직접 `config.json` 수정하려면 다시 시작해야 함)
- `worktrees.*` (`worktrees.root`, `worktrees.servicePorts`)
- `features.webUi.*` (`enabled`, `distDir`)
- `log.*`
- `providers.local.modelsDir`
- `pluginRegistries` 그리고 `plugins` 항목(라이브 설치, 활성화, 비활성화 또는 다시 로드를 위해 플러그인 CLI 명령 사용)

## paseo.json {#paseojson}

프로젝트 수준 구성이 다음으로 저장됨 `paseo.json` 저장소 루트에서. 파일은 최대 256KiB(262,144바이트)의 일반 파일이어야 합니다. 새로운 작업 트리의 경우 Paseo는 `paseo.json` 존재하는 경우 작업 트리에서 체크 아웃되고, 그렇지 않은 경우에는 복사됩니다. `paseo.json` 소스 작업 디렉토리에서.

### 스키마 {#paseojson-schema}

| 열쇠                                             | 유형                                        | 기본값                         | 설명                                                                                                                                                                                                                                                         |
| ----------------------------------------------- | ------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `worktree.setup`                                | `string \| string[]`                        | `[]`                            | 새 작업 트리가 생성되면 명령 또는 순서가 지정된 명령 목록이 실행됩니다.                                                                                                                                                                                             |
| `worktree.teardown`                             | `string \| string[]`                        | `[]`                            | Paseo 관리 작업 트리가 아카이브에서 제거되기 전에 명령 또는 순서가 지정된 명령 목록이 실행됩니다.                                                                                                                                                                      |
| `worktree.teardownTimeoutMs`                    | `number`                                    | `60000`                         | 양의 정수 시간 초과(ms, 최대 `2147483647`) 작업 트리 해체 명령의 경우. 잘못된 값은 다음으로 대체됩니다. `60000`.                                                                                                                                                |
| `worktree.terminals`                            | `Array<{ name?: string, command: string }>` | `[]`                            | 새 작업 트리가 설정을 마치면 터미널이 자동으로 열립니다.                                                                                                                                                                                                  |
| `worktree.servicePorts.range`                   | `string`                                    | 호스트 설정 또는 동적 OS 포트 | 포괄적인 TCP 포트 범위 `"<start>-<end>"` (`1-65535`) 이 프로젝트의 서비스 스크립트용입니다. 재정의 `worktrees.servicePorts` in `config.json`.                                                                                                                     |
| `worktree.servicePorts.portScript`              | `string`                                    | —                               | stdout에서 하나의 TCP 포트를 인쇄하는 명령입니다(시간 초과 10초, 최대 1KiB 출력). 인수가 있는 셸 없이 호출됨 `[scriptName, workspaceId, branchName, cwd]` 및 환경 변수 `PASEO_SCRIPTNAME`, `PASEO_WORKSPACE_ID`, `PASEO_BRANCH_NAME`, `PASEO_WORKTREE_PATH`. |
| `scripts.<name>.type`                           | `"script" \| "service"`                     | `"script"`                      | `"script"` 완료될 때까지 실행됩니다. `"service"` 포트를 바인딩할 수 있는 장기 실행 프로세스입니다.                                                                                                                                                                          |
| `scripts.<name>.command`                        | `string`                                    | 필수                        | 이 스크립트 또는 서비스에 대해 실행된 셸 명령입니다.                                                                                                                                                                                                                  |
| `scripts.<name>.port`                           | `number`                                    | 동적으로 할당됨           | 옵션 고정 TCP 포트 `type: "service"` 스크립트. 일반 스크립트에서는 무시됩니다.                                                                                                                                                                                  |
| `metadataGeneration.title.instructions`         | `string`                                    | —                               | 작업 공간 제목에 대한 Paseo의 기본 스타일 지침을 대체합니다.                                                                                                                                                                                                   |
| `metadataGeneration.branchName.instructions`    | `string`                                    | —                               | 작업 트리 분기 이름에 대한 Paseo의 기본 스타일 지침을 대체합니다.                                                                                                                                                                                              |
| `metadataGeneration.commitMessage.instructions` | `string`                                    | —                               | 커밋 메시지에 대한 Paseo의 기본 스타일 지침을 대체합니다.                                                                                                                                                                                                    |
| `metadataGeneration.pullRequest.instructions`   | `string`                                    | —                               | 풀 요청 제목 및 본문에 대한 Paseo의 기본 스타일 지침을 대체합니다.                                                                                                                                                                                     |

`paseo.json` 없다 `healthcheck` 열쇠. 달리기 `service` 포트가 있는 스크립트는 3초마다 자동으로 TCP 프로브되어 보고됩니다. `healthy` or `unhealthy`.

### 삽입된 스크립트 및 작업 트리 환경 변수 {#injected-script-and-worktree-env}

| 변수                     | 사용 가능                                          | 가치                                                                                                                   |
| ---------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `HOST`                       | 서비스 스크립트                                       | `"127.0.0.1"` 데몬이 루프백을 수신할 때, `"0.0.0.0"` 그렇지 않으면.                                               |
| `PASEO_PORT`                 | 서비스 스크립트                                       | 현재 서비스에 대해 할당되거나 구성된 TCP 포트입니다.                                                               |
| `PASEO_URL`                  | 서비스 스크립트                                       | 로컬 URL(`http://localhost:<port>`) 현재 서비스에 대해.                                                          |
| `PASEO_SERVICE_<NAME>_PORT`  | 서비스 스크립트                                       | 작업 영역의 각 피어 서비스에 대한 포트(`<NAME>` 영숫자가 아닌 문자는 대문자로 축소됩니다. `_`). |
| `PASEO_SERVICE_<NAME>_URL`   | 서비스 스크립트                                       | 로컬 URL(`http://localhost:<port>`) 작업 영역의 각 피어 서비스에 대해.                                           |
| `PASEO_SOURCE_CHECKOUT_PATH` | 작업 트리 설정, 해체 및 터미널               | 저장소의 기본 체크아웃 디렉터리에 대한 절대 경로입니다.                                                           |
| `PASEO_WORKTREE_PATH`        | 워크트리 설정, 해체, 터미널 및 `portScript` | 작업 트리 디렉터리의 절대 경로입니다.                                                                                |
| `PASEO_BRANCH_NAME`          | 워크트리 설정, 해체, 터미널 및 `portScript` | 작업 트리의 분기 이름(분리된 경우 빈 문자열)                                                              |
| `PASEO_WORKTREE_PORT`        | 작업 트리 설정, 해체 및 터미널               | 할당 시 작업 트리에 할당된 기본 포트입니다.                                                                     |
| `PASEO_SCRIPTNAME`           | `servicePorts.portScript`                             | 포트를 요청하는 스크립트 이름입니다.                                                                                          |

## 환경 변수 {#environment-variables}

### 데몬 및 CLI 타겟팅 {#daemon-and-cli-targeting}

| 변수         | 범위          | 설명                                                                                                                                                                                                                           |
| ---------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PASEO_HOME`     | 데몬과 CLI | Paseo 홈 디렉터리(기본값 `~/.paseo`). 다음에 의해 재정의됨 `--home`.                                                                                                                                                                    |
| `PASEO_HOST`     | CLI            | 대상 데몬 주소 또는 URI(예: `127.0.0.1:6767` or `tcp://host:6767`). 다음에 의해 재정의됨 `--host`.                                                                                                                             |
| `PASEO_PASSWORD` | 데몬과 CLI | 포그라운드 데몬이 시작되면 시작 시 일반 텍스트 비밀번호가 해시됩니다(재정의됨). `daemon.auth.password`; 공백 전용 값은 거부됩니다). CLI 명령에서 호스트 URI가 없을 때 대체 비밀번호 `password=` 쿼리 매개변수. |

### 배포 데몬은 {#deployment-daemon-overrides}를 재정의합니다.

전경에서 활성 `paseo daemon run`, Docker 및 직접 감독자가 출시되었습니다. 관리됨 `paseo daemon start` 데스크탑은 이러한 변수를 제거하여 `config.json` 권위를 유지합니다.

| 변수                             | 재정의/동작                                                                                                       |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| `PORT`                               | 대체 TCP 포트 `127.0.0.1:<PORT>` 둘 다일 때 `--listen`, `PASEO_LISTEN`, 도 아니다 `daemon.listen` 설정됩니다.              |
| `PASEO_LISTEN`                       | 재정의 `daemon.listen`.                                                                                                 |
| `PASEO_HOSTNAMES`                    | 쉼표로 구분된 항목을 다음에 추가합니다. `daemon.hostnames` (`true` 모든 호스트를 허용합니다). 더 이상 사용되지 않는 대체 `PASEO_ALLOWED_HOSTS`. |
| `PASEO_CORS_ORIGINS`                 | 쉼표로 구분된 출처를 다음에 추가합니다. `daemon.cors.allowedOrigins`.                                                           |
| `PASEO_TRUSTED_PROXIES`              | 재정의 `daemon.trustedProxies` (`true`, `false`또는 쉼표로 구분된 프록시 목록).                                        |
| `PASEO_APP_BASE_URL`                 | 재정의 `app.baseUrl`.                                                                                                   |
| `PASEO_RELAY_ENABLED`                | 재정의 `daemon.relay.enabled` (`true`/`false`/`1`/`0`/`yes`/`no`/`on`/`off`).                                           |
| `PASEO_RELAY_ENDPOINT`               | 재정의 `daemon.relay.endpoint`.                                                                                         |
| `PASEO_RELAY_PUBLIC_ENDPOINT`        | 재정의 `daemon.relay.publicEndpoint`.                                                                                   |
| `PASEO_RELAY_USE_TLS`                | 재정의 `daemon.relay.useTls`. 부울이 아닌 값은 TLS를 다운그레이드하는 대신 시작에 실패합니다.                              |
| `PASEO_RELAY_PUBLIC_USE_TLS`         | 재정의 `daemon.relay.publicUseTls`. 부울이 아닌 값은 시작에 실패합니다.                                                    |
| `PASEO_WEB_UI_ENABLED`               | 재정의 `features.webUi.enabled`.                                                                                        |
| `PASEO_WEB_UI_DIST_DIR`              | 재정의 `features.webUi.distDir`.                                                                                        |
| `PASEO_PLUGIN_REGISTRY`              | 기본 플러그인 레지스트리 URL(`https://plugins.paseo.sh`).                                                    |
| `PASEO_GIT_MAX_PROCESSES_PER_SECOND` | 재정의 `daemon.git.maxProcessesPerSecond`.                                                                              |
| `PASEO_GIT_MAX_PROCESS_CONCURRENCY`  | 재정의 `daemon.git.maxProcessConcurrency`. 더 이상 사용되지 않는 대체 `PASEO_GIT_CONCURRENCY`.                                 |
| `PASEO_LOG_CONSOLE_LEVEL`            | 재정의 `log.console.level`.                                                                                             |
| `PASEO_LOG_CONSOLE_FORMAT`           | 재정의 `log.console.format` (`json` or `pretty`).                                                                       |
| `PASEO_LOG_FILE_LEVEL`               | 재정의 `log.file.level`.                                                                                                |
| `PASEO_LOG_FILE_PATH`                | 재정의 `log.file.path`.                                                                                                 |
| `PASEO_LOG_FILE_ROTATE_SIZE`         | 재정의 `log.file.rotate.maxSize` 데몬 구성 해결에서.                                                           |
| `PASEO_LOG_FILE_ROTATE_COUNT`        | 재정의 `log.file.rotate.maxFiles` 데몬 구성 해결에서.                                                          |
| `PASEO_LOG_ROTATE_SIZE`              | 다음 경우 데몬 감독자의 대체 회전 최대 파일 크기 `log.file.rotate.maxSize` 설정되지 않았습니다(기본값 `"10m"`).       |
| `PASEO_LOG_ROTATE_COUNT`             | 다음 경우 데몬 감독자의 대체 회전 파일 수 `log.file.rotate.maxFiles` 설정되지 않았습니다(기본값 `3`).             |
| `PASEO_LOG_LEVEL`, `PASEO_LOG`       | 레거시 전역 로그 수준 재정의(`PASEO_LOG_LEVEL` 우선한다 `PASEO_LOG`).                                   |
| `PASEO_LOG_FORMAT`                   | 레거시 콘솔 로그 형식 재정의.                                                                                        |
| `MCP_DEBUG`                          | 다음으로 설정 `1` 자세한 내부 MCP 디버그 로깅을 활성화합니다.                                                                   |

### 말과 목소리 {#speech-and-voice}

| 변수                                    | 재정의/동작                                                                                   |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `PASEO_DICTATION_ENABLED`                   | 재정의 `features.dictation.enabled`.                                                                |
| `PASEO_DICTATION_STT_PROVIDER`              | 재정의 `features.dictation.stt.provider` (`local` or `openai`).                                     |
| `PASEO_DICTATION_LOCAL_STT_MODEL`           | 로컬 받아쓰기 STT 모델 ID를 재정의합니다.                                                            |
| `PASEO_DICTATION_LANGUAGE`                  | 받아쓰기 STT 언어를 재정의합니다(음성 STT 언어 대체).                               |
| `PASEO_VOICE_MODE_ENABLED`                  | 재정의 `features.voiceMode.enabled`.                                                                |
| `PASEO_VOICE_LLM_PROVIDER`                  | 재정의 `features.voiceMode.llm.provider`.                                                           |
| `PASEO_VOICE_STT_PROVIDER`                  | 재정의 `features.voiceMode.stt.provider` (`local` or `openai`).                                     |
| `PASEO_VOICE_TTS_PROVIDER`                  | 재정의 `features.voiceMode.tts.provider` (`local` or `openai`).                                     |
| `PASEO_VOICE_TURN_DETECTION_PROVIDER`       | 재정의 `features.voiceMode.turnDetection.provider` (`local` or `openai`).                           |
| `PASEO_VOICE_LOCAL_STT_MODEL`               | 로컬 음성 모드 STT 모델 ID를 재정의합니다.                                                           |
| `PASEO_VOICE_LOCAL_TTS_MODEL`               | 로컬 음성 모드 TTS 모델 ID를 재정의합니다.                                                           |
| `PASEO_VOICE_LOCAL_TTS_SPEAKER_ID`          | 재정의 `features.voiceMode.tts.speakerId` 로컬 TTS용.                                            |
| `PASEO_VOICE_LOCAL_TTS_SPEED`               | 재정의 `features.voiceMode.tts.speed` 로컬 TTS용.                                                |
| `PASEO_VOICE_LANGUAGE`                      | 음성 모드 STT 언어를 재정의합니다.                                                                     |
| `PASEO_LOCAL_MODELS_DIR`                    | 재정의 `providers.local.modelsDir`.                                                                 |
| `STT_MODEL`                                 | OpenAI STT 모델 ID를 재정의합니다(기본값은 `api.openai.com`의 경우 `"gpt-transcribe"`, 사용자 지정 기본 URL의 경우 `"whisper-1"`).                                                                                    |
| `STT_CONFIDENCE_THRESHOLD`                  | OpenAI STT 신뢰도 임계값을 재정의합니다.                                                             |
| `TTS_MODEL`                                 | OpenAI 호환 TTS 모델 ID(기본값 `"tts-1"`)를 재정의합니다.                                                                                                                                                |
| `TTS_VOICE`                                 | OpenAI 호환 TTS 음성(기본값 `"alloy"`)을 재정의합니다.                                                                                                                                                   |
| `OPENAI_API_KEY`, `OPENAI_BASE_URL`         | 사이트 구성이나 엔드포인트별 변수가 모두 설정되지 않은 경우 대체 OpenAI API 키 및 기본 URL입니다. `config.json`에 저장된 사용자 정의 `baseUrl`에 의해 상속되지 않습니다. 맞춤 URL에는 키가 생략될 수 있습니다.             |
| `OPENAI_STT_API_KEY`, `OPENAI_STT_BASE_URL` | `config.json`에 저장되지 않은 경우 대체 OpenAI STT API 키 및 기본 URL입니다. 저장된 사용자 정의 `baseUrl`에 의해 상속되지 않습니다. 맞춤 URL에는 키가 생략될 수 있습니다.                                                           |
| `OPENAI_TTS_API_KEY`, `OPENAI_TTS_BASE_URL` | `config.json`에 저장되지 않은 경우 OpenAI 호환 TTS에 대한 대체 API 키 및 기본 URL입니다. 호스팅된 `api.openai.com` TTS는 중단되었으므로 TTS에는 OpenAI가 아닌 맞춤형 URL이 필요합니다. 맞춤 URL에는 키가 생략될 수 있습니다. |

### 허브 CLI {#hub-cli}

| 변수            | 설명                                                                                                                                         |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PASEO_HUB_URL`     | 허브 출처: `paseo hub` 명령 출처가 없을 때 명령을 내리거나 `--hub` 플래그가 전달됩니다(기본값 `https://hub.paseo.sh` 저장된 로그인이 활성화되지 않은 경우). |
| `PASEO_HUB_API_KEY` | API 키 `paseo hub` 언제 명령을 내리나요? `--api-key` 전달되지 않습니다(저장된 로그인 자격 증명을 재정의함).                                               |

### 주입된 런타임 컨텍스트 {#injected-runtime-context}

시작된 에이전트 프로세스 및 작업공간 터미널에서 데몬에 의해 자동으로 설정됩니다.

| 변수                      | 설정                                       | 설명                                                                                                                                                     |
| ----------------------------- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PASEO_AGENT_ID`              | 에이전트 프로세스                              | 실행 중인 에이전트 세션의 ID입니다. 다음과 같은 CLI 명령에서 사용됩니다. `paseo run`, `paseo send`, `paseo schedule`, 그리고 `paseo heartbeat` 호출 에이전트를 식별합니다. |
| `PASEO_WORKSPACE_ID`          | 에이전트 프로세스, 터미널 및 `portScript` | 에이전트 또는 터미널을 소유한 작업공간의 ID입니다.                                                                                                               |
| `PASEO_TERMINAL_ID`           | 작업 공간 터미널                          | 작업공간 터미널 세션의 ID입니다. 터미널 활동 후크 및 프로세스 정리에 사용됩니다.                                                                      |
| `PASEO_ACTIVITY_TOKEN`        | 작업 공간 터미널                          | 데몬에 대한 터미널 활동 후크 콜백을 인증하는 터미널별 토큰입니다.                                                                               |
| `PASEO_TERMINAL_ACTIVITY_URL` | 작업 공간 터미널                          | 터미널 활동 후크 이벤트를 수신하는 로컬 데몬 엔드포인트입니다.                                                                                                  |
| `PASEO_HOOK_CLI`              | 작업 공간 터미널                          | 해결된 경로 `paseo` 설치된 터미널 에이전트 후크에 의해 호출되는 CLI 바이너리입니다.                                                                              |
