---
title: Muse Code
description: Run Meta's Muse Code in Paseo with your installed muse CLI.
nav: Muse Code
order: 128
category: Features
---

# 뮤즈코드

Paseo는 설치된 시스템을 통해 Meta의 Muse Code를 실행합니다. `muse` CLI(`muse serve`) Muse 세션 프로토콜(MSP)을 통해. 기존 Muse 자격 증명 및 구성을 사용합니다.

## 시작하기

Muse Code는 Paseo에 내장되어 있으며 기본적으로 활성화되어 있습니다. Muse 1.3.0 이상(1.4.1에서 확인)을 사용하십시오.

1. 데몬 호스트에 Muse Code를 설치합니다.

   ``배쉬
   컬 -fsSL https://dev.meta.ai/install.sh | sh
   ```

2. 다음 계정으로 로그인하세요. `muse login`또는 설정 `META_API_KEY` 데몬 환경에서.
3. Paseo에서 에이전트 시작 시 **Muse Code**를 선택하세요.

Muse 구성에 따라 사용 가능한 모델이 결정됩니다. 만약에 `muse` 데몬 PATH 외부에 있거나 사용자 정의 환경 변수가 필요합니다. [맞춤 제공업체](/docs/providers/custom) 그리고 구성 `agents.providers.muse`.

## 모드 및 스킬

승인 모드는 공급자 옵션과 별도로 도구 결정을 제어합니다. **기본값**은 기본 모드입니다.

- 사용 가능한 모드는 **기본값**, **질문**, **엄격** 및 **전체 액세스**입니다.
- **전체 액세스**는 에스컬레이션된 승인 단계를 자동으로 승인하고 효과적인 제공업체 옵션을 유지합니다.
- 뮤즈 스킬은 슬래시 명령 메뉴와 함께 표시됩니다. `/compact`.

## 제공자 옵션

기본적으로 Paseo는 샌드박스가 비활성화된 상태에서 Muse를 시작합니다(`--disable-sandbox`) 및 작업공간 신뢰 활성화(`--trust-workspace`). Muse는 npm 캐시를 사용하여 패키지를 설치하고 프로젝트 규칙, 기술 및 구성을 로드할 수 있습니다.

| 옵션            | 기본값        | 효과                                                                                                                          |
| ----------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `sandbox.enabled` | `false`        | Muse의 파일 시스템 및 네트워크 샌드박스를 활성화합니다. 읽기 전용 홈 디렉토리는 npm이 기본 캐시를 쓰는 것을 방지합니다.        |
| `sandbox.network` | `"proxy-only"` | 샌드박스 네트워크 정책: `"proxy-only"`, `"restricted"`, or `"enabled"`. 샌드박스가 비활성화되면 Muse는 전체 네트워크 액세스를 허용합니다. |
| `trustWorkspace`  | `true`         | Muse가 프로젝트 규칙, 기술 및 구성을 로드할 수 있습니다.                                                                        |

모든 Muse 에이전트의 기본값을 변경하려면 다음을 구성하십시오. `agents.providers.muse.options` in `~/.paseo/config.json` 데몬 호스트에서:

```json
{
  "agents": {
    "providers": {
      "muse": {
        "options": {
          "sandbox": { "enabled": true, "network": "proxy-only" },
          "trustWorkspace": false
        }
      }
    }
  }
}
```

에이전트별로 전달할 수도 있습니다. `providerOptions` 에이전트를 만들 때. 데몬은 에이전트별 옵션을 저장하고 세션이 열릴 때 이를 현재 공급자 기본값과 병합합니다. 잘못된 값 또는 알 수 없는 키로 인해 세션 생성이 실패합니다. `providerOptions` 오류. 참조 [제공업체 옵션](/docs/reference/sdk#provider-options) 자세한 내용은.

## Muse 1.4.1의 제한 사항

- Muse가 MCP 호출과 일치시키기 전에 반환된 도구 네임스페이스를 삭제하므로 Paseo MCP 도구를 사용할 수 없습니다. Muse 에이전트가 Paseo 도구를 사용할 수 있으려면 먼저 Muse에서 이 업스트림 문제를 해결해야 합니다.
- 압축에는 모델 컨텍스트 제한이 필요합니다. 엔드포인트가 보고하지 않는 경우 다음을 구성하세요. `context_compaction.provider_context_limit_tokens` 선택한 모델에 대해 Muse에서
- 사용량 창은 Muse가 보고할 때만 나타납니다. 비어있는 `usage/read` 응답으로 인해 구독을 사용할 수 없게 되었습니다.
- 기본 하위 에이전트 도구가 누락된 경우 다음을 설정합니다. `MUSE_EXPERIMENTAL_SDK_ENABLED=on` 공급자 환경에서. 연결된 하위 세션은 Muse가 제공하는 경우에만 나타납니다. `childSessionId`.
