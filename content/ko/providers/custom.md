---
title: Custom providers
description: Configure custom providers, alternative endpoints, multiple provider profiles, custom binaries, and ACP agents in ~/.paseo/config.json.
nav: Custom providers
order: 132
category: Features
---

# 맞춤 공급자

아래에서 사용자 정의 공급자, 바이너리 재정의 및 목록에 없는 ACP 에이전트를 구성합니다. `agents.providers` in [`~/.paseo/config.json`](/docs/reference/configuration#configjson). 내장된 것 이상의 모든 것 [공급자](/docs/providers) 거기에 산다. 다음을 수행할 수 있습니다.

- Z.AI, Alibaba Cloud Qwen, 프록시 또는 자체 호스팅 엔드포인트와 같은 다른 API를 가리키도록 내장 공급자를 **확장**합니다.
- **여러 제공업체 프로필 추가**: 서로 다른 자격 증명 또는 선별된 모델 목록을 사용하여 동일한 기본 제공업체에 대해 별도의 항목을 만듭니다.
- **바이너리 재정의**: 설치된 CLI 대신 야간 빌드, 래퍼 스크립트 또는 Docker 이미지를 실행합니다.
- **ACP 에이전트 추가**: Gemini CLI, Qwen Code 또는 stdio를 통해 에이전트 클라이언트 프로토콜을 사용하는 에이전트를 등록합니다.
- 사용하지 않는 공급자를 **비활성화**합니다.

편집 후 `~/.paseo/config.json`, 달리다 `paseo reload`. 공급자 변경 사항은 데몬을 다시 시작하지 않고 향후 실행에 적용됩니다.

제공업체 ID는 하이픈이 포함된 소문자 영숫자여야 합니다(`/^[a-z][a-z0-9-]*$/`). 새로운 맞춤 제공업체에는 다음이 필요합니다. `extends` (내장 공급자 ID 또는 `"acp"`) 그리고 `label`. 번들 제공업체 플러그인을 재정의하려면 해당 제공업체 ID를 사용하고 생략하세요. `extends`. 에 대한 [뮤즈코드](/docs/providers/muse-code), 아래에서 명령 또는 환경 재정의를 설정합니다. `agents.providers.muse`.

구성 재정의 대신 사용자 정의 세션 로직, 공급업체 변환기 또는 사용자 정의 타임라인 렌더러가 필요한 경우 [공급자 플러그인](/docs/plugins/providers).

## 제공자 옵션

아래에서 기본 공급자 옵션을 설정하세요. `agents.providers.<id>.options`:

```json
{
  "agents": {
    "providers": {
      "pi": { "options": { "rpcTimeoutMs": 90000 } }
    }
  }
}
```

SDK를 사용하여 단일 에이전트의 기본값 재정의 `config.options` (와이어 필드 `providerOptions`). 공급자는 결과 레코드의 유효성을 검사하고 적용합니다. 참조 [제공업체 옵션](/docs/reference/sdk#provider-options) 두 계층의 경우 심층 병합 규칙, 지속성 동작 및 공급자별 예가 있습니다.

## 내장 공급자 확장

사용자 정의 기본 URL 또는 API 키에서 기존 공급자를 가리킵니다.

```json
{
  "agents": {
    "providers": {
      "my-claude": {
        "extends": "claude",
        "label": "My Claude",
        "env": {
          "ANTHROPIC_API_KEY": "sk-ant-...",
          "ANTHROPIC_BASE_URL": "https://my-proxy.example.com/v1"
        }
      }
    }
  }
}
```

## Z.AI(GLM) 코딩 계획

Z.AI는 Anthropic 호환 엔드포인트를 통해 GLM 모델을 노출합니다. 포인트 `ANTHROPIC_BASE_URL` Z.AI API에서 키를 전달하세요. `ANTHROPIC_AUTH_TOKEN`. 타사 엔드포인트는 Anthropic의 서버 측 도구를 지원하지 않으므로 비활성화합니다. `WebSearch`.

```json
{
  "agents": {
    "providers": {
      "zai": {
        "extends": "claude",
        "label": "ZAI",
        "env": {
          "ANTHROPIC_AUTH_TOKEN": "<your-zai-api-key>",
          "ANTHROPIC_BASE_URL": "https://api.z.ai/api/anthropic",
          "API_TIMEOUT_MS": "3000000"
        },
        "disallowedTools": ["WebSearch"],
        "models": [
          { "id": "glm-5-turbo", "label": "GLM 5 Turbo", "isDefault": true },
          { "id": "glm-5.1", "label": "GLM 5.1" }
        ]
      }
    }
  }
}
```

## 알리바바 클라우드(Qwen) 코딩 계획

Alibaba Cloud의 코딩 계획은 Anthropic 호환 API를 통해 Claude Code를 Qwen 모델로 라우팅합니다. 구독 키는 다음으로 시작합니다. `sk-sp-` 싱가포르 지역에서 생성되어야 합니다.

```json
{
  "agents": {
    "providers": {
      "qwen": {
        "extends": "claude",
        "label": "Qwen (Alibaba)",
        "env": {
          "ANTHROPIC_AUTH_TOKEN": "sk-sp-<coding-plan-key>",
          "ANTHROPIC_BASE_URL": "https://coding-intl.dashscope.aliyuncs.com/apps/anthropic"
        },
        "disallowedTools": ["WebSearch"],
        "models": [
          { "id": "qwen3.5-plus", "label": "Qwen 3.5 Plus", "isDefault": true },
          { "id": "qwen3-coder-next", "label": "Qwen 3 Coder Next" }
        ]
      }
    }
  }
}
```

## 여러 프로필

동일한 내장 공급자에 대해 필요한 만큼 항목을 만듭니다. 각 항목은 자체 자격 증명 및 모델 목록과 함께 앱에 별도의 공급자 옵션으로 표시됩니다.

```json
{
  "agents": {
    "providers": {
      "claude-work": {
        "extends": "claude",
        "label": "Claude (Work)",
        "env": { "ANTHROPIC_API_KEY": "sk-ant-work-..." }
      },
      "claude-personal": {
        "extends": "claude",
        "label": "Claude (Personal)",
        "env": { "ANTHROPIC_API_KEY": "sk-ant-personal-..." }
      }
    }
  }
}
```

## 사용자 정의 바이너리

`command` 첫 번째 요소가 이진 경로이고 나머지 요소가 인수인 배열입니다. 이는 해당 공급자의 기본 시작 명령을 대체합니다.

```json
{
  "agents": {
    "providers": {
      "claude": {
        "command": ["/opt/claude-nightly/claude"]
      }
    }
  }
}
```

## ACP 제공업체

말하는 에이전트를 추가하세요. [ACP](https://agentclientprotocol.com) 설정으로 stdio를 통해 `extends` to `"acp"` 그리고 제공 `command`. Paseo는 프로세스를 생성하고 `initialize` JSON-RPC는 에이전트가 런타임 시 보고하는 기능, 모드 및 모델을 요청하고 읽습니다.

```json
{
  "agents": {
    "providers": {
      "gemini": {
        "extends": "acp",
        "label": "Google Gemini",
        "command": ["gemini", "--acp"]
      }
    }
  }
}
```

## 모델 추가 또는 라벨 재지정

`models` 모델 목록을 완전히 대체합니다. `additionalModels` 런타임에서 발견된 모델(ACP 공급자의 경우) 또는 `models`. 사용 `additionalModels` 전체 목록을 다시 선언하지 않고 추가 항목을 추가하거나 검색된 모델의 레이블을 다시 지정합니다. 항목 `id` 발견된 모델과 일치하면 해당 항목이 제자리에 업데이트됩니다.

```json
{
  "agents": {
    "providers": {
      "gemini": {
        "extends": "acp",
        "label": "Google Gemini",
        "command": ["gemini", "--acp"],
        "additionalModels": [
          { "id": "experimental-model", "label": "Experimental", "isDefault": true },
          { "id": "gemini-2.5-pro", "label": "Gemini 2.5 Pro (preferred)" }
        ]
      }
    }
  }
}
```

## 공급자 비활성화

세트 `enabled` to `false` 앱에서 내장 공급자를 숨기려면 다음 단계를 따르세요.

```json
{
  "agents": {
    "providers": {
      "copilot": { "enabled": false }
    }
  }
}
```

## 전체 참조

- 참조 [docs/custom-providers.md](https://github.com/getpaseo/paseo/blob/main/docs/custom-providers.md) 전체 필드 참조를 보려면 GitHub에서(`extends`, `label`, `command`, `env`, `options`, `models`, `additionalModels`, `disallowedTools`, `paseoTools`, `enabled`, `order`), 모델 및 사고 옵션 스키마, 각 계획에 대한 더 깊은 예를 제공합니다.
- 참조 [공급자별로 Paseo 도구 제한](/docs/mcp#limit-paseo-tools-by-provider) 에 대한 `paseoTools` 구성.
- 참조 [`config.json` 참조](/docs/reference/configuration#configjson) 최상위 데몬 구성 및 다시 로드 동작을 위한 것입니다.
- 참조 [공급자 플러그인](/docs/plugins/providers) 공급자 통합을 설치 가능한 플러그인으로 패키징합니다.
