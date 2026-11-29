---
template_id: tile-tally
deck_id: tile-tally
kind: deck
category: scenario
native_structure_mode: structured
summary: "구립도서관 네 지점의 한 해 대출과 방문을 같은 크기의 색 칸으로 세어 보여 주는 연간 현황 덱입니다."
keywords: ["칸","집계","지점"]
primary_color: "#1F3FB0"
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

# 칸 셈판 디자인 사양

## I. Template Overview

구립도서관 네 지점의 한 해 대출과 방문을 같은 크기의 색 칸으로 세어 보여 주는 연간 현황 덱입니다.

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#FFE14A` |
| `surface` | `#FFF2A6` |
| `ink` | `#17150E` |
| `body` | `#3A3524` |
| `muted` | `#57502F` |
| `rule` | `#B8A240` |
| `accent` | `#1F3FB0` |
| `mark` | `#B0271A` |
| `green` | `#0D6340` |

### 본문 대비

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | surface | 16.09:1 |
| ink | canvas | 14.02:1 |
| canvas | accent | 6.73:1 |
| body | canvas | 9.40:1 |
| muted | canvas | 6.22:1 |
| accent | canvas | 6.73:1 |
| body | surface | 10.79:1 |
| accent | surface | 7.72:1 |
| canvas | ink | 14.02:1 |
| canvas | mark | 5.12:1 |
| canvas | green | 5.61:1 |
| mark | canvas | 5.12:1 |
| green | canvas | 5.61:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–900 | `Pretendard` |

본문 / 장 제목 / 전시 제목 크기 · 20–30 / 50–52 / 72–180 px

## IV. Layout & Spacing

한 칸이 1만 권인 정사각 단위 칸을 각 면에 적용합니다.
수치 회로가 어두운 계기판에서 지표를 추적한다면, 칸 셈판은 노란 전면 위에 같은 크기의 색 칸을 쌓아 양을 직접 세게 합니다.

## V. Page Roster

| 파일 | 장 | 조판 |
|---|---|---|
| `01_cover.svg` | 칸 더미 표지 | 오른쪽의 41칸이 한 해 대출 전체를 지점 색으로 쌓아 보여 줍니다. |
| `02_lead.svg` | 백 칸 분야 비율 | 10×10 칸 하나가 1%이며 오른쪽 숫자와 같은 순서로 채웁니다. |
| `03_detail.svg` | 지점별 칸 줄 | 지점마다 칸을 한 줄로 늘어놓아 순위를 길이와 개수로 함께 읽습니다. |
| `04_figure.svg` | 칸 지도 | 동 하나를 같은 크기의 칸으로 바꿔 위치를 유지한 채 방문 밀도를 칠합니다. |
| `05_record.svg` | 반납 흐름 블록 | 세 열의 블록 높이가 권수에 비례하고 띠가 다음 단계로 이어집니다. |
| `06_register.svg` | 방문 꺾은선과 칸 주석 | 편집형 꺾은선 옆에 최고·최저 달을 색 칸으로 떼어 적습니다. |
| `07_analysis.svg` | 지점 점검표 | 편집형 표 아래에 41칸 띠를 다시 놓아 표의 대출 합계를 칸으로 확인합니다. |
| `08_closing.svg` | 목표 칸 끝장 | 전면 청색 위에 다음 해 목표를 키우고 새로 채울 네 칸을 비워 둡니다. |
