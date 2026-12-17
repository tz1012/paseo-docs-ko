---
title: SDK API reference
description: Public configuration, methods, handles, results, defaults, and lifecycle behavior for @getpaseo/client.
nav: API reference
order: 58
category: Reference
---

# SDK API 참조

`@getpaseo/client`에서 지원되는 모든 런타임 값과 TypeScript 유형을 가져옵니다.

## `createPaseoClient(config)`

연결을 열지 않고 클라이언트를 생성합니다.

필수 구성:

| 필드 | 유형 | 의미 |
| ----- | -------- | ------------------------------ |
| `url` | `string` | `/ws`을 포함한 데몬 WebSocket 엔드포인트. |

일반적인 선택적 구성:

| 필드 | 유형 | 기본값 | 의미 |
| ---------- | ------------- | -------------- | ------------------------------------------------ |
| `clientId` | `string` | 생성됨 | 로그 및 구독에 대한 안정적인 식별자입니다.    |
| `password` | `string` | 설정되지 않음 | 데몬 비밀번호.                                 |
| `authHeader` | `string` | 설정되지 않음 | 프록시에 대한 인증 헤더 값을 완료하세요. |
| `connectTimeoutMs` | `number` | 클라이언트 기본값 | 연결 마감일.                             |
| `reconnect.enabled` | `boolean` | 클라이언트 기본값 | 예상치 못한 연결 끊김 후 다시 연결하세요.        |
| `reconnect.baseDelayMs` | `number` | 클라이언트 기본값 | 초기 재연결 지연.                         |
| `reconnect.maxDelayMs` | `number` | 클라이언트 기본값 | 최대 재연결 지연.                         |
| `logger` | `PaseoLogger` | 설정되지 않음 | 디버그, 정보, 경고 및 오류 싱크.            |

Relay E2EE 클라이언트는 `e2ee.enabled` 및 `e2ee.daemonPublicKeyB64`을 전달할 수도 있습니다. `appVersion`, `runtimeGeneration` 및 런타임 메트릭 옵션은 Paseo 클라이언트 표면에 존재합니다. 일반적인 통합에서는 이를 생략할 수 있습니다.

## 클라이언트 수명주기

| 방법 | 결과 | 행동 |
| --------- | ----------------- | ------------------------------------------------------------ |
| `connect()` | `Promise<void>` | 데몬이 서버 정보를 보낸 후 확인됩니다.                   |
| `close()` | `Promise<void>` | 연결을 닫고 이 클라이언트를 삭제합니다.                           |
| `ensureConnected()` | `void` | 클라이언트가 연결되어 있지 않으면 발생합니다.                                    |
| `getConnectionState()` | `ConnectionState` | `idle`, `connecting`, `connected`, `disconnected` 또는 `disposed`을 반환합니다. |

`close()` 뒤에 새 클라이언트를 만듭니다.

## `client.agents`

| 방법 | 결과 | 행동 |
| ------- | --------- | ---------------------------------------------------------------------------------- |
| `list(options?)` | `PaseoAgentListResult` | 에이전트 페이지를 나열합니다. `scope`, `filter`, `sort`, `page` 및 `subscribe`은 데몬 디렉터리 쿼리와 일치합니다. |
| `create(options)` | `PaseoAgentHandle` | `cwd`에 대한 에이전트와 새로운 작업 영역을 만듭니다. `config`이 필요합니다.                                         |
| `ref(agentOrId)` | `PaseoAgentHandle` | 가져오지 않고 로컬 핸들을 만듭니다.                                                                     |
| `subscribe(handler)` | 구독 취소 기능 | 이 API 인스턴스의 로컬 리스너입니다. 소유된 `list({ subscribe: {} })` 관찰이 필요합니다.                      |

`list({ subscribe: {} })`는 `subscriptionId`와 소유된 `subscription`도 반환합니다. `subscribe({ snapshot, update, error? })` 콜백은 범위가 지정된 유선 업데이트보다 먼저 스냅샷을 받습니다. `release()`는 해당 관찰을 종료합니다. 기능을 지원하는 데몬은 ID를 할당하고 관찰을 서로 독립적으로 유지합니다. 이전 데몬은 로컬 ID와 기존 공유 전달 동작을 사용합니다. 일반 목록은 관찰을 만들지 않습니다. 같은 계약이 작업공간 목록에도 적용됩니다. [이벤트](./events.md)를 참조하세요.

생성 옵션에는 `config`, `cwd`, `parent`, `title`, `prompt`, `env`, `outputSchema`, `images`, `attachments`, `git`, `worktree`, `autoArchive`, `background`, `labels`가 포함됩니다.

`parent`는 호스트 로컬 에이전트 ID, `AgentAddress`(`{ serverId, agentId }`) 또는 에이전트 핸들을
받습니다. 핸들의 `address`는 연결이 끊어진 뒤에도 호스트 ID를 유지합니다.
`hosts.client(serverId)`를 통해 생성할 때는 부모 핸들 또는 완전한 주소를 전달하세요. SDK가 부모
메타데이터를 대상에 전달합니다.

`background`는 [백그라운드 에이전트](./agents.md#run-a-helper-as-a-background-agent)를 생성합니다. 호출이 작업공간도 만들면 해당 작업공간 역시 백그라운드가 됩니다. `parent`가 있고 값을 생략하면 상위 에이전트의 `background` 값이 적용됩니다. 포함 검색은 [백그라운드 작업공간](./workspaces.md)을 참조하세요.

`config` 수락:

| 필드 | 유형 | 의미 |
| ------------------ | ------------ | ------------------------------------------------------------------------------------------------- |
| `provider` | `string` | `provider/model` 선택이 필요합니다.                                                              |
| `modeId` | `string` | 공급자 작동 또는 권한 모드.                                                            |
| `thinkingOptionId` | `string` | 공급자 추론 수준.                                                                         |
| `featureValues` | `Record<string, unknown>` | `providers.listFeatures`을 통해 발견된 기능의 값입니다.                                  |
| `options` | JSON 객체 | 엄격하게 검증된 공급자 기본 설정입니다. [공급자 옵션](/docs/sdk/provider-options)을 참조하세요. |
| `systemPrompt` | `string` | 추가 시스템 또는 개발자 지침.                                                      |
| `mcpServers` | MCP 서버 맵 | 세션 범위 MCP 서버.                                                                       |
| `toolPolicy` | 도구 정책 | 묻지 않고 권한 요청에 응답합니다. [도구 정책](#tool-policy)을 참조하세요.                      |

### 도구 정책

```ts
toolPolicy: {
  preapproved: [
    { kind: "mcp", server: "github", tool: "get_issue" },
    { kind: "tool", name: "Bash" },
  ],
  unmatched: "deny",
}
```

| 필드          | 의미                                                                                         |
| ------------- | -------------------------------------------------------------------------------------------- |
| `preapproved` | 승인할 요청. `mcp`는 서버와 도구 이름을 지정하고, `tool`은 공급자 자체의 도구 이름입니다.    |
| `unmatched`   | `"ask"`(기본값)는 사람을 기다립니다. `"deny"`는 다른 모든 도구와 질문을 거부합니다.        |
| `denyMessage` | 거부될 때 에이전트에게 전달되는 내용입니다.                                                  |

이 정책은 모든 공급자에서 `modeId`와 `options` 위에 적용됩니다. 공급자가 묻는 항목에만 응답합니다. 공급자가 자체적으로 허용하거나 차단하는 도구는 정책에 도달하지 않습니다. 아무도 지켜보지 않는 에이전트에는 `unmatched: "deny"`를 사용하세요. 그런 에이전트의 하위 에이전트도 승인을 상속하지 않고 거부합니다.

`tool` 이름은 공급자마다 다릅니다(Claude Code의 `Bash`, OpenCode의 `shell`). MCP 도구와 일치하지 않습니다.

### 에이전트 핸들

| 회원 | 결과 | 행동 |
| -------------- | --------------------------------- | ------------------------------------------------------------------------------------------------- |
| `id` | `string` | 안정적인 데몬 에이전트 ID입니다.                                                                           |
| `address` | `AgentAddress` | 완전한 `{ serverId, agentId }` ID입니다. 이 값을 설정하려면 연결된 호스트가 필요합니다. |
| `workspaceId` | `string \| null` | 현재 작업공간 배치.                                                                      |
| `cwd` | `string \| null` | 현재 작업 디렉토리.                                                                        |
| `status` | 에이전트 상태 또는 `null` | 현재 수명주기 상태.                                                                         |
| `capabilities` | 기능 플래그 또는 `null` | 공급자 세션이 지원하는 기능. |
| `availableModes` | 에이전트 모드 또는 `null` | 세션이 전환할 수 있는 모드. |
| `pendingPermissions` | 권한 요청 또는 `null` | 응답을 기다리는 요청. |
| `activeTurn` | 활성 턴 또는 `null` | 진행 중인 턴과 해당 `turnId`, `startedAt`. |
| `lastUsage` | 사용량 또는 `null` | 마지막 턴의 토큰 수, 비용, 컨텍스트 창 사용량. |
| `lastError` | `string \| null` | 데몬이 에이전트에 대해 기록한 마지막 오류. |
| `features` | 에이전트 기능 또는 `null` | 공급자 기능 토글 및 선택 항목과 현재 값. |
| `runtimeInfo` | 런타임 정보 또는 `null` | 실시간 공급자, 세션 ID, 모델, 추론 옵션 및 모드. |
| `archivedAt` | `string \| null` | 보관 타임스탬프. 에이전트가 활성 상태이면 `null`. |
| `current()` | `PaseoAgent \| null` | 이 핸들에서 관찰된 현재 세부 값입니다. 절대 가져오지 않습니다.                                    |
| `refresh(requestId?)` | `PaseoAgentRefetchResult \| null` | 현재 에이전트 및 프로젝트 배치를 가져옵니다.                                                  |
| `send(text, options?)` | `Promise<void>` | 데몬이 프롬프트를 수락하면 해결됩니다.                                                      |
| `respondToPermission(options)` | `Promise<void>` | `requestId`로 대기 중인 권한 요청에 허용 또는 거부 `response`를 답합니다. |
| `run(text, options?)` | `PaseoAgentRunResult` | 프롬프트를 보내고 해당 차례를 기다립니다. `timeoutMs`은 대기 시간을 제어합니다. 기본값은 10분입니다. |
| `waitForFinish(timeoutMs?)` | `PaseoAgentRunResult` | 초기 프롬프트를 포함하여 활성 차례를 기다립니다. 기본 시간 초과: 10분.              |
| `commands(options?)` | `PaseoAgentCommandsResult` | 실시간 세션에 슬래시 명령과 내장 스킬을 요청합니다. 옵션은 `requestId`입니다. |
| `subscribe(handler)` | 구독 취소 기능 | 이 ID에 대한 에이전트 디렉터리 업데이트를 필터링하고 핸들 속성을 새로 고칩니다.                   |
| `archive()` | `{ archivedAt }` | 에이전트를 일시 삭제하고 해당 런타임을 닫습니다.                                                    |
| `detach()` | `Promise<void>` | 에이전트를 중지하지 않고 상위 관계를 제거합니다.                                       |
| `backgroundWork.list(options?)` | `Promise<PaseoAgentBackgroundWorkItem[]>` | 에이전트의 현재 백그라운드 작업을 한 번 읽습니다. `features.agentBackgroundWork`가 필요합니다. 옵션은 `requestId`, `timeout`입니다. |
| `backgroundWork.stop(item, options?)` | `Promise<void>` | 중지할 수 있는 항목을 중지하고 공급자 확인을 기다립니다. `list` 또는 `subscribe`가 반환한 항목을 전달하세요. `features.agentBackgroundWorkStop`이 필요합니다. |
| `backgroundWork.subscribe(listener, options?)` | `() => void` | 현재 목록으로 `listener`를 호출하고, 재연결할 때마다 다시 호출한 뒤, 변경이 있을 때마다 전체 목록으로 호출합니다. `onError`는 목록 읽기 실패를 받습니다. `features.agentBackgroundWork`가 필요합니다. 구독 취소 함수를 반환합니다. |

`workspaceId`부터 `archivedAt`까지는 핸들이 마지막으로 관찰한 스냅샷을 반영합니다. `ref()`에서 생성한 핸들은 `refresh()`, `run()`, `waitForFinish()`, 타임라인 다시 가져오기 또는 `subscribe()`가 스냅샷을 전달할 때까지 이 속성을 모두 `null`로 읽습니다. 관찰한 스냅샷의 선택적 값도 `null`로 읽힙니다. 전체 스냅샷이 필요하거나 이러한 상태를 구분해야 할 때는 `current()`를 호출하세요.

`PaseoAgentRunResult`에는 `status`, `final`, `error` 및 `lastMessage`이 포함됩니다. `final`은 핸들이 있는 경우 핸들을 새로 고칩니다.

`PaseoAgentCommandsResult`에는 `agentId`, `commands`, `error`가 포함됩니다. 각 명령에는 `name`, `description`, `argumentHint`와 선택적 `kind`인 `"command"` 또는 `"skill"`이 있습니다. 응답할 수 없는 공급자는 호출을 거부하지 않고 `error`에 이를 보고하며, 명령 목록을 전혀 노출하지 않는 공급자는 빈 배열을 반환합니다.

### 타임라인 핸들

`agent.timeline.refetch(options?)`이 페이지를 가져옵니다. 옵션은 `direction`, `cursor`, `limit`, `projection`, `wholeTurns` 및 `requestId`입니다. `wholeTurns: true`는 `tail` 또는 `before` 페이지가 포함한 가장 오래된 턴의 시작점까지 페이지 범위를 거슬러 확장하므로 `{ direction: "tail", limit: 1, wholeTurns: true }`는 최신 턴을 전체 반환합니다. `features.wholeTurnTimeline`이 필요하며, 이전 호스트는 이 옵션을 무시하고 `limit`개 항목으로 이루어진 페이지를 반환합니다.

`agent.timeline.subscribe(handler)`은 이 에이전트에 대한 네트워크 수요를 설정하고 재연결 후 복원합니다. 구독 취소 함수는 해당 수요를 해제합니다. 작업을 시작하기 전에 초기 데몬 확인을 위해 `unsubscribe.ready`를 기다리세요. 전달은 라이브 전용입니다. 재연결하면 로컬 `subscription_restored` 이벤트가 발생하며 놓친 기록은 `refetch()`로 명시적으로 요청해야 합니다. 라이브 교체는 이전 epoch를 무효화하고, 라이브 되감기는 일정 범위의 항목을 제거하면서 epoch를 유지합니다. 콜백 형태, 페이징, 실패 동작은 [타임라인 이벤트](./events.md#follow-timeline-events)를 참조하세요.

## `client.projects`

| 메서드 | 결과 | 동작 |
| ---------------- | ------------------------ | ----------------------------------------------------------------------------- |
| `list(options?)` | `PaseoProjectListResult` | 활성 작업공간이 없는 프로젝트를 포함해 등록된 모든 프로젝트를 나열합니다. |
| `subscribe(handler)` | 구독 취소 기능 | 향후 프로젝트 업데이트를 요청하며 구독 취소 시 수요를 해제합니다. `list()`가 초기 상태를 제공합니다. |

[이벤트](./events.md#follow-provider-catalog-changes)에서 명시적인 이벤트 관찰과 정리 방법을 참조하세요.

## `client.workspaces`

| 방법 | 결과 | 행동 |
| --- | --- | --- |
| `list(options?)` | `PaseoWorkspaceListResult` | 작업공간 디렉터리를 나열, 필터, 페이징하거나 구독합니다. |
| `open(cwd)` | `PaseoWorkspaceHandle` | 디렉터리에 대한 활성 작업공간을 재사용하거나 하나를 만듭니다. |
| `create(options)` | `PaseoWorkspaceHandle` | 항상 새 디렉터리 기반 또는 Paseo 작업 트리 작업공간을 만듭니다. `background: true`는 기본 검색에서 숨깁니다. |
| `ref(workspaceOrId)` | `PaseoWorkspaceHandle` | 로컬 핸들을 만듭니다. |
| `archive(workspaceOrId, options?)` | `PaseoWorkspaceArchiveResult` | 먼저 핸들을 만들지 않고 보관합니다. [보관 옵션](#workspace-archive)을 참조하세요. |
| `subscribe(handler)` | 구독 취소 기능 | 이 API 인스턴스의 로컬 리스너입니다. 소유된 `list({ subscribe: {} })` 관찰이 필요합니다. |

`create({ source, agent, background })`는 작업공간과 첫 번째 에이전트를 함께 만듭니다. `agent`에는 `worktree`, `git`, `onEvent`, `idempotencyKey`, `requestId`를 제외한 에이전트 생성 옵션을 사용할 수 있습니다. `background`는 작업공간 옵션에 설정하세요. `agent.background`는 거부됩니다. [결합 생성 예제](./agents.md#run-work-in-a-background-workspace)를 참조하세요.

작업 영역 핸들은 `id`, `projectId`, `directory`, `name`, `status`, `current()`, `refresh()`, `setTitle(title)`, `archive(options?)` 및 `subscribe()`을 노출합니다. 파생된 작업공간 이름으로 복원하려면 `setTitle`에 `null`을 전달하세요. 작업공간 ID나 디렉터리를 반복하지 않고 에이전트를 생성하려면 `workspace.agents.create(options)`을 사용하세요.

### 작업공간 보관

`archive`는 `{ force?, requestId? }`를 받습니다. `force`를 사용하지 않으면 경고가 보관을 차단합니다. 결과에는 `archivedAt: null`이 들어가고, `error`에는 한 줄 요약(첫 번째 경고, 플러그인이 보고했다면 앞에 붙는 플러그인 이름, 나머지 경고 개수)이 설정되며, `warnings: PaseoArchiveWarning[]`에는 경고가 들어갑니다. 아무것도 변경되지 않습니다. `force: true`를 사용하면 Paseo가 플러그인 검사를 포함한 검사를 건너뛰고 보관합니다. [핸들 새로 고침 및 보관](./workspaces.md#refresh-and-archive-a-handle)을 참조하세요.

`PaseoArchiveWarning`은 `{ message, code?, params?, plugin? }`입니다. 플러그인이 경고를 보고한 경우 `plugin`은 `{ id, name }`입니다.

위치 인수를 사용하는 `archive(workspaceOrId, requestId)` 및 `handle.archive(requestId)` 형식은 더 이상 권장되지 않습니다. 대신 `{ requestId }`를 전달하세요.

## `client.terminals`

터미널 작업에는 작업공간 터미널을 지원하는 호스트가 필요합니다. 오래된 호스트에는 터미널 요청을 보내지 않으며 SDK가 호스트 업데이트 오류를 발생시킵니다.

| 메서드 | 결과 | 동작 |
| ------------------- | ---------------------------------- | ---------------------------------------------------------------------------------- |
| `create(options)` | `Promise<PaseoTerminalHandle>` | 필수 `workspaceId`가 소유하는 터미널을 만듭니다. |
| `list(options?)` | `Promise<PaseoTerminalListResult>` | `{ entries, requestId }`를 반환합니다. 필터를 생략하면 이 호스트의 모든 터미널을 나열합니다. |
| `ref(terminalOrId)` | `PaseoTerminalHandle` | 가져오거나 터미널 스트림에 연결하지 않고 로컬 핸들을 만듭니다. |

생성 옵션:

| 필드 | 의미 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `workspaceId` | 필수 활성 작업공간 ID입니다. 알 수 없거나 보관된 ID는 실패합니다. |
| `cwd` | 선택적 절대 프로세스 작업 디렉터리입니다. 기본값은 작업공간 디렉터리이며, 바꿔도 소유권은 변경되지 않습니다. |
| `name` | 선택적 터미널 이름입니다. |
| `command`, `args` | 선택적 실행 파일 및 인수 배열입니다. 생략하면 기본 셸을 시작합니다. |
| `size` | 선택적 초기 뷰포트 `{ rows, cols }`입니다. |
| `requestId` | 선택적 요청 상관관계 ID입니다. |

목록 옵션은 `workspaceId`, `cwd`, `requestId`입니다. `workspaceId`는 작업공간 디렉터리 밖에서 시작한 터미널을 포함해 소유권으로 선택합니다. 이 값이 있으면 `cwd`는 결과를 제한하지 않습니다. ID가 없으면 `cwd`는 작업공간 루트 디렉터리로 필터링합니다. 각 항목에는 `id`, `workspaceId`, `cwd`, `name`이 포함되며 `cwd`는 터미널이 실제로 시작된 디렉터리입니다.

터미널 핸들은 다음을 노출합니다.

| 메서드 | 결과 | 동작 |
| ------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `current()` | `PaseoTerminal \| null` | 생성, `ref(snapshot)` 또는 새로 고침에서 얻은 마지막 스냅샷입니다. ID로 만든 핸들은 빈 상태에서 시작합니다. |
| `refresh(options?)` | `Promise<PaseoTerminal \| null>` | 터미널 스냅샷을 가져오며, 더 이상 존재하지 않으면 `null`을 반환합니다. `requestId`를 받습니다. |
| `write(data)` | `number` | 키 이름을 해석하지 않고 리터럴 텍스트를 보냅니다. 입력의 UTF-16 길이를 반환합니다. |
| `sendKeys(keys)` | `number` | 키 토큰을 확장해 결합된 입력을 보냅니다. UTF-16 길이를 반환합니다. |
| `capture(options?)` | `Promise<PaseoTerminalCaptureResult>` | `{ terminalId, lines, totalLines, requestId }`를 반환합니다. |
| `kill(requestId?)` | `Promise<void>` | 터미널이 종료될 때까지 기다립니다. 이미 제거된 터미널을 종료해도 성공합니다. |

`sendKeys()`는 `Enter`, `Tab`, `Escape`, `Space`, `BSpace`, `C-c`, `C-d`, `C-z`, `C-l`, `C-a`, `C-e`를 인식합니다. 다른 문자열은 그대로 전달됩니다. 입력 메서드는 명령 실행을 기다리거나 터미널이 입력을 처리했는지 확인하지 않고 전송합니다.

캡처 옵션은 `start`, `end`, `stripAnsi`, `requestId`입니다. 행 경계는 스크롤백과 뷰포트 전체에서 0부터 시작하며 양 끝을 포함합니다. 음수 경계는 끝에서부터 셉니다. 경계를 생략하면 모든 행을 캡처합니다. `stripAnsi`의 기본값은 `true`입니다. 터미널이 없으면 빈 행을 반환합니다.

`workspace.terminals.create(options?)`와 `workspace.terminals.list(options?)`를 사용하면 핸들에서 작업공간 ID를 제공합니다. 생성은 `workspaceId`를 제외한 같은 옵션을 받고, 목록은 `requestId`만 받습니다. 플러그인은 `usePaseo()`와 핸들러의 `paseo` 컨텍스트를 통해 이 메서드를 사용할 수 있습니다.

## `client.providers`

| 방법 | 결과 | 행동 |
| -------------------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `waitForReady(options?)` | `PaseoProviderSnapshotResult` | 로드되는 공급자가 없을 때까지 기다립니다. 기본 시간 초과: 60초. 데몬이 작업공간 스냅샷을 상호 연관시킬 수 없는 경우 업데이트 호스트 오류로 거부됩니다. |
| `snapshot(options?)` | `PaseoProviderSnapshotResult` | 현재 카탈로그를 즉시 반환합니다.                                                                                                                 |
| `refresh(options?)` | 승인 | 모든 공급자 또는 선택한 공급자에 대해 카탈로그를 강제로 새로 고칩니다.                                                                                                    |
| `listAvailable()` | 가용성 결과 | 설치된 공급자 가용성을 보고합니다.                                                                                                                 |
| `listModels(provider, options?)` | 모델 결과 | 하나의 공급자 및 디렉터리에 대한 모델을 검색합니다.                                                                                                         |
| `listModes(provider, options?)` | 모드 결과 | 권한 또는 작동 모드를 검색합니다.                                                                                                                 |
| `listFeatures(draftConfig)` | 기능 결과 | 현재 초안 공급자 구성의 기능을 검색합니다.                                                                                         |
| `diagnostic(provider)` | 진단 결과 | 사람이 읽을 수 있는 설정 진단을 반환합니다.                                                                                                                |
| `listUsage(options?)` | `PaseoProviderUsageResult` | 정규화된 구독 기간, 잔액 및 공급자 세부 정보를 반환합니다. 지원하지 않는 경우 호스트 업데이트 오류로 거부됩니다. 옵션은 `requestId`입니다. |
| `subscribe(handler)` | 구독 취소 기능 | 향후 카탈로그 업데이트를 요청하며 구독 취소 시 수요를 해제합니다.                                                                                            |

## `client.config`

`config.get(requestId?)`은 데몬의 변경 가능한 구성을 반환합니다.

`config.patch(patch, requestId?)`은 업데이트된 구성을 검증하고 유지하며 반환합니다. 에이전트별 선택이 아닌 호스트 구성을 위해 이 관리 화면을 사용하십시오. 패치는 해당 데몬을 사용하는 모든 클라이언트와 향후 에이전트에 영향을 미칩니다.

## `client.hosts`

선택한 데몬에 연결된 호스트를 관리합니다. 관리하는 데몬과 대상이 모두 연결된 호스트를 지원해야 합니다.

```ts
const directory = await client.hosts.list();
const registration = await client.hosts.add({
  connection: "ssh://deploy@build-box",
  label: "Build box",
  metadata: { team: "infra" },
  sourceKey: "build-box",
});
await client.hosts.update(registration.registrationId, { enabled: false });
await client.hosts.remove(registration.registrationId);
```

`list()`는 `{ self: { serverId, label }, hosts }`를 반환합니다. 각 호스트에는 등록 ID와 서버 ID,
레이블, 인증된 소스, 문자열 메타데이터, 활성화 상태, 연결 상태, 안전한 대상 설명,
마지막 온라인/재시도 타임스탬프 및 조치 가능한 오류가 포함됩니다. 자격 증명은 절대 반환되지 않습니다.
유효하지만 연결할 수 없는 연결은 저장 후 재시도합니다. 잘못된 구문은 저장하지 않고 실패합니다.

`update(registrationId, patch)`는 `label`, `metadata`, `enabled`, `connection`, `replaceIdentity`를
받습니다. 메타데이터는 전체 맵을 교체합니다. 연결을 교체해도 예상 서버 ID는 유지되며,
`replaceIdentity: true`일 때만 새 대상을 명시적으로 받아들입니다.

`observe()`는 소유 구독을 반환합니다. `ready`를 기다리고 스냅샷과 `hosts.changed` 업데이트를
구독한 다음 `release()`를 호출하세요. 관찰은 다시 연결된 후 현재 스냅샷을 복원합니다.

```ts
const remote = await client.hosts.client("srv_build_box");
try {
  const workspaces = await remote.workspaces.list();
  const providers = await remote.providers.listAvailable();
  await remote.agents.ref("agent_on_build_box").send("Continue the investigation");
} finally {
  await remote.dispose();
}
```

`client(serverId)`는 선택한 데몬을 통해 해당 대상에 바인딩된 호출자 소유 `PaseoApi`를 반환합니다.
일반 API의 시그니처는 유지됩니다. 경로와 ID는 대상에 속합니다. 로컬 서버 ID를 선택하면 로컬 범위를
반환합니다. 라우팅은 한 홉을 지원합니다.

범위 하나를 폐기하면 형제 범위를 닫거나 저장된 호스트를 삭제하지 않고 해당 범위의 관찰을 해제합니다.
원본을 폐기하면 연쇄적으로 폐기됩니다. 관찰은 일반 클라이언트 수명주기를 통해 복구됩니다. 연결 중에는
새 요청이 기존의 제한된 전송 큐를 사용하며, 연결이 끊긴 요청은 실패합니다. 연결이 끊기면 기존 대기자와
대기열의 전송이 지워집니다. 일반적인 복구 불가능 요청은 재생되지 않으며, 기존의 승인된/멱등 생성 복구는
요청 ID를 유지합니다. 제출한 요청의 응답이 유실되면 `DaemonConnectionError`
(`code: "DAEMON_CONNECTION_LOST"`)와 선택적 `outcome: "unknown"`, 알려진 `serverId`로 거부됩니다.
변경 작업을 재시도하기 전에 상태를 검사하세요.

등록과 호스트 획득 실패는 안정적인 `code`를 노출합니다. 값은 `host_unknown`, `host_disabled`,
`host_offline`, `permission_denied`, `unsupported_capability`, `authentication_failed`,
`server_id_mismatch`, `self_host`, `duplicate_host`입니다. `access_denied`를 비롯한 일반 RPC 권한 코드는
변경 없이 전달됩니다. 멀티플렉싱은 전송 계층이며, 소비자는 동일한 클라이언트/API 작업과 수명주기를
사용합니다. 검색이 실행 권한을 부여하지는 않습니다.

## 오류 및 정리

연결, 검증, 거부 및 시간 초과 실패는 해당 약속을 거부합니다. 권한 및 공급자 오류는 예상되는 에이전트 상태이므로 차례 결과는 `PaseoAgentRunResult.status`을 통해 반환됩니다.

항상 `finally`에서 클라이언트를 닫으세요. 클라이언트를 닫으면 로컬 수신기와 네트워크 연결이 제거됩니다. 에이전트를 중지하거나 작업 영역을 보관하지 않습니다.
