---
title: Access & permissions
description: Control who can reach your Paseo daemon with access control, daemon passwords, Ed25519 device invitations, and semantic permissions.
nav: Access & permissions
order: 65
category: Server
---

# 액세스 및 권한

액세스 제어는 데몬에 연결할 수 있는 사람을 결정합니다. 켜져 있으면 클라이언트에 페어링된 장치 키, 일회용 초대 또는 데몬 비밀번호가 필요합니다. 단일 소유자 네트워크 또는 Docker 배포의 경우 비밀번호를 사용하고 팀원과 데몬을 공유하거나 장치를 한 번에 하나씩 취소하려는 경우 초대를 사용하세요.

액세스 정책, 계정, 장치 자격 증명 및 보류 중인 초대는 다음 위치에 저장됩니다. `$PASEO_HOME/paseo.db`. 로컬 신뢰 경계, `$PASEO_HOME` 비밀 보호 및 DNS 리바인딩 검사는 다음에서 다룹니다. [보안 개요](/docs/security).

## 데몬 비밀번호

소유자로 로그인하는 방법으로 공유 비밀번호를 설정하세요. 하나를 설정하면 액세스 제어가 활성화되므로 localhost TCP, 브라우저 세션, 명시적 CLI를 포함한 네트워크 연결을 인증해야 합니다. `--host` 연결, 역방향 프록시 및 릴레이 클라이언트:

```bash
paseo daemon set-password
```

WebSocket 연결에서 데몬 비밀번호는 유효한 페어링 초대 또는 알려진 취소되지 않은 페어링된 장치와 함께 허용되는 세 가지 자격 증명 중 하나입니다. 장치 자격 증명 및 초대는 비밀번호가 구성된 경우에도 비밀번호 없이 WebSocket 세션을 계속 인증합니다. 네트워크 클라이언트의 일반 HTTP 전달자 엔드포인트에서는 장치 자격 증명이 WebSocket 세션에만 적용되므로 데몬 비밀번호가 필요합니다.

비밀번호를 제거하려면:

```bash
paseo daemon set-password --remove
```

포그라운드 배포(`paseo daemon run` 또는 Docker)를 설정할 수도 있습니다. `PASEO_PASSWORD` 환경에서. 언제 `PASEO_PASSWORD` 비밀번호를 제어하고, `paseo daemon set-password` 환경 변수를 업데이트하거나 설정을 해제하고 다시 시작할 때까지 편집을 거부합니다.

### 비밀번호 동작 및 제한

- **저장소**: bcrypt 해시(비용 12)로 저장됩니다. `daemon.auth.password` in `$PASEO_HOME/config.json`. 최대 길이는 72 UTF-8바이트입니다.
- **라이브 업데이트**: 비밀번호를 설정하거나 대체합니다. `paseo daemon set-password` 또는 다시 로드 중 `config.json` 와 `paseo daemon reload` 즉시 적용되고 다른 활성 원격 세션의 연결이 끊어집니다. 비밀번호 제거는 기존 원격 세션 연결을 끊지 않고 즉시 적용됩니다.
- **속도 제한**: 데몬은 지연 없이 3번의 실패한 시도를 허용한 다음 500ms에서 최대 5초까지 지수 백오프를 적용하며 최대 동시 확인 횟수는 2회, 대기 중인 시도 횟수는 16회입니다.
- **로컬 소유자 IPC 우회**: 로컬 CLI 명령과 Paseo Desktop이 데몬의 사용자 개인 IPC 소켓을 통해 연결됩니다(`ownerEndpoint`, 모드 `0600` Unix에서는 임의의 사용자 범위 명명된 파이프(Windows에서는 임의의 사용자 범위 명명된 파이프)를 사용하고 데몬 비밀번호를 입력하지 않고 소유자로 인증합니다.
- **접근 제어 유지**: 비밀번호가 설정된 동안에는 접근 제어를 끌 수 없습니다. 비밀번호를 제거하면 비밀번호는 그대로 유지되며 새 연결에는 페어링된 장치나 초대가 필요합니다.
- **전송 기밀성**: 릴레이 클라이언트는 내부적으로 비밀번호를 전송합니다. [엔드투엔드 암호화 릴레이 채널](/docs/security/relay-encryption), 그래서 릴레이는 그것을 볼 수 없습니다. 직접 HTTP 및 WebSocket 연결은 자체적으로 트래픽을 암호화하지 않으므로 신뢰할 수 없는 네트워크의 역방향 프록시 또는 VPN에서 TLS를 종료합니다.
- **면제 경로**: `GET /api/health`, 코르스 `OPTIONS` 프리플라이트 및 정적 [자체 호스팅 웹 UI](/docs/server/web-ui) 자산은 비밀번호 없이 로드되므로 상태 확인 및 로그인 화면이 작동합니다. 모든 API 및 WebSocket 에이전트 엔드포인트에는 인증이 필요합니다.

## 접근 제어

앱의 **설정 → 기기 → 접근 제어**에서 접근 제어를 켜거나 끄거나 [`paseo access`](/docs/reference/cli#paseo-access) 명령. 현재 상태를 확인하세요.

```bash
paseo access status
```

| 명령                              | 효과                                                                                                               |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `paseo access enable`                | 모든 네트워크 및 릴레이 클라이언트에는 페어링된 장치, 초대 또는 데몬 비밀번호가 필요합니다.                         |
| `paseo access disable`               | 직접 네트워크 클라이언트는 페어링 없이 연결됩니다. 릴레이 클라이언트에는 초대가 필요한 경우 여전히 초대가 필요합니다.        |
| `paseo access require-relay-invites` | 릴레이 클라이언트에는 페어링된 장치나 초대가 필요합니다. 직접 및 Tailscale 연결은 계속 열려 있습니다. 취소할 수 없습니다. |

`enable` 릴레이를 통한 초대도 필요하므로 나중에 `disable` 직접 연결만 열립니다.

데몬 비밀번호가 설정되어 있는 동안, `disable` 실패합니다. 먼저 비밀번호를 제거하십시오. `paseo daemon set-password --remove`. 앱에서 액세스 제어를 끄면 비밀번호가 제거됩니다. 동안 `PASEO_PASSWORD` 설정되어 있으면 액세스 제어가 계속 켜져 있습니다.

두 가지 요구 사항 중 하나를 설정하면 해당 요구 사항을 충족하지 않는 열린 세션의 연결이 끊어집니다. 데몬이 중지된 경우 `paseo access` 읽기 및 업데이트 `paseo.db` 직접 적용되며 다음 시작 시 변경 사항이 적용됩니다.

## 페어링 초대

액세스 제어를 켠 상태에서 일회용 초대를 발행하여 팀원이나 자신의 장치 중 다른 장치를 등록하세요.

새 계정 초대(기본값은 `collaborator` 사전 설정 및 24시간 만료):

```bash
paseo access invite --account "Alex" --role collaborator --expires 2h
```

새 계정에 전체 소유자 권한을 부여합니다.

```bash
paseo access invite --account "Ops" --role owner --expires 1h
```

별도의 계정을 만들지 않고 기존 계정에 다른 장치를 추가합니다(계정의 기존 권한 유지).

```bash
paseo access invite --add-device acc_... --expires 30m
```

### 초대 상환 작동 방식

- **일회용 토큰**: 각 초대는 `paseo_inv_...` 토큰이 한 번 표시됩니다. 데몬은 SHA-256 해시만 유지합니다.
- **만료**: 기본 TTL은 24시간이고 최대 TTL은 30일입니다.
- **장치 키 바인딩**: 클라이언트가 초대를 사용할 때 Ed25519 키 쌍을 생성하고 다음을 사용하여 데몬 챌린지에 서명합니다. `paseo-device-auth/1` 성적표 접두사. 일단 사용되면 데몬은 해당 공개 키를 내구성 있는 장치 자격 증명(`cred_...`) 초대 토큰을 무효화합니다.
- **공유 가능한 링크**: `paseo access invite` 릴레이 또는 직접 주소가 구성된 경우 즉시 사용 가능한 앱, 릴레이 및 직접 CLI 링크를 인쇄합니다.

## 권한

데몬은 프로토콜 이름이 아닌 명시적인 의미 체계 권한을 사용하여 모든 계정과 서비스 주체에 권한을 부여합니다. 권한은 추가 허용입니다. 주체에 필요한 권한이 없으면 데몬이 작업을 거부합니다.

| 허가          | 권한의 범위                                                         |
| ------------------- | -------------------------------------------------------------------------- |
| `daemon.read`       | 데몬 상태, 진단, 구성 읽기 및 공급자 메타데이터     |
| `daemon.manage`     | 다시 시작, 업데이트, 구성 편집, 공급자, 기술 및 플러그인      |
| `tunnel.manage`     | 릴레이, 허브, 연결된 호스트, 서비스 터널 및 공용 끝점         |
| `access.manage`     | 초대, 계정, 장치 자격 증명, 권한 부여 및 취소 페어링  |
| `workspace.read`    | 프로젝트, 작업 공간, 에이전트, 타임라인, 파일, 차이점 및 터미널 출력 |
| `workspace.write`   | 프롬프트, 에이전트 제어, 파일, 터미널, Git 작업 및 스크립트      |
| `workspace.manage`  | 프로젝트 및 작업공간 생성, 이름 바꾸기, 보관 및 제거                |
| `automation.manage` | 일정, 하트비트 및 루프                                           |
| `hub.execute`       | 허브의 에이전트 수명 주기, 작업 영역 제목 지정, 관찰 및 복구      |

에이전트와 터미널이 공유합니다. `workspace.write` 둘 다 작업 공간 내에서 임의의 코드를 실행하기 때문입니다. 호출자가 요청을 여러 경로로 라우팅할 때 [연결된 호스트](/docs/server/connected-hosts), 대상 데몬은 호출자의 권한을 호스트 링크의 자격 증명 한도와 교차하므로 라우팅된 호출은 권한을 확대하지 않습니다.

### 역할 사전 설정

초대장을 만들 때 `paseo access invite --role <role>`, CLI는 두 개의 데몬 액세스 사전 설정 중 하나를 명시적 권한으로 확장합니다.

| 프리셋         | 포함된 권한                                                                                       | 제외된 권한                              |
| -------------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| `owner`        | 9개 권한 모두                                                                                          | 없음                                              |
| `collaborator` | `daemon.read`, `workspace.read`, `workspace.write`, `workspace.manage`, `automation.manage`, `hub.execute` | `daemon.manage`, `access.manage`, `tunnel.manage` |

사전 설정은 생성 시 확장되며 동적 역할로 저장되지 않으므로 향후 권한 추가 시 기존 계정이 자동으로 확대되지 않습니다.

외부 [MCP](/docs/mcp) 서버 Bearer 토큰은 별도로 관리되며 사전 설정(`read`, `orchestrate`, `full`) MCP 클라이언트에 맞게 조정되었습니다.

## 접근권한 철회

모든 계정 나열(`acc_...`), 페어링된 장치(`cred_...`) 및 대기 중인 초대(`inv_...`):

```bash
paseo access ls
```

해당 ID로 계정, 개별 장치 또는 사용하지 않은 초대를 취소하십시오.

```bash
paseo access revoke cred_...
paseo access revoke inv_...
paseo access revoke acc_...
```

계정 취소(`acc_...`) 자동으로 계단식으로 배열됩니다.

1. 계정을 해지된 것으로 표시합니다.
2. 모든 장치 자격 증명을 취소합니다(`cred_...`) 해당 계정에 속해 있습니다.
3. 보류 중인 모든 초대를 무효화합니다(`inv_...`) 해당 계정을 타겟팅합니다.
4. 해당 계정의 모든 활성 라이브 세션을 즉시 제거합니다.

내장 `owner` 계정은 취소될 수 없습니다.
