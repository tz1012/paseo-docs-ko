---
title: Plugin API
description: Complete reference for Paseo plugins — manifests, client and server runtimes, UI contributions, RPCs, lifecycle hooks, and CLI commands.
nav: Plugin API
order: 74
category: References
---

# 플러그인 API

다음으로 시작하세요. [플러그인 빠른 시작](/docs/plugins) 첫 번째 플러그인을 만드세요.

로컬 플러그인은 하나의 Paseo 데몬에 설치된 디렉토리 소스입니다. 플러그인은 다음 사항에 기여할 수 있습니다.

- 기본 화면과 사이드바 머리글 및 바닥글 항목을 Paseo 클라이언트에 반응시킵니다.
- a [사이드바 보기](/docs/plugins/sidebar-views) 사이드바 목록을 대체하는 것입니다. [배지](#workspace-row-badge-items) 작업 공간 행에서;
- 작업 공간 탭으로 열린 작업 공간 및 에이전트 패널, [레이아웃](#workspace-layout) 그 탭 중;
- [파일 패널](#file-panels) 일치하는 파일을 보거나 편집하기 위해
- Command Center의 전역, 작업 공간 및 에이전트 작업 [키보드 단축키](#actions);
- 슬래시 명령, [컨트롤](#composer-items), 알약, 메시지 작성기의 검색 가능한 외부 리소스
- [버튼](#header-buttons) 작업공간 헤더와 [필드](#new-workspace-items) 새 작업 공간 화면에서
- [설정 화면](#settings-screens) 설정 → 모양에서 밝고 어두운 테마;
- 변환 및 데몬 푸시 에이전트 타임라인 행 [채팅 바닥글 항목](#chat-footer-items) 스크롤 채팅 하단에
- Markdown의 펜스 코드 블록용 [코드 블록 렌더러](#code-block-renderers)
- [알림](#notifications) 맞춤형 탭 라우팅을 통해 데스크톱, 웹 및 모바일 클라이언트에 제공됩니다.
- 데몬 옆에서 실행되는 스키마 검증 RPC 핸들러 및 이벤트 스트림
- [후크](#hooks) 작업 공간, 작업 트리 및 에이전트 작업을 변경하거나 관찰합니다.
- [에이전트 제공업체](/docs/plugins/providers), [사용 소스](#usage-sources), 그리고 [작업 트리 관리자](#worktree-managers);
- TypeScript SDK를 통한 일반적인 Paseo 작업.

플러그인 코드는 신뢰할 수 있으며 샌드박스 처리되지 않습니다. 클라이언트 표면은 Paseo 앱에서 실행됩니다. 백엔드 기여는 파일, 프로세스, 자격 증명 및 네트워크를 포함하여 데몬 머신에 대한 액세스 권한이 있는 하위 프로세스에서 실행됩니다.

## 연결된 호스트

`usePaseo().hosts` 클라이언트 표면에서 `context.paseo.hosts` 서버 핸들러 또는 수명 주기 후크에서
같은 것을 사용하다 [SDK 호스트 API](/docs/reference/sdk#clienthosts). 선택한 데몬의 저장된 내용을 설명합니다.
연결. 기존 `useHosts()` 그리고 `getPaseoClient(serverId)` 앱으로 알려진 호스트를 계속 설명합니다.

```ts
const remote = await context.paseo.hosts.client("srv_build_box");
try {
  return await remote.workspaces.list();
} finally {
  await remote.dispose();
}
```

반환된 API는 해당 관찰을 소유합니다. 플러그인 API를 분해하면 파생된 범위도 삭제됩니다.
원격 호출을 소유한 핸들러 또는 수명 주기 범위 내에서 유지하세요. B에게 전화하면 전달되지 않습니다.
B의 플러그인 라이프사이클은 A에 연결됩니다. 라우팅된 플러그인에 의해 생성된 등록은 적격한 소스를 유지합니다.
인증된 링크와 원래 플러그인을 통해.

## 프로젝트 파일

`paseo plugin init /absolute/path/to/my-plugin` 생성:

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

패스 `--server-only` 생략하다 `index.client.tsx`, `client/`, `shared/`, 그리고 React 의존성
플러그인은 데몬에서만 실행됩니다.

필수 루트 매니페스트는 다음과 같습니다. `paseo-plugin.json`:

```json
{
  "id": "my-plugin",
  "description": "Reviews changes before merge",
  "requirements": { "paseo": ">=0.8.0" }
}
```

| 필드          | 필수 | 행동                                                                                                                                                                        |
| -------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`           | 예      | 기본 설치 ID입니다.                                                                                                                                                        |
| `name`         | No       | 레지스트리, 웹사이트, **설정 → 플러그인**의 행 및 설정 헤더에 대한 비어 있지 않은 표시 이름입니다. 그것이 없으면 Paseo는 ID를 보여줍니다.                             |
| `icon`         | No       | 플러그인 패키지 내부의 PNG에 대한 상대 경로입니다.                                                                                                                               |
| `media`        | No       | 패키지 내부의 기본(영어) 이미지 또는 비디오 경로 배열 또는 HTTPS URL. 영어로 스크린샷을 캡처하세요(**설정 → 언어 → 영어**). 빈 배열이 유효합니다. |
| `description`  | No       | **설정 → 플러그인**에서 플러그인 이름 아래에 비어 있지 않은 요약이 표시됩니다.                                                                                                        |
| `translations` | No       | 현지화됨 `name`, `description`, 그리고 `media` 다른 언어에서는 레지스트리에서 읽고 Paseo에서는 무시됩니다. 참조 [다른 언어](/docs/plugins/publishing#other-languages).    |
| `requirements` | No       | 지원되는 Paseo 버전은 아래에 설명되어 있습니다.                                                                                                                                      |
| `build`        | No       | CLI 참조에 설명된 준비 명령입니다.                                                                                                                           |

경로는 다음을 기준으로 합니다. `paseo-plugin.json`, 슬래시를 사용하고 다음을 포함할 수 없습니다. `..`
세그먼트. 시각적 플러그인의 레지스트리 목록에는 인터페이스 이미지가 필요합니다. `media` is
런타임 매니페스트에서는 선택 사항입니다. 캡처 기본값 `media` 영어로 (**설정 → 언어 →
영어**), 현지화된 스크린샷을 `translations.<locale>.media`. 참조
[아이콘과 스크린샷](/docs/plugins/publishing#icons-and-screenshots) 그리고
[다른 언어](/docs/plugins/publishing#other-languages) 허용되는 형식의 경우 이전/이후
예 및 나열 규칙.
Paseo는 로컬 자산을 열거나 URL을 가져오지 않고 참조의 유효성을 검사합니다.

알 수 없는 최상위 필드는 무시됩니다. 알려진 필드는 여전히 검증되고 내부의 알 수 없는 키는
`requirements` 철자가 틀린 제약 조건은 자동으로 호환성 검사를 건너뛸 수 없도록 거부됩니다.
다음을 사용하여 매니페스트 `name`, `icon`, or `media` Paseo 0.11.0 이상이 필요합니다. 이전 데몬은 거부합니다.
설치하는 동안 이러한 필드를 확인하세요.

### 요구 사항

`requirements` 선택적 개체입니다. 지원되는 키, `paseo` 그리고 `app`, npm semver를 수락하세요.
범위. 생략됨 `requirements.paseo` 의미한다 `<0.8.0`: 플러그인이 첫 번째 중단보다 먼저 발생합니다.
플러그인 출시. Paseo 0.8 이상에서는 이를 거부합니다. `requirements.paseo` 현재 플러그인에는 필요합니다.
빈 문자열, 잘못된 범위, 알 수 없는 매니페스트 요구 사항 키는 거부됩니다.

| 범위            | 호환 가능한 릴리스                                                          |
| ---------------- | ---------------------------------------------------------------------------- |
| `>=0.8.0`        | 시험판 및 향후 주요 릴리스를 포함한 0.8.0 이상 릴리스 |
| `^0.8.0`         | 0.8.x 릴리스(시험판 포함)                                        |
| `>=0.8.3 <0.9.0` | 0.8.3부터 마지막 0.8 패치(사전 릴리스 포함)                      |

프리릴리즈 Paseo 버전은 또한 안정적인 코어 범위(`major.minor.patch`) 만족하므로 `0.8.0-beta.1` 만족하다 `>=0.8.0` 하지만 그렇지 않다 `<0.8.0`.

다음과 같은 시험판 최소값 `>=0.12.0-beta.4` 그러므로 또한 인정한다 `0.12.0-beta.3` 안정적인 코어를 통해 `0.12.0`. 해당 코어의 이전 빌드를 제외해야 하는 경우 다른 안정적인 코어를 사용하십시오.

`paseo plugin init` 쓴다 `>=` 그 뒤에 현재 CLI 버전이 오고 일치하는 SDK를 고정합니다.
유형 검사를 위해. 최신 API를 채택할 때 최소값을 높이세요. 나중에 상한을 추가하세요.
릴리스가 호환되지 않습니다. 최소값만으로는 향후 주요 변경 사항으로부터 보호할 수 없습니다.

데몬은 설치, 준비 명령 실행 또는 플러그인 로드 전에 버전을 확인합니다.
시작 시 다시 확인하고 활성화하고 다시 로드합니다. 거부된 업데이트는 설치된 개정판을 유지합니다.
연결된 각 앱은 클라이언트 코드를 평가하기 전에 자체 버전을 확인하고 비호환성을 나타냅니다.
설정 → 플러그인에서. 호환 데몬은 이전 앱을 호환되게 만들지 않습니다. 없는 플러그인
클라이언트 항목에는 연결된 앱이 일치할 필요가 없습니다.

기본적으로 `requirements.paseo` 데몬과 앱 모두에 적용됩니다. 추가 `requirements.app` to
분할: `paseo` 그런 다음 데몬만 제한하고 `app` 앱의 클라이언트만 제한합니다.
번들. 백엔드에 클라이언트 코드보다 최신 릴리스가 필요할 때 사용하세요. 모바일 앱이기 때문입니다.
데몬을 지연시킵니다.

```json
{ "requirements": { "paseo": ">=0.18.2", "app": ">=0.12.0" } }
```

`requirements.app` 이를 소개하는 릴리스의 데몬이 필요합니다. 이전 데몬의 유효성 검사
범위 검사가 실행되기 전에 설치 및 로드 시 알 수 없는 키를 엄격하게 명시하고 거부하므로
버전 메시지를 표시하지 않습니다. 항상 설정 `requirements.paseo` 해당 릴리스 또는 나중에
사용하다 `app`; `paseo` 데몬 최소값과 이전 앱에 대한 대체 수단으로 남아 있습니다. `app`, 어느
무시하고 계속 신청하세요 `paseo`.

예를 들면: `Plugin "review" requires Paseo >=0.8.0. Your daemon is 0.7.2.` 언제 `requirements.app`
실패 범위이고 메시지는 다음과 같습니다. `requires Paseo app >=0.12.0. Your app is 0.11.0.` 사용
호환되는 플러그인 개정판을 사용하거나 명명된 런타임을 업데이트하세요. 0.8 이전 릴리스에서는 이 매니페스트 필드를 이해하지 못합니다.
이 새로운 진단을 표시할 수 없습니다.

### 런타임 항목

| 입장              | 런타임               | 수신              | 필수                                                                        |
| ------------------ | --------------------- | --------------------- | ------------------------------------------------------------------------------- |
| `index.client.tsx` | Paseo 앱, 클라이언트별 | `PluginClientContext` | 플러그인에 UI, 콜백, 테마, 첨부 소스가 있는 경우               |
| `index.server.ts`  | 데몬 하위 프로세스     | `PluginServerContext` | 플러그인이 핸들러, 후크, 설정 지속성 또는 공급자를 제공하는 경우 |

하나 이상의 항목이 필요합니다. 둘 다 받아들인다 `.ts` or `.tsx`. 아직 다음 항목만 있는 디렉토리
늙은 `index.ts` 로드에 실패했습니다. 그것을 분할하다 `index.client.tsx` 및/또는 `index.server.ts`.

플러그인, 화면, 사이드바 항목, 작업 공간 패널, 명령 센터 항목, 첨부 파일 소스 및
슬래시 명령 ID는 소문자로 시작하고 소문자, 숫자 또는 하이픈을 포함합니다.

생성된 `package.json` 설치 `@getpaseo/plugin` 및 개발로 다른 호스트 모듈
로컬 유형 검사 및 테스트에 대한 종속성. Paseo는 런타임 인스턴스를 제공합니다. 소비자는
플러그인을 추가할 때 설치하지 마세요.

다른 모든 모듈은 세 디렉터리 중 하나에 있습니다. 그 안에 중첩하는 것은 괜찮습니다. 모듈
플러그인 루트는 컴파일 오류입니다.

| 디렉토리 | 으로 컴파일됨      | 다음 용도로 사용하세요.                                                           |
| --------- | ------------------ | -------------------------------------------------------------------- |
| `client/` | 앱 번들만 해당    | React, React Native, 후크, 스타일, 표면, 패널 및 콜백. |
| `server/` | 데몬 번들만 해당 | 노드 API, 로컬 리소스, 자격 증명 및 RPC 처리기.           |
| `shared/` | 둘 다               | 두 런타임 모두에서 가져온 Zod RPC 계약 및 일반 값입니다.        |

## 런타임 번역 {#runtime-translations}

**미출시 API.** 설정 `requirements.paseo` 플러그인을 게시하기 전에 이러한 API를 도입하는 릴리스로 이동하세요. 는 [번역 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/translations) 용도 `>=0.12.1` 잠정적으로; 소개 릴리스가 할당되지 않았습니다.

클라이언트 번들과 함께 JSON 리소스를 배송하세요. 영어 (`en`)이 필요합니다. 다른 키는 다음과 같은 표준 언어 태그를 사용합니다. `zh-CN`. 리소스에는 문자열 잎이 있는 중첩된 개체가 포함되어 있습니다. 다른 언어에서는 키가 생략되어 영어로 대체될 수 있습니다. 알 수 없는 키, 잘못된 형식의 리소스, 비표준 로케일 태그 및 일치하지 않는 보간 자리 표시자는 번역을 정의할 때 거부됩니다.

```ts
// client/messages.ts
import { defineTranslations } from "@getpaseo/plugin/client";
import en from "./locales/en.json";
import zhCN from "./locales/zh-CN.json";

export const messages = defineTranslations({ resources: { en, "zh-CN": zhCN } });
```

활성화 `resolveJsonModule` 당신의 플러그인에서 `tsconfig.json`. Paseo는 이러한 수입품을 로컬로 묶습니다. 네트워크 로더가 실행되지 않습니다. 예를 들어 리소스 쌍에는 다음이 포함될 수 있습니다.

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

React UI에서 플러그인 후크를 호출합니다.

```tsx
import { useTranslation } from "@getpaseo/plugin/client";
import { Text } from "react-native";
import { messages } from "./messages";

function NoteCount({ count }: { count: number }) {
  const { t, locale } = useTranslation(messages);
  return <Text accessibilityLanguage={locale}>{t("notes", { count })}</Text>;
}
```

사용 `messages.message(key, options?)` 지속적인 호스트 렌더링 레이블의 경우:

```tsx
client.addScreen({
  id: "notes",
  title: messages.message("title"),
  Component: Notes,
});
```

`PluginText` is `string | PluginMessage`. 메시지 참조는 화면 제목(제목 기능 포함), 설정 및 사이드바 제목, 작업 공간 및 파일 패널 제목, 명령 센터 제목, 슬래시 명령 설명 및 인수 힌트, 버튼 제목 및 레이블, 중첩 메뉴 제목, 첨부 파일 소스 제목/선택기 제목/검색 자리 표시자, 테마 이름에서 작동합니다. 기존 리터럴 문자열은 계속 유효합니다. ID, 슬래시 명령 이름, 아이콘, URL 및 명령 검색 키워드를 안정적으로 유지하세요.

설명자 유형은 기존 문자열 기본값을 유지합니다. 번역된 설명자에 명시적으로 주석을 달 때 text 매개변수를 사용하세요. 예를 들면 다음과 같습니다. `PluginScreenContribution<PluginText>`. 인라인 등록은 이를 자동으로 추론합니다.

콜백의 임시 텍스트의 경우 다음을 호출하세요. `client.i18n.t(messages, "add")`; 호출 시 앱의 현재 언어를 읽습니다. `client.i18n.locale` 그리고 후크는 `locale` 메시지가 영어로 대체되는 경우에도 해결된 앱 언어를 보고합니다. 결과를 저장하지 마십시오. `t` 영구 등록 라벨로 사용됩니다.

열쇠는 영어에서 왔습니다. 다음과 같은 복수의 기본 키 `notes` 숫자가 필요하다 `count`; i18next는 로케일을 선택합니다. `_zero`, `_one`, `_two`, `_few`, `_many`, or `_other` 형태. 사용 `{{name}}` 명명된 보간 및 패스의 경우 `{ name: value }`. JSON 문자열 값은 TypeScript에 의해 확장되므로 가져온 JSON의 보간 이름은 런타임에 확인됩니다. 인라인 리터럴 리소스는 필요한 보간 이름도 추론합니다. i18next 형식화 구문은 다음과 같습니다. `{{amount, number}}` 해결된 언어를 사용합니다. `Intl` 포맷터.

명시적인 앱 언어가 장치 언어보다 우선합니다. 시스템은 앱이 지원하는 로케일 해상도를 따릅니다. 별도의 연결된 앱에는 독립적인 언어가 있습니다. 플러그인을 다시 로드하거나, 구성 요소 상태를 재설정하거나, RPC/쿼리 캐시를 교체하지 않고도 언어 업데이트가 탑재된 UI 및 호스트 레이블을 변경합니다. 모달 및 팝오버 콘텐츠는 웹과 기본에서 동일한 설치 컨텍스트를 받습니다.

언어 중립적인 구조의 RPC 데이터를 반환하고 클라이언트에서 해당 프레젠테이션을 번역합니다. 사용자 초안, 에이전트 출력, 원시 데몬 오류, 로그 및 터미널 텍스트를 변경하지 않고 유지합니다. 매니페스트 목록 번역 및 `OVERVIEW.<locale>.md` 별도의 출판 메타데이터입니다. 참조 [귀하의 목록 페이지](publishing#your-listing-page).

## 런타임 모듈

Paseo는 일치하는 항목에서 각 번들을 빌드합니다. 에서 수입 `client/` 데몬 번들에,
에서 `server/` 앱 번들에 추가하거나 앱 번들의 어느 위치에서나 노드 모듈을 컴파일하는 것입니다.
오류. React, React Native 또는 클라이언트 SDK 항목의 서버 가져오기도 실패합니다. 공유 코드 가져오기
공유 코드만: Node, React, 런타임별 SDK 항목 또는 런타임별 유형이 없습니다.

SDK 루트(`@getpaseo/plugin`)에는 공유 데이터, 스키마 및 런타임 중립 도우미만 포함됩니다.
다음에서 클라이언트 컨텍스트 및 후크 가져오기 `/client`, 서버 컨텍스트 및 수명 주기 계약
`/server`및 UI `/client/ui`. 이러한 규칙에는 유형 가져오기 및 전이적 규칙이 포함됩니다.
의존성. `/client/host` 앱 호스트에게만 공개됩니다. 플러그인은 이를 가져올 수 없습니다.

### 클라이언트 런타임

Paseo는 클라이언트 코드에 다음 모듈을 제공합니다.

| 모듈                       | 다음 용도로 사용하세요.                                                                                        |
| ---------------------------- | ------------------------------------------------------------------------------------------------- |
| `@getpaseo/plugin`           | 공유 데이터, `defineRpc`, `defineSettings`, `defineAttachmentSource`, `RpcInput`, 그리고 `RpcOutput` |
| `@getpaseo/plugin/client/ui` | Paseo UI 구성요소 및 UI 후크                                                                  |
| `@getpaseo/plugin/client`    | 고객 기여 컨텍스트, `usePaseo`, `useRpc`, `useSettings`및 데이터 후크                 |
| `@tanstack/react-query`      | 요청 상태 및 캐싱                                                                         |
| `react`                      | 구성 요소 및 후크                                                                              |
| `react/jsx-runtime`          | 컴파일된 JSX                                                                                      |
| `react-native`               | 크로스 플랫폼 UI                                                                                 |
| `zod`                        | 공유 스키마                                                                                    |

호스트는 쌍을 이루는 React 및 렌더러 버전을 소유합니다. SDK의 React 피어 범위는 패치를 허용합니다.
도구 및 노드 소비자용 버전 앱의 고정된 React 버전은 변경되지 않습니다.
다른 호스트의 렌더러와의 호환성을 보장합니다.

이러한 정확한 모듈 지정자는 호스트의 런타임 인스턴스를 사용합니다. 다른 호스트 모듈을 요청하는 클라이언트 번들이 실패합니다. `Module "<name>" is not available in plugin client code`.

가져오지 않음 `lucide-react-native`, `react-native-svg`, 또는 DOM 라이브러리. 호스트 렌더링 사용 `Icon` 그리고 `ProviderIcon` 플러그인 UI의 구성 요소. 기여 `icon` 필드에는 [루시드 아이콘 이름](https://lucide.dev/icons/), 인라인 SVG 또는 구성 요소; Paseo는 아이콘의 유효성을 검사하고 렌더링합니다. 참조 [아이콘](#icons).

### 크로스 플랫폼 규칙

클라이언트 코드는 React Native Web을 통해 iOS, Android 및 브라우저에서 실행됩니다. 작동하는 구성 요소
브라우저에서 충돌이 발생하고 휴대폰에서 충돌이 발생하는 것이 가장 일반적인 플러그인 버그입니다. 규칙:

| Do                                                                                                                          | 하지 마십시오                                                                      |
| --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `View`, `Text`, `Pressable`, `TextInput` 에서 `react-native`; `ScrollView` 그리고 `FlatList` 에서 `@getpaseo/plugin/client/ui` | `<div>`, `<span>`, `<button>`, 또는 HTML 요소                          |
| `style` 다음으로 만들어진 객체 `theme.colors` 그리고 `layout.compact`                                                              | `className`, CSS 문자열 또는 하드코딩된 색상                               |
| `onPress`                                                                                                                   | `onClick`, `onMouseEnter`, 또는 기타 DOM 핸들러                            |
| `Linking`, `Clipboard`-스타일 React 네이티브 API                                                                              | `window`, `document`, `localStorage`, `navigator`, `location` 구성요소에서 |

비계의 `tsconfig.json` DOM 라이브러리를 생략합니다. 크로스 플랫폼에서 DOM 전역을 유지하세요.
구성 요소; 추가하지 마세요 `/// <reference lib="dom" />` or `"DOM"` to `lib`.
`layout.platform` React Native와 동일한 값을 전달합니다. `Platform.OS` 결정을 내리기 위해.
데스크탑(Electron) 앱은 `"web"`를 보고합니다.

### 잡히지 않은 오류

iOS 및 Android에서 React Native는 프레스 핸들러, 타이머, 애니메이션에서 발생한 오류를 처리합니다.
프레임 또는 마이크로태스크가 치명적인 경우: 릴리스 앱이 종료됩니다. Paseo는 스택이 있을 때 이러한 오류를 포착합니다.
플러그인 코드 프레임이 있습니다. 앱 로그 `[Plugins] Uncaught error in <host>/<plugin>` 그리고 유지
달리기. 렌더링 및 효과 오류는 플러그인 오류 경계 내에 있습니다.

Paseo는 소스 URL로 플러그인 코드를 찾습니다. `paseo-plugin://<host>/<plugin>/index.client.js`. 코드
클라이언트 번들이 컴파일하는 것 `new Function` 소스 URL도 가져옵니다. 다른 컴파일된 코드에는
Hermes에는 소스 URL이 없으므로 오류는 치명적입니다. 여기에는 다음의 코드가 포함됩니다. `eval`, 에서
`globalThis.Function`, 그리고 `new Function` 자체적으로 컴파일된 코드 내부에서 호출합니다. 당신이
그런 식으로 코드를 컴파일하고 소스를 다음으로 끝내십시오. `//# sourceURL=paseo-plugin://<plugin-id>/<file>.js`.

### 오디오 재생

전화 `client.playAudio({ base64, mimeType }): Promise<void>` 오디오 파일을 재생하려면
현재 클라이언트(브라우저, Electron, iOS 또는 Android). 귀하가 반환한 base64 파일을 전달하십시오.
플러그인 RPC; 브라우저 전역 또는 플랫폼 확인이 필요하지 않습니다.

```ts
const audio = await client.rpc(renderSpeech, { text: "Your agent needs you" });
// renderSpeech returns { base64: string, mimeType: "audio/wav" }.
await client.playAudio(audio);
```

Promise는 재생이 끝나면 확인하고 파일이 유효하지 않으면 재생을 거부합니다.
실패하거나 플러그인이 언로드됩니다. 통화는 Paseo의 음성 재생 대기열을 공유하고 순서대로 재생됩니다.
플러그인을 언로드하면 활성 및 대기 중인 오디오가 취소됩니다. 음성 재생 컨트롤도 가능합니다.
해당 공유 대기열을 중단합니다. 재생 시 마이크 권한을 요청하지 않습니다.

휴대용 파일에는 PCM WAV 또는 MP3를 사용하십시오. 다른 코덱은 클라이언트의 디코더에 따라 다릅니다.
MIME 매개변수가 허용됩니다. 완전한 오디오 파일을 전달합니다. 원시 PCM 샘플은 지원되지 않습니다.
브라우저는 소리를 허용하기 전에 사용자 상호 작용이 필요합니다. 거절을 처리하고
재생 버튼. 이 기능은 데몬이 아닌 플러그인 클라이언트를 실행하는 장치에서 재생됩니다.
앱이 정지되거나 종료된 동안에는 배송을 약속하지 않습니다.

### 외부 링크 및 작업공간 브라우저

사용 `ExternalLink` Paseo 외부에서 문서를 열려면:

```tsx
import { ExternalLink } from "@getpaseo/plugin/client/ui";

export function DocumentationLink() {
  return <ExternalLink href="https://paseo.sh/docs">Open documentation</ExternalLink>;
}
```

구성 요소에는 액세스 가능한 링크 의미 체계가 있으며 다음과 동일한 오프너를 사용합니다.
`openExternalUrl(url: string): Promise<void>`:

```ts
import { openExternalUrl } from "@getpaseo/plugin/client";

export async function openDocumentation() {
  await openExternalUrl("https://paseo.sh/docs");
}
```

브라우저가 새 탭을 허용하도록 사용자 상호 작용에서 직접 함수를 호출합니다.

| 플랫폼      | 외부 링크                                                     | `navigation.openBrowser`                         |
| ------------- | ------------------------------------------------------------------ | ------------------------------------------------ |
| 전자      | HTTP(S)용 시스템 브라우저; 맞춤형 앱 구성표에 대한 동의 프롬프트  | 사용 가능; 로컬 작업공간 브라우저 탭을 생성합니다. |
| 브라우저 웹   | 새 탭 `noopener,noreferrer`; 브라우저는 사용자 정의 구성표를 처리합니다 | `undefined`                                      |
| iOS/안드로이드 | HTTP(S)용 OS URL 핸들러. 맞춤형 앱 구성표에 대한 동의서   | `undefined`                                      |

탐색 가능 `paseo://` 링크(예: `paseo://h/<serverId>/agent/<agentId>`) OS로 돌아가는 대신 모든 플랫폼에서 Paseo 내부를 탐색합니다.

#### 외부링크 소품

| 소품                            | 필수 | 동작/기본값                                                         |
| ------------------------------- | -------- | -------------------------------------------------------------------------- |
| `href: string`                  | 예      | 도착 URL(HTTP(S), 맞춤형 앱 구성표 또는 탐색 가능) `paseo://` 링크) |
| `children: ReactNode`           | 예      | 링크 텍스트 또는 인라인 React Native 콘텐츠                                   |
| `accessibilityLabel: string`    | No       | 콘텐츠에서 파생된 액세스 가능한 이름을 재정의합니다.                     |
| `testID: string`                | No       | 테스트 식별자 기본적으로 설정되지 않음                                          |
| `onError(error: unknown): void` | No       | 열기 오류가 발생했습니다. 기본값은 로깅입니다.                          |

#### 작업공간 브라우저 열기

`navigation`를 수신하는 모든 표면에서 `navigation.openBrowser`를 사용하세요. 렌더링하기 전에 가용성 확인
행동. 이 작업 공간 패널은 다른 플랫폼에서 외부 링크를 선택합니다.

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

`navigation.openBrowser({ url, workspaceId, serverId? }): void` 새 탭을 만들고 집중합니다.
자동 폴백으로 외부에서 열리지 않습니다.

| 옵션                | 필수 | 동작/기본값                                                |
| --------------------- | -------- | ----------------------------------------------------------------- |
| `url: string`         | 예      | 절대 HTTP(S) 대상                                      |
| `workspaceId: string` | 예      | 작업공간이 대상 호스트의 앱 작업공간 목록에 이미 존재합니다. |
| `serverId: string`    | No       | 표면 또는 패널의 선택된 호스트가 기본값입니다.                  |

다른 호스트를 대상으로 지정하려면 해당 호스트의 작업공간 ID와 함께 해당 ID를 전달하세요.

```ts
openBrowser({ url, workspaceId: remoteWorkspaceId, serverId: remoteServerId });
```

`serverId` 작업공간 소유권을 선택합니다. 페이지는 다음을 포함하여 로컬 데스크톱에서 실행됩니다.
원격 작업 공간의 경우; `localhost` URL은 해당 데스크탑을 참조합니다.

#### 오류 및 거부

| 상태                                                                 | 결과                                                                         |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| 외부 URL의 형식이 잘못되었거나, 차단된 방식을 사용하거나, 사용자가 동의를 취소했습니다. | 무시됨; `openExternalUrl` 아무것도 열지 않고 해결                   |
| OS 오프너 실패                                                           | `openExternalUrl` 거부하다; `ExternalLink` 전화 `onError` 또는 오류를 기록합니다.    |
| 브라우저가 새 외부 탭을 차단합니다.                                         | 성공한 것과 구별할 수 없다 `noopener` 열다                      |
| 인앱 브라우저 URL의 형식이 잘못되었거나 HTTP(S)가 아닌 구성표를 사용합니다.              | 던지기 `Only absolute HTTP(S) URLs are supported.` 탭을 만들기 전에       |
| 인앱 브라우저 작업공간 ID가 비어 있습니다.                                      | 던지기 `workspaceId is required.` 탭을 만들기 전에                        |
| 대상 호스트/작업공간을 알 수 없거나 해당 작업공간 목록이 로드되지 않았습니다.     | 던지기 `Workspace is unavailable on the requested host.` 탭을 만들기 전에 |

사용 [설정 API](#settings-screens) 클라이언트 전반에 걸쳐 유형화된 호스트 범위 지속성을 위해.
사용 `openSettings` 그리고 `openScreen` 귀하가 등록한 기부금에 대해
[작업공간 레이아웃](#workspace-layout) 패널을 여는 손잡이.

### 서버 런타임

Paseo가 제공하는 `@getpaseo/plugin`, `@getpaseo/plugin/server`,
`@getpaseo/plugin/server/provider`, `@getpaseo/plugin/server/acp`, `@getpaseo/plugin/server/usage`,
`@getpaseo/plugin/server/authentication`, 그리고 `zod` 서버 코드에. 백엔드
기여는 호스트 시스템에 대한 노드 액세스를 통해 데몬 하위 프로세스에서 실행됩니다. 파일 시스템 유지,
프로세스, 자격 증명 및 기타 머신-로컬 작업 `server/`. 없는 플러그인
`index.server.ts` 하위 프로세스를 시작하지 않습니다.

### 제공업체

팔로우 [공급자 플러그인 빌드](/docs/plugins/providers) 직접 및 ACP 구현의 경우
세션 수명주기, 옵션 제어, 타임라인 렌더러, 테스트 및 배포.

전화 `server.registerProvider()` 와 `ProviderRegistration` 에서
`@getpaseo/plugin/server/provider`. 연결은 다음과 같은 입력을 허용합니다. `send()` 완전한 상태를 방출합니다.
스냅샷을 통해 `onEvent()`. `send()` 승인만 보고합니다. 신속한 처분, 회전,
구성, 지속성, 권한 및 실패는 이벤트입니다.

싱글을 사용하세요 `session.prompt` 메시지, 구조화된 명령, 조향 및 명령 측 입력
효과. 반복 `clientMessageId` 실시간 사용자 타임라인 항목에 대해 일치하는 항목 하나만 게시합니다.
`session.prompt_result`. 공급자가 만든 하위 항목을 세션으로 게시 `parentSessionId`.
측정 결과를 다음과 같이 보고합니다. `metrics` 완료된 `session.turn` 그리고 그것을 통해 `session.metrics`. 참조
[보고서 지표](/docs/plugins/providers#report-metrics).

공급자 옵션은 하나의 레코드입니다. `ProviderSessionConfig.providerOptions` on `session.open`. It
구성된 기본값 및 에이전트별 재정의를 포함합니다. 공급자에서 이를 검증하고 적용합니다. 신고
`controls` in `session.config` 작성기에서 전환하거나 선택하는 최상위 키의 경우
세션이 실행되는 값으로 `providerOptions`. 실행 중인 세션 변경은 다음과 같이 도착합니다.
`session.configure` 와 `changes.providerOptions`. 참조 [제공업체 옵션](/docs/reference/sdk#provider-options)
구성 및 병합 의미를 위해.
호스트 도구는 완전히 MCP 서버로 도착합니다.
세션 구성.

Paseo는 현재 공급자 세션을 닫고 현재 세션을 열어 에이전트를 새로 고칩니다.
구성 및 지속성. 공급자는 동안 외부 상태를 다시 읽습니다. `session.open`.

사용 `runAcpProvider()` 에서 `@getpaseo/plugin/server/acp` 명령 지원 ACP를 적용합니다. 변환기 추가
벤더 행동에 대한 후크. 참조 [ACP 에이전트 적응](/docs/plugins/providers#adapt-an-acp-agent).

In `discover` 그리고 `configure`, 전화 `context.request(method, params)` ACP 확장을 보내려면
요청. Promise는 JSON 값을 반환하거나 에이전트의 JSON-RPC 오류로 거부합니다.

In `toolCall`, 사용 `context.mcpServerNames` Paseo가 열릴 때 제공한 서버를 인식하기 위해
ACP 세션. 이전 SDK 버전 또는 구성된 서버에 대한 빈 목록 대체를 포함합니다.
에이전트에서 직접. `toolCall.content` 통화의 ACP를 보유합니다. `content` 블록, 그리고
`context.previous` Paseo가 모든 변압기 후에 마지막으로 제시한 호출입니다. 둘 다 결석
이전 SDK 버전의 경우 `previous` 통화의 첫 번째 업데이트에는 없습니다. 참조
[ACP 에이전트 적응](/docs/plugins/providers#adapt-an-acp-agent) 표준 도구 카드용.

`toolCall.mcp` is `{ server, tool }` MCP 통화의 경우 Paseo는 이를 타임라인 행에 복사하고
허가 요청. 통화가 오면 Paseo가 이를 채워줍니다. `name` is `mcp__server__tool`,
`mcp_server_tool`, or `server.tool` 서버의 경우 `context.mcpServerNames`. 대리인이 철자를 쓰는 경우
MCP는 다른 방법으로 호출하고 설정합니다. `mcp` in `toolCall`, 사용 `parseMcpToolName(name, serverNames)` 에서
`@getpaseo/plugin/server/acp` 그 세 가지 철자법에 대해. 휴가 `mcp` 당신이해야 할 때 설정 해제
서버를 맞춰보세요. ACP 세트 없이 구축된 공급자 `mcp` 그 자체로 `tool_call` 아이템과
허가 요청.

사용 `config(state, context)` Paseo가 표시하는 구성 스냅샷을 반환합니다.
Paseo는 초기, 알림 및 커밋된 구성 스냅샷에 대해 이 동기 후크를 호출합니다.
사용 `configure` 에이전트에게 변경 사항을 보냅니다.

게시 `session.commands` 슬래시 명령과 기술을 광고합니다. 각 항목에는 다음이 포함됩니다. `name`,
`description`및 선택 사항 `argumentHint` 그리고 `kind`. 작곡가는 두 가지 유형을 모두 제안합니다.
프롬프트의 시작. 사용 `kind: "skill"` 에이전트가 스킬 인라인을 일반 작업의 일부로 수락하는 경우
메시지. 기본 종류는 `"command"`.

ACP 심에서는 다음을 사용합니다. `command(entry, context)` 광고된 각 항목에 대해 다시 작성된 항목을 반환합니다.
슬래시 명령. 예를 들어 공급업체 기술 레지스트리가 있는 플러그인은 다음을 사용하여 종류를 설정할 수 있습니다.
`return { ...entry, kind: skills.has(entry.name) ? "skill" : "command" }`.

`ProviderRegistration.icon` 플러그인 디렉토리에 상대적인 파일 경로입니다. `icon.svg`.
해당 디렉토리 내부에서 다음을 따르는 일반 파일로 해석되어야 합니다.
[SVG 아이콘 규칙](#svg-rules). Paseo는 플러그인이 시작될 때 파일을 읽고 유효성을 검사합니다. 문자열
인라인 SVG 또는 URL이 아닙니다.

#### 공급자 설치

**Paseo 0.17이 필요합니다.** 이전 버전은 무시됩니다. `installation`.
`ProviderRegistration.installation` 공급자 설정의 **설치** 섹션을 채웁니다.
모든 회원은 선택 사항입니다. Paseo는 둘 다 선언하지 않으면 섹션을 숨깁니다. `inspect` 도 아니다
`installUrl`. [설치 및 업데이트 보고](/docs/plugins/providers#report-installation-and-updates)
완전한 예가 있습니다. 다음에서 유형을 가져옵니다. `@getpaseo/plugin/server/provider`.

```ts
interface ProviderInstallation {
  installUrl?: string;
  updateUrl?: string;
  inspect?(context: ProviderInstallationContext): Promise<ProviderInspection>;
  checkForUpdates?(context: ProviderUpdateCheckContext): Promise<ProviderUpdateCheck>;
  update?(context: ProviderUpdateContext): Promise<ProviderUpdateResult>;
}
```

| 회원            | 부름                                                       | 마감일 | 답변이 유지됨                                      |
| ----------------- | ------------------------------------------------------------ | -------- | ------------------------------------------------ |
| `inspect`         | 제공자 목록 또는 제공자 페이지가 표시되는 경우            | 20 s     | 30 s                                             |
| `checkForUpdates` | 이후 `inspect` 답변 `installed`, 또는 없이 `inspect`    | 25 s     | 1시간 동안 `current` or `available`, 그렇지 않으면 30초   |
| `update`          | 사용자가 **업데이트**를 선택하면 공급자당 한 번에 하나씩 | 없음     | Paseo는 이후 두 답변을 다시 읽습니다. `succeeded` |

공급자 설정의 **새로 고침**은 유지된 답변을 건너뛰고 실패한 업데이트를 지웁니다. Paseo
세션 전이나 일정에 따라 이러한 회원에게 전화하지 마십시오. 데드라인이나 던지기(throw)는 메시지를 표시하는 오류가 됩니다.

`installUrl` 그리고 `updateUrl` 이다 `http` or `https` Paseo가 브라우저에서 여는 페이지. 는
다른 종류의 URL이 있으면 플러그인이 시작되지 않습니다.

맥락:

| 필드              | 유형                                      | 의미                                                                                                                         |
| ------------------ | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `launch`           | `ProviderInstallationLaunch \| undefined` | 세션에서 사용할 실행은 다음과 같습니다. `resolved`. 등록이 거부된 경우 결석 `command`.                            |
| `signal`           | `AbortSignal`                             | Paseo가 대기를 멈추거나 데몬이 멈추면 중단됩니다.                                                                            |
| `installedVersion` | `string \| undefined`                     | `checkForUpdates` 만. 는 `version` `inspect` 작성된 대로 보고했습니다. 아무 것도 보고하지 않았거나 귀하가 아니오라고 선언한 경우 결석 `inspect`. |
| `report`           | `(event: ProviderUpdateReport) => void`   | `update` 만. 쇼 `{ type: "stdout" \| "stderr" \| "message", text }` 순서대로 사용자에게 전달됩니다.                                  |

`ProviderInstallationLaunch` is `{ command, args, env, resolved }`. 와 `resolved: true`, `command`
실행 파일의 경로입니다. 와 `resolved: false`, Paseo는 실행 파일을 찾지 못했으며 `command`
구성된 이름입니다.

답변:

| 유형                   | 가치                                                                                                                                  |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `ProviderInspection`   | `{ status: "installed", version?: string }` or `{ status: "not_installed" }`                                                            |
| `ProviderUpdateCheck`  | `{ status: "current" }`, `{ status: "available", versions?: string[], message?: string }`, or `{ status: "unknown", message?: string }` |
| `ProviderUpdateResult` | `{ status: "succeeded", message?: string }` or `{ status: "failed", message: string }`                                                  |

Paseo 쇼 `version`, `versions` 그리고 `message` 작성된 대로이며 구문 분석하거나 정렬하지 않습니다. 그것
재사용 `current` or `available` 최대 한 시간 동안 대답하세요. `inspect` 같은 내용을 보고합니다
`version`. 의 마지막 65,536자를 유지합니다. `report` 출력. 이와 일치하지 않는 답변
도형은 오류입니다. **업데이트**가 한 번 나타납니다. `inspect` 설치된 CLI를 보고하고 선언합니다.
`update`, 뭐든지 `checkForUpdates` 답변 및 귀하의 선언 여부 없이 `update`, Paseo
제안 `updateUrl` 같은 조건으로.

#### 제공업체 문제 해결

**Paseo 0.18이 필요합니다.** 이전 버전은 무시됩니다. `docsUrl` 그리고 `diagnostic` 텍스트.
공급자 설정의 ⋮ 메뉴에는 **진단 보고서**와 **문서**가 있습니다. 사용자가 진단 보고서를 버그 보고서에 복사하므로,
잘못된 결과가 발생한 이유를 설명하는 정보를 진단 보고서에 포함하세요.

`ProviderRegistration.docsUrl` 은 `http` or `https` **문서**가 열리는 페이지입니다. 그것을 가리킨다.
공급자를 설정하는 방법과 일반적인 문제를 해결하는 방법을 설명하는 페이지입니다. 플러그인이 실패합니다
다른 종류의 URL인 경우 시작됩니다. Paseo는 없음을 선언하면 **문서**를 숨깁니다.

보고서는 귀하의 서비스 제공업체의 것입니다. `label` 그리고 하나 `Label: value` 한 줄에 행. Paseo는 다음 행을 작성합니다.

| 행                                                            | 표시됨                                                                  |
| -------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `Command source`, `Configured command`                         | 선언할 때 `command`                                             |
| `Daemon PATH`, `Daemon shell`, `PATH matches`, `Resolved path` | 선언할 때 `command`                                             |
| `Version`                                                      | Paseo가 실행 파일을 발견하고 선언했을 때 `installation.inspect` |
| `Models`, `Status`                                             | 항상                                                                 |

`status(request)` 그 뒤에 행을 추가합니다. `request.launch` 세션이 사용할 시작입니다.

```ts
async status({ launch }) {
  if (!launch) return { available: false, diagnostic: "example-agent has no command" };
  const profile = launch.env.EXAMPLE_PROFILE ?? "default";
  return { available: true, diagnostic: `Profile: ${profile}\nSign-in: ${signInSource(launch.env)}` };
}
```

| 답변                             | 결과                                                                         |
| ---------------------------------- | ------------------------------------------------------------------------------ |
| `{ available: true, diagnostic? }` | 각 라인의 `diagnostic` 한 행입니다. 각 줄을 다음과 같이 작성하십시오. `Label: value`.       |
| `{ available: false, diagnostic }` | 공급자를 사용할 수 없습니다. 보고서는 보여줍니다 `diagnostic` 에서 `Error` 행. |

Paseo 콜 `status` 매번 제공자가 이용 가능한지 여부를 확인할 때마다
보고. 보고서는 줄바꿈하지 않으므로 짧은 행을 작성합니다.

### 사용 소스

**Paseo 0.11이 필요합니다.** 서버 항목의 소스를 다음으로 등록하세요.
`server.registerUsageSource()`. 계약 및 도우미를 다음에서 가져옵니다.
`@getpaseo/plugin/server/usage`.

플러그인의 공급자 명령이 필요한 소스는 다음을 설정할 수 있습니다. `provider` 해당 공급자의 ID에.
데몬은 해결된 실행을 다음 위치에 제공합니다. `scope.launch` 글로벌 발견을 위해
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
      instance?: { id: string; label: string; dir?: string };
    };

interface UsageSourceRegistration {
  id: string;
  label: string;
  icon?: string;
  provider?: string;
  providers?: readonly string[];
  locatorEnvKeys?: readonly string[];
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

세션 검색은 에이전트가 실행되는 로그인만 반환합니다. 에이전트 팝오버는 해당 항목만 사용합니다.
입력; 전역 검색이나 다른 에이전트에서는 로그인을 시도하지 않습니다. 다른 제공자의 경우,
반환 `[]`. 전역 검색에는 만료된 로그인을 포함하여 모든 계정이 나열됩니다.

해당 세션의 시작 환경에서 세션 계정을 확인합니다. 반환 `[]` 로그인이 없을 때.
세션 검색에서 기본 저장소를 검색하거나 전역 검색에서 에이전트를 검색하지 마세요. 검색은 에이전트가 없는 쿼리입니다.
수명주기 후크. 닫힌 에이전트에는 재개될 때까지 세션 범위가 없습니다.

호스트의 사용 목록은 또한
config-directory 또는 credential-store locator env var이므로 사용자 지정 공급자의 로그인이 다른 항목 앞에 나타납니다.
에이전트가 실행됩니다. 데몬은 해당 범위를 선언된 사용 소스에만 **전달**합니다.
`providers` 목록에는 해당 공급자의 기본 ID(또는 없음을 확장하는 경우 자체 ID)가 명시적으로 포함됩니다.
아니 `model` 그리고 `env` 표준 OS/XDG 위치 변수로 필터링되었습니다(`HOME`,
`USERPROFILE`, `USER`, `APPDATA`, `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME`) 플러스
모든 소스 선언 `locatorEnvKeys`. 선언되지 않은 공급자 환경 항목(예: 인증 토큰, API 키,
임의의 구성 변수)는 기본적으로 제거됩니다. 소스만 선언 `provider` (소유 플러그인 또는 내장 플러그인 내에서)도 수신합니다.
공급자가 해결했습니다. `launch` (명령, 인수 및 전체 해결 환경). 데몬은 다음을 설정합니다. `harness` 이 방법으로 찾은 각 로그인의
공급자의 레이블이므로 실패한 로그인은 해당 공급자의 이름을 지정합니다. 전역 검색이 먼저 찾은 로그인
그것을 유지 `harness`.

해당 범위에는 `instance`도 포함됩니다. 공급자의 `id`와 `label`, 그리고 자체 데이터
디렉터리를 유지하는 경우 `dir`이 들어갑니다. 각 보고서에는 해당 로그인으로 실행되는 공급자가 나열되며 사용량 화면은
그 공급자 이름으로 카드 제목을 정하므로 소스에서 레이블에 공급자 이름을 덧붙이지 않아도 됩니다. 에이전트 세션 범위와 이전
호스트에는 `instance`가 없습니다.

이름 자격 증명 저장소를 입력합니다. 입력이나 보고서에 자격 증명을 입력하지 마십시오. Paseo는 각각을 검증합니다.
호출하기 전에 스키마에 대한 입력 `fetch()`. 모든 범위에서 동일한 키는 동일한 보고서입니다.
가져오기는 순서가 지정된 로그인 입력이 일치하는 경우에만 5분 캐시를 공유합니다. 각 로그인 가져오기
마감 시간은 20초입니다.

세트 `refresh: "manual"` 각 가져오기로 인해 사용자에게 비용이 발생하는 경우(예: 공급업체 할당량 확인)
공급업체는 요청이 있을 때만 실행하도록 요청합니다. **Paseo 0.19.0 필요**; 이전 버전은 무시
필드를 선택하고 자체 일정에 따라 가져오므로 설정하세요. `requirements.paseo` to `>=0.19.0`. 그럼 Paseo
전화 `fetch()` 사용자가 Usage에서 **Refresh**를 선택하거나 실행하는 경우에만 `paseo usage ls --refresh`.
데몬 시작, 사용법 열기, 사이드바 요약 및 에이전트 팝오버는 이를 호출하지 않습니다. 까지
데몬이 시작된 후 첫 번째 새로 고침 시 보고서 상태는 다음과 같습니다. `not_fetched` 그리고 카드가 묻는다
사용자가 새로 고침합니다. 그 후 Paseo는 다음 새로 고침까지 마지막 결과를 표시합니다.
실패한 가져오기를 다시 시도하지 마세요. 보고서에는 `refresh: "manual"`, 모든 클라이언트가 이를 알 수 있도록
값은 요청 시에만 변경됩니다. 검색은 여전히 모든 목록에서 실행되므로 계속 유지하세요. `discover()` 무료
비용이 많이 드는 전화.

공급업체가 요율 제한 등 언제 다시 물어봐야 하는지 알려줄 때 `Retry-After`, 반환
`{ status: "error", error, retryAt }` 와 `retryAt` ISO 시간으로. **Paseo 0.19.0 필요**;
이전 버전은 필드를 무시합니다. Paseo는 전화하지 않습니다 `fetch()` 이전에 해당 계정에 대해
`retryAt`, 사용자가 **새로고침**을 선택한 경우는 제외됩니다. 판매자에게 일찍 전화해서도 안 되는 경우
새로 고침하고 소스에서 대기 시간을 유지한 후 응답하세요. 이유를 넣어보세요 `error` 그리고 떠나
시간 초과: 사용량 카드가 다음까지 카운트다운됩니다. `retryAt`, 그리고 `paseo usage` 그것을 인쇄합니다. 다음보다 오래된 클라이언트
0.19.0만 표시 `error`.

내장 세션 경로:

| 소스                 | 세션                                       | 로그인 매장                                                                                                                                                    |
| ---------------------- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 클로드                 | `claude`                                      | `CLAUDE_CONFIG_DIR`또는 기본값입니다. macOS에서는 디렉터리의 키체인 항목이 우선합니다.                                                                 |
| 클로드                 | `pi`, `omp` 와 `anthropic/…` 모델          | 그 하네스의 Anthropic 로그인 스토어                                                                                                                           |
| 코덱스 | `codex` | `CODEX_HOME/auth.json` 또는 기본 위치의 파일을 사용합니다. 해당 파일이 없으면 `codex app-server`를 통해 키링에 저장된 로그인을 사용합니다. |
| 코덱스                  | `pi`, `opencode`, `omp` 와 `openai/…` 모델 | 해당 하네스의 OpenAI 로그인 스토어                                                                                                                              |
| 커서                 | `cursor`                                      | 커서 에이전트 `auth.json` 해당 세션의 경우 `XDG_CONFIG_HOME`, `APPDATA`, 또는 홈 디렉토리; macOS에서는 키체인이 아닌 경우 `AGENT_CLI_CREDENTIAL_STORE=file` |
| 뮤즈                   | `muse`                                        | 해당 세션의 자체 Muse 시작/구성                                                                                                                          |
| 기타 내장 소스 | 모두                                           | 세션 검색 없음                                                                                                                                           |

Claude는 Bedrock, Vertex 및 외국을 제외합니다. `ANTHROPIC_BASE_URL` 세션. Codex는 세션을 제외합니다.
와 `OPENAI_BASE_URL` 설정합니다. 커서는 인증하는 세션을 제외합니다. `CURSOR_API_KEY` or
`CURSOR_AUTH_TOKEN`.

안정적인 계정 키 사용: 1~128자 `[A-Za-z0-9._-]`. 계정을 식별하거나
할당량을 측정하고 토큰 순환을 유지하는 조직입니다. 자격 증명이나 원시를 사용하지 마십시오
이메일을 열쇠로 삼으세요. 사용 `hashAccountKey()` 민감한 안정적인 신원 또는 매장 찾기를 위해
계정 메타데이터를 사용할 수 없습니다. 레이블은 자신의 신원을 밝히지 않고도 계정에 이름을 지정할 수 있습니다.

기본 설정 순서대로 로그인을 반환하고 설정합니다. `harness` 소유 하네스의 표시 이름(예:
Codex, OpenCode, Pi 또는 OMP. 데몬은 입력을 불투명한 것으로 처리하고 입력에서 레이블을 파생하지 않습니다.

호스트 전체 사용 모달 그룹은 동일한 키를 사용하여 하나의 계정 카드에 로그인하고 시도합니다.
동시에 결과를 선택할 때 검색 순서를 선호합니다. 로그인이 반환되는 경우
`available`, 오류가 없는 사용법을 보여줍니다. 모두 실패하면 다음이 표시됩니다.
모든 로그인 오류는 하네스 레이블 및 자체 해결 방법과 함께 별도의 줄에 표시됩니다.
검색 실패는 데몬에 의해 기록되며 카드를 생성하지 않습니다.

창 이름은 공급자 데이터(명시적 기간, 명명된 API 필드 등)에서 가져와야 합니다.
`five_hour` or `weekly`또는 공급자의 자체 기간 이름입니다. 응답 슬롯 및 카운트다운 재설정
기간을 설정하지 마십시오. 제공자가 이를 생략하는 경우 "Rolling" 또는 "Rolling"과 같은 중립적인 이름을 사용하십시오.
"기본 제한" 및 어댑터 옆에 누락된 메타데이터를 설명합니다.

숫자 기간의 경우 다음을 사용합니다. `windowFromReportedDuration()` 에서
`@getpaseo/plugin/server/usage` (Paseo 0.11+). 보고된 초를 통과하거나 `null`, 중립
`unknown` 신원 및 이름, 선택적 고정 할당량 `scope`. 도우미는 ID를 파생하고,
라벨과 짧은 라벨을 함께; 기간 레이블 재정의를 허용하지 않습니다. 명명된 API 기간의 경우
사용하다 `windowFromUsedPct()` 해당 필드에 의해 정당화된 이름을 사용합니다. 세트 `durationSeconds` 언제
기간은 알려진 고정 길이를 갖습니다. 사용량 세부정보는 재설정 시간 및
할당량이 재설정될 때까지 지속될지 여부를 추정하기 위한 최신 판독값입니다. 소스가 반환되는 경우
이전 판독값에는 측정 시간을 보고서의 ISO 타임스탬프로 포함시킵니다.
`observedAt` 필드.

창 ID는 할당량 범위 및 기간을 식별하며 응답 위치, 활용도 또는 기간을 식별하지 않습니다.
즉시 재설정. 공급자의 안정적인 기능 ID에 따른 범위 모델별 할당량(다음으로 대체)
ID가 없을 때 보고된 제한 이름입니다. 슬롯 이동 및 표시 이름 전체에서 ID를 유지합니다.
변화. 이전의 모호한 ID를 다른 기간에 별칭으로 지정하지 마십시오. 저장된 핀은 소스 및
모든 계정에 걸쳐 창 ID가 있으므로 사용자는 수정된 창을 다시 선택해야 합니다.

`summary: true` 사용자가 핀을 사용자 정의할 때까지 소스 기본값을 선택합니다. 앱이 하나를 계산합니다.
카드, 사이드바 및 토글에 대한 효과적인 선택입니다. 첫 번째 편집에서는 해당 기본값의 스냅샷을 찍습니다.
명시적으로 비어 있는 선택 항목은 비어 있는 상태로 유지됩니다.

크레딧이나 지출 등 사용자가 보고 싶어할 수 있는 모든 수치를 잔액이 아닌 잔액으로 보고합니다.
세부 사항. 사용자는 소스 및 잔액 ID를 기준으로 창 옆 사이드바에 잔액을 고정할 수 있습니다.
같은 방식으로; 세부정보는 텍스트이며 고정되지 않습니다. 균형을 줘 `shortLabel` 창문처럼,
와 같은 `"cr"`, or `""` 달러 금액처럼 단위가 이미 이름을 지정한 경우.

선택한 매장을 다시 읽어보세요. `fetch()` 따라서 CLI의 토큰 순환이 적용됩니다. 발견하면
특정 계정의 경우 입력에 해당 ID를 전달하고 사용량을 반환하기 전에 확인하세요.
상점이 사라지거나 로그인으로 인해 계정이 변경되면 발생합니다. 다음 발견은 카드를 업데이트합니다.
CLI만 새로 고침 토큰을 사용하거나 자격 증명 저장소를 작성해야 합니다.

사용 `unavailable(problem)` 기존 로그인이 할당량을 제공할 수 없는 이유를 설명합니다. 그것은
문제; 인수가 없는 형식은 없습니다. `expiresAt` ISO 타임스탬프입니다. 거부된 로그인은 다음과 같습니다.
업스트림 HTTP 상태. `refreshedBy` 다음과 같은 CLI 이름입니다. `claude`, `codex`, `opencode`, `omp`, or
`pi`. Paseo는 구제 문장을 소유하고 있습니다. 여기에 지침이나 사용자가 접하는 문장을 넣지 마세요.
필드. 에 대한 `no_quota`, `detail` 그대로 표시됩니다.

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

내장된 Claude 검색은 macOS Keychain 로그인을 선호하고 Claude Code 자격 증명을 사용합니다.
키체인이 비어 있는 경우에만 파일을 저장하세요. `CLAUDE_CONFIG_DIR` 해당 파일의 디렉토리를 선택합니다. 새로운 토큰
OAuth 프로필의 계정 및 조직 ID를 사용합니다. 만료되거나 거부된 프로필은 로케이터를 사용합니다.
해시시. Codex는 Codex CLI, OpenCode, Pi, OMP 및 저장된 ChatGPT 계정 ID별 그룹을 선호합니다.
메타데이터 또는 JWT 클레임. Pi 및 OMP 로그인은 만료되어도 계속 검색 가능합니다. OMP에는 다음이 필요합니다.
`node:sqlite`.

`usage.list_reports` 요청된 에이전트의 계정을 검색합니다. 호스트 전체 요청이 검색됩니다.
기본값을 설정하고 Paseo가 이미 쿼리한 에이전트를 다시 방문합니다. 보고서가 포함된 요청
ID는 기존 검색 입력을 사용하여 알려진 보고서를 가져옵니다. 보고서는 5분 동안 캐시됩니다.
기본적으로; 자동 소스를 설정할 수 있습니다 `cacheTtlMs` 다른 캐시 창을 선택합니다.
세트 `forceRefresh` 해당 캐시를 우회합니다. 항목은 수행 `id`, `account.label`, 그리고 `fetchedAt`.
실패한 계정에는 선택 사항도 있습니다.
`loginErrors` 항목 `harness` 로그인할 때마다 실패했어요 `report`. 클라이언트가 기능을 제어합니다.
on `server_info.features.usageSources`. 나이가 많은 `provider.usage.list` RPC는 동일한 보고서를 매핑합니다.
0.10 클라이언트의 경우 문제를 `error` 문자열.

소스 아이콘은 공급자 아이콘과 동일한 규칙을 갖는 파일 경로입니다.

## 작업트리 관리자 {#worktree-managers}

**Paseo 0.17이 필요합니다.** 다음에서 작업 트리 관리자를 등록하세요. `index.server.ts` 와
`server.registerWorktreeManager()` Worktrunk와 같은 외부 도구가 생성을 소유해야 하는 경우,
Paseo를 실행하는 대신 Git 작업 트리 제거 및 복원 `git worktree add` 그리고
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

- **Create**는 결국 실행됩니다. `worktree.create.before` 후크와 그 이전 `worktree.create.after`.
  모든 관리자는 각 생성 요청에 대해 120초를 공유합니다. 반환 `{ type: "created", path }` to
  클레임 생성. 당신이 돌아 오면 `undefined`, Paseo는 다음 관리자를 시도하거나 내장 Git을 사용합니다.
  분기를 위해 Paseo는 다음과 같이 해결합니다. `baseRef` 이전에 원격 추적 시작 참조를 새로 고칩니다.
  매니저한테 전화해. 가져오기가 실패하면 Paseo는 캐시된 참조를 사용합니다. 언제 `request.untrusted` is `true` (에 대한
  예를 들어 포크 변경 요청) 저장소 정의 후크를 건너뜁니다. Paseo는 그것을 확인합니다 `path` is a
  이름이 지정된 브랜치에 동일한 저장소의 안전하고 새로 생성된 Git 작업 트리를 기록합니다.
  체크아웃됨 `HEAD` 지점(관리자는 지점을 정규화하거나 고유하게 이름을 지정할 수 있으며
  새로운 지점 `branch-off`), 비교 기반 메타데이터 및 시드를 작성합니다. `paseo.json`. Paseo는
  실패한 채택 또는 이후 생성 단계를 롤백하기 위한 반환된 경로입니다. 콜백이 발생하거나
  해당 신호가 반환되기 전에 중단되면 관리자는 해당 신호가 포함된 모든 작업 트리를 정리할 책임이 있습니다.
  생성되었습니다. 관리자가 생성한 작업 트리에서는 첫 번째 에이전트 분기 자동 이름 바꾸기를 건너뜁니다.
- **제거**는 선택 사항이며 Paseo 실행 후 작업공간 아카이브 및 생성 롤백 시 실행됩니다.
  `paseo.json` 분해 및 저장 `refs/paseo/kept-commits/<sha>` 복원을 위해. 반환
  `{ type: "removed" }` 디렉토리를 제거한 후 또는 `undefined` Git으로 돌아갑니다. 언제
  `untrusted` is `true` (예: 포크 변경 요청) 또는 `repoRoot` is `null`, 건너뛰기
  저장소 정의 후크 및 실행 대상 `repoRoot` 가능한 경우. Paseo 노선 제거
  작업 트리를 생성하고 해당 플러그인이 비활성화되거나 제거되면 Git으로 대체되는 플러그인입니다.
  Paseo는 연결된 다른 Git 작업 트리가 포함된 경우 디렉토리를 유지합니다. 독립형 클론 및
  하위 모듈은 일반적인 제거를 따릅니다. 아카이브 중에 디렉토리 내에 중첩된 활성 작업공간
  또한 디스크에 보관합니다. 120초 후에 콜백이 발생하거나 시간 초과되면 Paseo는 Git을 건너뜁니다.
  대체. 보관 중에 Paseo는 콜백 실패를 기록하고 작업공간을 계속 보관합니다.
  콜백이 남긴 모든 파일은 디스크에 남아 있습니다.
- **복원**은 선택사항이며, 워크트리 디렉토리가 삭제된 워크스페이스의 아카이브를 해제할 때 실행됩니다.
  녹음된 내용을 수신합니다. `path` 다시 생성된 작업 트리가 차지해야 하는 `target` (`branch`,
  `commit`, or `from-base`) 및 `untrusted`. 반환 `{ type: "restored", path }` or `undefined` to
  Git으로 돌아가세요. Paseo는 체크아웃이 요청된 브랜치, 분리된 커밋 또는
  요청된 기본 커밋의 새 분기. 생성과 동일한 정리 규칙이 적용됩니다. 언제
  `restore` Git으로 대체되고 Paseo는 작업공간의 관리자 소유권을 지웁니다.
  따라서 후속 아카이브에서도 Git을 사용합니다.

전체 보기 [작업 트렁크의 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/worktrunk).

## 터널 제공자 {#tunnel-providers}

**Paseo 0.18이 필요합니다.** 다음에서 터널 공급자를 등록하세요. `index.server.ts` 와
`server.registerTunnelProvider()` 로컬 HTTP를 전환하려면 `host:port` 공개 HTTPS URL로 타겟팅합니다.
등록은 공급자 등록을 취소하고 활성 상태를 닫는 정리 함수를 반환합니다.
노출.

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

- `id` 일치해야 함 `/^[a-z][a-z0-9._-]*$/` 설치된 플러그인과 내장된 플러그인 전체에서 고유해야 합니다.
- `status({ paseo, signal })` 공급자가 이 호스트에서 터널을 열 수 있는지 확인합니다. 반환
  `{ status: "available", detail? }` or `{ status: "unavailable", reason, installUrl?, fixHint? }`.
- `open(target, { paseo, signal, report })` 까지 하나의 노출을 소유합니다. `signal` 중단 또는 터널
  닫힙니다. `target` 운반하다 `{ id, host, port, label?, slug? }`.
- 전화 `report(event)` 노출이 상태를 변경함에 따라:
  - `{ type: "connecting", detail? }`
  - `{ type: "ready", url, stability?: "ephemeral" | "stable", detail? }`
  - `{ type: "reconnecting", reason? }`
  - `{ type: "error", message, recoverable?: boolean }`
  - `{ type: "closed", reason? }`
- 유지 `open()` 터널이 유지되는 동안 보류 중입니다. 언제 `signal` 중단, 하위 프로세스 중지 또는
  원격 규칙, 보고 `{ type: "closed" }`, 해결합니다. 만약에 `open()` 던지거나 나가기 전에
  보고 `ready`, Paseo는 노출에 실패하고 깨끗하게 제거됩니다.

전체 보기 [터널 제공자 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/tunnel-provider).

## 인증 소스 {#authentication-sources}

연결된 제공업체의 경우 **설정 → 호스트 → 제공업체**를 열고 제공업체를 선택하세요. 그 계정
섹션에는 공급자 가용성과 별도로 소스 상태가 표시됩니다. 다음 경우 로그인 방법을 선택하세요.
둘 이상이면 소스의 지침, 브라우저 링크, 코드 또는 입력 프롬프트를 따르십시오.
장치에서 링크가 열립니다. 진행 상황을 확인하려면 동일한 제공업체로 돌아가세요. 페이지를 떠나는 것은
로그인을 취소하지 마세요. **로그인 취소**는 너무 늦은 저장을 포함하여 호스트의 결과를 보고합니다.
취소합니다. 연결 끊기는 소스의 저장된 로그인을 지웁니다. 선택적 취소는 원격 취소도 요청합니다.

앱은 복구 시도 및 제출된 프롬프트 ID를 유지하며 콘텐츠에 응답하거나 이의를 제기하지 않습니다.
Reconnect는 동일한 시도를 관찰합니다. 호스트 재시작 또는 만료 결과 후 계정 상태 확인
다시 시도하기 전에. 확인되지 않은 답변은 재전송되지 않습니다. 시간 초과된 저장이 계속 실행 중일 수 있습니다.
거부된 재시도는 복구 ID를 보존하고 기다렸다가 명시적으로 재시도해야 함을 설명합니다.
소스 로그인은 바이너리, 플랫폼 또는 구성 준비를 설정하지 않습니다. 제공업체 이용 가능
효과적인 구성을 통해 연결된 소스에 로그인할 필요가 없습니다.

사용 [CLI 인증 명령](/docs/reference/cli#paseo-auth) 소스를 연습하려면
앱 UI 없이.

여러 백엔드에서 동일한 로그인이 필요한 경우 서버 플러그인에 인증소스를 등록하세요.
패널 백엔드, 사용 소스 또는 에이전트 공급자는 다음을 통해 자격 증명을 사용합니다.
`server.authentication.acquire()`. 다음에서 계약 가져오기 `@getpaseo/plugin/server/authentication`
or `@getpaseo/plugin/server`. 원격 클라이언트는 확인해야 합니다.
`server_info.features.pluginAuthentication` 수명 주기 작업을 사용하기 전에

소스는 스토리지, 공급업체 요청, 유효성 검사, 갱신 잠금 및 원격 해지를 소유합니다. 선택
메모리, 파일, 공급업체 SDK 저장소 또는 플러그인에 적합한 다른 저장소입니다. Paseo는 로그인을 소유합니다.
시도, 제시, 소유권, 취소 및 운송. 소스 ID는 전체에서 고유합니다.
호스트이며 공급자 및 사용 소스 ID와 독립적입니다. 각 소스는 하나의 현재 로그인을 나타냅니다.

저장소에서 실행 가능한 두 가지 예제로 시작하세요. `plugin-examples/authentication-source`
메모리 전용 합성 자격 증명을 생성합니다. `plugin-examples/authentication-consumer` 그들을 획득
별도의 서버 작업자에서 다음을 통해 인사말을 반환합니다. `authentication.summary`. 공급자
등록은 연결을 보여주고 에이전트를 실행하지 않는다고 보고합니다. 예시 URL과
코드에는 공급업체 로그인 동작이 없습니다. 합성 예제에 실제 자격 증명을 입력하지 마십시오.

소스를 등록하세요 `index.server.ts` 구현을 유지하세요. `server/`:

```ts
import type { PluginServerContext } from "@getpaseo/plugin/server";
import { createSource } from "./server/source";

export default function contribute(server: PluginServerContext) {
  const registration = server.registerAuthenticationSource(createSource());
  // Call registration.changed() when your own storage watcher detects a login change.
  return () => {};
}
```

전체 소스 계약은 다음과 같습니다.

```ts
interface CredentialType<T extends JsonValue> {
  id: string;
  schema: ZodType<T>;
}

type AuthProblem =
  | { status: "sign_in_required"; reason: "missing" | "expired" | "rejected" }
  | { status: "error"; message: string }
  | { status: "unavailable"; message: string };

type AuthStatus =
  | {
      status: "connected";
      accountLabel?: string;
      expiresAt?: string;
      via?: "login" | "env_override";
      envKey?: string;
    }
  | AuthProblem;

type CredentialResult<T> = { status: "available"; value: T; expiresAt?: string } | AuthProblem;

type AuthAction =
  | { type: "open_url"; url: string; label: string }
  | { type: "show_code"; code: string; instruction: string }
  | { type: "copy_command"; command: string; label: string };

interface AuthStep {
  message: string;
  actions: readonly AuthAction[];
  expiresAt?: string;
}

interface AuthContext {
  signal: AbortSignal;
}
interface AuthFlowContext extends AuthContext {
  readonly isLocalClient: boolean;
  publish(step: AuthStep): void;
  requestInput(
    step: AuthStep & {
      input: { label: string; secret: boolean };
    },
  ): Promise<string>;
  commit(save: () => Promise<void>): Promise<void>;
}

interface AuthenticationSource<T extends JsonValue = never> {
  id: string;
  label: string;
  icon?: string;
  credential?: CredentialType<T>;
  credentialBindingKey?: string;
  methods: readonly { id: string; label: string }[];
  status(context: AuthContext): Promise<AuthStatus>;
  authenticate(methodId: string, flow: AuthFlowContext): Promise<void>;
  acquire?(context: AuthContext & { forceRefresh: boolean }): Promise<CredentialResult<T>>;
  disconnect(context: AuthContext): Promise<void>;
  revoke?(context: AuthContext): Promise<void>;
}
```

`JsonValue` JSON 호환 데이터입니다. `ZodType` 에서 온다 `zod`. 메소드에는 고유한 ID가 있으며
최소한 하나의 항목. 둘 다 생략 `credential` 그리고 `acquire` CLI 또는 런타임이 있는 로그인 전용 소스의 경우
디스크에서 자체 자격 증명 저장소를 관리합니다. 소비자가 구조화를 획득하면 두 가지를 함께 제공합니다.
자격 증명을 통해 `server.authentication.acquire()`. 선택적으로 설정 `credentialBindingKey` 언제
여러 소스가 동일한 기본 자격 증명 저장소를 공유하므로 로그인, 연결 끊기, 취소 및 변경
알림은 형제 소스와 연결된 공급자를 함께 직렬화하고 무효화합니다. 세트
`via: "env_override"` 와 `envKey` 환경 변수가 로컬 로그인 상태를 재정의하는 경우
UI 및 CLI는 로컬 로그인 또는 연결 해제 제어를 제시하지 않고 활성 재정의를 보고합니다.
`icon`는 제공되는 경우 공급자 아이콘이 있는 플러그인 관련 SVG 경로입니다.
위의 제한 사항. 메타데이터, 상태 및 문제 메시지는 공개 표시 데이터입니다. 안전하게 사용하세요
해당 필드에는 원시 공급업체 응답, 토큰, 로그인 URL 또는 확인 코드가 포함되지 않습니다.
의도적인 로그인 안내를 위해 `AuthenticationError` 에서
`@getpaseo/plugin/server/authentication` (또한 다음으로 수출됨 `/server`):

```ts
import { AuthenticationError } from "@getpaseo/plugin/server/authentication";
// Inside authenticate(), after checking a vendor response:
throw new AuthenticationError("Team policy forbids API keys. Contact your administrator.");
```

비어 있지 않은 메시지(최대 1024자)가 시작 시도의 메시지가 됩니다. `error`, 때에도
이전 로그인은 계속 연결되어 있습니다. 자격증명이 필요 없는 표시 텍스트를 작성합니다. 원시 공급 업체를 포장하지 마십시오
이 유형에서는 예외입니다. 분류되지 않은 오류는 호스트 소유 오류 메시지를 생성합니다.

### 자격 증명 형식 및 획득

자격 증명 유형 ID는 문서화된 형식과 의도된 백엔드/권한을 지정합니다.
`example.user-api-key.v1`. 소비자에게 유용한 자료(API 키, 서명된 값,
액세스 토큰, 계정 ID, 백엔드 URL 또는 헤더 레코드. 새로 고침 토큰 유지, 공급업체 로그인
소스 내부의 세션, OAuth 검증자 및 스토리지 로케이터. 두 작업자 모두 유효성을 검사합니다.
로컬 스키마가 있는 자격 증명. 유형 ID와 스키마 불일치는 프로그래밍 오류입니다.
스키마 및 저장 콜백은 워커 전체에 걸쳐 직렬화되지 않습니다.

`flow.isLocalClient` is `true` 클라이언트가 데몬의 루프백에 직접 연결된 경우에만
없는 인터페이스 `--no-open` (`isLocalClient: false`); 릴레이, 모바일, 라우팅 및 비루프백
연결은 항상 참조 `false`. SSH 포트 전달 또는 로컬 역방향 프록시를 명심하세요.
데몬 호스트의 루프백을 통해 도착하므로 처리하십시오. `isLocalClient` 증거가 아닌 UX 힌트로
사용자의 브라우저는 데몬 시스템에서 실행됩니다. 게시 `open_url`, `show_code`, 그리고 `copy_command`
클라이언트의 지역성과 흐름에 적합한 조치를 취합니다. 통화 대상 `server.authentication.acquire()`
로그인 전용 소스 반환에 대해 `{ status: "unavailable", message: ... }`.

```ts
import { z } from "zod";

const credential = {
  id: "synthetic.example-key.v1",
  schema: z.object({ key: z.string(), displayName: z.string() }),
};
const result = await server.authentication.acquire({
  sourceId: "synthetic-auth",
  credential,
  forceRefresh: false, // optional, defaults to false
  signal: lifetime.signal, // optional caller cancellation
});
if (result.status === "available") {
  // Use result.value.key for a backend request; return derived view data to the app.
}
const removeListener = server.authentication.onChanged("synthetic-auth", () => {
  // Invalidate your own cached view data. Notification contains no credential.
});
```

`acquire()` 사용 가능한 자격 증명을 반환해야 합니다. 필요할 때 갱신하거나 반환하세요.
`sign_in_required`. `expiresAt` 새로 고침이 아닌 유용한 자격 증명에 대한 ISO UTC 타임스탬프입니다.
토큰. 타임스탬프가 없다는 것은 수명을 알 수 없음을 의미합니다. `status()` 알려진 만료 또는
연결된 자격 증명이 거부되었습니다. 호스트는 게시된 만료 시 연결 상태를 제거하고
상태를 다시 확인합니다. 사용 시 획득하며 유휴 계정을 무기한 갱신하지 않습니다.

실제 업체 인증 거부 후 전화 `acquire({ ...request, forceRefresh: true })`
해당 작업을 최대 한 번만 다시 시도하세요. 소스는 거부된 값을 재검증하거나 교체해야 합니다.
갱신할 수 없는 경우 로그인이 필요합니다. 네트워크 오류 또는 HTTP 5xx 후에 강제로 새로 고치지 마십시오.
금고를 반납하세요 `error` 네트워크에 장애가 발생하면 저장된 로그인을 보존합니다. 소스 소유
다른 프로세스와의 조정을 포함한 단일 비행 갱신 및 보관 잠금.

누락되거나 로드되지 않은 소스 반환 `unavailable`. Acquisition은 발신자 취소 및
소스 수명. 로그인 완료, 연결 해제, 재확인 상태 자동 취소가 완료되었습니다. 전화
등록의 `changed()` 해당 작업 이외의 저장소 변경 사항. 알림이 무효화됩니다
연결된 공급자 상태/카탈로그 및 서버 소비자에게 알립니다. 그들은 토큰을 전달하지 않습니다.

### 단계 제시 및 저장

`publish()` 현재 단계를 대체합니다. 브라우저 전달을 위한 HTTP(S) URL을 게시합니다. `show_code`
입력할지, 비교할지, 아니면 둘 다를 설명하는 지침이 포함된 작업입니다. 소스코드 소유
폴링, 콜백 구문 분석, 상태/PKCE 확인 및 토큰 교환. 단계에서는 최대 8개의 작업이 허용됩니다.
메시지, 레이블, URL, 코드 및 명령 길이는 프로토콜에 따라 제한됩니다. 단계는 없음
HTML 또는 실행 가능한 작업.

사용 `requestInput()` 텍스트 또는 비밀 입력용. 호스트는 프롬프트 ID를 할당하고 하나의 답변을 수락합니다.
정확한 프롬프트를 위해. 순차적 프롬프트는 고유한 ID를 받습니다. 단계를 교체하면 해당 단계가 거부됩니다.
뛰어난 입력 웨이터; 오래되고 중복된 답변은 결코 다른 프롬프트를 만족시키지 않습니다. 자동인 경우
완료는 수동 대체를 경주하고 대체 약속의 거부를 처리합니다. 프롬프트 값 절대
관찰 또는 일상적인 호스트 로그에 나타납니다. 단계의 선택적 만료는 자격 증명과 별개입니다.
만료되며 시도 기한을 연장할 수 없습니다.

이전 로그인을 바꾸지 않고 보류 중인 자격 증명을 준비하고 확인합니다. 그런 다음 전화
`flow.commit(async () => { /* atomically save the staged credential */ })`. 콜백이 실행됩니다.
호스트 승인 후 소스 작업자 내부. 입학 거부 커밋 전 취소
콜백을 호출하지 않고. 완료 중에 취소가 반환됩니다. `too_late`; 마무리하다
원자 저장. 저장이 실패하면 시도 실패가 발생하고 호스트는 소스 상태를 다시 확인합니다.

공개 마무리 시간 초과는 저장이 중지되었음을 입증하지 않습니다. 소스 호출이 남아 있는 동안
비행 중, 신규 로그인, 연결 끊기 및 취소 차단 상태 유지 및 반품 취소 `too_late`. 는
늦게 완료된 후에도 시도가 실패한 상태로 유지됩니다. 소스 상태는 실제 저장된 로그인을 보고합니다.
작업이 해결될 때까지 기다리거나 소스 플러그인을 다시 로드하여 작업자를 폐기한 후 재시도하세요.
퇴직한 직원에게 미해결 변이가 있는 경우 원본 ID를 다시 등록할 수 없습니다. 갈래
작업자는 정상적인 종료/종료 경로를 사용합니다. 진행 중인 기본 제공 작업자는 해당 작업을 해결해야 합니다.
종료가 완료되기 전에 콜백합니다. 중단 신호는 쓰기가 중지되었음을 확인하지 않습니다.

저장 중 프로세스 충돌로 인해 상태를 다시 읽을 때까지 중단되거나 알 수 없는 결과가 발생합니다. 거기
충돌 시 정확히 한 번만 보장되지는 않습니다. 벤더 민트 기간 동안 취소해도 여전히 잔액이 남을 수 있습니다.
사용되지 않은 원격 자격 증명; 로컬 취소는 원격 취소를 약속하지 않습니다. 존중하다
흐름의 `signal` 폴링 및 기타 소스 작업에서.

### 공개 수명주기 및 소유권

`PaseoApi.authentication` 다음과 같은 안전한 수명주기 방법을 제공합니다.
`server_info.features.pluginAuthentication`:

| 방법                                   | 결과 및 권한                                                                          |
| ---------------------------------------- | --------------------------------------------------------------------------------------------- |
| `listSources()`                          | `{ sources }`, 필요하다 `daemon.read`; 메타데이터/상태만                                   |
| `observeSources({ signal? })`            | 소유한 소스 구독, 동일한 권한                                                     |
| `start(sourceId, methodId)`              | `{ attempt }`, 필요하다 `daemon.manage`                                                       |
| `observeAttempt(attemptId, { signal? })` | 소유 시도 구독, 필요 `daemon.manage` 및 일치하는 시작 주체/클라이언트 |
| `input(attemptId, promptId, value)`      | `{ attempt }`, 동일한 시도 권한                                                         |
| `cancel(attemptId)`                      | `{ attempt, outcome }`, 동일한 시도 권한                                                |
| `disconnect(sourceId)`                   | 필요하다 `daemon.manage`; 로컬 로그인을 지웁니다                                                  |
| `revoke(sourceId)`                       | 필요하다 `daemon.manage`; 소스 구현에 대해서만 제공됩니다. `revoke`                     |

소유한 구독 노출 `ready`, `subscribe({ snapshot, update, error? })`, 그리고 `release()`.
다시 연결한 후 새로운 스냅샷을 복원합니다. 소스 업데이트 사용
`authentication.sources.update`; 업데이트 사용 시도 `authentication.attempt.update`.
해당 와이어 작업 사용 `authentication.<operation>.request/response`, 와
`list_sources` 그리고 `observe_attempt` 관찰을 위해. 공개 인수 RPC가 없으며,
클라이언트 획득 방법 또는 MCP 자격 증명 내보내기 도구.

시도 스냅샷에는 다음이 포함됩니다. `id`, `sourceId`, `methodId`, `state`, 그리고 `deadline`, 그리고 현재
`step`, 선택사항 `prompt`, 또는 안전 `error`. 상태는 `starting`, `waiting`, `finishing`,
`succeeded`, `failed`, `cancelled`, 그리고 `expired`. 소스당 하나의 활성 시도가 존재합니다. 반복됨
소유자에 의한 시작은 동일한 시도를 반환합니다. 다른 소유자가 통화 중임을 수신합니다. 도전 관찰
답변에는 원래 주체 및 클라이언트 ID가 필요하므로 시도 ID를 아는 것은
액세스. 해당 ID로 다시 연결하면 시도가 유지됩니다. 뷰를 해제해도 뷰가 취소되지는 않습니다.

시도는 종료되기까지 최대 10분 동안 지속됩니다. 인정 저장 30 초를 얻을
마무리 창. 상태를 확인하라는 지시와 함께 응답하지 않는 저장이 실패합니다.
호스트는 스토리지 커밋 여부를 설정할 수 없기 때문입니다. 최종 결과는 5번 남았습니다
분; 시간 초과된 승인된 쓰기는 해결될 때까지 시도를 유지한 후 5분 동안 유지합니다.
호스트는 최대 100번의 시도를 유지합니다. 작업자 언로드는 보류 중인 시도를 중단합니다. 데몬
다시 시작하면 이를 삭제하고 소스는 상태를 통해 저장된 로그인을 재발견합니다.

취소 결과는 다음과 같습니다. `cancelled`, `too_late`, 그리고 `terminal`. 터미널 시도의 반복된 취소
유지된 결과를 반환합니다. 연결 해제/취소는 다른 소유자의 활성 시도를 방해할 수 없습니다.
또는 인정된 세이브. 취소는 로컬 연결 해제 전에 원격으로 실행됩니다. 실패하면 로컬 상태가 유지됩니다.
소스에서 안전한 실패 메시지를 노출하고 로컬 연결 끊김을 독립적으로 사용할 수 있도록 유지합니다.

### 공급자 연계 및 신뢰

공급자 등록에 선택적 메타데이터를 추가합니다.

```ts
server.registerProvider({
  ...provider,
  authentication: {
    sourceId: "synthetic-auth",
    credentialType: "synthetic.example-key.v1", // Optional for login-only sources.
  },
});
```

Linkage는 공급자 구성의 소스를 식별하고 상태/카탈로그가 변경되면 무효화합니다.
액세스 권한을 부여하지 않습니다. 모든 서버 플러그인은 이미 획득했습니다. 공급자는 다음을 통해 획득해야 합니다.
자격 증명이 필요한 상태, 카탈로그 및 세션 요청에 대해 동일한 인터페이스. Paseo는
공급자 환경 변수에 자격 증명 값을 삽입하지 마십시오. 바이너리/플랫폼/구성
가용성 및 외부 자격 증명 재정의는 공급자 소유로 유지됩니다. 효과적인 식별
소스 상태가 잘못 설명되지 않도록 별도로 재정의합니다.

자격 증명 획득은 스냅샷을 반환합니다. 연결을 끊거나 취소하면 이미 복사본을 지울 수 없습니다.
소비자에게 전달되며 호스트는 에이전트 또는 요청 실행을 중지하지 않습니다. 각 소비자가 소유한
요청/세션 수명을 확인하고 필요할 때 다시 획득합니다.

플러그인은 신뢰할 수 있고 샌드박스 처리되지 않은 코드입니다. 개인 작업자 IPC는 플러그인으로 인수를 수행합니다.
호스트가 할당한 ID입니다. 호스트 감사 항목에는 플러그인 ID, 소스 ID, 시간 및 결과가 포함됩니다.
자격 증명, 프롬프트 답변, 챌린지 URL 또는 코드는 절대 사용하지 마세요. 신뢰할 수 있는 플러그인은 의도적으로
자체 파일, 로그 또는 RPC를 통해 자격 증명을 노출합니다. 유형 ID와 개인 교통수단은 그렇지 않습니다.
샌드박스를 만듭니다. 백엔드 코드에서 획득을 유지하고 파생된 데이터만 클라이언트 표면에 반환합니다.

## 진입점 및 정리

각 현재 항목은 기본적으로 하나의 기여 함수를 내보내고 정리를 반환합니다. 클라이언트 항목
받다 `PluginClientContext`; 서버 항목 수신 `PluginServerContext`. 클라이언트 등록 방법은 헤더 버튼과 작성기 알약을 제외한 멱등성 제거 프로그램을 반환합니다.
반환 `{ update, remove }` 핸들. 항목 정리는 Paseo가 나머지 등록을 제거하기 전에 실행됩니다.

```ts
import type { PluginClientContext } from "@getpaseo/plugin/client";
import { Main } from "./client/main";

export default function contribute(client: PluginClientContext) {
  client.addScreen({ id: "main", title: "My plugin", Component: Main });
  return () => {};
}
```

정리는 비동기식일 수 있습니다. 플러그인에서 생성된 타이머, 감시자, 소켓 및 기타 리소스를 해제합니다. 영향을 받은 설치를 다시 로드하고 비활성화하고 제거합니다. 서버 플러그인을 중지하면 데몬 세션도 닫히고 하위 프로세스도 중지됩니다. 클라이언트 설치는 다음과 같습니다. [호스트 및 수명주기](#hosts-and-lifecycle), 일시적인 연결 해제 동안의 보존을 포함합니다.

### 서버 진입점 {#server-entry}

**미출시 API.** 플러그인을 게시하기 전에 `requirements.paseo`에 `server.dataDir`,
`server.host`와 비동기 서버 진입점을 도입한 릴리스 버전을 지정하세요.

서버 진입점은 `async`로 선언할 수 있습니다. 이곳에서 저장된 상태를 불러오거나 데이터베이스를 연 후
핸들러를 등록하세요.

```ts
// index.server.ts
import { appendFile } from "node:fs/promises";
import path from "node:path";
import type { PluginServerContext } from "@getpaseo/plugin/server";

export default async function contribute(server: PluginServerContext) {
  const log = path.join(server.dataDir, "starts.log");
  await appendFile(log, `${new Date().toISOString()} ${server.host.id}\n`);
  return () => {};
}
```

Paseo는 반환된 Promise가 완료되어야 플러그인이 준비된 것으로 처리합니다. Promise가 거부되거나 반환값이
정리 함수가 아니면 로드에 실패합니다. 서버 진입점의 제한 시간은 30초이며 그동안 데몬 시작도 대기하므로
느린 네트워크 작업은 백그라운드에서 실행하세요.

`server.dataDir`는 이 데몬에서 플러그인이 쓸 수 있는 디렉터리인
`<PASEO_HOME>/plugin-data/<pluginId>`입니다. 서버 진입점이 실행되기 전에 생성되며 Paseo는 이 디렉터리를 삭제하지 않습니다.
다시 로드하거나 비활성화하거나 업데이트하거나 제거해도 디렉터리가 남으므로 동일한 플러그인 ID로 다시 설치하면
기존 데이터를 사용할 수 있습니다.

`server.host`는 플러그인을 실행하는 데몬의 `{ id, label }`입니다. `id`는 클라이언트 코드가
`host.id`로 읽는 값과 동일합니다. `label`은 `paseo.hosts.list()`가 반환하는 호스트 이름입니다. 각 앱에서
저장된 호스트의 이름을 변경할 수 있으므로 클라이언트의 `host.label`과 다를 수 있습니다.

## 알림 {#notifications}

**Paseo 0.18이 필요합니다.** 전화 `server.notifications.send()` 서버 후크, RPC 핸들러 또는 백그라운드 감시자로부터 - 또는 `notifications.send()` 에서 [에이전트 도구](#attach-tools-to-agents) 통해 `AgentToolContext`— 자리를 비울 때 활성 데스크톱/웹 클라이언트 또는 모바일 푸시를 통해 사용자에게 알립니다.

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

### 입력 및 제한 보내기

| 필드   | 필수 | 제한/행동                                                                                                        |
| ------- | -------- | ----------------------------------------------------------------------------------------------------------------------- |
| `title` | 예      | 트리밍 후 비어 있지 않은 문자열; 더 길면 160자로 잘립니다.                                                 |
| `body`  | 예      | 잘린 문자열; 더 길면 500자로 잘립니다.                                                                  |
| `key`   | No       | 잘린 문자열(1~128자) 이미 열쇠 `sent` 지난 60초 동안 동일한 범위에서 반환 `deduplicated`. |
| `open`  | No       | 핸들러가 처리하지 않을 때 사용되는 선언적 탭 타겟(최대 256자 ID, 최대 1,024 UTF-8 바이트로 직렬화).       |
| `data`  | No       | 직렬화 시 최대 1,024 UTF-8 바이트의 일반 JSON 객체로 전달됩니다. `client.onNotificationOpen`.                       |

선언적 `open` 대상에는 클라이언트 항목이 필요하지 않습니다.

- `{ type: "agent", agentId: string }` 에이전트를 열고 집중합니다. 사용자가 이미 해당 에이전트를 보고 있을 때 Paseo는 [알림을 억제합니다](#suppressed-notifications).
- `{ type: "workspace", workspaceId: string }` 작업 공간을 엽니다.
- `{ type: "screen", screenId: string, params?: Record<string, string> }` URL 매개변수가 포함된 플러그인 화면을 엽니다.

여러 사람이 공유하는 호스트에서는 `open` 대상에 따라 알림을 받을 사용자도 결정됩니다. `agent` 또는 `workspace` 대상은 해당 대상을 열 수 있는 사용자에게만 알림을 전달합니다. `screen` 대상이거나 대상이 없는 알림은 특정 프로젝트, 작업 공간 또는 폴더에만 접근할 수 있는 사용자에게 전송되지 않습니다.

범위별로 중복 제거 및 속도 제한이 적용됩니다. 알림 `agent` 해당 에이전트에 대한 목표 수입니다. 다른 모든 알림은 플러그인에 포함됩니다. 두 명의 에이전트가 동일한 내용을 보낼 수 있습니다. `key`, 한 에이전트의 버스트가 다른 에이전트를 제한하지 않습니다. 모든 에이전트 대상 알림도 한도를 공유합니다. 즉, 버스트 60개, 매초 1개씩 다시 채워집니다.

`server.notifications.send()` 다음 중 하나로 해결됩니다.

- `{ status: "sent", notificationId: string }` 배달을 위해 데몬이 수락할 때. 수신을 확인하지 않습니다. 사용자가 음소거하거나 수신할 장치가 없을 수 있습니다.
- `{ status: "suppressed", reason: "focused" }` 사용자가 이미 에이전트를 보고 있는 경우 `open`.
- `{ status: "deduplicated" }` 언제 `key` 지난 60초 이내에 동일한 범위에서 전송된 알림과 일치합니다.
- `{ status: "rate_limited" }` 범위가 토큰 버킷을 초과하거나(10개 버스트, 6초마다 1개 다시 채우기) 에이전트 대상 알림이 공유 한도를 초과하는 경우입니다.

잘못된 필드입니다. 비어 있습니다. `title`, or `open`/`data` 1,024 UTF-8 바이트보다 크면 반환된 Promise를 거부합니다. 사용자는 **설정 → 알림**에서 모든 플러그인 알림을 음소거하거나 개별 플러그인을 음소거할 수 있습니다.

### 표시되지 않은 알림 {#suppressed-notifications}

Paseo는 다음 경우에만 알림을 표시하지 않습니다. `open.type` is `"agent"` 데스크톱이나 웹 앱은 다음 사항을 모두 충족합니다.

- 해당 에이전트에 표시되고 집중됩니다.
- 사용자가 지난 3분 동안 활동했습니다.

iOS 및 Android 앱은 포함되지 않습니다. 억제된 알림은 시스템 알림을 발생시키지 않으며 푸시를 보내지 않습니다. 비율 한도에 포함되며 소진되지 않습니다. `key`, 따라서 사용자가 시선을 돌린 후에도 동일한 전송이 전달됩니다. Paseo는 이를 다시 시도하지 않습니다.

### 클라이언트에서 알림 탭 처리

등록 `client.onNotificationOpen(handler)` in `index.client.tsx` 기반으로 맞춤형 탭 라우팅이 필요한 경우 `data`:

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

핸들러는 수신 `PluginCommandCapabilities` (`paseo`, `rpc`, `openScreen`, `composers`, `openSettings`), `navigation.openAgent`, `navigation.openWorkspace`, 그리고 `event: { type: "opened", notificationId, data }`. 등록 중 `onNotificationOpen` 해당 플러그인에 대한 모든 알림 탭의 소유권을 갖습니다. 알림 탭을 통한 콜드 실행 시 Paseo는 핸들러를 호출하기 전에 대상 호스트의 플러그인 카탈로그 로드가 완료될 때까지 기다립니다. 플러그인에 등록된 핸들러가 없거나 등록된 모든 핸들러가 발생하거나 카탈로그가 제 시간에 로드될 수 없는 경우 Paseo는 알림의 선언으로 돌아갑니다. `open` 목표. 참조 `plugin-examples/notifications`.

## 후크 {#hooks}

사용 `server.addHook(name, handler)` in `index.server.ts`. 연결된 앱이 없어도 플러그인이 활성화되어 있는 동안 후크가 실행됩니다. `addHook` Paseo 0.14부터 사용 가능합니다. 세트 `requirements.paseo` 당신이 빌드하는 릴리스에.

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

### 이름 지정 및 타이밍

이름은 다음과 같습니다 `subject.operation.position`: 주제, 작업, 다음 `before` or `after`. 이름은 수명 주기 위치를 식별합니다. Paseo가 대기하는지 여부는 아래 표에 표시된 후크별 속성입니다. `workspace` 모든 작업 공간을 포괄합니다. `worktree` git 작업 트리만 다룹니다. `terminal` Paseo가 작업 공간에서 시작하는 모든 터미널을 다룹니다. `command` 작업 트리 설정 및 해제 명령을 다룹니다.

- Paseo가 계속되기 전에 대기 후크가 완료됩니다. 유효하지 않은 데이터를 던지거나 반환하거나 30초를 초과하면 작업이 실패합니다. `Plugin <id> <hook> failed: …`. 요청 변경 후크 수신 `{ request }` 완전한 교체 요청을 반환하거나 `undefined`.
- [`workspace.archive.before`](#workspacearchivebefore)는 한 가지 예외입니다. 요청을 변경하는 대신 경고를 보고하고, 실패는 아카이브 실패 대신 경고가 됩니다.
- [결정 후크](#decision-hooks)도 예외입니다. 결정을 반환하며 필수 플러그인이 아니라면 실패를 무시합니다.
- 알림은 이벤트 객체를 수신하고 `Promise<void>`를 반환합니다. Paseo는 기다리지 않습니다. 플러그인에 대해 오류가 기록되고 작업이 계속됩니다. `agent.turn.before`는 턴이 시작될 때 발생하는 알림입니다.

모든 핸들러는 비동기 함수여야 합니다. 턴 완료에는 성공, 실패 및 취소가 포함되므로 `outcome`을 검사하세요. 권한 요청 완료는 보류 중인 요청의 모든 해결 방식을 포함하므로 `resolution`을 검사하세요.

에이전트 생성은 한 번만 이루어지며, `agent.create.before` 저장된 구성을 변경합니다. 열면 제공자 프로세스가 시작됩니다. 즉, 첫 번째 실행, 데몬 재시작 후 재개, 기록 읽기, 외부 세션 가져오기 또는 다시 로드가 시작됩니다. `agent.open.before` 매번 실행 전용 환경, 지침, 도구, MCP 서버 및 실행 랩을 제공합니다. 생성하면 에이전트가 열립니다. 기존 에이전트를 열어도 에이전트가 생성되지는 않습니다. 닫으면 실행 중인 인스턴스가 종료됩니다. 앱에서 탭을 여는 것은 별도의 작업입니다.

`worktree.create.after` 작업공간이 등록되기 전에 실행됩니다. 선행한다 `workspace.create.after`, 둘 다 첫 번째 에이전트보다 우선합니다. `agent.create.before` / `agent.open.before`.

#### 대기 중인 후크에서 일찍 반환

분리된 작업을 시작하고 작업을 즉시 계속해야 할 때 반환합니다.

```ts
server.addHook("worktree.create.after", async ({ worktree }) => {
  void warmCaches(worktree.path);
});
```

Paseo는 반환된 Promise만 볼 수 있으므로 분리된 작업은 오류 보고 및 취소가 발생하지 않습니다. `signal`.

#### 결정 후크 {#decision-hooks}

`agent.permission.before`, `agent.message.before`, `access.admit.before`, `access.policy.before`, `access.invitation.before`는 작업에 대한 결정을 반환합니다. 작업을 그대로 진행하려면 `undefined`를 반환하세요. Paseo는 플러그인 ID 순서로 결정 요청을 보내며 하나의 플러그인이라도 `deny`를 반환하면 거부합니다.

결정 후크는 **실패 시 허용(fail open)** 방식으로 동작합니다. 핸들러가 예외를 발생시키거나 잘못된 결과를 반환하거나 플러그인 처리 시간이 30초를 초과하면 Paseo는 오류를 플러그인 로그에 기록하고 해당 작업에 대해 그 플러그인이 내린 모든 결정을 무시한 채 진행합니다. [필수 플러그인](#required-plugins)의 경우 실패를 `deny`로 처리하므로 정책을 시행하는 플러그인은 필수로 지정하세요.

알 수 없는 필드가 있는 결과 또는 400자를 초과하는 `message`는 유효하지 않습니다.

### 후크 목록 {#hook-list}

| 후크                             | 기다림 | 페이로드                                                                                                                                                                               | 핸들러가 변경될 수 있음                                                     |
| -------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `workspace.create.before`        | 예   | `{ request }`                                                                                                                                                                         | 전체 생성 요청                                                  |
| `workspace.create.after`         | 아니요    | `{ workspace }`                                                                                                                                                                       |                                                                        |
| `workspace.archive.before` | 예 | `{ workspace }` | 변경할 수 없음. 강제 보관이 아닌 경우 작업을 차단하려면 `{ warnings }`를 반환하세요. |
| `workspace.archive.after`        | 아니요    | `{ workspace }`                                                                                                                                                                       |                                                                        |
| `worktree.create.before`         | 예   | `{ request }`                                                                                                                                                                         | 생성 옵션 및 대상                                       |
| `worktree.create.after` | 예 | `{ worktree }` | 작업 트리의 파일. 생성을 중단하려면 예외를 발생시키세요. |
| `agent.create.before`            | 예   | `{ request: { config, env?, metadata, workspaceId } }`                                                                                                                                | 다음을 제외하고 저장된 구성 `cwd`; `env`; `metadata`                           |
| `agent.create.after`             | 아니요    | `{ agent }`                                                                                                                                                                           |                                                                        |
| `agent.open.before`              | 예   | `{ request }`                                                                                                                                                                         | 실행 전용 `env`, `appendSystemPrompt`, `tools`, `mcpServers`, `wrap` |
| `agent.close.after`              | 아니요    | `{ agent }`                                                                                                                                                                           |                                                                        |
| `agent.archive.after`            | 아니요    | `{ agent, archivedAt }`                                                                                                                                                               |                                                                        |
| `agent.message.before`           | 예   | `{ request }`                                                                                                                                                                         | 아무것도 아님; [결정](#agentmessagebefore)을 반환합니다.                            |
| `agent.turn.before`              | 아니요    | `{ agent, turnId }`                                                                                                                                                                   |                                                                        |
| `agent.turn.after`               | 아니요    | `{ agent, turnId, outcome }`                                                                                                                                                          |                                                                        |
| `agent.permission.before`        | 예   | `{ agent, request }`                                                                                                                                                                  | 아무것도 아님; [결정](#agentpermissionbefore)을 반환합니다.                         |
| `agent.permission.after`         | 아니요    | `{ agent, requestId, resolution }`                                                                                                                                                    |                                                                        |
| `terminal.create.before` | 예 | `{ request }` | `env`, `wrap`. 거부하려면 예외를 발생시키세요. |
| `command.run.before` | 예 | `{ request }` | `env`, `wrap`. 거부하려면 예외를 발생시키세요. |
| `access.admit.before`            | 예   | `{ request }`                                                                                                                                                                         | 아무것도 아님; 세션을 좁힐 수 있는 [결정](#accessadmitbefore)을 반환합니다. |
| `access.policy.before`           | 예   | `{ request }`                                                                                                                                                                         | 아무것도 아님; [결정](#accesspolicybefore)을 반환합니다.                            |
| `access.invitation.before`       | 예   | `{ request }`                                                                                                                                                                         | 아무것도 아님; [결정](#accessinvitationbefore)을 반환합니다.                        |
| `access.admit.after`             | 아니요    | `{ outcome: "admitted", authMethod, sessionId, credentialId, resumed }` or `{ outcome: "rejected", authMethod, reason }`                                                              |                                                                        |
| `access.session.close.after`     | 아니요    | `{ sessionId, reason }`                                                                                                                                                               |                                                                        |
| `access.account.change.after`    | 아니요    | `{ action: "created" \| "updated", accountId, labelChanged, permissionsChanged }`, `{ action: "revoked", accountId }`, or `{ action: "credential_revoked", credentialId, accountId }` |                                                                        |
| `access.invitation.change.after` | 아니요    | `{ action: "created" \| "redeemed" \| "revoked", invitationId, targetAccountId }`                                                                                                     |                                                                        |
| `access.policy.change.after`     | 아니요    | `{ previousMode, mode, previousRelayRequiresAuth, relayRequiresAuth, enrolledCredentialId }`                                                                                          |                                                                        |
| `access.denied.after`            | 아니요    | `{ operation, requirement, reason }`                                                                                                                                                  |                                                                        |

### 공유 페이로드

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

| 필드        | 모양/의미                                                                                     |
| ------------ | --------------------------------------------------------------------------------------------------- |
| `background` | `true` 한 동안 [백그라운드 에이전트](#background-agents)                                                 |
| `untrusted`  | `true` 포크 변경 요청과 같이 작업공간이나 작업 트리가 신뢰할 수 없는 소스에서 나온 경우 |
| `turnId`     | 공급자 보고 `string` or `null`; 재개된 세션 전체에서 고유함                                |
| `timeline`   | 더 이상 사용되지 않음, 항상 `[]`; SDK로 기록을 가져옵니다.                                                |
| `request`    | SDK `AgentPermissionRequest`; `kind` is `tool`, `plan`, `question`, `mode`, or `other`              |
| `resolution` | SDK `AgentPermissionResponse`                                                                       |
| `archivedAt` | 타임스탬프 문자열                                                                                    |

### 메타데이터

에이전트와 작업공간은 다음을 수행합니다. `metadata` 플러그인 데이터에 대한 기록입니다. 키는 문자열이고 값은 JSON 값이며 Paseo는 키를 읽지 않고 레코드를 저장합니다. 플러그인이 충돌하지 않도록 키에 플러그인 ID를 붙입니다. 필터링 및 태그 지정을 위해 레이블은 문자열로 유지됩니다. 구조화된 데이터에는 메타데이터를 사용합니다.

에이전트 또는 작업 영역을 만들 때 메타데이터를 설정하거나 나중에 변경하세요. `null` 키를 제거하고 다른 값이 키의 전체 값을 대체합니다.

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

메타데이터는 데몬을 다시 시작해도 유지됩니다. 모든 후크 페이로드는 다음을 수행합니다. `workspace.create.before` 그리고 `agent.create.before` 호출자가 보낸 메타데이터를 수신하고 `after` 후크와 `agent.open.before` 저장된 것을 받으십시오. 메타데이터 이전의 호스트에 대해 이러한 호출은 "메타데이터를 사용하도록 호스트 업데이트"를 발생시킵니다.

### 실행 랩 {#launch-wraps}

`agent.open.before`, `terminal.create.before`, 그리고 `command.run.before` 돌아올 수 있다 `wrap: [executable, ...args]`, a `PluginLaunchWrap`. Paseo는 다음과 같이 프로세스를 시작합니다. `[...wrap, command, ...args]`, 예를 들어 샌드박스 아래에서는 다음과 같습니다.

```ts
import type { PluginLaunchWrap } from "@getpaseo/plugin/server";

const sandbox: PluginLaunchWrap = ["/usr/local/bin/sandbox-run", "--profile", "agent"];
```

- 실행 파일은 데몬 호스트의 절대 경로여야 합니다. Paseo는 Windows를 제외하고 셸 없이 실행됩니다. `.cmd` 그리고 `.bat` cmd.exe를 통과하는 실행 프로그램입니다. 각 요소는 하나의 인수로 유지됩니다.
- 랩을 반환하는 첫 번째 후크가 랩을 선택합니다. 동일한 플러그인이나 이후 버전의 후크에서는 생략될 수 있습니다. `wrap` 또는 동일한 값을 반환합니다. 다른 값으로 인해 작업이 실패합니다.
- 랩은 저장되지 않습니다. 시작할 때마다 후크를 다시 묻습니다.
- 이전의 호스트 `wrap` 필드를 거부하므로 래핑되지 않은 상태로 실행되는 대신 작업이 실패합니다.
- 시작 및 런타임 충돌 시 랩 플러그인이 실패하여 닫히도록 하려면 다음으로 표시하십시오. [필수](#required-plugins) **설정 → 플러그인** 또는 `paseo plugin require <id>`.

아래의 각 후크 섹션에는 랩이 다루는 내용이 나열되어 있습니다.

### 작업 공간.create.before

수신 `{ request }` 와 `source`, 선택사항 `title`, 선택사항 `metadata`, 그리고 `firstAgentContext`. 전체 명시적 생성 요청을 바꿀 수 있습니다. 발생, 유효하지 않은 결과 또는 시간 초과로 인해 생성이 실패합니다. 기존 작업공간과 디렉터리 조회/가져오기는 영향을 받지 않습니다.

#### 작업 공간 격리 선택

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

**결과:** 명시적인 디렉터리 생성 요청은 작업 트리 요청이 됩니다. 기존 작업공간
디렉터리 조회/가져오기 작업은 영향을 받지 않습니다.

### 작업 공간.create.after

작업공간 레코드가 생성되고 해당 디렉터리를 사용할 수 있게 되면 발생합니다. 수신 `{ workspace }`.

```ts
server.addHook("workspace.create.after", async ({ workspace }) => {
  console.log(workspace);
});
```

### 작업 공간.archive.before {#workspacearchivebefore}

실시간 미리 보기나 저장되지 않은 내보내기 등 복원이 가져올 수 없는 작업 영역을 파괴하거나 중단시키는 아카이브를 보고합니다. 수신 `{ workspace }`. 반환 `{ warnings }` or `undefined`.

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

모든 경고는 아카이브를 차단하며 아무 것도 변경되지 않습니다. 사용자는 각각을 본다. `message` 플러그인 이름 옆에 표시된 대로 보관할지 여부를 선택합니다. `code` 귀하의 선택적 ID입니다. Paseo는 그것을 읽지 않습니다.

- **실행될 때.** 앱, CLI, MCP, 일정, 자동 보관 및 SDK에서 강제되지 않은 보관 전과 클라이언트가 경고를 먼저 표시하기 위해 보관을 미리 볼 때. 미리보기는 이후에 아카이브 없이 후크를 호출하며 차단된 아카이브도 마찬가지입니다. `workspace.archive.after` 아카이브가 발생할 때만 실행됩니다.
- **아무것도 변경하지 않습니다.** 미리보기와 실제 아카이브의 페이로드가 동일하므로 핸들러가 이를 구분할 수 없습니다. 청소 `workspace.archive.after`.
- **강제로 건너뜁니다.** 어쨌든 사용자가 보관처리하는 경우(`force: true`), Paseo는 후크를 호출하지 않습니다.
- **플러그인은 병렬로 실행됩니다.** 각 플러그인의 시간은 30초입니다. Paseo 중단 `signal` 아카이브가 취소되거나 시간이 다 된 경우.
- **실패는 경고로 처리됩니다.** 예외, 잘못된 결과 또는 시간 초과는 플러그인 이름을 포함한 `check_failed` 경고가 되므로 사용자가 강제 보관을 실행할 때까지 차단됩니다. 오류가 발생한 플러그인은 보관을 지연시킬 수 있지만 영구적으로 막을 수는 없습니다.

### 작업 공간.아카이브.이후

아카이브 상태가 저장된 후 발생합니다. 수신 `{ workspace }`; 작업 트리 정리가 아직 보류 중일 수 있습니다.

```ts
server.addHook("workspace.archive.after", async ({ workspace }) => {
  console.log(workspace);
});
```

### worktree.create.before {#worktreecreatebefore}

새 작업 트리의 위치와 생성 옵션을 선택합니다. Paseo는 전에 이 후크를 기다리고 있습니다. `git worktree add`, 앱에서 생성, CLI, MCP 및 에이전트 생성 시. 수신 `{ request }`; 완전한 교체 요청을 반환하거나 `undefined` 그것을 유지하기 위해. 던지기, 잘못된 반환 데이터 또는 30초 시간 초과로 인해 오류에 이름이 지정된 플러그인 및 후크를 사용한 생성이 중단됩니다.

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

소스의 경우 `/home/me/src/paseo` 그리고 지점 `feature/x`, 이는 생성됩니다 `/home/me/src/paseo.feature-x`. 전체 보기 [작업 트리 배치 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/worktree-placement).

| 요청 필드                             | 의미                                                                                                                                           |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `kind`                                    | `branch-off`, `checkout-branch`, `checkout-change-request`, or `checkout-github-pr`                                                               |
| `branch`                                  | 요청한 지역 지점 이름                                                                                                                       |
| `baseRef`                                 | 분기를 위한 시작 참조; 변경 요청에 대한 비교 기반; 결석하다 `checkout-branch`. 참조를 분기하려면 반환 `kind: "branch-off"`. |
| `slug`                                    | 정규화된 작업 트리 이름                                                                                                                          |
| `path`                                    | 절대 목적지; 처음에는 기존 경로 접미사가 해결된 기본 위치입니다.                                                       |
| `repoRoot`                                | 읽기 전용 기본 저장소 루트                                                                                                                    |
| `sourceCheckout`                          | 다른 작업 트리에서 생성이 시작되는 경우를 포함하여 읽기 전용 소스 체크아웃 루트                                                              |
| `forge`, `changeRequestNumber`, `headRef` | 변경 요청 체크아웃 ID GitHub 레거시 체크아웃 사용 `githubPrNumber` 대신에 `forge` 그리고 `changeRequestNumber`                       |
| `headRepositoryOwner`, `headRepository`   | 선택적 소스 저장소 사실; `headRepository` 변경 요청 체크아웃에만 존재합니다.                                                    |
| `checkoutRefs`                            | 선택적 가져오기 소스: `{ remoteName?: string, remoteRef: string }[]`                                                                            |
| `pushRemoteUrl`, `trackOriginHead`        | 선택적 푸시 대상 및 추적 정책                                                                                                     |

한 번 `path` 반환되며, `slug` 분기 이름 지정만 제공합니다. CLI는 경로의 기본 이름으로 작업 트리를 조회합니다.

제외한 모든 분야 `repoRoot` 그리고 `sourceCheckout` 변형 가능합니다. 선택한 항목에 대해 필요한 모든 사실을 반환합니다. `kind`. Paseo는 이 후크 후에 Git 소스 계획을 해결하므로 핸들러는 참조를 가져오기 전에 분기와 베이스를 변경할 수 있으며 Git은 나중에 고유한 최종 분기 이름을 선택할 수 있습니다.

Paseo는 심볼릭 링크된 상위 항목을 확인하고 반환된 경로의 유효성을 검사합니다. 절대적이어야 하고 존재하지 않아야 하며 파일 시스템 루트, 홈 디렉터리, 저장소 루트가 아니어야 합니다. `.git` 디렉터리 또는 저장소의 조상입니다. 기존 대상 생성에 실패했습니다. Paseo는 플러그인이 선택한 경로에 접미사를 추가하지 않습니다. 플러그인은 디렉토리 생성을 Paseo에 맡겨야 합니다.

주문: `worktree.create.before` → 작업 트리 관리자 `create` (or `git worktree add`) → `worktree.create.after` → 작업공간 등록. 위임하려면 `git worktree add`, 제거, Worktrunk 등 외부 도구로 복원, 등록 [작업 트리 관리자](#worktree-managers) 와 `server.registerWorktreeManager()` 내부에 디렉토리를 만드는 대신 `worktree.create.before`. 누락된 작업 트리를 복원하면 생성 후크를 실행하지 않고 기록된 경로에서 이를 다시 생성하고 소유 관리자의 선택 사항에 위임합니다. `restore` 핸들러가 있을 때.

### worktree.create.after

Paseo는 새로운 git 작업 트리가 존재한 후 작업공간 등록, 설정, 터미널 또는 에이전트 전에 이 후크를 기다립니다. 수신 `{ worktree: { path, branch, sourceCheckout, untrusted } }`: 절대 작업 트리 경로, 분기 이름, 소스 체크아웃 디렉터리, 작업 트리가 포크 변경 요청과 같이 신뢰할 수 없는 소스에서 나온 것인지 여부입니다. 아직 작업공간 ID가 없습니다. 아무것도 반환하지 않습니다. 파일을 작업 트리에 직접 씁니다. 다음과 같은 경우 비밀 복사 또는 저장소 정의 자동화 실행을 건너뜁니다. `worktree.untrusted` is `true`. 30초를 초과하거나 초과하면 생성이 중단되고 새 작업 트리가 제거됩니다.

여기에는 분기점, 지점 체크아웃 및 PR 체크아웃 생성이 포함됩니다. 누락된 보관된 작업 트리를 복원하면 별도의 복구 경로가 사용되며 이 후크가 실행되지 않습니다.

```ts
import { copyFile } from "node:fs/promises";

server.addHook("worktree.create.after", async ({ worktree }) => {
  if (worktree.untrusted) return;
  await copyFile(`${worktree.sourceCheckout}/.env`, `${worktree.path}/.env`);
});
```

### 터미널.create.before {#terminalcreatebefore}

Paseo는 작업공간에서 터미널을 시작하기 전에 이 후크를 기다립니다.

- **새 터미널** 및 앱의 터미널 프로필과 CLI, SDK, 플러그인을 통해 생성된 터미널
- Paseo 도구로 터미널 에이전트 열기
- 터미널 `paseo.json` 스크립트, 서비스 및 작업 트리 터미널은 다음에서 실행됩니다.

수신 `{ request }`; 교체 요청을 반환하거나 `undefined`. 만 `env` 그리고 `wrap` 변경될 수 있습니다. 던지는 것은 터미널을 거부하고, 요청한 사람은 누구든지 얻습니다. `Plugin <id> terminal.create.before failed: …`.

```ts
server.addHook("terminal.create.before", async ({ request }) => {
  if (!sandboxed.has(request.workspaceId)) return;
  return { ...request, wrap: ["/usr/local/bin/sandbox-run", "--profile", "terminal"] };
});
```

| 요청 필드     | 의미                                                                                                                                                                       |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workspaceId`     | 읽기 전용; 터미널의 작업 공간                                                                                                                                           |
| `cwd`             | 읽기 전용; 터미널이 시작되는 곳                                                                                                                                          |
| `source`          | 읽기 전용입니다. `agent`: 에이전트의 Paseo 도구입니다. `script`: a `paseo.json` 스크립트 또는 서비스. `worktree`: a `paseo.json` 워크트리 터미널. `client`: 앱, CLI, SDK 또는 플러그인 |
| `name`            | 읽기 전용; 탭 이름, 또는 null                                                                                                                                              |
| `input`           | 읽기 전용입니다. 에 대한 `script` 그리고 `worktree`, Paseo가 시작되면 쉘에 명령을 입력합니다. 그렇지 않으면 null                                                                 |
| `command`, `args` | 읽기 전용; 프로그램과 그 인수. `command` 기본 쉘의 경우 null입니다.                                                                                             |
| `env`             | Paseo가 터미널 환경에 추가하는 변수                                                                                                                            |
| `wrap`            | 선택사항 [랩을 시작하다](#launch-wraps). Paseo 시작 `[...wrap, command, ...args]`; 아니 `command`, 랩 뒤에 기본 쉘을 넣습니다.                                |

스크립트, 서비스 및 작업 트리 터미널은 기본 셸을 시작한 다음 여기에 명령을 입력하므로 셸에 대한 래핑도 실행 내용을 포함합니다. 래핑된 쉘은 Paseo의 쉘 통합 없이 시작되므로 래핑된 쉘은 `paseo.json` 스크립트는 명령이 완료될 때 보고하지 않습니다. 데몬을 다시 시작해도 살아남는 터미널이 채택되고 다시 생성되지 않으며 후크를 다시 실행하지 않습니다. 이 후크 내부에서 터미널을 생성하는 플러그인은 해당 터미널에 대한 후크도 실행합니다.

### command.run.before {#commandrunbefore}

Paseo는 `paseo.json`에 정의된 워크트리의 `setup`과 `teardown` 명령을 실행하기 전에, 그리고 `paseo.json`이나 데몬 설정에 정의된 `servicePorts.portScript`를 실행할 때마다 이 후크가 끝나기를 기다립니다. 후크는 `{ request }`를 받고 대체할 요청이나 `undefined`를 반환합니다. `env`와 `wrap`만 변경할 수 있습니다. 예외를 던지면 명령이 거부됩니다. 명령 실패와 마찬가지로 설정 작업은 중단되고 플러그인 오류가 보고되며, 정리 작업은 중단되고 워크트리 디렉터리가 유지됩니다. 서비스는 시작되지 않습니다.

```ts
const profiles: Record<string, string> = { setup: "setup", teardown: "teardown", port: "port" };

server.addHook("command.run.before", async ({ request }) => {
  // A purpose this plugin doesn't know still runs sandboxed.
  const profile = profiles[request.purpose] ?? "restricted";
  return { ...request, wrap: ["/usr/local/bin/sandbox-run", "--profile", profile] };
});
```

이후 Paseo 릴리스에서는 `purpose` 값이 추가될 수 있습니다. 플러그인이 인식하지 못하는 값에도 실행 랩을 적용하거나 명령을 거부하세요. `undefined`를 반환하면 플러그인의 실행 랩 없이 명령이 실행됩니다.

**`port`는 아직 출시되지 않았습니다.** Paseo 0.22.3 이하에서는 이 후크를 거치지 않고 호스트에서 포트 스크립트를 실행합니다. 포트 스크립트에 실행 랩을 적용해야 하는 플러그인을 게시하기 전에 [`requirements.paseo`](#requirements)에 `port`가 추가된 릴리스 버전을 지정하세요.

| 요청 필드 | 의미 |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workspaceId` | 읽기 전용. 작업 공간을 가리킵니다. 경로로 워크트리를 보관할 때 작업 공간 기록이 남아 있지 않으면 null입니다. |
| `cwd` | 읽기 전용. 명령이 실행되는 위치입니다. |
| `purpose` | 읽기 전용. `setup`, `teardown`, `port` 중 하나입니다. `port`는 `servicePorts.portScript` 실행을 뜻합니다. |
| `command` | 읽기 전용. 설정에 지정된 명령입니다. Paseo는 설정 및 정리 명령을 macOS와 Linux에서는 `bash -c`로, Windows에서는 PowerShell 또는 `cmd.exe`로 실행합니다. `portScript`는 셸 없이 실행합니다. |
| `env` | Paseo가 데몬 환경에 추가하는 변수입니다. `PASEO_SOURCE_CHECKOUT_PATH`, `PASEO_WORKTREE_PATH`, `PASEO_BRANCH_NAME` 등의 변수나 [포트 스크립트의 변수](/docs/worktrees#dynamic-port-allocation)가 포함됩니다. |
| `wrap` | 선택 사항인 [실행 랩](#launch-wraps)입니다. macOS와 Linux에서 Paseo는 `[...wrap, "bash", "-c", command]`와 같이 랩을 통해 셸을 시작합니다. 포트 스크립트는 `[...wrap, command, ...args]`와 같이 시작합니다. |

작업 공간이 등록되고 `workspace.create.after` 이벤트가 발생한 뒤 설정 작업이 시작되며, 첫 번째 에이전트와 함께 실행됩니다. 설정이 차단된 워크트리에서 **Run setup**을 선택하는 등 설정을 다시 실행하면 명령마다 후크도 다시 실행됩니다. 워크트리의 마지막 작업 공간이 보관되면 Paseo가 디렉터리를 제거하기 전에 정리 작업이 실행됩니다. 서비스 시작 시 포트 스크립트는 작업 공간에서 아직 포트가 없는 서비스마다 한 번 실행되며, 중지된 서비스를 다시 시작할 때도 실행됩니다. 이 스크립트는 서비스의 터미널이 생성되고 `terminal.create.before`가 실행되기 전에 실행됩니다.

### 에이전트.생성.전

수신 `{ request: { config, env?, metadata, workspaceId } }`. 구성 및 `metadata` 변경 사항은 저장되고 플러그인이 비활성화되거나 제거된 후에도 유지됩니다. `env` 초기 실행에 적용되며 저장되지 않습니다. 당신은 변경할 수 없습니다 `config.cwd` or `workspaceId`. 발생, 유효하지 않은 결과 또는 시간 초과로 인해 생성이 실패합니다.

`workspaceId` 에이전트가 생성된 작업공간이거나 null입니다. 그것보다는 그것을 사용하십시오 `config.cwd` 작업 영역을 찾으려면 여러 작업 영역이 디렉터리를 공유할 수 있으며 디렉터리가 다른 디렉터리 안에 있는 한 작업 영역에서 에이전트를 생성할 수 있습니다.

**`agent.create.before.config`** 용도 `AgentSessionConfig`:

| 필드                       | 제약                                                                 |
| ---------------------------- | -------------------------------------------------------------------------- |
| `provider`, `model`          | 별도의 필드 공급자를 변경하려면 모델/모드/옵션을 변경해야 할 수 있습니다. |
| `modeId`, `thinkingOptionId` | 공급자별 선택                                               |
| `title`, `systemPrompt`      | 에이전트 구성                                                        |
| `providerOptions`            | 속도 및 자동 수락 선택을 포함한 공급자 옵션               |
| `mcpServers`, `toolPolicy`   | MCP 구성 및 [도구 정책](/docs/reference/sdk#tool-policy)       |
| `cwd`                        | 변경할 수 없습니다                                                              |

#### 저장된 구성 변경

내부에 이 콜백을 추가하세요. `contribute(server)` 새로운 Codex 에이전트에 대해 저장된 옵션을 설정하려면:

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

| 입력                                       | 결과                  |
| ------------------------------------------- | ----------------------- |
| `providerOptions.sandbox_mode: "read-only"` | `"workspace-write"`     |
| `providerOptions.web_search: "disabled"`    | 확산으로 보존됨 |

선택한 공급자가 유효성을 검사합니다. `providerOptions`. 명시적 Codex 샌드박스 및 승인 옵션
해당 모드 사전 설정을 무시합니다.

### 에이전트.생성.이후

정상적인 생성이 완료됩니다. 수신 `{ agent }`; 가져오기 및 재개는 실행되지 않습니다.

```ts
server.addHook("agent.create.after", async ({ agent }) => {
  console.log(agent);
});
```

### 에이전트.열기.전

수신 `{ request }`; 만 `env`, `appendSystemPrompt`, `tools`, `mcpServers`, 그리고 `wrap` 이번 출시에서는 변경될 수 있습니다. 다른 모든 필드는 읽기 전용입니다. 던지기, 잘못된 결과 또는 시간 초과로 인해 열기가 실패합니다.

열려 있는 에이전트에 대한 쓰기를 기다리지 마십시오. `setMetadata`, `setLabels`, 또는 옵션, 모델, 사고 또는 모드 변경. 쓰기는 열기가 완료될 때까지 기다리고 열기는 후크를 기다리므로 후크 시간이 초과되고 열기가 실패합니다. 기다리지 않고 쓰기를 시작하세요. 개장 직후에 실행됩니다.

```ts
server.addHook("agent.open.before", async ({ request }, { paseo }) => {
  void paseo.agents
    .ref(request.agentId)
    .setMetadata({ "my.plugin": { openedBy: "hook" } })
    .catch((error) => console.error(error));
});
```

**`agent.open.before` 요청 예시:**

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

| 필드          | 가치                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workspaceId`  | 문자열 또는 `null`                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `title`        | 읽기 전용 문자열 또는 `null`; 생성 시 생성 제목, 이력서에 저장된 제목.                                                                                                                                                                                                                                                                                                                                                                         |
| `background`   | 읽기 전용 `true` 한 동안 [백그라운드 에이전트](#background-agents). 생성 시 수정되었습니다.                                                                                                                                                                                                                                                                                                                                                                     |
| `labels`       | 읽기 전용 문자열 맵; 생성 시 생성 라벨, 이력서에 저장된 라벨.                                                                                                                                                                                                                                                                                                                                                                             |
| `metadata`     | 읽기 전용 JSON 맵. 는 [메타데이터](#metadata) 에이전트에 저장됩니다.                                                                                                                                                                                                                                                                                                                                                                                    |
| `capabilities` | 읽기 전용 `PluginSessionOpenCapabilities` (`tools`, `disabledTools`, `appendSystemPrompt`, `mcpServers`). 생략된 반품은 변경되지 않은 상태로 유지됩니다. `tools`, `appendSystemPrompt`, 그리고 `mcpServers` 이다 `false` 에 대한 `purpose: "history"`; ACP 공급자에서는 에이전트가 연결된 후 HTTP MCP 지원이 완료됩니다. 플러그인 제공업체에서 `appendSystemPrompt` Paseo가 제공한다는 것을 나타냅니다. `config.systemPrompt` 플러그인이 적용하는지 여부가 아니라. |
| `tools`        | 편집 가능 `AgentToolDefinition[]`, 이 플러그인에 로컬입니다. 참조 [에이전트에 도구 연결](#attach-tools-to-agents).                                                                                                                                                                                                                                                                                                                                        |
| `mcpServers`   | 이 플러그인에 로컬인 편집 가능한 실행 전용 서버 맵입니다. 참조 [MCP 서버 삽입](#inject-mcp-servers).                                                                                                                                                                                                                                                                                                                                                 |
| `reason`       | `create`, `resume`, `refresh`, `import`                                                                                                                                                                                                                                                                                                                                                                                                               |
| `purpose`      | `interactive`, `history`                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `env`          | 재정의 지도를 시작합니다. 데몬의 상속된 환경을 제외합니다. 재정의를 추가, 교체 또는 제거하려면 지도를 교체하세요.                                                                                                                                                                                                                                                                                                                               |
| `wrap`         | 선택사항 [랩을 시작하다](#launch-wraps) 뒤에 하네스를 시작합니다. 참조 [론치 랩 뒤에서 하네스를 실행하십시오.](#run-the-harness-behind-a-launch-wrap).                                                                                                                                                                                                                                                                                                 |

#### 론치 랩 뒤에서 하네스를 실행합니다.

반환 [랩을 시작하다](#launch-wraps) 공급자의 하네스를 다음과 같이 시작합니다. `[...wrap, command, ...args]`:

```ts
server.addHook("agent.open.before", async ({ request }) => ({
  ...request,
  wrap: ["/usr/local/bin/sandbox-run", "--profile", "agent"],
}));
```

- 공급자 스냅샷 항목이 있을 때 공급자는 랩을 적용합니다. `launchWrap: true`. 모든 내장 공급자와 모든 사용자 정의 ACP 공급자가 그렇습니다. 플러그인 공급자는 Muse Code 및 Antigravity와 같은 ACP 플러그인 공급자가 지원을 선언할 때 수행합니다. 다음을 사용하여 필드를 읽습니다. `paseo.providers.snapshot()` in `agent.create.before` 거기서 공급자를 선택하세요. 다른 공급자에 대한 래핑은 열기에 실패합니다. 그것은 결코 떨어지지 않습니다.
- 기록이 열리고 랩이 유지됩니다.
- 래핑된 OpenCode 세션은 래핑 뒤에서 시작되는 자체 OpenCode 서버를 갖습니다. 기존 서버를 사용하도록 구성된 OpenCode 공급자는 서버를 시작할 수 없으므로 래핑된 열기가 실패합니다.
- 하네스가 항상 에이전트 디렉터리에서 시작되는 것은 아닙니다. Codex는 데몬의 디렉토리에서 시작하고 OpenCode는 데몬의 디렉토리에서 서버를 시작합니다. `opencode-home` Paseo 홈 아래의 디렉토리입니다. 둘 다 해당 프로토콜을 통해 세션 디렉터리를 보냅니다. 실행 프로그램에 디렉토리가 필요한 경우 다음을 입력하세요. `request.cwd` 랩의 주장에서.
- 랩 내부에 시스템 임시 디렉터리가 표시되도록 유지합니다. Paseo는 Pi를 시작하기 전에 Pi 확장을 작성하고 Claude Code는 거기에 도구 출력을 작성합니다. 빈 개인 디렉토리 뒤에 숨긴 실행 프로그램은 해당 세션을 중단합니다.
- 래퍼는 Paseo가 세션을 위해 시작하는 프로세스(하네스, Paseo가 에이전트에 제공하는 stdio MCP 서버 및 ACP 에이전트가 Paseo에 실행을 요청하는 터미널)에 적용됩니다. Paseo의 호스트 터미널 도구, 공급자 가용성 및 카탈로그 확인, 초안 검색은 래퍼 외부에서 실행됩니다.

#### 세션을 열 때마다 지침을 추가합니다.

```ts
server.addHook("agent.open.before", async ({ request }) => ({
  ...request,
  appendSystemPrompt: [...(request.appendSystemPrompt ?? []), "Follow the team engineering guide."],
}));
```

지침은 플러그인 순서대로 저장된 에이전트 프롬프트 및 데몬 지침을 따릅니다. 에이전트 구성에 저장되지 않으며 기록 열기 시 무시됩니다. 다음에 다시 열 때 새로운 지침을 적용하려면 데이터를 변경한 후 플러그인을 다시 로드하세요. 달리기 회전은 계속됩니다. 명령을 제거해도 대화 기록은 제거되지 않습니다. 내부 에이전트도 이러한 지침을 받습니다. ACP 어댑터는 공급자에게 시스템 지침을 보내지 않습니다. 플러그인 공급자는 작성된 프롬프트를 수신하지만 이를 직접 적용해야 합니다.

Codex 지침 업데이트에는 앱 서버에서 보고한 인식 가능한 버전이 있는 Codex 0.121.0 이상이 필요합니다. 소스 빌드 보고 `0.0.0` 버전이 지정된 빌드를 사용해야 합니다. Paseo는 현재 명령어 스냅샷을 기존 스레드에 추가합니다. 이전 스냅샷은 대화에 남아 있습니다. 업데이트 또는 스레드 되감기 중 충돌이 발생하면 스냅샷이 반복될 수 있습니다.

#### 세션을 열 때마다 환경 변수를 삽입합니다.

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

세션 열기 재정의는 세션이 열릴 때마다 다시 파생됩니다. `agent.create.before.env` 에만 적용됩니다.
초기 실행이며 에이전트 구성에 저장되지 않습니다.

#### MCP 서버 삽입

사용 `agent.create.before.config.mcpServers` 서버가 에이전트 저장의 일부가 되어야 하는 경우
구성. 플러그인 소유 서버의 경우 이 콜백을 내부에 추가하세요. `contribute(server)`, 교체
MCP 엔드포인트가 포함된 자리 표시자 URL:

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

`request.mcpServers` 와 동일한 서버 구성을 사용합니다. `AgentSessionConfig.mcpServers`.
맵은 각 플러그인에 대해 비어 있는 상태로 시작하여 해당 플러그인의 자체 콜백에 걸쳐 누적됩니다. 결코
에이전트의 저장된 서버 또는 다른 플러그인의 서버가 포함되어 있습니다. 지도를 교체하여 추가, 교체,
또는 이 플러그인의 항목을 제거하십시오. 돌아오는 `undefined` 그것을 보존합니다. Paseo는 플러그인을 병합합니다.
플러그인 ID 순서의 최종 맵입니다.

저장된 서버와 이름이 충돌하는 Paseo 내부 `paseo` 서버 또는 다른 플러그인의 서버
세션 열기에 실패하고 서버와 두 소스의 이름을 지정합니다. MCP를 지원하지 않는 공급자는 실패합니다.
와 `does not support MCP servers`, 플러그인 이름 지정. 다음으로 열립니다 `purpose: "history"` 무시하다
이 서버들. 설치, 비활성화 및 다시 로드 변경 사항은 다음을 통해 기존 에이전트에 적용됩니다.
[세션 재개 동작](#attach-tools-to-agents).

#### 에이전트에 도구 연결

도구 정의 `index.server.ts` 그리고 그걸 첨부해 `server.addHook("agent.open.before", async handler)`.
이 예는 `append_workspace_note` 라벨이 있는 에이전트에게만 `notes/enabled: "true"`:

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

SDK를 사용하여 에이전트를 생성할 때 라벨을 설정합니다.

```ts
const agent = await paseo.agents.create({
  config: { provider: "codex/gpt-5.4" },
  cwd: "/projects/shop",
  labels: { "notes/enabled": "true" },
});
```

세션 열기 요청 필드 중 하나를 사용하여 에이전트를 선택하세요.

| 선택 기준        | 콜백의 조건                    |
| ---------------- | -------------------------------------------- |
| 라벨            | `request.labels["notes/enabled"] === "true"` |
| 공급자         | `request.provider === "codex"`               |
| 작업공간        | `request.workspaceId === "workspace-456"`    |
| 개별 대리인 | `request.agentId === chosenAgentId`          |
| 백그라운드 에이전트 | `request.background`                         |

`request.tools` 각 플러그인에 대해 비어 있는 상태로 시작됩니다. 각 콜백은 이전에 반환된 도구를 확인합니다.
해당 플러그인의 콜백; 도구를 추가하거나 제거하려면 어레이를 교체하십시오. 돌아오는 중 `undefined` 보존하다
요청. 다음에 대한 도구가 무시됩니다. `purpose: "history"`.

가져오기 `defineAgentTool`, `AgentToolDefinition`, `AgentToolContext`, 그리고 `AgentToolResult` 에서
`@getpaseo/plugin/server`. 도우미는 Zod 스키마에서 검증된 입력을 추론합니다.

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

| 실행 컨텍스트 | 가치                                                                                               |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| `agent`           | 에이전트에게 전화 걸기 `PluginHookAgent`, 포함 `id`, `workspaceId`, `provider`, `cwd`, 그리고 `title` |
| `paseo`           | 이 데몬에 연결된 SDK                                                                        |
| `notifications`   | `PluginNotifications` 핸들(`notifications.send(...)`) 사용자 알림 전송용             |
| `signal`          | 이 도구 호출에 대한 신호를 중단합니다. 파일 작업이나 외부 요청에 전달                    |

`execute` 플러그인 프로세스에서 실행됩니다. 클로저와 원래 Zod 스키마는 그대로 유지됩니다. 유일한 도구
메타데이터 및 호출 입력/결과가 프로세스 경계를 넘습니다. Paseo는 호출하기 전에 입력의 유효성을 검사합니다.
`execute`. 잘못된 입력은 에이전트에 스키마 문제를 반환합니다. 던져진 오류는
`{ isError: true, text: message }` 플러그인은 계속 실행됩니다. 통화를 취소하거나 통화를 종료합니다.
운송 중단 `signal` 결과를 버립니다. 도구 호출에는 10분 제한이 있으며 별도입니다.
30초 후크 시간 초과에서. 에이전트 세션을 닫거나 다시 열면 이전 정의가 삭제됩니다.

모델에 표시되는 텍스트를 다음으로 반환합니다. `text`. `structuredContent` JSON 직렬화 가능해야 합니다. 언제 `text` is
생략하면 Paseo는 해당 값을 모델의 텍스트로 형식화합니다. 세트 `isError: true` 도구 오류를 보고합니다.

Paseo는 MCP 또는 기본 등록을 사용하여 에이전트 도구 전송을 통해 연결된 도구를 제공합니다.
공급자가 지원하는대로. 동일한 정의와 콜백이 둘 중 하나에서 작동합니다. 부속 공구는 준수합니다
는 [Paseo 도구와 동일한 게이트](/docs/mcp#limit-paseo-tools-by-provider). 해당 에이전트만 볼 수 있습니다.

이름이 일치해야 합니다. `/^[a-z][a-z0-9_]*$/` 최대 64자여야 합니다. Paseo와 충돌하는 이름
도구 또는 동일한 에이전트의 다른 플러그인 도구가 세션 열기에 실패하고 두 소유자의 이름을 지정합니다.
한 플러그인 내에서 이름이 중복되어도 세션 열기가 실패합니다. 콜백이 수행되지 않는 에이전트
대상은 영향을 받지 않습니다.

| 변경                                                        | 대리인이 이를 받으면                                                                                                                                                                                 |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 다음을 선언하는 플러그인을 시작, 중지 또는 다시 로드합니다. `agent.open.before` | 아래 설명에 따라 세션의 다음 에이전트 도구 호출 또는 프롬프트 전.                                                                                                                                   |
| 콜백 대상 에이전트 변경                      | 실행 `paseo plugin reload agent-tools` 이 예제를 편집한 후 에이전트가 유휴 상태일 때 프롬프트를 보냅니다.                                                                                            |
| 즉시 신청                                             | 전화 `await paseo.agents.ref(id).reload({ requestId: "reload-notes" })`. `requestId` 선택 사항입니다. 그러면 공급자 세션이 다시 열리고 다음을 사용하여 후크가 다시 실행됩니다. `reason: "refresh"`, 그리고 회전을 방해합니다. |
| 현재 스냅샷 읽기                                     | 전화 `await paseo.agents.ref(id).refresh()`. 세션을 다시 열지 않고 상태를 읽습니다.                                                                                                               |

플러그인이 선언될 때 `agent.open.before` 시작, 중지 또는 다시 로드하면 Paseo는 해당 플러그인을 다시 실행합니다.
세션의 다음 에이전트 도구 호출 또는 프롬프트 전에 열려 있는 각 세션에 대한 콜백. 콜백
세션이 마지막으로 열렸을 때 본 요청을 받습니다. `reason: "refresh"` 그리고 에이전트의 현재
제목, 작업공간, 라벨, 메타데이터. env 또는
지시 사항이 변경되었습니다. 다른 콜백은 실행되지 않습니다.

다시 로드는 하나의 변경으로 계산됩니다. 다시 로드하는 동안 도구 호출이나 프롬프트는 플러그인이 로드될 때까지 기다립니다.
시작해야 세션이 중간에 플러그인 도구를 잃지 않습니다. 플러그인이 시작되지 않는 경우,
플러그인이 중지된 것처럼 세션이 계속됩니다.

- 콜백이 반환하는 도구는 실행 중인 차례 중에도 기존 도구를 즉시 교체합니다. 새로운
  플러그인 인스턴스가 호출에 응답합니다.
- 환경, 지침, MCP 서버, 도구 정의 또는 도구를 제공하는 플러그인인 경우
  세션이 시작된 것과 다르면 다음 유휴 메시지가 표시되기 전에 세션이 다시 열립니다. 중단 없이 달리는 회전이 계속됩니다.
  해당 턴보다 오래 지속되는 공급자 하위 에이전트, 백그라운드 셸 및 모니터도 먼저 완료됩니다.
  세션이 종료된 후 첫 번째 유휴 프롬프트에서 다시 열립니다. 백그라운드 프로세스를 유지하는 에이전트
  개발 서버와 같이 실행 중인 프로세스는 해당 프로세스가 끝나거나 적용할 때까지 이전 실행 상태를 유지합니다.
  즉시 변경하십시오. 공급자가 해당 런타임을 중지해도 안전한지 확인할 수 없는 경우 세션은
  프롬프트를 위해 열려 있습니다.
  결과가 다음에 따라 달라지는 콜백 `reason` 항상 a와 다르다 `create` 오픈. 되돌리기
  해당 메시지가 표시되기 전에 변경하면 다시 열기가 취소됩니다.
- 별 차이가 없으면 세션은 백그라운드 작업 및 하위 에이전트와 함께 계속 실행됩니다. 플러그인
  에이전트를 대상으로 하지 않는 것은 그대로 둡니다.
- 콜백이 발생하거나 시간 초과되면 해당 도구는 꺼진 상태로 유지되며 다음 세션 전에 세션이 다시 열립니다.
  유휴 프롬프트. Paseo는 동일한 플러그인 인스턴스에 대해 이를 다시 실행하지 않습니다.
- 반환된 도구가 Paseo 도구 또는 다른 플러그인 도구와 충돌하는 경우 해당 플러그인 도구는 그대로 유지됩니다.
  꺼지고 다음 유휴 메시지가 표시되기 전에 세션이 다시 열립니다.
- 두 플러그인이 동일한 MCP 서버 이름을 반환하는 경우 두 플러그인 모두 에이전트 도구를 유지하지만 다시 열림
  충돌 오류로 인해 다음 유휴 프롬프트가 실패하기 전에.

Paseo 도구(브리지, OMP가 포함된 OpenCode)를 기본적으로 수신하는 에이전트는 도구 목록을 유지합니다.
다시 열 때까지 출시되었습니다. 나열된 도구에 대한 호출은 플러그인의 새 인스턴스에 도달합니다.
해당 플러그인이 더 이상 연결되지 않으면 실패합니다.

자동 재개방이 실패하면 해당 오류와 함께 프롬프트 트리거가 실패합니다. 세션은 계속
가지고 있는 도구를 사용하여 실행하고 나중에 유휴 프롬프트가 나올 때마다 다시 열기를 시도합니다. 참조
[전체 에이전트 도구 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/agent-tools).

### 에이전트.닫기.이후

라이브 에이전트 런타임이 닫힙니다. 수신 `{ agent }`.

```ts
server.addHook("agent.close.after", async ({ agent }) => {
  console.log(agent);
});
```

### 에이전트.아카이브.이후

아카이브 상태가 저장되었습니다. 수신 `{ agent, archivedAt }`; 런타임 정리가 아직 보류 중일 수 있습니다.

```ts
server.addHook("agent.archive.after", async ({ agent, archivedAt }) => {
  console.log(agent, archivedAt);
});
```

### agent.message.before {#agentmessagebefore}

Paseo가 프롬프트를 보내거나 대기열에 넣기 전에 프롬프트를 거부합니다. `{ request }` 수신:

```ts
interface PluginAgentMessageBeforeRequest {
  readonly agent: {
    readonly id: string;
    readonly workspaceId: string | null;
    readonly provider: string;
    readonly cwd: string;
    readonly title: string | null;
  };
  readonly text: string;
  readonly source: "user" | "agent" | "queue";
  readonly activeTurnBehavior?: string;
  readonly messageId?: string;
}
```

`source`는 에이전트를 대신해 전송한 프롬프트의 경우 `"agent"`, 턴이 실행 중인지 여부와 관계없이 `queue` 활성 턴 동작으로 전송한 사람의 프롬프트의 경우 `"queue"`, 나머지 경우 `"user"`입니다. `text`에는 이미지와 첨부 파일이 포함되지 않습니다. 새 에이전트의 초기 프롬프트에는 에이전트가 생성되기 전에 후크가 실행됩니다.

`PluginAccessPolicyDecision`(`{ type: "allow" }`, `{ type: "deny", message? }` 또는 `undefined`)를 반환합니다. `deny`는 메시지를 거부하고 보낸 사람은 `message` 또는 `Message blocked by policy`를 받습니다. 발신자는 `policy_denied` 코드에 의존할 수 없습니다. 기존 에이전트에 대한 전송이 거부되면 메시지만 반환됩니다. 실패는 [결정 후크](#decision-hooks) 규칙을 따릅니다.

```ts
server.addHook("agent.message.before", async ({ request }) => {
  if (request.text.includes("PRIVATE KEY")) {
    return { type: "deny", message: "Remove the private key from the prompt." };
  }
});
```

후크는 앱, CLI 및 SDK가 사용하는 데몬 API를 통해 전송된 프롬프트를 다룹니다. 에이전트가 Paseo 도구를 사용하여 동일한 호스트에 있는 에이전트에 보내는 프롬프트, 예약된 실행 또는 음성 입력에 대해서는 실행되지 **않습니다**.

### 에이전트.턴.이전

라이브 턴이 시작됩니다. 수신 `{ agent, turnId }`. 기록 재생이 실행되지 않습니다.

```ts
server.addHook("agent.turn.before", async ({ agent, turnId }) => {
  console.log(agent, turnId);
});
```

### 에이전트.턴.이후

실행 중인 턴이 완료되거나 실패하거나 취소됩니다. `{ agent, turnId, outcome }`를 받으며 `outcome.kind`는 `completed`, `failed`, `canceled` 중 하나입니다. 페이로드에는 기록이 없습니다. 아래 예제는 `refetch({ direction: "tail", limit: 1, wholeTurns: true })`로 최신 출력을 읽습니다. 각 타임라인 페이지의 크기는 제한되어 있으므로(최대 200행 및 512 KiB) 큰 턴은 여러 페이지에 걸칠 수 있습니다. 턴 전체가 필요하면 `agent.timeline.pages({ wholeTurns: true })`를 사용하거나 시작 부분에 도달하거나 기록이 모두 소진될 때까지 `before` 요청에 `startCursor`를 전달하세요. `turnId`가 `event.turnId`와 같은 항목만 유지하세요. 다른 플러그인이 전송한 후속 메시지 등 읽기 작업 전에 실행된 새 턴이 해당 턴을 최신 턴의 위치에서 대체할 수 있기 때문입니다. 이 경우 필터링된 목록은 비어 있으며 `event.turnId`가 `null`인 경우에도 비어 있습니다. `event.timeline`을 읽도록 이전 SDK로 빌드한 플러그인은 빈 배열을 받습니다.

#### 턴이 끝나면 후속 조치 보내기

복사 [서버/inspect.ts](https://github.com/getpaseo/paseo/blob/main/plugin-examples/lifecycle-actions/server/inspect.ts)
당신의 플러그인에. 도우미는 다음에서 유형을 가져옵니다. `@getpaseo/protocol/agent-types`; 추가하다
`@getpaseo/protocol` 데몬을 개발 종속성과 일치하는 버전에서
플러그인을 로드하기 전에 설치하세요. `latestOutputText` 최신 사용자 메시지 뒤에 텍스트 청크를 결합합니다.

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

기존 SDK를 사용하여 새 메시지를 보냅니다. 영구 일치 항목은 계속 후속 조치를 보냅니다.
필요한 경우 플러그인에 제한이나 지연을 추가하세요. 첨부 파일과 도구 효과는 재생되지 않습니다.

### agent.permission.before {#agentpermissionbefore}

에이전트가 허가를 요청하거나 질문합니다. Paseo는 사용자에게 요청을 표시하기 전에 이 후크를 기다립니다. `{ agent, request }`를 수신합니다. `request`는 `AgentPermissionRequest`입니다. `PluginAgentPermissionDecision`를 반환합니다.

에이전트의 [도구 정책](/docs/reference/sdk#tool-policy)이 먼저 응답합니다. 승인하거나 거부하는 요청은 이 후크에 도달하지 않으므로 필수 플러그인이라도 사전 승인된 도구를 차단할 수 없습니다.

```ts
type PluginAgentPermissionDecision =
  | { readonly type: "passthrough" }
  | { readonly type: "allow" }
  | { readonly type: "deny"; readonly message?: string }
  | void;
```

| 결정                     | 결과                                               |
| ---------------------------- | ---------------------------------------------------- |
| `allow`                      | Paseo는 요청을 표시하지 않고 승인합니다.        |
| `deny` | Paseo는 사용자에게 요청을 표시하지 않고 `message`와 함께 거부합니다. |
| `passthrough` 또는 `undefined` | 요청이 사용자에 대해 보류 상태로 유지됩니다.                  |

핸들러가 동의하지 않으면 `deny`가 `allow`를 이기고 `allow`가 `passthrough` 및 `undefined`를 이깁니다. 실패는 [결정 후크](#decision-hooks) 규칙을 따릅니다. 공급자가 답변을 거부하면 요청은 사용자에 대해 보류 상태로 유지됩니다.

플러그인이 이 후크를 등록하는 동안 짧은 유예 기간(약 20초) 후에만 에이전트의 부모에게 보류 중인 요청에 대한 알림이 전달됩니다. `passthrough`를 반환하고 해당 시간 내에 응답하는 플러그인은 상위 항목에 대한 오래된 알림을 방지합니다.

#### 권한 요청에 응답

사용 `shellCommand` 같은 것에서 [도우미 파일](https://github.com/getpaseo/paseo/blob/main/plugin-examples/lifecycle-actions/server/inspect.ts):

```ts
import type { PluginServerContext } from "@getpaseo/plugin/server";
import { shellCommand } from "./server/inspect";

export default function contribute(server: PluginServerContext) {
  server.addHook("agent.permission.before", async ({ request }) => {
    const command = shellCommand(request);
    if (command === null) {
      return;
    }

    if (/\brm\s+-rf\b/.test(command)) {
      return { type: "deny", message: "Recursive deletion is blocked." };
    }

    if (command.trim() === "git status") {
      return { type: "allow" };
    }
  });

  return () => {};
}
```

| 요청                  | 결과                    |
| ------------------------ | ------------------------- |
| `rm -rf build`           | 거절됨                  |
| `git status`             | 승인됨                  |
| 기타 명령 또는 요청 | 사용자에 대해 보류 중으로 남아 있음 |

정규 표현식은 쉘 파서가 아닌 예시 정책입니다. 권한 요청도 질문이 될 수 있습니다.
계획 및 모드 변경; 허가를 요청한다고 해서 턴이 끝나지는 않습니다.

예를 들어 외부 승인 후 나중에 응답하려면 `passthrough`를 반환하고 후크가 반환된 후 `context.paseo.agents.ref(agent.id).respondToPermission(...)`를 호출하세요. 후크 내에서 호출하지 마세요. 후크가 반환될 때까지 요청이 보류되지 않으므로 사용자는 이미 응답한 요청에 대해 계속 알림을 받을 수 있습니다.

### 에이전트.허가.이후

보류 중인 요청이 응답되거나 삭제됩니다. `{ agent, requestId, resolution }`를 수신합니다. `resolution`는 `AgentPermissionResponse`입니다. `agent.permission.before`가 `allow` 또는 `deny`를 반환하여 응답한 요청에 대해서는 실행되지 않습니다.

```ts
server.addHook("agent.permission.after", async ({ agent, requestId, resolution }) => {
  console.log(agent, requestId, resolution);
});
```

### access.admit.before {#accessadmitbefore}

재연결 및 HTTP 요청을 포함하여 클라이언트가 인증된 후 액세스를 받기 전에 실행됩니다. 소유자만 열 수 있는 데몬의 로컬 소켓을 통한 연결이나 플러그인 자체 SDK 세션에 대해서는 실행되지 않습니다.

`authMethod`, `transport`, `sessionId?`, `credentialId`, `resumed`, `permissions`, `scope?`, `expiresAt?` 및 `sessionMetadata?`와 함께 `{ request }`를 수신합니다. `PluginAccessAdmitDecision`를 반환합니다.

| 결정                                                                | 결과                                      |
| ----------------------------------------------------------------------- | ------------------------------------------- |
| `{ type: "allow", permissions?, scope?, expiresAt?, sessionMetadata? }` | 해당 제한을 적용하여 클라이언트 연결을 허용합니다. |
| `{ type: "deny", reason?, message?, action? }` | 클라이언트 연결을 거부하며 이후 후크는 실행하지 않습니다. |
| `undefined`                                                             | 변하지 않은                                   |

- 플러그인은 플러그인 ID 순서로 한 번에 하나씩 실행되며 각 플러그인은 이전 플러그인이 범위를 좁힌 요청을 확인합니다.
- `permissions` 및 `scope`는 세션 액세스 범위를 좁힐 수만 있습니다.
- ISO 8601 타임스탬프인 가장 빠른 `expiresAt`가 승리합니다.
- `sessionMetadata`는 얕은 병합입니다.
- `action`는 `{ type: "open_url", url, label? }`입니다. Paseo는 URL이 `http:` 또는 `https:`가 아니면 이를 삭제합니다.
- `reason`는 최대 64자입니다.

실패는 [결정 후크](#decision-hooks) 규칙을 따릅니다.

### access.policy.before {#accesspolicybefore}

데몬이 클라이언트의 변경 사항을 액세스 정책이나 데몬 비밀번호에 적용하기 전에 실행됩니다. `{ request }` 수신:

- `{ kind: "policy", previousMode, mode, previousRelayRequiresAuth, relayRequiresAuth }`
- `{ kind: "password", action: "set" | "clear" }`

`PluginAccessPolicyDecision`(`{ type: "allow" }`, `{ type: "deny", message? }` 또는 `undefined`)를 반환합니다. `deny`는 변경을 차단합니다. 실패는 [결정 후크](#decision-hooks) 규칙을 따릅니다.

### access.invitation.before {#accessinvitationbefore}

데몬이 액세스 초대를 생성하거나 사용하기 전에 실행됩니다. `{ request }`를 전달받습니다.

- `{ kind: "create", targetKind, targetAccountId?, targetLabel?, targetPermissions?, expiresInMs? }`
- `{ kind: "redeem", targetKind, targetAccountId }`

`targetKind`는 `"existing_account"` 또는 `"new_account"`입니다. 위와 같이 `PluginAccessPolicyDecision`을 반환하세요. `deny`는 작업을 차단하며 초대 사용이 거부되면 해당 초대는 미사용 상태로 남습니다. 실패는 [결정 후크](#decision-hooks) 규칙을 따릅니다.

### 백그라운드 에이전트

에이전트 후크는 데몬의 개인용 일회용 도우미를 제외합니다. 백그라운드 에이전트와 백그라운드 작업공간의 에이전트는 동일한 후크를 사용합니다.

A [백그라운드 에이전트](/docs/sdk/agents-and-workspaces#run-a-helper-as-a-background-agent) 탭, 목록 및 관심에 숨겨진 도우미입니다. 모든 후크의 `agent.background` 그리고 `agent.open.before` 요청의 `background` 이다 `true` 우선, 조회 없이 건너뛸 수 있습니다.

```ts
server.addHook("agent.turn.after", async ({ agent }) => {
  if (agent.background) return; // A helper reports to the agent that created it.
  await notifyTeam(agent);
});
```

`background` 에이전트가 생성될 때 수정되며 후크로 변경할 수 없습니다. 없이 백그라운드 작업공간에서 생성된 에이전트 `background: true` 읽다 `false`. 0.16.0보다 오래된 호스트는 필드를 생략하므로 다음과 같이 읽습니다. `undefined`.

### 순서 및 반환된 값

```text
Creation request
  → agent.create.before hooks (plugin-ID order; registration order within each plugin)
  → resolve defaults and validate provider configuration
  → derive launch configuration with Paseo runtime tools and daemon prompt
  → agent.open.before hooks (same ordering; env and plugin-local tools and MCP servers)
  → set PASEO_AGENT_ID, PASEO_AGENT_CWD, and PASEO_WORKSPACE_ID when the agent has a workspace
  → open provider session and save agent configuration
```

| 콜백 반환                                        | 다음 콜백 수신                              |
| ------------------------------------------------------- | --------------------------------------------------- |
| `{ ...request, env: { ...request.env, REGION: "eu" } }` | 사전 요청 `REGION` 추가/교체          |
| `{ ...request, env: { REGION: "eu" } }`                 | 전체 재정의 맵이 대체된 이전 요청 |
| `undefined`                                             | 변경되지 않은 요청                                   |
| 잘못된 데이터를 던지거나 반환합니다.                          | 작업이 실패합니다. 나중에 콜백이 실행되지 않습니다         |

자동 완전 병합은 없습니다. `env` 플러그인 전체에 걸쳐 누적됩니다. `tools` 그리고 `mcpServers`
동일한 플러그인 내의 콜백에서만 누적됩니다. 대체 맵 또는 배열 반환
해당 범위의 이전 값을 대체합니다.

### 컨텍스트 및 정리

| 계약                           | 행동                                                                                                         |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `context.paseo`                    | 이 데몬에 연결된 기존 SDK                                                                            |
| `context.signal`                   | 호출 시간 초과 또는 플러그인 중지 시 중단되었습니다. 외부 요청으로 전달                                          |
| 입력 데이터                         | 분리된 스냅샷 반환된 요청 또는 SDK 명령을 통해 상태 변경                                        |
| 등록결과                | 멱등성 제거기(예: `const remove = server.addHook(...); remove();`                                         |
| 다시 로드, 비활성화, 제거, 종료 | 남은 등록이 제거되었습니다.                                                                                  |
| 알 수 없는 후크 이름                  | 등록 실패                                                                                               |
| 후크 시간 초과                       | 30초; 신호를 중단합니다. 알림 처리기는 오류를 기록합니다. [이름 지정 및 타이밍](#naming-and-timing)은 각 대기 후크의 기능을 알려줍니다. |
| 이벤트 핸들러 오류                | 플러그인에 대해 기록되었습니다. 원래 작업은 계속됩니다                                                              |
| 이벤트 전달                     | 라이브, 최선의 노력; 재생, 지속성 또는 자동 재시도 없음                                                    |
| 이벤트 동시성                  | 다양한 이벤트가 겹칠 수 있습니다. 콜백 완료 순서가 보장되지 않습니다.                                        |

### 전체 예시

| 플러그인                                                                                                 | 포함                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [lifecycle-logger](https://github.com/getpaseo/paseo/tree/main/plugin-examples/lifecycle-logger) | 에이전트, 작업공간, 작업 트리, 터미널 및 명령 후크, 환경 변수 값을 가린 JSON 로그 |
| [lifecycle-actions](https://github.com/getpaseo/paseo/tree/main/plugin-examples/lifecycle-actions) | 후속 조치, 권한(후크 안에서 직접 응답하는 예제이지만 대신 [결정 반환](#agentpermissionbefore)을 사용하세요), 환경, 공급자 전환, 작업 트리 선택 |
| [agent-configuration](https://github.com/getpaseo/paseo/tree/main/plugin-examples/agent-configuration) | MCP 주입과 Codex 샌드박스 및 승인 옵션 |
| [agent-tools](https://github.com/getpaseo/paseo/tree/main/plugin-examples/agent-tools) | 라벨을 대상으로 하는 도구 및 플러그인 프로세스의 파일 작업 |
| [worktrunk](https://github.com/getpaseo/paseo/tree/main/plugin-examples/worktrunk) | 작업 트리 관리자(`create`, `remove`, `restore`)와 에이전트 활동 마커 |

다음을 사용하여 로거 출력 읽기 `paseo plugin logs lifecycle-logger` 아니면 호스트의 `daemon.log`.

### 이름이 변경된 후크

이전 등록 방법은 2027년 4월 30일 이후에 더 이상 제거되지 않습니다. 기존 플러그인은 해당 동작을 유지합니다. 플러그인 내에서 기존 등록과 신규 등록이 혼합되어 등록 순서대로 실행됩니다. `addHook` 새 이름만 허용됩니다.

| 이전 등록                                   | 신규등록                                          |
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

## 사이드바 보기

`addSidebarView({ id, title, description?, Component })` 에 대한 선택적 교체를 등록합니다.
사이드바 콘텐츠 영역. 정리를 반환합니다. 사용자는 설정 > 사이드바에서 하나의 보기를 선택합니다.
등록해도 활성화되지 않습니다. 참조 [사이드바 보기 구축](/docs/plugins/sidebar-views) 소품의 경우,
참조 기반 쿼리 및 작업, 장치 상태 및 테마 토큰.

`client.sidebarView` (`PluginSidebarViewController`) 플러그인이 검사하고 그 사이를 전환할 수 있게 해줍니다.
자신의 등록된 사이드바 보기 플러스 `"default"`:

- `isActive(viewId)` 반품 `true` 그 뷰(또는 `"default"`)은 현재 활성화되어 있습니다. 조회수
  이 플러그인 설치가 소유하지 않은 경우 항상 반환됩니다. `false`.
- `select(viewId)` 이 플러그인에 등록된 플러그인 중 하나로 전환합니다. `viewId`s (or `"default"`). 전화
  소유되지 않은 뷰 ID가 있는 뷰는 활성 뷰를 변경하지 않고 거부됩니다.
- `selectDefault()` 복원 `"default"`.
- `toggle(viewId)` 활성화하다 `viewId` 비활성 상태이거나 다시 전환되는 경우 `"default"` 활동할 때.
- `subscribe(listener)` 활성 사이드바 보기 선택이 변경되면 이를 알리고
  정리 기능; Paseo는 플러그인이 중지되면 활성 구독도 해제합니다.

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

## 화면 및 사이드바 항목

화면은 플러그인 UI의 전체 페이지입니다. 사이드바 항목은 Paseo가 사이드바에 렌더링하는 구성 요소입니다.
머리글 또는 바닥글 그것이 언론이 하는 일을 결정합니다. 화면을 등록한 다음 화면을 여는 항목을 등록합니다.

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

`PluginScreenProps` 다음을 포함합니다:

| 필드        | 의미                                                                                                                                                                                                                                                                                                                           |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `theme`      | 입력됨 `PluginTheme` 활성 Paseo 테마의 색상 및 글꼴 크기 토큰입니다.                                                                                                                                                                                                                                                        |
| `host`       | 선택된 호스트 `id` 그리고 디스플레이 `label`.                                                                                                                                                                                                                                                                                           |
| `layout`     | `compact` 그리고 `ios`, `android`, or `web` 플랫폼.                                                                                                                                                                                                                                                                            |
| `params`     | 문자열 키와 값으로 화면을 열 때 사용한 매개변수입니다. `{}` 없을 때.                                                                                                                                                                                                                                                 |
| `openScreen` | 화면 호스트에서 이 플러그인 화면 중 하나를 엽니다. `{ screenId, params? }`. 알 수 없는 화면 ID가 발생합니다. 0.19.1보다 최신 버전의 Paseo 앱이 필요합니다. 세트 [`requirements.app`](#requirements) 또는 확인 `typeof openScreen === "function"` 오래된 앱에서.                                                                            |
| `navigation` | 선택적 클라이언트 탐색. `openAgent({ agentId, serverId? })` 그리고 `openWorkspace({ workspaceId, serverId? })` 열린 대상 `serverId`, 또는 생략된 경우 선택한 호스트에서. `openBrowser({ url, workspaceId, serverId? })` Electron에서만 사용할 수 있습니다. 참조 [링크와 브라우저](#external-links-and-workspace-browsers). |

If `navigation?.supportsFocusHost` 사실이에요, 통과하세요 `focusHost: true` to `openAgent` or `openWorkspace`.
Paseo는 작업 공간 사이드바에서 대상 호스트만 선택하고 프로젝트와 라벨을 지웁니다.
필터링하고 그룹화 모드를 유지합니다. 기존 필터를 유지하려면 옵션을 생략하세요.

```ts
if (navigation?.supportsFocusHost) {
  navigation.openAgent({ agentId, serverId, focusHost: true });
}
```

Paseo는 경로, 헤더, 닫기 작업, 호스트 선택기, 오류 경계 및 쿼리 클라이언트를 소유합니다. 플러그인은 화면 본문을 소유합니다.

`addScreen({ id, title, Component })` 화면을 등록합니다. `title` 화면 헤더의 제목은 다음과 같습니다.
[텍스트 표시](#runtime-translations)또는 화면의 매개변수를 가져와서 반환하는 함수
텍스트를 표시합니다. 매개변수나 언어가 변경되면 함수가 다시 실행됩니다. 유효하지 않거나 비어 있는 리터럴
제목은 거부됩니다. 빈 문자열을 던지거나 해결하는 제목 함수가 화면을 표시합니다.
대신 신분증; 화면은 여전히 ​​렌더링됩니다.

`openScreen({ screenId, params })` 봇 화면에 표시되는 봇과 같은 매개변수가 있는 화면을 엽니다.
매개변수는 화면의 URL 쿼리에 있으므로 다시 로드, 뒤로 및 앞으로, 화면 링크가 유지됩니다.
그들을. 모든 문자열 키가 작동합니다. 값은 문자열이어야 하며, 그 외의 것은 모두 발생합니다. 같은 것을 열다
다른 매개변수가 있는 화면에는 새 매개변수가 표시됩니다.

### 사이드바 항목

`addSidebarHeaderItem` 사이드바 상단에 행을 추가합니다. `addSidebarFooterItem` 행을 추가합니다
바닥글 아이콘 줄 위에 있습니다. `addSidebarFooterIcon` 해당 줄에 컴팩트 아이콘 작업을 추가합니다. 모두
3개 가져가다 `{ id, title, Component }` 그리고 정리 함수를 반환합니다. 제목은 항목에 라벨을 붙입니다.
설정 > 사이드바: 사용자가 항목을 재정렬하고 숨깁니다.

다음을 사용하여 바닥글 아이콘을 렌더링합니다. `SidebarFooterIcon` 에서 `@getpaseo/plugin/client/ui`. 각각
`addSidebarFooterIcon` 등록은 단일을 렌더링합니다. `SidebarFooterIcon` (or `null`), 일치
단일 슬롯 바닥글 예산입니다. 돌아오는 중 `null` 등록된 슬롯을 바닥글에 예약된 상태로 유지하거나
오버플로 메뉴; 조건부 콘텐츠가 있는 경우 등록의 정리 기능을 호출하여 슬롯을 해제합니다.
더 이상 적용되지 않습니다. 모두 통과 [아이콘](#icons) 다음과 같이 형성하다 `icon`, an `onPress` 콜백 및
선택적으로 `label` (도구 설명, 접근성 레이블 및 메뉴 레이블을 재정의합니다. 기본값은
현지화된 `title`), `active`, 그리고 `badge: { text, tone?, accessibilityLabel? }` (`tone` is
`"default" | "accent" | "warning" | "danger"`, 기본값은 `"accent"`; `accessibilityLabel`
기본값은 `text`). 휴대폰에서는 사이드바의 추가 메뉴에 해당 작업이 나타납니다. 넓은 레이아웃에서는
핵심 컨트롤은 먼저 인라인으로 유지되고 플러그인 아이콘은 오른쪽에서 왼쪽으로 바닥글 오버플로로 오버플로됩니다.
아이콘 라인에 공간이 부족할 때 메뉴. 확인 `!client.addSidebarFooterIcon` 만약에 등록하기 전에
플러그인은 이전 클라이언트를 대상으로 하며 거기에 머리글 또는 바닥글 행 대체를 유지합니다.

여러 호스트에 플러그인을 사용하면 앱이 표시하는 화면의 호스트에서 항목이 렌더링됩니다. 꺼짐
호스트 화면에서는 플러그인 화면 중 하나에서 마지막으로 선택되었거나 마지막으로 열린 호스트를 사용합니다.
해당 항목 중 첫 번째 호스트입니다.

`Component` 수신 `PluginSidebarItemProps`:

| 필드                     | 의미                                                                                       |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `theme`, `host`, `layout` | As in `PluginScreenProps`.                                                                    |
| `navigation` | `PluginScreenProps`와 동일합니다. 대상을 열면 항목의 팝오버와 컴팩트 사이드바가 닫힙니다. 이전 앱은 값을 전달하지 않습니다. |
| `currentScreen`           | `{ screenId, params }` 이 플러그인 화면이 항목 호스트에서 열려 있거나 `null`.            |
| `openScreen(input)` | 이 플러그인의 화면 중 하나를 엽니다. `{ screenId, params? }`를 전달하며 알 수 없는 화면 ID에는 예외가 발생합니다. |
| `openPopover(Content)`    | 열림 `Content` 와이드 레이아웃에서는 누른 행에 고정되고 컴팩트에서는 하단 시트로 고정됩니다. |

`Content`는 `theme`, `host`, `layout`, `navigation`, `close()` 및 `openScreen(input)`를 수신합니다.
화면, 에이전트, 작업 영역 또는 브라우저를 열면 팝오버가 닫힙니다.

팝오버는 호스트 스크롤 래퍼나 외부 패딩이 없는 원시 경계 캔버스를 구성 요소에 전달합니다.
(`minWidth: 280`, `maxWidth: 420`, `maxHeight: 440` 넓은 레이아웃에서; 바닥 시트
컴팩트 레이아웃에서 호스트 하단 안전 영역 여유 공간이 있는 80% 화면 높이). 나만의 것을 공급하세요
패딩하고 스크롤 가능한 몸체를 감싸십시오. `<ScrollView>` or `<FlatList>` 에서
`@getpaseo/plugin/client/ui` (예를 들어 `<View style={{ flex: 1, minHeight: 0 }}><Header /><ScrollView style={{ flex: 1 }}>...</ScrollView><Footer /></View>`)
따라서 하나의 레이아웃은 데스크톱 팝오버와 모바일 하단 시트에서 동일하게 작동합니다.

사이드바 키트를 사용하여 항목을 렌더링합니다. `@getpaseo/plugin/client/ui`:

| 구성요소           | 소품과 행동                                                                                                                                                                                                                                                                                 |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SidebarRow`        | 필수 `onPress`; 선택사항 `icon` (아무거나 [아이콘](#icons) 형태), `label`, `active`, `trailing`, `id`. 전체 너비 행. `trailing` 행의 누를 수 있는 항목 옆에 렌더링하므로 그 안에 있는 버튼이 자체적으로 누르게 됩니다. 다른 곳을 누르면 행이 눌러집니다. `id` 테스트 ID에서 한 항목의 행을 구분합니다. |
| `SidebarFooterIcon` | 필수 `icon` (아무거나 [아이콘](#icons) 양식) 및 `onPress`; 선택사항 `label`, `active`, `badge: { text, tone?, accessibilityLabel? }`. 하단 아이콘 라인에 아이콘 버튼을 렌더링하고, 오버플로되거나 전화 더보기 시트에 메뉴 항목을 렌더링합니다.                                                     |
| `SidebarSeparator`  | 소품이 없습니다. 행 그룹 사이의 사이드바 구분선입니다.                                                                                                                                                                                                                                    |

프레스가 해당 행에 착륙했든 그 행에 착륙했든 상관없이 팝오버는 누른 행에 고정됩니다.
`trailing` 콘텐츠이므로 행별 '더 보기' 버튼을 누르면 해당 행 옆에 팝오버가 열립니다.

```tsx
import type { PluginSidebarItemProps, PluginPopoverProps } from "@getpaseo/plugin/client";
import { SidebarFooterIcon, SidebarRow } from "@getpaseo/plugin/client/ui";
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

function InboxScreen({ theme }: { theme: PluginSidebarItemProps["theme"] }) {
  return <Text style={{ color: theme.colors.foreground }}>Inbox</Text>;
}

function InboxIcon({ currentScreen, openScreen }: PluginSidebarItemProps) {
  return (
    <SidebarFooterIcon
      icon="Inbox"
      active={currentScreen?.screenId === "inbox"}
      badge={{ text: "3", tone: "warning" }}
      onPress={() => openScreen({ screenId: "inbox" })}
    />
  );
}

client.addScreen({ id: "inbox", title: "Inbox", Component: InboxScreen });
client.addSidebarFooterItem({ id: "sync", title: "Sync", Component: SyncItem });
client.addSidebarFooterIcon({ id: "inbox", title: "Inbox", Component: InboxIcon });
```

던지는 아이템은 아무것도 렌더링하지 않습니다. 사이드바의 나머지 부분은 계속 작동합니다.

#### 한 항목에 여러 행이 있음

아이템의 `Component` 조각, 배열 또는 `null`, 하나의 항목이 목록을 렌더링할 수 있음
런타임에 변경됩니다. 설정에 항목이 한 번 나열되면 하나의 블록으로 이동하고 숨겨집니다. 이
항목은 봇당 행을 표시하고 해당 ID를 매개변수로 사용하여 봇의 화면을 엽니다.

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

#### 런타임 시 항목 추가 및 제거

`addSidebarHeaderItem`, `addSidebarFooterItem`, 그리고 `addSidebarFooterIcon` 입국 후 일하다
반환합니다. 각각은 제거제를 반환합니다. 항목을 다시 로드하지 않고 나타나고 사라집니다.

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

`addWorkspaceRowBadgeItem({ id, title, icon, Component })` 각 작업공간 아래 줄에 항목을 추가합니다.
행 자체 항목(호스트, 끌어오기 요청, 검사, 서비스, 레이블) 뒤의 사이드바에 있는 제목입니다.
`title` 그리고 `icon` 별도의 플러그인 그룹에 있는 사이드바의 **표시** 메뉴에서 항목 토글에 라벨을 지정합니다.
구분 기호 아래. 항목이 표시되기 시작합니다.

`Component` 플러그인 호스트의 작업공간 행당 한 번씩 렌더링하고 수신합니다.
`PluginWorkspaceRowBadgeItemProps`: `theme`, `host`, `layout`, 그리고 `workspaceId`. 세우다
`WorkspaceRowBadge` 에서 `@getpaseo/plugin/client/ui`, or `null` 할 말이 없을 때
작업 공간:

| 소품                 | 의미                                                                        |
| -------------------- | ------------------------------------------------------------------------------ |
| `icon`               | 선택사항. 모두 [아이콘](#icons) 형태, 선의 문자 크기로 그려집니다.             |
| `label`              | 선택사항. 짧은 단어. 둘 다 없는 배지 `icon` 도 아니다 `label` 아무것도 그리지 않습니다. |
| `tone`               | `"muted"` (기본값), `"success"`, `"warning"`, `"danger"`, or `"info"`.        |
| `accessibilityLabel` | 기본값은 `label`, 그러면 해당 항목의 `title`.                                  |

줄은 자체 항목처럼 배지 간격을 두고 반환됩니다. `null` 틈이 남지 않습니다. 최대한 많이 렌더링
당신이 원하는대로 배지. 모든 행
구성요소를 렌더링하므로 작업공간별로 가져오는 대신 여러 행에 걸쳐 하나의 쿼리를 공유합니다.
플러그인의 React Query 클라이언트는 호스트의 모든 구성 요소에서 공유됩니다.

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

이 API보다 오래된 앱에는 `addWorkspaceRowBadgeItem`; 전화하기 전에 확인해 보세요.

참조 [작업공간 행 배지 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/workspace-row-badges).

## 호스트 UI

Paseo 소유 UI를 다음에서 가져옵니다. `@getpaseo/plugin/client/ui` 클라이언트 코드에서. 이 예
제어된 모달을 열고, 호스트 아이콘을 렌더링하고, 토스트로 작업을 확인합니다.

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

### 마크다운

가져오기 `Markdown` 에서 `@getpaseo/plugin/client/ui` Paseo로 문자열을 렌더링하려면
웹, iOS 및 Android의 마크다운 프레젠테이션:

```tsx
import { Markdown } from "@getpaseo/plugin/client/ui";

<Markdown>{"## Review\n\nThe checks **passed**."}</Markdown>;
```

| 소품          | 유형                                     | 의미                                                                                                                                                                                                                                               |
| ----------- | ------------------------ | ------------------------------------------------------------------------ |
| `children`  | `string`                 | 마크다운. 업데이트하면 새 콘텐츠가 렌더링됩니다. `""`는 아무것도 렌더링하지 않습니다. |
| `workspace` | `WorkspaceRef \| string` | 선택 사항. 콘텐츠가 속하는 작업공간입니다. |

호스트는 테마, 텍스트 선택, 코드 블록, 테이블, 다이어그램 및 링크 처리를 제공합니다. 호스트의
[마크다운 매처](#markdown-matchers)가 적용됩니다.

상대 파일 링크 및 이미지와 `#12` 같은 코드 호스팅 서비스 참조는 작업공간을 기준으로
해석됩니다. 작업공간 패널처럼 작업공간 안에 있으면 `Markdown`이 해당 작업공간을 사용합니다. 화면, 설정 화면,
사이드바 항목이나 다른 작업공간을 사용하려는 경우 `workspace`를 전달하세요. 문자열 값은
플러그인의 호스트에 있는 작업공간 ID입니다. `WorkspaceRef`는 다른 호스트를 가리킬 수도 있습니다.

```tsx
import { Markdown } from "@getpaseo/plugin/client/ui";

export function Summary({ workspaceId }: { workspaceId: string }) {
  return (
    <Markdown workspace={workspaceId}>
      {"Fixes #12 in [the parser](src/parser.ts:42).\n\n![Timings](docs/timings.png)"}
    </Markdown>
  );
}
```

`workspace`가 지정되면 파일 링크는 해당 작업공간에서 파일을 열고 Markdown이 있는 팝오버,
모달 또는 컴팩트 사이드바를 닫습니다. 호스트에 해당 작업공간이 없다면 링크를 해석할 수
없습니다. `workspace`에는 0.22.4보다 새로운 Paseo 앱이 필요합니다. 이전 앱은 이를 무시하므로
플러그인이 이러한 링크에 의존한다면 [`requirements.app`](#requirements)를 지정하세요.

구성 요소는 페이지 패딩이나 스크롤 컨테이너를 추가하지 않습니다. 주변 레이아웃을 사용하거나
필요할 때 스크롤 보기. 콘텐츠를 가져오고 로드 또는 오류 상태를 표시하는 작업에 속합니다.
귀하의 플러그인에.

### 에이전트 채팅

가져오기 `AgentChat` 에서 `@getpaseo/plugin/client/ui` 에이전트의 대화 내용을 보여주기 위해
tab은 탭 헤더 없이 화면, 패널 또는 모달 내부에 표시됩니다. 이 화면에는 에이전트가 나열됩니다.
일반 메시지 상자를 통해 오른쪽에서 선택한 항목과 대화합니다.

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

| 소품       | 기본값                        | 의미                                                                     |
| ---------- | ------------------------------ | --------------------------------------------------------------------------- |
| `agentId`  | 필수                       | 표시할 에이전트입니다.                                                          |
| `hostId`   | 플러그인 설치 호스트 | 에이전트가 실행되는 호스트입니다.                                                 |
| `composer` | 에이전트 탭의 작성기       | `false` 작곡가 없이 대화를 보여줍니다. 객체가 그것을 구성합니다. |
| `testID`   | 없음                           | 채팅 루트의 테스트 식별자입니다.                                        |

`composer` 소요되는 시간:

| 필드         | 가치                        | 의미                                                                                                                                                                                                      |
| ------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `controls`    | `"all"` (기본값) 또는 `"none"` | `"all"` 에이전트 탭의 작성자입니다. `"none"` 텍스트 상자를 남기고 보내기: 모델, 모드 또는 사고 제어가 없고 파일을 첨부할 수 있는 방법(버튼, 붙여넣기 또는 놓기)이 없으며 음성, 자동 완성 또는 사용량 측정기가 없습니다. |
| `placeholder` | 문자열                      | 텍스트 상자의 자리 표시자를 바꿉니다.                                                                                                                                                                         |

대화는 호스트 자신의 것입니다. [타임라인 항목](#timeline-items) 귀하의 플러그인 및 기타
기여, 사용자가 위로 스크롤할 때의 이전 기록, 스트리밍, 권한, 되감기 및 로드,
오류 및 보관된 상태. 구성 요소는 상위 요소를 채우고 헤더를 추가하지 않습니다. 작곡가가 앉아 있다
바닥에 있고 화면 키보드 위로 이동합니다. 컴팩트 레이아웃에서는 다음과 같이 전체 화면을 표시합니다.
예제의 목록과 채팅이 교대로 수행됩니다.

에이전트 탭과 다른 동작:

- **권한 및 질문.** 사용자는 작곡가 유무에 관계없이 채팅에서 답변합니다.
- **주의가 필요합니다.** 작곡가와의 채팅은 다음과 같이 표시되는 동안 에이전트의 주의를 끕니다.
  집중 탭. 채팅이 없는 채팅은 절대로 지워지지 않으므로 미리 보기 페이지에서 에이전트가 숨겨지지 않습니다.
  사용자가 필요합니다.
- **키보드.** 한 화면에 여러 개의 채팅이 있으며, 사용자가 마지막으로 누르거나 입력한 채팅이 소유됩니다.
  작업 공간에서 초점이 맞춰진 창과 마찬가지로 이스케이프(중단)하고 보냅니다.
- **슬래시 텍스트.** `controls: "none"` 다음을 포함하여 사용자가 입력하는 모든 것 `/exit` 그리고
  `/clear`, 작성된 내용이 에이전트에게 전송됩니다. 탭의 작곡가와 함께, `/exit` 에이전트를 보관처리합니다.
  그리고 `/clear` 이를 보관하고 작업 공간에서 새로운 초안을 열면 화면이 사라집니다.
- **초안.** 채팅은 탭에 표시되는 것과 동일한 에이전트의 초안을 편집합니다. 사용자 파일링
  탭에 첨부된 초안을 그대로 유지하세요. `controls: "none"` 텍스트 상자 위에 표시됩니다.
  그곳에서 제거할 수 있으며 메시지와 함께 전송됩니다.
- **피임약 추적 없음.** 작업, 하위 에이전트 및 [작곡가 알약](#composer-pills) 탭 및 시트 열기
  작업 공간이므로 채팅에는 표시되지 않습니다.

탭이나 여러 채팅에도 열려 있는 에이전트를 표시하면 작업이 추가되지 않습니다. Paseo는 하나를 유지합니다.
에이전트당 실시간 구독.

이 API보다 오래된 앱에는 `AgentChat`; 내보내기는 정의되어 있지 않습니다. 확인하고 넘어지세요
에이전트 탭으로 돌아가기:

```tsx
{
  typeof AgentChat === "function" ? (
    <AgentChat agentId={agentId} composer={{ controls: "none" }} />
  ) : (
    <Button title="Open agent" onPress={() => navigation?.openAgent({ agentId })} />
  );
}
```

실행 가능 [에이전트 채팅 예시](https://github.com/getpaseo/paseo/tree/main/plugin-examples/agent-chat)
메시지 상자, 탭 작성기, 작성기 없음 사이를 전환합니다.

### 모달

`Modal` 컴팩트 레이아웃에서는 하단 시트를 사용하고 그렇지 않으면 중앙에 위치한 대화 상자를 사용합니다. 플러그인이 소유
는 `open` 상태.

| 소품           | 유형                      | 필수 | 행동                                     |
| -------------- | ------------------------- | -------- | -------------------------------------------- |
| `title`        | `string`                  | 예      | 모달과 표시되는 헤더에 레이블을 지정합니다.     |
| `icon`         | `ReactNode`               | No       | 헤더의 제목 앞에 렌더링됩니다.      |
| `open`         | `boolean`                 | 예      | 다음과 같은 경우 모달 콘텐츠를 표시합니다. `true`.         |
| `onOpenChange` | `(open: boolean) => void` | 예      | 수신 `false` 사용자가 그것을 닫을 때. |
| `children`     | `ReactNode`               | 예      | 포함 `Modal.Content`.                    |

`Modal.Content` 호스트 렌더링 헤더 아래의 본문을 소유합니다.

| 소품                    | 유형                   | 기본값            | 행동                                                                          |
| ----------------------- | ---------------------- | ------------------ | --------------------------------------------------------------------------------- |
| `children`              | `ReactNode`            | 필수           | 헤더 아래의 본문 콘텐츠입니다.                                                    |
| `style`                 | `StyleProp<ViewStyle>` | —                  | 빈 공간을 포함하여 전신 뷰포트의 스타일을 지정합니다. 배경으로 사용합니다.        |
| `contentContainerStyle` | `StyleProp<ViewStyle>` | 패딩 24, 간격 16 | 콘텐츠 레이아웃을 재정의합니다. 세트 `padding: 0, gap: 0` 가장자리에서 가장자리까지 행의 경우.     |
| `scrollable`            | `boolean`              | `true`             | 호스트가 본문을 스크롤합니다. 세트 `false` 자신만의 스크롤러가 있는 제한된 몸체의 경우. |

평원 `Modal.Content` 이미 패딩되어 있고 스크롤 가능합니다. 두 번째 패딩 래퍼 추가 방지
다른 삽입을 원하지 않는 한. 본문 스타일은 호스트 헤더, 드래그 핸들 및 해제 컨트롤을 그대로 유지합니다.
손대지 않은. 호스트는 컴팩트 네이티브 레이아웃에서 하단 안전 영역 공간을 예약합니다. 콘텐츠 패딩 설정
0으로 설정하면 해당 공간이 아닌 장식용 삽입물이 제거됩니다. 키보드 정리는 별도로 처리됩니다.

와 `scrollable={false}`, 본문은 사용 가능한 시트 높이를 채우고 중앙에 있는 대화 상자는 다음을 사용합니다.
사용 가능한 높이의 85%. 사용 `flex: 1, minHeight: 0` 당신의 목록에. 기본 스크롤 대화상자는 그대로 유지됩니다.
넓은 레이아웃에서 콘텐츠 크기가 조정됩니다. 프레젠테이션은 좁은 데스크탑 창을 포함하여 창 크기를 따릅니다.
그리고 넓은 정제.

닫기 버튼, 백드롭, 플랫폼 뒤로 동작, 웹 Esc 키, 컴팩트 시트 동작 닫기
모달. 해고 전화 `onOpenChange(false)`; 플러그인을 업데이트해야 합니다 `open` 그것을 닫으려면.

모달 하위 항목은 플러그인 런타임 컨텍스트를 유지합니다. `usePaseo`, `useRpc`, `useWorkspace`, 그리고
`useAgent` 그 안에서 일하세요.

### 스크롤

가져오기 `ScrollView` 그리고 `FlatList` 에서 `@getpaseo/plugin/client/ui` React Native 스크롤러
Paseo의 몸짓에 맞서 싸울 것입니다. React Native props와 refs를 허용합니다.

- 탭, 칩, 넓은 테이블, 코드 등 모든 표면의 **모든 수평 스크롤러**. 와 `horizontal`,
  목록에서 시작되는 옆으로 스와이프하면 목록이 스크롤됩니다. 휴대폰에서는 열리거나 닫히지 않습니다.
  측면 패널과 시트에서는 시트를 끌지 않습니다. 에이 `react-native` 수평 스크롤러
  iOS 및 Android에서 패널로 스와이프하는 기능이 손실될 수 있습니다.
- **모달 또는 팝오버의 모든 스크롤러.** 컴팩트 시트에서 목록은 설명된 대로 시트의 드래그를 공유합니다.
  아래. 팝오버에는 호스트 스크롤 래퍼가 없으므로 스크롤 가능한 팝오버 본문을 `<ScrollView>` or
  `<FlatList>` (`style={{ flex: 1 }}` 안에 `<View style={{ flex: 1, minHeight: 0 }}>` 컨테이너);
  데스크탑 팝오버의 일반 스크롤러와 컴팩트 바텀 시트의 시트 인식 스크롤러를 렌더링합니다.

모달 또는 팝오버 외부의 수직 스크롤러는 어느 가져오기에서나 동일하게 작동합니다. 바텀 시트를 가져오지 마세요.
또는 제스처 라이브러리를 직접 사용할 수 있습니다.

하나의 수직 스크롤 소유자를 사용하십시오: 기본 모달 본문 또는
`scrollable={false}`. 기본 스크롤 본문 내에 중첩된 고정 높이 수직 목록이 경쟁할 수 있습니다.
Android의 제스처 시트와 함께. 가로 스크롤은 호스트의 세로 본문과 공존할 수 있습니다.

기본 본문과 SDK 목록은 모두 기본 시트 동작을 공유합니다. 스크롤하기 전에 위로 드래그하여 확장하세요.
축소하거나 닫으려면 목록 상단을 아래로 드래그하세요. `scrollable={false}` 호스트의 스크롤을 제거합니다
이러한 동작을 변경하지 않고 컨테이너에 추가합니다. 다음과 같은 목록 방법을 사용하기 전에 시트를 확장하세요.
`scrollToEnd`; 시트 잠금 목록은 가장 큰 높이 아래로 오프셋됩니다.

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

가로 탭의 경우 `<ScrollView horizontal style={{ flexGrow: 0 }}>…</ScrollView>` 안에
기본값 `Modal.Content`. 호스트에서 콘텐츠의 수직 스크롤을 유지합니다.

### 복사하여 붙여넣기

`copyText(text): Promise<void>` 앱을 실행하는 기기의 클립보드에 씁니다. 다음에서 전화하세요.
사용자 작업을 수행하고 성공을 보고하기 전에 이를 기다립니다. 플랫폼이 복사를 거부하거나
클립보드를 사용할 수 없습니다. 브라우저 권한 및 보안 컨텍스트 요구 사항은 계속 적용됩니다.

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

프로그래밍 방식 복사와 기본 텍스트 선택은 별도의 상호 작용입니다. 사용 `<Text selectable>`
길게 누르기 선택 및 OS 복사. 가져오기 `TextInput` 에서 `@getpaseo/plugin/client/ui` 모달 형식의 경우. React Native를 허용합니다.
props 및 refs를 입력하고, OS Paste를 지원하고, 네이티브 시트에 포커스를 등록하여 키보드가
양식을 올릴 수 있습니다. 시트 외부에서는 일반 입력을 사용합니다. 일반 React Native 입력은 다음을 지원합니다.
붙여넣기도 하지만 시트에 포커스를 등록하지 않습니다. 키보드가 그것을 덮을 수 있습니다. 클립보드를 읽지 않았습니다.
OS Paste를 위해서는 API가 필요합니다. 기본 플러그인과 더 이상 사용되지 않는 플러그인에서 DOM 클립보드 코드를 피하세요.
`Clipboard` 수출 `react-native`.

실행 가능 [모달 UI 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/modal-ui)
패딩된 양식, 전체 너비 행, 가상화된 목록, 가로 탭 및 복사/붙여넣기 입력이 포함되어 있습니다.

### 토스트

`useToast()` 두 가지 메소드를 반환합니다.

| 방법                    | 행동                                                    |
| ------------------------- | ----------------------------------------------------------- |
| `show(message, options?)` | 다음을 제외하면 2,200ms 동안 토스트 메시지를 표시합니다. `durationMs` 공급됩니다. |
| `error(message)`          | 3,200ms 동안 오류 토스트를 표시합니다.                          |

`show` 다음 옵션을 허용합니다.

| 옵션       | 유형                                                       | 기본값     |
| ------------ | ---------------------------------------------------------- | ----------- |
| `variant`    | `"default" \| "info" \| "success" \| "warning" \| "error"` | `"default"` |
| `durationMs` | `number`                                                   | `2200`      |

다른 알림을 표시하면 현재 표시된 알림이 대체됩니다. 빈 메시지는 무시됩니다.

### 아이콘

모든 기여 `icon` 필드는 세 가지 형식 중 하나를 사용하여 입력합니다. `PluginIcon` in
`@getpaseo/plugin/client`:

| 양식        | 예                     | 다음 용도로 사용하세요.                                          |
| ----------- | --------------------------- | --------------------------------------------------- |
| 루시드 이름 | `icon: "Scan"`              | 모두 [루시드 아이콘](https://lucide.dev/icons/).       |
| 인라인 SVG  | `icon: { svg: reviewIcon }` | 루사이드에는 브랜드 마크나 아이콘이 없습니다.       |
| 구성요소   | `icon: ReviewBadge`         | 카운터와 같이 상태에 따라 변경되는 아이콘입니다. |

첨부 소스는 Lucide 이름 또는 인라인 SVG(`PluginSerializableIcon`) 왜냐하면 각각의
첨부된 항목은 해당 소스의 아이콘을 저장합니다.

Paseo는 기여가 등록될 때 아이콘의 유효성을 검사합니다. 알 수 없는 Lucide 이름 또는 SVG
규칙을 위반하면 다음과 같은 이유로 플러그인이 실패합니다.

```text
Workspace panel review has an invalid icon: script elements are not allowed
```

Paseo는 표면의 아이콘 크기로 인라인 SVG를 그리고 표면의 아이콘 색상을 다음과 같이 전달합니다.
`currentColor`. 다음으로 칠하기 `currentColor` 주제를 따르다; 고정 채우기는 색상을 유지합니다.

구성 요소가 수신합니다. `PluginIconProps`, `{ size, color }`, 해당 크기 내에서 렌더링됩니다. 헤더
버튼과 작곡가 알약 통과 [`PluginButtonIconProps`](#custom-icons-and-popover-content).

#### SVG 규칙

인라인 SVG, 공급자 아이콘 및 사용 소스 아이콘은 동일한 규칙을 따릅니다.

- 하나 `<svg>` 문서 크기는 64KiB 이하입니다.
- No `<script>`, `<style>`, or `<foreignObject>` 요소.
- 다음과 같은 이벤트 처리기 속성이 없습니다. `onclick`, 그리고 아니 `javascript:` URL.
- `href` 그리고 `xlink:href` 같은 문서의 조각만 가리킵니다. `#mark`.

#### SVG 마크업 출시

클라이언트 모듈에 마크업을 유지합니다.

```ts
// client/icons.ts
export const reviewIcon = `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
  <path d="M4 4h16v16H4z" />
</svg>`;
```

아니면 `.svg` 제출하다 `client/` 그리고 그것을 가져옵니다. 플러그인 컴파일러는 파일의 마크업을 다음과 같이 묶습니다.
문자열. TypeScript가 가져오기를 허용하도록 모듈을 한 번 선언합니다.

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

`Icon` 에서 `@getpaseo/plugin/client/ui` 자신의 UI에 아이콘을 그립니다. 플러그인 번들이 하는 일
수입하지 않음 `lucide-react-native` or `react-native-svg`.

| 소품    | 유형         | 필수         | 행동                                                     |
| ------- | ------------ | ---------------- | ------------------------------------------------------------ |
| `name`  | `string`     | `name` or `icon` | 루시드 아이콘 이름입니다.                                            |
| `icon`  | `PluginIcon` | `name` or `icon` | 위의 아이콘 형태.                                         |
| `size`  | `number`     | No               | 아이콘 너비와 높이. 기본값은 24입니다.                       |
| `color` | `string`     | No               | 아이콘 색상 및 SVG `currentColor`. 플러그인 테마 토큰을 사용하세요. |

알 수 없는 이름이나 규칙을 위반하는 SVG는 아무것도 렌더링하지 않습니다.

`ProviderIcon` 내장, 카탈로그 또는 플러그인 제공 에이전트 공급자에 대한 Paseo 아이콘을 렌더링합니다.
언제 `hostId` 생략하면 현재 플러그인 설치 호스트를 사용합니다. 통과 `hostId` 명시적으로
사이드바 보기와 같이 호스트 전체에서 렌더링할 때.

```tsx
<ProviderIcon provider="codex" size={18} color={theme.colors.foreground} />
<ProviderIcon provider="codex" hostId={host.id} size={18} color={theme.colors.foreground} />
```

| 소품       | 유형     | 필수 | 행동                                                     |
| ---------- | -------- | -------- | ------------------------------------------------------------ |
| `provider` | `string` | 예      | 제공업체 ID(예: `codex`, `claude`, or `cursor`.         |
| `hostId`   | `string` | No       | 대상 호스트 ID입니다. 기본값은 현재 플러그인 설치입니다. |
| `size`     | `number` | No       | 아이콘 너비와 높이. 기본값은 24입니다.                       |
| `color`    | `string` | No       | 아이콘 색상 및 SVG `currentColor`. 플러그인 테마 토큰을 사용하세요. |

알 수 없는 공급자는 Paseo의 표준 공급자 대체를 렌더링합니다.

`ProjectIcon` 프로젝트의 구성된 아이콘이나 결정적인 문자 자리 표시자를 렌더링합니다. 함께 가져오기 `ProviderIcon` 에서 `@getpaseo/plugin/client/ui`.

```tsx
<ProjectIcon project={project} size={18} />
```

| 소품          | 유형         | 필수 | 행동                                                                        |
| ------------- | ------------ | -------- | ------------------------------------------------------------------------------- |
| `project`     | `ProjectRef` | 예      | 대상 프로젝트 참조(`hostId` 그리고 `id`, Paseo의 호스트 스토어에서 해결됨) |
| `size`        | `number`     | No       | 아이콘 너비와 높이(px)입니다. 기본값은 16입니다.                                    |
| `displayName` | `string`     | No       | 문자로 된 자리 표시자의 대체 이름입니다. 기본값은 호스트 프로젝트 이름입니다.  |
| `testID`      | `string`     | No       | 아이콘 컨테이너로 전달되는 선택적 테스트 식별자입니다.                       |

## 채팅 바닥글 항목 {#chat-footer-items}

`client.addChatFooterItem({ id, Component })` 플러그인 호스트의 각 대화형 스크롤 채팅 하단에 에이전트별 구성 요소를 등록하고 정리 기능을 반환합니다. 작성기 위에 고정되어 있는 대신 대화와 함께 스크롤되는 실시간 에이전트별 상태, 후속 프롬프트 또는 작업 카드에 사용하세요.

`Component` 수신 `PluginChatFooterItemProps`:

| 필드                     | 의미                                                                         |
| ------------------------- | ------------------------------------------------------------------------------- |
| `theme`, `host`, `layout` | As in `PluginScreenProps`.                                                      |
| `agentId`                 | 대화의 에이전트 ID입니다.                                                    |
| `workspaceId`             | 에이전트의 작업공간입니다. 여기에 아무것도 없고 이전 앱에서는 정의되지 않습니다.      |
| `navigation` | `PluginScreenProps`와 동일합니다. 이전 앱은 값을 전달하지 않습니다. |
| `openScreen(input)`       | 이 플러그인의 화면 중 하나를 엽니다. `{ screenId, params? }`. 알 수 없는 ID가 발생합니다. |

바닥글 항목은 플러그인 클라이언트를 prop으로 받지 않습니다. 오디오를 재생하려면 기여 클로저의 `client.playAudio`를 구성 요소에 전달하세요. 클라이언트에 접근할 수 있는 명령 또는 작업 핸들러에서도 오디오를 재생할 수 있습니다.

호스트는 수평 패딩이나 카드 크롬이 적용되지 않은 채팅 열 너비의 원시 경계 캔버스를 각 항목에 제공합니다. 자신만의 간격과 스타일을 제공하거나 반환하세요. `null` 표시할 내용이 없을 때(복귀) `null` 빈 채팅 프롬프트는 그대로 유지됩니다).

플러그인 바닥글 항목은 Paseo의 차례 상태 행, 보류 중인 허가 카드 및 작곡가 하단 정리 이전 등록 순서로 렌더링되므로 Paseo의 자체 승인은 작곡가와 가장 가까운 상태로 유지됩니다. 각 항목은 자체 오류 경계에서 렌더링됩니다. 한 항목을 던져도 다른 플러그인이나 기록이 손상되지 않습니다. 대화형 에이전트 탭, 시트 및 `<AgentChat />` 렌더링 바닥글 항목을 포함하지만 읽기 전용 하위 에이전트 보기에서는 이를 생략합니다.

다음을 사용하여 구성 요소 내부의 반응 상태를 읽습니다. `useAgent(agentId, selector)` 또는 플러그인 RPC 및 구독. 이 API보다 오래된 앱에는 `addChatFooterItem`, 그러니 확인해 보세요 `if (!client.addChatFooterItem) return () => {};` (또는 이전 정리를 반환) 호출하기 전에. 사용하지 마십시오 `typeof client.addChatFooterItem === "function"` 와 `else` 지점이기 때문에 `addChatFooterItem` 에 필요합니다 `PluginClientContext` TypeScript는 그 범위를 좁힙니다. `else` 분기하다 `never`:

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

플러그인은 에이전트 타임라인 항목을 자체 데이터 및 React Native 렌더러로 대체할 수 있습니다. 둘 다
등록은 고객 기여입니다. Paseo는 렌더를 구축하는 동안 변환기를 적용합니다.
모든 라이브 스트리밍 업데이트를 포함한 모델입니다.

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

`query.itemType`은 안정적인 상위 수준 선택자입니다. Paseo는 `"plugin"` 항목을
변환기에 전달하지 않습니다. `transform` 안에서 선택된 항목을 검사하세요.
공급자 또는 도구별 인식. 돌아오는 중 `undefined` 원래 항목을 유지합니다. 돌아오는 중
`items` 그것을 대체합니다; 빈 배열이 이를 제거합니다. 품목 `data` JSON과 호환되어야 합니다. 는 `phase`
입력은 `"streaming"` 라이브 어시스턴트 메시지, 도구 호출 실행 및 추론 로딩
it is `"complete"` 커밋되거나 가져온 메시지와 완성된 도구 또는 추론을 위해.
어시스턴트 및 추론 콜백은 다음을 포함하여 각 업데이트에 대해 누적된 전체 텍스트를 수신합니다.
단락 구분 기호. Paseo는 기본 Markdown을 분할하거나 그룹화하기 전에 변환기를 호출합니다.
개요의 도구. 청구된 보조 메시지는 스트리밍 전체에서 하나의 소스 항목으로 유지됩니다.
반환 `undefined` 첫 번째 텍스트가 식별하기에 충분하지 않은 경우 인식 가능할 때까지.
각 교체는 선택적 플러그인 로컬을 설정할 수 있습니다. `id`; 그렇지 않으면 Paseo는 해당 인덱스를 사용합니다.
소스 항목의 출력.

`user_message` 항목은 `images`에 이미지만 나열하며 다른 첨부 파일은 포함하지 않습니다. 이미지를
전송한 클라이언트에서 기록이 다시 로드될 때까지 `path`는 `""`이고, 알 수 없는 `fileName` 또는
`size`는 각각 `""` 또는 `0`입니다. 이미지 없는 프롬프트에는 `images`가 없으므로 `item.images?.length`를 검사하고,
이미지를 열기 전에 `path`를 확인하세요.

도구 호출 항목은 공급자별 값을 전달할 수 있습니다. `item.metadata`, 다음과 같이 입력됨
`Record<string, unknown>`. 키를 사용하기 전에 키가 존재하는지, 예상하는 유형인지 확인하세요.

OMP 세트 `item.metadata.intent`, 에이전트가 전화를 건 이유를 설명하는 짧은 문자열입니다. 결석이다
OMP가 의도를 기록하지 않을 때. OMP 19 이상에서는 활성화하지 않으면 Paseo 에이전트에 대해 기록하지 않습니다.
OMP `tools.intentTracing` 설정 또는 설정 `PI_INTENT_TRACING`. Paseo의 내장 타임라인은 그렇지 않습니다.
그것을 표시하십시오.

렌더러는 `agentId`, `workspaceId`, `item`, `timestamp`, `theme`, `host`, `layout`,
`navigation`, `openScreen`을 받습니다. `workspaceId`는 에이전트의 작업공간이며 해당 에이전트가
이 호스트에 작업공간이 없는 경우 정의되지 않습니다. `openScreen({ screenId, params? })`는 플러그인의 화면을 엽니다. 알 수 없는
ID를 전달하면 예외가 발생합니다. 이전 앱은 `workspaceId`, `navigation`, `openScreen`을 전달하지 않으므로 해당 값이
없으면 이를 필요로 하는 동작을 숨기세요. Paseo는 다음을 검증합니다.
`item.data` 렌더링하기 전에 등록된 스키마를 사용합니다. 변압기를 동기식으로 유지하고
결정론적. Paseo는 소스 항목 참조로 결과를 메모하고 다음에서 대체 ID를 도출합니다.
소스 행이므로 하나의 스트리밍 항목에 대한 업데이트가 해당 렌더러를 다시 탑재하지 않습니다. 렌더링 `<StreamedText text={item.data.text} phase={item.data.phase} />` 에서
`@getpaseo/plugin/client/ui` Paseo의 보조 행과 같은 속도로 진행되는 일반 텍스트의 경우. React Native를 허용합니다.
`Text` 소품(포함 `style`) 기본적으로 보조 타이포그래피와 전경색을 제공합니다.
완료하면 전문이 즉시 표시됩니다. 호스트는 스트리밍하는 동안 속도를 소유합니다. Paseo 0.13 이상이 필요합니다.

채팅 찾기(Ctrl 또는 Cmd+F)는 쿼리가 다음과 같은 경우 대체 행의 텍스트를 찾아서 강조 표시합니다.
원본 메시지와 일치합니다. 호스트는 원본 프롬프트 텍스트 또는 보조자 답변을 검색합니다.
Markdown 구문이 제거되면 앱은 렌더러가 그리는 텍스트에서 일치하는 항목을 계산합니다.
렌더러에 의해서만 추가된 텍스트는 독립적으로 색인화되지 않습니다. 일치는 렌더링된 범위 내에서 유지됩니다.
차단하고 건너뛰기 버튼, 아이콘 및 다음이 포함된 항목을 찾습니다. `aria-hidden="true"`. 다음에서만 실행 찾기
웹 및 데스크톱 앱.

### 데몬에서 타임라인 행 추가

서버 핸들러는 정식 기록에 플러그인 소유 행을 추가할 수 있습니다.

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

| 필드     | 유형             | 필수 | 행동                                                       |
| --------- | ---------------- | -------- | -------------------------------------------------------------- |
| `type`    | `"plugin"`       | 예      | 플러그인 타임라인 변형을 선택합니다.                           |
| `id`      | `string`         | 예      | 안정적인 플러그인-로컬 ID. 이를 재사용하면 이전 행이 대체됩니다. |
| `kind`    | `string`         | 예      | 등록된 렌더러를 선택합니다.                               |
| `version` | 양의 정수 | 예      | 렌더러 계약 버전을 선택합니다.                         |
| `data`    | JSON 호환  | 예      | 렌더러 페이로드는 JSON 직렬화 후 최대 64KiB입니다.     |

데몬 스탬프 `pluginId` 호출 플러그인 세션에서 이 RPC를 비플러그인에서 거부합니다.
세션. 행은 실시간으로 나타나고 타임라인을 다시 가져와도 유지되며 최신 값만 유지합니다.
동일한 플러그인과 `id`. 렌더러가 누락된 경우 Paseo는 사용할 수 없는 기존 행을 표시합니다.

`kind` 소문자로 시작하고 소문자, 숫자 또는 하이픈을 포함합니다.
규칙 `addTimelineRenderer` 적용됩니다. 데몬은 다른 것을 거부합니다. `kind`. 데몬은 거부합니다 `data` 위에
자르는 대신 제한하세요. 이 작업을 지원하는 데몬은 광고합니다.
`server_info.features.pluginTimelineItems`.

## 코드 블록 렌더러 {#code-block-renderers}

`client.addCodeBlockRenderer({ id, languages, render })`는 일반 코드 블록 대신 요소를 사용하여 분리된 코드 블록을 그립니다. 표, 차트, 카드 등 텍스트보다 그려서 읽기 쉬운 콘텐츠에 사용하세요. 정리 함수를 반환합니다.

이 플러그인은 `checklist` 코드 블록을 사용자가 선택할 수 있는 행으로 변환합니다.

```tsx
// index.client.tsx
import type { PluginClientContext } from "@getpaseo/plugin/client";
import { useState } from "react";
import { Pressable, Text, View } from "react-native";

function Checklist({ items, color }: { items: string[]; color: string }) {
  const [done, setDone] = useState<ReadonlySet<number>>(new Set());
  const toggle = (index: number) => {
    const next = new Set(done);
    if (!next.delete(index)) next.add(index);
    setDone(next);
  };
  return (
    <View style={{ gap: 8 }}>
      {items.map((item, index) => (
        <Pressable
          key={index}
          accessibilityRole="checkbox"
          accessibilityState={{ checked: done.has(index) }}
          onPress={() => toggle(index)}
        >
          <Text style={{ color }}>
            {done.has(index) ? "☑" : "☐"} {item}
          </Text>
        </Pressable>
      ))}
    </View>
  );
}

export default function contribute(client: PluginClientContext) {
  if (!client.addCodeBlockRenderer) return () => {};
  return client.addCodeBlockRenderer({
    id: "checklist",
    languages: ["checklist"],
    render({ code, phase, theme }) {
      if (phase === "streaming") return null;
      const items = code.split("\n").filter((line) => line.trim() !== "");
      if (items.length === 0) return null;
      return <Checklist items={items} color={theme.colors.foreground} />;
    },
  });
}
```

| 필드                     | 의미                                                                                           |
| ----------- | ------------------------------------------------------------------------------------------------------------------- |
| `id`        | 플러그인의 코드 블록 렌더러 중에서 고유합니다. 소문자, 문자, 숫자, 하이픈 순입니다.               |
| `languages` | 렌더링할 코드 블록 언어. 여는 백틱 또는 물결표 다음의 첫 단어이며 대소문자를 구분하지 않습니다. |
| `render`    | 표시할 요소를 반환하거나, 블록을 그대로 두려면 `null` 또는 `undefined`를 반환합니다. 동기식으로 실행되므로 `async`가 아닙니다. |

`render`는 컴포넌트가 아닌 일반 함수입니다. 이 안에서 후크를 호출하지 마세요. `<Checklist />` 같은 컴포넌트를 반환하고 그 컴포넌트에서 후크를 호출하세요. Paseo는 하나의 블록에 대해 `render`를 여러 번 호출할 수 있으므로 빠르게 실행되고 부작용이 없도록 구현하세요.

`render`는 `PluginCodeBlockRenderInput`를 수신합니다.

| 필드                     | 의미                                                                                           |
| ------------------------- | ------------------------------------------------------------------------------ |
| `code` | 코드 블록의 시작과 끝을 표시하는 펜스 사이의 텍스트입니다. |
| `language`                | 블록의 언어는 소문자입니다. 하나의 렌더러가 여러 개를 처리할 수 있습니다.            |
| `phase`                   | 이 블록이 아직 기록되는 동안에는 `"streaming"`, 그렇지 않으면 `"complete"`입니다. |
| `closed`                  | Markdown에 펜스를 닫는 줄이 있는지 나타냅니다. |
| `messagePhase`            | 블록이 포함된 메시지의 작성이 끝나고 새 텍스트가 더 이상 나타나지 않을 때까지는 `"streaming"`, 그 이후에는 `"complete"`입니다. |
| `context`                 | Markdown이 표시되는 위치입니다. 다음 표를 참조하세요.                               |
| `theme`, `host`, `layout` | As in `PluginScreenProps`.                                                                        |

`phase`와 `closed`는 개별 블록의 상태를 나타내며, `messagePhase`는 전체 메시지의 상태를 나타냅니다.

| 블록의 상태 | `phase` | `closed` | `messagePhase` |
| ----------- | ------- | -------- | -------------- |
| 아직 작성 중 | `"streaming"` | `false` | `"streaming"` |
| 블록이 닫혔으며 에이전트가 그 아래에서 계속 작성 중 | `"complete"` | `true` | `"streaming"` |
| 작성이 완료된 메시지에서 블록이 닫힘 | `"complete"` | `true` | `"complete"` |
| 작성이 완료된 메시지에서 닫는 줄이 없음 | `"complete"` | `false` | `"complete"` |

양식 전송처럼 전체 응답이 끝난 뒤 수행해야 할 작업을 제공하려면 `messagePhase`가 `"complete"`가 될 때까지 기다리세요. Paseo는 매우 긴 메시지를 잘라낼 수 있으며, 이 경우 나머지 내용이 화면에 표시되지 않아도 `messagePhase`는 `"complete"`가 됩니다. 잘렸을 가능성이 있는 블록에 대해 작업을 수행하기 전에 `closed`를 확인하세요. 파일 미리 보기처럼 스트리밍하지 않는 Markdown에서는 `messagePhase`가 항상 `"complete"`입니다.

`context`는 귀하가 얻을 ID를 결정합니다.

| `context`     | ID                      | 블록이 있는 곳                                                                                  |
| ------------- | ------------------------ | --------------------------------------------------------------------------------------------------- |
| `"agent"`     | `workspaceId`, `agentId` | 계획, 질문, 에이전트 패널, 작곡가 팝오버를 포함한 에이전트 채팅입니다.             |
| `"workspace"` | `workspaceId`            | 파일 미리 보기, 끌어오기 요청 설명, 읽기 전용 하위 에이전트 채팅과 같은 기타 작업 영역 콘텐츠입니다. |
| `"global"`    | 없음                     | 화면 중 하나와 같이 작업 공간 외부에서 마크다운합니다.                                       |

ID를 읽기 전에 `context`를 확인하세요.

```tsx
render(input) {
  if (input.context !== "agent") return null;
  return <AgentCard agentId={input.agentId} source={input.code} />;
}
```

렌더러는 플러그인 호스트의 마크다운(채팅, 계획 및 질문 카드, 파일 미리보기, 풀 요청 댓글 및 플러그인 UI의 [`<Markdown>`](#markdown))에 적용됩니다. Paseo의 변경 로그 또는 플러그인 갤러리의 README에는 적용되지 않습니다.

여러 렌더러가 언어 이름을 지정하면 Paseo는 플러그인 ID, 등록 순으로 요청하고 반환된 첫 번째 요소를 사용합니다. `mermaid`용 렌더러는 Paseo 다이어그램 앞에 옵니다. 다이어그램을 유지하려면 `null`를 반환하세요. `math` 블록은 항상 방정식으로 그려지므로 렌더러가 이를 요구할 수 없습니다.

실패하면 사용자에게 다음 코드가 남습니다.

- `render`가 `null` 또는 `undefined`를 반환하거나 오류를 발생시키면 Paseo는 다음 렌더러에게 요청한 후 일반 코드 블록을 표시합니다.
- 컴포넌트가 렌더링 중 예외를 발생시키면 Paseo는 일반 코드 블록을 표시합니다. 블록이나 해당 메시지의 단계가 변경되거나 플러그인이 다시 로드되면 해당 요소의 렌더링을 다시 시도합니다.

요소는 주위에 패딩이나 카드 없이 Markdown 열을 채웁니다. 웹과 데스크톱에서 선택 항목을 복사하면 원본 코드 블록이 복사됩니다. iOS 및 Android에서는 텍스트 선택이 요소에서 중지됩니다.

구성요소 상태는 저장되지 않습니다. Paseo는 응답이 기록되는 동안과 응답이 완료되면 블록을 다시 마운트하여 상태를 재설정할 수 있습니다.

이 API보다 오래된 앱에는 `addCodeBlockRenderer`가 없으므로 예제와 같이 확인하세요. [코드 블록 렌더러 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/code-block-renderers)는 `csv` 및 `tsv` 블록을 정렬 가능한 테이블로 그립니다.

## 테마 및 레이아웃

플러그인 UI는 모든 Paseo 테마 전반에 걸쳐 데스크탑, 브라우저, iOS 및 Android에서 실행됩니다. `theme` 는 타자화된 것입니다 `PluginTheme` 활성 호스트 테마에서 매핑되었습니다. 색상과 간격은 해당 소품에서 나와야 합니다. 하드코딩된 색상 및 스타일 지정되지 않음 `Text` 호스트 테마가 변경되면 중단됩니다.

다음과 같은 경우 스타일을 다시 만듭니다. `theme` or `layout.compact` 변화. `theme.fontSize` 노출하다 `PluginFontSizes` 토큰(`sm`, `base`, `lg`, `xl`, `"2xl"`, `"3xl"`, `"4xl"`, `content`, 그리고 `code`) 설정 > 모양(인터페이스, 콘텐츠 및 코드 크기)에 따라 크기가 조정됩니다. 왜냐하면 `theme.fontSize` 이전 Paseo 앱에서는 선택 사항이며 다음과 같은 숫자 대체를 제공합니다. `theme.fontSize?.base ?? 14`.

`theme.appearance`는 [기여 테마](#contribute-a-theme)를 포함한 활성 테마의 경우 `"light"` 또는 `"dark"`입니다. 밝은 이미지, 어두운 이미지 등 색상 토큰으로 표현할 수 없는 것을 선택하는 데 사용합니다. 이전 앱은 아무것도 통과하지 못합니다.

| 열쇠                             | 필수               | 다음 용도로 사용하세요.                          |
| ------------------------------- | -------------------------- | ----------------------------------- |
| `theme.colors.foreground`       | 모든 기본 `Text`       | 제목 및 본문 문구                |
| `theme.colors.foregroundMuted`  | 보조 `Text`           | 라벨 및 보조 사본          |
| `theme.colors.surface0`         | 루트 보기                  | 패널 배경                    |
| `theme.colors.surface1`         | 돌출된 표면            | 카드 및 패널                    |
| `theme.colors.surface2`         | 제어 표면           | 입력 및 보조 컨트롤       |
| `theme.colors.border`           | 표면 경계         | 테두리 및 구분선                |
| `theme.colors.accent`           | 기본 작업 채우기       | 버튼 및 선택 상태         |
| `theme.colors.accentForeground` | 악센트 채우기의 텍스트     | 버튼 라벨                       |
| `theme.colors.statusSuccess`    | 성공 피드백           | 성공 메시지 및 표시기     |
| `theme.colors.statusWarning`    | 경고 피드백           | 경고 메시지 및 표시기     |
| `theme.colors.statusDanger`     | 실패 사본               | 오류 메시지 및 파괴적인 텍스트 |
| `theme.fontSize?.sm`            | 작은 라벨               | 캡션 및 압축 메타데이터       |
| `theme.fontSize?.base`          | 본문 텍스트                  | 기본 레이블, 행 및 버튼   |
| `theme.fontSize?.lg`            | 소제목                | 섹션 헤더                     |
| `theme.fontSize?.xl`            | 화면 제목              | 패널 및 화면 제목           |
| `theme.fontSize?.["2xl"]`       | 제목 표시           | 큰 섹션 제목                |
| `theme.fontSize?.["3xl"]`       | 눈에 띄는 제목         | 특대 제목                    |
| `theme.fontSize?.["4xl"]`       | 영웅 번호               | 큰 KPI 또는 영웅 제목          |
| `theme.fontSize?.content`       | 텍스트 읽기               | 콘텐츠 크기 설정에 따라 크기 조정    |
| `theme.fontSize?.code`          | 고정 폭 블록           | 코드 크기 설정에 따라 확장       |
| `layout.compact`                | 패딩 및 스태킹       | `true` 모바일 및 좁은 창에서 |
| `layout.platform`               | 플랫폼별 동작 | `ios`, `android`, or `web`          |

하드코딩하지 마세요 `#000`, `#fff`또는 React Native의 기본 텍스트 색상입니다. 기본 복사본 사용 `foreground`. 라벨 사용 `foregroundMuted`. 패딩을 조일 때 `layout.compact` 사실이다.

작업공간과 에이전트 패널은 동일하게 수신됩니다. `theme`, `layout`및 선택 사항 `navigation` 필드.

## 테마 제공

`addTheme` 설정 → 모양에 밝거나 어두운 테마를 추가하고 내장 항목 아래에 나열됩니다.
`name`. 테마는 데이터이므로 구성 요소 파일이 필요하지 않습니다.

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

모든 색상은 16진수 문자열입니다. 다른 것은로드되지 않습니다. Paseo는 팔레트를 최대한 확장합니다.
토큰은 내장된 어두운 테마 사용을 설정하므로 기여된 테마는 패널, 메뉴, 차이점, 상태를 포함합니다.
색상 및 터미널을 나열하지 않고 표시합니다.

| 색상                  | 된다                                                                        |
| ---------------------- | ------------------------------------------------------------------------------ |
| `background`           | 앱, 작업 공간 및 터미널 배경                                        |
| `foreground`           | 기본 텍스트, 터미널 전경 및 커서                                   |
| `raised`               | 카드 및 팝오버                                                             |
| `control`              | 입력, 보조 채우기 및 밝은 테마 사이드바는 다음과 같습니다. `sidebar` 설정되었습니다   |
| `border`               | 테두리                                                                        |
| `accent`               | 버튼, 선택 및 초점. 선택 과목; `foreground` 생략된 경우.              |
| `mutedForeground`      | 보조 텍스트                                                                 |
| `ring`                 | 웹의 키보드 포커스 윤곽선 및 터미널 밝은 검정색                   |
| `sidebar`              | 사이드바 배경. 선택 과목; `background` 어두운 테마에서는 `control` 빛에. |
| `sidebarHover`         | 선택적으로 마우스를 올려놓은 사이드바 행 배경.                                       |
| `sidebarSelected`      | 선택적으로 선택된 사이드바 행 배경.                                      |
| `surface3`             | 메시지 풍선, 보조 버튼 및 칩에 대한 중립 채우기(선택 사항)입니다.       |
| `surface4`             | 트랙 및 기타 상태에 대해 선택적으로 더 강력한 중립 채우기.                    |
| `foregroundExtraMuted` | 사이드바 타임스탬프를 포함한 선택적 3차 텍스트입니다.                          |

각 선택적 재정의는 지정된 대로 정확하게 사용됩니다. 생략된 상태, 채우기, 3차 색상이 파생됩니다.
팔레트와 독립적으로. 색상을 재정의할 때 색상과의 읽기 쉬운 대비를 위해 색상을 선택하십시오.
수반되는 표면이나 텍스트.

`sidebar` 5개의 재정의에는 Paseo 0.16.0 이상이 필요합니다. 이전 앱은 알 수 없는 색상의 테마를 거부하며
플러그인의 다른 기여는 함께 로드되지 않으므로 `requirements.paseo` 당신이 그들 중 하나를 사용할 때.

`appearance` is `"light"` or `"dark"`. Paseo는 이를 사용하여 일치하는 표면, 상태,
diff, 구문, 터미널 및 그림자 파생.

한 번에 하나의 기여 테마만 활성화됩니다. 하나를 선택하면 선택 항목과 해당 팔레트가 유지되므로 플러그인이 로드되기 전에 해당 테마에서 앱이 열리고 호스트가 다시 연결되는 동안 해당 테마가 유지됩니다. 나중에 플러그인이 비활성화되거나 제거되면 호스트가 플러그인 없이 플러그인을 로드한 후 Paseo는 앱을 도색되지 않은 상태로 두는 대신 기본 테마로 돌아갑니다.

테마에는 이를 지원하는 호스트가 필요합니다. 이전에 출시된 클라이언트 `addTheme` 해당 클라이언트 항목 및 보고서를 평가할 수 없습니다.
`client.addTheme is not a function`. 클라이언트를 업데이트하세요.

## 설정 화면

구성요소 등록 `client.addSettingsScreen({ id, title, icon, Component })` in
`index.client.tsx`. 해당 호스트의 **설정 → 플러그인**에 있는 플러그인 행에 설정이 표시됩니다.
첫 번째 화면을 여는 버튼(톱니바퀴)입니다. 여러 화면을 등록하면 설정 페이지가 나타납니다.
화면당 하나의 탭, `title` 그리고 `icon`, 등록순으로. 거기에 하나의 화면으로
탭이 없습니다. 페이지 헤더에 매니페스트가 표시됩니다. `name`, 또는 떠날 때 플러그인 ID `name`
밖으로; 화면 제목은 포함되지 않습니다. `id` 설치 내에서 고유합니다. `icon` 무엇이든 [아이콘](#icons) 형태. 등록은
멱등성 제거 및 플러그인 분해로 남은 화면이 제거됩니다.

전화 `client.openSettings(id)` 또는 Command Center 콜백 `openSettings(id)` 하나를 열려면
자신의 화면. 여러 호스트가 있는 경우에도 각 설치에는 고유한 값과 경로가 있습니다.
동일한 플러그인을 설치하십시오.

구성요소는 `PluginSurfaceProps`를 수신합니다. 이전 앱은 설정 화면에 `navigation`를 전달하지 않으므로
부재 시 필요한 작업을 숨깁니다. Paseo는 헤더, 뒤로 탐색, 안전 영역,
스크롤하고 중앙에 있는 설정 열입니다. 컴팩트한 창은 전체 화면의 세부 사항을 보여줍니다. 넓은
창은 설정 사이드바를 유지합니다. React Native 구성 요소를 사용하여 해당 프레임 내부에 콘텐츠를 렌더링합니다.
비활성화되거나 제거된 플러그인은 뒤로 탐색이 작동하는 화면을 사용할 수 없게 합니다.

### 명명된 UI 구성 요소

다음에서 설정 구성요소 가져오기 `@getpaseo/plugin/client/ui`. 그들은 자신의 주 및 RPC와 함께 작동합니다.
양식 래퍼나 저장소 바인딩이 필요하지 않습니다.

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

| 구성요소         | 소품과 행동                                                                                                                       |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `SettingsSection` | 필수 `title`, `children`; 선택사항 `info` 툴팁, `trailing` 내용, `testID`. 섹션 간격과 제목을 소유하세요.                   |
| `SettingsCard`    | `children`, 선택사항 `testID`. 직계 자식 간의 카드 표면과 구분선을 소유합니다. 매핑된 행에 안정적인 React 키를 제공합니다.           |
| `SettingsRow`     | 필수 `label`; 선택사항 `hint`, `error`, `children`, `testID`. 사용자 정의 컨트롤이나 콘텐츠를 래핑합니다.                                    |
| `SettingsSwitch`  | 행 소품 플러스 필수 `value: boolean`, `onValueChange`; 선택사항 `disabled`.                                                          |
| `SettingsSelect`  | 행 소품과 필수 문자열 `value`, `options: { label, value }[]`, `onValueChange`; 선택사항 `disabled`. Paseo의 적응형 메뉴를 사용합니다. |
| `SettingsInput`   | 행 소품 플러스 필수 `onChangeText`; 선택사항 `initialValue`, `placeholder`, `disabled`, `secureTextEntry`, `ref`.                    |
| `SettingsAction`  | 행 소품 플러스 필수 `actionLabel`, `onPress`; 선택사항 `disabled`.                                                                   |

`SettingsInput` 진행 중인 텍스트를 소유합니다. `initialValue` 장착할 때 씨앗을 심습니다. 그 심판은 노출
`focus()`, `blur()`, `getText()`, 그리고 `replaceText(text)` 명시적인 프로그래밍 변경을 위해.
사용자가 저장할 때까지 초안 텍스트를 지속 값 외부에 유지합니다. 맞춤형 미리보기 및 컨트롤
이러한 구성 요소 옆이나 내부에 앉을 수 있습니다.

### 지속되는 값

설정 문서 정의 `shared/`:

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

등록하세요 `index.server.ts` 청소를 반환하기 전에. 반환된 핸들을 사용하면 서버 코드를
문서를 읽고 변경 사항에 반응하십시오. 자체 데이터를 사용하는 화면은 클라이언트 전용으로 유지될 수 있습니다.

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

| 정의 필드               | 계약                                                                                                                                                                                        |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                           | 소문자 식별자 일치 `[a-z][a-z0-9_-]*`; 설치 내에서 고유합니다.                                                                                                               |
| `scope`                        | 필수 `"host"` or `"device"`. 호스트 문서는 승인된 클라이언트에 의해 공유됩니다. 장치 문서는 설치 및 설정 ID로 입력되어 이 장치에 보관됩니다. 레이아웃 기본 설정에 사용하세요. |
| `version`                      | 쓰기 개정과 관계없이 스키마를 설명하는 필수 양의 정수입니다.                                                                                                             |
| `schema`                       | JSON 값에 대한 Zod 스키마입니다. 기본값을 제공하여 구문 분석 `{}` 완전한 문서를 생성합니다.                                                                                                       |
| `migrate(values, fromVersion)` | 이전에 저장된 버전에서 선택적 동기 또는 비동기 변환. 해당 출력은 현재 스키마를 전달해야 합니다.                                                                          |

클라이언트 구성 요소에서 장치 정의를 `useSettings`에 직접 전달하세요. 등록은 필요하지 않습니다. `server.registerSettings`는 호스트 정의만 받습니다. 장치 정의를 전달하면 플러그인이 로드되지 않습니다.

전화 `useSettings(preferences)` 기여된 구성 요소에서. 식별된 상태를 반환합니다.

| `status`  | 사용 가능한 데이터                                                           |
| --------- | ------------------------------------------------------------------------ |
| `loading` | 읽기가 보류 중입니다. 기본값이 저장된 것처럼 렌더링하지 마십시오. |
| `ready`   | 입력됨 `values` 그리고 불투명한 `revision`.                                 |
| `invalid` | `error` 그리고 `revision`; 저장된 데이터는 보존됩니다.                        |
| `error`   | `error` 읽기/연결에서.                                        |

서버 핸들이 노출됩니다. `read()` 그리고 `subscribe()`. `read()` 같은 것을 반환 `ready` or
`invalid` 불투명 개정을 포함하여 클라이언트 후크로 상태를 지정합니다. `subscribe()` 정리를 반환합니다
기능을 수행하고 새로운 정보를 받습니다. `ready` 성공적인 저장, 재설정 또는 마이그레이션 후의 상태입니다. 유효하지 않음
쓰기 및 개정 충돌은 구독자에게 알리지 않습니다. 리스너 실패는 없이 기록됩니다.
커밋된 쓰기를 실패한 저장으로 전환합니다.

```ts
const current = await settings.read();
if (current.status === "ready") {
  // Use current.values and current.revision.
}
```

모든 주에서도 노출됩니다. `saving`, `saveError`, 다음 작업은 다음과 같습니다.

- `save(values, revision): Promise<boolean>` 전체 문서를 검증하고 저장합니다. 반품
  `false` 그리고 세트 `saveError` 검증, 충돌 또는 전송 실패 시; 던지지 않습니다.
- `reset(): Promise<boolean>` 다음을 사용하여 명시적으로 문서를 스키마 기본값으로 바꿉니다.
  후크에 의해 로드된 개정판입니다. 잘못 저장된 데이터를 복구할 수 있습니다.
- `reload(): Promise<void>` 저장 오류를 지우고 다시 읽습니다. 구성 요소는 해당 초안을 소유합니다.
  다시 로드해도 해당 초안이 자동으로 삭제되지 않습니다.

즉시 전환하려면 패스하세요. `{ ...settings.values, showMetadata }` 그리고 `settings.revision`
to `save`. 초안 편집기의 경우 열 때 값과 수정본을 모두 캡처하세요. 그것을 유지
저장이 성공하거나 사용자가 초안을 삭제할 때까지 개정됩니다. 오래된 개정판이 거부합니다.
초안과 새로 저장된 값을 모두 보존하여 저장합니다.

쓰기는 원자성이며 호스트에서 검증됩니다. 연결된 클라이언트는 다시 로드하지 않고 업데이트를 받습니다.
플러그인. 값은 데몬 재시작, 플러그인 다시 로드, 비활성화 및 업데이트 후에도 유지됩니다. 제거
설치하면 해당 설정이 삭제됩니다. 해당 ID를 다시 설치하면 기본값부터 시작됩니다.

누락된 문서는 스키마 기본값을 사용합니다. 잘못된 데이터, 실패한 마이그레이션, 지원되지 않는 최신 버전
버전은 생산 `invalid` 파일을 자동으로 재설정하지 않고. 성공적인 마이그레이션이 지속됩니다.
새 버전을 한 번. 이러한 문서는 자격 증명 저장소가 아닌 일반 호스트 측 JSON입니다.
설정 RPC는 기존을 사용합니다. `daemon.manage` 플러그인 실행에 대한 권한입니다.

전체 보기 [설정 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/settings)
즉각적인 제어를 위한 검증, 사용자 정의 컨텐츠 및 Command Center 탐색 기능이 있는 초안 편집기.

## 작업공간 패널

작업공간 패널을 등록하세요. `addWorkspacePanel` 그리고 에이전트 패널에는 `addAgentPanel`.
둘 다 동일한 패널 계약을 받습니다. [파일 패널](#file-panels).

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

`addWorkspacePanel` 그리고 `addAgentPanel` 필드:

| 필드       | 필수 | 의미                                                                                                                                         |
| ----------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`        | 예      | 플러그인-로컬 패널 ID.                                                                                                                          |
| `title`     | 예      | 작업공간 탭 제목.                                                                                                                            |
| `icon`      | 예      | 루시드 이름, `{ svg }`또는 구성요소입니다. 참조 [아이콘](#icons).                                                                                      |
| `locations` | No       | `workspace` 및/또는 `explorer`. 기본값은 `workspace`.                                                                                         |
| `minWidth`  | No       | 데스크톱 탐색기에 표시될 때 양의 유한 최소 너비(px)입니다. 모바일 오버레이에서는 무시되고 제한되어 기본 작업 공간이 360px 이상을 유지합니다. |
| `params`    | No       | 플랫을 검증하는 Zod 스키마 `string \| number \| undefined` 발신자 입력(`agentId` 호스트가 다음을 위해 추가했습니다. `addAgentPanel`).                  |
| `identity`  | No       | `(params) => string` 합체 키. 동일한 키를 가진 탭은 하나의 탭을 재사용합니다. 작업공간당 하나의 탭을 생략합니다(또는 `agentId`).                   |
| `Component` | 예      | React Native 구성 요소 수신 `PluginWorkspacePanelProps<Params>` or `PluginAgentPanelProps<ExtraParams>`.                                   |

모든 패널은 수신 `PluginPanelProps<Params>` 와 `theme`, `host`, `layout`, `navigation`,
`openScreen`, `workspaceId`, 읽기 전용 `params`, `revision`, 그리고 `tab`:

- **`params`** 발신자 전송, 읽기 전용 입력 및 패널의 검증을 거친 대상 변경 힌트입니다. `params` 스키마. 작업공간 패널의 기본값은 다음과 같습니다. `{}`; 에이전트 패널에는 항상 필수 항목이 포함됩니다. `agentId: string` 스키마 필드와 함께. 패널 `params` 스키마 거부 `{}` 매개변수 없는 UI 탭 실행기에서는 생략됩니다.
- **`identity(params)`** 탭 병합을 제어합니다. 생략하면 작업 공간 패널은 작업 공간당 하나의 탭을 유지하고 에이전트 패널은 작업 공간당 하나의 탭을 유지합니다. `agentId`. 제공되면 동일한 키가 통합되고 다른 키가 있는 탭이 별도의 탭을 엽니다. 제외된 모든 매개변수 `identity(params)` 리타겟팅 힌트 역할을 합니다.
- **`revision`** 매번 증가 `workspaceLayout.open` 배송 또는 재전송 `params` 같은 탭에 ( `"reveal"` or `"background"`), 동일한 요청을 포함합니다.
- **`tab.state`** 패널 소유의 불투명 지속형 JSON입니다. `workspaceLayout.open`), 내부에 보존됨 `params` 업데이트, `revision` 범프 및 앱 재로드. `tab.id` 탭의 ID는 [작업공간 레이아웃](#workspace-layout). Paseo 0.19.0 이상이 필요합니다.
- **`openScreen({ screenId, params })`** 패널 호스트에서 이 플러그인 화면 중 하나를 엽니다. 알 수 없는 화면 ID가 발생합니다. `openScreen` 패널에는 0.19.1보다 최신 버전의 Paseo 앱이 필요합니다. 세트 [`requirements.app`](#requirements) 또는 확인 `typeof openScreen === "function"` 오래된 앱에서.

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

`tab.setModified(boolean)` 저장되지 않은 작업을 표시하고 닫기 전에 묻습니다. `tab.setTitle(title)` 재정의
패널이 마운트되는 동안 이 탭의 제목입니다. 통과 `null` or `""` 패널의 정적으로 재설정하려면
`title` (사용 `tab.setTitle?.(title)` 이전 앱을 지원할 때). `tab.state` 불투명하다
처음에는 지속형 JSON `undefined`; `tab.setState(value)` 그것을 대체합니다. 각 탭은 해당 상태를 소유합니다.
Paseo는 이를 해석하지 않고 저장합니다. 그것을 검증하십시오 `useTabState(tab, schema, defaultState)`:

```tsx
const schema = z.object({ view: z.enum(["preview", "source"]) });
const [state, setState] = useTabState(tab, schema, { view: "preview" });
// Missing or invalid persisted state returns the default.
// In an event handler, call setState({ view: "source" }).
```

가져오기 `useTabState` 에서 `@getpaseo/plugin/client` 그리고 `z` 에서 `zod`. 세터는
전체 JSON 값. 상태는 탭 복원 및 앱 다시 로드 후에도 유지됩니다.

`tab` 값이 다음과 같을 때 새로운 객체입니다. `tab.state` 변경되므로 읽는 구성 요소는 `tab.state` 이를 변경하는 쓰기 후에 다시 렌더링됩니다. 현재 기본 상태와 동일한 값을 쓰는 것은 그렇지 않습니다. `tab.setModified`, `tab.setTitle`, 그리고 `tab.setState` 절대로 변경되지 않으므로 구조를 해제할 수 있습니다(`const { setTitle } = tab`) 상태 쓰기에 대한 효과를 다시 실행하지 않고 효과 종속성으로 나열합니다.

통일된 소품, `addAgentPanel`, 그리고 `useTabState` Paseo 0.13.0 이상이 필요합니다.

**2027년 4월 23일 이후 제거될 때까지 더 이상 사용되지 않음:** 0.12 패널 `context` 그리고 평평하다 `agentId` 소품,
`addWorkspacePanel({ context: "workspace" })`, 그리고 `addWorkspacePanel({ context: "agent" })`
계속 일하세요. 작업공간 생략 `context`, 에이전트 패널 등록 `addAgentPanel`, 그리고 읽어보세요
`params.agentId`.

다음을 사용하여 캐시된 상태 읽기 `useWorkspace(workspaceId, selector)` 그리고 `useAgent(params.agentId, selector)`. 선택기가 필요합니다. Paseo는 그 결과를 얕게 비교하므로 선택합니다. `{ name, status }` 관련되지 않은 필드가 변경되면 다시 렌더링되지 않습니다. 한 번의 호출로 구성 요소가 렌더링하는 모든 필드를 선택합니다. 전체 스냅샷을 선택하지 마십시오.

두 후크가 모두 반환됩니다. `null` 기록을 사용할 수 없을 때. 그렇지 않으면 정규화된 클라이언트 상태에 대해 동기적으로 실행됩니다. 스냅샷 DTO 및 해당 중첩 값은 읽기 전용이며 런타임 시 고정됩니다. 현재 작업공간이나 에이전트를 검색하기 위해 플러그인 RPC를 호출하지 마세요. 구성 요소가 렌더링된 후 선택적 또는 공급업체별 보강을 가져옵니다.

작업공간 스냅샷 필드:

| 필드                | 유형                                                                           |
| -------------------- | ------------------------------------------------------------------------------ |
| `id`                 | `string`                                                                       |
| `projectId`          | `string \| null`                                                               |
| `projectDisplayName` | `string \| null`                                                               |
| `projectRootPath`    | `string \| null`                                                               |
| `directory`          | `string`                                                                       |
| `projectKind`        | `"git" \| "non_git" \| "directory" \| null`                                    |
| `kind`               | `"directory" \| "local_checkout" \| "checkout" \| "worktree"`                  |
| `name`               | `string`                                                                       |
| `title`              | `string \| null`                                                               |
| `status`             | `"needs_input" \| "failed" \| "running" \| "waiting" \| "attention" \| "done"` |
| `statusEnteredAt`    | ISO 타임스탬프 또는 `null`                                                        |
| `archivingAt`        | ISO 타임스탬프 또는 `null`                                                        |
| `diffStat`           | `{ additions: number; deletions: number } \| null`                             |
| `parentWorkspace`    | `WorkspaceRef \| null`                                                         |
| `metadata`           | `Readonly<Record<string, JsonValue>>`                                          |

작업공간은 어떤 프로젝트에도 속할 수 없습니다. 그 `project` 심판과 `project*` 필드는 다음과 같습니다 `null`.

에이전트 스냅샷 필드:

| 필드               | 유형                                                           |
| -------------------- | -------------------------------------------------------------- |
| `id`                | `string`                                                       |
| `workspaceId`       | `string`                                                       |
| `provider`          | `string`                                                       |
| `status`            | `"initializing" \| "idle" \| "running" \| "error" \| "closed"` |
| `backgroundWork`    | `{ count: number }`                                            |
| `background`        | `boolean`                                                      |
| `createdAt`         | ISO 타임스탬프                                                  |
| `updatedAt`         | ISO 타임스탬프                                                  |
| `lastActivityAt`    | ISO 타임스탬프                                                  |
| `title`             | `string \| null`                                               |
| `cwd`               | `string`                                                       |
| `model`             | `string \| null`                                               |
| `currentModeId`     | `string \| null`                                               |
| `thinkingOptionId`  | `string \| null`                                               |
| `requiresAttention` | `boolean`                                                      |
| `attentionReason`   | `"finished" \| "error" \| "permission" \| null`                |
| `parentAgentId`     | `string \| null`                                               |
| `labels`            | `Record<string, string>`                                       |
| `metadata`          | `Readonly<Record<string, JsonValue>>`                          |
| `lastUsage`          | `Readonly<AgentUsage> \| null`                                 |
| `sessionMetrics`     | `readonly Readonly<AgentMetric>[]`                             |
| `pendingPermissions` | `readonly AgentPermissionRequest[]`, 모든 수준에서 읽기 전용   |

`backgroundWork.count` 셸 수이며 해당 차례 이후 실행 중인 에이전트를 모니터링합니다.
그리고 `0` 살아있는 사람이 없을 때. 대리인은 다음과 같습니다. `idle` 와 `attentionReason: "finished"` 그 동안
작업은 계속 실행되므로 플러그인에 필요한 방식으로 필드를 결합하십시오.

```tsx
const busy = useAgent(
  agentId,
  (agent) => agent.status === "running" || agent.backgroundWork.count > 0,
);
if (busy === null) return null; // The agent is unavailable.
```

작업 자체를 나열하거나 중지하려면 다음을 사용하세요.
[`paseo.agents.ref(id).backgroundWork`](/docs/reference/sdk#agent-handle).

`background` is `true` 한 동안 [백그라운드 에이전트](/docs/sdk/agents-and-workspaces#run-a-helper-as-a-background-agent),
탭, 목록 및 관심에서 숨겨진 도우미. 에이전트가 생성되면 수정됩니다. 에이전트
백그라운드 작업 공간 읽기 `false` 백그라운드 에이전트로 생성되지 않은 경우 읽어보세요
작업실 자체 `background` 그것을 위해. `backgroundWork` 그리고 `background` Paseo 0.16.0 필요 또는
나중에.

`lastUsage`는 공급자가 마지막으로 보고한 토큰, 비용 및 컨텍스트 창 수치를 보유합니다. `null`입니다
공급자가 보고할 때까지, 그 안의 각 수치는 선택 사항입니다. `sessionMetrics`는
표시용으로 이미 형식이 지정된 공급자 자체 `{ label, value, tone? }` 행입니다. `pendingPermissions`
답변을 기다리는 요청을 보류합니다. 하나로 대답하다
[`paseo.agents.ref(id).respondToPermission`](/docs/reference/sdk#agent-handle). 두 목록이 모두 비어 있습니다.
보여줄 것이 없을 때. 보류 중인 요청이 동결되었으므로 정렬하기 전에 목록을 복사하거나
`updatedPermissions: [...request.suggestions]`에서와 같이 다시 보냅니다. 하나를 다음으로 사용하는 도우미를 입력하세요.
`PluginAgentSnapshot["pendingPermissions"][number]`; `AgentPermissionRequest`도 허용합니다. 이 세 가지 필드에는 0.22.4보다 최신 Paseo 앱이 필요합니다. 오래된 앱
생략하므로 [`requirements.app`](#requirements)를 설정하거나 `?.`로 읽습니다. `AgentUsage` 가져오기,
`AgentMetric`, `AgentMetricTone`, `AgentPermissionRequest` 및 `AgentPermissionResponse`
`@getpaseo/plugin`.

Paseo는 탭 포커스, 분할, 닫기, 지속성, 쿼리 상태, API/RPC 공급자 및 렌더링 오류 경계를 소유합니다. 플러그인, 패널, 컨텍스트, 작업 영역 또는 에이전트를 사용할 수 없는 복원된 탭은 작업 영역이 충돌하는 대신 사용할 수 없는 메시지와 함께 열려 있습니다.

## 작업공간 레이아웃

플러그인은 다음을 통해 이 클라이언트에 있는 작업 공간의 창과 탭을 읽고 정렬합니다.
`PluginWorkspaceLayout` 핸들. 정렬은 탐색이 아닙니다. 사용자가 화면을 변경하는 방법이 없습니다.
켜져 있습니다. 작업 공간을 정렬한 후 표시하려면 다음을 호출하세요. `navigation.openWorkspace({ workspaceId })`
구성 요소에서. Paseo 0.19.0 이상이 필요합니다.

| 당신은 어디에                                               | 손잡이를 얻는 방법                                  |
| ----------------------------------------------------------- | ------------------------------------------------------ |
| 구성 요소                                                 | `useWorkspaceLayout(workspaceId)`                      |
| 작업 영역 또는 에이전트 명령(명령 센터 또는 슬래시)      | `workspaceLayout` 컨텍스트에서 바인딩됨 `workspace` |
| 헤더 버튼이나 작성기 알약과 같은 기타 클라이언트 코드 | `client.workspaceLayout(workspaceId)`                  |

각각은 동일한 작업 공간에 대해 동일한 핸들을 반환합니다.

이 명령은 왼쪽에 에이전트 채팅을 열고 오른쪽에 검토 패널을 엽니다.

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

는 [작업 공간 레이아웃 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/workspace-layout)
이 명령이 있습니다. `/aside` 슬래시 명령 및 초점이 맞춰진 파일을 따르는 개요 패널.

### 탭 열기 및 정렬

| 방법                                    | 효과                                                                                                   |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `open(target, options?)`                  | 등록된 패널을 열고 반환합니다. `{ tabId, paneId }`.                                                |
| `focus(tabId)`                            | 열려 있는 탭을 표시하고 초점을 맞춥니다.                                                                           |
| `close(tabId)`                            | 탭의 닫기 버튼이 수행하는 작업을 수행합니다.                                                                   |
| `move(tabId, placement)`                  | 열린 탭을 이동하고 돌아갑니다. `{ tabId, paneId }`. 숨겨진 탐색기로 이동하면 숨겨진 상태로 유지됩니다.       |
| `closePane(paneId)`                       | 기본 창과 해당 탭을 닫거나 탐색기를 숨깁니다. 기본 창이 하나만 남아 있으면 아무 작업도 수행하지 않습니다. |
| `explorer.show()`, `.hide()`, `.toggle()` | 탐색기를 표시하거나 숨깁니다.                                                                             |

`close` 그리고 `closePane` 닫기 버튼과 동일한 질문을 하고 동일한 효과를 갖습니다.
예를 들어 터미널 탭을 닫으면 터미널이 종료됩니다. `focus`, `close`, 그리고 `closePane` 아무것도 하지 않는다
탭이나 창에 ID가 없는 경우.

A `target` is `{ panelId, params? }`. `params` 에 대한 평면적인 기록이어야 합니다. `string`, 유한 `number`,
or `undefined` 값(패널에 등록된 Zod 스키마에 대해 검증됨, 잘못된 매개변수가 발생함)
`Panel "<id>" does not accept these params`). 기본적으로 `open` 공개: 동일한 패널의 탭이 있는 경우
그리고 `identity` 열쇠가 열려 있으면 Paseo는 열쇠를 있는 곳에 집중시키고 업데이트합니다. `params` 그 자리에, 보존하다
`tab.state`및 증분 `revision`. `placement` 아직 열리지 않은 탭의 위치만 결정
간다. 열린 탭을 이동하려면 다음을 호출하세요. `move`.

| `placement`                              | 탭이 있는 곳                                                                                                                                                                      |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `{ type: "focused" }`                    | 기본값: 초점이 맞춰진 창 또는 허용되지 않는 경우 패널의 첫 번째 위치입니다.                                                                                                |
| `{ type: "pane", paneId }`               | 그 창.                                                                                                                                                                              |
| `{ type: "beside" }`                     | 측면 창입니다. Paseo는 처음 사용할 때 생성됩니다.                                                                                                                                           |
| `{ type: "split", paneId, side, size? }` | 새 창 `left`, `right`, `top`, or `bottom` of `paneId`. `size` 공간의 몫이다 `paneId` 0.1에서 0.9까지 있었습니다. 없이 `size`, 분할 크기는 UI에서 만든 크기로 지정됩니다. |
| `{ type: "explorer" }`                   | 탐험가.                                                                                                                                                                           |

| `intent`       | 효과                                                                                    |
| -------------- | ----------------------------------------------------------------------------------------- |
| `"reveal"`     | 기본값입니다. 열린 탭을 재사용하여 표시하고 초점을 맞춥니다.                                |
| `"background"` | 포커스를 받지 않고 탭을 재사용하거나 추가합니다.                                                |
| `"new"`        | 탭을 추가합니다. 에이전트, 터미널, 브라우저, 변경 사항 및 파일의 경우 다음과 같이 작동합니다. `"reveal"`. |

`open` 패널이 등록되지 않은 경우 발생하며, 패널은 매개변수를 거부하고, 패널은 등록되지 않습니다.
배치를 허용하지 않으면 창이 존재하지 않거나 창을 더 이상 분할할 수 없습니다. `move` 던진다
동일한 배치 오류 및 열려 있지 않은 탭에 대해. 귀하의 패널은 다음 이후에 등록됩니다.
입력 함수가 반환되므로 다음을 호출하세요. `open` 콜백이나 구성 요소에서.

레이아웃을 변경하는 모든 메소드는 `PluginWorkspaceUnavailableError` 이 클라이언트가 할 때
플러그인 호스트의 작업공간을 모릅니다. 여기에는 호스트의 작업 공간 이전 시간이 포함됩니다.
로드했습니다.

### 패널 ID

패널 ID는 다음과 같습니다. `<pluginId>/<panelId>`. 베어 ID는 자신의 패널을 의미합니다. 읽기는 항상 다음을 반환합니다.
자격을 갖춘 양식. 없이 `params` 스키마, 작업공간 패널은 다음을 허용합니다. `{}` 에이전트 패널이 수락합니다.
`{ agentId }`; 와 `params`, 패널은 스키마의 단순 필드를 허용합니다(그리고 `agentId` 대리인을 위해
패널).

Paseo의 자체 패널은 `paseo` 네임스페이스:

| 패널 ID             | 쇼                        | 매개변수                           | 위치           |
| -------------------- | ---------------------------- | -------------------------------- | ------------------- |
| `paseo/agent`        | 에이전트 채팅              | `{ agentId }`                    | 작업 공간, 탐색기 |
| `paseo/subagent`     | 공급자의 하위 에이전트        | `{ parentAgentId, subagentId }`  | 작업 공간, 탐색기 |
| `paseo/terminal`     | 터미널                   | `{ terminalId }`                 | 작업 공간, 탐색기 |
| `paseo/browser`      | 브라우저 탭                | `{ browserId }`                  | 작업 공간           |
| `paseo/file`         | 파일                       | `{ path, lineStart?, lineEnd? }` | 작업 공간, 탐색기 |
| `paseo/diff`         | 작동 차이점             | 없음                             | 작업 공간, 탐색기 |
| `paseo/commit-diff`  | 한 커밋의 차이점       | `{ sha }`                        | 작업 공간, 탐색기 |
| `paseo/pull-request` | 작업공간의 풀 요청 | 없음                             | 작업 공간, 탐색기 |
| `paseo/changes`      | 변경 사항 트리             | 없음                             | 탐험가            |
| `paseo/files`        | 파일 트리                | `{ reveal? }`                    | 탐험가            |

- `path` 작업공간 디렉토리에 상대적이거나 절대적입니다. `lineEnd` 필요 `lineStart` 그리고 반드시
  그것보다 작아서는 안 된다.
- `reveal` 확장하고 선택할 수 있는 작업 공간 내부의 경로입니다. 그것은 상대적이며 아무 것도 없다. `..`.
  읽어도 반환되지 않습니다.
- `paseo/new_tab`, `paseo/draft`, 그리고 `paseo/setup` 읽기에 나타납니다. `open` 열 수 없습니다.

### 레이아웃 읽기

`get()` 현재 상태를 반환합니다.

| 필드           | 의미                                                                                                                                  |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `panes`         | 읽기 순서대로 표시되는 창: `{ id, kind, tabIds, activeTabId }`. `kind` is `main` or `explorer`. 표시되는 동안 탐색기가 나열됩니다. |
| `tabs`          | 숨겨진 탐색기 탭을 포함하여 열려 있는 모든 탭: `{ id, paneId, panelId, params, locations, title, modified }`.                      |
| `focusedPaneId` | 집중된 기본 창. Explorer는 절대로 초점을 맞추지 않습니다. 읽어봐 `activeTabId` 그것이 보여주는 것 때문에.                                         |
| `focusedTabId`  | 초점이 맞춰진 창의 활성 탭 또는 전화기의 작업 공간 위에 표시된 탭입니다.                                                      |
| `explorer`      | `{ visible }`.                                                                                                                           |

이 클라이언트가 모르는 작업공간의 경우, `get()` 빈 목록을 반환합니다. `null` ID 및 숨겨진
탐험가. `get()` 레이아웃이 변경될 때까지 동일한 객체를 반환합니다. `subscribe(listener)` 전화
`listener({ type: "changed" })` 변경 후 구독 취소 기능을 반환합니다. Paseo
플러그인이 중지되면 남은 구독을 해제합니다.

구성 요소에서 전달 `useWorkspaceLayout` 선택기. 선택 항목이 선택되면 구성요소가 다시 렌더링됩니다.
변경 사항을 얕게 비교했습니다.

```tsx
const path = useWorkspaceLayout(workspaceId, (state) => {
  const focused = state.tabs.find((tab) => tab.id === state.focusedTabId);
  return focused?.panelId === "paseo/file" ? String(focused.params.path) : null;
});
```

패널은 다음을 사용하여 자체 탭을 찾습니다. `tab.id`, 예를 들어 `workspaceLayout.close(tab.id)`.

### 휴대폰 및 터치 태블릿

휴대폰과 터치 태블릿은 하나의 기본 창을 표시하므로 `pane`, `beside`, 그리고 `split` 그 창을 의미합니다. 는
동일한 코드는 확인 없이 모든 레이아웃에서 작동합니다.

전화기에서:

- 기본 창에 열린 파일, 하위 에이전트 또는 하위 에이전트의 채팅이 작업 영역 위에 표시됩니다.
  그 `paneId` is `null`.
- 탐색기가 화면을 덮습니다. 앱에는 하나의 Explorer 오버레이와 하나의 에이전트 목록이 있습니다.
  화면에 있는 작업 공간이 무엇이든 상관없습니다.

화면에 없는 작업 공간의 경우 레이아웃 명령은 해당 작업 공간의 레이아웃을 변경하지만 변경되지는 않습니다.
화면에 있는 내용을 열거나 닫습니다. 탭은 여전히 ​​그 안에 선택되어 있습니다. `close` 그리고 `closePane` 아직도
UI에서처럼 사용자에게 먼저 물어보세요.

- 이후 `navigation.openWorkspace` 휴대폰에서는 탐색기가 닫히고 열었던 탭은 다음과 같습니다.
  그 안에서 선택했습니다. 전화 `explorer.show()` 예를 들어 작업 공간이 화면에 나타나면
  사용자가 거기에서 실행하는 명령입니다.
- 전화로, `get().explorer.visible` 어느 작업 공간에 있든 앱의 하나의 오버레이를 보고합니다.
  화면.

### 만든 것을 정리하세요.

먼저 모든 것을 만드세요. 그럼 아무 것도 없이 정리해 `await` 레이아웃 호출 사이에 사용자가
레이아웃을 중간에 변경할 수 없습니다.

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

Paseo는 새 터미널과 상위가 없는 새 에이전트에 대해 자체적으로 탭을 추가합니다. 그럴 수 있어
당신보다 먼저 일어날 `open` 달리고, `open` 열려 있는 탭을 그대로 둡니다. 전화 `move` 그런 것을 넣기 위해
탭을 그 자리에 두세요. 다음을 사용하여 생성된 하위 에이전트 `parent`, 자체적으로 탭을 얻지 못합니다.

## 파일 패널

파일을 렌더링하는 구성 요소를 파일 탭의 본문으로 등록합니다. 귀하의 구성 요소는
원격 호스트를 포함하여 선택한 호스트의 파일에 대한 핸들입니다. 파일을 읽고 자신의 파일을 표시합니다.
로드 상태이며 사용자가 파일을 편집하면 파일을 씁니다. 패널에 점이 표시되는 동안 탭에 점이 표시됩니다.
저장되지 않은 변경사항을 보고합니다.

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

`addFilePanel` 소요 `PluginFilePanelContribution` 멱등성 정리 함수를 반환합니다.
Paseo는 클라이언트 항목이 언로드될 때 등록도 제거합니다.

| 필드       | 필수 | 의미                                                                                                                                         |
| ----------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`        | 예      | 플러그인-로컬 ID 일치 `^[a-z][a-z0-9-]*$`.                                                                                                   |
| `title`     | 예      | 선택기, 다음으로 열기 메뉴, 설정 → 채팅 및 창 → 파일의 비어 있지 않은 레이블입니다.                                                         |
| `icon`      | 예      | 루시드 이름, `{ svg }`또는 구성요소입니다. 참조 [아이콘](#icons).                                                                                      |
| `files`     | 예      | `{ extensions: readonly string[]; filenames?: readonly string[] }`.                                                                             |
| `minWidth`  | No       | 데스크톱 탐색기에 표시될 때 양의 유한 최소 너비(px)입니다. 모바일 오버레이에서는 무시되고 제한되어 기본 작업 공간이 360px 이상을 유지합니다. |
| `Component` | 예      | 구성요소 수신 `PluginFilePanelProps`.                                                                                                     |

확장명에는 대소문자를 구분하지 않고 앞에 점과 일치 항목이 없습니다. 파일 이름이 정확히 일치합니다.
대소문자를 포함한 기본 이름. 선택기에는 경로, glob 또는 와일드카드가 포함되어 있지 않습니다. 사용 `extensions: []`
파일 이름 전용 선택기의 경우. 확장명이나 파일 이름이 하나 이상 필요합니다.

### 파일 패널 소품

`PluginFilePanelProps` 일반적인 것을 포함한다 `theme`, `host`, `layout`및 선택 사항 `navigation`
아래에 설명된 소품 [테마 및 레이아웃](#theme-and-layout), 게다가:

| 소품          | 유형                                     | 의미                                                                                                                                                                                                                                               |
| ------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workspaceId` | `string`                                 | 파일 탭이 포함된 작업공간입니다.                                                                                                                                                                                                                    |
| `params`      | `PluginFilePanelParams`                  | 읽기 전용 `path`, `lineStart?`, 그리고 `lineEnd?` 오프너부터.                                                                                                                                                                                       |
| `revision`    | `number`                                 | 동일한 줄에 대해서도 매개변수가 이 탭으로 다시 전송될 때마다 증가합니다.                                                                                                                                                                          |
| `file`        | `PluginFile`                             | 다음에서 해결된 파일 기능 `params.path`, 탭에 이 파일이 표시되는 동안 안정적입니다.                                                                                                                                                                    |
| `tab`         | `PluginTab`                              | `setModified`, `setTitle`, 불투명 지속 `state`, 그리고 `setState`. 참조 [작업공간 패널](#workspace-panels).                                                                                                                                       |
| `openScreen`  | `(input: PluginOpenScreenInput) => void` | 패널 호스트에서 이 플러그인 화면 중 하나를 엽니다. `{ screenId, params? }`. 알 수 없는 화면 ID가 발생합니다. 0.19.1보다 최신 버전의 Paseo 앱이 필요합니다. 세트 [`requirements.app`](#requirements) 또는 확인 `typeof openScreen === "function"` 오래된 앱에서. |

Paseo는 파일의 존재와 크기를 알고 나면 파일을 읽지 않고 패널을 마운트합니다. 는
`file` 개체는 안정적이며 해당 통계 필드에는 Paseo가 알고 있는 최신 버전이 포함되어 있습니다. 동안 읽어보세요
렌더링; 이를 변경해도 패널이 다시 렌더링되지는 않습니다. 에이 `watch` 리스너 또는 다시 렌더링
`useFileText`, `useFileBytes`, or `useFileUrl`, 패널이 변경된 내용을 학습하는 방법은 다음과 같습니다.

| 회원                           | 의미                                                                                     |
| -------------------------------- | ------------------------------------------------------------------------------------------- |
| `path`, `name`, `extension`      | 호스트의 절대 경로, 기본 이름 및 점이 없는 소문자 확장자(또는 `""`).     |
| `size`, `modifiedAt`, `mimeType` | 크기(바이트), 수정 타임스탬프 및 호스트에서 보고된 MIME 유형입니다.                         |
| `readText()`                     | 파일을 UTF-8로 읽습니다. 바이트 순서 표시가 삭제되고 다시 기록됩니다. `writeText`.      |
| `readBytes()`                    | 파일의 바이트를 읽습니다.                                                                     |
| `url()`                          | 현지인 `blob:` (웹) 또는 `file:` (기본) 현재 바이트의 URL `DocumentFrame`.    |
| `writeText(text, options?)`      | 이 핸들이 마지막으로 읽거나 쓴 이후 디스크에서 파일이 변경되지 않은 경우 UTF-8 텍스트를 씁니다. |
| `writeBytes(bytes, options?)`    | 바이트에서도 마찬가지입니다.                                                                         |
| `watch(listener)`                | 통화 `listener(event)` 와 `PluginFileEvent`; 구독 취소 함수를 반환합니다.         |

A `PluginFileEvent` is `{ type: "changed" }` or `{ type: "deleted" }`. 스위치 켜기 `type`; 나중에
버전에서는 필드를 추가할 수 있습니다. 파일이 삭제되어도 패널은 마운트된 상태로 유지됩니다. `watch` 보고서
`{ type: "deleted" }` 읽기를 통해 파일이 사라졌음을 확인하면 파일을 제거하고
다시 작성하여 보고만 함 `{ type: "changed" }`. 삭제된 파일이 돌아와서 보고합니다.
`{ type: "changed" }`.

쓰기는 다음과 같이 거부됩니다. `PluginFileConflictError` 핸들 이후 디스크에서 파일이 변경된 경우
마지막으로 읽거나 씁니다. 패스 `{ force: true }` 어쨌든 쓰려고. 쓰기는 다음과 같이 거부됩니다.
`PluginFileDeletedError` 파일이 없어졌을 때, 유무에 관계없이 `force`. 핸들 자체 쓰기는 알리지 않습니다.
감시자들. Paseo는 다음 URL을 소유하고 있습니다. `url()`: 최신 버전의 URL이 나올 때까지 유효합니다.
해결되거나 탭이 닫힙니다. 다음에서 데몬 URL을 작성하지 마십시오. `file.path`; 로컬 URL은 다음과 같은 경우에도 작동합니다.
데몬이 원격입니다.

### 파일 읽기

대부분의 패널은 후크를 통해 읽습니다. 각 후크는 마운트될 때 읽고, 파일이 변경되면 다시 읽습니다.
디스크를 다시 읽는 동안 현재 값을 유지합니다.

| 후크                 | 준비 상태                              |
| -------------------- | ---------------------------------------- |
| `useFileText(file)`  | `{ status: "ready", text: string }`      |
| `useFileBytes(file)` | `{ status: "ready", bytes: Uint8Array }` |
| `useFileUrl(file)`   | `{ status: "ready", url: string }`       |

각각도 돌아옵니다. `{ status: "loading" }` 처음 읽기 전에 `{ status: "error", error }`
읽기가 실패할 때. 삭제된 파일의 경우, `error` is a `PluginFileDeletedError`. 쇼 `Loading` 에서 `@getpaseo/plugin/client/ui` 까지
귀하의 콘텐츠가 화면에 표시됩니다. 패널을 채우므로 아직 레이아웃 중인 콘텐츠 위에 렌더링합니다.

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

### 파일 편집

후크의 다시 읽기는 디스크의 버전을 채택하므로 다음 쓰기는 거기에서 변경된 내용을 덮어씁니다.
저장되지 않은 편집 내용이 포함된 패널은 다음과 같이 읽습니다. `readText()` 한 번, 그 다음 처리 `watch` 그 자체:

1. 함께 읽어보세요 `file.readText()` 그리고 텍스트를 보여주세요.
2. 편집할 때마다 전화하세요. `tab.setModified(true)` 그리고 같이 쓰세요 `file.writeText(text)`, 디 바운스되었습니다.
3. 쓰기가 해결되고 보류 중인 최신 편집이 없으면 다음을 호출합니다. `tab.setModified(false)`.
4. On `{ type: "changed" }` 저장하지 않은 내용이 없으면 다시 읽으십시오. 저장되지 않은 수정사항이 있는 경우 충돌 표시
   사용자가 다시 로드하거나 덮어쓰도록 허용합니다. `{ force: true }`.
5. On `PluginFileConflictError`, 동일한 충돌을 표시합니다.
6. On `{ type: "deleted" }` or `PluginFileDeletedError`, 사용자에게 파일이 사라졌다고 알립니다.

구성 요소가 마운트 해제되기 전에 보류 중인 편집 내용 쓰기: 다른 패널로 탭 열기 또는 닫기
탭이 마운트 해제됩니다. Paseo는 패널이 저장되지 않은 변경 사항을 보고하는 탭을 닫기 전에 묻습니다. 는
[마크다운 패널](https://github.com/getpaseo/paseo/tree/main/plugin-examples/markdown-panel)
예제에서는 이러한 단계를 구현합니다.

### 선택 및 열기

플러그인 패널은 선택기와 일치하는 모든 파일(텍스트 또는 바이너리)에 대한 후보입니다. 내장
패널에는 호스트의 파일 종류가 필요합니다. Markdown, HTML 및 **소스** 열린 텍스트 파일; 이미지가 열립니다
이미지. Markdown 및 HTML 패널에는 각각 파일의 미리 보기와 소스 보기가 전환되어 있습니다.
도구 모음에서. Paseo의 편집기인 **소스**는 다른 어떤 편집기에서도 사용할 수 없는 텍스트 파일용 내장 패널입니다.
내장 패널 클레임; 다른 내장 패널 옆에는 절대 제공되지 않습니다. 후보자는 다음과 같이 주문됩니다.
파일을 요청하는 내장 패널, 호스트 카탈로그 순서의 플러그인 패널, 소스
다른 내장 파일이 파일을 요구하지 않는 경우.

기억된 연결은 현재 호스트에서 해당 패널을 사용할 수 있을 때 해당 패널을 선택합니다.
그렇지 않으면 Paseo가 첫 번째 후보를 엽니다. 플러그인 패널이 여러 후보 중 하나이고 패널이 없는 경우
연결이 적용되면 Paseo는 탭을 열 때마다 한 번씩, 이미 열려 있는 패널에 대해 묻습니다. 다음이 포함된 파일
한 후보자는 결코 묻지 않습니다. Markdown 플러그인이 설치되면 선택기는 **Markdown — Paseo**를 제공합니다.
및 **리치 마크다운 — markdown-panel**. 내장 패널이 없는 텍스트 확장을 요구하는 플러그인
클레임은 소스와 경쟁하므로 첫 번째 공개 요청입니다. 바이너리 파일만을 요구하는 플러그인
묻지도 않고 열립니다.

**다시 묻지 않음**은 확장 프로그램에 대해 이 기기에서 선택한 사항을 기억합니다. 후보자가되면
정확한 파일 이름과 일치하는 경우 선택 사항은 대신 해당 기본 이름에 적용됩니다. 사용할 수 없는 연결
해당 호스트에서는 무시되고 해당 패널이 설치된 호스트에 대해 유지됩니다.

사용자는 세 가지 방법으로 패널을 선택합니다. 처음 열 때 선택기, 탭 메뉴의 **다음으로 열기…**,
**설정 → 채팅 및 창 → 파일** (플러그인이 파일 패널을 등록할 때 표시됨) 현재 탭을 전환하여 열고 기억된 연결을 획득합니다.
이 탭은 대상이 변경될 때까지입니다. **항상 사용**은 표시된 패널을 기억합니다. 파일 열기
한 줄, 링크 또는 검색 결과에서 탭을 내장 패널로 전환하면
소스 보기의 라인. 후보가 없는 파일은 **바이너리 미리보기를 사용할 수 없습니다**; 바이너리 파일
소스 패널이 없습니다.

### 문서프레임

가져오기 `DocumentFrame` 에서 `@getpaseo/plugin/client/ui` 로컬 파일 URL을 표시하려면
`file.url()` or `useFileUrl`:

| 소품     | 필수 | 의미                                                                          |
| -------- | -------- | -------------------------------------------------------------------------------- |
| `url`    | 예      | 로컬 파일 URL; `blob:` 웹에서 또는 `file:` 네이티브에. 다른 계획은 거부됩니다. |
| `testID` | No       | 프레임의 테스트 식별자입니다.                                                   |

웹은 iframe을 마운트하기 전에 로컬 URL의 미디어 유형을 검사합니다. PDF는 브라우저의 PDF를 사용합니다.
샌드박스가 없는 뷰어; HTML 및 알 수 없는 유형을 포함한 다른 모든 유형은 전체 샌드박스를 유지합니다.
스크립트나 동일 출처 액세스가 없습니다. Native는 JavaScript, 저장소 등을 갖춘 WebView를 사용합니다.
내비게이션이 비활성화되었습니다. Android의 PDF와 같이 플랫폼에서 문서를 인라인으로 표시할 수 없는 경우
`DocumentFrame` 대신 파일 유형 이름을 지정하는 메시지를 표시하므로 모든 플랫폼에서 렌더링하십시오.

인라인 PDF 렌더링에는 Paseo 0.13.0 이상의 데몬이 필요합니다. 이전 데몬은 PDF를 다음과 같이 보고합니다.
`application/octet-stream`.

### 버전 요구사항 및 예시

파일 패널, `DocumentFrame`, 그리고 `Loading` Paseo 0.13.0 이상이 필요합니다. 선언하다
`"requirements": { "paseo": ">=0.13.0" }` in `paseo-plugin.json`. 데몬과 앱 모두 확인
[버전 요구 사항](#requirements); 이전 앱은 평가 전에 클라이언트 번들을 건너뜁니다.
글쓰기 `writeBytes` Paseo 0.13.0 이상의 데몬이 필요합니다.

전체 디렉토리 예:

- [PDF 패널](https://github.com/getpaseo/paseo/tree/main/plugin-examples/pdf-panel): `useFileUrl` 와 `Loading` 그리고 `DocumentFrame`.
- [마크다운 패널](https://github.com/getpaseo/paseo/tree/main/plugin-examples/markdown-panel): 한 번 읽고 저장하는 번들 CodeMirror 편집기 `writeText`, 읽기 전용 기본 텍스트로 충돌을 해결합니다.

## HtmlFrame {#htmlframe}

`@getpaseo/plugin/client/ui`에서 `HtmlFrame`를 가져와서 에이전트 작성 또는 타사 HTML를 실행합니다.
모든 플랫폼에서 격리된 프레임. 파일 패널뿐만 아니라 모든 표면에 사용할 수 있습니다.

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

| 소품                  | 의미                                                                                                                                  |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `html`                | 문서 또는 조각. Paseo는 그 앞에 문서 유형, 정책, 뷰포트 및 부트스트랩 스크립트를 배치합니다.                                 |
| `csp.resourceDomains` | 스크립트, 스타일, 이미지, 글꼴 및 미디어의 출처: `https://host[:port][/path/]`, 선택적 선행 `*.`.                              |
| `csp.connectDomains`  | 가져오기, XHR, WebSocket 및 EventSource의 출처: `https://…` or `wss://…`. 기본값은 없음.                                               |
| `autoHeight`          | `{ min, max }` px 단위(기본값 `{ min: 80, max: 1400 }`), or `false` 사용하다 `height`. 사용 `fill` 또는 고정 `height` 에 대한 `100vh` 레이아웃. |
| `height`, `fill`      | 고정된 높이( `autoHeight` 생략되거나 `false`, 또는 시작 높이 `autoHeight`) 또는 상위 항목(`flex: 1`).          |
| `scrollEnabled`       | 프레임 내부로 스크롤합니다. 자동 크기 조정 시 기본값은 꺼짐(콘텐츠가 너무 커지면 켜짐) `max`), 그렇지 않으면.                                  |
| `active`              | `false` 웹과 네이티브에서 프레임을 마운트 해제하고 마지막 높이의 자리 표시자를 유지합니다.                                                 |
| `onContentHeight`     | 수신 `{ height }` 클램핑 전, px 단위.                                                                                            |
| `onMessage`           | 페이지에 게시되는 모든 JSON 값 `window.parent.postMessage(value, "*")`.                                                            |
| `onError`             | 차별받는다 `HtmlFrameErrorEvent` (`type`: `"csp"`, `"script"`, `"message"`, `"navigation"`, or `"load"`)와 함께 `message`.   |
| `onLoad`, `testID`    | 콜백 및 테스트 식별자를 로드합니다.                                                                                                       |

`ref.postMessage(value)` JSON 값을 페이지에 전달합니다. `message` 누구의 이벤트 `source` is
`window.parent`. 양방향 모두 메시지당 4MB를 허용합니다. 페이지가 로드되기 전에 게시된 메시지는 다음과 같습니다.
유지될 때까지 유지되지만 나중에 페이지에서 리스너를 등록할 수 있으므로 페이지에서 자체적으로 알리도록 합니다.
먼저.

해당 페이지는 저장, 쿠키, 팝업, 양식, 다운로드, 탐색 기능을 사용할 수 없으며 네트워크가 없습니다.
너머 `csp` 기원. 그것은 본다 `document.documentElement.dataset.paseoPlatform` 로 설정 `"ios"`,
`"android"` or `"web"`. 만 `https` 그리고 `wss` 원산지가 허용됩니다. 와일드카드 전용, 구성표 전용,
`http`, IP 주소 및 인용된 항목은 삭제되고 다음을 통해 보고됩니다. `onError` (`type: "csp"`). A
웹에서 요청하기 전에는 자체적으로 탐색하는 페이지를 중지할 수 없습니다. 웹에서는 프레임이 교체됩니다.
페이지가 비어 있으면 대기 중인 메시지가 삭제되고 `onError` 보고서 `type: "navigation"`; on
기본 탐색이 거부되었습니다. 페이지가 프레임 내부에서 읽을 수 있는 모든 내용을 프레임으로 보낼 수 있습니다.
원산지 `connectDomains`, 따라서 사용자가 승인한 출처만 나열하세요.

**버전 요구 사항:** 0.20.0보다 오래된 앱은 `HtmlFrame`를 내보내지 않습니다.
(값은 `undefined`입니다). 이전 앱에서 대체 동작을 하려면 `if (HtmlFrame)`으로 확인하거나
`paseo-plugin.json`에서 `requirements.app`(또는 `requirements.paseo`)을 `>=0.20.0`으로 지정하세요.

## 명령 센터 항목

macOS에서는 **⌘K**, Windows 및 Linux에서는 **Ctrl+K**를 사용하여 명령 센터를 연 다음 항목 제목을 검색하세요.

작업을 등록하고 콜백에서 패널을 엽니다.

```tsx
import { defineRpc } from "@getpaseo/plugin";
import { z } from "zod";

const refreshReview = defineRpc({
  name: "review.refresh",
  permissions: ["workspace.write"],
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

| 필드      | 필수         | 의미                                                                                                                           |
| ---------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `id`       | 예              | 플러그인 로컬 항목 ID입니다.                                                                                                             |
| `action`   | No               | 플러그인 중 하나의 ID [행동](#actions). 행은 작업에서 제목, 아이콘, 컨텍스트를 가져와 해당 키를 표시합니다. |
| `title`    | 없이 `action` | 검색결과 제목.                                                                                                              |
| `icon`     | 없이 `action` | 루시드 이름, `{ svg }`또는 구성요소입니다. 참조 [아이콘](#icons).                                                                        |
| `keywords` | No               | 추가 명령 센터 검색어입니다.                                                                                           |
| `context`  | 없이 `action` | `global`, `workspace`, or `agent`.                                                                                                |
| `onSelect` | 없이 `action` | 일치하는 컨텍스트에 대한 클라이언트 측 콜백입니다.                                                                                    |

전역 항목은 설치에서 선택한 호스트에 나타납니다. 작업공간 항목은 해당 호스트에 캐시된 활성 작업공간이 있는 경우에만 나타납니다. 에이전트 항목은 초점이 맞춰진 작업 영역 탭이 에이전트이거나 캐시된 레코드가 해당 작업 영역에 속하는 에이전트 컨텍스트 플러그인 패널인 경우에만 나타납니다. 누락된 컨텍스트는 항목을 찾기 위해 플러그인을 호출하는 대신 항목을 제거합니다.

모든 콜백은 다음을 수신합니다.

| 필드                  | 맥락             | 의미                                                                                 |
| ---------------------- | ------------------- | --------------------------------------------------------------------------------------- |
| `context`              | 모두                 | 매칭 판별자.                                                                 |
| `paseo`                | 모두                 | 선택한 호스트의 기존 `PaseoApi`.                                                    |
| `rpc(contract, input)` | 모두                 | 이 설치의 데몬 측 플러그인 처리기에 대한 호출을 입력했습니다.                           |
| `openScreen(input)`    | 모두                 | 이 플러그인에 등록된 화면 중 하나를 엽니다. `{ screenId, params? }`.                 |
| `workspace`            | 작업공간 및 에이전트 | 동기식 작업공간 스냅샷.                                                         |
| `agent`                | 대리인               | 동기식 일치 에이전트 스냅샷.                                                    |
| `workspaceLayout`      | 작업공간 및 에이전트 | 는 [창 및 탭](#workspace-layout) of `workspace`. Paseo 0.19.0 이상이 필요합니다. |

알 수 없는 화면 및 패널 ID가 눈에 띄게 실패합니다. 사용 `paseo` 일반 작업공간, 에이전트, 공급자 및 데몬 구성 작업의 경우. 사용 `rpc` 플러그인별 파일 시스템, 자격 증명, 공급업체 또는 데몬 로컬 작업의 경우.

**2027년 5월 1일 이후 제거될 때까지 지원 중단됨:** `openPanel(id, options?)`, 명령 컨텍스트 및
on `client`, 계속 작동합니다. 패널을 통해 패널을 엽니다. [작업공간 레이아웃](#workspace-layout) 대신.

## 액션 및 키보드 단축키 {#actions}

작업은 사용자가 키를 사용하거나 Command Center에서 수행할 수 있는 작업입니다. 그것을 추가하십시오
`addAction`, 다음과 같이 키를 제공합니다. `addKeybinding`, 마운트된 구성요소에서 이를 처리합니다.
`useActionHandler`. 설정 → 바로가기는 플러그인 이름 아래에 플러그인 작업을 나열합니다.
사용자는 그곳에서 키를 변경할 수 있습니다. 0.19.2보다 최신의 Paseo 앱이 필요합니다. 세트
[`requirements.app`](#requirements) to `>0.19.2`.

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

는 [단축키 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/shortcuts)
두 개의 목록과 검색 필드가 있는 화면, 자체 목록이 있는 팝오버, 그리고 다음을 수행하는 패널이 있습니다.
두 개의 창으로 열립니다.

### 작업 추가

`addAction` 필드:

| 필드     | 필수 | 의미                                                                                                                                           |
| --------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`      | 예      | 플러그인 로컬 ID: 점으로 연결된 소문자 단어(예: `open` or `decision.next`. 여러 버전에 걸쳐 유지하세요.                                      |
| `title`   | 예      | 설정 → 바로가기 및 명령 센터 행에 있는 작업 이름입니다. 수락 [런타임 번역](#runtime-translations).                  |
| `icon`    | No       | 루시드 이름, `{ svg }`, 또는 구성 요소는 Command Center 행에 표시됩니다. 참조 [아이콘](#icons).                                                      |
| `context` | 예      | `global`, `workspace`, or `agent`. 어떤 명령 컨텍스트를 결정합니다. `run` 에 관해서는 받는다 [커맨드 센터 아이템](#command-center-items).         |
| `run`     | No       | 사용자가 작업을 트리거하고 탑재된 핸들러가 해당 작업을 수행하지 않을 때 실행됩니다. 없이 `run`, 핸들러가 마운트된 동안에만 작업이 수행됩니다. |

플러그인을 한 번 설치하면 전역 작업이 실행됩니다. Paseo는 활성 환경에 설치를 사용합니다.
호스트. 해당 호스트에 플러그인이 없는 경우 Paseo는 사용자가 마지막으로 플러그인을 사용한 호스트를 사용합니다.
플러그인, 첫 번째 온라인 호스트. 작업공간 또는 에이전트 작업은 활성 호스트에서만 실행됩니다.
해당 호스트에 활성 작업 공간이 있거나 집중된 에이전트가 있는 경우에만 가능합니다.

두 호스트에 설치된 플러그인은 설정 → 바로가기에서 각 작업을 한 번씩 표시합니다. 호스트가 한 명일 때
오프라인이 되면 작업이 다른 쪽에서 실행됩니다.

### 키 바인딩

`addKeybinding` 필드:

| 필드        | 필수 | 의미                                                                                                                                                                                       |
| ------------ | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `action`     | 예      | 이 플러그인이 추가한 작업의 ID입니다.                                                                                                                                                        |
| `combo`      | 예      | 다음과 같은 열쇠는 `Mod+Shift+I`, `J`, or `G I` G의 경우 I. `Mod` macOS에서는 Cmd이고 Windows 및 Linux에서는 Ctrl입니다.                                                                             |
| `id`         | No       | 설정에서 사용자의 키를 저장하는 ID입니다. 작업의 첫 번째 바인딩은 기본적으로 작업 ID로 설정됩니다. 동일한 작업의 두 번째 바인딩은 자체적으로 바인딩을 전달해야 합니다. 여러 버전에 걸쳐 유지하세요. |
| `when.scope` | No       | 키는 마운트된 구성 요소에 이 범위가 활성화되어 있는 동안에만 작동합니다. 보다 [작업 처리](#handle-an-action).                                                                                |

수정자는 다음과 같습니다. `Mod`, `Cmd`, `Ctrl`, `Alt`, 그리고 `Shift`, 다음을 사용하여 키에 결합되었습니다. `+`. 콤보
없이 `Mod`, `Cmd`, `Ctrl`, or `Alt` 사용자가 텍스트 필드에 입력하는 동안에는 아무 작업도 수행하지 않습니다.
터미널, 또는 명령 센터가 열려 있는 동안. 대신 키가 문자를 입력합니다.

### 작업 처리

가져오기 `useActionScope` 그리고 `useActionHandler` 에서 `@getpaseo/plugin/client`.

`useActionScope(name, { active })` 구성 요소가 마운트되는 동안 범위를 활성화하고 `active`
is `true`. `active` 기본값은 `true`. 다음에 대한 핸들을 반환합니다. `useActionHandler`.

`useActionHandler(action, handler, { enabled, scope })` 구성요소가 작업을 수행하도록 합니다.

- `handler` 수신 `{ action }`. 아무것도 반환하지 않거나 약속을 반환할 때 조치를 취합니다.
- 귀국 `{ handled: false }`, 동기적으로 작업을 다음 핸들러에 맡기고
  to `run`.
- `enabled: false` 작업을 다음 핸들러에 맡깁니다.
- `scope` 핸들러를 범위에 연결합니다. `useActionScope`이므로 해당 범위가 다음인 동안에만 실행됩니다.
  활동적입니다. 이것이 없으면 핸들러는 구성 요소가 있는 화면, 패널 또는 팝오버에 속합니다.
  in. 통과 `null` 핸들러를 끄려면.

화면, 패널 또는 팝오버의 범위 및 핸들러는 다음과 같은 경우에만 활성화됩니다.

- 공개 경로일 때의 화면
- 해당 창에 포커스가 있는 동안의 패널
- 열려 있는 동안 팝오버.

사이드바 항목 및 보기, 설정 화면, 작성기 알약 및 타임라인 항목은 화면이 아니며,
패널 또는 팝오버가 있으며 Paseo는 이에 대한 범위를 활성화하지 않습니다. 화면, 패널 또는 작업을 처리합니다.
팝오버하거나 작업에 `run`.

여러 활성 핸들러가 작업을 수행할 수 있는 경우 가장 최근에 활성화된 범위의 핸들러
달린다. 화면 위에 열린 팝오버는 열려 있는 동안 키를 가져오고 화면은
문이 닫힐 때 다시 돌려보내세요. 한 화면에 있는 두 개의 목록은 각각 동일한 범위 이름을 활성화하며,
누구의 목록을 `active` is `true` 열쇠를 가져갑니다. 각 목록의 범위를 다음과 같이 처리기에 전달합니다. `scope`, as
`DecisionList` 위에서 합니다.

대화 상자, 메뉴 또는 명령 센터는 열려 있는 동안 그 아래에 범위와 핸들러를 숨깁니다.
그리고 액션의 `run` 아직도 달리고 있습니다. 구성요소가 내부에서 활성화하는 범위 [모달](#modal) 머무르다
활동적입니다.

플러그인이 추가하지 않은 작업 ID가 렌더링 시 발생합니다.

### 열쇠를 보여주세요

`<Shortcut action="decision.submit" />` 에서 `@getpaseo/plugin/client/ui` 액션의 키를 그립니다
Paseo는 자체 단축키 배지를 그립니다. 사용자의 키를 변경한 후 표시합니다.
설정. 작업에 키가 없거나 장치에 하드웨어가 없으면 아무것도 렌더링하지 않습니다.
키보드.

### Command Center에서 작업 실행

`addCommandCenterItem({ id, action, keywords })` 다음 중 하나를 실행하는 Command Center 행을 추가합니다.
플러그인의 동작. 행은 작업에서 제목, 아이콘, 컨텍스트를 가져와 해당 키를 표시합니다.
다음이 포함된 항목 `action` 없다 `title`, `icon`, `context`, or `onSelect`.

## 슬래시 명령

사용자가 제출할 때 Paseo 클라이언트에서 실행되는 명령을 등록합니다. `/name args` 에서
메시지 작성기. 텍스트는 에이전트에게 전송되지 않습니다.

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

| 필드          | 필수 | 의미                                        |
| -------------- | -------- | ---------------------------------------------- |
| `name`         | 예      | 앞에 슬래시가 없는 명령 이름입니다.        |
| `description`  | 예      | 작성자 자동완성 설명입니다.             |
| `argumentHint` | 예      | 명령 이름 뒤에 표시되는 간단한 사용법 힌트입니다. |
| `context`      | 예      | `"workspace"` or `"agent"`.                    |
| `onSubmit`     | 예      | 일치하는 컨텍스트에 대한 클라이언트 콜백입니다.      |

`onSubmit` 일치하는 Command Center 콜백 컨텍스트를 수신하고 `args`. 에 대한 `/review src`,
`args` is `"src"`; Paseo는 나머지 선행 및 후행 공백만 잘라내고 나뭇잎을 남깁니다.
플러그인으로 구문 분석 중입니다. Paseo는 자동 완성 행, 입력 지우기 및 오류 토스트를 소유합니다. 그것
기다리지 않는다 `onSubmit` 또는 보류 상태를 표시합니다. 이를 위해 작곡가 알약이나 패널을 사용하십시오.

우선 순위는 내장 클라이언트 명령, 플러그인 명령, 공급자 명령 순입니다. 낮은 우선순위
충돌은 생략됩니다. 내장 별칭도 이름을 예약합니다. 안정적인 카탈로그의 첫 번째 플러그인
순서는 플러그인 간의 충돌에서 승리합니다. 작성기에 첨부 파일이 있는 동안에는 명령이 실행되지 않습니다.

## 마크다운 매처

에이전트 응답의 `INC-4821`와 같이 Markdown의 텍스트를 누를 수 있도록 하려면 매처를 등록하세요.
플러그인이 설치된 호스트의 마크다운(에이전트 메시지, 계획 및
질문, 마크다운 파일 미리보기, 끌어오기 요청 패널 및 사용자 고유의
[`<Markdown>`](#markdown). [마크다운 매처 예시](https://github.com/getpaseo/paseo/tree/main/plugin-examples/markdown-matcher)를 참조하세요.

```ts
client.addMarkdownMatcher({
  id: "incident",
  pattern: /\bINC-\d{3,8}\b/,
  style: { color: "statusWarning", backgroundColor: "surface2" },
  onPress({ match, context, openScreen }) {
    openScreen({ screenId: "incident", params: { incident: match.text, from: context } });
  },
});
```

| 필드      | 필수 | 의미                                                                 |
| --------- | -------- | ------------------------------------------------------------------------------- |
| `id` | 예 | 플러그인 내에서 고유합니다. 소문자, 숫자, `-`를 사용하며 문자로 시작해야 합니다. |
| `pattern` | 예      | [아래 한도](#matcher-patterns) 내의 `RegExp`입니다.                        |
| `style`   | 아니요       | `color`, `backgroundColor` 및 `underline`. 링크처럼 보이도록 생략하세요.        |
| `onPress` | 예 | 누르기 컨텍스트를 전달받아 호출됩니다. Promise를 반환할 수 있습니다. |

`addMarkdownMatcher`는 등록을 제거하는 함수를 반환합니다.

### 일치하는 항목이 나타나는 위치

- 매처는 일반 텍스트만 검사합니다. 인라인 코드, 코드 블록, 링크, 이미지, 수식은 건너뛰며
  `ENG-**12**` 같은 서식의 경계를 넘어 매칭할 수 없습니다.
- URL, 파일 경로 및 `#123` 참조처럼 Paseo 자체 링크가 우선합니다.
- 매처 두 개가 같은 텍스트와 일치하면 플러그인 ID 정렬 순서가 더 앞인 플러그인이 우선하고, 같은 플러그인에서는
  먼저 등록한 매처가 우선합니다. 더 좁은 패턴을 먼저 등록하세요.
- 매칭된 텍스트 그 자체로만 어느 매처가 일치 항목을 처리할지 결정하므로 전후방 탐색으로 두 매처를
  구분할 수 없습니다. `(?<=@)INC-\d+`를 `INC-\d+`보다 먼저 등록하면 첫 번째 매처가 접두사 없는
  `INC-1`에도 동작과 스타일을 적용합니다.
- 아직 스트리밍 중인 응답 끝의 일치 항목은 더 많은 텍스트가 도착할 때까지 누르기를 무시합니다.
- 매칭된 텍스트를 길게 누르거나 마우스 오른쪽 버튼으로 클릭해도 링크 메뉴는 열리지 않습니다.

### 매치 스타일

`style`가 없으면 일치 항목이 링크처럼 보입니다. 모든 `style`는 링크 색상과 밑줄을 제거합니다.
일치 항목은 주변 텍스트 색상과 사용자가 설정한 색상만 사용합니다.

`color` 및 `backgroundColor`는 [테마 색상 이름](#theme-and-layout)을 사용합니다. 예: `accent` 또는
`statusWarning`이므로 사용자의 테마를 따릅니다. `underline`는 부울입니다.

### 누르기 컨텍스트

`onPress`는 `match.text`와 함께 텍스트가 표시된 위치에 따라 선택된
[명령 센터 항목](#command-center-items)과 동일한 컨텍스트를 전달받습니다.

| `context`     | 텍스트가 있는 곳                                   | 추가                                    |
| ------------- | --------------------------------------------------- | --------------------------------------- |
| `"agent"`     | 에이전트 채팅                                     | `workspace`, `agent`, `workspaceLayout` |
| `"workspace"` | 파일 미리보기와 같은 작업공간 보기            | `workspace`, `workspaceLayout`          |
| `"global"`    | 작업 공간 외부의 플러그인 화면 또는 사이드바 보기 | 아무것도 아님                                 |

[`<Markdown workspace>`](#markdown)는 렌더링 위치와 관계없이 지정된 작업공간을 기준으로
컨텍스트를 결정합니다. 해당 작업공간의 컨텍스트는 `"workspace"`이며, 주변 에이전트가
그 작업공간에 속하면 `"agent"`입니다. 다른 호스트의 `WorkspaceRef`는 해당 호스트의 매처를 사용합니다.

`openScreen`과 `openSettings`는 매칭된 텍스트가 포함된 팝오버, 모달, 시트 또는 컴팩트
사이드바를 먼저 닫습니다.

`workspace` 또는 `agent`를 읽기 전에 `context`를 확인하세요. URL을 열려면
`onPress` 안에서 [`openExternalUrl`](#external-links-and-workspace-browsers)을 직접 호출하세요. `onPress`에서
예외가 발생하거나 반환한 Promise가 거부되면 Paseo가 토스트에 오류 메시지를 표시합니다.

### 매처 패턴

웹, 데스크톱, iOS, Android에서 동일한 패턴을 실행하므로 모든 플랫폼에서 같은 방식으로
해석되고 빠르게 매칭할 수 있는 기능만 사용할 수 있습니다. 다른 패턴을 등록하면 예외가 발생하며 메시지에
변경할 사항이 표시됩니다.

|            | 지원됨                                                                                                              | 지원되지 않음                                                                |
| ---------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| 플래그      | ASCII 문자의 경우 `i`, `g`(무시)                                                                                   | `m`, `s`, `u`, `v`, `y`, `d`                                                 |
| 문자 | 리터럴, `\d`, `\w`, `[A-Z0-9_-]` 같은 문자 클래스 | `.`, `\s`, `\D`, `\W`, `\S`, `[^…]`, `\p{…}` |
| 경계 | `\b`, `\B`, `(?<![\w-])` 같은 한 문자 또는 문자 클래스의 전방 탐색 및 후방 탐색 | `^`, `$`, 더 긴 전후방 탐색 |
| 반복 | 문자 또는 문자 클래스의 `?`, `*`, `+`, `{n,m}`(최대 64회). 그룹의 `?`, `{n}`, `{n,m}`(최대 16회) | 비탐욕적 반복, 그룹의 `*`, `+`, `{n,}`, 다른 반복 그룹에 포함된 반복 그룹 |
| 그룹 | `(…)` 및 `(?:…)`, 패턴당 최대 32개의 선택지 | 역참조, 빈 선택지, 빈 텍스트와 일치할 수 있는 패턴 |

빠르게 매칭을 ​​유지하려면:

- `\b`, 후방 탐색 또는 고정 문자로 시작하세요. `\d+-ENG` 대신 `\bENG-\d+`를 사용합니다.
- 무제한 반복 다음에 해당 반복도 매칭할 수 있는 텍스트를 배치하지 마세요. `\b\w+\d+`는 거부됩니다.
- 선행 `\b` 또는 `\B` 뒤에는 항상 단어 문자이거나 항상 단어 문자가 아닌 항목이
  오도록 하세요. `\b[A-Z.]` 대신 `\b[A-Z]`를 사용합니다.

Markdown 매처가 출시되기 이전 앱에는 `addMarkdownMatcher`가 없습니다.
[`requirements.app`](#requirements)를 이 기능이 포함된 릴리스로 설정하거나 호출하기 전에
`client.addMarkdownMatcher`가 있는지 확인하세요.

## 헤더 버튼

시도해 보세요 [버튼 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/buttons) 에 대한
작업, 메뉴, 사용자 정의 아이콘 및 콘텐츠, 헤더와 작성기 모두의 가시성 업데이트.
모드 간에 하나의 헤더 버튼을 전환합니다. 추가 작업에서는 명명된 도구 메뉴를 사용합니다.

`client.addHeaderButton({ id, workspaceId, button })` 내장된 작업 앞에 버튼을 추가합니다.
작업공간 헤더의 오른쪽. 다음과 같은 등록을 반환합니다. `update(patch)` 그리고 `remove()`.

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

생략 `label` 아이콘 전용 헤더 버튼의 경우. 메뉴와 팝오버는 넓은 레이아웃에 쉐브론을 표시합니다.
Paseo는 초과 기여를 공유 오버플로 메뉴로 옮깁니다. 휴대폰이나 좁은 창문에서는
헤더에는 플러그인 버튼을 위한 공간이 없으므로 각 버튼은 작업 공간 메뉴의 행입니다(`···`), 그와 함께
아이콘과 제목; 해당 메뉴와 팝오버는 해당 시트의 페이지로 열립니다. 배치 및 오버플로가 호스트입니다.
결정.

## 작곡가 항목

`client.addComposerItem({ id, Component })` 컴포저에 구성 요소를 넣습니다. 에이전트 컴포저,
새 에이전트의 초안 작성기 및 새 작업 공간 화면의 작성기. `useComposer()`
작곡가가 구성한 내용을 읽고 변경합니다. `Toggle`, `Select` 그리고 `Action` 에서
`@getpaseo/plugin/client/ui` 컨트롤을 그립니다.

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

`useComposer()` 항목이 있는 작곡가를 반환합니다.

| 필드 또는 명령                                    | 의미                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `context`                                           | `"agent"` 실행 중인 에이전트의 경우 `"draft"` 작업 공간의 새 에이전트의 경우 `"new-workspace"` 새 작업 공간 화면.                                                                                                                                                                                  |
| `prompt`, `setPrompt(text)`, `insertText(text)`     | 프롬프트. `insertText` 선택 항목을 바꾸거나 커서에 삽입합니다.                                                                                                                                                                                                                                 |
| `focus(options?)`                                   | 입력할 준비가 된 이 작성기에 커서를 놓고 거기에 있으면 해결합니다. `selection: { start, end }` 오프셋으로 커서를 놓거나 텍스트를 선택합니다. `prompt` 길이에 맞춰 고정; 커서를 그 자리에 유지하려면 생략하세요. 참조 [작곡가에게 집중하다](#focus-a-composer).                         |
| `attachments`, `addAttachment`, `removeAttachment`  | 항목의 출처 [나만의 첨부 파일 소스](#add-a-composer-attachment-source). 다른 플러그인과 Paseo 자체 플러그인의 첨부 파일은 나열되지 않습니다.                                                                                                                                                               |
| `agent.provider`, `model`, `mode`, `thinking`       | 에이전트가 실행되는 항목 또는 초안이 생성되는 항목입니다.                                                                                                                                                                                                                                                  |
| `agent.options`                                     | 공급자 옵션이 적용되며 기본값이 포함됩니다. 초안: 변경 사항을 포함하여 에이전트가 생성될 옵션입니다.                                                                                                                                                                        |
| `agent.metadata`                                    | 대리인의 [메타데이터](#metadata). 새 작업 영역에서는 첫 번째 에이전트의 작업 영역입니다.                                                                                                                                                                                                                                   |
| `setProvider`, `setModel`, `setMode`, `setThinking` | 약속을 반환합니다. `setProvider` 공급자 선택기처럼 모델을 재설정합니다. 에 거부 `context: "agent"`, 공급자를 유지하고 공급자의 경우 호스트가 제공하지 않습니다. `setModel` 그리고 `setThinking` 주어진 값을 전달합니다. 실행 중인 에이전트에서 공급자가 거부하면 약속이 거부됩니다. |
| `setOptions(patch)`, `setMetadata(patch)`           | 최상위 키가 대체됩니다. `null` 열쇠를 제거합니다. 초안에 설정된 메타데이터는 에이전트가 생성될 때 전송되고 프롬프트가 전송되면 지워집니다.                                                                                                                                                            |

동일한 호출은 모든 작곡가에서 동일한 작업을 수행합니다. 플러그인은 작곡가의 플러그인을 선택하지 않습니다
구현. `setMetadata` 실행 중인 에이전트에는 메타데이터를 지원하는 호스트가 필요합니다. 더 오래된
호스트는 "메타데이터를 사용하도록 호스트를 업데이트하세요"라는 약속을 거부합니다.

`Toggle` 걸립니다 `value` 그리고 `onValueChange({ value })`. `Select` 걸립니다 `value`, `options` (`{ value, label,
description? }`) and `onValueChange({ value })`. `Action` takes `onPress(event)`. All three take `title`,
`icon` (a [Lucide 이름, SVG 또는 구성 요소](#icons)) 그리고 `disabled`. 콜백은 약속을 반환할 수 있습니다:
컨트롤은 안정화될 때까지 비활성화된 상태로 유지되며 Paseo는 사용자에게 오류로 거부를 표시합니다.
토스트, 자체 컨트롤을 위한 방식입니다. Paseo는 각 컨트롤이 있는 위치를 소유합니다.
작성기에 공간이 있을 때 툴바, 없을 때 작성기의 오버플로 시트에 있는 행,
전화에서는 항상 그렇습니다. 에이 `Select` 시트 행 대신 목록을 엽니다. 에이
`Component` 이러한 컨트롤이 아닌 다른 것을 렌더링하는 것은 해당 항목이 배치된 곳에 그립니다. 안으로
시트 인 오버플로 시트.

각 명령은 실행 시 작성기의 상태에 따라 작동하며,
콜백, 그래서 `await composer.setProvider("codex")` 이어서 `await composer.setModel("gpt")`
둘 다 변경합니다. 변경 사항이 적용되면 명령의 약속이 해결됩니다. `composer.agent`
다음 렌더링에 보여줍니다.

새 작업 공간 화면에서 작업 공간과 해당 에이전트를 생성하는 동안 작성기는 잠겨 있습니다. 당신의
컨트롤 렌더링이 비활성화되었습니다. `setPrompt` 그리고 `insertText` throw하고 에이전트 명령은 다음과 같이 거부합니다.
"에이전트를 생성하는 동안 작성기가 잠겨 있습니다." `composer.agent.options` 그리고
`composer.agent.metadata` 고정된 사본입니다. 그들을 통해 변경 `setOptions` 그리고 `setMetadata`.

Paseo는 도구 모음에서 항목이 렌더링하는 내용을 측정하여 적합한 항목을 결정합니다.
아무것도 공간을 차지하지 않으며 오버플로 버튼도 추가하지 않습니다. 와이드 컴포저에서는 항목이 마운트된 상태로 유지됩니다.
오버플로에 있고 오버플로 시트가 열려 있는 동안 두 번째 인스턴스를 마운트하므로 유지하십시오.
효과는 두 번 실행해도 안전합니다. 전화기에서는 오버플로 시트가 열려 있는 동안에만 항목이 마운트됩니다.

는 [작곡가 컨트롤 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/composer-controls)
등록하다 `Select`, 두 `Toggle`s(제공자 옵션 작성) 및 `Action`, 그리고
참조를 통해 작성기에 도달하는 탐색기 패널 및 Command Center 항목입니다.

### 작곡가 집중

`insertText` 그리고 `setPrompt` 커서를 움직이지 마십시오. 전화 `focus()` 사용자가 계속 사용할 수 있도록 그 뒤에
입력:

```tsx
composer.insertText("- [ ] Tests\n");
await composer.focus();
```

`await composer.focus({ selection: { start: 0, end: composer.prompt.length } })` 프롬프트를 선택합니다.

사용자가 어디에 있는지 알 필요가 없습니다. 실행 중인 에이전트의 작성기에서 Paseo는 다음으로 이동합니다.
화면에 없을 때 에이전트 탭이나 작업 공간, 전화기의 에이전트 목록 또는 탐색기 패널을 닫습니다.
이를 다루고 초점을 에이전트 창으로 옮긴 다음 입력에 초점을 맞춥니다. 입력이
이미 화면에 있고 해당 창에 초점이 맞춰져 있습니다. `focus()` 커서만 거기에 놓습니다. 작곡가마다 역시
시트, 메뉴, 선택기 및 먼저 열려 있던 이미지 미리 보기를 닫습니다.
휴대전화의 항목을 보관하는 제어 시트입니다. 전화기에서 키보드가 열립니다.

`focus()` 작곡가가 집중할 수 없으면 거부합니다. 에이전트는 보관되었지만 작곡가는 보관되지 않았습니다.
15초 이내에 화면에 나타나거나 받아쓰기하는 동안 전화에서와 같이 입력이 초점을 거부합니다.
실행 중입니다. 호출이 겹칠 때 가장 최근 호출이 커서의 위치를 결정하고 이전 호출이 커서 위치를 결정합니다.
그것으로 해결하십시오. 버튼에서 반환된 거부된 약속 `onPress` 또는 Command Center 항목의
`onSelect` 사용자에게 오류 알림을 표시합니다.

초안과 새 작업 영역 작성기는 그 안에 있는 항목에서만 접근할 수 있습니다. `focus()` 않습니다
그 곳으로 이동하지 마세요. 작곡가가 화면에 있는 동안 작동하며 "작곡가는 다음과 같습니다.
화면에는 없어." 사용자가 이미 이동한 경우. 잠긴 작곡가는 포커스를 받습니다.

### 참조를 통해 작곡가에게 연락

실행 중인 에이전트에는 탭이 열려 있는지 여부에 관계없이 작성기가 있습니다. `useComposers(selector)` 어떤 플러그인에서든
구성요소, `composers(selector)` 모든 명령 컨텍스트에서 `client.composers(selector)` 에
클라이언트 컨텍스트가 동일하게 반환됩니다. `PluginComposer` 그 `useComposer()` 아이템을 주면 에이전트에게
이름이나 집중된 사람을 위해. 사용 `client.composers` 컨텍스트를 수신하지 않는 콜백(예:
[알약 `onPress`](#composer-pills):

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

| 선택기            | 결과                                                                                                                                                                                                                                                                                       |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `{ agentId }`       | 이 호스트에 있는 해당 에이전트의 작성자입니다. 알 수 없거나 보관된 에이전트의 경우 비어 있습니다.                                                                                                                                                                                                     |
| `{ focused: true }` | Command Center가 에이전트 항목에 전달하는 에이전트의 작성기: 화면 작업 공간의 집중 에이전트 탭입니다. 플러그인 화면, 새 작업공간 등 화면이 작업공간이 아니거나 포커스 탭이 에이전트가 아닌 경우 비어 있습니다. 사용자가 탭을 변경할 때 포커스를 따릅니다. |

결과는 항상 비어 있거나 하나의 작곡가가 있는 배열이므로 동일한 코드가 두 선택기를 읽습니다.
`useComposers` 작곡가가 변경되면 다시 렌더링됩니다. 출신의 작곡가 `composers()` 상태는 다음과 같습니다.
전화하다; 전화 `composers()` 다음 상태를 위해 다시 한번.

명령은 [`useComposer()`](#composer-items), 작곡가에게는 이러한 차이점이 있습니다.
외부에서 접근:

- `insertText` 에이전트의 작성기가 화면에 있는 동안 커서에 삽입됩니다. 그렇지 않은 동안,
  예를 들어 사용자가 다른 작업 공간에 있으면 에이전트의 저장된 프롬프트에 추가되고 텍스트
  사용자가 돌아올 때 입력에 있습니다. `setPrompt` 저장된 프롬프트를 같은 방식으로 바꿉니다.
- 실행 중인 에이전트의 작성기는 잠기지 않습니다.
- `setProvider` 에이전트의 자체 작곡가 내부에서와 마찬가지로 거부합니다.
- `setModel` 그리고 `setThinking` 선택하지 않은 값을 공급자에게 보냅니다. 공급자가 거부하는 값
  공급자의 메시지로 거부합니다. `model` 그리고 `thinking` 모델 선택기의 내용을 읽어보세요.
  그 순간에 표시됩니다: 에이전트가 보고했거나 해당 ID인 공급자의 카탈로그가 로드될 때까지
  별명일 수 있는 것으로 생성되고 일단 카탈로그의 자체 ID를 로드합니다.
- `focus()` 작곡가를 먼저 공개합니다. [위에서 설명한](#focus-a-composer).
- 초안 및 새 작업 공간 화면은 참조로 주소를 지정할 수 없습니다. 하나 안에 항목만 있음
  다음을 통해 작곡가에게 도달합니다. `useComposer()`.

## 새로운 작업공간 항목

`client.addNewWorkspaceItem({ id, Component })` 새 작업 공간 화면 옆에 필드를 넣습니다.
프로젝트, 호스트 및 분기 선택기. `useNewWorkspace()` 화면의 내용을 읽고 변경합니다.
생성하고, `Combobox`, `Select`, `Toggle` 그리고 `Action` 에서 `@getpaseo/plugin/client/ui` 그리다
필드. 데스크탑에서 항목은 설정 행에 있는 배지입니다. 전화기에서는 전체 너비 필드입니다.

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

`useNewWorkspace()` 항목이 위치한 설정을 반환합니다.

| 필드 또는 명령            | 의미                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `host`, `project`           | 사용자의 선택, `{ id, label }` 그리고 `{ id, name } \| null`. 읽기 전용: 항목이 호스트나 프로젝트를 전환할 수 없습니다.                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `isolation`, `setIsolation` | `"local"` or `"worktree"`. **기존 작업 트리** 읽기 `"local"`, 작업공간은 작업트리 디렉토리에 있는 로컬 작업공간이므로 `setIsolation` 그것을 떠난다. 작업 트리를 읽을 수 없는 프로젝트 `"local"`, 그리고 `setIsolation("worktree")` 거부합니다.                                                                                                                                                                                                                                                                         |
| `baseRef`, `setBaseRef`     | 새로운 작업 트리는 다음에서 시작됩니다. `{ type: "branch", name }`, `{ type: "change-request", number }`, or `null` 기본값이 알려질 때까지. 지점의 `name` 다음과 같은 정확한 참조 생성 용도입니다. `refs/remotes/origin/main`, so `setBaseRef(newWorkspace.baseRef)` 아무것도 변하지 않습니다. `setBaseRef` 베이스 선택기가 제공하는 모든 참조 또는 Paseo가 다른 곳에서와 마찬가지로 해결하는 기본 분기 이름을 사용합니다. 새 작업 트리가 분기되고 분기 목록이 분기 꺼짐으로 전환됩니다. 프로젝트가 선택되지 않으면 거부됩니다. |
| `branch`, `setBranch`       | 새 작업 트리가 생성되는 분기의 이름입니다. `null` Paseo가 하나를 선택하게 해주세요. 이는 격리가 로컬이거나 기본이 변경 요청인 동안 유지되며 기본 기본 또는 선택한 분기에서 하나를 잘라내는 작업 트리의 새 분기 이름을 지정합니다. 기존 분기 또는 변경 요청을 체크아웃하는 작업 트리에는 적용되지 않습니다.                                                                                                                                                                                      |
| `metadata`, `setMetadata`   | 생성된 작업공간 [메타데이터](#metadata), 첫 번째 에이전트가 아닙니다. 최상위 키가 대체됩니다. `null` 키를 제거합니다. "메타데이터를 사용하도록 호스트 업데이트"를 사용하여 메타데이터를 지원하지 않는 호스트를 거부합니다.                                                                                                                                                                                                                                                                                                                          |

명령은 다음을 따릅니다. [작곡가 항목](#composer-items) 규칙: 각각은 화면 상태에 따라 작동합니다.
실행될 때, 그래서 `await newWorkspace.setBranch(name)` 이어서 `newWorkspace.setMetadata(patch)`
두 가지를 모두 변경하고 변경 사항이 적용되면 해당 약속이 해결됩니다. 명령은 마운트 효과를 포함하여 구성 요소의 첫 번째 효과에서 작동합니다. 페이로드는 JSON 값입니다.
항목은 하나의 호스트에서 하나의 프로젝트에 대해 마운트됩니다. 사용자가 둘 중 하나를 변경하면 Paseo는 이를 다시 마운트하고 지웁니다. `branch` 그리고 `metadata`, 그래서 상태와 `Combobox` 이전 프로젝트의 결과는 이어지지 않습니다. 마운트 효과에 설정된 항목이 새 프로젝트에 다시 설정됩니다. 사용자가 전환으로 인해 포기한 조회 종료와 같이 해당 프로젝트 또는 호스트가 떠난 후에 호출되는 명령은 "새 작업 공간 화면이 다른 프로젝트 또는 호스트로 이동되었습니다. 이 항목은 이전 항목에 속합니다."라는 메시지와 함께 거부됩니다. 아무것도 바꾸지 않습니다. 새 프로젝트에 탑재된 항목은 영향을 받지 않습니다.
`host`, `project`, `baseRef` 그리고 `metadata` 냉동되어 있습니다. 화면이 작업 공간을 생성하는 동안 잠겨 있습니다. 필드가 렌더링됩니다.
비활성화되고 모든 명령은 "작업 공간이 열려 있는 동안 새 작업 공간 화면이 잠겨 있습니다"라는 메시지와 함께 거부됩니다.
생성되고 있어요." Promise를 반환하는 콜백은 해결될 때까지 컨트롤을 비활성화 상태로 유지하며
거부는 오류 알림으로 사용자에게 전달됩니다.

`Combobox` 코드에서 결과를 가져온 검색 가능한 목록이 있는 필드입니다.

| 소품       | 의미                                                                                                                                                                               |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `value`    | `{ id, label, description? } \| null`, 필드에 표시되는 내용. 검색 결과에 포함될 필요는 없으므로 이전에 선택한 항목을 표시할 수 있습니다.                                           |
| `search`   | `({ query }) => Promise<Item[]>`. 다음과 같이 호출됨 `""` 사용자가 입력하면 목록이 열리고 다시 디바운싱됩니다. 각각 `Item` is `{ id, label, description? }` 그리고 추가하는 모든 필드. |
| `onSelect` | `({ item }) => void \| Promise<void>`. `item` 대상이다 `search` 돌아왔다.                                                                                                        |

Paseo는 검색이 실행되는 동안 "검색 중..."을 표시하고, 검색이 실행되면 오류 메시지와 함께 "검색 실패"를 표시합니다.
거부하고 결과가 없으면 빈 상태입니다. 새로운 검색이 실행되는 동안 이전 결과를 유지합니다.
새로운 검색이 대체된 검색을 무시하므로 `search` 자체적으로 취소할 필요가 없습니다.
`Combobox` 같은 것을 취한다 `title`, `icon` 그리고 `disabled` 다른 컨트롤과 마찬가지로 행으로 그립니다.
작곡가의 오버플로 시트에도 목록이 있습니다.

는 [새로운 작업공간 문제 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/new-workspace-issues)
데몬 핸들러에서 수정된 문제 목록을 검색하고 선택 항목에서 분기 및 메타데이터를 설정합니다.

## 작곡가 알약

작곡가 위의 트랙은 작업 및 하위 에이전트와 함께 알약을 표시하고 알약이 있는지 여부에 관계없이 공간을 유지하므로 알약을 추가하거나 제거해도 기록이 이동되지 않습니다.

### 선언적 작곡가 약 {#declarative-composer-pills}

`client.addComposerPillItem({ id, title, Component })` 마운트 `Component` 플러그인 호스트에 표시되는 각 에이전트 탭에 대해 정리 기능을 반환합니다. 사전에 에이전트별로 등록하지 않고 반응형 플러그인 상태 또는 에이전트별 쿼리에서 알약이 파생되는 경우 이를 사용합니다.

`Component` 수신 `PluginComposerPillItemProps`:

| 필드                     | 의미                                                                                           |
| ------------------------- | ------------------------------------------------------------------------------------------------- |
| `theme`, `host`, `layout` | As in `PluginScreenProps`.                                                                        |
| `workspaceId`, `agentId`  | 탭의 작업 영역 및 에이전트 ID입니다.                                                                |
| `navigation`              | `PluginScreenProps`에서와 같습니다. 대상을 열면 알약의 팝오버가 닫힙니다. 이전 앱은 아무것도 통과하지 못합니다.      |
| `openScreen(input)`       | 이 플러그인의 화면 중 하나를 엽니다. `{ screenId, params? }`. 알 수 없는 화면 ID가 발생합니다.            |
| `openPopover(Content)`    | 열림 `Content` 넓은 레이아웃에서는 압축 알약 위에 고정되고 컴팩트에서는 하단 시트로 고정됩니다. |

`Content`는 `PluginComposerPillPopoverProps`: `PluginPopoverProps`(`theme`, `host`, `layout`, `navigation`, `close()` 및 `openScreen(input)`)와 알약의 `workspaceId` 및 `agentId`를 수신합니다. `ComponentType<PluginPopoverProps>` 유형의 구성요소는 여전히 작동합니다. ID를 읽으려면 `PluginComposerPillPopoverProps`를 입력하세요. 이전 앱은 두 ID를 모두 전달하지 않으므로 둘 다 `undefined`입니다. 이를 읽는 플러그인을 게시하기 전에 매니페스트에 있는 경우 앱 최소값을 `>=0.20.0`: `requirements.app`로 높이고, 그렇지 않은 경우 `requirements.paseo`로 ​​높이세요([요구 사항](#requirements) 참조). 화면, 에이전트, 작업 영역 또는 브라우저를 열면 팝오버가 닫힙니다. 모든 플러그인 팝오버와 마찬가지로 `Content`는 호스트 스크롤 래퍼나 외부 패딩이 없는 원시 경계 캔버스를 받습니다. 자체 패딩을 제공하고 스크롤 가능한 본문에 `@getpaseo/plugin/client/ui`의 `ScrollView`를 사용하므로 동일한 레이아웃이 데스크톱 팝오버와 모바일 하단 시트에서 작동합니다.

렌더링 `ComposerPill` 에서 `@getpaseo/plugin/client/ui`, 또는 반환 `null` 표시할 내용이 없을 때(복귀) `null` 트랙에 간격이 남지 않습니다.) 던지는 아이템은 아무것도 렌더링하지 않습니다. 나머지 트랙은 계속 작동합니다.

| 소품       | 의미                                                                                                                                                       |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `icon`     | 필수입니다. 모두 [아이콘](#icons) 알약의 문자 모양 크기로 그려지는 형태입니다.                                                                                            |
| `label`    | 필수입니다. 알약 안에 표시된 텍스트를 표시합니다.                                                                                                                 |
| `title`    | 선택사항. 도구 설명 및 접근 가능한 라벨 기본값은 `label`.                                                                                                  |
| `disabled` | 선택사항. 다음과 같은 경우 프레스 방지 `true`.                                                                                                                       |
| `onPress`  | 필수입니다. `() => void \| Promise<void>`. 반환된 약속이 보류 중인 동안 알약은 스피너를 표시하고 반복 누르기를 차단합니다. 거절은 건배로 표시됩니다. |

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

### 명령형 작곡가 약 {#imperative-composer-pills}

`client.addComposerPill({ id, workspaceId, agentId, button })` 을 사용합니다 [버튼 설명자](#button-descriptor)
그리고 반환 `{ update, remove }`. 작업 및 작업과 함께 한 에이전트의 작곡가 트랙을 대상으로 합니다.
하위 에이전트. Composer 알약에는 항상 아이콘이 표시되며 `label` (or `title` 언제 `label` 생략합니다.)
메뉴와 팝오버는 표면이 레이아웃 위에 열리기 때문에 모든 레이아웃에 위쪽 방향 갈매기를 추가합니다.
알약; 작업에는 아무것도 표시되지 않으므로 탭하여 실행되는 알약은 무언가를 여는 알약과 다르게 읽혀집니다.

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

알약 `onPress` 인수를 받지 않습니다. 다음을 통해 에이전트의 작곡가에게 연락하세요.
[`client.composers`](#reach-a-composer-by-reference):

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

에이전트 디렉터리를 따르는 알약의 경우 명시적인 [소유 목록 구독](/docs/sdk/providers-and-events#follow-one-agents-status).
는 [로컬 플러그인 예](https://github.com/getpaseo/paseo/blob/main/plugin-examples/local-plugin/client/main.tsx)
각 스냅샷의 등록을 교체하고 보류 중인 부트스트랩을 포함하여 항목 정리 중에 관찰을 중단합니다.

## 버튼 설명자

이 계약은 다음에서 수출됩니다. `@getpaseo/plugin/client`.

| 필드      | 필수 | 의미                                                                 |
| ---------- | -------- | ----------------------------------------------------------------------- |
| `title`    | 예      | 비어 있지 않은 액세스 가능한 레이블, 도구 설명 및 시트 제목입니다.                   |
| `icon`     | 예      | 루시드 이름, `{ svg }`, or `ComponentType<PluginButtonIconProps>`.      |
| `label`    | No       | 비어 있지 않은 표시 텍스트입니다. 게재위치의 기본값을 사용하려면 생략하세요.            |
| `visible`  | No       | 기본값은 `true`. False는 트리거와 해당 레이아웃 공간을 제거합니다.     |
| `disabled` | No       | 기본값은 `false`. 버튼을 계속 표시하고 상호 작용을 방지합니다. |
| `behavior` | 예      | 아래 세 가지 모양 중 하나입니다.                                          |

```tsx
type PluginButtonBehavior =
  | { kind: "action"; onPress(): void | Promise<void> }
  | { kind: "menu"; items: readonly PluginButtonMenuEntry[] }
  | { kind: "popover"; Content: React.ComponentType<PluginButtonContentProps> };
```

작업이 클라이언트에서 실행됩니다. Paseo는 약속이 확정될 때까지 버튼을 사용 중으로 표시하고 차단을 반복합니다.
누르면 건배에 실패가 표시됩니다. 실패한 작업을 다시 시도할 수 있습니다. 클라이언트의 것을 사용하십시오 `paseo` 에 대한
일반적인 운영과 `rpc` 플러그인별 백엔드 작업용.

메뉴와 팝오버는 넓은 레이아웃에서 고정된 표면을 열고 컴팩트 레이아웃에서 하단 시트를 엽니다.
전체 방아쇠가 표면을 엽니다. 분할 버튼 동작이 없습니다.

### 메뉴 항목

메뉴에는 항목과 구분 기호가 포함되어 있습니다. 항목 ID는 비어 있지 않은 잘린 문자열(예: `"D42"` 또는 UUID)이며 해당 메뉴 내에서 고유해야 합니다.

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

항목이 필요합니다 `kind: "item"`, `id`, `title`, 그리고 `behavior`. 선택 사항 `icon`, `visible`, 그리고
`disabled` 버튼 규칙을 따르세요. 구분 기호에는 다음만 포함됩니다. `kind: "separator"` 그리고 `id`.
Paseo는 숨겨진 항목을 필터링한 후 선행, 후행 및 연속 구분 기호를 제거합니다.

항목은 세 가지 동작을 모두 사용할 수 있습니다. 중첩된 메뉴는 넓은 레이아웃과 뒷면이 있는 페이지에서 플라이아웃을 엽니다.
동일한 컴팩트 시트 내에서 탐색할 수 있습니다. 선택 시 사용자 정의 콘텐츠 페이지가 열리고 마우스를 가리키지 않습니다.
작업을 선택하면 메뉴가 닫힙니다. 다른 페이지를 열면 계속 열려 있습니다.

### 맞춤 아이콘 및 팝오버 콘텐츠

`PluginButtonIconProps` 포함 `theme`, `host`, `layout`, `size`, `color`및 대상 컨텍스트입니다.
제공된 크기 내에서 React Native 아이콘 또는 표시기를 렌더링합니다. Paseo는 아이콘 슬롯을 제한하고
모든 포인터 상호 작용을 소유합니다. 아이콘 구성 요소는 플러그인 후크를 사용할 수 있습니다.

`PluginButtonContentProps`에는 `theme`, `host`, `layout`, `navigation`, 대상 컨텍스트가 포함됩니다.
그리고 `close()`. `navigation`를 통해 대상을 열면 팝오버가 닫힙니다. 이전 앱은 통과하지 못했습니다.
`navigation`이므로 해당 작업이 없을 때 필요한 작업을 숨깁니다.
Paseo는 앵커링, 경계(`minWidth: 280`, `maxWidth: 420`, `maxHeight: 440` 데스크탑에서; 최대 80%
컴팩트 레이아웃에서 하단 안전 영역 여유 공간이 있는 시트 높이), 시트 프리젠테이션 및 손
구성 요소는 호스트 스크롤 래퍼나 외부 패딩이 없는 원시 경계 캔버스입니다. 나만의 것을 공급하세요
패딩하고 스크롤 가능한 몸체를 감싸십시오. `<ScrollView>` or `<FlatList>` 에서 `@getpaseo/plugin/client/ui`
(`Header` + `<ScrollView style={{ flex: 1 }}>` + `Footer` 내부 `<View style={{ flex: 1, minHeight: 0 }}>`)
따라서 하나의 레이아웃은 데스크톱 팝오버와 모바일 하단 시트에서 동일하게 작동합니다. 콘텐츠를 사용할 수 있습니다
`usePaseo`, `useRpc`, `useWorkspace`, `useAgent`, 설치의 React 쿼리 캐시.

대상 컨텍스트는 다음 중 하나입니다.

```ts
{ context: "workspace", workspaceId: string } // Header button
{ context: "agent", workspaceId: string, agentId: string } // Composer pill
```

### 업데이트 및 수명 주기

각 등록은 하나의 플러그인 설치, 배치, 작업 공간 및 (알약의 경우) 에이전트에 속합니다.
`id` 해당 대상 내에서 플러그인 로컬이며 소문자, 숫자 및 하이픈을 사용합니다.
편지로. 동일한 ID가 다른 타겟이나 게재위치에 사용될 수 있습니다. 중복등록
같은 대상이 던져집니다.

`update(patch: Partial<PluginButton>)` 설명자를 제자리에 변경하여 ID를 유지하고
주문. 변경할 때 `behavior`, 완전히 새로운 동작 개체를 제공합니다. 잘못된 업데이트가 발생합니다.
기존 버튼을 변경하지 않고. 자신의 모델이나 클라이언트 API를 구독하고 호출하세요.
`update` 반응적 변경 사항을 게시합니다. 원래 설명자를 변경해도 UI는 업데이트되지 않습니다.

버튼을 숨기거나 비활성화하면 해당 표면이 닫힙니다. 동작을 업데이트하면 표면도 닫힙니다.
이미 열려 있는 팝오버가 업데이트되는 경우는 제외 `kind: "popover"` 그리고 같은 `Content`
구성요소 참조. 숨기면 등록이 유지되므로 다시 표시하면 위치가 복원됩니다.
이미 진행 중인 작업은 취소되지 않습니다.

`remove()` 멱등성이다. 제거 후 업데이트는 아무 작업도 수행하지 않습니다. Paseo는 다음과 같은 경우 뛰어난 버튼을 제거합니다.
플러그인 설치가 삭제되었습니다(참조: [호스트 및 수명주기](#hosts-and-lifecycle)). 클라이언트 항목에서 정리를 반환합니다.
구독, 타이머 및 기타 리소스.

## Paseo SDK 사용

사용 `usePaseo()` 표면에서의 일반적인 Paseo 작업용. 선택한 호스트의 기존 연결을 빌려옵니다. 다른 클라이언트를 생성하지 마십시오.

`usePaseo()` 귀하의 플러그인은 Paseo 클라이언트 중 하나입니다. `client.paseo` 귀하의 설정은 다음과 같습니다.
모든 표면. 정리할 때 구독한 내용을 공개하세요. 플러그인이 비활성화되거나 다시 로드될 때,
제거되거나 호스트가 사라지면 Paseo는 클라이언트를 폐기하고 아직 열려 있는 모든 구독을 종료합니다.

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

반환된 API에는 프로젝트, 작업공간, 에이전트, 터미널, 공급자 및 데몬 구성이 포함됩니다. 참조 [SDK API 참조](/docs/reference/sdk) 그 방법 때문에. Paseo가 연결을 소유하기 때문에 연결 수명 주기 방법은 의도적으로 없습니다.

분류자나 요약기와 같이 사용자가 볼 수 없는 도우미를 실행하려면 도우미를 [백그라운드 에이전트](/docs/sdk/agents-and-workspaces#run-a-helper-as-a-background-agent) 기존 작업공간에서.

진행 중인 차례를 중단하지 않고 에이전트를 깨우거나 메시지를 보내려면 전화하세요. `paseo.agents.ref(agentId).send(message, { activeTurnBehavior: "queue" })`. 없이 `activeTurnBehavior`, 플러그인과 같은 에이전트가 아닌 호출자는 기본적으로 `"interrupt"`. 비에이전트 대기열을 지원하지 않는 이전 호스트는 거부합니다. `{ activeTurnBehavior: "queue" }` 에이전트가 유휴 상태인 경우에도 업데이트 호스트 오류가 발생합니다.

### 호스트를 검색하고 다른 호스트를 타겟팅합니다.

사용 `useHosts()` 구성된 호스트를 표시하고 `getPaseoClient(serverId)` 액션 콜백에서
그 중 하나에서 SDK 작업을 실행하려면 다음을 수행하세요.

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

`useHosts(): readonly PluginHostSummary[]` 오프라인 호스트가 포함되며 호스트가 업데이트될 때 업데이트됩니다.
라벨이나 상태가 변경됩니다.

| 요약 필드 | 유형 또는 값                                               | 의미                                                      |
| ------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `serverId`    | `string`                                                     | 전달할 아이디 `getPaseoClient`.                              |
| `label`       | `string`                                                     | 호스트의 표시 이름입니다.                                         |
| `status`      | `"idle"`, `"connecting"`, `"online"`, `"offline"`, `"error"` | 현재 앱 연결 상태입니다. SDK 호출에는 다음이 필요합니다. `"online"`. |

`getPaseoClient(serverId: string): PaseoApi` 호스트의 인증된 앱 연결을 빌려옵니다.
클라이언트 항목 코드나 콜백에서 호출하세요. 소켓을 열지 않으며 플러그인이 필요하지 않습니다.
대상 데몬에서. 현재 연결을 사용하기 위한 작업 수행 시 API를 획득합니다.

| 사건이나 조건                                                                       | 결과 및 호출자 작업                                                                                                                                        |
| ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 알 수 없는 호스트 ID                                                                          | 던지기 `Unknown Paseo host: <id>`; 절대로 다른 호스트로 넘어가지 않습니다.                                                                                         |
| 호스트가 온라인이 아닙니다                                                                       | 던지기 `Paseo host is disconnected: <id>`, 보유된 API를 통한 호출을 포함합니다. 온라인 상태에서 다시 시도하세요.                                                           |
| 동일한 연결이 다시 연결됩니다.                                                               | 보유된 API는 다시 연결한 후에도 계속 사용할 수 있습니다. 관찰은 자동으로 재개됩니다.                                                                              |
| 자동 장애 조치를 포함하여 연결 설정이 변경되거나 앱이 연결을 전환합니다. | 이전 API가 출시되었습니다. 전화 `getPaseoClient(serverId)` 다시 구독을 다시 생성하세요.                                                                      |
| 호스트가 제거되었습니다.                                                                          | API가 출시되었습니다. 삭제된 ID를 알 수 없습니다.                                                                                                                 |
| `client.dispose()`                                                                       | 해당 API와 해당 관찰 내용을 릴리스합니다. 이후 getter 호출은 앱 연결을 통해 새로운 API를 반환합니다. 이전 API를 다시 폐기하면 새 API를 사용할 수 있게 됩니다. |
| 원래 플러그인 언로드                                                               | 다른 호스트를 대상으로 하는 API를 포함하여 빌린 API 및 관찰이 모두 해제됩니다. 고정된 핸들은 설치 기간보다 오래 지속될 수 없습니다.                   |
| 표면 호스트 선택 변경                                                           | `usePaseo()` 선택한 호스트를 따릅니다. 명시적으로 획득한 API는 원래 대상을 유지합니다.                                                                   |

일반 SDK API를 통해 개별 구독을 릴리스할 수도 있습니다.

플러그인은 신뢰할 수 있는 앱 코드입니다. 교차 호스트 액세스는 의도적인 것입니다. 요약에 연관성이 없습니다.
URL 또는 자격 증명 및 빌린 API는 연결 수명 주기 제어를 제공하지 않습니다. 참조
[호스트 에이전트 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/hosts).

## 플러그인별 백엔드 동작 추가

일반적인 Paseo 작업이 아닌 작업(공급업체 API 읽기, 데몬 로컬 리소스 액세스 또는 클라이언트에서 자격 증명 유지)에만 플러그인 RPC를 사용하세요.

Zod와 하나의 계약을 정의하고, 하위 프로세스에서 처리하고, 표면에서 호출합니다.

`shared/greeting.ts`:

```ts
import { defineRpc } from "@getpaseo/plugin";
import { z } from "zod";

export const greeting = defineRpc({
  name: "greeting.create",
  permissions: ["workspace.read"],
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

입력은 플러그인 프로세스에서 한 번 구문 분석됩니다. 출력은 클라이언트에서 한 번 구문 분석됩니다. 클라이언트에서 스키마 입력을 보내고 핸들러에서 출력 스키마 입력을 반환합니다. 스키마 변환은 수신 측에서 실행됩니다. RPC 이름은 소문자로 시작하며 소문자, 숫자, 점, 하이픈 또는 밑줄을 포함합니다. `useRpc()` 형식화된 비동기 함수를 반환합니다. 요청 상태, 캐싱 및 변형에는 TanStack 쿼리를 사용하세요.

`defineRpc`와 `defineSubscription`은 선택적인 `permissions` 필드(`DaemonPermission | readonly DaemonPermission[]`)를 받습니다. 목록에 있는 권한 중 하나만 보유해도 접근할 수 있습니다. `permissions`를 생략하면 기본값은 `["daemon.manage"]`(소유자 전용)입니다. 공동 작업자도 플러그인 UI(`daemon.read`만 필요)는 볼 수 있지만, 그 사용자가 보유한 권한(예: `["workspace.read"]` 또는 `["workspace.write"]`)을 선언하지 않으면 모든 RPC 또는 구독 요청이 거부됩니다.

RPC 또는 구독 처리기 내부에서 `context` 운반하다 `{ paseo, account, origin }`:

- `context.paseo`는 호출자의 실시간 권한과 세션 권한 상한의 교집합으로 실행되며 호출자의 계정으로 기록합니다. 구독 중에도 권한 변경과 취소가 즉시 반영됩니다. RPC가 반환되거나 구독이 해제될 때까지만 유효하며 그 이후 이를 호출하거나 이로부터 얻은 핸들을 호출하면 `Caller-scoped context.paseo cannot be used after its handler returned` 오류가 발생합니다.
- `context.account` 소명이다 `PluginAccount` (`{ id, service, label, permissions, metadata }`).
- `context.origin` 은 `PluginCallOrigin` (`{ sessionId?, agentId?, scheduleId?, transport? }`).

호출자가 시작한 작업에는 `context.paseo`를 사용하세요. `PluginServerContext`의 `server.paseo`는 백그라운드 타이머, 웹훅 또는 명시적으로 높은 권한이 필요한 작업용으로 사용하세요. 소유자 권한을 가진 플러그인 자체의 `plugin:<id>` 서비스 계정(`service: true`)으로 실행되며 채팅 메시지에 사람의 계정을 기록하지 않습니다.

백엔드 코드는 플러그인 디렉터리에 설치된 Node API 및 종속성을 사용할 수 있습니다. 따라가다 [SDK 이벤트 계약](/docs/sdk/providers-and-events) 정리 및 타임라인 교체를 위해.

## 데몬 {#subscriptions}에서 이벤트 스트리밍

구독은 한 클라이언트가 수신 대기하고 해당 클라이언트가 입력한 내용을 보내는 동안 데몬 핸들러를 실행합니다.
이벤트. 감시자, 꼬리 및 라이브 미디어에 사용하십시오. 단일 답변을 얻으려면 플러그인 RPC를 사용하세요.

계약을 정의하세요. `shared/`:

```ts
// shared/diff.ts
import { defineSubscription } from "@getpaseo/plugin";
import { z } from "zod";

export const diffWatch = defineSubscription({
  name: "diff.watch",
  permissions: ["workspace.read"],
  input: z.object({ cwd: z.string(), from: z.string() }),
  event: z.object({ type: z.literal("changes"), files: z.array(z.string()) }),
});
```

처리하세요 `index.server.ts`. 핸들러는 수신 `push` 그리고 중단 `signal` 옆에 `paseo`, 정리 함수를 반환할 수 있습니다.

```ts
server.handle(diffWatch, ({ cwd, from }, { push }) => {
  const watcher = watchChanges(cwd, from, (files) => void push({ type: "changes", files }));
  return () => watcher.close();
});
```

다음을 사용하여 표면에서 구독 `useSubscription(contract, input, onEvent)`:

```tsx
const [files, setFiles] = useState<string[]>([]);
const subscription = useSubscription(diffWatch, { cwd, from: "HEAD" }, (event) => {
  setFiles(event.files);
});
if (subscription.status === "error") return <Text>{subscription.error.message}</Text>;
```

외부 반응, `client.subscribe` 동일한 인수와 옵션을 취하고 제거기를 반환합니다.

```ts
const stop = client.subscribe(diffWatch, { cwd, from: "HEAD" }, onChanges, { signal });
await stop.ready; // the daemon accepted the subscription
stop(); // or await stop.release()
```

RPC와 구독은 하나의 네임스페이스를 공유합니다. 둘 다에 동일한 이름을 등록하면 플러그인이 실패합니다.
로드.

### 핸들러 수명

| 핸들러는...                                        | 결과                                                                                                                                                            |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 동기식으로 던지거나 입력이 유효하지 않습니다.         | 오류로 인해 구독 호출이 실패합니다. 이벤트가 전송되지 않습니다.                                                                                                      |
| 아무것도 반환하지 않음                                       | 구독은 클라이언트가 해제할 때까지 열려 있습니다.                                                                                                         |
| 정리 함수를 반환합니다.                            | 구독은 다음까지 유지됩니다. `signal` 중단한 다음 정리를 한 번 실행합니다.                                                                                    |
| 정리 함수로 해결되는 약속을 반환합니다. | 구독은 다음까지 유지됩니다. `signal` 중단한 다음 정리를 한 번 실행합니다. 만약에 `signal` 설치가 실행되는 동안 이미 중단된 경우 정리가 즉시 실행됩니다. |
| 다음으로 해결되는 약속을 반환합니다. `undefined`        | 구독이 종료됩니다.                                                                                                                                          |
| 거부하는 약속을 반환합니다.                        | 오류와 함께 구독이 종료됩니다.                                                                                                                           |

An `async` 핸들러가 돌아옴 `undefined` 해결 시 구독을 닫으므로 비동기 설정을 수행하고 열린 상태를 유지해야 하는 핸들러는 대신 정리 기능을 반환해야 합니다. `undefined`. 정리는 최대 한 번 실행되며 정리로 인해 발생하거나 거부된 오류는 플러그인 프로세스를 중단시키지 않고 기록됩니다.

`signal` 클라이언트가 구독을 해제하고, 후크를 마운트 해제하고, 입력을 변경하면 중단됩니다.
연결이 끊어지거나 플러그인이 중지됩니다. 중단 후 푸시가 삭제됩니다. `push` 이벤트의 유효성을 검사합니다.
계약에 반하여 이벤트가 플러그인 프로세스를 벗어나면 해결됩니다. 루프에서 기다리세요
생산자의 속도를 조절합니다.

각 구독자는 자체 핸들러를 실행합니다. Paseo는 클라이언트 간에 하나의 핸들러를 공유하지 않으며
누락된 이벤트를 재생하지 않음: 다시 연결하거나 플러그인을 다시 로드한 후 마운트된 표면을 다시 구독하고
핸들러는 처음부터 시작됩니다. 공유
여러 가입자가 필요할 때 플러그인 내부의 값비싼 감시자가 필요합니다.

`useSubscription` 에 공용체를 반환합니다. `status`:

| 상태       | 의미                                                                                        |
| ------------ | ---------------------------------------------------------------------------------------------- |
| `connecting` | 보냄; 데몬이 아직 이를 수락하지 않았습니다.                                                      |
| `live`       | 핸들러가 실행 중입니다. 이벤트는 다음을 통해 도착합니다. `onEvent`.                                       |
| `closed`     | 핸들러가 완료되었습니다.                                                                          |
| `error`      | 구독이 실패했거나, 핸들러가 실패했거나, 이벤트로 인해 계약이 실패했거나, 플러그인이 중지되었습니다. |

후크는 다음과 같은 경우에 다시 구독합니다. `input` 얕은 평등에 의한 변화. `onEvent` 항상 최신이야
렌더링의 콜백이므로 인라인 함수가 다시 구독되지 않습니다. `client.subscribe` 걸립니다
`{ signal, onClosed }`; `onClosed` 수신 `{ error? }`.

### 바이트

최상위 수준 `Uint8Array` JSON이나 base64 없이 바이너리로 연결됩니다. 다른 모든 것은
JSON. 규칙은 구독 이벤트, RPC 출력 및 RPC 입력에 적용됩니다. 노드 `Buffer` is a
`Uint8Array`.

```ts
export const thumbnail = defineRpc({
  name: "thumbnail.render",
  permissions: ["workspace.read"],
  input: z.object({ path: z.string(), width: z.number() }),
  output: z.instanceof(Uint8Array),
});

// index.server.ts
server.handle(thumbnail, ({ path, width }) => renderPng(path, width));

// client
const renderThumbnail = useRpc(thumbnail);
const png = await renderThumbnail({ path, width }); // Uint8Array
```

다음을 사용하여 바이트를 선언합니다. `z.instanceof(Uint8Array)`. 이벤트는 푸시당 바이트 또는 JSON일 수 있습니다.
연합과 지점 `event instanceof Uint8Array`. A `Uint8Array` 객체에 중첩되지 않음
규칙의 이름을 지정하는 오류가 있는 전송 측의 유효성 검사 바이트를 자신의 것으로 보냅니다.
이벤트 또는 RPC 값과 메타데이터를 별도의 JSON 이벤트로 저장합니다.

하나의 이벤트 또는 RPC 값은 최대 100MiB에서 65KiB를 뺀 프레임을 전달합니다. 큰 페이로드를 밀어 넣습니다.
수백 KiB의 덩어리; 각각 `push` 이전 플러그인이 플러그인 프로세스를 떠날 때까지 기다립니다.
휴대폰에서 업로드하는 경우 제한이 낮습니다. 한 번의 전송이 초과되면 Android에서 연결을 닫습니다.
16MiB이므로 더 큰 업로드를 여러 RPC로 분할합니다.

### 하나의 구독으로 여러 스트리밍

멀티플렉싱 스트림을 위해 각 페이로드 앞에 헤더 바이트를 넣습니다. 레이아웃 유지 `shared/`, so
핸들러와 함수라는 표면 호출:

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
  permissions: ["workspace.read"],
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

한 구독의 이벤트는 JSON과 바이너리 모두 푸시 순서로 도착합니다.
`plugin-examples/media-stream` 이런 방식으로 비디오와 오디오를 스트리밍하고 프레임을 다시 업로드합니다.
RPC `Uint8Array` 입력; `plugin-examples/diff-watch` 일하는 나무를 지켜본다.

### 이전 호스트

구독 및 바이너리 RPC 값에는 이를 알리는 호스트가 필요합니다. 이전 호스트를 상대로,
`useSubscription` 보고서 `error` 호스트 업데이트를 요청하고, `client.subscribe` 거부하다 `ready`
동일한 메시지와 RPC `Uint8Array` 입력 또는 출력이 실패합니다. 플러그인을 올려보세요
`requirements.paseo` 구독을 제공하는 릴리스에.

## 디버그 백엔드 출력

백엔드 기여는 일반 노드 로깅을 통해 stdout 및 stderr에 쓸 수 있습니다.

```ts
console.log("Refreshing issues");
console.error("Issue refresh failed", error);
```

Paseo가 추가합니다 `[paseo]` 플러그인이 로드를 시작하고, 준비되고, 중지되기 시작하고,
중지되었습니다. 발생한 오류를 포함하여 컴파일 및 로드 오류를 stderr 항목으로 기록합니다.
플러그인 하위 프로세스가 시작되기 전에. Paseo는 초기화 중에 방출된 출력, RPC도 캡처합니다.
처리기, 정리 및 프로세스 실패. 프로토콜 트래픽은 별도의 채널을 사용하므로 `console.log()`
플러그인 RPC를 손상시킬 수 없습니다.

플러그인의 **설정 → 플러그인 → 로그**를 열거나 데몬에서 동일한 최근 테일을 검사하세요.
CLI:

```bash
paseo plugin logs my-plugin
paseo plugin logs my-plugin --json
paseo --host <url> plugin logs my-plugin
```

이 명령은 실시간 출력을 따르지 않고 스냅샷을 반환합니다. 설정 보기 새로 고침 또는 실행
새로운 항목에 대해 다시 명령을 실행합니다. 각 항목에는 타임스탬프, stdout 또는 stderr 스트림이 포함됩니다.
순서, 메시지.

Paseo는 메모리에 플러그인당 최대 500개의 항목과 256KiB를 유지합니다. 개별 라인은 다음으로 제한됩니다.
16KiB. 다시 로드, 비활성화, 컴파일 실패, 초기화 실패 및 프로세스 실패는
꼬리. 플러그인을 제거하면 플러그인이 지워지고 데몬을 다시 시작하면 새로운 테일이 시작됩니다. 구조화된 복사본은 다음과 같습니다.
다음 위치의 데몬 로그에도 기록됩니다. `$PASEO_HOME/daemon.log`.

데몬측 출력만 캡처됩니다. 클라이언트 표면의 로그는 앱 런타임에 남아 있습니다. 로그하지 않음
자격 증명, 액세스 토큰 또는 기타 비밀: 연결된 사용자는 보관된 꼬리를 읽을 수 있으며
데몬 로그가 이를 유지합니다.

## 작성기 첨부 소스 추가

첨부 파일 소스는 외부 리소스를 검색하고 에이전트 프롬프트에 대한 안정적인 텍스트 스냅샷을 반환합니다. 백엔드 처리기에서 자격 증명과 공급업체 호출을 유지합니다.

`shared/issues.ts`:

```ts
import { defineAttachmentSource, defineRpc } from "@getpaseo/plugin";
import { z } from "zod";

export const searchIssues = defineRpc({
  name: "issues.search",
  permissions: ["workspace.read"],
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

Paseo는 작성기 메뉴, 검색 선택기, 선택한 알약, 초안 상태 및 제출물을 소유합니다. 는 `text` 값은 에이전트에 전송된 전체 스냅샷입니다. `icon` Lucide 이름이거나 `{ svg }`; 참조 [아이콘](#icons).

## 호스트 및 수명주기

플러그인은 데몬별로 설치됩니다. 연결된 여러 호스트에 동일한 기여가 있는 경우 Paseo는 하나의 사이드바 항목을 표시하고 호스트 선택기를 추가합니다. 선택한 호스트는 번들, Paseo API, RPC 전송 및 쿼리 캐시를 제공합니다. 선택한 호스트가 오프라인일 때 통화는 다른 호스트로 전달되지 않습니다.

첨부 소스의 범위는 각 작성기의 호스트로 유지됩니다.

연결이 끊어지면 클라이언트 플러그인 등록, 마운트된 표면, 로컬 상태 및 쿼리 캐시가 유지됩니다. 기존을 통해 다시 연결 `DaemonClient` 개체는 변경되지 않은 설치를 유지하고 해당 설정을 새로 고칩니다. SDK 관찰 스냅샷을 사용하여 다른 데몬 상태를 새로 고칩니다. 변경되지 않은 설치에 대해서는 설치 프로그램이 다시 실행되지 않습니다. 데몬 호출은 여전히 ​​연결에 의존합니다.

현재는 연결 전환(예: 직접에서 릴레이로)이 `DaemonClient` 개체를 삭제하고 클라이언트 플러그인을 다시 설치합니다. 다시 로드, 번들 또는 요구 사항 변경, 비활성화, 플러그인 제거 및 호스트 제거도 영향을 받는 설치를 삭제하고 쿼리 상태를 지웁니다. 평가에 실패한 교체는 해당 기여를 사용할 수 없게 됩니다.

작업 공간 패널 및 Command Center 항목의 범위는 활성 호스트 및 정확한 캐시된 컨텍스트로 유지됩니다. 이미 복원된 패널 탭
일치하는 기여가 반환되거나 사용자가 닫을 때까지 사용할 수 없는 상태로 유지됩니다. 패널 렌더링
오류는 플러그인 오류 경계 내에 있습니다.

실행 중인 설치 또는 준비와 같은 데몬의 다른 플러그인 작업 뒤에 있는 큐를 다시 로드합니다.
명령을 실행하고 플러그인이 다시 실행되거나 실패하면 데몬이 응답합니다. 아무것도 읽지 않습니다.
다시 로드 결과로 플러그인 상태: 다시 로드가 대기열에 있는 동안 `plugin ls`, 설정 및
로그에는 플러그인의 이전 상태가 표시되며 데몬이 플러그인을 중지하고 시작하는 동안 상태 읽기
보고서 `failed` 플러그인은 시작이 완료될 때까지 런타임 카탈로그에 없기 때문입니다.

## 플러그인 소스

이러한 소스 식별자 중 하나를 **설정 → 플러그인**에 붙여넣거나 다음으로 전달하세요.
`paseo plugin install`. `paseo plugin add <source>` 그리고 `paseo plugin install <source>` 별칭입니다.
CLI는 현재 작업 디렉터리의 상대 디렉터리 경로를 확인하고 확장합니다. `~`
로컬 홈 디렉토리에 저장하고 `:plugin/path` 접미사. 와 `--host`, 절대값을 사용하세요
데몬 호스트에 존재하는 경로; 플러그인 파일은 여기에서 읽혀지며 CLI에 의해 업로드되지 않습니다.
설정에 입력된 경로는 데몬의 작업 디렉터리를 기준으로 확인됩니다. `~` 다음으로 확장
데몬의 홈 디렉토리.

| 소스                     | 접수 양식                                                              | 예                                       |
| -------------------------- | -------------------------------------------------------------------------- | --------------------------------------------- |
| 플러그인 레지스트리            | `owner/slug` or `host/owner/slug`                                          | `acme/review`                                 |
| 호스트 디렉토리             | 데몬 호스트의 절대 또는 상대 경로                               | `/srv/paseo/plugins/review`                   |
| GitHub 저장소          | `git:owner/repository` or `github:owner/repository`                        | `github:acme/paseo-review`                    |
| 힘내 저장소             | `git:<URL or SCP source>`; URL 및 SCP 소스의 경우 접두사는 선택 사항입니다. | `git:https://git.example.com/acme/review.git` |
| npm 패키지                | `npm:<name>[@<version, tag, or range>]`; `npm:` 선택 사항입니다                | `npm:@acme/paseo-review@^1.2.0`               |
| 소스 루트 아래 플러그인 | 추가 `:relative/plugin/path` 디렉터리, Git 또는 npm 소스로          | `github:acme/monorepo:plugins/review`         |

Git URL 사용 `https://`, `http://`, `ssh://`, `git://`, or `file://`. SCP 소스 사용
`user@host:path`. `file://` 디렉터리 설치가 아닌 Git 획득을 선택합니다.

npm 이름은 소문자로 범위가 지정되지 않습니다. `name` 또는 범위가 지정됨 `@scope/name`. 각 구성 요소는 다음으로 시작됩니다.
문자 또는 숫자 다음에는 문자, 숫자, `.`, `_`, or `-`. 패키지 이름 뒤에는
선택사항 `@` 정확한 버전, 배포 태그 또는 npm semver 범위를 소개합니다. 생략한다는 의미는
`latest`. 공백이나 비교 연산자가 포함된 셸 인수를 인용하세요. npm 별칭, tarball
URL 및 npm `file:` 사양은 플러그인 소스 식별자가 아닙니다. 디렉토리나 Git을 사용하세요
해당 위치의 소스입니다. 사용 `npm:` 선택기가 모두 포함된 범위가 지정되지 않은 패키지의 접두사
및 하위 디렉토리(`npm:review@1.2.0:nested`); 그것 없이는, `user@host:path` SCP Git 소스입니다.
패키지 레지스트리는 선택한 버전, 태그 또는 범위의 유효성을 검사합니다.

Paseo는 다음 순서로 식별자를 확인합니다.

1. 베어 `owner/slug` 레지스트리 ID입니다. 로컬 디렉토리 소스는 `.` or `..`, 또는 다음으로 시작 `./`, `../`, `.\`, `..\`, `/`, `~`, Windows 드라이브(`C:\` or `C:/`) 또는 UNC(`\\server\share`) 접두사.
2. 그렇지 않으면 인식 `npm:`, `github:`, or `git:` 하위 디렉토리 접미사를 해석하기 전에.
   `git://` Git URL 체계입니다. 명시적인 접두사는 그러한 종류의 획득을 선택합니다.
3. 결승전 인정 `:relative/plugin/path` 접미사에 공백이 없는 경우에만 `.` or `..`
   세그먼트. 고독한 `.` 소스 루트를 선택합니다. 둘 다 `/` 그리고 `\` 별도의 접미사 세그먼트; 사용하다 `/`
   호스트 전반에 걸쳐. SCP 소스의 URL 포트와 구분 기호는 소스의 일부로 유지됩니다. 접미사
   이러한 규칙을 충족하지 않는 것은 식별자의 일부로 유지됩니다.
4. 맨손으로 해결 `owner/slug` 기본 플러그인 레지스트리를 통해 `host/owner/slug` 통해
   해당 레지스트리 호스트. Git URL 및 SCP 소스를 Git으로 확인합니다. `github:` 필요하다
   `owner/repository` 속기; `git:` URL 및 SCP 소스뿐만 아니라 이를 허용합니다.
5. 호스트 레지스트리를 통해 선택적 선택기를 사용하여 나머지 npm 패키지 이름을 확인합니다.
   다른 것은 거부하십시오.

기본 레지스트리는 `https://plugins.paseo.sh`. 찾아보기 [게시된 플러그인](https://paseo.sh/plugins)
그리고 설치 `paseo plugin add owner/slug`. 레지스트리 레코드는 개정판과 플러그인 경로를 소유합니다.
사용 `git:owner/repository` 명시적인 GitHub 속기 또는 전체 Git URL의 경우.
세트 `PASEO_PLUGIN_REGISTRY` 경로 접두사를 포함하여 자체 호스팅 기본 URL을 사용합니다.
개인 레지스트리 자격 증명 사용 `pluginRegistries: { "host": { "authorization": "Bearer token" } }`
데몬 구성에서 이러한 시작 설정을 변경한 후 데몬을 다시 시작하십시오. 자격 증명 만 이동
해당 레지스트리에, 아티팩트 호스트나 리디렉션에는 절대 사용하지 마십시오. 설치된 플러그인은 기록을 유지합니다
기본값이 변경되는 경우 소스 및 레지스트리 URL입니다.

디렉토리 조회는 데몬 호스트에서 발생합니다. 앱은 다음을 사용합니다. `paseo-plugin.json` 신분증; CLI
받아들인다 `--id <runtime-id>` 그것을 무시합니다. 기존 설치 ID는 변경하지 않고 거부됩니다.
활성화된 상태 또는 파일.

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

`--ref` Git에만 적용되며 이 설치에 대한 분기, 태그 또는 커밋을 허용합니다. 그것 없이는,
Paseo는 리모컨의 기본 HEAD를 설치합니다. 설치 선택기는 이후 업데이트를 제한하지 않습니다. 유산
`--path relative/plugin/path` 옵션은 npm을 포함한 하위 디렉터리 접미사와 동일합니다.

### npm 설치 및 게시

**데몬 호스트**에 npm을 사용하여 Node.js를 설치하고 `npm` 데몬에서 사용 가능 `PATH`.
데몬은 레지스트리 선택을 위해 해당 호스트의 npm 사용자/전역 구성 및 환경을 사용합니다.
범위별 레지스트리를 포함한 인증. 클라이언트가 패키지를 다운로드하지 않거나
npm을 실행하세요. 설치된 플러그인을 로드, 활성화 및 다시 로드하는 데는 npm이 필요하지 않습니다.

데몬은 각 후보와 해당 프로덕션 종속성을 격리된 디렉터리에 설치합니다. 그것
완전한 종속성 트리를 유지하고 `package-lock.json` 활성화할 때. 설치된
패키지와 잠금 파일은 현재 버전과 아티팩트 무결성을 제공합니다. 버전, 태그 또는 범위
이 설치에 대해서만 컨텐츠를 선택합니다.

설치된 잠금 파일은 이 설치로 해결된 내용을 기록합니다. npm 플러그인을 제출하는 작성자
런타임 종속성이 있는 경우 [출판 잠금](/docs/plugins/publishing#2-lock-installed-dependencies).
패키지 내용물, 준비 및 제출은 다음을 참조하세요. [플러그인 게시](/docs/plugins/publishing).

다운로드 실패, 종속성 설치, 매니페스트 확인, 준비 명령, 컴파일 또는
활성화하면 후보가 삭제됩니다. 설치된 다른 플러그인은 계속 실행됩니다. npm 플러그인 제거
관리되는 파일을 삭제합니다. 디렉터리 플러그인을 제거하면 소스 디렉터리가 유지됩니다.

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

`ls` 설정에는 소스 ID와 현재 설치된 개정판이 표시됩니다.
원격. ID에는 선택한 하위 디렉터리가 포함되고 설치 선택기는 제외됩니다.

`update <id>` 업데이트를 확인하고 사용 가능한 검토와 함께 현재 및 제안된 개정을 표시합니다.
링크를 클릭하고 승인을 요청합니다. 거부하면 설치된 콘텐츠가 변경되지 않습니다.

- npm은 패키지의 내용을 확인합니다. `latest` 버전. 최신 버전만 제공합니다. 설치된 버전
  최신 스테이보다 최신 버전이 설치되었습니다. 호스트 npm 레지스트리/인증 구성이 해결을 관리합니다.
- Git은 선택된 분기, 태그 또는 커밋에 관계없이 원격의 현재 기본 HEAD를 확인합니다.
  설치 중.
- 디렉토리 플러그인을 건너뜁니다. 디렉토리를 편집하고 사용하십시오 `reload`.

`--check` 명시적인 대상을 포함한 미리보기만 또는 `--yes`. `--yes` 질문을 건너뜁니다.
`--all` 구성된 각 플러그인을 확인하고 독립적인 결과를 보고합니다. 한번의 실패는 멈추지 않는다
다른 사람. 두 플래그 모두 일반적인 npm 다운그레이드를 허용하지 않습니다.

`--version <version|tag|range>` or `--ref <branch|tag|commit>` 일치하는 플러그인 업데이트 하나를 선택합니다.
다른 질문 없이 내용을 적용하고 적용합니다. 명시적인 npm 버전은 이전 버전일 수 있습니다. 다음
일반 업데이트는 최신 항목을 다시 확인합니다. 명시적 대상은 다음과 결합할 수 없습니다. `--all`.
JSON 및 비대화형 일반 업데이트에는 `--yes`.

승인은 검토된 커밋 또는 npm 아티팩트를 정확하게 획득합니다. 사용할 수 없거나 설치되어 있는 경우
검토 중에 플러그인이 변경되면 업데이트가 실패하고 다시 확인하라는 메시지가 표시됩니다. 준비가 실패했거나
활성화하면 이전 설치가 유지됩니다. 수동 앱 업데이트 검토는 아직 제공되지 않습니다.

넣어 `--host <url>` 대상이 CLI의 기본 데몬이 아닌 경우 관리 명령 앞에. `remove`
디렉터리 소스를 삭제하지 않습니다. Git 및 npm 소스에 대한 관리 파일을 삭제합니다. 설치 시간
`--id` 런타임 ID이며 동일한 디렉터리나 저장소를 두 번 이상 설치할 수 있습니다.

> **추가하는 모든 플러그인을 신뢰하세요.** `paseo plugin add` 그리고 `paseo plugin install` "나는 이 코드베이스를 신뢰합니다."라는 뜻입니다. 서버 코드 및 준비 명령은 데몬 호스트에 대한 데몬 사용자의 액세스 권한으로 샌드박스 처리되지 않은 상태로 실행됩니다. 고객 기여는 Paseo 내부에서 실행됩니다. 종속성과 향후 업데이트는 해당 결정의 일부입니다. 글로벌과 함께 `--host` 옵션에서는 명령이 원격 데몬 호스트에서 실행됩니다.

대부분의 플러그인은 생략해야 합니다. `build`. 단계적 체크아웃이 종속성을 설치해야 하는 경우에만 사용하십시오.
Paseo가 소스 또는 자산을 제공, 생성하거나 기타 필요한 준비를 수행하지 않는 경우
단계:

```json
{
  "id": "review",
  "requirements": { "paseo": ">=0.8.0" },
  "build": [["npm", "ci", "--omit=dev"]]
}
```

`build` 비어 있지 않은 argv 배열의 목록입니다. Paseo는 쉘 없이 각 실행 파일을 직접 실행합니다.
정확한 커밋 및 매니페스트를 해결한 후 준비된 플러그인 디렉터리에서. 결코 추론하지 않습니다.
패키지 관리자 또는 잠금 파일의 명령. 설치 및 업데이트 모두 실행 `build` 검증 전,
컴파일, 활성화 또는 교체. 실패한 명령은 출력을 보고하고
후보로 지정하고 설치/실행 중인 버전을 그대로 둡니다. 데몬 로그는 각 명령을 기록하고
출력; 글로벌과 함께 `--host` 옵션에서는 해당 데몬 호스트에서 실행됩니다.

실행 `npm run typecheck` 설치하거나 다시 로드하기 전에. CLI를 사용하여 플러그인 소스 항목을 관리하거나
설정; 참조 [플러그인 소스](#plugin-sources) 설치 구문용.

데몬 전체 **플러그인 활성화** 스위치는 **설정 → 플러그인** 아래에 있습니다. 구성된 플러그인이 남아 있습니다. `disabled` 해당 스위치와 플러그인 자체 활성화 상태가 모두 켜질 때까지.

스위치는 루트입니다 `pluginsEnabled` 필드 `config.json`. 변경 후 실행 `paseo reload --json`. 활성화하면 구성된 모든 플러그인이 시작됩니다. `enabled` 가치는 아니다 `false`; 비활성화하면 모든 플러그인이 종료됩니다. 데몬을 다시 시작할 필요가 없습니다. 플러그인 소스 항목에 대한 수동 편집은 다시 로드되지 않습니다. 이에 대해서는 플러그인 수명주기 명령을 사용하십시오.

## 필수 플러그인

데몬이 플러그인 없이 실행되어서는 안 되는 경우 설치되어 실행 중인 플러그인을 필수로 표시합니다.
실행 랩 샌드박스 플러그인. **설정 → 플러그인**에서 플러그인의 점 3개 메뉴를 열고
**필수** 전환, 실행 `paseo plugin require <id>`, 또는 추가 `"required": true` 아래 항목으로
`plugins` in `config.json`.

플러그인을 설치하면서 필수로 지정하려면 `paseo plugin install <source> --require`를 실행하세요. 플러그인을 필수로 지정할 수 없는 호스트는 설치 전에 명령을 거부합니다. 플러그인이 설치되었지만 필수로 지정할 수 없는 경우(예를 들어 `pluginsEnabled`가 `true`가 아닐 때) 명령은 종료 코드 `1`로 종료되며 플러그인은 설치된 상태로 유지됩니다. 보고된 원인을 해결한 뒤 `paseo plugin require <id>`를 실행하세요.

- **시작**: 다음과 같은 경우 데몬이 시작을 거부합니다. `pluginsEnabled` 아니다 `true` 또는 활성화된 경우
  필수 플러그인이 컴파일, 로드 또는 초기화에 실패했습니다. 일정은 플러그인이 시작될 때까지 기다립니다.
  파견.
- **런타임**: 실행 중인 필수 플러그인이 예기치 않게 종료되면 데몬이 열려 있는 에이전트를 닫고
  다시 시작하지 않고 0이 아닌 종료 코드로 터미널을 종료하고 중지합니다.
- **다시 로드 및 업데이트**: 필수 플러그인을 다시 로드하면 디스크에서 소스가 컴파일되고 검증됩니다.
  실행 중인 프로세스를 중지하기 전에. 이전 프로세스 이후에도 새 프로세스가 시작되지 않는 경우
  중지하면 데몬이 중지되어 페일클로즈됩니다.
- **의도적인 변경**: 필수 플러그인을 비활성화하거나 제거하면 해당 플러그인이 지워집니다. `required` 깃발과
  데몬을 중지하지 않고 플러그인을 완전히 중지합니다. 끄는 중 `pluginsEnabled` 거부됨
  활성화된 플러그인이 필요합니다.
- **오프라인 복구**: 필수 플러그인으로 인해 데몬이 시작되지 않는 경우 플러그인을 수정하거나
  달리다 `paseo plugin unrequire <id> --offline` (또는 제거 `"required": true` 에서 `config.json`)
  데몬을 다시 시작하기 전에.

## 로드 실패

사용 `paseo plugin ls` 현재 상태와 오류를 읽어냅니다.

| 증상                                                               | 확인                                                                                                                                              |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `This plugin was made for an older version of Paseo`                  | 디렉토리에는 `index.ts` 입장. 그것을로 바꾸십시오 `index.client.tsx` 및/또는 `index.server.ts`.                                           |
| `Plugin entry points are missing`                                     | 둘 다 `index.client.tsx` 도 아니다 `index.server.ts` 정확한 이름으로 존재합니다.                                                                      |
| `server-only module cannot be imported into the plugin client bundle` | 클라이언트 코드 가져오기 `server/`. RPC 뒤로 작업을 이동하고 해당 계약을 다음에서 가져옵니다. `shared/`.                                                 |
| `client-only module cannot be imported into the plugin server bundle` | 서버 코드 가져오기 `client/`. 해당 기여를 등록하세요. `index.client.tsx` 대신.                                                         |
| `Node module cannot be imported into the plugin client bundle`        | 클라이언트 코드 가져오기 `node:*`. 작업을 다음으로 이동하세요. `server/` RPC를 통해 호출합니다.                                                          |
| 사이드바 항목이 누락되었습니다.                                               | 플러그인은 `running`, 항목이 설정 > 사이드바에 숨겨지지 않고 해당 구성 요소가 표시되지 않으며 클라이언트가 설치 호스트에 있습니다. |
| 클라이언트 모듈을 사용할 수 없습니다.                                          | 위에 나열된 호스트 제공 클라이언트 모듈만 가져옵니다.                                                                                         |
| RPC 거부                                                           | Zod 스키마와 데몬 측 핸들러 오류를 모두 확인하세요.                                                                                          |
| 편집된 코드가 나타나지 않습니다                                           | 실행 `npm run typecheck`, 그러면 `paseo plugin reload <id>`.                                                                                          |
| 새로고침 실패                                                          | 읽기 `paseo plugin ls` 그리고 `paseo plugin logs <id>`, 소스 오류를 수정한 후 다시 로드하세요. Paseo는 이전 번들을 복원하지 않습니다.                |
| 플러그인이 예기치 않게 종료됩니다.                                             | 읽기 `paseo plugin logs <id>` 유지된 초기화, 정리, stderr 및 최종 충돌 출력을 위해.                                                |
