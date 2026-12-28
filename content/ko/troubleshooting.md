---
title: Troubleshooting
description: Fix Linux AppImage launch errors, missing providers, environment mismatches, and configuration reload issues.
nav: Troubleshooting
order: 90
category: Community
---

# 문제 해결

## Linux에서는 AppImage가 열리지 않습니다.

다운로드한 AppImage를 실행 가능하게 만들고 터미널에서 실행하면 오류 출력을 읽을 수 있습니다.

```bash
chmod +x Paseo-x86_64.AppImage
./Paseo-x86_64.AppImage
```

인쇄되는 경우 `error loading libfuse.so.2`, FUSE 없이 실행:

```bash
./Paseo-x86_64.AppImage --appimage-extract-and-run
```

다음을 설치할 수도 있습니다. `.deb` Debian이나 Ubuntu의 패키지 또는 `.rpm` Fedora의 패키지, [다운로드 페이지](https://paseo.sh/download).

## Paseo는 제공자를 찾을 수 없습니다

이미 설치한 공급자는 **설치되지 않음**으로 표시됩니다.

Paseo는 번들로 묶는 대신 머신에 설치된 에이전트 CLI를 실행합니다(참조: [공급자](/docs/providers)). 쉘이 바이너리 디렉토리만 추가하는 경우 `PATH` 특정 조건에서는 데몬이 명령을 찾지 못할 수도 있습니다.

### Paseo가 보는 것을 살펴보세요

**설정 → 호스트 → 공급자**를 열고 공급자를 선택한 다음 해당 공급자의 ⋮ 메뉴에서 **진단 보고서**를 선택하세요. 다음 행을 확인하세요.

- **해결된 경로**: Paseo가 바이너리를 찾은 위치 또는 `not found`.
- **Daemon PATH**: 데몬이 검색하는 `PATH`입니다. 새로운 터미널에서 `echo $PATH`와 비교해 보세요.
- **버전**: 바이너리가 정상적으로 실행되는지 여부입니다.

단말기나 에이전트에게 동일한 보고서를 요청할 수 있습니다.

```bash
paseo provider diagnostic <provider>
paseo --host <host:port> provider diagnostic <provider> --json
```

패스 `--host` 영향을 받은 데몬이 CLI의 기본 로컬 데몬이 아닌 경우.

A `not found` 바이너리 디렉토리가 누락된 **데몬 PATH**와 결합된 결과는 터미널이 해당 디렉토리를 볼 수 있지만 데몬은 볼 수 없음을 의미합니다.

### 경로 수정

지속적인 수정을 위해 바이너리 디렉터리를 다음 위치에 추가하세요. `PATH` 로그인 셸 구성에서 Paseo를 다시 시작하세요. 참조 [Paseo 환경이 터미널과 다를 수 있는 이유](#why-the-paseo-environment-can-differ-from-your-terminal).

대신 바이너리 경로를 직접 고정하려면 다음을 설정하세요. `command` in `~/.paseo/config.json`:

```json
{
  "agents": {
    "providers": {
      "claude": {
        "command": ["/absolute/path/to/claude"]
      }
    }
  }
}
```

`command` 걸립니다 `[binary, ...args]` 해당 공급자에 대한 기본 시작 명령을 대체합니다(참조: [커스텀 바이너리](/docs/providers/custom#custom-binary)). 실행 `which -a claude` 바이너리 경로를 찾으려면. 실행 `type -a claude` 여부를 확인하기 위해 `claude` 쉘 별칭 또는 함수입니다. Paseo가 바이너리를 직접 실행하기 때문에 별칭과 기능이 작동하지 않으므로 `command` 기본 실행 파일에서. 편집 후 `config.json`, 구성을 다시 로드합니다(참조: [config.json에 대한 변경 사항이 적용되지 않습니다.](#changes-to-configjson-do-not-take-effect)).

참조 [맞춤 제공업체](/docs/providers/custom) 대체 엔드포인트, 프로필, 사용자 정의 바이너리 및 ACP 에이전트의 경우 [공급자](/docs/providers) 에이전트별 설치 단계의 경우.

## 로그인을 별도로 확인하세요

공급자는 **준비됨**(`paseo provider ls`에서 **사용 가능**)을 표시할 수 있으며 메시지를 보낼 때 여전히 로그인 오류를 반환할 수 있습니다. Paseo는 Claude Code 및 Codex 실행 파일을 찾을 수 있는지 확인합니다. Antigravity의 경우 Paseo는 `agy`에서 보고한 버전도 확인합니다.

데몬과 동일한 사용자 및 공급자 환경을 사용하여 데몬 호스트에서 로그인을 확인하세요. 예를 들어 Claude Code에 대해 `claude auth status`를 실행합니다. 진단 보고서에는 진단이 해당 명령의 결과를 얻은 경우에만 **Auth** 행이 포함됩니다.

## Paseo 환경이 단말기와 다를 수 있는 이유

에이전트, 터미널 또는 작업공간 스크립트가 보고하는 경우 `command not found` 터미널에서 작동하는 도구의 경우 일반적으로 원인은 다음과 같습니다. `PATH` 불일치.

macOS 및 Linux의 경우 Dock 또는 애플리케이션 실행 프로그램에서 **데스크톱 앱**을 실행하면 터미널 없이도 최소한의 OS 환경이 제공됩니다. `PATH`. 시작 시 Paseo는 로그인 셸을 한 번 실행합니다(`$SHELL -i -l -c`), 해당 환경을 캡처하여 데몬과 데몬이 생성하는 모든 프로세스에 전달합니다. 새로운 터미널이 명령을 실행할 수 있다면 Paseo도 이를 찾아야 합니다. 테스트하려면 새 터미널을 엽니다.

다음을 사용하여 터미널에서 수동으로 데몬을 시작하는 경우 `paseo`, 로그인-셸 캡처 단계가 없습니다. 데몬은 해당 터미널의 환경을 직접 상속합니다.

셸 초기화 파일에서 누락된 도구를 수정하세요(`.zshrc`, `.zprofile`, `.bash_profile`또는 이에 상응하는 것), Paseo 내부에는 없습니다. 다음과 같은 버전 관리자 `asdf`, `mise`, 그리고 `nvm` 불일치의 가장 일반적인 원인이므로 새 로그인 셸에서 초기화해야 합니다.

Windows에서 Paseo는 실행된 환경을 사용하며 로그인-셸 캡처 단계를 실행하지 않습니다.

## 로그 읽기

시작, 공급자 또는 환경 문제를 진단할 때 두 개의 로그 파일을 확인하십시오.

- **데스크톱 앱**: 로그인-셸 확인을 기록합니다. 검색 `[login-shell-env]`. An `applied` 항목은 `PATH` 쉘을 로드하기 전과 후. 에이 `failed; keeping inherited env` 항목은 Paseo가 최소한의 환경으로 되돌아갔음을 의미하며 다음을 포함합니다. `reason` (예: 시간 초과, 셸 시작 스크립트의 0이 아닌 종료 또는 빈 출력) 느리거나 실패함 `.zshrc` or `.zprofile` 가장 흔한 원인입니다.
- **데몬**: `~/.paseo/daemon.log`, or `$PASEO_HOME/daemon.log` 사용자 정의를 설정할 때 `PASEO_HOME`.

데스크톱 앱 로그 위치:

| 플랫폼 | 경로                            |
| -------- | ------------------------------- |
| macOS    | `~/Library/Logs/Paseo/main.log` |
| 리눅스    | `~/.config/Paseo/logs/main.log` |
| 윈도우  | `%APPDATA%\Paseo\logs\main.log` |

## config.json에 대한 변경 사항이 적용되지 않습니다.

편집 후 구성 다시 로드 `~/.paseo/config.json`:

```bash
paseo reload
```

`paseo reload` 런타임 안전 설정을 즉시 적용하고 데몬을 다시 시작해야 하는 변경된 키를 나열합니다(참조: [구성 변경 사항 적용](/docs/configuration#apply-changes)). 파일에 잘못된 JSON이 포함되어 있거나 스키마 유효성 검사에 실패하면 Paseo는 아무것도 적용하지 않고 오류를 인쇄하므로 이를 수정하고 실행할 수 있습니다. `paseo reload` 다시. 시작 환경 변수 또는 CLI 플래그가 설정을 재정의하는 경우 reload는 이를 별도로 보고합니다.

다음 경우에만 데몬을 다시 시작하십시오. `paseo reload` 그것을 요구합니다. 실행 `paseo daemon restart`, 또는 앱에서 **설정 → 호스트 → 데몬**을 열고 **데몬 다시 시작**을 선택하세요. 실행 중인 에이전트 세션은 계속 실행되고 클라이언트는 자동으로 다시 연결됩니다.

## 추가 도움말

- [구성](/docs/configuration): `config.json`, 환경 변수 및 다시 로드 동작.
- [맞춤 제공업체](/docs/providers/custom): 엔드포인트, 별칭, 사용자 정의 바이너리 및 ACP 에이전트.
- [원격 액세스](/docs/server/remote-access): 장치를 직접 연결하거나 릴레이를 통해 연결합니다.
- [Paseo가 로그인 셸을 해결하는 방법](https://github.com/getpaseo/paseo/blob/main/packages/desktop/src/login-shell-env.ts): 데스크탑 시작 환경 로더의 소스 코드입니다.
- [문제 신고](https://github.com/getpaseo/paseo/issues) GitHub에서.
