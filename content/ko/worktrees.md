---
title: Git worktrees
description: Run agents in isolated git worktrees with .worktreeinclude, setup and teardown hooks, scripts, long-running services, and terminals.
nav: Git worktrees
order: 11
category: Features
---

# Git 작업 트리

Git 작업 트리는 다음을 지원합니다. [작업 공간](/docs/workspaces) 자체 작업 디렉터리와 분기가 있으므로 병렬 에이전트 세션이 서로 간섭하지 않고 코드를 편집합니다.

이 페이지에서는 작업 트리가 있는 위치, 분기 및 끌어오기 요청을 체크아웃하는 방법, `.worktreeinclude` gitignored 파일을 복사하는 방법 `paseo.json` 설정 후크, 스크립트, 서비스 및 터미널을 구성합니다.

## 레이아웃 및 작업 흐름

기본적으로 Paseo는 아래에 작업 트리를 생성합니다. `$PASEO_HOME/worktrees/`, 소스 체크아웃 경로의 해시로 그룹화됩니다. 다음을 사용하여 기본 디렉터리를 재정의할 수 있습니다. `worktrees.root` in `config.json`. 각 작업 트리는 작업 공간이 생성될 때 슬러그와 분기를 받습니다.

```text
~/.paseo/worktrees/
└── 1vnnm9k3/               # hash of source checkout path
    ├── tidy-fox/           # worktree slug
    └── bold-owl/
```

사용자 정의 루트를 사용하면 Paseo는 그 아래에 동일한 해시된 디렉터리 레이아웃을 유지합니다.

```json
{
  "worktrees": {
    "root": "/mnt/fast/paseo-worktrees"
  }
}
```

플러그인은 디스크의 어느 곳에나 작업 트리를 배치할 수 있습니다. [`worktree.create.before`](/docs/reference/plugins#worktreecreatebefore). 는 [작업 트리 배치 예](https://github.com/getpaseo/paseo/tree/main/plugin-examples/worktree-placement) 소스 체크아웃 옆에 작업 트리를 배치합니다. Paseo는 경로의 유효성을 검사하고 기존 대상을 거부하며 해당 경로의 나열, 보관 및 제거를 관리합니다. 복구에서는 생성 후크를 실행하지 않고 기록된 경로를 사용합니다.

일반적인 작업 트리 수명 주기:

1. **새 작업 트리** 격리를 사용하여 작업 공간을 만듭니다. Paseo는 작업 트리를 생성하고 다음과 일치하는 파일을 복사합니다. `.worktreeinclude`, 설정 후크를 실행합니다.
2. 해당 작업 공간에서 하나 이상의 에이전트 세션, 터미널 또는 서비스를 시작합니다.
3. 기본 브랜치와의 차이점을 검토하고 풀 요청을 병합하거나 엽니다.
4. 작업공간을 보관합니다. [보관처리로 제거되는 항목](#what-archiving-removes)을 참조하세요.

예약된 실행은 기본적으로 완료되면 작업 영역을 보관합니다. **완료 시 보관**을 사용 중지하여 [계속 실행되는 작업공간](/docs/schedules#keep-run-workspaces) 및 해당 작업 트리는 수동으로 보관할 때까지 유지됩니다.

## 작업 트리 기반 작업 공간 만들기

앱에서 **격리**를 **새 작업 트리**로 설정한 다음 분기 또는 끌어오기 요청을 선택합니다. 목록 옆에서 선택 항목에 대해 새 작업 트리가 수행하는 작업을 선택합니다.

- **분기 끄기**에서 새 분기를 시작합니다. 지점에서는 기본적으로 이를 사용합니다.
- **체크아웃**은 선택한 지점에서 직접 작동합니다. 풀 요청은 기본적으로 이것을 사용합니다.

풀 요청을 분기하면 새 분기는 업스트림 없이 풀 요청의 최신 커밋에서 시작되므로 푸시가 풀 요청 분기를 덮어쓰지 않습니다. 작업공간의 기본 브랜치는 풀 요청 브랜치(또는 포크의 풀 요청에 대한 대상 브랜치)입니다.

Git에서는 한 번에 하나의 작업 트리에서만 브랜치를 체크아웃할 수 있습니다. 다른 작업 트리가 이미 보유하고 있는 분기에 대해 **체크 아웃**을 선택하면 Paseo는 중복을 생성하는 대신 **기존 작업 트리**에서 해당 작업 트리를 선택합니다.

아래 CLI 예제에서는 현재 디렉터리를 소스 체크아웃으로 사용합니다. 패스 `--path ~/dev/my-app` 다른 결제를 타겟팅하려면(참조 [CLI 작업공간 명령](/docs/reference/cli#paseo-workspace)).

기본 분기에서 분기합니다.

```bash
paseo workspace create \
  --isolation worktree \
  --mode branch-off \
  --new-branch feature/auth \
  --worktree-slug feature-auth \
  --base origin/main
```

사용 `origin/main` 명시적으로 원격 추적 분기에서 시작합니다. Paseo는 다음과 같은 정규화되지 않은 지점 이름을 해결합니다. `main` 이전에 원격 추적 참조에 대해 `refs/heads/main`, so `--base main` 로컬 브랜치가 앞서면 푸시되지 않은 로컬 커밋을 생략할 수 있습니다. 패스 `refs/heads/main` 로컬 커밋에서 분기하고 싶을 때.

기존 지점을 확인하세요.

```bash
paseo workspace create \
  --isolation worktree \
  --mode checkout-branch \
  --branch feature/existing \
  --worktree-slug existing-copy
```

자체 작업공간에서 풀 요청을 엽니다.

```bash
paseo workspace create \
  --isolation worktree \
  --mode checkout-pr \
  --pr-number 2186
```

추가 `--forge <name>` Paseo가 소스 체크아웃에서 git forge를 추론할 수 없는 경우.

## 기존 작업 트리에서 작업

디스크에 이미 존재하는 Git 작업 트리에서 작업하려면 **격리**를 **기존 작업 트리**로 설정하고 선택하세요. 목록에는 다음으로 생성된 작업 트리를 포함하여 저장소의 모든 git 작업 트리가 포함됩니다. `git worktree add`. 작업공간은 해당 작업 트리에서 이미 체크아웃된 브랜치를 사용하며 Paseo는 브랜치를 생성하거나 설정을 실행하지 않습니다.

CLI에서 작업 트리 디렉터리를 가리키는 로컬 작업 공간을 만듭니다.

```bash
paseo workspace create --isolation local --path ~/dev/my-app-feature
```

## .worktreeinclude를 사용하여 로컬 파일 복사

추가 `.worktreeinclude` 선택한 gitignored 파일을 복사하려면 소스 체크아웃의 루트에 있는 파일을 선택하세요. `.env` 또는 로컬 구성 파일을 새 작업 트리에 추가합니다. Paseo는 설정 후크, 터미널 및 첫 번째 에이전트 세션이 시작되기 전에 일치하는 파일을 복사합니다.

프로젝트의 경우 `.gitignore` 무시하다 `.env` 그리고 `config/*.local.json`, 생성 `.worktreeinclude`:

```gitignore
.env
config/*.local.json
```

Paseo가 작업 트리를 생성하면 기존 `.env` 그리고 일치하는 파일은 다음과 같습니다. `config/dev.local.json` Git에서는 추적되지 않는 상태로 새 작업 트리의 동일한 상대 경로에 복사됩니다. 커밋 `.worktreeinclude` 팀과 패턴을 공유합니다. 각 팀원은 자신의 무시된 파일을 로컬로 제공합니다.

### 패턴 구문

`.worktreeinclude` 한 줄에 하나의 패턴이 있는 gitignore 구문을 사용합니다. 댓글은 다음으로 시작합니다. `#`, 그리고 `!` 이전 일치 항목을 제외합니다.

```gitignore
# Local environment and configuration
.env
config/*.local.json
!config/production.local.json
```

패턴은 Git이 이미 무시한 파일만 선택합니다. 경로 나열 `.worktreeinclude` 무시하지 않으니 그대로 두세요 `.gitignore` 평소대로 구성되었습니다. Git이 무시하지 않는 추적된 파일과 추적되지 않은 파일은 절대 복사되지 않습니다.

Paseo는 Git이 전체적으로 무시하는 디렉토리로 내려가지 않습니다. `node_modules/`, 패턴이 해당 디렉토리 또는 내부 경로를 명시적으로 지정하지 않는 한. 같은 이름 `.env` 성냥 `.env` 그리고 `apps/web/.env`, 하지만 그렇지 않다 `node_modules/pkg/.env`. 무시된 디렉토리 내부에서 복사하려면 다음과 같이 디렉토리 이름을 직접 지정하십시오. `node_modules/pkg/.env` or `.secrets/`. 다음과 같이 첫 번째 경로 세그먼트에 와일드카드가 있는 패턴 `**/.env` or `*/.env`, 다음을 포함하여 무시된 모든 디렉토리를 스캔합니다. `node_modules/`, 따라서 대규모 저장소 대신 특정 디렉터리의 이름을 지정하세요.

### 파일을 복사할 때

내장 `worktree-include` 플러그인 읽기 `.worktreeinclude` 소스 체크아웃(그 자체가 다른 작업 트리일 수 있음)에서. 복사를 실행하려면 플러그인을 활성화된 상태로 유지하세요.

- If `.worktreeinclude` 없으면 아무것도 복사되지 않습니다.
- 일치하는 파일은 소스 체크아웃에 존재해야 하며 새 작업 트리에서 무시되고 추적되지 않은 상태로 유지되어야 합니다.
- 포크 풀 요청, 복사 건너뛰기 등 신뢰할 수 없는 교차 저장소 체크아웃.
- 기존 대상 파일을 건너뛰므로 해당 내용이 보존됩니다.
- 파일은 작업 트리 생성 중에 한 번 복사되며 이후에는 동기화가 진행되지 않습니다.
- 복사 오류 또는 대상 경로의 심볼릭 링크로 인해 생성이 중단되고 새 작업 트리가 제거됩니다. 파일로 복사할 수 없는 심볼릭 링크된 디렉터리나 중첩된 저장소를 포함하지 마세요.

사용 `.worktreeinclude` 로컬에 이미 존재하는 파일의 경우. 사용 [설치 후크](#setup-and-teardown) 종속성을 설치하거나, 파일을 생성하거나, 비밀을 가져옵니다. 설치가 실행될 때 복사된 파일이 이미 디스크에 있습니다.

## paseo.json

장소 `paseo.json` 작업 트리 후크, 스크립트, 서비스 및 자동 터미널을 구성하려면 저장소 루트에 파일을 저장하세요. 새 작업 트리 체크아웃에 이미 커밋된 작업이 포함된 경우 `paseo.json`, Paseo는 해당 파일을 보관하고 읽습니다. 결제에 체크아웃이 없으면 Paseo가 복사합니다. `paseo.json` 소스 작업 디렉토리에서(커밋되지 않은 변경 사항 포함) 전체 스키마는 다음에서 확인하세요. [구성 참조](/docs/reference/configuration#paseojson).

```json
{
  "worktree": {
    "setup": "npm ci",
    "teardown": "rm -rf .cache"
  },
  "scripts": {
    "test": { "command": "npm test" },
    "web": { "command": "npm run dev", "type": "service", "port": 3000 }
  }
}
```

## 설정 및 해제

플러그인을 사용할 수 있습니다 [`worktree.create.after`](/docs/reference/plugins#worktreecreateafter) 설정, 터미널 및 첫 번째 에이전트 세션이 시작되기 전에 파일을 작성합니다.

`setup` 작업 트리가 생성된 후 한 번 실행되며 `.worktreeinclude` 파일이 복사됩니다. 이를 사용하여 종속성을 설치하거나 프로젝트를 초기화합니다. `teardown` 작업 트리 디렉토리가 제거되기 전에 작업 공간 아카이브 중에 실행됩니다.

```json
{
  "worktree": {
    "setup": "npm ci\nnpm run db:migrate",
    "teardown": "npm run db:drop || true"
  }
}
```

두 필드 모두 여러 줄의 쉘 스크립트 또는 명령 배열을 허용합니다. 명령은 어느 쪽이든 순차적으로 실행됩니다.

명령은 작업 트리 디렉터리에서 다음과 같이 실행됩니다. `cwd`. 사용 `$PASEO_SOURCE_CHECKOUT_PATH` 추적되지 않는 구성이나 로컬 캐시와 같은 원래 체크아웃의 파일에 접근합니다.

해제 명령은 기본적으로 1분 제한 시간을 공유합니다. 세트 `teardownTimeoutMs` 밀리초 단위로 재정의하려면 다음을 수행하세요.

```json
{
  "worktree": {
    "teardown": "docker compose down",
    "teardownTimeoutMs": 300000
  }
}
```

시간 초과가 만료되면 Paseo는 명령과 해당 하위 프로세스를 중지하고 출력 대기를 중지합니다. 해체가 실패하거나 시간 초과되면 작업공간은 계속 보관되고 작업 트리는 디스크에 유지됩니다. `teardownTimeoutMs` 다음의 정수를 받아들입니다. `1` to `2147483647`. 다른 값은 기본값으로 돌아갑니다.

## 스크립트 및 서비스

`scripts` 필요에 따라 작업 트리 내에서 실행할 수 있는 명명된 명령을 정의합니다. 다음으로 스크립트 표시 `"type": "service"` Paseo는 이를 장기 실행 프로세스로 감독하고 로컬 포트(`http://localhost:<port>`) 상태를 모니터링합니다. 데몬은 작업공간 서비스를 프록시하지 않으므로 [공공 터널](#public-tunnels) 다른 장치에서 서비스에 접속해야 할 때.

앱의 **스크립트** 메뉴에서 스크립트를 실행하거나 다음을 사용하여 자동화에서 관리하세요. [`paseo script`](/docs/reference/cli#paseo-script) 그리고 [MCP 작업공간 스크립트 도구](/docs/reference/mcp).

### 일반 스크립트

```json
{
  "scripts": {
    "test": { "command": "npm test" },
    "lint": { "command": "npm run lint" },
    "generate": { "command": "npm run codegen" }
  }
}
```

### 서비스

```json
{
  "scripts": {
    "web": {
      "type": "service",
      "command": "npm run dev -- --port $PASEO_PORT",
      "port": 3000
    },
    "api": {
      "type": "service",
      "command": "npm run api -- --port $PASEO_PORT"
    }
  }
}
```

생략 `port` Paseo가 자동으로 하나를 할당하도록 합니다. 서버를 다음에 바인딩하십시오. `$PASEO_PORT` 포트를 하드 코딩하는 대신 각 작업 트리가 포트 충돌 없이 자체 복사본을 실행합니다.

`paseo.json` 없다 `healthcheck` 필드. Paseo는 모든 실행을 자동으로 모니터링합니다. `service` 3초마다 할당된 포트를 TCP에서 검사하여 스크립트를 작성하고 작업 영역 행과 **스크립트** 메뉴에서 서비스가 정상인지 비정상인지 보고합니다.

### 동적 포트 할당

기본적으로 Paseo는 운영 체제에서 사용 가능한 임시 포트를 요청합니다. 다음에서 전역적으로 포함 포트 범위를 구성할 수 있습니다. `~/.paseo/config.json` 또는 프로젝트당 `paseo.json`:

```json
// ~/.paseo/config.json
{
  "worktrees": {
    "servicePorts": { "range": "3000-4000" }
  }
}
```

```json
// paseo.json
{
  "worktree": {
    "servicePorts": { "range": "3000-4000" }
  }
}
```

프로젝트 `servicePorts` 블록은 전역 블록을 대체합니다. 명시적인 `port` 서비스의 경우 두 설정 중 하나가 재정의됩니다.

외부 할당자를 사용하려면 다음을 구성하세요. `portScript` 대신:

```json
{
  "worktree": {
    "servicePorts": { "portScript": "/usr/bin/portmake" }
  }
}
```

Paseo가 실행됩니다. `portScript` 작업 공간 디렉터리의 셸 없이 직접 서비스 이름, 작업 공간 ID, 분기 이름(분리된 경우 빈 문자열) 및 작업 트리 경로의 네 가지 위치 인수를 전달합니다. 동일한 값이 설정되어 있습니다. `PASEO_SCRIPTNAME`, `PASEO_WORKSPACE_ID`, `PASEO_BRANCH_NAME`, 그리고 `PASEO_WORKTREE_PATH`. 쉘이 호출되지 않기 때문에 `portScript` 실제 실행 파일(컴파일된 바이너리 또는 다음과 같은 shebang이 포함된 스크립트)을 가리켜야 합니다. `#!/bin/bash`), 인라인 셸 명령이나 파이프라인이 아닙니다.

실행 파일은 하나의 유효한 TCP 포트를 stdout으로 인쇄해야 합니다. 같은 블록 내에서는 `portScript` 우선한다 `range`. Paseo는 연결하려는 기존 서비스 등에서 이미 사용 중이더라도 반환된 포트를 신뢰합니다.

### 공용 터널

실행 중인 모든 서비스는 할당된 서비스를 수신합니다. `http://localhost:<port>`. HTTPS를 통해 실행 중인 서비스를 노출하려면 작업 영역 **스크립트** 메뉴를 열고 **터널**을 선택한 다음 Cloudflare Tunnel 또는 Tailscale Funnel과 같은 등록된 터널 공급자를 선택하세요. Paseo는 서비스를 중지하거나 다시 시작할 때, 프로세스가 종료될 때 또는 작업공간을 보관할 때 터널을 해제합니다.

### 서비스 간

동일한 워크스페이스에서 시작된 서비스는 환경 변수에서 서로의 로컬 포트와 URL을 받습니다. 와 함께 `web` 그리고 `api` 위의 서비스에서 각 프로세스는 다음을 수신합니다.

```text
PASEO_PORT=3000                         # this service's port
PASEO_URL=http://localhost:3000         # this service's local URL
PASEO_SERVICE_API_PORT=51732
PASEO_SERVICE_API_URL=http://localhost:51732
PASEO_SERVICE_WEB_PORT=3000
PASEO_SERVICE_WEB_URL=http://localhost:3000
```

스크립트 이름은 대문자이며 영숫자가 아닌 문자는 `_`. 프런트엔드를 다음으로 지정하세요. `$PASEO_SERVICE_API_URL` 포트를 하드 코딩하는 대신.

## 터미널

구성 `worktree.terminals` 로그를 추적하거나 셸을 준비 상태로 유지하는 등 작업 트리가 생성될 때 터미널을 자동으로 열려면 다음을 수행합니다.

```json
{
  "worktree": {
    "terminals": [
      { "name": "logs", "command": "tail -f dev.log" },
      { "name": "shell", "command": "bash" }
    ]
  }
}
```

## 환경 변수

설정 후크, 분해 후크, 일반 스크립트 및 서비스는 모두 다음을 수신합니다.

- `$PASEO_SOURCE_CHECKOUT_PATH`: 원래 저장소 루트입니다.
- `$PASEO_WORKTREE_PATH`: 작업 트리 디렉터리입니다.
- `$PASEO_BRANCH_NAME`: 작업 트리의 분기입니다.
- `$PASEO_WORKTREE_PORT`: 레거시 작업 트리별 포트(선호 `$PASEO_PORT` 내부 서비스).

서비스에는 다음이 추가로 제공됩니다.

- `$PASEO_PORT`: 이 서비스에 할당된 포트입니다.
- `$PASEO_URL`: 이 서비스의 로컬 URL(`http://localhost:<port>`). 사용 [공공 터널](#public-tunnels) 다른 컴퓨터에서 서비스에 도달합니다.
- `$PASEO_SERVICE_<NAME>_PORT` 그리고 `$PASEO_SERVICE_<NAME>_URL`: 피어 서비스 포트 및 URL.
- `$HOST`: `127.0.0.1` 로컬 전용 데몬의 경우 또는 `0.0.0.0` 데몬이 모든 인터페이스를 바인딩할 때.

## 작업공간 관리

CLI([CLI 작업공간 명령](/docs/reference/cli#paseo-workspace)):

```bash
paseo workspace ls
paseo run --workspace <workspace-id> "implement auth"
paseo workspace rename <workspace-id> "Auth rework"
```

보관은 `--force` 없이도 무시된 파일을 삭제할 수 있습니다. 이 명령을 실행하기 전에 [아카이브가 제거하는 항목](#what-archiving-removes)을 확인하세요.

```bash
paseo workspace archive <workspace-id>
```

작업 트리 지원 작업공간을 만들고 하나의 명령으로 첫 번째 에이전트 세션을 시작하려면 다음 안내를 따르세요.

```bash
paseo run \
  --new-workspace worktree \
  --worktree-mode branch-off \
  --new-branch feature/auth \
  --base origin/main \
  "implement auth"
```

### 보관처리로 제거되는 항목

Paseo는 작업 트리를 소유하고 있으며 아직 이를 사용하는 활성 작업공간이 없음을 확인할 수 있는 경우에만 작업 트리 디렉토리를 제거합니다. 로컬 작업공간이나 수동으로 생성된 작업 트리를 사용하여 작업공간을 보관하면 체크아웃이 디스크에 유지됩니다.

Paseo가 소유한 작업 트리의 제거가 예정된 경우 기본적으로 스테이징된 변경 사항, 스테이징되지 않은 변경 사항, Git에서 무시하지 않는 추적되지 않은 파일이 있으면 보관이 차단됩니다. `.worktreeinclude`로 복사된 파일을 포함하여 Git에서 무시하는 파일은 `--force` 없이도 디렉터리와 함께 삭제될 수 있습니다.

`--force`(API에서는 `force: true`)를 사용하면 보관 안전 검사를 건너뛰고 커밋하지 않은 변경 사항과 추적되지 않은 파일을 삭제할 수 있습니다. 소유권 및 활성 작업공간 검사는 여전히 적용됩니다. 정리 작업이나 제거가 실패해도 작업공간은 보관될 수 있습니다. CLI에서는 보고할 사유가 있는 경우 **RETAINED PATH** 및 **REASON**을 표시합니다. JSON 출력에서 `removedDirectory`는 제거 성공 여부를 나타내고, `directoryLeftBehind`가 있으면 남겨진 경로와 사유를 포함합니다.
