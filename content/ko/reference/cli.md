---
title: CLI commands
description: Complete reference for Paseo CLI commands, flags, defaults, and global options.
nav: CLI commands
order: 70
category: References
---

# CLI 명령

Paseo CLI 명령, 하위 명령, 플래그 및 기본값에 대한 전체 참조입니다. 참조 [CLI](/docs/cli) 대상 해상도, 출력 형식 및 다중 에이전트 스크립팅 패턴을 위한 것입니다.

## 에이전트 {#agents}

:::entry[`paseo run <prompt>` — 에이전트 생성 및 시작 {#paseo-run}]
별칭: `paseo agent run <prompt>`. 초기 작업으로 에이전트를 생성하고 기본적으로 완료를 기다립니다.

| 깃발                                | 설명                                                                                                                 |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `--provider <provider>`             | 대리인 제공자 또는 `provider/model` (예를 들어 `codex` or `codex/gpt-5.4`).                                               |
| `--model <model>`                   | 실행에 사용할 모델 ID입니다.                                                                                                |
| `--thinking <id>`                   | 사고 옵션 ID. 다음을 사용하여 유효한 ID를 나열하세요. `paseo provider models <provider> --thinking`.                                      |
| `--mode <mode>`                     | 공급자별 작동 모드(예: `plan`, `default`, `bypass`).                                               |
| `--title <title>`                   | 에이전트에 표시 제목을 할당합니다.                                                                                        |
| `--no-wait`                         | 완료를 기다리지 않고 즉시 반환합니다.                                                                          |
| `--workspace <id>`                  | 기존 작업공간에서 실행하세요. 와 결합할 수 없습니다. `--new-workspace`.                                                    |
| `--new-workspace <local\|worktree>` | 명시적으로 별도 생성 `local` or `worktree` 실행을 위한 작업 공간입니다.                                                   |
| `--worktree-mode <mode>`            | 작업 트리 모드: `branch-off`, `checkout-branch`, or `checkout-pr`. 필요하다 `--new-workspace worktree`.                      |
| `--worktree-slug <slug>`            | 관리형 작업 트리 경로 슬러그. 필요하다 `--new-workspace worktree`.                                                            |
| `--new-branch <name>`               | 의 새 지점 이름 `--worktree-mode branch-off`.                                                                           |
| `--base <ref>`                      | 다음에 대한 기본 참조 `--worktree-mode branch-off`. 베어 분기는 원격 우선을 해결합니다. 통과 `refs/heads/<name>` 로컬 커밋의 경우. |
| `--branch <name>`                   | 기존 지점 `--worktree-mode checkout-branch`.                                                                      |
| `--pr-number <n>`                   | 다음에 대한 풀 요청 또는 변경 요청 번호 `--worktree-mode checkout-pr`.                                                    |
| `--forge <forge>`                   | 다음의 이름을 위조하세요 `--worktree-mode checkout-pr` 추론할 수 없을 때.                                                    |
| `--image <path>`                    | 초기 프롬프트에 이미지 파일을 첨부합니다(반복 가능).                                                                    |
| `--cwd <path>`                      | 작업 디렉토리. 기본값은 현재 디렉터리입니다.                                                                       |
| `--env <key=value>`                 | 에이전트 프로세스에 대한 환경 변수를 설정합니다(반복 가능).                                                             |
| `--label <key=value>`               | 에이전트에 라벨을 추가합니다(반복 가능).                                                                                      |
| `--wait-timeout <duration>`         | 최대 대기 시간(예: `30s`, `5m`, `1h`). 기본값: 제한 없음.                                                       |
| `--output-schema <schema>`          | 스키마 파일 경로 또는 인라인 JSON 스키마 객체와 일치하는 JSON만 반환합니다. 와 결합할 수 없습니다. `--no-wait`.             |

**작업공간 배치 순서**: `--new-workspace` (와 결합할 수 없습니다. `--workspace`) 그런 다음 `--workspace <id>`, 호출하는 에이전트의 작업공간 `PASEO_AGENT_ID` 설정(새 에이전트를 하위 에이전트로 만들기)한 다음 `PASEO_WORKSPACE_ID`, 마지막으로 다음을 위한 새로운 로컬 작업공간입니다. `--cwd`.

```bash
paseo run --provider codex/gpt-5.4 "fix the flaky test"
paseo run --no-wait --workspace ws_123 "review the current diff"
paseo run --new-workspace worktree --worktree-mode branch-off --new-branch feat/auth --base origin/main "implement auth"
paseo run --output-schema schema.json "extract release notes"
```

:::

:::entry[`paseo ls` — 에이전트 나열 {#paseo-ls}]
별칭: `paseo agent ls`. 기본적으로 활성 작업 영역에 있는 활성, 보관되지 않은 에이전트를 나열합니다.

| 깃발                  | 설명                                                                       |
| --------------------- | --------------------------------------------------------------------------------- |
| `-a, --all`           | 보관된 에이전트와 백그라운드 에이전트를 포함합니다. 추가 `BACKGROUND` 그리고 `ARCHIVED` 열. |
| `-g, --global`        | 모든 디렉터리 및 작업 영역의 에이전트를 나열합니다.                                |
| `--background`        | 백그라운드 작업 공간에 백그라운드 에이전트 및 에이전트를 포함합니다.                    |
| `--label <key=value>` | 정확한 라벨 일치로 필터링합니다(반복 가능).                                         |
| `--thinking <id>`     | 옵션 ID를 생각하여 필터링합니다.                                                     |

```bash
paseo ls
paseo ls -a -g --json
paseo ls --background --label team=core
```

:::

:::entry[`paseo send <id> [prompt]` — 에이전트에게 메시지 보내기 {#paseo-send}]
별칭: `paseo agent send <id> [prompt]`. 기존 에이전트에게 후속 메시지를 보내고 완료될 때까지 최대 10분 동안 기다립니다. `--no-wait` 설정됩니다. 다음 중 하나만 제공하세요. `[prompt]`, `--prompt`, or `--prompt-file`.

| 깃발                                   | 설명                                        |
| -------------------------------------- | -------------------------------------------------- |
| `--prompt <text>`                      | 메시지를 플래그로 인라인으로 제공하십시오.              |
| `--prompt-file <path>`                 | UTF-8 텍스트 파일에서 메시지를 읽습니다.           |
| `--image <path>`                       | 메시지에 이미지 파일을 첨부합니다(반복 가능).  |
| `--behavior <queue\|steer\|interrupt>` | 활성 회전 전달 모드. 아래 기본값을 참조하세요.     |
| `--no-wait`                            | 완료를 기다리지 않고 즉시 반환합니다. |

**`--behavior` 기본값**:

- 언제 `PASEO_AGENT_ID` 설정됨(에이전트 발신자): 기본값은 다음과 같습니다. `steer`, 이는 실행 중인 턴에 합류하거나 다음으로 돌아갑니다. `queue` 제공자가 조종할 수 없는 경우. 통과하다 `queue` 턴이 끝날 때까지 기다리거나 `interrupt` 멈추고 회전을 교체합니다.
- 인간 껍질에서: 기본값은 다음과 같습니다. `interrupt`. 패스 `steer` 달리기 차례에 참여하려면 (뒤로 돌아갑니다.) `interrupt` 제공자가 조종할 수 없는 경우), 또는 `queue` 턴이 끝날 때까지 기다리기.

```bash
paseo send abc123 "now run the tests"
paseo send abc123 --behavior queue --no-wait "follow up after this turn"
paseo send abc123 --prompt-file review.md --image screenshot.png
```

:::

:::entry[`paseo attach <id>` — 라이브 에이전트 출력 스트리밍 {#paseo-attach}]
별칭: `paseo agent attach <id>`. 에이전트의 기존 타임라인을 인쇄하고 다음 날짜까지 실시간 업데이트를 스트리밍합니다. `Ctrl+C`. `<id>` 전체 에이전트 ID 또는 명확한 접두사를 허용합니다. 와 `--json`, 한 줄에 하나의 JSON 타임라인 항목(NDJSON)을 내보내고 상태 알림을 stderr에 인쇄합니다.

```bash
paseo attach abc123
paseo attach abc123 --json
```

:::

:::entry[`paseo logs <id>` — 에이전트 활동 및 타임라인 보기 {#paseo-logs}]
별칭: `paseo agent logs <id>`. 에이전트에 대해 선별된 타임라인을 표시합니다. `<id>` 전체 에이전트 ID 또는 명확한 접두사를 허용합니다.

| 깃발              | 설명                                                                                                |
| ----------------- | ---------------------------------------------------------------------------------------------------------- |
| `-f, --follow`    | 다음 날짜까지 새 타임라인 항목을 스트리밍하세요. `Ctrl+C`.                                                                |
| `--tail <n>`      | 마지막 보기 `n` 항목. 기본값은 `10` 팔로우 모드에서; 일회성 모드에서 생략하면 전체 기록이 반환됩니다. |
| `--filter <type>` | 항목 필터링 기준 `tools`, `text`, `errors`, `permissions`또는 타임라인 유형 하위 문자열입니다.                  |
| `--since <time>`  | 타임스탬프 또는 그 이후의 항목 표시(예: `2026-01-01T00:00:00Z`).                                 |

와 `--json`, 원샷 모드 반환 `{ agentId, items }` 모드 스트림 NDJSON을 따릅니다.

```bash
paseo logs abc123 --tail 20
paseo logs abc123 -f --filter tools
```

:::

:::entry[`paseo wait <id>` — 에이전트가 완료될 때까지 기다립니다. {#paseo-wait}]
별칭: `paseo agent wait <id>`. 에이전트가 유휴 상태가 되거나, 권한을 요청하거나, 오류가 발생하거나, 도달할 때까지 차단합니다. `--timeout`. 마지막 5개 활동 항목을 인쇄합니다. `idle` or `timeout`.

| 깃발                   | 설명                                                                                         |
| ---------------------- | --------------------------------------------------------------------------------------------------- |
| `--timeout <duration>` | 초 단위의 최대 대기 시간 또는 기간 구문(예: `60`, `30s`, `5m`). 기본값: 제한 없음. |

```bash
paseo wait abc123
paseo wait abc123 --timeout 60
```

:::

:::entry[`paseo inspect <id>` — 에이전트 검사 {#paseo-inspect}]
별칭: `paseo agent inspect <id>`. 자세한 에이전트 메타데이터를 인쇄합니다: ID, 이름, 공급자, 모델, 사고 옵션, 상태, 보관 상태, 모드, `cwd`, 타임스탬프, 마지막 토큰 사용량 및 비용, 기능, 사용 가능한 모드, 보류 중인 권한, 작업 트리 및 상위 에이전트 ID.

```bash
paseo inspect abc123
paseo inspect abc123 --json
```

:::

:::entry[`paseo stop [id]` — 실행 중인 에이전트를 중단합니다. {#paseo-stop}]
별칭: `paseo agent stop [id]`. 실행 중인 에이전트의 활성 턴을 중단합니다. 유휴 에이전트는 작동하지 않습니다. 필요하다 `[id]`, `--all`, or `--cwd`.

| 깃발           | 설명                                                                  |
| -------------- | ---------------------------------------------------------------------------- |
| `--all`        | 호스트에서 보관되지 않은 실행 중인 모든 에이전트를 중단합니다.                       |
| `--cwd <path>` | 보관되지 않은 실행 중인 모든 에이전트를 중단합니다. `<path>` 또는 그 하위 디렉터리. |

```bash
paseo stop abc123
paseo stop --cwd ~/dev/my-app
paseo stop --all
```

:::

:::entry[`paseo archive <id>` — 에이전트 보관 {#paseo-archive}]
별칭: `paseo agent archive <id>`. 에이전트를 일시 삭제하고 활성 목록에서 제거합니다. `<id>` ID, 접두사 또는 이름을 허용합니다. 실패 `AGENT_RUNNING` 실행 중인 에이전트에서 `--force` 통과되었습니다.

| 깃발      | 설명                                    |
| --------- | ---------------------------------------------- |
| `--force` | 실행 중인 에이전트를 보관하기 전에 중단하세요. |

```bash
paseo archive abc123
paseo archive abc123 --force
```

:::

:::entry[`paseo delete [id]` — 에이전트를 영구적으로 삭제합니다 {#paseo-delete}]
별칭: `paseo agent delete [id]`. 필요한 경우 실행 중인 에이전트를 중단하고 데몬 기록에서 영구적으로 제거합니다. 필요하다 `[id]`, `--all`, or `--cwd`.

| 깃발           | 설명                                                               |
| -------------- | ------------------------------------------------------------------------- |
| `--all`        | 보관된 에이전트를 포함하여 호스트의 모든 에이전트를 삭제합니다.                 |
| `--cwd <path>` | 다음 위치의 모든 에이전트(보관된 에이전트 포함) 삭제 `<path>` 또는 그 하위 디렉터리. |

```bash
paseo delete abc123
paseo delete --cwd ~/dev/my-app
```

:::

:::entry[`paseo import <id>` — 공급자 세션 가져오기 {#paseo-import}]
별칭: `paseo agent import <id>`. 기존 공급자 세션 또는 스레드 ID를 Paseo 에이전트로 가져옵니다.

| 깃발                    | 설명                                                                         |
| ----------------------- | ----------------------------------------------------------------------------------- |
| `--provider <provider>` | 에이전트 제공업체 ID(필수)                                                       |
| `--cwd <path>`          | 이를 요구하는 제공자를 위한 작업 디렉토리입니다. 기본값은 현재 디렉터리입니다. |
| `--label <key=value>`   | 가져온 에이전트에 라벨을 추가합니다(반복 가능).                                     |

```bash
paseo import --provider codex --cwd ~/dev/my-app thread_01abc
```

:::

:::entry[`paseo agent <open|mode|reload|detach|update>` — 고급 에이전트 작업 {#paseo-agent}]
추가 에이전트 수명 주기 작업을 관리합니다. `paseo agent` 또한 모든 최상위 에이전트 명령에 대한 하위 명령(`ls`, `run`, `import`, `attach`, `logs`, `stop`, `delete`, `send`, `inspect`, `wait`, `archive`).

| 하위 명령                     | 플래그 및 동작                                                                                                                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `paseo agent open <agent-id>`  | Paseo Desktop에서 기존 에이전트를 엽니다. `--server <server-id>` 로컬 데몬 서버 ID를 재정의합니다.                                                                                                  |
| `paseo agent mode <id> [mode]` | 에이전트의 작동 모드를 전환합니다. 패스 `--list` 변경하는 대신 사용 가능한 모드를 표시합니다.                                                                                                   |
| `paseo agent reload <id>`      | 에이전트에 대한 기본 공급자 프로세스를 다시 시작합니다(ID, 접두사 또는 이름 허용).                                                                                                                    |
| `paseo agent detach <id>`      | 하위 에이전트를 중지하거나 이동하지 않고 독립적으로 만듭니다(ID, 접두사 또는 이름 허용).                                                                                                               |
| `paseo agent update <id>`      | 메타데이터 업데이트(`--name <name>`, `--label <label>`, 반복 가능 또는 쉼표로 구분) 또는 런타임 사고 수준(`--thinking <id>`). 결합하지 마십시오 `--thinking` 와 `--name` or `--label` 한 번의 통화로. |

```bash
paseo agent open abc123
paseo agent mode abc123 --list
paseo agent mode abc123 plan
paseo agent reload abc123
paseo agent detach abc123
paseo agent update abc123 --name "API refactor" --label area=api
paseo agent update abc123 --thinking high
```

:::

## 작업공간, 프로젝트 및 스크립트 {#workspaces-projects-and-scripts}

:::entry[`paseo workspace <create|ls|rename|archive|setup>` — 작업 공간 관리 {#paseo-workspace}]
작업공간을 생성, 나열, 이름 바꾸기, 설정 및 보관합니다.

| 하위 명령                                      | 설명                                                                               |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `paseo workspace create`                        | 관리되는 디렉터리, 로컬 디렉터리 또는 git worktree가 지원하는 작업 공간을 만듭니다.       |
| `paseo workspace ls`                            | 활성 작업공간을 나열합니다. 패스 `--background` 배경 작업 공간을 포함합니다.             |
| `paseo workspace rename <workspace-id> [title]` | 작업공간 제목을 설정하거나 통과하세요. `--reset` 지점 또는 디렉터리 이름으로 되돌리려면       |
| `paseo workspace archive <workspace-id>`        | 작업공간과 해당 세션을 보관합니다. 패스 `--force` 아카이브 경고에도 불구하고 계속 진행합니다. |
| `paseo workspace setup <workspace-id>`          | 작업공간에 대한 작업공간 설정을 허용하고 실행합니다.                                            |

**`workspace create` 플래그**:

| 깃발                                     | 설명                                                                                                                                        |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--isolation <local\|worktree\|managed>` | 백업 격리. 기본값은 `managed` 언제 `--path`, `--project`및 작업 트리 옵션은 모두 생략됩니다. 그 중 하나가 제공되는 경우 필요합니다. |
| `--path <path>`                          | 로컬 디렉터리 또는 소스 git 체크아웃(기본값: 현재 디렉터리) 금지됨 `--isolation managed`.                                         |
| `--project <id>`                         | 작업공간을 소유하기 위한 기존 프로젝트 ID입니다. 금지됨 `--isolation managed`.                                                                    |
| `--title <title>`                        | 사용자에게 표시되는 작업공간 제목입니다.                                                                                                                      |
| `--mode <mode>`                          | 작업 트리 모드: `branch-off` (기본값), `checkout-branch`, or `checkout-pr`. 필요하다 `--isolation worktree`.                                       |
| `--worktree-slug <slug>`                 | 관리형 작업 트리 경로 슬러그. 필요하다 `--isolation worktree`.                                                                                       |
| `--new-branch <name>`                    | 의 새 지점 이름 `--mode branch-off`.                                                                                                           |
| `--base <ref>`                           | 다음에 대한 기본 참조 `--mode branch-off`. 베어 분기는 원격 우선을 해결합니다. 사용하다 `refs/heads/<name>` 로컬 커밋의 경우.                                  |
| `--branch <name>`                        | 기존 지점 `--mode checkout-branch` (해당 모드에서 필요)                                                                              |
| `--pr-number <n>`                        | 다음에 대한 풀 요청 또는 변경 요청 번호 `--mode checkout-pr` (해당 모드에서 필요)                                                            |
| `--forge <forge>`                        | Forge for `--mode checkout-pr` (기본값은 소스 체크아웃의 위조입니다).                                                                          |
| `--background`                           | 기본 목록과 사이드바에서 작업공간을 숨깁니다. 가시성은 생성 시 고정됩니다.                                                         |
| `--no-background`                        | 호출 에이전트로부터 배경 가시성을 상속하는 대신 가시적인 작업 공간을 강제합니다.                                                        |

```bash
paseo workspace create
paseo workspace create --isolation local --path ~/dev/my-app --title main
paseo workspace create --isolation worktree --path ~/dev/my-app --mode branch-off --new-branch feat/auth --base origin/main
paseo workspace ls --background
paseo workspace rename ws_123 "Auth rework"
paseo workspace archive ws_123
```

:::

:::entry[`paseo project <create|ls|rename|delete>` — 프로젝트 관리 {#paseo-project}]
선택한 데몬에 프로젝트 루트를 등록하고 관리합니다.

| 하위 명령                                 | 플래그 및 동작                                                                                                                                                                                                   |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `paseo project create [path]`              | 디렉터리를 프로젝트로 등록합니다. 기본값은 현재 디렉터리입니다(사용 시 데몬-로컬 경로 전달). `--host`).                                                                                                 |
| `paseo project ls`                         | 데몬에 알려진 프로젝트를 나열합니다.                                                                                                                                                                                   |
| `paseo project rename <project-id> [name]` | 사용자 정의 프로젝트 표시 이름을 설정하거나 통과하십시오. `--reset` 디렉토리 이름으로 되돌리려면                                                                                                                                |
| `paseo project delete <project-id>`        | 활성 작업공간을 보관하고, Paseo 관리 작업 트리를 삭제하고, 프로젝트 디렉터리를 삭제하지 않고 프로젝트를 제거하세요. 출구 `1` 와 `PROJECT_REMOVE_BLOCKED` 작업 공간 경고 시 `--force` 통과되었습니다. |

```bash
paseo project create ~/dev/my-app
paseo project ls
paseo project rename prj_0123456789abcdef "My app"
paseo project delete prj_0123456789abcdef --force
```

:::

:::entry[`paseo clone <repo>` — 저장소를 작업 공간에 복제합니다. {#paseo-clone}]
GitHub 복제 `owner/repo` 속기 또는 전체 git 원격 URL을 대상 상위 디렉토리에 연결하고 이를 Paseo 작업공간으로 등록합니다.

| 깃발                      | 설명                                                 |
| ------------------------- | ----------------------------------------------------------- |
| `--dir <path>`            | 복제할 상위 디렉터리입니다(필수).                  |
| `--protocol <https\|ssh>` | 전송 프로토콜 `owner/repo` 속기 저장소. |

```bash
paseo clone getpaseo/paseo --dir ~/dev --protocol ssh
```

:::

:::entry[`paseo script <ls|start|stop>` — 작업 공간 스크립트 관리 {#paseo-script}]
작업공간에 구성된 스크립트와 서비스를 나열, 시작 및 중지합니다. `paseo.json`.

| 하위 명령                  | 설명                                                                                                                      |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `paseo script ls`           | 수명 주기, 감독되는 터미널 ID, 서비스 포트, 로컬 URL(`http://localhost:<port>`) 및 건강. |
| `paseo script start <name>` | Paseo의 관리형 실행 프로그램을 통해 구성된 스크립트를 시작하세요.                                                                      |
| `paseo script stop <name>`  | 감독되는 터미널을 통해 실행 중인 스크립트를 중지합니다.                                                                           |

**공유 선택 플래그**:

| 깃발                         | 설명                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------- |
| `--cwd <path>`               | 작업공간 디렉토리. 기본값은 현재 디렉터리입니다.                      |
| `--workspace <workspace-id>` | 명시적 작업 영역 ID(여러 작업 영역이 디렉터리를 공유하는 경우 필요) |

```bash
paseo script ls --workspace ws_123
paseo script start web
paseo script stop web
```

:::

:::entry[`paseo terminal <ls|create|kill|capture|send-keys>` — 작업 공간 터미널 관리 {#paseo-terminal}]
작업 공간 범위의 PTY 터미널을 생성, 나열, 읽기, 구동 및 종료합니다.

| 하위 명령                                         | 플래그 및 동작                                                                                                                                                                    |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `paseo terminal ls`                                | 터미널을 나열합니다. `--all` 모든 작업 공간에 걸친 목록(충돌 `--cwd` 그리고 `--workspace`); `--workspace <id>` 작업 공간별로 필터링합니다. `--cwd <path>` 디렉토리별로 필터링합니다.         |
| `paseo terminal create`                            | 터미널을 생성합니다. `--workspace <id>` 소유 작업 공간을 설정합니다. `--cwd <path>` 프로세스 디렉토리를 설정합니다(기본값은 작업공간 디렉토리입니다). `--name <name>` 터미널 이름을 지정합니다. |
| `paseo terminal kill <terminal-id>`                | ID, ID 접두사 또는 이름으로 터미널을 종료합니다.                                                                                                                                            |
| `paseo terminal capture <terminal-id>`             | 출력 라인을 캡처합니다. `--start <n>`, `--end <n>`, `-S, --scrollback` (스크롤백의 처음부터 시작), `--ansi` (ANSI 이스케이프 코드 유지), `--json`.                           |
| `paseo terminal send-keys <terminal-id> <keys...>` | 키 토큰 보내기(`Enter`, `C-c`, `Up`, 등) 또는 텍스트. `-l, --literal` 특수 토큰을 해석하지 않고 원시 텍스트를 보냅니다. `--json`.                                              |

```bash
paseo terminal create --workspace ws_123 --name Development
paseo terminal send-keys term_1 -l "npm test"
paseo terminal send-keys term_1 Enter
paseo terminal capture term_1 --scrollback
paseo terminal kill term_1
```

:::

## 일정 및 하트비트 {#schedules-and-heartbeats}

:::entry[`paseo schedule <create|ls|inspect|logs|pause|resume|run-once|update|delete>` — 일정 관리 {#paseo-schedule}]
실행될 때마다 새로운 에이전트를 시작하는 반복 크론 일정을 관리합니다. 실행 작업 영역은 기본적으로 각 실행이 종료될 때 보관됩니다. 통과 `--no-archive-on-finish` to `create` or `update` to [후속 실행 작업 공간 유지](/docs/schedules#keep-run-workspaces) 활성(앱의 **완료 시 보관** 옵션)

| 하위 명령                       | 설명                                                                            |
| -------------------------------- | -------------------------------------------------------------------------------------- |
| `paseo schedule create <prompt>` | 신규 에이전트 일정을 만듭니다.                                                           |
| `paseo schedule ls`              | 신규 에이전트 일정을 나열합니다. 패스 `--all` 기존 에이전트를 대상으로 하는 일정을 포함합니다. |
| `paseo schedule inspect <id>`    | 일정 구성 및 실행 요약을 표시합니다.                                           |
| `paseo schedule logs <id>`       | 일정에 대한 최근 실행 및 출력을 표시합니다.                                            |
| `paseo schedule pause <id>`      | 활성 일정을 일시 중지합니다.                                                              |
| `paseo schedule resume <id>`     | 일시 중지된 일정을 재개합니다.                                                              |
| `paseo schedule run-once <id>`   | 일정의 케이던스를 변경하지 않고 즉시 실행을 한 번 트리거합니다.                     |
| `paseo schedule update <id>`     | 기존 일정을 업데이트합니다.                                                  |
| `paseo schedule delete <id>`     | 일정을 영구적으로 삭제합니다.                                                         |

**`schedule create` 그리고 `schedule update` 플래그**:

| 깃발                      | 가용성       | 설명                                                                           |
| ------------------------- | ------------------ | ------------------------------------------------------------------------------------- |
| `--every <duration>`      | `create`, `update` | Cron 호환 케이던스 사전 설정(예: `5m`, `1h`). 5개 필드 크론으로 컴파일됩니다. |
| `--cron <expr>`           | `create`, `update` | 5개 필드 크론 표현식.                                                           |
| `--timezone <iana>`       | `create`, `update` | 크론 케이던스의 IANA 시간대(기본값) `UTC`). 필요하다 `--cron` on `update`.       |
| `--name <name>`           | `create`, `update` | 일정 이름. 켜기 `update`, 빈 문자열은 이름을 지웁니다.                          |
| `--prompt <text>`         | `update`           | 일정 프롬프트를 교체합니다.                                                          |
| `--provider <provider>`   | `create`, `update` | 제공자 또는 `provider/model` (예를 들어 `codex/gpt-5.4`).                          |
| `--model <model>`         | `update`           | new-agent 대상의 모델 ID입니다.                                                        |
| `--mode <mode>`           | `create`, `update` | 공급자별 작동 모드.                                                   |
| `--thinking <id>`         | `create`           | new-agent 실행을 위한 Thinking 옵션 ID입니다.                                                |
| `--cwd <path>`            | `create`, `update` | 작업 디렉터리(기본값: 현재 디렉터리, 다음과 함께 필요함) `--host`).               |
| `--run-now`               | `create`           | 생성 시 즉시 실행을 시작하세요.                                                  |
| `--archive-on-finish`     | `create`, `update` | 실행이 종료되면 각 실행의 작업 영역을 보관합니다(기본값).                             |
| `--no-archive-on-finish`  | `create`, `update` | 각 실행의 작업 영역과 에이전트를 활성 상태로 유지합니다(**완료 시 보관** 꺼짐).               |
| `--max-runs <n>`          | `create`, `update` | 최대 실행 수.                                                               |
| `--no-max-runs`           | `update`           | 최대 실행 제한을 지웁니다.                                                             |
| `--expires-in <duration>` | `create`, `update` | 상대적 생존 시간(예: `10h`).                                            |
| `--no-expires-in`         | `update`           | 만료 시간을 지웁니다.                                                            |

```bash
paseo schedule create --every 30m --name overnight-refactor --provider codex/gpt-5.4 --cwd ~/dev/my-app --max-runs 16 --expires-in 10h "Continue the refactor."
paseo schedule create --cron "0 9 * * 1-5" --timezone America/New_York --no-archive-on-finish --cwd ~/dev/my-app "Triage overnight CI failures."
paseo schedule update sched_123 --every 10m --no-max-runs
```

:::

:::entry[`paseo heartbeat <create|update|delete>` — 에이전트 하트비트 관리 {#paseo-heartbeat}]
호출 에이전트의 자체 대화로 다시 전송되는 반복 크론 프롬프트를 생성, 업데이트 또는 삭제합니다. 필요하다 `PASEO_AGENT_ID` (Paseo 에이전트 내부에서 실행되어야 함) 하트비트에는 원시 5개 필드가 필요합니다. `--cron` 표현 및 지원하지 않음 `--every`.

| 하위 명령                        | 플래그 및 동작                                                                                             |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `paseo heartbeat create <prompt>` | `--cron <expr>` (필수), `--timezone <iana>`, `--name <name>`, `--max-runs <n>`, `--expires-in <duration>`. |
| `paseo heartbeat update <id>`     | `--cron <expr>` (필수), `--timezone <iana>`. 케이던스만 변경합니다. 타겟과 프롬프트는 고정된 상태로 유지됩니다.           |
| `paseo heartbeat delete <id>`     | 호출 에이전트가 소유한 하트비트를 삭제합니다.                                                                 |

```bash
paseo heartbeat create --cron "*/20 * * * *" --name build-watch "Check CI status and report blockers."
paseo heartbeat update hb_123 --cron "*/10 * * * *"
paseo heartbeat delete hb_123
```

:::

## 데몬과 서버 {#daemon-and-server}

:::entry[`paseo onboard` — 최초 설정 실행 {#paseo-onboard}]
최초 설정을 실행하고, 구성을 유지하고, 로컬 데몬을 시작하고(또는 이미 실행 중인 경우 다시 로드), 페어링 지침을 인쇄합니다. 맨손으로 달리다 `paseo` (or `paseo --relay` / `paseo --no-relay`) 호출 `paseo onboard`. 달리기 `paseo <directory>` 대신 해당 디렉토리에서 Paseo Desktop을 엽니다. 로컬 전용(거부 `--host`).

| 깃발                             | 설명                                                                                                                                                                                                                          |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `--home <path>`                  | 로컬 데몬 홈(기본값 `~/.paseo`).                                                                                                                                                                                              |
| `--listen <listen>`              | 듣기 대상(`host:port`, 포트 또는 Unix 소켓 경로). 와 결합할 수 없습니다. `--port`.                                                                                                                                            |
| `--port <port>`                  | 수신 대기할 TCP 포트(기본값 `6767`). 와 결합할 수 없습니다. `--listen`.                                                                                                                                                          |
| `--relay`                        | 메시지를 표시하지 않고 릴레이 연결을 활성화합니다.                                                                                                                                                                                           |
| `--no-relay`                     | 릴레이 연결을 비활성화하고 페어링 출력을 건너뜁니다.                                                                                                                                                                                    |
| `--no-mcp`                       | 레거시 설정 `daemon.mcp.enabled` to `false`. 다음 경우에는 무시됩니다. `daemon.tools.enabled` 명시적으로 `true` (세트 `daemon.tools.enabled: false` 대신 직접). 외부 HTTP MCP 서버를 비활성화하지 않습니다(`daemon.mcpServer.enabled`). |
| `--hostnames <hosts>`            | 허용되는 호스트 이름(예: 쉼표로 구분) `"myhost,.example.com"`, or `"true"` 무엇이든).                                                                                                                                       |
| `--timeout <seconds>`            | 데몬 준비를 기다리는 최대 시간(기본값) `600`).                                                                                                                                                                           |
| `--voice <ask\|enable\|disable>` | 음성 기능 설정 모드(기본값 `ask`; TTY가 아닌 경우 기본값은 비활성화됨).                                                                                                                                                              |

```bash
paseo onboard --port 6767 --no-relay
paseo ~/dev/my-app
```

:::

:::entry[`paseo daemon <start|run|stop|status|restart|reload|pair|config|set-password>` — 데몬 관리 {#paseo-daemon}]
로컬 및 원격 Paseo 데몬을 제어합니다. 다음에 대한 루트 별칭이 존재합니다. `paseo start`, `paseo status`, `paseo restart`, `paseo reload`, 그리고 `paseo pair` (루트 `paseo run` 그리고 `paseo stop` 에이전트 명령을 유지합니다).

| 하위 명령                              | 범위             | 플래그 및 동작                                                                                                                                                                                                                                                               |
| --------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `paseo daemon start`                    | 로컬(`--home`)  | 다음에서 관리되는 백그라운드 데몬을 시작합니다. `config.json`. 상속된 데몬 설정 환경 재정의를 무시합니다(`PORT`, `PASEO_LISTEN`, 릴레이, 음성, 웹 UI). `--timeout <seconds>` 준비 기한을 설정합니다(기본값 `600`).                                                          |
| `paseo daemon run`                      | 로컬(`--home`)  | 배포를 위해 포그라운드에서 데몬을 실행하고 다음과 같은 환경 재정의를 준수합니다. `PASEO_LISTEN` 그리고 `PASEO_RELAY_ENABLED`. 반품 `already_running` 실제 감독자가 집을 소유하고 있는 경우.                                                                                 |
| `paseo daemon stop`                     | 지역 또는 `--host` | 데몬을 중지합니다. `--timeout <seconds>` (기본값 `15`), `--force` (현지 `--home` 단지; 강제 프로세스 트리 정리를 허용합니다. 와 결합할 수 없다 `--keep-terminals`), `--keep-terminals` (다음 데몬을 위해 터미널을 실행 상태로 둡니다) `--kill-timeout <seconds>` (기본값 `3`). |
| `paseo daemon status`                   | 로컬 또는 `--host` | 로컬 감독자 상태, 게시된 엔드포인트, 구성된 청취 주소, RPC 연결 가능성 및 라이브 릴레이 연결을 보고합니다.                                                                                                                                                                                                                               |
| `paseo daemon restart`                  | 지역 또는 `--host` | 출시 인수를 유지하면서 기존 감독자에게 대체 작업자를 요청합니다. `--timeout <seconds>` (기본값 `600`), `--kill-terminals` (터미널을 보존하는 대신 닫습니다).                                                                              |
| `paseo daemon reload`                   | 지역 또는 `--host` | 런타임 안전성 검증 및 적용 `config.json` 다시 시작하지 않고 변경됩니다. 보고서 `appliedPaths`, `restartRequiredPaths`, 그리고 `overrideControlledPaths`.                                                                                                                         |
| `paseo daemon pair`                     | 지역 또는 `--host` | 페어링 QR 코드, 링크, 중계 연결 URI를 인쇄하세요. 실패 `RELAY_DISABLED` 릴레이가 꺼진 경우를 제외하고 `--relay` 통과되었습니다.                                                                                                                                             |
| `paseo daemon config <get\|set\|unset>` | 로컬(`--home`)  | `config.json`를 읽거나 편집하고 실행 중인 경우 다시 로드하십시오: `get [path]`, `set <path> <value>`(`--string`는 JSON 구문 분석을 방지함), `unset <path>`. `get` 출력에서는 민감한 키 값이 가려집니다. 릴레이 주소는 `host:port`로 저장되며, 실행 중인 데몬이 환경에서 가져오는 [릴레이 설정](/docs/server/remote-access#use-your-own-relay)은 거부됩니다. |
| `paseo daemon set-password`             | 로컬(`--home`)  | 호스트 비밀번호를 대화식으로 설정하거나 변경합니다. 이를 지우려면 `--remove`를 전달하세요. 액세스 제어는 그대로 유지됩니다.                                                                                                                                                                                                                                                   |

```bash
paseo daemon config set daemon.listen 127.0.0.1:6799 --home ~/paseo-test
paseo daemon start --home ~/paseo-test
PASEO_LISTEN=127.0.0.1:6799 PASEO_RELAY_ENABLED=false paseo daemon run --home ~/paseo-test
paseo daemon reload
paseo daemon restart --kill-terminals
paseo daemon stop --keep-terminals
paseo daemon pair --relay
```

:::

## 연결된 호스트 및 액세스 {#connected-hosts-and-access}

:::entry[`paseo host <ls|add|inspect|update|enable|disable|rm>` — 연결된 호스트 관리 {#paseo-host}]
선택한 데몬에 저장된 원격 데몬 연결을 관리합니다. 목표는 다음에 의해 해결됩니다. `registrationId`, 라벨이 아닙니다. 자격 증명은 JSON 출력에서 생략됩니다.

| 하위 명령                             | 플래그 및 동작                                                                                                                                                                                                                      |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `paseo host ls`                        | 비활성화된 항목과 실패한 항목을 포함하여 저장된 호스트 등록을 나열합니다.                                                                                                                                                                   |
| `paseo host add <connection>`          | 호스트 연결 저장(TCP/`host:port`, `ws://`/`wss://`, 소켓/파이프, `ssh://`또는 릴레이/페어링 URL). `--label <name>`, `--meta <key=value>` (반복 가능).                                                                           |
| `paseo host inspect <registration-id>` | 안전한 연결 세부정보, 상태, 복구 지침을 표시합니다.                                                                                                                                                                            |
| `paseo host update <registration-id>`  | 등록 필드 업데이트: `--label <name>`, `--connection <connection>`, `--replace-identity` (변경된 대상 ID 수락), `--meta <key=value>` (반복 가능, 제공된 키 대체) `--remove-meta <key>` (반복 가능). |
| `paseo host enable <registration-id>`  | 비활성화된 호스트 등록을 활성화합니다.                                                                                                                                                                                                    |
| `paseo host disable <registration-id>` | 호스트 등록을 제거하지 않고 비활성화합니다.                                                                                                                                                                                        |
| `paseo host rm <registration-id>`      | 저장된 등록을 제거합니다. 해당 호스트에서 실행 중인 에이전트와 작업 영역은 계속 실행됩니다.                                                                                                                                               |

```bash
paseo host add 'ssh://deploy@build-box' --label build-box --meta team=infra
paseo host ls --json
paseo host update hst_123 --connection 'ssh://deploy@new-box' --replace-identity
paseo host rm hst_123
```

:::

:::entry[`paseo access <status|enable|disable|require-relay-invites|invite|ls|revoke>` — 액세스 제어 관리 {#paseo-access}]
액세스 제어를 켜거나 끄고 계정, 로그인된 장치 및 일회용 초대를 관리합니다. 실행 중인 데몬에 대해 작동하거나 로컬 데몬이 중지되면 `paseo.db`에 대해 직접 작동합니다.

| 하위 명령                           | 플래그 및 동작                                                                                                                                                                                                                         |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `paseo access status`                | 액세스 제어가 켜져 있는지, 초대 전용 릴레이가 켜져 있는지, 어떤 계정을 사용하고 있는지 표시합니다.                                                                                                                                   |
| `paseo access enable`                | 모든 원격 경로에서 저장된 로그인, 초대 또는 호스트 비밀번호가 필요합니다. 또한 초대 전용 릴레이를 켭니다.                                                                                                                       |
| `paseo access disable`               | 로그인이 필요 없이 직접 연결을 허용하세요. 초대 전용 릴레이는 계속 켜져 있으며 호스트 비밀번호가 설정된 경우 여전히 필요합니다.                                                                                                   |
| `paseo access require-relay-invites` | 초대 전용 릴레이를 활성화하고 직접 연결을 그대로 유지하세요. 취소할 수 없습니다.                                                                                                                                                  |
| `paseo access invite`                | 일회용 초대를 만듭니다. `--account <name>`는 새로운 사람을 초대합니다. `--add-device <accountId>`는 기존 계정에 장치를 추가합니다. `--role <collaborator\|owner>`(기본 `collaborator`); `--expires <duration>`(기본 `24h`). |
| `paseo access ls`                    | 계정(`owner`, `collaborator` 또는 `service` 역할 포함), 로그인된 장치 및 보류 중인 초대를 나열합니다.                                                                                                                               |
| `paseo access revoke <id>`           | 계정을 제거하거나(`acc_`), 장치에서 로그아웃하거나(`cred_`), 초대를 취소합니다(`inv_`). 활성 세션을 즉시 연결 해제합니다.                                                                                                        |

```bash
paseo access enable
paseo access invite --account Alex --role collaborator --expires 1h
paseo access invite --add-device owner
paseo access ls
paseo access revoke cred_123
```

:::

:::entry[`paseo permit <ls|allow|deny>` — 권한 요청 관리 {#paseo-permit}]
에이전트의 보류 중인 도구 권한 요청을 나열, 승인 또는 거부합니다.

| 하위 명령                            | 플래그 및 동작                                                                                                                                         |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `paseo permit ls`                     | 에이전트 전반에 걸쳐 보류 중인 모든 권한 요청을 나열합니다.                                                                                                        |
| `paseo permit allow <agent> [req_id]` | 요청을 승인합니다. `--all` 에 대해 보류 중인 모든 요청을 승인합니다. `<agent>`; `--input <json>` 수정된 도구 입력 매개변수를 전달합니다.                            |
| `paseo permit deny <agent> [req_id]`  | 요청을 거부합니다. `--all` 보류 중인 모든 요청을 거부합니다. `<agent>`; `--message <msg>` 거부 이유를 제공합니다. `--interrupt` 거부 후 에이전트를 중지합니다. |

```bash
paseo permit ls
paseo permit allow abc123 --all
paseo permit deny abc123 req_456 --message "Do not push directly" --interrupt
```

:::

## 공급자, 사용법 및 플러그인 {#providers-usage-and-plugins}

:::entry[`paseo provider <ls|models|diagnostic>` — 에이전트 제공자 검사 {#paseo-provider}]
구성된 에이전트 공급자, 사용 가능한 모델 및 데몬 런타임 진단을 검사합니다.

| 하위 명령                             | 플래그 및 동작                                                                                                               |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `paseo provider ls`                    | 구성된 공급자 및 가용성 상태를 나열합니다.                                                                               |
| `paseo provider models <provider>`     | 공급자의 모델을 나열합니다. 패스 `--thinking` 모델당 사고 옵션 ID를 포함합니다.                                          |
| `paseo provider diagnostic <provider>` | 보고서 구성된 명령, 데몬 `PATH` 및 셸, 일치하는 바이너리, 확인된 경로, 버전, 모델 수 및 공급자 상태. |

```bash
paseo provider ls
paseo provider models codex --thinking
paseo provider diagnostic claude --json
```

:::

:::entry[`paseo usage [ls|inspect]` — 계정 사용 보고서 표시 {#paseo-usage}]
호스트의 사용 소스에서 보고된 계정 할당량 및 잔액을 표시합니다. 베어 `paseo usage` 는 다음과 같습니다 `paseo usage ls`. 다음을 제외하고 호스트의 5분 캐시를 사용합니다. `--refresh` 통과되었습니다.

| 하위 명령                        | 플래그 및 동작                                                                                                                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `paseo usage ls`                  | 계정 사용 보고서를 나열합니다. `--agent <id>` 해당 에이전트와 관련된 계정 할당량을 선택합니다(토큰 소비 아님). `--refresh` 캐시를 우회합니다.                                    |
| `paseo usage inspect <report-id>` | 재설정 시간, 잔액, 계획 세부 정보 및 로그인 오류를 포함하여 정확한 불투명 보고서 ID에 대한 전체 보고서를 표시합니다. `--refresh` 캐시를 우회합니다. 와 결합할 수 없습니다. `--agent`. |

```bash
paseo usage
paseo usage ls --agent abc123 --refresh
paseo usage inspect claude:default --json
```

:::

:::entry[`paseo plugin <init|ls|logs|install|update|reload|enable|disable|require|unrequire|remove>` — 플러그인 관리 {#paseo-plugin}]
데몬에서 신뢰할 수 있고 샌드박스 처리되지 않은 플러그인을 스캐폴드하고 관리합니다. `install` 별칭이 있습니다 `add`.

| 하위 명령                      | 플래그 및 동작                                                                                                                                                                                                                                                |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `paseo plugin init <directory>` | 유형 확인이 가능한 로컬 플러그인을 스캐폴드합니다. `--id <id>` 매니페스트 ID를 설정합니다(기본값은 디렉터리 이름). `--server-only` 클라이언트 UI 파일과 React 종속성을 생략합니다.                                                                                               |
| `paseo plugin ls [id]`          | 원격 소스에 접속하지 않고 구성된 플러그인(또는 ID별로 하나의 플러그인)을 나열합니다.                                                                                                                                                                                  |
| `paseo plugin logs <id>`        | 플러그인에 대한 최근 데몬 측 stdout 및 stderr을 표시합니다.                                                                                                                                                                                                           |
| `paseo plugin install <source>` | 별칭은 `add`입니다. 레지스트리(`owner/slug`), 로컬 디렉터리(`./plugin`), Git(`git:owner/repo` 또는 URL, 선택 사항으로 `:subdir`) 또는 `npm:`에서 플러그인을 신뢰하고 설치합니다. `--id <id>`는 런타임 ID를 재정의하고, `--ref <ref>`는 Git 참조를 고정하며, `--path <path>`는 하위 디렉터리를 설정합니다. `--require`는 설치된 플러그인을 [필수](/docs/reference/plugins#required-plugins)로도 지정합니다. |
| `paseo plugin update [id]`      | 업데이트를 검토하고 적용합니다. `--all` 모든 플러그인을 확인합니다. `--check` 설치하지 않고 업데이트를 나열합니다. `--yes` 프롬프트 없이 적용됩니다. `--ref <ref>` Git 참조를 적용합니다. `--version <version>` npm 버전, 태그 또는 범위를 적용합니다.                                |
| `paseo plugin reload <id>`      | 대기열에 있는 플러그인 작업 뒤에 대기하면서 플러그인을 중지하고 다시 시작합니다.                                                                                                                                                                                                     |
| `paseo plugin enable <id>`      | 비활성화된 플러그인을 활성화합니다.                                                                                                                                                                                                                                         |
| `paseo plugin disable <id>`     | 구성을 제거하지 않고 플러그인을 비활성화합니다.                                                                                                                                                                                                              |
| `paseo plugin require <id>`     | 데몬이 시작되고 계속 실행되는 데 필요한 플러그인을 표시합니다. 패스 `--offline` 로컬을 편집하려면 `config.json` 데몬이 중지되었을 때 직접적으로.                                                                                                             |
| `paseo plugin unrequire <id>`   | 플러그인에서 필수 플래그를 지웁니다. 패스 `--offline` 로컬 데몬이 중지되었을 때.                                                                                                                                                                         |
| `paseo plugin remove <id>`      | 데몬에서 플러그인 구성을 제거합니다.                                                                                                                                                                                                                  |

```bash
paseo plugin init ./my-plugin --server-only
paseo plugin install owner/slug
paseo plugin install owner/slug --require
paseo plugin update --all --check
paseo plugin require my-plugin --offline
```

:::

:::entry[`paseo auth <ls|login|start|observe|input|cancel|disconnect|revoke>` — 플러그인 인증 소스 관리 {#paseo-auth}]
플러그인에 로그인하고 관찰하고 연결을 끊습니다. [인증 소스](/docs/reference/plugins#authentication-sources) 선택한 호스트에서. 에이전트 공급자 및 데몬 페어링과 독립적입니다. 동일한 목표를 유지하고 `PASEO_HOME` 로그인 과정 전반에 걸쳐 `PASEO_HOME/cli-client-id` 시도 관찰과 입력을 소유합니다.

| 하위 명령                          | 플래그 및 동작                                                                                                                                                                                                             |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `paseo auth ls`                     | 인증 소스, 메소드 ID, 상태 및 환경 변수 재정의를 나열합니다(`via: "env_override"`, `envKey`).                                                                                                      |
| `paseo auth login <source-id>`      | 대화형 로그인. `--method <method-id>` 둘 이상이 존재할 경우 방법을 선택합니다. `--no-open` 브라우저 링크를 닫힌 상태로 유지하고 설정합니다. `isLocalClient: false` 헤드리스 또는 원격 클라이언트의 경우. Ctrl-C 취소 및 종료 `130`. |
| `paseo auth start <source-id>`      | 비동기적으로 시도를 시작하고 즉시 영수증을 반환합니다. `--method <method-id>`.                                                                                                                                      |
| `paseo auth observe <attempt-id>`   | 현재 시도 스냅샷과 다음 명령을 반환합니다. 패스 `--wait` 완료될 때까지 기다리기(종료 코드 반환 `2` 비대화형 호출자가 입력을 제공해야 하는 경우 인간 터미널에서 대화형 프롬프트를 다시 시작합니다).          |
| `paseo auth input <attempt-id>`     | 프롬프트 입력을 제출합니다(최대 16384자, 후행 줄 끝 하나가 제거됨). `--prompt <prompt-id>` (필수), 그리고 다음 중 하나 `--file <path>` (UTF-8 파일) 또는 `--stdin` (파이프). 위치 인수로 비밀을 전달하지 마십시오.         |
| `paseo auth cancel <attempt-id>`    | 취소를 요청합니다. 보고서 `cancelled`, `terminal`, or `too_late` (종료 코드 `2` 호스트가 자격 증명 저장을 승인하면).                                                                                                   |
| `paseo auth disconnect <source-id>` | 다음에 대한 로컬 저장된 로그인 지우기 `<source-id>`. 기존 세션은 이미 발급된 자격 증명을 유지할 수 있습니다.                                                                                                                  |
| `paseo auth revoke <source-id>`     | 소스가 원격 해지를 지원하는 경우 사용할 수 있습니다. 로컬 로그인을 지우기 전에 원격으로 취소합니다. 원격 취소가 실패하면 로컬 상태를 유지합니다.                                                                        |

**종료 코드**: `0` 성공 또는 활성 원샷 영수증을 위해 `1` 실패, 만료 또는 취소된 시도 또는 명령 오류의 경우 `2` 필요한 비대화형 입력 또는 `too_late` 취소 및 `130` 관찰 또는 방법 선택 중에 Ctrl-C를 사용합니다.

```bash
paseo auth ls
paseo auth login synthetic-auth --no-open
paseo auth start <source-id> --method <method-id> --json
secret-manager read <entry> | paseo auth input <attempt-id> --prompt <prompt-id> --stdin --json
paseo auth observe <attempt-id> --wait --json
paseo auth disconnect <source-id>
```

:::

:::entry[`paseo hooks [agent] [event]` — 사용 중단된 무동작 명령 {#paseo-hooks}]
정리되지 않은 구성에 남아 있는 터미널 에이전트 후크 항목으로 인해 에이전트 세션이 실패하지 않도록 아무 작업도 수행하지 않고 조용히 종료 코드 0을 반환하는 명령으로 유지됩니다. 이제 터미널 에이전트 상태는 OSC 7501을 통해 직접 보고됩니다.

```bash
paseo hooks claude stop
```

:::

## Paseo 허브 {#hub}

:::entry[`paseo hub <login|init|connect|status|disconnect|permissions|projects|export|deploy|run|logout>` — Paseo 허브 관리 {#paseo-hub}]
Paseo Hub로 인증하고, 데몬을 등록하고, 데몬 권한을 관리하고, Hub 트리거를 내보내거나 배포 또는 실행합니다.

| 하위 명령                                    | 플래그 및 동작                                                                                                                                                                                                                                       |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `paseo hub login [origin]`                    | 허브 승인 페이지를 열고 아래에 조직 범위 CLI 자격 증명을 저장합니다. `PASEO_HOME`.                                                                                                                                                           |
| `paseo hub init`                              | 로그인하고, 데몬을 연결하고, 시작 트리거를 작성하는 대화형 TTY 마법사 `.paseo/triggers/`.                                                                                                                                        |
| `paseo hub connect [origin]`                  | 선택한 데몬을 허브에 등록합니다. `--api-key <secret>`, `--permission <permission...>` (등록 중에 데몬 권한 부여)                                                                                                                |
| `paseo hub status`                            | 선택한 데몬의 현재 허브 관계를 표시합니다.                                                                                                                                                                                                     |
| `paseo hub disconnect`                        | 허브에서 데몬의 연결을 끊습니다. `--force` 허브에 알리지 않고 지역 당국을 제거합니다.                                                                                                                                                         |
| `paseo hub permissions <list\|grant\|revoke>` | `list` 부여된 데몬 권한을 표시합니다. `grant <permission>` 그리고 `revoke <permission>` 업데이트하세요(예: `hub.execute`).                                                                                                                         |
| `paseo hub projects`                          | 인증된 조직의 레거시 프로젝트를 나열합니다. `--hub <origin>`, `--api-key <secret>`.                                                                                                                                                          |
| `paseo hub export [directory]`                | 활성 허브 트리거를 트리거당 하나의 YAML 파일로 내보내기(기본 디렉터리: `.paseo/triggers`). `--hub <origin>`, `--api-key <secret>`, `--force` (다른 파일을 덮어씁니다).                                                                           |
| `paseo hub deploy`                            | 검증 및 설치 `.paseo/triggers/*.yml` 저장소 루트에서. `--dry-run` 설치하지 않고 유효성을 검사합니다. `-p, --project <slug>` 레거시 프로젝트 번들을 배포합니다. `--hub <origin>`, `--api-key <secret>`.                                         |
| `paseo hub run [trigger] [prompt]`            | 파견 `manual.run` 방아쇠. `-i, --input <name=value>` (반복 가능), `--prompt-file <path>`, `--actor <name>` (기본값 `paseo-cli`), `--delivery-key <key>` (멱등성 재시도 키), `-p, --project <slug>`, `--hub <origin>`, `--api-key <secret>`. |
| `paseo hub logout`                            | 저장된 Hub CLI 로그인을 제거합니다. `--disconnect-daemon` 또한 동일한 허브에 있는 데몬의 연결을 끊습니다. `--force` 허브에 알리지 않고 데몬 권한을 제거합니다.                                                                                          |

**대상 및 자격 증명 우선순위**: 원본은 다음에서 확인됩니다. `[origin]` / `--hub`, 그러면 `PASEO_HUB_URL`, 활성 저장된 로그인, `https://hub.paseo.sh`. 자격 증명은 다음에서 확인됩니다. `--api-key`, 그러면 `PASEO_HUB_API_KEY`, 정확한 출처와 일치하는 저장된 로그인.

```bash
paseo hub login
paseo hub connect --permission hub.execute
paseo hub deploy --dry-run
paseo hub run deploy -i environment=staging "ship the hotfix"
```

:::

## 전역 옵션 {#global-options}

전역 옵션은 명령 이름 앞이나 뒤에 배치할 수 있습니다.

| 깃발                               | 기본값    | 설명                                                                                                                                                   |
| ---------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-v, --version`                    | —          | CLI 버전을 인쇄하고 종료합니다.                                                                                                                               |
| `-o, --format <table\|json\|yaml>` | `table`    | 출력 형식: `table`, `json`, or `yaml`.                                                                                                                    |
| `--json`                           | `false`    | 별칭 `--format json`.                                                                                                                                    |
| `-q, --quiet`                      | `false`    | 최소 출력(ID만).                                                                                                                                    |
| `--no-headers`                     | `false`    | 테이블 헤더 행을 생략합니다.                                                                                                                                       |
| `--no-color`                       | `false`    | 터미널 출력에서 ANSI 색상을 비활성화합니다.                                                                                                                       |
| `--host <host>`                    | —          | 명시적 데몬 엔드포인트(`host:port`, `ws://`/`wss://`, 유닉스 소켓, 윈도우 파이프, `ssh://`또는 페어링 제안 URL). 재정의 `PASEO_HOST` 그리고 `PASEO_HOME`. |
| `--home <path>`                    | `~/.paseo` | 로컬 데몬 홈 디렉터리. 재정의 `PASEO_HOME` 그리고 `PASEO_HOST`.                                                                                         |

둘 다 통과 `--home` 그리고 `--host`, 플래그 중 하나의 중복이 충돌하거나 둘 다 설정하는 경우 `PASEO_HOME` 그리고 `PASEO_HOST` CLI 플래그가 없으면 실패합니다. `TARGET_AMBIGUOUS`. 로컬 전용 명령(`onboard`, `start`, `daemon run`, `daemon config`, `daemon set-password`) 거부 `--host` 무시하고 `PASEO_HOST`.
