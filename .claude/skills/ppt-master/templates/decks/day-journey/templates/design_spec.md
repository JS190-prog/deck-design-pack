---
template_id: day-journey
deck_id: day-journey
kind: deck
category: scenario
native_structure_mode: structured
summary: "보건소 모바일 접종 예약을 이용자의 하루, 감정 곡선, 갈래, 서비스 뒷면, 이탈 지점으로 분석하는 사용자 여정 덱입니다."
keywords: ["여정","갈래","이탈"]
primary_color: "#7A3B95"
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

# 하루 여정 디자인 사양

## I. Template Overview

보건소 모바일 접종 예약을 이용자의 하루, 감정 곡선, 갈래, 서비스 뒷면, 이탈 지점으로 분석하는 사용자 여정 덱입니다.

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#F7F7FC` |
| `surface` | `#EEEDF6` |
| `ink` | `#232035` |
| `body` | `#47435C` |
| `muted` | `#66627A` |
| `rule` | `#CFCBDD` |
| `accent` | `#7A3B95` |
| `mark` | `#B23E2A` |
| `lilac` | `#E5E0F6` |
| `mint` | `#D9EFE5` |
| `peach` | `#FADFD2` |
| `sky` | `#D8E7F7` |

### 본문 대비

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | surface | 13.60:1 |
| ink | canvas | 14.79:1 |
| canvas | accent | 6.81:1 |
| body | canvas | 8.84:1 |
| muted | canvas | 5.47:1 |
| accent | canvas | 6.81:1 |
| body | surface | 8.12:1 |
| accent | surface | 6.26:1 |
| canvas | ink | 14.79:1 |
| ink | lilac | 12.28:1 |
| ink | mint | 13.11:1 |
| ink | peach | 12.45:1 |
| ink | sky | 12.56:1 |
| body | lilac | 7.34:1 |
| body | mint | 7.83:1 |
| body | peach | 7.44:1 |
| body | sky | 7.50:1 |
| accent | lilac | 5.65:1 |
| accent | mint | 6.04:1 |
| accent | sky | 5.78:1 |
| accent | peach | 5.73:1 |
| mark | canvas | 5.44:1 |
| mark | peach | 4.58:1 |
| muted | surface | 5.03:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–900 | `Pretendard` |

본문 / 장 제목 / 전시 제목 크기 · 20–28 / 50 / 88–96 px

## IV. Layout & Spacing

사용자 단계를 나누는 네 가지 파스텔 띠을 각 면에 적용합니다.
차근 잇기가 둥근 색면의 순서도로 절차를 가르친다면, 하루 여정은 파스텔 띠를 시간·단계·담당 구역으로 써서 이용자가 어디서 멈추는지 분석합니다.

## V. Page Roster

| 파일 | 장 | 조판 |
|---|---|---|
| `01_cover.svg` | 네 띠 여정 표지 | 아래 네 띠가 단계이고 그 위를 가로지르는 선이 한 사람의 이동입니다. |
| `02_lead.svg` | 하루 시간 막대 | 하루 24시간을 두 시간 칸으로 나누고 칸의 높이와 띠 색으로 예약 시각을 보입니다. |
| `03_detail.svg` | 감정 곡선 여정 | 다섯 단계 띠 위로 감정 곡선을 긋고 가장 낮은 지점을 다른 색으로 짚습니다. |
| `04_figure.svg` | 갈래 나무 | 예약 화면에서 나뉘는 길을 둥근 칸으로 잇고 각 칸에 사람 수를 적습니다. |
| `05_record.svg` | 서비스 뒷면 띠 | 이용자, 화면, 직원 세 띠에 같은 열의 단계를 놓고 세로선으로 서로 잇습니다. |
| `06_register.svg` | 이탈 막대 | 나간 사람을 단계별 편집형 막대로 세우고 가장 큰 이탈을 오른쪽에 키웁니다. |
| `07_analysis.svg` | 고칠 순서표 | 불편마다 이탈과 민원을 편집형 표로 맞추고 고칠 방법을 한 줄로 적습니다. |
| `08_closing.svg` | 세 가지 개선 끝장 | 연보라 전면에 다음 달부터 바꿀 세 가지를 같은 크기의 띠 칸으로 나란히 둡니다. |
