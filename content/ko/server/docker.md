---
title: Docker
description: Run the Paseo daemon and bundled web UI with the official Docker image.
nav: Docker
order: 61
category: Server
---

# 도커

공식 Paseo Docker 이미지는 데몬을 실행하고 동일한 HTTP 원본에서 번들 브라우저 UI를 제공합니다. 데스크탑 앱 없이 Paseo를 실행하려는 서버, 개발 박스, NAS 장치 및 홈랩 호스트에서 사용하세요.

Docker 이미지는 안정적인 Paseo 릴리스 흐름을 따릅니다. `ghcr.io/getpaseo/paseo:latest` 임의의 릴리스가 아닌 최신 안정 릴리스를 가리킵니다. `main` 빌드.

```bash
docker run -d --name paseo \
  -p 6767:6767 \
  -e PASEO_PASSWORD=change-me \
  -v "$PWD/paseo-home:/home/paseo" \
  -v "$PWD:/workspace" \
  ghcr.io/getpaseo/paseo:latest
```

그런 다음 다음을 엽니다.

```text
http://localhost:6767
```

설정하면 `PASEO_PASSWORD`, 웹 UI, 모바일 앱 또는 CLI에서 직접 데몬 연결을 추가할 때 동일한 비밀번호를 입력하세요.

## 이미지에 포함된 내용

공식 이미지:

- Paseo 데몬 및 CLI 설치
- 번들 웹 UI를 다음과 함께 제공합니다. `PASEO_WEB_UI_ENABLED=true`
- 듣는다 `0.0.0.0:6767` 컨테이너 내부
- 데몬 상태를 다음 위치에 저장합니다. `/home/paseo/.paseo`
- 데몬을 실행하고 루트가 아닌 사용자로 에이전트를 시작합니다. `paseo` 사용자(uid/gid `1000:1000`)

기본 이미지는 Claude Code, Codex, OpenCode, GitHub Copilot, Pi 또는 Muse Code와 같은 에이전트 CLI를 번들로 제공하지 않습니다. 하위 이미지에 사용하는 에이전트를 추가합니다.

호스트 측 CLI 명령은 TCP를 통해 컨테이너를 명시적으로 대상으로 지정하고 전달해야 합니다. `PASEO_PASSWORD` 예를 들어 비밀번호가 설정된 경우 `PASEO_PASSWORD=change-me paseo --host 127.0.0.1:6767 project ls`. 엔드포인트 선택기가 없으면 CLI는 로컬 홈 감독자를 찾습니다. 컨테이너 환경 변수는 작업자가 다시 시작하면 유지되는 배포 재정의 역할을 합니다. 귀하의 컨테이너 관리자는 전체 감독자 교체를 소유하고 있습니다.

## 도커 작성

```yaml
services:
  paseo:
    image: ghcr.io/getpaseo/paseo:latest
    container_name: paseo
    restart: unless-stopped
    ports:
      - "6767:6767"
    environment:
      PASEO_PASSWORD: "change-me"
      # PASEO_HOSTNAMES: "paseo.example.com,.lan"
    volumes:
      - ./paseo-home:/home/paseo
      - ./workspace:/workspace
```

서비스를 시작합니다:

```bash
docker compose up -d
```

## 에이전트 CLI 설치

사용하려는 공급자에 대한 하위 이미지를 만듭니다.

```Dockerfile
FROM ghcr.io/getpaseo/paseo:latest

USER root
RUN npm install -g @openai/codex @anthropic-ai/claude-code opencode-ai
```

이미지를 빌드합니다.

```bash
docker build -t paseo-with-agents .
```

그런 다음 설정 `image: paseo-with-agents` Compose 파일에서.

하위 이미지 사용자를 다음과 같이 둡니다. `root`. 기본 진입점은 다음을 사용합니다. `root` 처음 실행된 마운트 볼륨 설정의 경우에만 데몬과 시작된 에이전트를 비 루트에 삭제합니다. `paseo` 사용자.

공급자 환경 변수(예: `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`) 또는 컨테이너 내부에서 각 공급자 로그인 흐름을 실행하여:

```bash
docker exec -it --user paseo paseo codex
docker exec -it --user paseo paseo claude
```

에이전트 자격 증명은 계속 유지됩니다. `/home/paseo`.

## 볼륨

대부분의 배포에는 두 가지 경로를 마운트합니다.

| 마운트         | 목적                                                                                   |
| ------------- | ----------------------------------------------------------------------------------------- |
| `/home/paseo` | Paseo 주 `.paseo` 그리고 에이전트 구성 및 자격 증명(`.codex`, `.claude`) |
| `/workspace`  | Paseo 및 출시된 에이전트가 읽고 쓸 수 있는 리포지토리 및 파일                  |

Linux에서는 내장된 `paseo` 사용자는 uid/gid로 실행됩니다. `1000:1000`. 마운트된 디렉토리를 쓰기 가능하게 만듭니다. `1000:1000`, 또는 Docker를 사용하여 컨테이너를 실행합니다. `--user` 플래그 또는 작성 `user:` 호스트 uid/gid와 일치하는 옵션입니다.

## 역방향 프록시

일반 HTTP 트래픽과 WebSocket 업그레이드를 컨테이너로 전달합니다.

### 캐디

```caddy
paseo.example.com {
  reverse_proxy 127.0.0.1:6767
}
```

### 엔진엑스

```nginx
server {
    listen 443 ssl;
    server_name paseo.example.com;

    ssl_certificate     /etc/letsencrypt/live/paseo.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/paseo.example.com/privkey.pem;

    client_max_body_size 100m;

    location / {
        proxy_pass http://127.0.0.1:6767;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

DNS 이름으로 Paseo에 접속하는 경우 해당 호스트를 `PASEO_HOSTNAMES`:

```yaml
environment:
  PASEO_HOSTNAMES: "paseo.example.com,.lan"
```

IP 주소 및 `localhost` 기본적으로 허용됩니다. 역방향 프록시가 루프백이 아닌 다른 컨테이너에서 실행되는 경우에도 설정합니다. `PASEO_TRUSTED_PROXIES` 그래서 데몬은 신뢰합니다 `X-Forwarded-Proto`. 참조 [자체 호스팅 웹 UI](/docs/server/web-ui#https-and-tls).

## 보안

세트 `PASEO_PASSWORD` 게시된 포트 또는 네트워크 연결 가능 배포의 경우. localhost 외부의 브라우저 액세스를 위해 역방향 프록시에서 HTTPS를 종료합니다.

정적 웹 UI 파일은 데몬 인증 없이 로드되므로 로그인 화면이 렌더링될 수 있습니다. 데몬 API 및 WebSocket에서는 데이터를 반환하거나 명령을 수락하기 전에 구성된 비밀번호가 필요합니다.

컨테이너는 격리 경계입니다. 출시된 에이전트는 마운트한 모든 항목을 읽고 쓸 수 있습니다. `/workspace` 그리고 귀하가 저장한 모든 자격 증명 `/home/paseo`. 범위는 둘 다 에이전트가 액세스해야 하는 항목에 적용됩니다.

참조 [보안 개요](/docs/security) 전체 데몬 신뢰 모델의 경우 [액세스 및 권한](/docs/server/access-and-permissions) 비밀번호 및 장치 액세스 제어를 위해.

## 문제 해결

- **UI가 로드되지만 연결할 수 없습니다**: `PASEO_PASSWORD` 설정되어 있으면 직접 연결을 추가할 때 동일한 비밀번호를 입력하세요.
- **403 호스트는 허용되지 않음**: 설정 `PASEO_HOSTNAMES` 사용하는 DNS 이름에. 참조 [DNS 리바인딩 보호](/docs/security#dns-rebinding-protection).
- **공급자를 사용할 수 없음**: 해당 에이전트 CLI를 하위 이미지에 설치하거나 해당 바이너리가 켜져 있는지 확인하세요. `PATH`.
- **권한 오류 `/workspace`**: 마운트된 디렉토리를 uid/gid로 쓸 수 있도록 만듭니다. `1000:1000`, 또는 호스트 uid/gid를 사용하여 컨테이너를 실행합니다.
- **로그**: 실행 `docker logs paseo`, 또는 검사 `/home/paseo/.paseo/daemon.log` 컨테이너 내부.
