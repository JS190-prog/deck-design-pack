---
deck_id: ignition-blocks
template_id: ignition-blocks
category: scenario
kind: deck
native_structure_mode: structured
summary: "코발트와 주황의 큰 색면으로 발표의 전환점을 짚습니다."
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
page_count: 10
primary_color: "#3225BA"
keywords: ["코발트", "사선 절단", "큰 제목"]
defaults:
  mode: showcase
  visual_style: custom
  delivery_purpose: text
  visual_style_behavior: 사선으로 맞물린 큰 색면 위에 굵고 큰 글자를 배치하고 본문 배경에는 밝은 단색을 사용한다.
colors:
  canvas: "#FFF9ED"
  ink: "#17163B"
  body: "#332C52"
  accent: "#3225BA"
  light: "#FFFFFF"
  hot: "#FF673C"
  lime: "#E6F85A"
  rule: "#D0C9DF"
typography:
  family: Pretendard
  display: 96
  title: 57
  body: 28
  caption: 23
placeholders:
  01_cover: ["{{KICKER}}", "{{TITLE}}", "{{SUBTITLE}}"]
  02_agenda: ["{{TITLE}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_1_DESC}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_2_DESC}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_3_DESC}}"]
  03_section: ["{{KICKER}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}"]
  04_statement: ["{{KEY_MESSAGE}}"]
  05_two_column: ["{{TITLE}}", "{{SUBTITLE}}", "{{COLUMN_1_TITLE}}", "{{COLUMN_1_BODY}}", "{{COLUMN_2_TITLE}}", "{{COLUMN_2_BODY}}"]
  06_card_grid: ["{{TITLE}}", "{{CARD_1_TITLE}}", "{{CARD_1_BODY}}", "{{CARD_2_TITLE}}", "{{CARD_2_BODY}}", "{{CARD_3_TITLE}}", "{{CARD_3_BODY}}"]
  07_chart_bar: ["{{TITLE}}", "{{SUBTITLE}}", "{{CHART_AREA}}"]
  08_table: ["{{TITLE}}", "{{SUBTITLE}}", "{{TABLE_AREA}}"]
  09_roadmap: ["{{TITLE}}", "{{STEP_1_DATE}}", "{{STEP_1_TITLE}}", "{{STEP_1_NOTE}}", "{{STEP_2_DATE}}", "{{STEP_2_TITLE}}", "{{STEP_2_NOTE}}", "{{STEP_3_DATE}}", "{{STEP_3_TITLE}}", "{{STEP_3_NOTE}}"]
  10_closing: ["{{KICKER}}", "{{TITLE}}", "{{SUBTITLE}}"]
---

# 점화 블록

## I. Template Overview · 사용 장면

제품을 처음 공개하거나 캠페인 제안을 큰 화면에서 발표할 때.

## II. Color Scheme · 색상과 명암비

| 역할 | 색상 |
| --- | --- |
| canvas | `#FFF9ED` |
| ink | `#17163B` |
| body | `#332C52` |
| accent | `#3225BA` |
| light | `#FFFFFF` |
| hot | `#FF673C` |
| lime | `#E6F85A` |
| rule | `#D0C9DF` |

WCAG 상대 휘도 공식으로 측정했습니다. 일반 본문 기준은 4.5:1입니다.

| 전경 | 바탕 | 측정 명암비 |
| --- | --- | ---: |
| ink | canvas | 16.49:1 |
| body | canvas | 12.34:1 |
| light | accent | 9.96:1 |
| ink | hot | 5.98:1 |
| ink | lime | 14.77:1 |

## III. Typography · 글자 크기

Pretendard를 사용합니다. 대표 크기는 표지 96px, 본문 제목 57px, 본문 28px, 보조 설명 23px입니다. 표지와 장 구분은 제목을 최대 두 줄로 배치합니다.

| 굵기 | 서체 |
|---|---|
| 400�900 | `Pretendard` |

## IV. Signature Design Elements · 조형과 배치

서로 맞물리는 코발트와 주황의 사선 색면을 장 전환에 사용한다. 본문에서는 색면을 구획의 시작점에 두어 뒤쪽 좌석에서도 제목과 핵심 수치를 먼저 읽게 한다.

80px 좌우 여백을 두고 두 열은 520px 폭에 80px 간격을 쓴다. 각 색면은 한 문장 또는 한 수치에 대응한다. 표는 세 행까지 유지한다.

차트와 표의 영역에는 각각 `{{CHART_AREA}}`, `{{TABLE_AREA}}` 대신 원자료에 맞는 차트와 표를 배치합니다. 축의 단위를 밝히고 비교 값은 같은 단위로 정리합니다.

## V. Page Roster · 페이지 구성

| SVG | 이름 | 사용 방법 |
| --- | --- | --- |
| `01_cover.svg` | 표지 | 제목과 발표의 목적 |
| `02_agenda.svg` | 목차 | 순서가 있는 세 가지 의제 |
| `03_section.svg` | 장 구분 | 전환점과 새 장의 질문 |
| `04_statement.svg` | 한 문장 | 청중이 기억할 한 가지 주장 |
| `05_two_column.svg` | 두 열 본문 | 나란히 설명할 두 가지 내용 |
| `06_card_grid.svg` | 카드 배열 | 서로 독립적인 세 항목 |
| `07_chart_bar.svg` | 막대 차트 | 같은 단위로 측정한 세 값 |
| `08_table.svg` | 비교표 | 조건이나 관측치를 나란히 비교 |
| `09_roadmap.svg` | 로드맵 | 세 시점과 각 시점의 결과물 |
| `10_closing.svg` | 마무리 | 다음 행동과 그 기한 |
