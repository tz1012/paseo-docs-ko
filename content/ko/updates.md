---
title: Updates
description: How Paseo releases work, the difference between Stable and Nightly, and how to switch between them.
nav: Updates
order: 5
category: Getting started
---

# 업데이트

Paseo는 **Stable**과 **Nightly**라는 두 가지 트랙으로 출시됩니다.

Stable이 기본값입니다. `main`이 변경된 날에는 새 Nightly가 빌드되므로, 변경 사항이 Stable로 출시되기 전에 사용해 볼 수 있습니다.

## 버전 번호

Paseo는 [유의적 버전 관리](https://semver.org)를 따릅니다.

Stable 릴리스는 다음과 같습니다.

```
v0.21.3
```

Nightly에는 다음 Stable 패치 버전, UTC 기준 빌드 날짜, 당일 빌드 번호가 포함됩니다.

```
0.21.4-nightly.20261214.1
```

Nightly는 직전 Stable(`0.21.3`)보다 뒤에, 다음 Stable(`0.21.4`)보다 앞에 정렬됩니다.

## Stable

Stable이 기본값입니다. Stable 데스크톱 릴리스는 **18시간**에 걸쳐 점진적으로 배포됩니다. 먼저 소수의 설치본에 릴리스한 다음 이후 몇 시간에 걸쳐 나머지 모두에게 배포합니다. 예상치 못한 문제가 발생해도 모든 사용자에게 한꺼번에 영향을 주지 않습니다.

데스크톱 앱은 업데이트 후 **24시간**이 지나야 다음 정기 릴리스를 설치합니다. 릴리스가 잦아도 앱을 자주 다시 시작할 필요가 없도록 하기 위해서입니다. 긴급 수정은 대기 없이 설치됩니다. 앱에서 **확인**을 클릭하면 단계적 배포와 대기 시간을 모두 건너뛰고 즉시 설치합니다.

대부분의 사용자는 Stable 릴리스를 사용해야 합니다.

## Nightly

`main`이 변경된 날에는 매일 밤 새 Nightly가 게시됩니다. 문제가 생길 수 있습니다. 일상 업무에 Paseo를 사용한다면 Stable을 선택하세요.

| 플랫폼 | Nightly 이용 방법 |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 데스크톱 | **설정 → 정보**를 열고 **출시 채널**에서 **Nightly**를 선택한 다음 확인합니다. |
| CLI | `npm install -g @getpaseo/cli@nightly`를 실행합니다. 일반 `npm install -g @getpaseo/cli`는 Stable을 유지합니다. |
| Android | [다운로드 페이지](https://paseo.sh/download?channel=nightly)에서 Nightly APK를 다운로드합니다. Stable **Paseo**(`sh.paseo`)와 함께 **Paseo Nightly**(`sh.paseo.nightly`)라는 별도 앱으로 설치됩니다. |
| iOS | [Paseo Beta TestFlight 그룹](https://testflight.apple.com/join/Y5HpSQjJ)에 참여합니다. TestFlight 빌드는 App Store의 Paseo를 제자리에서 교체합니다. |

[다운로드 페이지](https://paseo.sh/download?channel=nightly)에서 각 플랫폼의 최신 Nightly를 다운로드할 수도 있습니다.

TestFlight에서 iOS Nightly는 일일 빌드 번호(예: `2026121501`)와 함께 버전 `0.999.0`으로 표시됩니다. 정확한 Nightly 버전을 확인하려면 앱에서 **설정 → 정보**를 열거나 TestFlight의 **테스트할 내용**을 확인하세요.

Nightly를 선택하면 업데이트를 가져오는 위치가 변경되며 설치 방법은 바뀌지 않습니다. **자동 업데이트** 설정은 계속 적용됩니다.

| 설정 | Nightly가 게시될 때 수행되는 작업 |
| ------- | ------------------------------------------------------------------------ |
| 자동 | 앱이 백그라운드에서 다운로드하고 다시 시작할 때 설치합니다. |
| 알림 | 앱이 사용 가능하다고 알리고 사용자가 선택할 때만 다운로드합니다. |
| 끄기 | **확인**을 클릭할 때까지 아무 작업도 하지 않습니다. |

Nightly는 Stable에서 사용하는 단계적 배포와 24시간 대기를 건너뜁니다. **자동**을 선택하면 `main`이 변경된 날마다 새 빌드를 받을 수 있습니다.

앱에서 데몬을 업데이트할 때 Nightly CLI는 `nightly`를 유지하고 Stable CLI는 `latest`를 유지합니다.

### Stable로 돌아가기

데스크톱에서 **출시 채널**의 **Stable**을 선택합니다. 더 이상 Nightly 업데이트가 제공되지 않습니다. 업데이트는 이전 버전을 설치하지 않으므로 현재 Nightly는 더 새로운 Stable이 출시될 때까지 설치된 상태로 유지됩니다. Stable을 바로 설치하려면 [다운로드 페이지](https://paseo.sh/download)에서 설치하세요.

CLI에서는 `npm install -g @getpaseo/cli@latest`를 실행합니다. Stable이 현재 Nightly보다 이전 버전이어도 npm은 Stable을 설치합니다.

Android에서 **Paseo Nightly**는 Stable **Paseo**와 별도로 설치되므로 Stable을 계속 사용하거나 언제든 Paseo Nightly를 제거할 수 있습니다.

iOS에서는 App Store에서 **Paseo**를 설치하면 TestFlight 빌드가 즉시 Stable로 교체됩니다.

### Beta에서 전환하기

데스크톱, CLI, iOS에서 Nightly가 Beta 채널을 대체합니다.

- **데스크톱:** 이제 Beta 설정은 Stable로 표시됩니다. 조기 빌드를 계속 받으려면 **Nightly**를 선택하세요.
- **CLI:** npm의 `beta` 태그는 더 이상 이동하지 않습니다. `@latest` 또는 `@nightly`로 다시 설치하세요.
- **iOS:** 기존 **Paseo Beta** TestFlight 그룹은 이제 Stable 릴리스와 함께 Nightly 빌드를 자동으로 받습니다. 새 초대 링크는 필요하지 않습니다.

## 앱스토어

일반적으로 데스크탑 릴리스와 CLI가 먼저 제공됩니다. App Store 및 Play Store 출시는 검토를 거치기 때문에 지연될 수 있습니다.

App Store와 Play Store에는 Stable 빌드만 게시됩니다. [Paseo Beta TestFlight 그룹](https://testflight.apple.com/join/Y5HpSQjJ)에는 Nightly 빌드와 Stable 릴리스가 모두 제공됩니다.

## 문제가 발생하면 어떻게 해야 하나요?

**설정 → 정보 → 문제 신고** 또는 사이드바의 **도움말 → GitHub 이슈 만들기**를 사용해 신고하세요. 실행 중인 Nightly 빌드를 포함한 버전 정보가 신고서에 자동으로 채워집니다.

Nightly 수신을 중지하려면 [Stable로 돌아가세요](#going-back-to-stable).
