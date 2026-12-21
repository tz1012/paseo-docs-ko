---
title: Sidebar views
description: Replace Paseo's sidebar content with your own React Native view.
nav: Sidebar views
order: 52
category: Extend
---

# 사이드바 보기

사이드바 보기는 Paseo의 머리글과 바닥글 사이의 콘텐츠를 대체합니다. 테마 토큰을 받습니다.
활성 엔터티 참조 및 탐색 방법을 사용하고 자체 React Native UI를 렌더링합니다. 설치하다
[사이드바 뷰 예시](https://github.com/getpaseo/paseo/tree/main/plugin-examples/sidebar-views)
프로젝트, 작업 기반 에이전트, 중첩 에이전트 및 레이블 폴더를 사용해 보세요.

## 뷰 등록

```tsx
import type {
  PluginClientContext,
  PluginSidebarViewProps,
  WorkspaceRef,
} from "@getpaseo/plugin/client";
import { useWorkspaces, useWorkspace } from "@getpaseo/plugin/client";
import { Pressable, ScrollView, Text } from "react-native";

function WorkspaceRow({
  reference,
  navigation,
  theme,
}: {
  reference: WorkspaceRef;
  navigation: PluginSidebarViewProps["navigation"];
  theme: PluginSidebarViewProps["theme"];
}) {
  const workspace = useWorkspace(reference);
  if (!workspace) return null;
  return (
    <Pressable onPress={() => navigation.openWorkspace(reference)}>
      <Text style={{ color: theme.colors.foreground }}>{workspace.title ?? workspace.name}</Text>
    </Pressable>
  );
}
function Workspaces({ navigation, theme }: PluginSidebarViewProps) {
  const workspaces = useWorkspaces({ orderBy: "name" });
  return (
    <ScrollView>
      {workspaces.map((reference) => (
        <WorkspaceRow
          key={reference.key}
          reference={reference}
          navigation={navigation}
          theme={theme}
        />
      ))}
    </ScrollView>
  );
}
export default function contribute(client: PluginClientContext) {
  return client.addSidebarView({ id: "workspaces", title: "My workspaces", Component: Workspaces });
}
```

등록하면 **설정 → 사이드바 → 사이드바 보기**에 옵션이 추가됩니다. 사용자가 선택합니다.
플러그인을 설치하면 현재 보기가 선택된 상태로 유지됩니다. 헤더 탐색, 플러그인 헤더 항목,
설명선과 바닥글은 계속 표시됩니다. 누락되거나 비활성화된 보기는 기본 보기로 대체됩니다.
던지는 보기에는 **기본 보기 사용**이 포함된 자리 표시자가 표시됩니다.

뷰는 연결된 호스트 전체에서 한 번 렌더링됩니다. `active.workspace` 그리고 `active.agent` 심판이거나
`null`. 사용 `navigation.openWorkspace`, `openAgent`, `openTerminal` or `openProject` 심판과 함께;
`openProject` 새 작업공간 흐름을 시작합니다. 탐색을 수행하면 컴팩트 사이드바가 닫힙니다. 전화
`dismiss()` 탐색 후에는 직접 구현합니다.

## 쿼리 참조, 각 행 읽기

`useWorkspaces`, `useAgents`, `useProjects` 그리고 `useTerminals` 불변의 참조 배열을 반환합니다.
심판은 `kind`, `hostId`, `id` 그리고 크로스 호스트 `key`. 같은 존재가 같은 것을 동결 상태로 유지합니다.
앱 세션에 대한 참조입니다. 그것을 전달 `useWorkspace`, `useAgent`, `useProject` or `useTerminal`
행 내부. 삭제된 엔터티가 반환됩니다. `null`.

```tsx
const projects = useProjects({ orderBy: "displayName" }); // Includes empty projects.
const agents = useAgents({
  hosts: [hostId],
  where: (agent) => agent.workspace.key === workspaceRef.key,
  orderBy: ["lastActivityAt", "desc"],
});
const folders = useWorkspaces({
  groupBy: (workspace) => workspace.labels, // A workspace can appear in several folders.
});
```

모든 쿼리가 허용됩니다. `hosts` (서버 ID), `where`, `orderBy` 그리고 `groupBy`. 생략 `hosts` 쿼리하다
연결된 모든 호스트. `orderBy` 스냅샷 필드를 허용합니다. `[field, "asc" | "desc"]`, or a
비교기. Null 필드는 마지막으로 정렬됩니다. 비교기를 저렴하게 유지하십시오. 데이터가 변경되면 실행됩니다.
`groupBy` 문자열을 반환합니다. `{ key, title?, color? }`, 또는 이들의 배열입니다. 그룹화된 결과에는
`key`, `title`, `color` 그리고 `items`. 그룹은 정렬 후 첫 번째 표시를 따릅니다. 중복 키
첫 번째 제목을 사용하세요. 빈 배열은 항목을 그룹에 넣지 않습니다.

변경되지 않은 참조 시퀀스는 배열 ID를 유지합니다. 그룹은 다음과 같은 경우에도 정체성을 유지합니다.
메타데이터와 항목 순서는 동일하게 유지됩니다. 작업공간 상태 변경은 해당 행을 업데이트하지 않고 업데이트합니다.
목록을 다시 렌더링합니다. 그룹화 변경은 영향을 받는 그룹을 업데이트합니다. 인라인 쿼리 개체
및 기능은 구독을 직접 관리하지 않고도 작동됩니다.

엔터티 후크는 선택기와 선택적 동등 기능을 허용합니다.

```tsx
const workspace = useWorkspace(ref); // Interned snapshot, compared by identity.
const name = useWorkspace(ref, (item) => ({ title: item.title })); // Shallow equality.
const selected = useWorkspace(ref, selector, equals);
```

선택기가 없으면 사용자 정의 동등성은 스냅샷을 수신합니다. 선택기를 사용하면 선택 항목을 받습니다.
기존 작업 공간 패널은 계속해서 호스트-로컬 문자열 ID를 전달할 수 있습니다. `useWorkspace` 그리고
`useAgent`. 호스트에 걸쳐 있는 뷰에 대한 참조를 선호합니다. `useHosts()` 기존의 것을 유지합니다
`serverId`, `label` 그리고 연결 `status` 필드.

작업공간 스냅샷에는 다음이 포함됩니다. `project` (프로젝트에 속하지 않는 작업공간의 경우 null) `pinnedAt`,
`labels`, `metadata`, `background`, `branch`, `lastPromptAt`, `parentAgent` 그리고 `createdAt` (무효
이전 호스트). `parentWorkspace` 심판이다
동일한 호스트에서 에이전트가 이 작업 영역을 만든 작업 영역입니다. 이 앱에는 Paseo 0.18이 필요합니다.
루트 작업공간의 경우 호스트가 상위 항목을 기록하지 않으면 null입니다. 상위 항목이 보관될 수 있으므로 `useWorkspace` 할 수 있다
null을 반환합니다. Nest 파견 작업 공간
`useWorkspaces({ where: (item) => item.parentWorkspace?.key === reference.key })`. 사용
`indicator` 그리고 현지화된 `indicatorLabel` Paseo가 보여주는 상태를 표시합니다. `status` 원시 데몬으로 남아 있음
상태. 에이전트 스냅샷에는 작업 영역과 상위 참조가 포함됩니다. `background`, 그리고
`backgroundWork.count`. 프로젝트 스냅샷은 다음을 제공합니다.
`displayName`, `rootPath`, `kind` 그리고 `iconRevision`.

## 터미널 나열

터미널 예에서는 호스트를 선택하고, 해당 터미널을 나열하고, 터미널 탭에 초점을 맞춘 다음 닫습니다.
손잡이를 통해 터미널. `useTerminals({ hosts: [hostId] })` 호스트 광고가 필요합니다
`terminalCollection`. 지원되지 않는 쿼리에 대해 터미널 리더에서 업데이트 호스트 오류가 발생합니다.
호스트; 다른 엔터티 후크는 계속 작동합니다. 오류 경계 외부에 호스트 선택을 유지하여
사용자는 다른 호스트를 선택할 수 있습니다. 생략 `hosts` 연결된 모든 호스트에 기능이 필요합니다.

터미널 스냅샷에는 다음이 포함됩니다. `workspace`, `title`, `isScript` 그리고 `createdAt`. 터미널이 살아있다
타임스탬프 추적 이전의 작업자가 `createdAt: null`. 스크립트 소유권은 다음과 같습니다.
작업공간 스크립트 런타임 항목. 호스트 관찰은 터미널 생성, 폐쇄, 제목을 따릅니다.
마지막 플러그인 가입자가 떠날 때 변경하고 다시 연결하고 해제합니다.

## 심판에 따라 행동

`usePaseo()` 참조 기반 작업을 참조의 호스트로 라우팅합니다.

```tsx
const paseo = usePaseo();
await paseo.workspaces.ref(workspaceRef).setPinned(true);
await paseo.workspaces.ref(workspaceRef).setLabel("Later", { assigned: true });
await paseo.workspaces.ref(workspaceRef).setLabel("Inbox", { assigned: false });
await paseo.workspaces
  .ref(workspaceRef)
  .setMetadata({ issues: ["https://github.com/org/repo/issues/1"] });
paseo.projects.ref(projectRef).open();
await paseo.projects.ref(projectRef).createWorkspace();
paseo.terminals.ref(terminalRef).focus();
await paseo.terminals.ref(terminalRef).kill();
```

작업공간 및 에이전트 핸들은 기존 방법을 유지합니다. 새 라벨을 지정하면 라벨이 생성됩니다.
기존 레이블을 할당하면 해당 색상이 유지됩니다. 라벨 폴더 예시는 대상을 추가합니다.
소스를 제거하기 전에 실패한 할당은 원래 폴더를 유지합니다. 그것은 소유하고 있습니다
동작 및 오류 표시를 이동합니다.

## 기기에서 레이아웃 선택 유지

정의하다 [설정 문서](/docs/reference/plugins#settings-screens) 와 `scope: "device"` 접힌 경우
폴더 또는 수동 주문. `useSettings` 동일한 개정 기반 API를 통해 읽고 씁니다.
호스트 설정으로. 장치 문서는 설치 및 설정 ID에 속하며 계속 유지됩니다.
앱이 실행되고 해당 설치의 클라이언트 표면 전체에서 공유됩니다. 동기화되지 않았습니다
다른 장치에. 사용 `scope: "host"` 데이터 클라이언트의 경우 데몬을 통해 공유해야 합니다.

## 앱의 밀도를 일치시키세요

React Native 프리미티브를 사용하여 렌더링합니다. SDK는 사이드바 보기 행, 섹션, 목록을 내보내지 않습니다.
배지 또는 드래그 도우미. 기존 머리글/바닥글 항목 키트는 별도의 표면입니다.

조밀한 행의 경우 최소 높이 28, 가로 패딩 12, 12포인트 기본 레이블을 사용합니다.
16포인트 라인 높이와 11포인트 보조 라벨이 있습니다. 다음과 같은 제공된 토큰을 사용하세요.

| 행 요소                      | 테마 토큰              |
| -------------------------------- | ------------------------ |
| 기본 라벨                    | `colors.foreground`      |
| 보조 라벨, 섹션 제목 | `colors.foregroundMuted` |
| 선택한 행 채우기                | `colors.surface2`        |
| 구분 기호                        | `colors.border`          |
| 액션 또는 포커스 악센트           | `colors.accent`          |
| 성공 지표                | `colors.statusSuccess`   |
| 입력 표시가 필요합니다            | `colors.statusWarning`   |
| 실패 표시기                | `colors.statusDanger`    |

누를 수 있는 행에 접근 가능한 라벨을 지정하고 터치 레이아웃에 컨트롤을 표시합니다. 예제에서는 다음을 사용합니다.
플러그인 소유 구성요소와 뷰에 전달된 토큰만 해당됩니다.
