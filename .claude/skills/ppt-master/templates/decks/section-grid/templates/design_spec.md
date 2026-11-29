---
template_id: section-grid
deck_id: section-grid
kind: deck
category: scenario
native_structure_mode: structured
summary: "청색 격자와 치수선으로 설비의 조립 관계를 읽는 덱"
keywords: ["단면","치수","격자"]
primary_color: "#73CFED"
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

# 단면 격자 디자인 사양

## I. Template Overview

청색 격자와 치수선으로 설비의 조립 관계를 읽는 덱

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#132847` |
| `surface` | `#203D60` |
| `ink` | `#F0F5FF` |
| `body` | `#D7E4F4` |
| `muted` | `#B4CBE3` |
| `rule` | `#355679` |
| `accent` | `#73CFED` |
| `mark` | `#4D93B2` |

### 본문 대비

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | surface | 10.12:1 |
| ink | canvas | 13.51:1 |
| body | canvas | 11.46:1 |
| muted | canvas | 8.85:1 |
| accent | canvas | 8.35:1 |
| body | surface | 8.59:1 |
| accent | surface | 6.26:1 |
| canvas | accent | 8.35:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–900 | `Pretendard` |

본문 / 장 제목 / 전시 제목 크기 · 21–29 / 32–49 / 66–210 px

## IV. Layout & Spacing

도번과 치수선, 격자 위 인출선을 각 면에 적용합니다.
전면 개념 단면에서 평면·분해도·확대 상세로 참조 범위를 바꿉니다.

## V. Page Roster

| 파일 | 장 | 조판 |
|---|---|---|
| `01_cover.svg` | 설비 단면 표지 | 세 탱크를 관통하는 1:20 개념 단면과 우하단 표제란을 본문보다 먼저 읽게 합니다. |
| `02_lead.svg` | 평면 배관 | 설치 구역을 평면으로 펼치고, 점검 동선과 호스 연결 경로를 선의 종류와 위치로 구분합니다. |
| `03_detail.svg` | 침전통 확대 | 침전 높이와 분리 범위를 확대하고 바닥 배수 위치를 별도 인출선으로 지시합니다. |
| `04_figure.svg` | 모듈 분해도 | 조립 축에 따라 뚜껑·여과 바구니·용기 몸체를 분리하고 조립 순서를 인출선으로 보입니다. |
| `05_record.svg` | 저장량 시험 | 눈금 위로 상승하는 충수량을 세로 기둥으로 나타내고 180 L 사용 기준을 가로로 표시합니다. |
| `06_register.svg` | 설비 목록 | 표제란처럼 기호·품목·사양·확인 순서를 구획하고 총량의 의미를 표 아래에 분명히 적습니다. |
| `07_analysis.svg` | 수위 판독 | 세 수위선을 확대하고 보관통 수위에서 읽어야 할 사용 기준을 숫자로 고정합니다. |
| `08_closing.svg` | 인계 도곽 | 세 가지 점검을 도곽 왼쪽의 체크란과 오른쪽의 개정 표제란에 나눠 씁니다. |
