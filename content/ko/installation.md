---
title: Installation
description: Install Paseo on desktop, mobile, headless servers, or Docker, and manage Stable and Nightly release channels.
nav: Installation
order: 2
---

# 설치

개발 환경 실행 방식에 맞는 Paseo 설치를 선택하세요. 대부분의 사용자는 로컬 데몬을 번들로 제공하는 데스크톱 앱으로 시작합니다. 헤드리스 서버와 컨테이너는 대신 CLI 또는 Docker 이미지를 실행합니다.

## 데스크톱 앱

macOS, Windows 또는 Linux용 데스크톱 앱을 다운로드하세요. [paseo.sh/download](https://paseo.sh/download) 또는 [GitHub 릴리스 페이지](https://github.com/getpaseo/paseo/releases).

데스크톱 앱은 자체 Paseo 데몬을 번들로 묶어 자동으로 시작하므로 별도의 데몬 설치가 필요하지 않습니다. 처음 실행 시 데몬이 초기화되는 동안 간단한 시작 화면이 나타납니다.

전화나 다른 장치를 데스크톱 데몬에 연결하려면 **설정 → 호스트 → 장치 페어링**을 열거나 아래에서 직접 TCP, SSH, Tailscale 또는 릴레이 연결을 구성하세요. [원격 액세스](/docs/server/remote-access).

## 모바일 앱

다음에서 기본 iOS 또는 Android 앱을 설치하세요. [paseo.sh/download](https://paseo.sh/download). 안정적인 빌드는 Apple App Store, Google Play 및 GitHub 릴리스 APK를 통해 배포됩니다.

App Store 및 Google Play 제출은 스토어 검토를 거치기 때문에 모바일 릴리스는 데스크톱 및 CLI 릴리스 이후에 출시될 수 있습니다.

모바일 앱은 랩톱, 개발 상자 또는 서버에서 실행 중인 Paseo 데몬에 연결됩니다. **설정 → 호스트 → 장치 페어링**을 통해 페어링하거나 Tailscale 또는 다른 개인 네트워크를 통해 수동으로 데몬 주소를 입력하세요.

## 서버 및 CLI

헤드리스 시스템, 원격 개발 상자 또는 데스크톱 UI 없이 데몬과 CLI를 원하는 모든 설정에서 npm 패키지를 사용하세요.

```bash
npm install -g @getpaseo/cli
paseo
```

달리기 `paseo` 로컬에서 데몬을 시작하고 종단 간 암호화 릴레이를 활성화할지 여부를 묻고 페어링 QR 코드를 인쇄합니다. 백그라운드 서비스 및 수명 주기 명령의 경우 다음을 사용합니다. [데몬을 실행 중](/docs/server/running-the-daemon). 데몬을 노출시킬 수도 있습니다. [원격 액세스](/docs/server/remote-access) 또는 봉사하다 [자체 호스팅 웹 UI](/docs/server/web-ui) 데몬에서 직접.

## 도커

서버, 개발 박스, NAS 장치 또는 홈랩 호스트에서 공식 컨테이너 이미지를 실행합니다.

```bash
docker run -d --name paseo \
  -p 6767:6767 \
  -e PASEO_PASSWORD=change-me \
  -v "$PWD/paseo-home:/home/paseo" \
  -v "$PWD:/workspace" \
  ghcr.io/getpaseo/paseo:latest
```

열기 `http://localhost:6767` 귀하의 브라우저에서.

이미지는 데몬을 실행하고 번들 웹 UI를 제공합니다. 코딩 에이전트 CLI를 번들로 제공하지 않으므로 다음의 Compose, 역방향 프록시 및 에이전트 예제에 따라 사용하는 에이전트로 이미지를 확장하세요. [도커 가이드](/docs/server/docker).

## 전제조건

Paseo는 사용자가 직접 설치하는 코딩 에이전트를 관리하며 에이전트를 배송하지 않습니다. 세션을 시작하기 전에 다음에서 지원되는 CLI를 하나 이상 설치하고 인증하세요. [공급자](/docs/providers) 데몬 호스트에서.

설치하고 인증하세요. [GitHub CLI](https://cli.github.com/) (`gh`) 풀 요청 작업 트리 및 GitHub 인식 오케스트레이션 기능을 원하는 경우 데몬 호스트에 있습니다.

## 업데이트 및 출시 채널

Paseo는 **Stable**(기본값)과 **Nightly**의 두 가지 릴리스 채널로 제공됩니다. 둘 다 팔로우 [의미론적 버전 관리](https://semver.org). 안정 버전은 다음과 같습니다 `v0.21.3`. Nightly 버전은 다음 안정적인 패치 번호, UTC 빌드 날짜 및 일일 빌드 카운터를 사용합니다. `0.21.4-nightly.20261214.1`.

안정적인 데스크톱 릴리스는 18시간에 걸쳐 점진적으로 출시되므로 회귀가 모든 설치에 동시에 적용되지는 않습니다. 업데이트 후 데스크탑 앱은 24시간 후에 다음 정규 릴리스를 출시하므로 빈번한 릴리스로 인해 자주 다시 시작되는 일이 없습니다. 긴급 수정은 대기를 건너뛰고 **설정 → 정보**에서 **확인**을 클릭하면 단계적 출시와 즉시 설치 대기를 모두 건너뜁니다.

Nightly 빌드는 다음과 같은 날에 게시됩니다. `main` 변화. 야간 빌드는 단계적 출시와 24시간 대기를 모두 건너뛰므로 문제가 발생할 수 있습니다. 일상 업무에 Paseo를 사용한다면 Stable을 선택하세요.

| 플랫폼 | Nightly를 얻는 방법                                                                                                                                                                                                                                                                                                      |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 데스크탑  | **설정 → 정보**를 열고 **출시 채널**에서 **Nightly**를 선택한 후 확인합니다.                                                                                                                                                                                                                                   |
| CLI      | 실행 `npm install -g @getpaseo/cli@nightly`. 평야 `npm install -g @getpaseo/cli` 안정적으로 유지됩니다.                                                                                                                                                                                                                       |
| 안드로이드  | 다음에서 Nightly APK를 다운로드하세요. [paseo.sh/download?channel=nightly](https://paseo.sh/download?channel=nightly). **Paseo Nightly**로 나란히 설치됩니다(`sh.paseo.nightly`) Stable **Paseo**(`sh.paseo`).                                                                                               |
| iOS      | 가입하다 [Paseo Beta TestFlight 그룹](https://testflight.apple.com/join/Y5HpSQjJ). TestFlight 빌드는 App Store Paseo를 대체하고 버전 아래에 나타납니다. `0.999.0` 일일 빌드 번호(예: `2026121501`). 정확한 Nightly 버전은 TestFlight의 **설정 → 정보** 또는 **테스트 대상**을 확인하세요. |

App Store와 Google Play에서는 안정적인 빌드만 제공합니다. TestFlight 그룹은 Nightly 빌드와 Stable 릴리스를 모두 받습니다.

**자동 업데이트** 설정은 두 채널 모두에 적용됩니다.

| 설정 | 새 빌드가 게시되면 어떻게 되나요?                                                      |
| ------- | ----------------------------------------------------------------------------------------------- |
| 자동    | 데스크톱 앱은 백그라운드에서 업데이트를 다운로드하고 다시 시작할 때 설치합니다.        |
| 알림  | 데스크톱 앱은 업데이트를 사용할 수 있음을 알리고 사용자가 선택한 경우에만 다운로드합니다. |
| 끄기     | **확인**을 클릭하기 전까지는 아무 일도 일어나지 않습니다.                                                      |

앱에서 원격 데몬을 업데이트하면 Nightly CLI가 다음에서 업데이트됩니다. `nightly` 태그 및 안정적인 CLI 업데이트 `latest`.

빌드가 중단되면 사이드바의 **설정 → 정보 → 문제 보고** 또는 **도움말 → GitHub 문제 생성**을 통해 보고하세요. Paseo는 Nightly 빌드 식별자를 포함하여 실행 중인 버전을 채웁니다.

### 안정으로 돌아가기

- **데스크톱:** **설정 → 정보**의 **출시 채널**에서 **안정**을 선택합니다. 더 이상 Nightly 빌드가 도착하지 않습니다. 자동 업데이트는 다운그레이드되지 않으므로 설치된 Nightly는 최신 Stable이 출시될 때까지 그대로 유지됩니다. 즉시 전환하려면 다음에서 안정 버전을 설치하세요. [paseo.sh/download](https://paseo.sh/download).
- **CLI:** 실행 `npm install -g @getpaseo/cli@latest`. npm은 Nightly 빌드보다 오래된 경우에도 Stable을 설치합니다.
- **Android:** 두 앱이 별도로 설치되므로 언제든지 Stable **Paseo**를 계속 사용하거나 **Paseo Nightly**를 제거하세요.
- **iOS:** App Store에서 **Paseo**를 다시 설치하여 TestFlight 빌드를 Stable로 즉시 교체하세요.
