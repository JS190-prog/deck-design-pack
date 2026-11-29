---
template_id: count-circuit
deck_id: count-circuit
kind: deck
category: scenario
native_structure_mode: structured
summary: "큰 수치와 기준선으로 운영 상태를 읽는 데이터 덱"
keywords: ["격자","계기","수치"]
primary_color: "#69E4BA"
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

# 수치 회로 디자인 사양

## I. Template Overview

큰 수치와 기준선으로 운영 상태를 읽는 데이터 덱

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#142429` |
| `surface` | `#21363D` |
| `ink` | `#F4F7EB` |
| `body` | `#D7E6DE` |
| `muted` | `#ADC6BC` |
| `rule` | `#38545A` |
| `accent` | `#69E4BA` |
| `mark` | `#3F9F8C` |

### 본문 대비

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | surface | 11.66:1 |
| ink | canvas | 14.73:1 |
| canvas | accent | 10.20:1 |
| body | canvas | 12.38:1 |
| muted | canvas | 8.81:1 |
| accent | canvas | 10.20:1 |
| body | surface | 9.80:1 |
| accent | surface | 8.08:1 |
| canvas | mark | 4.98:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–900 | `Pretendard` |

본문 / 장 제목 / 전시 제목 크기 · 22–32 / 44–64 / 94–286 px

## IV. Layout & Spacing

해당 값을 청록 면적과 눈금으로 연결하는 관제판을 각 면에 적용합니다.
요약 숫자와 면적 분할, 거점별 시계열 및 행렬을 연결해 회수 흐름을 추적합니다.

## V. Page Roster

| 파일 | 장 | 조판 |
|---|---|---|
| `01_cover.svg` | 주간 관제판 | 왼쪽의 총량과 오른쪽의 거점별 회수 면적을 한 화면에서 비교합니다. |
| `02_lead.svg` | 목표 진척 | 하나의 진행 띠를 확대하고 남은 26개에만 주석을 연결합니다. |
| `03_detail.svg` | 거점별 추세 | 세 거점을 같은 0–60개 축에서 읽으며 일시적인 교차 여부를 비교합니다. |
| `04_figure.svg` | 상태 분해 | 재투입·세척·보류의 폭을 합계 124개에 맞추고 아래쪽에 실행 판단을 둡니다. |
| `05_record.svg` | 회수 경로 | 입고에서 분기한 세 경로를 선 두께로 구분해 상태 분류와 다음 작업을 연결합니다. |
| `06_register.svg` | 신호 행렬 | 거점과 주차를 행·열로 놓고 값이 큰 셀을 채워 여정 전체에서 급증 구간을 확인합니다. |
| `07_analysis.svg` | 변화 폭 | 두 주의 총량을 세로 계단으로 연결해 어느 거점이 17개 순증을 만들었는지 나타냅니다. |
| `08_closing.svg` | 다음 주 설정 | 가로폭을 가득 쓰는 목표 숫자 위아래에 배차 조건을 분리해 한 가지 결정을 남깁니다. |
