---
title: MCP tools
description: Complete reference for all 71 built-in Paseo MCP tools, scopes, parameters, defaults, and browser error codes.
nav: MCP tools
order: 71
category: References
---

# MCP 도구

두 가지 범위에 걸쳐 Paseo의 71개 내장 도구에 대한 전체 참조:

- **`both` (40개 도구)**: Paseo 내부 에이전트 및 외부 에이전트가 사용 가능 `/mcp` 클라이언트(클라이언트 액세스 사전 설정 및 데몬 도구 그룹 설정에 따라 다름)
- **`agent` (31개 도구)**: Paseo 내에서 실행되는 에이전트(구독, 하트비트, 변경 요청 감시, 음성 및 브라우저 자동화)에만 사용할 수 있습니다.

참조 [MCP 서버](/docs/mcp) 설정, 공급자 정책, Bearer 토큰 및 OAuth를 위한 [브라우저](/docs/browser) 브라우저 자동화를 활성화합니다.

## 호스트, 공급자 및 프로필 {#hosts-providers-and-profiles}

:::entry[`list_hosts` — 로컬 및 연결된 호스트 검색 {#list_hosts}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `daemon.read`

이 호스트와 등록된 모든 대상 호스트를 해당 호스트와 함께 반환합니다. `serverId` 함대 가능 도구의 값(`create_workspace`, `list_workspaces`, `inspect_workspace`, `update_workspace`, `create_agent`, `send_agent_prompt`, `get_agent_status`, `get_agent_activity`, `list_agents`, `subscribe_agent`, 그리고 `unsubscribe_agent`). 매개변수를 사용하지 않습니다.
:::

:::entry[`list_providers` — 구성된 에이전트 제공자 나열 {#list_providers}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `daemon.read`

구성된 에이전트 공급자, 가용성 상태 및 지원되는 모드를 나열합니다. 매개변수를 사용하지 않습니다.
:::

:::entry[`list_models` — 공급자의 모델 나열 {#list_models}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `daemon.read`

공급자가 사용할 수 있는 모델과 사고 옵션을 나열합니다.

| 매개변수  | 유형     | 필수 | 설명                                              |
| ---------- | -------- | -------- | -------------------------------------------------------- |
| `provider` | `string` | 예      | 공급자 ID(예: `claude`, `codex`, `opencode`). |

:::

:::entry[`list_profiles` — 저장된 에이전트 프로필 나열 {#list_profiles}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `daemon.read`

호스트의 저장된 에이전트 프로필을 반환합니다(`profiles`) 메모 및 실행 설정이 포함되어 있습니다. 호스트 사용량 보고가 활성화되면 최상위 수준이 포함됩니다. `usage` 보고서 ID를 기준으로 지도를 입력하고 일치하는 항목을 첨부합니다. `usageReportIds` 각 프로필에. 매개변수를 사용하지 않습니다.

`create_agent` 없다 `profile` 매개변수. 선택한 프로필의 값을 다음으로 복사합니다. `create_agent` (전화 `list_models` 먼저 프로필이 생략된 경우 `model`):

| 프로필 필드                   | `create_agent` 필드                    |
| ------------------------------- | --------------------------------------- |
| `provider` 그리고 선택사항 `model` | `provider` as `provider/model`          |
| `modeId`                        | `settings.modeId`                       |
| `thinkingOptionId`              | `settings.thinkingOptionId`             |
| `systemPrompt`                  | `settings.systemPrompt`                 |
| `options`                       | `settings.features`                     |
| `notes`                         | 오케스트레이터 선택 지침 |

:::

:::entry[`inspect_provider` — 제공자 기능 및 초안 기능 검사 {#inspect_provider}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `daemon.read`

공급자에 대한 압축 공급자 기능, 모드 및 초안 기능 컨트롤을 반환합니다. `provider/model`.

| 매개변수  | 유형     | 필수  | 설명                                                                                          |
| ---------- | -------- | --------- | ---------------------------------------------------------------------------------------------------- |
| `provider` | `string` | 예       | 제공자 ID 또는 `provider/model` (예를 들어 `codex` or `codex/gpt-5.4`).                            |
| `cwd`      | `string` | 최상위 | 기능 가용성을 해결하기 위한 작업 디렉터리입니다. 발신자의 기본값 `cwd` 에이전트 범위에서. |
| `settings` | `object` | No        | 선택적 초안 설정: `{ modeId?, model?, thinkingOptionId?, features? }`.                        |

:::

## 작업공간 {#workspaces}

:::entry[`create_workspace` — 작업 공간 만들기 {#create_workspace}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.manage`

기존 로컬 디렉터리, 새로운 Paseo 관리 git 작업 트리 또는 프로젝트가 없는 독립 실행형 Paseo 관리 디렉터리로 지원되는 작업 공간을 만듭니다.

| 매개변수      | 유형                                                 | 필수    | 설명                                                                                                                                                                          |
| -------------- | ---------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `isolation`    | `"local" \| "worktree" \| "managed"`                 | 예         | 작업공간 지원 유형.                                                                                                                                                              |
| `path`         | `string`                                             | 조건부 | 로컬 디렉터리 또는 소스 git 체크아웃. 발신자의 기본값 `cwd` 에이전트 범위에서; 최상위 레벨에 필요 `local` (그리고 `worktree` 없이 `projectId`). 금지된 대상 `managed`. |
| `projectId`    | `string`                                             | No          | 작업공간을 소유하기 위한 기존 프로젝트 ID입니다. 금지된 대상 `managed`.                                                                                                                   |
| `title`        | `string`                                             | No          | 사용자에게 표시되는 작업공간 제목입니다.                                                                                                                                                        |
| `background`   | `boolean`                                            | No          | 기본 목록과 사이드바에서 작업공간을 숨깁니다. 생략되면 호출자 작업 공간 가시성을 상속합니다. 기본값은 `false` 발신자 없이.                                       |
| `mode`         | `"branch-off" \| "checkout-branch" \| "checkout-pr"` | No          | 작업 트리 모드(필요 `isolation: "worktree"`). 기본값: `"branch-off"`.                                                                                                           |
| `worktreeSlug` | `string`                                             | No          | 관리형 작업 트리 경로 슬러그(필요 `isolation: "worktree"`).                                                                                                                       |
| `branchName`   | `string`                                             | No          | 의 새 지점 이름 `mode: "branch-off"`.                                                                                                                                            |
| `baseBranch`   | `string`                                             | No          | 다음에 대한 기본 참조 `mode: "branch-off"`. 기본값은 repo 기본 분기입니다. 베어 이름은 원격 우선(`origin/<name>`); 사용하다 `refs/heads/<name>` 로컬 커밋의 경우.                |
| `branch`       | `string`                                             | 조건부 | 기존 지점 이름. 다음과 같은 경우 필수 `mode` is `"checkout-branch"`.                                                                                                                   |
| `prNumber`     | `integer`                                            | 조건부 | 양수 PR/MR 번호. 다음과 같은 경우 필수 `mode` is `"checkout-pr"`.                                                                                                                      |
| `forge`        | `string`                                             | No          | Forge for `mode: "checkout-pr"`. 기본값은 소스 체크아웃의 위조입니다.                                                                                                            |
| `metadata`     | `Record<string, unknown>`                            | No          | 초기 JSON 직렬화 가능 메타데이터 키(`null` 값은 생략합니다.)                                                                                                                 |
| `serverId`     | `string`                                             | No          | 대상 호스트 ID: `list_hosts`. 이 호스트는 생략하세요.                                                                                                                           |

:::

:::entry[`list_workspaces` — 활성 작업공간 나열 {#list_workspaces}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.read`

활성 작업공간을 인라인 없이 간단한 행으로 나열합니다. `metadata`. 반품 `{ workspaces, totalCount, hasMore }`.

| 매개변수           | 유형      | 필수 | 설명                                                                              |
| ------------------- | --------- | -------- | ---------------------------------------------------------------------------------------- |
| `query`             | `string`  | No       | 이름, 제목, 지점, 프로젝트, 경로, ID, 레이블 및 메타데이터에 걸쳐 순위가 매겨진 검색어입니다. |
| `projectId`         | `string`  | No       | 정확한 프로젝트 ID로 필터링하세요.                                                           |
| `cwd`               | `string`  | No       | 정확한 또는 하위 디렉토리 경로로 필터링(확장 `~`).                              |
| `includeBackground` | `boolean` | No       | 배경 작업 공간을 포함합니다. 기본값: `false`.                                         |
| `limit`             | `integer` | No       | 반환할 최대 작업 공간(`1..100`). 기본값: `20`.                                  |
| `serverId`          | `string`  | No       | 대상 호스트 ID: `list_hosts`. 이 호스트는 생략하세요.                               |

:::

:::entry[`inspect_workspace` — 하나의 작업공간 검사 {#inspect_workspace}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.read`

다음을 포함한 전체 작업공간 세부정보를 반환합니다. `metadata`, 분기, 라벨, 상태 및 타임스탬프.

| 매개변수     | 유형     | 필수  | 설명                                                                                               |
| ------------- | -------- | --------- | --------------------------------------------------------------------------------------------------------- |
| `workspaceId` | `string` | 최상위 | 검사할 작업공간 ID입니다. 호출자의 현재 작업공간을 검사하려면 에이전트 범위의 로컬 호스트를 생략하세요. |
| `serverId`    | `string` | No        | 대상 호스트 ID: `list_hosts`. 이 호스트는 생략하세요.                                                |

:::

:::entry[`update_workspace` — 작업공간 제목 및 메타데이터 업데이트 {#update_workspace}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.manage`

작업공간을 업데이트합니다. `title` 및/또는 구조적 `metadata`. 다음 중 적어도 하나 `title` or `metadata` 필요합니다.

| 매개변수     | 유형                      | 필수  | 설명                                                                                                                          |
| ------------- | ------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `workspaceId` | `string`                  | 최상위 | 업데이트할 작업공간 ID입니다. 현재 작업공간을 업데이트하려면 에이전트 범위에서 생략하세요.                                                         |
| `title`       | `string \| null`          | No        | 새 제목 또는 `null` 삭제하고 파생된 이름으로 되돌립니다.                                                                        |
| `metadata`    | `Record<string, unknown>` | No        | 최상위 JSON 패치: 키가 해당 값을 대체합니다. `null` 키를 제거합니다. 공통 키는 다음과 같습니다 `issues`, `body`, `summary`, 그리고 `notes`. |
| `serverId`    | `string`                  | No        | 대상 호스트 ID: `list_hosts`. 이 호스트는 생략하세요.                                                                           |

:::

:::entry[`rename_workspace` — 작업공간 이름 바꾸기 {#rename_workspace}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.manage`

사용자에게 표시되는 작업공간 제목을 설정합니다.

| 매개변수     | 유형     | 필수  | 설명                                                                  |
| ------------- | -------- | --------- | ---------------------------------------------------------------------------- |
| `workspaceId` | `string` | 최상위 | 이름을 바꿀 작업공간 ID입니다. 현재 작업공간의 이름을 바꾸려면 에이전트 범위에서 생략하세요. |
| `title`       | `string` | 예       | 비어 있지 않은 새로운 작업 공간 제목.                                               |

:::

:::entry[`archive_workspace` — 작업공간 {#archive_workspace}] 보관
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.manage`

작업공간과 해당 세션을 보관합니다. 보관으로 인해 작업이 중단되거나 복구할 수 없는 변경 사항이 삭제되면 반환됩니다. `blocked: true` 와 `warnings` 않는 한 아무것도 바꾸지 않고 `force: true` 통과되었습니다.

| 매개변수     | 유형      | 필수 | 설명                                                        |
| ------------- | --------- | -------- | ------------------------------------------------------------------ |
| `workspaceId` | `string`  | 예      | 보관할 작업공간 ID입니다.                                           |
| `force`       | `boolean` | No       | 안전 점검에서 경고가 보고되는 경우에도 보관합니다. 기본값: `false`. |

:::

## 에이전트 {#agents}

:::entry[`create_agent` — 에이전트 생성 및 시작 {#create_agent}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

에이전트를 생성하고 비동기적으로 초기 차례를 시작합니다(완료를 기다리지 않고 반환). 에이전트 범위에서 생략 `workspaceId` 호출자의 작업 영역에서 에이전트를 하위 에이전트로 연결합니다. 최상위 범위에서는 생략 `workspaceId` 새 로컬 작업공간을 생성합니다.

| 매개변수       | 유형                     | 필수 | 설명                                                                                                                                              |
| --------------- | ------------------------ | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `title`         | `string`                 | 예      | 설명이 짧은 제목(1~60자)입니다.                                                                                                               |
| `provider`      | `string`                 | 예      | 필수 `provider/model` 쌍(예를 들어 `codex/gpt-5.4`).                                                                                            |
| `initialPrompt` | `string`                 | 예      | 생성 후 즉시 실행되는 첫 번째 작업입니다.                                                                                                            |
| `workspaceId`   | `string`                 | No       | 기존 작업공간 ID.                                                                                                                                   |
| `labels`        | `Record<string, string>` | No       | 에이전트에 설정할 라벨입니다.                                                                                                                              |
| `settings`      | `object`                 | No       | 초기 런타임 설정: `{ modeId?, thinkingOptionId?, features?, systemPrompt? }`.                                                                    |
| `background`    | `boolean`                | No       | 탭, 기본 목록, 하위 에이전트 추적 및 알림에서 숨깁니다. 생략되면 호출자 가시성을 상속합니다.                                               |
| `detached`      | `boolean`                | No       | 에이전트 범위: 상위 링크나 아카이브 캐스케이드가 없는 독립 에이전트를 만듭니다. 기본값: `false`. 설정 `true` 기본값을 뒤집습니다 `subscribe` to `false`. |
| `subscribe`     | `boolean`                | No       | 에이전트 범위: 지속 가능한 수명 주기 구독을 만듭니다. 기본값: `true` 연결된 하위 에이전트의 경우 `false` 언제 `detached: true` 또는 최상위 범위에서.      |
| `serverId`      | `string`                 | No       | 대상 호스트 ID: `list_hosts`. 이 호스트는 생략하세요.                                                                                               |

:::

:::entry[`send_agent_prompt` — 에이전트에게 프롬프트 보내기 {#send_agent_prompt}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

기존 에이전트에게 메시지를 보내고 구독을 변경하지 않고 즉시 반환합니다(보고서 `subscribed: true | false`).

| 매개변수            | 유형                                | 필수 | 설명                                                                                                                                                                                                                                     |
| -------------------- | ----------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agentId`            | `string`                            | 예      | 전체 에이전트 UUID 또는 고유 ID 접두사.                                                                                                                                                                                                            |
| `prompt`             | `string`                            | 예      | 보낼 텍스트를 프롬프트합니다.                                                                                                                                                                                                                            |
| `sessionMode`        | `string`                            | No       | 프롬프트를 실행하기 전에 적용할 선택적 모드 ID입니다.                                                                                                                                                                                            |
| `activeTurnBehavior` | `"steer" \| "queue" \| "interrupt"` | No       | 차례가 실행 중일 때 전달 모드입니다. 에이전트 범위의 기본값: `"steer"` (다시 돌아간다 `"queue"` 제공자가 조종할 수 없는 경우). 최상위 범위의 기본값: `"interrupt"` (`"steer"` 다시 떨어진다 `"interrupt"` 제공자가 조종할 수 없는 경우). |
| `serverId`           | `string`                            | No       | 대상 호스트 ID: `list_hosts`. 이 호스트는 생략하세요.                                                                                                                                                                                      |

:::

:::entry[`subscribe_agent` — 에이전트 수명주기 업데이트를 구독하세요. {#subscribe_agent}]
**범위**: `agent` · **그룹**: `orchestration` · **권한**: `workspace.read`

다른 에이전트에 대한 지속 가능한 구독을 생성하거나 유지하여 대상이 정착(활성 작업 또는 PR 감시 없이 유휴)되거나 오류가 발생하거나 입력이 필요하거나 활성 상태에서 닫힐 때 호출자에게 알림을 제공합니다. 멱등성; 에이전트는 자신을 구독할 수 없습니다.

| 매개변수  | 유형     | 필수 | 설명                                                |
| ---------- | -------- | -------- | ---------------------------------------------------------- |
| `agentId`  | `string` | 예      | 전체 에이전트 UUID 또는 고유 ID 접두사.                       |
| `serverId` | `string` | No       | 대상 호스트 ID: `list_hosts`. 이 호스트는 생략하세요. |

:::

:::entry[`unsubscribe_agent` — 에이전트 구독 제거 {#unsubscribe_agent}]
**범위**: `agent` · **그룹**: `orchestration` · **권한**: `workspace.read`

호출자의 다른 에이전트에 대한 영구 가입을 제거합니다. 멱등성; 이미 구독을 취소했거나 대상 호스트가 오프라인인 경우에도 성공합니다.

| 매개변수  | 유형     | 필수 | 설명                                                |
| ---------- | -------- | -------- | ---------------------------------------------------------- |
| `agentId`  | `string` | 예      | 전체 에이전트 UUID 또는 고유 ID 접두사.                       |
| `serverId` | `string` | No       | 대상 호스트 ID: `list_hosts`. 이 호스트는 생략하세요. |

:::

:::entry[`list_agent_subscriptions` — 활성 에이전트 구독 나열 {#list_agent_subscriptions}]
**범위**: `agent` · **그룹**: `orchestration` · **권한**: `workspace.read`

모든 호스트에서 호출 에이전트가 소유한 모든 활성 지속 에이전트 구독을 나열합니다. 매개변수를 사용하지 않습니다.
:::

:::entry[`get_agent_status` — 에이전트 스냅샷 가져오기 {#get_agent_status}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.read`

반품 `{ status, snapshot }` 수명주기 상태, 기능, 백그라운드 작업을 포함합니다. `waitingOn`및 보류 중인 권한이 있습니다.

| 매개변수  | 유형     | 필수 | 설명                                                |
| ---------- | -------- | -------- | ---------------------------------------------------------- |
| `agentId`  | `string` | 예      | 전체 에이전트 UUID 또는 고유 ID 접두사.                       |
| `serverId` | `string` | No       | 대상 호스트 ID: `list_hosts`. 이 호스트는 생략하세요. |

:::

:::entry[`get_agent_activity` — 선별된 에이전트 타임라인 요약 가져오기 {#get_agent_activity}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.read`

최근 타임라인 항목을 선별한 요약(`{ agentId, updateCount?, currentModeId, content }`)을 반환합니다. `limit`를 생략하면 최신 200개 항목을 반환합니다. 이전 원격 호스트가 전체 개수를 보고하지 않은 채 잘린 범위만 반환할 때에만 `updateCount`가 생략됩니다.

| 매개변수  | 유형     | 필수 | 설명                                                           |
| ---------- | -------- | -------- | ----------------------------------------------------------------------------------------------------------------- |
| `agentId`  | `string` | 예      | 전체 에이전트 UUID 또는 고유 ID 접두사.                                  |
| `limit`    | `number` | 아니요       | 포함할 최신 활동의 최대 개수입니다. 생략하면 기본값은 200입니다. 더 많은 것을 얻으려면 더 큰 숫자를 전달하세요. |
| `serverId` | `string` | No       | 대상 호스트 ID: `list_hosts`. 이 호스트는 생략하세요.            |

:::

:::entry[`list_agents` — 호스트 전체의 에이전트 나열 {#list_agents}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.read`

에이전트를 관심 순으로 정렬된 압축 행으로 나열합니다. 반품 `{ agents, totalCount, hasMore }`.

| 매개변수           | 유형                                                                  | 필수 | 설명                                                                                      |
| ------------------- | --------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------ |
| `query`             | `string`                                                              | No       | 제목, ID, 경로, 작업 영역 이름, 지점, 프로젝트 및 공급자/모델을 기준으로 순위가 매겨진 검색어입니다. |
| `workspaceId`       | `string`                                                              | No       | 정확한 작업공간 ID로 필터링하세요.                                                                 |
| `cwd`               | `string`                                                              | No       | 정확한 또는 하위 디렉토리 경로로 필터링(확장 `~`).                                      |
| `statuses`          | `Array<"initializing" \| "idle" \| "running" \| "error" \| "closed">` | No       | 수명주기 상태별로 필터링합니다.                                                                      |
| `labels`            | `Record<string, string>`                                              | No       | 정확한 라벨 키/값 쌍으로 필터링합니다.                                                           |
| `includeArchived`   | `boolean`                                                             | No       | 보관된 에이전트를 포함합니다. 기본값: `false`.                                                       |
| `includeBackground` | `boolean`                                                             | No       | 백그라운드 작업 공간에 백그라운드 에이전트 및 에이전트를 포함합니다. 기본값: `false`.                 |
| `limit`             | `integer`                                                             | No       | 반환할 최대 에이전트(`1..100`). 기본값: `20`.                                              |
| `serverId`          | `string`                                                              | No       | 대상 호스트 ID: `list_hosts`. 이 호스트는 생략하세요.                                       |

:::

:::entry[`cancel_agent` — 에이전트의 활성 실행을 중단합니다. {#cancel_agent}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

향후 프롬프트를 위해 에이전트 세션을 활성 상태로 유지하면서 에이전트의 현재 실행을 중단합니다.

| 매개변수 | 유형     | 필수 | 설명                          |
| --------- | -------- | -------- | ------------------------------------ |
| `agentId` | `string` | 예      | 전체 에이전트 UUID 또는 고유 ID 접두사. |

:::

:::entry[`archive_agent` — 에이전트 보관 {#archive_agent}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

에이전트를 일시 삭제하고 필요한 경우 활성 실행을 중단하고 활성 목록에서 제거합니다.

| 매개변수 | 유형     | 필수 | 설명                          |
| --------- | -------- | -------- | ------------------------------------ |
| `agentId` | `string` | 예      | 전체 에이전트 UUID 또는 고유 ID 접두사. |

:::

:::entry[`kill_agent` — 에이전트를 영구적으로 종료합니다. {#kill_agent}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

에이전트 세션을 영구적으로 종료합니다.

| 매개변수 | 유형     | 필수 | 설명                          |
| --------- | -------- | -------- | ------------------------------------ |
| `agentId` | `string` | 예      | 전체 에이전트 UUID 또는 고유 ID 접두사. |

:::

:::entry[`update_agent` — 에이전트 메타데이터 및 런타임 설정 업데이트 {#update_agent}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

에이전트의 표시 이름, 라벨 및/또는 런타임 설정을 업데이트합니다. 런타임 설정이 제공되면 저장된 에이전트를 재개합니다.

| 매개변수  | 유형                     | 필수 | 설명                                                                                                                                                |
| ---------- | ------------------------ | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agentId`  | `string`                 | 예      | 전체 에이전트 UUID 또는 고유 ID 접두사.                                                                                                                       |
| `name`     | `string`                 | No       | 표시 이름이 업데이트되었습니다.                                                                                                                                      |
| `labels`   | `Record<string, string>` | No       | 에이전트에 설정할 라벨입니다.                                                                                                                                |
| `settings` | `object`                 | No       | 런타임 설정: `{ modeId?, model?: string \| null, thinkingOptionId?: string \| null, features? }`. 패스 `null` 지우다 `model` or `thinkingOptionId`. |

:::

:::entry[`set_agent_mode` — 에이전트의 세션 모드 전환 {#set_agent_mode}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

에이전트의 작동 모드를 전환합니다(예: `plan`, `bypassPermissions`, `read-only`, `auto`).

| 매개변수 | 유형     | 필수 | 설명                          |
| --------- | -------- | -------- | ------------------------------------ |
| `agentId` | `string` | 예      | 전체 에이전트 UUID 또는 고유 ID 접두사. |
| `modeId`  | `string` | 예      | 대상 공급자 모드 ID입니다.             |

:::

## 권한 {#permissions}

:::entry[`list_pending_permissions` — 보류 중인 권한 요청 나열 {#list_pending_permissions}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.read`

표시되는 에이전트(에이전트 호출자의 하위 항목으로 범위가 지정됨) 전체에서 보류 중인 도구 권한 요청을 반환합니다. 매개변수를 사용하지 않습니다.
:::

:::entry[`respond_to_permission` — 권한 요청을 승인하거나 거부합니다{#respond_to_permission}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

보류 중인 권한 요청을 승인하거나 거부합니다. 에이전트 호출자는 하위 에이전트에만 응답할 수 있습니다.

| 매개변수   | 유형     | 필수 | 설명                                                                                                                                               |
| ----------- | -------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agentId`   | `string` | 예      | 전체 에이전트 UUID 또는 고유 ID 접두사.                                                                                                                      |
| `requestId` | `string` | 예      | 보류 중인 권한 요청 ID입니다.                                                                                                                            |
| `response`  | `object` | 예      | 둘 중 하나 `{ behavior: "allow", selectedActionId?, updatedInput?, updatedPermissions? }` or `{ behavior: "deny", selectedActionId?, message?, interrupt? }`. |

:::

## 작업 공간 스크립트 {#workspace-scripts}

:::entry[`list_workspace_scripts` — 구성된 작업공간 스크립트 나열 {#list_workspace_scripts}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.read`

작업공간에 선언된 스크립트 및 서비스를 나열합니다. `paseo.json`수명주기, 감독되는 터미널 ID, 서비스 포트, 활성 터널 및 상태를 포함합니다.

| 매개변수     | 유형     | 필수 | 설명                         |
| ------------- | -------- | -------- | ----------------------------------- |
| `workspaceId` | `string` | 예      | 스크립트를 나열할 작업공간 ID입니다. |

:::

:::entry[`start_workspace_script` — 작업 공간 스크립트 시작 {#start_workspace_script}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

구성된 시작 `paseo.json` Paseo의 관리형 실행 프로그램을 통해 스크립트를 작성하세요.

| 매개변수     | 유형     | 필수 | 설명                               |
| ------------- | -------- | -------- | ----------------------------------------- |
| `workspaceId` | `string` | 예      | 스크립트가 포함된 작업공간 ID입니다.       |
| `scriptName`  | `string` | 예      | 다음에서 구성된 스크립트 이름 `paseo.json`. |

:::

:::entry[`stop_workspace_script` — 작업공간 스크립트 중지 {#stop_workspace_script}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

감독되는 터미널을 통해 실행 중인 작업공간 스크립트를 중지합니다.

| 매개변수     | 유형     | 필수 | 설명                               |
| ------------- | -------- | -------- | ----------------------------------------- |
| `workspaceId` | `string` | 예      | 스크립트가 포함된 작업공간 ID입니다.       |
| `scriptName`  | `string` | 예      | 다음에서 구성된 스크립트 이름 `paseo.json`. |

:::

## 터미널 {#terminals}

:::entry[`list_terminals` — 터미널 세션 나열 {#list_terminals}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.read`

터미널 세션을 나열합니다(`{ id, name, cwd }`) 하나의 작업 디렉터리 또는 모든 디렉터리에 적용됩니다.

| 매개변수 | 유형      | 필수                       | 설명                                                                    |
| --------- | --------- | ------------------------------ | ------------------------------------------------------------------------------ |
| `cwd`     | `string`  | 최상위 수준(예외 `all: true`) | 필터링할 작업 디렉터리입니다. 발신자의 기본값 `cwd` 에이전트 범위에서. |
| `all`     | `boolean` | No                             | 모든 작업 디렉토리의 터미널을 나열합니다.                                 |

:::

:::entry[`create_terminal` — 터미널 세션 생성 {#create_terminal}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

작업 디렉터리에 PTY 터미널 세션을 만듭니다. 반품 `{ id, name, cwd }`.

| 매개변수 | 유형     | 필수  | 설명                                                                        |
| --------- | -------- | --------- | ---------------------------------------------------------------------------------- |
| `cwd`     | `string` | 최상위 | 터미널의 작업 디렉터리입니다. 발신자의 기본값 `cwd` 에이전트 범위에서. |
| `name`    | `string` | No        | 터미널의 선택적 표시 이름입니다.                                            |

:::

:::entry[`kill_terminal` — 터미널 세션 종료 {#kill_terminal}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

기존 터미널 세션을 종료합니다.

| 매개변수    | 유형     | 필수 | 설명          |
| ------------ | -------- | -------- | -------------------- |
| `terminalId` | `string` | 예      | 종료할 터미널 ID입니다. |

:::

:::entry[`capture_terminal` — 터미널 출력 캡처 {#capture_terminal}]
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.read`

터미널 세션에서 출력 라인을 캡처합니다. 반품 `{ terminalId, lines, totalLines }`.

| 매개변수    | 유형      | 필수 | 설명                                            |
| ------------ | --------- | -------- | ------------------------------------------------------ |
| `terminalId` | `string`  | 예      | 캡처할 터미널 ID입니다.                                |
| `start`      | `number`  | No       | 출발선 인덱스. 다음에 의해 재정의됨 `scrollback: true`. |
| `end`        | `number`  | No       | 끝 줄 인덱스입니다.                                     |
| `scrollback` | `boolean` | No       | 스크롤백 시작 부분부터 캡처(`start: 0`). |
| `stripAnsi`  | `boolean` | No       | ANSI 이스케이프 시퀀스를 제거합니다. 기본값: `true`.          |

:::

:::entry[`send_terminal_keys` — 터미널 {#send_terminal_keys}]에 키 또는 텍스트 보내기
**범위**: `both` · **그룹**: `orchestration` · **권한**: `workspace.write`

텍스트 또는 특수 키 토큰(`Enter`, `Tab`, `Escape`, `Space`, `BSpace`, `Up`, `Down`, `Left`, `Right`, `Home`, `End`, `Insert`, `Delete`, `PageUp`, `PageDown`, `F1`–`F12`, 선택적으로 접두사가 붙음 `C-`, `M-`, `S-`).

| 매개변수    | 유형      | 필수 | 설명                                                              |
| ------------ | --------- | -------- | ------------------------------------------------------------------------ |
| `terminalId` | `string`  | 예      | 대상 단말기 ID.                                                      |
| `keys`       | `string`  | 예      | 보낼 키 토큰 또는 텍스트입니다.                                               |
| `literal`    | `boolean` | No       | 보내기 `keys` 말 그대로 키 토큰을 해석하지 않고 말이죠. 기본값: `false`. |

:::

## 일정 및 하트비트 {#schedules-and-heartbeats}

:::entry[`create_schedule` — 반복되는 신규 에이전트 일정을 생성합니다. {#create_schedule}]
**범위**: `both` · **그룹**: `schedules` · **권한**: `automation.manage`

실행될 때마다 새로운 에이전트를 시작하는 크론 일정을 만듭니다. 실행 작업 영역은 기본적으로 각 실행이 종료될 때 보관됩니다. 통과 `archiveOnFinish: false` to [후속 실행 작업 공간 유지](/docs/schedules#keep-run-workspaces) 활성(앱의 **완료 시 보관** 옵션)

| 매개변수         | 유형                    | 필수  | 설명                                                                                                                                           |
| ----------------- | ----------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `prompt`          | `string`                | 예       | 예약된 각 실행에 프롬프트가 전송됩니다.                                                                                                                    |
| `cron`            | `string`                | 예       | 5개 필드 크론 표현식.                                                                                                                           |
| `timezone`        | `string`                | No        | cron 주기에 대한 IANA 시간대(예: `America/New_York`). 기본값: `UTC`.                                                                 |
| `name`            | `string`                | No        | 선택적 일정 이름입니다.                                                                                                                               |
| `provider`        | `string`                | 최상위 | 제공자 또는 `provider/model` (예를 들어 `codex` or `codex/gpt-5.4`). 에이전트 범위에서 호출자의 공급자가 기본값입니다.                              |
| `cwd`             | `string`                | No        | 작업 디렉토리. 발신자의 기본값 `cwd` 에이전트 범위 또는 데몬 `cwd` 최상위 범위에서.                                             |
| `isolation`       | `"local" \| "worktree"` | No        | 예약된 실행을 위한 작업 공간 격리.                                                                                                               |
| `archiveOnFinish` | `boolean`               | No        | 실행이 종료되면 각 실행의 작업 영역과 에이전트를 보관합니다(**완료 시 보관**). 기본값: `true`; 통과 `archiveOnFinish: false` 그들을 활동적으로 유지하기 위해. |
| `maxRuns`         | `integer`               | No        | 최대 실행 수(양의 정수)                                                                                                            |
| `expiresIn`       | `string`                | No        | 상대 만료 기간: 정수 초(예: `"3600"`) or `s`/`m`/`h` 단위(예: `"30s"`, `"5m"`, `"2h30m"`).                       |

:::

:::entry[`list_schedules` — 신규 에이전트 일정 나열 {#list_schedules}]
**범위**: `both` · **그룹**: `schedules` · **권한**: `automation.manage`

데몬이 관리하는 모든 new-agent 일정을 나열합니다. 매개변수를 사용하지 않습니다.
:::

:::entry[`inspect_schedule` — 일정 검사 {#inspect_schedule}]
**범위**: `both` · **그룹**: `schedules` · **권한**: `automation.manage`

새 에이전트 일정의 구성 및 전체 실행 기록을 반환합니다.

| 매개변수 | 유형     | 필수 | 설명  |
| --------- | -------- | -------- | ------------ |
| `id`      | `string` | 예      | 일정 ID. |

:::

:::entry[`pause_schedule` — 일정 일시 중지 {#pause_schedule}]
**범위**: `both` · **그룹**: `schedules` · **권한**: `automation.manage`

활성 신규 에이전트 일정을 일시 중지합니다.

| 매개변수 | 유형     | 필수 | 설명  |
| --------- | -------- | -------- | ------------ |
| `id`      | `string` | 예      | 일정 ID. |

:::

:::entry[`resume_schedule` — 일시 중지된 일정 재개 {#resume_schedule}]
**범위**: `both` · **그룹**: `schedules` · **권한**: `automation.manage`

일시 중지된 신규 에이전트 일정을 재개합니다.

| 매개변수 | 유형     | 필수 | 설명  |
| --------- | -------- | -------- | ------------ |
| `id`      | `string` | 예      | 일정 ID. |

:::

:::entry[`delete_schedule` — 일정 삭제{#delete_schedule}]
**범위**: `both` · **그룹**: `schedules` · **권한**: `automation.manage`

신규 에이전트 일정을 영구적으로 삭제합니다.

| 매개변수 | 유형     | 필수 | 설명  |
| --------- | -------- | -------- | ------------ |
| `id`      | `string` | 예      | 일정 ID. |

:::

:::entry[`update_schedule` — 현재 일정을 업데이트하세요 {#update_schedule}]
**범위**: `both` · **그룹**: `schedules` · **권한**: `automation.manage`

기존 신규 에이전트 일정의 필드를 업데이트합니다. 생략된 필드는 변경되지 않습니다. 패스 `archiveOnFinish: false` 나중에 실행되는 작업 공간을 활성 상태로 유지합니다.

| 매개변수         | 유형              | 필수 | 설명                                                                                                  |
| ----------------- | ----------------- | -------- | ------------------------------------------------------------------------------------------------------------ |
| `id`              | `string`          | 예      | 일정 ID.                                                                                                 |
| `cron`            | `string`          | No       | 새로운 5개 필드 크론 표현식.                                                                              |
| `timezone`        | `string`          | No       | 크론 케이던스의 IANA 시간대(필수 `cron`).                                                       |
| `name`            | `string \| null`  | No       | 새 일정 이름 또는 `null` 지우다.                                                                       |
| `prompt`          | `string`          | No       | 교체 프롬프트 텍스트.                                                                                     |
| `maxRuns`         | `integer \| null` | No       | 새로운 양수 실행 제한 또는 `null` 지우다.                                                                  |
| `provider`        | `string`          | No       | 새로운 제공업체 또는 `provider/model`.                                                                            |
| `model`           | `string \| null`  | No       | 새 모델 ID 또는 `null` 지우다.                                                                            |
| `mode`            | `string \| null`  | No       | 새 모드 ID 또는 `null` 지우다.                                                                             |
| `cwd`             | `string`          | No       | 새 작업 디렉토리.                                                                                       |
| `archiveOnFinish` | `boolean`         | No       | 각 실행이 종료될 때 나중에 실행의 작업 영역을 보관할지 여부(**완료 시 보관**).                        |
| `expiresIn`       | `string`          | No       | 새로운 상대 만료 기간(정수 초 또는 `s`/`m`/`h` 단위). 와 상호 배타적 `clearExpires`. |
| `clearExpires`    | `boolean`         | No       | 패스 `true` 일정 만료를 지우려면                                                                    |

:::

:::entry[`schedule_logs` — 일정 {#schedule_logs}]에 대한 실행 기록 가져오기
**범위**: `both` · **그룹**: `schedules` · **권한**: `automation.manage`

최근 실행 및 출력을 반환합니다(`{ runs }`) 신규 에이전트 일정의 경우.

| 매개변수 | 유형     | 필수 | 설명  |
| --------- | -------- | -------- | ------------ |
| `id`      | `string` | 예      | 일정 ID. |

:::

:::entry[`run_schedule_once` — 즉시 일정 실행 {#run_schedule_once}]을 트리거합니다.
**범위**: `both` · **그룹**: `schedules` · **권한**: `automation.manage`

크론 주기를 변경하지 않고 즉시 새 에이전트 일정을 한 번 실행합니다.

| 매개변수 | 유형     | 필수 | 설명  |
| --------- | -------- | -------- | ------------ |
| `id`      | `string` | 예      | 일정 ID. |

:::

:::entry[`create_heartbeat` — 현재 에이전트에 대한 하트비트 생성 {#create_heartbeat}]
**범위**: `agent` · **그룹**: `schedules` · **권한**: `automation.manage`

호출 에이전트의 자체 대화로 다시 전달되는 반복 크론 프롬프트를 만듭니다.

| 매개변수   | 유형      | 필수 | 설명                                                      |
| ----------- | --------- | -------- | ---------------------------------------------------------------- |
| `prompt`    | `string`  | 예      | 각 틱마다 프롬프트가 전달됩니다.                                   |
| `cron`      | `string`  | 예      | 5개 필드 크론 표현식.                                      |
| `timezone`  | `string`  | No       | IANA 시간대(기본값 `UTC`).                                  |
| `name`      | `string`  | No       | 선택적 하트비트 이름입니다.                                         |
| `maxRuns`   | `integer` | No       | 최대 틱 수(양의 정수)                      |
| `expiresIn` | `string`  | No       | 상대 만료 기간(정수 초 또는 `s`/`m`/`h` 단위). |

:::

:::entry[`delete_heartbeat` — 하트비트 삭제 {#delete_heartbeat}]
**범위**: `agent` · **그룹**: `schedules` · **권한**: `automation.manage`

호출 에이전트의 하트비트 중 하나를 삭제합니다. MCP에서 하트비트를 변경하려면 하트비트를 삭제하고 대체 항목을 생성하세요.

| 매개변수 | 유형     | 필수 | 설명                              |
| --------- | -------- | -------- | ---------------------------------------- |
| `id`      | `string` | 예      | 호출 에이전트가 소유한 하트비트 ID입니다. |

:::

## 변경 요청 {#change-requests}

:::entry[`subscribe_change_request` — 풀 요청 또는 병합 요청 보기 {#subscribe_change_request}]
**범위**: `agent` · **그룹**: `changeRequests` · **권한**: `workspace.read`

결과 확인, 댓글, 검토, 승인, 병합 대기열 제거 및 종료에 대한 풀 요청 또는 병합 요청을 감시합니다. 현재 상태를 반환하고 현재 턴 이후 향후 업데이트를 전달합니다. 활성 상태에서는 발신자의 상태를 대기 중으로 유지하므로 시계가 끝날 때까지 상위 가입자에게 알림이 전송되지 않습니다.

| 매개변수 | 유형     | 필수 | 설명                                             |
| --------- | -------- | -------- | ------------------------------------------------------- |
| `url`     | `string` | 예      | 지원되는 Forge의 풀 요청 또는 병합 요청 URL입니다. |

:::

:::entry[`unsubscribe_change_request` — 풀 요청 또는 병합 요청 보기 중지 {#unsubscribe_change_request}]
**범위**: `agent` · **그룹**: `changeRequests` · **권한**: `workspace.read`

변경 요청 감시를 중지하고 전송되지 않은 업데이트를 삭제합니다.

| 매개변수 | 유형     | 필수 | 설명                                                        |
| --------- | -------- | -------- | ------------------------------------------------------------------ |
| `url`     | `string` | 예      | 호출자가 현재 보고 있는 끌어오기 요청 또는 병합 요청 URL입니다. |

:::

## 목소리 {#voice}

:::entry[`speak` — 데몬 음성 출력을 통해 텍스트를 말합니다. {#speak}]
**범위**: `agent` · **그룹**: `voice` · **권한**: `workspace.write`

데몬 관리 TTS를 통해 사용자에게 텍스트를 말하고 재생이 완료될 때까지 차단합니다. 음성 지원 세션에서만 사용할 수 있습니다. 독립하다 `daemon.tools.enabled` 및 제공자 `paseoTools` 정책.

| 매개변수 | 유형     | 필수 | 설명                        |
| --------- | -------- | -------- | ---------------------------------- |
| `text`    | `string` | 예      | 말할 텍스트(1~4000자) |

:::

## 브라우저 도구 {#browser-tools}

전체 23 `browser_*` 도구는 `agent`-범위가 지정되고 통화 에이전트의 작업 공간에 바인딩되며 다음을 통해 옵트인됩니다. `daemon.tools.groups.browser: true`.

- **`browserId`** 열린 탭을 식별합니다(다음으로 반환됨). `browser_new_tab` or `browser_list_tabs`) 모든 탭 범위 도구에 필요합니다.
- **`ref`** 요소를 식별합니다(`@eN`, 예를 들어 `@e3`) 최신 것부터 `browser_snapshot` 같은 탭의 참조는 페이지가 변경되면 만료됩니다.
- 모든 도구 응답에는 통화 중에 열린 모든 **대화 상자**가 포함됩니다(경고는 허용되며 확인, 프롬프트 및 언로드 전 대화 상자는 닫힙니다).

**일반적인 브라우저 오류 코드**:

| 코드                     | 의미                                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------------------- |
| `browser_disabled`       | 이 호스트에서는 브라우저 도구가 꺼져 있습니다(`daemon.tools.groups.browser` is `false`).             |
| `browser_no_host`        | 연결된 브라우저 호스트가 없거나 선택한 호스트의 연결이 끊어졌습니다.                                  |
| `browser_host_ambiguous` | 여러 호스트가 탭을 열 수 있습니다. 오류에서 하나의 ID를 선택하고 다음으로 다시 시도하십시오. `browserHostId`.          |
| `browser_stale_ref`      | 요소 ref가 더 이상 페이지와 일치하지 않습니다. 전화 `browser_snapshot` 다시.                        |
| `browser_timeout`        | 요소가 실행 가능해지지 않았거나 대기 조건이 제 시간에 유지되지 않았습니다.                 |
| `browser_denied`         | 허용되지 않는 작업(예:`http(s)` URL, 작업공간 컨텍스트 누락 또는 빈 기록). |

:::entry[`browser_list_hosts` — 연결된 브라우저 호스트 나열 {#browser_list_hosts}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.read`

연결된 Paseo 브라우저 호스트를 이름별로 나열하고 `browserHostId`, 열려 있는 탭이 없는 호스트도 포함됩니다. 매개변수를 사용하지 않습니다.
:::

:::entry[`browser_list_tabs` — 작업공간 브라우저 탭 나열 {#browser_list_tabs}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.read`

연결된 브라우저 호스트 전체에서 호출 에이전트의 작업 영역에 속하는 열려 있는 브라우저 탭을 나열하고 각 탭의 `browserId` 그리고 호스트. 매개변수를 사용하지 않습니다.
:::

:::entry[`browser_new_tab` — 백그라운드 브라우저 탭 열기 {#browser_new_tab}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

에이전트의 작업공간에서 배경 탭을 열고 해당 탭을 반환합니다. `browserId` 그리고 호스트.

| 매개변수       | 유형     | 필수 | 설명                                                                                |
| --------------- | -------- | -------- | ------------------------------------------------------------------------------------------ |
| `url`           | `string` | No       | `http://` or `https://` URL(구성표가 없는 호스트의 기본값은 `http://`).                      |
| `browserHostId` | `string` | No       | 대상 호스트 ID: `browser_list_hosts`. 여러 호스트가 탭을 열 수 있는 경우 필요합니다. |

:::

:::entry[`browser_close_tab` — 브라우저 탭을 닫습니다{#browser_close_tab}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

브라우저 탭을 닫고, 상주 WebView를 제거하고, 호스트에서 등록을 취소합니다.

| 매개변수   | 유형     | 필수 | 설명                                           |
| ----------- | -------- | -------- | ----------------------------------------------------- |
| `browserId` | `string` | 예      | 탭 ID: `browser_new_tab` or `browser_list_tabs`. |

:::

:::entry[`browser_resize` — 탭 표시 영역 크기 조정 {#browser_resize}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

CSS 픽셀 단위로 탭의 webview 뷰포트 크기를 조정합니다.

| 매개변수   | 유형      | 필수 | 설명                             |
| ----------- | --------- | -------- | --------------------------------------- |
| `browserId` | `string`  | 예      | 탭 ID.                                 |
| `width`     | `integer` | 예      | CSS 픽셀 단위의 양수 뷰포트 너비입니다.  |
| `height`    | `integer` | 예      | CSS 픽셀 단위의 양수 뷰포트 높이입니다. |

:::

:::entry[`browser_snapshot` — 페이지 접근성 트리 스냅샷 {#browser_snapshot}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.read`

다음을 사용하여 탭의 모델 판독 가능 접근성 트리를 반환합니다. `@eN` 후속 상호 작용에 대한 요소 참조입니다.

| 매개변수   | 유형     | 필수 | 설명 |
| ----------- | -------- | -------- | ----------- |
| `browserId` | `string` | 예      | 탭 ID.     |

:::

:::entry[`browser_screenshot` — PNG 스크린샷 캡처 {#browser_screenshot}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.read`

탭 뷰포트 또는 전체 스크롤 가능한 페이지의 PNG 스크린샷을 캡처합니다.

| 매개변수   | 유형      | 필수 | 설명                                                                 |
| ----------- | --------- | -------- | --------------------------------------------------------------------------- |
| `browserId` | `string`  | 예      | 탭 ID.                                                                     |
| `fullPage`  | `boolean` | No       | 뷰포트 대신 전체 스크롤 가능한 페이지를 캡처합니다. 기본값: `false`. |

:::

:::entry[`browser_logs` — 콘솔 및 네트워크 로그 읽기 {#browser_logs}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.read`

탭에 대한 최근 콘솔 메시지와 성능 네트워크 항목(URL, 타이밍, 크기 및 HTTP 상태)을 읽습니다.

| 매개변수    | 유형      | 필수 | 설명                                          |
| ------------ | --------- | -------- | ---------------------------------------------------- |
| `browserId`  | `string`  | 예      | 탭 ID.                                              |
| `maxEntries` | `integer` | No       | 반환할 최대 항목(`1..200`). 기본값: `50`. |

:::

:::entry[`browser_wait` — 텍스트 또는 URL을 기다립니다. {#browser_wait}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.read`

탭에 포함될 때까지 기다립니다. `text` 또는 도달 `url` 조각. 정확히 다음 중 하나 `text` or `url` 제공되어야 합니다.

| 매개변수   | 유형      | 필수            | 설명                                                                |
| ----------- | --------- | ------------------- | -------------------------------------------------------------------------- |
| `browserId` | `string`  | 예                 | 탭 ID.                                                                    |
| `text`      | `string`  | 다음 중 하나 `text`/`url` | 기다릴 비어 있지 않은 텍스트 하위 문자열입니다.                                      |
| `url`       | `string`  | 다음 중 하나 `text`/`url` | 기다릴 비어 있지 않은 URL 조각입니다.                                        |
| `timeoutMs` | `integer` | No                  | 시간 초과(밀리초)(`1..30000`). 기본값: `5000` 브라우저 호스트에서. |

:::

:::entry[`browser_click` — 요소를 클릭하세요{#browser_click}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

최신에서 참조된 요소를 클릭합니다. `browser_snapshot`.

| 매개변수     | 유형                                             | 필수 | 설명                                |
| ------------- | ------------------------------------------------ | -------- | ------------------------------------------ |
| `browserId`   | `string`                                         | 예      | 탭 ID.                                    |
| `ref`         | `string`                                         | 예      | 요소 참조(`@eN`).                       |
| `button`      | `"left" \| "right" \| "middle"`                  | No       | 마우스 버튼. 기본값: `"left"`.           |
| `doubleClick` | `boolean`                                        | No       | 두 번 클릭을 전달합니다. 기본값: `false`. |
| `modifiers`   | `Array<"Alt" \| "Control" \| "Meta" \| "Shift">` | No       | 키보드 수정자를 유지합니다. 기본값: `[]`.    |

:::

:::entry[`browser_fill` — 입력 값 설정 {#browser_fill}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

입력과 유사한 요소의 값을 설정합니다.

| 매개변수   | 유형     | 필수 | 설명          |
| ----------- | -------- | -------- | -------------------- |
| `browserId` | `string` | 예      | 탭 ID.              |
| `ref`       | `string` | 예      | 요소 참조(`@eN`). |
| `value`     | `string` | 예      | 할당할 값입니다.     |

:::

:::entry[`browser_type` — 텍스트 {#browser_type}]를 입력하세요.
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

요소에 텍스트를 입력하거나 다음과 같은 경우 현재 초점이 맞춰진 요소에 텍스트를 입력합니다. `ref` 생략되어 있습니다.

| 매개변수   | 유형     | 필수 | 설명                                  |
| ----------- | -------- | -------- | -------------------------------------------- |
| `browserId` | `string` | 예      | 탭 ID.                                      |
| `text`      | `string` | 예      | 입력할 텍스트입니다.                                |
| `ref`       | `string` | No       | 선택적 요소 참조(`@eN`) 먼저 집중하세요. |

:::

:::entry[`browser_keypress` — {#browser_keypress}] 키를 누르세요.
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

키 누르기를 전달합니다(예: `Enter`, `Escape`, `Tab`, `Space`)를 요소 또는 포커스가 있는 요소에 적용합니다.

| 매개변수   | 유형     | 필수 | 설명                             |
| ----------- | -------- | -------- | --------------------------------------- |
| `browserId` | `string` | 예      | 탭 ID.                                 |
| `key`       | `string` | 예      | 비어 있지 않은 키 이름입니다.                     |
| `ref`       | `string` | No       | 선택적 요소 참조(`@eN`)을 타겟팅합니다. |

:::

:::entry[`browser_hover` — 요소 {#browser_hover}] 위로 마우스를 가져갑니다.
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

포인터를 요소 위로 이동하여 실제 CSS를 트리거합니다. `:hover` 상태.

| 매개변수   | 유형     | 필수 | 설명          |
| ----------- | -------- | -------- | -------------------- |
| `browserId` | `string` | 예      | 탭 ID.              |
| `ref`       | `string` | 예      | 요소 참조(`@eN`). |

:::

:::entry[`browser_select` — 드롭다운 옵션을 선택하세요{#browser_select}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

선택한 값을 설정합니다. `<select>` 요소.

| 매개변수   | 유형     | 필수 | 설명             |
| ----------- | -------- | -------- | ----------------------- |
| `browserId` | `string` | 예      | 탭 ID.                 |
| `ref`       | `string` | 예      | 요소 참조(`@eN`).    |
| `value`     | `string` | 예      | 선택할 옵션 값입니다. |

:::

:::entry[`browser_drag` — 한 요소를 다른 요소로 드래그하세요. {#browser_drag}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

드래그 `sourceRef` 위에 `targetRef`.

| 매개변수   | 유형     | 필수 | 설명                 |
| ----------- | -------- | -------- | --------------------------- |
| `browserId` | `string` | 예      | 탭 ID.                     |
| `sourceRef` | `string` | 예      | 소스 요소 참조(`@eN`). |
| `targetRef` | `string` | 예      | 대상 요소 참조(`@eN`). |

:::

:::entry[`browser_upload` — 파일 입력에 파일 첨부 {#browser_upload}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

파일에 작업공간 파일을 설정합니다. `<input>` 요소. 모든 경로는 에이전트의 작업공간 내에 있어야 합니다.

| 매개변수   | 유형       | 필수 | 설명                              |
| ----------- | ---------- | -------- | ---------------------------------------- |
| `browserId` | `string`   | 예      | 탭 ID.                                  |
| `ref`       | `string`   | 예      | 파일 입력 요소 참조(`@eN`).          |
| `filePaths` | `string[]` | 예      | 작업공간 파일 경로의 비어 있지 않은 배열입니다. |

:::

:::entry[`browser_scroll` — 페이지 또는 요소 스크롤 {#browser_scroll}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

탭을 다음으로 스크롤합니다. `deltaX` 그리고 `deltaY` CSS 픽셀.

| 매개변수   | 유형     | 필수 | 설명                                              |
| ----------- | -------- | -------- | -------------------------------------------------------- |
| `browserId` | `string` | 예      | 탭 ID.                                                  |
| `deltaX`    | `number` | 예      | CSS 픽셀 단위의 가로 스크롤 델타입니다.                   |
| `deltaY`    | `number` | 예      | CSS 픽셀 단위의 세로 스크롤 델타입니다.                     |
| `ref`       | `string` | No       | 선택적 요소 참조(`@eN`) 센터 휠 입력을 넘습니다. |

:::

:::entry[`browser_navigate` — URL {#browser_navigate}]로 이동합니다.
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

탭을 다음으로 이동합니다. `http(s)` URL(구성표 없는 호스트 URL의 기본값은 `http://`).

| 매개변수   | 유형     | 필수 | 설명                |
| ----------- | -------- | -------- | -------------------------- |
| `browserId` | `string` | 예      | 탭 ID.                    |
| `url`       | `string` | 예      | 목적지 `http(s)` URL. |

:::

:::entry[`browser_back` — 뒤로 이동{#browser_back}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

탭 기록에서 뒤로 이동합니다. 실패 `browser_denied` 사전 이력이 입력되지 않은 경우.

| 매개변수   | 유형     | 필수 | 설명 |
| ----------- | -------- | -------- | ----------- |
| `browserId` | `string` | 예      | 탭 ID.     |

:::

:::entry[`browser_forward` — 앞으로 이동하세요 {#browser_forward}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

탭 기록에서 앞으로 이동합니다. 실패 `browser_denied` 앞으로의 이력 항목이 없을 때.

| 매개변수   | 유형     | 필수 | 설명 |
| ----------- | -------- | -------- | ----------- |
| `browserId` | `string` | 예      | 탭 ID.     |

:::

:::entry[`browser_reload` — 현재 페이지 새로고침 {#browser_reload}]
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

지정된 탭에서 페이지를 다시 로드합니다.

| 매개변수   | 유형     | 필수 | 설명 |
| ----------- | -------- | -------- | ----------- |
| `browserId` | `string` | 예      | 탭 ID.     |

:::

:::entry[`browser_evaluate` — {#browser_evaluate}] 페이지에서 JavaScript를 평가합니다.
**범위**: `agent` · **그룹**: `browser` · **권한**: `workspace.write`

페이지에서 JavaScript 함수를 실행하고 제한된 JSON을 반환합니다. 언제 `ref` 이 제공되면 확인된 DOM 요소가 첫 번째 인수로 전달됩니다.

| 매개변수   | 유형     | 필수 | 설명                                                |
| ----------- | -------- | -------- | ---------------------------------------------------------- |
| `browserId` | `string` | 예      | 탭 ID.                                                    |
| `function`  | `string` | 예      | 평가할 JavaScript 함수 소스입니다.                    |
| `ref`       | `string` | No       | 선택적 요소 참조(`@eN`)가 첫 번째 인수로 전달되었습니다. |

:::
