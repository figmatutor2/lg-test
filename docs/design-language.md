# 디자인 랭귀지

이 저장소가 구현한 디자인 시스템을 **하나의 시각 언어로** 기술한다. 색·타이포·형태·컴포넌트가 서로 어떤 관계인지, 무엇이 규칙이고 무엇이 예외인지를 읽기 위한 문서다.

세 문서의 역할이 다르다 — 겹치면 아래 표의 담당 문서가 정본이다.

| 문서                    | 판정하는 것                                                                 |
| ----------------------- | --------------------------------------------------------------------------- |
| `docs/design-tokens.md` | **값의 출처** — Figma 변수 → 코드 토큰 대응표. 어떤 hex인지, Figma에 있는지 |
| `docs/design.md`        | **반응형 규칙** — 브레이크포인트, 유동 규칙, 폭별 실측 결과                 |
| **이 문서**             | **시각 언어** — 어떤 역할에 무엇을 쓰는가, 컴포넌트가 어떤 축으로 갈리는가  |

> 이 문서의 모든 값은 `src/tokens/`와 `src/components/`에서 **읽어서** 적었다. hex는 primitive 표 한 곳에만 있고, 그 외에는 전부 토큰 이름·유틸리티 클래스로 표기한다 — 코드가 raw 값을 `src/tokens/` 한 곳에만 두는 것과 같은 규칙이다.

---

## Overview

이 시스템은 **단색 강조 + 무채색 골격**이다. 상호작용을 뜻하는 색은 LG Active Red 하나(`bg-action-primary`)뿐이고, 그 외 모든 표면은 흰색과 웜 그레이 3단계로만 구성된다. 강조색은 넓은 면적을 칠하지 않는다 — 버튼 채움, 탭 밑줄(`bg-brand-primary`), 아이콘 활성(`text-icon-active`), 에러(`text-state-error`)처럼 **폭이 좁은 신호**로만 나타난다.

깊이는 그림자로 만들지 않는다. `--shadow-sm/md/lg` 3스텝이 토큰에 정의돼 있지만 **컴포넌트에서 쓰는 곳이 한 곳도 없다**(측정: `components/`·`page/` 전체에 `shadow-sm|md|lg` 0건). 대신 (a) 배경색 전환 — 페이지 바닥 `bg-bg-warm` 위에 카드 `bg-bg-default`가 얹히고, (b) `border-hairline` 한 겹의 실선, (c) Pmax 배너의 `backdrop-blur-blind`가 깊이를 만든다.

타이포는 두 패밀리 · **두 굵기**로 끝난다. 표시용은 `LG EI Headline`, 본문·UI는 `LG EI Text`, 굵기는 400과 600뿐이다(500·700에 해당하는 토큰이 없다 — 폰트 파일에는 Bold가 있지만 어떤 토큰도 그것을 고르지 않는다). letter-spacing은 전부 0이고, 예외는 `type-benefit-label`(0.02em) 하나다.

레이아웃은 **1920 / 1600 / 1440 3단 골격**이다. 모든 밴드가 같은 2겹 구조를 쓴다 — 바깥이 배경과 거터, 안쪽이 1440 상한. 1920에서 좌우 인셋 240이 자동으로 맞아떨어지고, 좁아지면 상한 쪽이 먼저 줄어 가로 스크롤이 생기지 않는다.

**핵심 특징**

- 강조색 1개(`action-primary`) — 상호작용을 뜻하는 두 번째 색이 없다.
- 그림자 0건 — 깊이는 배경색 전환 · 헤어라인 · backdrop-blur로만.
- 텍스트 스타일은 **합성 클래스 `type-*` 15개**. `text-32 font-semibold` 같은 원자 조합은 금지.
- 굵기 2단계(400 / 600), letter-spacing 0.
- 반경 문법 4개: 컨트롤 8 · 입력 12 · 프로모션 78px 버튼 16 · 카드·모달 28 (+ `full`).
- 표면 3단: `bg-bg-warm`(페이지) → `bg-bg-default`(카드) → `bg-surface-inverse`(반전 바).
- 컴포넌트 축은 **Figma 축을 그대로** 노출한다 — 코드가 축을 발명하지 않는다.
- 모든 밴드가 `w-full px-gutter` + `mx-auto max-w-container` 2겹.

---

## Colors

### 2 레이어 구조

색은 두 층으로 갈라져 있고, 그 분리가 이 시스템에서 가장 강하게 강제되는 규칙이다.

| 레이어        | 위치                                     | 개수 | 유틸리티 노출                                                 |
| ------------- | ---------------------------------------- | ---- | ------------------------------------------------------------- |
| **primitive** | `colors.tokens.css`의 `:root` — `--lg-*` | 28   | **없음** — `@theme` 밖이라 `bg-lg-*` 클래스가 생성되지 않는다 |
| **semantic**  | 같은 파일의 `@theme` — `--color-*`       | 63   | 있음 — `bg-*` · `text-*` · `border-*` · `fill-*`              |

**컴포넌트는 semantic만 쓸 수 있다.** primitive를 `@theme` 밖에 둔 것이 그 강제다 — 컴포넌트가 팔레트의 원색을 직접 집는 경로가 물리적으로 없다.

primitive 이름은 Figma 팔레트 이름 그대로(`active-red`, `light-gray-1`)다. 그 층에서는 색상값 자체가 정체성이므로 역할 이름으로 바꾸지 않는다 — `src/tokens/README.md`에 등재된 3개 예외 중 하나다.

### primitive 팔레트

이 문서에서 hex가 나오는 유일한 표다. 값의 정본은 `docs/design-tokens.md`다.

| 계열        | primitive                                                      | 값                                                |
| ----------- | -------------------------------------------------------------- | ------------------------------------------------- |
| red         | `--lg-active-red`                                              | `#ea1917`                                         |
|             | `--lg-heritage-red`                                            | `#a50034`                                         |
|             | `--lg-bright-red`                                              | `#ff3224`                                         |
|             | `--lg-ad-red`                                                  | `#fd312e`                                         |
| gray: light | `--lg-light-gray-0` · `-1` · `-2` · `-3`                       | `#f6f6f6` `#f6f3eb` `#f0ece4` `#e6e1d6`           |
| gray: mid   | `--lg-mid-gray-1` · `-2` · `-3`                                | `#cbc8c2` `#646464` `#4a4946`                     |
| gray: dark  | `--lg-dark-gray-1` · `-2` · `-3` · `-4`                        | `#333333` `#262626` `#1a1a1a` `#111111`           |
|             | `--lg-toast-gray` · `--lg-near-black`                          | `#303030` `#141414`                               |
| 무채 극단   | `--lg-black` · `--lg-white`                                    | `#000000` `#ffffff`                               |
| 반투명      | `--lg-white-60` · `--lg-black-50`                              | `#ffffff99` `#00000080`                           |
| 로고        | `--lg-logo-gray`                                               | `#6b6b6b`                                         |
| accent      | `--lg-green-1` · `-2` · `--lg-yellow-1` · `-2` · `--lg-teal-1` | `#287d00` `#316d15` `#f7b500` `#eeb404` `#006a63` |
| 캠페인      | `--lg-campaign-pink`                                           | `#fff2f2`                                         |

**light gray 3단계가 이 팔레트의 성격을 정한다.** `light-gray-1`(`#f6f3eb`)과 `-2`(`#f0ece4`)는 순수 회색이 아니라 노란기가 도는 웜 그레이다. 페이지 바닥이 이 색이라서 시스템 전체가 차갑지 않게 읽힌다 — 흰 카드가 그 위에 놓일 때 대비가 생기는 근거이기도 하다.

**반투명 primitive 2개는 `opacity` 유틸리티의 대체가 아니다.** `opacity`는 박스 안의 모든 것을 함께 흐리고, 이 둘은 **채움만** 흐린다. 각각 정확히 한 곳에서만 쓰인다 — `white-60`은 Pmax 블러 판, `black-50`은 모달 딤.

### semantic — 그룹별

semantic 이름의 접두어는 **Figma 그룹 이름 그대로**다. 비슷한 그룹으로 줄여 쓰지 않는다 — `bg-bg-*`의 접두어 중복이 어색해도 그것이 1:1 대응의 대가다.

**표면 (`bg/*` 5 · `background/*` 1 · `surface/*` 8)**

| 토큰                                            | 역할                                     | 쓰이는 곳                                             |
| ----------------------------------------------- | ---------------------------------------- | ----------------------------------------------------- |
| `bg-bg-warm`                                    | **페이지 바닥.** 이 시스템의 기본 캔버스 | 페이지 루트 · `HeaderGNB` · `FuntionalTab` · `Footer` |
| `bg-bg-default`                                 | **카드·입력의 흰 채움**                  | `BenefitCard` · `Input`                               |
| `bg-bg-subtle`                                  | 한 단 낮은 흰 계열                       | 비활성 입력 배경                                      |
| `bg-bg-light`                                   | 가장 밝은 회색                           | `ButtonSocial` · `Modal` 카드                         |
| `bg-bg-elevated`                                | 떠 있는 표면                             | (사용처 없음)                                         |
| `bg-background-lv1`                             | Pmax 캔버스 바닥                         | `PmaxBanner`                                          |
| `bg-surface-inverse`                            | **반전 바** — 어두운 띠                  | `HeaderNotification`                                  |
| `bg-surface-card`                               | 카드 채움                                | (사용처 없음 — `bg-bg-default`가 그 자리를 쓴다)      |
| `bg-surface-toast-error` / `-warning` / `-info` | 토스트 3종                               | (컴포넌트 미구현)                                     |
| `bg-surface-blur-blind`                         | 사진 위 반투명 흰 판                     | `PmaxBanner` (`backdrop-blur-blind`와 쌍)             |
| `bg-surface-dim`                                | 모달 딤                                  | `Modal`                                               |

> `bg/*`와 `background/*`는 **두 개의 다른 그룹**이다. 오타가 아니다 — Figma 색상 문서 프레임이 `bg/*` 5개를 발행하고 `background/LV1`은 Pmax 캔버스에서만 나타난다. `--color-bg-lv1`로 줄이면 존재하지 않는 변수를 주장하게 된다.

**텍스트 (`text/*` 11 · `banner/*` 1)**

| 토큰                                | 역할                                                                                                                                                                                                    |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `text-text-primary`                 | 제목·기본 본문 (검정)                                                                                                                                                                                   |
| `text-text-secondary`               | 설명·부가 본문 (`dark-gray-1`)                                                                                                                                                                          |
| `text-text-tertiary`                | 3순위                                                                                                                                                                                                   |
| `text-text-disabled`                | 비활성                                                                                                                                                                                                  |
| `text-text-inverse`                 | 어두운 표면 위 글자                                                                                                                                                                                     |
| `text-text-brand`                   | 브랜드 강조 텍스트                                                                                                                                                                                      |
| `text-text-disclaimer` / `-inverse` | 고지문 (사진 위 · 반전)                                                                                                                                                                                 |
| `text-text-on-toast-*`              | 토스트 3종의 글자색                                                                                                                                                                                     |
| `text-banner-label`                 | **배너 eyebrow 전용** — `text/*`가 아니라 `banner/*` 그룹. Figma가 `MainContentTitle`의 eyebrow에 바인딩해 두었으나 **코드에서 쓰는 곳이 없다**(현재 그 자리는 부모의 `text-text-primary`를 상속받는다) |

**액션 (`action/*` 7)** — 상호작용의 색이 전부 여기 있다.

| 토큰                      | 값의 출처    | 쓰임                                |
| ------------------------- | ------------ | ----------------------------------- |
| `action-primary`          | `active-red` | **primary 버튼 채움 · 체크박스 On** |
| `action-promo`            | `ad-red`     | 프로모션 버튼 red                   |
| `action-primary-label`    | `white`      | primary 버튼 라벨, hover 시 배경    |
| `action-secondary`        | `white`      | secondary 버튼 hover 배경           |
| `action-secondary-label`  | `black`      | 프로모션 버튼 black의 채움          |
| `action-secondary-border` | `mid-gray-2` | secondary 테두리                    |
| `action-disabled`         | `mid-gray-1` | 비활성 채움                         |

> `action-primary-label`과 `action-secondary`는 값이 같지만(둘 다 흰색) **합치지 않는다.** 역할이 다르고 한쪽만 움직일 수 있다.

**나머지 그룹**

| 그룹           | 토큰                                                                        | 비고                                                                                                     |
| -------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `border/*` (6) | `border-default` · `-strong` · `-focus` · `-inverse` · `-focus-inverse`     | `-focus-inverse`는 코드 전용 — 어두운 바에서 검정 포커스 링이 1.66:1로 WCAG 3:1에 미달해서 흰색으로 등재 |
| `brand/*` (4)  | `brand-primary` · `brand-logo` · `brand-logo-inverse` · `brand-secondary`   | 로고 아트워크 색                                                                                         |
| 서드파티 (5)   | `brand-google-red                                                           | yellow                                                                                                   | green | blue`·`brand-facebook` | **팔레트가 아니다.** 벤더 로고의 고정 색이며 `.tsx`가 raw hex를 가질 수 없어 등재된 것뿐. 다른 곳에 재사용 금지 |
| `state/*` (6)  | `state-success`(+`-on-warm`) · `-warning` · `-error`(+`-on-warm`) · `-info` | `-on-warm`은 `bg-bg-warm` 위 대비 보정 쌍                                                                |
| `icon/*` (4)   | `icon-default` · `-white` · `-active` · `-muted`                            |                                                                                                          |
| `flag/*` (2)   | `flag-general` · `flag-promotion`                                           |                                                                                                          |
| `review/*` (1) | `review-star`                                                               |                                                                                                          |
| `shadow/*` (2) | `shadow-disclaimer` · `-inverse`                                            | 색만 — Figma가 효과 변수를 발행하지 않는다                                                               |

### 그라디언트

그라디언트는 색이 아니므로 `--color-*`에 들어갈 수 없다(`text-gradient-badge` 같은 무의미한 클래스가 생성된다). `@utility` 2개로 노출된다.

| 유틸리티               | 구성                                                     |
| ---------------------- | -------------------------------------------------------- |
| `bg-gradient-badge`    | `bright-red` → `active-red`(50%) → `heritage-red`, 좌→우 |
| `bg-gradient-campaign` | `white` → `white`(30%) → `campaign-pink`, 위→아래        |

`bg-gradient-campaign`의 **30% 스톱이 이 배경의 특징**이다. 생략하고 0→100%로 두면 화면 위쪽 절반까지 분홍기가 돌아 시안과 달라진다.

두 유틸리티 모두 **현재 컴포넌트 사용처가 없다** — 뱃지와 캠페인 Sign in 화면이 아직 구현되지 않았다. `bg-gradient-badge`의 스톱은 primitive를 `var()`로 참조하므로 `--lg-active-red`를 고치면 중간 스톱이 함께 움직인다(Figma 색 스타일 쪽은 변수 바인딩을 지원하지 않아 그렇지 않다).

---

## Typography

### 패밀리

| 토큰              | 값                             | 담당                                       |
| ----------------- | ------------------------------ | ------------------------------------------ |
| `--font-headline` | `LG EI Headline` + 시스템 폴백 | **표시용** — `type-title-*` 4개만          |
| `--font-text`     | `LG EI Text` + 시스템 폴백     | 본문·UI — 그 외 전부. `body`의 기본 패밀리 |

두 패밀리 모두 `src/index.css`의 `@font-face`로 self-host된다. **폰트 파일은 저장소에 없다**(`.gitignore` 제외 — 라이선스 서체, 공개 저장소). 파일을 놓기 전에는 폴백 체인으로 렌더되며 메트릭이 Figma와 다르다.

파일명 대소문자가 두 패밀리에서 다르다 — Headline은 `-Semibold`, Text는 `-SemiBold`. Figma도 같은 식으로 불일치한다(`style: Semibold` vs `SemiBold`). 한쪽을 "정규화"하면 그 face가 404로 조용히 로드되지 않는다.

### 텍스트 스타일 — `type-*` 15개

**크기·굵기를 개별 지정하지 않는다.** `text-32 font-semibold`처럼 조합하면 Figma 텍스트 스타일에서 조용히 어긋난다. `--text-*` · `--font-weight-*` · `--leading-*` 원자 토큰은 아래 클래스를 **정의하기 위한 재료**이며 호출부가 직접 쓰는 것이 아니다.

| 클래스                        | 패밀리   | 크기 / 행간        | 굵기 | 쓰이는 곳 (사용 횟수)                |
| ----------------------------- | -------- | ------------------ | ---- | ------------------------------------ |
| `type-title-xlarge`           | Headline | 80 / 80            | 600  | (0 — 사용처 없음)                    |
| `type-title-large`            | Headline | 60 / 60            | 600  | Pmax 헤드라인 (5)                    |
| `type-title-medium`           | Headline | 56 / 60            | 600  | 배너·섹션 제목의 lg 단계 (12)        |
| `type-title-small`            | Headline | 32 / 36            | 600  | 같은 제목의 lg 미만 단계 (3)         |
| `type-subtitle-large`         | Text     | 36 / 42            | 400  | Pmax eyebrow·subcopy, 모달 제목 (22) |
| `type-subtitle-medium`        | Text     | 24 / 28            | 400  | 카드 제목, 설명문 (14)               |
| `type-subtitle-medium-strong` | Text     | 24 / 28            | 600  | 텍스트 버튼 라벨의 lg 단계 (7)       |
| `type-body-default`           | Text     | 16 / 20            | 400  | **기본 본문** (36 — 최다)            |
| `type-body-default-strong`    | Text     | 16 / 20            | 600  | 버튼 라벨 (16)                       |
| `type-body-small`             | Text     | 14 / 16            | 400  | 고지문, 검증 메시지 (21)             |
| `type-cta-medium`             | Text     | 16 / 16            | 600  | 탭 항목 라벨 (3)                     |
| `type-cta-large`              | Text     | 30 / 30            | 400  | 프로모션 버튼 라벨 (7)               |
| `type-nav-menu`               | Text     | 20 / 24            | 400  | 내비게이션·푸터 제목 (20)            |
| `type-badge-small`            | Text     | 12 / 14            | 400  | 뱃지 (2)                             |
| `type-benefit-label`          | Text     | 19 / **1.14 비율** | 600  | Pmax 혜택 라벨 (5)                   |

### 원칙

- **굵기는 400과 600, 두 단계뿐이다.** 폰트 파일에 Bold(700)가 있지만 그것을 고르는 토큰이 없다 — 굵기 단계를 늘리는 것은 Figma가 하지 않은 토큰 레이어의 결정이다.
- **letter-spacing은 전부 0.** 예외는 `type-benefit-label`(0.02em) 하나이며 Figma 원본이 그렇다.
- **행간은 대부분 절대 px다** — `--leading-14`부터 `--leading-80`까지. 비율 행간은 `--leading-benefit-label`(1.14) 하나뿐이고, 그래서 `--leading-*` 네임스페이스에 숫자 이름을 붙일 수 없어 역할 이름을 받았다.
- **표시용 크기는 `lg`(1024)에서 한 단계 내리고, 본문 스케일은 어느 폭에서도 고정한다.** 제목은 `type-title-small lg:type-title-medium`으로 쌍을 이룬다. 상세 근거는 `docs/design.md` §4.
- **본문 16, 행간 20**이 이 시스템의 읽기 속도를 정한다(`type-body-default`가 전체 사용 1위).

---

## Layout

### 스페이싱

**베이스는 4다.** Figma가 발행한 스텝 10개(`4 8 12 16 20 24 32 40 48 64`)가 스케일의 정본이고, 여기에 프레임에서 잰 실측 스텝이 더해져 있다(`18 30 33 36 38 42 44 46 50 56 76 78 80 82 88 96 140 144 180 200 450 660 860`).

이름은 **숫자 그대로** 쓴다 — Figma가 `spacing/16`을 정본으로 쓰므로 `--spacing-md`로 개명하면 코드가 Figma에 없는 매핑을 발명하게 된다(`src/tokens/README.md`의 등재된 예외).

실측 스텝을 등재하는 이유가 하나 더 있다: **Tailwind v4는 이름 없는 숫자를 `n × 0.25rem`으로 조용히 계산한다.** `h-78`은 토큰이 없으면 19.5rem으로 렌더되고 빌드·타입체크·hook 어느 것도 잡지 못한다.

스케일 위의 값이 아닌 것은 역할 이름을 받는다.

| 토큰                      | 값                  | 왜 숫자 이름이 아닌가                                                                          |
| ------------------------- | ------------------- | ---------------------------------------------------------------------------------------------- |
| `--spacing-hairline`      | `1px`               | `--spacing-1`은 Tailwind 내장 `h-1`(0.25rem)을 덮어쓴다. 헤어라인은 rem 스케일에 속하지 않는다 |
| `--spacing-underline`     | `2px`               | 같은 이유                                                                                      |
| `--spacing-benefit-label` | `0.8542rem`         | 소수 — 정수 스케일 위의 값이 아니다                                                            |
| `--spacing-gutter`        | `var(--spacing-24)` | Figma가 `layout/gutter`로 발행한 역할. 값을 다시 적지 않고 스텝을 참조해 어긋날 수 없게 한다   |

### 페이지 골격

| 토큰                       | 값       | 역할                                                      |
| -------------------------- | -------- | --------------------------------------------------------- |
| `--container-viewport`     | 1920     | 전체 뷰포트                                               |
| `--container-banner`       | 1600     | 배너 영역 최대                                            |
| `--container-container`    | **1440** | **콘텐츠 컨테이너 최대** — 실제로 모든 밴드가 이것을 쓴다 |
| `--container-banner-copy`  | 542      | 배너 카피 열                                              |
| `--container-filter-width` | 240      | 필터 패널                                                 |
| `--spacing-viewport-inset` | 240      | 뷰포트 좌우 여백                                          |
| `--spacing-banner-inset`   | 160      | 배너 좌우 여백                                            |
| `--spacing-banner-padding` | 80       | 배너 내부 패딩                                            |
| `--spacing-banner-min`     | 320      | 배너 높이 하한 (**계산치** — Figma 대응 없음)             |

너비는 `--container-*`, 여백은 `--spacing-*` — 네임스페이스를 **토큰이 무엇인지**로 갈랐다. 너비 토큰은 `max-w-*`가 되므로 padding으로 오인될 수 없다. Tailwind v4에 `--layout-*` 네임스페이스가 없어 Figma 그룹 이름을 접두어로 쓸 수 없었고, 대신 각 줄의 주석에 Figma 이름을 남겼다.

### 밴드 — 2겹 구조

배경이 화면 전체를 덮고 콘텐츠는 가운데 1440에 머무는 밴드는 **항상 2겹**이다.

```jsx
<div className="w-full px-gutter">                  {/* 바깥: 배경 · 좌우 거터 */}
  <div className="mx-auto w-full max-w-container">  {/* 안쪽: 콘텐츠 상한 1440 */}
```

1920에서 `(1920 − 48 − 1440) / 2 + 24 = 240`이 되어 Figma의 `layout/viewport-inset`과 일치하고, 좁아지면 상한 쪽이 먼저 줄어 가로 스크롤이 생기지 않는다.

인셋 240을 `px-viewport-inset`으로 직접 주면 안 된다 — 어떤 폭에서도 고정이라 좁은 폭에서 콘텐츠가 눌리거나 넘친다.

적용: `HeaderGNB` · `HeaderNotification` · `Footer` · `FuntionalTab` · `ComponentTitle` · `HeroBanner` · `PDPComponent`

### 그리드

- 콘텐츠 그리드는 `gap-24`(= `gap-gutter`), 3열이 기본이다: `grid-cols-1 md:grid-cols-2 xl:grid-cols-3`.
- 푸터는 `flex-wrap` + 열 하한 `min-w-180`.
- 탭 목록은 칸 하한 `min-w-140` + `overflow-x-auto`.

---

## Elevation & Depth

| 단계              | 처리                                                   | 쓰이는 곳                                                                   |
| ----------------- | ------------------------------------------------------ | --------------------------------------------------------------------------- |
| 평면              | 그림자·테두리 없음                                     | 밴드, 페이지 섹션, 배너                                                     |
| **헤어라인**      | `border-hairline` + `border-border-*`                  | 버튼 · 입력 · 체크박스 · 모달 · 카드 경계, 밴드 구분선(`border-b-hairline`) |
| **표면 전환**     | `bg-bg-warm` ↔ `bg-bg-default`                         | 웜 그레이 바닥 위 흰 카드 — 이 시스템의 주된 깊이                           |
| **반전**          | `bg-surface-inverse` + `text-text-inverse`             | `HeaderNotification`                                                        |
| **딤**            | `bg-surface-dim` (`black-50`)                          | `Modal` 뒤 화면                                                             |
| **backdrop blur** | `bg-surface-blur-blind` + `backdrop-blur-blind` (75px) | `PmaxBanner` — 사진 위에서 글자가 읽히게 하는 판                            |
| **텍스트 글로우** | `text-shadow-disclaimer-glow`                          | `PmaxLayout` 고지문 — 사진 위 가독 확보                                     |

### 그림자 철학

**box-shadow는 쓰지 않는다.** `--shadow-sm/md/lg`가 정의돼 있으나 Figma 추출 이전부터 있던 값이고 **컴포넌트 사용처가 0건**이다. Figma는 이 파일에서 그림자 효과 변수를 발행하지 않으며, 발행하는 것은 그림자 **색**(`shadow/disclaimer`)뿐이다.

즉 이 시스템에서 요소가 "떠 보이는" 방법은 **배경색을 바꾸는 것**이다. 강조가 필요하면 그림자를 얹기 전에 표면을 바꾼다.

두 효과 토큰은 한 쌍이다. `--blur-blind`(75px)와 `--color-surface-blur-blind`는 **같은 판의 두 속성**이며 어느 하나만으로는 효과가 그려지지 않는다. Figma의 반경은 150이고 CSS는 75인데, 이 절반은 코드가 발명한 환산이 아니라 Figma 자신이 `backdrop-blur-[75px]`로 내보내는 값이다.

`--text-shadow-disclaimer-glow`의 이름에서 `-glow`는 장식이 아니다. Tailwind가 `text-<이름>`을 `--text-shadow-*`와 `--color-*` **양쪽**에 대해 해석하므로 `--text-shadow-disclaimer`는 기존 `--color-shadow-disclaimer`와 충돌해 **글자색까지 흰색으로** 바꾼다. 이 충돌은 hook · `verify:tokens` · typecheck 어느 것도 잡지 못한다 — 생성된 CSS가 유효하기 때문이다.

---

## Shapes

### 반경 스케일

| 토큰               | 값                 | 쓰이는 곳                                                                                      |
| ------------------ | ------------------ | ---------------------------------------------------------------------------------------------- |
| `rounded-4`        | 4                  | 사각 체크박스                                                                                  |
| `rounded-6`        | 6                  | (사용처 없음)                                                                                  |
| `rounded-8`        | 8                  | **`Button`** — 모든 사이즈 공통                                                                |
| `rounded-12`       | 12                 | **`Input`** — 두 사이즈 공통                                                                   |
| `rounded-16`       | 16                 | **`ButtonPromotion`** (h-78 대형 버튼)                                                         |
| `rounded-28`       | 28                 | **카드·모달·이미지** — `BenefitCard` · `Modal` · `PDPItemImage` · `ButtonSocial`(size-56 원형) |
| `rounded-banner-l` | `var(--radius-28)` | 배너 코너 (Figma `radius/banner-l`. 값이 28과 같아 스텝을 참조)                                |
| `rounded-full`     | 9999px             | 원형 체크박스                                                                                  |

**반경이 컴포넌트 종류를 말한다.** 8은 컨트롤, 12는 입력, 16은 대형 프로모션 버튼, 28은 카드·이미지·모달. 이 문법을 섞지 않는다 — `rounded-16`인 카드나 `rounded-28`인 일반 버튼은 이 시스템에 없다.

`--radius-16`은 Figma `radius/*` 변수가 아니다. `Button/Promotion` 세트가 반경 변수를 바인딩하지 않고 실측값이 Figma 스텝 12와 28 사이에 떨어져서 등재됐다. `rounded-*`에는 Tailwind 내장 숫자 폴백이 없어 이 토큰 전에는 `rounded-16`이 **CSS를 아예 생성하지 않았다**.

### 이미지 비율

| 컴포넌트       | 비율            | 반경                 |
| -------------- | --------------- | -------------------- |
| `BannerImage`  | `aspect-8/3`    | 없음 (full-bleed)    |
| `PDPItemImage` | `aspect-4/3`    | `rounded-28`         |
| `PmaxImage`    | `aspect-square` | 없음 (캔버스가 자름) |

이미지는 항상 `relative overflow-clip` 래퍼 + `absolute inset-0 size-full object-cover` 구조다 — 비율을 래퍼가 정하고 사진은 그 안을 채운다.

---

## Components

37개 구현체가 있고 전부 `*.stories.tsx`를 갖는다(`npm run verify:process` 기준). **variant 축은 전부 Figma 축을 그대로 노출한 것**이고, 코드가 축을 발명한 곳은 없다.

### 내비게이션

**`Navigation`** — `HeaderNotification` + `HeaderGNB`(variant=default)를 세로로 쌓은 조합 컴포넌트. 시각 override 없이 동작(핸들러)만 통과시킨다. 내부 state를 갖지 않는다.

**`HeaderGNB`** — 축: `variant` = `default` | `secondary`.

- `default` — `h-80` 고정, `border-b-hairline border-border-strong`, `bg-bg-warm`, `px-gutter`. 안쪽에 `mx-auto max-w-container`로 로고 · `CategoryMenu` · `RightMenu`.
- `secondary` — 구분선 없음, 세로 쌓기. `CategoryMenu`도 `RightMenu`도 렌더하지 않는다(Sign In 화면용).

**`HeaderNotification`** — `bg-surface-inverse` 위 `text-text-inverse`, `px-gutter py-20`. 좌우 컨트롤 3개(prev · next · close)는 `size-16`, 아이콘 색 `text-icon-white`. 포커스 링만 예외적으로 `border-focus-inverse` — 검정 링이 이 표면에서 WCAG 3:1에 미달하기 때문이다.

**`CategoryMenu`** — 축: `layout` = `fillWidth` | `leftMenu`. 항목 간격 `gap-40`. `leftMenu`는 `overflow-x-auto`로 좁은 폭을 흡수한다.

**`RightMenu`** — 유틸 버튼 4개(business · search · guest · bag). `lg` 미만에서 텍스트 링크 묶음이 숨고 아이콘만 남는다.

**`Tab`** — 축: `state` = `default` | `active`. `type-nav-menu` 라벨 + 아래 밑줄 `h-underline w-full bg-brand-primary`. active는 `opacity-100`, default는 투명 — **밑줄 자리를 항상 차지하므로** 상태가 바뀌어도 높이가 흔들리지 않는다.

**`FuntionalTab` / `FuntionalTabItem`** — 축: `state` = `default` | `active`. 목록은 `bg-bg-warm`, `border-b-hairline`, `px-gutter py-24`, 좌우 페이지 화살표 `size-48`. 칸은 `min-w-140 flex-1`, active는 아이콘만 `text-icon-active`로 뒤집힌다.

### 버튼

**`Button`** — Figma `Button/Web`의 정본. 축 3개: `variant`(`primary`|`secondary`) × `size`(`sm`|`md`|`lg`) × `state`(`enabled`|`hover`).

| 요소                | 값                                                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------------- |
| 공통                | `type-body-default-strong` · `rounded-8` · `border-hairline` · `px-20` · `min-w-80` · `gap-4`           |
| `size`              | `sm` `h-44 py-12` · `md` `h-48 py-12` · `lg` `h-64 py-20` — **높이와 상하 padding만** 갈린다            |
| `primary` enabled   | `bg-action-primary` + `text-text-inverse`, 테두리 투명                                                  |
| `primary` hover     | `bg-action-primary-label` + `text-text-primary` + `border-border-strong` — **채움이 흰색으로 뒤집힌다** |
| `secondary` enabled | `bg-action-primary-label` + `text-text-primary` + `border-border-focus`                                 |
| `secondary` hover   | `bg-action-secondary` + `text-text-secondary` + `border-border-strong`                                  |
| disabled            | 네이티브 `disabled` 속성이 담당. primary는 `opacity-30`까지                                             |
| `trailingIcon`      | 기본 `true` — 12박스 chevron, 색은 `currentColor`                                                       |

`state` prop이 있는 이유: 상위 컴포넌트가 Figma의 hover 인스턴스를 **정적으로 배치한 자리**(`MainContentTitle` · `ComponentTitle`)를 위한 값이다. `state="hover"`는 마우스를 올려도 더 변하지 않는다.

**`ButtonPromotion`** — 축: `color` = `red` | `black` | `white`. `type-cta-large` · `rounded-16` · `h-78 px-36 py-20` — 이 시스템에서 가장 큰 버튼이다. 크기·padding·반경·타이포는 3색이 같고 **배경과 라벨 색만** 갈린다. `white`의 라벨은 Figma가 `text/primary`가 아니라 `border/focus`를 바인딩해 둔 그대로다.

**`ButtonSocial`** — 축: `variant` = `apple` | `google` | `facebook`. `size-56 rounded-28`(원형) · `bg-bg-light` · `border-hairline border-bg-subtle`. 아이콘만 있는 버튼이라 `aria-label`이 유일한 접근 가능한 이름이다.

**`ButtonText`** — 축 없음. 라벨 + `arrowRight` 아이콘의 세로 묶음, hover에서 `h-hairline bg-border-focus` 밑줄이 나타난다. 밑줄이 `hidden`이라 flex gap도 함께 사라져 default 높이가 Figma 원본과 같게 유지된다. 라벨은 `type-body-default-strong lg:type-subtitle-medium-strong`, 아이콘은 `size-16 lg:size-18` — **아이콘이 라벨을 따라간다.**

### 입력

**`Input`** — 축: `size`(`md`|`lg`) × `state`(`default`|`selected`|`disabled`|`error`|`success`).

| 요소                  | 값                                                                                                    |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| 공통                  | `type-body-default` · `rounded-12` · `border-hairline` · `px-12` · `w-full`                           |
| `size`                | `md` `h-44` · `lg` `h-48` — **높이만** 갈린다                                                         |
| `default` / `success` | `bg-bg-default` + `border-border-strong` — **테두리가 같다**(Figma 원본 그대로)                       |
| `selected`            | `border-border-focus` (검정)                                                                          |
| `disabled`            | `bg-bg-subtle` + `border-border-default` + `text-text-disabled`                                       |
| `error`               | `border-state-error`                                                                                  |
| 검증 메시지           | `error`·`success`에서만 렌더. `type-body-small px-12`, 색은 `text-state-error` / `text-state-success` |

메시지는 시각뿐 아니라 접근성 트리에도 있다 — 렌더될 때만 `aria-describedby`가 걸리고, `error`에서 `aria-invalid`가 붙는다.

**`CheckBox`** — 축: `shape`(`square`|`round`) × `size`(`large`|`small`). `large` `size-20` · `small` `size-16`, `square` `rounded-4` · `round` `rounded-full`. On 상태는 `bg-action-primary` + 테두리 제거, disabled는 채움과 같은 색 테두리. **Round × Small은 Figma에 없는 조합**이라 Square Small의 체크마크 지오메트리를 그대로 쓴다 — 없는 값을 추정해 그리지 않았다.

**`CheckBoxSet`** — `CheckBox` + 라벨. `size`를 노출하지 않는다.

**`FormSignIn`** — 입력·체크박스·버튼·소셜 버튼의 조합. **폭을 갖지 않고 호출부가 정한다**(`className="w-450"`).

### 카드 · 섹션

**`BenefitCard`** — `bg-bg-default` · `rounded-28` · `p-32` · `gap-32`. 좌측 텍스트(`type-subtitle-medium lg:type-subtitle-large` 제목 + `type-body-default text-text-secondary` 설명) + 우측 `size-64` 아이콘. `headingLevel` prop으로 heading 레벨을 호출부가 정한다.

**`PDPItem`** — 이미지(`PDPItemImage`, `aspect-4/3 rounded-28`) + 텍스트 묶음, `gap-20`.

**`PDPComponent`** — 축: `variant` = `keyBenefitSummary` | `keyBenefitPoint`. `ComponentTitle` 머리 + 3열 그리드(`grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-24`). 두 variant는 **머리의 종류와 바깥 여백**이 다르다. 항목 배열의 스키마를 발명하지 않고 `children`으로 받는다 — Figma가 배열 속성을 갖고 있지 않기 때문이다.

**`Modal`** — 딤(`bg-surface-dim`, `fixed inset-0 z-50`) + 카드(`rounded-28 border-hairline border-border-strong bg-bg-light p-40`). 제목은 `type-subtitle-large`, 하단 액션은 `gap-8 pt-24`.

### 제목

세 컴포넌트가 같은 `headingLevel` 규격(1–6, 기본 2)을 쓴다 — 컴포넌트마다 다른 규칙을 외우지 않게 하기 위한 것이다.

**`MainContentTitle`** — 배너 카피 스택. `max-w-banner-copy`(542) · `gap-24`. eyebrow(`type-nav-menu`) → 제목(`type-title-small lg:type-title-medium`) → subcopy(`type-body-default`) → CTA.

**`ComponentTitle`** — 축: `case` = `link` | `button` | `tab`. `border-b-hairline border-border-default py-24` + `mx-auto max-w-container`. `md`(768)에서 세로 → 가로로 축이 바뀐다. 액션 영역과 제목 타이포·폭 규칙이 case로 갈린다.

**`BodyText`** — 축: `layout` = `left` | `center`. `gap-24`, 제목 `type-subtitle-medium lg:type-subtitle-large`, 본문 `type-body-default text-text-secondary`.

### 배너

**`BannerImage`** — `aspect-8/3` full-bleed. 반경 없음.

**`HeroBanner`** — 이미지가 높이를 정하고 카피가 그 위에 `absolute`로 얹힌다. `min-h-banner-min`(320)이 하한이고, 카피는 `pt-32 pb-20 lg:pt-banner-padding`. 고지문은 `type-body-small max-w-banner-copy`.

**`PmaxLayout`** — 1200 정사각 캔버스. 위 묶음(로고 + 카피 + `ButtonPromotion`)과 아래 묶음(`BenefitRow` + 고지문)을 `justify-between`이 나눈다. 카피는 `px-200 gap-36`, 정렬은 가운데.

**`PmaxBanner`** — `PmaxLayout`의 사진 버전. 사진 두 장이 겹친다 — 뒤 사진 + `bg-surface-blur-blind backdrop-blur-blind` 판 + 물결로 잘린 앞 사진(`clipPath`). 글자가 사진 위에서 읽히는 것은 그 판 덕분이다. 뒤 사진은 같은 사진의 흐린 사본이라 대체 텍스트를 갖지 않는다.

**`BenefitRow`** — 축: `tone` = `white` | `black`. 아이콘 `size-82` + `type-benefit-label`, 항목 간 `gap-24`, 아이콘–라벨 간 `gap-benefit-label`.

### 푸터

**`Footer`** — `bg-bg-warm` · `border-t-hairline border-border-strong` · `px-gutter py-40`. 열은 `flex-wrap` + `min-w-180 flex-1`, 열 제목 `type-nav-menu text-text-primary`, 링크 `type-body-default text-text-secondary`. 새 창으로 열리는 링크는 접근 가능한 이름에 `(opens in a new window)`가 붙는다.

### 아이콘 · 로고

| 컴포넌트          | 세트                                                                    | 프레임 |
| ----------------- | ----------------------------------------------------------------------- | ------ |
| `IconUI`          | arrowLeft · arrowRight · bag · Search · Arrow · Crossup · guest · close | 24     |
| `IconSocial`      | apple · google · facebook                                               | 18     |
| `IconPLP`         | 카테고리 글리프                                                         | —      |
| `IconBenefit`     | line / solid 두 세트                                                    | —      |
| `LogoLG`          | 축: `variant` = `color` \| `white` \| `black`                           | —      |
| `LogoLGSignature` | 축 없음                                                                 | —      |

viewBox 좌표 · stroke-width 같은 **단위 없는 수치는 토큰 대상이 아니다.** 아이콘 크기는 래퍼가 들고 아이콘에는 `size-full`을 넘긴다 — 아이콘 자신의 `size-*` 클래스와 호출부의 클래스가 겹치면 생성 순서에 따라 조용히 큰 쪽이 이긴다.

---

## Do's and Don'ts

### Do

- 상호작용에는 `action-*` 그룹을 쓴다. "누를 수 있음"을 뜻하는 색은 `bg-action-primary` 하나다.
- 텍스트는 **`type-*` 클래스 하나로** 지정한다 — `type-body-default` ⭕
- 표시용 제목은 `type-title-small lg:type-title-medium`처럼 **쌍으로** 쓴다. 본문 스케일은 고정한다.
- 밴드는 `w-full px-gutter` + `mx-auto max-w-container` **2겹**으로 만든다.
- 반경은 종류에 따라 고른다: 컨트롤 8 · 입력 12 · 대형 프로모션 16 · 카드·이미지·모달 28.
- 깊이가 필요하면 **배경색을 바꾼다** — `bg-bg-warm` 위에 `bg-bg-default`.
- 경계는 `border-hairline` + `border-border-*` 한 겹으로 그린다.
- 고정 폭은 `max-w-*`로 준다. 디자인 실측값은 상한이지 고정폭이 아니다.
- 압축 지점을 한 곳에 몰아준다 — 한 행의 모든 요소가 `shrink-0`이면 어느 폭에서든 잘린다. 줄어들 곳에 `min-w-0`을 준다.
- 토큰에 없는 값이 필요하면 `src/tokens/`에 추가한 뒤 참조한다. 그것이 유일한 경로다.

### Don't

- **두 번째 강조색을 만들지 않는다.** 상호작용 신호는 `action-primary` 하나다.
- **`box-shadow`를 쓰지 않는다.** `shadow-sm/md/lg`는 정의만 있고 사용처가 0건이며, Figma가 그림자 효과 변수를 발행하지 않는다.
- **`text-32 font-semibold`처럼 원자 토큰을 조합하지 않는다.** Figma 텍스트 스타일에서 조용히 어긋난다.
- **primitive(`--lg-*`)를 참조하지 않는다.** semantic(`--color-*`)만 쓴다. `@theme` 밖에 있어 유틸리티조차 생성되지 않는다.
- **서드파티 브랜드 색(`brand-google-*` · `brand-facebook`)을 UI 강조로 재사용하지 않는다.** 벤더 로고 전용이며, LG가 값을 통제하지 못하는 색이다.
- **`bg-*`를 `background-*`로, 또는 그 반대로 줄여 쓰지 않는다.** 두 개의 다른 Figma 그룹이다.
- 굵기 500·700을 쓰지 않는다 — 그 단계를 고르는 토큰이 없다.
- 인셋 240을 `px-viewport-inset`으로 직접 주지 않는다. 좁은 폭에서 콘텐츠가 넘친다.
- full-bleed 이미지에 반경을 주지 않는다. 반경은 카드 안 이미지(`PDPItemImage`)에만 붙는다.
- `--text-shadow-<X>`를 추가하기 전에 `--color-<X>`가 있는지 본다. 이름이 겹치면 그 클래스가 **글자색까지** 바꾸고, 세 검증 어느 것도 잡지 못한다.

---

## Responsive Behavior

상세 규칙과 폭별 실측 결과는 **`docs/design.md`**가 정본이다. 요약만 적는다.

**브레이크포인트는 새로 만들지 않는다** — Tailwind 기본값 4개만 쓴다. 미디어 쿼리 조건에 `var()`를 쓸 수 없어 브레이크포인트 값은 리터럴로만 존재할 수 있고, 다른 토큰에서 파생시킬 수 없기 때문이다.

| 토큰              | 값   | 역할                                                     |
| ----------------- | ---- | -------------------------------------------------------- |
| `--breakpoint-sm` | 640  | 사용처 없음                                              |
| `--breakpoint-md` | 768  | **레이아웃 축 전환** — 가로 행 → 세로 스택, 그리드 열 수 |
| `--breakpoint-lg` | 1024 | **크기 단계**(타이포·컨트롤), 요소 표시/숨김             |
| `--breakpoint-xl` | 1280 | 그리드 최대 열 수                                        |

- 브레이크포인트는 **불연속 전환**(축이 바뀜, 열 수가 바뀜, 요소가 사라짐)에만 쓴다. 폭에 비례해 변하면 되는 것은 2겹 구조 · `max-w` · `min-w-0`으로 처리한다.
- 완료 기준은 하나다: **360 ~ 1920 어느 폭에서도 문서 가로 스크롤이 생기지 않는다.**
- 그리드: 3열 → `xl` 미만 2열 → `md` 미만 1열.
- 타이포: 표시용만 `lg`에서 한 단계 내리고 본문은 고정.

> `docs/design.md` §0이 밝히듯 **Figma 원본에 좁은 폭 프레임이 없다.** 반응형 규칙 전부가 대조할 Figma 근거 없이 정해진 결정이며, `design-reviewer`가 "Figma와 맞는가"로 판정할 수 없는 영역이다.

---

## Iteration Guide

1. **한 번에 컴포넌트 하나만** 작업한다.
2. 값을 적기 전에 **기존 토큰·컴포넌트를 먼저 조사한다.** 새 토큰을 추가하기 전에 조사 기록이 있어야 한다.
3. 새 축(variant·size·state)을 발명하지 않는다. **Figma 세트에 실재하는 속성만** prop으로 노출한다.
4. Figma에 없는 조합(예: CheckBox Round × Small)을 만나면 **추정해 그리지 않고** 가장 가까운 실재 조합의 값을 재사용하고 그 사실을 주석에 남긴다.
5. 토큰을 추가했으면 **빌드된 CSS에서 그 유틸리티가 어떤 속성을 내는지 직접 조회한다.** 클래스가 생성됐다는 사실만으로는 네임스페이스 충돌을 잡지 못한다.
6. 컴포넌트 1개 = `*.tsx` + `*.stories.tsx`, 그리고 Figma 참조와 토큰 매핑 기록. 4개 중 하나라도 없으면 `npm run verify:process`가 exit 1을 낸다.
7. 완료를 선언하기 전에 `npm run verify:tokens`와 `npm run verify:process`를 **실행한다.**

---

## Known Gaps

- **`docs/design-tokens.md`가 코드보다 뒤처져 있다.** 코드에 있으나 매핑표에 없는 토큰 4개를 확인했다: `--lg-black-50` · `--color-surface-dim` · `--lg-campaign-pink` · `--gradient-campaign`. 매핑표의 절 제목은 primitive 25 / semantic 53으로 적혀 있으나 코드는 28 / 63이다. 값의 출처를 확인할 때 이 차이를 감안해야 한다.
- **폰트 파일이 저장소에 없다.** LG EI Headline · Text는 라이선스 서체이고 `.gitignore`가 제외한다. 파일을 놓기 전에는 두 패밀리가 폴백 체인으로 렌더되며 **메트릭이 Figma와 다르다** — 이 문서의 크기·행간 값은 렌더 결과가 아니라 토큰 정의값이다.
- **사용처 없는 토큰** — 정의만 있고 `components/`·`page/`·`specs/` 어디에서도 쓰지 않는다: `type-title-xlarge`(80) · `rounded-6` · `rounded-banner-l` · `bg-bg-elevated` · `bg-surface-card` · `text-banner-label` · `bg-gradient-badge` · `bg-gradient-campaign` · `--shadow-sm/md/lg`. 앞의 셋은 대체 토큰이 그 자리를 쓰고 있고(`rounded-28` · `bg-bg-default`), 뒤의 둘은 해당 화면이 미구현이다.
- **토스트 3종이 미구현이다.** `surface-toast-error|warning|info`와 `text-on-toast-*` 토큰 6개가 있으나 컴포넌트가 없다.
- **focus 표시가 컴포넌트마다 다르다.** `Tab` · `RightMenu` · `HeaderNotification` · `FuntionalTabItem`은 `focus-visible:outline-*`을 명시하고, `Button` · `CheckBox`는 브라우저 기본에 맡긴다 — Figma에 focus variant가 없어 발명하지 않은 결과다.
- **반응형에 Figma 근거가 없다.** 위 §Responsive의 주석 참고.
- **`--spacing-banner-min`(320)은 측정치가 아니라 계산치다.** 카피 스택 높이 합에서 역산했고 폭 400까지만 덮는다. 히어로 문구가 길어지면 다시 계산해야 한다.
- **Figma 원본과 어긋난 값이 일부 있다.** 예: `Input`의 `success` 테두리가 `default`와 같고, `ButtonPromotion` white의 라벨이 `text/primary`가 아니라 `border/focus`에 바인딩돼 있다. 둘 다 오타가 아니라 원본 그대로 옮긴 것이며, 해당 파일 주석에 근거가 있다.

---

## 관련 문서

| 문서                    | 내용                                                     |
| ----------------------- | -------------------------------------------------------- |
| `CLAUDE.md`             | 목적 3가지와 완료 기준, 4원칙, 강제 레이어               |
| `src/tokens/README.md`  | 토큰 작성 규칙 — 네이밍, 등재된 예외 3개, `token-exempt` |
| `docs/design-tokens.md` | Figma 변수 → 코드 토큰 대응표 (값의 정본)                |
| `docs/design.md`        | 반응형 설계 규칙과 폭별 실측 결과                        |
