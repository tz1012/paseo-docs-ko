---
title: TypeScript SDK
description: Connect to a Paseo daemon from TypeScript, run coding agents, and read their replies.
nav: TypeScript SDK
order: 34
category: Automate
---

# 타입스크립트 SDK

`@getpaseo/client` 자신의 TypeScript 프로그램에서 Paseo 데몬을 구동합니다. 공급자와 모델을 선택하고 에이전트에게 프롬프트와 디렉토리를 제공한 후 응답을 기다립니다.

데몬은 공급자 CLI를 시작하고 세션을 활성 상태로 유지하며 이를 Paseo 앱으로 스트리밍합니다. SDK를 통해 생성된 에이전트는 Paseo에서 직접 시작한 세션 옆에 표시되며 프로그램이 종료된 후에도 그대로 유지됩니다.

SDK를 사용하여 다음을 수행합니다.

- 문제, 경고 또는 웹훅을 코딩 작업으로 전환합니다.
- 여러 에이전트를 병렬로 실행하고 응답을 수집합니다.
- 세션을 열어두고 후속 메시지를 보냅니다.
- 에이전트에 대한 사용자 지정 대시보드 또는 자동화를 구축합니다.

## 요구 사항

- Node.js 22 이상.
- 실행 중인 Paseo 데몬. 다음을 사용하여 로컬로 시작하세요.

```bash
npx @getpaseo/cli
```

기본적으로 로컬 데몬은 다음을 수신합니다. `ws://127.0.0.1:6767/ws`.

## 설치

```bash
npm install @getpaseo/client
```

## 연결

```ts
import { createPaseoClient } from "@getpaseo/client";

const client = createPaseoClient({ url: "ws://127.0.0.1:6767/ws" });
await client.connect();
```

`connect()` 데몬이 자신을 식별하면 해결됩니다. 데몬에 비밀번호가 필요한 경우 클라이언트 구성에 비밀번호를 전달하세요.

```ts
const client = createPaseoClient({
  url: "wss://devbox.example.com/ws",
  password: "my-secret",
});
```

## 에이전트 생성

```ts
const agent = await client.agents.create({
  config: { provider: "codex/gpt-5.5" },
  cwd: "/Users/me/dev/storefront",
  prompt: "Review the current diff and name the riskiest change.",
});
```

`config.provider` 을 사용합니다 `provider/model` 형식. 참조 [공급자 및 이벤트](/docs/sdk/providers-and-events) 런타임에 사용 가능한 공급자, 모델, 모드 및 컨트롤을 검색합니다.

`cwd` 에이전트가 작업하는 디렉터리입니다. Paseo는 그 뒤에 작업 공간을 만듭니다. 참조 [에이전트 및 작업 영역](/docs/sdk/agents-and-workspaces) 기존 작업 공간을 재사용하거나 대신 작업 트리를 만듭니다.

`create()` 세션이 존재하자마자 해결됩니다. 프롬프트가 계속 실행 중입니다.

## 답변을 기다려주세요

```ts
const result = await agent.waitForFinish();

if (result.status === "idle") {
  console.log(result.lastMessage);
}
```

`waitForFinish()` 기본적으로 최대 10분까지 기다립니다. 변경하려면 밀리초 단위로 시간 제한을 전달하세요. 다음 네 가지 상태 중 하나를 반환합니다.

| 상태       | 의미                                                           |
| ------------ | ----------------------------------------------------------------- |
| `idle`       | 차례가 완료되고 에이전트는 또 다른 프롬프트를 수락할 수 있습니다.        |
| `permission` | 에이전트는 Paseo에서 권한 요청에 응답할 사람이 필요합니다. |
| `error`      | 제공자가 오류로 인해 턴을 종료했습니다.                        |
| `timeout`    | 마감일이 지났습니다. 에이전트가 아직 실행 중입니다.                 |

시간 초과는 에이전트를 취소하지 않습니다.

## 연결 끊기

```ts
await client.close();
```

클라이언트를 닫으면 에이전트는 데몬에서 실행되고 Paseo에 표시됩니다. 이후 프로그램은 ID를 통해 다시 연결할 수 있습니다.

```ts
const agent = client.agents.ref("agent_01H8X...");
await agent.refresh();
await agent.run("Now write the fix.");
```

## 다음

- [에이전트 및 작업 영역](/docs/sdk/agents-and-workspaces): 후속 프롬프트, 작업 공간, 작업 트리, 백그라운드 실행, 하위 에이전트, 터미널 및 보관.
- [공급자 및 이벤트](/docs/sdk/providers-and-events): 공급자, 모델, 모드 및 컨트롤을 검색하고 실시간 상태 및 타임라인 이벤트를 구독합니다.
- [조리법](/docs/sdk/recipes): 이슈 통합, 병렬 검토, 상주 에이전트 및 임시 에이전트 정리를 위한 완전한 패턴입니다.
- [타입스크립트 SDK API](/docs/reference/sdk): 클라이언트 메서드, 핸들, 공급자 옵션 및 도구 정책에 대한 전체 참조입니다.
