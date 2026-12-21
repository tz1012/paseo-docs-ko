---
title: Configuration
description: Configure the Paseo daemon with config.json, apply changes live with paseo reload, and customize metadata generation.
nav: Configuration
order: 17
category: Features
---

# 구성

관리형 Paseo 데몬은 다음에서 설정을 로드합니다. `$PASEO_HOME/config.json` 그리고 내장된 기본값. 포그라운드 배포는 해당 파일 위에 환경 변수를 계층화할 수 있습니다.

## 구성이 존재하는 곳

기본적으로 Paseo는 홈 디렉토리를 다음 위치에 저장합니다. `~/.paseo`이며 기본 구성 파일은 다음과 같습니다.

```bash
~/.paseo/config.json
```

다음으로 홈 디렉터리를 재정의합니다. `PASEO_HOME` 아니면 지나가면서 `--home <dir>` CLI 명령에. 추가 `"$schema": "https://paseo.sh/schemas/paseo.config.v1.json"` 편집기 자동 완성 및 유효성 검사를 위해 또는 [`config.json` 스키마](/docs/reference/configuration#configjson).

## 우선순위

관리됨 `paseo daemon start` Paseo Desktop 실행 시 내장된 기본값이 적용됩니다. `config.json`. 상속된 데몬 설정 환경 변수는 관리형 실행에서 제거되므로 `config.json` 권위를 유지합니다.

전경 `paseo daemon run`, Docker 컨테이너 및 직접 감독자 출시 적용 배포 [환경 변수](/docs/reference/configuration#environment-variables) 이후 `config.json`. 기존 레거시 감독자 플래그는 작업자를 다시 시작해도 우선 순위를 유지합니다. 다음과 같은 필드를 나열하십시오. `daemon.hostnames` 그리고 `daemon.cors.allowedOrigins` 소스 전체에 추가합니다.

## 최소한의 예

수신 주소, 허용된 호스트 이름 및 내장 에이전트 도구를 구성합니다. `config.json`:

```json
{
  "$schema": "https://paseo.sh/schemas/paseo.config.v1.json",
  "version": 1,
  "daemon": {
    "listen": "127.0.0.1:6767",
    "hostnames": ["localhost", ".localhost"],
    "tools": {
      "enabled": true
    }
  }
}
```

## 변경사항 적용 {#apply-changes}

편집 `config.json` CLI를 통해 안전하게:

```bash
paseo daemon config get daemon.listen --home ~/paseo-test
paseo daemon config set daemon.listen 127.0.0.1:6800 --home ~/paseo-test
paseo daemon config unset features.webUi.enabled --home ~/paseo-test
```

`get [path]` 홈 디렉터리를 생성하지 않고 구성된 값을 읽고 누락된 필드를 설정되지 않은 것으로 표시합니다. `set` JSON 값을 먼저 구문 분석하고 문자열로 대체합니다(패스 `--string` 리터럴 문자열을 강제로 적용합니다). 통과하다 `--json` JSON 출력의 경우 점이 포함된 동적 키의 경우 전체 개체 JSON을 사용합니다. 알 수 없는 경로, 유효하지 않은 값, 유효하지 않은 기존 파일은 쓰지 않고 거부됩니다. 비밀번호 관리 `paseo daemon set-password`.

유효한 편집은 파일을 저장하고 인스턴스에 연결할 수 있는 경우 데몬을 한 번 다시 로드합니다. 출력은 적용된 변경 사항, 다시 시작이 필요한 경로 및 배포 재정의를 구분합니다. 중지되었거나 연결할 수 없는 인스턴스는 **저장됨; 적용되지 않음**, 다시 로드에 실패하면 **저장됨이 보고됩니다. 저장된 파일을 유지하는 동안 0이 아닌 종료로 인해 다시 로드에 실패했습니다**. 구성 편집은 데몬을 암시적으로 다시 시작하지 않습니다.

편집 후 `config.json` 편집기에서 직접 실행 중인 데몬을 다시 로드합니다.

```bash
paseo reload
```

데몬은 변경 사항을 적용하기 전에 전체 파일의 유효성을 검사합니다. 다음과 같은 실시간 다시 로드 가능 설정을 적용합니다. `daemon.tools`, `agents.providers`, 그리고 `daemon.auth.password` 즉시 다시 시작해야 하거나 배포 재정의에 의해 제어되는 나머지 경로를 나열합니다(`overrideControlledPaths`).

기본 주소 변경 등의 설정 `daemon.listen` 또는 편집 `log` 다시 시작해야 합니다. 아래에서 전체 경로별 목록을 검토하세요. [다시 로드 가능 및 재시작 필수 설정](/docs/reference/configuration#reloadable-settings). 언제 `paseo reload` 다시 시작해야 하는 경로를 보고하고 다음을 실행합니다.

```bash
paseo daemon restart
```

## 공통 설정

### 수신 주소

세트 `daemon.listen` 단일 TCP 주소, 쉼표로 구분된 TCP 주소 목록(예: `127.0.0.1:6767,100.101.102.103:6767`) 또는 Unix 소켓이나 명명된 파이프 경로(쉼표가 포함되어 있더라도 항상 하나의 주소로 처리됨).

첫 번째 주소는 기본 리스너이며 변경하려면 다시 시작해야 합니다. 추가 TCP 수신기 추가 또는 제거는 실시간으로 적용됩니다. `paseo reload`, 추가 리스너를 제거하면 이를 사용하는 클라이언트의 연결이 끊어집니다. 데몬은 사용할 수 없는 추가 주소를 다시 시도하고 해당 상태를 다음과 같이 보고합니다. `paseo daemon status`.

### 에이전트 제공자 및 유휴 런타임

기본 제공 공급자 재정의 및 사용자 지정 공급자를 구성합니다. `agents.providers` 다음 [공급자](/docs/providers).

Paseo는 기본 안전 규칙과 구현된 공급자 확인이 정리를 허용하고 다음 프롬프트가 동일한 대화를 재개하는 1시간 후에 재개 가능한 유휴 에이전트 런타임을 릴리스합니다. `agents.idleRuntimeCleanup` 기본값은 `true`. **설정 → 호스트 → 데몬**(**유휴 에이전트 해제**) 또는 다음에서 끄세요. `config.json`:

```json
{
  "agents": {
    "idleRuntimeCleanup": false
  }
}
```

변경 사항은 설정 및 다음 항목에 실시간으로 적용됩니다. `paseo reload`. 활성 작업, 하위 에이전트, 보류 중인 완료 알림 및 실행 중인 ACP 터미널로 인해 정리가 방지됩니다.

### 작업 트리

Paseo는 아래에 관리형 작업 트리를 생성합니다. `$PASEO_HOME/worktrees` 기본적으로. 세트 `worktrees.root` 새 작업 트리를 다른 곳에 배치(상대 경로는 `PASEO_HOME`, 변경 사항을 적용하려면 데몬을 다시 시작해야 합니다):

```json
{
  "worktrees": {
    "root": "/mnt/fast/paseo-worktrees"
  }
}
```

프로젝트별 작업 트리 설정 명령, 해체 후크, 스크립트 및 서비스가 상주합니다. [`paseo.json`](/docs/worktrees#paseojson) 저장소 루트에서.

### 비밀번호 인증 및 릴레이 {#password-authentication}

실행 `paseo daemon set-password` 비밀번호로 네트워크 HTTP 및 WebSocket 액세스를 보호합니다. 비밀번호 우선 순위, 페어링 초대 및 권한 사전 설정이 실시간으로 제공됩니다. [액세스 및 권한](/docs/server/access-and-permissions).

다음을 사용하여 옵트인 릴레이를 제어합니다. `daemon.relay.enabled` 그리고 `daemon.relay.requireProtectedSecurity`. 페어링 및 연결 흐름은 다음에서 다룹니다. [원격 액세스](/docs/server/remote-access), 암호화 프로토콜 및 기본값은 다음에 설명되어 있습니다. [릴레이 암호화](/docs/security/relay-encryption).

### 웹 UI, 로깅, 음성이 번들로 제공됨

- **번들 웹 UI**: 활성화하여 데몬에서 직접 브라우저 클라이언트를 제공합니다. `features.webUi.enabled` 에 설명된 대로 [자체 호스팅 웹 UI](/docs/server/web-ui).
- **로깅**: 콘솔 세부 정보 및 순환된 파일 로그를 조정합니다. [`log` 참조](/docs/reference/configuration#log).
- **음성**: 아래에서 로컬 또는 클라우드 받아쓰기 및 음성 모드를 구성합니다. `features.dictation` 그리고 `features.voiceMode` in [음성](/docs/voice).

## 메타데이터 생성 {#metadata-세대}

Paseo는 작은 백그라운드 모델 호출을 사용하여 활성 에이전트 세션과 별도로 짧은 텍스트 아티팩트를 생성합니다.

- **작업 공간 제목:** 사이드바에 표시되는 짧은 작업 모양 라벨입니다.
- **작업 트리 분기 이름:** 새로운 작업 트리 지원 작업 공간을 위한 분기 슬러그입니다.
- **커밋 메시지:** 단계적이거나 보류 중인 변경 사항에 대해 초안을 작성한 간결한 메시지입니다.
- **풀 요청 제목 및 본문:** 풀 요청을 열 때 diff에서 초안이 작성됩니다.

### 모델 선택

Paseo는 **자동**(기본값) 및 **수동** 모드를 지원합니다. **설정 → 호스트 → 작업공간** 또는 아래에서 구성하세요. `agents.metadataGeneration.providers` in `config.json`. 변경사항은 실시간으로 적용됩니다. `paseo reload`.

**자동** 모드에서 Paseo는 후보가 성공할 때까지 순서대로 후보를 시도합니다.

1. 매칭 `haiku` 활성화된 공급자의 모델.
2. `gpt-5.4-mini` (낮은 추론).
3. `minimax-m3`.
4. `nemotron-3-super`.
5. 최후의 수단으로 해당 에이전트 세션 또는 초안에 대해 현재 선택된 모델.

목록을 위에서 아래로 시도하기 전에 일치하지 않는 기본값은 건너뛰고 중복 항목은 제거됩니다.

**수동** 모드에서 Paseo는 다음에 나열된 모델만 시도합니다. `agents.metadataGeneration.providers` 기본 제공 기본값이나 선택한 모델을 추가하지 않습니다. 구성된 모든 모델이 실패하면 작업 영역 제목과 분기 이름을 건너뛰고 커밋 및 풀 요청에 자리 표시자 텍스트가 수신됩니다. 실패는 다음에 기록됩니다. `$PASEO_HOME/daemon.log` 공급자, 모델 및 오류가 있습니다.

```json
{
  "agents": {
    "metadataGeneration": {
      "providers": [
        { "provider": "claude", "model": "claude-haiku-4-5-20251001", "thinkingOptionId": "low" },
        { "provider": "opencode" }
      ]
    }
  }
}
```

각 항목에는 다음이 허용됩니다.

- `provider` (필수): 내장 공급자 ID에는 다음이 포함됩니다. `claude`, `codex`, `copilot`, `opencode`, `pi`, 그리고 `omp`또는 사용자 정의 공급자 ID.
- `model` (선택 사항): 특정 모델 ID입니다. 해당 공급자의 기본 모델을 사용하려면 생략하세요.
- `thinkingOptionId` (선택 사항): 해당 모델이 지원하는 추론 또는 사고 수준입니다.

**설정 → 호스트 → 작업 공간**에서 모델을 선택하면 첫 번째 항목이 대체됩니다. `agents.metadataGeneration.providers` 목록의 나머지 부분을 유지합니다. **자동**으로 다시 전환하면 목록이 지워집니다.

### 호스트 전체 지침

**메타데이터 생성 → 지침** 아래의 **설정 → 호스트 → 작업공간**에서 호스트 전체 스타일 지침을 설정하거나 `config.json` (라이브에 적용 `paseo reload`):

```json
{
  "agents": {
    "metadataGeneration": {
      "instructions": "Write in Simplified Chinese. Keep phrasing consistent across titles and commits. Do not use em dashes."
    }
  }
}
```

호스트 지침은 제목, 지점 이름, 커밋 메시지 및 풀 요청 초안에 대한 Paseo의 기본 스타일과 함께 적용됩니다. 프로젝트가 스타일 지침도 정의하는 경우 `paseo.json`, 충돌 시 적용 및 프로젝트 지침이 우선 적용됩니다. 기능적 요구 사항(유효한 Git 분기 이름 및 JSON 출력 형식)이 항상 적용됩니다.

### 프로젝트별 지침

추가하여 저장소별 문구를 사용자 정의하세요. `metadataGeneration.<key>.instructions` to [`paseo.json`](/docs/reference/configuration#paseojson) 저장소 루트에서. Paseo는 저장소의 작업 트리에서 다음 지침을 읽습니다.

```json
{
  "metadataGeneration": {
    "title": { "instructions": "Keep titles to a few words, no leading verb." },
    "branchName": { "instructions": "Use the format <type>/<scope>-<short-desc>." },
    "commitMessage": { "instructions": "Follow Conventional Commits." },
    "pullRequest": { "instructions": "Include a Testing section in the body." }
  }
}
```

각 키는 선택 사항입니다. 키를 설정하면 해당 메타데이터 유형에 대한 Paseo의 기본 스타일을 추가하는 대신 대체하지만 기능적 출력 요구 사항은 계속 적용됩니다.
