---
title: Oh My Pi
description: Install and turn on Oh My Pi for Paseo.
nav: Oh My Pi
order: 129
category: Features
---

# Oh My Pi

Paseo는 설치된 장치를 통해 Oh My Pi(OMP)를 실행합니다. `omp` CLI. 기존 자격 증명과 설정을 사용합니다.

## 시작하기

Oh My Pi는 Paseo에 내장되어 있으며 기본적으로 꺼져 있습니다.

1. 설치 [Oh My Pi](https://github.com/can1357/oh-my-pi) 데몬 호스트에서 다음을 확인하세요. `omp` 터미널에서 실행됩니다.
2. Paseo에서 **설정 → 호스트 → 공급자**를 열고 **오 마이 파이**를 켭니다.
3. 에이전트를 시작할 때 **Oh My Pi**를 선택하세요.

If `omp` 데몬 PATH 외부에 있는 경우 [명령 재정의](/docs/providers/custom#custom-binary). 활성화할 수도 있습니다. `omp` in `~/.paseo/config.json` 아래 `agents.providers.omp`. 자체 설정으로 두 번째 OMP 프로필을 실행하려면 다음을 참조하세요. [OMP 프로필](https://github.com/getpaseo/paseo/blob/main/docs/custom-providers.md#omp-profiles-and-pi-compatible-forks) GitHub에서.

## 권한 모드

**전체 액세스**가 기본 모드입니다.

| 모드           | 효과                                                   |
| -------------- | -------------------------------------------------------- |
| 전체 액세스    | 도구는 프롬프트 없이 실행됩니다.                               |
| 쓰기 승인 | 프롬프트 없이 읽기가 실행됩니다. 쓰기에는 승인이 필요합니다.      |
| 항상 물어보세요     | 파일을 작성하거나 명령을 실행하는 도구에는 승인이 필요합니다. |

## 도구, 하위 에이전트 및 세션

- 오마이파이 에이전트는 다른 에이전트를 생성하고 메시지를 보내는 도구 등 Paseo의 도구를 사용할 수 있습니다.
- 오마이파이가 시작한 서브에이전트는 Paseo에서 서브에이전트로 등장합니다.
- Paseo는 터미널에서 시작한 세션을 가져올 수 있습니다. 그것은 그것을 읽습니다 `~/.omp/agent/sessions`.
