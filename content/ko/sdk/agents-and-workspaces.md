---
title: Agents & workspaces
description: Create, run, reuse, place, and archive agents, workspaces, and terminals with the TypeScript SDK.
nav: Agents & workspaces
order: 341
category: Automate
---

# 에이전트 및 작업공간

작업 공간은 에이전트, 터미널, 브라우저 및 파일에 Paseo 앱의 내구성 있는 홈을 제공하여 하나의 작업을 수행합니다. 에이전트 핸들은 안정적인 에이전트 ID를 보유하고 데몬 RPC를 노출하지 않고 차례를 관리합니다.

## 디렉토리 열기

```ts
const workspace = await client.workspaces.open("/Users/me/dev/storefront");

console.log(workspace.id);
console.log(workspace.directory);
```

`open()` 필요할 때 프로젝트를 생성하고 정확한 디렉토리에 대한 활성 작업 공간을 재사용합니다. 디렉터리가 관심 있는 ID일 때 사용하세요.

## 새로운 작업 공간 만들기

`create()` 다른 작업공간이 이미 해당 디렉토리를 사용하고 있는 경우에도 항상 새 작업공간을 생성합니다.

```ts
const workspace = await client.workspaces.create({
  source: {
    kind: "directory",
    path: "/Users/me/dev/storefront",
  },
  title: "Checkout issue 42",
});
```

동시 작업에 격리된 체크아웃이 필요한 경우 Paseo 소유 작업 트리를 만듭니다.

```ts
const workspace = await client.workspaces.create({
  source: {
    kind: "worktree",
    cwd: "/Users/me/dev/storefront",
    action: "branch-off",
    refName: "main",
    branchName: "fix/checkout-42",
  },
  title: "Checkout issue 42",
});
```

패스 `agent` 한 번의 호출로 작업공간과 첫 번째 에이전트를 생성합니다. 참조 [결합된 배경 작업 공간 예](#run-work-in-a-background-workspace). 작업공간 옵션에 대한 가시성을 설정하십시오. `agent.background` 거기에서는 거부됩니다.

합격할 수 있어요 `projectId` 이미 소스가 있는 경우 두 소스 모두에서. 데몬이 디렉터리에서 프로젝트를 찾거나 생성하기 때문에 대부분의 통합에서는 이를 생략해야 합니다.

패스 `background: true` 기본 검색에서 작업공간을 숨기려면 에이전트와 터미널은 일반 기록, 수명 주기 후크, 아카이브 동작 및 정확한 ID 액세스를 통해 내구성을 유지합니다. 앱 사이드바는 복제된 상태를 삭제하지 않고 **배경 표시**를 제공합니다.

`background` 생성 전용입니다. 생략하면 기본값은 `false`. 언제 `callerAgentId` 새 작업 영역을 만드는 에이전트를 식별하며 생략하면 발신자의 가시성이 상속됩니다. `true` 호출자 에이전트 또는 해당 작업공간이 배경인 경우. 명시적인 `false` or `true` 상속을 재정의합니다. 자체 작업공간을 생성하는 에이전트 생성이 적용됩니다. `background` 작업공간과 에이전트 모두에. 기존 작업 영역 내에서 하나의 에이전트를 숨기려면 다음을 참조하세요. [도우미를 백그라운드 에이전트로 실행](#run-a-helper-as-a-background-agent).

창조와 포괄적 발견에는 다음이 필요합니다. `features.backgroundWorkspaces`. 이전 호스트에서 클라이언트는 업데이트 호스트 메시지를 사용하여 호출을 거부합니다. 참조 [`client.workspaces`](/docs/reference/sdk#clientworkspaces) 모든 생성 옵션에 대해.

## 작업공간에서 에이전트 시작

핸들이 작업공간 ID와 해당 디렉터리를 모두 제공하도록 작업공간 핸들을 통해 에이전트를 만듭니다.

```ts
const agent = await workspace.agents.create({
  config: {
    provider: "claude/claude-sonnet-5",
  },
  prompt: "Review the checkout flow and propose one focused fix.",
  labels: { source: "checkout-review" },
});

const result = await agent.waitForFinish();
console.log(result.status, result.lastMessage);
```

일회성 에이전트의 경우 전화로 문의하실 수 있습니다. `client.agents.create()` 직접:

```ts
const agent = await client.agents.create({
  config: {
    provider: "claude/claude-sonnet-5",
  },
  cwd: "/Users/me/dev/storefront",
  prompt: "Map the checkout flow before changing anything.",
});
```

데몬은 여전히 프로젝트와 새로운 작업공간을 생성합니다. 읽기 `agent.workspaceId` 생성된 작업공간 ID가 필요한 경우.

사용 `config.options` 그리고 `config.toolPolicy` 샌드박싱 및 무인 권한 규칙을 구성합니다. 참조 [제공업체 옵션](/docs/reference/sdk#provider-options) 그리고 [도구 정책](/docs/reference/sdk#tool-policy).

## 후속 작업을 위해 세션을 활성 상태로 유지

나중에 프롬프트가 도착할 때 유휴 세션을 만듭니다.

```ts
const reviewer = await client.agents.create({
  config: {
    provider: "codex/gpt-5.5",
  },
  cwd: "/Users/me/dev/storefront",
  title: "Checkout reviewer",
});

const first = await reviewer.run("Review the current diff.");

if (first.status === "idle") {
  const second = await reviewer.run("Now focus on failure recovery.");
  console.log(second.lastMessage);
}
```

사용 `send()` 즉시 배송을 위해. 사용 `run()` 프로그램에 해당 턴의 결과가 필요할 때.

## 기존 에이전트 찾기 및 계속하기

세트 `labels` 생성할 때 필터링하세요. 데몬은 일치를 수행합니다.

```ts
const page = await client.agents.list({
  filter: { labels: { "issue-provider": "my-tracker" } },
});

for (const { agent } of page.entries) {
  console.log(agent.id, agent.title, agent.status);
}
```

이미 ID가 있는 에이전트 계속하기 `ref()`:

```ts
const agent = client.agents.ref("agent_01H8X...");

const result = await agent.run("Now write the fix.");
console.log(result.lastMessage);
```

`ref()` 데몬에 접속하지 않습니다. 전화 `refresh()` 먼저 에이전트가 아직 존재하는지 확인해야 할 때입니다. `refresh()` 반품 `null` 그렇지 않다면.

## 하위 에이전트 만들기

해당 작업 영역을 통해 하위 에이전트를 만듭니다. 핸들은 배치를 소유하므로 해당 디렉토리를 반복하지 않습니다.

```ts
if (!parent.workspaceId) throw new Error("Parent has no workspace");

const workspace = client.workspaces.ref(parent.workspaceId);
const child = await workspace.agents.create({
  config: {
    provider: "codex/gpt-5.5",
  },
  parent,
  title: "Implement checkout fix",
  prompt: "Implement the accepted checkout plan and run focused tests.",
});
```

`parent` 친자관계를 확립합니다. 상위를 연속적으로 보관하면 해당 하위 에이전트도 보관됩니다. 전화 `detach()` 먼저 하위 에이전트가 독립적으로 계속되어야 하는 경우입니다.

## 백그라운드 작업 공간에서 작업 실행

한 번의 호출로 백그라운드 작업 공간과 첫 번째 에이전트를 만듭니다. 넣어 `background` 작업공간 옵션 및 에이전트 구성에서 `agent`:

```ts
const cwd = "/Users/me/dev/storefront";
const workspace = await client.workspaces.create({
  source: { kind: "directory", path: cwd },
  background: true,
  agent: {
    cwd,
    config: { provider: "codex/gpt-5.5" },
    prompt: "Review the checkout flow.",
  },
});
```

호출은 작업 영역 핸들을 반환하고 제공된 프롬프트를 사용하여 첫 번째 에이전트를 시작합니다.

백그라운드 에이전트는 기록을 유지하고 데몬을 다시 시작해도 유지됩니다. 기본 검색에서는 이를 숨깁니다. 사용 `client.agents.list({ filter: { includeBackground: true } })` 그들을 포함합니다. Exact-ID 핸들은 정상적으로 작동합니다. 참조 [새로운 작업 공간 만들기](#create-a-fresh-workspace) 기본값 및 호출자 상속을 위해.

## 백그라운드 에이전트로 도우미 실행

패스 `background: true` 사용자가 열려 있을 수 있는 작업 공간에서 도우미를 실행합니다. 백그라운드 에이전트는 탭을 열지 않고 상위 에이전트의 하위 에이전트 트랙과 사이드바 상태를 벗어나며 알림을 발생시키지 않습니다. 기본 목록은 생략합니다.

```ts
const helper = await client.workspaces.ref(workspaceId).agents.create({
  config: { provider: "codex/gpt-5.5" },
  prompt: "Summarize the last turn in one line.",
  background: true,
});
const result = await helper.waitForFinish();
console.log(result.lastMessage);
await helper.archive();
```

백그라운드에서 생성된 에이전트 `parent` 통과하지 않으면 배경입니다 `background: false`. 다른 호스트의 상위는 이를 핸들로만 전달합니다. 주소만 기재하여 통과 `background` 명시적으로. 기존 작업공간이나 상위 작업공간 아래에 백그라운드 에이전트를 배치하려면 다음이 필요합니다. `features.backgroundAgents`. 이전 호스트에서 SDK는 다음을 발생시킵니다. `"Update the host to use background agents."` 보내기 전에.

## 구조화된 출력 요청

```ts
const schema = {
  type: "object",
  properties: {
    summary: { type: "string" },
    risk: { type: "string", enum: ["low", "medium", "high"] },
  },
  required: ["summary", "risk"],
  additionalProperties: false,
};

const agent = await client.agents.create({
  config: {
    provider: "codex/gpt-5.5",
  },
  cwd: "/Users/me/dev/storefront",
  outputSchema: schema,
  prompt: "Assess the release risk of the current diff.",
});

const result = await agent.waitForFinish();
if (result.status !== "idle" || !result.lastMessage) {
  throw new Error(result.error ?? "Agent returned no structured output");
}

const assessment = JSON.parse(result.lastMessage) as {
  summary: string;
  risk: "low" | "medium" | "high";
};
```

신뢰할 수 있는 입력으로 사용하기 전에 애플리케이션에서 구문 분석된 값을 검증하십시오.

## 에이전트 상태 및 명령 읽기

```ts
const agent = client.agents.ref("agent_01H8X...");
await agent.refresh();

if (agent.pendingPermissions?.length) {
  console.log(`Waiting on ${agent.pendingPermissions.length} permission request(s)`);
}
console.log(agent.lastUsage?.totalCostUsd, agent.runtimeInfo?.sessionId);
```

는 [에이전트 핸들](/docs/reference/sdk#agent-handle) 노출하다 `status`, `capabilities`, `availableModes`, `pendingPermissions`, `activeTurn`, `lastUsage`, `lastError`, `features`, `runtimeInfo`, `archivedAt`, `workspaceId`, 그리고 `cwd` 속성으로. 그들 모두는 핸들이 관찰한 마지막 스냅샷을 읽고 결코 가져오지 않습니다.

핸들 `ref()` 아무것도 관찰하지 않았으므로 모든 속성은 `null` 까지 `refresh()`, `run()`, `waitForFinish()`, 타임라인 다시 가져오기 또는 `subscribe()` 스냅샷을 제공합니다. 관찰된 스냅샷의 선택적 값은 다음과 같이 읽습니다. `null`. 사용 `current()` 전체 스냅샷이 필요하거나 해당 상태를 구별해야 하는 경우.

`subscribe()` 소유한 에이전트 디렉터리 관찰을 통해 제공되는 로컬 수신기입니다. 참조 [공급자 및 이벤트](/docs/sdk/providers-and-events#follow-one-agents-status) 전체 구독 계약의 경우:

```ts
const unsubscribe = agent.subscribe(() => {
  if (agent.status === "error") console.error(agent.lastError);
});
const directory = await client.agents.list({ subscribe: {} });

// When this view closes:
unsubscribe();
await directory.subscription.release();
```

실행 중인 세션이 로드한 명령과 기술을 검사하려면 다음을 호출하세요. `agent.commands()`:

```ts
const { commands, error } = await agent.commands();
if (error) throw new Error(error);

const skills = commands.filter((command) => command.kind === "skill");
```

결과는 디렉터리 검색이 아닌 실행 중인 세션에서 나오므로 디스크에는 나타나지 않는 공급자에 내장된 명령과 기술이 포함됩니다. `kind` 공급자의 자체 분류이며 선택 사항입니다. 실종자를 치료하다 `kind` 가정하기보다는 분류되지 않은 것으로 `"command"`. 목록을 생성할 수 없는 제공자는 다음과 같이 보고합니다. `error` 빈 값을 반환합니다. `commands` 거부하지 않고 배열합니다.

## 작업 공간에서 터미널 시작

```ts
const terminal = await workspace.terminals.create({ name: "Development" });
terminal.write("echo ready");
terminal.sendKeys(["Enter"]);

const { lines } = await terminal.capture();
const { entries } = await workspace.terminals.list();
await terminal.kill();
```

두 작업 공간이 디렉터리를 공유할 수 있습니다. 작업 공간 핸들은 터미널을 별도로 유지하는 ID를 제공합니다. 이미 가지고 있는 ID를 사용하려면 전화하세요. `client.workspaces.ref(workspaceId).terminals.create()`.

참조 [`client.terminals`](/docs/reference/sdk#clientterminals) 명령 인수, 작업 디렉터리 재정의, 입력 및 캡처 옵션의 경우.

## 작업공간 나열

```ts
let cursor: string | undefined;

do {
  const page = await client.workspaces.list({
    filter: { query: "storefront" },
    page: { limit: 50, cursor },
  });

  for (const workspace of page.entries) {
    console.log(workspace.id, workspace.name, workspace.status);
  }

  cursor = page.pageInfo.nextCursor ?? undefined;
} while (cursor);
```

백그라운드 작업 공간은 다음을 제외하고는 제외됩니다. `filter.includeBackground` is `true`. 사용 `client.workspaces.list({ filter: { includeBackground: true } })` or `client.agents.list({ filter: { includeBackground: true } })`. 작업공간 및 에이전트 스냅샷은 다음과 같습니다. `background`. 에이전트 또는 해당 작업공간이 배경이면 에이전트가 숨겨집니다.

## 핸들 새로 고침 및 보관

```ts
const workspace = client.workspaces.ref(savedWorkspaceId);
const snapshot = await workspace.refresh();

if (snapshot) {
  const result = await workspace.archive();
  for (const warning of result.warnings ?? []) {
    console.log(warning.message);
  }
}
```

작업 공간을 아카이브하기 전에 Paseo는 에이전트 실행, 제거할 작업 트리의 커밋되지 않은 변경 사항, Paseo가 생성한 폴더의 파일, 플러그인의 경고 등 아카이브가 잃을 작업을 확인합니다. 모든 경고는 아카이브를 차단하며 아무 것도 변경되지 않습니다. `archivedAt` 그렇다면 `null` 그리고 `warnings` 발견된 내용을 나열합니다. 각 경고에는 `message` 작성된 대로 표시하려면 선택 사항입니다. `code`, 그리고 `plugin: { id, name }` 플러그인이 이를 보고했을 때.

어쨌든 보관처리하려면 다음을 통과하세요. `{ force: true }`. Paseo는 플러그인 검사를 포함한 검사를 건너뛰고 경고한 내용을 삭제합니다. 사용자가 동의했거나 통합이 작업을 생성한 경우에만 강제 적용:

```ts
await workspace.archive({ force: true });
```

작업공간 아카이브는 에이전트 아카이브와 별개입니다. 통합이 해당 수명 주기를 소유하는 경우 명시적으로 에이전트를 보관하고 하위 에이전트를 분리합니다.

```ts
await agent.archive(); // Soft-deletes the agent and closes its runtime.
await child.detach(); // Keeps the subagent alive but removes its parent relationship.
```

SDK 연결을 닫아도 에이전트는 보관되지 않습니다. 임시 에이전트를 명시적으로 보관하십시오(가능한 경우). `finally`. 참조 [조리법](/docs/sdk/recipes) 정리 및 상주 에이전트 패턴 [타입스크립트 SDK API](/docs/reference/sdk) 완전한 참조를 위해.
