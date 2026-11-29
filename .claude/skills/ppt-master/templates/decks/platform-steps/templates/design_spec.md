---
template_id: platform-steps
deck_id: platform-steps
kind: deck
category: scenario
native_structure_mode: structured
summary: "세 작업 단위를 높이가 다른 블록으로 보여 주는 덱"
keywords: ["입체", "모듈", "동선"]
primary_color: "#14647C"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
page_count: 10
defaults:
  mode: pyramid
  delivery_purpose: presentation
placeholders:
  01_cover: ["{{TITLE}}", "{{SUBTITLE}}"]
  02_agenda: ["{{TITLE}}", "{{SUBTITLE}}"]
  03_section: ["{{TITLE}}", "{{SUBTITLE}}"]
  04_statement: ["{{TITLE}}", "{{SUBTITLE}}"]
  05_two_column: ["{{TITLE}}", "{{SUBTITLE}}"]
  06_card_grid: ["{{TITLE}}", "{{SUBTITLE}}"]
  07_chart: ["{{TITLE}}", "{{SUBTITLE}}"]
  08_table: ["{{TITLE}}", "{{SUBTITLE}}"]
  09_timeline: ["{{TITLE}}", "{{SUBTITLE}}"]
  10_closing: ["{{TITLE}}", "{{SUBTITLE}}"]
---

# 입체 작업장 디자인 사양

## I. Template Overview

세 작업 단위를 높이가 다른 블록으로 보여 주는 덱

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#EFF7F3` |
| `surface` | `#DAE9ED` |
| `ink` | `#193641` |
| `body` | `#294955` |
| `muted` | `#44606A` |
| `rule` | `#ACC9CD` |
| `accent` | `#14647C` |
| `mark` | `#F5A17C` |

### 본문 대비

sRGB 상대 명도 기준으로 측정했습니다.

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | canvas | 11.71:1 |
| body | canvas | 8.85:1 |
| muted | canvas | 6.16:1 |
| accent | canvas | 6.13:1 |
| ink | surface | 10.25:1 |
| body | surface | 7.74:1 |
| accent | surface | 5.36:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–800 | `Pretendard` |

## IV. Layout & Spacing

좌우 여백은 66px를 기준으로 둡니다. 표지에서 제목과 계열별 도해를 함께 보여 주고 본문 장 제목은 47px로 둡니다.
본문과 차트에는 21–31px을 사용합니다. 장 순서는 고정 도형으로 안내하며 전환 효과를 지정하지 않습니다.
차트 막대와 표의 수치는 같은 관찰값으로 바꿉니다. 차트 안의 가장 긴 막대는 표의 최댓값에 대응합니다.

## V. Page Roster

| 파일 | 장 |
|---|---|
| `01_cover.svg` | 표지 |
| `02_agenda.svg` | 발표 순서 |
| `03_section.svg` | 장 구분 |
| `04_statement.svg` | 핵심 관찰 |
| `05_two_column.svg` | 비교 |
| `06_card_grid.svg` | 항목 카드 |
| `07_chart.svg` | 측정값 차트 |
| `08_table.svg` | 측정값 표 |
| `09_timeline.svg` | 확인 순서 |
| `10_closing.svg` | 마무리 |
