---
title: Provider plugins
description: Connect a coding agent to Paseo directly or adapt an ACP agent.
nav: Provider plugins
order: 51
category: Extend
---

# 공급자 플러그인

다음으로 시작하세요. [플러그인 빠른 시작](/docs/plugins) 이전에 Paseo 플러그인을 구축하지 않은 경우.

공급자 플러그인은 코딩 에이전트를 Paseo 코어에 추가하지 않고 Paseo에 연결합니다. [플러그인 게시](/docs/plugins/publishing) npm 또는 Git 저장소에서 사용자가 다음을 수행할 수 있도록 합니다.
그걸로 설치해 `paseo plugin install`.

구현 경로 하나를 선택하세요.

| 대리인                                                             | 경로                                                                         |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| 이미 ACP를 구현하고 있습니다.                                         | 등록하세요 `runAcpProvider()` 좁은 공급업체 변환기만 추가합니다. |
| TypeScript SDK, JSON-RPC API 또는 사용자 정의 프로세스 프로토콜이 있습니다. | 구현 `ProviderRegistration` 직접.                                   |

예는 다음과 같습니다:

- [`provider-direct`](https://github.com/getpaseo/paseo/tree/main/plugin-examples/provider-direct): 세션, 옵션 제어, 프롬프트, 지속성, 하위 세션 및 공급자 소유 타임라인 렌더러
- [`provider-acp-transformer`](https://github.com/getpaseo/paseo/tree/main/plugin-examples/provider-acp-transformer): Zod 검증 공급업체 편집 변환기가 포함된 ACP 명령 템플릿입니다. 바꾸기 `example-acp --stdio` 로드하기 전에 ACP 에이전트가 설치되어 있어야 합니다.
- [`inline-thinking`](https://github.com/getpaseo/paseo/tree/main/plugin-examples/inline-thinking): 공급자를 구현하지 않는 렌더러 전용 플러그인입니다.

## 직접 공급자 등록

서버 항목을 추가합니다.

```ts
// index.server.ts
import type { PluginServerContext } from "@getpaseo/plugin/server";
import { createProvider } from "./server/provider";

export default function contribute(server: PluginServerContext) {
  server.registerProvider(createProvider());
  return () => {};
}
```

`createProvider()` 하나를 반환 `ProviderRegistration`:

```ts
import {
  negotiateProviderCapabilities,
  type ProviderRegistration,
} from "@getpaseo/plugin/server/provider";

const supported = ["prompt.message"] as const;

export function createProvider(): ProviderRegistration {
  return {
    id: "my-agent",
    label: "My agent",
    icon: "icon.svg",
    async connect(request) {
      const capabilities = negotiateProviderCapabilities(request.capabilities, supported);
      return createConnection(capabilities);
    },
  };
}
```

연결에는 세 가지 작업이 있습니다.

- `send(input)` 일을 받아들이고 돌아옵니다. 결과는 반환 값이 아니라 이벤트입니다.
- `onEvent(listener)` 세션 상태 및 전체 타임라인 스냅샷을 게시합니다.
- `close()` 모든 세션을 중지하고 프로세스, 구독 및 보류 중인 작업을 해제합니다.

기본 SDK, 프로세스 및 스트림을 연결 구현 내부에 유지하세요. 출력 변환
to `ProviderEvent` 게시하기 전에 개체.

공유 로그인의 경우 독립된 로그인을 등록하세요. [인증 소스](/docs/reference/plugins#authentication-sources)
공급자의 선택 사항을 설정합니다. `authentication: { sourceId, credentialType? }` 연계. 획득
상태, 카탈로그 및 세션 생성을 위한 공급자 백엔드의 자격 증명 또는 생략
`credentialType` 로그인 전용 인증 소스에 연결할 때.

## 공급자 CLI 실행

사용 `spawnProcess` 그리고 `execCommand` 에서 `@getpaseo/plugin/server` 공정 운송용
및 CLI 프로브. 둘 다 Windows를 처리합니다. `.cmd`/`.bat` 실행 프로그램 및 인용 쉘 인수.
원시 노드 `spawn` 그리고 `execFile` Windows에서 해당 실행기를 거부합니다.

데몬 공급 `request.launch` 해결된 명령, 인수 접두사 및 전체 포함
환경. 해당 환경을 명시적으로 전달합니다. 도우미는 데몬 환경 정책을 적용하지 않습니다.
공급자 내부에서 프로세스 수명주기와 프로토콜 기한을 유지하세요. 우아함을 위해 stdin 종료
종료; 사용하다 `terminateProcess(child)` 강제 정지를 위해. Windows에서 프로세스 트리를 종료합니다.
명령 스크립트 실행 프로그램 뒤에 CLI를 포함합니다. 닫힌 스트림에 대한 최종 대기 시간을 제한하십시오.

```ts
import { spawnProcess, execCommand } from "@getpaseo/plugin/server";

const child = spawnProcess(launch.command, [...launch.args, "serve"], {
  env: launch.env,
  cwd,
  stdio: "pipe",
});
const { stdout } = await execCommand(launch.command, [...launch.args, "--version"], {
  env: launch.env,
  timeout: 5000,
});
```

### 출시 이후 세션 실행

A [랩을 시작하다](/docs/reference/plugins#launch-wraps) 에서 `agent.open.before` 귀하의 공급자에게 다음과 같이 도달합니다.
`session.open`'s `config.wrap`. 이를 지원하려면:

1. 설정 `launchWrap: true` 등록에. Paseo 출판 `launchWrap: true` 공급자에서
   스냅샷을 사용하여 플러그인이 연결되기 전에 공급자를 선택할 수 있습니다.
2. 추가 `session.launch_wrap` 연결의 지원되는 기능에. Paseo가 보낸다 `config.wrap`
   이를 협상한 연결에만 적용되고 다른 연결에서는 래핑된 열기에 실패합니다.
3. 다음과 같이 세션 프로세스를 시작합니다. `wrap` 옵션. `spawnProcess` 그런 다음 시작
   `[...wrap, command, ...args]` 랩의 실행 파일에 대한 Windows 실행 프로그램을 처리합니다.

```ts
const child = spawnProcess(launch.command, [...launch.args, "serve"], {
  wrap: input.config.wrap,
  env: launch.env,
  cwd: input.config.cwd,
  stdio: "pipe",
});
```

랩 뒤에서 세션 작업을 수행하는 모든 프로세스를 시작합니다. 하나의 프로세스가 여러 서비스를 제공하는 경우
세션이 있는 경우 래핑된 세션에 대해 별도의 세션을 시작합니다. `runAcpProvider({ command })` 이 모든 것을 수행합니다
ACP 에이전트의 경우.

## 반환 모델, 모드 및 사고 옵션

Paseo는 세션을 생성하기 전에 카탈로그를 요청합니다. 에이전트 양식에 필요한 선택 사항을 반환합니다.

```ts
if (input.type === "catalog") {
  emit({
    type: "catalog",
    requestId: input.requestId,
    catalog: {
      models: [
        { id: "agent-large", label: "Agent Large" },
        { id: "agent-small", label: "Agent Small" },
      ],
      modes: [
        { id: "build", label: "Build" },
        { id: "plan", label: "Plan" },
      ],
      thinkingOptions: [
        { id: "standard", label: "Standard" },
        { id: "extended", label: "Extended" },
      ],
      defaultModel: "agent-large",
      defaultMode: "build",
      defaultThinkingOption: "standard",
    },
  });
}
```

에이전트가 노출하지 않는 카테고리에 대해서는 빈 배열을 반환합니다. 선택된 `model`, `mode`, 그리고
`thinkingOption` 세션 구성에 도착합니다.

각각 `ProviderMode` 또한 선택 사항을 허용합니다 `permissionTier` (`"planning" | "safe" | "moderate" | "dangerous"`)
MCP 모드 천장 점검 및 `isUnattended` (`boolean`) 없이 도구를 실행하는 모드의 경우
촉구. 모드에서 사용자 정의 16진수를 사용할 때마다 두 필드를 명시적으로 설정합니다. `colorTier` 아니면 그럴 때
표시 색상은 보안 등급이나 무인 경고 상태에 따라 다릅니다. 두 필드 중 하나가
생략, Paseo는 다음으로 대체됩니다. `colorTier` 이전 플러그인 및 데몬과의 호환성을 위해(이름이 지정된
최고 등급에 대한 계층 또는 `"dangerous"` 컴팩트 모드 선택기 경고의 경우); 생략
`permissionTier` 16진수 색상 모드에서는 분류되지 않은 상태로 유지됩니다.

카탈로그는 세션이 존재하기 전에 사용할 수 있는 선택 사항을 설명합니다. 세션별 제어 기능 제공
나중에 통해 `session.config`.

### 요청 중지 Paseo가 취소합니다.

Paseo는 각 카탈로그 새로 고침 기한을 제공합니다. 요청 대기가 중지되면 전송됩니다.
`request.cancel` 그 요청으로 `requestId`. 작업을 중지하고 시작된 작업을 해제하십시오.
카탈로그를 읽기 위해 생성한 프로세스로. Paseo는 해당 요청에 대해 발생하는 모든 이벤트를 무시합니다.
나중에. 동일한 연결의 세션은 계속 실행됩니다.

추가 `request.cancel` 지원되는 기능에 맞게. Paseo는 연결에만 입력을 보냅니다.
그것은 그것을 제공합니다 :

```ts
const pending = new Map<string, AbortController>();

if (input.type === "catalog") {
  const controller = new AbortController();
  pending.set(input.requestId, controller);
  void readCatalog({ signal: controller.signal })
    .then(
      (catalog) => {
        if (!controller.signal.aborted)
          emit({ type: "catalog", requestId: input.requestId, catalog });
      },
      (error) => {
        if (!controller.signal.aborted)
          emit({
            type: "request.failed",
            requestId: input.requestId,
            error: { message: String(error) },
          });
      },
    )
    .finally(() => pending.delete(input.requestId));
}
if (input.type === "request.cancel") {
  pending.get(input.requestId)?.abort();
}
```

취소는 요청이 완료된 후에 도착할 수 있습니다. 무시 `requestId` 더 이상 추적하지 않습니다.
`runAcpProvider` 기능을 제공하고 카탈로그 프로브의 프로세스를 중지합니다.

## 세션 열기

`session.open` 전체 시작 구성 포함: 작업 디렉터리, 환경, 시스템
프롬프트, MCP 서버, 도구 정책, 모델, 모드, `providerOptions`, 그리고 지속성
선호.

`config.toolPolicy` 메시지를 표시하지 않고 승인할 MCP 도구를 나열합니다. Paseo는 다음으로만 보냅니다.
지원하는 연결 `permission.tool_policy`. 에이전트가 도구를 차단하는 경우 해당 기능을 추가하세요.
묻지 않고. 그렇지 않으면 생략하세요. Paseo는 정책의 권한 요청에 응답합니다.
그 자체. 세트 `mcp` 정책이 일치할 수 있도록 MCP 도구에 대한 권한 요청에 대해

지속적인 호스트 범위 플러그인 설정의 경우 다음에서 반환된 핸들을 사용하세요. `server.registerSettings()`.
카탈로그 및 세션 콜백에서 읽고 공급자가 메모리에 보관할 때 구독하세요.
구성. 참조 [설정](/docs/reference/plugins#persisted-values) 에 대한 `read()` 그리고 `subscribe()`
계약.

선택한 카탈로그 값으로 기본 세션을 생성한 후 유효 상태를 게시합니다.

```ts
const nativeSession = await sdk.createSession({
  cwd: input.config.cwd,
  model: input.config.model,
  mode: input.config.mode,
  thinking: input.config.thinkingOption,
  systemPrompt: input.config.systemPrompt,
  env: input.config.env,
  mcpServers: input.config.mcpServers,
});

emit({
  type: "session.opened",
  requestId: input.requestId,
  sessionId: input.sessionId,
  capabilities: ["prompt.message"],
  restoration: "core",
  cwd: input.config.cwd,
});
emit({
  type: "session.config",
  sessionId: input.sessionId,
  config: {
    model: nativeSession.model,
    mode: nativeSession.mode,
    thinkingOption: nativeSession.thinking,
    models,
    modes,
    thinkingOptions,
    controls: [],
    providerOptions: {},
  },
});
emit({ type: "session.ready", requestId: input.requestId, sessionId: input.sessionId });
```

`session.config` 커밋된 값을 포함합니다. 이후에 네이티브 에이전트가 선택한 내용을 게시합니다.
요청 사본이 아닌 정규화입니다.

## 첫 번째 프롬프트를 완료하세요

메시지 프롬프트로 시작하세요. 광고하다 `prompt.message`, 콘텐츠를 기본 에이전트에 전달하고
결과 수명 주기를 게시합니다.

```ts
const turnId = crypto.randomUUID();

emit({
  type: "timeline.item",
  sessionId,
  item: {
    type: "user_message",
    id: `user:${turnId}`,
    text,
    clientMessageId: prompt.clientMessageId,
  },
});
emit({
  type: "session.prompt_result",
  sessionId,
  clientMessageId: prompt.clientMessageId,
  result: { type: "turn", turnId },
});
emit({ type: "session.turn", sessionId, turnId, state: "started" });

// Publish complete snapshots as native output changes.
emit({
  type: "timeline.item",
  sessionId,
  item: { type: "assistant_message", id: `assistant:${turnId}`, text: completeText },
});

emit({ type: "session.turn", sessionId, turnId, state: "completed" });
```

정확히 하나만 게시하세요. `session.prompt_result` 각각에 대해 `clientMessageId`. 복사 `clientMessageId` 위에
Paseo가 낙관적인 메시지를 대체하도록 사용자 타임라인 항목. 모든 시작된 턴에는 하나가 필요합니다.
터미널 `completed`, `failed`, or `canceled` 이벤트.

이 시점에서 공급자를 사용할 수 있습니다. 사용자는 모델을 선택하고, 세션을 열고, 메시지를 보내고,
응답을 참조하십시오.

## 공급자 옵션에 대한 작성기 컨트롤 추가

`providerOptions` 공급자 자체 구성입니다. Paseo가 제공하는 JSON 값의 하나의 레코드입니다.
에이전트별로 저장하고 `session.open`. 여기에는 사용자가 설정한 기본값이 포함됩니다. `config.json`
귀하의 공급자를 위해. 읽은 모든 키의 유효성을 검사하세요.

추가 `controls` 사용자가 작성기에서 해당 옵션 중 일부를 보고 변경해야 하는 경우에만 가능합니다. 에이
컨트롤은 하나의 최상위 키를 그립니다. `providerOptions` 토글 또는 선택으로. 가치가 없습니다.
Paseo는 다음에서 값을 읽습니다. `providerOptions`. 실행하는 컨트롤과 값을 게시합니다.
`session.config`:

```ts
emit({
  type: "session.config",
  sessionId,
  config: {
    model: "agent-large",
    models: [{ id: "agent-large", label: "Agent Large" }],
    modes: [],
    thinkingOptions: [],
    controls: [
      { type: "toggle", key: "fast", label: "Fast mode", icon: "Zap", defaultValue: false },
      {
        type: "select",
        key: "approval",
        label: "Approvals",
        icon: "Shield",
        defaultValue: "ask",
        choices: [
          { value: "ask", label: "Ask" },
          { value: "auto", label: "Auto accept" },
        ],
      },
    ],
    providerOptions: { fast: nativeSession.fast, approval: nativeSession.approval },
  },
});
```

`icon` Lucide 아이콘 이름입니다. `defaultValue` 값이 없는 키에 대해 컨트롤이 표시하는 것입니다.
Paseo는 세션이 열리거나 변경 사항이 적용될 때 보고하는 모든 값을 저장합니다.
기본값과 값은 아무도 설정하지 않았습니다. 새 작업 공간 화면에도 동일한 컨트롤이 초안으로 나타납니다.
탭 및 실행 중인 에이전트에 대해 설명합니다. 실행 중인 세션에서 변경할 수 있는 키에 대해서만 제어를 제공합니다.
공급자는 모델 변경 이후를 포함하여 런타임 시 컨트롤을 변경할 수 있습니다.

다음과 같이 변경 사항이 도착합니다. `session.configure` 와 `changes.providerOptions` 열쇠만 들고
통제권이 있든 없든 바뀌었습니다. 모든 키를 적용하고 커밋된 키를 게시합니다.
`session.config` 전에 `request.completed`. 다음을 사용하여 요청을 실패합니다. `request.failed` 그리고 떠나
모든 키를 적용할 수 없을 때의 상태 그대로(예: 세션에서만 읽는 키)
열립니다. 에이
가치 `null` 해당 키를 공급자의 기본값으로 반환합니다. 세션이 끝난 내용 게시
요청 사본이 아닌: Paseo는 게시된 값을 저장하여 저장된 옵션이 일치하도록 합니다.
실행되는 것.

공급자가 자체적으로 옵션을 변경하는 경우(예: 모델 스위치가 Fast를 끄는 경우)
새로운 `session.config` 새로운 가치로. Paseo는 이를 저장하고 오래된 것을 설정하지 않습니다.
뒤로.

모든 옵션에 컨트롤이 필요한 것은 아닙니다. 예를 들어, 공급자별 토큰 예산은 다음에 속합니다.
`providerOptions` 전용 프롬프트 필드가 아닙니다. 에서 배달됩니다 `session.open`, 발신자
실행 중인 에이전트에서 이를 변경할 수 있으며 `session.configure` 핸들러가 가능한지 여부를 결정합니다.
실시간으로 적용해 보세요. 신고하세요 `providerOptions` 그래서 Paseo는 실행되는 것을 저장합니다.

## 지속성 및 재생 추가

광고하다 `session.persistence` 기본 세션을 다시 열 수 있는 경우 새 기본 세션 열기
언제 `session.open.persistence` 결석합니다. 식별된 기본 세션이 있으면 재개합니다.
불투명 지속성 값을 반환합니다. `session.opened` or `session.persistence`; Paseo가 보관합니다
검사하지 않고.

언제 `history` is `"replay"`, 기본 세션의 기존 게시 `timeline.item` 이전의 스냅샷
`session.ready`. 사용 `history: "skip"` 이전 행을 재생하지 않고 열려면

Paseo는 현재 공급자 세션을 닫고 현재 세션을 다시 열어 에이전트를 새로 고칩니다.
구성 및 지속성. 자격 증명, 환경, 전역 구성 및 MCP 다시 읽기
동안 서버 `session.open`. 별도의 재로드 작업은 없습니다.

대화와 결합된 되감기에는 지속성을 갖춘 코어 복원 세션이 필요합니다. 이후
되감기에 성공하면 Paseo는 세션을 닫고 다음을 사용하여 최신 지속성 값을 다시 엽니다.
`history: "replay"`. 이전에 유지된 기본 분기를 게시합니다. `session.ready`, 포함
어린이들. 파일 전용 되감기는 현재 세션 및 대화 기록을 유지합니다.

사용 `restoration: "core"` Paseo가 지속성에서 세션을 다시 열 수 있는 경우. 공급자 소유의 자녀
용도 `restoration: "parent"`; 다른 것으로 내보낸다 `session.opened` 와 함께하는 이벤트 `parentSessionId` 그리고
상위를 복원하는 동안 다시 만드세요.

## 명령 및 조향 추가

모든 사용자 입력은 다음을 통해 도착합니다. `session.prompt`:

- `input.type: "message"` 텍스트, 이미지 및 첨부 파일을 전달합니다.
- `input.type: "command"` 선택한 명령과 해당 인수를 전달합니다.
- `delivery: "steer"` 활성 턴에 입력을 추가하도록 요청합니다.
- `delivery: "auto"` 턴을 시작하거나 턴 없이도 명령을 완료할 수 있습니다.

게시 `session.commands` 작성기에 구조화된 명령을 추가합니다. 명령은 일반을 시작할 수 있습니다
부작용으로 돌리거나 끝내십시오. `completed` 즉각적인 결과.

귀하가 구현하는 기능만 광고하십시오. 스티어링이 지원되지 않는 경우 생략 `prompt.steer`; Paseo
대신 활성 턴을 대체할 수 있습니다.

## 유휴 런타임 정리 허용

Paseo는 데몬 기준이 정리를 허용하는 한 시간 후에 유휴 재개 가능 세션을 해제할 수 있습니다.
광고를 통해 공급자 소유 거부권 추가 `session.can_stop_runtime` 연결과
세션의 `session.opened` 능력. 이 기능이 없으면 동일한 기준과 1시간이 소요됩니다.
유휴 기간이 적용되며 플러그인은 안전 요청을 받지 않습니다.

기존의 안전 관련 문의를 처리하세요. `send(input)` 핸들러. 공급자 자신의 문제를 해결합니다.
하나의 연결이 여러 세션을 제공하는 경우를 포함한 세션 ID:

```ts
case "session.can_stop_runtime": {
  try {
    const session = sessions.get(input.sessionId);
    if (!session) throw new Error("Session not found");
    emit({
      type: "session.can_stop_runtime",
      requestId: input.requestId,
      sessionId: input.sessionId,
      canStop: await session.canStopRuntime(),
    });
  } catch (error) {
    emit({
      type: "request.failed",
      requestId: input.requestId,
      error: { message: error instanceof Error ? error.message : String(error) },
    });
  }
  return;
}
```

`canStopRuntime(): Promise<boolean>` 공급자의 세션 구현에 속합니다. 반환
`true` 런타임을 릴리스할 때만 배경 셸, 모니터, 기본 하위 항목이 손실되지 않습니다.
대기 중인 완료 보고서 또는 대기 중인 자율 응답. 이 쿼리는 중지하거나 변경해서는 안 됩니다.
세션. 반환 `false` 일이 남아 있는 동안. 거부된 쿼리, 잘못된 응답 또는 시간 초과
런타임을 활성 상태로 유지합니다. 절대로 응답하지 마세요 `request.completed` 이 쿼리에 대한 것입니다.

Paseo는 항상 포그라운드 작업, 권한, 대기 중인 배달, 수명 주기 작업,
작업 중인 관리/네이티브 하위 항목 및 미해결 로컬 또는 원격 종료 구독
발신자. 구독 보호는 등록, 복구 및 알림 발송을 통해 지속됩니다.
인정. 긍정적인 공급자 응답은 이러한 차단 요소를 무시하지 않습니다. Paseo 재점검
기존 활동 이전 `session.close` 운영. 보호된 작업이 완료된 후 새로운
1시간의 유휴 기간이 시작됩니다. 저장된 공급자 지속성은 동일한 대화를 재개해야 합니다.
호스트 설정 `agents.idleRuntimeCleanup: false` 모든 공급자에 대한 수집을 비활성화합니다.

## 타임라인 항목 게시

다음을 통해 전체 스냅샷 게시 `timeline.item`. 항목 재사용 `id` 스트리밍 텍스트를 업데이트할 때
실행 도구 또는 할 일 목록. Paseo는 실시간 델타를 도출하고 일반 타임라인을 유지합니다.

내장된 항목 유형에는 사용자 및 보조자 메시지, 추론, 도구, 해야 할 일, 오류,
알림 및 압축. 제공업체에 다음과 같은 프레젠테이션이 있는 경우 플러그인 항목을 사용하세요.
유형은 다음을 표현할 수 없습니다.

```ts
emit({
  type: "timeline.item",
  sessionId,
  item: {
    type: "plugin",
    id: "review-42",
    pluginId: "my-provider-plugin",
    kind: "review-verdict",
    version: 1,
    data: { verdict: "ship", summary: "All checks passed" },
  },
});
```

렌더러를 독립적으로 등록합니다. `index.client.tsx`:

```tsx
import type { PluginClientContext } from "@getpaseo/plugin/client";
import { z } from "zod";
import { ReviewVerdict } from "./client/review-verdict";

const reviewVerdictSchema = z.object({
  verdict: z.enum(["ship", "hold"]),
  summary: z.string(),
});

export default function contribute(client: PluginClientContext) {
  client.addTimelineRenderer({
    kind: "review-verdict",
    version: 1,
    schema: reviewVerdictSchema,
    Component: ReviewVerdict,
  });
  return () => {};
}
```

동일한 렌더러는 공급자, 클라이언트 타임라인 변환기 또는
데몬 타임라인 추가. 렌더러에는 공급자 구현이 필요하지 않습니다.

## 보고서 측정항목

제공업체가 측정한 내용을 보고하세요. `label` 그리고 `value` 쌍. Paseo는 각 값을 주어진 대로 표시합니다.
읽을 수 있도록 형식을 지정하세요. `12.4s`, 아니 `12431`. 에이전트에 적합한 측정항목을 선택하세요.

추가 `metrics` 에 `completed` 턴 이벤트. Paseo는 해당 턴의 바닥글에서 이를 보여줍니다.

```ts
emit({
  type: "session.turn",
  sessionId,
  turnId,
  state: "completed",
  metrics: [
    { label: "Model", value: "example-1" },
    { label: "Elapsed", value: "12.4s" },
    { label: "Tokens", value: "18.9K ↑ · 2.3K ↓" },
    { label: "Cache", value: "82%", tone: "ok" },
  ],
});
```

게시 `session.metrics` 전체 세션을 포괄하는 총계입니다. Paseo는 상황에 맞게 이를 보여줍니다.
창 세부정보. 각 이벤트는 이전 목록을 대체하고, 빈 목록은 이를 지웁니다. 추가
`session.metrics` 지원되는 기능에 적용하고 협상된 경우에만 이벤트를 게시합니다.

```ts
if (capabilities.includes("session.metrics")) {
  emit({
    type: "session.metrics",
    sessionId,
    metrics: [
      { label: "Turns", value: "7" },
      { label: "Cost", value: "$0.42" },
    ],
  });
}
```

이전 세션 메트릭의 Paseo는 기능을 제공하지 않으며 다음과 같은 연결을 닫습니다.
이벤트를 보냅니다. 무시한다 `metrics` 턴에 있으므로 턴 측정항목을 확인할 필요가 없습니다.

세트 `tone` to `"ok"`, `"warning"`, or `"danger"` 값을 색칠합니다. 완료된 턴에 아무 것도 없을 때
`Model` 측정항목을 사용하면 Paseo가 세션 모델을 추가합니다.

언제 `history` is `"replay"`, 각 이전 턴을 게시합니다. `completed` 해당 턴의 아이템 이후에 발생하는 이벤트입니다.
Paseo는 턴의 바닥글에 측정항목을 다시 넣습니다.

## 설치 및 업데이트 보고

추가 `installation` 등록 및 공급자 설정에 **설치**가 표시됩니다.
섹션. 사용자는 CLI가 설치되어 있는지, 어떤 버전인지, 업데이트가 있는지 확인합니다.
사용할 수 있으며 업데이트 프로그램을 실행하고 출력을 표시하는 **업데이트** 버튼이 있습니다. 모든 회원은
선택 사항이므로 CLI가 지원하는 것만 선언하세요.

| 회원            | 사용자는                                                               | 언제 선언하세요.                                        |
| ----------------- | ----------------------------------------------------------------------- | ------------------------------------------------------ |
| `installUrl`      | **설치 지침** 및 설치되지 않은 상태에서 **설치**           | 사용자가 CLI를 설치합니다.                                    |
| `updateUrl`       | **업데이트 지침** 설치 중, 업데이트 안함 선언 시 `update`   | 문서에 업데이트 방법이 나와 있습니다.                            |
| `inspect`         | **버전** 또는 **설치되지 않음**                                       | CLI가 해당 버전을 보고합니다.                            |
| `checkForUpdates` | **최신 버전**, **업데이트 가능** 또는 **업데이트를 확인할 수 없음** | CLI 업데이터가 사용하는 릴리스 소스를 물어볼 수 있습니다. |
| `update`          | **업데이트** 설치된 동안 업데이트 후 업데이트 프로그램의 출력                   | CLI는 명령으로 자체 업데이트됩니다.                  |

이 `example-agent` 버전을 인쇄하고 묻습니다. `self-update --check --json` 릴리스를 위해
업데이터 설치 및 업데이트 `self-update`:

```ts
import { execCommand, spawnProcess, terminateProcess } from "@getpaseo/plugin/server";
import type {
  ProviderInstallation,
  ProviderInstallationLaunch,
} from "@getpaseo/plugin/server/provider";

async function run(launch: ProviderInstallationLaunch, args: string[], signal: AbortSignal) {
  const { stdout } = await execCommand(launch.command, [...launch.args, ...args], {
    env: launch.env,
    timeout: 20_000,
    signal,
  });
  return stdout.trim();
}

export const installation: ProviderInstallation = {
  installUrl: "https://example.com/docs/install",
  updateUrl: "https://example.com/docs/update",

  async inspect({ launch, signal }) {
    if (!launch?.resolved) return { status: "not_installed" };
    // `example-agent --version` prints `1.4.2`.
    return { status: "installed", version: await run(launch, ["--version"], signal) };
  },

  async checkForUpdates({ launch, installedVersion, signal }) {
    if (!launch) return { status: "unknown" };
    // Prints `{"latest":"1.5.0"}`; `self-update` installs any release that differs.
    const { latest } = JSON.parse(
      await run(launch, ["self-update", "--check", "--json"], signal),
    ) as { latest: string };
    return latest === installedVersion
      ? { status: "current" }
      : { status: "available", versions: [latest] };
  },

  async update({ launch, signal, report }) {
    if (!launch?.resolved) return { status: "failed", message: "example-agent is not installed" };
    const child = spawnProcess(launch.command, [...launch.args, "self-update"], {
      env: launch.env,
      stdio: "pipe",
    });
    child.stdin.end();
    child.stdout.on("data", (chunk: Buffer) => report({ type: "stdout", text: chunk.toString() }));
    child.stderr.on("data", (chunk: Buffer) => report({ type: "stderr", text: chunk.toString() }));
    const stop = () => void terminateProcess(child);
    signal.addEventListener("abort", stop, { once: true });
    const code = await new Promise<number | null>((resolve, reject) => {
      child.once("error", reject);
      child.once("close", resolve);
    }).finally(() => signal.removeEventListener("abort", stop));
    if (code !== 0) return { status: "failed", message: `self-update exited with code ${code}` };
    return { status: "succeeded", message: "New sessions use the new version." };
  },
};
```

옆에 있는 등록에 추가하세요. `command`:

```ts
export function createProvider(): ProviderRegistration {
  return {
    id: "example-agent",
    label: "Example Agent",
    command: ["example-agent"],
    installation,
    async connect(request) {
      // ...
    },
  };
}
```

각 콜백은 세션에서 사용할 실행을 수신합니다. 언제 `launch.resolved` is `false`, Paseo는 그랬다
실행 파일을 찾지 못하고 `command` 구성된 이름이므로 보고합니다. `not_installed` 없이
그것을 실행. `launch` 등록이 아니오라고 선언하면 부재합니다. `command`. `checkForUpdates` 달린다
그 이후에만 `inspect` 설치된 CLI를 보고하고 `version` 그것은 다음과 같이 보고되었다
`installedVersion`, 버전을 다시 읽는 대신 비교하세요. ACP 제공업체의 경우
퍼지다 `runAcpProvider()` 등록에 추가하고 `installation` 그 옆에. 버전을 실행하고
`hoplite와 같은 세션 하위 명령 앞에 실행 인수로 프로브를 업데이트하세요.
--버전` for a provider that runs `hoplite acp`.

Paseo는 버전을 텍스트로 처리합니다. 그것은 보여줍니다 `version` 그리고 `versions` 작성된 대로 작성하고 구문 분석하지 않음
따라서 귀하의 수표에 따라 무엇이 더 새로운 것으로 간주되는지 결정됩니다. CLI의 자체 업데이터가 요청하는 소스에 물어보세요.
떠나다 `checkForUpdates` 당신이 할 수 없을 때 밖으로. 돌려주는 수표 `unknown`, 던지거나 놓친다
기한에는 메시지와 함께 **업데이트를 확인할 수 없음**이 표시되고 **최신 상태**는 표시되지 않습니다.

`update` 사용자가 **업데이트**를 선택한 경우에만 실행되며 Paseo는 공급자당 한 번에 하나의 업데이트를 실행합니다.
시간. 업데이터의 출력을 다음으로 전달합니다. `report` 변함없음; Paseo는 마지막 65,536자를 유지합니다. Paseo는 아니오를 추가합니다
업데이트는 터미널에서 명령이 수행하는 작업을 수행합니다. 반환
`succeeded` 새 버전이 언제 적용되는지 알려주는 메시지와 함께 또는 `failed` 이유와 함께.
실패한 업데이트는 사용자가 공급자를 새로 고칠 때까지 표시됩니다. 없이 `update`, **업데이트 지침**이 열립니다. `updateUrl` 대신.

**업데이트** 및 **업데이트 지침**은 언제든지 나타납니다. `inspect` 설치된 CLI를 보고합니다. 그만큼
체크는 옆에 있는 것만 말하므로 선언하세요. `update` 확인할 수 없는 경우에도 마찬가지입니다.

Paseo 콜 `inspect` 설정이 열리면 30초 동안 답변을 유지합니다. 그것은
`current` or `available` 답변 `checkForUpdates` 한 시간 동안 `inspect` 같은 내용을 보고합니다
버전이므로 Paseo 외부에서 업데이트된 CLI는 검사가 만료되면 다시 확인됩니다. `inspect` 20초 이내에 답변해야 하며, `checkForUpdates` 25 이내.
`update` 마감일이 없습니다. `signal` Paseo가 대기를 멈추거나 데몬이 멈추면 중단됩니다.
참조 [`installation` 참조](/docs/reference/plugins#provider-installation) 모든 분야에 대해.

## 사용자가 문제를 해결하도록 돕습니다.

잘못된 결과를 얻은 사용자는 도움을 요청하기 전에 공급자의 설정을 엽니다. 그거 줘
필요한 페이지: 선언 `docsUrl`, 잘못된 결과를 설명하는 사실을 반환합니다.
`status`.

```ts
export function createProvider(): ProviderRegistration {
  return {
    id: "example-agent",
    label: "Example Agent",
    command: ["example-agent"],
    docsUrl: "https://example.com/docs/paseo#troubleshooting",
    async status({ launch }) {
      if (!launch) return { available: false, diagnostic: "example-agent has no command" };
      return { available: true, diagnostic: `Profile: ${launch.env.EXAMPLE_PROFILE ?? "default"}` };
    },
    async connect(request) {
      // ...
    },
  };
}
```

**문서**가 열립니다. `docsUrl`. **진단 보고서**에는 명령, 실행 파일 경로 및
Paseo가 찾은 버전, 그 다음에는 `Profile` 행. CLI가 읽은 내용을 보고합니다.
사용 중인 계정, 프로필, 구성 파일 등의 환경. 그것들은 다르다
데몬과 사용자 터미널 사이에 존재하며 사용자는 앱에서 이를 볼 수 없습니다.
참조 [문제 해결 참조](/docs/reference/plugins#provider-troubleshooting) 행에 대해
Paseo가 작성한 규칙과 `status`.

## ACP 에이전트 적응

에이전트가 이미 ACP를 말하고 있는 경우 ACP shim을 사용하세요.

```ts
import type { PluginServerContext } from "@getpaseo/plugin/server";
import { runAcpProvider } from "@getpaseo/plugin/server/acp";

export default function contribute(server: PluginServerContext) {
  server.registerProvider(
    runAcpProvider({
      id: "vendor-agent",
      label: "Vendor agent",
      icon: "icon.svg",
      command: ["vendor-agent", "acp"],
    }),
  );
  return () => {};
}
```

심은 ACP 프로세스, 기능 매핑, 세션 수명 주기, 프롬프트, 권한 및
타임라인 변환. 해당 기계를 플러그인에 복사하지 마십시오.

사용 `transformers` 공급업체 차이에 대해 ACP는 설명할 수 없습니다. 는
[거위 모델 변압기](https://github.com/getpaseo/paseo/blob/main/plugins/goose-provider/server/models.ts)
용도 `context.request` 에이전트의 모델 인벤토리를 읽고 `config` 세션 모델 ID 접두사
활성 공급자와 함께. 참조 [ACP 어댑터 참조](/docs/reference/plugins#providers).

공급업체 페이로드를 검증합니다.
Zod를 사용하고 형식이 잘못되었거나 관련되지 않은 값을 변경하지 않고 그대로 둡니다.

```ts
import type { AcpTransformer } from "@getpaseo/plugin/server/acp";
import { z } from "zod";

const editSchema = z.object({
  path: z.string(),
  before: z.string(),
  after: z.string(),
});

export const vendorEdits: AcpTransformer = {
  toolCall(toolCall) {
    if (toolCall.name !== "vendor_file_edit") return toolCall;
    const input = editSchema.safeParse(toolCall.input);
    if (!input.success) return toolCall;
    return {
      ...toolCall,
      kind: "edit",
      input: {
        filePath: input.data.path,
        oldString: input.data.before,
        newString: input.data.after,
      },
    };
  },
};
```

Paseo는 각 통화의 ACP에서 표준 도구 카드를 구축합니다. `kind`: 쉘 `execute`, 다음에 대한 읽기 `read`,
편집 대상 `edit` 그리고 `delete`, 검색 `search`및 가져오기 대상 `fetch`. 카드가 통화 내용을 읽습니다.
`input` (ACP `rawInput`), `output` (`rawOutput`), `content`, 그리고 `locations`. 다른 종류의 전화
원시 입력 및 출력을 표시하거나 에이전트가 둘 다 보내지 않는 경우 텍스트 콘텐츠를 표시합니다.

세트 `detail` 반환된 도구 호출 시 표준 카드를 교체합니다. 예를 들어 에이전트는 다음을 수행할 수 있습니다.
새 파일을 ACP 편집으로 보고하고 플러그인은 `write` 파일 경로와 세부 정보
내용. 반환 `{ type: "unknown", input, output }` 원시 값을 표시합니다.

`toolCall` 지금까지 병합된 업데이트와 함께 호출의 모든 업데이트에서 실행됩니다. 보내는 업데이트
`content` ACP가 정의한 대로 이전 콘텐츠를 대체합니다. 에이전트가 다음 형식으로만 값을 보내는 경우
초기 업데이트, 읽어보세요 `context.previous`, Paseo가 마지막으로 발표한 통화입니다. 는
[헤르메스 터미널 변압기](https://github.com/getpaseo/paseo/blob/main/plugins/hermes-provider/server/terminal-command.ts)
이런 식으로 Hermes의 첫 번째 업데이트 명령을 유지합니다.

사용 `toolCallTimeline` 에이전트가 작업과 같은 도구가 아닌 타임라인 개념을 나타내는 경우
체크리스트(ACP 도구 호출) 결국 실행된다 `toolCall` 다시 작성하고 첫 번째 변환기
이는 비-를 반환합니다.`undefined` 결과 승리(포함 `{ items: [] }`). 반환 `{ items }` 와
표준적인 `ProviderTimelineItem` 도구 행을 대체할 항목, `{ items: [] }` 억제하다
아무것도 내보내지 않고 중간 업데이트, 또는 `undefined` 표준 도구 카드를 유지합니다. 는
[반중력 도구 변압기](https://github.com/getpaseo/paseo/blob/main/plugins/antigravity-provider/server/tool-calls.ts)
지도 `update_steps` 전화하다 `todo` 아이템은 이쪽으로.

사용 `sessionOpen` ACP 에이전트에 확장 메타데이터가 필요한 경우 `session/new` or `session/load`.
후크는 시스템 프롬프트와 에이전트 기능을 수신합니다. `_meta` 에서 `initialize`.
반환 `metadata` 세션 요청에 필드를 추가하려면 `_meta`.
플러그인이 이전에 다른 지속성 형식을 저장한 경우 해당 기본 형식을 반환하세요. `sessionId`.
Paseo는 저장된 세션 ID 우선 순위를 부여하고 연 후 ACP 지속성 형식을 작성합니다.

사용 `turnEnd` 에이전트가 실패를 일반적인 응답 텍스트로 보고하고 여전히 성공을 반환하는 경우
이유를 중지하십시오. ACP를 수신합니다. `stopReason` 그리고 `lastAssistantMessage`, 어시스턴트의 텍스트
답장이 끝난 메시지. `lastAssistantMessage` 도구 호출, 도구 호출 업데이트,
생각이나 계획은 마지막 메시지 이후에 나왔습니다.

```ts
import type { AcpTransformer } from "@getpaseo/plugin/server/acp";

export const vendorFailures: AcpTransformer = {
  turnEnd({ stopReason, lastAssistantMessage }) {
    if (stopReason !== "end_turn") return null;
    const match = /^vendor fatal: (.+)$/.exec(lastAssistantMessage ?? "");
    return match ? { state: "failed", error: { message: match[1] } } : null;
  },
};
```

반환 `{ state: "failed", error }` 턴을 완료하는 대신 실패합니다. `error` 걸립니다
`message`및 선택적으로 `code` 그리고 `diagnostic`. Paseo 콜 `turnEnd` 그렇지 않은 모든 답변에 대해
후속 프롬프트에 대한 응답을 포함하여 취소되므로 한 차례에 두 번 이상 실행될 수 있습니다. 언제
이후 작업이 아직 대기열에 있는 동안 후속 조치가 실패하면 Paseo는 실패를 알림으로 표시하고
대기 중인 메시지를 표시하고 마지막 응답에 따라 차례가 결정됩니다. 는
[반중력 변압기](https://github.com/getpaseo/paseo/blob/main/plugins/antigravity-provider/server/provider.ts)
실행기 오류에 대해 이것을 사용합니다.

A `configure` 변환기는 다음을 사용하여 에이전트의 현재 선택을 검사할 수 있습니다. `catalog()` 그리고 통과
다음으로 번역된 변경사항 `apply(change)`. 이 방법으로 변경 사항을 적용하면 공유 ACP 구성이 사용됩니다.
해당 변경 사항에 대한 변환기를 매핑하고 건너뜁니다.

세트 `acpOptions.loadReplayQuietPeriodMs` 기록을 스트리밍하는 에이전트의 경우 `session/load`
응답. Paseo는 기록 업데이트 없이 해당 간격이 지나면 세션을 준비된 것으로 게시합니다.
비기록 상태 및 메타데이터 업데이트(예: 명령, 구성, 모드, 사용법, 세션)
정보) 대기 시간을 연장하지 마세요.

세트 `acpOptions.autoAcceptMode` 특정 기본 모드가 지원하는 무인 모드를 제공합니다.
어댑터는 명확한 ACP를 선택합니다. `allow_once` Paseo 승인을 열지 않고 조치를 취하십시오.
세트 `default: true` 이를 새 세션의 기본값으로 설정합니다. 어댑터에 유휴 시간이 필요합니다.
이 모드로 전환하거나 이 모드에서 전환하기 전에 승인을 보류하지 않고 세션을 진행합니다.

세트 `acpOptions.includeToolCall` 세션 스트림에서 도구 호출을 보내는 에이전트의 경우
승인을 요청하기 위해 중계된 하위 에이전트의 통화와 같이 세션 자체의 통화가 아닙니다. Paseo가 묻는다.
호출당 한 번, 첫 번째 업데이트 시 술어를 지정합니다. 제외된 통화에는 여전히 승인 메시지가 표시됩니다.
이전 업데이트의 입력이지만 타임라인 행을 추가하지 않고 스트리밍된 응답을 분할하지 않습니다.
그리고 턴을 열어두지 않습니다.

세트 `acpOptions.perModelThinkingOptions` 다음과 같은 에이전트의 경우 `thought_level` 에 대해서만 선택
선택한 모델. 카탈로그 검색은 각 모델을 차례로 선택하고 사고 옵션을 제공합니다.
에이전트가 목록을 작성합니다. 없는 모델 `thought_level` 옵션에는 생각 선택기가 없습니다.

사용 `createSessionObserver` on an `AcpTransformer` 공급자 하위 세션을 게시하려면(`session.subsession`)
또는 ACP 세션과 함께 컴패니언 타임라인 업데이트. Paseo는 광고한다 `session.subsession` 언제
Transformer는 이 후크를 구현하고 Paseo 세션 ID, 기본 ACP 세션 ID를 전달하고 실행 및
랩 구성, 기록 모드(`replay` 기존 기본 세션이 로드된 경우에만)
`emit`, 그리고 전화 `onToolCall`, `onTurnEnd`, `onReady` (기록 재생이 완료된 후 대기)
그리고 전에 `session.ready`) 및 `onClose`. 관찰자 후크 오류는 격리되어 기록됩니다.
상위 세션에는 영향을 미치지 않습니다.

## 테스트 및 게시

모의 프레임뿐만 아니라 실제 에이전트에 대해 공급자를 테스트합니다.

1. 플러그인을 디렉토리 소스로 설치합니다.
2. SVG, 모델, 모드 및 옵션 컨트롤이 나타나는지 확인합니다.
3. 세션을 생성하고 실제 프롬프트를 완료합니다.
4. 지원되는 경우 운동 권한, 조정, 취소, 지속 및 재생;
5. 데스크톱 및 모바일 너비 레이아웃에서 모든 사용자 정의 타임라인 항목을 렌더링합니다.
6. 세션이 활성화된 동안 플러그인을 다시 로드하고 제거하고 세션이 종료되는지 확인합니다.

팔로우 [플러그인 게시](/docs/plugins/publishing) npm 또는 Git을 통해 공급자를 배포합니다.
플러그인 프로젝트에서 에이전트 호환성과 릴리스를 유지하세요.

참조 [플러그인 API 참조](/docs/reference/plugins#providers) 정확한 런타임 및 SVG를 위해
규칙.
