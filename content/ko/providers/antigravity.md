---
title: Antigravity
description: Run Antigravity in Paseo through the official agy CLI over ACP.
nav: Antigravity
order: 121
category: Features
---

# 반중력

Paseo는 공식 에이전트 클라이언트 프로토콜(`agy acp`) 귀하의 설치에 `agy` CLI. Paseo는 Google 엔드포인트를 직접 호출하는 대신 기존 로그인으로 로컬 CLI를 구동합니다.

## 시작하기

반중력은 Paseo에 내장되어 있으며 기본적으로 활성화되어 있습니다. 플러그인이나 추가 구성이 필요하지 않습니다.

1. 설치 [반중력 CLI](https://antigravity.google/docs/getting-started?tab=cli) (`agy`) 버전 1.5.1 이상을 데몬 호스트에 설치하세요.
2. 실행 `agy` 터미널에서 로그인하세요.
3. Paseo에서 에이전트를 시작할 때 **반중력**을 선택하세요.

If `agy` 데몬 PATH 외부에 있는 경우 [명령 재정의](/docs/providers/custom#custom-binary) 그리고 유지 `acp` 인수에서.

## 권한

Paseo에 연결 `agy acp` CLI가 제공하는 권한 모드를 보여줍니다. **전체 액세스**가 기본 모드입니다.

| 모드         | 효과                                                                                                                  |
| ------------ | ----------------------------------------------------------------------------------------------------------------------- |
| 전체 액세스  | Paseo는 단일 **한 번 허용** 작업을 제공하는 도구 요청을 승인합니다. 반중력은 여전히 ​​자체 도구 정책을 시행합니다. |
| 기본값      | Paseo는 반중력 정책에 따라 승인이 필요한 편집 및 명령에 대한 승인 요청을 표시합니다.                   |
| 수정사항 수락 | Antigravity는 작업 영역 편집을 자동으로 승인하고 승인이 필요한 명령에 대해 계속 묻습니다.                 |
| 계획         | 반중력은 행동하기 전에 계획을 세웁니다.                                                                                       |

**전체 액세스**로 전환하거나 전환하기 전에 현재 턴을 완료하거나 중지하세요.

## 로그인 및 약관

반중력 [용어](https://antigravity.google/terms/) 그리고 [FAQ](https://antigravity.google/docs/faq/) 지원되는 인터페이스를 통해 수정되지 않은 하네스 실행을 허용합니다. 여기에는 다음이 포함됩니다. `agy acp` Paseo가 사용하는 연결 및 다른 에이전트가 하위 에이전트로 시작하는 Antigravity 에이전트.

개인 Google 로그인(`oauth-personal`) Antigravity 계획의 할당량을 사용합니다. API 키 인증 구성(`GEMINI_API_KEY` or `agent-platform`) 종량제 청구를 원하거나 에이전트가 요금제 한도에 도달한 경우.

## 사용법

Paseo는 **사용량**에 반중력 계획의 할당량을 표시합니다. 그것을 읽으려면 Paseo가 실행됩니다. `agy -p "/usage" --output-format json`. 이 명령어는 모델 전환을 시작하지 않고 모델 할당량을 사용하지 않지만 실행할 때마다 Google 백엔드의 할당량을 새로 고칩니다.

Paseo는 반중력 카드에서 **새로 고침** 또는 **모두 새로 고침**을 선택한 경우에만 명령을 실행합니다. 데몬이 시작될 때, 사용법을 열 때 또는 일정에 따라 명령이 실행되지 않습니다. 데몬이 시작된 후 처음으로 새로 고칠 때까지 카드에는 사용량이 아직 확인되지 않았다고 표시됩니다. 새로 고친 후에는 다시 새로 고칠 때까지 카드에 결과가 유지됩니다.

API 키 인증에는 구독 할당량이 없으므로 API 키를 사용하면 Antigravity 카드에 할당량 대신 메시지가 표시됩니다.

## 세션 및 도구

- Paseo는 채팅을 다시 열 때 CLI 세션을 가져오고 대화 기록을 복원할 수 있습니다.
- Antigravity는 슬래시 명령 및 기술을 게시하고 이미지 첨부 파일을 허용하며 에이전트에 대해 구성된 MCP 서버를 수신합니다.
- 현재 턴이 끝난 후 후속 조치를 보내거나 방향을 변경하기 위해 턴을 중단합니다.
- 로컬 반중력 세션은 Paseo의 **하위 에이전트** 트랙에서 생성된 하위 에이전트(중첩 하위 에이전트 포함)를 표면화합니다. `agy`의 현지 성적표입니다. 포장되거나 `--remote-agent` 세션은 하위 에이전트 호출을 인라인으로 표시합니다.

업그레이드 후 이전 허브 트리거는 반중력 모델을 사용할 수 없다고 보고할 수 있습니다. Hub에서 트리거를 열고 모델과 사고 수준을 다시 선택하세요.

## 문제 해결

Paseo에서 **설정 → 공급자 → Antigravity**를 열고 ⋮ 메뉴에서 **진단 보고서**를 선택하세요. 보고서에는 Paseo가 실행하는 명령, 데몬이 찾은 `agy`의 경로, `agy`의 버전, 모델 수, `agy`가 SSH 세션에서 실행되는지 여부가 표시됩니다.

### 새 모델이 누락되었습니다

Paseo는 처음 시작할 때(또는 업데이트한 후에) 반중력 모델과 사고 수준을 발견합니다. `agy` CLI) 및 백그라운드 폴링 없이 데몬이 다시 시작될 때 디스크에 카탈로그를 캐시합니다. 계정에 새 모델이 추가되면 **설정 → 공급자 → 반중력**을 열고 **새로 고침**을 선택하세요.

### Paseo는 이전과 다른 모델을 선보입니다. `agy models`

`agy` 하나의 컴퓨터에 두 개의 로그인을 유지합니다. SSH 세션에서, `agy` 토큰 파일에서 로그인을 읽습니다. SSH 세션 외부에서는 `agy` 운영 체제의 키링에서 로그인을 읽습니다. 두 로그인에서 서로 다른 Google 계정을 사용하는 경우 단말기와 Paseo는 서로 다른 모델을 표시합니다. [반중력 CLI 문제 1336](https://github.com/google-antigravity/antigravity-cli/issues/1336) 이 동작을 추적합니다.

Paseo가 달린다 `agy` 데몬의 환경과 함께. SSH 세션에서 시작한 데몬이 실행됩니다. `agy` SSH 세션에서. 데스크톱 세션이나 서비스 관리자가 시작한 데몬이 실행됩니다. `agy` 하나 밖에. 는 `SSH session` 진단 보고서 행에는 어느 것이 적용되는지 표시됩니다.

행이 표시되면 `SSH session: no`, 데몬 호스트의 터미널에서 다음 단계를 수행합니다.

1. Paseo가 사용하는 로그인 모델을 나열하십시오.

   ```bash
   env -u SSH_CONNECTION -u SSH_CLIENT -u SSH_TTY agy models
   ```

2. 목록이 예상한 목록이 아닌 경우 시작하십시오. `agy` 동일한 로그인으로:

   ```bash
   env -u SSH_CONNECTION -u SSH_CLIENT -u SSH_TTY agy
   ```

3. 실행 `/logout`을 탭한 다음 해당 플랜이 있는 계정으로 로그인하세요.
4. Paseo에서 **설정 → 공급자 → 반중력**을 열고 **새로 고침**을 선택합니다.

행이 표시되면 `SSH session: yes`, SSH 세션이 아닌 터미널에서 동일한 단계를 수행합니다. 사용 `SSH_CONNECTION=1 agy models` 1단계에서 그리고 `SSH_CONNECTION=1 agy` 2단계에서.

두 로그인을 모두 유지하고 Paseo가 SSH 터미널의 로그인을 사용하도록 하려면 다음에서 공급자에 대한 SSH 변수를 설정하세요. `~/.paseo/config.json`:

```json
{
  "agents": {
    "providers": {
      "antigravity": {
        "env": { "SSH_CONNECTION": "paseo" }
      }
    }
  }
}
```

실행 `paseo reload`을 클릭한 다음 **새로고침**을 선택하세요. 그런 다음 행에 다음이 표시됩니다. `SSH session: yes (SSH_CONNECTION)`.
