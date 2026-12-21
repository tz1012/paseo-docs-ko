---
title: Providers & events
description: Discover providers, models, modes, and controls, configure agent sessions, and subscribe to live status, timeline, workspace, and catalog updates.
nav: Providers & events
order: 342
category: Automate
---

# 제공업체 및 이벤트

모든 에이전트 구성은 데몬 카탈로그에서 공급자와 모델을 선택하고, 소유한 구독을 통해 두 번째 상태 모델을 유지하지 않고도 실시간 상태, 타임라인, 백그라운드 작업, 작업 영역 및 카탈로그 업데이트를 따를 수 있습니다.

## 세션 구성

모든 에이전트 구성에는 공급자와 모델의 이름이 모두 지정됩니다. `provider/model` 형식. 첫 번째 `/` 모델과 공급자를 구분하며 모델 ID에는 추가 슬래시가 포함될 수 있습니다.

```ts
const agent = await client.agents.create({
  config: {
    provider: "codex/gpt-5.5",
    modeId: "full-access",
    thinkingOptionId: "high",
    options: {
      web_search: "disabled",
    },
  },
  cwd: process.cwd(),
  prompt: "Implement the accepted plan and run focused tests.",
});
```

| 필드              | 의미                                                                           |
| ------------------ | --------------------------------------------------------------------------------- |
| `provider`         | 필수 `provider/model` 선택.                                              |
| `modeId`           | 공급자 작동 또는 권한 모드.                                            |
| `thinkingOptionId` | 공급자 추론 수준.                                                         |
| `options`          | 공급자 기본 설정 및 컨트롤에 대한 값 `providers.listControls()`. |
| `systemPrompt`     | 추가 시스템 또는 개발자 지침.                                      |
| `mcpServers`       | 세션 범위 MCP 서버.                                                       |
| `toolPolicy`       | 사전 승인된 도구 및 무인 대체 규칙.                                  |

참조 [제공업체 옵션](/docs/reference/sdk#provider-options) 공급자별로 허용되는 샌드박스 및 권한 설정 [도구 정책](/docs/reference/sdk#tool-policy) 사전 승인 및 무인 실행을 위해. `featureValues` 더 이상 사용되지 않는 별칭으로 계속 지원됩니다. `options`.

## 설치된 공급자 및 모델 검색

```ts
const snapshot = await client.providers.waitForReady({
  cwd: process.cwd(),
  timeoutMs: 60_000,
});

for (const entry of snapshot.entries) {
  if (entry.status !== "ready") continue;

  for (const model of entry.models ?? []) {
    console.log(`${entry.provider}/${model.id}`);
  }
}
```

각 항목은 다음과 같이 끝납니다. `ready`, `unavailable`, or `error`. `snapshot()` 즉시 반환되며 다음을 포함할 수 있습니다. `loading` 항목.

하드코딩하지 않으려면 검색된 기본 모델을 선택하세요.

```ts
const snapshot = await client.providers.waitForReady({ cwd: process.cwd() });
const entry = snapshot.entries.find((candidate) => candidate.status === "ready");
const model = entry?.models?.find((candidate) => candidate.isDefault) ?? entry?.models?.[0];

if (!entry || !model) throw new Error("No provider model is ready");

const agent = await client.agents.create({
  config: {
    provider: `${entry.provider}/${model.id}`,
  },
  cwd: process.cwd(),
  prompt: "Summarize this repository.",
});
```

## 모드, 사고 수준 및 제어 방법을 알아보세요.

사용 `listModels()`, `listModes()`, 그리고 `listControls(draftConfig)` 특정 디렉터리 및 초안 구성에 대해 공급자가 허용하는 내용을 알아보려면 다음을 수행하세요.

```ts
const models = await client.providers.listModels("codex", { cwd: process.cwd() });
const modes = await client.providers.listModes("codex", { cwd: process.cwd() });

const selectedModel = models.models[0]?.id;
const selectedMode = modes.modes[0]?.id;
if (!selectedModel) throw new Error("No Codex model is available");

const { controls, options } = await client.providers.listControls({
  provider: `codex/${selectedModel}`,
  cwd: process.cwd(),
  modeId: selectedMode,
});
```

`providers.listControls(draftConfig)` 초안 에이전트가 표시할 옵션 제어와 효과적인 옵션을 반환합니다. `options` 그것은 다음과 같이 실행되고 해결될 것입니다. `config.json` 기본값과 초안 `providerOptions`. `listFeatures()` 더 이상 사용되지 않습니다. `listControls()`.

설치된 공급자, 모드, 사고 옵션 및 구성된 모델이 호스트마다 다르기 때문에 항상 데몬에서 반환된 ID를 사용하십시오. 참조 [`client.providers`](/docs/reference/sdk#clientproviders) 전체 공급자 API의 경우.

사용할 수 없는 공급자의 문제를 해결하려면 해당 진단 보고서를 요청하세요.

```ts
const result = await client.providers.diagnostic("codex");
console.error(result.diagnostic);
```

호스트 수준 프로필, 바이너리, 자격 증명 및 사용자 지정 공급자는 다음에서 구성됩니다. [맞춤 제공업체](/docs/providers/custom).

## 실시간 업데이트 구독

소유한 구독을 사용하여 스냅샷을 가져오고 변경 사항을 추적하세요. 가능 데몬에서는 연결, 일반 읽기 및 로컬 디렉터리 수신기가 관찰을 시작하지 않습니다. 필터가 다른 관찰과 일치하는 경우에도 각 관찰은 새로운 서버 발급 ID를 얻습니다.

## 한 에이전트의 상태를 추적합니다.

```ts
const directory = await client.agents.list({
  filter: { includeArchived: false },
  subscribe: {},
});

directory.subscription.subscribe({
  snapshot({ entries }) {
    const entry = entries.find(({ agent }) => agent.id === agentId);
    console.log(entry?.agent.status);
  },
  update(message) {
    if (message.type !== "agent_update") return;
    const update = message.payload;
    if (update.kind === "upsert" && update.agent.id === agentId) {
      console.log(update.agent.status);
    } else if (update.kind === "remove" && update.agentId === agentId) {
      console.log("Agent removed from this directory");
    }
  },
});

// When this view closes:
await directory.subscription.release();
```

`list({ subscribe: {} })` 스냅샷을 반환하고, `subscriptionId`, 그리고 `subscription`. 생략 `subscribe` 스냅샷만 반환합니다. 구독 ID를 제공하지 마세요. 구독은 업데이트 전에 스냅샷을 전달하고 다시 연결한 후 새 ID와 스냅샷을 받습니다. 이를 해제하면 다른 관찰과 기본 에이전트는 그대로 유지됩니다.

`client.agents.subscribe()` 및 에이전트 핸들 `subscribe()` 해당 API 인스턴스가 소유한 관찰에 로컬 리스너를 추가합니다. 그들은 데이터를 요청하지 않습니다. 필터링된 여러 보기에 별도의 업데이트가 필요한 경우 반환된 구독의 콜백을 사용하세요.

## 에이전트의 백그라운드 작업을 따르세요.

백그라운드 작업은 도구 호출이 반환된 후 에이전트가 계속 실행되는 작업입니다. `run_in_background`, a `Monitor` 감시 또는 하위 에이전트가 아닌 다른 작업입니다. 하위 에이전트 및 워크플로는 에이전트의 하위 에이전트에 유지됩니다.

```ts
const agent = client.agents.ref(agentId);

const unsubscribe = agent.backgroundWork.subscribe((items) => render(items));

// When this view closes:
unsubscribe();
```

`subscribe()` 구독이 설정되면 현재 목록으로 리스너를 호출하고, 다시 연결할 때마다 다시 호출한 다음, 변경될 때마다 전체 목록으로 리스너를 호출합니다. 사용 `list()` 일회성 읽기를 위해. 각 항목에는 `id`, `kind` (`"shell"`, `"monitor"`, or `"other"`; 알 수 없는 값을 다음과 같이 처리합니다. `"other"`), `description` (or `null`), 선택사항 `command`, 그리고 `startedAt`, Paseo가 처음 관찰한 시간입니다. 인벤토리는 현재 공급자 세션으로 범위가 지정되며 지속되지 않습니다. 런타임이 손실되면 이전 항목이 삭제됩니다. 사용할 수 없는 인벤토리는 빈 목록이 아닌 오류로 보고됩니다.

패스 `subscribe(listener, { onError })` 설정을 수신하거나 오류를 나열합니다. 설정이 실패한 후 새 구독을 만듭니다. 목록이 실패하면 다음에 다시 연결할 때 목록을 다시 읽습니다. 없이 `onError`, 오류가 기록됩니다.

`list()` 거부하고 `subscribe()` 호스트가 광고하지 않을 때 발생합니다. `features.agentBackgroundWork`; 사용자에게 호스트를 업데이트하도록 요청합니다. 다음이 포함된 항목의 경우 `canStop`, 전화 `backgroundWork.stop(item)` 공급자 확인을 기다리십시오. 정지하려면 다음이 필요합니다. `features.agentBackgroundWorkStop`.

## 타임라인 이벤트 팔로우

```ts
let entries = (await agent.timeline.refetch()).entries;

const unsubscribe = agent.timeline.subscribe((update) => {
  const { event } = update;
  if (event.type === "subscription_restored") {
    // Live delivery has resumed. Choose whether to fetch missed history.
    console.log("Reconnected; events may have been missed");
    return;
  }
  if (event.type === "error") {
    console.error("Timeline observation stopped:", event.error);
    return;
  }
  if (event.type === "replacement") {
    // Previously fetched history belongs to an old epoch. Fetch the page your UI needs.
    void agent.timeline.refetch().then((page) => console.log(page.entries));
    return;
  }
  if (event.type === "rewind") {
    // Entries that started in [retireFromSeq, seq) left the conversation. Later ones stay.
    entries = entries.filter(
      (entry) => entry.seqStart < event.retireFromSeq || entry.seqStart >= event.seq,
    );
    return;
  }
  if (event.type === "timeline" && event.item.type === "assistant_message") {
    process.stdout.write(event.item.text);
  }

  if (event.type === "turn_completed") {
    console.log("\nTurn completed");
  }
});
```

기다리다 `unsubscribe.ready` 관찰해야 할 이벤트가 있는 작업을 시작하기 전에. 초기 라이브 구독(브로드캐스트 전용 호스트의 로컬 수신기 연결)을 기다립니다. 초기 기록은 별도입니다. [읽다](#fetch-timeline-history). 전화 `unsubscribe()` 수요를 방출하거나 기다리기 위해 `unsubscribe.release()` 분해를 위해.

다시 연결한 후 동일한 핸들이 수신됩니다. `{ agentId, subscriptionId, event: { type: "subscription_restored" } }` 후속 라이브 업데이트 전에. 멤버십 승인 후 로컬 SDK 알림입니다(브로드캐스트 전용 호스트의 로컬 첨부). 구독은 새로운 ID를 얻습니다. 자동으로 기록을 가져오지 않으며 놓친 이벤트는 재생되지 않습니다.

소비자를 위한 복구 선택: 라이브 계속, 최근 페이지 요청 또는 전화 `timeline.refetch({ direction: "after", cursor: { epoch, seq } })` 저장된 위치를 사용합니다. 읽기가 보류되는 동안 실시간 전달이 계속되므로 해당 이벤트를 에포크 및 순서별로 반환된 페이지로 버퍼링하거나 조정하십시오. 팔로우 `hasNewer` 그리고 `endCursor` 필요할 때 추가 페이지를 읽으십시오. 라이브 `replacement` 이전 시대를 무효화합니다. 라이브 `rewind` 시대를 유지하고 해당 항목을 제거합니다. `seqStart` 적어도 `retireFromSeq` 그리고 아래 `seq`; 항목의 항목 `seq` 되감기 대화에 속합니다. 실패한 명시적 기록 읽기는 해당 읽기를 거부하고 실시간 구독을 활성 상태로 유지합니다.

구독 설정 실패로 인해 전달 `{ agentId, event: { type: "error", error } }` 그리고 관찰을 공개합니다. 재시도할 준비가 되면 새 구독을 설정하세요. 구독을 해제하면 콜백이 중지되고 다시 연결한 후 복원되지 않습니다.

어시스턴트 메시지는 여러 개로 나누어 도착할 수 있습니다. 완전한 메시지가 필요할 때 텍스트를 연결하거나 `run()` 그리고 읽어보세요 `lastMessage` 최종 답변만 필요할 때.

턴 완료는 다음에서 비롯됩니다. `turn_completed`, `turn_failed`, or `turn_canceled`. 턴 완료를 추론하지 마십시오. `agent_update` 전환 `idle`. 참조 [타임라인 핸들](/docs/reference/sdk#timeline-handle) 모든 방법과 옵션에 대해.

## 타임라인 기록 가져오기

```ts
const page = await agent.timeline.refetch({
  direction: "before",
  limit: 100,
  projection: "projected",
});

for (const entry of page.entries) {
  console.log(entry.seqStart, entry.seqEnd, entry.item.type);
}
```

사용 `startCursor`, `endCursor`, `hasOlder`, 그리고 `hasNewer` 오프셋을 만들지 않고 결과에서 페이지로 이동합니다. 한 페이지에 담을 수 있는 `retirements`, 되감기 `seq` 그 안에 빠진다. 이미 보유하고 있는 항목에 페이지를 추가하는 경우 먼저 보유 중인 항목을 삭제하세요. `seqStart` 적어도 은퇴는 그거야 `retireFromSeq` 그리고 그 아래에는 `seq`. 귀하가 보유하고 있는 항목 `seq` 숙박중.

## 작업공간 업데이트 따르기

```ts
const directory = await client.workspaces.list({ subscribe: {} });
directory.subscription.subscribe({
  snapshot({ entries }) {
    console.log(entries);
  },
  update(message) {
    if (message.type === "workspace_update") console.log(message.payload);
  },
});

// When this view closes:
await directory.subscription.release();
```

## 공급자 카탈로그 변경 사항 따르기

```ts
const unsubscribe = client.providers.subscribe((update) => {
  const ready = update.entries.filter((entry) => entry.status === "ready");
  console.log(
    "Ready providers:",
    ready.map((entry) => entry.provider),
  );
});
console.log(await client.providers.snapshot());

// When this view closes:
unsubscribe();
```

공급자 및 프로젝트 `subscribe()` 통화는 자체 업데이트를 요청하고 구독 취소를 요구하는 릴리스를 요청합니다. 초기 프로젝트 캐시의 경우 기다리는 동안 버퍼 업데이트 `client.projects.list()`을 누른 다음 스냅샷 이후에 적용하세요.

전화 `client.close()` 애플리케이션에 더 이상 연결이 필요하지 않은 경우.

## 이전 데몬

기존 연결 및 레거시 전달 동작을 통해 이전 데몬에서도 동일한 방법이 작동합니다. 이전 디렉터리 구독은 서버 슬롯을 공유하므로 나중에 필터링된 관찰이 해당 슬롯의 필터를 대체합니다. 핸들은 로컬 ID와 별도의 콜백을 유지하지만 독립 서버 필터에는 업데이트된 데몬이 필요합니다. 핸들을 해제하면 콜백이 분리되지만 이전 데몬은 계속해서 브로드캐스트를 보낼 수 있습니다.

## 다음

- [에이전트 및 작업 영역](/docs/sdk/agents-and-workspaces): 작업 영역, 작업 트리, 백그라운드 실행, 하위 에이전트, 터미널 및 보관.
- [조리법](/docs/sdk/recipes): 문제 통합, 병렬 검토자, 상주 역할 및 안전한 정리를 수행합니다.
- [타입스크립트 SDK API](/docs/reference/sdk): 모든 네임스페이스 및 옵션에 대한 완전한 API 참조입니다.
