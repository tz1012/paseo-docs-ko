---
title: Migrate a plugin to runtime entries
description: Mechanical migration from a mixed plugin entry to explicit client and server entries.
nav: Migration
order: 50
category: Reference
---

# 플러그인을 런타임 진입점으로 마이그레이션하기

이 가이드를 사용하여 Paseo 0.7 이하 버전용으로 작성된 플러그인을 0.8에서 도입된 현재의
클라이언트/서버 진입점 형식으로 업데이트하세요.

플러그인 디렉터리를 작업 디렉터리로 사용하는 코딩 에이전트에게 이 페이지를 전달하세요. 단계를
순서대로 실행하세요. 호환성 진입점은 남겨 두지 마세요.

## 1. 기존 코드 분류하기

기존 구조에서 시작합니다.

```text
my-plugin/
  paseo-plugin.json
  package.json
  tsconfig.json
  index.ts
  greeting.client.tsx
  greeting.server.ts
  greeting.shared.ts
```

완성된 구조는 다음과 같습니다.

```text
my-plugin/
  paseo-plugin.json
  package.json
  tsconfig.json
  index.client.tsx
  index.server.ts
  client/greeting.tsx
  server/greeting.ts
  shared/greeting.ts
```

플러그인에 필요한 진입점만 만드세요. 적어도 하나는 필요합니다. 구성 요소와 클라이언트 콜백에는
클라이언트 진입점이 필요합니다. RPC 핸들러와 Node API에는 서버 진입점이 필요합니다.

## 2. 파일과 디렉터리 이름 바꾸기

다음 규칙을 정확히 적용하세요.

1. 혼합된 루트 진입점을 `index.client.tsx`, `index.server.ts` 또는 둘 다로 교체하세요.
2. 모든 `name.client.ts` 또는 `name.client.tsx`를 `client/name.ts` 또는 `client/name.tsx`로 옮기세요.
3. 모든 `name.server.ts` 또는 `name.server.tsx`를 `server/name.ts` 또는 `server/name.tsx`로 옮기세요.
4. 모든 `name.shared.ts` 또는 `name.shared.tsx`를 `shared/name.ts` 또는 `shared/name.tsx`로 옮기세요.
5. 중첩된 기능 디렉터리는 해당 런타임 디렉터리 아래에 유지하세요.
6. 파일을 옮길 때마다 상대 가져오기 경로를 갱신하세요.
7. `paseo-plugin.json`, `package.json`, `tsconfig.json`은 루트에 유지하세요.
8. 기존 루트 진입점을 삭제하세요. Paseo는 이를 로드하지 않습니다.

디렉터리가 컴파일러 경계를 결정합니다. `client/` 아래 파일은 앱 번들에만, `server/` 아래 파일은
데몬 번들에만, `shared/` 아래 파일은 양쪽 모두에 컴파일됩니다. `*.client.tsx` 같은 파일 이름
접미사는 더 이상 의미가 없으며, 플러그인 루트에 코드 모듈이 남아 있으면
컴파일 오류가 발생합니다.

## 3. 모든 등록 옮기기

이 표를 전체 등록 체크리스트로 사용하세요.

| 기존 등록 및 위치                                                                 | 새 등록 및 위치                                                              |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 기존 루트 진입점의 `plugin.handle(contract, handler)`                                      | `index.server.ts`의 `server.handle(contract, handler)`                                    |
| 기존 루트 진입점의 `plugin.addSurface(id, Component)`                                      | `index.client.tsx`의 `client.addScreen({ id, title, Component })`                          |
| 기존 루트 진입점의 `plugin.addSidebarItem({ id, title, icon, surface })`                    | `index.client.tsx`의 `client.addSidebarHeaderItem({ id, title, Component })`; [사이드바 항목](reference#sidebar-items) 참조 |
| 새 사이드바 푸터 기여                                                               | `index.client.tsx`의 `client.addSidebarFooterItem({ id, title, Component })`              |
| 새 사이드바 대체 보기                                                               | `index.client.tsx`의 `client.addSidebarView({ id, title, Component })`; [사이드바 보기](sidebar-views) 참조 |
| 사이드바 작업공간 행의 새 배지 | `index.client.tsx`의 `client.addWorkspaceRowBadgeItem({ id, title, icon, Component })`; [작업공간 행 배지 항목](reference#workspace-row-badge-items) 참조 |
| 새 파일 패널 기여                                                                   | `index.client.tsx`의 `client.addFilePanel(panel)`                                         |
| 기존 루트 진입점의 `plugin.addWorkspacePanel(panel)`                                       | `index.client.tsx`의 `client.addWorkspacePanel(panel)`                                    |
| `context: "agent"`가 있는 에이전트 패널                                                  | `index.client.tsx`의 `client.addAgentPanel(panel)`; `context` 생략                        |
| 기존 루트 진입점의 `plugin.addCommandCenterItem(item)`                                     | `index.client.tsx`의 `client.addCommandCenterItem(item)`                                  |
| 새 키보드 단축키 기여                                                                     | `index.client.tsx`의 `client.addAction(action)` 및 `client.addKeybinding(binding)`; [작업 및 키보드 단축키](reference#actions) 참조 |
| 기존 루트 진입점의 `plugin.addClientSlashCommand(command)`                                 | `index.client.tsx`의 `client.addSlashCommand(command)`                                    |
| 기존 루트 진입점의 `plugin.addClientSide(fn)`                                              | 래퍼를 삭제하고 `fn`의 본문을 기본 클라이언트 진입점 함수로 옮기세요        |
| 기존 클라이언트 콜백 안의 `client.addComposerPill(pill)`                                 | `index.client.tsx` 또는 가져온 `client/` 함수 안의 `client.addComposerPill(pill)` |
| 새 선언형 작성기 필 기여 | `index.client.tsx`의 `client.addComposerPillItem({ id, title, Component })`. [작성기 필](reference#composer-pills) 참고 |
| 새 작성기 항목 기여 | `index.client.tsx`의 `client.addComposerItem(item)`. [작성기 항목](reference#composer-items) 참고 |
| 새 작업공간 항목 기여 | `index.client.tsx`의 `client.addNewWorkspaceItem(item)`. [새 작업공간 항목](reference#new-workspace-items) 참고 |
| 새 헤더 기여 | `client.addHeaderButton({ id, workspaceId, button })` |
| 기존 루트 진입점의 `plugin.addAttachmentSource(source)`                                    | `index.client.tsx`의 `client.addAttachmentSource(source)`                                 |
| 새 설정 화면 기여                                                              | `index.client.tsx`의 `client.addSettingsScreen(screen)`; [설정 화면](reference#settings-screens) 참조 |
| 기존 루트 진입점의 `plugin.addTheme(theme)`                                                | `index.client.tsx`의 `client.addTheme(theme)`                                             |
| 기존 루트 진입점의 `plugin.addTimelineTransformer(transformer)`                            | `index.client.tsx`의 `client.addTimelineTransformer(transformer)`                         |
| 기존 루트 진입점의 `plugin.addTimelineRenderer(renderer)`                                  | `index.client.tsx`의 `client.addTimelineRenderer(renderer)`                               |
| 새 채팅 바닥글 항목 기여                                                                  | `index.client.tsx`의 `client.addChatFooterItem({ id, Component })`; [채팅 바닥글 항목](reference#chat-footer-items) 참조 |
| 공유 파일의 `import { defineRpc, defineAttachmentSource } from "@getpaseo/plugin/server"` | `import { defineRpc, defineAttachmentSource } from "@getpaseo/plugin"`                     |
| `ZodOutput<typeof contract.input>` 핸들러 매개변수 유형                                    | `@getpaseo/plugin`의 `RpcInput<typeof contract>`, 반환 유형에는 `RpcOutput` 사용          |

`addSidebarItem`를 대체하는 화면을 해당 항목의 `id`로 등록해 저장된 링크가 계속 작동하도록 하세요. `/plugin/<plugin>/sidebar/<id>` 링크와 이전 `/plugin/<plugin>/<id>` 링크는 해당 `id`의 `addSidebarItem`을 열고, 없으면 해당 `id`의 화면을 엽니다.

클라이언트 진입점에서는 `@getpaseo/plugin/client`의 `PluginClientContext`를, 서버 진입점에서는
`@getpaseo/plugin/server`의 `PluginServerContext`를 가져오세요. 기존 컨텍스트 유형의 가져오기는
제거하세요. 클라이언트 등록은 멱등성을 갖는 제거 함수를 반환하지만, 헤더 버튼과 작성기 필은
`{ update, remove }` 핸들을 반환합니다. 플러그인이 종료 정리 전에 호출하는 제거 함수는 유지하세요.
Paseo는 진입점의 정리 함수가 실행된 후 남아 있는 등록을 제거합니다.

### 0.13의 패널 props

모든 패널 종류는 [매개변수, 리비전 및 유지되는 탭 상태](./reference.md#workspace-panels)를 공유합니다.

| 이전 API                                                                | 대체 API                                         |
| ----------------------------------------------------------------------- | ------------------------------------------------ |
| 작업공간/에이전트 `context` prop                                        | 등록할 때 종류를 선택합니다.                     |
| 에이전트 `agentId` prop                                                 | `params.agentId`                                 |
| `addWorkspacePanel({ context: "workspace", ... })`                    | `addWorkspacePanel({ ... })`                     |
| `addWorkspacePanel({ context: "agent", ... })`                        | `addAgentPanel({ ... })`                         |
| 베타 파일 `location.lineStart`, `location.lineEnd`, `location.revision` | `params.lineStart`, `params.lineEnd`, `revision` |
| 베타 `PluginFileTab`, `PluginFileLocation`                              | `PluginTab`, `PluginFilePanelParams`             |

0.12 별칭은 2027-04-23 이후 제거될 때까지 사용할 수 있습니다. 베타 파일 API는 즉시 변경됩니다.
새 API를 채택할 때는 `requirements.paseo`를 `>=0.13.0`으로 선언하세요.

### 작성기 필

플러그인 프로젝트의 `@getpaseo/plugin` 종속성을 업데이트한 다음 `npm run typecheck`를 실행하세요.
이전 기여에는 필수 `button` 필드가 없고, `PluginComposerPillProps`는 더 이상 내보내지 않으며,
새 등록을 함수처럼 호출하면 TypeScript 오류가 발생합니다. 이전 SDK에 고정된 프로젝트는 여전히
이전 계약을 기준으로 검사됩니다. 플러그인을 설치하거나 다시 불러와도 TypeScript 타입 검사기는
실행되지 않습니다.

필의 `Component`를 `button.icon`과 `button.label`로 교체하고, `title`은 `button` 안으로,
`onPress`는 `button.behavior` 안으로 옮기세요. 정리 코드는 반환된 함수를 호출하는 방식에서
`.remove()` 메서드를 호출하는 방식으로 바뀝니다.

```tsx
const pill = client.addComposerPill({
  id: "review",
  workspaceId,
  agentId,
  button: {
    title: "Open review",
    icon: "Scan",
    label: "Review",
    behavior: { kind: "action", onPress: openReview },
  },
});

pill.update({ label: "Review · 3", visible: true });
// Client entry cleanup:
pill.remove();
```

이전 구성 요소의 동적 텍스트는 모델 또는 SDK 구독에서 발생하는 업데이트로 옮기세요. 사용자 지정
아이콘 구성 요소는 계속 훅을 사용할 수 있습니다. 작성기 필은 항상 아이콘과 레이블을 표시하며
메뉴와 팝오버에는 갈매기표가 추가됩니다. 메뉴, 팝오버, 표시 여부는 [버튼](./reference.md#button-descriptor)을
참조하세요.

## 4. 가져오기 분리하기

훅(`usePaseo`, `useRpc`, `useSettings`, `useAgent`, `useWorkspace`)과 클라이언트 기여 유형을
`@getpaseo/plugin`에서 `@getpaseo/plugin/client`로 옮기세요. `Icon`은
`@getpaseo/plugin/client/ui`로 옮기세요. 서버 컨텍스트와 수명 주기 계약은
`@getpaseo/plugin/server`에서 가져옵니다. 공유 도우미(`defineRpc`, `defineSettings`,
`defineAttachmentSource`), 스키마 및 일반 데이터 유형은 루트에 유지합니다. 유형 가져오기에도 같은 규칙이
적용됩니다. 전체 계약은 [런타임 모듈](reference#runtime-modules)을 확인하세요.

나머지 SDK 하위 경로도 소유 런타임 아래로 옮기세요.

| 기존 진입점 | 현재 진입점 |
| -------------------------------------- | ---------------------------------- |
| `@getpaseo/plugin/react-native` | `@getpaseo/plugin/client/ui` |
| `@getpaseo/plugin/client/react-native` | `@getpaseo/plugin/client/ui` |
| `@getpaseo/plugin/ui` | `@getpaseo/plugin/client/ui` |
| `@getpaseo/plugin/provider` | `@getpaseo/plugin/server/provider` |
| `@getpaseo/plugin/acp` | `@getpaseo/plugin/server/acp` |

0.8 이전 진입점과 기존 `@paseo/plugin` 스코프는 제거되었습니다. `/client/host`는 Paseo 앱 통합 전용이며
플러그인 작성자가 가져와서는 안 됩니다.

클라이언트 진입점은 `client/`, `shared/` 및 클라이언트에서 안전하게 사용할 수 있는 패키지만 가져옵니다. 서버 진입점은
`server/`, `shared/` 및 서버에서 안전하게 사용할 수 있는 패키지만 가져옵니다. 클라이언트 진입점이나 그 진입점에서
도달할 수 있는 코드에 `node:` 가져오기가 있으면 컴파일 오류가 발생합니다. 등록을 연결하려는 목적으로만 구성 요소를
서버 진입점에 가져오지 마세요. 해당 등록은 클라이언트 진입점에 있어야 합니다.

### v0.13의 UI 가져오기

모든 Paseo UI 구성 요소와 UI 훅에는 `/client/ui`를 사용하세요. 더 이상 권장되지 않는
`/client/react-native` 진입점은 0.12 플러그인을 위해 `useRevealedText(text, phase): string`을
2027-04-20 이후 제거될 때까지 유지합니다. 이 훅은 더 이상 권장되지 않으며 `/client/ui`에서는
내보내지 않습니다.

속도를 조절해 표시하는 타임라인 텍스트의 경우 `useRevealedText(text, phase)`와 이를 감싸는 `Text`를
`/client/ui`의 `<StreamedText text={text} phase={phase} style={style} />`로 교체하세요.
플러그인 설정 제목에는 `SettingsSection`을 사용하세요. `SettingsGroup`은 더 이상 권장되지 않습니다.

### v0.15의 공급자 옵션

공급자 플러그인에는 하나의 구성 레코드인 `providerOptions`가 있으며, 어떤 키에 작성기 제어 항목을
표시할지 설명합니다. 여전히 `settings`를 보고하는 공급자도 v0.15에서는 작동합니다. Paseo는 각 설정의
`id`를 옵션 키로, 각 `value`를 해당 옵션으로 읽고 변경 사항을 `changes.providerOptions`와
`changes.settings` 양쪽에 보냅니다. 이 호환 계층이 2027-05-01 이후 삭제되기 전에 `settings`를
제거하세요.

| 이전 API | 대체 API |
| ---------------------------------------------- | -------------------------------------------------------------------------- |
| `session.config`의 `settings: ProviderSetting[]` | `controls: ProviderOptionControl[]`와 `providerOptions` |
| 설정 `id` | 제어 항목 `key` |
| 설정 `value` | `providerOptions[key]`. 제어 항목 자체에는 값이 없음 |
| 선택 설정 `options: { label, value }[]` | 선택 제어 항목 `choices: { value, label, description? }[]` |
| 아이콘이나 기본값이 없는 설정 | 제어 항목 `icon`(Lucide 이름)과 `defaultValue` |
| `session.configure`의 `changes.settings` | `changes.providerOptions`. `null`은 키를 기본값으로 되돌림 |
| `session.open`의 `config.settings` | `config.providerOptions` |
| `ProviderSetting` 타입 | `ProviderOptionControl` |
| `agent.create.before`의 `config.featureValues` | `config.providerOptions`. 반환된 `featureValues` 변경도 계속 적용됨 |

### v0.16의 턴 기록

`agent.turn.after`는 v0.13부터 빈 `timeline`을 보냈으며 SDK 타입에서는 더 이상 이를 선언하지 않습니다.
`event.timeline`을 읽는 플러그인은 이제 타입 검사에 실패합니다. 대신 에이전트에서 턴을 읽으세요.

```ts
const turn = await context.paseo.agents
  .ref(event.agent.id)
  .timeline.refetch({ direction: "tail", limit: 1, wholeTurns: true });
const items = turn.entries.filter((entry) => entry.turnId === event.turnId).map(({ item }) => item);
```

필터는 다른 플러그인이 보낸 후속 작업처럼 이 턴이 끝난 뒤 시작된 턴의 항목을 제거합니다. 그런 턴이 이미 시작했거나 `event.turnId`가 `null`이면 목록이 비어 있습니다.

이전 SDK를 기준으로 빌드한 플러그인은 2027-05-31 이후에 제거될 때까지 `timeline: []`을 계속 받습니다.

### v0.18의 openPanel

`openPanel`은 더 이상 권장되지 않으며 2027-05-01 이후 제거될 때까지 계속 작동합니다. [작업공간 레이아웃](./reference.md#workspace-layout) 핸들을 통해 패널을 열고, 이 핸들을 사용할 때는 `requirements.paseo`를 `>=0.19.0`으로 선언하세요.

`openPanel`은 작업공간도 표시합니다. 핸들은 레이아웃만 배치합니다. 화면이나 작업공간 외부의 다른 위치에서는 `open`을 호출한 다음 `navigation.openWorkspace`를 호출하세요.

| 이전 API | 대체 API |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| `openPanel("review")`, 작업공간 패널 | `workspaceLayout.open({ panelId: "review" })` |
| `openPanel("review")`, 에이전트 패널 | `workspaceLayout.open({ panelId: "review", params: { agentId: agent.id } })` |
| `openPanel("review", { location: "explorer" })` | `workspaceLayout.open({ panelId: "review" }, { placement: { type: "explorer" } })` |
| `client.openPanel("review", { workspaceId, agentId })` | `client.workspaceLayout(workspaceId).open({ panelId: "review", params: { agentId } })` |

## 5. 불완전한 마이그레이션 오류 알아보기

| 컴파일 또는 로드 오류                                                                                                     | 의미와 해결 방법                                                                                                           |
| -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `This plugin has no requirements.paseo`                                                                                    | 마이그레이션을 완료하고 7단계에서 범위를 선언하세요.                                                                   |
| `This plugin was made for an older version of Paseo`                                                                       | 디렉터리에 여전히 기존 루트 진입점만 있습니다. 런타임 진입점을 만들고 등록을 옮긴 다음 기존 파일을 삭제하세요.    |
| `Plugin entry points are missing: expected index.client.ts or index.client.tsx and/or index.server.ts or index.server.tsx` | 지원되는 진입점이 없습니다. 정확한 파일 이름으로 적어도 하나를 추가하세요.                                                               |
| `server-only module cannot be imported into the plugin client bundle: <file>`                                              | 클라이언트 가져오기가 `server/`에 도달합니다. 호출을 RPC 뒤로 옮기고 해당 계약을 `shared/`에서 가져오세요.                    |
| `client-only module cannot be imported into the plugin server bundle: <file>`                                              | 서버 가져오기가 `client/`에 도달합니다. 해당 등록과 가져오기를 클라이언트 진입점으로 옮기세요.                                 |
| `Plugin modules belong in client/, server/, or shared/: <file>`                                                            | 코드 모듈이 여전히 플러그인 루트에 있습니다. 해당 디렉터리로 옮기고 가져오기 경로를 수정하세요.                       |
| `Node module cannot be imported into the plugin client bundle: node:<name> imported by <file>`                             | 클라이언트 코드가 Node API를 가져옵니다. 작업을 `server/`로 옮기고 `shared/`에서 RPC를 노출한 다음 클라이언트에서 호출하세요. |
| TypeScript에서 `PluginContext`, `addClientSide` 또는 `addClientSlashCommand`가 없다고 보고함                        | 위 표에 따라 기존 컨텍스트 유형과 등록을 교체하세요.                                                    |

## 6. 실제 예제: `plugin-examples/local-plugin`

진입점 파일과 가져오기 경로만 변경합니다. 구성 요소와 핸들러 본문은 수정 없이 옮깁니다.

변경 전:

```text
local-plugin/
  index.ts
  main.client.tsx
  increment.server.ts
  increment.shared.ts
```

```ts
// index.ts
import type { PluginContext } from "@getpaseo/plugin";
import { contributeClient, ExamplePanel } from "./main.client";
import { increment } from "./increment.server";
import { incrementRpc } from "./increment.shared";

export default function contribute(plugin: PluginContext) {
  plugin.handle(incrementRpc, increment);
  plugin.addWorkspacePanel({
    id: "counter",
    title: "Plugin counter",
    icon: "Blocks",
    context: "workspace",
    locations: ["workspace", "explorer"],
    Component: ExamplePanel,
  });
  plugin.addCommandCenterItem({
    id: "open-counter",
    title: "Open plugin counter",
    icon: "Blocks",
    context: "workspace",
    onSelect({ openPanel }) {
      openPanel("counter");
    },
  });
  plugin.addClientSide(contributeClient);
  return () => {};
}
```

변경 후:

```text
local-plugin/
  index.client.tsx
  index.server.ts
  client/main.tsx        # was main.client.tsx
  server/increment.ts    # was increment.server.ts
  shared/increment.ts    # was increment.shared.ts
```

```tsx
// index.client.tsx
import type { PluginClientContext } from "@getpaseo/plugin/client";
import { contributeClient, ExamplePanel } from "./client/main";

export default function contribute(client: PluginClientContext) {
  client.addWorkspacePanel({
    id: "counter",
    title: "Plugin counter",
    icon: "Blocks",
    context: "workspace",
    locations: ["workspace", "explorer"],
    Component: ExamplePanel,
  });
  client.addCommandCenterItem({
    id: "open-counter",
    title: "Open plugin counter",
    icon: "Blocks",
    context: "workspace",
    onSelect({ openPanel }) {
      openPanel("counter");
    },
  });
  return contributeClient(client);
}
```

```ts
// index.server.ts
import type { PluginServerContext } from "@getpaseo/plugin/server";
import { increment } from "./server/increment";
import { incrementRpc } from "./shared/increment";

export default function contribute(server: PluginServerContext) {
  server.handle(incrementRpc, increment);
  return () => {};
}
```

옮긴 파일 내부의 가져오기 경로 변경:

```diff
 // client/main.tsx
-import { incrementRpc } from "./increment.shared";
+import { incrementRpc } from "../shared/increment";

 // server/increment.ts
-import { incrementRpc } from "./increment.shared";
+import { incrementRpc } from "../shared/increment";
```

`contributeClient`는 이미 `PluginClientContext`를 받아 정리 함수를 반환했으므로, 클라이언트 진입점은
이를 직접 호출하고 그 정리 함수를 반환합니다. `addClientSide` 콜백에서 필이나 구독도 등록했던
플러그인은 해당 코드를 유지합니다. 래퍼만 제거됩니다.

## 7. Paseo 요구 사항 선언하기

진입점과 가져오기 마이그레이션을 마친 뒤 `paseo-plugin.json`에 최소 런타임 버전을 추가하세요.

```json
{
  "id": "my-plugin",
  "requirements": { "paseo": ">=0.8.0" }
}
```

기존 ID와 빌드 명령은 유지하세요. `requirements.paseo`가 없으면 `<0.8.0`을 의미하므로 파일을 옮겼더라도
Paseo 0.8 이상은 플러그인을 거부합니다. 필드만 추가한다고 코드가 마이그레이션되는 것은 아닙니다. 로컬
`@getpaseo/plugin` 개발 종속성을 대상 버전으로 업데이트하고 타입 검사 전에 종속성을 다시 설치하세요.

범위와 시험판 의미는 [요구 사항](reference#requirements)을 확인하세요.

## 8. 마이그레이션 검증하기

다음을 실행하세요.

```bash
npm run typecheck
paseo plugin reload <plugin-id>
paseo plugin ls
```

오류 없이 `running` 상태여야 합니다. 모든 기여를 실행해 보세요. RPC가 있는 플러그인은 클라이언트
동작을 호출하고 서버 결과를 확인하세요. 클라이언트 전용 플러그인은 서버 프로세스 없이 기여가
로드되는지 확인하세요. 저장해 둔 등록 제거 함수를 두 번 호출하고 두 번째 호출은 아무 작업도 하지 않는지 확인하세요.
