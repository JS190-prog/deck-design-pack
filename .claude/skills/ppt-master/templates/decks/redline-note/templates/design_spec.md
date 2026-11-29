---
template_id: redline-note
deck_id: redline-note
kind: deck
category: scenario
native_structure_mode: structured
summary: "공동주택 세탁실 예약 규칙을 2.1판에서 2.2판으로 고치며 바뀐 줄, 의견, 근거를 행 번호와 변경 막대로 검토하는 개정안 덱입니다."
keywords: ["개정","행번호","의견"]
primary_color: "#1F56C9"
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

# 고침 노트 디자인 사양

## I. Template Overview

공동주택 세탁실 예약 규칙을 2.1판에서 2.2판으로 고치며 바뀐 줄, 의견, 근거를 행 번호와 변경 막대로 검토하는 개정안 덱입니다.

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#F8F8F6` |
| `surface` | `#ECECE8` |
| `ink` | `#141414` |
| `body` | `#353535` |
| `muted` | `#5E5E5E` |
| `rule` | `#C9C9C4` |
| `accent` | `#1F56C9` |
| `add` | `#17683B` |
| `del` | `#B3261E` |
| `add_bg` | `#DFF1E4` |
| `del_bg` | `#F8E0DD` |

### 본문 대비

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | surface | 15.55:1 |
| ink | canvas | 17.33:1 |
| body | canvas | 11.54:1 |
| muted | canvas | 6.10:1 |
| accent | canvas | 6.11:1 |
| body | surface | 10.36:1 |
| accent | surface | 5.48:1 |
| canvas | accent | 6.11:1 |
| canvas | ink | 17.33:1 |
| add | canvas | 6.41:1 |
| del | canvas | 6.15:1 |
| add | add_bg | 5.79:1 |
| del | del_bg | 5.20:1 |
| ink | add_bg | 15.65:1 |
| ink | del_bg | 14.65:1 |
| muted | surface | 5.47:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–900 | `Pretendard` |

본문 / 장 제목 / 전시 제목 크기 · 20–28 / 50–52 / 80–170 px

## IV. Layout & Spacing

왼쪽 행 번호 여백과 색 변경 막대을 각 면에 적용합니다.
리서치 노트가 조사 결과를 표와 그림으로 보고한다면, 고침 노트는 행 번호와 추가·삭제 막대로 문서가 어떻게 바뀌는지를 줄 단위로 보여 줍니다.

## V. Page Roster

| 파일 | 장 | 조판 |
|---|---|---|
| `01_cover.svg` | 행 번호 원고 표지 | 원고 한 장처럼 행 번호를 세우고 제목 행에 추가 막대를 둡니다. |
| `02_lead.svg` | 변경 수 막대 | 바뀐 29줄을 한 칸씩 띠로 늘어놓고 아래에 종류별 수를 크게 적습니다. |
| `03_detail.svg` | 줄 단위 대조 | 지운 줄과 넣은 줄을 바탕색과 기호로 나눠 원래 행 번호 그대로 겹칩니다. |
| `04_figure.svg` | 여백 의견 조항 | 한 조항을 크게 놓고 오른쪽 여백의 의견을 가는 선으로 해당 구절에 잇습니다. |
| `05_record.svg` | 근거 막대 | 바꾸는 이유를 편집형 막대로 보이고 오른쪽 여백에 근거 수치를 적습니다. |
| `06_register.svg` | 판 대조표 | 편집형 표로 두 판의 값을 나란히 놓고 행마다 수정 막대를 답니다. |
| `07_analysis.svg` | 개정 기록 줄 | 세로 기록선에 개정 번호를 쌓고 합의된 판과 남은 판을 점 색으로 구분합니다. |
| `08_closing.svg` | 의견 마감 끝장 | 검은 전면에 의견 마감일을 크게 두고 행 번호 여백만 남깁니다. |
