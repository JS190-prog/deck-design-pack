---
template_id: river-spread
deck_id: river-spread
kind: deck
category: scenario
native_structure_mode: structured
summary: "공간 기록을 큰 삽화와 짧은 캡션으로 엮는 매거진형 덱"
keywords: ["지면", "물결", "캡션"]
primary_color: "#982957"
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

# 물가의 지면 디자인 사양

## I. Template Overview

공간 기록을 큰 삽화와 짧은 캡션으로 엮는 매거진형 덱

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#FFF7EF` |
| `surface` | `#F1DCE3` |
| `ink` | `#2F2130` |
| `body` | `#513748` |
| `muted` | `#644358` |
| `rule` | `#D3ACBD` |
| `accent` | `#982957` |
| `mark` | `#C76088` |

### 본문 대비

sRGB 상대 명도 기준으로 측정했습니다.

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | canvas | 14.34:1 |
| body | canvas | 9.95:1 |
| muted | canvas | 7.97:1 |
| accent | canvas | 7.10:1 |
| ink | surface | 11.65:1 |
| body | surface | 8.08:1 |
| accent | surface | 5.77:1 |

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
