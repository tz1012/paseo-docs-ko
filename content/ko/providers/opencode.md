---
title: OpenCode
description: Install OpenCode and run it in Paseo.
nav: OpenCode
order: 130
category: Features
---

# 오픈코드

Paseo는 설치된 것을 통해 OpenCode를 실행합니다. `opencode` CLI. 기존 자격 증명과 구성을 사용합니다.

## 시작하기

OpenCode는 Paseo에 내장되어 있으며 기본적으로 활성화되어 있습니다.

1. 설치 [오픈코드](https://opencode.ai/) 데몬 호스트에서:

   ``배쉬
   npm 설치 -g opencode-ai
   ```

2. OpenCode를 모델 제공업체에 연결하고 다음 사항을 확인하세요. `opencode` 터미널에서 실행됩니다.
3. Paseo에서 에이전트를 시작할 때 **OpenCode**를 선택합니다.

OpenCode v2를 사용하는 경우 버전 2.0.10 이상을 설치하세요. Paseo는 이전 v2 버전을 거부합니다.

If `opencode` 데몬 PATH 외부에 있는 경우 [명령 재정의](/docs/providers/custom#custom-binary).

## 모드

Paseo는 OpenCode 에이전트를 모드로 표시합니다.

| 모드  | 효과                                          |
| ----- | ----------------------------------------------- |
| 빌드 | 편집 및 도구 실행을 허용합니다.                |
| 계획  | 읽기 전용 계획. OpenCode는 파일 편집을 방지합니다. |

OpenCode v1은 모드와 함께 표시되는 에이전트를 나열합니다. `primary` or `all`. OpenCode v2는 모드가 있는 에이전트를 제외하고 표시되는 모든 에이전트를 나열합니다. `subagent`.

## 글로벌 코디네이터 추가

OpenCode v1의 경우 다음을 생성합니다. `~/.config/opencode/agents/coordinator.md` Paseo 데몬을 실행하는 사용자입니다.

```markdown
---
description: Coordinate reviews and summarize findings
mode: primary
permission:
  edit: deny
  task: deny
  bash: ask
---

Summarize findings and delegate edits instead of modifying files directly.
```

실행 `opencode debug agent coordinator` 프로젝트 외부. 모드인지 확인하세요 `primary`, 편집 및 기본 하위 에이전트가 비활성화됩니다. `bash` 모든 명령에 대한 승인을 요청합니다. 승인하기 전에 인수를 검토하세요. 짝수 `git diff` 다음을 사용하여 파일을 쓸 수 있습니다. `--output`.

따라가다 [프로필 지침](/docs/agent-profiles#use-a-custom-mode) 직접 실행과 위임 모두에 대해 셸 승인을 활성화합니다.

## 참고하세요

- [기존 v2 서버를 사용한 OpenCode](https://github.com/getpaseo/paseo/blob/main/docs/custom-providers.md#opencode-with-an-existing-v2-server) GitHub에서 Paseo가 이미 실행 중인 OpenCode 서버를 사용하도록 합니다.
- [제공업체 옵션](/docs/reference/sdk#opencode), SDK에서 생성된 에이전트에 대한 OpenCode 권한 규칙을 설정합니다.
