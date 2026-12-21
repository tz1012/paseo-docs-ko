---
title: fx
description: Install and add fx for Paseo.
nav: fx
order: 124
category: Features
---

# fx

Paseo는 에이전트 클라이언트 프로토콜(Agent Client Protocol)을 통해 Vercel Labs의 코딩 에이전트인 fx를 실행합니다.`fx acp`) 귀하의 설치에 `fx` CLI. 기존 fx 자격 증명 및 설정을 사용합니다.

## 시작하기

에이전트를 시작하기 전에 Paseo의 설정에서 fx를 추가하세요.

1. [FX 설치](https://fx.sh/docs/getting-started/installation) 데몬 호스트에서.
2. [fx를 모델 공급자에 연결](https://fx.sh/docs/getting-started/authentication), 예를 들어 `fx login`.
3. Paseo에서 **설정 → 호스트 → 공급자**를 열고 **+ 공급자**를 선택한 다음 **fx**를 찾아 **추가**를 선택합니다.

fx에 자격 증명이 있을 때까지 Paseo는 fx의 로그인 메시지를 표시합니다. 만약에 `fx` 데몬 PATH 외부에 있는 경우 [명령 재정의](/docs/providers/custom#custom-binary) 그리고 유지 `acp` 인수에서.

## 모델 및 권한

모델 목록은 fx의 활성 모델 공급자로부터 제공됩니다. 실행 `fx provider` 새 에이전트가 시작하는 목록을 변경합니다.

Paseo에서 에이전트의 권한 모드를 변경하면 fx는 저장된 권한 모드도 업데이트합니다.

참조 [FX의 ACP 가이드](https://fx.sh/docs/using-fx/acp) 지원되는 기능에 대해.
