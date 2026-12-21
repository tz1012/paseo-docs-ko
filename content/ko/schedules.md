---
title: Schedules & heartbeats
description: Run new agent sessions on a cron schedule or wake an existing agent session with a heartbeat.
nav: Schedules & heartbeats
order: 14
category: Features
---

# 일정 및 하트비트

**일정**은 cron 주기에 따라 새 에이전트 세션을 시작합니다. 설정된 시간에 저장된 에이전트 설정이 있는 프로젝트 또는 디렉터리에 저장된 프롬프트를 실행합니다. **하트비트**는 진행 상황을 확인하고 동일한 대화를 계속할 수 있도록 반복 메시지를 하나의 기존 에이전트 세션으로 다시 보냅니다.

둘 다 시간 흐름에 따라 실행됩니다. GitHub 댓글, 선형 문제, Slack 또는 Discord 멘션, 웹훅과 같은 외부 이벤트에서 에이전트를 트리거하려면 다음을 사용하세요. [Paseo 허브](/docs/hub).

## 일정과 하트비트

둘 다 서로 다른 범위와 제어 기능을 갖춘 동일한 크론 엔진을 공유합니다.

- **일정**은 앱, 채팅, CLI 및 MCP 전반에 걸쳐 검사, 일시 중지, 재개, 한 번 실행, 업데이트 및 삭제 등 전체 수명 주기 제어를 지원합니다.
- **하트비트**는 의도적으로 좁게 유지되므로 실행 중인 작업이 자동으로 다른 작업으로 변경되거나 다른 에이전트를 대상으로 할 수 없습니다. MCP에서는 하트비트만 생성하거나 삭제할 수 있습니다(하트비트를 변경하려면 삭제하고 새 하트비트 생성). CLI에서 크론 주기와 시간대를 업데이트하는 동시에 대상 세션과 프롬프트는 고정된 상태로 유지할 수도 있습니다.

## 일반적인 용도

- **일일 분류:** 주중 아침마다 새로운 에이전트 세션을 시작하여 문제, PR, 실패한 확인 사항을 검색합니다.
- **유지 관리 청소:** 반복 일정에 따라 종속성을 새로 고치거나 문서를 감사하거나 오래된 분기를 정리합니다.
- **보모 구축:** 통과할 때까지 CI, EAS, Docker 또는 릴리스 빌드를 확인하는 하나의 에이전트 세션을 유지합니다.
- **자체 깨우기 하트비트:** 실행 중인 에이전트가 주기적으로 스스로 깨어나 상태를 확인하고 장기 실행 작업을 계속하도록 합니다.

## 앱이나 채팅에서 생성 및 관리

앱에서 **일정** 보기를 열어 프로젝트, 격리 선택, 에이전트 설정, 크론 주기 및 프롬프트가 포함된 일정을 만들고 관리하세요. 실행 중인 에이전트 세션의 하트비트는 작성기 위의 하트비트 알약에 표시됩니다.

Paseo 도구가 활성화된 에이전트에게 다음을 통해 채팅의 일정과 하트비트를 관리하도록 요청할 수도 있습니다. [`create_schedule`](/docs/reference/mcp#create_schedule) 그리고 [`create_heartbeat`](/docs/reference/mcp#create_heartbeat):

- "매주 평일 오전 9시에 새로운 GitHub 문제와 PR을 분류하고 주의가 필요한 사항을 요약합니다."
- "통과할 때까지 5분마다 릴리스 빌드를 확인하고, 실패하면 원인을 수정하세요."
- "이 리팩터링 작업을 계속하세요. 20분마다 일어나서 중단한 부분부터 계속하세요."

에이전트는 요청에서 케이던스, 설정, 프롬프트를 선택하고 다시 보고합니다. 또한 기존 일정을 일시 중지, 한 번 실행, 업데이트 또는 삭제하도록 요청할 수도 있습니다.

## CLI에서 생성 및 관리

사용 [`paseo schedule`](/docs/reference/cli#paseo-schedule) 헤드리스 머신과 스크립트에서.

5분마다 릴리스 빌드를 관찰하고 24번 실행 후에 중지합니다.

```bash
paseo schedule create \
  --every 5m \
  --name build-watch \
  --provider claude/opus-4.7 \
  --cwd ~/dev/my-app \
  --max-runs 24 \
  "Check the release build. If it failed, inspect logs, fix the cause, and rerun."
```

일광 절약 시간제 변경에 따라 뉴욕에서 주중 오전 9시에 분류를 실행합니다.

```bash
paseo schedule create \
  --cron "0 9 * * 1-5" \
  --timezone America/New_York \
  --name morning-triage \
  --provider codex/gpt-5.5 \
  --cwd ~/dev/my-app \
  "Review overnight CI failures and summarize anything urgent."
```

기존 일정을 검사하고 제어합니다.

```bash
paseo schedule ls
paseo schedule inspect <id>
paseo schedule pause <id>
paseo schedule resume <id>
paseo schedule run-once <id>
paseo schedule delete <id>
```

실행 중인 Paseo 에이전트 세션 내에서 다음과 동일한 대화에 대한 하트비트를 관리합니다. [`paseo heartbeat`](/docs/reference/cli#paseo-heartbeat):

```bash
paseo heartbeat create \
  --cron "*/20 * * * *" \
  --name heartbeat \
  "Check the current task state and continue with the next useful step."

paseo heartbeat update <id> --cron "*/10 * * * *"
paseo heartbeat delete <id>
```

Heartbeat CLI 명령에는 다음이 필요합니다. `PASEO_AGENT_ID`Paseo가 에이전트 세션 내에서 자동으로 설정하며 원시 `--cron` 표현.

원격 데몬을 대상으로 하는 경우 명령 앞에 다음을 붙입니다. `paseo --host <target> schedule ...` 그리고 통과 `--cwd` 명시적으로 그래서 데몬은 로컬 작업 디렉터리가 원격으로 존재한다고 가정하지 않습니다.

## 케이던스 및 시간대

Cron은 표준 케이던스 형식(`--cron "<5-field expr>"`). 신규 에이전트 일정의 경우 `--every <duration>` 다음과 같은 일반적인 사전 설정을 허용합니다. `5m` or `1h` 생성 시간에 고정된 롤링 간격을 저장하는 대신 cron으로 컴파일합니다.

일정은 기본적으로 UTC로 설정됩니다. 패스 `--timezone <IANA>` (예를 들어 `America/New_York`) 현지 벽시계 시간대의 cron 필드를 평가합니다. Paseo 매장 `nextRunAt` 해당 시간대에서 계산된 UTC 순간으로 반복 실행이 일광 절약 시간 전환 동안 동일한 현지 시간으로 유지됩니다.

일정은 기본적으로 일치하는 다음 크론 틱을 기다립니다. 패스 `--run-now` 생성 시 즉시 실행을 시작합니다.

## 계속 실행 작업 공간 {#keep-run-workspaces}

각 일정 실행은 작업 영역을 만듭니다. **완료 시 보관**은 기본적으로 켜져 있습니다. 실행이 종료되면 Paseo는 해당 작업 공간과 해당 에이전트 세션을 보관하고 마지막 활성 작업 공간이 보관되면 Paseo 관리 작업 트리를 제거합니다.

실행 작업 영역을 직접 보관할 때까지 활성 상태로 유지하려면 **완료 시 보관**을 끄세요.

- **앱에서:** **일정** 보기에서 일정을 열고 **완료 시 보관**을 끈 다음 저장합니다.
- **CLI에서:** 패스 `--no-archive-on-finish` to `paseo schedule create` or `paseo schedule update`.
- **MCP 이상:** 통과 `archiveOnFinish: false` to [`create_schedule`](/docs/reference/mcp#create_schedule) or `update_schedule`.

에이전트 세션을 생성하기 전에 실패한 실행은 계속 정리됩니다. **프로젝트 디렉터리** 격리를 사용하면 작업공간을 보관해도 프로젝트 디렉터리는 그대로 유지됩니다.

지속되는 필드는 다음과 같습니다. `target.config.archiveOnFinish` (부울, 기본값은 `true`). 하트비트는 기존 세션을 재사용하며 이 옵션이 없습니다.
