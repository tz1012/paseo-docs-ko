---
title: Hoplite
description: Install and add Hoplite for Paseo.
nav: Hoplite
order: 126
category: Features
---

# 장갑보병

Paseo는 Agent Client Protocol(`hoplite acp`) 귀하의 설치에 `hoplite` CLI.

## 시작하기

에이전트를 시작하기 전에 Paseo의 설정에서 Hoplite를 추가하세요.

1. 설치 [호플리테스 CLI](https://hoplite.sh/docs/cli) 데몬 호스트에서.
2. 실행 `hoplite login` 터미널에서.
3. Paseo에서 **설정 → 호스트 → 공급자**를 열고 **+ 공급자**를 선택한 다음 **Hoplite**를 찾아 **추가**를 선택합니다.

참조 [Hoplite의 ACP 가이드](https://hoplite.sh/docs/cli/acp) 인증 및 프로젝트 설정을 위해. 만약에 `hoplite` 데몬 PATH 외부에 있는 경우 [명령 재정의](/docs/providers/custom#custom-binary) 그리고 유지 `acp` 인수에서.

## 프로젝트 및 클라우드 작업 공간

Hoplite는 클라우드 작업 공간에서 에이전트를 실행합니다. 로컬 파일과 Paseo의 루프백 MCP 도구를 사용할 수 없습니다.

Hoplite 프로젝트에 연결된 저장소를 열거나 설정합니다. `agents.providers.hoplite.env.HOPLITE_PROJECT_ID` 어디서나 하나의 프로젝트를 사용합니다. 연결된 저장소나 고정된 프로젝트가 없으면 검색 보고서 `No Hoplite project`.
