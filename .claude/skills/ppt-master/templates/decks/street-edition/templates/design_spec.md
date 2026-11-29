---
template_id: street-edition
deck_id: street-edition
kind: deck
category: scenario
native_structure_mode: structured
summary: "제호와 가는 단 구분선으로 현장 소식을 읽히게 하는 덱"
keywords: ["제호","단구성","인쇄"]
primary_color: "#884322"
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

# 골목판 디자인 사양

## I. Template Overview

제호와 가는 단 구분선으로 현장 소식을 읽히게 하는 덱

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#F7F0DB` |
| `surface` | `#EAE0C5` |
| `ink` | `#322920` |
| `body` | `#4C4033` |
| `muted` | `#615446` |
| `rule` | `#C4B08E` |
| `accent` | `#884322` |
| `mark` | `#DB9B66` |

### 본문 대비

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | surface | 10.83:1 |
| ink | canvas | 12.51:1 |
| body | canvas | 8.83:1 |
| muted | canvas | 6.44:1 |
| accent | canvas | 6.42:1 |
| body | surface | 7.65:1 |
| accent | surface | 5.56:1 |
| canvas | accent | 6.42:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–900 | `Pretendard` |

본문 / 장 제목 / 전시 제목 크기 · 21–28 / 30–65 / 74–130 px

## IV. Layout & Spacing

제호 아래 이중 괘선과 가변 폭 기사 단을 각 면에 적용합니다.
큰 제호와 독립된 기사 단, 별도 인용 면으로 신문 한 호를 구성합니다.

## V. Page Roster

| 파일 | 장 | 조판 |
|---|---|---|
| `01_cover.svg` | 신문 1면 | 자전거와 바늘, 테스터를 세 개의 기사 단으로 나누고 제호 아래에 주제를 한 줄로 놓습니다. |
| `02_lead.svg` | 현장 르포 | 넓은 첫 단에 개장 장면을 쓰고 가운데 두 단을 거쳐 좁은 사진 설명 자리에서 읽기를 마칩니다. |
| `03_detail.svg` | 인용 면 | 바탕을 인쇄 잉크색으로 전환하고, 주민의 한 문장을 판 전체를 가르는 두 행으로 씁니다. |
| `04_figure.svg` | 판 수치 | 접수대에서 완성대와 다음 장터로 갈라지는 흐름을 굵기가 다른 선으로 읽힙니다. |
| `05_record.svg` | 품목 시세표 | 접수·완료·대기 열을 오른쪽 정렬하고 합계를 본문 규칙선으로 분리합니다. |
| `06_register.svg` | 토요일 시간표 | 사건의 시각을 왼쪽에 고정하고 사건 설명을 지면 중간에, 마감 쪽지를 오른쪽에 둡니다. |
| `07_analysis.svg` | 1면 도표 | 접수 수를 기준으로 품목별 완료율을 점으로 표시하고, 관찰할 품목을 한 줄 사설로 남깁니다. |
| `08_closing.svg` | 다음 호 예고 | 아래쪽을 통째로 떼어 읽는 공지처럼 쓰고, 날짜와 준비물을 두 층으로 나눕니다. |
