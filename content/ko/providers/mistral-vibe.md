---
title: Mistral Vibe
description: Run Mistral Vibe in Paseo with your installed vibe-acp command over ACP.
nav: Mistral Vibe
order: 127
category: Features
---

# 미스트랄 바이브

Paseo는 다음을 통해 에이전트 클라이언트 프로토콜을 통해 Mistral Vibe를 실행합니다. `vibe-acp`. 는 `mistral-vibe` 패키지는 이 명령을 옆에 설치합니다. `vibe`. Paseo는 기존 Vibe 로그인 및 구성을 사용합니다.

## 시작하기

Mistral Vibe는 Paseo에 내장되어 있으며 기본적으로 활성화되어 있습니다. 플러그인이나 추가 구성이 필요하지 않습니다.

1. 설치 [미스트랄 바이브](https://docs.mistral.ai/mistral-vibe/introduction/install) 데몬 호스트의 경우 3.2.5 이상.

   다음 방법 중 하나를 사용하십시오.

   macOS 또는 Linux에 스크립트를 설치합니다.

   ```bash
   curl -LsSf https://mistral.ai/vibe/install.sh | bash
   ```

   [uv](https://docs.astral.sh/uv/), macOS, Linux 또는 Windows의 경우:

   ```bash
   uv tool install --python 3.14 mistral-vibe
   ```

   macOS 또는 Linux의 홈브루:

   ```bash
   brew install mistral-vibe
   ```

2. 실행 `vibe --setup` 터미널에서 로그인하세요.
3. Paseo에서 에이전트를 시작할 때 **Mistral Vibe**를 선택하세요.

Paseo가 찾는다 `vibe-acp` 데몬에서 `PATH`. macOS 및 Linux에서는 다음을 확인합니다. `$XDG_BIN_HOME` 그리고 `~/.local/bin`, 그 순서대로요. Windows에서는 다음을 확인합니다. `%USERPROFILE%\.local\bin`. If `vibe-acp` 다른 곳에 있으면 [명령 재정의](/docs/providers/custom#custom-binary).

3.2.5 이전의 Vibe 버전은 모델을 전환할 때 전역 Vibe 구성을 변경할 수 있습니다. Paseo는 이러한 버전을 사용할 수 없는 것으로 표시합니다.

## 로그인 및 맞춤 제공업체

다음 방법 중 하나로 Vibe에 자격 증명을 제공할 수 있습니다.

- 달리기 `vibe --setup`.
- 설정 `MISTRAL_API_KEY` 데몬 환경이나 `~/.vibe/.env`.
- OpenRouter와 같은 다른 모델 공급자를 구성합니다. `~/.vibe/config.toml`. 참조 [바이브 구성 가이드](https://docs.mistral.ai/vibe/code/cli/configuration).

설정하면 `VIBE_HOME`, 바이브가 읽습니다 `.env` 그리고 `config.toml` 대신 해당 디렉토리에서 `~/.vibe`.

## 모드

Paseo는 Vibe가 제공하는 승인 모드를 보여줍니다. **수정 사항 수락**은 Vibe의 기본값입니다.

| 모드          | 효과                                                                                       |
| ------------- | -------------------------------------------------------------------------------------------- |
| 물어보세요           | Vibe는 파일을 편집하거나 대부분의 명령을 실행하기 전에 묻습니다. 묻지 않고 읽고 검색합니다. |
| 편집 내용 수락  | Vibe는 파일 편집을 자동으로 승인합니다.                                                      |
| 스마트 승인 | Vibe는 각 도구 호출을 분류하고 안전한 호출을 실행하며 위험한 호출에 대해 질문합니다.            |
| 자동 승인  | Vibe는 모든 도구 호출을 승인합니다. Paseo는 이를 무인 모드로 처리합니다.                      |

Vibe는 여전히 **Smart Approve**를 출시하고 있습니다. 모드가 없으면 다음에서 켤 수 있습니다. `~/.vibe/config.toml`. 또한 이 설정을 사용하면 Smart Approve가 다음을 포함한 모든 Vibe 세션의 기본 모드가 됩니다. `vibe` 터미널에서.

파일 상단, 첫 번째 줄 위에 이 줄을 추가하세요. `[section]` 테이블. 파일에 이미 `default_approval_policy`, 대신 값을 변경하세요. 그런 다음 Paseo에서 공급자를 새로 고치십시오.

```toml
default_approval_policy = "smart-approve"
```

Vibe는 다음과 같은 경우 **자동 승인**을 숨깁니다. `enable_auto_approve` is `false`. 조직에서는 모드를 비활성화할 수도 있습니다.

## 세션 및 도구

- Paseo는 Vibe 세션을 가져와서 재개할 수 있습니다.
- 모델과 모델의 사고 수준은 Vibe 구성에 따라 결정됩니다.
- Vibe의 질문은 Paseo에 질문 프롬프트로 나타납니다.
- 바이브 슬래시 명령어와 스킬은 슬래시 명령어 메뉴에 나타납니다.
- Vibe에서는 이미지 첨부를 허용합니다.
- Vibe는 에이전트용으로 구성된 MCP 서버를 수신합니다. stdio 및 HTTP 서버를 지원합니다. SSE 서버를 구성하는 경우 Mistral Vibe 에이전트가 시작되지 않습니다.

## 사용법

**사용량**의 **Mistral Vibe** 카드에는 월별 허용량이 표시됩니다.

- **월간**은 귀하의 Vibe 허용량입니다.
- **API · 월간**은 귀하의 API 허용량입니다.
- **추가 사용량** 및 **API 추가 사용량**은 각 허용량에 대해 종량제 활성화 여부를 보여줍니다.

Paseo가 Mistral Vibe 계정 로그인 또는 API 키를 찾으면 카드가 나타납니다. 여기에는 Mistral이 계정에 대해 반환하는 항목만 표시됩니다.

Paseo는 Vibe의 기존 자격 증명을 읽으며 수정하거나 갱신하지 않습니다. Vibe 자체의 인증 우선순위(`VIBE_AUTH_MECHANISM`, `MISTRAL_API_KEY`, `$VIBE_HOME/auth_mechanism.json`)를 따릅니다.

- **계정 로그인(`vibe --setup`, OIDC)**: macOS 키체인 또는 Linux Secret Service(`secret-tool` 사용)의 `ai.mistral.vibe.oidc` 항목과 `$VIBE_HOME/oidc_tokens.json`(헤드리스 Linux, SSH를 통한 macOS 또는 `VIBE_TOKEN_STORE=file`에서 사용)을 읽습니다. OIDC ID 토큰이 만료되었다면 `vibe`를 실행하거나 Mistral Vibe 에이전트를 시작해 갱신하세요.
- **API 키**: 데몬 환경의 `MISTRAL_API_KEY`, `$VIBE_HOME/.env`(기본값은 `~/.vibe/.env`), macOS 키체인 또는 Linux Secret Service(`secret-tool` 사용)의 `ai.mistral.vibe` 항목 순으로 확인합니다.

Windows에서 `vibe --setup`은 암호화 키와 API 키를 Windows 자격 증명 관리자에 보관하며 Paseo는 이를 읽지 않습니다. Windows에서 사용량 카드를 보려면 `VIBE_TOKEN_STORE=file`로 로그인하거나 API 키로 전환하세요(데몬 환경 또는 `$VIBE_HOME/.env`의 `MISTRAL_API_KEY`; 이미 OIDC로 로그인했다면 `VIBE_AUTH_MECHANISM=api_key`도 설정).

`VIBE_HOME`, `VIBE_TOKEN_STORE` 또는 `VIBE_CLI_OIDC_*`를 설정한 사용자 지정 Mistral Vibe 프로필은 사용량에 별도 계정으로 표시됩니다. API 키의 경우 사용량은 `agents.providers.mistral-vibe.env` 아래의 `MISTRAL_API_KEY`가 아니라 데몬 환경을 읽습니다.

## ACP 카탈로그에서 Vibe를 추가한 경우

아무것도 변경할 필요가 없습니다. Paseo는 기존에 내장된 공급자를 사용합니다. `mistral-vibe` 항목을 입력하고 사용자 정의를 유지합니다 `command` 그리고 `env`. 다시 쓰지 않습니다 `config.json`. 기존 세션이 계속 재개됩니다.

## 문제 해결

Paseo에서 **설정 → 호스트 → 공급자 → Mistral Vibe**를 엽니다. Vibe를 사용할 수 없는 경우 이름 아래의 상태 표시줄을 선택하면 오래된 설치 버전, 로그인 누락, 구성 오류 등의 이유를 확인할 수 있습니다. Paseo가 실행하는 명령과 데몬이 해당 명령을 찾은 위치를 보려면 ⋮ 메뉴에서 **진단 보고서**를 선택하세요.

에이전트가 Mistral Vibe가 로그인되어 있지 않다고 말하면 다음을 실행하세요. `vibe --setup` 데몬 호스트에서. 그런 다음 공급자를 새로 고치십시오.

Vibe를 업그레이드하려면 설치에 맞는 명령을 사용하세요.

설치 스크립트:

```bash
curl -LsSf https://mistral.ai/vibe/install.sh | bash
```

uv:

```bash
uv tool upgrade mistral-vibe
```

홈브류:

```bash
brew upgrade mistral-vibe
```

에서 모델을 변경하는 경우 `config.toml`, **설정 → 호스트 → 공급자 → Mistral Vibe**를 열고 **새로 고침**을 선택합니다.
