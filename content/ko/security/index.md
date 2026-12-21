---
title: Security overview
description: Trust boundaries, local secret protection, DNS rebinding checks, desktop sandboxing, and credential isolation in Paseo.
nav: Security overview
order: 80
category: Security & Privacy
---

# 보안 개요

Paseo는 로컬 우선 클라이언트-서버 시스템입니다. 데몬은 컴퓨터에서 실행되고 코딩 에이전트를 로컬로 관리하며 계정이 필요하지 않거나 원격 분석을 보내지 않습니다. 코드는 컴퓨터나 서버에 유지됩니다.

원격 세션은 다음으로 보호됩니다. [릴레이 암호화](/docs/security/relay-encryption), 고객 승인은 다음에 의해 결정됩니다. [액세스 및 권한](/docs/server/access-and-permissions).

## 신뢰 경계

기본적으로 데몬은 다음을 수신합니다. `127.0.0.1:6767` OS 사용자로 실행됩니다. 인증이 구성되지 않으면 해당 소켓에 도달할 수 있는 모든 로컬 프로세스가 데몬을 제어할 수 있습니다. localhost 외부에 데몬을 노출하는 경우(예: 바인딩 `0.0.0.0`, Docker 포트 게시 또는 역방향 프록시 추가) [데몬 비밀번호](/docs/server/access-and-permissions#daemon-password) or [접근 제어](/docs/server/access-and-permissions#access-control) 직접 연결 앞에서 TLS를 종료합니다.

로컬 CLI 명령과 Paseo Desktop은 별도의 사용자 전용 IPC 소켓(`ownerEndpoint`): 모드 `0600` 내부의 유닉스 소켓 `0700` 사용자 소유의 런타임 디렉터리 또는 현재 사용자로 제한된 임의의 128비트 Windows 명명된 파이프, `Administrators`, 그리고 `SYSTEM`. 도달할 수 있는 프로세스 `ownerEndpoint` 데몬 비밀번호 없이 소유자로 인증합니다. 유지하다 `$PASEO_HOME` 비공개이며 이 소켓을 절대 전달하지 마세요.

### 직접 연결 {#direct-connections}

릴레이가 비활성화되면 클라이언트는 localhost, LAN, Tailscale 또는 다른 VPN, SSH 터널링 또는 TLS 역방향 프록시를 통해 직접 연결됩니다. 직접 HTTP 및 WebSocket 연결은 릴레이 암호화 계층을 추가하지 않으므로 TLS를 종료하거나 신뢰할 수 없는 네트워크에서 암호화된 터널을 사용하고 localhost를 넘어 데몬을 노출하기 전에 인증을 구성합니다. 참조 [원격 액세스](/docs/server/remote-access) 직접, Tailscale, SSH 및 역방향 프록시 연결을 위한 설정 단계입니다.

### 데몬 상태 보호

연결된 클라이언트는 외부의 일반 파일에 대한 데몬 사용자의 파일 시스템 액세스로 작동합니다. `$PASEO_HOME`. 내부 `$PASEO_HOME`, 데몬 파일 API는 문제를 해결한 후 두 가지 보호 계층을 적용합니다. `..` 세그먼트 및 심볼릭 링크(다음을 가리키는 작업공간의 심볼릭 링크 포함) `$PASEO_HOME`):

- **소유자를 포함한 모든 클라이언트에 대해 차단됨**: 읽기, 쓰기, 디렉터리 목록, 파일 감시, 다운로드 및 경로 제안은 항상 거부됩니다. `terminal-worker/`, `local-credential*`, `daemon-keypair.json*`, `client-keypair.json*`, `hub-relationship*`, `hub-credentials.json*`, 그리고 `hosts.json*` (원자 임시 파일 포함).
- **범위가 지정된 주체**: 둘 다 없는 클라이언트 `daemon.manage` 그리고 `access.manage` 내부에 있는 6개의 사용자 콘텐츠 폴더에만 액세스할 수 있습니다. `$PASEO_HOME`: `worktrees/` (or `worktrees.root` 안에 넣었을 때 `$PASEO_HOME`), `uploads/`, `paseo-attachments/`, `desktop-attachments/`, `plans/`, 그리고 `workspaces/`. 소유자는 다음과 같은 비밀이 아닌 데몬 파일을 계속 읽을 수 있습니다. `config.json` 그리고 `daemon.log`.

이 가드는 클라이언트 파일 API 요청에 적용됩니다. 코딩 에이전트 및 터미널은 데몬 OS 사용자로 직접 실행되며 읽을 수 있습니다. `$PASEO_HOME` 별도의 OS 사용자, 컨테이너 또는 VM에 격리되지 않는 한.

### 외부 변경 요청 및 HTML 미리보기

- **교차 저장소 변경 요청**: Paseo가 다른 저장소의 풀 요청 또는 병합 요청을 체크아웃할 때 건너뜁니다. `paseo.json` 해당 작업공간에 대한 설정을 명시적으로 실행할 때까지 설정 명령, 자동 터미널, 명명된 스크립트 및 해체를 수행합니다.
- **샌드박스 처리된 HTML 미리보기**: 렌더링 `.html` 파일 창의 파일은 불투명한 출처와 네트워크 요청, 쿠키, 저장소 공유, 팝업 및 최상위 탐색을 차단하는 엄격한 콘텐츠 보안 정책으로 파일을 로드합니다. 브라우저는 샌드박스 문서가 자체적으로 탐색하는 것을 차단할 수 없으므로 아무것도 실행하지 않는 **소스** 보기에서 신뢰할 수 없는 HTML 파일을 검사하세요.

## DNS 리바인딩 보호

CORS는 응답을 읽을 수 있는 브라우저 출처를 제어하지만 악성 사이트가 도메인 이름을 가리키는 것을 막지는 못합니다. `127.0.0.1` (DNS 리바인딩).

데몬은 `Host` 모든 HTTP 요청의 헤더와 허용 목록에 대한 모든 WebSocket 업그레이드(`daemon.hostnames` in `config.json`, or `PASEO_HOSTNAMES` 포그라운드 배포에서).

- **기본값(`[]`)**: 허용 `localhost`, `*.localhost`및 리터럴 IPv4 또는 IPv6 주소.
- **맞춤 도메인**: 정확한 호스트 이름이나 점 접두사가 붙은 항목을 추가하세요. `[".example.com"]` 허용하다 `example.com` 기본값과 함께 모든 하위 도메인.
- **무제한(`true`)**: 허용 목록을 완전히 비활성화합니다(권장하지 않음).

인식할 수 없는 요청 `Host` 헤더는 HTTP를 수신합니다 `403` (`403 Host not allowed`) 및 상태에 따른 WebSocket 업그레이드 거부 `403`.

## 리눅스 데스크탑 샌드박스

Linux에서는 데스크탑 래퍼 스크립트(`launcher.sh`)는 출시할 때마다 다음 순서로 Chromium 샌드박스 가용성을 확인합니다.

1. **사용자 네임스페이스**: 권한이 없는 사용자 네임스페이스가 작동할 때 Chromium 샌드박스를 활성화된 상태로 유지합니다.
2. **SUID 샌드박스 도우미**: 루트 소유 SUID로 대체 `chrome-sandbox` 에 의해 구성될 때 바이너리 `.deb` or `.rpm` 설치자.
3. **`--no-sandbox` fallback**: 두 메커니즘을 모두 사용할 수 없는 경우 Chromium 샌드박싱이 비활성화된 상태로 실행됩니다(AppImage 및 추출된 tar 아카이브에서 일반적임).

설치하다 `.deb` or `.rpm` 환경에 Chromium 프로세스 격리가 필요한 경우 패키지를 선택하세요. 합격 `--no-sandbox` 샌드박싱을 명시적으로 비활성화합니다. **설정 → 정보 → 앱 진단**에서 활성 샌드박스 모드와 이유를 확인하거나 [문제 해결 가이드](/docs/troubleshooting).

## 에이전트 자격 증명

Paseo가 현지 에이전트를 래핑합니다. [공급자](/docs/providers) 데몬 사용자 컨텍스트에서는 Claude Code, Codex, OpenCode 등이 있지만 인증을 관리하지는 않습니다.

- Paseo는 공급자 API 키 또는 OAuth 토큰을 추출, 저장 또는 전송하지 않습니다.
- 각 공급자는 자체 자격 증명을 읽습니다(예: `~/.claude/`, `~/.codex/`또는 공급자 환경 변수).
- 시작된 에이전트는 OS 사용자의 권한을 상속하며 해당 사용자가 사용할 수 있는 모든 파일이나 환경 변수를 읽을 수 있습니다. 더 엄격한 파일 시스템 경계가 필요한 경우 전용 OS 사용자, Docker 컨테이너 또는 VM을 사용하십시오.
- git forges의 경우 Paseo는 Forge CLI가 이미 인증된 알려진 Cloud Forge 또는 자체 호스팅 엔드포인트에만 통신합니다.

## 모바일 푸시 알림

모바일 푸시 알림은 데몬에서 Expo(`exp.host`) Apple APN 또는 Google FCM을 통해 전달됩니다. 엔드투엔드 암호화를 통해 이동하지 않습니다. [릴레이](/docs/security/relay-encryption).

기본적으로 이러한 푸시 페이로드에는 권한 도구 세부 정보, 터미널 이름 및 경로, 플러그인 알림 텍스트, 활성화된 경우 보조 메시지 조각과 같은 간단한 미리보기가 포함됩니다. 데스크톱 및 웹 알림은 종단 간 암호화된 WebSocket을 통해 로컬로 유지되며 F-Droid 빌드는 푸시 서비스를 제외합니다.

푸시 서버에서 민감한 텍스트와 경로를 차단하려면 모바일 앱에서 **설정 → 알림 → 알림 미리 보기 숨기기**를 활성화하세요. 그런 다음 데몬은 보내기 전에 미리 보기와 경로를 제거하고 일반 경고 제목과 라우팅 식별자만 남깁니다. `pluginId` 그리고 목표 `open` 플러그인 알림 식별자).

데몬은 스트리핑을 수행하므로 연결하는 모든 데몬은 이 설정을 지원하는 버전을 실행해야 합니다. 이전 데몬은 이를 무시하고 여전히 전체 미리보기를 보냅니다. 연결된 데몬이 너무 오래되면 앱에 경고가 표시됩니다.

## 도커와 허브

### Docker 격리 경계

공식 [도커](/docs/server/docker) 이미지는 데몬을 실행하고 루트가 아닌 사용자로 에이전트를 실행합니다. `paseo` 사용자(uid/gid `1000:1000`). 컨테이너는 격리 경계입니다. 에이전트는 마운트된 모든 저장소에 액세스할 수 있습니다. `/workspace` 그리고 내부의 모든 자격 증명 또는 구성 파일 `/home/paseo`, 따라서 localhost를 넘어 컨테이너 포트를 노출하기 전에 인증 및 TLS를 구성하십시오.

### 허브 자격 증명 경계

Paseo Hub는 데몬 등록에서 CLI 로그인을 두 개의 독립적인 ID로 분리합니다. `$PASEO_HOME`:

- **CLI 로그인(`hub-credentials.json`)**: 다음에 의해 생성된 조직 범위 무기명 자격 증명 `paseo hub login [origin]` HTTPS를 통해 정확한 출처에 고정됩니다(일반 텍스트 HTTP는 루프백에서만 허용됨).
- **데몬 등록(`hub-relationship.json`)**: 기간 동안 단기 등록 토큰을 교환하여 획득한 독립적인 장기 관계 자격 증명 `paseo hub connect [origin]`.

명시적으로 전달하지 않는 한 CLI에서 로그아웃해도 데몬 등록이 자동으로 제거되지 않습니다. `--disconnect-daemon`. 데몬을 등록해도 실행 권한이 자동으로 부여되지는 않습니다. `hub.execute` 선택되어 있으며 다음을 사용하여 언제든지 시스템에서 취소할 수 있습니다. `paseo hub permissions revoke hub.execute`. GitHub, Slack 및 Discord 통합 토큰은 허브에 남아 있으며 데몬에 복사되지 않습니다. [허브 보안](/docs/hub/security) 신뢰할 수 없는 트리거 입력, 허용 목록, 공급자 기반 샌드박스 컨트롤을 다룹니다.

## 취약점 보고

Paseo에서 보안 취약점을 발견한 경우 이메일을 통해 비공개로 신고해 주세요. `hello@moboudra.com`. 공개 GitHub 문제를 열지 마세요.
