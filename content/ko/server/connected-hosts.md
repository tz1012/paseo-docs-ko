---
title: Connected hosts
description: Register remote Paseo daemons on a local daemon so agents, SDK clients, and plugins can run work across machines.
nav: Connected hosts
order: 63
category: Server
---

# 연결된 호스트

연결된 호스트를 사용하면 하나의 Paseo 데몬(데몬 A)이 다른 Paseo 데몬(데몬 B)에 대한 지속적인 링크를 유지할 수 있습니다. 에이전트, CLI 명령, SDK 클라이언트 사용 [`client.hosts`](/docs/reference/sdk#clienthosts)및 서버 플러그인을 사용하는 [플러그인 API](/docs/reference/plugins) 모든 시스템에 대해 별도의 자격 증명을 보유하지 않고도 데몬 A와 대화하여 작업 영역을 만들고, 에이전트 세션을 시작하고, 데몬 B의 원격 활동을 구독할 수 있습니다.

저장된 연결된 호스트는 이를 저장하는 데몬에 속합니다. `$PASEO_HOME/hosts.json` (모드 `0600` POSIX 시스템에서). 이 목록은 Paseo Desktop 또는 모바일 앱에 저장된 호스트 프로필과 별개입니다.

## 연결된 호스트 등록

다음을 사용하여 원격 데몬을 추가합니다. `paseo host add`:

```bash
paseo host add ssh://dev@buildbox --label "Build box"
```

패스 `--meta key=value` (반복 가능) 아키텍처나 환경과 같은 검색 가능한 메타데이터를 첨부하려면 다음을 수행하세요.

```bash
paseo host add ssh://dev@gpu-box --label "GPU box" --meta gpu=a100 --meta region=eu
```

### 지원되는 연결 대상

데몬 A는 표준 Paseo 데몬 엔드포인트를 사용하여 데몬 B에 연결됩니다.

| 대상 형식              | 예                                         |
| -------------------------- | ----------------------------------------------- |
| `host:port`                | `100.64.0.12:6767`                              |
| `tcp://`                   | `tcp://100.64.0.12:6767`                        |
| `ws://` or `wss://`        | `wss://paseo.example.com/ws`                    |
| 유닉스 소켓/윈도우 파이프 | `/run/paseo/daemon.sock` or `\\.\pipe\paseo`    |
| `ssh://`                   | `ssh://dev@buildbox:2222?daemonPort=6767`       |
| `relay://`                 | `relay://...` (에서 `paseo daemon pair --json`) |
| 페어링 URL                | `https://app.paseo.sh/#offer=...`               |

연결 URI에 제공된 자격 증명은 내부에 저장됩니다. `$PASEO_HOME/hosts.json` 읽기 API에서는 반환되지 않습니다. 유지하다 `$PASEO_HOME/hosts.json` 데몬 상태를 백업하거나 진단을 수집할 때 비공개입니다.

## 저장된 호스트 관리

모든 등록은 안정적인 `registrationId` (`hst_<uuid>`) 데몬 B에 도달하기 전입니다. 사용 `registrationId` 와 [`paseo host`](/docs/reference/cli#paseo-host) 관리 명령을 수행하고 대상의 학습된 정보를 사용합니다. `serverId` API 또는 에이전트 호출을 라우팅할 때.

```bash
paseo host ls
paseo host inspect hst_...
paseo host disable hst_...
paseo host enable hst_...
paseo host update hst_... --label "Primary build box" --meta tier=fast
paseo host update hst_... --remove-meta tier
paseo host rm hst_...
```

호스트를 제거하면 해당 호스트로 라우팅된 활성 구독이 종료되고 호스트를 사용할 수 없음을 구독된 에이전트에 알립니다. 호스트를 비활성화하면 등록 및 옵트아웃 상태가 유지되는 동안 해당 링크가 닫힙니다.

## 신원 고정 및 복구

데몬 A가 처음으로 데몬 B에 연결되면 데몬 B의 데이터를 기록하고 고정합니다. `serverId`. 다시 연결할 때마다 데몬 A는 라우팅된 채널을 허용하기 전에 원격 피어가 동일한 ID를 제공하는지 확인합니다.

데몬 A는 등록을 거부하고 이를 `error` 세 가지 식별 조건에 대해 설명합니다.

- `self_host`: 대상은 데몬 A 자체로 확인됩니다.
- `duplicate_host`: 데몬 A에 대한 또 다른 등록이 이미 동일하게 고정되어 있습니다. `serverId`.
- `server_id_mismatch`: 대상이 다른 응답으로 응답했습니다. `serverId` 고정된 것보다(예를 들어 데몬 B에서 Paseo를 다시 설치하거나 재설정한 후)

데몬 B를 의도적으로 재설정한 후 새 ID를 수락하려면 다음으로 등록을 업데이트하세요. `--replace-identity`:

```bash
paseo host update hst_... --connection ssh://dev@buildbox --replace-identity
```

일시적인 네트워크 중단 및 SSH 오류(예: 잠긴 SSH 에이전트 또는 연결할 수 없는 호스트)로 인해 호스트가 그대로 유지됩니다. `offline` 상태를 확인하고 제한된 백오프를 사용하여 자동으로 재시도합니다.

## 멀티플렉싱, 홉 및 제한

활성화된 각 등록은 데몬 A와 데몬 B 사이에 하나의 물리적 링크를 유지합니다. 상태 모니터링과 라우팅된 모든 소비자는 격리된 가상 세션을 통해 해당 링크를 공유합니다(`VirtualHostSocket`).

- **1홉 제한**: 데몬 B에서 라우팅된 세션은 두 번째 홉을 세 번째 데몬으로 라우팅할 수 없습니다(`A -> B -> C` 거부됩니다).
- **역방향 액세스 금지**: 데몬 A에 데몬 B를 저장하면 데몬 B가 데몬 A에서 세션을 열거나 명령을 실행하는 것을 허용하지 않습니다.
- **용량 상한**: 데몬은 최대 128개의 저장된 호스트, 총 128개의 동시 라우팅 채널, 호출자당 32개의 동시 채널을 지원합니다. 오버플로된 채널은 형제 채널이나 기본 물리적 링크에 영향을 주지 않고 닫힙니다.

## 권한과 권한의 교차점

라우팅된 통화는 권한을 확대하지 않습니다. 데몬 A의 호출자가 데몬 B에 대한 라우팅된 세션을 열면 데몬 B는 두 가지 권한 집합을 교차합니다.

1. 호출자에게 데몬 A에 대한 권한이 부여되었습니다.
2. 데몬 A와 데몬 B의 물리적 연결에 사용되는 자격 증명의 권한 한도.

결과 가상 세션은 두 세트 모두에 존재하는 권한만 보유합니다. 상위 자격 증명의 부여가 변경되거나 취소되면 데몬 B는 기존 가상 채널을 닫아 재연결 시 현재 권한을 다시 허용합니다.

데몬 A에서 호스트 레이블을 관리하고 등록을 활성화 또는 비활성화하려면 다음이 필요합니다. `tunnel.manage`, 다른 생산자가 소유한 등록의 연결 대상이나 메타데이터를 변경하려면 해당 생산자 또는 `access.manage` Paseo의 밑에 [액세스 및 권한](/docs/server/access-and-permissions) 모델.

## 호스트 간 작업 위임

다중 기계용 [오케스트레이션](/docs/orchestration), 데몬 A에서 실행되는 에이전트는 다음을 사용하여 연결된 호스트를 검색할 수 있습니다. `list_hosts`, 목적지를 전달 `serverId` 다음과 같은 차량 도구에 `create_workspace`, `create_agent`, 그리고 `send_agent_prompt` (생략 `serverId` 호출 데몬을 대상으로 함) 확인해보세요 [MCP 도구 참조](/docs/reference/mcp) 전체 목록을 보려면 `serverId`- 활성화된 도구.

원격 에이전트 세션을 생성할 때 로컬 파일 시스템 기본값에 의존하기보다는 대상 작업 공간과 명시적인 공급자 및 모델을 지정하십시오. 원격 에이전트에 대한 구독은 데몬 A의 SQLite 데이터베이스에 유지되며 다시 연결하고 데몬을 다시 시작해도 복구됩니다.
