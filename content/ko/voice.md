---
title: Voice
description: Configure local-first ONNX or OpenAI speech models for dictation and hands-free voice mode in Paseo.
nav: Voice
order: 16
category: Features
---

# 목소리

Paseo에는 프롬프트를 작성기에 받아쓰고 코딩 환경에서 핸즈프리 음성 모드 대화를 유지하기 위한 내장 음성 지원이 포함되어 있습니다.

음성은 로컬 우선입니다. 로컬 ONNX 모델을 사용하여 자체 시스템에서 음성 인식 및 합성을 완전히 실행하거나 사이트별로 OpenAI(또는 OpenAI 호환 엔드포인트)를 구성할 수 있습니다. 음성 모드 추론 및 오케스트레이션을 위해 Paseo는 호스트에 이미 설치되고 인증된 모든 에이전트 공급자를 재사용합니다.

## 음성 작동 방식

- **음성 I/O:** 받아쓰기 음성-텍스트(`features.dictation.stt`), 음성모드 듣기(`features.voiceMode.stt`) 및 음성 모드 말하기(`features.voiceMode.tts`) 각각 선택 `local` or `openai` 독립적으로.
- **로컬 음성 런타임:** 기본적으로 CPU에서 실행되는 ONNX 모델입니다.
- **음성 LLM 오케스트레이션:** 구성된 공급자가 지원하는 숨겨진 에이전트 세션(`features.voiceMode.llm.provider` or `PASEO_VOICE_LLM_PROVIDER`), 이는 호스트에 구성된 유효한 공급자 ID를 허용합니다.
- **음성 출력 도구:** 에이전트는 다음을 통해 응답을 말할 수도 있습니다. [`speak`](/docs/reference/mcp#speak) MCP 도구.

받아쓰기는 기본적으로 활성화되어 있습니다. 음성 모드는 **설정 → 호스트 → 음성**에서 켜거나 설정할 때까지 꺼진 상태로 유지됩니다. `features.voiceMode.enabled` to `true`.

## 현지 연설

로컬 음성의 기본값은 다음과 같습니다. `parakeet-tdt-0.6b-v2-int8` 음성-텍스트 변환 및 `kokoro-en-v0_19` (`speakerId: 0`) 텍스트 음성 변환의 경우.

활성화된 기능에 대한 누락된 모델은 데몬 시작 시 자동으로 다운로드됩니다. `$PASEO_HOME/models/local-speech`. 누락된 파일만 다운로드됩니다. **설정 → 호스트 → 음성**을 열어 각 지역 모델의 크기 및 언어 적용 범위를 확인하거나 모델을 수동으로 다운로드 및 삭제합니다.

### 로컬 STT 모델 및 언어 지원

| 모델 ID                    | 언어                                  |
| --------------------------- | ------------------------------------------ |
| `parakeet-tdt-0.6b-v2-int8` | 영어로만 제공됩니다(기본값).                    |
| `parakeet-tdt-0.6b-v3-int8` | 25개 유럽 언어, 자동 감지 |
| `whisper-base`              | 99개 언어                               |

는 `language` 필드는 두 공급자 모두에 대한 음성-텍스트 세션으로 전달됩니다. 로컬 인식기는 현재 음성 언어를 자체적으로 감지하므로 설정 `language` 모델의 지원 언어를 확장하지 않습니다. 휴가 `features.dictation.stt.language` 자동 감지가 설정되지 않았습니다. 언제 `features.voiceMode.stt.language` 생략된 경우 Paseo는 다음으로 돌아가기 전에 받아쓰기 언어를 사용합니다. `en`.

기본 로컬 구성 `config.json`:

```json
{
  "version": 1,
  "features": {
    "dictation": {
      "stt": { "provider": "local", "model": "parakeet-tdt-0.6b-v2-int8" }
    },
    "voiceMode": {
      "llm": { "provider": "claude", "model": "haiku" },
      "stt": { "provider": "local", "model": "parakeet-tdt-0.6b-v2-int8" },
      "tts": { "provider": "local", "model": "kokoro-en-v0_19", "speakerId": 0 }
    }
  },
  "providers": {
    "local": {
      "modelsDir": "~/.paseo/models/local-speech"
    }
  }
}
```

다국어 현지 받아쓰기의 경우 다음과 같은 다국어 모델을 선택하세요. `parakeet-tdt-0.6b-v3-int8` or `whisper-base`:

```json
{
  "version": 1,
  "features": {
    "dictation": {
      "stt": { "provider": "local", "model": "parakeet-tdt-0.6b-v3-int8" }
    }
  }
}
```

## OpenAI 연설

세트 `provider` to `openai` 이를 사용하는 각 사이트에서 자격 증명을 인라인으로 구성합니다. 받아쓰기, 음성 모드 듣기, 음성 모드 말하기가 각각 다릅니다. `apiKey`, `baseUrl`, 그리고 `model`:

```json
{
  "version": 1,
  "features": {
    "dictation": {
      "stt": {
        "provider": "openai",
        "apiKey": "sk-...",
        "model": "gpt-transcribe"
      }
    },
    "voiceMode": {
      "enabled": true,
      "stt": {
        "provider": "openai",
        "apiKey": "sk-...",
        "baseUrl": "https://api.openai.com/v1",
        "model": "gpt-transcribe",
        "language": "en"
      },
      "tts": {
        "provider": "openai",
        "baseUrl": "https://your-server/v1",
        "model": "tts-1",
        "voice": "alloy"
      }
    }
  }
}
```

| 공급자 | 음성-텍스트 필드                                           | 텍스트 음성 변환 필드                 |
| -------- | --------------------------------------------------------------- | ------------------------------------- |
| `local`  | `model`, `language`                                             | `model`, `speakerId`, `speed`         |
| `openai` | `apiKey`, `baseUrl`, `model`, `language`, `confidenceThreshold` | `apiKey`, `baseUrl`, `model`, `voice` |

이외의 필드 `provider` 선택 사항입니다. 생략하다 `model` 공급자의 기본값을 사용합니다. 오픈AI `model` 그리고 `voice` 필드는 OpenAI 호환 서버에 대한 사용자 정의 ID를 허용합니다. 저장된 API 키는 앱에서 쓰기 전용입니다.

OpenAI는 2027년 1월 6일에 호스팅되는 텍스트 음성 변환 서비스(`api.openai.com`의 `/v1/audio/speech`)를 중단했습니다. `features.voiceMode.tts`에서 `provider: "openai"`를 사용하는 경우 Paseo에는 OpenAI 이외의 사용자 지정 `baseUrl`이 필요합니다(해당 사이트 설정에서 직접 지정하거나 `OPENAI_TTS_BASE_URL` / `OPENAI_BASE_URL`로 지정). 사용자 지정 `baseUrl`이 없는 기존 `config.json` 파일도 읽을 수 있으며 `local`로 전환하거나 OpenAI 호환 서버 URL을 설정할 때까지 Paseo는 텍스트 음성 변환을 사용할 수 없다고 표시합니다.

인라인으로 저장된 `apiKey` 또는 `baseUrl`은 환경 변수보다 우선합니다. 저장된 `baseUrl`이 사용자 지정 OpenAI 호환 서버(`api.openai.com` 이외의 호스트)를 가리키는 경우 Paseo는 해당 사이트에 저장된 `apiKey`만 사용하며 `OPENAI_STT_API_KEY`, `OPENAI_TTS_API_KEY`, `OPENAI_API_KEY`를 대체 값으로 사용하지 않습니다. `OpenAI-Organization`과 `OpenAI-Project`를 생략하고 API 키 없이도 실행할 수 있습니다. 저장된 `baseUrl`이 없으면 음성 텍스트 변환에는 `OPENAI_STT_BASE_URL`, 텍스트 음성 변환에는 `OPENAI_TTS_BASE_URL`을 확인하며 둘 다 없으면 `OPENAI_BASE_URL`을 사용합니다. 환경 변수로 사용자 지정 URL을 지정한 경우 환경 변수의 키를 사용하거나 키 없이 실행할 수 있습니다. `api.openai.com`에서 음성 텍스트 변환을 수행할 때는 Paseo가 `OPENAI_STT_API_KEY`를 확인하고 설정되어 있지 않으면 `OPENAI_API_KEY`를 사용합니다.

`api.openai.com`에서 음성 텍스트 변환의 기본값은 `gpt-transcribe`입니다. 지원 종료 예정인 모델 ID(`whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe` 및 날짜가 지정된 스냅샷)는 `config.json`을 변경하지 않고 런타임에 `gpt-transcribe`로 변경합니다. 사용자 지정 `baseUrl` 서버에서는 Paseo가 설정된 `model`을 그대로 사용하며 생략하면 `whisper-1`을 기본값으로 사용합니다. 이 자격 증명은 Paseo의 음성 트래픽에만 적용됩니다.

레거시 `providers.openai` 설정은 인라인 값이 없는 OpenAI 사이트에 자동으로 로드되고 다음 저장 시 인라인 모양으로 마이그레이션됩니다. 이를 수신할 OpenAI 사이트가 없는 레거시 키는 경고와 함께 삭제됩니다.

구성된 OpenAI에서 `baseUrl`, Paseo는 다음과 같이 요청합니다.

- 받아쓰기 STT: `/v1/audio/transcriptions`
- 음성 모드 STT: `/v1/audio/transcriptions`
- 음성 모드 TTS(사용자 정의 OpenAI 호환 `baseUrl` 필요): `/v1/audio/speech`

## 전사 프롬프트

OpenAI 공급자(호환 서버 포함)를 사용하면 Paseo는 기본적으로 전사 메시지를 보내지 않습니다. 속삭이는 가족 모델 치료 `prompt` 스크립트 컨텍스트로 사용되므로 지침 텍스트가 출력을 왜곡하거나 감지된 언어를 편향할 수 있습니다. 이를 생략한다고 해서 침묵이나 배경 소음에 대한 모든 환각이 예방되는 것은 아닙니다.

OpenAI 받아쓰기를 프로젝트 어휘에 편향하려면 내보내기 `PASEO_DICTATION_TRANSCRIPTION_PROMPT` 해당 쉘에서 데몬을 시작하기 전에. 비어 있거나 공백만 있는 값은 설정되지 않은 것으로 처리됩니다. 로컬 공급자는 이 변수를 무시하며 음성 모드에서는 메시지를 보내지 않습니다.

```bash
export PASEO_DICTATION_TRANSCRIPTION_PROMPT="Vocabulary: Paseo, TypeScript."
```

## 실시간 새로고침 및 환경 재정의

변경 사항 `features.dictation.*` 그리고 `features.voiceMode.*` **설정 → 호스트 → 음성**에서 저장하거나 실행 시 라이브로 적용 가능 `paseo reload`, 배포 환경 변수가 해당 경로를 재정의하지 않는 한. 변화 `providers.local.modelsDir` 필요하다 `paseo daemon restart`.

`PASEO_VOICE_LLM_PROVIDER` 내장 및 사용자 지정 공급자를 포함하여 호스트에 구성된 유효한 공급자 ID를 허용합니다. 음성 및 음성 환경 변수의 전체 목록은 다음을 참조하세요. [환경변수](/docs/reference/configuration#environment-variables).

## 운영 참고 사항

음성 모드에서는 에이전트 세션을 시작하고 제어할 수 있습니다. 특히 작업 디렉터리나 파괴적인 작업을 참조할 때 음성 프롬프트를 입력된 에이전트 지침과 동일하게 주의하여 처리하십시오.
