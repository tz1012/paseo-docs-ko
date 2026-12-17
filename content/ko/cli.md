---
title: CLI reference
description: "Paseo CLI reference: manage projects, workspaces, agents, plugins, scripts, schedules, daemons, and permissions from your terminal."
nav: CLI reference
order: 35
category: Orchestration
---

# CLI 참조

Paseo CLI를 사용하면 터미널에서 에이전트를 관리할 수 있습니다. 이는 데몬의 API에 의해 노출되는 것과 동일한 인터페이스이므로 앱에서 수행할 수 있는 모든 작업을 명령줄에서 수행할 수 있습니다.

> **에이전트 오케스트레이션:** 코딩 에이전트에 Paseo CLI를 사용하여 다른 에이전트를 생성하고 관리하도록 지시할 수 있습니다. Paseo는 호출 에이전트를 인식하므로 CLI에서 생성된 에이전트는 MCP에서 생성된 에이전트와 동일한 작업 영역 및 상위 기본값을 얻습니다.

## 빠른 참조

```bash
paseo run "fix the tests"            # Start an agent
paseo ls                             # List running agents
paseo attach <id>                    # Stream agent output
paseo send <id> "also fix linting"   # Send follow-up task
paseo logs <id>                      # View agent timeline
paseo stop <id>                      # Stop an agent
paseo usage                          # Show account quotas and balances
```

## 계정 사용량

호스트의 사용량 소스에서 계정 할당량과 잔액을 표시합니다.

```bash
paseo usage
paseo usage ls --refresh
paseo usage ls --agent <agent-id>
paseo usage inspect <report-id>
paseo usage inspect <report-id> --refresh
```

`paseo usage`는 `paseo usage ls`와 같습니다. 요약은 창과 잔액을 계정별로 그룹화하고 보고서 ID, 소스 및 계정 레이블, 상태, 가져온 시각을 표시합니다. 누락된 값은 `-`로 표시되며, 사용할 수 없거나 실패한 보고서에는 그 이유가 포함됩니다.

목록에서 전체 보고서 ID를 복사해 `inspect`에 전달하면 재설정 시각, 잔액과 단위, 플랜 세부 정보, 제공된 예측, 복구 안내가 포함된 로그인 실패를 확인할 수 있습니다. 보고서 ID는 정확히 일치해야 합니다.

`--agent`는 에이전트와 연결된 계정 할당량을 선택합니다. 해당 에이전트의 토큰 소비량이나 비용을 측정하지는 않습니다. 전체 에이전트 ID를 사용하고 `--agent`를 `inspect`와 함께 사용하지 마세요.

쿼리는 사용할 수 있을 때 호스트의 5분 캐시를 사용합니다. 캐시를 우회하려면 `--refresh`를 추가하세요. [데몬 하나를 선택](#select-one-daemon)하려면 `--host` 또는 `--home`을 사용하세요. 사용량 소스를 지원하지 않는 호스트는 업데이트 안내를 반환합니다.

OpenRouter의 경우 데몬 환경에서 `OPENROUTER_API_KEY`을 설정하여 UTC 기준으로 오늘, 이번 주, 이번 달에 키에 소비된 금액을 표시합니다. 남은 계정 크레딧을 표시하려면 `OPENROUTER_MANAGEMENT_KEY`을 설정하세요. 각 변수는 호스트의 사용량 패널 및 `paseo usage`에 자체 보고서를 추가합니다.

### 스크립트에서 사용하기

```bash
paseo usage ls --json
paseo usage inspect <report-id> --json
paseo usage ls --quiet
```

목록 JSON은 보고서가 없을 때의 `[]`을 포함해 항상 배열입니다. 검사 JSON은 하나의 보고서 항목입니다. 각 항목에는 `id`, `sourceId`, `sourceLabel`, `account`, `fetchedAt`과 중첩된 `report`가 포함됩니다. 데이터에 접근하기 전에 `report.status`를 확인하세요.

| 상태 | 필드 |
| --- | --- |
| `available` | 선택적 `planLabel`, `balances`, `details`가 포함된 `windows` |
| `unavailable` | 만료되거나 거부된 자격 증명 또는 누락된 할당량을 설명하는 `problem` |
| `error` | 실패 메시지인 `error` |

항목에는 `loginErrors`도 포함될 수 있습니다. 구조화된 출력은 숫자 값과 선택적 필드를 보존합니다. 표준 `--format yaml`, `--no-headers`, `--no-color` 옵션을 지원하며, `--quiet`은 전체 보고서 ID를 출력합니다.

완료된 쿼리는 개별 보고서를 사용할 수 없거나 가져오지 못했을 때도 상태 `0`으로 종료됩니다. 연결 또는 요청 실패, 지원하지 않는 호스트, 알 수 없는 보고서 ID, 충돌하는 선택자는 상태 `1`로 종료되고 오류를 stderr에 기록합니다. 결과가 비어 있으면 사람이 읽는 출력에 **사용량 보고서가 반환되지 않았습니다**가 표시됩니다. 이는 모든 소스에서 계정 검색에 성공했다는 의미가 아닙니다.

## 연결된 호스트

`--host`는 저장된 연결을 관리할 데몬을 선택합니다. 등록에는 레이블이 아니라
`registrationId`를 사용합니다.

```sh
paseo --host localhost:6767 host add 'ssh://deploy@build-box' --label build-box --meta team=infra
paseo --host localhost:6767 host ls --json
paseo --host localhost:6767 host inspect hst_123
paseo --host localhost:6767 host update hst_123 --meta team=tools --remove-meta obsolete
paseo --host localhost:6767 host update hst_123 --connection 'ssh://deploy@new-address'
paseo --host localhost:6767 host disable hst_123
paseo --host localhost:6767 host enable hst_123
paseo --host localhost:6767 host rm hst_123
```

추가 작업은 TCP/호스트와 포트, `ws://`/`wss://`, 로컬 소켓/파이프, SSH 및 릴레이/페어링 URL을
받습니다. SSH는 이미 실행 중인 데몬에 연결합니다. 데몬에 비밀번호가 필요하면 SSH URI에
`?password=...`를 추가하세요(`daemonPort` 뒤에는 `&password=...`). 연결할 수 없는 대상도 저장되며
자동으로 재시도합니다. `ls`에는 비활성화되었거나 실패한 호스트도 포함됩니다. `inspect`에는 안전한
연결 세부정보와 복구 안내가 포함됩니다. JSON 출력에는 연결 자격 증명이 절대 포함되지 않습니다.

`update --meta`는 지정한 키를 교체하고 `--remove-meta`는 키를 제거합니다. 연결을 교체해도 고정된
데몬 ID는 유지됩니다. 대상이 변경되었음을 확인한 뒤에만 `--connection`과 함께
`--replace-identity`를 추가하세요. `rm`은 저장된 연결을 제거하지만 해당 호스트의 에이전트와
작업공간은 계속 실행됩니다.

## 공급자 진단

데몬에게 실제로 사용하는 공급자 환경을 검사하도록 요청하세요.

```bash
paseo provider diagnostic claude
paseo provider diagnostic codex --json
paseo --host devbox:6767 provider diagnostic opencode
```

진단에는 구성된 명령, 데몬 `PATH` 및 셸, 일치하는 바이너리, 확인된 경로, 버전, 모델 수, 공급자 상태가 포함됩니다. 원격 데몬에는 전역 `--host` 옵션을 사용하세요. 이는 **설정 → 호스트 → 공급자 → 해당 공급자 → 진단 보고서**에 표시되는 것과 같은 진단입니다.

## 에이전트 실행 중

작업으로 새 에이전트를 시작하려면 `paseo run`을 사용하세요.

```bash
paseo run "implement user authentication"
paseo run --provider codex "refactor the API layer"
paseo run --no-wait "run the focused test suite"
paseo run --output-schema schema.json "name this branch"
paseo run --new-workspace worktree --worktree-mode branch-off --new-branch feature/x --base origin/main "implement feature X"
paseo run --workspace <workspace-id> "review the current diff"
paseo run --output-schema schema.json "extract release notes"
paseo run --output-schema '{"type":"object","properties":{"summary":{"type":"string"}},"required":["summary"]}' "summarize release notes"
```

휴먼 셸에서 `paseo run`은 현재 디렉터리에 대한 새 로컬 작업 공간을 만듭니다. 기존 작업 영역에 에이전트를 추가하려면 `--workspace <id>`을 사용하고, 실행을 위한 별도의 작업 영역을 명시적으로 생성하려면 `--new-workspace local|worktree`을 사용하세요.

작업 트리 생성에는 `--worktree-mode branch-off|checkout-branch|checkout-pr`과 일치하는 `--new-branch`/`--base`, `--branch` 또는 `--pr-number`/`--forge` 옵션이 허용됩니다. 관리되는 디렉터리 슬러그를 선택하려면 `--worktree-slug`을 사용하세요.

기존 Paseo 에이전트가 동일한 명령을 실행하면 Paseo는 `PASEO_AGENT_ID`을 통해 이를 인식합니다. 명시적인 배치가 없으면 새 에이전트는 동일한 작업 영역에서 하위 에이전트가 됩니다. `--workspace`은 상위를 변경하지 않고 해당 하위 에이전트를 다른 곳에 배치할 수 있습니다.

일치하는 JSON 출력만 반환하려면 `--output-schema`을 사용하세요. 스키마 파일 경로 또는 인라인 JSON 스키마 개체를 전달할 수 있습니다. 이 모드는 `--no-wait`와 함께 사용할 수 없습니다.

기본적으로 `paseo run`은 완료될 때까지 기다립니다. 에이전트가 계속 실행되는 동안 즉시 반환하려면 `paseo send`와 같은 `--no-wait` 플래그를 사용하세요.

이전 `run --background`와 `-d` 별칭도 여전히 `--no-wait`를 의미합니다. 이 별칭은 사용 중단됐고 도움말에 표시되지 않으며 stderr에 경고를 출력합니다. 스크립트에서는 `--no-wait`를 사용하세요. 작업공간 표시 여부는 `workspace create --background`로 별도로 선택합니다. 이번 릴리스에서 `run --background`의 용도가 바뀌지는 않습니다.

## 프로젝트

현재 디렉터리를 프로젝트로 등록한 다음 데몬에 알려진 프로젝트를 나열합니다.

```bash
cd ~/dev/my-app
paseo project create
paseo project ls
```

`paseo project ls`에서 확인한 프로젝트 ID로 프로젝트 이름을 바꾸거나, 이름을 초기화하거나, 프로젝트를 삭제할 수 있습니다.

```bash
paseo project rename <project-id> "My app"
paseo project rename <project-id> --reset
paseo project delete <project-id> [--force]
```

`--reset`은 프로젝트 디렉터리에서 파생한 이름으로 복원합니다. 프로젝트를 삭제하면 활성 작업공간을 보관하고, Paseo가 관리하는 작업 트리를 폐기하며, 프로젝트 디렉터리는 삭제하지 않은 채 Paseo에서 프로젝트를 제거합니다. 활성 작업공간에서 경고(예: 커밋되지 않은 변경 사항, 실행 중인 에이전트 또는 플러그인 가드)가 하나라도 발생하면 `project delete`는 아무것도 변경하지 않고 `PROJECT_REMOVE_BLOCKED`와 함께 종료 코드 `1`로 끝납니다. 그래도 제거하려면 `--force`를 전달하세요.

로컬 데몬에서 `paseo project create [path]`은 기본적으로 현재 디렉터리를 사용하며 CLI 머신을 기준으로 상대 경로를 해석합니다. 전역 `--host` 옵션 또는 `PASEO_HOST`를 사용할 때는 대상 데몬이 접근할 수 있는 경로를 지정하세요.

```bash
paseo --host devbox:6767 project create /srv/repos/api
```

원격 데몬은 자체 머신을 기준으로 이 경로를 해석합니다. 프로젝트가 작업 디렉터리와 세션을 그룹화하는 방식은 [작업공간](/docs/workspaces)을 참조하세요.

## 작업공간

에이전트를 시작하기 전에 파일을 준비하려면 독립적으로 작업공간을 만드세요.

```bash
paseo workspace create --isolation local --path ~/dev/my-app --title main

paseo workspace create \
  --isolation worktree \
  --path ~/dev/my-app \
  --mode branch-off \
  --new-branch feature/auth \
  --worktree-slug feature-auth \
  --base origin/main

paseo workspace create \
  --isolation worktree \
  --path ~/dev/my-app \
  --mode checkout-branch \
  --branch feature/existing \
  --worktree-slug existing-copy

paseo workspace create \
  --isolation worktree \
  --path ~/dev/my-app \
  --mode checkout-pr \
  --pr-number 2186
```

기본 검색에서 작업공간을 숨기려면 `--background`를 추가하세요. 해당 에이전트와 터미널에는 일반적인 기록, 지속성, 훅, 재시작 복구가 그대로 적용됩니다. `--no-background`는 호출자 작업공간으로부터의 상속을 명시적으로 재정의합니다. 생략하면 Paseo 에이전트가 실행할 때는 상속하고 사람의 셸에서 실행할 때는 기본값이 false입니다. 표시 여부는 생성할 때만 정할 수 있습니다.

```bash
paseo workspace create --isolation local --background --path /path/to/repo
paseo run --workspace <workspace-id> --no-wait "review the checkout flow"
```

정확한 작업공간 및 에이전트 ID를 사용하면 목록 표시 여부와 관계없이 접근할 수 있습니다.

그런 다음 이를 나열하거나 사용하거나 이름을 변경하거나 보관하세요.

```bash
paseo workspace ls
paseo workspace ls --background               # Also include background workspaces
paseo run --workspace <workspace-id> "implement authentication"
paseo workspace rename <workspace-id> "Auth rework"
paseo workspace rename <workspace-id> --reset   # back to the branch or directory name
paseo workspace archive <workspace-id>
```

에이전트 세션 안에서 `PASEO_WORKSPACE_ID`에는 에이전트 자체의 작업공간 ID가 들어 있습니다. 따라서 여러 작업공간이 해당 디렉터리를 공유하더라도 에이전트가 `paseo workspace rename "$PASEO_WORKSPACE_ID" "Auth rework"` 또는 `paseo workspace archive "$PASEO_WORKSPACE_ID"`를 실행할 수 있습니다.

Paseo가 소스 체크아웃에서 forge(코드 호스팅 서비스)를 식별할 수 없는 경우 PR 체크아웃에 `--forge <name>`을 추가하세요. 설정 후크 및 서비스는 [Git 작업 트리](/docs/worktrees)를 참조하세요.

## 터미널

여러 작업공간이 하나의 디렉터리를 공유하는 경우 작업공간 ID를 사용하세요.

```bash
paseo terminal create --workspace <workspace-id> --name Development
paseo terminal ls --workspace <workspace-id> --json
paseo terminal send-keys <terminal-id> -l "echo ready"
paseo terminal send-keys <terminal-id> Enter
paseo terminal capture <terminal-id>
paseo terminal kill <terminal-id>
```

기본적으로 작업공간 디렉터리에서 터미널을 생성합니다. 해당 작업공간을 소유자로 유지하면서 프로세스 디렉터리를 바꾸려면 `--cwd <absolute-path>`를 추가하세요. 알 수 없거나 보관된 작업공간 ID를 지정하면 실패합니다.

`--workspace`가 없으면 생성 시 `--cwd` 또는 현재 디렉터리의 프로젝트를 열고 가장 오래된 활성 작업공간을 재사용합니다. 목록 조회 시 `--workspace`가 없으면 `--cwd` 또는 현재 디렉터리로 필터링하며 여러 작업공간이 포함될 수 있습니다. `ls --all`은 호스트의 모든 터미널을 나열하며 디렉터리 또는 작업공간 필터와 함께 사용할 수 없습니다.

생성 및 목록 결과에는 `id`, `name`, `cwd`, `workspaceId`가 포함됩니다. 구조화된 출력에는 `--json`을 사용하고, 다른 데몬을 대상으로 하려면 전역 `--host` 옵션을 사용하세요. 이 명령에는 [작업공간 터미널 API](/docs/sdk/reference#clientterminals)를 지원하는 호스트가 필요하며, 오래된 호스트는 업데이트 안내를 반환합니다.

## 작업공간 스크립트

작업공간의 `paseo.json`에 구성된 스크립트를 나열하고 시작하고 중지합니다.

```bash
paseo script ls
paseo script start web
paseo script stop web
```

기본적으로 Paseo는 현재 디렉토리가 있는 작업공간을 선택합니다. `--cwd <path>`을 전달하여 다른 디렉터리를 선택하거나, 디렉터리에 여러 작업 공간이 있는 경우 `--workspace <workspace-id>`을 전달합니다. 다른 데몬을 대상으로 하려면 전역 `--host` 옵션을 사용하세요. 이러한 명령은 `--json`과 같은 표준 출력 옵션도 허용합니다.

출력에는 각 스크립트의 수명 주기와 감독되는 터미널 ID가 포함됩니다. 서비스에는 할당된 포트, 프록시 URL 및 상태도 포함됩니다. `paseo.json` 구성은 [Git 작업 트리](/docs/worktrees#scripts-and-services)를 참조하세요.

## 플러그인

> **추가하는 모든 플러그인을 신뢰하세요.** `paseo plugin add`와 `paseo plugin install`은 “이 코드베이스를 신뢰합니다.”라는 의미입니다. 플러그인 서버 코드와 Git 준비 명령은 데몬 호스트에서 데몬 사용자의 권한으로 샌드박스 없이 실행되며, 클라이언트 기여는 Paseo 내부에서 실행됩니다. 종속성과 향후 업데이트도 이 결정에 포함됩니다. 전역 `--host` 옵션을 사용하면 명령은 원격 데몬 호스트에서 실행됩니다.

데몬에서 신뢰할 수 있는 플러그인을 만들고 관리합니다.

```bash
paseo plugin init ./plugin
paseo plugin init ./plugin --server-only
paseo plugin install ./plugin
paseo plugin add owner/slug
paseo plugin add git:owner/repository
paseo plugin add https://gitlab.com/group/repository.git --ref main
paseo plugin add git:owner/monorepo:plugins/review
paseo plugin ls [id]
paseo plugin update my-plugin
paseo plugin update --all
paseo plugin reload my-plugin
paseo plugin logs my-plugin
paseo plugin disable my-plugin
paseo plugin enable my-plugin
paseo plugin remove my-plugin
```

`paseo plugin reload <id>`는 다시 로드 작업 자체의 결과를 보고합니다. 데몬이 플러그인을 중지하고
시작하는 동안 시간이 얼마나 걸리든 기다리며, 데몬의 다른 플러그인 작업 뒤에서 대기합니다.
명령을 취소하거나 연결이 끊겨도 데몬의 작업은 중지되지 않으며, 목록이나 로그 항목만으로는 취소된
다시 로드 작업의 결과를 확정할 수 없습니다. [플러그인 참조](/docs/plugins/reference)에서 이러한
중간 상태를 다룹니다. 다시 로드를 한 번 더 실행해야 결과를 보고받을 수 있습니다. 진행 중인 작업
뒤에서 기다린 다음 플러그인을 다시 한 번 중지하고 시작합니다.

단순 `owner/slug`는 검토된 레지스트리 목록을 설치합니다. GitHub 소스에는 `git:owner/repository`를,
로컬 디렉터리에는 `./plugin`을 사용하세요. 모노레포의 플러그인에는 `:<directory>`를 덧붙이세요.

`paseo plugin ls [id]`는 원격에 연결하지 않습니다. `paseo plugin logs <id>`는 플러그인의 최근 데몬 측 stdout과 stderr을 반환합니다. 구조화된 항목을 받으려면 `--json`을 추가하고, 다른 데몬을 대상으로 하려면 `paseo --host <target> plugin logs <id>`를 실행하세요. 설치, 신뢰, 수명 주기, 로그 보존 동작은 [플러그인 참조](/docs/plugins/reference)를 확인하세요.

## 에이전트 나열

```bash
paseo ls                    # Non-archived agents in active workspaces
paseo ls -a                 # Also include archived and background agents, with a BACKGROUND column
paseo ls -g                 # Non-archived agents across all workspaces
paseo ls -a -g --json       # All agents, including archived, as JSON
paseo ls --background       # Also include background agents and agents in background workspaces
```

## 스트리밍 출력

에이전트의 출력을 실시간으로 스트리밍하려면 `paseo attach`을 사용하세요.

```bash
paseo attach abc123   # Attach to agent (Ctrl+C to detach)
```

에이전트 ID는 단축할 수 있으며, `abc`이 명확하면 작동합니다.

## 메시지 보내기

실행 중이거나 유휴 상태인 에이전트에 후속 작업을 보냅니다.

`paseo ls`에서 수신자의 에이전트 ID를 사용하거나 [에이전트 탭에서 복사](/docs/orchestration-workflows#send-a-prompt-to-another-agent)하세요.

```bash
paseo send <id> "now run the tests"
paseo send <id> --image screenshot.png "what's wrong here?"
paseo send <id> --no-wait "run this task"
paseo send <id> --behavior interrupt "stop and do this instead"
```

메시지를 기다릴 수 없는 경우가 아니면 `--behavior`을 그대로 두세요. 기본값은 보내는 사람에 따라 다릅니다.

- 에이전트(`PASEO_AGENT_ID` 집합)에서는 기본값이 `queue`입니다. 메시지는 수신자의 실행 차례가 끝날 때까지 기다립니다. `--behavior steer`은 실행 중인 차례에 메시지를 추가하고, `--behavior interrupt`은 차례를 중지하고 메시지와 함께 새 차례를 시작합니다. 조종 또는 인터럽트는 이전에 대기열에 넣은 메시지도 순서대로 전달합니다.
- 개인의 경우 기본값은 `interrupt`입니다. `--behavior steer`은 대신 실행 중인 차례에 메시지를 추가합니다.

수신자의 제공자가 조종할 수 없는 경우 `steer`은 대신 달리기 회전을 중단합니다. `--no-wait`을 사용하면 에이전트의 메시지에 어떤 일이 발생했는지, 그리고 현재 대기열에 있는 메시지를 전달하는 방법이 출력에 표시됩니다.

## 로그 보기

```bash
paseo logs <id>                  # Full timeline
paseo logs <id> -f               # Follow (streaming)
paseo logs <id> --tail 10        # Last 10 entries
paseo logs <id> --filter tools   # Only tool calls
```

## 에이전트를 기다리는 중

에이전트가 현재 작업을 완료할 때까지 차단합니다.

```bash
paseo wait <id>
paseo wait <id> --timeout 60   # 60 second timeout
```

스크립트에서 또는 한 에이전트가 다른 에이전트를 기다려야 할 때 유용합니다.

## 일정

크론 일정에 따라 에이전트를 실행합니다. CLI는 또한 간단한 케이던스 사전 설정을 허용하고 이를 cron으로 컴파일합니다. 전체 참조는 [CLI의 일정](/docs/schedules-cli)을 참조하세요.

```bash
paseo schedule create --every 30m --cwd ~/dev/my-app "Continue the refactor and leave a note."
paseo schedule ls
paseo schedule pause <id>
```

## 권한

에이전트는 특정 작업에 대한 권한을 요청할 수 있습니다. CLI에서 다음을 관리하세요.

```bash
paseo permit ls                # List pending requests
paseo permit allow <id>        # Allow all pending for agent
paseo permit deny <id> --all   # Deny all pending
```

## 에이전트 모드

에이전트의 작동 모드를 변경합니다(공급업체별).

```bash
paseo agent mode <id> --list   # Show available modes
paseo agent mode <id> bypass   # Set bypass mode
paseo agent mode <id> plan     # Set plan mode
paseo agent detach <id>        # Make a subagent top-level
```

분리는 생성 플래그가 아닌 명시적인 수명 주기 작업입니다. 에이전트는 계속 실행됩니다. 상위와의 관계만 변경됩니다.

## 데몬 관리

인스턴스를 한 번 정의한 다음 저장된 구성을 시작하세요.

```bash
paseo daemon config set daemon.listen 127.0.0.1:6799 --home ~/paseo-test
paseo daemon config set daemon.relay.enabled false --home ~/paseo-test
paseo daemon start --home ~/paseo-test
paseo project ls --home ~/paseo-test
paseo daemon restart --home ~/paseo-test
paseo daemon stop --home ~/paseo-test
```

`start`는 백그라운드에서 실행되며 실제 수신 주소와 슈퍼바이저 PID를 보고합니다. 홈 선택과 `--timeout <seconds>`(기본값 600)만 허용합니다. 대기 시간이 초과되어도 슈퍼바이저는 계속 실행됩니다. 출력된 상태, 로그, 중지 안내를 사용하세요. 준비되기 전에 워커가 종료되면 시작에 실패합니다.

`restart`는 기존 슈퍼바이저에 대체 워커를 요청합니다. 파일을 다시 읽고 슈퍼바이저의 원래 환경과 인수를 유지합니다. 성공은 서로 다른 워커가 준비되었음을 확인하며, 홈 대상의 주소가 바뀌었다면 새 주소를 따릅니다. 중지된 데몬을 시작하거나 슈퍼바이저 바이너리를 새로 고치지는 않습니다. 시간 초과는 요청의 승인 여부를 보고하지만 재연결 실패 이유를 입증하지는 않습니다.

`stop --home`은 해당 로컬 슈퍼바이저가 종료될 때까지 기다립니다. POSIX에서는 TCP 엔드포인트에 연결하지 않고 슈퍼바이저에 신호를 보냅니다. Windows에서는 준비된 데몬의 종료 RPC를 사용하며, 바인딩되지 않은 인스턴스에는 명시적인 `--force`가 필요합니다. `--force`를 사용하면 정상 종료 시간 초과(기본값 15초) 뒤에 프로세스 트리를 강제로 정리할 수 있습니다. `stop --host`는 **종료 요청됨**만 보고하며 원격 프로세스 종료를 확인하지 않습니다. 캡처한 슈퍼바이저가 종료된 뒤 서비스 관리자가 다른 인스턴스를 시작할 수 있습니다.

`status`는 로컬 슈퍼바이저 상태, 게시된 엔드포인트, 구성된 주소, RPC 도달 가능성을 구분합니다. 중지된 홈은 구성된 주소에서 탐색하지 않습니다. 바인딩되지 않은 실행 중 슈퍼바이저는 **준비되지 않음** 상태입니다. 인증된 로컬 연결이 열린 상태에서 상태 세부 정보 시간이 초과되면 결과는 `reachable`로 유지되며 세부 정보를 사용할 수 없다는 설명이 붙습니다. 워커와 공급자 필드는 생략됩니다. 명시적인 `--host` 쿼리는 상태 요청에 실패하면 여전히 실패합니다.

`reload`는 파일을 검증하고 런타임에 안전한 변경을 적용한 다음 `appliedPaths`, `restartRequiredPaths`, `overrideControlledPaths`를 보고합니다. 암시적으로 재시작하지 않습니다. 구조화된 결과에는 `--json` 또는 `--format yaml`을 사용하세요. 기능이 없는 이전 호스트는 업데이트가 필요하다고 보고합니다.

루트 별칭 `start`, `status`, `restart`, `reload`, `pair`는 `daemon`과 같은 명령을 사용합니다. 루트 `run`과 `stop`은 에이전트 작업으로 유지됩니다.

### 포그라운드 배포 및 마이그레이션

포그라운드 배포 명령에는 환경 재정의를 사용하세요.

```bash
PASEO_LISTEN=127.0.0.1:6799 PASEO_RELAY_ENABLED=false paseo daemon run --home ~/paseo-test
```

슈퍼바이저가 종료되거나 사용자가 취소할 때까지 연결된 상태를 유지하며 준비 시간 초과는 없습니다. 워커를 재시작해도 이러한 실행 입력을 유지합니다. 입력을 변경하려면 배포를 중지하고 다시 시작하세요. 홈에 이미 실행 중인 슈퍼바이저가 있으면 `run`은 포그라운드 프로세스를 소유하거나 시작하지 않고 `already_running`을 반환합니다.

관리형 `start`는 `PORT`, `PASEO_LISTEN`, 릴레이, 음성, 웹 UI 설정을 비롯해 상속된 데몬 설정 재정의를 무시합니다. 공급자 자격 증명과 실행 파일/런타임 제어는 유지합니다. `start --foreground`는 제거되었습니다. `daemon run`을 사용하세요. `--port`, `--no-relay`, `--web-ui` 같은 이전 start/restart 구성 플래그는 부작용이 발생하기 전에 실패하고 그에 해당하는 `config set` 마이그레이션을 안내합니다. [구성 편집](/docs/configuration#apply-changes)을 참조하세요.

### 데몬 하나 선택하기

데몬에 연결되는 모든 CLI 명령은 명령 앞이나 뒤에 전역 `--home` 또는 `--host`를 허용합니다. 홈은 로컬 슈퍼바이저가 게시한 엔드포인트를 선택하고, 호스트는 명시적인 엔드포인트를 선택합니다. 구성된 주소나 기본 포트로 대체하지 않습니다.

| 선택자                                      | 결과                                                        |
| ------------------------------------------- | ----------------------------------------------------------- |
| `--home`                                    | 두 환경 선택자를 모두 재정의하는 해당 로컬 홈               |
| `--host`                                    | 두 환경 선택자를 모두 재정의하는 해당 엔드포인트             |
| 두 플래그 모두 또는 충돌하는 중복 플래그    | `TARGET_AMBIGUOUS`                                          |
| `PASEO_HOME` 또는 `PASEO_HOST` 중 하나만    | 해당 대상                                                    |
| 플래그 없이 두 환경 선택자 모두             | `TARGET_AMBIGUOUS`                                          |
| 둘 다 없음                                  | 기본 로컬 홈 `~/.paseo`                                     |

로컬 전용 `start`, `daemon run`, `config`, `onboard`, `set-password`는 명시적인 `--host`를 거부하고 `PASEO_HOST`를 무시합니다. 엔드포인트 작업은 TCP, Unix 소켓, Windows 파이프, SSH, 페어링 제안 전송을 계속 지원합니다. 컨테이너를 제어하는 호스트 측 CLI에는 `--host` 또는 `PASEO_HOST`가 필요합니다.

릴레이 페어링 연결은 초기 핸드셰이크에 최대 90초를 허용합니다.

## 허브

```bash
paseo hub login [url]          # Approve and store organization-scoped CLI access
paseo hub init                 # Create and optionally deploy a starter trigger here
paseo hub connect [url]        # Enroll this daemon using CLI access
paseo hub projects             # List legacy projects in the authenticated organization
paseo hub status               # Show the current Hub relationship
paseo hub permissions list     # Show what this Hub may do on this daemon
paseo hub permissions grant hub.execute    # Let Hub automations run agents here
paseo hub permissions revoke hub.execute   # Take it back
paseo hub disconnect           # End it
paseo hub deploy               # Validate and install .paseo/triggers/*.yml
paseo hub deploy --dry-run     # Validate without installing
paseo hub deploy -p <project>   # Deploy an existing legacy project bundle
paseo hub run <trigger> [prompt]  # Start a manual.run trigger
paseo hub logout               # Remove the active stored CLI login
```

저장소 루트에서 `paseo hub deploy`을 실행합니다. 기본적으로 모든 직접 `.paseo/triggers/*.yml` 파일을 결정적 경로 순서로 읽고 한 번에 하나씩 설치하기 전에 모든 트리거의 유효성을 검사합니다.

이전 설치가 성공한 후 설치가 실패하면 오류에 설치된 파일이 나열됩니다. `--dry-run`은 개정을 생성하거나 활성화하지 않고 유효성을 검사합니다. 기존 레거시 프로젝트 번들의 경우 `-p, --project <slug>`을 전달합니다.

`paseo hub login`은 Hub 승인 페이지를 열고 `PASEO_HOME` 아래에 조직 범위 CLI 자격 증명을 저장합니다. 대화형 터미널에서는 이 데몬 연결을 제안하고(기본값 yes) `hub.execute` 부여 여부(기본값 no)를 별도로 묻습니다.

`--json` 및 TTY 이외의 로그인은 메시지를 표시하지 않습니다. 저장된 CLI 로그인은 `connect`에 의해 생성된 데몬 관계와 별도로 유지됩니다.

`paseo hub init`에는 TTY가 필요하며, 필요에 따라 로그인하여 데몬을 연결하고 준비된 통합을 선택합니다(또는 준비된 통합이 없으면 **Hub → 앱**으로 보냅니다). 그런 다음 선택 가능한 모델과 하나 이상의 실행 모드를 모두 노출하는 데몬에서 활성화된 공급자를 묻는 메시지를 표시합니다.

제로 실행 모드(예: Pi)를 보고하는 공급자는 `paseo hub init`으로 필터링되지만 여전히 Hub 대시보드나 `.paseo/triggers/*.yml`에서 구성하고 `paseo hub deploy`을 사용하여 배포할 수 있습니다.

다음으로 설정은 허용된 발신자 ID(GitHub 사용자 이름, Slack 회원 ID 또는 Discord 사용자 ID)를 요청하고, 연결된 데몬에 대해 트리거를 검증하고, `.paseo/triggers/<provider>-help.yml`을 쓰고 배포 여부를 묻습니다. 기존 시작 파일을 바꾸려면 다른 트리거 파일을 유지하면서 확인이 필요합니다. [생성된 스타터 트리거](/docs/hub/configuration#generated-starter-trigger)를 참조하세요.

`paseo hub run`은 `manual.run` 이벤트가 있는 트리거를 시작합니다.

```bash
paseo hub run triage
paseo hub run deploy -i environment=staging "ship the hotfix"
RUN_ID=$(paseo hub run triage --prompt-file report.md --quiet)
```

선언된 입력은 입력마다 한 번씩 `-i name=value`로 설정하세요. 값에는 공백을 넣을 수 없습니다. 자유 형식 텍스트는 프롬프트나 `--prompt-file`에 넣으세요. Hub는 입력과 프롬프트를 하나의 문자열로 받으므로 `${{ paseo.prompt }}`는 `name=value` 쌍으로 시작하며, 프롬프트나 프롬프트 파일 시작 부분의 쌍도 입력을 설정합니다. 이 텍스트를 신뢰할 수 없다면 선언된 모든 입력을 `-i`로 설정하세요. Hub는 두 번째 값을 거부합니다. 터미널에서는 트리거를 생략해 하나를 선택하고, 입력하지 않은 필수 값에 답할 수 있습니다. TTY가 아닌 실행과 `--json`, `--quiet` 실행에서는 메시지를 표시하지 않습니다.

Hub가 실행을 수락하면 명령은 `0`으로 종료됩니다. 실행이 끝날 때까지 기다리지는 않습니다. Hub의 **활동**에서 진행 상황을 확인하세요. CI에서는 `PASEO_HUB_URL`과 `PASEO_HUB_API_KEY`를 설정하세요. 키에는 `runs:dispatch`가 필요합니다. 실행 시작 전에 `-i` 이름을 확인하려면 `configuration:validate`도 추가하세요. 발신자 이름은 `paseo-cli`입니다. 트리거의 `filters.from_users`가 발신자를 제한한다면 `--actor <name>`을 전달하세요. Hub가 요청을 받았는지 확실하지 않으면 오류에 나온 `--delivery-key`로 다시 시도해 실행이 한 번만 시작되게 하세요. Hub는 같은 키로 보낸 첫 요청을 유지하므로 내용을 변경했다면 새 키를 사용하세요.

대화형 `paseo hub logout`은 동일한 Hub에 연결된 데몬을 확인하고 로그인을 삭제하기 전에 연결을 끊을지 여부를 묻습니다. JSON 및 비대화형 로그아웃은 `--disconnect-daemon`(선택 사항 `--force` 포함)을 전달하지 않는 한 메시지를 표시하거나 연결을 끊지 않습니다. 연결 해제에 실패하면 로그인이 그대로 유지됩니다.

모든 Hub 명령은 대상과 자격 증명을 순서대로 확인합니다.

- 원본 우선 순위: 명시적 `[url]` 또는 `--hub`, `PASEO_HUB_URL`, 활성 저장된 로그인, `https://hub.paseo.sh`.
- 자격 증명 우선 순위: `--api-key <secret>`, `PASEO_HUB_API_KEY`, 정확한 확인 원본과 일치하는 저장된 로그인.
- 플래그 또는 환경 변수를 통해 전달된 API 키는 디스크에 기록되지 않으며 저장된 자격 증명은 다른 원본으로 전송되지 않습니다.

인간의 출력은 각 작업 전에 확인된 대상을 인쇄하는 반면, `--json`은 정규화된 Hub 원본을 포함하여 기계가 읽을 수 있는 출력을 작성합니다. 내용이나 자격 증명을 인쇄하지 않고 진단 이름 파일 경로를 표시합니다.

[허브의 데몬](/docs/hub/daemons), [허브 구성](/docs/hub/configuration) 및 [허브 공개 API](/docs/hub/api)를 참조하세요.

## 원격 데몬에 연결

전역 `--host` 옵션은 로컬 대상(`host:port`, Unix 소켓 또는 Windows 파이프) 또는 페어링 제안 URL(모바일 앱이 QR 페어링에 사용하는 것과 동일한 `https://app.paseo.sh/#offer=...` 링크)을 허용합니다. 제안 URL을 사용하면 CLI가 종단 간 암호화를 사용하는 Paseo 릴레이를 통해 연결되므로 네트워크에 노출하지 않고도 다른 시스템에서 데몬을 구동할 수 있습니다.

제어하려는 데몬으로부터 제안 URL을 얻으세요:

```bash
paseo daemon pair          # prints the QR and link when relay is enabled
paseo daemon pair --relay  # enables relay without prompting
paseo daemon pair --json   # structured output; never prompts
```

새 설치에서는 릴레이가 꺼져 있습니다. 비활성화된 릴레이는 `RELAY_DISABLED` 오류를 반환합니다. 명시적인 동의를 제공하려면 `--relay`를 전달하세요. 중지된 홈의 페어링은 오프라인으로 표시됩니다. `--relay`는 릴레이 활성화를 저장하며 제안에는 시작 안내가 포함됩니다. 실행 중이지만 도달할 수 없는 홈은 오프라인 ID로 대체하지 않습니다. 릴레이 페어링은 종단 간 암호화됩니다. [보안](/docs/security)을 참조하세요.

어디서나 사용하세요:

```bash
paseo --host 'https://app.paseo.sh/#offer=eyJ2IjoyLC...' ls
paseo --host "$OFFER_URL" run "fix the failing tests"
```

모든 명령에 `--host`을 전달하는 대신 `PASEO_HOST`을 통해 한 번 설정할 수도 있습니다. 명시적으로 지정한 플래그가 환경 변수보다 우선합니다.

## 다중 에이전트 워크플로

CLI는 에이전트 자체에서 사용하도록 설계되었습니다. 병렬 작업을 위해 하위 에이전트를 생성하도록 에이전트에 지시할 수 있습니다.

```bash
# Agent A spawns Agent B and waits for it
agent_id=$(paseo run --no-wait --quiet --title api-agent "implement the API")
paseo wait "$agent_id"
paseo logs "$agent_id" --tail 5
```

에이전트 A의 ID가 환경에 존재하므로 `--workspace`을 지정하지 않는 한 에이전트 B는 동일한 작업 영역에 하위 에이전트로 생성됩니다.

간단한 구현 + 루프 확인:

```bash
# Requires jq
while true; do
  paseo run --provider codex "make the tests pass" >/dev/null

  verdict=$(paseo run --provider claude --output-schema '{"type":"object","properties":{"criteria_met":{"type":"boolean"}},"required":["criteria_met"],"additionalProperties":false}' "ensure tests all pass")
  if echo "$verdict" | jq -e '.criteria_met == true' >/dev/null; then
    echo "criteria met"
    break
  fi
done
```

이 패턴을 사용하면 계층적 작업 분해가 가능하며, 수석 에이전트는 작업을 세분화하고 전문가에게 위임하고 결과를 종합할 수 있습니다.

## 출력 형식

대부분의 명령은 스크립팅을 위한 여러 출력 형식을 지원합니다.

```bash
paseo ls --json                # JSON output
paseo ls --format yaml         # YAML output
paseo ls -q                    # IDs only (quiet)
```

## 글로벌 옵션

- `--host <target>`, 다른 데몬(`host:port`, Unix 소켓 또는 릴레이의 경우 `https://app.paseo.sh/#offer=...`)에 연결합니다. [원격 데몬에 연결](#connecting-to-a-remote-daemon)을 참조하세요.
- `--json`, JSON 출력
- `-q, --quiet`, 최소 출력
- `--no-color`, 색상 비활성화
