---
title: Metadata generation
description: How Paseo uses providers to generate branch names, commit messages, and pull request text, and how to configure them.
nav: Metadata generation
order: 42
category: Configuration
---

# 메타데이터 생성

Paseo는 언어 모델에게 짧은 텍스트를 작성해 달라고 요청하므로 사용자는 그럴 필요가 없습니다. 이는 대화 중인 에이전트와는 별개입니다. 백그라운드에서 이루어지는 소규모 일회성 모델 호출입니다.

Paseo는 다음과 같은 종류의 메타데이터를 생성합니다.

- **작업 공간 제목** — 사이드바에 표시되는 작업 공간에 대한 짧은 작업 모양 레이블입니다.
- **작업 트리 분기 이름** — 새로운 작업 트리 격리 작업 공간 분기에 대한 슬러그입니다.
- **커밋 메시지** — 커밋 중인 변경 사항에 대한 간결한 메시지입니다.
- **풀 요청 제목 및 본문** — PR을 열 때 diff에서 초안이 작성됩니다.

작업 공간 제목과 해당 분기 이름은 동일한 프롬프트에서 함께 생성되지만 해당 문구는 독립적으로 구성합니다(아래 참조).

## 모델을 선택하는 방법

Paseo에는 두 가지 모드가 있습니다. **자동**은 기본값이며 구성이 필요하지 않습니다. **수동**은 선택한 모델만 사용합니다.

자동 모드에서는 Paseo가 순서가 지정된 후보 목록을 만들고 생성이 성공할 때까지 각 후보를 차례로 시도하므로, 느리거나 사용할 수 없는 모델이 있으면 다음 모델로 넘어갑니다.

1. **내장 기본값**을 활성화한 공급자의 모델과 다음 순서대로 일치시킵니다.
   1. `haiku` 모델
   2. `gpt-5.4-mini`(낮은 추론)
   3. `minimax-m3`
   4. `nemotron-3-super`
2. 최후의 수단으로 해당 에이전트 또는 초안에 **현재 선택된 모델**.

각 기본값은 모델 ID 또는 이름과 일치하므로 일치하는 모델을 제공하는 첫 번째 활성화된 공급자가 선택됩니다. 일치 항목이 없는 기본값은 건너뜁니다. 중복 항목을 제거한 다음 생성 시 목록을 위에서 아래로 시도합니다. 기본 순서는 이처럼 짧은 작업에 작고 빠르며 저렴한 모델을 우선하고, 마지막에 현재 선택된 모델을 사용합니다.

수동 모드에서는 Paseo가 구성된 모델만 지정한 순서대로 시도합니다. 내장 기본값이나 현재 선택된 모델을 추가하지 않으므로 프롬프트와 diff는 사용자가 선택한 공급자에만 전달됩니다. 구성된 모든 모델이 실패하면 생성도 실패합니다. 작업공간 제목과 분기 이름은 생성되지 않고, 커밋과 풀 리퀘스트에는 자리표시자 텍스트가 사용됩니다. 이 작업에 적합한 모델을 선택하세요.

모든 실패는 공급자, 모델 및 오류와 함께 `$PASEO_HOME/daemon.log`(기본값은 `~/.paseo/daemon.log`)에 기록됩니다. 수동 모델이 제목, 분기 이름, 커밋 메시지 또는 풀 리퀘스트 텍스트를 생성하지 못하면 이 로그를 확인하세요.

## 모델 선택

**설정 → 호스트 → 워크스페이스**를 열고 **자동** 또는 **수동**을 선택하세요. 수동 모드에서는 Paseo가 사용할 모델을 선택합니다. 모델을 선택하면 `agents.metadataGeneration.providers`의 첫 번째 항목을 교체하고 목록의 나머지는 유지합니다. 자동으로 다시 전환하면 목록을 지웁니다.

## 사용자 지정 대체 순서 구성

수동 모드에서 모델을 둘 이상 사용하려면 `~/.paseo/config.json`의 `agents.metadataGeneration.providers`에 모델을 나열하세요. Paseo는 해당 항목만 순서대로 시도합니다. 빈 목록은 자동 모드를 의미합니다.

```json
{
  "agents": {
    "metadataGeneration": {
      "providers": [
        { "provider": "claude", "model": "claude-haiku-4-5-20251001", "thinkingOptionId": "low" },
        { "provider": "opencode" }
      ]
    }
  }
}
```

각 항목에는 다음이 허용됩니다.

- `provider` (필수) — 공급자 ID입니다. 내장 ID는 `claude`, `codex`, `copilot`, `opencode` 및 `pi`입니다. 맞춤 공급자는 귀하가 제공한 ID를 사용합니다.
- `model` (선택 사항) — 특정 모델 ID입니다. 해당 공급자의 기본 모델을 사용하려면 생략하세요.
- `thinkingOptionId` (선택 사항) — 이를 지원하는 모델의 추론/사고 수준입니다. 값이 해당 모델에 유효하지 않은 경우 모델의 기본값으로 돌아갑니다.

설정 화면은 첫 번째 항목만 교체하며 사용자 지정 목록의 나머지는 유지합니다. 파일을 직접 편집한 후 데몬을 다시 시작하세요.

## 호스트 전체에 적용할 지침

호스트에서 생성하는 모든 메타데이터에 지침을 적용하려면 **설정 → 호스트 → 워크스페이스**를 열고 **메타데이터 생성** 아래의 **지침**을 편집하거나, `~/.paseo/config.json`에서 `agents.metadataGeneration.instructions`를 설정하세요.

```json
{
  "agents": {
    "metadataGeneration": {
      "instructions": "Write in Simplified Chinese. Keep phrasing consistent across titles and commits. Do not use em dashes."
    }
  }
}
```

호스트 지침은 Paseo의 기본 스타일과 함께 작업공간 제목, 브랜치 이름, 커밋 메시지, 풀 리퀘스트 초안에 적용됩니다. 기본 스타일만 사용하려면 지침을 비워 두세요. 프로젝트의 `paseo.json`에도 스타일 지침이 있으면 두 지침을 함께 적용하며, 서로 충돌할 때는 프로젝트 스타일이 우선합니다. 유효한 Git 브랜치 이름과 JSON 출력 형식 등 기능상 요구 사항은 항상 적용됩니다.

## 프로젝트별 지침

저장소 루트에 있는 `paseo.json` 파일을 사용하여 저장소별로 각 종류의 메타데이터의 표현을 조정할 수 있습니다. Paseo는 작업 트리 구성을 읽는 것과 같은 방식으로 기본 분기의 커밋된 버전에서 이를 읽습니다.

```json
{
  "metadataGeneration": {
    "title": { "instructions": "Keep titles to a few words, no leading verb." },
    "branchName": { "instructions": "Use the format <type>/<scope>-<short-desc>." },
    "commitMessage": { "instructions": "Follow Conventional Commits." },
    "pullRequest": { "instructions": "Include a Testing section in the body." }
  }
}
```

각 키는 선택 사항입니다. 귀하가 설정한 항목만 영향을 받습니다. 귀하의 지침은 해당 메타데이터 유형의 기본 스타일을 **교체**하므로 여기에 추가되지 않으므로 귀하의 문구가 Paseo의 기본값과 경쟁하지 않습니다. 기능적 요구 사항(생성 대상 및 출력 형식)은 항상 적용되며 재정의될 수 없습니다.
