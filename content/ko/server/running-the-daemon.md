---
title: Running the daemon
description: Start, stop, reload, and supervise the Paseo daemon on a workstation or server.
nav: Running the daemon
order: 60
category: Server
---

# 데몬 실행

Paseo 데몬은 리포지토리와 코딩 에이전트가 있는 시스템에서 실행됩니다. 클라이언트는 Paseo Desktop, 모바일 앱, 브라우저 UI 또는 CLI에서 연결됩니다.

개인용 컴퓨터에서는 관리되는 백그라운드 모드에서 데몬을 시작하여 `config.json` 설정을 제어합니다. systemd 또는로 관리되는 서버, VM 또는 컨테이너에서 [도커](/docs/server/docker), 감독자가 프로세스 수명주기 및 환경 변수를 소유하도록 포그라운드에서 실행합니다.

## 배경 모드 및 전경 모드

Paseo는 프로세스 소유권과 환경 변수 적용 방식이 다른 두 가지 시작 명령을 제공합니다.

| 모드       | 명령                        | 프로세스 모델                  | 데몬 `PASEO_*` 환경 재정의             |
| ---------- | ------------------------------ | ------------------------------ | ------------------------------------------ |
| 배경 | `paseo daemon start` (`start`) | 관리되는 백그라운드 감독자  | 벗겨져서 `config.json` 권위가 있다 |
| 전경 | `paseo daemon run`             | 호출 감독자에게 연결됨 | 배포 재정의로 적용됨            |

### 관리되는 배경 모드

사용 `paseo daemon start` (또는 속기 `paseo start`) Paseo가 자체 백그라운드 프로세스를 관리하는 워크스테이션 및 수명이 긴 호스트에서:

```bash
paseo daemon start
```

배경 모드 스트립이 상속됨 `PASEO_*` 데몬 설정은 시작 환경에서 재정의되므로 `config.json` 진실의 단일 소스로 유지됩니다. 업데이트 [데몬 구성](/docs/configuration) 와 `paseo daemon config set` 아니면 편집해서 `$PASEO_HOME/config.json`.

### 포그라운드 배포 모드

사용 `paseo daemon run` systemd, Docker 또는 다른 프로세스 감독자가 데몬을 소유한 경우:

```bash
PASEO_LISTEN=0.0.0.0:6767 \
PASEO_PASSWORD=change-me \
PASEO_WEB_UI_ENABLED=true \
paseo daemon run
```

포그라운드 모드는 다음을 포함하여 감독자 수명 동안 배포 환경 변수를 활성 상태로 유지합니다. `PASEO_LISTEN`, `PORT`, `PASEO_PASSWORD`, `PASEO_RELAY_ENABLED`, `PASEO_WEB_UI_ENABLED`, `PASEO_HOSTNAMES`, 그리고 `PASEO_TRUSTED_PROXIES`. 작업자를 다시 시작하면 해당 시작 재정의가 유지됩니다. 재정의를 변경하려면 감독자 환경을 업데이트하고 서비스를 다시 시작하세요.

## 데몬 수명주기 관리

사용 [`paseo daemon`](/docs/reference/cli#paseo-daemon) 데몬을 검사하고, 중지하고, 다시 시작하고, 다시 로드하는 명령입니다.

### 상태 확인

실행 중인 데몬, 해당 PID, 수신 주소 및 공급자 상태를 검사합니다.

```bash
paseo daemon status
```

SSH 또는 TCP를 통해 원격 데몬을 검사하려면 다음을 전달합니다. `--host` 하위 명령 앞에:

```bash
paseo --host ssh://user@server daemon status
```

### 데몬 중지

실행 중인 데몬을 정상적으로 중지합니다.

```bash
paseo daemon stop
```

사용 가능한 플래그:

- `--keep-terminals`: 동일한 홈에 대해 시작된 다음 데몬이 다시 연결되도록 작업 공간 터미널을 실행 상태로 둡니다.
- `--force`: 정상적인 종료가 실패하면 로컬 데몬 프로세스를 강제 종료합니다. 현지 주택이 필요하며 다른 주택과 결합할 수 없습니다. `--keep-terminals`.
- `--timeout <seconds>`: 정상적인 종료 기한(기본값: `15`).

### 데몬을 다시 시작하세요

감독자 프로세스 및 시작 환경을 유지하면서 데몬 작업자를 다시 시작합니다.

```bash
paseo daemon restart
```

실행 중인 터미널은 기본적으로 재시작 후에도 유지됩니다. 패스 `--kill-terminals` 다시 시작하는 동안 모든 터미널을 닫으려면 다음을 수행하십시오.

```bash
paseo daemon restart --kill-terminals
```

### 다시 시작하지 않고 구성 다시 로드

변경사항 적용 `config.json` 데몬을 다시 시작하거나 에이전트 세션을 삭제하지 않고:

```bash
paseo daemon reload
```

데몬은 다음과 같은 런타임 안전 설정에 대한 실시간 변경 사항을 적용합니다. `daemon.auth.password`, `daemon.tools`, 그리고 `agents.metadataGeneration`. 대부분의 실시간 변경 사항에 대해 활성 연결은 계속 열려 있습니다. 설정 또는 교체 `daemon.auth.password` 다른 원격 세션의 연결을 끊고, 비밀번호를 제거하면 기존 세션은 연결된 상태로 유지됩니다. 구성 참조에는 모든 항목이 나열되어 있습니다. [다시 로드 가능 및 재시작 필수 설정](/docs/reference/configuration#reloadable-settings).

변경된 키를 다시 시작해야 하는 경우(예: `daemon.listen`) 또는 다음의 실행 환경 재정의에 의해 잠겼습니다. `paseo daemon run`, 명령은 영향을 받은 경로를 보고하고 다시 시작 명령을 인쇄합니다.

## systemd에서 실행 중

Linux 서버에서는 다음을 사용하여 systemd에서 Paseo를 실행합니다. `paseo daemon run` 그래서 systemd는 재시작과 로깅을 처리합니다:

```ini
[Unit]
Description=Paseo Daemon
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=dev
WorkingDirectory=/home/dev
Environment=PASEO_HOME=/home/dev/.paseo
Environment=PASEO_LISTEN=127.0.0.1:6767
ExecStart=/usr/local/bin/paseo daemon run
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

서비스를 활성화하고 시작합니다.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now paseo
```

유지하다 `PASEO_LISTEN` on `127.0.0.1:6767` 직접적인 네트워크 액세스가 필요하지 않은 한. localhost 이상으로 바인딩하는 경우 데몬을 보호하십시오. [데몬 비밀번호](/docs/server/access-and-permissions#daemon-password) 또는 장치 기반 [액세스 및 권한](/docs/server/access-and-permissions)및 구성 [원격 액세스](/docs/server/remote-access) SSH, Tailscale 또는 Paseo 릴레이를 통해.

## 상태 디렉터리 및 로그

기본적으로 데몬은 모든 상태를 다음 위치에 저장합니다. `~/.paseo`. 이 디렉토리를 다음으로 대체하십시오. `PASEO_HOME` or `--home <path>` 동일한 머신에서 별도의 격리된 데몬을 실행합니다.

| 경로                  | 목적                                                                      |
| --------------------- | ---------------------------------------------------------------------------- |
| `config.json`         | 지속적인 데몬 구성                                              |
| `paseo.db`            | 작업 영역, 에이전트 상태, 액세스 계정 및 MCP 토큰을 위한 SQLite 데이터베이스 |
| `daemon.log`          | 데몬 런타임 로그 파일                                                      |
| `daemon-keypair.json` | 릴레이 암호화를 위한 영구 X25519 키 쌍(모드 `0600`)                 |
| `hosts.json`          | 저장된 연결된 호스트 등록 및 자격 증명(모드 `0600`)             |
| `worktrees/`          | Paseo 관리 git 작업 트리                                                  |

치료하다 `$PASEO_HOME` 민감한 로컬 상태로 유지하고 개인 키와 자격 증명 파일을 백업 및 지원 번들에서 제외하세요.

없다 `paseo daemon logs` 명령. 읽기 `$PASEO_HOME/daemon.log` 직접:

```bash
tail -f ~/.paseo/daemon.log
```
