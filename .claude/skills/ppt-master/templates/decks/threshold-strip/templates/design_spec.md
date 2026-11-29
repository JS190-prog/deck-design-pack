---
template_id: threshold-strip
deck_id: threshold-strip
kind: deck
category: scenario
native_structure_mode: structured
summary: "보관실 문을 열어 둔 시간을 적색 기준선에 대조해 초과 구간과 시정 조치를 보고합니다."
keywords: ["기준","눈금","경고"]
primary_color: "#9F2636"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
page_count: 8
defaults:
  mode: pyramid
  delivery_purpose: presentation
placeholders:
  01_cover: ["{{TITLE}}"]
  02_lead: ["{{TITLE}}"]
  03_detail: ["{{TITLE}}"]
  04_figure: ["{{TITLE}}"]
  05_record: ["{{TITLE}}"]
  06_register: ["{{TITLE}}"]
  07_analysis: ["{{TITLE}}"]
  08_closing: ["{{TITLE}}"]
---

# 경계띠 디자인 사양

## I. Template Overview

보관실 문을 열어 둔 시간을 적색 기준선에 대조해 초과 구간과 시정 조치를 보고합니다.

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#F3F2EF` |
| `surface` | `#E6E3E0` |
| `ink` | `#262226` |
| `body` | `#423D3E` |
| `muted` | `#5B5255` |
| `rule` | `#BCB4B6` |
| `accent` | `#9F2636` |
| `mark` | `#D87E86` |

### 본문 대비

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | surface | 12.27:1 |
| ink | canvas | 14.01:1 |
| canvas | accent | 6.69:1 |
| body | canvas | 9.53:1 |
| muted | canvas | 6.74:1 |
| accent | canvas | 6.69:1 |
| body | surface | 8.34:1 |
| accent | surface | 5.86:1 |
| canvas | ink | 14.01:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–900 | `Pretendard` |

본문 / 장 제목 / 전시 제목 크기 · 22–28 / 39–60 / 108–176 px

## IV. Layout & Spacing

초과 시점을 찍는 적색 기준선과 초과 구간 띠을 각 면에 적용합니다.
장부형 경영 보고의 다중 지표 대신 하나의 경계가 표지에서 재점검까지 판단을 이끕니다.

## V. Page Roster

| 파일 | 장 | 조판 |
|---|---|---|
| `01_cover.svg` | 기준선 양분 표지 | 적색 기준선이 표지를 적합과 초과의 두 구역으로 가른다. |
| `02_lead.svg` | 판정 정의와 기산점 | 가로 구간의 양 끝과 누적 기준을 판정 규칙에 대응한다. |
| `03_detail.svg` | 세 실의 누적 눈금 | 세 개의 측정 막대 위에 하나의 적색 경계를 관통시킨다. |
| `04_figure.svg` | 초과 원인 구간 분해 | 검수 18분과 반출 12분을 기준점 앞에 두고 마지막 대기 12분을 뒤에 둔다. |
| `05_record.svg` | 현장 조치 전후 흐름 | 두 개의 시간 흐름을 병치하고 대기가 발생하는 위치를 표시한다. |
| `06_register.svg` | 교대 점검 기록지 | 점검 담당과 시간을 네 열의 편집형 표에 적는다. |
| `07_analysis.svg` | 재점검 추세와 기준 | 편집형 시계열을 경계와 함께 표시해 개선 후 기준 통과를 확인한다. |
| `08_closing.svg` | 예외 승인 마감 | 적색 전면 결론과 하단 조건 띠로 책임자와 예외 기준을 확정한다. |
