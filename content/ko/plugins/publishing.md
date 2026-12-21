---
title: Publishing plugins
description: Prepare, publish, and submit a Paseo plugin to the reviewed registry.
nav: Publishing
order: 53
category: Extend
---

# 플러그인 게시

일하는 것부터 시작하세요 [플러그인 프로젝트](/docs/plugins). 목록을 준비하고 npm에 게시하세요.
또는 GitHub에 푸시한 후 레지스트리에 제출하세요. 승인 후 사용자는 검토된
버전 `paseo plugin add owner/slug`.

1. 준비하세요 [목록 페이지](#your-listing-page) 시각적 플러그인의 경우
   [인터페이스 이미지](#icons-and-screenshots).
2. [npm에 게시](#publish-on-npm) or [Git을 통해 공유](#share-through-github-or-git).
3. [플러그인 레지스트리에 제출](#plugin-registry).

개인 플러그인의 경우 다음을 사용하십시오. [Git 직접 설치](#share-through-github-or-git) or
[비공개 npm 패키지](#private-npm-packages).

## 귀하의 목록 페이지

없이 제출하시면 됩니다 `OVERVIEW.md`; 리뷰어는 README에서 목록 페이지를 생성하고
검증된 행동. 페이지를 직접 유지하려면 `OVERVIEW.md` 옆에 `paseo-plugin.json`
게시된 패키지에 포함합니다. 비계에는 이미 포함되어 있습니다. `files`.
제공된 개요는 리뷰어가 작성한 페이지를 대체합니다.

도움이 될 때만 제목을 사용하여 다음 사항을 순서대로 설명하십시오.

1. 플러그인의 기능.
2. 명확하지 않은 경우 작동 방식.
3. 설정: 설정, 계정, 토큰, 외부 도구, 지원되는 운영 체제 및 Paseo 버전.
4. 유용한 기능, 설정, 데이터 액세스, 권한 및 제한 사항.

에이전트 제공자에게 전송되는 프롬프트 및 도구 결과를 포함하여 데이터가 어디로 이동하는지 설명합니다. 로컬 저장소
데이터가 호스트에 남아 있다는 의미는 아닙니다. 플러그인 실행 중에 소프트웨어를 다운로드하거나 설치하는 경우,
설치하는 항목과 소스를 설명하고 다운로드하기 전에 명시적인 사용자 확인을 요구합니다.
이는 활성화 및 연결 테스트에도 적용됩니다. 거부하면 소프트웨어가 제거된 상태로 유지되어야 합니다.

평범한 사실적 언어와 문장 케이스를 사용하세요. 마케팅, 근거 없는 주장, 배지 생략
다른 사람에게 도움이 되지 않는 변경 로그, 기여 및 라이센스 섹션, 구현 세부 사항
플러그인을 선택하세요. 목록에는 이미 플러그인 설치 지침이 제공되어 있습니다.

게시 유효성 검사기가 거부합니다. `paseo plugin add`, `npm install` 그리고 `npm i` 어느 곳에서나
개발 또는 설정 예시를 포함한 개요. 해당 명령에 대한 README 링크를 확인하세요.

또한 한 문장으로 된 설명을 제공하십시오. `package.json`'s `description` npm 또는 매니페스트의 경우
`description` 힘내. 검토자는 레지스트리에서 누락된 설명을 채울 수 있습니다.

### 기타 언어

목록은 영어와 중국어 간체로 표시됩니다. 영어는 필수이며 번역은 선택사항입니다.
캡처 기본값 `media` Paseo를 **설정 → 언어 → 영어**로 설정한 스크린샷. 넣어
번역된 `name`, `description`, 그리고 `media` 항목 `translations` in `paseo-plugin.json`,
언어 태그로 입력됩니다.

이전(기본값은 영어로만 해당):

```json
{
  "id": "review-tools",
  "name": "Review tools",
  "description": "Reviews changes before merge",
  "media": ["assets/screenshot-en.png"]
}
```

이후(현지화된 중국어 간체 텍스트 및 스크린샷이 포함된 영어 기본값):

```json
{
  "id": "review-tools",
  "name": "Review tools",
  "description": "Reviews changes before merge",
  "media": ["assets/screenshot-en.png"],
  "translations": {
    "zh-CN": {
      "name": "审查工具",
      "description": "在合并前审查改动",
      "media": ["assets/screenshot-zh-CN.png"]
    }
  }
}
```

각 필드는 선택 사항입니다. 영어 방문자에게는 항상 기본 필드가 표시됩니다. 다른 지역의 경우 각
필드에서는 정확한 언어 태그를 먼저 확인한 다음 기본 언어 태그, 영어 기본값을 차례로 확인합니다. 안
명시적으로 비어 있음 `media` 목록(`[]`) 대체를 중지하고 영어 기본값을 사용합니다. `media`. If
`translations.<locale>.media` 목록에는 동영상, 카드 및 링크 미리보기만 표시되며 다음의 첫 번째 이미지를 사용합니다.
기본값 `media`.

레지스트리 검사 `translations` 플러그인을 게시할 때. 키는 표준 언어 태그여야 합니다.
이외의 `en`. 각 항목 세트만 `name`, `description`, or `media`. `name` 그리고 `description`
비어 있지 않은 문자열이어야 하며 `media` 최상위 수준과 동일한 자산 경로 및 URL 규칙을 따릅니다.
`media`. Paseo 자체는 읽지 않습니다. `translations`, 따라서 실수로 인해 게시가 실패합니다.
설치.

개요를 번역하려면 옆에 있는 언어 이름으로 된 전체 사본을 게시하세요. `OVERVIEW.md`,
와 같은 `OVERVIEW.zh-CN.md`. 비계의 `files` 목록에 이미 포함되어 있음 `OVERVIEW.*.md`. 는
레지스트리 읽기 `OVERVIEW.<tag>.md` 태그가 표준 언어 태그인 경우 번역으로
2자 또는 3자 언어 코드(이외) `en`. 다음과 같은 다른 이름은 무시됩니다.
`OVERVIEW.backup.md` or `OVERVIEW.zh-cn.md`. 다음과 같은 세 글자 이름 `OVERVIEW.old.md` 다음과 같이 계산됩니다.
언어이므로 번역이 아닌 경우에는 사용하지 마십시오. 해당 언어를 사용하는 독자는
번역; 다른 사람들은 알림과 함께 영어 개요를 봅니다. 위의 개요 규칙은 다음에 적용됩니다.
번역이 있으므로 업데이트할 때 업데이트하세요. `OVERVIEW.md` 변화. 검토자는 번역을 추가하거나 수정할 수 있습니다.
레지스트리에서.

## 아이콘 및 스크린샷

테마, 패널 및 기타 시각적 플러그인 인터페이스에는 현재 플러그인을 보여주는 이미지가 하나 이상 필요합니다.
인터페이스. 샘플 데이터를 사용하고 개인 정보를 숨기세요. 캡처 기본값 `media` 영어로 된 스크린샷
**설정 → 언어 → 영어**에서 현지화된 스크린샷을 넣으세요.
`translations.<locale>.media` 에 설명된 대로 [다른 언어](#other-languages). 아이콘만으로도 가능합니다
이 요구 사항을 충족하지 않습니다. 자체 시각적 인터페이스가 없는 플러그인에는 스크린샷이 필요하지 않습니다.

로컬 이미지 선언 `paseo-plugin.json` 게시하기 전에:

```json
{
  "id": "review-tools",
  "name": "Review tools",
  "description": "Reviews changes before merge",
  "icon": "assets/icon.png",
  "media": ["assets/screenshot.png"],
  "requirements": { "paseo": ">=0.11.0" }
}
```

참조 파일을 생성하고 포함합니다. `assets/` in `package.json`'s `files` npm 목록입니다.
경로는 매니페스트를 기준으로 하며 슬래시를 사용하고 플러그인 디렉터리 내에 유지됩니다.
이러한 메타데이터 필드에는 Paseo 0.11.0 이상이 필요합니다.

| 필드   | 목록 동작                                                                                                                                                    |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`  | 선택적 표시 이름. 기본값은 인간화된 플러그인 ID입니다.                                                                                                           |
| `icon`  | 선택적 패키지 기준 PNG. 공급자 등록 아이콘은 별도의 [SVG 계약](/docs/reference/plugins#providers).                                       |
| `media` | 패키지 상대 경로 또는 공개 HTTPS URL. 이미지: PNG, JPG, JPEG, WebP 또는 GIF. 비디오: MP4 또는 WebM. 첫 번째 이미지는 카드 썸네일입니다. 영상이 이를 보완합니다. |

공개 미디어 URL에는 지원되는 파일 확장자가 필요하고 대소문자를 구분하지 않고 일치해야 하며 다음을 반환해야 합니다.
해당 이미지 또는 비디오 콘텐츠 유형이 있는 HTTP 200. SVG 및 확장자 없는 첨부
URL은 레지스트리 미디어로 허용되지 않습니다.

선언하는 대신 `media`, 제출 시 적절한 공개 이미지 URL을 제공하거나
PR을 검토하세요. 리뷰어는 새 플러그인 릴리스 없이 목록에 이를 추가할 수 있습니다.

## 펀딩 링크

작가 카드 아래에 스폰서 버튼을 표시하려면 펀딩 링크를 추가하세요. `paseo.sh/plugins` 그리고
인앱 플러그인 갤러리. 모든 링크는 HTTPS를 사용해야 합니다.

플러그인별 링크를 선언하세요. `paseo-plugin.json`:

```json
{
  "id": "review-tools",
  "funding": [
    { "url": "https://github.com/sponsors/acme" },
    { "url": "https://ko-fi.com/acme", "label": "Buy me a coffee" }
  ]
}
```

각 항목에는 필수 항목이 필요합니다. `url`, 선택 사항 `platform`및 선택 사항 `label`. 생략할 때
`platform`, 레지스트리는 인식된 URL에서 이를 추론합니다.

등록처는 다음 순서로 자금 링크를 수집하고 이를 제공하는 첫 번째 소스에서 중지합니다.

1. `listing.funding` 레지스트리 레코드에서(유지관리자 재정의)
2. `funding` in `paseo-plugin.json`.
3. `funding` in `package.json` npm 및 Git 플러그인 모두에 대해 npm의 문자열, 객체 또는 배열 형식입니다.
4. `.github/FUNDING.yml` 플러그인 저장소 또는 소유자의 `.github` GitHub의 저장소.

작성자의 GitHub 후원자 프로필은 다음을 제외하고 자동으로 추가되지 않습니다. `.github/FUNDING.yml` or a
더 높은 소스에 포함되어 있습니다. 하나의 플러그인에 대한 저장소 자금 조달 링크를 숨기려면 다음을 설정하십시오. `"funding": []` in
`paseo-plugin.json`.

인식된 플랫폼은 브랜드 아이콘과 기본 버튼 라벨로 렌더링됩니다.

| 플랫폼        | 식별자       | 예시 URL                        |
| --------------- | ---------------- | ---------------------------------- |
| GitHub 후원자 | `github`         | `https://github.com/sponsors/acme` |
| Ko-fi           | `kofi`           | `https://ko-fi.com/acme`           |
| 커피 사주세요 | `buymeacoffee`   | `https://buymeacoffee.com/acme`    |
| 오픈 컬렉티브 | `opencollective` | `https://opencollective.com/acme`  |
| 패트리온         | `patreon`        | `https://patreon.com/acme`         |
| 극지           | `polar`          | `https://polar.sh/acme`            |
| 리베라페이       | `liberapay`      | `https://liberapay.com/acme`       |
| 페이팔          | `paypal`         | `https://paypal.me/acme`           |

다른 HTTPS 자금 조달 URL은 일반 후원자 버튼으로 렌더링됩니다. 공급 `label` in `paseo-plugin.json`
사용자 정의 버튼 텍스트를 원할 때. 중복된 URL은 자동으로 제거됩니다.

## npm에 게시

### 1. 패키지 ID 설정

게시하고 인증할 수 있는 npm 범위를 사용하세요. `npm login`. 플러그인 디렉토리에서,
교체하다 `@acme` 그리고 아래 저장소를 사용자 고유의 값으로 지정하세요.

```bash
npm pkg set name=@acme/paseo-review version=1.0.0
npm pkg delete private
npm pkg set repository.type=git repository.url=git+https://github.com/acme/paseo-review.git
```

현재 레지스트리 도구에는 npm 목록 소유권을 위한 GitHub 저장소가 필요합니다.
통해 `package.json` 또는 npm 출처. 세트 `repository` 공개 소스 저장소에
고정하면 목록 소유자가 결정될 수 있습니다. 출처 자체는 선택 사항입니다. 존재하는 경우 해당 저장소
패키지 저장소와 일치해야 합니다. 아티팩트 검토에는 일치하는 소스 체크아웃이 필요하지 않습니다.

### 2. 설치된 종속성 잠금

Paseo의 호스트 라이브러리와 유형 전용 종속성을 유지합니다. `devDependencies`. 다른 런타임 추가
도서관 `dependencies`. 레지스트리 제출을 위해서는 설치된 모든 종속성 트리에 잠금이 필요합니다.
전이적 종속성을 포함하여 정확한 버전, 확인된 소스 및 무결성이 있어야 합니다.

런타임 종속성이 설치된 npm 패키지의 경우 수명 주기를 실행하지 않고 잠금을 업데이트하세요.
스크립트를 작성한 후 게시 가능한 잠금을 만듭니다.

```bash
npm install --package-lock-only --ignore-scripts
npm shrinkwrap
```

`npm shrinkwrap` 개종하다 `package-lock.json` 으로 `npm-shrinkwrap.json`. npm이 수축 포장을 게시합니다.
패키지 루트에서; 그것은 출판하지 않는다 `package-lock.json`. 저장소 전용 잠금 또는 정확한 직접 잠금
버전은 사용자가 설치한 종속성 트리를 잠그지 않습니다.

호스트 라이브러리와 개발 종속성만 사용하는 플러그인에는 런타임 잠금이 필요하지 않습니다.
준비 명령은 해당 종속성을 설치합니다. 라이브러리를 번들로 묶고 제거할 수도 있습니다.
런타임 종속성 선언. 참조 [준비 및 추가 설정](#plugins-with-a-build-step)
플러그인이 별도의 트리를 설치하는 경우.

### 3. 패키지 확인 및 게시

패키지를 확인하기 전에 필요한 파일을 생성하십시오. 연습 실행에서는 패킹 스크립트를 건너뜁니다.

```bash
npm run typecheck
npm pack --dry-run --ignore-scripts
```

파일 목록에 포함되어 있는지 확인하세요. `paseo-plugin.json`, 하나 이상의 런타임 항목, 가져온 모든 로컬
모듈, 선언한 개요 및 자산, 필요한 경우 수축 포장. 저장소 전용 가져오기 별칭
패키지 외부의 파일은 사용자에게 도달하지 않습니다. 비계에는 항목과 `client/`,
`server/` 그리고 `shared/`; 다른 자산 디렉토리를 추가하십시오. `files`.

지원하는 Node/npm 버전에서 선언된 준비 명령이 성공하는지 확인하세요.
동기화되지 않거나 호환되지 않는 잠금 파일은 여전히 설치를 차단합니다.

확인된 버전을 게시합니다.

```bash
npm publish --access public
```

테스트 데몬에서 게시된 정확한 버전을 설치하고 해당 버전을 실행합니다.

```bash
paseo plugin install npm:@acme/paseo-review@1.0.0
paseo plugin ls
```

요구하다 `running` 그럼 오류 없이 [패키지를 제출하다](#plugin-registry).

## GitHub 또는 Git을 통해 공유

공개 레지스트리의 경우 플러그인을 공개 GitHub 저장소에 푸시하세요. 매니페스트를 포함합니다.
런타임 항목, 가져온 파일 및 목록 자산. Git 태그와 커밋은 제출 시 선택 사항입니다.
개정판을 선택할 수 있는 개정판을 제공하거나 검토자가 해결합니다. `main`.

준비 과정에서 런타임 npm 종속성을 설치하는 경우 동기화된 커밋 `package-lock.json` 그리고
이 명령을 추가하세요 `paseo-plugin.json`:

```json
{
  "build": [["npm", "ci", "--omit=dev", "--ignore-scripts"]]
}
```

`npm ci` 커밋된 잠금을 사용하고 동의하지 않으면 실패합니다. `package.json`. `--omit=dev`
개발 도구는 제외되며 `--ignore-scripts` 종속성 수명 주기 스크립트를 억제합니다.
데몬의 명령 경로에는 npm이 필요합니다. 호스트 라이브러리만 사용하는 플러그인은 준비가 필요하지 않습니다.
명령. 참조 [준비](#plugins-with-a-build-step) 생성된 파일 또는 명시적인 스크립트의 경우.

사용자는 레지스트리 목록 없이 Git에서 직접 설치할 수 있습니다.

```bash
paseo plugin add git:acme/paseo-review
paseo plugin add git:acme/monorepo:plugins/review
```

사용 `--ref` 초기 설치를 위한 브랜치, 태그 또는 커밋을 선택합니다. 직접 설치
또한 데몬이 액세스할 수 있는 경우 개인 저장소 및 기타 Git 호스트를 지원합니다. 참조
[플러그인 소스](/docs/reference/plugins#plugin-sources). 레지스트리 제출은 공개를 허용합니다
GitHub 소스 및 공개 npm 패키지.

## 플러그인 레지스트리

열기 [제출 양식](https://github.com/getpaseo/plugins/issues/new?template=submit-plugin.yml).
이슈가 접수를 시작하는 제출 라벨을 수신하도록 양식을 사용하세요.

1. 플러그인 이름을 제목으로 사용하세요.
2. **소스**에 공개 npm 패키지 이름이나 페이지 또는 GitHub 저장소/폴더 URL을 입력합니다.
   특정 릴리스를 검토하려면 버전이나 Git 참조를 포함하세요. npm의 기본값은
   `latest`. 레지스트리 ID와 로컬 디렉터리는 제출 소스가 아닙니다.
3. 적합한 카테고리를 선택하세요. 문제 설명에 인터페이스 이미지 URL을 포함하세요.

봇이 리뷰 PR을 엽니다. 검토자는 실행하지 않고 아티팩트와 종속성을 검사합니다.
플러그인 코드를 작성하고 목록을 완성하고 정확한 승인된 버전 또는 커밋을 기록합니다. 출판
요구한다 [정책 검토](https://github.com/getpaseo/plugins/blob/main/REVIEW.md), 포함
자동화된 검증이 통과된 경우에도 설치 입력 및 적절한 데이터 액세스가 잠겨 있습니다.

변경 요청 시 수정된 버전/개정 또는 요청 사항을 리뷰 PR에 회신해 주세요.
이미지 URL. 검토자는 핀과 목록을 업데이트합니다. 접수 서비스 오류가 자동으로 재시도됩니다.
이미지가 누락되었거나 개요가 있어도 리뷰 PR을 열 수 있습니다.

승인 및 게시 후 사용자는 다음을 사용하여 목록을 설치합니다.

```bash
paseo plugin add owner/slug
```

npm 릴리스는 자동 업데이트 PR을 받습니다. 원하는 개정으로 Git 업데이트를 수동으로 제출하세요.
기존 레지스트리 설치에서는 승인된 핀을 사용합니다. 직접 npm/Git 설치는 자체 업데이트를 따릅니다.
규칙 [소스 참조](/docs/reference/plugins#plugin-sources).

## 빌드 단계가 있는 플러그인

Paseo는 TypeScript를 컴파일하므로 일반 플러그인에는 별도의 게시 빌드가 필요하지 않습니다.
생성된 모듈은 런타임 디렉터리에 보관하고 호스트 제공 모듈은 외부에 보관합니다.

Paseo는 패키지 획득 중에 npm 수명 주기 스크립트를 억제합니다. 명시적으로 선언된 명령
매니페스트 `build` 호출하는 스크립트를 포함하여 계속 실행됩니다. 해당 명령의 목적을 설명하십시오.
입력을 잠그고 검사할 수 있도록 유지합니다. Git 전용 종속성 설치 명령을 제거합니다.
npm이 이미 프로덕션 종속성을 설치한 경우 npm이 나타납니다.

다른 종속성 트리를 설치하는 나중에 설정에는 플러그인이 있더라도 자체적인 완전한 잠금이 필요합니다.
개발 잠금 파일이 있습니다. npm 설정의 경우 런타임 매니페스트를 제공하고 함께 잠그고 사용하십시오.
`npm ci`. Python 설정의 경우 정확한 버전과 SHA-256 해시가 포함된 요구 사항 파일을 제공하세요.
모든 전이적 패키지에 대해 다음을 사용하여 설치합니다.

```bash
python -m pip install --require-hashes -r requirements-documents.txt
```

이 명령은 고정되지 않았거나 해시되지 않은 종속성을 거부합니다. 런타임 설치에도 다음이 필요합니다.
[확인 및 공개](#your-listing-page) 위에서 설명한.

## 비공개 npm 패키지

:::example[GitHub 패키지로 비공개 패키지 게시]

GitHub 패키지에 회사 플러그인을 게시할 수 있습니다. 다음을 사용하여 위의 npm 단계를 따르세요.
조직의 범위를 변경하고 게시 명령을 다음으로 바꿉니다.

```bash
npm publish --registry=https://npm.pkg.github.com
```

[GitHub 인증 및 패키지 액세스 구성](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry)
출판하기 전에.

플러그인을 설치하려면 **Paseo를 실행하는 사용자**로 데몬 호스트에서 npm을 구성합니다.

1. 조직의 레지스트리를 다음에 추가하십시오. `~/.npmrc`:

   ``이니
   @acme:레지스트리=https://npm.pkg.github.com
   ```

2. GitHub 사용자 이름과 개인 액세스 토큰(클래식)을 비밀번호로 사용하여 로그인합니다.
   토큰이 필요합니다 `read:packages` 그리고 패키지에 접근합니다.

   ``배쉬
   npm 로그인 --scope=@acme --auth-type=legacy --registry=https://npm.pkg.github.com
   ```

3. 플러그인을 설치합니다:

   ``배쉬
   paseo 플러그인 설치 npm:@acme/paseo-review
   ```

Paseo는 설치 및 업데이트를 위해 호스트의 npm 레지스트리 설정과 자격 증명을 사용합니다.
앱에서는 소스 식별자만 입력하세요.

:::
