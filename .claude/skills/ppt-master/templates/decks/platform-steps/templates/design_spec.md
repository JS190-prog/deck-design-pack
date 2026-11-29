---
template_id: platform-steps
deck_id: platform-steps
kind: deck
category: scenario
native_structure_mode: structured
summary: "공동 선별장의 상자 흐름을 입체 작업대, 합류 도식, 시간대별 부하, 인계표로 설명합니다."
keywords: ["입체","모듈","동선"]
primary_color: "#14647C"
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

# 입체 작업장 디자인 사양

## I. Template Overview

공동 선별장의 상자 흐름을 입체 작업대, 합류 도식, 시간대별 부하, 인계표로 설명합니다.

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

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | surface | 10.25:1 |
| ink | canvas | 11.71:1 |
| canvas | accent | 6.13:1 |
| body | canvas | 8.85:1 |
| muted | canvas | 6.16:1 |
| accent | canvas | 6.13:1 |
| body | surface | 7.74:1 |
| accent | surface | 5.36:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–900 | `Pretendard` |

본문 / 장 제목 / 전시 제목 크기 · 21–28 / 36–52 / 98–174 px

## IV. Layout & Spacing

같은 사선 방향으로 누적되는 반송로와 높이가 다른 작업대을 각 면에 적용합니다.
단면 격자가 치수와 조립 관계를 읽는 데 비해 입체 작업장은 작업자 관점의 이동, 합류와 대기를 사선으로 연결합니다.

## V. Page Roster

| 파일 | 장 | 조판 |
|---|---|---|
| `01_cover.svg` | 반송로 위 조감 표지 | 사선으로 놓은 작업대 세 개와 전면 제목으로 작업 흐름을 연다. |
| `02_lead.svg` | 작업대 높이 비교 | 같은 바닥선을 공유하는 세 입체 단면에 작업 높이를 적는다. |
| `03_detail.svg` | 두 입구 합류 도식 | 두 공급대의 경로를 하나의 검수대에 합친다. |
| `04_figure.svg` | 부품 전개와 호출선 | 분리된 세 판의 호출선으로 툴과 작업을 한 화면에 대응시킨다. |
| `05_record.svg` | 시간대 부하와 출고 한계 | 출고 한계와 네 시간대의 수요를 편집형 꺾은선으로 겹친다. |
| `06_register.svg` | 병목 확대와 대기 구역 | 큰 입체 바닥판의 초과 구역을 별도 색과 개별 슬롯으로 보여 준다. |
| `07_analysis.svg` | 처리량 인계표 | 각 작업대의 처리 능력과 목표를 편집형 표로 인계한다. |
| `08_closing.svg` | 마감 역방향 확인 | 역방향 계단을 눈으로 따라가며 닫는 순서를 확인한다. |
