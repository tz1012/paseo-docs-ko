---
title: Self-hosted web UI
description: Serve the Paseo web app from your own daemon and reach it over your LAN, VPN, reverse proxy, or tunnel.
nav: Self-hosted web UI
order: 64
category: Server
---

# 자체 호스팅 웹 UI

Paseo 데몬은 API에 사용하는 것과 동일한 주소에서 브라우저 웹 앱을 제공할 수 있습니다. 호스팅된 앱은 필요하지 않습니다. [app.paseo.sh](https://app.paseo.sh). 브라우저를 데몬으로 지정하여 제어하는 ​​인프라의 에이전트에 전체 UI를 연결하세요.

웹 앱은 데몬 패키지 내에 제공되므로 제공되는 UI는 관리해야 할 별도의 빌드나 버전 차이 없이 항상 데몬 버전과 일치합니다.

## 웹 UI 활성화

번들 웹 UI는 기본적으로 비활성화되어 있습니다. 활성화 `config.json`, 이미 실행 중인 경우 데몬을 다시 시작합니다(또는 중지된 경우 시작).

```bash
paseo daemon config set features.webUi.enabled true
paseo daemon restart   # or `paseo daemon start` if the daemon is stopped
```

systemd 또는 컨테이너 감독자가 관리하는 포그라운드 배포의 경우 통과 `PASEO_WEB_UI_ENABLED=true` to `paseo daemon run`:

```bash
PASEO_WEB_UI_ENABLED=true paseo daemon run
```

에서 직접 설정할 수도 있습니다. `$PASEO_HOME/config.json`:

```json
{
  "features": {
    "webUi": {
      "enabled": true
    }
  }
}
```

그런 다음 브라우저에서 데몬 주소를 엽니다.

```text
http://localhost:6767/
```

## 연결 작동 방식

데몬은 API와 동일한 HTTP 출처에서 웹 UI를 제공합니다(`/api/*`), MCP 엔드포인트(`/mcp/*`) 및 WebSocket 업그레이드(`/ws`). 페이지를 열면 앱이 자동으로 해당 원본에 다시 연결되므로 호스트를 수동으로 추가하지 않고도 즉시 에이전트를 볼 수 있습니다.

동일한 브라우저 세션에서 다른 데몬에 도달하려면 평소와 같이 해당 데몬을 앱의 다른 호스트로 추가하세요.

## 토폴로지

노출 순서에 따라 자체 호스팅 UI를 노출하는 세 가지 일반적인 방법은 다음과 같습니다.

- **동일 머신**: 데몬과 브라우저가 하나의 호스트에서 실행됩니다. 열기 `http://localhost:6767/` 추가 구성 없이.
- **개인 네트워크(LAN 또는 VPN)**: 신뢰할 수 있는 LAN에 있는 다른 장치에서 데몬에 연결하거나 [테일스케일](https://tailscale.com) tailnet. 참조 [원격 액세스](/docs/server/remote-access#tailscale) 직접적인 Tailscale 설정용.
- **공용 역방향 프록시 또는 터널**: HTTPS를 통해 도메인에서 UI를 제공하여 데몬을 localhost에 바인딩한 상태로 유지하면서 역방향 프록시 또는 터널에서 TLS를 종료합니다.

데몬 문제와 프록시 구성 문제를 구분할 수 있도록 데몬 앞에 프록시를 배치하기 전에 직접 로컬 연결이 작동하는지 확인하세요.

## 로컬호스트 이상으로 노출

기본적으로 데몬은 다음을 수신합니다. `127.0.0.1:6767`, 동일한 시스템에서만 연결할 수 있습니다. 다른 장치의 연결을 직접 수락하려면 네트워크 인터페이스에 바인딩하세요.

```bash
paseo daemon config set daemon.listen 0.0.0.0:6767
paseo daemon restart
```

> **수신 주소에 도달할 수 있는 사람은 누구나 에이전트를 제어할 수 있습니다.** localhost를 넘어 바인딩하기 전에 데몬 비밀번호를 설정하고 호스트 허용 목록을 검토하세요. 사용하여 [Paseo 릴레이](/docs/server/remote-access#paseo-relay) 또는 프록시 뒤의 로컬 호스트에 데몬을 유지하면 직접적인 노출을 피할 수 있습니다.

데몬을 직접 노출하기 전에 두 가지 컨트롤을 구성합니다.

1. 인증된 클라이언트만 연결할 수 있도록 **데몬 비밀번호를 설정**하세요.

   ``배쉬
   paseo 데몬 비밀번호 설정
   ```

   참조 [액세스 및 권한](/docs/server/access-and-permissions#daemon-password) 비밀번호 동작 및 속도 제한에 대해 설명합니다. 비밀번호 인증은 액세스를 제어하지만 트래픽을 암호화하지 않으므로 신뢰할 수 없는 네트워크의 데몬 앞에서 TLS를 종료합니다.

2. DNS 리바인딩 보호가 도메인에 대한 요청을 수락할 수 있도록 **호스트 이름을 허용**하세요.

   ``배쉬
   paseo 데몬 구성 세트 daemon.hostnames '[".example.com"]'
   paseo 데몬 재시작
   ```

   참조 [DNS 리바인딩 보호](/docs/security#dns-rebinding-protection) 허용 목록의 작동 방식에 대해 알아보세요.

> **정적 UI는 설계상 인증 전에 로드됩니다.** 정적 자산은 데몬 비밀번호 없이 제공되므로 로그인 화면이 렌더링될 수 있습니다. API 및 WebSocket에서는 에이전트 데이터를 반환하거나 명령을 실행하기 전에 인증이 필요합니다.

## 역방향 프록시

HTTPS를 통해 사용자 정의 도메인에서 웹 UI를 제공하려면 역방향 프록시에서 TLS를 종료하고 트래픽을 데몬으로 전달하십시오. `127.0.0.1:6767`.

역방향 프록시는 다음을 충족해야 합니다.

- **앞으로 WebSocket 업그레이드**: 앱이 에이전트 활동을 스트리밍합니다. `/ws`. 업그레이드 지원이 없으면 페이지가 로드되지만 연결되지는 않습니다.
- **응답 버퍼링 비활성화**: 터미널 및 에이전트 스트림은 오래 지속됩니다. 버퍼링으로 인해 출력이 정지된 것처럼 보입니다.
- **긴 읽기 및 전송 시간 제한 허용**: WebSocket 연결은 세션 기간 동안 열려 있습니다.
- **대규모 요청 본문 허용**: 프롬프트 및 파일 업로드가 작은 기본 프록시 제한을 초과할 수 있습니다.
- **보존 `Host` 그리고 통과 `X-Forwarded-Proto`**: 데몬은 이러한 헤더를 사용하여 브라우저에 출처와 구성표(`wss://` or `ws://`) 다시 연결하세요.

### 엔진엑스

```nginx
map $http_upgrade $connection_upgrade {
  default upgrade;
  ''      close;
}

server {
  listen 443 ssl;
  server_name paseo.example.com;

  ssl_certificate     /etc/letsencrypt/live/paseo.example.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/paseo.example.com/privkey.pem;

  client_max_body_size 100m;

  location / {
    proxy_pass http://127.0.0.1:6767;
    proxy_http_version 1.1;

    # WebSocket upgrade
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;

    # Preserve origin (including non-default ports) and scheme so the UI connects back over wss://
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    # Long-lived, unbuffered streams
    proxy_buffering off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
  }
}
```

### 캐디

Caddy는 TLS 인증서, WebSocket 업그레이드, 헤더 전달 및 버퍼링되지 않은 스트리밍을 자동으로 처리합니다.

```caddy
paseo.example.com {
  reverse_proxy 127.0.0.1:6767
}
```

## HTTPS 및 TLS

역방향 프록시 또는 터널에서 TLS를 종료하고 일반 HTTP를 다음으로 전달합니다. `127.0.0.1:6767`. 프록시가 통과되면 `X-Forwarded-Proto: https`, 웹 앱이 다시 연결됩니다. `wss://` 자동으로.

데몬은 신뢰한다 `X-Forwarded-*` 기본적으로 루프백 프록시의 헤더입니다. 프록시가 루프백이 아닌 주소(예: 다른 Docker 컨테이너, LAN 호스트 또는 로드 밸런서)에서 데몬에 도달하는 경우 신뢰할 수 있는 프록시 범위를 다음 목록에 나열하세요. `config.json`:

```json
{
  "daemon": {
    "trustedProxies": ["loopback", "172.16.0.0/12"]
  }
}
```

`PASEO_TRUSTED_PROXIES` 포그라운드 배포에서 동일한 쉼표로 구분된 값을 허용합니다.

```bash
PASEO_TRUSTED_PROXIES=loopback,172.16.0.0/12 PASEO_WEB_UI_ENABLED=true paseo daemon run
```

설정만 됨 `trustedProxies` to `true` 신뢰할 수 있는 최종 프록시가 클라이언트 제공을 덮어쓸 때 `X-Forwarded-*` 헤더. 그렇지 않으면 클라이언트가 전달된 헤더 값을 스푸핑할 수 있습니다.

UI가 HTTPS를 통해 로드되지만 브라우저 혼합 콘텐츠 오류로 인해 실패하는 경우 `ws://`, 프록시가 전송되지 않습니다. `X-Forwarded-Proto: https` 또는 데몬이 프록시 IP 주소를 신뢰하지 않습니다.

## 터널

터널은 역방향 프록시를 관리하거나 인바운드 포트를 열지 않고도 로컬 데몬으로 전달되는 HTTPS URL을 제공합니다.

- **Tailscale Serve**는 tailnet에 대한 액세스를 비공개로 유지하고 TLS를 자동으로 관리합니다.

  ``배쉬
  tailscale 서브 --bg http://127.0.0.1:6767
  ```

  열기 `https://<your-machine>.<tailnet>.ts.net/`. Tailnet에 있는 장치만 연결할 수 있습니다.

- **Cloudflare Tunnel**은 TLS 및 WebSocket 지원을 통해 공개 호스트 이름에 UI를 노출합니다.

  ``배쉬
  cloudflared 터널 --url http://localhost:6767
  ```

  Cloudflare는 TLS를 종료하고 전달합니다. `X-Forwarded-Proto: https`. 터널 URL은 공개되어 있으므로 시작하기 전에 데몬 비밀번호를 설정하세요.

## 보안

웹 UI를 자체 호스팅하면 네트워크 노출 및 인증을 제어할 수 있습니다.

- **로컬 호스트 이상으로 데몬을 노출하기 전에 데몬 비밀번호를 설정하세요.** [액세스 및 권한](/docs/server/access-and-permissions#daemon-password).
- **신뢰할 수 없는 모든 네트워크에서는 HTTPS를 사용합니다.** 비밀번호 인증은 액세스를 제한하지만 트래픽을 암호화하지는 않습니다.
- **데몬을 다음에 바인딩된 상태로 유지합니다. `127.0.0.1:6767`** 가능할 때마다 역방향 프록시 또는 터널만 노출하십시오.
- **구성 `daemon.hostnames`** 데몬을 가리키는 모든 사용자 정의 도메인에 대해.

참조 [보안 개요](/docs/security) 그리고 [릴레이 암호화](/docs/security/relay-encryption) 완전한 위협 모델을 위해.

## 문제 해결

- **빈 페이지 또는 404 `/`**: 웹 UI가 활성화되어 있지 않습니다. 세트 `features.webUi.enabled` to `true` (또는 다음과 같이 실행 `PASEO_WEB_UI_ENABLED=true`), 데몬을 다시 시작하고 확인하십시오. `paseo daemon status`.
- **페이지가 로드되지만 연결되지 않음**: 프록시가 WebSocket 업그레이드를 전달하지 않거나 `Host` 헤더. 확인 `Upgrade` 그리고 `Connection` 프록시 구성의 헤더.
- **연결 후 출력이 정지됨**: 응답 버퍼링이 활성화되었거나 읽기 시간 초과가 너무 짧습니다. 프록시 버퍼링을 비활성화하고 시간 초과를 늘립니다.
- **"혼합 콘텐츠" 또는 HTTPS를 통한 WebSocket 차단**: 앱이 다음으로 대체되었습니다. `ws://`. 앞으로 `X-Forwarded-Proto: https` 그리고 구성 `daemon.trustedProxies` 프록시가 루프백 상태가 아닌 경우.
- **`403 Host not allowed`**: 다음에 도메인을 추가하세요. `daemon.hostnames` or `PASEO_HOSTNAMES`. 참조 [DNS 리바인딩 보호](/docs/security#dns-rebinding-protection).
- **대규모 프롬프트 또는 업로드 실패**: 프록시 요청 본문 제한을 늘립니다(`client_max_body_size` Nginx에서).

## 참고하세요

- [도커](/docs/server/docker): 기본적으로 번들 웹 UI가 활성화된 공식 컨테이너 이미지입니다.
- [액세스 및 권한](/docs/server/access-and-permissions): 데몬 비밀번호, 접근 제어, 기기 초대.
- [구성](/docs/configuration): `config.json` 설정 및 환경 변수.
- [CLI 참조](/docs/reference/cli): 완료 `paseo daemon` 명령.
- [커뮤니티 프로젝트](/docs/community): 커뮤니티에서 구축한 자체 호스팅 도구입니다.
