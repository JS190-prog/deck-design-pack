---
deck_id: gentle-links
template_id: gentle-links
category: scenario
kind: deck
native_structure_mode: structured
summary: "이어진 둥근 형태로 학습 흐름과 다음 행동을 보여 줍니다."
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
page_count: 10
primary_color: "#236C58"
keywords: ["이어진 단계", "둥근 모서리", "민트와 살구"]
defaults:
  mode: instructional
  visual_style: soft-rounded
  delivery_purpose: text
colors:
  canvas: "#F7FBF6"
  ink: "#14382F"
  body: "#31594E"
  accent: "#236C58"
  light: "#FFFFFF"
  mint: "#D9EEE3"
  peach: "#FAE2CA"
  lilac: "#EAE3F2"
  rule: "#BDDACD"
typography:
  family: Pretendard
  display: 78
  title: 49
  body: 27
  caption: 22
placeholders:
  01_cover: ["{{STEP_1}}", "{{STEP_2}}", "{{STEP_3}}", "{{KICKER}}", "{{TITLE}}", "{{SUBTITLE}}"]
  02_agenda: ["{{TITLE}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_1_DESC}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_2_DESC}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_3_DESC}}"]
  03_section: ["{{STEP_1}}", "{{STEP_2}}", "{{STEP_3}}", "{{KICKER}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}"]
  04_statement: ["{{KEY_MESSAGE}}"]
  05_two_column: ["{{TITLE}}", "{{SUBTITLE}}", "{{COLUMN_1_TITLE}}", "{{COLUMN_1_BODY}}", "{{COLUMN_2_TITLE}}", "{{COLUMN_2_BODY}}"]
  06_card_grid: ["{{TITLE}}", "{{CARD_1_TITLE}}", "{{CARD_1_BODY}}", "{{CARD_2_TITLE}}", "{{CARD_2_BODY}}", "{{CARD_3_TITLE}}", "{{CARD_3_BODY}}"]
  07_chart_bar: ["{{TITLE}}", "{{SUBTITLE}}", "{{CHART_AREA}}"]
  08_table: ["{{TITLE}}", "{{SUBTITLE}}", "{{TABLE_AREA}}"]
  09_roadmap: ["{{TITLE}}", "{{STEP_1_DATE}}", "{{STEP_1_TITLE}}", "{{STEP_1_NOTE}}", "{{STEP_2_DATE}}", "{{STEP_2_TITLE}}", "{{STEP_2_NOTE}}", "{{STEP_3_DATE}}", "{{STEP_3_TITLE}}", "{{STEP_3_NOTE}}"]
  10_closing: ["{{STEP_1}}", "{{STEP_2}}", "{{STEP_3}}", "{{KICKER}}", "{{TITLE}}", "{{SUBTITLE}}"]
---

# 차근 잇기

## I. Template Overview · 사용 장면

첫날 온보딩, 실습이 이어지는 강의, 따라 해야 할 절차를 소개할 때.

## II. Color Scheme · 색상과 명암비

| 역할 | 색상 |
| --- | --- |
| canvas | `#F7FBF6` |
| ink | `#14382F` |
| body | `#31594E` |
| accent | `#236C58` |
| light | `#FFFFFF` |
| mint | `#D9EEE3` |
| peach | `#FAE2CA` |
| lilac | `#EAE3F2` |
| rule | `#BDDACD` |

WCAG 상대 휘도 공식으로 측정했습니다. 일반 본문 기준은 4.5:1입니다.

| 전경 | 바탕 | 측정 명암비 |
| --- | --- | ---: |
| ink | canvas | 12.27:1 |
| ink | light | 12.83:1 |
| body | canvas | 7.52:1 |
| body | mint | 6.48:1 |
| body | peach | 6.29:1 |
| ink | mint | 10.57:1 |
| ink | peach | 10.26:1 |
| ink | lilac | 10.25:1 |
| light | accent | 6.25:1 |
| accent | canvas | 5.98:1 |
| accent | mint | 5.15:1 |
| accent | peach | 5.00:1 |
| accent | lilac | 4.99:1 |

## III. Typography · 글자 크기

Pretendard를 사용합니다. 대표 크기는 표지 78px, 본문 제목 49px, 본문 27px, 보조 설명 22px입니다. 표지와 장 구분은 제목을 최대 두 줄로 배치합니다.

| 굵기 | 서체 |
|---|---|
| 400�800 | `Pretendard` |

## IV. Signature Design Elements · 조형과 배치

둥근 단계와 짧은 연결선을 반복한다. 표지에서 시작한 연결 형태가 목차·두 열 실습·로드맵으로 이어져, 학습자가 지금 할 일과 이어질 일을 볼 수 있다.

88px 좌우 여백과 24px 공통 간격을 사용한다. 실습 두 열은 520px 폭과 64px 간격으로 배치한다. 안내 문장은 두 줄 이내로 줄이고 연결선은 순서를 표현할 때 쓴다.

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
