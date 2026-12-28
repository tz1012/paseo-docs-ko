---
title: TypeScript SDK API
description: Public configuration, methods, handles, provider options, defaults, and lifecycle behavior for @getpaseo/client.
nav: TypeScript SDK API
order: 73
category: References
---

# 타입스크립트 SDK API

지원되는 모든 런타임 값과 TypeScript 유형을 다음에서 가져옵니다. `@getpaseo/client`. 연습 및 패턴은 다음을 참조하세요. [SDK 개요](/docs/sdk), [에이전트 및 작업 영역](/docs/sdk/agents-and-workspaces), [공급자 및 이벤트](/docs/sdk/providers-and-events), 그리고 [조리법](/docs/sdk/recipes).

## `createPaseoClient(config)` {#createpaseoclient}

연결을 열지 않고 클라이언트를 생성합니다.

필수 구성:

| 필드 | 유형     | 의미                                     |
| ----- | -------- | ------------------------------------------- |
| `url` | `string` | 다음을 포함한 데몬 WebSocket 엔드포인트 `/ws`. |

일반적인 선택적 구성:

| 필드                   | 유형          | 기본값        | 의미                                          |
| ----------------------- | ------------- | -------------- | ------------------------------------------------ |
| `clientId`              | `string`      | 생성됨      | 로그 및 구독에 대한 안정적인 식별자입니다.    |
| `password`              | `string`      | 설정되지 않음          | 데몬 비밀번호.                                 |
| `authHeader`            | `string`      | 설정되지 않음          | 프록시에 대한 인증 헤더 값을 완료하세요. |
| `connectTimeoutMs`      | `number`      | 클라이언트 기본값 | 연결 마감일.                             |
| `reconnect.enabled`     | `boolean`     | 클라이언트 기본값 | 예상치 못한 연결 끊김 후 다시 연결하세요.        |
| `reconnect.baseDelayMs` | `number`      | 클라이언트 기본값 | 초기 재연결 지연.                         |
| `reconnect.maxDelayMs`  | `number`      | 클라이언트 기본값 | 최대 재연결 지연.                         |
| `logger`                | `PaseoLogger` | 설정되지 않음          | 디버그, 정보, 경고 및 오류 싱크.            |

Relay E2EE 클라이언트도 통과할 수 있습니다. `e2ee.enabled` 그리고 `e2ee.daemonPublicKeyB64`. `appVersion`, `runtimeGeneration`및 Paseo 클라이언트 표면에 대한 런타임 메트릭 옵션이 있습니다. 일반적인 통합에서는 이를 생략할 수 있습니다.

## 클라이언트 수명주기 {#client-lifecycle}

| 방법                 | 결과            | 행동                                                                  |
| ---------------------- | ----------------- | ------------------------------------------------------------------------- |
| `connect()`            | `Promise<void>`   | 데몬이 서버 정보를 보낸 후 확인됩니다.                   |
| `close()`              | `Promise<void>`   | 연결을 닫고 이 클라이언트를 삭제합니다.                           |
| `ensureConnected()`    | `void`            | 클라이언트가 연결되어 있지 않으면 발생합니다.                                    |
| `getConnectionState()` | `ConnectionState` | 반품 `idle`, `connecting`, `connected`, `disconnected`, or `disposed`. |

다음 이후에 새 클라이언트 생성 `close()`.

## `client.agents` {#clientagents}

| 방법               | 결과                 | 행동                                                                                                     |
| -------------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `list(options?)`     | `PaseoAgentListResult` | 에이전트 페이지를 나열합니다. `scope`, `filter`, `sort`, `page`, 그리고 `subscribe` 데몬 디렉터리 쿼리와 일치합니다. |
| `create(options)`    | `PaseoAgentHandle`     | 에이전트와 새로운 작업공간을 생성합니다. `cwd`. 필요하다 `config`.                                         |
| `ref(agentOrId)`     | `PaseoAgentHandle`     | 가져오지 않고 로컬 핸들을 만듭니다.                                                                     |
| `subscribe(handler)` | 구독 취소 기능   | 이 API 인스턴스의 로컬 리스너입니다. 소유가 필요합니다 `list({ subscribe: {} })` 관찰.               |
| `subscribeAttention(listener)` | 구독 | 에이전트에게 사람의 확인이 필요할 때 알립니다. [에이전트 확인 필요 알림](#agent-attention)을 참조하세요. |
| `listRecentProviderSessions(options?)` | `PaseoRecentProviderSessionsResult` | 가져올 수 있는 제공자 세션을 나열합니다. [공급자 세션](#provider-sessions)을 참조하세요.                         |
| `import(options)`                      | `PaseoAgentHandle`                  | 공급자 세션을 에이전트로 가져옵니다.                                                                      |

`list({ subscribe: {} })` 또한 `subscriptionId` 그리고 소유한 `subscription`. 그 `subscribe({ snapshot, update, error? })` 콜백은 범위가 지정된 와이어 업데이트 전에 스냅샷을 수신합니다. `release()` 관찰을 종료합니다. 가능 데몬은 ID를 할당하고 관찰을 독립적으로 유지합니다. 이전 데몬은 로컬 ID와 설정된 공유 전달 동작을 사용합니다. 일반 목록은 관찰을 생성하지 않습니다. 작업공간 목록에도 동일한 계약이 적용됩니다. 참조 [공급자 및 이벤트](/docs/sdk/providers-and-events).

생성 옵션에는 다음이 포함됩니다. `config`, `cwd`, `parent`, `title`, `prompt`, `env`, `outputSchema`, `images`, `attachments`, `git`, `worktree`, `autoArchive`, `background`, 그리고 `labels`.

`parent` 호스트-로컬 에이전트 ID를 허용합니다. `AgentAddress` (`{ serverId, agentId }`) 또는 에이전트 핸들입니다. 손잡이 `address` 연결이 끊어진 후에도 호스트 ID를 유지합니다. 통해 생성할 때 `hosts.client(serverId)`, 상위 핸들 또는 전체 주소를 전달합니다. SDK는 상위 메타데이터를 대상으로 전달합니다.

`background` 생성 [백그라운드 에이전트](/docs/sdk/agents-and-workspaces#run-a-helper-as-a-background-agent). 호출로 인해 생성되는 작업 공간도 배경입니다. 와 `parent` 가치가 없으며 부모의 것입니다. `background` 적용됩니다. 참조 [에이전트 및 작업 영역](/docs/sdk/agents-and-workspaces) 포괄적인 발견을 위해.

`config` 다음을 수락합니다:

| 필드              | 유형                      | 의미                                                                                                                                   |
| ------------------ | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `provider`         | `string`                  | 필수 `provider/model` 선택.                                                                                                      |
| `modeId`           | `string`                  | 공급자 작동 또는 권한 모드.                                                                                                    |
| `thinkingOptionId` | `string`                  | 공급자 추론 수준.                                                                                                                 |
| `options`          | JSON 객체               | 엄격하게 검증된 공급자 기본 설정입니다. 참조 [제공업체 옵션](#provider-options).                                                  |
| `featureValues`    | `Record<string, unknown>` | 더 이상 사용되지 않는 별칭 `options`. 다음을 통해 검색된 컨트롤 값 `providers.listControls` (또는 더 이상 사용되지 않음 `providers.listFeatures`). |
| `systemPrompt`     | `string`                  | 추가 시스템 또는 개발자 지침.                                                                                              |
| `mcpServers`       | MCP 서버 맵            | 세션 범위 MCP 서버.                                                                                                               |
| `toolPolicy`       | 도구 정책               | 묻지 않고 권한 요청에 응답합니다. 참조 [도구 정책](#tool-policy).                                                              |

### 도구 정책 {#tool-policy}

```ts
toolPolicy: {
  preapproved: [
    { kind: "mcp", server: "github", tool: "get_issue" },
    { kind: "tool", name: "Bash" },
  ],
  unmatched: "deny",
}
```

| 필드         | 의미                                                                                     |
| ------------- | ------------------------------------------------------------------------------------------- |
| `preapproved` | 승인을 요청합니다. `mcp` 서버와 도구의 이름을 지정합니다. `tool` 공급자 고유의 도구 이름입니다. |
| `unmatched`   | `"ask"` (기본값) 사람을 기다립니다. `"deny"` 다른 모든 도구와 질문을 거부합니다.       |
| `denyMessage` | 거부 시 대리인에게 전달되는 내용.                                                        |

이 정책은 다음 사항에 적용됩니다. `modeId` 그리고 `options`, 모든 공급자에 대해. 공급자가 요청한 내용에만 답변합니다. 공급자가 자체적으로 허용하거나 차단하는 도구는 정책에 도달하지 않습니다. 사용 `unmatched: "deny"` 에이전트의 경우 아무도 시청하지 않습니다. 그러한 대리인의 하위 대리인도 승인을 상속받지 않고 거부합니다.

A `tool` 이름은 공급자마다 다릅니다(`Bash` 클로드 코드에서는 `shell` 오픈코드에서). MCP 도구와 일치하지 않습니다.

### 에이전트 확인 필요 알림 {#agent-attention}

`subscribeAttention(listener)`는 에이전트가 완료되거나 실패하거나 권한 응답을 기다릴 때 호스트에서 발생하는 실시간 확인 필요 알림을 전달합니다. 턴마다 이벤트가 발생하는 것은 아닙니다. 에이전트가 자신이 시작한 에이전트를 기다리는 상태에서 턴이 끝나면 `finished` 알림이 발생하지 않으며, 이미 보류 중인 권한 요청이 있을 때 새 요청이 도착해도 알림이 추가되지 않습니다. 미리 에이전트를 나열하거나 추적할 필요는 없습니다. 구독을 중지하려면 반환된 함수나 `release()`를 호출하세요.

```ts
const attention = paseo.agents.subscribeAttention((event) => {
  if (event.type === "error") {
    console.error(event.error);
    return;
  }
  console.log(event.agentId, event.reason, event.timestamp);
});
await attention.ready;

// When you are done
await attention.release();
```

| 이벤트                                               | 의미                                           |
| --------------------------------------------------- | ------------------------------------------------- |
| `{ type: "attention", agentId, reason, timestamp }` | `reason`는 `finished`, `error` 또는 `permission`입니다. |
| `{ type: "error", error }`                          | 구독이 실패하여 해제되었습니다.         |

상위 에이전트가 있는 에이전트와 백그라운드 에이전트는 확인 필요 알림을 발생시키지 않습니다.

이벤트는 실시간으로만 전달됩니다. 연결이 끊어진 동안 발생한 알림은 재전송되지 않습니다. 놓친 상태를 확인하려면 에이전트의 `requiresAttention`과 `attentionReason`을 읽으세요.

이벤트를 받으려면 `workspace.read` 또는 `hub.execute` 권한이 필요합니다. `daemon.read`만 있고 두 권한이 모두 없는 호출자의 구독은 `ready`가 성공적으로 완료되지만 이벤트는 수신하지 않습니다.

클라이언트가 연결되어 있지 않거나 호스트가 `features.explicitEventSubscriptions`를 지원하지 않으면 `subscribeAttention`은 예외를 발생시킵니다. `paseo.dispose()`를 호출하거나 클라이언트를 닫아도 구독이 종료됩니다.

### 공급자 세션 {#provider-sessions}

공급자는 Paseo 외부에서 시작된 세션을 포함해 자체 세션을 저장합니다. `listRecentProviderSessions`는 어떤 에이전트도 보유하지 않은 세션을 최근 활동 순서로 반환하고 `import`는 그중 하나를 에이전트로 가져옵니다.

```ts
const { entries } = await paseo.agents.listRecentProviderSessions({ cwd: "/repo/app" });
const session = entries[0];
if (session) {
  const agent = await paseo.agents.import({
    providerId: session.providerId,
    providerHandleId: session.providerHandleId,
    cwd: session.cwd,
  });
}
```

| 목록 옵션 | 의미                                                                                        |
| ----------- | ---------------------------------------------------------------------------------------------- |
| `cwd`       | 이 디렉터리의 세션만.                                                               |
| `providers` | 이 공급자 ID만 있습니다.                                                                       |
| `since`     | 이 ISO 8601 시간 이후에 활성화된 세션만 해당됩니다.                                           |
| `limit`     | 반환할 개수(최대 200개). 기본값은 20입니다.                                               |
| `query`     | 대소문자를 무시하고 텍스트를 검색합니다. 공백 값은 무시됩니다. `features.importSessionSearch`가 필요합니다. |

결과는 `entries`를 포함하며 각 항목에는 `providerId`, `providerLabel`, `providerHandleId`, `cwd`, `title`, `firstPromptPreview`, `lastPromptPreview`, `lastActivityAt`가 있습니다. `filteredAlreadyImportedCount`는 이미 에이전트가 보유하고 있어 제외된 세션 수입니다. `providerErrors`는 자체 세션을 나열하지 못한 공급자를 표시합니다. 보고할 내용이 없으면 두 필드는 생략됩니다.

| 가져오기 옵션                    | 의미                                                                                                            |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `providerId`, `providerHandleId` | 필수의. 나열된 세션입니다.                                                                                  |
| `cwd`                            | 필수의. 나열된 세션의 디렉터리입니다.                                                                      |
| `workspaceId`                    | 이 작업공간으로 가져옵니다. `features.importSessionWorkspaceTarget`가 필요합니다.                                      |
| `newWorkspace`                   | `true`는 `cwd`의 새 작업 공간으로 가져옵니다. 이전 호스트는 이를 무시하고 이미 열려 있는 작업 공간을 사용합니다. |
| `labels`                         | 에이전트의 라벨입니다.                                                                                              |

`workspaceId` 또는 `newWorkspace`를 전달하고 둘 다 전달하지는 마십시오. 어느 쪽도 사용하지 않으면 에이전트는 `cwd`에 열려 있는 작업 공간에 참여하거나 Paseo가 작업 공간을 만듭니다.

목록에는 `workspace.read` 권한이 필요합니다. 가져오기에는 `workspace.write`가 필요합니다. 둘 다 `requestId`와 `timeoutMs`를 사용합니다.

### 에이전트 핸들 {#agent-handle}

| 회원                                                   | 결과                                     | 행동                                                                                                                                                                                                                       |
| -------------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`                                                     | `string`                                   | 안정적인 데몬 에이전트 ID입니다.                                                                                                                                                                                                        |
| `address`                                                | `AgentAddress`                             | 완료 `{ serverId, agentId }` 정체성; 이를 설정하려면 연결된 호스트가 필요합니다.                                                                                                                                          |
| `workspaceId`                                            | `string \| null`                           | 현재 작업공간 배치.                                                                                                                                                                                                   |
| `cwd`                                                    | `string \| null`                           | 현재 작업 디렉토리.                                                                                                                                                                                                     |
| `status`                                                 | 에이전트 상태 또는 `null`                     | 현재 수명주기 상태.                                                                                                                                                                                                      |
| `capabilities`                                           | 기능 플래그 또는 `null`                 | 공급자 세션이 지원하는 것.                                                                                                                                                                                            |
| `availableModes`                                         | 에이전트 모드 또는 `null`                      | 세션이 전환할 수 있는 모드입니다.                                                                                                                                                                                               |
| `pendingPermissions`                                     | 권한 요청 또는 `null`              | 응답을 기다리는 요청입니다.                                                                                                                                                                                                 |
| `activeTurn`                                             | 활성 턴 또는 `null`                      | 비행 중 차례 `turnId` 그리고 `startedAt`.                                                                                                                                                                             |
| `lastUsage`                                              | 사용법 또는 `null`                            | 마지막 턴의 토큰 수, 비용 및 상황 창 사용입니다.                                                                                                                                                                 |
| `lastError`                                              | `string \| null`                           | 에이전트에 대해 데몬이 기록한 마지막 오류입니다.                                                                                                                                                                                  |
| `options`                                                | `Record<string, unknown> \| null`          | 효과적인 공급자 옵션(`config.json` 기본값은 이 에이전트의 자체 옵션과 병합됩니다).                                                                                                                                      |
| `controls`                                               | 공급자 통제 또는 `null`                | 공급자가 옵션을 원하는 방식입니다. 컨트롤에는 값이 없습니다. 값 읽기 `options`.                                                                                                                                 |
| `metadata`                                               | `Record<string, JsonValue> \| null`        | 에이전트에 저장된 데이터 플러그인. Paseo는 키를 읽지 않습니다.                                                                                                                                                                     |
| `features`                                               | 에이전트 기능 또는 `null`                   | 더 이상 사용되지 않습니다. 사용하다 `controls` 그리고 `options`.                                                                                                                                                                                      |
| `runtimeInfo`                                            | 런타임 정보 또는 `null`                     | 라이브 제공자, 세션 ID, 모델, 사고 옵션 및 모드.                                                                                                                                                                   |
| `archivedAt`                                             | `string \| null`                           | 아카이브 타임스탬프 `null` 에이전트가 활성 상태인 동안.                                                                                                                                                                           |
| `provider`                                               | 공급자 ID 또는 `null`                      | 에이전트가 실행되는 공급자입니다.                                                                                                                                                                                                    |
| `title` | `string \| null` | 에이전트 제목. |
| `labels`                                                 | 라벨 또는 `null`                           | 에이전트의 라벨.                                                                                                                                                                                                           |
| `model`                                                  | `string \| null`                           | 선택된 모델.                                                                                                                                                                                                                |
| `currentModeId`                                          | `string \| null`                           | 사용중인 모드입니다.                                                                                                                                                                                                                   |
| `thinkingOptionId`                                       | `string \| null`                           | 구성된 사고 옵션; `null`는 공급자 기본값을 의미하기도 합니다.                                                                                                                                                            |
| `effectiveThinkingOptionId`                              | `string \| null`                           | 공급자 기본값을 포함하여 사용 중인 사고 옵션입니다.                                                                                                                                                                          |
| `requiresAttention`                                      | `boolean \| null`                          | 에이전트가 확인을 기다리고 있는지 여부입니다.                                                                                                                                                                                  |
| `attentionReason`                                        | 이유 또는 `null`                           | 주의가 필요한 이유.                                                                                                                                                                                                        |
| `attentionTimestamp`                                     | `string \| null`                           | 관심이 필요하기 시작했을 때.                                                                                                                                                                                             |
| `sessionMetrics`                                         | 측정항목 또는 `null`                          | 공급자가 보고하는 세션 측정항목입니다.                                                                                                                                                                                          |
| `createdAt`                                              | `string \| null`                           | 생성 타임스탬프.                                                                                                                                                                                                            |
| `updatedAt`                                              | `string \| null`                           | 마지막 업데이트 타임스탬프입니다.                                                                                                                                                                                                         |
| `lastUserMessageAt`                                      | `string \| null`                           | 마지막 사용자 메시지의 타임스탬프입니다.                                                                                                                                                                                            |
| `background`                                             | `boolean \| null`                          | 기본 목록, 탭 및 알림에서 숨겨집니다.                                                                                                                                                                            |
| `current()`                                              | `PaseoAgent \| null`                       | 이 핸들에서 관찰된 현재 세부 값입니다. 절대 가져오지 않습니다.                                                                                                                                                                 |
| `refresh(requestId?)`                                    | `PaseoAgentRefetchResult \| null`          | 현재 에이전트 및 프로젝트 배치를 가져옵니다.                                                                                                                                                                               |
| `reload(options?)`                                       | `Promise<PaseoAgentRefetchResult \| null>` | 현재 구성으로 공급자 세션을 다시 열고 세션 열기 후크를 다시 실행합니다. 실행 중인 모든 회전을 중단하고 새로 고친 스냅샷을 반환합니다. 옵션: `requestId`.                                                   |
| `send(text, options?)`                                   | `Promise<void>`                            | 데몬이 프롬프트를 수락하면 해결됩니다.                                                                                                                                                                                   |
| `cancel(options?)` | `Promise<void>` | 실행 중인 턴을 중지합니다. |
| `delete(options?)`                                       | `Promise<void>`                            | 에이전트와 해당 기록을 영구적으로 삭제합니다. 보관하려면 `archive()`를 사용하세요.                                                                                                                                                   |
| `unarchive(options?)`                                    | `Promise<void>`                            | 에이전트를 다시 로드하지 않고 보관 취소합니다. `features.unarchiveAgent`가 필요합니다.                                                                                                                                                 |
| `clearAttention(options?)`                               | `Promise<void>`                            | 에이전트의 주의 상태를 지웁니다.                                                                                                                                                                                            |
| `update(patch, options?)`                                | `Promise<void>`                            | `title`를 설정하고 `labels`를 병합합니다. 빈 제목은 무시됩니다. 생략한 라벨은 그대로 유지됩니다.                                                                                                                                     |
| `applyConfig(patch, options?)`                           | `Promise<{ notice }>`                      | 모델, 모드, 사고 및 제공자 옵션을 함께 변경합니다. [실행 중인 에이전트 변경](#change-a-running-agent)을 참조하세요.                                                                                                           |
| `rewind(options)`                                        | `Promise<void>`                            | 대화, 파일 또는 둘 다를 이전 사용자 메시지로 반환합니다.                                                                                                                                                           |
| `buildForkContext(options?)`                             | `Promise<PaseoAgentForkContextResult>`     | 에이전트 기록을 새 에이전트에 대한 첨부 파일로 패키지합니다.                                                                                                                                                                 |
| `switchProvider(options)`                                | `Promise<PaseoAgentSwitchProviderResult>`  | 메시지를 보내지 않고 채팅을 다른 제공업체로 이동합니다.                                                                                                                                                                   |
| `respondToPermission(options)`                           | `Promise<void>`                            | 보류 중인 권한에 다음으로 응답합니다. `requestId` 허용 또는 거부 포함 `response`.                                                                                                                                                  |
| `setOptions(patch)`                                      | `Promise<void>`                            | 에이전트의 자체 공급자 옵션을 업데이트합니다. 최상위 키가 대체됩니다. `null` 키를 제거하므로 `config.json` 또는 공급자 기본값이 다시 적용됩니다. 공급자가 키를 실시간으로 적용할 수 없는 경우 거부됩니다.                                     |
| `setMetadata(patch)`                                     | `Promise<void>`                            | 에이전트에 최상위 플러그인 메타데이터 키를 설정합니다. `null` 키를 제거합니다. 호스트 기능이 필요합니다 `entityMetadata`.                                                                                                                |
| `run(text, options?)`                                    | `PaseoAgentRunResult`                      | 프롬프트를 보내고 해당 차례를 기다립니다. `timeoutMs` 대기를 제어합니다. 기본값은 10분입니다.                                                                                                                              |
| `waitForFinish(timeoutMs?)`                              | `PaseoAgentRunResult`                      | 초기 프롬프트를 포함하여 활성 차례를 기다립니다. 기본 시간 초과: 10분.                                                                                                                                           |
| `commands(options?)`                                     | `PaseoAgentCommandsResult`                 | 내장된 슬래시 명령과 기술을 포함하여 라이브 세션에 질문합니다. 옵션: `requestId`.                                                                                                                        |
| `subscribe(handler)`                                     | 구독 취소 기능                       | 이 ID에 대한 에이전트 디렉터리 업데이트를 필터링하고 핸들 속성을 새로 고칩니다.                                                                                                                                                |
| `archive()`                                              | `{ archivedAt }`                           | 에이전트를 일시 삭제하고 해당 런타임을 닫습니다.                                                                                                                                                                                 |
| `detach()`                                               | `Promise<void>`                            | 에이전트를 중지하지 않고 상위 관계를 제거합니다.                                                                                                                                                                    |
| `backgroundWork.list(options?)`                          | `Promise<PaseoAgentBackgroundWorkItem[]>`  | 에이전트의 현재 백그라운드 작업을 한 번 읽습니다. 필요하다 `features.agentBackgroundWork`. 옵션: `requestId`, `timeout`.                                                                                                      |
| `backgroundWork.stop(item, options?)`                    | `Promise<void>`                            | 중지 가능한 항목을 중지하고 공급자 확인을 기다립니다. 에서 반환한 항목을 전달합니다. `list` or `subscribe`. 필요하다 `features.agentBackgroundWorkStop`.                                                                      |
| `backgroundWork.subscribe(listener, options?)`           | `() => void`                               | 통화 `listener` 현재 목록을 사용하고, 다시 연결할 때마다 다시 사용하고, 변경될 때마다 전체 목록을 사용합니다. `onError` 실패한 목록 읽기를 받았습니다. 필요하다 `features.agentBackgroundWork`. 구독 취소 함수를 반환합니다. |
| `queue.list(options?)`                                   | `Promise<PaseoAgentQueueState>`            | 에이전트의 대기 중인 후속 메시지를 읽습니다. 옵션: `requestId`, `timeout`.                                                                                                                                                  |
| `queue.withdraw(messageId, options?)`                    | `Promise<PaseoAgentQueueWithdrawResult>`   | 실행되기 전에 대기 중인 메시지를 제거합니다. 옵션: `requestId`, `timeout`.                                                                                                                                                      |
| `queue.promote(messageId, activeTurnBehavior, options?)` | `Promise<PaseoAgentQueuePromoteResult>`    | 주어진 메시지를 사용하여 대기 중인 메시지를 즉시 승격합니다. `activeTurnBehavior`. 옵션: `requestId`, `timeout`.                                                                                                                   |
| `queue.subscribe(listener, options?)`                    | `() => void`                               | 통화 `listener` 현재 대기열 상태와 모든 변경 사항에 대해. `onError` 실패한 읽기를 수신합니다. 구독 취소 함수를 반환합니다.                                                                                          |

`workspaceId`부터 `background`까지 핸들이 관찰한 마지막 스냅샷을 미러링합니다. `ref()`의 핸들은 `refresh()`, `reload()`, `run()`, `waitForFinish()`, 타임라인 다시 가져오기 또는 `subscribe()`가 스냅샷을 전달할 때까지 모든 항목에 대해 `null`를 읽습니다. 관찰된 스냅샷의 선택적 값은 `null`로도 읽혀집니다. 전체 스냅샷이 필요하거나 해당 상태를 구별해야 하는 경우 `current()`를 호출하세요.

`PaseoAgentRunResult` 포함 `status`, `final`, `error`, 그리고 `lastMessage`. `final` 핸들이 있는 경우 핸들을 새로 고칩니다.

`PaseoAgentCommandsResult` 포함 `agentId`, `commands`, 그리고 `error`. 각 명령에는 `name`, `description`, `argumentHint`및 선택 사항 `kind` of `"command"` or `"skill"`. 응답할 수 없는 제공자는 이를 신고합니다. `error` 거절하기보다는; 명령 목록을 전혀 표시하지 않는 공급자는 빈 배열을 반환합니다.

### 타임라인 핸들 {#timeline-handle}

`agent.timeline.refetch(options?)`는 크기가 제한된 단일 페이지(최대 200행 및 512 KiB, 항상 최소 한 행 전체)를 가져옵니다. 옵션은 `direction`, `cursor`, `limit`, `projection`, `wholeTurns`, `requestId`, `timeoutMs`, `signal`입니다. `limit`를 생략하거나 `0`을 전달하면 기본 크기의 페이지를 반환하고 이전 기록이 있으면 `hasOlder: true`를 포함합니다. `wholeTurns: true`는 `tail` 또는 `before` 페이지를 호스트의 페이지 크기 한도 내에서 해당 페이지가 도달한 가장 오래된 턴의 시작 부분으로 확장합니다. 큰 턴은 여러 페이지에 걸칠 수 있으므로 `before` 요청에 `startCursor`를 사용하거나 `pages()`로 이전 항목을 읽으세요. `features.wholeTurnTimeline`이 없는 이전 호스트는 `wholeTurns`를 무시하고 `limit`개의 항목으로 구성된 페이지를 반환합니다.

`agent.timeline.pages(options?)`는 `limit: 0`을 보내지 않고 RPC를 한 번에 하나씩 호출하여 크기가 제한된 페이지를 순회하는 `AsyncIterable`을 반환합니다. `cursor`가 없으면 `"tail"`에서 시작해 `"before"`를 따라 이전 기록을 읽습니다. `cursor`가 있고 `direction`이 없거나 `direction: "after"`를 전달하면 `"after"`를 따라 이후 기록을 읽습니다. 옵션은 `direction`, `cursor`, `limit`(기본값 `200`, 양의 정수이며 호스트의 페이지 크기 한도 적용), `projection`, `wholeTurns`(역방향 순회만), `timeoutMs`, `signal`입니다. 호스트가 단조성을 위반한 커서를 반환하거나 리셋, 오래된 커서 또는 기록의 공백을 보고하거나 순회 도중 에포크를 변경하면 반복이 오류로 종료됩니다.

`agent.timeline.fetchAll(options?)`는 끝에서부터 `pages()`를 역방향으로 순회하여 `{ agentId, agent, epoch, projection, entries, window, startCursor, endCursor, hasOlder, truncated, pageCount, totalCount? }`를 반환합니다. `entries`는 시간순으로 정렬됩니다. 옵션은 `pageSize`(기본값 `200`), `maxEntries`, `projection`, `timeoutMs`, `signal`입니다. `fetchAll()`은 항목을 메모리에 버퍼링하고 페이지마다 RPC를 호출하므로 긴 채팅에는 사용을 피하세요. 최근 기록 범위만 필요한 경우 `refetch()`, 스트리밍하면서 중간에 멈추려면 `pages()`를 사용하세요.

`agent.timeline.subscribe(handler)` 이 에이전트에 대한 네트워크 수요를 설정하고 다시 연결한 후 복원합니다. 구독 취소 기능이 요구됩니다. 기다리다 `unsubscribe.ready` 작업을 시작하기 전에 초기 데몬 승인을 위해. 배달은 실시간으로만 이루어집니다. 다시 연결하면 로컬이 방출됩니다. `subscription_restored` 이벤트; 누락된 기록을 명시적으로 요청 `refetch()`. 실시간 교체는 이전 시대를 무효화합니다. 실시간 되감기는 다양한 항목을 제거하고 시대를 유지합니다. 콜백 형태, 페이징, 실패 동작을 확인하세요. [공급자 및 이벤트](/docs/sdk/providers-and-events#follow-timeline-events).

`agent.timeline.search(query, options?)`는 전체 기록을 검색하고 `{ epoch, locations, nextCursor }`를 반환합니다. 각 위치에는 일치하는 메시지의 `seq` 및 `role`가 있고 현재 호스트에서는 일치하는 `count`가 있습니다. 다음 페이지에서는 `nextCursor`를 `cursor`로 ​​전달합니다. `null`는 없음을 의미합니다. 페이지 간 기록이 변경되면 거부하므로 첫 페이지부터 다시 시작하세요.

`agent.timeline.listPrompts(options?)`는 기록의 모든 프롬프트에 대해 하나의 `{ seq, timestamp, preview }`인 `{ epoch, prompts }`를 반환합니다. `features.agentTimelinePromptIndex`가 필요합니다. 두 방법 모두 `requestId` 및 `timeoutMs`를 허용합니다.

### 실행 중인 에이전트 변경 {#change-a-running-agent}

이 섹션의 메서드와 `cancel`, `delete`, `unarchive`, `clearAttention` 및 `update`는 `requestId` 및 `timeoutMs`를 허용합니다. `rewind` 및 `buildForkContext`는 다른 필드와 동일한 개체에서 이를 사용합니다.

`applyConfig`는 하나의 요청에서 `{ model?, modeId?, thinkingOptionId?, options? }`를 사용하므로 변경 사항 사이에 다른 어떤 것도 인터리브될 수 없습니다. `model: null` 및 `thinkingOptionId: null`는 공급자 기본값으로 돌아갑니다. `options`는 `setOptions`를 따릅니다. 최상위 키는 교체되고 `null`는 키를 제거합니다. 에이전트가 다른 공급자로 이동한 경우 변경 사항을 거부하려면 `expectedProvider`를 전달합니다. 공급자 거부로 인해 일부 필드가 계속 적용될 수 있습니다. `features.agentConfigApply`가 필요합니다.

```ts
const { notice } = await agent.applyConfig(
  { model: "gpt-5.5", thinkingOptionId: "high" },
  { expectedProvider: "codex" },
);
if (notice) console.log(notice.message);
```

`rewind`는 `{ messageId, mode }`를 사용합니다. 여기서 `mode`는 `conversation`, `files` 또는 `both`입니다. `capabilities`는 에이전트가 지원하는 모드를 알려줍니다. `features.rewind`가 필요합니다.

`buildForkContext`는 `{ boundaryCursor?, boundaryMessageId? }`를 사용하여 기록의 특정 지점에서 중지합니다. `{ attachment, itemCount, boundaryMessageId, boundaryCursor }`를 반환합니다. 새 에이전트를 생성할 때 `attachments`에 `attachment`를 전달합니다. 이력이 없을 때는 `null`입니다. `boundaryCursor`에는 `features.agentForkContext` 및 `features.agentForkContextCursor`가 필요합니다.

`switchProvider`는 `{ provider, model?, modeId?, thinkingOptionId?, options?, activeTurnBehavior? }`를 받아 `{ agent }`를 반환합니다. `provider`는 공급자 ID이고 `model`은 별도로 전달합니다. 프롬프트를 전송하지 않으며 다음 프롬프트는 새 공급자에서 실행되고 이전 대화의 요약을 전달합니다. 대기 중인 메시지 역시 새 공급자에서 실행됩니다. 턴이 실행 중이면 전환이 거부되지만 `activeTurnBehavior: "interrupt"`를 전달하면 공급자의 사용 가능 여부를 확인한 뒤 턴을 중지합니다. 권한 응답을 기다리는 에이전트는 항상 전환을 거부합니다. 전환이 거부되면 `AgentProviderSwitchError`가 발생합니다. `features.imperativeProviderSwitch`가 필요합니다.

```ts
await agent.switchProvider({ provider: "codex", model: "gpt-5.5" });
await agent.send("Continue where we left off.");
```

실행 중인 턴이 끝났을 때 전환하려면 동일한 공급자와 설정을 받는 `providerSwitch`를 포함한 메시지를 큐에 넣으세요. 해당 메시지보다 먼저 큐에 들어간 메시지는 기존 공급자에서 실행되며, 해당 메시지와 이후 메시지는 새 공급자에서 실행됩니다. `send`와 `run`은 다른 `activeTurnBehavior` 또는 `sessionMode`와 함께 지정한 `providerSwitch`를 거부합니다. 모드는 `providerSwitch.modeId`에서 설정하세요.

```ts
await agent.send("Review what you see so far.", {
  activeTurnBehavior: "queue",
  providerSwitch: { provider: "codex", model: "gpt-5.5" },
});
```

`respondToPermission`은 응답이 전송되면 Promise가 완료됩니다. `wait: true`를 전달하면 호스트가 `timeoutMs`(기본 15초) 내에 응답을 확인했을 때 Promise가 완료됩니다.

호스트에 부족한 호스트 기능이 필요한 방법은 `HostFeatureUnsupportedError`를 사용하여 거부됩니다.

### 공급자 하위 에이전트 {#provider-subagents}

`agent.providerSubagents`는 공급자가 이 에이전트 세션 내에서 실행하는 하위 에이전트를 읽습니다. Paseo 하위 에이전트가 아닙니다.

| 방법                                | 결과                        | 행동                                                                                                                                                 |
| -------------------------------- | -------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `list(options?)`                 | `Promise<{ subagents }>`   | `includeArchived`는 보관된 항목을 추가합니다. `features.providerSubagents`가 필요합니다.                                               |
| `timeline(subagentId, options?)` | 타임라인 페이지            | 옵션: `direction`, `cursor`, `limit`. `features.projectedSubagentTimeline`가 필요합니다.                                    |
| `archive(options?)`              | `{ archived, skippedIds }` | 완료된 하위 에이전트를 보관합니다. `subagentIds` 또는 `parentSubagentId`를 사용하여 범위를 좁힙니다. `features.providerSubagentArchive`가 필요합니다. |
| `subscribe(handler)` | 구독 | 실시간 `upsert`, `timeline`, `remove`, `subscription_restored`, `error` 이벤트를 전달합니다. `list()` 호출 전에 `ready`를 기다리세요. |

```ts
const events = agent.providerSubagents.subscribe((event) => {
  if (event.type === "upsert") console.log(event.subagent.id, event.subagent.status);
});
await events.ready;
const { subagents } = await agent.providerSubagents.list();
```

이벤트에는 기록이 포함되지 않습니다. `subscription_restored` 후에 `list()`를 다시 호출합니다.

## `client.projects` {#clientprojects}

| 방법               | 결과                   | 행동                                                                                       |
| ----------------------------------------- | -------------------------- | ---------------------------------------------------------------------------------------------- |
| `list(options?)`     | `PaseoProjectListResult` | 활성 작업공간이 없는 프로젝트를 포함하여 등록된 모든 프로젝트를 나열합니다.                  |
| `subscribe(handler)` | 구독 해제 함수 | 이후의 프로젝트 업데이트를 요청하며 구독을 해제하면 업데이트 요청이 제거됩니다. `list()`에서 초기 상태를 제공합니다. |
| `add(cwd, options?)`                      | `PaseoProject`             | 호스트의 디렉터리를 프로젝트로 등록합니다.                                                |
| `rename(projectId, customName, options?)` | `{ customName }`           | 사용자 정의 이름을 설정합니다. `null`는 Paseo가 파생한 이름으로 반환됩니다.                                  |
| `remove(projectId, options?)`             | `PaseoProjectRemoveResult` | 프로젝트를 제거하고 해당 작업공간을 보관합니다.                                               |

참조 [공급자 및 이벤트](/docs/sdk/providers-and-events#follow-provider-catalog-changes) 명시적인 이벤트 관찰 및 정리를 위해.

```ts
const project = await paseo.projects.add("/Users/me/dev/storefront");
await paseo.projects.rename(project.projectId, "Storefront");

const result = await paseo.projects.remove(project.projectId);
if (result.status === "blocked") {
  for (const { workspaceId, warnings } of result.blocked) {
    console.warn(workspaceId, warnings.map((warning) => warning.message).join(" "));
  }
  console.warn("Already archived:", result.removedWorkspaceIds);
}
```

`remove`는 `{ force?, requestId?, timeoutMs? }`를 가져와서 다음 두 가지 결과 중 하나로 해결됩니다.

- `{ status: "removed", removedWorkspaceIds }`.
- 작업공간에 경고가 있는 경우 `{ status: "blocked", blocked, removedWorkspaceIds }`입니다. 프로젝트가 유지됩니다. `blocked`는 [작업 공간 아카이브](#workspace-archive)와 동일한 경고인 `PaseoArchiveWarning[]`와 함께 각 작업 공간을 나열합니다. `removedWorkspaceIds`는 일반적으로 비어 있습니다. 제거가 진행되는 동안 경고가 발생하면 해당 작업공간은 보관된 상태로 남습니다.

`force: true`를 사용하면 Paseo는 플러그인 검사를 포함한 검사를 건너뛰고 프로젝트를 제거합니다. `timeoutMs`가 설정되지 않으면 `remove`에는 기한이 없습니다.

`add`, `rename` 및 `remove`에는 `workspace.manage` 권한이 필요하며 `requestId` 및 `timeoutMs`를 허용합니다.

## `client.workspaces` {#clientworkspaces}

| 방법                             | 결과                        | 행동                                                                                                                 |
| ---------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `list(options?)`                   | `PaseoWorkspaceListResult`    | 작업공간 디렉토리를 나열, 필터링, 페이징하거나 구독합니다.                                                         |
| `open(cwd)`                        | `PaseoWorkspaceHandle`        | 디렉토리에 대한 활성 작업공간을 재사용하거나 디렉토리를 생성합니다.                                                              |
| `create(options)`                  | `PaseoWorkspaceHandle`        | 항상 새로운 디렉터리 지원 또는 Paseo-worktree 작업 공간을 만듭니다. `background: true` 기본 검색에서 숨깁니다. |
| `ref(workspaceOrId)`               | `PaseoWorkspaceHandle`        | 로컬 핸들을 만듭니다.                                                                                                  |
| `archive(workspaceOrId, options?)` | `PaseoWorkspaceArchiveResult` | 먼저 핸들을 만들지 않고 보관합니다. 참조 [작업공간 아카이브](#workspace-archive).                                   |
| `subscribe(handler)`               | 구독 취소 기능          | 이 API 인스턴스의 로컬 리스너입니다. 소유가 필요합니다 `list({ subscribe: {} })` 관찰.                           |
| `listArchived(options?)`           | `{ workspaces, hasMore }`     | 보관된 작업공간을 최신 보관함부터 나열합니다. [보관된 작업공간](#archived-workspaces)을 참조하세요.                        |
| `labels`                           | `PaseoWorkspaceLabelActions`  | 호스트의 레이블 카탈로그입니다. [작업공간 레이블](#workspace-labels)을 참조하세요.                                                     |

`create({ source, agent, background })` 작업공간과 초기 에이전트를 함께 생성합니다. `agent` 다음을 제외한 에이전트 생성 옵션을 허용합니다. `worktree`, `git`, `onEvent`, `idempotencyKey`, 그리고 `requestId`. 세트 `background` 작업 공간 옵션에서; `agent.background` 거부됩니다. 참조 [결합 생성 예시](/docs/sdk/agents-and-workspaces#run-work-in-a-background-workspace).

작업공간 핸들은 다음을 노출합니다.

| 회원                                   | 결과                                  | 행동                                                                                               |
| ---------------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `id`                                     | `string`                                | 안정적인 데몬 작업공간 ID입니다.                                                                            |
| `projectId`                              | `string \| null`                        | 이 작업공간을 소유한 프로젝트 ID입니다.                                                                      |
| `directory`                              | `string \| null`                        | 파일 시스템 작업 디렉터리.                                                                          |
| `name`                                   | `string \| null`                        | 제목 또는 파생된 작업 공간 이름을 표시합니다.                                                               |
| `status`                                 | 작업공간 상태 또는 `null`              | 현재 집계 작업공간 상태입니다.                                                                    |
| `metadata`                               | `Record<string, JsonValue> \| null`     | 작업 공간에 저장된 데이터 플러그인. Paseo는 키를 읽지 않습니다.                                         |
| `agents.create(options)`                 | `Promise<PaseoAgentHandle>`             | 작업 영역 ID 또는 디렉터리를 반복하지 않고 이 작업 영역에 에이전트를 만듭니다.                    |
| `terminals`                              | `PaseoWorkspaceTerminalActions`         | 범위가 지정됨 `create(options?)` 그리고 `list(options?)` 이 작업공간 ID에 바인딩됩니다.                             |
| `current()`                              | `PaseoWorkspace \| null`                | 마지막으로 관찰된 작업공간 스냅샷. 절대 가져오지 않습니다.                                                       |
| `refresh(options?)`                      | `Promise<PaseoWorkspace \| null>`       | 최신 작업공간 스냅샷을 가져옵니다. 옵션: `requestId`.                                           |
| `setTitle(title, requestId?)`            | `Promise<{ title: string \| null }>`    | 사용자 정의 제목을 설정합니다. 통과 `null` 파생된 작업공간 이름을 복원합니다.                                |
| `setMetadata(patch)`                     | `Promise<void>`                         | 최상위 플러그인 메타데이터 키를 대체합니다. `null` 키를 제거합니다. 호스트 기능이 필요합니다 `entityMetadata`. |
| `setPinned(pinned)`                      | `Promise<{ pinnedAt: string \| null }>` | 사이드바에서 작업 영역을 고정하거나 고정 해제합니다.                                                           |
| `setLabel(name, { assigned, color? })`   | `Promise<{ labels: string[] }>`         | 라벨을 할당하거나 제거합니다. `color`는 카탈로그에 새로운 이름에만 적용됩니다.                         |
| `setBaseBranch({ baseRef, requestId? })` | `Promise<{ baseRef: string \| null }>`  | 차이점 및 변경 요청에 사용되는 기본 분기 참조를 업데이트합니다.                                  |
| `archive(options?)`                      | `Promise<PaseoWorkspaceArchiveResult>`  | 이 작업공간을 보관합니다. 참조 [작업공간 아카이브](#workspace-archive).                                  |
| `subscribe(handler)`                     | 구독 취소 기능                    | 로컬 리스너 필터링 작업공간 디렉토리가 이 ID로 업데이트됩니다.                                       |
| `clearAttention(options?)`               | `Promise<void>`                         | 작업공간 에이전트의 주의 상태를 지웁니다.                                                  |
| `markUnread(options?)`                   | `Promise<void>`                         | 가장 최근에 업데이트된 읽기 에이전트를 읽지 않은 상태로 표시합니다. 없을 경우 거부합니다.                         |
| `scripts`                                | `PaseoWorkspaceScriptsHandle`           | `paseo.json`의 스크립트 및 서비스. [작업공간 스크립트](#workspace-scripts)를 참조하세요.                   |
| `inspectRecovery(options?)`              | `Promise<PaseoWorkspaceRecoveryState>`  | 보관된 작업 영역을 복원할 수 있는지 여부를 나타냅니다.                                                    |
| `restore(options?)`                      | `Promise<void>`                         | 보관된 작업 공간을 복원합니다. `timeoutMs`가 설정되어 있지 않으면 기한 없이 기다립니다.                    |

### 작업공간 아카이브 {#workspace-archive}

`archive` 걸립니다 `{ force?, requestId? }`. 없이 `force`, 경고로 인해 아카이브가 차단됩니다. 결과는 다음과 같습니다. `archivedAt: null`, `error` 한 줄 요약(플러그인이 보고할 때 플러그인 이름 앞에 붙은 첫 번째 경고 및 나머지 개수)으로 설정합니다. `warnings: PaseoArchiveWarning[]`. 아무것도 변하지 않습니다. 와 `force: true`, Paseo는 플러그인 검사 및 아카이브를 포함한 검사를 건너뜁니다. 참조 [핸들 새로 고침 및 보관](/docs/sdk/agents-and-workspaces#refresh-and-archive-a-handle).

`PaseoArchiveWarning` is `{ message, code?, params?, plugin? }`. `plugin` is `{ id, name }` 플러그인이 경고를 보고했을 때.

위치 `archive(workspaceOrId, requestId)` 그리고 `handle.archive(requestId)` 양식은 더 이상 사용되지 않습니다. 패스 `{ requestId }` 대신.

### 보관된 작업공간 {#archived-workspaces}

`listArchived`는 `{ limit?, query?, workspaceId?, includeBackground?, before?, signal?, requestId?, timeoutMs? }`를 사용합니다. `limit`의 기본값은 50이고 최대 200입니다. 다음 페이지에서는 마지막 행의 `{ archivedAt, workspaceId }`를 `before`로 전달합니다.

`inspectRecovery()`는 `{ kind: "recoverable", action, ... }` 또는 `{ kind: "unavailable", reason, message }`를 반환합니다.

### 작업공간 라벨 {#workspace-labels}

| 방법                                | 결과                        | 행동                                                                                                                                                 |
| ------------------------------------ | -------------------------------------------- | ------------------------------------------------------------------------------- |
| `list(options?)`                     | `Promise<{ labels }>`                        | 각 레이블은 `{ name, color }`입니다.                                                |
| `update({ name, newName?, color? })` | `Promise<{ label, affectedWorkspaceCount }>` | 어디에서나 라벨의 이름을 바꾸거나 색상을 다시 지정합니다. `requestId` 및 `timeoutMs`도 사용합니다. |
| `inspectDelete(name, options?)`      | `Promise<{ affectedWorkspaceCount }>`        | 삭제로 인해 변경될 작업공간 수를 계산합니다.                                    |
| `delete(name, options?)`             | `Promise<{ affectedWorkspaceCount }>`        | 카탈로그와 모든 작업공간에서 레이블을 제거합니다.                         |
| `subscribe(listener)`                | `PaseoWorkspaceLabelsSubscription`           | 카탈로그 변경 사항을 제공합니다. 중지하려면 이를 호출하거나 `release()`를 호출하세요.                     |

구독은 현재 카탈로그를 보내지 않습니다. `ready`를 기다린 후 `list()`를 호출합니다. `paseo.dispose()`도 종료됩니다.

| 이벤트                                       | 의미                                                            |
| ------------------------------------------- | ------------------------------------------------------------------ |
| `{ type: "upsert", label, previousName? }`  | 라벨이 추가되거나 변경되었습니다. `previousName`는 이름 바꾸기로 설정됩니다.   |
| `{ type: "remove", name }`                  | 라벨이 삭제되었습니다.                                               |
| `{ type: "subscription_restored", labels }` | 재연결 후 이벤트 전달이 재개되었습니다. `labels`는 전체 카탈로그입니다. |
| `{ type: "error", error }`                  | 구독이 실패하여 해제되었습니다.                          |

### 작업공간 스크립트 {#workspace-scripts}

`scripts.list(options?)`는 모든 스크립트를 반환합니다. `scripts.start(name, options?)`와 `scripts.stop(name, options?)`는 변경된 `PaseoWorkspaceScript`를 반환합니다. 세 메서드 모두 실패 시 호스트의 오류로 Promise가 거부됩니다.

## `client.terminals` {#clientterminals}

터미널 작업에는 작업 공간 터미널을 지원하는 호스트가 필요합니다. 이전 호스트는 터미널 요청을 받지 않습니다. SDK에서 업데이트 호스트 오류가 발생합니다.

| 방법              | 결과                             | 행동                                                                           |
| ------------------- | ---------------------------------- | ---------------------------------------------------------------------------------- |
| `create(options)`   | `Promise<PaseoTerminalHandle>`     | 필수 소유의 터미널을 생성합니다. `workspaceId`.                            |
| `list(options?)`    | `Promise<PaseoTerminalListResult>` | 반품 `{ entries, requestId }`. 이 호스트의 모든 터미널을 나열하려면 필터를 생략하세요. |
| `ref(terminalOrId)` | `PaseoTerminalHandle`              | 터미널 스트림을 가져오거나 연결하지 않고 로컬 핸들을 만듭니다.            |

생성 옵션:

| 필드             | 의미                                                                                                                  |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `workspaceId`     | 필수 활성 작업공간 ID입니다. 알 수 없는 ID와 보관된 ID는 실패합니다.                                                             |
| `cwd`             | 선택적 절대 프로세스 작업 디렉터리입니다. 기본값은 작업공간 디렉토리입니다. 이를 변경해도 소유권은 변경되지 않습니다. |
| `name`            | 선택적 터미널 이름입니다.                                                                                                  |
| `command`, `args` | 선택적 실행 파일 및 인수 배열입니다. 기본 쉘을 시작하려면 이를 생략하십시오.                                            |
| `size`            | 선택적 초기 뷰포트: `{ rows, cols }`.                                                                             |
| `requestId`       | 선택적 요청 상관 관계 ID입니다.                                                                                         |

목록 옵션은 `workspaceId`, `cwd` 및 `requestId`입니다. `workspaceId`는 작업공간 디렉토리 외부에서 시작된 터미널을 포함하여 소유권을 선택합니다. 존재하는 경우 `cwd`는 결과를 제한하지 않습니다. ID가 없으면 `cwd`는 작업공간 루트 디렉터리를 기준으로 필터링합니다. 각 항목에는 `id`, `workspaceId`, `cwd`, `name`가 포함되며, 하나가 설정된 경우 `title`가 포함됩니다. `cwd`는 터미널의 실제 시작 디렉터리이고 `title`는 수동 또는 쉘 보고 제목입니다.

터미널 핸들은 다음을 노출합니다.

| 방법              | 결과                                | 행동                                                                                         |
| ------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `current()`         | `PaseoTerminal \| null`               | 생성 후 마지막 스냅샷, `ref(snapshot)`, 또는 새로 고침. ID로 만든 핸들은 비어 있는 상태로 시작됩니다. |
| `refresh(options?)` | `Promise<PaseoTerminal \| null>`      | 터미널 스냅샷을 가져오거나 `null` 더 이상 존재하지 않을 때. 수락 `requestId`.          |
| `write(data)`       | `number`                              | 키 이름을 해석하지 않고 리터럴 텍스트를 보냅니다. 입력의 UTF-16 길이를 반환합니다.            |
| `sendKeys(keys)`    | `number`                              | 키 토큰을 확장하고 결합된 입력을 보냅니다. UTF-16 길이를 반환합니다.                      |
| `capture(options?)` | `Promise<PaseoTerminalCaptureResult>` | `{ terminalId, lines, totalLines, requestId }`를 반환합니다. |
| `kill(requestId?)`  | `Promise<void>`                       | 터미널 해체를 기다립니다. 이미 제거된 터미널을 종료하면 성공합니다.                       |
| `rename(title, options?)`       | `Promise<void>`                       | 제목을 잘려서 최대 200자까지 설정합니다. `requestId` 및 `timeoutMs`를 허용합니다.              |
| `subscribe(listener, options?)` | `PaseoTerminalSubscription`           | 화면을 스트리밍한 다음 실시간으로 출력합니다. [터미널 스트리밍](#terminal-streaming)을 참조하세요.          |

`sendKeys()` 인식하다 `Enter`, `Tab`, `Escape`, `Space`, `BSpace`, `C-c`, `C-d`, `C-z`, `C-l`, `C-a`, 그리고 `C-e`. 다른 문자열은 문자 그대로 전달됩니다. 입력 방법은 명령 실행을 기다리거나 터미널이 입력을 소비했음을 확인하지 않고 전송됩니다.

캡처는 선택 사항으로 허용됩니다. `start`, `end`, `stripAnsi`, 그리고 `requestId`. 줄 경계는 0부터 시작하며 스크롤백과 뷰포트 전체를 포함합니다. 음수 경계는 끝에서부터 계산됩니다. 생략된 경계는 모든 줄을 캡처합니다. `stripAnsi` 기본값은 `true`. 누락된 터미널은 빈 줄을 반환합니다.

사용 `workspace.terminals.create(options?)` 그리고 `workspace.terminals.list(options?)` 핸들에서 작업공간 ID를 제공합니다. 생성에는 다음을 제외하고 동일한 옵션이 허용됩니다. `workspaceId`; 목록은 허용됩니다 `requestId`. 플러그인은 이러한 방법을 통해 `usePaseo()` 그리고 핸들러의 `paseo` 맥락.

### 터미널 스트리밍 {#terminal-streaming}

`subscribe(listener, options?)`는 구독을 반환합니다. 중지하려면 이를 호출하거나 `release()`를 호출하세요. 필요한 출력이 있는 입력을 작성하기 전에 `ready`를 기다리십시오.

```ts
const terminal = client.terminals.ref(terminalId);
let finish = () => {};
const finished = new Promise<void>((resolve) => {
  finish = resolve;
});

const stream = terminal.subscribe((event) => {
  if (event.type === "output") process.stdout.write(event.data);
  if (event.type === "replay" && event.replay.type === "data") {
    process.stdout.write(event.replay.data);
  }
  if (event.type === "exit" || event.type === "error") finish();
});

await stream.ready;
terminal.write("npm test; exit\r");
await finished;
await stream.release();
```

| 이벤트                        | 의미                                                                                                   |
| ---------------------------- | --------------------------------------------------------------------------------------------------------- |
| `{ type: "output", data }`   | PTY 바이트를 `Uint8Array`로 사용합니다.                                                                         |
| `{ type: "replay", replay }` | 현재 화면 내용: `replay.type`는 `begin`, `data` 청크, `end`입니다.                        |
| `{ type: "exit", error? }`   | 스트림이 종료되었습니다. `error`는 호스트가 스트리밍을 계속할 수 없음을 의미합니다. 터미널이 반드시 종료되지는 않았습니다. |
| `{ type: "error", error }`   | 호스트가 구독을 거부했거나 실패했습니다. `ready`는 거부되면 거부합니다.                      |

`exit` 및 `error`는 구독을 해제합니다. 예를 들어 재연결 후 언제든지 새로운 재생이 시작될 수 있으므로 `begin`에서 화면을 지우십시오. `begin`는 `rows`, `cols` 및 `retainedHistoryLines`를 전달할 수 있습니다.

| 옵션      | 의미                                                                                                                                                    |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `restore`   | `{ mode, scrollbackLines? }`. `full-snapshot`(기본값)는 화면을 재생하고 스크롤백하고, `visible-snapshot`는 화면과 최근 행을 재생하고, `live`는 아무것도 하지 않습니다. |
| `signal` | 취소 신호를 보내면 구독이 해제됩니다. 이미 취소된 신호를 전달하면 예외가 발생합니다. |
| `requestId` | 상관관계 ID를 요청합니다.                                                                                                                                    |

클라이언트가 연결되어 있지 않거나 호스트가 작업공간 터미널을 지원하지 않으면 `subscribe`는 예외를 발생시킵니다. `paseo.dispose()`를 호출하거나 클라이언트를 닫으면 모든 구독이 종료됩니다.

## `client.schedules` {#clientschedules}

cron 주기에 따라 프롬프트를 실행합니다. 실행 동작은 [일정](/docs/schedules)을 참조하세요. 모든 메서드에는 `automation.manage` 권한이 필요하며 알 수 없는 ID를 포함해 실패 시 호스트가 반환한 오류로 Promise가 거부됩니다. 호스트의 일부 범위에만 권한이 있는 호출자는 해당 범위 내의 일정만 조회하거나 변경할 수 있습니다.

| 메서드 | 결과 | 동작 |
| ------------------------------- | --------------------------------- | ------------------------------------------------------------------------------- |
| `list(options?)`                | `Promise<PaseoScheduleSummary[]>` | 실행 기록이 없는 일정입니다.                                            |
| `inspect(scheduleId, options?)` | `Promise<PaseoSchedule \| null>` | 개별 일정과 해당 실행 기록. |
| `logs(scheduleId, options?)` | `Promise<PaseoScheduleRun[]>` | 실행 기록만 반환합니다. |
| `create(options)`               | `Promise<PaseoScheduleSummary>`   | 일정을 만듭니다.                                                             |
| `update(scheduleId, patch)`     | `Promise<PaseoSchedule>`          | 전달한 필드만 변경합니다.                                               |
| `pause(scheduleId, options?)`   | `Promise<PaseoScheduleSummary>`   | 향후 실행을 중지합니다.                                                              |
| `resume(scheduleId, options?)`  | `Promise<PaseoScheduleSummary>`   | 일정이 다시 실행됩니다.                                                           |
| `delete(scheduleId, options?)`  | `Promise<void>`                   | 일정을 제거합니다.                                                           |
| `runOnce(scheduleId, options?)` | `Promise<PaseoSchedule>` | 즉시 실행하며 실행이 끝나면 Promise가 완료됩니다. `timeoutMs`를 설정하지 않으면 제한 시간이 없습니다. |

```ts
const schedule = await client.schedules.create({
  name: "morning-triage",
  prompt: "Review overnight CI failures and summarize anything urgent.",
  cadence: { type: "cron", expression: "0 9 * * 1-5", timezone: "America/New_York" },
  target: {
    type: "new-agent",
    config: { provider: "codex/gpt-5.5", cwd: "/Users/me/dev/storefront" },
  },
});

const run = await client.schedules.runOnce(schedule.id);
const latest = run.runs.at(-1);
console.log(latest?.status, latest?.error);
```

실행이 실패하더라도 `runOnce`의 Promise는 정상적으로 완료됩니다. `runs`의 `status`와 `error`를 읽어 결과를 확인하세요.

모든 방법은 `requestId` 및 `timeoutMs`를 허용합니다. `create` 및 `update`는 다른 필드와 함께 사용됩니다.

`create` 옵션:

| 필드             | 의미                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------- |
| `prompt`      | 필수의.                                                                                                      |
| `cadence`     | 필수의. `{ type: "cron", expression, timezone? }`. 시간대는 기본적으로 UTC로 설정됩니다.                            |
| `target` | 필수. `{ type: "agent", agentId }`는 기존 에이전트에 프롬프트를 보내고, `{ type: "new-agent", config }`는 새 에이전트를 생성합니다. |
| `name`        | 선택적 이름.                                                                                                 |
| `maxRuns`     | 이만큼 실행한 후에 일정을 완료하세요.                                                                    |
| `expiresAt`   | 이 ISO 8601 시간에 일정을 완료하십시오.                                                                   |
| `runOnCreate` | 또한 바로 한 번 실행해 보세요.                                                                                      |

`new-agent` `config`는 `provider`(`provider/model`), `cwd`, `modeId`, `thinkingOptionId`, `options`, `systemPrompt`, `mcpServers`, `title`, `isolation`(`local` 또는 `worktree`) 및 `archiveOnFinish`(기본값은 `true`)입니다. `toolPolicy` 또는 `featureValues`를 허용하지 않습니다.

`update`는 `name`, `prompt`, `cadence`, `maxRuns`, `expiresAt`, `newAgentConfig`를 받습니다. `null`은 `name`, `maxRuns`, `expiresAt`를 지웁니다. cron 주기에서 `timezone`을 생략하면 현재 시간대를 유지합니다. `newAgentConfig`는 `new-agent` 일정의 `provider`, `modeId`, `thinkingOptionId`, `cwd`, `isolation`, `archiveOnFinish`를 변경합니다.

이전 클라이언트에서 저장된 일정에는 `{ type: "every", everyMs }` 주기가 남아 있을 수 있습니다. 이 값은 읽을 수 있지만 새로 저장할 때는 `cron`을 사용해야 합니다.

## `client.providers` {#clientproviders}

| 방법                                | 결과                        | 행동                                                                                                                                                 |
| ------------------------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `waitForReady(options?)`              | `PaseoProviderSnapshotResult` | 로드되는 공급자가 없을 때까지 기다립니다. 기본 시간 초과: 60초. 데몬이 작업공간 스냅샷을 상호 연관시킬 수 없는 경우 업데이트 호스트 오류로 거부됩니다. |
| `snapshot(options?)`                  | `PaseoProviderSnapshotResult` | 현재 카탈로그를 즉시 반환합니다.                                                                                                                 |
| `refresh(options?)`                   | 승인               | 모든 공급자 또는 선택한 공급자에 대해 카탈로그를 강제로 새로 고칩니다.                                                                                                    |
| `listAvailable()`                     | 가용성 결과           | 설치된 공급자 가용성을 보고합니다.                                                                                                                 |
| `listModels(provider, options?)`      | 모델 결과                 | 하나의 공급자 및 디렉터리에 대한 모델을 검색합니다.                                                                                                         |
| `listModes(provider, options?)`       | 모드 결과                  | 권한 또는 작동 모드를 검색합니다.                                                                                                                 |
| `listControls(draftConfig, options?)` | `PaseoProviderControlsResult` | 초안 에이전트가 표시할 컨트롤과 에이전트가 실행하고 해결하는 옵션을 반환합니다. `config.json` 기본값과 초안 `providerOptions`. |
| `listFeatures(draftConfig, options?)` | `PaseoProviderFeaturesResult` | 더 이상 사용되지 않습니다. 사용하다 `listControls`.                                                                                                                          |
| `diagnostic(provider)`                | 진단 결과             | 사람이 읽을 수 있는 설정 진단을 반환합니다.                                                                                                                |
| `listUsage(options?)`                 | `PaseoProviderUsageResult`    | 더 이상 사용되지 않습니다. [`client.usage.list()`](#clientusage)를 사용하세요.                                                                                                   |
| `subscribe(handler)`                  | 구독 취소 기능          | 향후 카탈로그 업데이트를 요청합니다. 구독 취소는 수요를 방출합니다.                                                                                            |

## `client.usage` {#clientusage}

[사용 소스](/docs/reference/plugins#usage-sources)에서 호스트의 계정에 대한 할당량 및 잔액 보고서를 읽습니다. `daemon.read` 권한이 필요합니다.

```ts
const { reports } = await client.usage.list();

for (const entry of reports) {
  if (entry.report.status !== "available") continue;
  for (const window of entry.report.windows) {
    console.log(entry.sourceLabel, window.label, window.usedPct);
  }
}
```

`list(options?)`는 `Promise<{ reports: PaseoUsageReportEntry[] }>`를 반환합니다. 모든 보고서가 도착하면 Promise가 완료되며 호스트에서 [사용량 기능이 꺼진](/docs/reference/configuration) 경우를 비롯하여 오류가 발생하면 호스트의 오류로 거부됩니다.

| 옵션                   | 의미                                                                                            |
| ------------------------ | -------------------------------------------------------------------------------------------------- |
| `agentId`                | 에이전트가 실행되는 계정만 해당됩니다. `reportIds`와 결합할 수 없습니다.                         |
| `reportIds`              | 이러한 `id` 값이 있는 보고서만 해당됩니다. 호스트가 이전에 나열하지 않은 ID는 제외됩니다.         |
| `forceRefresh`           | 호스트 캐시를 읽는 대신 다시 가져옵니다. 수동 사용 소스는 이 방법으로만 가져옵니다.   |
| `onReport`               | `list`가 해결되기 전에 각 보고서가 도착하면 호출됩니다. 발생한 오류는 무시됩니다. |
| `requestId`, `timeoutMs` | 요청 ID와 호스트를 기다리는 시간을 설정합니다.                                             |

각 항목에는 `id`, `sourceId`, `sourceLabel`, `account`, `fetchedAt` 및 `report`가 있습니다. `report.status`는 다음 중 하나입니다.

| 상태        | 의미                                                                         |
| ------------- | ------------------------------------------------------------------------------- |
| `available`   | `windows`가 있고 `balances`, `details` 및 `planLabel`가 있을 수 있습니다.             |
| `unavailable` | 할당량을 읽을 수 없습니다. `problem.kind`는 `expired`, `rejected` 또는 `no_quota`입니다. |
| `error`       | 가져오기에 실패했습니다. `error`에 메시지가 있습니다.                                      |
| `not_fetched` | 데몬이 시작된 이후 새로 고쳐지지 않은 수동 사용 소스입니다.     |

사용 소스가 없는 이전 호스트는 공급자 사용 목록에서 보고서를 작성합니다. `forceRefresh`를 무시하고 `agentId`가 있는 `list`는 `HostFeatureUnsupportedError`를 거부합니다.

## `client.config` {#clientconfig}

`config.get(requestId?)` 데몬의 변경 가능한 구성을 반환합니다.

`config.patch(patch, requestId?)` 업데이트된 구성을 검증하고 유지하며 반환합니다. 에이전트별 선택이 아닌 호스트 구성을 위해 이 관리 화면을 사용하십시오. 패치는 해당 데몬을 사용하는 모든 클라이언트와 향후 에이전트에 영향을 미칩니다.

## `client.hosts` {#clienthosts}

선택한 데몬에 연결된 호스트를 관리합니다. 관리 데몬과 대상 모두 연결된 호스트를 지원해야 합니다.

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

`list()` 반품 `{ self: { serverId, label }, hosts }`. 각 호스트에는 등록 및 서버 ID, 레이블, 인증된 소스, 문자열 메타데이터, 활성화 상태, 연결 상태, 안전한 대상 설명, 마지막 온라인/재시도 타임스탬프 및 실행 가능한 오류가 포함됩니다. 자격 증명은 반환되지 않습니다. 유효하지만 연결할 수 없는 연결이 저장되고 다시 시도됩니다. 저장하지 않으면 잘못된 구문이 실패합니다.

`update(registrationId, patch)` 받아들인다 `label`, `metadata`, `enabled`, `connection`, 그리고 `replaceIdentity`. 메타데이터는 전체 지도를 대체합니다. 연결을 교체하면 예상되는 서버 ID가 유지됩니다. `replaceIdentity: true` 명시적으로 새 대상을 수락합니다.

`observe()` 소유한 구독을 반환합니다. 기다리다 `ready`, 스냅샷 구독 및 `hosts.changed` 업데이트한 후 전화하세요 `release()`. 관찰은 다시 연결한 후 현재 스냅샷을 복원합니다.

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

`client(serverId)` 호출자가 소유한 것을 반환합니다. `PaseoApi` 선택한 데몬을 통해 해당 대상에 바인딩됩니다. 일반 API는 서명을 유지합니다. 경로와 ID는 대상에 속합니다. 로컬 서버 ID를 선택하면 로컬 범위가 반환됩니다. 라우팅은 하나의 홉을 지원합니다.

하나의 범위를 폐기하면 동위 항목을 닫거나 저장된 호스트를 삭제하지 않고 해당 관찰이 해제됩니다. 원산지 처리 캐스케이드. 관찰은 일반적인 클라이언트 수명 주기를 통해 복구됩니다. 연결하는 동안 새 요청은 기존의 제한된 전송 대기열을 사용합니다. 연결이 끊긴 요청은 실패합니다. 연결이 끊어지면 이전 대기자와 대기 중인 전송이 지워집니다. 복구 불가능한 일반적인 요청은 재생되지 않습니다. 기존 승인/멱등성 생성 복구는 요청 ID를 유지합니다. 응답이 손실된 제출된 요청은 다음과 같이 거부됩니다. `DaemonConnectionError` (`code: "DAEMON_CONNECTION_LOST"`), 선택사항 `outcome: "unknown"` 그리고 알려진 `serverId`. 변형을 다시 시도하기 전에 검사하세요.

등록 및 호스트 획득 실패로 인해 안정적인 `code`: `host_unknown`, `host_disabled`, `host_offline`, `permission_denied`, `unsupported_capability`, `authentication_failed`, `server_id_mismatch`, `self_host`, or `duplicate_host`. 다음을 포함한 일반 RPC 권한 코드 `access_denied`, 변경 없이 통과합니다. 멀티플렉싱은 전송입니다. 소비자는 동일한 클라이언트/API 작업 및 수명주기를 사용합니다. 검색에서는 실행 권한을 부여하지 않습니다.

## 오류 및 정리 {#errors-and-cleanup}

연결, 검증, 거부 및 시간 초과 실패는 해당 약속을 거부합니다. 턴 결과는 다음을 통해 반환됩니다. `PaseoAgentRunResult.status` 권한 및 공급자 오류는 예상되는 에이전트 상태이기 때문입니다.

항상 클라이언트를 닫으십시오. `finally`. 클라이언트를 닫으면 로컬 수신기와 네트워크 연결이 제거됩니다. 에이전트를 중지하거나 작업 영역을 보관하지 않습니다.

## 제공자 옵션 {#provider-options}

공급자 옵션은 불투명합니다. `Record<string, unknown>` 공급자에게 전달됩니다. 공급자는 이를 검증하고 적용하는 방법을 결정합니다. Claude, Codex 및 OpenCode는 엄격한 스키마를 사용합니다. 알 수 없거나 철자가 틀린 키는 잘못된 키 이름을 지정하는 메시지와 함께 에이전트 생성에 실패합니다. 옵션 처리가 없는 공급자는 레코드를 무시합니다. Pi, OMP, ACP 및 플러그인 공급자는 자체 키를 해석합니다.

다음 두 위치에서 옵션을 설정합니다.

- **공급업체 기본값:** `config.json` → `agents.providers.<id>.options`.
- **에이전트 1명:** `config.options` in `client.agents.create()` (와이어 이름 `providerOptions`) or `agent.setOptions(patch)` 실행 중인 에이전트에서.

데몬은 세션 시작 또는 재개 시 공급자 기본값에 대해 에이전트의 옵션을 심층 병합합니다. 일반 객체는 재귀적으로 병합됩니다. 배열, 스칼라 및 `null` 기본 값을 교체합니다. 에이전트 자신의 옵션만 저장됩니다. 변화 `config.json` 기본값은 다음 실행 또는 재개 시 적용됩니다.

예를 들어 Codex 기본값을 한 번 설정합니다.

```json
{
  "agents": {
    "providers": {
      "codex": {
        "options": {
          "sandbox_mode": "read-only",
          "approval_policy": "never",
          "sandbox_workspace_write": { "network_access": false }
        }
      }
    }
  }
}
```

그런 다음 다음을 사용하여 하나의 에이전트를 만듭니다. `config.options: { sandbox_mode: "workspace-write" }`. 수신한다 `workspace-write`, 유지 `approval_policy: "never"`, 그리고 유지 `sandbox_workspace_write.network_access: false`. 에이전트별 옵션이 없으면 위의 기본값이 적용됩니다.

공급자 옵션은 호스트 경계가 아닙니다. 이는 머신에서 사용자로 실행되는 에이전트 CLI를 제한합니다. 신뢰할 수 없는 작업의 경우 컨테이너나 별도의 머신에서 데몬을 실행하세요. 참조 [보안](/docs/security).

### 코덱스 {#codex}

쓰기를 하나의 디렉터리로 제한하고, 네트워크 액세스를 차단하고, 승인 메시지를 중지하여 무인 실행이 이루어지도록 합니다.

```ts
import { createPaseoClient } from "@getpaseo/client";

const client = createPaseoClient({ url: "ws://127.0.0.1:6767/ws" });
await client.connect();

const agent = await client.agents.create({
  config: {
    provider: "codex/gpt-5.5",
    options: {
      approval_policy: "never",
      sandbox_mode: "workspace-write",
      sandbox_workspace_write: {
        writable_roots: ["/Users/me/dev/storefront"],
        network_access: false,
        exclude_slash_tmp: true,
      },
      web_search: "disabled",
    },
  },
  cwd: "/Users/me/dev/storefront",
  prompt: "Fix the failing checkout test.",
});

const result = await agent.waitForFinish();
console.log(result.status, result.lastMessage);

await client.close();
```

| 옵션                    | 가치                                                                            |
| ------------------------- | --------------------------------------------------------------------------------- |
| `approval_policy`         | `untrusted`, `on-request`, `never`, or `{ granular: { … } }`                      |
| `sandbox_mode`            | `read-only`, `workspace-write`, `danger-full-access`                              |
| `sandbox_workspace_write` | `writable_roots`, `network_access`, `exclude_slash_tmp`, `exclude_tmpdir_env_var` |
| `web_search`              | `disabled`, `cached`, `indexed`, `live`                                           |
| `features`                | `multi_agent_v2`, `network_proxy` (부울 또는 프록시/도메인 정책 개체)       |

`approval_policy: "never"` 프롬프트만 제거합니다. 에이전트가 만질 수 있는 것은 다음과 같습니다. `sandbox_mode`. 설정 `never` 샌드박스 모드가 없으면 무인 에이전트에게 전체 액세스 권한이 부여됩니다.

### 클로드 {#claude}

Claude의 자체 샌드박스를 활성화하고, 프로젝트에 대한 쓰기를 제한하고, 자격 증명 디렉터리 읽기를 거부하고, 두 개의 도메인만 허용합니다.

```ts
import { createPaseoClient } from "@getpaseo/client";

const client = createPaseoClient({ url: "ws://127.0.0.1:6767/ws" });
await client.connect();

const agent = await client.agents.create({
  config: {
    provider: "claude/claude-sonnet-5",
    options: {
      disallowedTools: ["WebFetch"],
      sandbox: {
        enabled: true,
        failIfUnavailable: true,
        allowUnsandboxedCommands: false,
        filesystem: {
          allowWrite: ["/Users/me/dev/storefront"],
          denyRead: ["/Users/me/.ssh", "/Users/me/.aws"],
        },
        network: {
          allowedDomains: ["registry.npmjs.org", "github.com"],
          strictAllowlist: true,
        },
      },
    },
  },
  cwd: "/Users/me/dev/storefront",
  prompt: "Install dependencies and run the focused test.",
});

const result = await agent.waitForFinish();
console.log(result.status, result.lastMessage);

await client.close();
```

| 옵션                  | 가치                                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| `allowedTools`          | 에이전트가 묻지 않고 사용할 수 있는 도구 이름                                                             |
| `disallowedTools`       | 에이전트가 절대 사용할 수 없는 도구 이름                                                                      |
| `additionalDirectories` | 에이전트가 액세스할 수 있는 추가 디렉터리                                                                  |
| `sandbox`               | `enabled`, `failIfUnavailable`, `allowUnsandboxedCommands`, `excludedCommands`, `filesystem`, `network` |
| `settings`              | `permissions` (`allow`/`ask`/`deny` 규칙 목록) 및 중첩된 `sandbox`                                  |

`failIfUnavailable: true` 샌드박스를 설정할 수 없으면 에이전트 시작이 실패합니다. 그대로 두면 Claude가 샌드박스 처리되지 않은 상태로 실행됩니다.

`sandbox.filesystem` 걸립니다 `allowWrite`, `denyWrite`, `allowRead`, 그리고 `denyRead`. `sandbox.network` 걸립니다 `allowedDomains`, `deniedDomains`, `strictAllowlist`및 프록시 설정.

### 오픈코드 {#opencode}

읽기 및 편집을 허용하고, 프로젝트 외부에 도달하는 모든 것을 거부하고, 패턴별로 셸 명령을 게이트합니다.

```ts
import { createPaseoClient } from "@getpaseo/client";

const client = createPaseoClient({ url: "ws://127.0.0.1:6767/ws" });
await client.connect();

const agent = await client.agents.create({
  config: {
    provider: "opencode/opencode/gpt-5.5",
    options: {
      permission: {
        read: "allow",
        edit: "allow",
        webfetch: "deny",
        external_directory: "deny",
        bash: {
          "git status": "allow",
          "git diff*": "allow",
          "git push*": "deny",
          "*": "ask",
        },
      },
    },
  },
  cwd: "/Users/me/dev/storefront",
  prompt: "Implement the requested change and show me the diff.",
});

const result = await agent.waitForFinish();
console.log(result.status, result.lastMessage);

await client.close();
```

모든 허가는 `ask`, `allow`, or `deny`. 대상을 취하는 도구(`read`, `edit`, `glob`, `grep`, `list`, `bash`, `task`, `external_directory`, `repo_clone`, `repo_overview`, `lsp`, `skill`) 또한 이후 키가 대체 역할을 하는 패턴 맵을 허용합니다. 대상이 없는 도구(`todowrite`, `question`, `webfetch`, `websearch`, `codesearch`, `doom_loop`) 맨손으로 조치를 취하십시오.

`permission: "deny"` 맨 문자열은 모든 것에 동시에 적용됩니다.

An `ask` Paseo의 권한 요청을 해결하고 `waitForFinish()` 반품 `permission` 보류 중입니다. 사용 `allow` 그리고 `deny` 무인 실행을 위해. 참조 [공급자 및 이벤트](/docs/sdk/providers-and-events) 보류 중인 요청에 응답합니다.

### 모드 및 옵션 {#modes-and-options}

`modeId` 데몬이 앱에 표시하고 보고하는 공급자의 게시 목록에서 Paseo 모드를 선택합니다. [공급자 및 이벤트](/docs/sdk/providers-and-events). `options` 공급자의 자체 구성입니다. 이는 별도의 컨트롤이며 다음을 모두 설정할 수 있습니다.

```ts
config: {
  provider: "codex/gpt-5.5",
  modeId: "full-access",
  options: {
    approval_policy: "never",
    sandbox_mode: "read-only",
  },
}
```

둘이 겹쳐지는 곳, `options` 승리. 위의 Codex는 읽기 전용으로 실행됩니다. `full-access` 그렇지 않으면 더 많은 것을 부여할 것입니다.
