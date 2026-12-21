---
title: Pi
description: Install Pi and run it in Paseo.
nav: Pi
order: 131
category: Features
---

# Pi

Paseo는 설치된 것을 통해 Pi를 실행합니다. `pi` CLI. 기존 자격 증명과 설정을 사용합니다.

## 시작하기

Pi는 Paseo에 내장되어 있으며 기본적으로 활성화되어 있습니다.

1. 설치 [Pi](https://pi.dev) 데몬 호스트에서.
2. Pi를 모델 제공업체에 연결하고 다음 사항을 확인하세요. `pi` 터미널에서 실행됩니다.
3. Paseo에서 에이전트를 시작할 때 **Pi**를 선택합니다.

Pi는 데몬이 실행될 수 있을 때 Paseo에 나타납니다. `pi`. If `pi` 데몬 PATH 외부에 있는 경우 [명령 재정의](/docs/providers/custom#custom-binary).

## 모드 및 세션

- Pi에는 권한 모드가 없으므로 Paseo는 Pi 에이전트에 대한 모드 선택기를 표시하지 않습니다.
- Paseo는 터미널에서 시작한 세션을 가져올 수 있습니다. 그것은 그것을 읽습니다 `~/.pi/agent/sessions`, 또는 Pi에서 구성한 세션 디렉터리에서.

## 시간 초과

Paseo는 Pi가 모델 목록 요청과 같은 제어 요청에 응답할 때까지 60초 동안 기다립니다. Pi가 호스트에서 더 오래 필요하면 `rpcTimeoutMs` in [제공업체 옵션](/docs/providers/custom#provider-options).

## 참고하세요

- [Oh My Pi](/docs/providers/omp), 자체 권한 모드를 가진 별도의 공급자입니다.
- [Pi 호환 포크](https://github.com/getpaseo/paseo/blob/main/docs/custom-providers.md#omp-profiles-and-pi-compatible-forks) GitHub에서 다른 명령으로 Pi의 RPC 모드를 유지하는 공급자를 위한 것입니다.
