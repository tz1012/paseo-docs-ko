---
title: Plugin quickstart
description: Scaffold, install, reload, share, and debug a trusted Paseo plugin.
nav: Plugin quickstart
order: 50
category: Extend
---

# 플러그인 빠른 시작

플러그인은 하나의 Paseo 데몬에 설치된 TypeScript 프로젝트입니다. 그것은 추가할 수 있습니다
[화면 및 사이드바 항목](/docs/reference/plugins#screens-and-sidebar-items),
[작업공간 패널](/docs/reference/plugins#workspace-panels),
[파일 패널](/docs/reference/plugins#file-panels),
[커맨드 센터 아이템](/docs/reference/plugins#command-center-items),
[슬래시 명령](/docs/reference/plugins#slash-commands),
[마크다운 매처](/docs/reference/plugins#markdown-matchers),
[작곡가 항목](/docs/reference/plugins#composer-items),
[새로운 작업공간 항목](/docs/reference/plugins#new-workspace-items),
[작곡가 알약](/docs/reference/plugins#composer-pills),
[타임라인 항목](/docs/reference/plugins#timeline-items),
[테마](/docs/reference/plugins#contribute-a-theme),
[첨부파일 소스](/docs/reference/plugins#add-a-composer-attachment-source),
[수명주기 후크](/docs/reference/plugins#hooks), 그리고
[데몬 측 RPC](/docs/reference/plugins#add-plugin-specific-backend-behavior). 그것은 또한 할 수 있다
[코딩 에이전트를 공급자로 연결](/docs/plugins/providers) 또는 사이드바를
[사용자 정의 사이드바 보기](/docs/plugins/sidebar-views). 모든 Paseo 클라이언트에서 클라이언트 기여 실행
모바일을 포함하여 해당 데몬에 연결됩니다.

찾아보기 [게시된 플러그인](https://paseo.sh/plugins), 데몬에 하나를 설치하십시오.

```bash
paseo plugin add owner/slug
```

아니면 붙여넣기 `owner/slug` **설정 → 플러그인 → 플러그인 소스**로 이동하여 **플러그인 설치**를 선택하세요.
Paseo는 레지스트리의 검토된 아티팩트를 설치합니다. 사용 `git:owner/repository` 또는 전체 Git URL
Git 저장소에서 직접 설치하려는 경우.

## 플러그인 만들기

데몬 머신에서 절대 경로를 사용하십시오.

```bash
paseo plugin init /absolute/path/to/workspace-plugin
cd /absolute/path/to/workspace-plugin
npm install
```

`init` 엄격한 TypeScript 프로젝트를 작성하고 패키지 관리자를 실행하지 않습니다. `npm install` 추가하다
유형 검사 및 테스트에 대한 개발 종속성; Paseo는 플러그인 SDK, React,
런타임 시 React Native, TanStack Query 및 Zod.

스캐폴드는 작동하는 플러그인입니다. 사이드바에서 열리는 화면으로, 요청하는 버튼이 있습니다.
RPC를 통한 인사말을 위한 데몬입니다.

```text
workspace-plugin/
  paseo-plugin.json      # plugin ID and supported Paseo versions
  index.client.tsx       # runs in the Paseo app
  index.server.ts        # runs in a daemon subprocess
  client/greeting.tsx    # the screen component
  client/web.ts          # the only file allowed to touch browser APIs
  server/greeting.ts     # the RPC handler
  shared/greeting.ts     # the RPC contract, imported by both
  package.json
  tsconfig.json
```

각 항목은 기본적으로 기여를 등록하고 정리를 반환하는 하나의 함수를 내보냅니다.
기능. `index.client.tsx` 화면과 화면을 여는 사이드바 항목을 등록합니다.

```tsx
import type { PluginClientContext, PluginSidebarItemProps } from "@getpaseo/plugin/client";
import { SidebarRow } from "@getpaseo/plugin/client/ui";
import { GreetingScreen } from "./client/greeting";

function GreetingItem({ currentScreen, openScreen }: PluginSidebarItemProps) {
  return (
    <SidebarRow
      icon="MessageCircle"
      active={currentScreen?.screenId === "greeting"}
      onPress={() => openScreen({ screenId: "greeting" })}
    />
  );
}

export default function contribute(client: PluginClientContext) {
  client.addScreen({ id: "greeting", title: "Greeting", Component: GreetingScreen });
  client.addSidebarHeaderItem({ id: "greeting", title: "Greeting", Component: GreetingItem });
  return () => {};
}
```

`index.server.ts` 계약에 대한 핸들러를 등록합니다. `shared/greeting.ts`:

```ts
import type { PluginServerContext } from "@getpaseo/plugin/server";
import { createGreeting } from "./server/greeting";
import { greetingRpc } from "./shared/greeting";

export default function contribute(server: PluginServerContext) {
  server.handle(greetingRpc, createGreeting);
  return () => {};
}
```

> **플러그인 RPC 및 구독은 기본적으로 소유자 전용입니다.** `permissions`를 생략한 `defineRpc` 또는 `defineSubscription`에는 `["daemon.manage"]`가 필요합니다. 공동 작업자도 플러그인 UI를 볼 수 있지만, 해당 사용자가 보유한 권한(예: `permissions: ["workspace.read"]` 또는 `["workspace.write"]`)을 선언하지 않으면 모든 호출이 거부됩니다. 핸들러 내부에서는 `context.paseo`를 사용하여 소유자 수준의 `server.paseo` 서비스 계정 대신 호출자의 실시간 권한이 적용되도록 하세요. [데몬 측 RPC](/docs/reference/plugins#add-plugin-specific-backend-behavior)를 참조하세요.

디렉토리는 경계입니다. 아래의 코드 `client/` 앱 번들로만 컴파일됩니다.
`server/` 데몬 번들에만 `shared/` 둘 다에. 해당 라인을 통해 가져오고 추가
루트에 코드 파일을 가져오거나 `node:` 클라이언트 코드의 모듈은 컴파일 오류입니다. 에이
데몬 측 작업이 없는 플러그인은 생략할 수 있습니다. `index.server.ts`; UI가 없는 플러그인은 생략 가능
`index.client.tsx`.

클라이언트 코드는 브라우저뿐만 아니라 휴대폰에서도 실행됩니다. 프로젝트는 DOM 라이브러리 없이 유형 검사를 수행합니다.
so `document` 그리고 `window` 밖에 오류가 있나요? `client/web.ts`, 브라우저를 게이트하는 방법을 보여줍니다.
API 뒤에 `Platform.OS` 네이티브 폴백을 사용합니다. 참조
[크로스 플랫폼 규칙](/docs/reference/plugins#cross-platform-rules) UI를 작성하기 전에.

## 설치하고 사용해 보세요

플러그인은 신뢰할 수 있고 샌드박스 처리되지 않은 코드입니다. 서버 코드 및 준비 명령은 데몬과 함께 실행됩니다.
사용자는 데몬 머신에 액세스하고 클라이언트 코드는 Paseo 앱 내에서 실행됩니다. 플러그인 설치
해당 코드베이스, 해당 종속성 및 향후 업데이트를 신뢰한다는 의미입니다.

설치하려는 데몬의 **설정 → 플러그인**에서 **플러그인 활성화**를 켭니다. 그것은
해당 데몬의 모든 플러그인에 대한 전역 스위치입니다. 역시 뿌리다 `pluginsEnabled` 필드의
데몬의 `config.json`; 파일을 편집한 후 적용하세요. `paseo reload --json`. 자동화된
도구를 켜기 전에 현재 값을 읽고 명시적인 허가를 받아야 합니다.

그런 다음 확인하고 설치하십시오.

```bash
npm run typecheck
paseo plugin install /absolute/path/to/workspace-plugin
paseo plugin ls
```

또는 앱에서 디렉터리를 설치합니다.

1. 대상 호스트에서 **설정 → 플러그인**을 엽니다.
2. 붙여넣기 `/absolute/path/to/workspace-plugin` **플러그인 소스**에 추가하세요.
3. **플러그인 설치**를 선택합니다. 앱은 다음의 플러그인 ID를 사용합니다. `paseo-plugin.json`.

소스 필드는 Git 저장소, npm 패키지 및 플러그인 하위 디렉터리도 허용합니다. 참조
[플러그인 소스](/docs/reference/plugins#plugin-sources) 허용되는 구문 및 해결 방법
규칙. 양식에서 호스트를 업데이트하라는 메시지가 표시되면 설치하기 전에 해당 호스트를 업데이트하십시오. 기존
관리 조치는 계속 사용할 수 있습니다.

설치된 각 플러그인 행에는 해당 상태와 설명이 표시됩니다. 스위치를 사용하여 활성화하거나 비활성화합니다.
설정, 로그, 다시 로드 및 제거를 위한 점 3개 메뉴를 엽니다.

`paseo plugin ls` 플러그인을 다음과 같이 보고해야 합니다. `running`. Paseo를 열고 메뉴에서 **인사말**을 선택하세요.
사이드바를 클릭하고 **인사말 만들기**를 누릅니다. 메시지는 다음을 통해 데몬 하위 프로세스에서 돌아옵니다.
RPC.

사이드바 항목이 누락된 경우 **플러그인 활성화**가 켜져 있는지 확인하세요. 플러그인은 `running`, 그리고
클라이언트는 당신이 설치한 호스트를 보고 있습니다. `paseo plugin logs workspace-plugin` 보여줍니다
로드 오류를 포함한 데몬 측 출력.

## 작업 공간 패널 추가

작업 영역 패널은 에이전트, 터미널 및 파일 옆에 탭으로 열립니다. 만들기 `client/overview.tsx`:

```tsx
import { type PluginWorkspacePanelProps, useWorkspace } from "@getpaseo/plugin/client";
import { useMemo } from "react";
import { Text, View } from "react-native";

export function WorkspaceOverview({ theme, layout, workspaceId }: PluginWorkspacePanelProps) {
  const workspace = useWorkspace(workspaceId, ({ name, directory }) => ({
    name,
    directory,
  }));
  const styles = useMemo(
    () => ({
      screen: {
        flex: 1,
        padding: layout.compact ? 16 : 24,
        gap: layout.compact ? 8 : 12,
        backgroundColor: theme.colors.surface0,
      },
      title: { color: theme.colors.foreground, fontSize: layout.compact ? 20 : 24 },
      label: { color: theme.colors.foregroundMuted },
      detail: { color: theme.colors.foreground },
    }),
    [theme, layout.compact],
  );

  return (
    <View style={styles.screen}>
      <Text style={styles.title}>{workspace?.name}</Text>
      <Text style={styles.label}>Directory</Text>
      <Text style={styles.detail}>{workspace?.directory}</Text>
    </View>
  );
}
```

`useWorkspace` RPC 없이 앱의 캐시된 상태에서 패널이 렌더링하는 필드를 읽고
관련 없는 필드가 변경될 때 다시 렌더링하지 않고. 매 `Text` 그 색을 취한다
`theme.colors`, 그리고 `layout.compact` 간격을 조정하므로 패널은 모든 Paseo 테마와 다른 테마에서 작동합니다.
전화기. 참조 [테마 및 레이아웃](/docs/reference/plugins#theme-and-layout) 토큰 목록의 경우.

패널과 이를 여는 Command Center 항목을 추가하여 등록합니다. `index.client.tsx`:

```tsx
import { WorkspaceOverview } from "./client/overview";

// Inside contribute(client), after the existing registrations:
client.addWorkspacePanel({
  id: "overview",
  title: "Workspace overview",
  icon: "PanelsTopLeft",
  context: "workspace",
  locations: ["workspace", "explorer"],
  Component: WorkspaceOverview,
});
client.addCommandCenterItem({
  id: "open-overview",
  title: "Open workspace overview",
  icon: "PanelsTopLeft",
  context: "workspace",
  onSelect({ workspaceLayout }) {
    workspaceLayout.open({ panelId: "overview" });
  },
});
```

`icon` is a [루시드](https://lucide.dev/icons/) 아이콘 이름, 인라인 SVG 또는 구성 요소. 참조
[아이콘](/docs/reference/plugins#icons).

## 편집하고 다시 로드

소스 변경 사항은 플러그인을 다시 로드할 때만 적용됩니다.

```bash
npm run typecheck
paseo plugin reload workspace-plugin
```

다시 로드하면 이전 플러그인이 중지되고 정리가 실행되며 현재 소스가 컴파일되고 다시 시작됩니다.
실패한 다시 로드는 실패한 상태로 유지되고 오류를 보고합니다. `paseo plugin ls`; 소스 수정하고 다시 불러오기
다시.

작업 영역을 열고 macOS에서는 **⌘K**를 누르고 Windows 및 Linux에서는 **Ctrl+K**를 누른 다음 **열기'를 선택합니다.
작업 공간 개요**. 패널이 작업 공간 탭으로 열립니다.

## 게시된 플러그인 설치

데몬 호스트에서 npm을 사용하여 신뢰할 수 있는 npm 플러그인을 설치합니다.

```bash
paseo plugin install npm:@acme/paseo-review@1.2.0
```

또는 동일한 식별자를 **설정 → 플러그인 → 플러그인 소스**에 붙여넣고 **설치를 선택하세요.
플러그인**. 설치된 행은 매니페스트 ID를 사용하고 동일한 활성화 스위치, 로그, 다시 로드를 제공합니다.
및 디렉터리 플러그인으로 작업을 제거합니다. 획득에는 npm이 필요합니다. 후속 로딩 및
설치된 파일을 다시 로드하십시오.

참조 [플러그인 소스](/docs/reference/plugins#plugin-sources) 식별자 구문의 경우. 공유하려면
나만의 플러그인, 팔로우 [플러그인 게시](/docs/plugins/publishing).

Git 저장소에 게시된 플러그인은 명시적인 Git 속기 또는 URL로 설치됩니다.

```bash
paseo plugin add git:owner/repository
paseo plugin add https://gitlab.com/group/repository.git
paseo plugin add git:owner/monorepo:plugins/workspace
paseo plugin add git:owner/repository --ref main
```

추가 `:relative/path` 플러그인이 저장소 루트 아래에 있을 때. `--ref` 초기를 선택합니다
Git 콘텐츠를 한 번만 사용하세요. 이를 생략하면 기본 HEAD가 설치됩니다. 참조
[소스 참조](/docs/reference/plugins#plugin-sources) 정확한 구문을 위해.

```bash
paseo plugin ls
paseo plugin update workspace-plugin
paseo plugin update --all
```

`ls` 원격지에 접속하지 않고 소스 ID와 현재 설치된 개정판을 보고합니다.
`update` 제안된 npm 또는 Git 개정판을 표시하고 승인을 요청합니다. npm은 최신 버전을 제공합니다
석방; Git은 초기 설치 선택기에 관계없이 현재 기본 HEAD를 제공합니다.
사용 `--check` 미리보기만 하거나 `--yes` 프롬프트 없이 승인합니다.
참조 [CLI 참조](/docs/reference/plugins#cli-reference) 명시적 대상 및 대량의 경우
업데이트.

## 백엔드 로그 읽기

데몬 측 핸들러 및 정리는 일반 노드 로깅을 사용할 수 있습니다.

```ts
console.log("Refreshing issues");
console.error("Issue refresh failed", error);
```

**설정 → 플러그인**에서 플러그인의 점 3개 메뉴를 열어 최근 출력을 읽고
**로그**를 선택하거나 CLI를 사용합니다.

```bash
paseo plugin logs workspace-plugin
paseo plugin logs workspace-plugin --json
```

꼬리에는 다음이 포함됩니다. `[paseo]` 항목 로드, 준비, 중지, 중지, 컴파일 및 로드
실패하고 다시 로드하고 충돌해도 살아남습니다. 클라이언트 측 출력은 앱에 유지됩니다. 참조
[백엔드 출력 디버그](/docs/reference/plugins#debug-backend-output) 보존을 위한 것과 하지 말아야 할 것
로그.

## 다음

- [공급자 플러그인](/docs/plugins/providers): 에이전트를 직접 연결하거나 ACP를 통해 연결, 렌더링
  공급자 소유의 타임라인 항목을 테스트하고 게시합니다.
- [사이드바 보기](/docs/plugins/sidebar-views): Paseo의 사이드바 콘텐츠를 맞춤 React로 교체합니다.
  네이티브 뷰.
- [플러그인 게시](/docs/plugins/publishing): npm, 개인 레지스트리, Git을 통해 공유하거나
  Paseo 플러그인 레지스트리.
- [플러그인 API](/docs/reference/plugins): 모든 기여 유형, 해당 필드, 수명 주기 후크,
  런타임 모듈, 호스트 및 CLI.
- [타입스크립트 SDK](/docs/sdk): 다음과 같이 사용 가능한 작업공간, 에이전트, 공급자 및 구성 API
  `paseo` 클라이언트 및 서버 코드에서.
