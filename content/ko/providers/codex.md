---
title: Codex
description: Run Codex in Paseo using the official Codex CLI and your existing OpenAI account.
nav: Codex
order: 123
category: Features
---

# 코덱스

Paseo는 공식을 통해 Codex를 운영합니다. `codex` CLI 및 해당 앱 서버 인터페이스. 로컬 설치 및 기존 OpenAI 로그인을 사용합니다.

## 시작하기

Codex는 Paseo에 내장되어 있으며 기본적으로 활성화되어 있습니다.

1. 설치 [코덱스 CLI](https://developers.openai.com/codex/cli) 데몬 호스트에서:

   ``배쉬
   npm install -g @openai/codex
   ```

2. 구독 액세스를 위해 ChatGPT로 로그인하세요.

   ``배쉬
   코덱스 로그인
   ```

3. Paseo에서 에이전트를 시작할 때 **Codex**를 선택하세요.

대신 OpenAI Platform API 키를 통해 청구하려면 다음을 실행하세요. `printenv OPENAI_API_KEY | codex login --with-api-key` macOS 또는 Linux에서. Windows PowerShell에서 다음을 실행합니다. `$env:OPENAI_API_KEY | codex login --with-api-key`. 참조 [코덱스 인증](https://learn.chatgpt.com/docs/auth) 자세한 로그인 세부정보를 확인하세요.

If `codex` 데몬 PATH 외부에 있는 경우 [명령 재정의](/docs/providers/custom#custom-binary).

## Paseo에서는 Codex 비용이 추가되나요?

아니요. Paseo는 Codex에 요금을 추가하지 않습니다. ChatGPT 요금제에 포함된 액세스 권한을 사용하려면 ChatGPT로 로그인하세요. 또는 API 키로 로그인하여 OpenAI Platform 계정을 통해 요금을 청구하세요.

계획의 일반 Codex 한도와 OpenAI의 표준 API 가격이 계속 적용됩니다.

## Paseo에 Codex가 없습니다.

ChatGPT 데스크톱 앱과 Codex CLI는 별도로 설치됩니다. 데스크탑 앱을 설치해도 `codex` Paseo에게 명령을 내린다.

다음을 확인하세요. `codex` 당신의 `PATH`:

```bash
# macOS or Linux
which -a codex

# Windows
where.exe codex
```

명령을 찾을 수 없는 경우:

1. 설치 [코덱스 CLI](https://developers.openai.com/codex/cli).
2. 다음 계정으로 로그인하세요. `codex login` 또는 API 키.
3. CLI를 설치할 때 Paseo 데몬이 이미 실행 중이었다면 Paseo를 다시 시작합니다.
4. Paseo에서 **설정 → 호스트 → 공급자 → Codex**를 열고 **새로 고침**을 선택합니다.

Paseo가 Codex를 찾아 시작하면 Codex를 사용할 수 있게 됩니다. `codex` 명령.

## Paseo 터미널에서 Codex를 사용하세요

Codex는 Paseo 터미널 내부에서도 작동합니다. 작업 공간에서 터미널을 열고 실행하십시오. `codex` 표준 CLI 경험을 위한 것입니다.

Paseo의 데스크톱, 웹 또는 모바일 앱에서 터미널을 사용할 수 있습니다. 작업 공간, Git 변경 사항 및 기타 Paseo 도구에 계속 액세스할 수 있습니다.

## 참고하세요

- [공급자](/docs/providers), 다른 에이전트의 경우 Codex와 함께 실행할 수 있습니다.
- [맞춤 제공업체](/docs/providers/custom), 사용자 정의 바이너리, 타사 엔드포인트 또는 여러 Codex 공급자 항목의 경우.
- [Paseo 및 Codex 앱](/alternatives/codex-app), 기능 비교를 위해.
