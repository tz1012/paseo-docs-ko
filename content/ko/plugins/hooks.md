---
title: Plugin hooks
description: Register hooks to change requests or observe agent and workspace operations.
nav: Hooks
order: 49
category: Reference
---

# 플러그인 훅

`index.server.ts`에서 `server.addHook(name, handler)`를 사용합니다. 훅은 앱이 연결되어 있지 않아도 플러그인이 활성화된 동안 실행됩니다. `addHook`은 Paseo 0.14부터 사용할 수 있습니다. `requirements.paseo`를 빌드 대상으로 삼는 릴리스로 설정하세요.

```ts
import type { PluginServerContext } from "@getpaseo/plugin/server";

export default function contribute(server: PluginServerContext) {
  const remove = server.addHook("agent.open.before", async ({ request }) => ({
    ...request,
    env: { ...request.env, REGION: "eu" },
  }));
  return remove;
}
```

## 이름과 실행 시점

이름은 `subject.operation.position` 형식을 따릅니다. 주체, 작업, `before` 또는 `after`가 차례로 옵니다. 이름은 수명 주기의 위치를 식별합니다. Paseo가 기다리는지는 아래 표에 나온 훅별 속성입니다. `workspace`는 모든 작업공간을, `worktree`는 Git 작업 트리만 포함합니다. `terminal`은 Paseo가 작업공간에서 시작하는 모든 터미널을, `command`는 작업 트리 설정 및 정리 명령을 포함합니다.

- 대기 훅은 Paseo가 계속 진행하기 전에 끝납니다. 예외를 던지거나, 유효하지 않은 데이터를 반환하거나, 30초를 초과하면 작업이 `Plugin <id> <hook> failed: …` 오류로 실패합니다. 요청 변경 훅은 `{ request }`를 받고 완전한 대체 요청 또는 `undefined`를 반환할 수 있습니다.
- [`workspace.archive.before`](#workspacearchivebefore)는 예외입니다. 요청을 변경하는 대신 경고를 보고하며, 이 훅에서 발생한 실패도 보관 작업을 실패시키지 않고 경고로 처리됩니다.
- 알림은 이벤트 객체를 받고 `Promise<void>`를 반환합니다. Paseo는 기다리지 않습니다. 오류는 플러그인에 기록되고 작업은 계속됩니다. `agent.turn.before`와 `agent.permission.before`는 턴이 시작되거나 권한 요청이 대기 상태가 될 때 발생하는 알림입니다.

모든 핸들러는 비동기여야 합니다. 턴 완료에는 성공, 실패, 취소가 포함되므로 `outcome`을 확인하세요. 권한 완료에는 모든 해결 방식이 포함되므로 `resolution`을 확인하세요.

에이전트 생성은 한 번만 일어나며 `agent.create.before`는 저장되는 구성을 변경합니다. 열기는 공급자 프로세스를 시작합니다. 첫 실행, 데몬 재시작 후 재개, 기록 읽기, 외부 세션 가져오기 또는 다시 로드할 때 발생합니다. `agent.open.before`는 매번 실행 시에만 쓰이는 환경, 지침, 도구, MCP 서버 및 실행 래퍼를 제공합니다. 생성하면 에이전트가 열리지만, 기존 에이전트를 여는 것은 에이전트를 생성하지 않습니다. 닫기는 실행 중인 인스턴스를 종료합니다. 앱에서 탭을 여는 것은 별도의 작업입니다.

`worktree.create.after`는 작업공간이 등록되기 전에 실행됩니다. 이 훅은 `workspace.create.after`보다 먼저 실행되며, 둘 다 첫 에이전트의 `agent.create.before` / `agent.open.before`보다 먼저 실행됩니다.

### 대기 훅에서 일찍 반환하기

작업이 즉시 계속되어야 한다면 분리된 작업을 시작하고 반환하세요.

```ts
server.addHook("worktree.create.after", async ({ worktree }) => {
  void warmCaches(worktree.path);
});
```

Paseo에는 반환된 프로미스만 보이므로 분리된 작업에는 오류 보고도, 취소 `signal`도 없습니다.

## 훅

| 훅                         | 대기   | payload                                                | 핸들러가 변경할 수 있는 항목                                             |
| -------------------------- | ------ | ------------------------------------------------------ | ------------------------------------------------------------------------ |
| `workspace.create.before`  | 예     | `{ request }`                                          | 전체 생성 요청                                                           |
| `workspace.create.after`   | 아니요 | `{ workspace }`                                        |                                                                          |
| `workspace.archive.before` | 예     | `{ workspace }`                                        | 변경 없음. 강제하지 않은 보관을 막으려면 `{ warnings }`를 반환           |
| `workspace.archive.after`  | 아니요 | `{ workspace }`                                        |                                                                          |
| `worktree.create.before`   | 예     | `{ request }`                                          | 생성 옵션과 대상                                                         |
| `worktree.create.after`    | 예     | `{ worktree }`                                         | 작업 트리의 파일. 생성 중단은 예외를 던짐                                |
| `agent.create.before`      | 예     | `{ request: { config, env?, metadata, workspaceId } }` | `cwd`를 제외한 저장 구성, `env`, `metadata`                              |
| `agent.create.after`       | 아니요 | `{ agent }`                                            |                                                                          |
| `agent.open.before`        | 예     | `{ request }`                                          | 실행 시에만 쓰이는 `env`, `appendSystemPrompt`, `tools`, `mcpServers`, `wrap` |
| `agent.close.after`        | 아니요 | `{ agent }`                                            |                                                                          |
| `agent.archive.after`      | 아니요 | `{ agent, archivedAt }`                                |                                                                          |
| `agent.turn.before`        | 아니요 | `{ agent, turnId }`                                    |                                                                          |
| `agent.turn.after`         | 아니요 | `{ agent, turnId, outcome }`                           |                                                                          |
| `agent.permission.before`  | 아니요 | `{ agent, request }`                                   |                                                                          |
| `agent.permission.after`   | 아니요 | `{ agent, requestId, resolution }`                     |                                                                          |
| `terminal.create.before`   | 예     | `{ request }`                                          | `env`, `wrap`. 거부하려면 예외를 던짐                                    |
| `command.run.before`       | 예     | `{ request }`                                          | `env`, `wrap`. 거부하려면 예외를 던짐                                    |

## 공유 payload

```ts
interface PluginHookAgent {
  id: string;
  workspaceId: string | null;
  parentAgentId: string | null;
  provider: string;
  cwd: string;
  title: string | null;
  readonly background: boolean;
  metadata: Record<string, JsonValue>;
}

interface PluginHookWorkspace {
  id: string;
  projectId: string | null;
  cwd: string;
  name: string | null;
  archivedAt: string | null;
  readonly untrusted: boolean;
  metadata: Record<string, JsonValue>;
}

type PluginTurnOutcome =
  | { kind: "completed" }
  | { kind: "failed"; error: { message: string; code?: string } }
  | { kind: "canceled"; reason: string };
```

| 필드         | 형태 / 의미                                                                                                 |
| ------------ | ----------------------------------------------------------------------------------------------------------- |
| `background` | [백그라운드 에이전트](#background-agents)이면 `true`                                                       |
| `untrusted`  | 작업공간 또는 작업 트리가 포크 변경 요청 같은 신뢰할 수 없는 소스에서 왔으면 `true`                         |
| `turnId`     | 공급자가 보고한 `string` 또는 `null`. 재개된 세션 전체에서 고유함                                         |
| `timeline`   | 사용 중단됨. 항상 `[]`이며 기록은 SDK로 가져옴                                                             |
| `request`    | SDK `AgentPermissionRequest`. `kind`는 `tool`, `plan`, `question`, `mode` 또는 `other`                     |
| `resolution` | SDK `AgentPermissionResponse`                                                                               |
| `archivedAt` | 타임스탬프 문자열                                                                                           |

## 메타데이터

에이전트와 작업공간은 플러그인 데이터를 위한 `metadata` 레코드를 갖습니다. 키는 문자열이고 값은 모든
JSON 값이 될 수 있으며, Paseo는 키를 해석하지 않고 레코드를 저장합니다. 플러그인끼리 충돌하지 않도록
키 앞에 플러그인 ID를 붙이세요. 필터링과 태그에는 문자열 레이블을 유지하고, 구조화된 데이터에는
메타데이터를 사용하세요.

에이전트나 작업공간을 만들 때 메타데이터를 설정하거나 나중에 변경할 수 있습니다. `null`은 키를
삭제하고 그 밖의 값은 해당 키의 전체 값을 대체합니다.

```ts
const agent = await paseo.agents.create({
  config: { provider: "codex/gpt-5.5" },
  cwd: "/projects/shop",
  metadata: { "linear.issue": { id: "ENG-123" } },
});

agent.metadata; // { "linear.issue": { id: "ENG-123" } }
await agent.setMetadata({ "linear.issue": null });
await paseo.workspaces.ref(workspaceId).setMetadata({ "linear.issue": { id: "ENG-123" } });
```

메타데이터는 데몬을 재시작해도 유지됩니다. 모든 훅 payload에 메타데이터가 포함됩니다.
`workspace.create.before`와 `agent.create.before`는 호출자가 보낸 메타데이터를 받고, `after` 훅과
`agent.open.before`는 저장된 메타데이터를 받습니다. 메타데이터를 지원하기 전 버전의 호스트에서
이 호출을 사용하면 "Update the host to use metadata." 오류가 발생합니다.

## 실행 래퍼 {#launch-wraps}

`agent.open.before`, `terminal.create.before`, `command.run.before`는 `PluginLaunchWrap`인 `wrap: [executable, ...args]`를 반환할 수 있습니다. 그러면 Paseo는 샌드박스 안에서 실행하는 다음 예처럼 프로세스를 `[...wrap, command, ...args]`로 시작합니다.

```ts
import type { PluginLaunchWrap } from "@getpaseo/plugin/server";

const sandbox: PluginLaunchWrap = ["/usr/local/bin/sandbox-run", "--profile", "agent"];
```

- 실행 파일은 데몬 호스트의 절대 경로여야 합니다. Paseo는 셸 없이 실행합니다. 단, Windows `.cmd`와 `.bat` 실행기는 cmd.exe를 거칩니다. 각 요소는 하나의 인수로 유지됩니다.
- 래퍼를 처음 반환한 훅이 래퍼를 선택합니다. 같은 플러그인이나 그 뒤의 플러그인에 있는 훅은 `wrap`을 생략하거나 같은 값을 반환할 수 있습니다. 다른 값을 반환하면 작업이 실패합니다.
- 래퍼는 저장되지 않습니다. 실행할 때마다 훅에 다시 요청합니다.
- `wrap`을 지원하지 않는 이전 호스트는 이 필드를 거부하므로 래퍼 없이 실행되는 대신 작업이 실패합니다.
- 래퍼 플러그인이 시작 실패와 런타임 충돌 시 안전하게 차단되도록 하려면 **설정 → 플러그인**에서 [필수](/docs/plugins/reference#required-plugins)로 표시하거나 `paseo plugin require <id>`를 사용하세요.

아래의 각 훅 섹션은 해당 래퍼가 무엇을 포함하는지 설명합니다.

## workspace.create.before

`source`, 선택적 `title`, 선택적 `metadata`, `firstAgentContext`가 있는 `{ request }`를 받습니다. 명시적 생성 요청 전체를 대체할 수 있습니다. 예외, 유효하지 않은 결과 또는 시간 초과는 생성을 실패시킵니다. 기존 작업공간과 디렉터리 조회/가져오기는 영향을 받지 않습니다.

### 작업공간 격리 선택하기

```ts
server.addHook("workspace.create.before", async ({ request }) => {
  if (request.source.kind !== "directory") {
    return request;
  }

  return {
    ...request,
    source: {
      kind: "worktree",
      cwd: request.source.path,
      action: "branch-off",
    },
  };
});
```

**결과:** 명시적 디렉터리 생성 요청이 작업 트리 요청이 됩니다. 기존 작업공간과
디렉터리 조회/가져오기 작업은 영향을 받지 않습니다.

## workspace.create.after

작업공간 레코드가 생성되고 디렉터리를 사용할 수 있게 된 뒤 발생합니다. `{ workspace }`를 받습니다.

```ts
server.addHook("workspace.create.after", async ({ workspace }) => {
  console.log(workspace);
});
```

## workspace.archive.before {#workspacearchivebefore}

라이브 미리보기나 저장하지 않은 내보내기처럼, 작업공간을 보관하면 사라지거나 중단되고 복원으로 되돌릴 수 없는 항목을 보고합니다. `{ workspace }`를 받습니다. `{ warnings }` 또는 `undefined`를 반환하세요.

```ts
import type { PluginArchiveWarning } from "@getpaseo/plugin/server";

server.addHook("workspace.archive.before", async ({ workspace }, { signal }) => {
  const preview = await findPreview(workspace.cwd, { signal });
  if (!preview) return;
  const warning: PluginArchiveWarning = {
    code: "preview.live",
    message: `Preview ${preview.url} is live and will be shut down.`,
  };
  return { warnings: [warning] };
});
```

경고가 하나라도 있으면 보관이 차단되고 아무것도 변경되지 않습니다. 사용자는 각 `message`를 플러그인 이름 옆에서 작성된 그대로 보고, 그래도 보관할지 선택합니다. `code`는 플러그인이 정하는 선택적 ID이며 Paseo는 읽지 않습니다.

- **실행 시점.** 앱, CLI, MCP, 일정, 자동 보관 및 SDK에서 강제하지 않은 보관을 수행하기 전과 클라이언트가 경고를 먼저 표시하려고 보관을 미리 확인할 때 실행됩니다. 미리보기는 이후 보관 없이 훅만 호출하며, 차단된 보관도 마찬가지입니다. `workspace.archive.after`는 실제로 보관될 때만 발생합니다.
- **아무것도 변경하지 마세요.** 미리보기와 실제 보관의 payload가 같으므로 핸들러는 둘을 구분할 수 없습니다. 정리는 `workspace.archive.after`에서 수행하세요.
- **강제 실행은 훅을 건너뜁니다.** 사용자가 그래도 보관하면(`force: true`) Paseo는 이 훅을 호출하지 않습니다.
- **플러그인은 병렬로 실행됩니다.** 각 플러그인에는 30초가 주어집니다. 보관이 취소되거나 제한 시간을 넘으면 Paseo가 `signal`을 중단합니다.
- **실패는 경고가 됩니다.** 예외, 유효하지 않은 결과 또는 시간 초과는 플러그인 이름이 포함된 `check_failed` 경고가 되므로 사용자가 강제로 실행할 때까지 보관이 계속 차단됩니다. 다른 대기 훅은 작업을 실패시킵니다. 손상된 플러그인이 보관을 지연시킬 수는 있지만 막을 수는 없습니다.

## workspace.archive.after

보관 상태가 저장된 뒤 발생합니다. `{ workspace }`를 받으며 작업 트리 정리는 아직 대기 중일 수 있습니다.

```ts
server.addHook("workspace.archive.after", async ({ workspace }) => {
  console.log(workspace);
});
```

## worktree.create.before {#worktreecreatebefore}

새 작업 트리의 위치와 생성 옵션을 선택합니다. 앱, CLI, MCP 및 에이전트 생성에서 작업 트리를 만들 때 Paseo는 `git worktree add` 전에 이 훅을 기다립니다. `{ request }`를 받습니다. 완전한 대체 요청을 반환하거나 그대로 유지하려면 `undefined`를 반환하세요. 예외, 유효하지 않은 반환 데이터 또는 30초 시간 초과는 오류에 플러그인과 훅 이름을 포함하여 생성을 중단합니다.

```ts
import { basename, dirname, join } from "node:path";

server.addHook("worktree.create.before", async ({ request }) => ({
  ...request,
  path: join(
    dirname(request.sourceCheckout),
    `${basename(request.sourceCheckout)}.${request.branch.replaceAll("/", "-")}`,
  ),
}));
```

소스가 `/home/me/src/paseo`이고 브랜치가 `feature/x`이면 `/home/me/src/paseo.feature-x`를 생성합니다. 전체 [worktree-placement 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/worktree-placement)를 참고하세요.

| 요청 필드                                 | 의미                                                                                                                                              |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `kind`                                    | `branch-off`, `checkout-branch`, `checkout-change-request` 또는 `checkout-github-pr`                                                              |
| `branch`                                  | 요청한 로컬 브랜치 이름                                                                                                                           |
| `baseRef`                                 | branch-off의 시작 ref, 변경 요청의 비교 기준. `checkout-branch`에는 없음. ref에서 분기하려면 `kind: "branch-off"`를 반환                         |
| `slug`                                    | 정규화된 작업 트리 이름                                                                                                                           |
| `path`                                    | 절대 대상 경로. 처음에는 기존 경로의 접미사를 해결한 기본 위치                                                                                    |
| `repoRoot`                                | 읽기 전용 기본 저장소 루트                                                                                                                        |
| `sourceCheckout`                          | 다른 작업 트리에서 생성을 시작한 경우까지 포함하는 읽기 전용 소스 체크아웃 루트                                                                   |
| `forge`, `changeRequestNumber`, `headRef` | 변경 요청 체크아웃 식별 정보. GitHub 레거시 체크아웃은 `forge`와 `changeRequestNumber` 대신 `githubPrNumber`를 사용                                |
| `headRepositoryOwner`, `headRepository`   | 선택적 소스 저장소 정보. `headRepository`는 변경 요청 체크아웃에만 있음                                                                           |
| `checkoutRefs`                            | 선택적 fetch 소스: `{ remoteName?: string, remoteRef: string }[]`                                                                                 |
| `pushRemoteUrl`, `trackOriginHead`        | 선택적 push 대상과 추적 정책                                                                                                                      |

`path`가 반환되면 `slug`는 branch-off 이름 지정에만 사용됩니다. CLI는 경로의 basename으로 작업 트리를 찾습니다.

`repoRoot`와 `sourceCheckout`을 제외한 모든 필드를 변환할 수 있습니다. 선택한 `kind`에 필요한 모든 정보를 반환하세요. Paseo는 이 훅 뒤에 Git 소스 계획을 해석하므로 핸들러는 ref를 가져오기 전에 브랜치와 기준을 바꿀 수 있고, 이후에도 Git이 고유한 최종 브랜치 이름을 선택할 수 있습니다.

Paseo는 심볼릭 링크로 된 상위 경로를 해석하고 반환된 경로를 검증합니다. 경로는 절대 경로여야 하고 존재해서는 안 되며, 파일 시스템 루트, 홈 디렉터리, 저장소 루트, `.git` 디렉터리 내부 또는 저장소의 상위 디렉터리여서는 안 됩니다. 대상이 이미 존재하면 생성이 실패합니다. Paseo는 플러그인이 선택한 경로에 접미사를 추가하지 않습니다. 플러그인은 디렉터리 생성을 Paseo에 맡겨야 합니다.

주문: `worktree.create.before` → 작업 트리 관리자 `create`(또는 `git worktree add`) → `worktree.create.after` → 작업공간 등록. `git worktree add`, 제거, 복원을 Worktrunk와 같은 외부 도구에 위임하려면 `worktree.create.before` 내부에 디렉터리를 만드는 대신 `server.registerWorktreeManager()`으로 [작업 트리 관리자](/docs/plugins/reference#worktree-managers)를 등록하세요. 누락된 작업 트리를 복원하면 생성 후크를 실행하지 않고 기록된 경로에 다시 생성되며, 소유 관리자의 선택적 `restore` 처리기가 있는 경우 이에 위임됩니다.

## worktree.create.after

Paseo는 새 Git 작업 트리가 생긴 뒤 작업공간 등록, 설정, 터미널 또는 에이전트보다 먼저 이 훅을 기다립니다. 절대 작업 트리 경로, 브랜치 이름, 소스 체크아웃 디렉터리와 작업 트리가 포크 변경 요청 같은 신뢰할 수 없는 소스에서 왔는지를 나타내는 `{ worktree: { path, branch, sourceCheckout, untrusted } }`를 받습니다. 아직 작업공간 ID는 없습니다. 아무것도 반환하지 말고 작업 트리에 파일을 직접 쓰세요. `worktree.untrusted`가 `true`이면 비밀 복사나 저장소에서 정의한 자동화 실행을 건너뛰세요. 예외를 던지거나 30초를 초과하면 생성을 중단하고 새 작업 트리를 제거합니다.

branch-off, 브랜치 체크아웃 및 PR 체크아웃 생성에 적용됩니다. 사라진 보관 작업 트리를 복원할 때는 별도의 복구 경로를 사용하며 이 훅을 발생시키지 않습니다.

```ts
import { copyFile } from "node:fs/promises";

server.addHook("worktree.create.after", async ({ worktree }) => {
  if (worktree.untrusted) return;
  await copyFile(`${worktree.sourceCheckout}/.env`, `${worktree.path}/.env`);
});
```

## terminal.create.before {#terminalcreatebefore}

Paseo는 작업공간에서 터미널을 시작하기 전에 이 훅을 기다립니다.

- 앱의 **새 터미널**과 터미널 프로필, CLI·SDK·플러그인을 통해 생성한 터미널
- 에이전트가 Paseo 도구로 여는 터미널
- `paseo.json` 스크립트, 서비스, 작업 트리 터미널이 실행되는 터미널

`{ request }`를 받습니다. 대체 요청이나 `undefined`를 반환하세요. `env`와 `wrap`만 변경할 수 있습니다. 예외를 던지면 터미널이 거부되고 이를 요청한 쪽은 `Plugin <id> terminal.create.before failed: …` 오류를 받습니다.

```ts
server.addHook("terminal.create.before", async ({ request }) => {
  if (!sandboxed.has(request.workspaceId)) return;
  return { ...request, wrap: ["/usr/local/bin/sandbox-run", "--profile", "terminal"] };
});
```

| 요청 필드         | 의미                                                                                                                                                                          |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workspaceId`     | 읽기 전용. 터미널의 작업공간                                                                                                                                                  |
| `cwd`             | 읽기 전용. 터미널이 시작되는 위치                                                                                                                                             |
| `source`          | 읽기 전용. `agent`: 에이전트의 Paseo 도구. `script`: `paseo.json` 스크립트 또는 서비스. `worktree`: `paseo.json` 작업 트리 터미널. `client`: 앱, CLI, SDK 또는 플러그인 |
| `name`            | 읽기 전용. 탭 이름 또는 null                                                                                                                                                  |
| `input`           | 읽기 전용. `script`와 `worktree`에서는 셸이 시작된 뒤 Paseo가 입력하는 명령이고, 그 외에는 null                                                                               |
| `command`, `args` | 읽기 전용. 프로그램과 인수. 기본 셸이면 `command`는 null                                                                                                                      |
| `env`             | Paseo가 터미널 환경에 추가하는 변수                                                                                                                                           |
| `wrap`            | 선택적 [실행 래퍼](#launch-wraps). Paseo는 `[...wrap, command, ...args]`를 시작하며, `command`가 없으면 래퍼 뒤에 기본 셸을 둠                                                 |

스크립트, 서비스, 작업 트리 터미널은 기본 셸을 시작한 뒤 명령을 입력하므로 셸에 적용된 래퍼는 해당 명령도 포함합니다. 래핑된 셸은 Paseo의 셸 통합 없이 시작되므로 래핑된 `paseo.json` 스크립트는 명령이 끝나는 시점을 보고하지 않습니다. 데몬 재시작 후에도 살아남은 터미널은 새로 생성되는 대신 채택되므로 훅을 다시 실행하지 않습니다. 플러그인이 이 훅 안에서 터미널을 만들면 그 터미널에도 훅이 실행됩니다.

## command.run.before {#commandrunbefore}

Paseo는 `paseo.json` 작업 트리의 각 `setup` 및 `teardown` 명령 전에 이 훅을 기다립니다. `{ request }`를 받습니다. 대체 요청이나 `undefined`를 반환하세요. `env`와 `wrap`만 변경할 수 있습니다. 예외를 던지면 명령이 거부됩니다. 설정은 중단되고 플러그인 오류를 보고하며, 정리는 실패한 명령과 마찬가지로 중단되어 작업 트리 디렉터리를 유지합니다.

```ts
server.addHook("command.run.before", async ({ request }) => ({
  ...request,
  wrap: ["/usr/local/bin/sandbox-run", "--profile", request.purpose],
}));
```

| 요청 필드     | 의미                                                                                                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workspaceId` | 읽기 전용. 작업공간. 작업 트리를 경로로 보관했고 작업공간 레코드가 남아 있지 않으면 null                                                                                  |
| `cwd`         | 읽기 전용. 명령이 실행되는 위치                                                                                                                                           |
| `purpose`     | 읽기 전용. `setup` 또는 `teardown`                                                                                                                                         |
| `command`     | 읽기 전용. `paseo.json`에 작성된 명령. Paseo는 macOS와 Linux에서 `bash -c`로, Windows에서 PowerShell 또는 `cmd.exe`로 실행                                                |
| `env`         | Paseo가 데몬 환경에 추가하는 변수. `PASEO_SOURCE_CHECKOUT_PATH`, `PASEO_WORKTREE_PATH`, `PASEO_BRANCH_NAME` 등                                                            |
| `wrap`        | 선택적 [실행 래퍼](#launch-wraps). Paseo는 셸을 래퍼 뒤에서 시작함. macOS와 Linux에서는 `[...wrap, "bash", "-c", command]`                                             |

설정은 작업공간이 등록되고 `workspace.create.after`가 발생한 뒤 첫 에이전트와 함께 실행됩니다. 설정이 차단된 작업 트리에서 **설정 실행**을 선택하는 경우처럼 설정을 다시 실행하면 각 명령이 훅을 다시 실행합니다. 정리는 작업 트리의 마지막 작업공간을 보관할 때, Paseo가 디렉터리를 제거하기 전에 실행됩니다.

## agent.create.before

`{ request: { config, env?, metadata, workspaceId } }`를 받습니다. 구성과 `metadata` 변경은 저장되어 플러그인이 비활성화되거나 제거된 뒤에도 남습니다. `env`는 첫 실행에 적용되며 저장되지 않습니다. `config.cwd`와 `workspaceId`는 변경할 수 없습니다. 예외, 유효하지 않은 결과 또는 시간 초과는 생성을 실패시킵니다.

`workspaceId`는 에이전트가 생성되는 작업공간이며 없으면 null입니다. 작업공간을 찾을 때는 `config.cwd` 대신 이 값을 사용하세요. 여러 작업공간이 같은 디렉터리를 공유할 수 있고, 한 작업공간 안에서 다른 작업공간 내부의 디렉터리를 사용해 에이전트를 만들 수도 있습니다.

**`agent.create.before.config`**는 `AgentSessionConfig`를 사용합니다.

| 필드                             | 제약 조건                                                                  |
| -------------------------------- | -------------------------------------------------------------------------- |
| `provider`, `model`              | 별도 필드. 공급자 변경 시 모델/모드/옵션도 변경해야 할 수 있음             |
| `modeId`, `thinkingOptionId`     | 공급자별 선택 항목                                                         |
| `title`, `systemPrompt`          | 에이전트 구성                                                              |
| `providerOptions`                | 속도와 자동 수락 선택을 포함한 공급자 옵션                                 |
| `mcpServers`, `toolPolicy`       | MCP 구성과 [도구 정책](/docs/sdk/reference#tool-policy)                    |
| `cwd`                            | 변경할 수 없음                                                             |

### 저장된 구성 변경하기

새 Codex 에이전트에 저장할 옵션을 설정하려면 `contribute(server)` 안에 이 콜백을 추가하세요.

```ts
server.addHook("agent.create.before", async ({ request }) => {
  if (request.config.provider !== "codex") {
    return request;
  }

  return {
    ...request,
    config: {
      ...request.config,
      providerOptions: {
        ...request.config.providerOptions,
        sandbox_mode: "workspace-write",
        approval_policy: "on-request",
      },
    },
  };
});
```

| 입력                                        | 결과                    |
| ------------------------------------------- | ----------------------- |
| `providerOptions.sandbox_mode: "read-only"` | `"workspace-write"`     |
| `providerOptions.web_search: "disabled"`    | 스프레드로 보존됨        |

선택한 공급자가 `providerOptions`를 검증합니다. 명시적 Codex 샌드박스 및 승인 옵션은
모드 프리셋보다 우선합니다.

## agent.create.after

일반 생성이 끝나면 발생합니다. `{ agent }`를 받으며 가져오기와 재개는 이 훅을 발생시키지 않습니다.

```ts
server.addHook("agent.create.after", async ({ agent }) => {
  console.log(agent);
});
```

## agent.open.before

`{ request }`를 받습니다. 이번 실행에서는 `env`, `appendSystemPrompt`, `tools`, `mcpServers`, `wrap`만 변경할 수 있습니다. 다른 모든 필드는 읽기 전용입니다. 예외, 유효하지 않은 결과 또는 시간 초과는 열기를 실패시킵니다.

열리는 중인 에이전트에 대한 쓰기 작업(`setMetadata`, `setLabels`, 옵션·모델·사고·모드 변경)을
기다리지 마세요. 쓰기는 열기가 끝나기를 기다리고 열기는 훅을 기다리므로, 훅이 시간 초과되어 열기에
실패합니다. 쓰기를 기다리지 않고 시작하면 열기 직후 실행됩니다.

```ts
server.addHook("agent.open.before", async ({ request }, { paseo }) => {
  void paseo.agents
    .ref(request.agentId)
    .setMetadata({ "my.plugin": { openedBy: "hook" } })
    .catch((error) => console.error(error));
});
```

**`agent.open.before` 요청 예제:**

```json
{
  "agentId": "agent-123",
  "workspaceId": "workspace-456",
  "provider": "codex",
  "cwd": "/projects/shop",
  "title": "Workspace notes",
  "background": false,
  "labels": { "notes/enabled": "true" },
  "metadata": { "linear.issue": { "id": "ENG-123" } },
  "capabilities": {
    "tools": true,
    "disabledTools": [],
    "appendSystemPrompt": true,
    "mcpServers": true
  },
  "tools": [],
  "mcpServers": {},
  "reason": "resume",
  "purpose": "interactive",
  "env": { "COMPANY_ENV": "development" }
}
```

| 필드          | 값                                                                                                                                                             |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workspaceId` | 문자열 또는 `null`                                                                                                                                            |
| `title`       | 읽기 전용 문자열 또는 `null`. 생성 시에는 생성 제목, 재개 시에는 저장된 제목                                                                                  |
| `background`  | [백그라운드 에이전트](#background-agents)이면 읽기 전용 `true`. 생성 시 고정됨                                                                                |
| `labels`      | 읽기 전용 문자열 맵. 생성 시에는 생성 레이블, 재개 시에는 저장된 레이블                                                                                       |
| `metadata`    | 읽기 전용 JSON 맵. 에이전트에 저장된 [메타데이터](#metadata)                                                                                                  |
| `capabilities` | 읽기 전용 `PluginSessionOpenCapabilities`(`tools`, `disabledTools`, `appendSystemPrompt`, `mcpServers`). 반환값에서 생략하면 변경되지 않습니다. `purpose: "history"`에서는 `tools`, `appendSystemPrompt`, `mcpServers`가 `false`입니다. ACP 공급자에서는 에이전트가 연결된 후 HTTP MCP 지원 여부가 확정됩니다. 플러그인 공급자에서 `appendSystemPrompt`는 플러그인이 적용하는지 여부가 아니라 Paseo가 `config.systemPrompt`를 전달함을 나타냅니다. |
| `tools`       | 이 플러그인 로컬의 편집 가능한 `AgentToolDefinition[]`. [에이전트에 도구 연결하기](#attach-tools-to-agents) 참고                                              |
| `mcpServers`  | 이 플러그인 로컬의 편집 가능한 실행 전용 서버 맵. [MCP 서버 주입하기](#inject-mcp-servers) 참고                                                                |
| `reason`      | `create`, `resume`, `refresh`, `import`                                                                                                                        |
| `purpose`     | `interactive`, `history`                                                                                                                                       |
| `env`         | 실행 재정의 맵. 데몬이 상속한 환경은 제외함. 재정의를 추가, 대체 또는 제거하려면 맵을 대체                                                                     |
| `wrap`        | 하네스를 뒤에서 시작하는 선택적 [실행 래퍼](#launch-wraps). [실행 래퍼 뒤에서 하네스 실행하기](#run-the-harness-behind-a-launch-wrap) 참고                    |

### 실행 래퍼 뒤에서 하네스 실행하기

공급자 하네스를 `[...wrap, command, ...args]`로 시작하려면 [실행 래퍼](#launch-wraps)를 반환하세요.

```ts
server.addHook("agent.open.before", async ({ request }) => ({
  ...request,
  wrap: ["/usr/local/bin/sandbox-run", "--profile", "agent"],
}));
```

- 공급자는 공급자 스냅숏 항목에 `launchWrap: true`가 있을 때 래퍼를 적용합니다. 모든 내장 공급자와 모든 사용자 정의 ACP 공급자가 지원합니다. 플러그인 공급자는 지원을 선언한 경우 적용하며, Muse Code와 Antigravity 같은 ACP 플러그인 공급자가 여기에 해당합니다. `agent.create.before`에서 `paseo.providers.snapshot()`으로 필드를 읽고 공급자를 선택하세요. 그 밖의 공급자에 래퍼를 적용하면 열기가 실패하며 래퍼를 무시하지 않습니다.
- 기록을 열 때도 래퍼를 유지합니다.
- 래핑된 OpenCode 세션은 자체 OpenCode 서버를 사용하며 이 서버도 래퍼 뒤에서 시작됩니다. 기존 서버를 사용하도록 구성된 OpenCode 공급자는 서버를 시작할 수 없으므로 래핑된 열기가 실패합니다.
- 하네스가 항상 에이전트 디렉터리에서 시작되는 것은 아닙니다. Codex는 데몬 디렉터리에서 시작하고 OpenCode는 Paseo 홈 아래의 `opencode-home` 디렉터리에서 서버를 시작합니다. 둘 다 세션 디렉터리는 프로토콜을 통해 전달합니다. 실행기에 디렉터리가 필요하면 래퍼 인수에 `request.cwd`를 넣으세요.
- 래퍼 내부에서 시스템 임시 디렉터리를 볼 수 있게 유지하세요. Paseo는 Pi를 시작하기 전에 그곳에 Pi 확장을 쓰고, Claude Code도 그곳에 도구 출력을 씁니다. 빈 비공개 디렉터리 뒤로 숨기는 실행기는 해당 세션을 망가뜨립니다.
- 래퍼는 Paseo가 세션을 위해 시작하는 프로세스, 즉 하네스, Paseo가 에이전트용으로 호스팅하는 stdio MCP 서버, ACP 에이전트가 Paseo에 실행을 요청하는 터미널을 포함합니다. Paseo의 호스트 터미널 도구, 공급자 가용성 및 카탈로그 프로브, 초안 검색은 래퍼 밖에서 실행됩니다.

### 세션을 열 때마다 지침 덧붙이기

```ts
server.addHook("agent.open.before", async ({ request }) => ({
  ...request,
  appendSystemPrompt: [...(request.appendSystemPrompt ?? []), "Follow the team engineering guide."],
}));
```

지침은 저장된 에이전트 프롬프트와 데몬 지침 뒤에 플러그인 순서대로 이어집니다. 에이전트 구성에는 저장되지 않으며 기록을 열 때는 무시됩니다. 데이터를 변경한 뒤 플러그인을 다시 로드하면 다음에 다시 열 때 새 지침이 적용됩니다. 실행 중인 턴은 계속되며 지침을 제거해도 대화 기록에서 제거되지는 않습니다. 내부 에이전트도 이 지침을 받습니다. ACP 어댑터는 해당 공급자에 시스템 지침을 보내지 않습니다. 플러그인 공급자는 합성된 프롬프트를 받지만 직접 적용해야 합니다.

Codex 지침 업데이트에는 앱 서버가 인식 가능한 버전으로 보고하는 Codex 0.121.0 이상이 필요합니다. `0.0.0`을 보고하는 소스 빌드는 버전이 지정된 빌드를 사용해야 합니다. Paseo는 기존 스레드에 현재 지침 스냅숏을 추가하며 이전 스냅숏은 대화에 남습니다. 업데이트 중 비정상 종료가 발생하거나 스레드를 되감으면 스냅숏이 반복될 수 있습니다.

### 세션을 열 때마다 환경 변수 주입하기

```ts
server.addHook("agent.open.before", async ({ request }) => {
  return {
    ...request,
    env: {
      ...request.env,
      COMPANY_ENV: "development",
    },
  };
});
```

세션 열기 재정의는 열 때마다 다시 파생됩니다. `agent.create.before.env`는 첫 실행에만 적용되며
에이전트 구성에 저장되지 않습니다.

### MCP 서버 주입하기

서버가 에이전트의 저장된 구성에 포함되어야 한다면 `agent.create.before.config.mcpServers`를 사용하세요.
플러그인 소유 서버에는 이 콜백을 `contribute(server)` 안에 추가하고 자리표시자 URL을
MCP 엔드포인트로 바꾸세요.

```ts
server.addHook("agent.open.before", async ({ request }) => {
  if (request.provider !== "codex" || request.background) return;

  return {
    ...request,
    mcpServers: {
      ...request.mcpServers,
      company: { type: "http", url: "https://tools.example.com/mcp" },
    },
  };
});
```

`request.mcpServers`는 `AgentSessionConfig.mcpServers`와 같은 서버 구성을 사용합니다.
맵은 각 플러그인에서 빈 상태로 시작하여 해당 플러그인 자체 콜백을 거치며 누적됩니다. 에이전트의
저장된 서버나 다른 플러그인의 서버는 절대 포함하지 않습니다. 이 플러그인의 항목을 추가, 대체 또는
제거하려면 맵을 대체하세요. `undefined`를 반환하면 그대로 유지됩니다. Paseo는 플러그인의 최종 맵을
플러그인 ID 순서로 병합합니다.

이름이 저장된 서버, Paseo의 내부 `paseo` 서버 또는 다른 플러그인의 서버와 충돌하면 세션 열기가
실패하며 서버와 두 소스의 이름이 표시됩니다. MCP를 지원하지 않는 공급자는 플러그인 이름과 함께
`does not support MCP servers` 오류로 실패합니다. `purpose: "history"`로 열 때는 이 서버들을
무시합니다. 설치, 비활성화 및 다시 로드 변경 사항은
[세션 다시 열기 동작](#attach-tools-to-agents)을 통해 기존 에이전트에 적용됩니다.

### 에이전트에 도구 연결하기

`index.server.ts`에서 도구를 정의하고 `server.addHook("agent.open.before", async handler)`에서 연결하세요.
이 예제는 `notes/enabled: "true"` 레이블이 있는 에이전트에만 `append_workspace_note`를 제공합니다.

```ts
import { writeFile } from "node:fs/promises";
import path from "node:path";
import { z } from "zod";
import { defineAgentTool, type PluginServerContext } from "@getpaseo/plugin/server";

const appendWorkspaceNote = defineAgentTool({
  name: "append_workspace_note",
  description: "Append a note to AGENT_NOTES.md in this agent's working directory.",
  input: z.object({ note: z.string().min(1).describe("Note to append") }),
  async execute({ note }, { agent, signal }) {
    const notePath = path.join(agent.cwd, "AGENT_NOTES.md");
    await writeFile(notePath, `${note}\n`, { encoding: "utf8", flag: "a", signal });
    return {
      text: `Saved note to ${notePath}`,
      structuredContent: { path: notePath },
    };
  },
});

export default function contribute(server: PluginServerContext) {
  server.addHook("agent.open.before", async ({ request }) => {
    if (request.labels["notes/enabled"] !== "true") return;
    return { ...request, tools: [...request.tools, appendWorkspaceNote] };
  });
  return () => {};
}
```

SDK로 에이전트를 생성할 때 레이블을 설정하세요.

```ts
const agent = await paseo.agents.create({
  config: { provider: "codex/gpt-5.4" },
  cwd: "/projects/shop",
  labels: { "notes/enabled": "true" },
});
```

세션 열기 요청 필드 중 하나를 사용해 에이전트를 선택하세요.

| 선택 기준        | 콜백의 조건                                  |
| ---------------- | -------------------------------------------- |
| 레이블           | `request.labels["notes/enabled"] === "true"` |
| 공급자           | `request.provider === "codex"`               |
| 작업공간         | `request.workspaceId === "workspace-456"`    |
| 개별 에이전트    | `request.agentId === chosenAgentId`          |
| 백그라운드 에이전트 | `request.background`                       |

`request.tools`는 각 플러그인에서 빈 상태로 시작합니다. 각 콜백에는 해당 플러그인의 이전 콜백이
반환한 도구가 보입니다. 도구를 추가하거나 제거하려면 배열을 대체하세요. `undefined`를 반환하면
요청이 그대로 유지됩니다. `purpose: "history"`일 때는 도구를 무시합니다.

`defineAgentTool`, `AgentToolDefinition`, `AgentToolContext`, `AgentToolResult`를
`@getpaseo/plugin/server`에서 가져오세요. 도우미는 Zod 스키마에서 검증된 입력을 추론합니다.

```ts
declare function defineAgentTool<Input extends z.ZodType>(tool: {
  name: string;
  title?: string;
  description: string;
  input: Input;
  execute(
    input: z.output<Input>,
    context: AgentToolContext,
  ): AgentToolResult | Promise<AgentToolResult>;
}): AgentToolDefinition;

interface AgentToolResult {
  text?: string;
  structuredContent?: unknown;
  isError?: boolean;
}
```

| 실행 컨텍스트     | 값                                                                                                  |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| `agent`           | `id`, `workspaceId`, `provider`, `cwd`, `title`을 포함한 `PluginHookAgent` 형태의 호출 에이전트       |
| `paseo`           | 이 데몬에 연결된 SDK                                                                                |
| `notifications`   | 사용자 알림을 보내는 `PluginNotifications` 핸들(`notifications.send(...)`)                          |
| `signal`          | 이 도구 호출의 중단 신호. 파일 작업이나 외부 요청에 전달                                            |

`execute`는 플러그인 프로세스에서 실행됩니다. 클로저와 원본 Zod 스키마는 그곳에 남고 도구
메타데이터와 호출 입력/결과만 프로세스 경계를 넘습니다. Paseo는 `execute`를 호출하기 전에 입력을
검증합니다. 유효하지 않은 입력은 스키마 문제를 에이전트에 반환합니다. 던져진 오류는
`{ isError: true, text: message }`가 되고 플러그인은 계속 실행됩니다. 호출을 취소하거나 전송을 닫으면
`signal`을 중단하고 결과를 폐기합니다. 도구 호출의 상한은 훅의 30초 시간 초과와 별개인 10분입니다.
에이전트 세션을 닫거나 다시 열면 이전 정의를 버립니다.

모델에 보일 텍스트는 `text`로 반환하세요. `structuredContent`는 JSON으로 직렬화할 수 있어야 합니다.
`text`를 생략하면 Paseo가 해당 값을 모델용 텍스트로 서식 지정합니다. 도구 오류를 보고하려면 `isError: true`를 설정하세요.

Paseo는 공급자가 지원하는 MCP 또는 네이티브 등록을 사용해 에이전트 도구 전송 경로로 연결된 도구를
전달합니다. 같은 정의와 콜백이 어느 방식에서든 작동합니다. 연결된 도구는
[Paseo 도구와 같은 게이트](/docs/mcp#limit-paseo-tools-by-provider)를 따릅니다. 해당 에이전트에만 보입니다.

이름은 `/^[a-z][a-z0-9_]*$/`와 일치하고 64자 이하여야 합니다. 같은 에이전트의 Paseo 도구 또는
다른 플러그인 도구와 이름이 충돌하면 세션 열기가 실패하고 두 소유자 이름이 표시됩니다.
플러그인 하나 안에서 이름이 중복되어도 세션 열기가 실패합니다. 콜백의 대상이 아닌 에이전트는
영향을 받지 않습니다.

| 변경 사항                                                     | 에이전트가 변경을 받는 시점                                                                                                                                                                                |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agent.open.before`를 선언한 플러그인 시작, 중지 또는 다시 로드 | 아래 설명처럼 세션의 다음 에이전트 도구 호출이나 프롬프트 전에 적용                                                                                                    |
| 콜백 대상 에이전트 변경                                      | 이 예제를 편집한 뒤 `paseo plugin reload agent-tools`를 실행하고, 에이전트가 유휴 상태일 때 프롬프트를 보냄                                                                                                |
| 즉시 적용                                                     | `await paseo.agents.ref(id).reload({ requestId: "reload-notes" })`를 호출. `requestId`는 선택 사항. 공급자 세션을 다시 열고 `reason: "refresh"`로 훅을 다시 실행하며 실행 중인 턴을 중단                   |
| 현재 스냅숏 읽기                                              | `await paseo.agents.ref(id).refresh()`를 호출. 세션을 다시 열지 않고 상태를 읽음                                                                                                                           |

`agent.open.before`를 선언한 플러그인이 시작, 중지 또는 다시 로드되면 Paseo는 열린 각 세션의 다음 에이전트 도구 호출이나 프롬프트 전에 해당 플러그인의 콜백을 다시 실행합니다. 콜백은 세션을 마지막으로 열었을 때 받은 요청에 `reason: "refresh"`와 에이전트의 현재 제목, 작업공간, 레이블, 메타데이터를 반영해 받습니다. 체인의 뒤쪽 플러그인도 자신이 받는 환경이나 지침이 달라지면 다시 실행됩니다. 그 밖의 콜백은 실행되지 않습니다.

다시 로드는 하나의 변경으로 계산됩니다. 다시 로드되는 동안 들어온 도구 호출이나 프롬프트는 플러그인이 시작될 때까지 기다리므로 그 사이 세션에서 플러그인 도구가 사라지지 않습니다. 플러그인 시작에 실패하면 세션은 플러그인이 중지된 것처럼 계속됩니다.

- 콜백이 반환한 도구는 실행 중인 턴에서도 기존 도구를 즉시 대체합니다. 새 플러그인 인스턴스가 호출에 응답합니다.
- 환경, 지침, MCP 서버, 도구 정의 또는 도구를 제공하는 플러그인이 세션을 시작했을 때와 다르면 다음 유휴 프롬프트 전에 세션을 다시 엽니다. 실행 중인 턴은 중단 없이 계속됩니다. 턴이 끝난 뒤에도 계속되는 공급자 하위 에이전트, 백그라운드 셸, 모니터도 먼저 완료됩니다. 이들이 끝난 뒤 첫 유휴 프롬프트에서 세션이 다시 열립니다. 개발 서버처럼 백그라운드 프로세스를 계속 실행하는 에이전트는 해당 프로세스가 끝나거나 변경 사항을 즉시 적용할 때까지 이전 실행 구성으로 계속 실행됩니다. 공급자가 런타임을 안전하게 중지할 수 있는지 확인할 수 없으면 해당 프롬프트에서는 세션을 계속 열어 둡니다. 결과가 `reason`에 따라 달라지는 콜백은 언제나 `create` 열기와 다른 결과를 냅니다. 해당 프롬프트 전에 변경을 되돌리면 다시 열기가 취소됩니다.
- 달라진 내용이 없으면 세션은 백그라운드 작업과 하위 에이전트를 유지한 채 계속 실행됩니다. 에이전트를 대상으로 하지 않는 플러그인은 세션을 그대로 둡니다.
- 콜백이 예외를 던지거나 시간 초과되면 해당 도구가 꺼지고 다음 유휴 프롬프트 전에 세션을 다시 엽니다. 같은 플러그인 인스턴스에 대해서는 콜백을 다시 실행하지 않습니다.
- 반환된 도구가 Paseo 도구나 다른 플러그인의 도구와 충돌하면 해당 플러그인의 도구가 꺼지고 다음 유휴 프롬프트 전에 세션을 다시 엽니다.
- 두 플러그인이 같은 MCP 서버 이름을 반환하면 두 플러그인 모두 에이전트 도구는 유지하지만, 다음 유휴 프롬프트 전에 다시 열기가 충돌 오류로 실패합니다.

Paseo 도구를 네이티브로 받는 에이전트(브리지를 사용하는 OpenCode, OMP)는 다시 열기 전까지 시작할 때의 도구 목록을 유지합니다. 목록에 있는 도구를 호출하면 해당 도구를 연결한 플러그인의 새 인스턴스에 도달하며, 그 플러그인이 더 이상 연결하지 않으면 실패합니다.

자동 다시 열기가 실패하면 이를 유발한 프롬프트가 해당 오류로 실패합니다. 세션은 이전 도구를 유지한 채 계속 실행되고, 이후의 각 유휴 프롬프트에서 다시 열기를 재시도합니다. [전체 agent-tools 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/agent-tools)를 참고하세요.

## agent.close.after

실행 중인 에이전트 런타임이 닫히면 발생합니다. `{ agent }`를 받습니다.

```ts
server.addHook("agent.close.after", async ({ agent }) => {
  console.log(agent);
});
```

## agent.archive.after

보관 상태가 저장되면 발생합니다. `{ agent, archivedAt }`를 받으며 런타임 정리는 아직 대기 중일 수 있습니다.

```ts
server.addHook("agent.archive.after", async ({ agent, archivedAt }) => {
  console.log(agent, archivedAt);
});
```

## agent.turn.before

실시간 턴이 시작되면 발생합니다. `{ agent, turnId }`를 받습니다. 기록 재생은 이 훅을 발생시키지 않습니다.

```ts
server.addHook("agent.turn.before", async ({ agent, turnId }) => {
  console.log(agent, turnId);
});
```

## agent.turn.after

실시간 턴이 완료, 실패 또는 취소되면 발생합니다. `{ agent, turnId, outcome }`을 받습니다. `outcome.kind`는 `completed`, `failed` 또는 `canceled`입니다. 페이로드에는 기록이 들어 있지 않습니다. 에이전트의 타임라인에서 턴을 읽으세요. 아래처럼 `refetch({ direction: "tail", limit: 1, wholeTurns: true })`는 최신 턴 전체를 반환합니다. 다른 플러그인이 보낸 후속 작업처럼 읽기 전에 새 턴이 시작하면 그 턴이 이 턴을 최신 턴 자리에서 밀어내므로, `turnId`가 `event.turnId`와 같은 항목만 남기세요. 그런 경우와 `event.turnId`가 `null`인 경우에는 필터링된 목록이 빈 배열입니다. 이전 SDK를 기준으로 빌드했고 `event.timeline`을 읽는 플러그인은 빈 배열을 받습니다.

### 턴이 끝날 때 후속 작업 보내기

[server/inspect.ts](https://github.com/getpaseo/paseo/blob/main/plugin-examples/lifecycle-actions/server/inspect.ts)를
플러그인에 복사하세요. 도우미는 `@getpaseo/protocol/agent-types`에서 타입을 가져옵니다. 데몬과 일치하는 버전의
`@getpaseo/protocol`을 개발 의존성에 추가하고 플러그인을 로드하기 전에 설치하세요. `latestOutputText`는 최신 사용자 메시지 뒤의 텍스트 조각을 합칩니다.

```ts
import type { PluginServerContext } from "@getpaseo/plugin/server";
import { latestOutputText } from "./server/inspect";

export default function contribute(server: PluginServerContext) {
  server.addHook("agent.turn.after", async (event, context) => {
    if (event.outcome.kind === "canceled") {
      return;
    }

    const agent = context.paseo.agents.ref(event.agent.id);
    const page = await agent.timeline.refetch({ direction: "tail", limit: 1, wholeTurns: true });
    const turn = page.entries.filter((entry) => entry.turnId === event.turnId);
    const text = latestOutputText(turn.map(({ item }) => item));
    if (/out of credits/i.test(text)) {
      await agent.send("Try again.");
    }
  });

  return () => {};
}
```

```text
Turn ends: "out of credits"
  → plugin sends "Try again."
  → a new turn starts
```

기존 SDK로 새 메시지를 보냅니다. 계속 일치하면 후속 작업을 계속 보내므로 필요할 때 플러그인에
제한이나 지연을 추가하세요. 첨부 파일과 도구 효과는 재생되지 않습니다.

## agent.permission.before

권한 또는 질문이 대기 상태가 되면 발생합니다. `{ agent, request }`를 받으며 `request`는 `AgentPermissionRequest`입니다. SDK를 통해 답변을 보내세요.

플러그인이 이 훅을 등록한 동안에는 짧은 유예 기간(약 20초)이 지난 뒤에만 에이전트의 부모에게 요청이 전달됩니다. 플러그인이 그 안에 응답하면 부모에게 오래된 알림이 전달되지 않습니다.

### 권한 요청에 응답하기

같은 [도우미 파일](https://github.com/getpaseo/paseo/blob/main/plugin-examples/lifecycle-actions/server/inspect.ts)의 `shellCommand`를 사용합니다.

```ts
import type { PluginServerContext } from "@getpaseo/plugin/server";
import { shellCommand } from "./server/inspect";

export default function contribute(server: PluginServerContext) {
  server.addHook("agent.permission.before", async (event, context) => {
    const command = shellCommand(event.request);
    if (command === null) {
      return;
    }

    const agent = context.paseo.agents.ref(event.agent.id);
    if (/\brm\s+-rf\b/.test(command)) {
      await agent.respondToPermission({
        requestId: event.request.id,
        response: { behavior: "deny", message: "Recursive deletion is blocked." },
      });
      return;
    }

    if (command.trim() === "git status") {
      await agent.respondToPermission({
        requestId: event.request.id,
        response: { behavior: "allow" },
      });
    }
  });

  return () => {};
}
```

| 요청                     | 결과                       |
| ------------------------ | -------------------------- |
| `rm -rf build`           | 거부됨                     |
| `git status`             | 승인됨                     |
| 다른 명령 또는 요청      | 사용자가 처리하도록 대기   |
| 이미 해결된 요청         | SDK 응답 실패              |

정규식은 예제 정책이지 셸 파서가 아닙니다. 권한 요청은 질문, 계획 및 모드 변경일 수도 있습니다.
권한을 요청해도 턴은 끝나지 않습니다.

## agent.permission.after

대기 중인 요청에 응답하거나 요청을 지우면 발생합니다. `{ agent, requestId, resolution }`을 받으며 `resolution`은 `AgentPermissionResponse`입니다.

```ts
server.addHook("agent.permission.after", async ({ agent, requestId, resolution }) => {
  console.log(agent, requestId, resolution);
});
```

## 백그라운드 에이전트

에이전트 훅은 데몬의 비공개 일회용 도우미를 제외합니다. 백그라운드 에이전트와 백그라운드 작업공간의 에이전트에는 같은 훅이 적용됩니다.

[백그라운드 에이전트](/docs/sdk/agents#run-a-helper-as-a-background-agent)는 탭, 목록, 주의 표시에서 숨겨지는 도우미입니다. 모든 훅의 `agent.background`와 `agent.open.before` 요청의 `background`는 백그라운드 에이전트에 대해 `true`이므로 조회 없이 건너뛸 수 있습니다.

```ts
server.addHook("agent.turn.after", async ({ agent }) => {
  if (agent.background) return; // A helper reports to the agent that created it.
  await notifyTeam(agent);
});
```

`background`는 에이전트 생성 시 고정되며 훅에서 변경할 수 없습니다. `background: true` 없이 백그라운드 작업공간에 생성된 에이전트에서는 `false`입니다. 0.16.0보다 이전 호스트는 이 필드를 생략하므로 `undefined`로 읽힙니다.

## 순서와 반환 값

```text
Creation request
  → agent.create.before hooks (plugin-ID order; registration order within each plugin)
  → resolve defaults and validate provider configuration
  → derive launch configuration with Paseo runtime tools and daemon prompt
  → agent.open.before hooks (same ordering; env and plugin-local tools and MCP servers)
  → set PASEO_AGENT_ID, PASEO_AGENT_CWD, and PASEO_WORKSPACE_ID when the agent has a workspace
  → open provider session and save agent configuration
```

| 콜백 반환 값                                            | 다음 콜백이 받는 값                                 |
| ------------------------------------------------------- | --------------------------------------------------- |
| `{ ...request, env: { ...request.env, REGION: "eu" } }` | `REGION`이 추가/대체된 이전 요청                    |
| `{ ...request, env: { REGION: "eu" } }`                 | 전체 재정의 맵이 대체된 이전 요청                   |
| `undefined`                                             | 변경되지 않은 요청                                  |
| 예외를 던지거나 유효하지 않은 데이터 반환               | 작업이 실패하고 이후 콜백은 실행되지 않음           |

자동 깊은 병합은 없습니다. `env`는 플러그인 전반에 걸쳐 누적됩니다. `tools`와 `mcpServers`는
같은 플러그인 안의 콜백에 걸쳐서만 누적됩니다. 대체 맵이나 배열을 반환하면 해당 범위의 이전 값을
대체합니다.

## 컨텍스트와 정리

| 계약                               | 동작                                                                                                             |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `context.paseo`                    | 이 데몬에 연결된 기존 SDK                                                                                        |
| `context.signal`                   | 호출 시간 초과 또는 플러그인 중지 시 중단됨. 외부 요청에 전달                                                   |
| 입력 데이터                        | 분리된 스냅숏. 반환 요청 또는 SDK 명령으로 상태 변경                                                              |
| 등록 결과                          | 멱등 제거 함수. 예: `const remove = server.addHook(...); remove();`                                              |
| 다시 로드, 비활성화, 제거, 종료    | 남은 등록 항목 제거                                                                                              |
| 알 수 없는 훅 이름                 | 등록 실패                                                                                                        |
| 훅 시간 초과                       | 30초. 신호를 중단함. 대기 훅은 대기 중인 작업을 실패시키고 알림 핸들러는 오류를 기록                             |
| 이벤트 핸들러 오류                 | 플러그인에 기록되고 원래 작업은 계속됨                                                                           |
| 이벤트 전달                        | 실시간 최선형. 재생, 영속화 또는 자동 재시도 없음                                                                |
| 이벤트 동시성                      | 서로 다른 이벤트가 겹칠 수 있으며 콜백 완료 순서는 보장되지 않음                                                |

## 전체 예제

| 플러그인 | 포함 |
| ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| [라이프사이클 로거](https://github.com/getpaseo/paseo/tree/main/plugin-examples/lifecycle-logger) | 에이전트, 작업공간, 작업 트리, 터미널 및 명령 훅. 환경 값을 가린 JSON 로그 |
| [수명주기-작업](https://github.com/getpaseo/paseo/tree/main/plugin-examples/lifecycle-actions) | 후속 조치, 권한, 환경, 공급자 전환, 워크트리 선택 |
| [에이전트 구성](https://github.com/getpaseo/paseo/tree/main/plugin-examples/agent-configuration) | MCP 주입 및 Codex 샌드박스/승인 옵션 |
| [에이전트 도구](https://github.com/getpaseo/paseo/tree/main/plugin-examples/agent-tools) | 플러그인 프로세스의 라벨 대상 도구 및 파일 작업 |
| [작업트렁크](https://github.com/getpaseo/paseo/tree/main/plugin-examples/worktrunk) | Worktree 관리자(`create`, `remove`, `restore`) 및 에이전트 활동 마커 |

로거 출력은 `paseo plugin logs lifecycle-logger` 또는 호스트의 `daemon.log`에서 읽으세요.

## 이름이 변경된 훅

이전 등록 메서드는 2027-04-30 이후 제거할 예정으로 사용 중단되었습니다. 기존 플러그인은 동작을 유지합니다. 플러그인 안에서 이전 등록과 새 등록을 함께 사용하면 등록 순서로 실행됩니다. `addHook`은 새 이름만 받습니다.

| 이전 등록                                           | 새 등록                                                    |
| -------------------------------------------------- | --------------------------------------------------------- |
| `server.before("workspace.create", handler)`       | `server.addHook("workspace.create.before", asyncHandler)` |
| `server.on("workspace.created", handler)`          | `server.addHook("workspace.create.after", asyncHandler)`  |
| `server.on("workspace.archived", handler)`         | `server.addHook("workspace.archive.after", asyncHandler)` |
| `server.before("agent.create", handler)`           | `server.addHook("agent.create.before", asyncHandler)`     |
| `server.on("agent.created", handler)`              | `server.addHook("agent.create.after", asyncHandler)`      |
| `server.before("agent.session_open", handler)`     | `server.addHook("agent.open.before", asyncHandler)`       |
| `server.on("agent.closed", handler)`               | `server.addHook("agent.close.after", asyncHandler)`       |
| `server.on("agent.archived", handler)`             | `server.addHook("agent.archive.after", asyncHandler)`     |
| `server.on("agent.turn_started", handler)`         | `server.addHook("agent.turn.before", asyncHandler)`       |
| `server.on("agent.turn_ended", handler)`           | `server.addHook("agent.turn.after", asyncHandler)`        |
| `server.on("agent.permission_requested", handler)` | `server.addHook("agent.permission.before", asyncHandler)` |
| `server.on("agent.permission_resolved", handler)`  | `server.addHook("agent.permission.after", asyncHandler)`  |
