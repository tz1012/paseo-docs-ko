---
title: Configuration
description: Configure managed instances and foreground deployments.
nav: Configuration
order: 40
category: Configuration
---

# 구성

관리형 인스턴스는 홈의 `config.json`과 기본값에서 구성을 로드합니다. 포그라운드 배포는 환경 변수로 해당 파일을 재정의할 수 있습니다.

## 구성이 존재하는 곳

기본적으로 Paseo는 `~/.paseo`을 홈 디렉터리로 사용합니다. 구성 파일은 다음과 같습니다.

```bash
~/.paseo/config.json
```

`PASEO_HOME`을 설정하거나 CLI 명령에서 `--home`을 선택하여 홈 디렉터리를 변경할 수 있습니다.

## 우선순위

관리형 `start`와 Desktop은 기본값을 적용한 다음 `config.json`을 적용합니다. 상속된 데몬 설정 환경 변수는 실행 환경에서 제거됩니다.

포그라운드 `paseo daemon run`, Docker, 직접 실행한 슈퍼바이저는 파일 뒤에 환경 변수를 적용합니다. 기존 레거시 슈퍼바이저 플래그는 워커를 재시작해도 우선순위를 유지합니다. 배포 재정의를 변경하려면 해당 배포를 중지하고 다시 시작해야 합니다. 호스트 이름과 CORS 출처를 비롯한 목록은 여러 소스의 값을 추가합니다.

## 예

수신 주소, 호스트 이름 및 MCP를 구성하는 최소 예:

```json
{
  "$schema": "https://paseo.sh/schemas/paseo.config.v1.json",
  "version": 1,
  "daemon": {
    "listen": "127.0.0.1:6767",
    "hostnames": ["localhost", ".localhost"],
    "mcp": { "enabled": true }
  }
}
```

`daemon.hostnames`이 기본 필드입니다. 이전 `daemon.allowedHosts` 이름은 이전 버전과의 호환성을 위해 더 이상 사용되지 않는 별칭으로 여전히 작동합니다.

## 변경 사항 적용

CLI를 통해 선택한 파일을 편집하세요.

```bash
paseo daemon config get daemon.listen --home ~/paseo-test
paseo daemon config set daemon.listen 127.0.0.1:6800 --home ~/paseo-test
paseo daemon config unset features.webUi.enabled --home ~/paseo-test
```

`get [path]`는 구성된 값을 보고하고 누락된 필드를 설정되지 않음으로 표시합니다. 홈을 생성하지는 않습니다. `set`은 JSON을 파싱하고, 그렇지 않으면 입력을 문자열로 처리합니다. `--string`은 리터럴 문자열을 강제합니다. `--json`은 출력 형식을 선택합니다. 점이 포함된 동적 키에는 전체 객체 JSON을 사용하세요. 알 수 없는 경로, 잘못된 값, 유효하지 않은 기존 파일은 쓰지 않고 거부됩니다. 비밀번호에는 `set-password`를 사용하세요.

편집에 성공하면 검증된 파일을 저장하고 인스턴스에 도달할 수 있는 경우 한 번 다시 로드합니다. 출력은 적용된 변경, 재시작 요구 사항, 배포 재정의를 구분합니다. 중지되었거나 바인딩되지 않았거나 도달할 수 없는 인스턴스는 **저장됨, 적용되지 않음**을 보고합니다. 다시 로드에 실패하면 0이 아닌 종료 코드와 함께 **저장됨, 다시 로드 실패**를 보고하며 파일은 저장된 상태로 남습니다. 편집은 암시적으로 재시작하지 않습니다.

`config.json`을 직접 편집한 뒤에는 다시 로드하세요.

```bash
paseo reload
```

데몬은 변경을 적용하기 전에 전체 파일을 검증합니다. 런타임에 안전한 변경을 적용하고, 재시작이 필요한 설정을 나열합니다. 재시작이 필요한 경로를 보고하면 다음을 실행하세요.

```bash
paseo daemon restart
```

런타임에 안전한 설정에는 릴레이 활성화, MCP 설정, 브라우저 도구, 호스트 이름, CORS 출처, 신뢰할 수 있는 프록시, Git 프로세스 제한, 에이전트 및 터미널 프로필, 공급자 정의, 메타데이터 생성, 앱 기본 URL, 공급자 카탈로그 시간 초과, 전역 플러그인 스위치가 포함됩니다. 이러한 설정 중 하나를 제거하면 필드가 생략됐을 때의 동작이 적용되며, 공급자를 제거하면 이후 실행에서 해당 공급자가 제거됩니다.

새 Paseo 홈에서는 `daemon.relay.enabled`를 제거하면 릴레이가 비활성화됩니다. 시작할 때부터 이 필드가 없었던 데몬은 호환성을 위해 기존의 릴레이 활성화 동작을 유지합니다. 이전 구성을 편집할 때는 `daemon.relay.enabled`를 명시적으로 설정하세요.

유휴 런타임 정리, 기본 수신 주소, 인증, 릴레이 엔드포인트와 TLS, 작업 트리 할당, 번들 웹 UI, 로깅, 음성 인식, 음성, 자격 증명, 로컬 모델 설정은 재시작해야 합니다. 다시 로드는 같은 파일의 다른 유효한 변경을 적용한 후 이 경로들을 보고합니다.

배포 환경 변수와 레거시 슈퍼바이저 플래그가 항상 우선합니다. 실행 재정의 때문에 변경된 파일 설정이 적용되지 않으면 다시 로드 결과의 `overrideControlledPaths`에 보고됩니다. 수신 주소, 비밀번호, 릴레이 엔드포인트와 TLS, 웹 UI 설정, 로깅, 음성 인식, 음성 구성이 여기에 포함됩니다. 호스트 이름과 CORS 출처 같은 목록 설정은 여러 소스의 값을 계속 추가하므로 `config.json` 값도 적용됩니다. 파일 값을 우선하려면 재정의 없이 배포를 중지하고 다시 시작하세요.

## 수신 주소

`daemon.listen`을 하나의 TCP 주소나 쉼표로 구분한 TCP 주소 목록(예: `127.0.0.1:6767,100.101.102.103:6767`)으로 설정하세요. Unix 소켓이나 명명된 파이프 경로는 쉼표가 포함되어 있어도 항상 하나의 주소입니다. `PASEO_LISTEN`과 `--listen`도 같은 형식을 받습니다.

첫 번째 주소가 기본 리스너입니다. 이 주소를 변경한 뒤에는 다시 시작하세요. 데몬이 실행 중일 때 추가 TCP 리스너의 변경 사항을 적용하려면 `paseo reload`를 실행하세요. 데몬은 사용할 수 없는 추가 주소에 계속 재시도하고 그 상태를 `paseo daemon status`에 보고합니다. 추가 주소를 제거하면 그 주소를 사용 중인 클라이언트의 연결이 끊어집니다.

수신 주소 목록을 지원하지 않는 데몬 버전으로 다운그레이드하기 전에는 주소를 하나만 사용하세요.

## 에이전트 제공업체

Paseo가 제공하는 일류 서비스와 `agents.providers` 아래에 추가하는 사용자 정의 항목인 에이전트 제공업체는 자체 페이지에 문서화되어 있습니다.

멘탈 모델은 [제공자](/docs/providers)를 참조하고 Paseo가 시작할 수 있는 에이전트의 전체 목록은 [지원 제공자](/docs/supported-providers)를 참조하세요. Anthropic 호환 엔드포인트(Z.AI, Alibaba/Qwen), 여러 프로필, 사용자 정의 바이너리, ACP 에이전트 및 `additionalModels` 병합 동작에서 Claude를 지정하려면 [사용자 정의 공급자](/docs/custom-providers)를 참조하세요. 전체 필드 참조는 GitHub([docs/custom-providers.md](https://github.com/getpaseo/paseo/blob/main/docs/custom-providers.md))에 있습니다.

## 유휴 런타임

Paseo는 데몬 기준선에서 정리를 허용하고 구현된 제공자 검사에서도 안전하다고 판단할 때, 한 시간 동안 유휴 상태인 재개 가능한 에이전트 프로세스를 해제합니다. 다음 프롬프트를 보내면 같은 대화가 재개됩니다. 호스트 전체에서 이 기능을 비활성화하려면 **설정 → 호스트 → 데몬**에서 **유휴 에이전트 해제**를 끄거나 다음을 사용하세요.

```json
{ "agents": { "idleRuntimeCleanup": false } }
```

이 설정의 기본값은 `true`입니다. 설정에서 변경하면 즉시 적용되고, 구성 파일을 편집하면 구성을 다시 로드할 때 적용됩니다. 다시 활성화해도 기존 유휴 타임스탬프는 유지됩니다. 에이전트별 설정은 없습니다. 런타임 안전 검사가 없는 제공자에도 같은 데몬 기준선과 한 시간의 유휴 기간이 적용됩니다. 활성 작업, 하위 에이전트, 대기 중인 완료 알림은 정리를 막습니다. ACP 어댑터는 실행 중인 ACP 터미널이 있으면 출력이 없는 터미널도 포함해 런타임을 유지하지만, 종료된 터미널은 정리를 막지 않습니다. 이 검사는 제공자가 내부적으로 실행한 프로세스를 검사하지 않습니다.

## 작업 트리

새 작업 트리는 기본적으로 `$PASEO_HOME/worktrees` 아래에 생성됩니다. 새 작업 트리를 다른 곳에 배치하려면 `worktrees.root`을 설정하세요.

```json
{
  "worktrees": {
    "root": "/mnt/fast/paseo-worktrees"
  }
}
```

상대 경로는 `PASEO_HOME`에 대해 확인됩니다. 기존 작업 트리는 그대로 유지됩니다. 이 설정을 변경하면 Paseo가 앞으로 Paseo 관리 작업 트리를 생성하고 검색하는 위치만 변경됩니다.

## 목소리

Voice는 `features.dictation`과 `features.voiceMode`를 통해 구성합니다. 제공자 자격 증명과 옵션은 `features.dictation.stt`, `features.voiceMode.stt`, `features.voiceMode.tts`에 인라인으로 둡니다.

음성 철학, 아키텍처, 전체 로컬/OpenAI 설정 예시는 [음성 문서](/docs/voice)를 참조하세요.

## 번들로 제공되는 웹 UI

데몬은 동일한 HTTP 서버에서 브라우저 웹 클라이언트를 제공할 수 있습니다. 이는 공식 Docker 이미지에서 활성화되어 있으며 일반 CLI 및 데스크톱 관리 데몬에서는 기본적으로 비활성화되어 있습니다.

CLI에서 활성화합니다.

```bash
paseo daemon config set features.webUi.enabled true
paseo daemon start
```

또는 환경 변수를 설정하십시오.

```bash
PASEO_WEB_UI_ENABLED=true paseo daemon run
```

또는 `config.json`에 유지합니다.

```json
{
  "features": {
    "webUi": {
      "enabled": true
    }
  }
}
```

활성화되면 데몬 HTTP 원본(예: `http://localhost:6767/`)을 열어 웹 앱을 로드합니다. 데몬 인증 없이 정적 UI 파일이 로드됩니다. API 및 WebSocket 요청에는 여전히 구성된 비밀번호가 필요합니다.

## 로깅

데몬 로깅은 기본적으로 별도의 콘솔과 파일 싱크를 사용합니다.

- 콘솔: `info` 이상
- 파일(`$PASEO_HOME/daemon.log`): `trace` 이상
- 파일 회전: `10m` 최대 파일 크기, 활성 파일과 별도로 회전 파일 `3`개 보관

```json
{
  "log": {
    "console": {
      "level": "info",
      "format": "pretty"
    },
    "file": {
      "level": "trace",
      "path": "daemon.log",
      "rotate": {
        "maxSize": "10m",
        "maxFiles": 3
      }
    }
  }
}
```

기존 필드 `log.level` 및 `log.format`은 계속 지원되며 새 대상 설정에 매핑됩니다.

## 비밀번호 인증

데몬 비밀번호는 브라우저 세션과 `--host localhost:6767` 같은 명시적 대상을 비롯한 네트워크 접근을 보호합니다. `/api/health`의 상태 확인은 계속 공개됩니다. 로컬 CLI와 Desktop은 전용 소켓 또는 명명된 파이프를 통해 연결하므로 비밀번호가 필요하지 않습니다.

비밀번호를 설정하는 가장 쉬운 방법은 CLI를 사용하는 것입니다.

```bash
paseo daemon set-password
```

그러면 비밀번호를 묻는 메시지가 표시되고 bcrypt 해시가 `config.json`에 기록되며 데몬을 다시 시작하라는 메시지가 표시됩니다. 인증은 시작 설정이므로 `paseo reload`도 재시작이 필요하다고 보고합니다.

또는 `PASEO_PASSWORD` 환경 변수를 설정합니다(일반 텍스트, 시작 시 자동으로 해시됨).

```bash
PASEO_PASSWORD=my-secret paseo daemon start
```

또는 `config.json`에 직접 해시를 작성합니다.

```json
{
  "daemon": {
    "auth": {
      "password": "$2b$12$..."
    }
  }
}
```

비밀번호를 설정한 후 데몬을 다시 시작하면 변경 사항이 적용됩니다.

### 비밀번호로 연결하기

CLI는 다음 순서로 비밀번호를 선택합니다.

1. `tcp://` 호스트 URI의 `password` 쿼리 매개변수:

   ```bash
   paseo --host "tcp://192.168.1.10:6767?password=my-secret" ls
   ```

2. 호스트에 내장된 비밀번호가 없을 때 대체 수단으로 사용되는 `PASEO_PASSWORD` 환경 변수(`localhost:6767`, 베어 `host:port` 또는 `password=` 쿼리가 없는 `tcp://` 호스트에서 작동):

   ```bash
   PASEO_PASSWORD=my-secret paseo --host localhost:6767 ls
   PASEO_PASSWORD=my-secret paseo --host 192.168.1.10:6767 ls
   ```

URI의 `password=`은 항상 env var보다 우선하므로 `PASEO_PASSWORD`을 전역적으로 설정하고 URI에 비밀번호를 입력하여 다른 데몬을 계속 대상으로 지정할 수 있습니다.

모바일 앱의 직접연결 설정 화면에서 비밀번호를 입력하세요.

## 릴레이

새 Paseo 홈 디렉터리에는 `daemon.relay.enabled: false`을 쓰세요. Paseo는 장치를 페어링할 때 릴레이를 활성화하기 전에 묻습니다. 기존 Paseo 홈 디렉터리는 저장된 값을 유지합니다. 연결 방법을 선택 및 구성하려면 [연결](/docs/connectivity)을 참조하고, 릴레이 암호화 모델은 [보안](/docs/security)을 참조하세요.

`config.json`에서 지속 값을 설정합니다.

```json
{
  "daemon": {
    "relay": {
      "enabled": true
    }
  }
}
```

`PASEO_RELAY_ENABLED=true|false`는 포그라운드 배포에서 파일을 재정의합니다. 관리형 `start`는 파일을 사용합니다. 앱 또는 `paseo daemon pair --relay`에서 릴레이를 변경하기 전에 배포를 종료하고 재정의 없이 다시 시작하세요.

## 공통 환경 변수

- `PASEO_HOME`, Paseo 홈 디렉토리 설정
- `PASEO_HOST`, CLI 명령의 대상 데몬 설정
- `PASEO_PASSWORD`, 데몬에서 요구할 비밀번호(일반 텍스트, 시작 시 해시됨) CLI에서 호스트 URI에 비밀번호가 포함되어 있지 않을 때 연결하는 데 사용되는 비밀번호
- `PASEO_LISTEN`, `daemon.listen` 재정의
- `PASEO_RELAY_ENABLED`, 이 데몬 실행에 대한 아웃바운드 릴레이를 활성화 또는 비활성화합니다.
- `PASEO_HOSTNAMES`, `daemon.hostnames` 재정의/연장
- `PASEO_ALLOWED_HOSTS`, `PASEO_HOSTNAMES`에 대한 더 이상 사용되지 않는 별칭
- `PASEO_WEB_UI_ENABLED`, 데몬 제공 웹 UI 활성화 또는 비활성화
- `PASEO_WEB_UI_DIST_DIR`, 데몬 웹 UI 빌드 디렉터리 재정의
- `PASEO_TRUSTED_PROXIES`, `X-Forwarded-*` 헤더에 대해 신뢰할 수 있는 역방향 프록시 범위를 구성합니다.
- `PASEO_LOG_CONSOLE_LEVEL`, `log.console.level` 재정의
- `PASEO_LOG_FILE_LEVEL`, `log.file.level` 재정의
- `PASEO_LOG_FILE_PATH`, `log.file.path` 재정의
- `PASEO_LOG_FILE_ROTATE_SIZE`, `log.file.rotate.maxSize` 재정의
- `PASEO_LOG_FILE_ROTATE_COUNT`, `log.file.rotate.maxFiles` 재정의
- `PASEO_LOG`, `PASEO_LOG_FORMAT`, 레거시 로그 재정의(계속 지원됨)
- `OPENAI_API_KEY`, `OPENAI_BASE_URL`, 사이트 값이나 엔드포인트 환경 변수 값이 없을 때 사용할 음성 자격 증명과 기본 URL의 대체값
- `OPENAI_STT_API_KEY`, `OPENAI_STT_BASE_URL`, 받아쓰기 또는 음성 모드 STT 사이트에 저장된 값이 없을 때 사용할 음성-텍스트 키와 기본 URL의 대체값
- `OPENAI_TTS_API_KEY`, `OPENAI_TTS_BASE_URL`, 음성 모드 TTS 사이트에 저장된 값이 없을 때 사용할 텍스트-음성 키와 기본 URL의 대체값
- `PASEO_VOICE_LLM_PROVIDER`, 음성 LLM 제공업체 무시(`claude`, `codex`, `opencode`)
- `PASEO_DICTATION_STT_PROVIDER`, `PASEO_VOICE_STT_PROVIDER`, `PASEO_VOICE_TTS_PROVIDER`, 음성 공급자 선택 무시(`local` 또는 `openai`)
- `PASEO_LOCAL_MODELS_DIR`, 로컬 모델 디렉터리 제어
- `PASEO_DICTATION_LOCAL_STT_MODEL`, 로컬 받아쓰기 STT 모델 재정의
- `PASEO_VOICE_LOCAL_STT_MODEL`, `PASEO_VOICE_LOCAL_TTS_MODEL`, 로컬 음성 STT/TTS 모델 재정의
- `PASEO_DICTATION_LANGUAGE`, `PASEO_VOICE_LANGUAGE`, 받아쓰기 및 음성 STT 언어 무시
- `PASEO_VOICE_LOCAL_TTS_SPEAKER_ID`, `PASEO_VOICE_LOCAL_TTS_SPEED`, 선택적으로 로컬 음성 TTS 튜닝

## 스키마

편집기 자동 완성/검증을 위해 `$schema`을 다음과 같이 설정합니다.

```
https://paseo.sh/schemas/paseo.config.v1.json
```
