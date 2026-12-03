---
version: alpha
revision: 2026-12-04
derivedFrom: "dongjukim-79/uou-design-md @ 9763d36 (2026-12-04)"
name: University of Ulsan — Ulrinee Modern (울산대학교 · 울리니 모던형)
description: The Ulrinee Modern edition of the UOU design grammar. Same brand — UOU Green (#006B3C), UOU Yellow only for NEW/focus/events, 윤고딕 with Pretendard fallback — re-tuned for screens, slides, reports and dashboards — generous whitespace, one message per screen, no shadows, a short UOU Green accent bar as the only graphic, and the official mascot 울리니 (Ulrinee) as a supporting character on covers, empty states and completion moments. This is a design grammar for NEW content, not a recipe for cloning the ulsan.ac.kr site shell (no global nav, no breadcrumb, no corporate footer).

colors:
  primary: "#006B3C"
  primary-deep: "#004D2B"
  primary-light: "#2E8B57"
  primary-tint: "#E8F1EC"
  logo-green: "#00A663"
  accent-yellow: "#F2A900"
  ink: "#1A1A1A"
  ink-muted-80: "#333333"
  ink-muted-60: "#666666"
  ink-muted-40: "#999999"
  body: "#222222"
  hairline: "#E5E5E5"
  canvas: "#FFFFFF"
  canvas-warm: "#F7F7F5"
  chart-rest: "#9EA0A2"
  on-primary: "#FFFFFF"
  status-new: "#E63946"
  status-error: "#B3261E"
  status-error-bg: "#FDF0EF"
  status-caution: "#8A4F00"
  status-caution-bg: "#FFF7E6"
  focus-ring: "#F2A900"
  ulrinee-body: "#B9D887"
  ulrinee-pattern: "#99C45C"
  ulrinee-cream: "#F9E79B"
  ulrinee-mark: "#76A854"
  ulrinee-line: "#2C3D28"
  ulrinee-blush: "#EDBE7F"
  ulrinee-mouth: "#F08C8C"

typography:
  display:
    fontFamily: "YoonGothic, Pretendard, 'Noto Sans KR', 'Malgun Gothic', sans-serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -1.44px
  title-1:
    fontFamily: "YoonGothic, Pretendard, 'Noto Sans KR', 'Malgun Gothic', sans-serif"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.96px
  title-2:
    fontFamily: "YoonGothic, Pretendard, 'Noto Sans KR', 'Malgun Gothic', sans-serif"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: -0.72px
  title-3:
    fontFamily: "YoonGothic, Pretendard, 'Noto Sans KR', 'Malgun Gothic', sans-serif"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: -0.4px
  body-lg:
    fontFamily: "YoonGothic, Pretendard, 'Noto Sans KR', 'Malgun Gothic', sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: -0.34px
  body:
    fontFamily: "YoonGothic, Pretendard, 'Noto Sans KR', 'Malgun Gothic', sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: -0.3px
  body-strong:
    fontFamily: "YoonGothic, Pretendard, 'Noto Sans KR', 'Malgun Gothic', sans-serif"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.7
    letterSpacing: -0.3px
  caption:
    fontFamily: "YoonGothic, Pretendard, 'Noto Sans KR', 'Malgun Gothic', sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.26px
  kpi-number:
    fontFamily: "YoonGothic, Pretendard, 'Noto Sans KR', 'Malgun Gothic', sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -1.2px
  badge-label:
    fontFamily: "YoonGothic, Pretendard, 'Noto Sans KR', 'Malgun Gothic', sans-serif"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0px

rounded:
  sm: 8px
  md: 12px
  full: 9999px

spacing:
  unit: 8px
  scale: [4, 8, 12, 16, 24, 32, 48, 64, 96]
  card-padding: 24px
  section-gap: 64px

components:
  accent-bar:
    width: 24px
    height: 4px
    backgroundColor: "{colors.primary}"
    rounded: "{rounded.full}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.sm}"
    height: 48px
    padding: 0 24px
  button-secondary:
    backgroundColor: "{colors.canvas-warm}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.sm}"
    height: 48px
    padding: 0 20px
  content-card:
    backgroundColor: "{colors.canvas-warm}"
    rounded: "{rounded.md}"
    padding: 24px
  kpi-card:
    backgroundColor: "{colors.canvas-warm}"
    rounded: "{rounded.md}"
    padding: 24px
    numberTypography: "{typography.kpi-number}"
  kpi-card-focus:
    backgroundColor: "{colors.primary-tint}"
    textColor: "{colors.primary-deep}"
    rounded: "{rounded.md}"
    padding: 24px
  badge-delta:
    backgroundColor: "{colors.primary-tint}"
    textColor: "{colors.primary-deep}"
    typography: "{typography.badge-label}"
    rounded: "{rounded.full}"
    padding: 2px 8px
  badge-new:
    backgroundColor: "{colors.status-new}"
    textColor: "{colors.on-primary}"
    typography: "{typography.badge-label}"
    rounded: "{rounded.full}"
    padding: 2px 8px
  chart-series-focus:
    color: "{colors.primary}"
  chart-series-rest:
    color: "{colors.chart-rest}"
  chart-reference-line:
    color: "{colors.ink-muted-60}"
    strokeDasharray: "4 4"
  search-input:
    backgroundColor: "{colors.canvas}"
    border: "1px solid {colors.ink-muted-60}"
    rounded: "{rounded.sm}"
    height: 48px
  tab-active:
    textColor: "{colors.ink}"
    border-bottom: "2px solid {colors.primary}"
  tab-inactive:
    textColor: "{colors.ink-muted-60}"
  empty-state:
    figure: "assets/ulrinee/ulrinee-thinking.png"
    figureMaxHeight: 120px
    textColor: "{colors.ink-muted-60}"
    typography: "{typography.body-lg}"
  mascot-figure:
    image: "assets/ulrinee/ulrinee-basic.png"
    maxHeight: "25% of the screen"
    minHeight: 48px
    clearSpace: "25% of figure height"
  ulrinee-callout:
    backgroundColor: "{colors.ulrinee-cream}"
    textColor: "{colors.ulrinee-line}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.md}"
    padding: 24px
---

## Overview

> **This is the Ulrinee Modern edition**, derived from the canonical UOU grammar (`dongjukim-79/uou-design-md`, 2026-12-04). The brand is the same — UOU Green, UOU Yellow only for NEW/focus/events, 윤고딕, the school signature — but the screen is quieter and more spacious, and 울리니 appears as a supporting character. For posters, banners and signs, follow the canonical grammar's **Print Rules**; for department signatures and the full logo set, use the canonical repository.
>
> **Do NOT** recreate the ulsan.ac.kr site shell: no global navigation, utility row, breadcrumb or corporate footer. A small app header (signature + title) is fine.
>
> **What this edition is for:** team reports, slide decks, dashboards, student-facing guides, event pages — material that should feel like UOU but read faster.

### Principles

1. **One screen, one message.** Put the conclusion first and large; remove what does not support it. When content does not fit, split the page — never shrink the type.
2. **Spend green carefully.** UOU Green goes to the one most important thing on the screen: the primary button, the key number, the focus series. The wider it spreads, the weaker it gets.
3. **Whitespace instead of decoration.** No shadows, no gradients, no patterns. Areas are separated by `{colors.canvas-warm}` surfaces, not by borders or elevation.
4. **The accent bar is the only graphic.** A short `{components.accent-bar}` (24 × 4px) sits above a page, slide or section title. One per screen.
5. **울리니 supports, never leads.** It appears on covers, empty states and completion moments — never on data.
6. **Talk like a colleague.** Short 해요체 sentences, conclusion first (see **Voice & Tone**).

**Color ratio:** white and warm gray 80 : UOU Green 15 : yellow and 울리니 colors 5.

## Color Palette & Roles

The brand colors are the canonical ones; see the canonical grammar's **Green: screen vs. print** for DIC/CMYK values.

| Token | Hex | Role |
|---|---|---|
| **`primary`** | **`#006B3C`** | Primary button, accent bar, focus series, key number, links. White text 6.63:1 |
| `primary-deep` | `#004D2B` | Pressed state; text on `primary-tint` (8.69:1) |
| `primary-tint` | `#E8F1EC` | Highlighted KPI card, highlighted table row, delta badge (`primary` text on it 5.75:1) |
| `primary-light` | `#2E8B57` | Hover only. Never a background for white text (4.25:1) |
| `accent-yellow` | `#F2A900` | NEW markers, keyboard focus, event highlights — **only**. Never text, never a large surface |
| `ink` | `#1A1A1A` | Headings and key text (17.4:1) |
| `ink-muted-60` | `#666666` | Secondary text, captions, input borders (5.74:1) |
| `canvas` | `#FFFFFF` | Page background |
| `canvas-warm` | `#F7F7F5` | Cards and panels — the surface replaces borders and shadows |
| `hairline` | `#E5E5E5` | Table rules and chart axes only, when a surface is not enough |
| `chart-rest` | `#9EA0A2` | Comparison series in charts |
| `status-error` / `status-caution` | `#B3261E` / `#8A4F00` | Errors and warnings, always with words, on their tints |

- One brand green only. No blues, teals or other greens; 울리니 colors are a character palette (see **Mascot — 울리니**), not a second brand.
- Dark mode is not part of this edition.

## Typography Rules

- **Stack:** `YoonGothic, Pretendard, "Noto Sans KR", "Malgun Gothic", sans-serif`. 윤고딕 400/600/700 = `YDYGO135/155/165` (see the canonical grammar for `@font-face`). Material that will be opened on PCs without 윤고딕 — or published on the web — falls back to **Pretendard** (SIL OFL), which keeps the same rhythm.
- Weights 400 / 600 / 700 only. No italics in Hangul. Body line height 1.7 (never below 1.65).
- Display sizes use tighter tracking (−0.03em) than the canonical grammar for a cleaner, modern headline.

| Role | Size | Weight | Line height | Use |
|---|---|---|---|---|
| Display | 48px | 700 | 1.2 | Cover title, one per page |
| Title 1 | 32px | 700 | 1.3 | Page / slide title (the conclusion) |
| Title 2 | 24px | 700 | 1.35 | Section title |
| Title 3 | 20px | 600 | 1.4 | Card title |
| KPI number | 40px | 700 | 1.1 | The key figure on a KPI card |
| Body large | 17px | 400 | 1.7 | Lead line under a title, callouts |
| Body | 15px | 400 | 1.7 | Default text |
| Caption | 13px | 400 | 1.5 | Sources, dates, labels |

## Layout & Shape

- **Spacing:** multiples of 8 — 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96. Card padding 24px; section gap 64px or more.
- **Radius:** `{rounded.sm}` 8px for buttons, inputs, badges; `{rounded.md}` 12px for cards and panels; `{rounded.full}` for chips and the accent bar.
- **Depth:** no shadows at all, not even on hover. A clickable card shows hover by its surface turning `{colors.primary-tint}`.
- **Width:** content max 1120px; body text lines about 70 characters.
- **Slides:** outer margin at least 6% of the slide width.

## Component Stylings

### Accent bar

**`accent-bar`** — 24 × 4px UOU Green bar, fully rounded, 12px above the title it introduces. One per screen or slide. It is the edition's signature graphic; there is no deep-green feature band.

### Buttons

**`button-primary`** — UOU Green fill, white text, 48px high, radius 8px. **One per screen.** Pressed: `{colors.primary-deep}`.

**`button-secondary`** — `{colors.canvas-warm}` fill, `{colors.ink}` text, same size. Everything that is not the main action.

Text links use `{colors.primary}`, underlined on hover.

### Cards

**`content-card`** — `{colors.canvas-warm}` surface, radius 12px, padding 24px, no border, no shadow. Title in `{typography.title-3}`, text in `{typography.body}`.

**`kpi-card`** — Label in `{typography.caption}` / `{colors.ink-muted-60}`, the number in `{typography.kpi-number}` / `{colors.ink}`, then a `{components.badge-delta}` and one line of context. **`kpi-card-focus`** — the single most important KPI: `{colors.primary-tint}` surface, number in `{colors.primary-deep}`. At most one focus card per row.

### Badges

**`badge-delta`** — 「+3.1%p」, 「전년 대비 ▲」: `{colors.primary-tint}` fill, `{colors.primary-deep}` text, pill. Decreases use the same badge with 「▼」 and words — not red, unless it is an error.

**`badge-new`** — The red NEW pill, reserved for new items.

Yellow is not a badge fill in this edition except for event highlights; NEW is red, deltas are green tint.

### Tables

- Header row in `{typography.body-strong}` on `{colors.canvas-warm}`, rows separated by 1px `{colors.hairline}`, no vertical rules.
- Numbers right-aligned with thousands separators; units in the header, not in every cell.
- Highlight the one row that matters with `{colors.primary-tint}`.
- At ≤ 640px, rows stack as cards with a caption label before each value.

### Charts

**One focus value in UOU Green; everything else gray.**

| Element | Token |
|---|---|
| The value the chart is about | `{components.chart-series-focus}` |
| Comparison values | `{components.chart-series-rest}` |
| Average / target line | `{components.chart-reference-line}` (dashed) |
| Axes | `{colors.hairline}` lines, `{typography.caption}` labels |

- **The title states the conclusion**: 「취업률이 3년 연속 올랐어요」, not 「연도별 취업률 추이」. Source in a caption under the chart.
- Label values directly; no legend when labels fit. Bars and lines first; no 3D, gradients, shadows, or pies beyond three slices.

### Inputs & tabs

**`search-input`** — White, 1px `{colors.ink-muted-60}` border (it must meet 3:1), radius 8px, 48px high. Focus: 2px `{colors.focus-ring}` outline at 2px offset.

**`tab-active`** — `{colors.ink}` text with a 2px UOU Green underline. **`tab-inactive`** — `{colors.ink-muted-60}`.

### Empty state

**`empty-state`** — Centered `ulrinee-thinking.png` (≤ 120px), one line in `{typography.body-lg}` / `{colors.ink-muted-60}`, optionally one `{components.button-secondary}`.

> 아직 등록된 자료가 없어요

### Callout

**`ulrinee-callout`** — `{colors.ulrinee-cream}` box, `{colors.ulrinee-line}` text, radius 12px, padding 24px, for a friendly tip or welcome line. A small 울리니 may sit at its left edge. One per page, never for warnings.

### Slide template (16:9)

```
┌──────────────────────────────────────────┐
│ ▬  (accent-bar)                           │
│ The conclusion as the title (title-1)     │
│ One supporting line (body-lg, muted)      │
│                                          │
│      one key number · one chart · table   │
│                                          │
│ 출처: 대학알리미 2026 (caption)        p.3  │
└──────────────────────────────────────────┘
```

- White background; cover and section-divider slides use `{colors.canvas-warm}`.
- The school signature `uou-signature-uou-horizontal.svg` sits small at the bottom-left of the cover and closing slides.
- 울리니 may appear on the cover, dividers and the closing slide only — bottom-right, ≤ 25% of the height.

### Reports (한글 / Word)

- Keep the official 공문 bullet hierarchy (□, ○, -, ·) and the school's report forms; this edition changes only emphasis.
- Under the title, a short 2pt UOU Green underline replaces the accent bar.
- Only key figures go bold in `{colors.primary}`; a highlighted figure may get a `{colors.primary-tint}` shading.
- No 울리니 in official documents (공문, 결재 문서, 증명서). Student-facing guides may use one figure on the cover.

## Mascot — 울리니 (Ulrinee)

울리니 is the university's official mascot: 울(UOU) + 기린(Kirin, the creature on the symbol mark) + 리니. In this edition it is a **supporting character** — it makes a page friendlier, but the brand is still carried by UOU Green and the school signature. Source: 울산대학교 홈페이지 › 대학소개 › 대학상징 › 마스코트 캐릭터, and its 「울리니 디자인 매뉴얼」 (checked 2026-12-03).

> 권리와 관리 (학교 매뉴얼 관리지침): 울리니의 모든 저작권과 활용 권한은 울산대학교에 있고, 원본 파일·응용 디자인·파생 콘텐츠도 학교 자산으로 관리된다. 색상·비율·형태는 매뉴얼을 따르며, 임의 변형(과도한 왜곡, 비정상 비율 조정, 무단 색상 변경)은 금지된다. 관리부서: 대외홍보팀. 학교 업무용 비상업 자료에서만 쓴다.

### Files — `assets/ulrinee/`

All files are the school's published PNGs (2D 기본형·응용형), unmodified except for the file name.

| File | Pose | Use for |
|---|---|---|
| `ulrinee-basic.png` | 기본형 정면 | Covers, the default figure |
| `ulrinee-wave.png` | 인사하는 모습 | Welcome, guides, event notices |
| `ulrinee-thumbsup.png` | 엄지척 | Done / submitted / approved |
| `ulrinee-cheer.png` | 응원 | Exams, deadlines, encouragement |
| `ulrinee-thinking.png` | 생각중 | Empty states, FAQ |
| `ulrinee-surprised.png` | 놀라는 모습 | Important change notices (with words) |
| `ulrinee-sulky.png` | 삐짐 | Gentle 「아쉬워요」 moments; never for errors that need action |
| `ulrinee-study.png` | 공부하는 모습 | Courses, learning materials |
| `ulrinee-campus.png` | 캠퍼스 탐방 | Maps, directions, tours |
| `ulrinee-graduation.png` | 졸업식 | Graduation, degrees, results |
| `ulrinee-heart.png` | 하트 | Thanks, congratulations |
| `ulrinee-jacket.png` | 과잠 입은 모습 | Student events, clubs |

`assets/ulrinee/official/` keeps the school's color guide and prohibited-use sheets as references.

### Character colors (official 색상규정)

Use them **only around the mascot** (callouts, the figure's background) — never for buttons, links, charts or brand surfaces.

| Token | HEX | CMYK | Part |
|---|---|---|---|
| `ulrinee-body` | `#B9D887` | 33 / 4 / 58 / 0 | Body |
| `ulrinee-pattern` | `#99C45C` | 48 / 9 / 77 / 0 | Body pattern |
| `ulrinee-cream` | `#F9E79B` | 6 / 11 / 47 / 0 | Horns, belly, feet |
| `ulrinee-mark` | `#76A854` | 60 / 21 / 81 / 0 | Forehead marks |
| `ulrinee-line` | `#2C3D28` | 81 / 65 / 89 / 44 | Outline, eyes |
| `ulrinee-blush` | `#EDBE7F` | 10 / 31 / 54 / 0 | Cheeks |
| `ulrinee-mouth` | `#F08C8C` | 6 / 58 / 35 / 0 | Inside the mouth |

Text on `ulrinee-cream` or `ulrinee-body` uses `{colors.ulrinee-line}` (9.38:1 / 7.33:1). Never white text on character colors.

### Usage rules

- **One figure per screen**, at most about 25% of its height; on slides only the cover, dividers and closing slide.
- **Never on data**: tables, charts, KPI cards, forms that collect personal data, official documents.
- Light backgrounds only (`canvas`, `canvas-warm`, `ulrinee-cream`), clear space at least 25% of the figure height. Not on UOU Green.
- The mascot never replaces the school signature; when both appear, they sit apart.
- A pose never carries meaning alone — the sentence is always there.

### Prohibited (학교 금지규정 — 5 cases)

1. Tilting the character
2. Changing line weight or line color
3. Changing colors (including recoloring to UOU Green, grayscale or white silhouettes)
4. Changing the shape or proportions (no squashing, stretching or cropping)
5. Altering part of the character (no added props, swapped faces or redraws)

Use the PNGs as they are and scale by height only. No drop shadows, outlines, filters or AI-generated new poses; for a pose that does not exist, ask 대외홍보팀.

## Voice & Tone

- **해요체, short sentences, conclusion first.** 「신청은 12월 18일까지예요.」 rather than 「신청 기간은 아래와 같이 운영됨을 알려드립니다.」
- Lead with what the reader must do or know; details after.
- Numbers with units and dates with weekdays: 「12. 18.(금) 14:00」.
- Errors say what happened and what to do: 「저장하지 못했어요. 인터넷 연결을 확인하고 다시 눌러 주세요.」
- Official documents (공문, 보고서 서식) keep their formal style; this voice is for screens, slides and guides.

## Do's and Don'ts

### Do
- Put the conclusion in the title, and one key number or chart under it.
- Use one primary button, one accent bar and at most one 울리니 per screen.
- Separate areas with `canvas-warm` surfaces and whitespace.
- Keep UOU Yellow for NEW, focus and event highlights only.

### Don't
- Don't add shadows, gradients, patterns or decorative icons.
- Don't use a second brand color, or 울리니 colors as brand fills.
- Don't put 울리니 on data, on UOU Green, or in official documents; don't tilt, recolor, stretch, crop or redraw it.
- Don't shrink type to fit — split the page.
- Don't recreate the ulsan.ac.kr site shell.

## Responsive Behavior

- Breakpoints: ≤ 640px single column; 641–1024px two columns; ≥ 1025px full layout, content max 1120px.
- Touch targets 44 × 44px minimum (buttons here are 48px high).
- KPI rows: 4 → 2 → 1 columns. Tables stack as cards at ≤ 640px.
- 울리니 figures scale down with the layout but never below 48px; hide the figure rather than cropping it.

## Known Gaps

- **Print.** Posters, banners and signs follow the canonical grammar's **Print Rules** (formats, safe margins, minimum type, theme pairs, signatures, QR); this edition adds no print rules of its own.
- **Logos.** Only five school SVGs are bundled (`UOU_CI/svg/`). Department signatures and the full set are in the canonical repository.
- **Mascot sizing.** The school manual sets colors, proportions and the five prohibitions but no clear-space or minimum-size numbers; the values here are edition defaults.
- **윤고딕** is commercial and not bundled; the Pretendard fallback is what public pages show.
