---
title: Remote access
description: Connect a Paseo client to your daemon through SSH, the Paseo relay, or Tailscale.
nav: Remote access
order: 62
category: Server
---

# 원격 접속

Paseo 클라이언트는 컴퓨터나 서버에서 실행되는 데몬에 연결됩니다. Paseo Desktop과 CLI는 SSH를 통해 터널링할 수 있으며, 모바일, 데스크톱 및 웹 클라이언트는 Paseo 릴레이를 통해 또는 Tailscale을 통해 직접 연결할 수 있습니다.

머신 전체에서 에이전트를 실행하는 데몬 간 링크의 경우 다음을 사용합니다. [연결된 호스트](/docs/server/connected-hosts). GitHub, Slack 또는 Discord에 의해 트리거되는 이벤트 기반 에이전트의 경우 다음을 사용하세요. [허브](/docs/hub).

| 운송                   | 다음에 가장 적합                           | 열린 포트 필요 | 엔드투엔드 암호화                                         |
| --------------------------- | ---------------------------------- | ------------------- | ------------------------------------------------------------- |
| [SSH](#ssh)                 | 데스크탑 및 CLI-Linux/macOS 상자 | SSH 포트만       | SSH 전송                                                 |
| [Paseo 릴레이](#paseo-relay) | 어디서나 전화 및 데스크톱    | 없음(아웃바운드)     | [엔드투엔드 암호화 릴레이](/docs/security/relay-encryption) |
| [테일스케일](#tailscale)     | 직접 LAN 또는 tailnet 액세스       | 테일넷 전용        | Tailscale을 통한 WireGuard                                       |

## SSH

SSH 전송은 로컬 OpenSSH 클라이언트를 통해 기존 데몬에 연결됩니다. 원격 호스트에 Paseo를 설치, 시작 또는 구성하지 않습니다.

연결하기 전에:

1. 원격 호스트에서 Paseo 데몬을 시작합니다.
2. 확인 `ssh user@host` SSH 키 또는 에이전트로 성공합니다. Paseo는 비대화형 SSH를 실행하고 OpenSSH 구성을 따릅니다.

통과 `ssh://` URI를 `--host` CLI에서:

```bash
paseo --host ssh://user@host ls -a
```

Paseo는 원격 데몬을 기대합니다. `127.0.0.1:6767`. SSH URL의 포트는 SSH 서버 포트입니다.

```bash
paseo --host ssh://user@host:2222 ls -a
```

기본이 아닌 원격 데몬 포트를 다음과 같이 설정합니다. `daemonPort`:

```bash
paseo --host 'ssh://user@host?daemonPort=7777' ls -a
```

장소 `--host` 하위 명령 앞에. `paseo daemon status` 지역 집을 검사하므로 실행 `paseo --host ssh://user@host daemon status` 원격 데몬을 검사합니다. 다음과 같은 명령 `paseo --host ssh://user@host run --cwd /path/on/remote ...` 원격 호스트에 존재하는 작업 디렉토리가 필요합니다.

Paseo Desktop에서 **설정 → 호스트 추가 → 원격 SSH**를 열고 동일한 내용을 입력합니다. `ssh://` 목적지를 포함한 `:port` or `?daemonPort=` 기본값과 다를 때.

원격 데몬에 비밀번호가 있는 경우 **데몬 비밀번호**에 비밀번호를 입력하세요. Paseo는 이를 호스트 프로필과 함께 저장하고 직접 TCP 연결과 일치하는 각 연결에 보냅니다. SSH 인증은 키 기반으로 유지되며 Paseo는 SSH 비밀번호를 묻는 메시지를 표시하지 않습니다.

## Paseo 릴레이

Paseo 릴레이를 사용하면 VPN 구성이나 포트 전달 없이 전화기와 데스크톱이 NAT 또는 방화벽 뒤의 데몬에 연결할 수 있습니다. 데몬은 다음을 통해 아웃바운드 연결을 엽니다. [엔드투엔드 암호화 릴레이](/docs/security/relay-encryption), 따라서 릴레이는 트래픽을 읽거나 변경할 수 없습니다.

Relay는 활성화할 때까지 새 설치에서 비활성화됩니다.

### Paseo Desktop에서 릴레이 활성화

1. **설정 → 호스트 → 장치**를 엽니다.
2. **연결 방법**에서 **릴레이**를 켭니다.
3. **다른 기기 연결**을 선택합니다.
4. 휴대폰에서 Paseo로 QR 코드를 스캔하거나 페어링 링크를 복사하여 휴대폰 앱에 붙여넣으세요.

**릴레이**를 끄면 릴레이를 사용하는 장치의 연결이 끊어집니다. Paseo는 해당 장치의 목록을 표시하고 먼저 확인을 요청합니다.

### CLI에서 릴레이 활성화

릴레이를 활성화하고 페어링 QR 코드와 링크를 인쇄합니다.

```bash
paseo daemon pair --relay
```

릴레이가 활성화되면 실행하십시오. `paseo daemon pair` 언제든지 QR 코드와 페어링 링크를 다시 인쇄할 수 있습니다. 휴대폰에서 Paseo로 QR 코드를 스캔하거나 휴대폰 앱에서 **페어링 링크 붙여넣기**를 선택하세요.

페어링 링크와 QR 코드를 비밀처럼 다루세요. 페어링 링크 소유 외에 추가 인증을 요구하려면 [데몬 비밀번호](/docs/server/access-and-permissions#daemon-password) 또는 활성화 [접근 제어](/docs/server/access-and-permissions#access-control).

### 자체 릴레이 사용

자체 Paseo 릴레이를 실행하는 경우 데몬이 해당 릴레이에 연결하도록 설정하세요.

```bash
paseo daemon config set daemon.relay.endpoint wss://relay.example.com
paseo daemon pair --relay
```

데몬은 재시작 없이 새 주소를 적용하며 기존 릴레이를 통해 연결된 클라이언트의 연결을 끊습니다. 이전 주소로 페어링한 장치는 새 주소로 이동한 데몬에 자동으로 연결할 수 없으므로 새 링크로 다시 페어링하세요. 릴레이는 호스트 루트의 `/ws` 경로에서 응답해야 하며 다른 경로를 포함한 주소는 거부됩니다.

`paseo daemon status`는 데몬이 릴레이에 연결되어 있는지 여부와 그렇지 않은 경우 오류를 보여줍니다.

대신 `config.json`를 직접 편집하려면 주소를 설정하고 `paseo daemon reload`를 실행하세요.

```json
{
  "daemon": {
    "relay": {
      "enabled": true,
      "endpoint": "relay.example.com:443"
    }
  }
}
```

환경을 통해 구성하는 컨테이너 또는 서비스의 경우 `paseo daemon run`에 대해 `PASEO_RELAY_ENDPOINT=wss://relay.example.com`를 설정합니다. 환경에서 제공되는 설정은 `config.json`보다 우선하며 `paseo daemon config`는 데몬이 실행되는 동안 설정 변경을 거부합니다.

#### TLS

`wss://` 또는 `https://` 주소는 TLS를 사용하고, `ws://` 또는 `http://` 주소는 TLS를 사용하지 않습니다. 스킴이 생략되면 443 포트는 TLS를 사용하고 다른 포트는 사용하지 않습니다. 단, 다른 포트를 사용하는 공개 엔드포인트는 데몬의 TLS 설정을 따릅니다.

장치가 신뢰하는 인증서와 함께 `wss://`를 사용하세요. `https://app.paseo.sh`의 웹 앱은 일반 `ws://` 릴레이에 연결할 수 없으므로 테스트를 위해 `ws://`를 유지하세요.

주소에서 추론된 TLS 설정은 `PASEO_RELAY_USE_TLS`가 우선하고 그다음 `config.json`의 `daemon.relay.useTls`가 우선합니다. `PASEO_RELAY_ENDPOINT`가 예상한 TLS 설정을 사용하지 않는다면 이 값을 확인하세요.

#### 다른 장치에서 별도 주소 사용

Docker 또는 역방향 프록시 뒤에 있는 데몬과 휴대폰은 동일한 릴레이에 서로 다른 주소로 연결할 수 있습니다. 휴대폰에서 사용하는 주소를 공개 엔드포인트로 지정하세요.

```bash
paseo daemon config set daemon.relay.endpoint ws://relay:8787
paseo daemon config set daemon.relay.publicEndpoint wss://relay.example.com
```

환경 변수는 `PASEO_RELAY_PUBLIC_ENDPOINT`입니다. 페어링 링크는 공개 엔드포인트를 전달합니다. 모든 옵션은 [`daemon.relay` 설정](/docs/reference/configuration)을 참조하세요.

#### 호스팅된 릴레이로 돌아가기

```bash
paseo daemon config unset daemon.relay.endpoint
```

이 명령은 공개 엔드포인트와 두 TLS 설정도 제거하므로 데몬은 다시 `relay.paseo.sh:443`을 사용합니다. 장치를 다시 페어링하세요.

## 테일스케일

설치 [테일스케일](https://tailscale.com/download) 데몬 머신과 휴대폰에서 두 장치 모두에서 동일한 tailnet에 로그인합니다.

1. 이미 호스트에 연결된 장치에서 **설정 → 호스트 → 장치**를 엽니다.
2. **Tailscale**을 켜고 주소를 복사하세요.
3. 휴대폰의 Paseo에서 **설정 → 호스트 추가 → 직접 연결**을 엽니다.
4. **Host**에 IP 주소를 입력하고 **Port**에 포트 번호를 입력합니다. **SSL 사용**을 꺼진 상태로 두고 **연결**을 선택합니다.

호스트가 이미 릴레이를 통해 페어링된 경우 Paseo는 동일한 호스트 프로필에 직접 Tailscale 연결을 추가합니다.

tailnet 또는 공개 도메인에서 HTTPS를 통해 브라우저에서 Paseo를 열려면 다음을 구성하십시오. [자체 호스팅 웹 UI](/docs/server/web-ui).

## 문제 해결

- **SSH 인증 실패**: 실행 `ssh user@host` 터미널에서 키, SSH 에이전트, 호스트 키를 수정하거나 `~/.ssh/config` 거기 입장. Paseo는 SSH 비밀번호를 묻는 메시지를 표시하지 않습니다.
- **SSH는 연결되지만 Paseo는 거부됩니다**: 실행 `paseo daemon status` 원격 호스트에서. SSH 전송은 데몬을 자동으로 시작하지 않습니다.
- **SSH가 연결되지만 Paseo가 "비밀번호 필요"를 보고합니다**: 원격 데몬에 비밀번호가 필요합니다. 호스트에서 SSH 연결을 제거하고 **데몬 비밀번호**에 비밀번호를 사용하여 다시 추가하세요.
- **연결 시간 초과**: Tailscale이 두 장치 모두에 연결되어 있고 데몬 시스템의 Tailscale IP 주소를 입력했는지 확인하세요.
- **연결 거부됨**: 실행 `paseo daemon status` 호스트에서 데몬이 예상 IP 주소와 포트를 수신하고 있는지 확인합니다.
- **구성 변경이 적용되지 않음**: 실행 `paseo daemon reload`. 명령이 변경된 설정으로 인해 다시 시작해야 한다고 보고하는 경우(예: `daemon.listen`), 실행 `paseo daemon restart`.
