---
title: Plugin reference
description: Local plugin files, client and server runtimes, platform limits, contributions, RPCs, lifecycle, hosts, and CLI commands.
nav: API reference
order: 48
category: Reference
---

# 플러그인 참조

첫 플러그인을 만들려면 [플러그인 빠른 시작](/docs/plugins)부터 시작하세요.

기존 플러그인을 마이그레이션하려면 별도의 [런타임 진입점 마이그레이션 가이드](/docs/plugins/migration)를 따르세요.

로컬 플러그인은 하나의 Paseo 데몬에 설치되는 디렉토리 소스입니다. 플러그인은 다음 기능을 제공할 수 있습니다.

- Paseo 클라이언트의 React Native 화면과 사이드바 헤더/푸터 항목
- 사이드바 목록을 대체하는 [사이드바 보기](/docs/plugins/sidebar-views)와 작업공간 행의 [배지](#workspace-row-badge-items)
- 작업공간 탭으로 열리는 작업공간 및 에이전트 패널과 해당 탭의 [레이아웃](#workspace-layout)
- 일치하는 파일을 보거나 편집하는 [파일 패널](#file-panels)
- Command Center의 전역, 작업공간 및 에이전트 작업과 [키보드 단축키](#actions)
- 메시지 작성기의 슬래시 명령, [제어 항목](#composer-items), 필, 검색 가능한 외부 리소스
- 작업공간 헤더의 [버튼](#header-buttons)과 새 작업공간 화면의 [필드](#new-workspace-items)
- Settings → Appearance의 [설정 화면](#settings-screens), 밝은 테마와 어두운 테마
- 변환하거나 데몬에서 푸시하는 에이전트 타임라인 행과 스크롤되는 채팅 하단의 [채팅 바닥글 항목](#chat-footer-items)
- 데스크톱, 웹, 모바일 클라이언트에 전달되며 탭했을 때 열 대상을 직접 지정할 수 있는 [알림](#notifications)
- 데몬 옆에서 실행되는 스키마 검증 RPC 핸들러 및 이벤트 스트림
- 작업공간, 작업 트리 및 에이전트 작업을 변경하거나 관찰하는 [훅](/docs/plugins/hooks)
- [에이전트 공급자](/docs/plugins/providers), [사용량 소스](#usage-sources), [작업 트리 관리자](#worktree-managers)
- TypeScript SDK를 통한 일반 Paseo 작업

플러그인 코드는 신뢰된 코드로 취급되며 샌드박스 없이 실행됩니다. 클라이언트 표면은 Paseo 앱에서 실행됩니다. 백엔드 기여는 데몬 머신의 파일, 프로세스, 자격 증명, 네트워크에 접근할 수 있는 하위 프로세스에서 실행됩니다.

## 연결된 호스트

클라이언트 표면의 `usePaseo().hosts`와 서버 핸들러 또는 수명 주기 훅의
`context.paseo.hosts`는 같은 [SDK 호스트 API](/sdk/reference#clienthosts)를 사용합니다. 이 API는
선택한 데몬에 저장된 연결을 설명합니다. 기존 `useHosts()`와 `getPaseoClient(serverId)`는 계속해서
앱이 알고 있는 호스트를 설명합니다.

```ts
const remote = await context.paseo.hosts.client("srv_build_box");
try {
  return await remote.workspaces.list();
} finally {
  await remote.dispose();
}
```

반환된 API는 자체 관찰을 소유합니다. 플러그인 API를 정리하면 파생 범위도 폐기됩니다. 원격 호출은
이를 소유하는 핸들러 또는 수명 주기 범위 안에서 유지하세요. B를 호출해도 B의 플러그인 수명 주기 훅이
A로 전달되지는 않습니다. 라우팅된 플러그인이 만든 등록에는 인증된 링크와 원본 플러그인으로 한정된
소스가 유지됩니다.

## 프로젝트 파일

`paseo plugin init /absolute/path/to/my-plugin`은 다음 파일을 생성합니다.

```text
my-plugin/
  paseo-plugin.json
  index.client.tsx
  index.server.ts
  client/greeting.tsx
  server/greeting.ts
  shared/greeting.ts
  package.json
  tsconfig.json
  .gitignore
```

플러그인이 데몬에서만 실행된다면 `--server-only`를 전달해 `index.client.tsx`, `client/`, `shared/`, React 의존성을 생략하세요.

필수 루트 매니페스트는 `paseo-plugin.json`입니다.

```json
{
  "id": "my-plugin",
  "description": "Reviews changes before merge",
  "requirements": { "paseo": ">=0.8.0" }
}
```

| 필드 | 필수 여부 | 동작 |
| -------------- | -------- | ----------------------------------------------------------------------------------------- |
| `id` | 예 | 기본 설치 ID입니다. |
| `name` | 아니요 | 레지스트리, 웹사이트, **설정 → 플러그인**의 해당 행 및 설정 헤더에 표시되는 비어 있지 않은 이름입니다. 생략하면 Paseo가 ID를 표시합니다. |
| `icon` | 아니요 | 플러그인 패키지 안의 PNG를 가리키는 상대 경로입니다. |
| `media` | 아니요 | 패키지 안의 기본(영어) 이미지 또는 동영상 경로나 HTTPS URL의 배열입니다. 영어(**설정 → 언어 → 영어**)로 스크린샷을 캡처하세요. 빈 배열도 유효합니다. |
| `description` | 아니요 | **설정 → 플러그인**에서 플러그인 이름 아래에 표시되는 비어 있지 않은 요약입니다. |
| `translations` | 아니요 | 다른 언어로 현지화된 `name`, `description`, `media`입니다. 레지스트리가 읽고 Paseo는 무시합니다. [다른 언어](/docs/plugins/publishing#other-languages)를 참조하세요. |
| `requirements` | 아니요 | 아래에서 설명하는 지원 Paseo 버전입니다. |
| `build` | 아니요 | CLI 참조에서 설명하는 준비 명령입니다. |

경로는 `paseo-plugin.json`을 기준으로 하며 정방향 슬래시를 사용하고 `..` 세그먼트를 포함할 수 없습니다.
런타임 매니페스트에서 `media`는 선택 사항이지만, 시각적 플러그인을 레지스트리에 등록하려면 인터페이스
이미지가 필요합니다. 기본 `media`는 영어(**설정 → 언어 → 영어**)로 캡처하고 현지화된 스크린샷은
`translations.<locale>.media`에 넣으세요. 허용 형식, 변경 전후 예제, 등록 규칙은
[아이콘과 스크린샷](/docs/plugins/publishing#icons-and-screenshots)과
[다른 언어](/docs/plugins/publishing#other-languages)를 확인하세요. Paseo는 로컬 자산을
열거나 URL을 가져오지 않고 참조를 검증합니다.

알 수 없는 최상위 필드는 무시됩니다. 알려진 필드는 계속 검증되며, `requirements` 안의 알 수 없는 키는
제약 조건의 오타로 인해 호환성 검사가 조용히 건너뛰어지지 않도록 거부됩니다. `name`, `icon`, `media`를
사용하는 매니페스트에는 Paseo 0.11.0 이상이 필요하며 이전 데몬은 설치 중 이 필드를 거부합니다.

### 요구 사항

`requirements`는 선택적 객체입니다. 지원되는 키 `paseo`와 `app`에는 npm semver 범위를 사용할 수 있습니다.
`requirements.paseo`를 생략하면 `<0.8.0`, 즉 최초로 호환성을 깨는 플러그인 릴리스보다 앞서 만들어진
플러그인을 의미합니다. Paseo 0.8 이상은 이를 거부하고 [마이그레이션 가이드](migration) 링크를 표시합니다.
빈 문자열, 잘못된 범위 및 알 수 없는 매니페스트 요구 사항 키는 거부됩니다.

| 범위 | 호환 릴리스 |
| ---------------- | ---------------------------------------------------------------------------- |
| `>=0.8.0` | 시험판과 이후 호환성을 깨는 릴리스를 포함한 0.8.0 이상 |
| `^0.8.0` | 시험판을 포함한 0.8.x 릴리스 |
| `>=0.8.3 <0.9.0` | 시험판을 포함한 0.8.3부터 마지막 0.8 패치까지 |

Paseo 시험판 버전은 안정화 핵심 버전(`major.minor.patch`)이 만족하는 범위도 만족합니다. 따라서
`0.8.0-beta.1`은 `>=0.8.0`을 만족하지만 `<0.8.0`은 만족하지 않습니다.

따라서 `>=0.12.0-beta.4` 같은 시험판 최소 버전은 안정화 핵심 버전 `0.12.0`을 통해
`0.12.0-beta.3`도 허용합니다. 같은 핵심 버전의 이전 빌드를 제외해야 한다면 다른 안정화 핵심 버전을
사용하세요.

`paseo plugin init`은 현재 CLI 버전 앞에 `>=`를 붙여 기록하고 타입 검사를 위해 일치하는 SDK 버전을
고정합니다. 새 API를 채택할 때는 최소 버전을 올리세요. 새 릴리스가 호환되지 않으면 상한을 추가하세요.
최소 버전만으로는 향후 호환성을 깨는 변경으로부터 보호된다고 보장할 수 없습니다.

데몬은 플러그인을 설치하거나 준비 명령을 실행하거나 로드하기 전에 버전을 확인하며, 시작·활성화·다시
로드할 때도 확인합니다. 거부된 업데이트에서는 설치된 리비전을 유지합니다. 연결된 각 앱은 클라이언트
코드를 평가하기 전에 자체 버전을 확인하고 **설정 → 플러그인**에 비호환 상태를 표시합니다. 데몬이 호환된다고
해서 오래된 앱도 호환되는 것은 아닙니다. 클라이언트 진입점이 없는 플러그인은 연결된 앱 버전과 일치하지 않아도 됩니다.

기본적으로 `requirements.paseo`는 데몬과 앱 모두에 적용됩니다. 두 대상을 분리하려면
`requirements.app`을 추가하세요. 그러면 `paseo`는 데몬만 제한하고 `app`은 앱의 클라이언트 번들만
제한합니다. 모바일 앱은 데몬보다 업데이트가 늦으므로, 백엔드에는 최신 릴리스가 필요하지만 클라이언트
코드에는 필요하지 않을 때 사용하세요.

```json
{ "requirements": { "paseo": ">=0.18.2", "app": ">=0.12.0" } }
```

`requirements.app`에는 이를 도입한 릴리스의 데몬이 필요합니다. 이전 데몬은 매니페스트를 엄격히 검증하여
범위를 확인하기 전에 설치 및 로드 시 알 수 없는 키를 거부하므로 버전 메시지를 표시하지 않습니다. `app`을
사용할 때는 항상 `requirements.paseo`를 해당 릴리스 이상으로 설정하세요. `paseo`는 계속 데몬의 최소
버전이며, `app`보다 먼저 출시되어 이를 무시하고 `paseo`를 계속 적용하는 앱의 대체 조건이기도 합니다.

예: `Plugin "review" requires Paseo >=0.8.0. Your daemon is 0.7.2.` `requirements.app` 범위를 만족하지
못한 경우 메시지는 `requires Paseo app >=0.12.0. Your app is 0.11.0.`입니다. 호환되는 플러그인 리비전을
사용하거나 이름이 표시된 런타임을 업데이트하세요. 0.8 이전 릴리스는 이 매니페스트 필드를 이해하지 못하며
새 진단을 표시할 수 없습니다.

### 런타임 진입점

| 진입점 | 런타임 | 전달받는 값 | 필수 조건 |
| ------------------ | --------------------- | --------------------- | ------------------------------------------------------------------------------- |
| `index.client.tsx` | Paseo 앱, 클라이언트별 실행 | `PluginClientContext` | 플러그인에 UI, 콜백, 테마 또는 첨부 소스가 있는 경우 |
| `index.server.ts` | 데몬 하위 프로세스 | `PluginServerContext` | 플러그인이 핸들러, 훅, 설정 지속성 또는 공급자를 제공하는 경우 |

진입점이 하나 이상 필요하며, 두 진입점 모두 `.ts` 또는 `.tsx`를 사용할 수 있습니다. 기존 `index.ts`만 있는 디렉토리는 로드에 실패하며 [마이그레이션 가이드](/docs/plugins/migration)를 안내합니다.

플러그인, 화면, 사이드바 항목, 작업공간 패널, Command Center 항목, 첨부 소스, 슬래시 명령의 ID는 소문자로 시작하며 소문자, 숫자 또는 하이픈으로 구성됩니다.

생성된 `package.json`은 로컬 타입 검사와 테스트를 위해 `@getpaseo/plugin` 및 다른 호스트 모듈을 개발 종속성으로 설치합니다. Paseo가 해당 런타임 인스턴스를 제공합니다. 사용자가 플러그인을 추가할 때는 이러한 모듈을 설치하지 않습니다.

나머지 모듈은 모두 다음 세 디렉토리 중 하나에 위치해야 합니다. 디렉토리 내부에 하위 디렉토리를 만들어도 되지만, 플러그인 루트에 모듈을 두면 컴파일 오류가 발생합니다.

| 디렉토리 | 컴파일 대상 | 용도 |
| --------- | ------------------ | -------------------------------------------------------------------- |
| `client/` | 앱 번들만 | React, React Native, 훅, 스타일, 표면, 패널, 콜백. |
| `server/` | 데몬 번들만 | Node API, 로컬 리소스, 자격 증명, RPC 핸들러. |
| `shared/` | 두 번들 모두 | 두 런타임에서 가져오는 Zod RPC 계약과 일반 값. |

## 런타임 번역 {#runtime-translations}

**출시되지 않은 API입니다.** 플러그인을 게시하기 전에 `requirements.paseo`를 이 API를 도입하는
릴리스로 설정하세요. [번역 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/translations)는
임시로 `>=0.12.1`을 사용하지만 도입 릴리스는 아직 정해지지 않았습니다.

클라이언트 번들에 JSON 리소스를 포함하세요. 영어(`en`)는 필수이며 다른 키는 `zh-CN` 같은 정규 언어
태그를 사용합니다. 리소스는 문자열을 잎으로 갖는 중첩 객체입니다. 다른 언어에서는 키를 생략할 수 있고,
이 경우 영어로 대체됩니다. 번역을 정의할 때 알 수 없는 키, 잘못된 리소스, 정규 형식이 아닌 로캘 태그,
일치하지 않는 보간 자리표시는 거부됩니다.

```ts
// client/messages.ts
import { defineTranslations } from "@getpaseo/plugin/client";
import en from "./locales/en.json";
import zhCN from "./locales/zh-CN.json";

export const messages = defineTranslations({ resources: { en, "zh-CN": zhCN } });
```

플러그인의 `tsconfig.json`에서 `resolveJsonModule`을 활성화하세요. Paseo는 이 가져오기를 로컬로
번들링하며 네트워크 로더는 실행되지 않습니다. 예를 들어 리소스 쌍에는 다음 내용을 넣을 수 있습니다.

`client/locales/en.json`:

```json
{
  "title": "Workspace notes",
  "add": "Add note",
  "notes_one": "{{count}} note",
  "notes_other": "{{count}} notes"
}
```

`client/locales/zh-CN.json`:

```json
{
  "title": "工作区笔记",
  "add": "添加笔记",
  "notes_other": "{{count}} 条笔记"
}
```

React UI에서 플러그인 훅을 호출하세요.

```tsx
import { useTranslation } from "@getpaseo/plugin/client";
import { Text } from "react-native";
import { messages } from "./messages";

function NoteCount({ count }: { count: number }) {
  const { t, locale } = useTranslation(messages);
  return <Text accessibilityLanguage={locale}>{t("notes", { count })}</Text>;
}
```

호스트가 렌더링하는 지속 레이블에는 `messages.message(key, options?)`를 사용하세요.

```tsx
client.addScreen({
  id: "notes",
  title: messages.message("title"),
  Component: Notes,
});
```

`PluginText`는 `string | PluginMessage`입니다. 메시지 참조는 화면 제목(제목 함수 포함), 설정과
사이드바 제목, 작업공간과 파일 패널 제목, Command Center 제목, 슬래시 명령 설명과 인수 힌트,
버튼 제목과 레이블, 중첩 메뉴 제목, 첨부 소스 제목/선택기 제목/검색 자리표시자 및 테마 이름에 사용할 수
있습니다. 기존 리터럴 문자열도 계속 유효합니다. ID, 슬래시 명령 이름, 아이콘, URL 및 명령 검색
키워드는 안정적으로 유지하세요.

설명자 타입의 기존 문자열 기본값은 유지됩니다. 번역된 설명자에 타입을 명시할 때는
`PluginScreenContribution<PluginText>`처럼 텍스트 매개변수를 사용하세요. 인라인 등록은 이를 자동으로
추론합니다.

콜백의 일시적인 텍스트에는 `client.i18n.t(messages, "add")`를 호출하세요. 호출 시점에 앱의 현재
언어를 읽습니다. `client.i18n.locale`과 훅의 `locale`은 메시지가 영어로 대체될 때도 확인된 앱 언어를
보고합니다. `t`의 결과를 지속 등록 레이블로 저장하지 마세요.

키는 영어에서 가져옵니다. `notes` 같은 복수형 기본 키에는 숫자 `count`가 필요하며 i18next는 로캘의
`_zero`, `_one`, `_two`, `_few`, `_many`, `_other` 형식을 선택합니다. 이름이 있는 보간에는
`{{name}}`을 사용하고 `{ name: value }`를 전달하세요. JSON 문자열 값은 TypeScript에서 넓은 타입으로
취급되므로 가져온 JSON의 보간 이름은 런타임에 검사됩니다. 인라인 리터럴 리소스는 필요한 보간 이름도
추론합니다. `{{amount, number}}` 같은 i18next 서식 구문은 확인된 언어의 `Intl` 포매터를 사용합니다.

명시적인 앱 언어가 기기 언어보다 우선하며, 시스템 설정은 앱의 지원 로캘 확인을 따릅니다. 별도로 연결된
앱은 서로 독립적인 언어를 사용합니다. 언어를 바꾸면 플러그인을 다시 불러오거나 구성 요소 상태를
초기화하거나 RPC/쿼리 캐시를 교체하지 않고 마운트된 UI와 호스트 레이블을 갱신합니다. 모달과 팝오버
콘텐츠는 웹과 네이티브에서 같은 설치 컨텍스트를 전달받습니다.

언어 중립적인 구조화 RPC 데이터를 반환하고 클라이언트에서 표시를 번역하세요. 사용자 초안, 에이전트
출력, 원시 데몬 오류, 로그 및 터미널 텍스트는 변경하지 마세요. 매니페스트 목록 번역과
`OVERVIEW.<locale>.md`는 별도의 게시 메타데이터입니다. [목록 페이지](publishing#your-listing-page)를
참조하세요.

## 런타임 모듈

Paseo는 각 번들을 해당 진입점에서 빌드합니다. `client/`를 데몬 번들로 가져오거나, `server/`를 앱 번들로 가져오거나,
앱 번들 어디에서든 Node 모듈을 가져오면 컴파일 오류가 발생합니다. 서버에서 React, React Native 또는 클라이언트 SDK
진입점을 가져와도 실패합니다. 공유 코드는 공유 코드만 가져와야 하며 Node, React, 런타임별 SDK 진입점 또는
런타임별 타입을 가져오면 안 됩니다.

SDK 루트(`@getpaseo/plugin`)에는 공유 데이터, 스키마 및 런타임 중립적인 도우미만 있습니다. 클라이언트
컨텍스트와 훅은 `/client`, 서버 컨텍스트와 수명 주기 계약은 `/server`, UI는 `/client/ui`에서
가져오세요. 이러한 규칙은 타입 가져오기와 전이 종속성에도 적용됩니다. `/client/host`는
앱 호스트 전용이며 플러그인에서 가져올 수 없습니다.

### 클라이언트 런타임

Paseo는 클라이언트 코드에 다음 모듈을 제공합니다.

| 모듈 | 용도 |
| ---------------------------- | ------------------------------------------------------------------------------------------------- |
| `@getpaseo/plugin` | 공유 데이터, `defineRpc`, `defineSettings`, `defineAttachmentSource`, `RpcInput`, `RpcOutput` |
| `@getpaseo/plugin/client/ui` | Paseo UI 구성 요소와 UI 훅 |
| `@getpaseo/plugin/client` | 클라이언트 기여 컨텍스트, `usePaseo`, `useRpc`, `useSettings` 및 데이터 훅 |
| `@tanstack/react-query` | 요청 상태와 캐싱 |
| `react` | 구성 요소와 훅 |
| `react/jsx-runtime` | 컴파일된 JSX |
| `react-native` | 크로스 플랫폼 UI |
| `zod` | 공유 스키마 |

호스트가 함께 사용하는 React와 렌더러 버전을 소유합니다. SDK의 React 피어 범위는 도구와 Node 소비자를 위해
패치 버전을 허용하지만, 앱에 고정된 React 버전을 바꾸거나 다른 호스트 렌더러와의 호환성을 보장하지 않습니다.

위와 정확히 일치하는 모듈 지정자는 호스트의 런타임 인스턴스를 사용합니다. 다른 호스트 모듈을 요청하는 클라이언트 번들은 `Module "<name>" is not available in plugin client code` 오류와 함께 실패합니다.

`lucide-react-native`, `react-native-svg` 또는 DOM 라이브러리를 가져오지 마세요. 플러그인 UI에서는 호스트가 렌더링하는 `Icon` 및 `ProviderIcon` 구성 요소를 사용하세요. 기여의 `icon` 필드에는 [Lucide 아이콘 이름](https://lucide.dev/icons/), 인라인 SVG 또는 구성 요소를 설정하세요. Paseo가 아이콘을 검증하고 렌더링합니다. [아이콘](#icons)을 참조하세요.

### 크로스 플랫폼 규칙

클라이언트 코드는 iOS, Android에서 실행되며 브라우저에서는 React Native Web을 통해 실행됩니다. 브라우저에서 작동하는 구성 요소가 휴대폰에서 충돌하는 것이 가장 흔한 플러그인 버그입니다. 다음 규칙을 따르세요.

| 사용해야 할 것 | 사용하지 말아야 할 것 |
| -------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `react-native`의 `View`, `Text`, `Pressable`, `TextInput`; `@getpaseo/plugin/client/ui`의 `ScrollView`와 `FlatList` | `<div>`, `<span>`, `<button>` 또는 모든 HTML 요소 |
| `theme.colors`와 `layout.compact`로 만든 `style` 객체 | `className`, CSS 문자열 또는 하드코딩한 색상 |
| `onPress` | `onClick`, `onMouseEnter` 또는 다른 DOM 핸들러 |
| `Linking`, `Clipboard` 방식의 React Native API | 구성 요소 내의 `window`, `document`, `localStorage`, `navigator`, `location` |

스캐폴드의 `tsconfig.json`은 DOM 라이브러리를 제외합니다. 크로스 플랫폼 구성 요소에서 DOM 전역 객체를 사용하지 마세요. `/// <reference lib="dom" />`를 추가하거나 `lib`에 `"DOM"`을 추가하지 마세요.
`layout.platform`은 렌더링 결정을 위해 React Native의 `Platform.OS`와 같은 값을 전달합니다.

### 포착되지 않은 오류

iOS와 Android에서 React Native는 누르기 핸들러, 타이머, 애니메이션 프레임 또는 마이크로태스크 밖으로 던져진 오류를 치명적으로 처리해 릴리스 앱을 종료합니다. Paseo는 스택에 플러그인 코드 프레임이 있으면 이런 오류를 포착합니다. 앱은 `[Plugins] Uncaught error in <host>/<plugin>`을 기록하고 계속 실행됩니다. 렌더링과 effect 오류는 플러그인 오류 경계 안에 머뭅니다.

Paseo는 소스 URL인 `paseo-plugin://<host>/<plugin>/index.client.js`로 플러그인 코드를 찾습니다. 클라이언트 번들이 `new Function`으로 컴파일하는 코드에도 소스 URL이 생깁니다. 다른 컴파일된 코드는 Hermes에서 소스 URL이 없으므로 해당 오류는 계속 치명적입니다. 여기에는 `eval`, `globalThis.Function`, 그리고 자체적으로 컴파일된 코드 안의 `new Function` 호출에서 나온 코드가 포함됩니다. 이런 방식으로 코드를 컴파일한다면 소스 끝에 `//# sourceURL=paseo-plugin://<plugin-id>/<file>.js`를 넣으세요.

### 오디오 재생

현재 클라이언트(브라우저, Electron, iOS 또는 Android)에서 오디오 파일을 재생하려면
`client.playAudio({ base64, mimeType }): Promise<void>`를 호출하세요. 플러그인 RPC가 반환한
base64 파일을 전달하면 되며 브라우저 전역 객체나 플랫폼 확인은 필요하지 않습니다.

```ts
const audio = await client.rpc(renderSpeech, { text: "Your agent needs you" });
// renderSpeech returns { base64: string, mimeType: "audio/wav" }.
await client.playAudio(audio);
```

이 Promise는 재생이 끝나면 resolve되고 파일이 잘못되었거나 재생에 실패하거나 플러그인이 언로드되면
reject됩니다. 호출은 Paseo의 음성 재생 대기열을 공유하며 순서대로 재생됩니다. 플러그인을 언로드하면
해당 플러그인의 재생 중인 오디오와 대기 중인 오디오가 취소됩니다. 음성 재생 컨트롤도 이 공유 대기열을
중단할 수 있습니다. 재생은 마이크 권한을 요청하지 않습니다.

이식 가능한 파일에는 PCM WAV 또는 MP3를 사용하세요. 다른 코덱은 클라이언트의 디코더에 따라 달라집니다.
MIME 매개변수도 허용됩니다. 완전한 오디오 파일을 전달해야 하며 원시 PCM 샘플은 지원되지 않습니다.
브라우저는 소리를 허용하기 전에 사용자 상호 작용을 요구합니다. 거부를 처리하고 재생 버튼을 제공하세요.
이 함수는 데몬이 아니라 플러그인 클라이언트를 실행하는 장치에서 재생하며, 앱이 일시 중단되거나 닫혀
있을 때 전달을 보장하지 않습니다.

### 외부 링크와 작업공간 브라우저

Paseo 외부에서 문서를 열려면 `ExternalLink`를 사용하세요.

```tsx
import { ExternalLink } from "@getpaseo/plugin/client/ui";

export function DocumentationLink() {
  return <ExternalLink href="https://paseo.sh/docs">Open documentation</ExternalLink>;
}
```

이 구성 요소는 접근 가능한 링크 의미 체계를 제공하며
`openExternalUrl(url: string): Promise<void>`와 같은 열기 기능을 사용합니다.

```ts
import { openExternalUrl } from "@getpaseo/plugin/client";

export async function openDocumentation() {
  await openExternalUrl("https://paseo.sh/docs");
}
```

브라우저에서 새 탭을 허용하도록 사용자 상호 작용에서 함수를 직접 호출하세요.

| 플랫폼 | 외부 링크 | `navigation.openBrowser` |
| ------------- | ---------------------------------- | ------------------------------------------------ |
| Electron | HTTP(S)는 시스템 브라우저, 사용자 정의 앱 스킴은 동의 프롬프트 | 사용 가능. 로컬 작업공간 브라우저 탭을 생성함 |
| 브라우저 웹 | `noopener,noreferrer`를 적용한 새 탭, 사용자 정의 스킴은 브라우저가 처리 | `undefined` |
| iOS / Android | HTTP(S)는 OS URL 처리기, 사용자 정의 앱 스킴은 동의 시트 | `undefined` |

탐색 가능한 `paseo://` 링크(예: `paseo://h/<serverId>/agent/<agentId>`)는 모든 플랫폼에서 OS로 나가지 않고 Paseo 내부를 탐색합니다.

#### ExternalLink props

| 속성 | 필수 | 동작 / 기본값 |
| ------------------------------- | -------- | ------------------------------------------------------ |
| `href: string` | 예 | 대상 URL(HTTP(S), 사용자 정의 앱 스킴 또는 탐색 가능한 `paseo://` 링크) |
| `children: ReactNode` | 예 | 링크 텍스트 또는 인라인 React Native 콘텐츠 |
| `accessibilityLabel: string` | 아니요 | 콘텐츠에서 파생한 접근성 이름을 재정의함 |
| `testID: string` | 아니요 | 테스트 식별자. 기본값은 설정되지 않음 |
| `onError(error: unknown): void` | 아니요 | 열기 오류를 받음. 기본 동작은 오류 기록 |

#### 작업공간 브라우저 열기

표면 또는 패널에서 `navigation.openBrowser`를 사용하세요. 작업을 렌더링하기 전에 사용 가능 여부를 확인하세요. 다음 작업공간 패널은 다른 플랫폼에서 외부 링크를 선택합니다.

```tsx
import type { PluginWorkspacePanelProps } from "@getpaseo/plugin/client";
import { ExternalLink } from "@getpaseo/plugin/client/ui";
import { Pressable, Text } from "react-native";

export function DocumentationPanel({ navigation, workspaceId, theme }: PluginWorkspacePanelProps) {
  const openBrowser = navigation?.openBrowser;
  const url = "https://paseo.sh/docs";

  if (!openBrowser) {
    return <ExternalLink href={url}>Open documentation</ExternalLink>;
  }

  return (
    <Pressable accessibilityRole="button" onPress={() => openBrowser({ url, workspaceId })}>
      <Text style={{ color: theme.colors.foreground }}>Open in workspace browser</Text>
    </Pressable>
  );
}
```

`navigation.openBrowser({ url, workspaceId, serverId? }): void`는 새 탭을 만들고 포커스를 이동합니다. 자동 대체 동작으로 외부에서 여는 일은 없습니다.

| 옵션 | 필수 | 동작 / 기본값 |
| --------------------- | -------- | ----------------------------------------------------------------- |
| `url: string` | 예 | 절대 HTTP(S) 대상 |
| `workspaceId: string` | 예 | 대상 호스트의 앱 작업공간 목록에 이미 있는 작업공간 |
| `serverId: string` | 아니요 | 기본값은 표면 또는 패널에서 선택한 호스트 |

다른 호스트를 대상으로 지정하려면 해당 호스트의 작업공간 ID와 함께 호스트 ID를 전달하세요.

```ts
openBrowser({ url, workspaceId: remoteWorkspaceId, serverId: remoteServerId });
```

`serverId`는 작업공간의 소유 호스트를 선택합니다. 원격 작업공간에서도 페이지는 로컬 데스크톱에서 실행되므로 `localhost` URL은 해당 데스크톱을 가리킵니다.

#### 오류와 거부

| 조건 | 결과 |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| 외부 URL 형식이 잘못되었거나 차단된 스킴을 사용하거나 사용자가 동의를 취소함 | 무시함. `openExternalUrl`은 아무것도 열지 않고 resolve됨 |
| OS 열기 기능이 실패함 | `openExternalUrl`이 reject됨. `ExternalLink`는 `onError`를 호출하거나 오류를 기록함 |
| 브라우저가 새 외부 탭을 차단함 | 성공한 `noopener` 열기와 구분할 수 없음 |
| 인앱 브라우저 URL 형식이 잘못되었거나 HTTP(S)가 아닌 스킴을 사용함 | 탭을 만들기 전에 `Only absolute HTTP(S) URLs are supported.` 오류를 발생시킴 |
| 인앱 브라우저 작업공간 ID가 비어 있음 | 탭을 만들기 전에 `workspaceId is required.` 오류를 발생시킴 |
| 대상 호스트/작업공간을 알 수 없거나 작업공간 목록이 아직 로드되지 않음 | 탭을 만들기 전에 `Workspace is unavailable on the requested host.` 오류를 발생시킴 |

[설정 API](#settings-screens)를 사용하면 클라이언트 간에 타입이 지정된 호스트 범위 값을 유지할 수 있습니다. 직접 등록한 기여 중 화면은 `openSettings`와 `openScreen`으로 열고, 패널은 [작업공간 레이아웃](#workspace-layout) 핸들로 여세요.

### 서버 런타임

Paseo는 서버 코드에 `@getpaseo/plugin`, `@getpaseo/plugin/server`, `@getpaseo/plugin/server/provider`, `@getpaseo/plugin/server/acp`, `@getpaseo/plugin/server/usage`, `zod`를 제공합니다. 백엔드 기여는 데몬 하위 프로세스에서 실행되며 Node를 통해 호스트 머신에 접근할 수 있습니다. 파일 시스템, 프로세스, 자격 증명 및 기타 머신 로컬 작업은 `server/` 아래에 두세요. `index.server.ts`가 없는 플러그인은 하위 프로세스를 시작하지 않습니다.

### 공급자

직접 구현과 ACP 구현, 세션 수명 주기, 옵션 제어 항목, 타임라인 렌더러, 테스트, 배포는 [공급자 플러그인 만들기](/docs/plugins/providers)를 따르세요.

`@getpaseo/plugin/server/provider`의 `ProviderRegistration`을 `server.registerProvider()`에 전달하세요. 연결은 `send()`로 입력을 받고 `onEvent()`를 통해 완전한 상태 스냅샷을 내보냅니다. `send()`는 수락 여부만 보고합니다. 프롬프트 처리 결과, 턴, 구성, 지속성, 권한, 실패는 이벤트로 전달됩니다.

메시지, 구조화된 명령, 조정 및 명령 측에 단일 `session.prompt` 입력을 사용합니다.
효과. 라이브 사용자 타임라인 항목에서 `clientMessageId`을 반복하고 일치하는 항목 하나만 게시하세요.
`session.prompt_result`. `parentSessionId`을 사용하여 공급자가 만든 하위 항목을 세션으로 게시합니다.
완료된 `session.turn`에 대해 `metrics`으로 측정값을 보고하고 `session.metrics`을 통해 보고합니다. 참조
[보고서 지표](/docs/plugins/providers#report-metrics).

공급자 옵션은 `session.open`의 `ProviderSessionConfig.providerOptions`에 있는 하나의 레코드입니다.
구성된 기본값과 에이전트별 재정의를 포함하며, 공급자에서 검증하고 적용해야 합니다. 작성기에 토글이나
선택 항목으로 표시할 최상위 키는 `session.config`의 `controls`로 보고하고, 세션이 실제로 사용하는 값은
`providerOptions`로 보고하세요. 실행 중인 세션의 변경은 `session.configure`의
`changes.providerOptions`로 전달됩니다. 구성 및 병합 규칙은
[공급자 옵션](/docs/sdk/provider-options)을 참조하세요. 호스트 도구는 전체 세션 구성의 MCP 서버로 전달됩니다.

Paseo는 현재 공급자 세션을 닫고 현재 구성과 지속성을 사용해 다시 여는 방식으로 에이전트를 새로 고칩니다. 공급자는 `session.open` 중에 외부 상태를 다시 읽습니다.

명령 지원 ACP를 적용하려면 `@getpaseo/plugin/server/acp`에서 `runAcpProvider()`을 사용하세요. 변환기 추가
벤더 행동에 대한 후크. [ACP 에이전트 적응](/docs/plugins/providers#adapt-an-acp-agent)을 참조하세요.

`discover` 및 `configure`에서 `context.request(method, params)`을 호출하여 ACP 확장을 보냅니다.
요청. Promise는 JSON 값을 반환하거나 에이전트의 JSON-RPC 오류로 인해 거부됩니다.

`toolCall`에서 `context.mcpServerNames`을 사용하여 Paseo가 열릴 때 제공한 서버를 인식합니다.
ACP 세션. 이전 SDK 버전 또는 구성된 서버에 대한 빈 목록 대체를 포함합니다.
에이전트에서 직접. `toolCall.content`에는 호출의 ACP `content` 블록이 들어 있고,
`context.previous`는 모든 변환기를 거친 뒤 Paseo가 마지막으로 표시한 호출입니다. 이전 SDK 버전에서는
둘 다 없으며, 호출의 첫 업데이트에는 `previous`가 없습니다. 표준 도구 카드는
[ACP 에이전트 적응](/docs/plugins/providers#adapt-an-acp-agent)을 참조하세요.

MCP 호출에서 `toolCall.mcp`는 `{ server, tool }`이며, Paseo는 이를 타임라인 행과 권한 요청에 복사합니다. 호출의 `name`이 `mcp__server__tool`, `mcp_server_tool` 또는 `context.mcpServerNames`에 있는 서버의 `server.tool`이면 Paseo가 값을 채웁니다. 에이전트가 MCP 호출 이름을 다른 방식으로 지정한다면 `@getpaseo/plugin/server/acp`의 `parseMcpToolName(name, serverNames)`을 사용해 이 세 가지 표기에 대한 `toolCall`의 `mcp`를 설정하세요. 서버를 추측해야 한다면 `mcp`를 설정하지 마세요. ACP 없이 만든 공급자는 자체 `tool_call` 항목과 권한 요청에 `mcp`를 설정합니다.

`config(state, context)`을 사용하여 Paseo가 표시하는 구성 스냅샷을 반환합니다.
Paseo는 초기, 알림 및 커밋된 구성 스냅샷에 대해 이 동기 후크를 호출합니다.
에이전트에 변경 사항을 보내려면 `configure`을 사용하세요.

슬래시 명령과 기술을 광고하려면 `session.commands`을 게시하세요. 각 항목에는 `name`이 포함됩니다.
`description`, 선택 사항 `argumentHint` 및 `kind`. 작곡가는 두 가지 유형을 모두 제안합니다.
프롬프트의 시작. 에이전트가 일반 작업의 일부로 스킬 인라인을 수락하는 경우 `kind: "skill"`을 사용하세요.
메시지. 기본 종류는 `"command"`입니다.

ACP shim에서 `command(entry, context)`을 사용하여 광고된 각 항목에 대해 다시 작성된 항목을 반환합니다.
슬래시 명령. 예를 들어 공급업체 기술 레지스트리가 있는 플러그인은 다음을 사용하여 종류를 설정할 수 있습니다.
`return { ...entry, kind: skills.has(entry.name) ? "skill" : "command" }`.

`ProviderRegistration.icon`은 `icon.svg`처럼 플러그인 디렉터리를 기준으로 한 파일 경로입니다. 해당 디렉터리 안에 있고 [SVG 아이콘 규칙](#svg-rules)을 따르는 일반 파일이어야 합니다. Paseo는 플러그인을 시작할 때 파일을 읽고 검증합니다. 문자열 자체를 인라인 SVG나 URL로 사용하지 않습니다.

#### 공급자 설치

**Paseo 0.17이 필요합니다.** 이전 버전은 `installation`을 무시합니다. `ProviderRegistration.installation`은 공급자 설정의 **설치** 섹션을 채웁니다. 모든 멤버는 선택 사항입니다. `inspect`와 `installUrl`을 모두 선언하지 않으면 Paseo가 이 섹션을 숨깁니다. 전체 예제는 [설치 및 업데이트 보고하기](/docs/plugins/providers#report-installation-and-updates)를 참조하세요. 타입은 `@getpaseo/plugin/server/provider`에서 가져옵니다.

```ts
interface ProviderInstallation {
  installUrl?: string;
  updateUrl?: string;
  inspect?(context: ProviderInstallationContext): Promise<ProviderInspection>;
  checkForUpdates?(context: ProviderUpdateCheckContext): Promise<ProviderUpdateCheck>;
  update?(context: ProviderUpdateContext): Promise<ProviderUpdateResult>;
}
```

| 멤버 | 호출 시점 | 제한 시간 | 결과 보관 |
| ----------------- | ------------------------------------------------------------ | -------- | ------------------------------------------------ |
| `inspect` | 공급자 목록이나 공급자 페이지를 표시할 때 | 20초 | 30초 |
| `checkForUpdates` | `inspect`가 `installed`를 반환한 뒤, 또는 `inspect`가 없을 때 | 25초 | `current` 또는 `available`은 1시간, 그 밖에는 30초 |
| `update` | 사용자가 **업데이트**를 선택할 때, 공급자마다 한 번에 하나씩 | 없음 | `succeeded` 뒤 Paseo가 두 결과를 다시 읽음 |

공급자 설정의 **새로 고침**은 보관된 결과를 건너뛰고 실패한 업데이트를 지웁니다. Paseo는 세션을 시작하기 전이나 일정에 따라 이 멤버를 호출하지 않습니다. 제한 시간을 넘기거나 예외가 발생하면 해당 메시지를 표시하는 오류가 됩니다.

`installUrl`과 `updateUrl`은 Paseo가 브라우저에서 여는 `http` 또는 `https` 페이지입니다. 다른 종류의 URL이면 플러그인을 시작하지 못합니다.

컨텍스트:

| 필드 | 타입 | 의미 |
| ------------------ | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `launch` | `ProviderInstallationLaunch \| undefined` | 세션이 사용할 실행 정보와 `resolved`입니다. 등록에 `command`가 없으면 제공되지 않습니다. |
| `signal` | `AbortSignal` | Paseo가 대기를 중단하거나 데몬이 멈추면 중단됩니다. |
| `installedVersion` | `string \| undefined` | `checkForUpdates` 전용입니다. `inspect`가 보고한 `version` 그대로입니다. 버전을 보고하지 않았거나 `inspect`가 없으면 제공되지 않습니다. |
| `report` | `(event: ProviderUpdateReport) => void` | `update` 전용입니다. `{ type: "stdout" \| "stderr" \| "message", text }`를 순서대로 사용자에게 표시합니다. |

`ProviderInstallationLaunch`는 `{ command, args, env, resolved }`입니다. `resolved: true`이면 `command`는 실행 파일 경로입니다. `resolved: false`이면 Paseo가 실행 파일을 찾지 못한 것이며 `command`는 구성된 이름입니다.

응답:

| 타입 | 값 |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `ProviderInspection` | `{ status: "installed", version?: string }` 또는 `{ status: "not_installed" }` |
| `ProviderUpdateCheck` | `{ status: "current" }`, `{ status: "available", versions?: string[], message?: string }` 또는 `{ status: "unknown", message?: string }` |
| `ProviderUpdateResult` | `{ status: "succeeded", message?: string }` 또는 `{ status: "failed", message: string }` |

Paseo는 `version`, `versions`, `message`를 작성된 그대로 표시하며 파싱하거나 정렬하지 않습니다. `inspect`가 같은 `version`을 보고하는 동안 `current` 또는 `available` 응답은 최대 한 시간 동안 재사용합니다. `report` 출력은 마지막 65,536자를 보관합니다. 위 형식과 맞지 않는 응답은 오류입니다. `inspect`가 CLI 설치 상태를 보고하고 `update`를 선언하면 `checkForUpdates`의 선언 여부나 응답에 관계없이 **업데이트**가 표시됩니다. `update`가 없으면 같은 조건에서 `updateUrl`이 제공됩니다.

#### 제공업체 문제 해결

**Paseo 0.18이 필요합니다.** 이전 버전은 `docsUrl`을 무시하고 `diagnostic` 텍스트만 표시합니다.
공급자의 설정에는 **진단 보고서**가 포함된 **문제 해결** 섹션이 있으며
**문서**. 사용자는 보고서를 버그 보고서에 복사하여 사실을 입력합니다.
잘못된 결과를 설명하는 것입니다.

`ProviderRegistration.docsUrl`은 **문서**가 열리는 `http` 또는 `https` 페이지입니다. 그것을 가리킨다.
공급자를 설정하는 방법과 일반적인 문제를 해결하는 방법을 설명하는 페이지입니다. 플러그인이 실패합니다
다른 종류의 URL인 경우 시작됩니다. Paseo는 없음을 선언하면 **문서**를 숨깁니다.

보고서는 제공업체의 `label`과 한 줄에 하나의 `Label: value` 행으로 구성됩니다. Paseo는 다음 행을 작성합니다.

| 행 | 표시됨 |
| -------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `Command source`, `Configured command` | `command` 선언 시 |
| `Daemon PATH`, `Daemon shell`, `PATH matches`, `Resolved path` | `command` 선언 시 |
| `Version` | Paseo가 실행 파일을 발견하고 `installation.inspect`을 선언하면 |
| `Models`, `Status` | 항상 |

`status(request)`은 그 뒤에 행을 추가합니다. `request.launch`은 세션에서 사용할 실행입니다.

```ts
async status({ launch }) {
  if (!launch) return { available: false, diagnostic: "example-agent has no command" };
  const profile = launch.env.EXAMPLE_PROFILE ?? "default";
  return { available: true, diagnostic: `Profile: ${profile}\nSign-in: ${signInSource(launch.env)}` };
}
```

| 답변 | 결과 |
| ---------------------------------- | ------------------------------------------------------------------------------ |
| `{ available: true, diagnostic? }` | `diagnostic`의 각 줄은 한 행입니다. 각 줄을 `Label: value`으로 작성합니다.       |
| `{ available: false, diagnostic }` | 공급자를 사용할 수 없습니다. 보고서의 `Error` 행에 `diagnostic`이 표시됩니다. |

Paseo는 공급자가 사용 가능한지 확인할 때마다 `status`을 호출합니다.
보고. 보고서는 줄바꿈하지 않으므로 짧은 행을 작성합니다.

### 사용량 소스

**Paseo 0.11이 필요합니다.** 서버 진입점에서 `server.registerUsageSource()`로 소스를 등록하세요. 계약과 도우미는 `@getpaseo/plugin/server/usage`에서 가져옵니다.

플러그인의 공급자 명령이 필요한 소스는 `provider`을 해당 공급자의 ID로 설정할 수 있습니다.
데몬은 전역 검색을 위해 `scope.launch`에서 해결된 실행을 제공합니다.
제공자의 세션. 출시에는 신뢰할 수 있는 프로세스 환경이 포함됩니다. 데몬 측에 유지하고
불투명한 매장 검색 기능을 입력으로 사용하세요. 제공자를 사용할 수 없는 경우 부재합니다.

소스는 두 가지 호출을 구현합니다.

```ts
interface UsageAccount {
  key: string;
  label?: string;
  harness?: string;
  input: JsonValue;
}

type UsageScope =
  | { kind: "global"; launch?: ProviderLaunch }
  | {
      kind: "session";
      provider: string;
      model?: string;
      env: Record<string, string>;
      launch?: ProviderLaunch;
    };

interface UsageSourceRegistration {
  id: string;
  label: string;
  icon?: string;
  provider?: string;
  providers?: readonly string[];
  input: ZodType;
  refresh?: "automatic" | "manual";
  discover(scope: UsageScope): Promise<UsageAccount[]>;
  fetch(input: unknown): Promise<UsageReport>;
}

type UsageReport =
  | {
      status: "available";
      planLabel?: string;
      windows: UsageWindow[];
      balances?: UsageBalance[];
      details?: UsageDetail[];
    }
  | { status: "unavailable"; problem: UsageProblem }
  | { status: "error"; error: string; retryAt?: string };

type UsageProblem =
  | { kind: "expired"; expiresAt: string; refreshedBy?: string }
  | { kind: "rejected"; status: number; refreshedBy?: string }
  | { kind: "no_quota"; detail: string };
```

세션 검색은 해당 에이전트가 사용하는 로그인만 반환합니다. 에이전트 팝오버는 이 입력값만 사용하며,
전역 검색이나 다른 에이전트의 로그인을 시도하지 않습니다. 그 밖의 공급자에는 `[]`를 반환하세요.
전역 검색은 만료된 로그인을 포함한 모든 계정을 나열합니다.

세션의 시작 환경에서 세션 계정을 확인하세요. 로그인이 없으면 `[]`를 반환합니다. 세션 검색에서 기본
저장소를 스캔하거나 전역 검색에서 에이전트를 스캔해서는 안 됩니다. 검색은 조회 작업이며 에이전트 수명
주기 훅은 없습니다. 닫힌 에이전트는 재개될 때까지 세션 범위가 없습니다.

호스트의 사용량 목록은 구성 디렉터리나 자격 증명 저장소의 위치를 환경 변수로 지정한 활성 공급자마다 세션 검색을 한 번씩 실행합니다. 따라서 사용자 지정 공급자의 에이전트를 실행하기 전에도 해당 공급자의 로그인이 표시됩니다. 데몬은 `providers` 목록에 기반 공급자의 ID(다른 공급자를 확장하지 않으면 자체 ID)를 명시한 **사용량 소스에만** 이 검색 범위를 전달합니다. 이때 `model`은 생략하며 `env`에는 비밀 정보 없이 위치를 알려 주는 다음 환경 변수만 포함합니다. `HOME`, `USERPROFILE`, `USER`, `APPDATA`, `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME`, `CLAUDE_CONFIG_DIR`, `CLAUDE_SECURESTORAGE_CONFIG_DIR`, `CODEX_HOME`, `OPENCODE_CONFIG_DIR`, `OPENCODE_DB`, `PI_CODING_AGENT_DIR`, `PI_CONFIG_DIR`, `PI_PROFILE`, `OMP_PROFILE`, `KIMI_CODE_HOME`, `AGENT_CLI_CREDENTIAL_STORE`. 인증 토큰, API 키, 그 밖의 환경 변수는 제외합니다. 데몬은 이렇게 찾은 로그인의 `harness`를 해당 공급자의 라벨로 설정하므로 로그인에 실패하면 공급자 이름이 표시됩니다. 전역 검색에서 먼저 찾은 로그인은 기존 `harness`를 유지합니다.

입력값은 자격 증명 저장소를 지정하며, 입력값이나 보고서에 자격 증명을 넣어서는 안 됩니다. Paseo는
`fetch()`를 호출하기 전에 각 입력값을 스키마로 검증합니다. 모든 범위에서 같은 키는 같은 보고서를
의미하며, 순서가 지정된 로그인 입력값이 일치할 때만 가져오기가 5분 캐시를 공유합니다. 각 로그인
가져오기의 제한 시간은 20초입니다.

가져올 때마다 사용자에게 비용이 드는 경우, 예를 들어 공급업체가 요청할 때만 실행하라고 하는 할당량 확인에는 `refresh: "manual"`을 설정하세요. **Paseo 0.19.0이 필요합니다.** 이전 버전은 이 필드를 무시하고 자체 일정에 따라 가져오므로 `requirements.paseo`를 `>=0.19.0`으로 설정하세요. 그러면 Paseo는 사용자가 사용량에서 **새로 고침**을 선택하거나 `paseo usage ls --refresh`를 실행할 때만 `fetch()`를 호출합니다. 데몬 시작, 사용량 열기, 사이드바 요약, 에이전트 팝오버에서는 호출하지 않습니다. 데몬 시작 후 처음 새로 고칠 때까지 보고서는 `not_fetched` 상태이며 카드가 사용자에게 새로 고치라고 안내합니다. 이후에는 다음 새로 고침까지 마지막 결과를 표시하고 실패한 가져오기를 다시 시도하지 않습니다. 보고서에는 `refresh: "manual"`이 포함되므로 모든 클라이언트가 값이 요청할 때만 바뀐다는 점을 알 수 있습니다. 검색은 목록을 읽을 때마다 계속 실행되므로 `discover()`에는 비용이 드는 호출을 넣지 마세요.

요금 제한의 `Retry-After`처럼 공급업체가 다시 요청할 시각을 알려 주면 `retryAt`을 ISO 시각으로 지정해 `{ status: "error", error, retryAt }`을 반환하세요. **Paseo 0.19.0이 필요합니다.** 이전 버전은 이 필드를 무시합니다. 그러면 사용자가 **새로 고침**을 선택한 경우를 제외하고 Paseo는 해당 계정에 대해 `retryAt` 전에 `fetch()`를 호출하지 않습니다. 새로 고침을 눌러도 공급업체를 일찍 호출하면 안 된다면 소스에서 대기를 유지하고 그 결과로 응답하세요. 이유는 `error`에 넣고 시각은 제외하세요. 사용량 카드는 `retryAt`까지 남은 시간을 표시하고 `paseo usage`는 이를 출력합니다. 0.19.0보다 이전 클라이언트에는 `error`만 표시됩니다.

내장 세션 경로:

| 소스 | 세션 | 로그인 저장소 |
| ---------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Claude | `claude` | `CLAUDE_CONFIG_DIR` 또는 기본값. macOS에서는 해당 디렉터리의 키체인 항목이 우선함 |
| Claude | `anthropic/…` 모델을 사용하는 `pi`, `omp` | 해당 하네스의 Anthropic 로그인 저장소 |
| Codex | `codex` | `CODEX_HOME/auth.json` 또는 기본값 |
| Codex | `openai/…` 모델을 사용하는 `pi`, `opencode`, `omp` | 해당 하네스의 OpenAI 로그인 저장소 |
| Cursor | `cursor` | 해당 세션의 `XDG_CONFIG_HOME`, `APPDATA` 또는 홈 디렉터리에 있는 cursor-agent의 `auth.json`. macOS에서는 `AGENT_CLI_CREDENTIAL_STORE=file`로 설정하지 않으면 키체인을 사용함 |
| Muse | `muse` | 해당 세션 자체의 Muse 시작/구성 |
| 기타 내장 소스 | 모두 | 세션 검색 없음 |

Claude는 Bedrock, Vertex 및 외부 `ANTHROPIC_BASE_URL` 세션을 제외합니다. Codex는
`OPENAI_BASE_URL`이 설정된 세션을 제외합니다. Cursor는 `CURSOR_API_KEY` 또는 `CURSOR_AUTH_TOKEN`으로
인증하는 세션을 제외합니다.

안정적인 계정 키를 사용하세요. 키는 `[A-Za-z0-9._-]`의 1~128자로, 할당량이 측정되는 계정이나 조직을 식별하고 토큰 교체 후에도 유지되어야 합니다. 자격 증명이나 원본 이메일을 키로 사용하지 마세요. 민감한 안정적 식별자에는 `hashAccountKey()`를 사용하고, 계정 메타데이터를 사용할 수 없으면 저장소 위치 식별자를 사용하세요. 레이블은 계정 이름을 표시할 수 있지만 계정의 식별자가 되지는 않습니다.

로그인은 선호 순서대로 반환하고 `harness`를 Codex, OpenCode, Pi, OMP처럼 소유 하네스의 표시 이름으로
설정하세요. 데몬은 입력값을 불투명하게 취급하며 입력값에서 레이블을 파생하지 않습니다.

호스트 전체 사용량 모달은 키가 같은 로그인을 하나의 계정 카드로 묶고 동시에 시도하며, 결과를 선택할 때
검색 순서를 우선합니다. 로그인 하나라도 `available`을 반환하면 오류 없이 사용량을 표시합니다. 모두
실패하면 각 로그인 오류를 해당 하네스 레이블 및 자체 해결 방법과 함께 별도 줄에 표시합니다. 검색 실패는
데몬에 기록되며 카드를 만들지 않습니다.

창 이름은 공급자 데이터에서 가져와야 합니다. 명시적 기간, `five_hour`나 `weekly` 같은 이름 있는 API 필드,
또는 공급자가 지정한 기간 이름을 사용하세요. 응답 슬롯과 재설정 카운트다운만으로는 기간을 정할 수
없습니다. 공급자가 기간을 생략하면 “롤링”이나 “기본 한도” 같은 중립적 이름을 사용하고 어댑터 옆에
메타데이터가 없음을 설명하세요.

숫자 기간의 경우 `windowFromReportedDuration()`을 사용하세요.
`@getpaseo/plugin/server/usage`(Paseo 0.11+). 보고된 초 또는 중립인 `null`을 전달합니다.
`unknown` 신원 및 이름, 선택적 고정 할당량 `scope`. 도우미는 ID를 파생하고,
라벨과 짧은 라벨을 함께; 기간 레이블 재정의를 허용하지 않습니다. 명명된 API 기간의 경우
해당 필드에 의해 정당화된 이름과 함께 `windowFromUsedPct()`을 사용하십시오. `durationSeconds`을 설정하는 경우
기간은 알려진 고정 길이를 갖습니다. 사용량 세부정보는 재설정 시간 및
할당량이 재설정될 때까지 지속될지 여부를 예측하기 위한 최신 판독값입니다. 소스가 반환되는 경우
이전 판독값에는 측정 시간을 보고서의 ISO 타임스탬프로 포함시킵니다.
`observedAt` 필드.

창 ID는 응답 위치, 사용률, 재설정 시점이 아니라 할당량 범위와 기간을 식별합니다. 모델별 할당량의
범위에는 공급자의 안정적인 기능 ID를 사용하고, ID가 없으면 보고된 한도 이름을 사용하세요. 슬롯 이동과
표시 이름 변경에도 ID를 유지하세요. 이전의 모호한 ID를 다른 기간의 별칭으로 지정하지 마세요. 저장된
핀은 모든 계정에서 소스 및 창 ID와 일치하므로 사용자가 수정된 창을 다시 선택해야 합니다.

`summary: true`는 사용자가 핀을 맞춤 설정할 때까지 소스 기본값을 선택합니다. 앱은 카드, 사이드바,
토글에 사용할 하나의 유효 선택을 계산합니다. 처음 편집하면 해당 기본값의 스냅샷이 만들어지며,
명시적으로 비운 선택은 빈 상태로 유지됩니다.

크레딧이나 지출처럼 사용자가 살펴볼 수 있는 모든 숫자는 세부정보가 아니라 잔액으로 보고하세요. 사용자는 창과 같은 방식으로 소스 및 잔액 ID를 키로 하여 잔액을 사이드바에 고정할 수 있습니다. 세부정보는 텍스트이며 고정할 수 없습니다. 잔액에는 창과 마찬가지로 `"cr"` 같은 `shortLabel`을 지정하세요. 달러 금액처럼 단위 자체가 이름을 나타내면 `""`를 사용합니다.

CLI의 토큰 교체가 반영되도록 `fetch()`에서 선택된 저장소를 다시 읽으세요. 특정 계정을 검색했다면 입력값에 해당 ID를 전달하고 사용량을 반환하기 전에 일치하는지 확인하세요. 저장소가 사라지거나 로그인이 다른 계정으로 바뀌면 예외를 발생시키세요. 다음 검색에서 카드가 업데이트됩니다. 새로 고침 토큰을 교환하거나 자격 증명 저장소에 쓰는 작업은 CLI만 수행해야 합니다.

기존 로그인이 할당량을 제공할 수 없는 이유는 `unavailable(problem)`으로 설명하세요. 문제 인자가 필수이며 인자가 없는 형식은 없습니다. `expiresAt`은 ISO 타임스탬프입니다. 거부된 로그인에는 업스트림 HTTP 상태가 포함됩니다. `refreshedBy`는 `claude`, `codex`, `opencode`, `omp`, `pi` 같은 CLI 이름입니다. 해결 안내 문장은 Paseo가 제공합니다. 이 필드에 지침이나 사용자 대상 문장을 넣지 마세요. `no_quota`의 `detail`은 그대로 표시됩니다.

```ts
import { z } from "zod";
import type { PluginServerContext } from "@getpaseo/plugin/server";
import { hashAccountKey, unavailable } from "@getpaseo/plugin/server/usage";
import { findLoginStores, readLogin, readQuota } from "./server/logins";

const input = z.object({ path: z.string() }).strict();

export default function contribute(server: PluginServerContext) {
  server.registerUsageSource({
    id: "example-usage",
    label: "Example",
    icon: "icon.svg",
    input,
    discover: async () =>
      (await findLoginStores()).map((path) => ({
        key: hashAccountKey(path),
        input: { path },
      })),
    fetch: async (value) => {
      const { path } = input.parse(value);
      const login = await readLogin(path);
      if (login.expiresAt <= Date.now())
        return unavailable({
          kind: "expired",
          expiresAt: new Date(login.expiresAt).toISOString(),
          refreshedBy: "example",
        });
      return readQuota(login);
    },
  });
  return () => {};
}
```

내장 Claude 검색은 macOS 키체인 로그인을 우선하며, 키체인이 비어 있을 때만 Claude Code 자격 증명 파일을 사용합니다. `CLAUDE_CONFIG_DIR`은 해당 파일의 디렉터리를 선택합니다. 새 토큰은 OAuth 프로필의 계정 및 조직 ID를 사용하고, 만료되거나 거부된 프로필은 위치 식별자 해시를 사용합니다. Codex는 Codex CLI, OpenCode, Pi, OMP 순으로 우선하며 저장된 메타데이터 또는 JWT 클레임의 ChatGPT 계정 ID로 그룹화합니다. Pi와 OMP 로그인은 만료된 뒤에도 검색할 수 있습니다. OMP에는 `node:sqlite`가 필요합니다.

`usage.list_reports`는 요청한 에이전트의 계정을 검색합니다. 호스트 전체 요청은 기본값을 검색하고 Paseo가 이미 사용량을 조회한 에이전트를 다시 확인합니다. 보고서 ID를 지정한 요청은 기존 검색 입력값을 사용해 알려진 보고서를 가져옵니다. 보고서는 기본적으로 5분 동안 캐시되며, 자동 소스는 `cacheTtlMs`로 다른 캐시 기간을 선택할 수 있습니다. 캐시를 우회하려면 `forceRefresh`를 설정하세요. 항목에는 `id`, `account.label`, `fetchedAt`이 포함됩니다. 실패한 계정에는 선택적인 `loginErrors` 항목도 포함되며, 각 항목에는 `harness`와 각 로그인의 실패한 `report`가 들어갑니다. 클라이언트는 `server_info.features.usageSources`를 기준으로 이 기능을 활성화합니다. 이전 `provider.usage.list` RPC는 0.10 클라이언트를 위해 같은 보고서를 매핑하고 문제를 `error` 문자열로 렌더링합니다.

소스 아이콘은 공급자 아이콘과 같은 규칙을 따르는 파일 경로입니다.

## 워크트리 관리자 {#worktree-managers}

**Paseo 0.17이 필요합니다.** `index.server.ts`에서 작업 트리 관리자를 등록합니다.
`server.registerWorktreeManager()` Worktrunk와 같은 외부 도구가 생성을 소유해야 하는 경우,
`git worktree add`을 실행하는 Paseo 대신 Git 작업 트리를 제거 및 복원하고
`git worktree remove` 직접.

```ts
import { execCommand, type PluginServerContext } from "@getpaseo/plugin/server";

export default function contribute(server: PluginServerContext) {
  return server.registerWorktreeManager({
    async create(request, { signal }) {
      if (request.kind !== "branch-off") return;
      const { stdout } = await execCommand(
        "wt",
        [
          "-C",
          request.repoRoot,
          "switch",
          "--create",
          request.branch,
          "--base",
          request.startPoint ?? request.baseRef,
          "--no-cd",
          request.untrusted ? "--no-hooks" : "--yes",
          "--format=json",
        ],
        { signal },
      );
      const { path } = JSON.parse(stdout) as { path: string };
      return { type: "created", path };
    },
    async remove({ repoRoot, path, force, untrusted }, { signal }) {
      const skipHooks = untrusted || repoRoot === null;
      await execCommand(
        "wt",
        [
          "-C",
          repoRoot ?? path,
          "remove",
          "--foreground",
          "--no-delete-branch",
          skipHooks ? "--no-hooks" : "--yes",
          ...(force ? ["--force"] : []),
          path,
        ],
        { signal },
      );
      return { type: "removed" };
    },
    async restore({ repoRoot, path, target, untrusted }, { signal }) {
      if (target.type !== "branch") return;
      const { stdout } = await execCommand(
        "wt",
        [
          "-C",
          repoRoot,
          "switch",
          target.branch,
          "--path",
          path,
          "--no-cd",
          untrusted ? "--no-hooks" : "--yes",
          "--format=json",
        ],
        { signal },
      );
      const { path: restoredPath } = JSON.parse(stdout) as { path: string };
      return { type: "restored", path: restoredPath };
    },
  });
}
```

- **생성**은 모든 `worktree.create.before` 훅 이후, `worktree.create.after` 이전에 실행됩니다.
  모든 manager는 생성 요청 하나당 120초를 공유합니다. 생성을 맡으려면 `{ type: "created", path }`를 반환하세요. `undefined`를 반환하면 Paseo는 다음 manager를 시도하거나 내장 Git을 사용합니다.
  branch-off에서는 Paseo가 manager를 호출하기 전에 `baseRef`를 해석하고 원격 추적 시작 ref를 갱신합니다. fetch가 실패하면 캐시된 ref를 사용합니다. `request.untrusted`가 `true`인 경우(예: fork의 변경 요청) 저장소에서 정의한 훅을 건너뛰세요.
  Paseo는 `path`가 같은 저장소의 이름 있는 브랜치에 안전하게 새로 생성된 Git worktree인지 확인한 다음, 체크아웃된 `HEAD` 브랜치를 기록하고(manager가 브랜치 이름을 정규화하거나 고유하게 만들 수 있으며 `branch-off`에서는 새 브랜치를 만들어야 함), 비교 기준 메타데이터를 쓰고 `paseo.json`을 초기화합니다.
  이후 채택이나 생성 단계가 실패하면 반환된 경로로 롤백합니다. 콜백이 예외를 던지거나 반환 전에 signal이 중단되면 manager가 자신이 만든 worktree를 정리해야 합니다. manager가 만든 worktree에는 첫 에이전트 브랜치 자동 이름 변경을 적용하지 않습니다.
- **제거**는 선택 사항이며, Paseo가 `paseo.json` teardown을 실행하고 복원용 `refs/paseo/kept-commits/<sha>`를 저장한 뒤 작업공간 보관 및 생성 롤백 시 실행됩니다.
  디렉터리를 제거한 뒤 `{ type: "removed" }`를 반환하거나, Git으로 대체하려면 `undefined`를 반환하세요. `untrusted`가 `true`(예: fork의 변경 요청)이거나 `repoRoot`가 `null`이면 저장소에서 정의한 훅을 건너뛰고, 가능한 경우 `repoRoot`를 기준으로 실행하세요.
  Paseo는 worktree를 만든 플러그인으로 제거 요청을 보내며, 해당 플러그인이 비활성화되거나 제거된 경우 Git으로 대체합니다. 디렉터리에 연결된 다른 Git worktree가 있으면 디렉터리를 유지합니다. 독립형 clone과 submodule에는 일반 제거 규칙을 적용합니다. 보관 중 디렉터리 안에 활성 작업공간이 중첩되어 있어도 디스크에 유지합니다.
  콜백이 예외를 던지거나 120초 후 시간 초과되면 Git 대체를 건너뜁니다. 보관 중에는 콜백 실패를 기록하면서 작업공간 보관을 계속하며, 콜백이 남긴 파일은 디스크에 유지됩니다.
- **복원**은 선택 사항이며, worktree 디렉터리가 삭제된 작업공간을 보관 해제할 때 실행됩니다.
  다시 만든 worktree가 차지해야 하는 기록된 `path`, `target`(`branch`, `commit`, `from-base` 중 하나), `untrusted`를 전달받습니다. `{ type: "restored", path }`를 반환하거나, Git으로 대체하려면 `undefined`를 반환하세요.
  Paseo는 checkout이 요청된 브랜치, detached commit 또는 요청된 기준 commit의 새 브랜치와 일치하는지 확인합니다. 생성과 동일한 정리 규칙이 적용됩니다. `restore`가 Git으로 대체되면 Paseo는 작업공간의 manager 소유권을 지워 이후 보관에도 Git을 사용합니다.

전체 [작업 트렁크 예시](https://github.com/getpaseo/paseo/tree/main/plugin-examples/worktrunk)를 참조하세요.

## 터널 공급자 {#tunnel-providers}

**Paseo 0.18이 필요합니다.** `index.server.ts`에서 `server.registerTunnelProvider()`로 터널 공급자를 등록하면 로컬 HTTP 대상(`host:port`)을 공개 HTTPS URL로 제공할 수 있습니다. 등록 시 반환되는 정리 함수를 호출하면 공급자 등록을 해제하고 해당 공급자가 공개한 터널을 모두 닫습니다.

```ts
import {
  execCommand,
  spawnProcess,
  terminateProcess,
  type PluginServerContext,
} from "@getpaseo/plugin/server";

export default function contribute(server: PluginServerContext) {
  return server.registerTunnelProvider({
    id: "custom-tunnel",
    label: "Custom Tunnel",
    description: "Expose local HTTP targets through a custom tunnel binary.",
    docsUrl: "https://example.com/docs/custom-tunnel",
    async status({ signal }) {
      try {
        const { stdout } = await execCommand("custom-tunnel", ["--version"], {
          signal,
          timeout: 5_000,
        });
        return { status: "available", detail: stdout.trim() || undefined };
      } catch {
        return {
          status: "unavailable",
          reason: "custom-tunnel is not installed or not on PATH.",
          installUrl: "https://example.com/install",
          fixHint: "Install custom-tunnel and make sure that it is on PATH.",
        };
      }
    },
    async open(target, { report, signal }) {
      report({ type: "connecting" });
      const child = spawnProcess("custom-tunnel", ["http", `${target.host}:${target.port}`], {
        stdio: "pipe",
      });
      signal.addEventListener(
        "abort",
        () => {
          void terminateProcess(child, "SIGTERM").catch(() => undefined);
        },
        { once: true },
      );
      let ready = false;
      child.stderr.on("data", (chunk) => {
        if (ready || signal.aborted) return;
        const match = /https:\/\/[a-z0-9.-]+/i.exec(String(chunk));
        if (!match) return;
        ready = true;
        report({ type: "ready", url: match[0], stability: "ephemeral" });
      });
      await new Promise<void>((resolve, reject) => {
        child.once("error", reject);
        child.once("close", () => resolve());
      });
      report({ type: "closed", reason: signal.aborted ? "aborted" : undefined });
    },
  });
}
```

- `id`는 `/^[a-z][a-z0-9._-]*$/`와 일치해야 하며, 설치된 플러그인과 내장 플러그인을 통틀어 고유해야 합니다.
- `status({ paseo, signal })`은 공급자가 이 호스트에서 터널을 열 수 있는지 확인합니다. `{ status: "available", detail? }` 또는 `{ status: "unavailable", reason, installUrl?, fixHint? }`를 반환하세요.
- `open(target, { paseo, signal, report })`는 `signal`로 중단을 요청하거나 터널이 닫힐 때까지 대상 하나를 공개하는 작업을 관리합니다. `target`에는 `{ id, host, port, label?, slug? }`가 들어 있습니다.
- 상태가 바뀔 때마다 `report(event)`를 호출하세요.
  - `{ type: "connecting", detail? }`
  - `{ type: "ready", url, stability?: "ephemeral" | "stable", detail? }`
  - `{ type: "reconnecting", reason? }`
  - `{ type: "error", message, recoverable?: boolean }`
  - `{ type: "closed", reason? }`
- 터널이 열려 있는 동안에는 `open()`을 대기 상태로 유지하세요. `signal`로 중단을 요청하면 하위 프로세스를 중지하거나 원격 규칙을 해제하고 `{ type: "closed" }`를 보고한 뒤 프라미스를 이행하세요. `ready`를 보고하기 전에 `open()`이 예외를 던지거나 종료되면 Paseo는 해당 공개 요청을 실패로 처리하고 관련 리소스를 정리합니다.

전체 코드는 [터널 공급자 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/tunnel-provider)를 참고하세요.

## 진입점과 정리

각 진입점은 기여 함수 하나를 기본으로 내보내고 정리 함수를 반환합니다. 클라이언트 진입점은 `PluginClientContext`를, 서버 진입점은 `PluginServerContext`를 전달받습니다. 클라이언트 등록 메서드는 멱등성을 갖는 제거 함수를 반환하지만, 헤더 버튼과 작성기 필은 `{ update, remove }` 핸들을 반환합니다. 진입점의 정리 함수는 Paseo가 남아 있는 등록을 제거하기 전에 실행됩니다.

```ts
import type { PluginClientContext } from "@getpaseo/plugin/client";
import { Main } from "./client/main";

export default function contribute(client: PluginClientContext) {
  client.addScreen({ id: "main", title: "My plugin", Component: Main });
  return () => {};
}
```

정리 함수는 비동기일 수 있습니다. 플러그인이 생성한 타이머, 감시자, 소켓 및 기타 리소스를 해제하세요. 다시 로드, 비활성화 및 제거는 영향을 받는 설치본을 폐기합니다. 서버 플러그인을 중지하면 데몬 세션도 닫고 하위 프로세스도 중지합니다. 일시적 연결 해제 중 유지되는 동작을 비롯한 클라이언트 설치본의 규칙은 [호스트와 수명 주기](#hosts-and-lifecycle)를 따릅니다.

## 알림 {#notifications}

**Paseo 0.18이 필요합니다.** 서버 훅, RPC 핸들러 또는 백그라운드 감시자에서 `server.notifications.send()`를 호출하거나, [에이전트 도구](/docs/plugins/hooks#attach-tools-to-agents)에서 `AgentToolContext`를 통해 `notifications.send()`를 호출해 사용자에게 알림을 보내세요. 사용자가 데스크톱이나 웹 클라이언트를 사용 중이면 해당 클라이언트에 알림을 표시하고, 자리를 비운 경우에는 모바일 푸시 알림을 보냅니다.

```ts
// index.server.ts
import type { PluginServerContext } from "@getpaseo/plugin/server";

export default function contribute(server: PluginServerContext) {
  const unhook = server.addHook("agent.turn.after", async ({ agent, outcome }) => {
    if (outcome.kind !== "failed" || agent.background) return;
    await server.notifications.send({
      title: agent.title ?? "Agent failed",
      body: outcome.error.message,
      key: `agent-failed:${agent.id}`,
      open: { type: "agent", agentId: agent.id },
      data: { agentId: agent.id },
    });
  });
  return () => unhook();
}
```

### 알림 전송 필드와 제한

| 필드 | 필수 | 제한 및 동작 |
| ------- | -------- | ----------------------------------------------------------------------------------------------------------------- |
| `title` | 예 | 앞뒤 공백을 제거한 뒤에도 비어 있지 않은 문자열이어야 합니다. 160자를 초과하면 160자로 자릅니다. |
| `body` | 예 | 문자열의 앞뒤 공백을 제거합니다. 500자를 초과하면 500자로 자릅니다. |
| `key` | 아니요 | 앞뒤 공백을 제거한 1~128자 문자열입니다. 최근 60초 안에 같은 범위에서 이미 `sent`된 키면 `deduplicated`를 반환합니다. |
| `open` | 아니요 | 핸들러가 알림 탭을 처리하지 않을 때 열 대상을 지정합니다. ID는 최대 256자, 직렬화한 대상은 UTF-8 기준 최대 1,024바이트입니다. |
| `data` | 아니요 | `client.onNotificationOpen`에 전달할 일반 JSON 객체입니다. 직렬화한 크기는 UTF-8 기준 최대 1,024바이트입니다. |

`open`에 다음과 같이 대상을 지정하면 클라이언트 진입점 없이도 알림을 탭했을 때 해당 대상을 열 수 있습니다.

- `{ type: "agent", agentId: string }`은 에이전트를 열고 포커스를 옮깁니다. 사용자가 이미 해당 에이전트를 보고 있다면 Paseo는 [알림을 억제합니다](#suppressed-notifications).
- `{ type: "workspace", workspaceId: string }`은 작업공간을 엽니다.
- `{ type: "screen", screenId: string, params?: Record<string, string> }`은 URL 매개변수를 전달해 플러그인 화면을 엽니다.

중복 제거와 속도 제한은 범위별로 적용됩니다. `agent` 대상이 있는 알림은 해당 에이전트 범위에 포함되고, 그 밖의 모든 알림은 플러그인 범위에 포함됩니다. 두 에이전트가 같은 `key`를 보낼 수 있으며 한 에이전트의 버스트는 다른 에이전트를 제한하지 않습니다. 모든 에이전트 대상 알림은 버스트 60개, 초당 1개 보충의 공통 상한도 공유합니다.

`server.notifications.send()`가 반환하는 프라미스의 결과는 다음 중 하나입니다.

- `{ status: "sent", notificationId: string }`은 데몬이 전송 요청을 수락했음을 나타냅니다. 수신을 확인하는 것은 아니며 사용자가 음소거했거나 수신할 기기가 없을 수 있습니다.
- `{ status: "suppressed", reason: "focused" }`는 사용자가 이미 `open`의 에이전트를 보고 있을 때 반환됩니다.
- `{ status: "deduplicated" }`는 지난 60초 동안 같은 범위에서 보낸 알림의 `key`와 일치할 때 반환됩니다.
- `{ status: "rate_limited" }`는 범위가 토큰 버킷의 전송 한도(버스트 10개, 6초마다 1개 보충)를 초과했거나 에이전트 대상 알림이 공통 상한을 초과하면 반환됩니다.

잘못된 필드가 있거나 `title`이 비어 있거나 `open` 또는 `data`가 UTF-8 기준 1,024바이트를 초과하면 반환된 프라미스가 거부됩니다. 사용자는 **설정 → 알림**에서 모든 플러그인의 알림을 끄거나 개별 플러그인의 알림을 끌 수 있습니다.

### 억제된 알림 {#suppressed-notifications}

Paseo는 `open.type`이 `"agent"`이고 데스크톱 또는 웹 앱이 다음 조건을 모두 충족할 때만 알림을 억제합니다.

- 앱이 표시되고 해당 에이전트에 포커스되어 있습니다.
- 사용자가 최근 3분 안에 앱에서 활동했습니다.

iOS와 Android 앱은 여기에 포함되지 않습니다. 억제된 알림은 시스템 알림이나 푸시를 보내지 않습니다. 속도 제한에는 포함되지만 `key`는 소비하지 않으므로 사용자가 다른 곳을 본 뒤 같은 전송을 전달할 수 있습니다. Paseo는 자동으로 재시도하지 않습니다.

### 클라이언트에서 알림 탭 처리하기

`data`에 따라 알림을 탭했을 때 열 대상을 직접 정하려면 `index.client.tsx`에서 `client.onNotificationOpen(handler)`를 등록하세요.

```tsx
// index.client.tsx
import type { PluginClientContext } from "@getpaseo/plugin/client";

export default function contribute(client: PluginClientContext) {
  const unsub = client.onNotificationOpen(({ event, openScreen, navigation }) => {
    if (typeof event.data?.agentId === "string") {
      navigation.openAgent({ agentId: event.data.agentId, focusHost: true });
    } else {
      openScreen({
        screenId: "alert",
        params: { notificationId: event.notificationId },
      });
    }
  });
  return () => unsub();
}
```

핸들러는 `PluginCommandCapabilities`(`paseo`, `rpc`, `openScreen`, `composers`, `openSettings`), `navigation.openAgent`, `navigation.openWorkspace`, `event: { type: "opened", notificationId, data }`를 전달받습니다. `onNotificationOpen`을 등록하면 해당 플러그인의 모든 알림 탭을 직접 처리합니다. 앱이 종료된 상태에서 사용자가 알림을 탭해 앱을 실행하면 Paseo는 대상 호스트의 플러그인 카탈로그를 모두 불러온 뒤 핸들러를 호출합니다. 등록된 핸들러가 없거나, 등록된 핸들러가 모두 예외를 던지거나, 제한 시간 내에 카탈로그를 불러오지 못하면 Paseo는 알림의 `open`에 지정한 대상을 엽니다. 예제는 `plugin-examples/notifications`를 참고하세요.

## 수명 주기 훅

`server.addHook(name, handler)`로 비동기 핸들러를 등록하세요. `agent.open.before`는 읽기 전용 `request.capabilities`(`tools`, `disabledTools`, `appendSystemPrompt`, `mcpServers`)를 전달하므로 플러그인은 도구나 지침을 연결하기 전에 실제 전달 기능을 확인할 수 있습니다. `defineAgentTool` 핸들러는 `{ agent, paseo, notifications, signal }`(`AgentToolContext`)를 받습니다. 이름, payload, 순서, 오류 및 전체 예제는 [훅](/docs/plugins/hooks)을 참고하세요.

## 사이드바 보기

`addSidebarView({ id, title, description?, Component })`는 사이드바 콘텐츠 영역을 대체하는 선택적 보기를 등록합니다. 정리 함수를 반환합니다. 사용자가 설정 > 사이드바에서 보기 하나를 선택하며, 등록만으로 활성화되지는 않습니다. props, ref 기반 쿼리와 작업, 기기 상태 및 테마 토큰은 [사이드바 보기 만들기](sidebar-views.md)를 참조하세요.

`client.sidebarView`(`PluginSidebarViewController`)를 사용하면 플러그인이 자체 등록한 사이드바 보기와
`"default"`를 확인하고 전환할 수 있습니다.

- `isActive(viewId)`는 해당 보기(또는 `"default"`)가 현재 활성 상태이면 `true`를 반환합니다. 이 플러그인 설치본이 소유하지 않은 보기는 항상 `false`를 반환합니다.
- `select(viewId)`는 이 플러그인이 등록한 `viewId`(또는 `"default"`)로 전환합니다. 소유하지 않은 보기 ID로 호출하면 활성 보기를 변경하지 않고 거부합니다.
- `selectDefault()`는 `"default"`를 복원합니다.
- `toggle(viewId)`는 `viewId`가 비활성 상태이면 활성화하고, 활성 상태이면 `"default"`로 돌아갑니다.
- `subscribe(listener)`는 활성 사이드바 보기 선택이 변경될 때 알리고 정리 함수를 반환합니다. Paseo는 플러그인이 중지될 때 활성 구독도 해제합니다.

```ts
const stop = client.addSidebarView({
  id: "agents",
  title: "Agents",
  Component: AgentsView,
});

const unsub = client.sidebarView.subscribe(() => {
  if (client.sidebarView.isActive("agents")) {
    // React to activation.
  }
});

await client.sidebarView.toggle("agents");
```

## 화면과 사이드바 항목

화면은 플러그인 UI의 전체 페이지입니다. 사이드바 항목은 Paseo가 사이드바 헤더나 푸터에 렌더링하는 구성 요소이며, 누르면 무엇을 할지 자체적으로 결정합니다. 화면을 등록한 뒤 그 화면을 여는 항목을 등록하세요.

`client/main.tsx`:

```tsx
import type { PluginScreenProps } from "@getpaseo/plugin/client";
import { useMemo } from "react";
import { Text, View } from "react-native";

export function Main({ theme, host, layout }: PluginScreenProps) {
  const styles = useMemo(
    () => ({
      screen: {
        flex: 1,
        padding: layout.compact ? 16 : 24,
        backgroundColor: theme.colors.surface0,
      },
      title: { color: theme.colors.foreground },
      detail: { color: theme.colors.foregroundMuted },
    }),
    [theme, layout.compact],
  );
  return (
    <View style={styles.screen}>
      <Text style={styles.title}>{host.label}</Text>
      <Text style={styles.detail}>{layout.platform}</Text>
    </View>
  );
}
```

`index.client.tsx`:

```tsx
import type { PluginClientContext, PluginSidebarItemProps } from "@getpaseo/plugin/client";
import { SidebarRow } from "@getpaseo/plugin/client/ui";
import { Main } from "./client/main";

function MainItem({ currentScreen, openScreen }: PluginSidebarItemProps) {
  return (
    <SidebarRow
      icon="Blocks"
      active={currentScreen?.screenId === "main"}
      onPress={() => openScreen({ screenId: "main" })}
    />
  );
}

export default function contribute(client: PluginClientContext) {
  client.addScreen({ id: "main", title: "My plugin", Component: Main });
  client.addSidebarHeaderItem({ id: "main", title: "My plugin", Component: MainItem });
  return () => {};
}
```

`PluginScreenProps`에는 다음 필드가 있습니다.

| 필드 | 의미 |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `theme` | 활성 Paseo 테마의 타입이 지정된 `PluginTheme` 색상 및 글꼴 크기 토큰. |
| `host` | 선택한 호스트의 `id`와 표시용 `label`. |
| `layout` | `compact`와 `ios`, `android` 또는 `web` 플랫폼. |
| `params` | 화면을 열 때 전달한 매개변수. 문자열 키와 값으로 구성되며 없으면 `{}`. |
| `openScreen` | 화면의 호스트에서 이 플러그인의 화면 중 하나를 `{ screenId, params? }`로 엽니다. 알 수 없는 화면 ID는 오류를 일으킵니다. Paseo 0.19.1보다 새로운 앱이 필요합니다. [`requirements.app`](#requirements)을 설정하거나 이전 앱에서 `typeof openScreen === "function"`을 확인하세요. |
| `navigation` | 선택적 클라이언트 탐색 기능. `openAgent({ agentId, serverId? })`와 `openWorkspace({ workspaceId, serverId? })`는 `serverId`의 대상을 열며, 생략하면 선택한 호스트에서 엽니다. `openBrowser({ url, workspaceId, serverId? })`는 Electron에서만 사용할 수 있습니다. [링크와 브라우저](#external-links-and-workspace-browsers)를 참고하세요. |

`navigation?.supportsFocusHost`이 true인 경우 `focusHost: true`을 `openAgent` 또는 `openWorkspace`에 전달합니다.
Paseo 작업공간 사이드바에서 대상 호스트만 선택하고 프로젝트와 레이블을 지웁니다.
필터링하고 그룹화 모드를 유지합니다. 기존 필터를 유지하려면 옵션을 생략하세요.

```ts
if (navigation?.supportsFocusHost) {
  navigation.openAgent({ agentId, serverId, focusHost: true });
}
```

Paseo는 경로, 헤더, 닫기 작업, 호스트 선택기, 오류 경계, 쿼리 클라이언트를 관리합니다. 플러그인은 화면 본문을 관리합니다.

`addScreen({ id, title, Component })`는 화면을 등록합니다. `title`은 화면 헤더의 제목으로,
[표시 텍스트](#runtime-translations)이거나 화면 매개변수를 받아 표시 텍스트를 반환하는 함수입니다.
매개변수나 언어가 바뀌면 함수가 다시 실행됩니다. 유효하지 않거나 비어 있는 리터럴 제목은 거부됩니다.
제목 함수가 오류를 일으키거나 빈 문자열로 확인되면 화면 ID가 표시되고 화면은 계속 렌더링됩니다.

`openScreen({ screenId, params })`은 봇 화면에 표시할 봇과 같은 매개변수와 함께 화면을 엽니다. 매개변수는 화면 URL의 쿼리에 저장되므로 새로 고침, 뒤로/앞으로 이동, 화면 링크에서도 유지됩니다. 문자열 키는 어떤 것이든 사용할 수 있지만 값은 문자열이어야 하며, 다른 유형은 오류를 일으킵니다. 같은 화면을 다른 매개변수로 열면 새 매개변수가 표시됩니다.

### 사이드바 항목

`addSidebarHeaderItem`은 사이드바 위쪽 목록에 행을 추가합니다. `addSidebarFooterItem`은 **Add project**와 푸터 아이콘 행 사이의 푸터에 행을 추가합니다. 아이콘 행은 고정되어 있으며 플러그인은 그곳에 추가할 수 없습니다. 두 메서드 모두 `{ id, title, Component }`를 받습니다. `title`은 사용자가 항목을 재배치하고 숨기는 **Settings > Sidebar**에서 항목 레이블로 사용되며, `SidebarRow`의 기본 레이블과 접근성 레이블이기도 합니다. 설정에서는 이런 항목에 일반 플러그인 아이콘을 표시하며, 더 이상 사용하지 않는 `addSidebarItem`의 행은 등록된 아이콘을 유지합니다.

플러그인이 여러 호스트에 설치되어 있으면 항목은 앱에 표시된 화면의 호스트에서 렌더링됩니다. 해당 호스트의 화면 밖에서는 플러그인 화면에서 마지막으로 선택했거나 항목에서 마지막으로 연 호스트를 사용하고, 그런 호스트가 없으면 첫 번째 호스트를 사용합니다.

`Component`는 `PluginSidebarItemProps`를 받습니다.

| 필드 | 의미 |
| ------------------------- | --------------------------------------------------------------------------------------------- |
| `theme`, `host`, `layout` | `PluginScreenProps`와 동일. |
| `currentScreen` | 항목의 호스트에서 열린 이 플러그인 화면의 `{ screenId, params }` 또는 `null`. |
| `openScreen(input)` | 이 플러그인의 화면 중 하나를 `{ screenId, params? }`로 염. 알 수 없는 화면 ID는 오류를 일으킴. |
| `openPopover(Content)` | 넓은 레이아웃에서는 누른 행에 고정된 팝오버로, 컴팩트 레이아웃에서는 하단 시트로 `Content`를 염. |

`Content`는 `theme`, `host`, `layout`, `close()`, `openScreen(input)`을 받습니다. 화면을 열면 팝오버가 닫힙니다.

팝오버는 호스트 스크롤 래퍼나 바깥쪽 패딩이 없는 제한된 원시 캔버스를 구성 요소에 제공합니다(넓은 레이아웃에서 `minWidth: 280`, `maxWidth: 420`, `maxHeight: 440`, 컴팩트 레이아웃에서 호스트 하단 안전 영역을 제외한 화면 높이 80% 상한의 하단 시트). 패딩을 직접 제공하고, 스크롤 가능한 본문은 `@getpaseo/plugin/client/ui`의 `<ScrollView>` 또는 `<FlatList>`로 감싸세요(예: `<View style={{ flex: 1, minHeight: 0 }}><Header /><ScrollView style={{ flex: 1 }}>...</ScrollView><Footer /></View>`). 그러면 하나의 레이아웃이 데스크톱 팝오버와 모바일 하단 시트에서 동일하게 작동합니다.

`@getpaseo/plugin/client/ui`의 사이드바 키트로 항목을 렌더링하세요.

| 구성 요소 | props 및 동작 |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SidebarRow` | 필수 `onPress`; 선택적 `icon`([아이콘](#icons)의 모든 형식), `label`, `active`, `trailing`, `id`. 전체 너비 행. `trailing`은 행의 pressable 옆에 렌더링되므로 그 안의 버튼은 독립적으로 눌리고 나머지 영역은 행을 누름. `id`는 테스트 ID에서 한 항목의 여러 행을 구분함. |
| `SidebarSeparator` | props 없음. 행 그룹 사이에 표시하는 사이드바 구분선. |

누름이 행에서 발생했든 `trailing` 콘텐츠에서 발생했든 팝오버는 눌린 행에 고정됩니다. 따라서 행별 "More" 버튼은 해당 행 옆에 팝오버를 엽니다.

```tsx
import type { PluginSidebarItemProps, PluginPopoverProps } from "@getpaseo/plugin/client";
import { SidebarRow } from "@getpaseo/plugin/client/ui";
import { Pressable, Text } from "react-native";

function SyncDetails({ theme, close, openScreen }: PluginPopoverProps) {
  return (
    <Pressable style={{ padding: 12 }} onPress={() => openScreen({ screenId: "sync" })}>
      <Text style={{ color: theme.colors.foreground }}>Open sync history</Text>
    </Pressable>
  );
}

function SyncItem({ openPopover }: PluginSidebarItemProps) {
  return <SidebarRow icon="RefreshCw" onPress={() => openPopover(SyncDetails)} />;
}

client.addSidebarFooterItem({ id: "sync", title: "Sync", Component: SyncItem });
```

오류를 일으키는 항목은 아무것도 렌더링하지 않고, 나머지 사이드바는 계속 작동합니다.

#### 항목 하나에 여러 행 두기

항목의 `Component`는 프래그먼트, 배열, `null`을 반환할 수 있으므로 항목 하나가 런타임에 변하는 목록을 렌더링할 수 있습니다. 설정에는 항목이 한 번만 표시되며, 하나의 블록으로 이동하고 숨김 처리됩니다. 다음 항목은 봇별로 행을 표시하고 봇 ID를 매개변수로 전달해 해당 봇의 화면을 엽니다.

```tsx
import type {
  PluginClientContext,
  PluginScreenProps,
  PluginSidebarItemProps,
} from "@getpaseo/plugin/client";
import { SidebarRow, SidebarSeparator } from "@getpaseo/plugin/client/ui";
import { Text } from "react-native";
import { botName, useBots } from "./client/bots";

function BotScreen({ theme, params }: PluginScreenProps) {
  return <Text style={{ color: theme.colors.foreground }}>Bot {params.botId}</Text>;
}

function BotsItem({ currentScreen, openScreen }: PluginSidebarItemProps) {
  const bots = useBots();
  const openBotId = currentScreen?.screenId === "bot" ? currentScreen.params.botId : null;
  return (
    <>
      <SidebarSeparator />
      {bots.map((bot) => (
        <SidebarRow
          key={bot.id}
          id={bot.id}
          icon="Bot"
          label={bot.name}
          active={bot.id === openBotId}
          onPress={() => openScreen({ screenId: "bot", params: { botId: bot.id } })}
        />
      ))}
    </>
  );
}

export default function contribute(client: PluginClientContext) {
  client.addScreen({
    id: "bot",
    title: (params) => botName(params.botId) ?? "Bot",
    Component: BotScreen,
  });
  client.addSidebarHeaderItem({ id: "bots", title: "Bots", Component: BotsItem });
  return () => {};
}
```

#### 런타임에 항목 추가 및 제거

`addSidebarHeaderItem`과 `addSidebarFooterItem`은 진입점이 반환된 후에도 작동합니다. 각각 제거 함수를 반환하며, 항목은 다시 불러오지 않고도 나타나거나 사라집니다.

```tsx
let removeAlerts: (() => void) | null = null;

function showAlerts(client: PluginClientContext) {
  removeAlerts ??= client.addSidebarFooterItem({
    id: "alerts",
    title: "Alerts",
    Component: AlertsItem,
  });
}

function hideAlerts() {
  removeAlerts?.();
  removeAlerts = null;
}
```

### 작업공간 행 배지 항목

`addWorkspaceRowBadgeItem({ id, title, icon, Component })`은 사이드바의 각 작업공간
제목 아래 행에 해당 행의 기본 항목(호스트, 풀 리퀘스트, 검사, 서비스, 레이블) 뒤로 항목을 추가합니다.
`title`과 `icon`은 구분선 아래의 별도 플러그인 그룹에서 사이드바 **Show** 메뉴에 표시되는
항목의 토글에 레이블을 붙입니다. 항목은 처음에 표시됩니다.

`Component`는 플러그인이 설치된 호스트의 각 작업공간 행마다 한 번씩 렌더링되며
`PluginWorkspaceRowBadgeItemProps`인 `theme`, `host`, `layout`, `workspaceId`를 받습니다. 작업공간에 표시할
내용이 없으면 `null`을, 그렇지 않으면 `@getpaseo/plugin/client/ui`의 `WorkspaceRowBadge`를 렌더링하세요.

| Prop                 | 의미                                                                           |
| -------------------- | ------------------------------------------------------------------------------ |
| `icon`               | 선택 사항. 행의 글리프 크기로 그려지는 모든 [아이콘](#icons) 형식입니다.              |
| `label`              | 선택 사항. 짧은 단어입니다. `icon`과 `label`이 모두 없는 배지는 아무것도 그리지 않습니다. |
| `tone`               | `"muted"`(기본값), `"success"`, `"warning"`, `"danger"` 또는 `"info"`입니다.        |
| `accessibilityLabel` | 기본값은 `label`, 그다음은 항목의 `title`입니다.                              |

이 행은 자체 항목처럼 배지 간격을 배치하며 `null`을 반환하면 빈 간격도 남지 않습니다. 원하는 만큼
많은 배지를 렌더링하세요. 모든 행이 이 구성 요소를 렌더링하므로 작업공간마다 가져오지 말고 하나의 쿼리를 행 간에 공유하세요. 플러그인의 React Query 클라이언트는 호스트에 있는 플러그인의 모든 구성 요소가 공유합니다.

```tsx
import type { PluginWorkspaceRowBadgeItemProps } from "@getpaseo/plugin/client";
import { useRpc } from "@getpaseo/plugin/client";
import { WorkspaceRowBadge } from "@getpaseo/plugin/client/ui";
import { useQuery } from "@tanstack/react-query";

function ReviewState({ workspaceId }: PluginWorkspaceRowBadgeItemProps) {
  const list = useRpc(reviewStates);
  const { data } = useQuery({
    queryKey: ["review-states"],
    queryFn: () => list({}),
    refetchInterval: 5000,
  });
  const state = data?.[workspaceId];
  if (!state) return null;
  return <WorkspaceRowBadge icon="Eye" label={state.label} tone="warning" />;
}

client.addWorkspaceRowBadgeItem({
  id: "review",
  title: "Review",
  icon: "Eye",
  Component: ReviewState,
});
```

이 API보다 이전의 앱에는 `addWorkspaceRowBadgeItem`이 없으므로 호출하기 전에 있는지 확인하세요.

[작업공간 행 배지 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/workspace-row-badges)를 참조하세요.

## 호스트 UI

클라이언트 코드에서 `@getpaseo/plugin/client/ui`를 통해 Paseo가 제공하는 UI를 가져오세요. 다음 예제는 제어형 모달을 열고, 호스트 아이콘을 렌더링하고, 토스트로 작업 결과를 알립니다.

```tsx
import type { PluginSurfaceProps } from "@getpaseo/plugin/client";
import { Icon, Modal, useToast } from "@getpaseo/plugin/client/ui";
import { useState } from "react";
import { Pressable, Text, View } from "react-native";

export function IssueActions({ theme }: PluginSurfaceProps) {
  const [open, setOpen] = useState(false);
  const toast = useToast();

  function saveIssue() {
    toast.show("Issue saved", { variant: "success" });
    setOpen(false);
  }

  return (
    <View>
      <Pressable accessibilityRole="button" onPress={() => setOpen(true)}>
        <View style={{ flexDirection: "row", alignItems: "center", gap: 8 }}>
          <Icon name="Pencil" size={18} color={theme.colors.foreground} />
          <Text style={{ color: theme.colors.foreground }}>Edit issue</Text>
        </View>
      </Pressable>

      <Modal
        title="Edit issue"
        icon={<Icon name="Pencil" size={18} color={theme.colors.foreground} />}
        open={open}
        onOpenChange={setOpen}
      >
        <Modal.Content>
          <Pressable accessibilityRole="button" onPress={saveIssue}>
            <Text style={{ color: theme.colors.foreground }}>Save</Text>
          </Pressable>
        </Modal.Content>
      </Modal>
    </View>
  );
}
```

### Markdown

웹, iOS, Android에서 Paseo의 Markdown 표현으로 문자열을 렌더링하려면
`@getpaseo/plugin/client/ui`에서 `Markdown`을 가져오세요.

```tsx
import { Markdown } from "@getpaseo/plugin/client/ui";

<Markdown>{"## Review\n\nThe checks **passed**."}</Markdown>;
```

`children`은 유일한 prop이며 문자열이어야 합니다. 값을 갱신하면 새 콘텐츠가 즉시 렌더링되고 빈 문자열은
아무것도 렌더링하지 않습니다. 호스트가 테마, 텍스트 선택, 코드 블록, 표, 다이어그램 및 링크 처리를
제공합니다. 포함된 표면이 작업공간 컨텍스트를 제공하면 작업공간 파일 링크와 이미지도 이를 사용합니다.

이 구성 요소는 페이지 패딩이나 스크롤 컨테이너를 추가하지 않습니다. 필요하면 바깥쪽 레이아웃이나
스크롤 뷰를 사용하세요. 콘텐츠를 가져오고 로딩 또는 오류 상태를 표시하는 일은 플러그인이 담당합니다.

### 에이전트 채팅

탭의 헤더를 제외하고 에이전트의 대화를 탭과 같은 방식으로 화면, 패널 또는 모달에 표시하려면
`@getpaseo/plugin/client/ui`에서 `AgentChat`을 가져오세요. 다음 화면은 왼쪽에 에이전트를 나열하고,
오른쪽에서 단순한 메시지 입력란을 통해 선택한 에이전트와 대화합니다.

```tsx
import { AgentChat } from "@getpaseo/plugin/client/ui";
import { useState } from "react";
import { View } from "react-native";
import { AgentList } from "./agent-list";

export function Overseer() {
  const [agentId, setAgentId] = useState<string | null>(null);
  return (
    <View style={{ flex: 1, flexDirection: "row" }}>
      <AgentList selected={agentId} onSelect={setAgentId} />
      {agentId ? <AgentChat agentId={agentId} composer={{ controls: "none" }} /> : null}
    </View>
  );
}
```

| Prop | 기본값 | 의미 |
| ---------- | ------------------------------ | --------------------------------------------------------------------------- |
| `agentId` | 필수 | 표시할 에이전트. |
| `hostId` | 플러그인 설치본의 호스트 | 에이전트가 실행되는 호스트. |
| `composer` | 에이전트 탭의 작성기 | `false`는 작성기 없이 대화를 표시하고, 객체는 작성기를 구성합니다. |
| `testID` | 없음 | 채팅 루트의 테스트 식별자. |

`composer`는 다음 항목을 받습니다.

| 필드 | 값 | 의미 |
| ------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `controls` | `"all"`(기본값) 또는 `"none"` | `"all"`은 에이전트 탭의 작성기입니다. `"none"`은 텍스트 입력란과 Send만 남기며, 모델·모드·사고 제어, 파일 첨부(버튼, 붙여넣기, 드롭), 음성, 자동 완성, 사용량 미터를 제공하지 않습니다. |
| `placeholder` | 문자열 | 텍스트 입력란의 자리 표시자를 교체합니다. |

대화는 호스트 자체의 대화입니다. 플러그인과 다른 플러그인이 기여한 [타임라인 항목](#timeline-items), 사용자가 위로 스크롤할 때 불러오는 이전 기록, 스트리밍, 권한, 되감기, 로딩·오류·보관 상태를 포함합니다. 구성 요소는 부모를 가득 채우고 헤더를 추가하지 않으며, 작성기는 하단에 있다가 화면 키보드 위로 이동합니다. 컴팩트 레이아웃에서는 예제의 목록과 채팅이 교대로 나타나도록 전체 화면을 할당하세요.

에이전트 탭과 다른 동작:

- **권한과 질문.** 작성기 유무와 관계없이 사용자가 채팅에서 응답합니다.
- **주의 필요.** 작성기가 있는 채팅은 표시되는 동안 포커스된 탭처럼 에이전트의 주의 필요 상태를 해제합니다. 작성기가 없는 채팅은 이 상태를 절대 해제하지 않으므로 미리 보기 페이지가 사용자의 주의가 필요한 에이전트를 숨기지 않습니다.
- **키보드.** 한 화면에 채팅이 여러 개면, 사용자가 가장 나중에 누르거나 입력한 채팅이 작업공간의 포커스된 창처럼 Escape(중단)와 전송을 담당합니다.
- **슬래시 텍스트.** `controls: "none"`에서는 사용자가 입력한 모든 내용이 `/exit`와 `/clear`를 포함해 그대로 에이전트에 전송됩니다. 탭의 작성기에서는 `/exit`가 에이전트를 보관하고 `/clear`가 에이전트를 보관한 뒤 작업공간에 새 초안을 열므로 플러그인 화면을 벗어납니다.
- **초안.** 채팅은 에이전트 탭에 표시되는 것과 같은 에이전트 자체의 초안을 편집합니다. 사용자가 탭에서 첨부한 파일은 해당 초안에 남습니다. `controls: "none"`에서는 이 파일이 텍스트 입력란 위에 표시되고, 제거할 수 있으며, 메시지와 함께 전송됩니다.
- **필 트랙 없음.** Tasks, Subagents, [작성기 필](#composer-pills)은 작업공간의 탭과 시트를 열므로 채팅에는 표시되지 않습니다.

탭에도 열려 있거나 여러 채팅에 표시되는 에이전트를 보여 줘도 추가 작업이 발생하지 않습니다. Paseo는 에이전트당 하나의 라이브 구독을 유지합니다.

이 API보다 이전 버전의 앱에는 `AgentChat`이 없으므로 export가 undefined입니다. 사용 가능 여부를 확인하고 없으면 에이전트 탭으로 대체하세요.

```tsx
{
  typeof AgentChat === "function" ? (
    <AgentChat agentId={agentId} composer={{ controls: "none" }} />
  ) : (
    <Button title="Open agent" onPress={() => navigation?.openAgent({ agentId })} />
  );
}
```

실행 가능한 [에이전트 채팅 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/agent-chat)는 메시지 입력란, 탭의 작성기, 작성기 없음 사이를 전환합니다.

### 모달

`Modal`은 좁은 레이아웃에서 하단 시트를 사용하고, 그 외에는 가운데 정렬된 대화상자를 사용합니다. 플러그인이 `open` 상태를 관리합니다.

| Prop | 타입 | 필수 | 동작 |
| -------------- | ------------------------- | -------- | -------------------------------------------- |
| `title` | `string` | 예 | 모달과 화면에 표시되는 헤더의 제목을 지정합니다. |
| `icon` | `ReactNode` | 아니요 | 헤더의 제목 앞에 렌더링됩니다. |
| `open` | `boolean` | 예 | `true`일 때 모달 내용을 표시합니다. |
| `onOpenChange` | `(open: boolean) => void` | 예 | 사용자가 모달을 닫으면 `false`를 전달받습니다. |
| `children` | `ReactNode` | 예 | `Modal.Content`를 포함합니다. |

`Modal.Content`는 호스트가 렌더링한 헤더 아래의 본문을 관리합니다.

| Prop | 타입 | 기본값 | 동작 |
| ----------------------- | ---------------------- | ------------------ | --------------------------------------------------------------------------------- |
| `children` | `ReactNode` | 필수 | 헤더 아래의 본문 콘텐츠입니다. |
| `style` | `StyleProp<ViewStyle>` | — | 빈 공간을 포함한 전체 본문 뷰포트의 스타일입니다. 배경에 사용하세요. |
| `contentContainerStyle` | `StyleProp<ViewStyle>` | 패딩 24, 간격 16 | 콘텐츠 레이아웃을 재정의합니다. 가장자리까지 이어지는 행에는 `padding: 0, gap: 0`을 설정하세요. |
| `scrollable` | `boolean` | `true` | 호스트가 본문을 스크롤합니다. 자체 스크롤러가 있는 제한된 본문에는 `false`를 설정하세요. |

일반 `Modal.Content`에는 이미 패딩과 스크롤 기능이 있습니다. 추가 여백을 원하지 않으면 패딩 래퍼를 하나 더 추가하지 마세요. 본문 스타일은 호스트 헤더, 드래그 핸들, 닫기 제어 항목을 그대로 유지합니다. 호스트는 좁은 네이티브 레이아웃에서 하단 안전 영역을 확보합니다. 콘텐츠 패딩을 0으로 설정해도 이 공간은 사라지지 않고 장식용 여백만 제거됩니다. 키보드 여유 공간은 별도로 처리됩니다.

`scrollable={false}`이면 본문이 사용 가능한 시트 높이를 채우고 가운데 대화상자는 사용 가능한 높이의 85%를 사용합니다. 목록에는 `flex: 1, minHeight: 0`을 사용하세요. 기본 스크롤 대화상자는 넓은 레이아웃에서 콘텐츠 크기에 맞춰집니다. 표시 방식은 좁은 데스크톱 창과 넓은 태블릿을 포함해 창 크기를 따릅니다.

닫기 버튼, 배경 영역, 플랫폼의 뒤로 가기 동작, 웹의 Escape 키, 좁은 레이아웃의 시트 제스처로 모달을 닫을 수 있습니다. 닫기 동작은 `onOpenChange(false)`를 호출합니다. 플러그인이 `open`을 갱신해야 모달이 닫힙니다.

모달의 자식 요소는 플러그인 런타임 컨텍스트를 유지합니다. 그 안에서도 `usePaseo`, `useRpc`, `useWorkspace`, `useAgent`가 작동합니다.

### 스크롤

React Native 스크롤러가 Paseo의 제스처와 충돌하는 곳에서는 `@getpaseo/plugin/client/ui`의 `ScrollView`와 `FlatList`를 가져오세요. React Native props와 ref를 받습니다.

- **표면에 관계없이 모든 가로 스크롤러**: 탭, 칩, 넓은 표, 코드가 해당합니다. `horizontal`을 사용하면 목록에서 시작한 좌우 스와이프로 목록을 스크롤합니다. 휴대폰에서는 측면 패널을 열거나 닫지 않고, 시트에서는 시트를 끌지 않습니다. `react-native`의 가로 스크롤러는 iOS와 Android에서 스와이프를 패널에 빼앗길 수 있습니다.
- **모달 또는 팝오버 안의 모든 스크롤러.** 좁은 레이아웃의 시트에서는 아래 설명과 같이 목록이 시트의 드래그 동작을 공유합니다. 팝오버에는 호스트 스크롤 래퍼가 없으므로 스크롤 가능한 팝오버 본문은 `<ScrollView>` 또는 `<FlatList>`로 감싸세요(`<View style={{ flex: 1, minHeight: 0 }}>` 컨테이너 안에서 `style={{ flex: 1 }}`). 데스크톱 팝오버에서는 일반 스크롤러로, 컴팩트 하단 시트에서는 시트 동작을 인식하는 스크롤러로 렌더링됩니다.

모달 또는 팝오버 밖의 세로 스크롤러는 어느 쪽에서 가져와도 동일하게 동작합니다. 하단 시트나 제스처 라이브러리를 직접 가져오지 마세요.

세로 스크롤 소유자는 기본 모달 본문 또는 `scrollable={false}`로 설정한 자체 목록 중 하나만 사용하세요. 기본 스크롤 본문 안에 고정 높이 세로 목록을 중첩하면 Android에서 시트와 제스처를 두고 충돌할 수 있습니다. 가로 스크롤은 호스트의 세로 본문과 함께 사용할 수 있습니다.

기본 본문과 SDK 목록은 네이티브 시트 제스처를 공유합니다. 스크롤하기 전에 위로 드래그해 확장하고, 목록 맨 위에서 아래로 드래그해 축소하거나 닫으세요. `scrollable={false}`는 제스처를 바꾸지 않고 호스트의 스크롤 컨테이너만 제거합니다. `scrollToEnd` 같은 목록 메서드를 사용하기 전에 시트를 확장하세요. 시트가 최대 높이보다 낮으면 목록 오프셋이 잠깁니다.

```tsx
import { FlatList, Modal } from "@getpaseo/plugin/client/ui";
import { Text } from "react-native";

// Inside your controlled Modal:
<Modal.Content
  scrollable={false}
  style={{ backgroundColor: theme.colors.surface1 }}
  contentContainerStyle={{ padding: 0, gap: 0 }}
>
  <FlatList
    style={{ flex: 1, minHeight: 0 }}
    data={items}
    keyExtractor={(item) => item.id}
    renderItem={({ item }) => (
      <Text style={{ padding: 16, color: theme.colors.foreground }}>{item.title}</Text>
    )}
  />
</Modal.Content>;
```

가로 탭은 기본 `Modal.Content` 안에 `<ScrollView horizontal style={{ flexGrow: 0 }}>…</ScrollView>`를 배치하세요. 콘텐츠의 세로 스크롤은 호스트에 맡깁니다.

### 복사와 붙여넣기

`copyText(text): Promise<void>`는 앱이 실행되는 기기의 클립보드에 씁니다. 사용자 동작에서 호출하고 성공을 알리기 전에 완료를 기다리세요. 플랫폼에서 복사를 거부하거나 클립보드를 사용할 수 없으면 거부됩니다. 브라우저 권한과 보안 컨텍스트 요구 사항도 그대로 적용됩니다.

```tsx
import { copyText, useToast } from "@getpaseo/plugin/client/ui";

// Inside your component:
const toast = useToast();
async function copyResult() {
  try {
    await copyText(result);
    toast.show("Copied", { variant: "success" });
  } catch {
    toast.error("Could not copy. Select the text and use Copy.");
  }
}
```

프로그래밍 방식 복사와 네이티브 텍스트 선택은 별개의 상호작용입니다. 길게 눌러 선택하고 OS 복사 기능을 사용하려면 `<Text selectable>`을 사용하세요. 모달 양식에는 `@getpaseo/plugin/client/ui`의 `TextInput`을 가져오세요. React Native 입력 props와 ref를 받고 OS 붙여넣기를 지원하며, 네이티브 시트에 포커스를 등록하므로 키보드가 양식을 위로 올릴 수 있습니다. 시트 밖에서는 일반 입력을 사용합니다. 일반 React Native 입력도 붙여넣기를 지원하지만 시트에 포커스를 등록하지 않아 키보드가 입력을 가릴 수 있습니다. OS 붙여넣기에는 클립보드 읽기 API가 필요하지 않습니다. 네이티브 플러그인에서는 DOM 클립보드 코드와 `react-native`의 더 이상 사용되지 않는 `Clipboard` 내보내기를 피하세요.

실행 가능한 [모달 UI 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/modal-ui)에는 패딩된 양식, 전체 너비 행, 가상 목록, 가로 탭, 복사/붙여넣기 입력이 포함되어 있습니다.

### 토스트

`useToast()`는 두 가지 메서드를 반환합니다.

| 메서드 | 동작 |
| ------------------------- | ----------------------------------------------------------- |
| `show(message, options?)` | `durationMs`를 지정하지 않으면 2,200ms 동안 토스트를 표시합니다. |
| `error(message)` | 3,200ms 동안 오류 토스트를 표시합니다. |

`show`는 다음 옵션을 받습니다.

| 옵션 | 타입 | 기본값 |
| ------------ | ---------------------------------------------------------- | ----------- |
| `variant` | `"default" \| "info" \| "success" \| "warning" \| "error"` | `"default"` |
| `durationMs` | `number` | `2200` |

다른 토스트를 표시하면 현재 표시 중인 토스트가 교체됩니다. 빈 메시지는 무시됩니다.

### 아이콘

모든 기여의 `icon` 필드는 `@getpaseo/plugin/client`에서 `PluginIcon`으로 타입이 지정된 다음 세 가지 형식 중 하나를 받습니다.

| 형식 | 예 | 용도 |
| ----------- | --------------------------- | --------------------------------------------------- |
| Lucide 이름 | `icon: "Scan"` | 모든 [Lucide 아이콘](https://lucide.dev/icons/). |
| 인라인 SVG | `icon: { svg: reviewIcon }` | 브랜드 마크 또는 Lucide에 없는 아이콘. |
| 구성 요소 | `icon: ReviewBadge` | 카운터처럼 상태에 따라 달라지는 아이콘. |

첨부 소스는 첨부된 각 항목이 소스의 아이콘을 저장하므로 Lucide 이름 또는 인라인 SVG(`PluginSerializableIcon`)를 받습니다.

Paseo는 기여를 등록할 때 아이콘을 검증합니다. 알 수 없는 Lucide 이름이나 규칙을 위반하는 SVG가 있으면 플러그인은 이유와 함께 실패합니다.

```text
Workspace panel review has an invalid icon: script elements are not allowed
```

Paseo는 표면의 아이콘 크기에 맞춰 인라인 SVG를 그리고, 표면의 아이콘 색상을 `currentColor`로 전달합니다. 테마를 따르려면 `currentColor`로 칠하세요. 고정된 채우기 색상은 그대로 유지됩니다.

구성 요소는 `PluginIconProps`인 `{ size, color }`를 전달받고 해당 크기 안에 렌더링합니다. 헤더 버튼과 작성기 필은 [`PluginButtonIconProps`](#custom-icons-and-popover-content)를 전달합니다.

#### SVG 규칙

인라인 SVG, 공급자 아이콘, 사용량 소스 아이콘에는 같은 규칙이 적용됩니다.

- 하나의 `<svg>` 문서이며 64KiB 이하여야 합니다.
- `<script>`, `<style>`, `<foreignObject>` 요소를 사용할 수 없습니다.
- `onclick` 같은 이벤트 핸들러 속성과 `javascript:` URL을 사용할 수 없습니다.
- `href`와 `xlink:href`는 `#mark`처럼 같은 문서 안의 프래그먼트만 가리킬 수 있습니다.

#### SVG 마크업 포함하기

마크업을 클라이언트 모듈에 보관하세요.

```ts
// client/icons.ts
export const reviewIcon = `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <path d="M4 4h16v16H4z" />
</svg>`;
```

또는 `.svg` 파일을 `client/`에 두고 가져오세요. 플러그인 컴파일러가 파일의 마크업을 문자열로 번들에 포함합니다. TypeScript가 가져오기를 허용하도록 모듈을 한 번 선언합니다.

```ts
// client/svg.d.ts
declare module "*.svg" {
  const markup: string;
  export default markup;
}
```

```ts
// index.client.tsx
import reviewIcon from "./client/review.svg";

client.addWorkspacePanel({ id: "review", title: "Review", icon: { svg: reviewIcon } /* … */ });
```

#### 아이콘 렌더링

`@getpaseo/plugin/client/ui`의 `Icon`은 자체 UI 안에 아이콘을 그립니다. 플러그인 번들은 `lucide-react-native`나 `react-native-svg`를 가져오지 않습니다.

| Prop | 타입 | 필수 | 동작 |
| ------- | ------------ | ---------------- | ------------------------------------------------------------ |
| `name` | `string` | `name` 또는 `icon` | Lucide 아이콘 이름. |
| `icon` | `PluginIcon` | `name` 또는 `icon` | 위의 모든 아이콘 형식. |
| `size` | `number` | 아니요 | 아이콘의 너비와 높이. 기본값은 24입니다. |
| `color` | `string` | 아니요 | 아이콘 색상 및 SVG `currentColor`. 플러그인 테마 토큰을 사용하세요. |

알 수 없는 이름이나 규칙을 위반하는 SVG는 아무것도 렌더링하지 않습니다.

`ProviderIcon`은 기본 제공 공급자, 카탈로그 공급자 또는 플러그인이 제공하는 에이전트 공급자의 Paseo
아이콘을 렌더링합니다. `hostId`를 생략하면 현재 플러그인이 설치된 호스트를 사용합니다. 사이드바 보기처럼
여러 호스트에 걸쳐 렌더링할 때는 `hostId`를 명시적으로 전달하세요.

```tsx
<ProviderIcon provider="codex" size={18} color={theme.colors.foreground} />
<ProviderIcon provider="codex" hostId={host.id} size={18} color={theme.colors.foreground} />
```

| Prop       | 타입     | 필수   | 동작                                                         |
| ---------- | -------- | ------ | ------------------------------------------------------------ |
| `provider` | `string` | 예     | `codex`, `claude`, `cursor` 같은 공급자 ID.                  |
| `hostId`   | `string` | 아니요 | 대상 호스트 ID. 기본값은 현재 플러그인 설치본입니다.         |
| `size`     | `number` | 아니요 | 아이콘의 너비와 높이. 기본값은 24입니다.                     |
| `color`    | `string` | 아니요 | 아이콘 색상 및 SVG `currentColor`. 플러그인 테마 토큰을 사용하세요. |

알 수 없는 공급자는 Paseo의 표준 공급자 대체 아이콘을 렌더링합니다.

`ProjectIcon`은 프로젝트에 설정된 아이콘이나 결정론적 글자 자리표시자를 렌더링합니다. `@getpaseo/plugin/client/ui`에서 `ProviderIcon`과 함께 가져오세요.

```tsx
<ProjectIcon project={project} size={18} />
```

| Prop | 타입 | 필수 | 동작 |
| ------------- | ------------ | ---- | ------------------------------------------------------------------------------- |
| `project` | `ProjectRef` | 예 | 대상 프로젝트 참조(`hostId`와 `id`, Paseo의 호스트 저장소에서 확인). |
| `size` | `number` | 아니요 | 아이콘의 너비와 높이(px). 기본값은 16입니다. |
| `displayName` | `string` | 아니요 | 글자 자리표시자에 사용할 대체 이름. 기본값은 호스트의 프로젝트 이름입니다. |
| `testID` | `string` | 아니요 | 아이콘 컨테이너로 전달되는 선택적 테스트 식별자. |

## 채팅 바닥글 항목 {#chat-footer-items}

`client.addChatFooterItem({ id, Component })`는 플러그인 호스트의 대화형 스크롤 채팅마다 하단에 에이전트별 구성 요소를 등록하고 정리 함수를 반환합니다. 작성기 위에 고정하지 않고 대화와 함께 스크롤되는 실시간 에이전트별 상태, 후속 프롬프트 또는 작업 카드에 사용하세요.

`Component`는 `PluginChatFooterItemProps`를 받습니다.

| 필드                      | 의미                                                                            |
| ------------------------- | ------------------------------------------------------------------------------- |
| `theme`, `host`, `layout` | `PluginScreenProps`와 동일합니다.                                               |
| `agentId`                 | 대화의 에이전트 ID입니다.                                                       |
| `openScreen(input)`       | 이 플러그인의 화면을 `{ screenId, params? }`로 엽니다. 알 수 없는 ID는 오류를 일으킵니다. |

호스트는 가로 패딩이나 카드 장식을 강제하지 않고 채팅 열 너비의 제한된 원시 캔버스를 각 항목에 제공합니다. 간격과 스타일을 직접 지정하거나 표시할 내용이 없을 때 `null`을 반환하세요(`null`을 반환하면 빈 채팅 프롬프트가 유지됩니다).

플러그인 바닥글 항목은 Paseo의 턴 상태 행, 대기 중인 권한 카드, 작성기 하단 여유 공간보다 앞에 등록 순서대로 렌더링되므로 Paseo 자체 승인이 작성기에 가장 가깝게 유지됩니다. 각 항목은 자체 오류 경계에서 렌더링되며 한 항목의 오류가 다른 플러그인이나 대화 내용을 깨뜨리지 않습니다. 대화형 에이전트 탭, 시트, `<AgentChat />` 임베드는 바닥글 항목을 렌더링하지만 읽기 전용 하위 에이전트 보기에서는 생략합니다.

구성 요소 안에서 `useAgent(agentId, selector)` 또는 플러그인 RPC와 구독으로 반응형 상태를 읽으세요. 이 API보다 이전 앱에는 `addChatFooterItem`이 없으므로 호출 전에 `if (!client.addChatFooterItem) return () => {};`를 확인하거나 이전 정리 함수를 반환하세요. `addChatFooterItem`은 `PluginClientContext`에서 필수이므로 `else` 분기가 TypeScript에서 `never`로 좁혀집니다. 따라서 `typeof client.addChatFooterItem === "function"`과 `else` 분기를 함께 사용하지 마세요.

```tsx
import {
  useAgent,
  type PluginChatFooterItemProps,
  type PluginClientContext,
  type PluginScreenProps,
} from "@getpaseo/plugin/client";
import { Pressable, Text, View } from "react-native";

function DetailsScreen({ theme, params }: PluginScreenProps) {
  return (
    <View style={{ flex: 1, padding: 24, backgroundColor: theme.colors.surface0 }}>
      <Text style={{ color: theme.colors.foreground }}>Agent {params.agentId ?? "unknown"}</Text>
    </View>
  );
}

function AgentFooter({ agentId, theme, openScreen }: PluginChatFooterItemProps) {
  const status = useAgent(agentId, (agent) => agent.status);
  if (status !== "running") return null;

  return (
    <View
      style={{
        marginTop: 8,
        padding: 12,
        borderRadius: 8,
        backgroundColor: theme.colors.surface1,
      }}
    >
      <Pressable onPress={() => openScreen({ screenId: "details", params: { agentId } })}>
        <Text style={{ color: theme.colors.foreground }}>Agent is running. View details</Text>
      </Pressable>
    </View>
  );
}

export default function contribute(client: PluginClientContext) {
  const stopScreen = client.addScreen({
    id: "details",
    title: "Agent details",
    Component: DetailsScreen,
  });
  if (!client.addChatFooterItem) return stopScreen;
  const stopFooter = client.addChatFooterItem({
    id: "run-status",
    Component: AgentFooter,
  });
  return () => {
    stopFooter();
    stopScreen();
  };
}
```

## 타임라인 항목

플러그인은 에이전트 타임라인 항목을 자체 데이터와 React Native 렌더러로 대체할 수 있습니다. 두 등록 모두 클라이언트 기여입니다. Paseo는 실시간 스트리밍 갱신을 포함해 렌더링 모델을 구성할 때마다 변환기를 적용합니다.

```tsx
import type { PluginClientContext, PluginTimelineItemProps } from "@getpaseo/plugin/client";
import { Text } from "react-native";
import { z } from "zod";

const schema = z.object({ label: z.string() });

function Card({ item, theme }: PluginTimelineItemProps<z.output<typeof schema>>) {
  return <Text style={{ color: theme.colors.foreground }}>{item.data.label}</Text>;
}

export default function contribute(client: PluginClientContext) {
  client.addTimelineTransformer({
    id: "command-card",
    query: { itemType: "tool_call" },
    transform({ item, phase }) {
      return {
        items: [
          {
            type: "plugin",
            kind: "command-card",
            version: 1,
            data: { label: item.name, phase },
          },
        ],
      };
    },
  });
  client.addTimelineRenderer({
    kind: "command-card",
    version: 1,
    schema,
    Component: Card,
  });
  return () => {};
}
```

`query.itemType`은 안정적인 대분류 선택자입니다. 제공자나 도구에 따른 세부 판별은 `transform` 안에서 선택한 항목을 살펴보며 수행하세요. `undefined`를 반환하면 원래 항목을 유지합니다. `items`를 반환하면 해당 항목을 대체하고, 빈 배열을 반환하면 제거합니다. 항목의 `data`는 JSON과 호환되어야 합니다. `phase` 입력은 실시간 어시스턴트 메시지, 실행 중인 도구 호출, 로드 중인 추론에 대해 `"streaming"`이며, 커밋되었거나 가져온 메시지와 완료된 도구 또는 추론에 대해서는 `"complete"`입니다. 어시스턴트 및 추론 콜백은 문단 구분자를 포함해 갱신할 때마다 지금까지 누적된 전체 텍스트를 전달받습니다. Paseo는 네이티브 Markdown을 분할하거나 Overview에서 도구를 그룹화하기 전에 변환기를 호출합니다. 변환기가 맡은 어시스턴트 메시지는 스트리밍 내내 하나의 원본 항목으로 유지됩니다. 첫 텍스트만으로 판별하기 어렵다면 알아볼 수 있을 때까지 `undefined`를 반환하세요. 각 대체 항목에 선택적으로 플러그인 로컬 `id`를 설정할 수 있습니다. 설정하지 않으면 Paseo는 원본 항목의 출력 내 인덱스를 사용합니다.

도구 호출 항목은 `item.metadata`에 공급자별 값을 담을 수 있습니다. 타입은 `Record<string, unknown>`입니다. 값을 사용하기 전에 키가 있는지, 값의 타입이 예상과 일치하는지 확인하세요.

OMP는 에이전트가 해당 도구를 호출한 이유를 `item.metadata.intent`에 짧은 문자열로 기록합니다. OMP가 호출 의도를 기록하지 않으면 이 필드도 없습니다. OMP 19 이상에서 Paseo 에이전트의 호출 의도를 기록하려면 OMP의 `tools.intentTracing` 설정을 켜거나 `PI_INTENT_TRACING`을 설정하세요. Paseo의 내장 타임라인에는 호출 의도가 표시되지 않습니다.

렌더러는 `agentId`, `item`, `timestamp`, `theme`, `host`, `layout`을 전달받습니다. Paseo는 렌더링 전에 등록된 스키마로 `item.data`를 검증합니다. 변환기는 동기적이고 결정적으로 동작하도록 작성하세요. Paseo는 원본 항목의 참조를 기준으로 결과를 메모이제이션하고 원본 행에서 대체 항목의 식별자를 도출하므로, 스트리밍 항목 하나가 갱신되어도 해당 렌더러를 다시 마운트하지 않습니다. Paseo 어시스턴트 행처럼 일반 텍스트의 표시 속도를 조절하려면 `@getpaseo/plugin/client/ui`의 `<StreamedText text={item.data.text} phase={item.data.phase} />`를 렌더링하세요. 이 구성 요소는 React Native `Text` props(`style` 포함)를 받고 기본적으로 어시스턴트 타이포그래피와 전경색을 제공합니다. 완료 시에는 전체 텍스트를 즉시 표시하고 스트리밍 중 표시 속도는 호스트가 관리합니다. Paseo 0.13 이상이 필요합니다.

채팅 찾기(Ctrl 또는 Cmd+F)는 검색어가 원본 메시지와도 일치할 때 대체 행의 텍스트를 찾아 강조합니다.
호스트는 원본 프롬프트 텍스트나 Markdown 문법을 제거한 어시스턴트 응답을 검색한 다음, 앱은 렌더러가
그린 텍스트에서 일치 항목 수를 계산합니다. 렌더러에서만 추가한 텍스트는 별도로 색인되지 않습니다.
일치 항목은 렌더링된 블록 안에 한정되며, 찾기는 버튼, 아이콘 및 `aria-hidden="true"`인 모든 요소를
건너뜁니다. 찾기는 웹 및 데스크톱 앱에서만 실행됩니다.

### 데몬에서 타임라인 행 추가

서버 핸들러는 정식 기록에 플러그인 소유의 행을 추가할 수 있습니다.

```ts
import type { PluginHandlerContext } from "@getpaseo/plugin/server";

async function publishReview(agentId: string, { paseo }: PluginHandlerContext) {
  await paseo.agents.ref(agentId).timeline.append({
    type: "plugin",
    id: "review",
    kind: "review-result",
    version: 1,
    data: { verdict: "ready" },
  });
}
```

| 필드 | 타입 | 필수 | 동작 |
| --------- | ---------------- | -------- | -------------------------------------------------------------- |
| `type` | `"plugin"` | 예 | 플러그인 타임라인 유형을 선택합니다. |
| `id` | `string` | 예 | 안정적인 플러그인 로컬 식별자. 재사용하면 기존 행을 대체합니다. |
| `kind` | `string` | 예 | 등록된 렌더러를 선택합니다. |
| `version` | 양의 정수 | 예 | 렌더러 계약 버전을 선택합니다. |
| `data` | JSON 호환 | 예 | 렌더러 페이로드. JSON 직렬화 후 최대 64 KiB입니다. |

데몬은 호출한 플러그인 세션에서 `pluginId`를 기록하며, 플러그인 세션이 아닌 곳에서 이 RPC를 호출하면 거부합니다. 행은 실시간으로 표시되고 타임라인을 다시 가져와도 유지되며, 같은 플러그인과 `id`에 대해서는 최신 값만 남습니다. 렌더러가 없으면 Paseo는 기존의 사용 불가 행을 표시합니다.

`kind`는 소문자로 시작하며 소문자, 숫자 또는 하이픈으로 구성됩니다. `addTimelineRenderer`와 같은 규칙입니다. 데몬은 다른 `kind`를 거부합니다. 데몬은 한도를 초과한 `data`를 잘라내지 않고 거부합니다. 이 작업을 지원하는 데몬은 `server_info.features.pluginTimelineItems`로 지원 여부를 알립니다.

## 테마와 레이아웃

플러그인 UI는 데스크톱, 브라우저, iOS, Android에서 모든 Paseo 테마로 실행됩니다. `theme`은 활성 호스트 테마를 매핑한, 타입이 지정된 `PluginTheme`입니다. 색상과 간격은 해당 props에서 가져와야 합니다. 색상을 하드코딩하거나 `Text`에 스타일을 지정하지 않으면 호스트 테마가 바뀔 때 표시가 깨집니다.

`theme` 또는 `layout.compact`가 바뀌면 스타일을 다시 생성하세요. `theme.fontSize`는 Settings > Appearance의 크기 설정(Interface, Content, Code)에 따라 조정되는 `PluginFontSizes` 토큰(`sm`, `base`, `lg`, `xl`, `"2xl"`, `"3xl"`, `"4xl"`, `content`, `code`)을 제공합니다. 이전 Paseo 앱에서는 `theme.fontSize`가 선택적이므로 `theme.fontSize?.base ?? 14` 같은 숫자 대체값을 제공하세요.

| 키 | 필수 적용 대상 | 용도 |
| ------------------------------- | -------------------------- | ----------------------------------- |
| `theme.colors.foreground` | 모든 주요 `Text` | 제목과 본문 |
| `theme.colors.foregroundMuted` | 보조 `Text` | 레이블과 보충 설명 |
| `theme.colors.surface0` | 루트 뷰 | 패널 배경 |
| `theme.colors.surface1` | 돌출된 표면 | 카드와 패널 |
| `theme.colors.surface2` | 컨트롤 표면 | 입력과 보조 컨트롤 |
| `theme.colors.border` | 표면 경계 | 테두리와 구분선 |
| `theme.colors.accent` | 주요 작업의 채움색 | 버튼과 선택 상태 |
| `theme.colors.accentForeground` | 강조 채움색 위의 텍스트 | 버튼 레이블 |
| `theme.colors.statusSuccess` | 성공 피드백 | 성공 메시지와 표시기 |
| `theme.colors.statusWarning` | 경고 피드백 | 경고 메시지와 표시기 |
| `theme.colors.statusDanger` | 실패 안내 문구 | 오류 메시지와 파괴적 작업 문구 |
| `theme.fontSize?.sm` | 작은 레이블 | 캡션과 간결한 메타데이터 |
| `theme.fontSize?.base` | 본문 텍스트 | 기본 레이블, 행, 버튼 |
| `theme.fontSize?.lg` | 부제목 | 섹션 제목 |
| `theme.fontSize?.xl` | 화면 제목 | 패널과 화면 제목 |
| `theme.fontSize?.["2xl"]` | 표시용 제목 | 큰 섹션 제목 |
| `theme.fontSize?.["3xl"]` | 눈에 띄는 제목 | 매우 큰 제목 |
| `theme.fontSize?.["4xl"]` | 히어로 숫자 | 큰 KPI 또는 히어로 제목 |
| `theme.fontSize?.content` | 읽기용 텍스트 | Content 크기 설정에 따라 조정 |
| `theme.fontSize?.code` | 고정폭 블록 | Code 크기 설정에 따라 조정 |
| `layout.compact` | 패딩과 쌓기 배치 | 모바일과 좁은 창에서 `true` |
| `layout.platform` | 플랫폼별 동작 | `ios`, `android` 또는 `web` |

`#000`, `#fff` 또는 React Native의 기본 텍스트 색상을 하드코딩하지 마세요. 주요 문구에는 `foreground`를 사용합니다. 레이블에는 `foregroundMuted`를 사용합니다. `layout.compact`가 참이면 패딩을 줄이세요.

작업공간 및 에이전트 패널은 동일한 `theme`, `layout`과 선택적인 `navigation` 필드를 전달받습니다.

## 테마 제공

`addTheme`는 Settings → Appearance에 밝은 테마나 어두운 테마를 추가하며, 기본 테마 아래에 `name`으로 표시됩니다. 테마는 데이터이므로 구성 요소 파일이 필요하지 않습니다.

```ts
import type { PluginClientContext } from "@getpaseo/plugin/client";

export default function contribute(client: PluginClientContext) {
  client.addTheme({
    id: "mocha",
    name: "Catppuccin Mocha",
    appearance: "dark",
    colors: {
      background: "#1e1e2e",
      foreground: "#cdd6f4",
      raised: "#313244",
      control: "#45475a",
      border: "#45475a",
      accent: "#cba6f7",
      mutedForeground: "#a6adc8",
      ring: "#6c7086",
      sidebar: "#181825",
      sidebarHover: "#313244",
      sidebarSelected: "#45475a",
      surface3: "#45475a",
      surface4: "#585b70",
      foregroundExtraMuted: "#7f849c",
    },
  });
  return () => {};
}
```

모든 색상은 16진수 문자열이어야 하며, 다른 형식은 로드에 실패합니다. Paseo가 팔레트를 기본 어두운 테마에서 사용하는 전체 토큰 집합으로 확장하므로, 플러그인이 제공하는 테마는 패널, 메뉴, diff, 상태 색상, 터미널을 별도로 나열하지 않아도 모두 지원합니다.

| 색상 | 적용 대상 |
| ---------------------- | ------------------------------------------------------------------------------ |
| `background` | 앱, 작업공간, 터미널 배경 |
| `foreground` | 주요 텍스트, 터미널 전경색과 커서 |
| `raised` | 카드와 팝오버 |
| `control` | 입력, 보조 채움색, `sidebar`를 설정하지 않은 밝은 테마의 사이드바 |
| `border` | 테두리 |
| `accent` | 버튼, 선택, 포커스. 선택 사항이며 생략하면 `foreground`를 사용합니다. |
| `mutedForeground` | 보조 텍스트 |
| `ring` | 웹의 키보드 포커스 윤곽선과 터미널의 밝은 검정색 |
| `sidebar` | 사이드바 배경. 선택 사항이며 어두운 테마에서는 `background`, 밝은 테마에서는 `control`이 기본값입니다. |
| `sidebarHover` | 선택 사항. 포인터를 올린 사이드바 행의 배경입니다. |
| `sidebarSelected` | 선택 사항. 선택된 사이드바 행의 배경입니다. |
| `surface3` | 선택 사항. 메시지 풍선, 보조 버튼, 칩의 중립적인 채움색입니다. |
| `surface4` | 선택 사항. 트랙과 기타 상태의 더 강한 중립 채움색입니다. |
| `foregroundExtraMuted` | 선택 사항. 사이드바 타임스탬프를 포함한 3차 텍스트입니다. |

각 선택적 재정의는 주어진 그대로 사용됩니다. 생략된 상태, 채움색, 3차 색상은 팔레트에서 각각 파생됩니다. 색상을 재정의할 때는 함께 사용되는 표면이나 텍스트와 읽기 좋은 대비를 이루는 색을 선택하세요.

`sidebar`와 나머지 다섯 재정의는 Paseo 0.16.0 이상이 필요합니다. 이전 앱은 알 수 없는 색이 있는 테마를 거부하며, 그러면 해당 플러그인의 다른 기여도 함께 로드되지 않습니다. 이 항목을 사용할 때는 `requirements.paseo`를 높이세요.

`appearance`는 `"light"` 또는 `"dark"`입니다. Paseo는 이 값을 사용해 해당하는 표면, 상태, diff, 구문, 터미널, 그림자의 파생 방식을 선택합니다.

플러그인이 제공하는 테마는 한 번에 하나만 활성화할 수 있습니다. 선택한 테마와 팔레트는 저장되므로 앱은 플러그인이 로드되기 전에도 해당 테마로 열리고 호스트가 다시 연결되는 동안에도 테마를 유지합니다. 이후 플러그인을 비활성화하거나 제거하면 해당 호스트가 그 플러그인 없이 플러그인 로드를 완료한 시점에 Paseo가 기본 테마로 돌아가므로 앱에 색상이 적용되지 않는 상태로 남지 않습니다.

테마에는 이를 지원하는 호스트가 필요합니다. `addTheme` 도입 전에 출시된 클라이언트는 해당 클라이언트 진입점을 평가할 수 없으며 `client.addTheme is not a function` 오류를 보고합니다. 클라이언트를 업데이트하세요.

## 설정 화면

`index.client.tsx`에서 `client.addSettingsScreen({ id, title, icon, Component })`로 구성 요소를 등록하세요. 그러면 해당 호스트의 **설정 → 플러그인**에 있는 플러그인 행에 첫 번째 화면을 여는 설정 버튼(톱니바퀴)이 표시됩니다. 화면을 여러 개 등록하면 설정 페이지에 등록 순서대로 각 화면의 `title`과 `icon`을 사용한 탭이 하나씩 표시됩니다. 화면이 하나뿐이면 탭은 표시되지 않습니다. 페이지 헤더에는 매니페스트의 `name`이 표시되며, `name`을 생략하면 플러그인 ID가 표시됩니다. 화면 제목은 헤더에 포함되지 않습니다. `id`는 설치본 내에서 고유하고 `icon`은 모든 [아이콘](#icons) 형식을 받습니다. 등록 함수는 멱등성을 갖는 제거 함수를 반환하며 플러그인을 종료하면 남은 화면이 제거됩니다.

직접 만든 화면을 열려면 `client.openSettings(id)` 또는 Command Center 콜백의 `openSettings(id)`를 호출하세요. 여러 호스트에 같은 플러그인이 설치되어 있어도 각 설치본에는 자체 값과 경로가 있습니다.

구성 요소는 `PluginSurfaceProps`를 전달받습니다. Paseo는 헤더, 뒤로 가기, 안전 영역, 스크롤, 가운데 정렬된 설정 열을 관리합니다. 좁은 창에서는 전체 화면 세부 페이지를 밀어 넣고, 넓은 창에서는 설정 사이드바를 유지합니다. 이 프레임 안에 React Native 구성 요소로 콘텐츠를 렌더링하세요. 비활성화되거나 제거된 플러그인은 뒤로 가기가 작동하는 사용 불가 화면을 남깁니다.

### 이름이 지정된 UI 구성 요소

설정 구성 요소는 `@getpaseo/plugin/client/ui`에서 가져오세요. 자체 상태 및 RPC와 함께 작동하며 양식 래퍼나 저장소 바인딩은 필요하지 않습니다.

```tsx
import { useState } from "react";
import { SettingsCard, SettingsSection, SettingsSwitch } from "@getpaseo/plugin/client/ui";

export function DisplaySettings() {
  const [visible, setVisible] = useState(true);
  return (
    <SettingsSection title="Display">
      <SettingsCard>
        <SettingsSwitch label="Show metadata" value={visible} onValueChange={setVisible} />
      </SettingsCard>
    </SettingsSection>
  );
}
```

| 구성 요소 | Props와 동작 |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `SettingsSection` | 필수 `title`, `children`; 선택적 `info` 도구 설명, `trailing` 콘텐츠, `testID`. 섹션 간격과 제목을 관리합니다. |
| `SettingsCard` | `children`, 선택적 `testID`. 카드 표면과 직접 자식 사이의 구분선을 관리합니다. 매핑한 행에는 안정적인 React 키를 지정하세요. |
| `SettingsRow` | 필수 `label`; 선택적 `hint`, `error`, `children`, `testID`. 사용자 지정 제어 항목이나 콘텐츠를 감쌉니다. |
| `SettingsSwitch` | 행 props와 필수 `value: boolean`, `onValueChange`; 선택적 `disabled`. |
| `SettingsSelect` | 행 props와 필수 문자열 `value`, `options: { label, value }[]`, `onValueChange`; 선택적 `disabled`. Paseo의 적응형 메뉴를 사용합니다. |
| `SettingsInput` | 행 props와 필수 `onChangeText`; 선택적 `initialValue`, `placeholder`, `disabled`, `secureTextEntry`, `ref`. |
| `SettingsAction` | 행 props와 필수 `actionLabel`, `onPress`; 선택적 `disabled`. |

`SettingsInput`은 입력 중인 텍스트를 자체 관리합니다. `initialValue`는 마운트될 때 초깃값을 설정합니다. ref는 명시적인 프로그래밍 방식 변경을 위한 `focus()`, `blur()`, `getText()`, `replaceText(text)`를 노출합니다. 사용자가 저장하기 전까지 초안 텍스트를 지속 값과 분리하세요. 사용자 지정 미리 보기와 제어 항목은 이 구성 요소 옆이나 안에 배치할 수 있습니다.

### 지속되는 값

`shared/`에 설정 문서를 정의합니다.

```ts
import { defineSettings } from "@getpaseo/plugin";
import { z } from "zod";

export const preferences = defineSettings({
  id: "display",
  scope: "host",
  version: 1,
  schema: z.object({ showMetadata: z.boolean().default(true) }),
});
```

정리 함수를 반환하기 전에 `index.server.ts`에서 등록하세요. 반환된 핸들을 사용하면 서버 코드가 문서를 읽고 변경에 반응할 수 있습니다. 자체 데이터를 사용하는 화면은 클라이언트 전용으로 둘 수 있습니다.

```ts
export default function contribute(server: PluginServerContext) {
  const settings = server.registerSettings(preferences);

  settings.subscribe((next) => {
    if (next.status === "ready") {
      console.log("Settings changed", next.revision);
    }
  });

  return () => {};
}
```

| 정의 필드 | 계약 |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `id` | `[a-z][a-z0-9_-]*`와 일치하는 소문자 식별자이며 설치본 내에서 고유합니다. |
| `scope` | 필수 값은 `"host"` 또는 `"device"`입니다. 호스트 문서는 승인된 클라이언트가 공유합니다. 기기 문서는 설치본과 설정 ID를 키로 삼아 이 기기에만 보관되므로 레이아웃 기본 설정에 사용하세요. |
| `version` | 쓰기 리비전과 별개로 스키마를 설명하는 필수 양의 정수입니다. |
| `schema` | JSON 값용 Zod 스키마입니다. `{}`를 파싱하면 완전한 문서가 되도록 기본값을 지정하세요. |
| `migrate(values, fromVersion)` | 이전에 저장된 버전을 동기 또는 비동기로 변환하는 선택적 함수입니다. 출력은 현재 스키마를 통과해야 합니다. |

기여한 구성 요소에서 `useSettings(preferences)`를 호출하세요. 판별 가능한 상태를 반환합니다.

| `status` | 사용할 수 있는 데이터 |
| --------- | ------------------------------------------------------------------------ |
| `loading` | 읽기가 진행 중입니다. 기본값을 저장된 값처럼 렌더링하지 마세요. |
| `ready` | 타입이 지정된 `values`와 불투명한 `revision`. |
| `invalid` | `error`와 `revision`. 저장된 데이터는 보존됩니다. |
| `error` | 읽기 또는 연결에서 발생한 `error`. |

서버 핸들은 `read()`와 `subscribe()`를 노출합니다. `read()`는 불투명한 리비전을 포함해 클라이언트 훅과 동일한 `ready` 또는 `invalid` 상태를 반환합니다. `subscribe()`는 정리 함수를 반환하며 저장, 재설정 또는 마이그레이션이 성공하면 새 `ready` 상태를 전달받습니다. 잘못된 쓰기와 리비전 충돌은 구독자에게 알리지 않습니다. 리스너 실패는 기록되지만 커밋된 쓰기를 실패한 저장으로 바꾸지는 않습니다.

```ts
const current = await settings.read();
if (current.status === "ready") {
  // Use current.values and current.revision.
}
```

모든 상태는 `saving`, `saveError`와 다음 동작도 노출합니다.

- `save(values, revision): Promise<boolean>`은 완전한 문서를 검증하고 저장합니다. 검증, 충돌 또는 전송 실패 시 예외를 던지지 않고 `false`를 반환하며 `saveError`를 설정합니다.
- `reset(): Promise<boolean>`은 훅에서 불러온 리비전을 사용해 문서를 스키마 기본값으로 명시적으로 교체합니다. 잘못 저장된 데이터를 복구할 수 있습니다.
- `reload(): Promise<void>`는 저장 오류를 지우고 다시 읽습니다. 구성 요소가 초안을 소유하므로 다시 불러와도 자동으로 초안을 버리지 않습니다.

즉시 적용하는 토글은 `{ ...settings.values, showMetadata }`와 `settings.revision`을 `save`에 전달하세요. 초안 편집기는 열 때 값과 리비전을 함께 캡처합니다. 저장에 성공하거나 사용자가 초안을 버릴 때까지 해당 리비전을 유지하세요. 오래된 리비전으로 저장하면 거부되며 초안과 더 새로운 저장 값이 모두 보존됩니다.

쓰기는 원자적으로 처리되고 호스트에서 검증됩니다. 연결된 클라이언트는 플러그인을 다시 불러오지 않아도 업데이트를 받습니다. 값은 데몬 재시작, 플러그인 다시 로드, 비활성화, 업데이트 후에도 유지됩니다. 설치본을 제거하면 설정이 삭제됩니다. 같은 ID를 다시 설치하면 기본값에서 시작합니다.

문서가 없으면 스키마 기본값을 사용합니다. 잘못된 데이터, 실패한 마이그레이션, 지원하지 않는 더 새로운 버전은 파일을 조용히 초기화하지 않고 `invalid`를 생성합니다. 성공한 마이그레이션은 새 버전을 한 번 저장합니다. 이 문서는 일반적인 호스트 측 JSON이며 자격 증명 보관소가 아닙니다. 설정 RPC는 플러그인 실행에 사용되는 기존 `daemon.manage` 권한을 사용합니다.

즉시 적용 제어 항목, 검증 기능이 있는 초안 편집기, 사용자 지정 콘텐츠, Command Center 탐색은 전체 [설정 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/settings)를 확인하세요.

## 작업공간 패널

작업공간 패널은 `addWorkspacePanel`로, 에이전트 패널은 `addAgentPanel`로 등록하세요.
두 패널 모두 [파일 패널](#file-panels)과 동일한 패널 계약을 전달받습니다.

`client/review.tsx`:

```tsx
import { type PluginAgentPanelProps, useAgent, useWorkspace } from "@getpaseo/plugin/client";
import { useMemo } from "react";
import { Text, View } from "react-native";

export function ReviewPanel({ theme, layout, workspaceId, params }: PluginAgentPanelProps) {
  const workspaceName = useWorkspace(workspaceId, (workspace) => workspace.name);
  const agent = useAgent(params.agentId, ({ id, title }) => ({ id, title }));
  const styles = useMemo(
    () => ({
      screen: {
        flex: 1,
        padding: layout.compact ? 16 : 24,
        backgroundColor: theme.colors.surface0,
      },
      title: { color: theme.colors.foreground },
      detail: { color: theme.colors.foregroundMuted },
    }),
    [theme, layout.compact],
  );
  return (
    <View style={styles.screen}>
      <Text style={styles.title}>{workspaceName}</Text>
      <Text style={styles.detail}>{agent?.title ?? agent?.id}</Text>
    </View>
  );
}
```

`index.client.tsx`:

```ts
import type { PluginClientContext } from "@getpaseo/plugin/client";
import { ReviewPanel } from "./client/review";

export default function contribute(client: PluginClientContext) {
  client.addAgentPanel({
    id: "review",
    title: "Review",
    icon: "Scan",
    locations: ["workspace", "explorer"],
    Component: ReviewPanel,
  });
  return () => {};
}
```

`addWorkspacePanel` 및 `addAgentPanel` 필드:

| 필드 | 필수 | 의미 |
| ----------- | -------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `id` | 예 | 플러그인 로컬 패널 ID. |
| `title` | 예 | 작업공간 탭 제목. |
| `icon` | 예 | Lucide 이름, `{ svg }` 또는 구성 요소. [아이콘](#icons)을 참조하세요. |
| `locations` | 아니요 | `workspace`, `explorer` 또는 둘 다. 기본값은 `workspace`입니다. |
| `minWidth` | 아니요 | 데스크톱 Explorer에 표시될 때의 양의 유한 최소 너비(px). 모바일 오버레이에서는 무시되며 기본 작업공간이 360px 이상을 유지하도록 제한됩니다. |
| `params` | 아니요 | 호출자가 전달한 평면 `string \| number \| undefined` 입력의 유효성을 검사하는 Zod 스키마. `addAgentPanel`의 경우 호스트가 `agentId`를 추가합니다. |
| `identity` | 아니요 | 탭을 병합하는 키인 `(params) => string`. 같은 키의 탭은 하나를 재사용합니다. 생략하면 작업공간당(또는 `agentId`당) 탭 하나를 사용합니다. |
| `Component` | 예 | `PluginWorkspacePanelProps<Params>` 또는 `PluginAgentPanelProps<ExtraParams>`를 받는 React Native 구성 요소. |

모든 패널은 `theme`, `host`, `layout`, `navigation`, `openScreen`, `workspaceId`, 읽기 전용 `params`,
`revision`, `tab`이 있는 `PluginPanelProps<Params>`를 전달받습니다.

- **`params`**는 호출자가 전달한 읽기 전용 입력과 대상 전환 힌트이며 패널의 `params` 스키마로 유효성을 검사합니다. 작업공간 패널의 기본값은 `{}`입니다. 에이전트 패널에는 스키마 필드와 함께 필수 `agentId: string`이 항상 포함됩니다. `params` 스키마가 `{}`를 거부하는 패널은 매개변수가 없는 UI 탭 실행 프로그램에 나타나지 않습니다.
- **`identity(params)`**는 탭 병합 방식을 결정합니다. 생략하면 작업공간 패널은 작업공간당 탭 하나를 유지하고 에이전트 패널은 `agentId`당 하나를 유지합니다. 제공하면 같은 키의 탭은 하나로 병합되고 다른 키의 탭은 별도로 열립니다. `identity(params)`에서 제외한 params는 대상 전환 힌트로 작동합니다.
- **`revision`**은 `workspaceLayout.open`이 `"reveal"` 또는 `"background"`로 같은 탭에 `params`를 전달하거나 다시 보낼 때마다 증가합니다. 동일한 요청도 포함됩니다.
- **`tab.state`**는 패널이 소유하는 불투명한 영구 JSON으로 `workspaceLayout.open`에 전달되지 않으며, 제자리에서 이루어지는 `params` 업데이트, `revision` 증가, 앱 다시 불러오기에도 유지됩니다. `tab.id`는 [작업공간 레이아웃](#workspace-layout)의 탭 ID입니다. Paseo 0.19.0 이상이 필요합니다.
- **`openScreen({ screenId, params })`**은 패널의 호스트에서 이 플러그인의 화면 중 하나를 엽니다. 알 수 없는 화면 ID는 오류를 일으킵니다. 패널의 `openScreen`에는 Paseo 0.19.1보다 새로운 앱이 필요합니다. [`requirements.app`](#requirements)을 설정하거나 이전 앱에서 `typeof openScreen === "function"`을 확인하세요.

```tsx
const prParams = z.object({
  prNumber: z.number(),
  commentId: z.string().optional(), // excluded from identity -> retargeting hint
});

client.addWorkspacePanel({
  id: "pr",
  title: "Pull Request",
  icon: "GitPullRequest",
  params: prParams,
  identity: (p) => String(p.prNumber),
  Component({ params, revision, tab }) {
    // params is Readonly<{ prNumber: number; commentId?: string }>
    return null;
  },
});
```

`tab.setModified(boolean)`은 저장하지 않은 작업을 표시하고 닫기 전에 확인을 요청합니다. `tab.setTitle(title)`은 패널이 마운트된 동안 해당 탭의 제목을 재정의합니다. 패널의 정적 `title`로 재설정하려면 `null` 또는 `""`를 전달하세요. 이전 앱도 지원하려면 `tab.setTitle?.(title)`을 사용하세요. `tab.state`는
불투명한 영구 JSON이며 초기값은 `undefined`입니다. `tab.setState(value)`는 이 값을 교체합니다. 탭마다
자체 상태를 소유합니다. Paseo는 이를 해석하지 않고 저장합니다. `useTabState(tab, schema, defaultState)`로
검증하세요.

```tsx
const schema = z.object({ view: z.enum(["preview", "source"]) });
const [state, setState] = useTabState(tab, schema, { view: "preview" });
// Missing or invalid persisted state returns the default.
// In an event handler, call setState({ view: "source" }).
```

`useTabState`는 `@getpaseo/plugin/client`에서, `z`는 `zod`에서 가져오세요. setter는 전체 JSON 값을
교체합니다. 상태는 탭 복원과 앱 다시 불러오기를 거쳐서도 유지됩니다.

`tab.state` 값이 바뀌면 `tab`은 새 객체가 되므로 `tab.state`를 읽는 구성 요소는 값을 변경하는 쓰기 뒤에 다시 렌더링됩니다. 현재 원시 상태와 같은 값을 쓰면 다시 렌더링되지 않습니다. `tab.setModified`, `tab.setTitle`, `tab.setState`는 절대 바뀌지 않으므로 구조 분해(`const { setTitle } = tab`)하고 effect 의존성에 나열해도 상태 쓰기 때 effect가 다시 실행되지 않습니다.

통합 props, `addAgentPanel`, `useTabState`에는 Paseo 0.13.0 이상이 필요합니다.

**더 이상 권장되지 않으며 2027-04-23 이후 제거:** 0.12 패널의 `context`와 평면 `agentId` props,
`addWorkspacePanel({ context: "workspace" })`, `addWorkspacePanel({ context: "agent" })`는 계속
작동합니다. 작업공간 `context`는 생략하고, 에이전트 패널은 `addAgentPanel`로 등록하며,
`params.agentId`를 읽으세요.

`useWorkspace(workspaceId, selector)`와 `useAgent(params.agentId, selector)`로 캐시된 상태를 읽으세요. 선택자는 필수입니다. Paseo는 결과를 얕게 비교하므로, `{ name, status }`를 선택하면 관련 없는 필드가 바뀌어도 다시 렌더링하지 않습니다. 구성 요소가 렌더링하는 모든 필드를 한 번의 호출로 선택하세요. 전체 스냅샷을 선택하지 마세요.

두 훅 모두 레코드를 사용할 수 없으면 `null`을 반환합니다. 그 외에는 정규화된 클라이언트 상태를 대상으로 동기적으로 실행됩니다. 스냅샷 DTO와 그 안에 중첩된 값은 모두 읽기 전용이며 런타임에 동결됩니다. 현재 작업공간이나 에이전트를 알아내기 위해 플러그인 RPC를 호출하지 마세요. 선택적 정보나 공급업체별 보충 정보는 구성 요소를 렌더링한 뒤 가져오세요.

작업공간 스냅샷 필드:

| 필드 | 타입 |
| -------------------- | ----------------------------------------------------------------- |
| `id` | `string` |
| `projectId` | `string \| null` |
| `projectDisplayName` | `string \| null` |
| `projectRootPath` | `string \| null` |
| `directory` | `string` |
| `projectKind` | `"git" \| "non_git" \| "directory" \| null` |
| `kind` | `"directory" \| "local_checkout" \| "checkout" \| "worktree"` |
| `name` | `string` |
| `title` | `string \| null` |
| `status` | `"needs_input" \| "failed" \| "running" \| "waiting" \| "attention" \| "done"` |
| `statusEnteredAt` | ISO 타임스탬프 또는 `null` |
| `archivingAt` | ISO 타임스탬프 또는 `null` |
| `diffStat` | `{ additions: number; deletions: number } \| null` |
| `parentWorkspace` | `WorkspaceRef \| null` |
| `metadata` | `Readonly<Record<string, JsonValue>>` |

작업공간은 어떤 프로젝트에도 속하지 않을 수 있습니다. 이 경우 `project` ref와 `project*` 필드는 `null`입니다.

에이전트 스냅샷 필드:

| 필드 | 타입 |
| ------------------- | -------------------------------------------------------------- |
| `id` | `string` |
| `workspaceId` | `string` |
| `provider` | `string` |
| `status` | `"initializing" \| "idle" \| "running" \| "error" \| "closed"` |
| `backgroundWork` | `{ count: number }` |
| `background` | `boolean` |
| `createdAt` | ISO 타임스탬프 |
| `updatedAt` | ISO 타임스탬프 |
| `lastActivityAt` | ISO 타임스탬프 |
| `title` | `string \| null` |
| `cwd` | `string` |
| `model` | `string \| null` |
| `currentModeId` | `string \| null` |
| `thinkingOptionId` | `string \| null` |
| `requiresAttention` | `boolean` |
| `attentionReason` | `"finished" \| "error" \| "permission" \| null` |
| `parentAgentId` | `string \| null` |
| `labels` | `Record<string, string>` |
| `metadata` | `Readonly<Record<string, JsonValue>>` |

`backgroundWork.count`는 에이전트의 턴이 끝난 후에도 실행 중으로 남겨 둔 셸과 모니터의 수이며, 활성 항목이 없으면 `0`입니다. 해당 작업이 계속 실행되는 동안에도 에이전트는 `attentionReason: "finished"`인 `idle` 상태일 수 있으므로 플러그인에 필요한 방식으로 필드를 조합하세요.

```tsx
const busy = useAgent(
  agentId,
  (agent) => agent.status === "running" || agent.backgroundWork.count > 0,
);
if (busy === null) return null; // The agent is unavailable.
```

작업 자체를 나열하거나 중지하려면 [`paseo.agents.ref(id).backgroundWork`](/docs/sdk/reference#agent-handle)를 사용하세요.

`background`는 탭, 목록, 주의 표시에서 숨겨지는 도우미인 [백그라운드 에이전트](/docs/sdk/agents#run-a-helper-as-a-background-agent)에 대해 `true`이며, 에이전트 생성 시 고정됩니다. 백그라운드 작업공간의 에이전트는 백그라운드 에이전트로 생성되지 않았다면 `false`이므로 작업공간 자체의 `background`를 확인하세요. `backgroundWork`와 `background`에는 Paseo 0.16.0 이상이 필요합니다.

Paseo는 탭 포커스, 분할, 닫기, 유지, 쿼리 상태, API/RPC 제공자, 렌더링 오류 경계를 관리합니다. 복원된 탭의 플러그인, 패널, 컨텍스트, 작업공간 또는 에이전트를 사용할 수 없으면 작업공간이 충돌하는 대신 사용 불가 메시지와 함께 탭이 열린 상태로 유지됩니다.

## 작업공간 레이아웃

플러그인은 `PluginWorkspaceLayout` 핸들을 통해 이 클라이언트에서 작업공간의 창과 탭을 읽고 배치합니다. 배치는 탐색이 아닙니다. 어떤 메서드도 사용자가 보고 있는 화면을 바꾸지 않습니다. 배치한 뒤 작업공간을 표시하려면 구성 요소에서 `navigation.openWorkspace({ workspaceId })`를 호출하세요. Paseo 0.19.0 이상이 필요합니다.

| 현재 위치 | 핸들을 얻는 방법 |
| ----------------------------------------------------------- | ------------------------------------------------------ |
| 구성 요소 | `useWorkspaceLayout(workspaceId)` |
| 작업공간 또는 에이전트 명령(Command Center 또는 슬래시) | 컨텍스트에서 `workspace`에 바인딩된 `workspaceLayout` |
| 헤더 버튼이나 작성기 필 같은 다른 클라이언트 코드 | `client.workspaceLayout(workspaceId)` |

세 방법 모두 같은 작업공간에 대해 동일한 핸들을 반환합니다.

다음 명령은 왼쪽에 에이전트 채팅을 열고 오른쪽에 검토 패널을 엽니다.

```ts
client.addCommandCenterItem({
  id: "review-layout",
  title: "Review layout",
  icon: "Columns2",
  context: "agent",
  onSelect({ workspaceLayout, agent }) {
    const chat = workspaceLayout.open({ panelId: "paseo/agent", params: { agentId: agent.id } });
    workspaceLayout.open(
      { panelId: "review", params: { agentId: agent.id } },
      {
        // `paneId` is null when a phone shows the chat over the workspace: nothing to split.
        placement: chat.paneId
          ? { type: "split", paneId: chat.paneId, side: "right", size: 0.4 }
          : undefined,
      },
    );
  },
});
```

[작업공간 레이아웃 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/workspace-layout)에는 이 명령, `/aside` 슬래시 명령, 포커스된 파일을 따라가는 개요 패널이 있습니다.

### 탭 열기와 배치

| 메서드 | 효과 |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `open(target, options?)` | 등록된 패널을 열고 `{ tabId, paneId }`를 반환합니다. |
| `focus(tabId)` | 열린 탭을 표시하고 포커스합니다. |
| `close(tabId)` | 탭의 닫기 버튼과 같은 작업을 합니다. |
| `move(tabId, placement)` | 열린 탭을 옮기고 `{ tabId, paneId }`를 반환합니다. 숨겨진 Explorer로 옮기면 계속 숨겨집니다. |
| `closePane(paneId)` | 기본 창과 해당 탭을 닫거나 Explorer를 숨깁니다. 기본 창이 하나뿐이면 아무 작업도 하지 않습니다. |
| `explorer.show()`, `.hide()`, `.toggle()` | Explorer를 표시하거나 숨깁니다. |

`close`와 `closePane`은 닫기 버튼과 같은 질문을 하고 같은 효과를 냅니다. 예를 들어 터미널 탭을 닫으면 터미널이 종료됩니다. 해당 ID의 탭이나 창이 없으면 `focus`, `close`, `closePane`은 아무 작업도 하지 않습니다.

`target`은 `{ panelId, params? }`입니다. `params`는 `string`, 유한 `number`, `undefined` 값으로 구성된 평면 레코드여야 합니다. 패널이 등록한 Zod 스키마로 유효성을 검사하며, 잘못된 params는 `Panel "<id>" does not accept these params` 오류를 일으킵니다. 기본적으로 `open`은 reveal 동작을 합니다. 같은 패널과 `identity` 키의 탭이 열려 있으면 Paseo가 현재 위치에서 포커스하고 `params`를 제자리에서 업데이트하며 `tab.state`를 유지한 채 `revision`을 증가시킵니다. `placement`는 아직 열리지 않은 탭이 들어갈 위치만 결정합니다. 열린 탭을 옮기려면 `move`를 호출하세요.

| `placement` | 탭이 들어갈 위치 |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `{ type: "focused" }` | 기본값입니다. 포커스된 창, 또는 패널을 해당 위치에 둘 수 없다면 패널의 첫 번째 허용 위치입니다. |
| `{ type: "pane", paneId }` | 지정한 창입니다. |
| `{ type: "beside" }` | 측면 창입니다. 처음 사용할 때 Paseo가 만듭니다. |
| `{ type: "split", paneId, side, size? }` | `paneId`의 `left`, `right`, `top`, `bottom`에 생기는 새 창입니다. `size`는 `paneId`가 사용하던 공간에서 차지할 비율이며 0.1~0.9입니다. `size`가 없으면 UI에서 만든 분할과 같은 크기가 됩니다. |
| `{ type: "explorer" }` | Explorer입니다. |

| `intent` | 효과 |
| -------------- | ----------------------------------------------------------------------------------------- |
| `"reveal"` | 기본값입니다. 열린 탭을 재사용하고 표시한 뒤 포커스합니다. |
| `"background"` | 포커스를 가져오지 않고 탭을 재사용하거나 추가합니다. |
| `"new"` | 탭을 추가합니다. 에이전트, 터미널, 브라우저, 변경 사항, 파일에서는 `"reveal"`처럼 작동합니다. |

패널이 등록되지 않았거나, 패널이 params를 거부하거나, 패널이 placement를 허용하지 않거나, 창이 없거나, 창을 더 분할할 수 없으면 `open`이 예외를 던집니다. `move`도 같은 placement 오류와 열리지 않은 탭에 대해 예외를 던집니다. 자체 패널은 진입점 함수가 반환된 뒤 등록되므로 콜백이나 구성 요소에서 `open`을 호출하세요.

레이아웃을 바꾸는 모든 메서드는 이 클라이언트가 플러그인 호스트의 작업공간을 모르면 `PluginWorkspaceUnavailableError`를 던집니다. 호스트의 작업공간을 아직 불러오지 않은 때도 포함됩니다.

### 패널 ID

패널 ID는 `<pluginId>/<panelId>`입니다. 접두사 없는 ID는 자체 패널을 뜻합니다. 읽기에서는 항상 정규화된 전체 형식을 반환합니다. `params` 스키마가 없으면 작업공간 패널은 `{}`를, 에이전트 패널은 `{ agentId }`를 받습니다. `params`가 있으면 패널은 스키마의 평면 필드를 받고, 에이전트 패널은 `agentId`도 함께 받습니다.

Paseo 자체 패널은 `paseo` 네임스페이스를 사용합니다.

| 패널 ID | 표시 내용 | Params | 위치 |
| -------------------- | ---------------------------- | -------------------------------- | ------------------- |
| `paseo/agent` | 에이전트 채팅 | `{ agentId }` | workspace, explorer |
| `paseo/subagent` | 공급자의 하위 에이전트 | `{ parentAgentId, subagentId }` | workspace, explorer |
| `paseo/terminal` | 터미널 | `{ terminalId }` | workspace, explorer |
| `paseo/browser` | 브라우저 탭 | `{ browserId }` | workspace |
| `paseo/file` | 파일 | `{ path, lineStart?, lineEnd? }` | workspace, explorer |
| `paseo/diff` | 작업 중인 diff | 없음 | workspace, explorer |
| `paseo/commit-diff` | 한 커밋의 diff | `{ sha }` | workspace, explorer |
| `paseo/pull-request` | 작업공간의 풀 요청 | 없음 | workspace, explorer |
| `paseo/changes` | 변경 사항 트리 | 없음 | explorer |
| `paseo/files` | 파일 트리 | `{ reveal? }` | explorer |

- `path`는 작업공간 디렉터리 기준 상대 경로나 절대 경로입니다. `lineEnd`에는 `lineStart`가 필요하며 더 작을 수 없습니다.
- `reveal`은 확장하고 선택할 작업공간 내부 경로입니다. 상대 경로이며 `..`을 포함할 수 없습니다. 읽기에서는 반환하지 않습니다.
- `paseo/new_tab`, `paseo/draft`, `paseo/setup`은 읽기에 나타납니다. `open`으로 열 수 없습니다.

### 레이아웃 읽기

`get()`은 현재 상태를 반환합니다.

| 필드 | 의미 |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `panes` | 읽기 순서의 표시된 창입니다. `{ id, kind, tabIds, activeTabId }`이며 `kind`는 `main` 또는 `explorer`입니다. Explorer는 표시 중일 때 나열됩니다. |
| `tabs` | 숨겨진 Explorer의 탭을 포함한 모든 열린 탭입니다. `{ id, paneId, panelId, params, locations, title, modified }`입니다. |
| `focusedPaneId` | 포커스된 기본 창입니다. Explorer는 포커스를 받지 않습니다. 표시 내용을 알려면 `activeTabId`를 읽으세요. |
| `focusedTabId` | 포커스된 창의 활성 탭 또는 휴대폰에서 작업공간 위에 표시된 탭입니다. |
| `explorer` | `{ visible }`입니다. |

이 클라이언트가 모르는 작업공간에 대해 `get()`은 빈 목록, `null` ID, 숨겨진 Explorer를 반환합니다. 레이아웃이 바뀔 때까지 `get()`은 같은 객체를 반환합니다. `subscribe(listener)`는 레이아웃이 바뀐 뒤 `listener({ type: "changed" })`를 호출하고 구독 취소 함수를 반환합니다. 플러그인이 중지되면 Paseo가 남아 있는 구독을 해제합니다.

구성 요소에서는 `useWorkspaceLayout`에 선택자를 전달하세요. 선택 결과를 얕게 비교하며, 결과가 바뀌면 구성 요소를 다시 렌더링합니다.

```tsx
const path = useWorkspaceLayout(workspaceId, (state) => {
  const focused = state.tabs.find((tab) => tab.id === state.focusedTabId);
  return focused?.panelId === "paseo/file" ? String(focused.params.path) : null;
});
```

패널은 `tab.id`로 자체 탭을 찾습니다. 예: `workspaceLayout.close(tab.id)`.

### 휴대폰과 터치 태블릿

휴대폰과 터치 태블릿은 기본 창을 하나만 표시하므로 `pane`, `beside`, `split`은 모두 그 창을 뜻합니다. 별도 확인 없이 같은 코드가 모든 레이아웃에서 작동합니다.

휴대폰에서는 다음과 같이 작동합니다.

- 파일, 하위 에이전트 또는 자식 에이전트 채팅을 기본 창에서 열면 작업공간 위에 표시됩니다. 해당 `paneId`는 `null`입니다.
- Explorer가 화면을 덮습니다. 앱에는 현재 화면의 작업공간 위에 표시되는 Explorer 오버레이 하나와 에이전트 목록 하나가 있습니다.

화면에 표시되지 않은 작업공간에서는 레이아웃 명령이 해당 작업공간의 레이아웃을 바꾸지만 화면에 표시된 항목을 열거나 닫지는 않습니다. 탭은 해당 작업공간 안에서 계속 선택됩니다. `close`와 `closePane`도 UI와 마찬가지로 먼저 사용자에게 묻습니다.

- 휴대폰에서 `navigation.openWorkspace`를 호출하면 Explorer가 닫히고 방금 연 탭이 작업공간 안에서 선택됩니다. 예를 들어 사용자가 해당 작업공간에서 실행하는 명령이라면 작업공간이 화면에 표시된 뒤 `explorer.show()`를 호출하세요.
- 휴대폰에서 `get().explorer.visible`은 화면에 어떤 작업공간이 있든 앱의 단일 오버레이 상태를 보고합니다.

### 생성한 항목 배치하기

먼저 모든 항목을 만드세요. 그런 다음 레이아웃 호출 사이에 `await` 없이 배치해 사용자가 중간에 레이아웃을 바꿀 수 없게 하세요.

```ts
async onSelect({ paseo, workspace, workspaceLayout }) {
  const ref = paseo.workspaces.ref(workspace.id);
  const [agent, terminal] = await Promise.all([
    ref.agents.create({ config: { provider: "codex/gpt-5.5" }, prompt: "Run the tests" }),
    ref.terminals.create({ name: "tests" }),
  ]);
  workspaceLayout.open({ panelId: "paseo/agent", params: { agentId: agent.id } });
  const tests = workspaceLayout.open({ panelId: "paseo/terminal", params: { terminalId: terminal.id } });
  workspaceLayout.move(tests.tabId, { type: "beside" });
},
```

Paseo는 새 터미널과 부모가 없는 새 에이전트에 대해 자체적으로 탭을 추가합니다. 이 작업은 `open`이 실행되기 전에 일어날 수 있으며, `open`은 열린 탭을 현재 위치에 둡니다. 그런 탭을 원하는 위치에 놓으려면 `move`를 호출하세요. `parent`로 만든 자식 에이전트에는 자동으로 탭이 생기지 않습니다.

## 파일 패널

파일 탭의 본문에서 파일을 렌더링하는 구성 요소를 등록하세요. 구성 요소는 원격 호스트를 포함해 선택한
호스트에 있는 파일의 핸들을 전달받습니다. 파일을 읽고 자체 로딩 상태를 표시하며 사용자가 편집하면 파일을
씁니다. 패널이 저장되지 않은 변경 사항을 보고하는 동안 탭에 점이 표시됩니다.

```tsx
import type { PluginClientContext } from "@getpaseo/plugin/client";
import { PdfPanel } from "./client/pdf-panel";

export default function contribute(client: PluginClientContext) {
  return client.addFilePanel({
    id: "pdf",
    title: "PDF",
    icon: "FileText",
    files: { extensions: ["pdf"] },
    Component: PdfPanel,
  });
}
```

`addFilePanel`은 `PluginFilePanelContribution`을 받고 멱등성을 갖는 정리 함수를 반환합니다. Paseo는
클라이언트 진입점이 언로드될 때도 등록을 제거합니다.

| 필드 | 필수 | 의미 |
| ----------- | -------- | -------------------------------------------------------------------------- |
| `id` | 예 | `^[a-z][a-z0-9-]*$`와 일치하는 플러그인 로컬 ID. |
| `title` | 예 | 선택기, 다음으로 열기 메뉴 및 설정 → 채팅 및 패널 → 파일에 표시되는 비어 있지 않은 레이블. |
| `icon` | 예 | Lucide 이름, `{ svg }` 또는 구성 요소. [아이콘](#icons)을 참조하세요. |
| `files` | 예 | `{ extensions: readonly string[]; filenames?: readonly string[] }`. |
| `minWidth` | 아니요 | 데스크톱 Explorer에 표시될 때의 양의 유한 최소 너비(px). 모바일 오버레이에서는 무시되며 기본 작업공간이 360px 이상을 유지하도록 제한됩니다. |
| `Component` | 예 | `PluginFilePanelProps`를 전달받는 구성 요소. |

확장자에는 앞쪽 점이 없으며 대소문자를 구분하지 않고 일치합니다. 파일 이름은 대소문자를 포함한 정확한
기본 이름과 일치합니다. 선택자에는 경로, glob 또는 와일드카드가 없습니다. 파일 이름만으로 선택하려면
`extensions: []`를 사용하세요. 확장자나 파일 이름이 하나 이상 필요합니다.

### 파일 패널 props

`PluginFilePanelProps`에는 [테마와 레이아웃](#theme-and-layout)에서 설명하는 공통 `theme`, `host`,
`layout` 및 선택적 `navigation` props와 다음 항목이 포함됩니다.

| Prop | 타입 | 의미 |
| ------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workspaceId` | `string` | 파일 탭이 속한 작업공간. |
| `params` | `PluginFilePanelParams` | 여는 쪽에서 전달한 읽기 전용 `path`, `lineStart?`, `lineEnd?`. |
| `revision` | `number` | 같은 줄이더라도 params가 이 탭에 다시 전송될 때마다 증가합니다. |
| `file` | `PluginFile` | `params.path`에서 해석된 파일 기능. 탭에 이 파일이 표시되는 동안 안정적으로 유지됩니다. |
| `tab` | `PluginTab` | `setModified`, `setTitle`, 불투명한 영구 `state`, `setState`. [작업공간 패널](#workspace-panels)을 참조하세요. |
| `openScreen` | `(input: PluginOpenScreenInput) => void` | 패널의 호스트에서 이 플러그인의 화면 중 하나를 `{ screenId, params? }`로 엽니다. 알 수 없는 화면 ID는 오류를 일으킵니다. Paseo 0.19.1보다 새로운 앱이 필요합니다. [`requirements.app`](#requirements)을 설정하거나 이전 앱에서 `typeof openScreen === "function"`을 확인하세요. |

Paseo는 파일을 읽지 않고도 파일이 존재하고 크기를 알게 되면 패널을 마운트합니다. `file` 객체는
안정적이며, stat 필드는 Paseo가 알고 있는 최신 버전을 담습니다. 렌더링할 때 이 필드를 읽으세요. 필드가
바뀌어도 패널이 다시 렌더링되지는 않습니다. 패널은 `watch` 리스너 또는 `useFileText`, `useFileBytes`,
`useFileUrl`로 인한 재렌더링을 통해 변경을 알게 됩니다.

| 멤버 | 의미 |
| -------------------------------- | ------------------------------------------------------------------------------------------- |
| `path`, `name`, `extension` | 호스트의 절대 경로, 기본 이름, 점을 뺀 소문자 확장자(없으면 `""`). |
| `size`, `modifiedAt`, `mimeType` | 바이트 단위 크기, 수정 타임스탬프, 호스트가 보고한 MIME 유형. |
| `readText()` | 파일을 UTF-8로 읽습니다. 바이트 순서 표시는 제거되며 `writeText`로 다시 씁니다. |
| `readBytes()` | 파일의 바이트를 읽습니다. |
| `url()` | 현재 바이트의 로컬 `blob:`(웹) 또는 `file:`(네이티브) URL. `DocumentFrame`에 사용합니다. |
| `writeText(text, options?)` | 이 핸들이 마지막으로 읽거나 쓴 뒤 디스크의 파일이 바뀌지 않았을 때 UTF-8 텍스트를 씁니다. |
| `writeBytes(bytes, options?)` | 바이트에 대해 같은 작업을 수행합니다. |
| `watch(listener)` | `PluginFileEvent`와 함께 `listener(event)`를 호출하고 구독 취소 함수를 반환합니다. |

`PluginFileEvent`는 `{ type: "changed" }` 또는 `{ type: "deleted" }`입니다. 향후 버전에서 필드가
추가될 수 있으므로 `type`으로 분기하세요. 파일이 삭제되어도 패널은 마운트된 상태로 유지됩니다.
읽기에서 파일이 없음을 확인하면 `watch`가 `{ type: "deleted" }`를 보고합니다. 따라서 파일을 제거했다가
다시 쓰는 프로그램은 `{ type: "changed" }`만 보고합니다. 삭제된 파일이 다시 나타나도
`{ type: "changed" }`를 보고합니다.

핸들이 마지막으로 읽거나 쓴 뒤 디스크의 파일이 바뀌면 쓰기가 `PluginFileConflictError`로 거부됩니다.
그래도 쓰려면 `{ force: true }`를 전달하세요. 파일이 없으면 `force` 여부와 관계없이 쓰기가
`PluginFileDeletedError`로 거부됩니다. 핸들 자체의 쓰기는 해당 핸들의 감시자에게 알리지 않습니다.
`url()`이 반환한 URL은 Paseo가 소유합니다. 더 새 버전의 URL이 확인되거나 탭이 닫힐 때까지 유효합니다.
`file.path`로 데몬 URL을 만들지 마세요. 로컬 URL은 데몬이 원격일 때도 작동합니다.

### 파일 읽기

대부분의 패널은 훅을 통해 읽습니다. 각 훅은 마운트될 때 읽고, 디스크의 파일이 바뀌면 다시 읽으며,
다시 읽는 동안 현재 값을 유지합니다.

| 훅 | 준비 상태 |
| -------------------- | ---------------------------------------- |
| `useFileText(file)` | `{ status: "ready", text: string }` |
| `useFileBytes(file)` | `{ status: "ready", bytes: Uint8Array }` |
| `useFileUrl(file)` | `{ status: "ready", url: string }` |

각 훅은 첫 읽기 전에는 `{ status: "loading" }`을, 읽기가 실패하면
`{ status: "error", error }`를 반환합니다. 삭제된 파일의 `error`는 `PluginFileDeletedError`입니다.
콘텐츠가 화면에 표시될 때까지 `@getpaseo/plugin/client/ui`의 `Loading`을 표시하세요. 이 구성 요소는
패널을 채우므로 여전히 레이아웃 중인 콘텐츠 위에 렌더링하세요.

```tsx
import { type PluginFilePanelProps, useFileUrl } from "@getpaseo/plugin/client";
import { DocumentFrame, Loading } from "@getpaseo/plugin/client/ui";
import { Text } from "react-native";

export function PdfPanel({ file, theme }: PluginFilePanelProps) {
  const url = useFileUrl(file);
  if (url.status === "loading") return <Loading />;
  if (url.status === "error") {
    return <Text style={{ color: theme.colors.statusDanger }}>{url.error.message}</Text>;
  }
  return <DocumentFrame url={url.url} testID="pdf-panel" />;
}
```

### 파일 편집하기

훅이 다시 읽으면 디스크 버전을 채택하므로 다음 쓰기는 그 사이에 바뀐 내용을 덮어씁니다. 저장하지 않은
편집 내용을 보관하는 패널은 `readText()`로 한 번 읽은 다음 `watch`를 직접 처리합니다.

1. `file.readText()`로 읽고 텍스트를 표시합니다.
2. 편집할 때마다 `tab.setModified(true)`를 호출하고 디바운스를 적용해 `file.writeText(text)`로 씁니다.
3. 쓰기가 끝나고 대기 중인 더 새로운 편집이 없으면 `tab.setModified(false)`를 호출합니다.
4. 저장하지 않은 내용이 없는 상태에서 `{ type: "changed" }`를 받으면 다시 읽습니다. 저장하지 않은 편집이
   있으면 충돌을 표시하고 사용자가 다시 불러오거나 `{ force: true }`로 덮어쓰게 합니다.
5. `PluginFileConflictError`에서는 같은 충돌을 표시합니다.
6. `{ type: "deleted" }` 또는 `PluginFileDeletedError`에서는 파일이 없어졌음을 알립니다.

구성 요소가 언마운트되기 전에 대기 중인 편집 내용을 쓰세요. 다른 패널로 탭을 열거나 탭을 닫으면 구성 요소가
언마운트됩니다. 패널이 저장하지 않은 변경 사항을 보고하면 Paseo는 탭을 닫기 전에 확인합니다.
[Markdown 패널](https://github.com/getpaseo/paseo/tree/main/plugin-examples/markdown-panel) 예제는 이 단계를
구현합니다.

### 선택 및 다음으로 열기

플러그인 패널은 텍스트와 바이너리를 가리지 않고 선택자와 일치하는 모든 파일의 후보입니다. 기본 제공
패널은 호스트의 파일 종류를 요구합니다. Markdown, HTML, **소스**는 텍스트 파일을 열고 이미지는 이미지
파일을 엽니다. Markdown과 HTML 패널에는 각각 도구 모음에서 전환하는 미리보기와 소스 보기가 있습니다.
Paseo의 편집기인 **소스**는 다른 기본 제공 패널이 처리하지 않는 텍스트 파일용 기본 제공 패널이며, 다른
기본 제공 패널과 함께 제공되지 않습니다. 후보 순서는 파일을 처리하는 기본 제공 패널, 호스트 카탈로그
순서의 플러그인 패널, 다른 기본 제공 패널이 파일을 처리하지 않을 때의 소스 순입니다.

기억된 연결은 현재 호스트에서 해당 패널을 사용할 수 있을 때 그 패널을 선택합니다. 그렇지 않으면 Paseo는
첫 후보를 엽니다. 여러 후보 가운데 플러그인 패널이 있고 적용할 연결이 없으면 Paseo는 탭을 열 때 한 번,
이미 연 패널 위에서 선택을 묻습니다. 후보가 하나뿐인 파일에는 묻지 않습니다. Markdown 플러그인이
설치되어 있으면 선택기에 **Markdown — Paseo**와 **Rich Markdown — markdown-panel**이 표시됩니다.
기본 제공 패널이 처리하지 않는 텍스트 확장자를 요청하는 플러그인은 소스와 경쟁하므로 처음 열 때 묻습니다.
바이너리 파일을 유일하게 요청하는 플러그인은 묻지 않고 열립니다.

**다시 묻지 않기**는 이 기기에서 확장자에 대한 선택을 기억합니다. 후보가 정확한 파일 이름과 일치하면
해당 기본 이름에 선택을 적용합니다. 사용할 수 없는 연결은 이 호스트에서 무시되지만 해당 패널이 설치된
호스트를 위해 유지됩니다.

사용자는 처음 열 때 표시되는 선택기, 탭 메뉴의 **다음으로 열기…**, **설정 → 채팅 및 패널 → 파일**에서
패널을 선택할 수 있습니다. 이 설정은 플러그인이 파일 패널을 등록하면 표시됩니다. 다음으로 열기는 현재 탭의 패널을 전환하며 탭의 대상이 다시 지정될 때까지 기억된 연결보다
우선합니다. 여기에 있는 **항상 사용**은 표시 중인 패널을 기억합니다. 링크나 검색 결과에서 줄을 지정해 파일을
열면 탭이 기본 제공 패널로 전환되고 해당 패널의 소스 보기에 그 줄이 표시됩니다. 후보가 없는 파일에는
**바이너리 미리보기를 사용할 수 없음**이 표시되며 바이너리 파일에는 소스 패널이 없습니다.

### DocumentFrame

`file.url()` 또는 `useFileUrl`의 로컬 파일 URL을 표시하려면 `@getpaseo/plugin/client/ui`에서
`DocumentFrame`을 가져오세요.

| Prop | 필수 | 의미 |
| -------- | -------- | -------------------------------------------------------------------------------- |
| `url` | 예 | 로컬 파일 URL. 웹에서는 `blob:`, 네이티브에서는 `file:`입니다. 다른 스킴은 거부됩니다. |
| `testID` | 아니요 | 프레임의 테스트 식별자. |

웹은 iframe을 마운트하기 전에 로컬 URL의 미디어 유형을 검사합니다. PDF에는 샌드박스 없이 브라우저의
PDF 뷰어를 사용합니다. HTML과 알 수 없는 유형을 포함한 그 밖의 모든 유형에는 스크립트와 동일 출처
접근을 모두 막는 완전한 샌드박스를 유지합니다. 네이티브는 JavaScript, 저장소 및 추가 탐색을 비활성화한
WebView를 사용합니다. Android의 PDF처럼 플랫폼에서 문서를 인라인으로 표시할 수 없으면
`DocumentFrame`이 파일 유형을 알리는 메시지를 표시하므로 모든 플랫폼에서 렌더링하세요.

인라인 PDF 렌더링에는 Paseo 0.13.0 이상의 데몬이 필요합니다. 이전 데몬은 PDF를
`application/octet-stream`으로 보고합니다.

### 버전 요구 사항과 예제

파일 패널, `DocumentFrame`, `Loading`에는 Paseo 0.13.0 이상이 필요합니다. `paseo-plugin.json`에
`"requirements": { "paseo": ">=0.13.0" }`를 선언하세요. 데몬과 앱 모두
[버전 요구 사항](#requirements)을 확인하며 이전 앱은 클라이언트 번들을 평가하기 전에 건너뜁니다.
`writeBytes`로 쓰려면 Paseo 0.13.0 이상의 데몬이 필요합니다.

완전한 디렉토리 예제:

- [PDF 패널](https://github.com/getpaseo/paseo/tree/main/plugin-examples/pdf-panel): `Loading` 및 `DocumentFrame`과 함께 사용하는 `useFileUrl`.
- [Markdown 패널](https://github.com/getpaseo/paseo/tree/main/plugin-examples/markdown-panel): 한 번 읽고 `writeText`로 저장하며 충돌을 해결하는 번들 CodeMirror 편집기와 네이티브의 읽기 전용 텍스트.

## HtmlFrame {#htmlframe}

모든 플랫폼에서 에이전트가 작성했거나 타사가 제공한 HTML을 격리된 프레임에서 실행하려면 `@getpaseo/plugin/client/ui`에서 `HtmlFrame`을 가져오세요. 파일 패널뿐 아니라 모든 표면에서 사용할 수 있습니다.

```tsx
import { HtmlFrame, type HtmlFrameHandle } from "@getpaseo/plugin/client/ui";

const ref = useRef<HtmlFrameHandle>(null);
<HtmlFrame
  ref={ref}
  html={html}
  csp={{ resourceDomains: ["https://cdn.jsdelivr.net/npm/"] }}
  onMessage={(message) => console.log(message)}
/>;
```

| Prop                  | 의미                                                                                                                                      |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `html`                | 문서 또는 프래그먼트. Paseo가 doctype, 정책, viewport, 부트스트랩 스크립트를 앞에 추가합니다.                                              |
| `csp.resourceDomains` | 스크립트, 스타일, 이미지, 글꼴, 미디어의 출처: `https://host[:port][/path/]`, 선택적 선행 `*.`.                                           |
| `csp.connectDomains`  | fetch, XHR, WebSocket, EventSource의 출처: `https://…` 또는 `wss://…`. 기본값은 없음입니다.                                                |
| `autoHeight`          | px 단위 `{ min, max }`(기본값 `{ min: 80, max: 1400 }`) 또는 `height`를 사용하는 `false`. `100vh` 레이아웃에는 `fill` 또는 고정 `height`를 사용합니다. |
| `height`, `fill`      | 고정 높이(`autoHeight`가 생략되거나 `false`일 때, 또는 `autoHeight`의 시작 높이) 또는 부모 채우기(`flex: 1`).                              |
| `scrollEnabled`       | 프레임 안에서 스크롤합니다. 자동 크기 조정 시 기본적으로 꺼지고 콘텐츠가 `max`를 넘으면 켜지며, 그 밖에는 기본적으로 켜집니다.             |
| `active`              | `false`이면 웹과 네이티브에서 프레임을 언마운트하고 마지막 높이의 자리표시자를 유지합니다.                                                |
| `onContentHeight`     | 제한 적용 전 px 단위 `{ height }`를 받습니다.                                                                                             |
| `onMessage`           | 페이지가 `window.parent.postMessage(value, "*")`로 게시한 모든 JSON 값을 받습니다.                                                       |
| `onError`             | 판별 가능한 `HtmlFrameErrorEvent`(`type`: `"csp"`, `"script"`, `"message"`, `"navigation"`, `"load"`)와 `message`를 받습니다.    |
| `onLoad`, `testID`    | 로드 콜백과 테스트 식별자입니다.                                                                                                          |

`ref.postMessage(value)`는 `source`가 `window.parent`인 `message` 이벤트로 JSON 값을 페이지에 전달합니다. 양방향 모두 메시지당 4MB를 허용합니다. 페이지가 로드되기 전에 게시한 메시지는 로드될 때까지 보관되지만, 페이지가 리스너를 나중에 등록할 수 있으므로 페이지가 먼저 준비 상태를 알리게 하세요.

페이지는 저장소, 쿠키, 팝업, 양식, 다운로드, 탐색을 사용할 수 없고 `csp` 출처 밖의 네트워크에 접근할 수 없습니다. `document.documentElement.dataset.paseoPlatform`은 `"ios"`, `"android"`, `"web"` 중 하나입니다. `https`와 `wss` 출처만 허용됩니다. 와일드카드만 있는 항목, 스킴만 있는 항목, `http`, IP 주소, 따옴표로 감싼 항목은 제거되고 `onError`에 `type: "csp"`로 보고됩니다. 웹에서는 페이지가 자체 탐색을 시작한 요청을 사전에 중지할 수 없습니다. 웹에서는 프레임을 빈 페이지로 바꾸고 대기 중인 메시지를 삭제하며 `onError`가 `type: "navigation"`을 보고합니다. 네이티브에서는 탐색을 거부합니다. 페이지가 프레임 안에서 읽을 수 있는 모든 내용은 `connectDomains`의 출처로 보낼 수 있으므로 사용자가 승인한 출처만 나열하세요.

**버전 요구 사항:** `HtmlFrame`을 도입한 릴리스보다 이전 앱은 이를 내보내지 않으므로 `HtmlFrame`이 `undefined`입니다. 이전 앱에서 대체 동작을 제공하려면 `if (HtmlFrame)`을 확인하거나, 해당 릴리스가 게시된 뒤 `paseo-plugin.json`의 `requirements.app`(또는 `requirements.paseo`)을 설정하세요.

## Command Center 항목

macOS에서는 **⌘K**, Windows와 Linux에서는 **Ctrl+K**로 Command Center를 연 다음 항목 제목을 검색하세요.

작업을 등록하고 콜백에서 패널을 여세요.

```tsx
import { defineRpc } from "@getpaseo/plugin";
import { z } from "zod";

const refreshReview = defineRpc({
  name: "review.refresh",
  input: z.object({ agentId: z.string(), scope: z.string().optional() }),
  output: z.object({ refreshed: z.boolean() }),
});

client.addCommandCenterItem({
  id: "open-review",
  title: "Open review",
  icon: "Scan",
  keywords: ["inspect"],
  context: "agent",
  async onSelect({ paseo, rpc, workspace, agent, workspaceLayout }) {
    await paseo.workspaces.ref(workspace.id).setTitle(`Review ${agent.id}`);
    await rpc(refreshReview, { agentId: agent.id });
    workspaceLayout.open({ panelId: "review", params: { agentId: agent.id } });
  },
});
```

`addCommandCenterItem` 필드:

| 필드 | 필수 | 의미 |
| ---------- | -------- | ---------------------------------------------- |
| `id` | 예 | 플러그인 로컬 항목 ID. |
| `action` | 아니요 | 플러그인의 [작업](#actions) 중 하나의 ID. 행은 작업에서 제목, 아이콘, 컨텍스트를 가져오고 단축키를 표시합니다. |
| `title` | `action`이 없을 때 | 검색 결과 제목. |
| `icon` | `action`이 없을 때 | Lucide 이름, `{ svg }` 또는 구성 요소. [아이콘](#icons)을 참조하세요. |
| `keywords` | 아니요 | 추가 Command Center 검색어. |
| `context` | `action`이 없을 때 | `global`, `workspace` 또는 `agent`. |
| `onSelect` | `action`이 없을 때 | 해당 컨텍스트의 클라이언트 측 콜백. |

전역 항목은 설치본의 선택된 호스트에 표시됩니다. 작업공간 항목은 해당 호스트에 캐시된 활성 작업공간이 있을 때만 표시됩니다. 에이전트 항목은 포커스된 작업공간 탭이 에이전트이거나 에이전트 컨텍스트의 플러그인 패널이고, 그 캐시된 레코드가 해당 작업공간에 속할 때만 표시됩니다. 컨텍스트가 없으면 이를 찾기 위해 플러그인을 호출하지 않고 항목을 제거합니다.

모든 콜백은 다음 값을 전달받습니다.

| 필드 | 컨텍스트 | 의미 |
| ---------------------- | ------------------- | --------------------------------------------------------------------------------------- |
| `context` | 전체 | 해당 컨텍스트를 구분하는 값. |
| `paseo` | 전체 | 선택한 호스트의 기존 `PaseoApi`. |
| `rpc(contract, input)` | 전체 | 이 설치본의 데몬 측 플러그인 핸들러를 호출하는 타입 지정 함수. |
| `openScreen(input)` | 전체 | 이 플러그인이 등록한 화면 중 하나를 `{ screenId, params? }`로 엽니다. |
| `workspace` | 작업공간 및 에이전트 | 동기적 작업공간 스냅샷. |
| `agent` | 에이전트 | 해당 에이전트의 동기적 스냅샷. |
| `workspaceLayout` | 작업공간 및 에이전트 | `workspace`의 [창과 탭](#workspace-layout)입니다. Paseo 0.19.0 이상이 필요합니다. |

알 수 없는 화면 및 패널 ID는 사용자에게 보이는 오류로 실패합니다. 일반 작업공간, 에이전트, 공급자, 데몬 설정 작업에는 `paseo`를 사용하세요. 플러그인별 파일 시스템, 자격 증명, 공급자 또는 데몬 로컬 작업에는 `rpc`를 사용하세요.

**더 이상 권장되지 않으며 2027-05-01 이후 제거:** 명령 컨텍스트와 `client`의 `openPanel(id, options?)`은 계속 작동합니다. [마이그레이션 가이드](/docs/plugins/migration#openpanel-in-v018)에 나온 대로 [작업공간 레이아웃](#workspace-layout)을 통해 패널을 여세요.

## 작업과 키보드 단축키 {#actions}

작업은 사용자가 키보드나 Command Center에서 실행할 수 있는 기능입니다. `addAction`으로 추가하고 `addKeybinding`으로 키를 지정하며 마운트된 구성 요소에서 `useActionHandler`로 처리하세요. 설정 → 단축키는 플러그인 이름 아래에 플러그인 작업을 나열하며 사용자는 그곳에서 키를 변경할 수 있습니다. Paseo 0.19.2보다 새로운 앱이 필요합니다. [`requirements.app`](#requirements)을 `>0.19.2`로 설정하세요.

```tsx
import {
  type PluginClientContext,
  useActionHandler,
  useActionScope,
} from "@getpaseo/plugin/client";
import { Shortcut } from "@getpaseo/plugin/client/ui";

export default function contribute(client: PluginClientContext) {
  client.addAction({
    id: "open",
    title: "Open Inbox",
    icon: "Inbox",
    context: "global",
    run: ({ openScreen }) => openScreen({ screenId: "inbox" }),
  });
  client.addAction({ id: "decision.next", title: "Next decision", context: "global" });
  client.addAction({ id: "decision.submit", title: "Submit decision", context: "global" });

  client.addKeybinding({ action: "open", combo: "Mod+Shift+I" });
  client.addKeybinding({ action: "decision.next", combo: "J", when: { scope: "list" } });
  client.addKeybinding({
    action: "decision.submit",
    combo: "Mod+Enter",
    when: { scope: "decision" },
  });

  client.addCommandCenterItem({ id: "open-inbox", action: "open", keywords: ["decisions"] });
  return () => {};
}

function DecisionPanel() {
  const [submitted, setSubmitted] = useState(false);
  useActionScope("decision");
  useActionHandler("decision.submit", () => setSubmitted(true), { enabled: !submitted });
  return (
    <Pressable onPress={() => setSubmitted(true)}>
      <Text>Submit decision</Text>
      <Shortcut action="decision.submit" />
    </Pressable>
  );
}

function DecisionList({ decisions, active }: { decisions: string[]; active: boolean }) {
  const [index, setIndex] = useState(0);
  const list = useActionScope("list", { active });
  useActionHandler("decision.next", () => setIndex((current) => (current + 1) % decisions.length), {
    scope: list,
  });
  return <Text>{decisions[index]}</Text>;
}
```

[단축키 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/shortcuts)에는 두 개의 목록과 검색 필드가 있는 화면, 자체 목록이 있는 팝오버, 두 창에서 열리는 패널이 포함되어 있습니다.

### 작업 추가

`addAction` 필드:

| 필드      | 필수 | 의미                                                                                                                                                   |
| --------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`      | 예   | `open` 또는 `decision.next`처럼 소문자 단어를 점으로 연결한 플러그인 로컬 ID. 버전이 바뀌어도 유지하세요.                                              |
| `title`   | 예   | 설정 → 단축키와 Command Center 행에 표시되는 작업 이름. [런타임 번역](#runtime-translations)을 받습니다.                                               |
| `icon`    | 아니요 | Command Center 행에 표시되는 Lucide 이름, `{ svg }` 또는 구성 요소. [아이콘](#icons)을 참조하세요.                                                     |
| `context` | 예   | `global`, `workspace` 또는 `agent`. [Command Center 항목](#command-center-items)처럼 `run`이 받는 명령 컨텍스트를 결정합니다.                           |
| `run`     | 아니요 | 사용자가 작업을 실행했지만 마운트된 핸들러가 처리하지 않을 때 실행됩니다. `run`이 없으면 핸들러가 마운트되어 있을 때만 작업이 동작합니다.              |

전역 작업은 플러그인의 한 설치본에서 실행됩니다. Paseo는 활성 호스트의 설치본을 사용합니다. 해당 호스트에 플러그인이 없으면 사용자가 마지막으로 플러그인을 사용한 호스트를 사용하고, 그다음 첫 번째 온라인 호스트를 사용합니다. 작업공간 또는 에이전트 작업은 활성 호스트에서만, 해당 호스트에 활성 작업공간이나 포커스된 에이전트가 있을 때만 실행됩니다.

두 호스트에 설치된 플러그인은 설정 → 단축키에 각 작업을 한 번만 표시합니다. 한 호스트가 오프라인이 되면 다른 호스트에서 작업이 실행됩니다.

### 키 바인딩

`addKeybinding` 필드:

| 필드         | 필수 | 의미                                                                                                                                                                  |
| ------------ | ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `action`     | 예   | 이 플러그인이 추가한 작업의 ID.                                                                                                                                       |
| `combo`      | 예   | `Mod+Shift+I`, `J`, 또는 G 다음 I를 뜻하는 `G I` 같은 키. `Mod`는 macOS에서 Cmd, Windows와 Linux에서 Ctrl입니다.                                                       |
| `id`         | 아니요 | 설정이 사용자 키를 저장하는 ID. 작업의 첫 바인딩은 기본적으로 작업 ID를 사용합니다. 같은 작업의 두 번째 바인딩은 자체 ID를 전달해야 합니다. 버전 간에 유지하세요.     |
| `when.scope` | 아니요 | 마운트된 구성 요소에서 이 범위가 활성인 동안에만 키가 작동합니다. [작업 처리](#handle-an-action)를 참조하세요.                                                        |

수정 키는 `Mod`, `Cmd`, `Ctrl`, `Alt`, `Shift`이며 `+`로 키와 연결합니다. `Mod`, `Cmd`, `Ctrl`, `Alt`가 없는 조합은 사용자가 텍스트 필드나 터미널에 입력 중이거나 Command Center가 열려 있을 때 아무 작업도 하지 않습니다. 대신 해당 문자가 입력됩니다.

### 작업 처리

`@getpaseo/plugin/client`에서 `useActionScope`와 `useActionHandler`를 가져오세요.

`useActionScope(name, { active })`는 구성 요소가 마운트되어 있고 `active`가 `true`인 동안 범위를 활성화합니다. `active`의 기본값은 `true`입니다. `useActionHandler`에 전달할 핸들을 반환합니다.

`useActionHandler(action, handler, { enabled, scope })`는 구성 요소가 작업을 처리하게 합니다.

- `handler`는 `{ action }`을 받습니다. 아무것도 반환하지 않거나 Promise를 반환하면 작업을 처리합니다.
- `{ handled: false }`를 동기적으로 반환하면 다음 핸들러와 그다음 `run`에 작업을 넘깁니다.
- `enabled: false`는 다음 핸들러에 작업을 넘깁니다.
- `scope`는 핸들러를 `useActionScope`의 범위에 연결하므로 해당 범위가 활성일 때만 실행됩니다. 생략하면 핸들러는 구성 요소가 속한 화면, 패널 또는 팝오버에 속합니다. 핸들러를 끄려면 `null`을 전달하세요.

화면, 패널 또는 팝오버의 범위와 핸들러는 다음 경우에만 활성입니다.

- 화면은 열린 경로일 때
- 패널은 해당 창에 포커스가 있을 때
- 팝오버는 열려 있을 때

사이드바 항목과 보기, 설정 화면, 작성기 필, 타임라인 항목은 화면, 패널 또는 팝오버가 아니므로 Paseo는 이들에 범위를 활성화하지 않습니다. 화면, 패널 또는 팝오버에서 작업을 처리하거나 작업에 `run`을 지정하세요.

여러 활성 핸들러가 작업을 처리할 수 있으면 가장 최근에 활성화된 범위의 핸들러가 실행됩니다. 따라서 화면 위에 열린 팝오버가 열려 있는 동안 키를 받고, 닫히면 화면이 다시 받습니다. 한 화면의 두 목록이 같은 범위 이름을 각각 활성화하면 `active`가 `true`인 목록만 키를 받습니다. 위 `DecisionList`처럼 각 목록의 범위를 핸들러의 `scope`로 전달하세요.

대화상자, 메뉴 또는 Command Center가 열려 있으면 그 아래의 범위와 핸들러가 숨겨지고 작업의 `run`은 계속 실행됩니다. 구성 요소가 [Modal](#modal) 안에서 활성화한 범위는 활성 상태를 유지합니다.

플러그인이 추가하지 않은 작업 ID는 렌더링할 때 오류를 일으킵니다.

### 키 표시

`@getpaseo/plugin/client/ui`의 `<Shortcut action="decision.submit" />`은 Paseo 자체 단축키 배지와 같은 방식으로 작업의 키를 그립니다. 사용자가 설정에서 키를 바꾸면 그 키를 표시합니다. 작업에 키가 없거나 기기에 하드웨어 키보드가 없으면 아무것도 렌더링하지 않습니다.

### Command Center에서 작업 실행

`addCommandCenterItem({ id, action, keywords })`은 플러그인 작업 중 하나를 실행하는 Command Center 행을 추가합니다. 행은 작업에서 제목, 아이콘, 컨텍스트를 가져오고 키를 표시합니다. `action`이 있는 항목에는 `title`, `icon`, `context`, `onSelect`가 없습니다.

## 슬래시 명령

사용자가 메시지 작성기에서 `/name args`를 제출하면 Paseo 클라이언트에서 실행되는 명령을 등록하세요. 이 텍스트는 에이전트에 전송되지 않습니다.

```ts
client.addSlashCommand({
  name: "review",
  description: "Run the review bot",
  argumentHint: "[scope]",
  context: "agent",
  async onSubmit({ args, agent, rpc, workspaceLayout }) {
    await rpc(refreshReview, { agentId: agent.id, scope: args });
    workspaceLayout.open({ panelId: "review", params: { agentId: agent.id } });
  },
});
```

| 필드 | 필수 | 의미 |
| -------------- | -------- | ---------------------------------------------- |
| `name` | 예 | 앞의 슬래시를 제외한 명령 이름. |
| `description` | 예 | 작성기 자동 완성 설명. |
| `argumentHint` | 예 | 명령 이름 뒤에 표시되는 짧은 사용법 힌트. |
| `context` | 예 | `"workspace"` 또는 `"agent"`. |
| `onSubmit` | 예 | 해당 컨텍스트의 클라이언트 콜백. |

`onSubmit`은 해당 Command Center 콜백 컨텍스트와 함께 `args`를 전달받습니다. `/review src`의 경우 `args`는 `"src"`입니다. Paseo는 명령 뒤에 남은 문자열의 앞뒤 공백만 제거하며 파싱은 플러그인에 맡깁니다. Paseo는 자동 완성 행, 입력 지우기, 오류 토스트를 관리합니다. `onSubmit`을 기다리거나 대기 상태를 표시하지는 않습니다. 이를 표시하려면 작성기 필이나 패널을 사용하세요.

우선순위는 기본 클라이언트 명령, 플러그인 명령, 제공자 명령 순입니다. 이름이 충돌하면 우선순위가 낮은 명령을 제외합니다. 기본 별칭도 이름을 예약합니다. 플러그인 간에 충돌하면 일정한 카탈로그 순서에서 먼저 나오는 플러그인이 우선합니다. 작성기에 첨부 파일이 있으면 명령이 실행되지 않습니다.

## 헤더 버튼

작업, 메뉴, 사용자 지정 아이콘과 콘텐츠, 헤더와 작성기의 표시 여부 업데이트는 [버튼 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/buttons)에서 확인하세요. 이 예제는 헤더 버튼 하나를 여러 모드 사이에서 전환하며 추가 작업에는 이름이 지정된 Tools 메뉴를 사용합니다.

`client.addHeaderButton({ id, workspaceId, button })`은 작업공간 헤더 오른쪽에서 기본 제공 작업 앞에 버튼 하나를 추가합니다. `update(patch)`와 `remove()`가 있는 등록을 반환합니다.

```tsx
const review = client.addHeaderButton({
  id: "review",
  workspaceId,
  button: {
    title: "Open review",
    icon: "Scan",
    label: "Review",
    behavior: {
      kind: "action",
      onPress() {
        client.workspaceLayout(workspaceId).open({ panelId: "review" });
      },
    },
  },
});

review.update({ label: "Review · 3" });
review.update({ visible: false });
review.update({ visible: true });
review.remove();
```

아이콘만 있는 헤더 버튼에는 `label`을 생략하세요. 넓은 레이아웃에서는 메뉴와 팝오버에 갈매기표가 표시됩니다. Paseo는 공간을 초과한 기여를 공유 오버플로 메뉴로 옮깁니다. 휴대폰과 좁은 창에서는 헤더에 플러그인 버튼을 위한 공간이 없으므로 각 버튼이 아이콘 및 제목과 함께 작업공간 메뉴(`···`)의 행으로 표시되고, 각 버튼의 메뉴와 팝오버는 해당 시트의 페이지로 열립니다. 배치와 오버플로는 호스트가 결정합니다.

## 작성기 항목

`client.addComposerItem({ id, Component })`는 에이전트 작성기, 새 에이전트용 초안 작성기, 새 작업공간
화면의 작성기에 구성 요소를 배치합니다. `useComposer()`는 작성기가 구성하는 내용을 읽고 변경하며,
`@getpaseo/plugin/client/ui`의 `Toggle`, `Select`, `Action`은 제어 항목을 표시합니다.

```tsx
import { useComposer, type PluginClientContext } from "@getpaseo/plugin/client";
import { Action, Select, Toggle } from "@getpaseo/plugin/client/ui";

function ReviewFlag() {
  const composer = useComposer();
  return (
    <Toggle
      title="Needs review"
      icon="Flag"
      value={composer.agent.metadata["review.needsReview"] === true}
      onValueChange={({ value }) =>
        composer.setMetadata({ "review.needsReview": value ? true : null })
      }
    />
  );
}

function Checklist() {
  const composer = useComposer();
  return (
    <Action
      title="Insert checklist"
      icon="ListChecks"
      onPress={() => composer.insertText("- [ ] Tests\n- [ ] Docs\n")}
    />
  );
}

export default function contribute(client: PluginClientContext) {
  client.addComposerItem({ id: "review-flag", Component: ReviewFlag });
  client.addComposerItem({ id: "checklist", Component: Checklist });
  return () => {};
}
```

`useComposer()`는 항목이 들어 있는 작성기를 반환합니다.

| 필드 또는 명령 | 의미 |
| --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `context` | 실행 중인 에이전트는 `"agent"`, 작업공간의 새 에이전트는 `"draft"`, 새 작업공간 화면은 `"new-workspace"`입니다. |
| `prompt`, `setPrompt(text)`, `insertText(text)` | 프롬프트입니다. `insertText`는 선택 영역을 바꾸거나 커서 위치에 삽입합니다. |
| `focus(options?)` | 이 작성기에 커서를 놓고 입력할 수 있게 한 뒤 완료되면 resolve됩니다. `selection: { start, end }`는 `prompt` 길이로 제한된 오프셋을 사용해 커서를 두거나 텍스트를 선택합니다. 생략하면 기존 커서 위치를 유지합니다. [작성기에 포커스하기](#focus-a-composer)를 참조하세요. |
| `attachments`, `addAttachment`, `removeAttachment` | [플러그인 자체 첨부 소스](#add-a-composer-attachment-source)의 항목입니다. 다른 플러그인과 Paseo 자체 첨부 파일은 나열되지 않습니다. |
| `agent.provider`, `model`, `mode`, `thinking` | 에이전트가 실행하는 값 또는 초안이 만들 값입니다. |
| `agent.options` | 적용되는 공급자 옵션이며 기본값을 포함합니다. 초안에서는 변경 내용을 포함해 에이전트 생성에 사용할 옵션입니다. |
| `agent.metadata` | 에이전트의 [메타데이터](/docs/plugins/hooks#metadata)입니다. 새 작업공간에서는 첫 번째 에이전트의 메타데이터입니다. |
| `setProvider`, `setModel`, `setMode`, `setThinking` | 프로미스를 반환합니다. `setProvider`는 공급자 선택기처럼 모델을 초기화합니다. 공급자를 유지하는 `context: "agent"`와 호스트가 제공하지 않는 공급자에서는 reject됩니다. `setModel`과 `setThinking`은 값을 그대로 전달하며, 실행 중인 에이전트에서는 공급자가 거부하면 프로미스가 reject됩니다. |
| `setOptions(patch)`, `setMetadata(patch)` | 최상위 키를 대체하며 `null`은 키를 제거합니다. 초안에서 설정한 메타데이터는 에이전트 생성 시 전송되고 프롬프트를 보낸 뒤 지워집니다. |

모든 작성기에서 같은 호출은 같은 작업을 하며, 플러그인이 작성기 구현을 선택하지 않습니다. 실행 중인
에이전트의 `setMetadata`에는 메타데이터를 지원하는 호스트가 필요합니다. 이전 호스트에서는 프로미스가
"Update the host to use metadata." 오류로 reject됩니다.

`Toggle`은 `value`와 `onValueChange({ value })`를 받습니다. `Select`는 `value`, `options`
(`{ value, label, description? }`), `onValueChange({ value })`를 받습니다. `Action`은
`onPress(event)`를 받습니다. 세 구성 요소 모두 `title`, `icon`([Lucide 이름, SVG 또는 구성 요소](#icons)),
`disabled`를 받습니다. 콜백은 프로미스를 반환할 수 있습니다. 완료될 때까지 제어 항목이 비활성화되고,
Paseo는 자체 제어 항목과 마찬가지로 reject를 오류 토스트로 보여줍니다. Paseo가 각 제어 항목의 위치를
결정합니다. 공간이 있으면 도구 모음에 인라인으로, 없으면 작성기 오버플로 시트의 행으로 표시되며
휴대폰에서는 항상 시트에 표시됩니다. `Select`는 시트 행을 목록으로 바꿔 엽니다. 이 제어 항목이 아닌
다른 것을 렌더링하는 `Component`는 항목이 배치된 위치에 그리며, 오버플로 시트에서는 시트 안에 그립니다.

각 명령은 콜백을 만든 렌더가 아니라 실행 시점의 작성기 상태에 작동합니다. 따라서
`await composer.setProvider("codex")` 다음에 `await composer.setModel("gpt")`를 실행하면 둘 다
변경됩니다. 명령의 프로미스는 변경이 적용되면 resolve되고 다음 렌더에서 `composer.agent`에 반영됩니다.

새 작업공간 화면이 작업공간과 에이전트를 만드는 동안 작성기는 잠깁니다. 제어 항목은 비활성화되어
렌더링되고, `setPrompt`와 `insertText`는 예외를 던지며, 에이전트 명령은
"The composer is locked while the agent is being created." 오류로 reject됩니다.
`composer.agent.options`와 `composer.agent.metadata`는 고정된 복사본입니다. `setOptions`와
`setMetadata`를 통해 변경하세요.

Paseo는 항목이 도구 모음에 렌더링하는 크기를 측정해 들어갈 수 있는 항목을 결정하므로, 아무것도
렌더링하지 않는 항목은 공간을 차지하지 않고 오버플로 버튼도 추가하지 않습니다. 넓은 작성기에서는
항목이 오버플로에 있는 동안에도 마운트된 상태를 유지하고, 오버플로 시트를 열면 두 번째 인스턴스가
마운트되므로 효과가 두 번 실행되어도 안전하게 작성하세요. 휴대폰에서는 오버플로 시트를 연 동안에만
항목이 마운트됩니다.

[작성기 제어 항목 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/composer-controls)는
`Select`, `Toggle` 두 개(하나는 공급자 옵션을 기록), `Action`을 등록하고, 작성기에 참조로 접근하는
Explorer 패널과 Command Center 항목도 등록합니다.

### 작성기에 포커스하기

`insertText`와 `setPrompt`는 커서를 움직이지 않습니다. 사용자가 계속 입력할 수 있도록 그 뒤에
`focus()`를 호출하세요.

```tsx
composer.insertText("- [ ] Tests\n");
await composer.focus();
```

`await composer.focus({ selection: { start: 0, end: composer.prompt.length } })`는 프롬프트를 선택합니다.

사용자가 어디에 있는지 알 필요는 없습니다. 실행 중인 에이전트 작성기가 화면에 없으면 Paseo가
에이전트 탭 또는 작업공간으로 이동하고, 작성기를 가리는 휴대폰 에이전트 목록이나 Explorer 패널을
닫고, 에이전트 창으로 포커스를 옮긴 다음 입력란에 포커스합니다. 입력란이 이미 화면에 있고 해당 창에
포커스되어 있으면 `focus()`는 커서만 그곳에 놓습니다. 모든 작성기는 먼저 자체 위에 연 시트, 메뉴,
선택기, 이미지 미리보기를 닫습니다. 여기에는 휴대폰에서 플러그인 항목을 담는 제어 항목 시트도
포함됩니다. 휴대폰에서는 키보드가 열립니다.

`focus()`는 작성기에 포커스할 수 없으면 reject됩니다. 에이전트가 보관되었거나, 작성기가 15초 안에
화면에 나타나지 않았거나, 휴대폰에서 받아쓰기가 실행 중인 경우처럼 입력란이 포커스를 거부할 때입니다.
호출이 겹치면 가장 최근 호출이 커서 위치를 결정하고 이전 호출도 그 결과와 함께 완료됩니다. 버튼의
`onPress`나 Command Center 항목의 `onSelect`가 반환한 프로미스가 reject되면 오류 토스트가 표시됩니다.

초안과 새 작업공간 작성기는 내부 항목에서만 접근할 수 있으므로 `focus()`가 그곳으로 이동하지는
않습니다. 작성기가 화면에 있는 동안에는 작동하며 사용자가 이미 다른 곳으로 이동했다면
"The composer is not on screen." 오류로 reject됩니다. 잠긴 작성기도 포커스를 받을 수 있습니다.

### 참조로 작성기에 접근하기

실행 중인 에이전트에는 탭이 열려 있지 않아도 작성기가 있습니다. 모든 플러그인 구성 요소의
`useComposers(selector)`, 모든 명령 컨텍스트의 `composers(selector)`, 클라이언트 컨텍스트의
`client.composers(selector)`는 이름을 지정한 에이전트 또는 포커스된 에이전트에 대해
`useComposer()`가 항목에 제공하는 것과 같은 `PluginComposer`를 반환합니다. [필의 `onPress`](#composer-pills)처럼
컨텍스트를 받지 않는 콜백에서는 `client.composers`를 사용하세요.

```tsx
import { useComposers, type PluginClientContext } from "@getpaseo/plugin/client";

function InsertChecklist() {
  const [focused] = useComposers({ focused: true });
  return (
    <Pressable disabled={!focused} onPress={() => focused?.insertText("- [ ] Tests\n")}>
      <Text>Insert checklist</Text>
    </Pressable>
  );
}

export default function contribute(client: PluginClientContext) {
  client.addWorkspacePanel({
    id: "tools",
    title: "Tools",
    icon: "ListChecks",
    locations: ["explorer"],
    Component: InsertChecklist,
  });
  client.addCommandCenterItem({
    id: "mark-for-review",
    title: "Mark for review",
    icon: "Flag",
    context: "agent",
    async onSelect({ agent, composers }) {
      for (const composer of composers({ agentId: agent.id })) {
        await composer.setMetadata({ "review.needsReview": true });
      }
    },
  });
  return () => {};
}
```

| 선택자 | 결과 |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `{ agentId }` | 이 호스트에 있는 해당 에이전트의 작성기입니다. 알 수 없거나 보관된 에이전트면 비어 있습니다. |
| `{ focused: true }` | Command Center가 에이전트 항목에 전달하는 에이전트의 작성기, 즉 화면에 있는 작업공간에서 포커스된 에이전트 탭입니다. 화면이 플러그인 화면이나 새 작업공간처럼 작업공간이 아니거나 포커스된 탭이 에이전트가 아니면 비어 있습니다. 사용자가 탭을 바꾸면 포커스를 따라갑니다. |

결과는 항상 배열이며 비어 있거나 작성기 하나가 들어 있으므로 같은 코드로 어느 선택자든 읽을 수 있습니다.
작성기가 바뀌면 `useComposers`가 다시 렌더링합니다. `composers()`에서 얻은 작성기는 호출 시점의
상태이므로 다음 상태를 보려면 `composers()`를 다시 호출하세요.

명령은 [`useComposer()`](#composer-items)의 명령과 같지만 외부에서 접근한 작성기에는 다음 차이가 있습니다.

- 에이전트 작성기가 화면에 있는 동안 `insertText`는 커서 위치에 삽입합니다. 사용자가 다른 작업공간에
  있는 경우처럼 화면에 없으면 에이전트의 저장된 프롬프트 끝에 추가되고, 사용자가 돌아오면 입력란에
  텍스트가 표시됩니다. `setPrompt`도 같은 방식으로 저장된 프롬프트를 대체합니다.
- 실행 중인 에이전트의 작성기는 잠기지 않습니다.
- `setProvider`는 에이전트 자체 작성기 안에서와 마찬가지로 reject됩니다.
- `setModel`과 `setThinking`은 값을 검증하지 않고 공급자에게 보냅니다. 공급자가 거부한 값은 공급자의
  메시지와 함께 reject됩니다. `model`과 `thinking`은 그 순간 모델 선택기에 보이는 값을 읽습니다.
  공급자 카탈로그가 로드되기 전에는 에이전트가 보고했거나 생성 시 사용한 ID이며 별칭일 수 있고,
  로드된 뒤에는 카탈로그 자체 ID입니다.
- `focus()`는 [위 설명](#focus-a-composer)처럼 먼저 작성기를 표시합니다.
- 초안과 새 작업공간 화면은 참조로 주소를 지정할 수 없습니다. 내부 항목만 `useComposer()`를 통해
  해당 작성기에 접근합니다.

## 새 작업공간 항목

`client.addNewWorkspaceItem({ id, Component })`는 새 작업공간 화면의 프로젝트, 호스트, 브랜치 선택기
옆에 필드를 배치합니다. `useNewWorkspace()`는 화면이 만들 내용을 읽고 변경하며,
`@getpaseo/plugin/client/ui`의 `Combobox`, `Select`, `Toggle`, `Action`은 필드를 표시합니다.
데스크톱에서는 항목이 설정 행의 배지로, 휴대폰에서는 전체 너비 필드로 표시됩니다.

```tsx
import { useNewWorkspace, useRpc, type PluginClientContext } from "@getpaseo/plugin/client";
import { Combobox } from "@getpaseo/plugin/client/ui";
import { searchIssuesRpc } from "../shared/issues";

function IssueField() {
  const newWorkspace = useNewWorkspace();
  const searchIssues = useRpc(searchIssuesRpc);
  const issueId = newWorkspace.metadata["issues.id"];
  return (
    <Combobox
      title="Issue"
      icon="CircleDot"
      value={typeof issueId === "string" ? { id: issueId, label: issueId } : null}
      search={async ({ query }) => (await searchIssues({ query })).issues}
      onSelect={async ({ item }) => {
        await newWorkspace.setBranch(item.branch);
        await newWorkspace.setMetadata({ "issues.id": item.id });
      }}
    />
  );
}

export default function contribute(client: PluginClientContext) {
  client.addNewWorkspaceItem({ id: "issue", Component: IssueField });
  return () => {};
}
```

`useNewWorkspace()`는 항목이 들어 있는 설정을 반환합니다.

| 필드 또는 명령 | 의미 |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `host`, `project` | 사용자 선택인 `{ id, label }`과 `{ id, name } \| null`입니다. 읽기 전용이며 항목은 호스트나 프로젝트를 바꿀 수 없습니다. |
| `isolation`, `setIsolation` | `"local"` 또는 `"worktree"`입니다. **기존 작업 트리**는 작업 트리 디렉터리의 로컬 작업공간이므로 `"local"`로 읽히며 `setIsolation`은 그대로 둡니다. 작업 트리를 만들 수 없는 프로젝트는 `"local"`로 읽히며 `setIsolation("worktree")`는 reject됩니다. |
| `baseRef`, `setBaseRef` | 새 작업 트리의 시작점입니다. `{ type: "branch", name }`, `{ type: "change-request", number }` 또는 기본값을 알기 전까지 `null`입니다. 브랜치의 `name`은 `refs/remotes/origin/main`처럼 생성에 사용하는 정확한 ref이므로 `setBaseRef(newWorkspace.baseRef)`는 아무것도 바꾸지 않습니다. `setBaseRef`는 기준 선택기가 제공하는 ref 또는 Paseo가 다른 곳과 같은 방식으로 해석하는 단순 브랜치 이름을 받습니다. 새 작업 트리는 이 기준에서 분기하고 브랜치 목록은 **분기**로 전환됩니다. 프로젝트를 선택하지 않은 동안에는 reject됩니다. |
| `branch`, `setBranch` | 새 작업 트리에 만들 브랜치 이름입니다. `null`이면 Paseo가 이름을 선택합니다. 격리가 로컬이거나 기준이 변경 요청인 동안에도 유지되며, 기본 기준이나 선택한 브랜치에서 분기하는 모든 작업 트리의 새 브랜치 이름이 됩니다. 기존 브랜치나 변경 요청을 체크아웃하는 작업 트리에는 적용되지 않습니다. |
| `metadata`, `setMetadata` | 첫 번째 에이전트가 아니라 생성되는 작업공간의 [메타데이터](/docs/plugins/hooks#metadata)입니다. 최상위 키를 대체하며 `null`은 키를 제거합니다. 메타데이터를 지원하지 않는 호스트에서는 "Update the host to use metadata." 오류로 reject됩니다. |

명령은 [작성기 항목](#composer-items) 규칙을 따릅니다. 각 명령은 실행 시점의 화면 상태에 작동하므로
`await newWorkspace.setBranch(name)` 다음에 `newWorkspace.setMetadata(patch)`를 실행하면 둘 다 변경되고,
프로미스는 변경이 적용되면 resolve됩니다. 명령은 마운트 효과를 포함해 구성 요소의 첫 효과부터
작동합니다. payload는 JSON 값입니다.
항목은 하나의 호스트에 있는 하나의 프로젝트에 대해 마운트됩니다. 사용자가 둘 중 하나를 바꾸면 Paseo가
항목을 다시 마운트하고 `branch`와 `metadata`를 지우므로 이전 프로젝트의 상태와 `Combobox` 결과가
이어지지 않습니다. 마운트 효과에서 설정하는 항목은 새 프로젝트에 다시 설정합니다. 사용자가 전환해
포기한 조회의 끝처럼 해당 프로젝트나 호스트를 떠난 뒤 호출된 명령은
"The New workspace screen moved to another project or host; this item belongs to the previous one."
오류로 reject되고 아무것도 바꾸지 않습니다. 새 프로젝트에 마운트된 항목에는 영향이 없습니다.
`host`, `project`, `baseRef`, `metadata`는 고정되어 있습니다. 화면이 작업공간을 만드는 동안에는
잠깁니다. 필드는 비활성화되어 렌더링되고 모든 명령은
"The New workspace screen is locked while the workspace is being created." 오류로 reject됩니다.
프로미스를 반환하는 콜백은 완료될 때까지 제어 항목을 비활성화하며, reject는 오류 토스트로 사용자에게
전달됩니다.

`Combobox`는 코드에서 검색 결과를 가져오는 검색 가능한 목록 필드입니다.

| prop | 의미 |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `value` | `{ id, label, description? } \| null`이며 필드에 표시되는 값입니다. 검색 결과에 없어도 되므로 이전에 선택한 항목을 표시할 수 있습니다. |
| `search` | `({ query }) => Promise<Item[]>`입니다. 목록을 열 때 `""`로 호출되고 사용자가 입력할 때 디바운스되어 다시 호출됩니다. 각 `Item`은 `{ id, label, description? }`와 추가한 필드로 구성됩니다. |
| `onSelect` | `({ item }) => void \| Promise<void>`입니다. `item`은 `search`가 반환한 객체입니다. |

검색 중에는 Paseo가 "Searching…"을, 검색이 reject되면 오류 메시지와 함께 "Search failed"를, 결과가
없으면 빈 상태를 표시합니다. 더 최신 검색이 실행되는 동안 이전 결과를 유지하고 최신 검색으로 대체된
검색은 무시하므로 `search` 자체에서 취소를 처리할 필요가 없습니다. `Combobox`는 다른 제어 항목과 같은
`title`, `icon`, `disabled`를 받으며 작성기 오버플로 시트 안에서도 목록이 있는 행으로 표시됩니다.

[새 작업공간 이슈 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/new-workspace-issues)는
데몬 핸들러에서 고정된 이슈 목록을 검색하고 선택한 항목으로 브랜치와 메타데이터를 설정합니다.

## 작성기 필

작성기 위의 트랙은 Tasks와 Subagents 옆에 필을 표시하고 필이 있든 없든 공간을 유지합니다. 따라서 필을 추가하거나 제거해도 대화 기록이 움직이지 않습니다.

### 선언형 작성기 필 {#declarative-composer-pills}

`client.addComposerPillItem({ id, title, Component })`은 플러그인 호스트에서 표시되는 각 에이전트 탭에 `Component`를 마운트하고 정리 함수를 반환합니다. 필이 반응형 플러그인 상태나 에이전트별 쿼리에서 파생되고 에이전트마다 미리 등록할 필요가 없을 때 사용하세요.

`Component`는 `PluginComposerPillItemProps`를 받습니다.

| 필드 | 의미 |
| ------------------------- | ------------------------------------------------------------------------------------------------- |
| `theme`, `host`, `layout` | `PluginScreenProps`와 동일. |
| `workspaceId`, `agentId` | 탭의 작업공간 및 에이전트 ID. |
| `openScreen(input)` | 이 플러그인의 화면 중 하나를 `{ screenId, params? }`로 엽니다. 알 수 없는 화면 ID는 오류를 일으킵니다. |
| `openPopover(Content)` | 넓은 레이아웃에서는 누른 필 위에 고정하고, 컴팩트 레이아웃에서는 하단 시트로 `Content`를 엽니다. |

`Content`는 `PluginComposerPillPopoverProps`를 받습니다. 이는 `PluginPopoverProps`(`theme`, `host`, `layout`, `close()`, `openScreen(input)`)에 필의 `workspaceId`와 `agentId`를 더한 타입입니다. `ComponentType<PluginPopoverProps>`로 지정한 구성 요소도 계속 작동하며, ID를 읽으려면 `PluginComposerPillPopoverProps`를 사용하세요. 이전 앱은 두 ID를 모두 전달하지 않으므로 `undefined`입니다. 이를 읽는 플러그인을 게시하기 전에 해당 기능이 추가된 릴리스로 앱 최솟값을 올리세요. 매니페스트에 `requirements.app`이 있으면 이를 사용하고, 없으면 `requirements.paseo`를 사용합니다([요구 사항](#requirements) 참조). 이 릴리스는 아직 지정되지 않았습니다. 화면을 열면 팝오버가 닫힙니다. 다른 플러그인 팝오버와 마찬가지로 `Content`는 호스트 스크롤 래퍼나 바깥쪽 패딩이 없는 제한된 원시 캔버스를 받습니다. 패딩을 직접 제공하고, 스크롤 가능한 본문에는 `@getpaseo/plugin/client/ui`의 `ScrollView`를 사용해 데스크톱 팝오버와 모바일 하단 시트에서 같은 레이아웃이 동작하게 하세요.

`@getpaseo/plugin/client/ui`에서 `ComposerPill`을 렌더링하거나, 표시할 것이 없으면 `null`을 반환하세요. `null`을 반환하면 트랙에 빈칸이 남지 않습니다. 항목이 예외를 던지면 아무것도 렌더링하지 않고 나머지 트랙은 계속 작동합니다.

| Prop | 의미 |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `icon` | 필수. 모든 [아이콘](#icons) 형식을 사용할 수 있고 필의 글리프 크기로 그려집니다. |
| `label` | 필수. 필 안에 표시할 텍스트. |
| `title` | 선택 사항. 툴팁과 접근성 레이블이며 기본값은 `label`입니다. |
| `disabled` | 선택 사항. `true`이면 누르지 못하게 합니다. |
| `onPress` | 필수. `() => void \| Promise<void>`. 반환한 프로미스가 대기 중이면 필에 스피너를 표시하고 반복해서 누르지 못하게 하며, reject되면 토스트를 표시합니다. |

```tsx
import type {
  PluginClientContext,
  PluginComposerPillItemProps,
  PluginComposerPillPopoverProps,
} from "@getpaseo/plugin/client";
import { ComposerPill } from "@getpaseo/plugin/client/ui";
import { Text, View } from "react-native";

function ReviewSummary({ theme, workspaceId, agentId }: PluginComposerPillPopoverProps) {
  return (
    <View style={{ padding: 12 }}>
      <Text style={{ color: theme.colors.foreground }}>
        2 checks passing for {agentId} in {workspaceId}
      </Text>
    </View>
  );
}

function ReviewPill({ workspaceId, agentId, openPopover }: PluginComposerPillItemProps) {
  if (!workspaceId || !agentId) return null;
  return (
    <ComposerPill
      icon="Scan"
      label="Review"
      title="Open review summary"
      onPress={() => openPopover(ReviewSummary)}
    />
  );
}

export default function contribute(client: PluginClientContext) {
  return client.addComposerPillItem({
    id: "review",
    title: "Review summary",
    Component: ReviewPill,
  });
}
```

### 명령형 작성기 필 {#imperative-composer-pills}

`client.addComposerPill({ id, workspaceId, agentId, button })`은 [버튼 설명자](#button-descriptor)를 사용하며 `{ update, remove }`를 반환합니다. 특정 에이전트의 작성기 트랙에서 Tasks 및 Subagents 옆을 대상으로 합니다. 작성기 필은 항상 아이콘과 `label`을 표시하며, `label`을 생략하면 `title`을 표시합니다. 메뉴와 팝오버는 모든 레이아웃에서 위쪽 갈매기표를 추가합니다. 해당 표면이 필 위에서 열리기 때문입니다. 동작에는 갈매기표가 없으므로 탭하면 실행되는 필과 무언가를 여는 필을 구분할 수 있습니다.

```tsx
const pill = client.addComposerPill({
  id: "review",
  workspaceId,
  agentId,
  button: {
    title: "Open review",
    icon: "Scan",
    label: "Review",
    behavior: {
      kind: "action",
      onPress() {
        client.workspaceLayout(workspaceId).open({ panelId: "review", params: { agentId } });
      },
    },
  },
});
```

필의 `onPress`는 인수를 받지 않습니다. [`client.composers`](#reach-a-composer-by-reference)로 해당
에이전트의 작성기에 접근하세요.

```tsx
const pill = client.addComposerPill({
  id: "hello",
  workspaceId,
  agentId,
  button: {
    title: "Add HELLO to the composer",
    icon: "Hand",
    label: "Hello",
    behavior: {
      kind: "action",
      async onPress() {
        for (const composer of client.composers({ agentId })) {
          composer.insertText("HELLO");
          await composer.focus();
        }
      },
    },
  },
});
```

에이전트 디렉터리를 따르는 필에는 명시적인 [소유된 목록 구독](/docs/sdk/events#follow-one-agents-status)을 사용하세요.
[로컬 플러그인 예제](https://github.com/getpaseo/paseo/blob/main/plugin-examples/local-plugin/client/main.tsx)는 각 스냅샷에서 등록을 교체하고, 대기 중인 부트스트랩을 포함해 진입점 정리 중에 관찰을 중단합니다.

## 버튼 설명자

다음 계약은 `@getpaseo/plugin/client`에서 내보냅니다.

| 필드 | 필수 | 의미 |
| ---------- | -------- | ----------------------------------------------------------------------- |
| `title` | 예 | 비어 있지 않은 접근성 레이블, 툴팁, 시트 제목입니다. |
| `icon` | 예 | Lucide 이름, `{ svg }` 또는 `ComponentType<PluginButtonIconProps>`입니다. |
| `label` | 아니요 | 비어 있지 않은 표시 텍스트입니다. 배치의 기본값을 사용하려면 생략하세요. |
| `visible` | 아니요 | 기본값은 `true`입니다. false이면 트리거와 레이아웃 공간을 제거합니다. |
| `disabled` | 아니요 | 기본값은 `false`입니다. 버튼을 표시하되 상호 작용을 막습니다. |
| `behavior` | 예 | 아래 세 가지 형태 중 하나입니다. |

```tsx
type PluginButtonBehavior =
  | { kind: "action"; onPress(): void | Promise<void> }
  | { kind: "menu"; items: readonly PluginButtonMenuEntry[] }
  | { kind: "popover"; Content: React.ComponentType<PluginButtonContentProps> };
```

작업은 클라이언트에서 실행됩니다. Paseo는 프로미스가 완료될 때까지 버튼을 사용 중으로 표시하고 반복해서 누르지 못하게 하며 실패를 토스트로 보여줍니다. 실패한 작업은 다시 시도할 수 있습니다. 일반 작업에는 클라이언트의 `paseo`를, 플러그인 전용 백엔드 작업에는 `rpc`를 사용하세요.

메뉴와 팝오버는 넓은 레이아웃에서 고정된 표면으로, 컴팩트 레이아웃에서 하단 시트로 열립니다. 트리거 전체가 표면을 열며 분할 버튼 동작은 없습니다.

### 메뉴 항목

메뉴에는 항목과 구분선이 들어갑니다. 항목 ID는 `"D42"`나 UUID처럼 비어 있지 않고 앞뒤 공백이 없는 문자열이면 되며, 해당 메뉴 안에서 고유해야 합니다.

```tsx
const behavior: PluginButtonBehavior = {
  kind: "menu",
  items: [
    {
      kind: "item",
      id: "refresh",
      title: "Refresh review",
      icon: "RefreshCw",
      behavior: { kind: "action", onPress: refreshReview },
    },
    { kind: "separator", id: "details-divider" },
    {
      kind: "item",
      id: "details",
      title: "Review details",
      behavior: { kind: "popover", Content: ReviewDetails },
    },
  ],
};
```

항목에는 `kind: "item"`, `id`, `title`, `behavior`가 필요합니다. 선택적 `icon`, `visible`, `disabled`는 버튼 규칙을 따릅니다. 구분선에는 `kind: "separator"`와 `id`만 포함됩니다. Paseo는 숨겨진 항목을 필터링한 뒤 앞쪽, 뒤쪽, 연속된 구분선을 제거합니다.

항목은 세 가지 동작을 모두 사용할 수 있습니다. 중첩 메뉴는 넓은 레이아웃에서 플라이아웃으로 열리고 컴팩트 시트에서는 같은 시트 안에서 뒤로 탐색할 수 있는 페이지로 열립니다. 사용자 지정 콘텐츠 페이지는 선택할 때만 열리며 마우스를 올려서는 열리지 않습니다. 작업을 선택하면 메뉴가 닫히고, 다른 페이지를 열면 메뉴가 열린 상태로 유지됩니다.

### 사용자 지정 아이콘과 팝오버 콘텐츠

`PluginButtonIconProps`에는 `theme`, `host`, `layout`, `size`, `color`, 대상 컨텍스트가 포함됩니다. 제공된 크기 안에서 React Native 아이콘이나 표시기를 렌더링하세요. Paseo는 아이콘 슬롯의 경계를 제한하고 모든 포인터 상호 작용을 소유합니다. 아이콘 구성 요소는 플러그인 훅을 사용할 수 있습니다.

`PluginButtonContentProps`에는 `theme`, `host`, `layout`, 대상 컨텍스트, `close()`가 포함됩니다. Paseo는 고정 위치, 경계(데스크톱에서 `minWidth: 280`, `maxWidth: 420`, `maxHeight: 440`; 컴팩트 레이아웃에서 하단 안전 영역을 제외한 최대 시트 높이 80%), 시트 표시를 소유하며 호스트 스크롤 래퍼나 바깥쪽 패딩이 없는 제한된 원시 캔버스를 제공합니다. 패딩을 직접 제공하고, 스크롤 가능한 본문은 `@getpaseo/plugin/client/ui`의 `<ScrollView>` 또는 `<FlatList>`로 감싸세요(`<View style={{ flex: 1, minHeight: 0 }}>` 안에 `Header` + `<ScrollView style={{ flex: 1 }}>` + `Footer`). 그러면 하나의 레이아웃이 데스크톱 팝오버와 모바일 하단 시트에서 동일하게 동작합니다. 콘텐츠는 `usePaseo`, `useRpc`, `useWorkspace`, `useAgent`와 설치본의 React Query 캐시를 사용할 수 있습니다.

대상 컨텍스트는 다음 중 하나입니다.

```ts
{ context: "workspace", workspaceId: string } // Header button
{ context: "agent", workspaceId: string, agentId: string } // Composer pill
```

### 업데이트와 수명 주기

각 등록은 하나의 플러그인 설치본, 배치, 작업공간, 필의 경우 에이전트에 속합니다. `id`는 해당 대상 안에서 플러그인 로컬 값이며, 영문 소문자로 시작하고 소문자, 숫자, 하이픈을 사용합니다. 같은 ID를 서로 다른 대상이나 배치에서 사용할 수 있습니다. 같은 대상에 중복 등록하면 오류가 발생합니다.

`update(patch: Partial<PluginButton>)`는 설명자를 제자리에서 변경해 ID와 순서를 유지합니다. `behavior`를 변경할 때는 완전한 새 동작 객체를 제공하세요. 유효하지 않은 업데이트는 기존 버튼을 변경하지 않고 오류를 발생시킵니다. 자체 모델 또는 클라이언트 API를 구독하고 `update`를 호출해 반응형 변경을 게시하세요. 원래 설명자를 변경해도 UI는 업데이트되지 않습니다.

버튼을 숨기거나 비활성화하면 표면이 닫힙니다. 동작을 업데이트해도 표면이 닫히지만, 이미 열린 팝오버를 `kind: "popover"`와 같은 `Content` 구성 요소 참조로 업데이트하는 경우는 예외입니다. 숨겨도 등록은 유지되므로 다시 표시하면 원래 위치로 돌아갑니다. 이미 진행 중인 작업은 취소하지 않습니다.

`remove()`는 멱등성을 갖습니다. 제거 후 업데이트는 아무 동작도 하지 않습니다. Paseo는 플러그인 설치본이 폐기될 때([호스트와 수명 주기](#hosts-and-lifecycle) 참고) 남아 있는 버튼을 제거합니다. 구독, 타이머, 기타 리소스의 정리 함수는 클라이언트 진입점에서 반환하세요.

## Paseo SDK 사용

표면에서 일반 Paseo 작업을 수행하려면 `usePaseo()`를 사용하세요. 선택한 호스트의 기존 연결을 빌려 쓰므로 클라이언트를 새로 만들지 마세요.

`usePaseo()`는 모든 화면에서 플러그인이 사용하는 하나의 Paseo 클라이언트이며, 설정에서 받는 `client.paseo`와 같습니다. 정리 시 구독한 대상을 해제하세요. 플러그인을 비활성화하거나 다시 불러오거나 제거하거나 호스트 연결이 끊기면 Paseo는 클라이언트를 폐기하고 아직 열려 있는 모든 구독을 종료합니다.

```tsx
import { usePaseo } from "@getpaseo/plugin/client";
import { useEffect, useState } from "react";
import { Text } from "react-native";

function ProjectChanges() {
  const paseo = usePaseo();
  const [changes, setChanges] = useState(0);
  useEffect(() => {
    const observation = paseo.observeEvents(["project.update"]);
    observation.subscribe({ snapshot() {}, update: () => setChanges((count) => count + 1) });
    return () => void observation.release();
  }, [paseo]);
  return <Text>{changes} project changes</Text>;
}
```

```tsx
import { type PluginSurfaceProps, usePaseo } from "@getpaseo/plugin/client";
import { Pressable, Text } from "react-native";

function PullRequestAction({ theme }: PluginSurfaceProps) {
  const paseo = usePaseo();

  async function createReviewWorkspace() {
    const workspace = await paseo.workspaces.create({
      title: "Review PR 42",
      source: {
        kind: "worktree",
        cwd: "/absolute/path/to/repository",
        action: "checkout",
        checkoutSource: { kind: "change_request", forge: "github", number: 42 },
      },
    });
    await workspace.agents.create({
      config: { provider: "codex/gpt-5.5" },
      prompt: "Review PR #42.",
    });
  }

  return (
    <Pressable accessibilityRole="button" onPress={() => void createReviewWorkspace()}>
      <Text style={{ color: theme.colors.foreground }}>Create review workspace</Text>
    </Pressable>
  );
}
```

반환되는 API는 프로젝트, 작업공간, 에이전트, 터미널, 공급자, 데몬 설정을 다룹니다. 메서드는 [SDK API 참조](/docs/sdk/reference)를 확인하세요. Paseo가 연결을 관리하므로 연결 수명 주기 메서드는 의도적으로 제외되어 있습니다.

분류기나 요약기처럼 사용자에게 보이지 않아야 하는 도우미를 실행하려면 기존 작업공간에서 [백그라운드 에이전트](/docs/sdk/agents#run-a-helper-as-a-background-agent)로 생성하세요.

활성 턴을 중단하지 않고 에이전트를 깨우거나 메시지를 보내려면 `paseo.agents.ref(agentId).send(message, { activeTurnBehavior: "queue" })`를 호출하세요. `activeTurnBehavior`가 없으면 플러그인 같은 비에이전트 호출자의 기본값은 `"interrupt"`입니다. 비에이전트 큐를 지원하지 않는 이전 호스트는 에이전트가 유휴 상태여도 `{ activeTurnBehavior: "queue" }`를 호스트 업데이트 오류로 거부합니다.

### 호스트 검색과 다른 호스트 지정

구성된 호스트를 표시하려면 `useHosts()`를 사용하고, 그중 하나에서 SDK 작업을 실행하려면 작업 콜백 안에서 `getPaseoClient(serverId)`를 사용하세요.

```tsx
import { getPaseoClient, useHosts, type PluginSurfaceProps } from "@getpaseo/plugin/client";
import { useMemo, useState, type ReactElement } from "react";
import { Pressable, Text, View } from "react-native";

export function HostAgents({ theme }: Pick<PluginSurfaceProps, "theme">): ReactElement {
  const hosts = useHosts();
  const textStyle = useMemo(() => ({ color: theme.colors.foreground }), [theme]);
  const [result, setResult] = useState("");

  async function listAgents(serverId: string): Promise<void> {
    try {
      const { entries } = await getPaseoClient(serverId).agents.list();
      setResult(`${entries.length} agents`);
    } catch (error) {
      setResult(error instanceof Error ? error.message : String(error));
    }
  }

  const rows = hosts.map((host) => ({
    host,
    onPress() {
      void listAgents(host.serverId);
    },
  }));

  return (
    <View>
      {rows.map(({ host, onPress }) => (
        <Pressable key={host.serverId} accessibilityRole="button" onPress={onPress}>
          <Text style={textStyle}>
            {host.label}: {host.status}
          </Text>
        </Pressable>
      ))}
      <Text style={textStyle}>{result}</Text>
    </View>
  );
}
```

`useHosts(): readonly PluginHostSummary[]`에는 오프라인 호스트도 포함되며 호스트, 레이블 또는 상태가 변경되면 업데이트됩니다.

| 요약 필드 | 타입 또는 값 | 의미 |
| ------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `serverId` | `string` | `getPaseoClient`에 전달할 ID. |
| `label` | `string` | 호스트의 표시 이름. |
| `status` | `"idle"`, `"connecting"`, `"online"`, `"offline"`, `"error"` | 현재 앱 연결 상태. SDK 호출에는 `"online"`이 필요함. |

`getPaseoClient(serverId: string): PaseoApi`는 호스트의 인증된 앱 연결을 빌려 씁니다. 클라이언트 진입점 코드 또는 콜백에서 호출하세요. 소켓을 열지 않으며 대상 데몬에 플러그인이 없어도 됩니다. 현재 연결을 사용하도록 작업을 수행할 때 API를 가져오세요.

| 이벤트 또는 조건 | 결과와 호출자의 조치 |
| ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 알 수 없는 호스트 ID | `Unknown Paseo host: <id>` 오류를 발생시키며 다른 호스트로 대체하지 않음. |
| 호스트가 온라인이 아님 | 보관한 API를 통한 호출을 포함해 `Paseo host is disconnected: <id>` 오류를 발생시킴. 온라인이 되면 다시 시도함. |
| 같은 연결이 다시 연결됨 | 보관한 API를 다시 사용할 수 있으며 관찰이 자동으로 재개됨. |
| 자동 장애 조치를 포함해 연결 설정이 변경되거나 앱이 연결을 전환함 | 이전 API가 해제됨. `getPaseoClient(serverId)`를 다시 호출하고 구독을 다시 생성함. |
| 호스트가 제거됨 | 해당 API가 해제되고 제거된 ID는 알 수 없는 ID가 됨. |
| `client.dispose()` | 해당 API와 관찰을 해제함. 이후 getter 호출은 앱 연결을 통한 새 API를 반환함. 이전 API를 다시 폐기해도 새 API는 계속 사용할 수 있음. |
| 원래 플러그인이 언로드됨 | 다른 호스트를 대상으로 하는 API를 포함해 빌려 온 모든 API와 관찰이 해제됨. 보관한 핸들은 설치 수명보다 오래 유지될 수 없음. |
| 표면의 호스트 선택이 변경됨 | `usePaseo()`는 선택한 호스트를 따름. 명시적으로 가져온 API는 원래 대상을 유지함. |

일반 SDK API를 통해 개별 구독도 해제할 수 있습니다.

플러그인은 신뢰할 수 있는 앱 코드이며 교차 호스트 접근은 의도된 동작입니다. 요약에는 연결 URL이나 자격 증명이 없고, 빌려 온 API는 연결 수명 주기 제어 기능을 제공하지 않습니다. [호스트 에이전트 예제](https://github.com/getpaseo/paseo/tree/main/plugin-examples/hosts)를 참고하세요.

## 플러그인 전용 백엔드 동작 추가

플러그인 RPC는 공급업체 API 읽기, 데몬 로컬 리소스 접근, 자격 증명을 클라이언트에 두지 않도록 처리하는 작업 등 일반 Paseo 작업에 해당하지 않는 경우에만 사용하세요.

Zod로 계약 하나를 정의하고, 하위 프로세스에서 처리한 뒤 표면에서 호출하세요.

`shared/greeting.ts`:

```ts
import { defineRpc } from "@getpaseo/plugin";
import { z } from "zod";

export const greeting = defineRpc({
  name: "greeting.create",
  input: z.object({ name: z.string() }),
  output: z.object({ message: z.string() }),
});
```

`client/greeting.tsx`:

```tsx
import { useRpc } from "@getpaseo/plugin/client";
import { greeting } from "../shared/greeting";

export function GreetingButton() {
  const createGreeting = useRpc(greeting);
  // Call createGreeting({ name: "Ada" }) from an event or query.
  return null;
}
```

`server/greeting.ts`:

```ts
import type { RpcInput } from "@getpaseo/plugin";
import { greeting } from "../shared/greeting";

export function createGreeting({ name }: RpcInput<typeof greeting>) {
  return { message: `Hello, ${name}` };
}
```

`index.client.tsx`:

```ts
import type { PluginClientContext } from "@getpaseo/plugin/client";
import { GreetingButton } from "./client/greeting";

export default function contribute(client: PluginClientContext) {
  client.addScreen({ id: "main", title: "Greeting", Component: GreetingButton });
  return () => {};
}
```

`index.server.ts`:

```ts
import type { PluginServerContext } from "@getpaseo/plugin/server";
import { createGreeting } from "./server/greeting";
import { greeting } from "./shared/greeting";

export default function contribute(server: PluginServerContext) {
  server.handle(greeting, createGreeting);
  return () => {};
}
```

입력은 플러그인 프로세스에서 한 번, 출력은 클라이언트에서 한 번 파싱됩니다. 클라이언트에서 입력 스키마의 입력값을 보내고 핸들러에서 출력 스키마의 입력값을 반환하세요. 스키마 변환은 수신 측에서 실행됩니다. RPC 이름은 소문자로 시작하며 소문자, 숫자, 점, 하이픈 또는 밑줄로 구성됩니다. `useRpc()`는 타입이 지정된 비동기 함수를 반환합니다. 요청 상태, 캐싱, 변경 작업에는 TanStack Query를 사용하세요.

백엔드 핸들러는 동일한 `PaseoApi`를 `{ paseo }` 형태로 전달받습니다. 이 연결은 하위 프로세스에 속하며 플러그인이 중지되면 닫힙니다. 플러그인 코드가 구독하기 전에는 타임라인이나 카탈로그 이벤트를 구독하지 않습니다. 정리와 타임라인 교체는 [SDK 이벤트 계약](/docs/sdk/events)을 따르세요. 백엔드 코드는 Node API와 플러그인 디렉토리에 설치된 종속성을 사용할 수 있습니다.

## 데몬에서 이벤트 스트리밍하기 {#subscriptions}

구독은 클라이언트 하나가 수신하는 동안 데몬 핸들러를 실행하고 해당 클라이언트에 타입이 지정된 이벤트를 보냅니다. 감시기, tail, 실시간 미디어에는 구독을 사용하고, 단일 응답에는 플러그인 RPC를 사용하세요.

`shared/`에 계약을 정의합니다.

```ts
// shared/diff.ts
import { defineSubscription } from "@getpaseo/plugin";
import { z } from "zod";

export const diffWatch = defineSubscription({
  name: "diff.watch",
  input: z.object({ cwd: z.string(), from: z.string() }),
  event: z.object({ type: z.literal("changes"), files: z.array(z.string()) }),
});
```

`index.server.ts`에서 처리하세요. 핸들러는 `paseo`와 함께 `push`와 중단 `signal`을 받으며 정리 함수를 반환할 수 있습니다.

```ts
server.handle(diffWatch, ({ cwd, from }, { push }) => {
  const watcher = watchChanges(cwd, from, (files) => void push({ type: "changes", files }));
  return () => watcher.close();
});
```

표면에서 `useSubscription(contract, input, onEvent)`로 구독하세요.

```tsx
const [files, setFiles] = useState<string[]>([]);
const subscription = useSubscription(diffWatch, { cwd, from: "HEAD" }, (event) => {
  setFiles(event.files);
});
if (subscription.status === "error") return <Text>{subscription.error.message}</Text>;
```

React 밖에서는 `client.subscribe`에 같은 인수와 옵션을 추가로 전달하면 해제 함수를 반환합니다.

```ts
const stop = client.subscribe(diffWatch, { cwd, from: "HEAD" }, onChanges, { signal });
await stop.ready; // the daemon accepted the subscription
stop(); // or await stop.release()
```

RPC와 구독은 하나의 이름 공간을 공유합니다. 두 가지에 같은 이름을 등록하면 플러그인 로드가 실패합니다.

### 핸들러 수명 주기

| 핸들러가... | 결과 |
| --------------------------------------------- | ------------------------------------------------------------ |
| 동기적으로 예외를 던지거나 입력이 잘못된 경우 | 구독 호출이 오류로 실패하며 이벤트는 전송되지 않습니다. |
| 아무것도 반환하지 않는 경우 | 클라이언트가 해제할 때까지 구독이 열려 있습니다. |
| 정리 함수를 반환하는 경우 | `signal`이 중단될 때까지 구독을 열어 두고 정리 함수를 한 번 실행합니다. |
| 정리 함수로 resolve되는 Promise를 반환하는 경우 | `signal`이 중단될 때까지 구독을 열어 두고 정리 함수를 한 번 실행합니다. 설정 중 이미 `signal`이 중단되었다면 즉시 실행합니다. |
| `undefined`로 resolve되는 Promise를 반환하는 경우 | 구독이 닫힙니다. |
| 거부되는 promise를 반환하는 경우 | 오류와 함께 구독이 닫힙니다. |

`undefined`를 반환하는 `async` 핸들러는 resolve될 때 구독을 닫습니다. 비동기 설정을 수행하고 구독을 계속 열어 두어야 하는 핸들러는 `undefined` 대신 정리 함수를 반환해야 합니다. 정리는 최대 한 번 실행되며 정리에서 발생하거나 reject된 오류는 플러그인 프로세스를 종료하지 않고 기록됩니다.

`signal`은 클라이언트가 구독을 해제하거나, 훅을 언마운트하거나, 입력을 변경하거나, 연결을 끊거나, 플러그인이 중지될 때 중단됩니다. 중단 후의 푸시는 폐기됩니다. `push`는 계약에 따라 이벤트를 검증하고 이벤트가 플러그인 프로세스를 벗어나면 해결됩니다. 생성자의 속도를 조절하려면 루프 안에서 await하세요.

각 구독자는 자신만의 핸들러를 실행합니다. Paseo는 하나의 핸들러를 여러 클라이언트가 공유하게 하지 않고 누락된 이벤트를 다시 재생하지도 않습니다. 다시 연결하거나 플러그인을 다시 로드하면 마운트된 표면이 다시 구독하고 핸들러는 처음부터 시작합니다. 여러 구독자에게 비용이 큰 감시기가 필요하면 플러그인 내부에서 공유하세요.

`useSubscription`은 `status`에 대한 다음 공용체를 반환합니다.

| 상태 | 의미 |
| ------------ | ---------------------------------------------------------------------------------------------- |
| `connecting` | 전송했지만 데몬이 아직 수락하지 않았습니다. |
| `live` | 핸들러가 실행 중입니다. 이벤트는 `onEvent`를 통해 도착합니다. |
| `closed` | 핸들러가 완료되었습니다. |
| `error` | 구독 실패, 핸들러 실패, 이벤트 계약 실패 또는 플러그인 중지가 발생했습니다. |

훅은 `input`이 얕은 동등성 비교에 따라 변경될 때 다시 구독합니다. `onEvent`는 항상 가장 최신 렌더링의 콜백이므로 인라인 함수는 다시 구독하지 않습니다. `client.subscribe`는 `{ signal, onClosed }`를 받고, `onClosed`는 `{ error? }`를 받습니다.

### 바이트

최상위 `Uint8Array`는 JSON이나 base64 없이 바이너리로 전송됩니다. 나머지는 모두 JSON입니다. 이 규칙은 구독 이벤트, RPC 출력, RPC 입력에 적용됩니다. Node `Buffer`는 `Uint8Array`입니다.

```ts
export const thumbnail = defineRpc({
  name: "thumbnail.render",
  input: z.object({ path: z.string(), width: z.number() }),
  output: z.instanceof(Uint8Array),
});

// index.server.ts
server.handle(thumbnail, ({ path, width }) => renderPng(path, width));

// client
const renderThumbnail = useRpc(thumbnail);
const png = await renderThumbnail({ path, width }); // Uint8Array
```

바이트는 `z.instanceof(Uint8Array)`로 선언하세요. 이벤트는 푸시별로 바이트 또는 JSON이 될 수 있습니다. 공용체로 선언하고 `event instanceof Uint8Array`로 분기하세요. 객체 안에 중첩된 `Uint8Array`는 송신 측에서 규칙을 명시하는 오류로 검증에 실패합니다. 바이트는 독립된 이벤트나 RPC 값으로 보내고 메타데이터는 별도의 JSON 이벤트로 보내세요.

이벤트 또는 RPC 값 하나는 100 MiB에서 프레이밍용 65 KiB를 뺀 크기까지 전송할 수 있습니다. 큰 페이로드는 수백 KiB의 청크로 나누어 푸시하세요. 각 `push`는 이전 청크가 플러그인 프로세스를 벗어날 때까지 기다립니다. 휴대폰 업로드의 한도는 더 낮습니다. Android는 한 번의 전송이 16 MiB를 넘으면 연결을 끊으므로 더 큰 업로드는 여러 RPC로 나누세요.

### 하나의 구독에 여러 스트림 담기

페이로드별로 앞에 헤더 바이트를 붙여 스트림을 멀티플렉싱하세요. 레이아웃을 `shared/`에 두면 핸들러와 표면이 이름 있는 함수를 호출합니다.

```ts
// shared/media-frames.ts
export const MediaOpcode = { Video: 0x01, Audio: 0x02 } as const;

export function encodeMediaFrame(opcode: number, payload: Uint8Array): Uint8Array {
  const bytes = new Uint8Array(1 + payload.byteLength);
  bytes[0] = opcode;
  bytes.set(payload, 1);
  return bytes;
}

export function decodeMediaFrame(bytes: Uint8Array) {
  return { opcode: bytes[0], payload: bytes.subarray(1) }; // a view, not a copy
}

export const mediaStream = defineSubscription({
  name: "media.stream",
  input: z.object({ source: z.string() }),
  event: z.instanceof(Uint8Array),
});
```

```ts
useSubscription(mediaStream, { source }, (bytes) => {
  const frame = decodeMediaFrame(bytes);
  if (frame.opcode === MediaOpcode.Audio) audio.enqueue(frame.payload);
  else video.draw(frame.payload);
});
```

하나의 구독에서 발생한 JSON과 바이너리 이벤트는 모두 푸시 순서로 도착합니다. `plugin-examples/media-stream`은 영상과 오디오를 이 방식으로 스트리밍하고 `Uint8Array` 입력을 받는 RPC를 통해 프레임을 다시 업로드합니다. `plugin-examples/diff-watch`는 작업 트리를 감시합니다.

### 이전 호스트

구독과 바이너리 RPC 값을 사용하려면 이 기능을 알리는 호스트가 필요합니다. 이전 호스트에서는 `useSubscription`이 호스트를 업데이트하라는 `error`를 보고하고, `client.subscribe`는 같은 메시지로 `ready`를 거부하며, `Uint8Array` 입력 또는 출력을 사용하는 RPC는 실패합니다. 구독을 제공하는 릴리스로 플러그인의 `requirements.paseo`를 올리세요.

## 백엔드 출력 디버깅

백엔드 기여는 일반 Node 로깅으로 stdout과 stderr에 출력할 수 있습니다.

```ts
console.log("Refreshing issues");
console.error("Issue refresh failed", error);
```

Paseo는 플러그인의 로드 시작, 준비 완료, 중지 시작, 중지 완료 시 `[paseo]` 항목을 추가합니다. 플러그인 하위 프로세스가 시작되기 전에 발생한 실패를 포함해 컴파일 및 로드 실패를 stderr 항목으로 기록합니다. 또한 초기화, RPC 핸들러, 정리, 프로세스 실패 중에 발생한 출력도 수집합니다. 프로토콜 트래픽은 별도의 채널을 사용하므로 `console.log()`가 플러그인 RPC를 손상시킬 수 없습니다.

플러그인의 **Settings → Plugins → Logs**를 열거나 데몬 CLI에서 동일한 최근 로그를 확인하세요.

```bash
paseo plugin logs my-plugin
paseo plugin logs my-plugin --json
paseo --host <url> plugin logs my-plugin
```

이 명령은 실시간 출력을 계속 따라가지 않고 스냅샷을 반환합니다. 더 최신 항목을 보려면 설정 화면을 새로 고치거나 명령을 다시 실행하세요. 각 항목에는 타임스탬프, stdout 또는 stderr 스트림, 순서, 메시지가 포함됩니다.

Paseo는 플러그인별로 최대 500개 항목, 256 KiB를 메모리에 보관합니다. 개별 행은 16 KiB로 제한됩니다. 다시 로드, 비활성화, 컴파일 실패, 초기화 실패, 프로세스 실패가 발생해도 최근 로그는 유지됩니다. 플러그인을 제거하면 로그가 지워지며, 데몬을 다시 시작하면 새로 기록을 시작합니다. 구조화된 사본은 `$PASEO_HOME/daemon.log`의 데몬 로그에도 기록됩니다.

데몬 측 출력만 수집합니다. 클라이언트 표면의 로그는 앱 런타임에 남습니다. 자격 증명, 액세스 토큰 또는 다른 비밀 정보를 로그에 기록하지 마세요. 연결된 사용자가 보관된 최근 로그를 읽을 수 있으며, 데몬 로그에도 해당 내용이 영구 저장됩니다.

## 작성기 첨부 소스 추가

첨부 소스는 외부 리소스를 검색하고 에이전트 프롬프트에 사용할 안정적인 텍스트 스냅샷을 반환합니다. 자격 증명과 공급업체 호출은 백엔드 핸들러에 두세요.

`shared/issues.ts`:

```ts
import { defineAttachmentSource, defineRpc } from "@getpaseo/plugin";
import { z } from "zod";

export const searchIssues = defineRpc({
  name: "issues.search",
  input: z.object({ query: z.string() }),
  output: z.object({
    items: z.array(
      z.object({
        id: z.string(),
        identifier: z.string(),
        title: z.string(),
        subtitle: z.string().optional(),
        url: z.string().url(),
        text: z.string(),
        resourceType: z.string(),
      }),
    ),
  }),
});

export const issues = defineAttachmentSource({
  id: "issues",
  title: "Acme issue",
  icon: "CircleDot",
  pickerTitle: "Attach Acme issue",
  searchPlaceholder: "Search by identifier or title",
  search: searchIssues,
});
```

`server/issues.ts`:

```ts
import type { RpcInput } from "@getpaseo/plugin";
import { searchIssues } from "../shared/issues";

export function search({ query }: RpcInput<typeof searchIssues>) {
  return searchAcmeIssues(query);
}
```

`index.client.tsx`:

```ts
import type { PluginClientContext } from "@getpaseo/plugin/client";
import { issues } from "./shared/issues";

export default function contribute(client: PluginClientContext) {
  client.addAttachmentSource(issues);
  return () => {};
}
```

`index.server.ts`:

```ts
import type { PluginServerContext } from "@getpaseo/plugin/server";
import { search } from "./server/issues";
import { searchIssues } from "./shared/issues";

export default function contribute(server: PluginServerContext) {
  server.handle(searchIssues, search);
  return () => {};
}
```

Paseo는 작성기 메뉴, 검색 선택기, 선택된 필, 초안 상태, 제출을 관리합니다. `text` 값은 에이전트에 전송되는 전체 스냅샷입니다. `icon`은 Lucide 이름 또는 `{ svg }`입니다. [아이콘](#icons)을 참조하세요.

## 호스트와 수명 주기

플러그인은 데몬별로 설치됩니다. 연결된 여러 호스트에 같은 기여가 있으면 Paseo는 사이드바 항목 하나를 표시하고 호스트 선택기를 추가합니다. 선택한 호스트가 번들, Paseo API, RPC 전송, 쿼리 캐시를 제공합니다. 선택한 호스트가 오프라인이어도 호출이 다른 호스트로 넘어가지 않습니다.

첨부 소스의 범위는 각 작성기의 호스트로 제한됩니다.

연결이 끊겨도 클라이언트 플러그인 등록, 마운트된 화면, 로컬 상태 및 쿼리 캐시는 유지됩니다. 기존 `DaemonClient` 객체로 다시 연결하면 변경되지 않은 설치본을 유지하고 설정을 새로 고칩니다. 다른 데몬 상태를 새로 고치려면 SDK 관찰 스냅숏을 사용하세요. 변경되지 않은 설치본에는 설정이 다시 실행되지 않습니다. 데몬 호출은 여전히 연결 상태에 따라 달라집니다.

연결을 전환하면(예: 직접 연결에서 릴레이로) 현재는 `DaemonClient` 객체를 교체하고 클라이언트 플러그인을 다시 설치합니다. 다시 로드, 변경된 번들 또는 요구 사항, 비활성화, 플러그인 제거 및 호스트 제거도 영향을 받는 설치본을 폐기하고 쿼리 상태를 지웁니다. 교체 설치본의 평가가 실패하면 해당 기여를 사용할 수 없습니다.

작업공간 패널과 Command Center 항목의 범위는 활성 호스트와 정확히 일치하는 캐시된 컨텍스트로 제한됩니다. 이미 복원된 패널 탭은 해당 기여가 다시 제공되거나 사용자가 닫을 때까지 사용 불가 상태로 남습니다. 패널 렌더링 실패는 플러그인 오류 경계 안에서 처리됩니다.

다시 로드는 실행 중인 설치나 준비 명령과 같은 데몬의 다른 플러그인 작업 뒤에서 대기하며, 플러그인이
다시 실행되거나 실패하면 데몬이 응답합니다. 어떤 상태 조회도 다시 로드의 결과를 나타내지 않습니다.
다시 로드가 대기 중일 때는 `plugin ls`, 설정, 로그에 플러그인의 이전 상태가 표시되며, 데몬이 플러그인을
중지하고 시작하는 동안 상태를 조회하면 시작이 완료될 때까지 플러그인이 런타임 카탈로그에 없으므로
`failed`가 보고됩니다.

## 플러그인 소스

다음 소스 식별자 중 하나를 **설정 → 플러그인**에 붙여 넣거나 `paseo plugin install`에
전달하세요. `paseo plugin add <source>`와 `paseo plugin install <source>`는 서로 별칭입니다.
CLI는 상대 디렉터리 경로를 현재 작업 디렉터리에서 해석하고 `~`를 로컬 홈 디렉터리로 확장하며,
`:plugin/path` 접미사가 있으면 그대로 보존합니다. `--host`를 사용할 때는 데몬 호스트에 존재하는 절대
경로를 사용하세요. 플러그인 파일은 데몬 호스트에서 읽으며 CLI가 업로드하지 않습니다. 설정에 입력한 경로는
데몬의 작업 디렉터리를 기준으로 해석되고 `~`는 데몬의 홈 디렉터리로 확장됩니다.

| 소스 | 허용되는 형식 | 예시 |
| -------------------------- | -------------------------------------------------------------------------- | --------------------------------------------- |
| 플러그인 레지스트리 | `owner/slug` 또는 `host/owner/slug` | `acme/review` |
| 호스트 디렉터리 | 데몬 호스트의 절대 또는 상대 경로 | `/srv/paseo/plugins/review` |
| GitHub 저장소 | `git:owner/repository` 또는 `github:owner/repository` | `github:acme/paseo-review` |
| Git 저장소 | `git:<URL or SCP source>`; URL 및 SCP 소스에서는 접두사 생략 가능 | `git:https://git.example.com/acme/review.git` |
| npm 패키지 | `npm:<name>[@<version, tag, or range>]`; `npm:` 생략 가능 | `npm:@acme/paseo-review@^1.2.0` |
| 소스 루트 아래의 플러그인 | 디렉터리, Git 또는 npm 소스에 `:relative/plugin/path` 추가 | `github:acme/monorepo:plugins/review` |

Git URL에는 `https://`, `http://`, `ssh://`, `git://`, `file://`를 사용합니다. SCP 소스에는
`user@host:path`를 사용합니다. `file://`는 디렉터리 설치가 아니라 Git 가져오기를 선택합니다.

npm 이름은 소문자로 된 범위 없는 `name` 또는 범위가 있는 `@scope/name`입니다. 각 구성 요소는
문자나 숫자로 시작하며 이후에는 문자, 숫자, `.`, `_`, `-`를 포함할 수 있습니다. 패키지 이름 뒤의
선택적 `@`는 정확한 버전, 배포 태그 또는 npm semver 범위를 도입합니다. 생략하면 `latest`입니다.
공백이나 비교 연산자가 포함된 셸 인수는 따옴표로 묶으세요. npm 별칭, tarball URL, npm의 `file:`
명세는 플러그인 소스 식별자가 아닙니다. 해당 위치에는 디렉터리 또는 Git 소스를 사용하세요. 선택자와
하위 디렉터리를 모두 지정하는 범위 없는 패키지(`npm:review@1.2.0:nested`)에는 `npm:` 접두사를
사용하세요. 접두사가 없으면 `user@host:path`는 SCP Git 소스입니다. 패키지 레지스트리가 선택한 버전,
태그 또는 범위를 검증합니다.

Paseo는 다음 순서로 식별자를 해석합니다.

1. 접두사 없는 `owner/slug`는 레지스트리 ID입니다. 로컬 디렉터리 소스는 `.` 또는 `..`이거나 `./`,
   `../`, `.\`, `..\`, `/`, `~`, Windows 드라이브(`C:\` 또는 `C:/`), UNC(`\\server\share`) 접두사로
   시작합니다.
2. 그 외에는 하위 디렉터리 접미사를 해석하기 전에 `npm:`, `github:`, `git:`를 인식합니다.
   `git://`는 Git URL 스킴입니다. 명시적 접두사는 해당 유형의 가져오기를 선택합니다.
3. 마지막 `:relative/plugin/path`는 접미사에 비어 있거나 `.` 또는 `..`인 세그먼트가 없을 때만
   인식합니다. `.` 하나는 소스 루트를 선택합니다. `/`와 `\`는 모두 접미사 세그먼트를 구분하며,
   호스트 간에는 `/`를 사용하세요. URL 포트와 SCP 소스의 구분자는 소스에 그대로 남습니다. 이 규칙을
   만족하지 않는 접미사는 식별자의 일부로 유지됩니다.
4. 접두사 없는 `owner/slug`는 기본 플러그인 레지스트리를 통해, `host/owner/slug`는 해당 레지스트리
   호스트를 통해 해석합니다. Git URL과 SCP 소스는 Git으로 해석합니다. `github:`는
   `owner/repository` 단축 표기만 허용하며, `git:`는 URL 및 SCP 소스와 함께 이 단축 표기도 허용합니다.
5. 나머지 npm 패키지 이름과 선택적 선택자는 호스트 레지스트리를 통해 해석합니다. 그 밖의 값은
   거부합니다.

기본 레지스트리는 `https://plugins.paseo.sh`입니다. [게시된 플러그인](https://paseo.sh/plugins)을
찾아보고 `paseo plugin add owner/slug`로 설치하세요. 레지스트리 레코드가 리비전과 플러그인 경로를
소유합니다. 명시적 GitHub 단축 표기에는 `git:owner/repository`를 사용하거나 전체 Git URL을 사용하세요.
자체 호스팅 기본 URL을 사용하려면 경로 접두사를 포함해 `PASEO_PLUGIN_REGISTRY`를 설정하세요. 비공개
레지스트리 자격 증명은 데몬 구성의
`pluginRegistries: { "host": { "authorization": "Bearer token" } }`을 사용합니다. 이 시작 설정을
변경한 뒤 데몬을 다시 시작하세요. 자격 증명은 해당 레지스트리에만 전송되며 아티팩트 호스트나 리디렉션에는
절대 전송되지 않습니다. 설치된 플러그인은 기본값이 변경되어도 기록된 소스와 레지스트리 URL을 유지합니다.

디렉터리 조회는 데몬 호스트에서 수행됩니다. 앱은 `paseo-plugin.json`의 ID를 사용하고, CLI에서는
`--id <runtime-id>`로 이를 재정의할 수 있습니다. 기존 설치 ID를 지정하면 활성화 상태나 파일을
변경하지 않고 거부합니다.

```bash
paseo plugin install /srv/paseo/plugins/review
paseo plugin install github:acme/paseo-review
paseo plugin install git:https://git.example.com:8443/acme/monorepo.git:plugins/review --ref main
paseo plugin install git@git.example.com:acme/review.git
paseo plugin install file:///srv/repos/monorepo:plugins/review
paseo plugin install npm:paseo-review@1.2.0
paseo plugin install npm:@acme/paseo-review@next
paseo plugin install 'npm:@acme/paseo-review@>=1.2.0 <2.0.0' --id review-staging
paseo plugin install npm:@acme/plugins@^1.2.0:plugins/review
```

`--ref`는 Git에만 적용되며 이 설치에 사용할 브랜치, 태그 또는 커밋을 받습니다. 생략하면 원격의 기본
HEAD를 설치합니다. 설치 선택자는 이후 업데이트를 제한하지 않습니다. 기존
`--path relative/plugin/path` 옵션은 npm을 포함해 하위 디렉터리 접미사와 같은 의미입니다.

### npm 설치와 게시

**데몬 호스트**에 npm과 함께 Node.js를 설치하고 데몬의 `PATH`에서 `npm`을 사용할 수 있게 하세요.
데몬은 범위별 레지스트리를 포함해 해당 호스트의 npm 사용자/전역 구성과 환경을 레지스트리 선택 및
인증에 사용합니다. 클라이언트는 패키지를 다운로드하거나 npm을 실행하지 않습니다. 설치된 플러그인을
로드하거나 활성화하거나 다시 로드할 때는 npm이 필요하지 않습니다.

데몬은 각 후보와 그 프로덕션 종속성을 격리된 디렉터리에 설치합니다. 활성화할 때 전체 종속성 트리와
`package-lock.json`을 유지합니다. 설치된 패키지와 잠금 파일이 현재 버전과 아티팩트 무결성을
제공합니다. 버전, 태그 또는 범위는 이 설치에서만 사용할 콘텐츠를 선택합니다.

설치된 잠금 파일은 이 설치에서 결정된 내용을 기록합니다. 런타임 종속성이 있는 npm 플러그인을 제출하는
작성자는 [게시용 잠금 파일](/docs/plugins/publishing#2-lock-installed-dependencies)도 패키지에 포함해야 합니다.
패키지 내용, 준비 작업, 제출 방법은 [플러그인 게시하기](/docs/plugins/publishing)를 참조하세요.

다운로드, 종속성 설치, 매니페스트 검사, 준비 명령, 컴파일 또는 활성화에 실패하면 후보를 폐기합니다.
다른 설치된 플러그인은 계속 실행됩니다. npm 플러그인을 제거하면 관리되는 파일이 삭제되고, 디렉터리
플러그인을 제거해도 소스 디렉터리는 유지됩니다.

## CLI 참조

```bash
paseo plugin init /absolute/path/to/plugin
paseo plugin init /absolute/path/to/plugin --server-only
paseo plugin install /absolute/path/to/plugin
paseo plugin install /absolute/path/to/plugin --id another-runtime-id
paseo plugin add owner/slug
paseo plugin add git:owner/repository
paseo plugin add https://git.example.com/owner/repository.git --ref main
paseo plugin add git:owner/monorepo:plugins/review
paseo plugin ls [id]
paseo plugin update <id>
paseo plugin update --all --check
paseo plugin update --all --yes
paseo plugin update my-plugin --version 1.2.0
paseo plugin update my-plugin --ref v2
paseo plugin reload my-plugin
paseo plugin logs my-plugin
paseo plugin disable my-plugin
paseo plugin enable my-plugin
paseo plugin require my-plugin
paseo plugin unrequire my-plugin
paseo plugin unrequire my-plugin --offline
paseo plugin remove my-plugin
```

`ls`와 설정은 원격에 연결하지 않고 소스 식별 정보와 현재 설치된 리비전을 보여줍니다. 식별 정보에는
선택한 하위 디렉터리가 포함되고 설치 선택자는 제외됩니다.

`update <id>`는 업데이트를 확인하고 현재 및 제안된 리비전과 가능한 검토 링크를 보여준 뒤 승인을
요청합니다. 거부하면 설치된 콘텐츠는 변경되지 않습니다.

- npm은 패키지의 `latest` 버전을 확인합니다. 더 최신 버전만 제안하며, 설치된 버전이 latest보다
  새 버전이면 그대로 유지됩니다. 호스트의 npm 레지스트리/인증 구성이 해석을 제어합니다.
- Git은 설치할 때 선택한 브랜치, 태그 또는 커밋과 관계없이 원격의 현재 기본 HEAD를 확인합니다.
- 디렉터리 플러그인은 건너뜁니다. 디렉터리를 편집한 뒤 `reload`를 사용하세요.

`--check`는 명시적 대상이나 `--yes`와 함께 사용해도 미리 보기만 합니다. `--yes`는 질문을
건너뜁니다. `--all`은 설정된 각 플러그인을 확인하고 독립적인 결과를 보고하므로 하나가 실패해도 다른
플러그인의 처리를 중단하지 않습니다. 두 플래그 모두 일반적인 npm 다운그레이드를 허용하지 않습니다.

`--version <version|tag|range>` 또는 `--ref <branch|tag|commit>`은 일치하는 플러그인 하나의
업데이트 콘텐츠를 선택하고 추가 질문 없이 적용합니다. 명시적 npm 버전은 더 오래된 버전일 수 있습니다.
다음 일반 업데이트에서는 latest를 다시 확인합니다. 명시적 대상은 `--all`과 함께 사용할 수 없습니다.
JSON 및 비대화형 일반 업데이트에는 `--yes`가 필요합니다.

승인하면 검토한 정확한 커밋 또는 npm 아티팩트를 가져옵니다. 이를 사용할 수 없거나 검토 중 설치된
플러그인이 변경되면 업데이트가 실패하고 다시 확인하라고 안내합니다. 준비 또는 활성화 실패 시 이전
설치본을 유지합니다. 앱에서 수동으로 업데이트를 검토하는 기능은 아직 제공되지 않습니다.

대상이 CLI의 기본 데몬이 아니라면 관리 명령 앞에 `--host <url>`을 넣으세요. `remove`는 디렉터리
소스를 삭제하지 않으며 Git 및 npm 소스의 관리되는 파일을 삭제합니다. 설치 시 지정하는 `--id`는
런타임 ID이며, 같은 디렉터리나 저장소를 여러 번 설치할 수 있게 합니다.

> **추가하는 모든 플러그인을 신뢰할 수 있어야 합니다.** `paseo plugin add`와 `paseo plugin install`은 “이 코드베이스를 신뢰한다”는 뜻입니다. 서버 코드와 준비 명령은 데몬 호스트에서 데몬 사용자의 접근 권한으로 샌드박스 없이 실행되며, 클라이언트 기여는 Paseo 내부에서 실행됩니다. 종속성과 향후 업데이트도 이 판단에 포함됩니다. 전역 `--host` 옵션을 사용하면 명령은 원격 데몬 호스트에서 실행됩니다.

대부분의 플러그인은 `build`를 생략해야 합니다. 준비 중인 체크아웃에서 Paseo가 제공하지 않는 종속성을 설치하거나, 소스 또는 자산을 생성하거나, 다른 필수 준비 단계를 수행해야 할 때만 사용하세요.

```json
{
  "id": "review",
  "requirements": { "paseo": ">=0.8.0" },
  "build": [["npm", "ci", "--omit=dev"]]
}
```

`build`는 비어 있지 않은 argv 배열의 목록입니다. Paseo는 정확한 커밋과 매니페스트를 확인한 뒤 준비 중인 플러그인 디렉토리에서 셸 없이 각 실행 파일을 직접 실행합니다. 잠금 파일에서 패키지 관리자나 명령을 추론하지 않습니다. 설치와 업데이트 모두 검증, 컴파일, 활성화 또는 교체 전에 `build`를 실행합니다. 명령이 실패하면 출력을 보고하고 후보 버전을 폐기하며, 설치되어 실행 중인 버전은 그대로 유지합니다. 데몬 로그에는 각 명령과 출력이 기록됩니다. 전역 `--host` 옵션을 사용하면 해당 데몬 호스트에서 실행됩니다.

설치하거나 다시 로드하기 전에 `npm run typecheck`를 실행하세요. 플러그인 소스 항목은 CLI 또는
설정에서 관리하세요. 설치 구문은 [플러그인 소스](#plugin-sources)를 참조하세요.

데몬 전체에 적용되는 **Enable plugins** 스위치는 **Settings → Plugins**에 있습니다. 이 스위치와 플러그인 자체의 활성화 상태가 모두 켜지기 전까지 설정된 플러그인은 `disabled` 상태로 유지됩니다.

이 스위치는 `config.json`의 루트 `pluginsEnabled` 필드입니다. 변경한 뒤 `paseo reload --json`을 실행하세요. 활성화하면 자체 `enabled` 값이 `false`가 아닌 모든 설정된 플러그인이 시작되며, 비활성화하면 모든 플러그인이 정리됩니다. 데몬을 다시 시작할 필요는 없습니다. 플러그인 소스 항목을 수동으로 수정한 내용은 다시 로드되지 않으므로, 해당 변경에는 플러그인 수명 주기 명령을 사용하세요.

## 필수 플러그인

실행 래퍼 샌드박스 플러그인처럼 데몬이 없이는 실행되어서는 안 되는 설치·실행 중 플러그인을 필수로 표시하세요. **설정 → 플러그인**에서 플러그인의 점 3개 메뉴를 열고 **필수**를 전환하거나, `paseo plugin require <id>`를 실행하거나, `config.json`의 `plugins` 아래에 있는 해당 항목에 `"required": true`를 추가하세요.

- **시작**: `pluginsEnabled`가 `true`가 아니거나 활성화된 필수 플러그인이 컴파일, 로드, 초기화에 실패하면 데몬이 시작을 거부합니다. 스케줄은 플러그인이 시작된 뒤 디스패치됩니다.
- **런타임**: 실행 중인 필수 플러그인이 예기치 않게 종료되면 데몬은 열린 에이전트와 터미널을 닫고, 다시 시작하지 않은 채 0이 아닌 종료 코드로 중지됩니다.
- **다시 로드 및 업데이트**: 필수 플러그인을 다시 로드할 때 실행 중인 프로세스를 중지하기 전에 디스크의 소스를 컴파일하고 검증합니다. 기존 프로세스가 중지된 후에도 새 프로세스가 시작되지 않으면 데몬이 중지되어 안전하게 차단됩니다.
- **의도적 변경**: 필수 플러그인을 비활성화하거나 제거하면 `required` 플래그가 해제되고 데몬을 중지하지 않은 채 플러그인이 정상적으로 중지됩니다. 활성화된 플러그인 중 필수 플러그인이 있으면 `pluginsEnabled`를 끌 수 없습니다.
- **오프라인 복구**: 필수 플러그인 때문에 데몬이 시작되지 않으면 플러그인을 수정하거나, 데몬을 다시 시작하기 전에 `paseo plugin unrequire <id> --offline`을 실행하세요(또는 `config.json`에서 `"required": true`를 제거하세요).

## 로드 실패

`paseo plugin ls`로 현재 상태와 오류를 확인하세요.

| 증상 | 확인 사항 |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `This plugin was made for an older version of Paseo` | 디렉토리에 `index.ts` 진입점만 있습니다. [마이그레이션 가이드](/docs/plugins/migration)를 따르세요. |
| `Plugin entry points are missing` | `index.client.tsx`와 `index.server.ts` 중 정확히 해당 이름으로 존재하는 파일이 없습니다. |
| `server-only module cannot be imported into the plugin client bundle` | 클라이언트 코드가 `server/`를 가져옵니다. 해당 작업을 RPC 뒤로 옮기고 계약을 `shared/`에서 가져오세요. |
| `client-only module cannot be imported into the plugin server bundle` | 서버 코드가 `client/`를 가져옵니다. 해당 기여를 `index.client.tsx`에서 등록하세요. |
| `Node module cannot be imported into the plugin client bundle` | 클라이언트 코드가 `node:*`를 가져옵니다. 작업을 `server/`로 옮기고 RPC를 통해 호출하세요. |
| 사이드바 항목이 없음 | 플러그인이 `running` 상태인지, 항목이 **Settings > Sidebar**에서 숨겨지지 않았는지, 구성 요소가 오류를 일으키지 않는지, 클라이언트가 설치본의 호스트에 연결되어 있는지 확인하세요. |
| 클라이언트 모듈을 사용할 수 없음 | 위에 나열된 호스트 제공 클라이언트 모듈만 가져오세요. |
| RPC가 거부됨 | 양쪽 Zod 스키마와 데몬 측 핸들러 오류를 확인하세요. |
| 편집한 코드가 표시되지 않음 | `npm run typecheck`를 실행한 다음 `paseo plugin reload <id>`를 실행하세요. |
| 다시 로드 실패 | `paseo plugin ls`와 `paseo plugin logs <id>`를 확인하고 소스 오류를 수정한 다음 다시 로드하세요. Paseo는 이전 번들을 복원하지 않습니다. |
| 플러그인이 예기치 않게 종료됨 | `paseo plugin logs <id>`에서 보관된 초기화, 정리, stderr, 최종 충돌 출력을 확인하세요. |
