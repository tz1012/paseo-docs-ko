---
title: Claude Code
description: Run Claude Code in Paseo using your existing Claude plan.
nav: Claude Code
order: 122
category: Features
---

# 클로드 코드

Paseo는 공식을 통해 Claude Code를 운영합니다. `claude` CLI 및 Claude Agent SDK. 로컬 설치 및 기존 Claude 계정을 사용합니다.

## 시작하기

Claude Code는 Paseo에 내장되어 있으며 기본적으로 활성화되어 있습니다.

1. 설치 [클로드 코드 CLI](https://code.claude.com/docs/en/setup#install-claude-code) 데몬 호스트에서.
2. 실행 `claude` 터미널에서 로그인하세요.
3. Paseo에서 에이전트를 시작할 때 **Claude**를 선택하세요.

If `claude` 데몬 PATH 외부에 있는 경우 [명령 재정의](/docs/providers/custom#custom-binary).

Claude 로그인이 만료되면 Claude Code CLI에 다시 로그인하고 Paseo에서 새 세션을 시작하세요. 실행 중인 세션은 시작된 인증을 유지하므로 다시 로그인해도 활성 세션이 업데이트되지 않습니다.

## Claude Code는 Paseo에서 추가 비용이 듭니까?

아니요. Paseo의 Claude Code 사용량은 일반적인 Claude 플랜 한도에 포함됩니다. 별도의 Agent SDK 크레딧 풀이 필요하지 않습니다.

여전히 Claude Code가 포함된 Claude 플랜이 필요하며 플랜의 일반 사용량 한도가 적용됩니다.

## Paseo 터미널에서 Claude Code 사용

Claude Code는 Paseo 터미널 내부에서도 작동합니다. 작업 공간에서 터미널을 열고 실행하십시오. `claude` 표준 CLI 경험을 위한 것입니다.

Paseo의 데스크톱, 웹 또는 모바일 앱에서 터미널을 사용할 수 있습니다. 작업 공간, Git 변경 사항 및 기타 Paseo 도구에 계속 액세스할 수 있습니다.

## 참고하세요

- [공급자](/docs/providers), 다른 에이전트의 경우 Claude Code와 함께 실행할 수 있습니다.
- [맞춤 제공업체](/docs/providers/custom), 사용자 정의 바이너리, 타사 엔드포인트 또는 여러 Claude 공급자 항목의 경우.
- [Paseo 대 Claude Desktop](/alternatives/claude-desktop), 기능 비교를 위해.
