---
title: The CLI
description: Target daemons, workspaces, and agents from the terminal, format machine-readable output, and script multi-agent workflows with the Paseo CLI.
nav: The CLI
order: 30
category: Automate
---

# CLI

`paseo` Paseo 데몬에 대한 명령줄 인터페이스입니다. 이를 사용하여 터미널에서 에이전트를 실행 및 모니터링하고, 셸 스크립트를 작성하고, 코딩 에이전트가 다른 에이전트를 조정하도록 할 수 있습니다.

달리기 `paseo` 인수 없이 온보딩을 시작합니다(`paseo onboard`). 다음과 같은 기존 디렉토리 경로 전달 `paseo .` or `paseo ~/dev/my-app` Paseo Desktop에서 해당 디렉토리를 엽니다. 실행 `paseo --help` or `paseo <command> --help` 인라인 사용을 위해 또는 [CLI 명령 참조](/docs/reference/cli) 모든 명령과 플래그에 대해.

```bash
paseo ls                                        # List active agents
paseo run --provider codex "fix the flaky test" # Start an agent and wait for it
paseo logs <agent-id> --tail 20                 # Read curated timeline output
paseo status                                    # Check local daemon status
```

## 컨텍스트 및 대상

모든 데몬 연결 명령은 대상 데몬, 필요한 경우 작업 공간 및 명령줄에 전달하는 모든 리소스 식별자를 확인합니다.

### 데몬 선택

통과 [글로벌 옵션](/docs/reference/cli#global-options) `--home <path>` or `--host <target>` 명령을 실행할 데몬을 선택하려면 명령 이름 앞이나 뒤에 입력하세요. 두 플래그를 모두 생략하면 CLI가 다음을 확인합니다. `PASEO_HOME` 그리고 `PASEO_HOST`, 다음으로 돌아갑니다. `~/.paseo`.

| 선택기                                   | 타겟된 데몬                                             |
| ------------------------------------------- | ----------------------------------------------------------- |
| `--home <path>`                             | 로컬 데몬 홈, 재정의 `PASEO_HOME` 그리고 `PASEO_HOST` |
| `--host <target>`                           | 명시적 엔드포인트, 재정의 `PASEO_HOME` 그리고 `PASEO_HOST` |
| 두 플래그 또는 충돌하는 중복 플래그   | 실패 `TARGET_AMBIGUOUS`                               |
| 만 `PASEO_HOME` 아니면 단지 `PASEO_HOST`      | 구성된 로컬 홈 또는 엔드포인트                       |
| 둘 다 `PASEO_HOME` 그리고 `PASEO_HOST`, 플래그 없음 | 실패 `TARGET_AMBIGUOUS`                               |
| 플래그도 환경 변수도 아닙니다.       | 기본 지역 주택, `~/.paseo`                              |

로컬 전용 명령(`onboard`, `start`, `daemon run`, `daemon config`, 그리고 `daemon set-password`) 거부 `--host` 무시하고 `PASEO_HOST`.

는 `--host` 옵션과 `PASEO_HOST` 표준 Paseo 데몬 엔드포인트를 수락합니다.

| 끝점 형식             | 예                                      |
| --------------------------- | -------------------------------------------- |
| `host:port`                 | `devbox:6767` or `100.64.0.12:6767`          |
| `ws://` or `wss://`         | `wss://paseo.example.com/ws`                 |
| Unix 소켓 또는 Windows 파이프 | `/run/paseo/daemon.sock` or `\\.\pipe\paseo` |
| `ssh://`                    | `ssh://deploy@build-box?daemonPort=6767`     |
| 릴레이 페어링 제안 URL     | `https://app.paseo.sh/#offer=...`            |

릴레이 페어링 연결은 초기 핸드셰이크에 최대 90초를 허용합니다. 대상 데몬이 해당 데몬에서 인증을 요구하는 경우 [액세스 및 권한](/docs/server/access-and-permissions) 구성, 설정 `PASEO_PASSWORD` 귀하의 환경에서 또는 추가 `?password=...` to an `ssh://` URI. 로컬 명령 타겟팅 `--home` 사용자 개인 소유자 IPC 소켓을 통해 연결하며 필요하지 않습니다. `PASEO_PASSWORD`.

### 작업공간 배치

당신이 달릴 때 `paseo run`, CLI는 다음 순서로 대상 작업공간을 선택합니다.

1. `--new-workspace local|worktree` 실행을 위해 별도의 로컬 또는 작업 트리 지원 작업 공간을 생성하고 재정의합니다. `PASEO_AGENT_ID` 그리고 `PASEO_WORKSPACE_ID` (와 결합할 수 없습니다. `--workspace`).
2. `--workspace <id>` 기존 작업공간을 명시적으로 선택합니다.
3. `PASEO_AGENT_ID`, 대상 데몬에 대해 검증됨: Paseo 내부에서 실행되는 에이전트가 호출될 때 `paseo run` 자신의 데몬에 대해 `--new-workspace` or `--workspace`, 새 에이전트는 호출자의 작업 영역에서 하위 에이전트로 시작됩니다. 합격 `--workspace <id>` or `--new-workspace` 상위 링크를 유지하면서 해당 하위 에이전트를 요청된 작업 영역에 배치합니다. 명령이 다음을 통해 다른 데몬을 대상으로 하는 경우 `--host` or `--home`, `PASEO_AGENT_ID` 해당 데몬과 일치하지 않으며 무시됩니다.
4. `PASEO_WORKSPACE_ID`, 작업공간 터미널 및 에이전트 세션 내부를 현재 작업공간 ID로 설정합니다.
5. 그렇지 않으면, `paseo run` 새 로컬 작업공간을 생성합니다. `--cwd` (또는 현재 디렉터리).

다음과 같은 작업 공간 범위 명령 `paseo script` 그리고 `paseo terminal` 받아들이다 `--workspace <id>` 여러 작업 공간을 보유하는 디렉토리를 명확하게 합니다. `paseo workspace setup`, `rename`, 그리고 `archive` 작업공간 ID를 위치 인수로 사용합니다.

### ID 확인 중

식별자 일치는 리소스 유형에 따라 다릅니다.

- **에이전트**: 전체 UUID, 대소문자를 구분하지 않는 명확한 ID 접두사 또는 정확한 또는 부분 에이전트 제목과 일치합니다. 모호한 접두사 또는 제목은 변경하지 않으면 실패합니다.
- **터미널**: 정확한 터미널 ID, 대소문자를 구분하지 않는 명확한 ID 접두사 또는 정확한 또는 부분 터미널 이름과 일치합니다. `trm_`로 시작하는 ID의 경우 접두사가 생략될 수 있습니다.
- **연결된 호스트(`paseo host`)**: 정확한 정보가 필요합니다. `registrationId` (예를 들어 `hst_...`), 절대 호스트 레이블이 아닙니다.
- **작업 공간, 프로젝트, 일정 및 사용 보고서**: 해당 사용자가 반환한 정확한 ID가 필요합니다. `ls` or `create` 명령.

제목과 라벨은 변경되거나 충돌할 수 있으므로 스크립트는 전체 ID를 캡처하고 전달해야 합니다.

## 기계가 읽을 수 있는 출력 및 스크립팅

대부분의 명령은 기본적으로 사람이 읽을 수 있는 테이블을 인쇄합니다. 전역 출력 플래그를 사용하여 셸 스크립트 및 파이프라인에 대한 안정적인 데이터를 생성합니다.

| 깃발                               | 행동                                  |
| ---------------------------------- | ----------------------------------------- |
| `-o, --format <table\|json\|yaml>` | 출력 형식 선택(`table` 기본적으로) |
| `--json`                           | 별칭 `--format json`                 |
| `-q, --quiet`                      | 최소 출력 인쇄(리소스 ID만)  |
| `--no-headers`                     | 테이블 출력에서 헤더 행 생략        |
| `--no-color`                       | ANSI 색상 코드 비활성화                  |

에이전트 실행에서 구조화된 출력을 적용하려면 다음을 전달하세요. `--output-schema` to `paseo run` JSON 스키마 파일 경로 또는 인라인 JSON 스키마 개체를 사용합니다. 이 명령은 검증된 JSON 페이로드만 stdout에 인쇄하며 다음과 결합할 수 없습니다. `--no-wait`.

에이전트 ID를 캡처하고 완료될 때까지 기다린 후 도달했는지 확인하세요. `idle`, 결과를 검사합니다.

```bash
agent_id=$(paseo run --provider codex --no-wait -q --title api-tests "run the API test suite and fix failures")
status=$(paseo wait "$agent_id" --json | jq -r '.status')
if [ "$status" = "idle" ]; then
  paseo logs "$agent_id" --tail 10
else
  echo "Agent stopped with status: $status" >&2
  exit 1
fi
```

줄 바꿈으로 구분된 JSON(NDJSON)으로 라이브 타임라인 항목을 스트리밍합니다.

```bash
paseo attach "$agent_id" --json | jq -r '.type'
paseo logs "$agent_id" -f --json | jq -c 'select(.type == "tool_call")'
```

스트리밍 JSON 모드에서는 상태 알림이 stderr로 이동하므로 stdout은 유효한 NDJSON을 유지합니다.

루프에서 구조화된 결과를 검증합니다.

```bash
verdict=$(paseo run --provider claude \
  --output-schema '{"type":"object","properties":{"passed":{"type":"boolean"},"summary":{"type":"string"}},"required":["passed","summary"],"additionalProperties":false}' \
  "verify that all unit tests pass and summarize any remaining failures")

echo "$verdict" | jq -e '.passed == true' >/dev/null
```

## 종료 코드

| 코드                 | 의미                                                                                                                                                                                   |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0`                  | 명령이 성공했습니다. `paseo usage` 또한 종료 `0` 개별 사용 보고서를 사용할 수 없거나 실패한 경우.                                                                                  |
| `1`                  | 잘못된 인수, 모호하거나 누락된 대상, 연결할 수 없는 데몬 또는 다음과 같은 차단된 작업으로 인해 명령이 실패했습니다. `PROJECT_REMOVE_BLOCKED` 또는 강제되지 않은 보관 경고. |
| `2`                  | 비대화형 [`paseo auth`](/docs/reference/cli#paseo-auth) 통화를 하려면 호스트가 자격 증명 저장을 승인한 후 즉각적인 입력 또는 취소가 필요합니다.                            |
| `130`                | 대화형 [`paseo auth`](/docs/reference/cli#paseo-auth) 로그인 또는 방법 선택기가 Ctrl-C로 취소되었습니다.                                                                          |
| 감독자 종료 코드 | `paseo daemon run` 포그라운드에 연결된 상태를 유지하고 감독자 프로세스의 종료 코드로 종료됩니다.                                                                                    |

오류는 stderr에 기록됩니다. 구조적 오류 렌더러 형식 오류를 JSON으로 사용하는 명령은 다음과 같습니다. `--json` 다음과 같은 명령이 설정되는 동안 `paseo attach` 일반 텍스트 오류를 작성합니다. 명령은 닫힌 stdout 파이프(`EPIPE`, 예를 들어 `paseo ls | head -n 1`) 잡히지 않는 오류가 발생하지 않고 깔끔하게 처리됩니다.

## 일반적인 작업 흐름

### 에이전트를 실행하고 완료될 때까지 기다립니다.

사용 [`paseo run`](/docs/reference/cli#paseo-run) 선택한 공급자와 모델로 에이전트를 시작하려면 [`paseo wait`](/docs/reference/cli#paseo-wait) 와 `--json` 에이전트가 연결되었는지 확인하기 위해 `idle` (대신 `permission`, `timeout`, or `error`) 및 `paseo logs` 최종 출력을 검사하려면 다음을 수행하십시오.

```bash
agent_id=$(paseo run --provider codex/gpt-5.4 --no-wait -q "audit error handling in src/api")
status=$(paseo wait "$agent_id" --timeout 300 --json | jq -r '.status')
if [ "$status" = "idle" ]; then
  paseo logs "$agent_id" --tail 20
else
  echo "Agent stopped with status: $status" >&2
  exit 1
fi
```

### 격리된 작업 트리에서 작업 시작

사용 [`paseo workspace`](/docs/reference/cli#paseo-workspace) 작업 트리 기반 작업 공간을 만들려면 `origin/main` 따라서 에이전트는 활성 분기를 건드리지 않고 파일을 편집한 다음 다음을 사용하여 해당 작업 공간 내에서 실행합니다. [`paseo run`](/docs/reference/cli#paseo-run):

```bash
ws_id=$(paseo workspace create \
  --isolation worktree \
  --path ~/dev/my-app \
  --mode branch-off \
  --new-branch feat/oauth-cleanup \
  --base origin/main \
  -q)

paseo run --provider codex --workspace "$ws_id" "simplify OAuth token validation and run focused tests"
```

### SSH를 통해 원격 호스트를 대상으로 지정

원격 대상 [`paseo daemon`](/docs/reference/cli#paseo-daemon) SSH를 통해 직접 연결하거나 로컬 데몬에 영구 연결된 호스트로 등록하세요. [`paseo host`](/docs/reference/cli#paseo-host):

```bash
paseo --host ssh://deploy@build-box ls
paseo host add ssh://deploy@build-box --label build-box --meta role=ci
paseo host ls --json
```

### 반복 작업 예약 및 액세스 관리

사용 [`paseo schedule`](/docs/reference/cli#paseo-schedule) 30분마다 새로운 에이전트를 시작하거나 [`paseo access`](/docs/reference/cli#paseo-access) 페어링된 장치 자격 증명으로 데몬 액세스를 잠그려면 다음을 수행하세요.

```bash
paseo schedule create --every 30m --provider codex --cwd ~/dev/my-app "Check CI status and summarize failures"
paseo access enable
paseo access invite --account Alex --role collaborator --expires 2h
```
