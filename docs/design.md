# 반응형 설계

PDP 페이지를 반응형으로 만들며 정한 규칙을 기록한다. `docs/design-tokens.md`가 **Figma 변수 → 코드 토큰의 대응**을 기록한다면, 이 문서는 **Figma에 없는 것을 코드가 어떻게 정했는지**를 기록한다.

---

## 0. 이 문서의 전제 — Figma에 원본이 없다

**Figma 원본에는 브레이크포인트 변수도, 좁은 폭 프레임도 없다.** `layout/*` 그룹은 1920 단일 폭의 뼈대(viewport 1920 · banner 1600 · container 1440과 그 사이 인셋)만 발행한다.

따라서 이 문서의 모든 규칙은 **대조할 Figma 근거가 없는 결정**이다. `design-reviewer`가 "Figma와 맞는가"로 판정할 수 없는 영역이며, 판정 기준은 아래 §6의 실측뿐이다. 각 결정은 코드 주석에 `(Figma 출처 없음 — 요청자 확정)`으로 표시돼 있다.

> Figma에 좁은 폭 프레임이 추가되면 이 문서가 아니라 **그 원본이 정본이 된다.** 그때는 여기 적힌 값들을 원본과 대조해 교체할 것.

---

## 1. 완료 기준

**어떤 폭에서도 문서 가로 스크롤이 생기지 않는다.**

```js
document.documentElement.scrollWidth === document.documentElement.clientWidth;
```

측정 범위는 **360 ~ 1920**이다. 이 조건이 반응형 작업의 pass/fail이며, §6에 실측 결과가 있다.

이것이 유일한 자동 판정 기준인 이유: "보기 좋은가"는 Figma 원본이 없어 판정할 수 없지만, 넘침은 숫자로 판정된다.

---

## 2. 브레이크포인트

**새로 만들지 않는다.** `src/tokens/design-tokens.css`에 이미 등재된 Tailwind 기본값만 쓴다.

| 토큰              | 값             | 이 저장소에서의 역할                                     |
| ----------------- | -------------- | -------------------------------------------------------- |
| `--breakpoint-sm` | `40rem` (640)  | 사용처 없음                                              |
| `--breakpoint-md` | `48rem` (768)  | **레이아웃 축 전환** — 가로 행 → 세로 스택, 그리드 열 수 |
| `--breakpoint-lg` | `64rem` (1024) | **크기 단계(타이포 · 컨트롤) · 요소 표시/숨김**          |
| `--breakpoint-xl` | `80rem` (1280) | 그리드 최대 열 수                                        |

### 새 브레이크포인트를 만들지 않는 이유

토큰을 추가하는 일반 경로(`src/tokens/`에 등재 후 참조)가 브레이크포인트에는 **적용되지 않는다.** 미디어 쿼리 조건에는 `var()`를 쓸 수 없기 때문이다.

```css
/* 불가능 — 미디어 쿼리는 var() 를 해석하지 않는다 */
@media (width >= var(--breakpoint-x)) {
}
```

즉 브레이크포인트 값은 **리터럴로만** 존재할 수 있고, 다른 토큰에서 파생시킬 수 없다. 예컨대 "콘텐츠 컨테이너가 1440을 확보하는 폭"인 1488을 브레이크포인트로 쓰려면 그 숫자를 `--breakpoint-*`에 다시 적어야 하고, 그 순간 같은 값이 두 곳에 생겨 어긋날 수 있다.

**그래서 원칙은: 브레이크포인트는 되도록 쓰지 않고, 쓸 때는 기존 4개 중에서 고른다.** 폭에 따라 연속적으로 변하면 되는 것은 §3의 유동 규칙으로 처리한다.

---

## 3. 유동 우선 — 브레이크포인트 없이 처리하는 것

브레이크포인트는 **불연속 전환**(축이 바뀜, 열 수가 바뀜, 요소가 사라짐)에만 쓴다. 폭에 비례해 변하면 되는 것은 아래 규칙으로 처리한다.

### 3.1 full-bleed 밴드 — 2겹 구조

배경이 화면 전체를 덮고 콘텐츠는 가운데 1440에 머무는 밴드는 항상 2겹이다.

```jsx
<div className="w-full px-gutter">              {/* 바깥: 배경 · 좌우 거터 */}
  <div className="mx-auto w-full max-w-container">  {/* 안쪽: 콘텐츠 상한 1440 */}
```

1920에서 `(1920 - 48 - 1440) / 2 + 24 = 240`이 되어 Figma의 `layout/viewport-inset`과 일치하고, 1920보다 좁으면 상한 1440 쪽이 먼저 줄어 **가로 스크롤 없이** 좁아진다.

인셋 240을 `px-viewport-inset`으로 직접 주면 안 된다 — 그 값이 어떤 폭에서도 고정이라 좁은 폭에서 콘텐츠가 눌리거나 넘친다.

적용: `HeaderGNB` · `HeaderNotification` · `Footer` · `FuntionalTab` · `ComponentTitle` · `HeroBanner`

### 3.2 고정 폭은 `max-w`로

디자인 실측값은 **상한**이지 고정폭이 아니다.

| 위치                    | Before          | After                      |
| ----------------------- | --------------- | -------------------------- |
| `MainContentTitle` 루트 | `w-banner-copy` | `w-full max-w-banner-copy` |
| `HeroBanner` disclaimer | `w-banner-copy` | `w-full max-w-banner-copy` |

### 3.3 압축 지점을 한 곳에 몰아준다

한 행에 여러 요소가 있을 때 **전부 `shrink-0`이면 합이 컨테이너를 넘는 순간 어느 폭에서도 잘린다.** 줄어들 여지를 한 곳에 몰아주고, 그 한 곳이 스크롤을 갖게 한다.

```jsx
<LogoLG      className="shrink-0" />   {/* 안 줄어듦 */}
<CategoryMenu className="min-w-0" />   {/* ← 여기가 줄어들고 스크롤 */}
<RightMenu   className="shrink-0" />   {/* 안 줄어듦 */}
```

`min-w-0`이 필요한 이유: flex 자식의 기본 `min-width`는 `auto`라 그것 없이는 내용 폭 밑으로 줄지 않는다.

### 3.4 하한 + 가로 스크롤

칸이 무한정 얇아지면 안 되는 목록은 **칸 하한 + 컨테이너 가로 스크롤**로 처리한다.

| 위치                      | 하한           | 스크롤                  |
| ------------------------- | -------------- | ----------------------- |
| `CategoryMenu` (leftMenu) | 없음 (내용 폭) | `overflow-x-auto`       |
| `FuntionalTab` 칸         | `min-w-140`    | `overflow-x-auto`       |
| `Footer` 열               | `min-w-180`    | 스크롤 대신 `flex-wrap` |

**하한값은 설계 폭에서 역산한다.** `FuntionalTab`이 그 예다 — 처음에 `min-w-180`으로 잡았더니 설계 폭 1440에서 7칸 중 6칸만 남았다. 1440에서 이 목록의 폭은 1216이고(좌우 화살표와 `gap-40`이 밖에서 먹는다) `7×180 + 6×24 = 1404`라 들어가지 않았기 때문이다. `140`으로 낮추면 `7×140 + 144 = 1124 < 1216`이라 7칸이 모두 남는다.

> **교훈**: 하한을 넣을 때는 **설계 폭에서 원래 개수가 그대로 보이는지** 반드시 실측할 것. 좁은 폭만 보고 정하면 데스크톱이 조용히 회귀한다.

---

## 4. 타이포 — 표시용만 내린다

### 규칙

**표시용(display) 크기는 `lg`(1024)에서 한 단계 내리고, 본문 스케일은 어느 폭에서도 고정한다.**

| 구분     | 유틸리티                                                                                      | 처리                                                      |
| -------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| 표시용   | `title-medium`(56) → `title-small`(32)                                                        | `type-title-small lg:type-title-medium`                   |
| 표시용   | `subtitle-large`(36) → `subtitle-medium`(24)                                                  | `type-subtitle-medium lg:type-subtitle-large`             |
| 표시용   | `subtitle-medium-strong`(24) → `body-default-strong`(16)                                      | `type-body-default-strong lg:type-subtitle-medium-strong` |
| **본문** | `nav-menu`(20) · `body-default`(16) · `cta-medium`(16) · `body-small`(14) · `badge-small`(12) | **고정**                                                  |

### 왜 본문은 고정인가

이미 본문 크기라 더 줄이면 가독성이 나빠지고, **토큰 스케일에 그 아래 단계가 없다.** 없는 단계를 쓰려면 토큰을 새로 등재해야 하는데 그건 Figma에 근거가 없다.

### 왜 두 단계뿐인가

`title` 스케일이 `small`(32) 다음이 `medium`(56)이라 **32와 56 사이에 단계가 없다.** 중간값(40 등)을 쓰려면 `--text-40`을 새로 등재해야 하고, 그건 Figma가 발행하지 않은 값이다. 그래서 경계 하나(`lg`)로 두 단계만 둔다.

중간 폭(약 800~1000)에서 32가 다소 작게 느껴질 수 있다 — 이는 스케일의 제약이지 실수가 아니다.

### 아이콘은 라벨을 따라간다

`ButtonText`는 라벨과 아이콘이 같은 경계에서 함께 내려간다(`size-18` → `size-16`). 라벨만 16이 되고 아이콘이 18로 남으면 둘의 비율이 어긋난다.

### 컨트롤(버튼) 크기도 `lg`에서 내린다

타이포와 같은 경계를 쓴다. **`md`는 레이아웃 축 전환, `lg`는 크기 단계** — 이 구분을 컨트롤에도 그대로 적용한다.

`Button`의 `size`는 클래스가 아니라 **prop이라 브레이크포인트를 태울 수 없다.** 그래서 Figma 값인 `size="lg"`는 그대로 두고 좁은 폭 쪽만 override 한다 — 데스크톱이 원본이고 좁은 폭이 파생이라는 순서를 코드에 남기기 위해서다.

```jsx
<Button size="lg" className="h-48! w-140 py-12! lg:h-64! lg:py-20!">
```

- **`py`도 함께 내려야 한다.** `h`만 48로 줄이면 `py-20`(상하 40)이 남아 내용 상자가 8밖에 안 된다.
- `!`는 이 프로젝트가 이미 쓰는 override 방식이다(`LogoLG`의 `h-44!` 등). `size` prop이 만든 `h-64`를 이기려면 필요하다 — 같은 속성의 두 유틸리티는 클래스 순서가 아니라 생성된 CSS 순서로 승패가 갈리므로 `!` 없이는 결과가 불확실하다.

> **폭은 단계화하지 않았다.** `ComponentTitle`의 `button` case는 세로로 쌓인 뒤에도 버튼이 `w-140`으로 남아 오른쪽에 여백이 생긴다(360에서 24, 480에서 144, 767에서 431). 가로 행일 때는 `justify-between`이 버튼을 우측 끝에 붙여 그 여백이 "텍스트와 버튼 사이 간격"으로 읽히지만, 세로 열에서는 오른쪽에 정렬되는 것이 없어 빈 공간으로 보인다. 폭을 `flex-1` 풀폭으로 바꾸면 해소되나 **높이만 단계화하는 쪽을 요청자가 선택했다.**

### 적용 위치

| 컴포넌트                                | 대상                                                |
| --------------------------------------- | --------------------------------------------------- |
| `MainContentTitle`                      | 히어로 headline                                     |
| `ComponentTitle`                        | 섹션 제목(`tab` · `button` case), 부제(`link` case) |
| `BodyText`                              | 카드 제목                                           |
| `BenefitCard`                           | 카드 제목                                           |
| `ButtonText`                            | 라벨 + 아이콘                                       |
| `Button` (ComponentTitle `button` case) | 높이 `h-64` → `h-48` (폭 `w-140`은 고정)            |

**정책은 페이지가 아니라 타입 역할에 건다.** `BodyText`·`ButtonText`는 PDP 밖(`PmaxLayout` · `FormSignIn`)에서도 쓰이며, 그쪽도 같이 단계화된다. 같은 역할의 텍스트가 페이지에 따라 다르게 동작하면 그게 더 어긋난다.

---

## 5. 레이아웃 축 전환 — `md`(768)

### 5.1 가로 행 → 세로 스택

한 행에 **텍스트 열 + 액션(버튼·링크)** 이 있는 구조는 `md` 미만에서 세로로 쌓는다.

```jsx
className="flex flex-col items-start justify-between gap-24
           md:flex-row md:items-center md:gap-0"
```

액션이 `shrink-0`이라 가로 행을 유지하면 좁은 폭에서 텍스트가 쓰는 폭이 계속 줄어, 글줄이 한두 단어로 끊긴다.

**`md:gap-0`이 중요하다.** `md` 이상에서는 `justify-between`이 간격을 만들므로, `gap-24`를 남기면 `flex-1`인 텍스트 열이 24px 좁아져 **데스크톱 폭이 바뀐다.** 세로일 때만 gap을 준다.

적용: `ComponentTitle`의 `button` case(Sign in / Join US)와 `link` case(Read More)

> 버튼 묶음 자체는 세로로 쌓지 않는다. `140×2 + gap 8 = 288`이라 360에서도 들어간다.

### 5.2 그리드 열 수

```jsx
className = "grid grid-cols-1 gap-24 md:grid-cols-2 xl:grid-cols-3";
```

열 수가 고정인 채 폭만 줄면 칸이 눌려 카드 안 텍스트가 과도하게 줄바꿈된다. 적용: `PDPComponent`

### 5.3 요소 숨김 — `lg`(1024)

`RightMenu`의 텍스트 링크 2개(`LG SIGNATURE` · `Business↗`)는 `lg` 미만에서 `hidden lg:flex`로 숨는다. 아이콘 3개(검색·계정·장바구니)는 어느 폭에서도 남는다 — **그쪽이 실제 기능이고 이 둘은 진입 링크**이기 때문이다.

> 흔한 햄버거 전환을 쓰지 않았다. `IconUI`에 메뉴 아이콘이 없어서다(보유: `Arrow` · `arrowLeft` · `arrowRight` · `bag` · `close` · `Crossup` · `guest` · `Search`). 햄버거가 필요하면 **Figma에서 아이콘을 먼저 받아야 한다.**

---

## 6. 히어로 배너 — 높이 하한

### 문제

`HeroBanner`는 `BannerImage`의 `aspect-8/3`이 높이를 정하고 카피는 그 위에 `absolute`로 얹힌다. 폭이 줄면 **배너만 낮아지고 카피 높이는 줄지 않아** 카피가 배너 밖으로 흘러 다음 섹션과 겹친다.

### 해법

`--spacing-banner-min`(20rem = 320)을 등재하고 `BannerImage`에 `min-h`로 건다. 폭 853 아래에서 하한이 이긴다.

```jsx
<BannerImage src={src} alt={alt} className="min-h-banner-min" />
```

값의 근거(`lg` 미만): `pt-32(32) + eyebrow(24) + gap-8(8) + [headline 2줄 72 + gap-20 + subcopy 20] + gap-24(24) + Button sm(44) + disclaimer(16) + pb-20(20)` = **280**. 여기에 여유를 둔 값이 320이다.

### 한계

**이 값은 현재 히어로 문구 기준이다.** 문구가 길어지면 카피가 높아지므로 다시 계산해야 한다.

문구 길이와 무관하게 정확한 대안은 **카피를 흐름에 두고 이미지를 절대배치로 까는 구조**다(그러면 카피가 배너 높이를 결정한다). 고정값 쪽을 선택한 것은 변경 범위가 작기 때문이다.

### 폭 하한을 페이지에 걸지 않는 이유

한때 페이지 루트에 `min-width: 1488`을 걸어 "깨지지 않고 가로 스크롤"만 하게 한 판이 있었다. **하한과 반응형은 양립하지 않는다** — 하한이 걸린 부모 안에서는 미디어 쿼리가 뷰포트를 보고 발동해도 자식 박스는 1488 그대로여서, 좁은 화면용 레이아웃이 1488 폭에 늘어난 상태가 된다.

그래서 반응형으로 전환하며 하한과 `--container-page-min` 토큰을 함께 제거했다.

---

## 7. 실측 결과

Playwright(chromium)로 뷰포트 360~1920에서 측정. **가로 스크롤은 전 구간 0.**

| 폭   | 가로<br>스크롤 | 히어로<br>h1 | 카드<br>제목 | Read<br>More | 배너<br>높이 | 카피<br>여유 | 탭     | 그리드 | 행 방향    |
| ---- | -------------- | ------------ | ------------ | ------------ | ------------ | ------------ | ------ | ------ | ---------- |
| 1920 | 0              | 56           | 36           | 24           | 720          | +380         | 7/7    | 3열    | row        |
| 1440 | 0              | 56           | 36           | 24           | 540          | +200         | 7/7    | 3열    | row        |
| 1280 | 0              | 56           | 36           | 24           | 480          | +140         | 6/7    | 3열    | row        |
| 1024 | 0              | 56           | 36           | 24           | 384          | **+44**      | 5/7    | 2열    | row        |
| 1023 | 0              | 32           | 24           | 16           | —            | —            | —      | 2열    | row        |
| 900  | 0              | 32           | 24           | 16           | 338          | +94          | 4/7    | 2열    | row        |
| 768  | 0              | 32           | 24           | 16           | 320          | +76          | 3/7    | 2열    | row        |
| 767  | 0              | 32           | 24           | 16           | 320          | +76          | 3/7    | 1열    | **column** |
| 600  | 0              | 32           | 24           | 16           | 320          | +76          | 2/7    | 1열    | column     |
| 360  | 0              | 32           | 24           | 16           | 320          | +56          | 스크롤 | 1열    | column     |

- **카피 여유** = 배너 아래 끝 − "Buy now" 아래 끝. 양수면 카피가 배너 안에 있다.
- 가장 빡빡한 지점은 좁은 쪽이 아니라 **1024(+44)** 다 — headline이 아직 56인 채로(`lg` 경계) 배너만 384로 줄어드는 지점이기 때문이다. **경계 바로 위가 가장 위험하다.**

### 측정 방법

Playwright MCP가 아니라 Node 스크립트로 직접 구동했다(MCP는 세션 시작 시점 설정을 쓰므로 등록한 세션에서는 도구가 노출되지 않는다). 프로젝트 `package.json`은 건드리지 않고 스크래치패드에 격리 설치했다.

```js
import { chromium } from "playwright";
const browser = await chromium.launch();
const page = await browser.newPage({ viewport: { width: w, height: 900 } });
await page.goto("http://localhost:5173/pdp", { waitUntil: "networkidle" });
const m = await page.evaluate(() => ({
  hOver:
    document.documentElement.scrollWidth - document.documentElement.clientWidth,
  h1: parseFloat(getComputedStyle(document.querySelector("h1")).fontSize),
}));
```

---

## 8. 아직 반응형이 아닌 것

표시용 타입을 쓰지만 브레이크포인트가 없는 곳. 전부 **PDP 페이지 밖**이다.

| 컴포넌트          | 대상 타입                                             |
| ----------------- | ----------------------------------------------------- |
| `PmaxLayout`      | `type-title-large`(60) · `type-subtitle-large`(36) ×2 |
| `Modal`           | `type-subtitle-large`(36)                             |
| `FormSignIn`      | `type-subtitle-medium-strong`(24)                     |
| `ButtonPromotion` | `type-cta-large`(30)                                  |
| `ScreenSpecDoc`   | `type-subtitle-medium-strong`(24) — 화면정의서 문서용 |

이 중 `PmaxLayout`과 `FormSignIn`은 **자식으로 쓰는 `BodyText`·`ButtonText`가 이미 단계화**돼 부분적으로는 반응한다. 자기 파일에 직접 쓴 타입만 남아 있다.

레이아웃 축 전환이 필요한지도 검토되지 않았다 — 위 컴포넌트들은 좁은 폭에서 렌더 확인을 하지 않았다.

---

## 9. 체크리스트 — 새 컴포넌트를 반응형으로 만들 때

1. **유동으로 되는가?** 브레이크포인트 없이 `max-w` · `min-w-0` · `flex-wrap` · `overflow-x-auto`로 처리되면 그걸 쓴다.
2. **고정 폭이 있는가?** `w-*` 실측값은 `w-full max-w-*`로 바꾼다.
3. **한 행에 `shrink-0`이 여럿인가?** 줄어들 지점을 한 곳으로 몰고 `min-w-0`을 준다.
4. **하한을 넣었는가?** → **설계 폭 1440에서 원래 개수·폭이 그대로인지 실측한다.**
5. **표시용 타입인가?** `lg`에서 한 단계 내린다. 본문 스케일은 건드리지 않는다.
6. **텍스트 + 액션 한 행인가?** `md` 미만에서 `flex-col`, `md:gap-0`을 잊지 않는다.
7. **새 토큰이 필요한가?** 기존 스텝을 먼저 찾는다. 브레이크포인트는 새로 만들지 않는다(§2).
8. **실측했는가?** 360~1920에서 `scrollWidth === clientWidth`. **경계 바로 위 폭**(1024, 768)을 반드시 포함한다.

---

## 관련 문서

- [`CLAUDE.md`](../CLAUDE.md) — 목적 · 완료 기준 · 4원칙
- [`docs/design-tokens.md`](./design-tokens.md) — Figma 변수 ↔ 코드 토큰 대응표
- [`src/tokens/README.md`](../src/tokens/README.md) — 토큰 네이밍 규칙
