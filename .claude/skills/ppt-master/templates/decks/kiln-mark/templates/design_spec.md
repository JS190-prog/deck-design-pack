---
template_id: kiln-mark
deck_id: kiln-mark
kind: deck
category: scenario
native_structure_mode: structured
summary: "공방에서 찻잔용 흙을 세 온도로 구워 수축과 흡수율을 비교하는 시편 기록 덱입니다."
keywords: ["가마","시편","기공"]
primary_color: "#F99972"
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

# 가마 자국 디자인 사양

## I. Template Overview

공방에서 찻잔용 흙을 세 온도로 구워 수축과 흡수율을 비교하는 시편 기록 덱입니다.

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#2F1C20` |
| `surface` | `#472A2D` |
| `ink` | `#FFEFE0` |
| `body` | `#F4D0BB` |
| `muted` | `#D6ADA0` |
| `rule` | `#987166` |
| `accent` | `#F99972` |
| `mark` | `#774336` |
| `char` | `#AB6957` |

### 본문 대비

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | surface | 11.41:1 |
| ink | canvas | 14.28:1 |
| canvas | accent | 7.51:1 |
| body | canvas | 11.15:1 |
| muted | canvas | 7.91:1 |
| accent | canvas | 7.51:1 |
| body | surface | 8.91:1 |
| accent | surface | 6.00:1 |
| canvas | ink | 14.28:1 |
| ink | mark | 7.07:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–900 | `Pretendard` |

본문 / 장 제목 / 전시 제목 크기 · 22–30 / 48–58 / 100–146 px

## IV. Layout & Spacing

가마 안에서 열을 맞은 흙의 절단면과 시편 모서리을 각 면에 적용합니다.
조형 주조소가 면과 형태의 조합을 다룬다면, 가마 자국은 절단면의 기공과 수축 기록을 이어 공정 조건을 고릅니다.

## V. Page Roster

| 파일 | 장 | 조판 |
|---|---|---|
| `01_cover.svg` | 시편 절단면 표지 | 불규칙하게 잘린 흙의 층을 지면 전체에 펼칩니다. |
| `02_lead.svg` | 세 시편의 선반 | 같은 높이의 선반을 세 구간으로 나누고 소성 뒤 남은 길이를 잽니다. |
| `03_detail.svg` | 기공 확대 단면 | 시편을 크게 절개하고 기공과 표면층을 서로 다른 지점에 연결합니다. |
| `04_figure.svg` | 말리기부터 측정까지 | 실험 흐름을 층마다 높이가 다른 가마 선반 그림에 놓습니다. |
| `05_record.svg` | 수축률과 온도 | 작업실 수축 한계와 온도별 실측을 한 화면에서 읽습니다. |
| `06_register.svg` | 침수 결과 판정표 | 세 온도의 수축, 흡수, 보류 사유를 편집 가능한 표로 맞춥니다. |
| `07_analysis.svg` | 실물 크기 환산 | 찻잔 목표 폭을 소성 전 재단 폭과 겹친 눈금으로 비교합니다. |
| `08_closing.svg` | 다음 배치 기록 | 큰 소성 온도 아래에 다음 작업 지시를 흙 단면과 함께 남깁니다. |
