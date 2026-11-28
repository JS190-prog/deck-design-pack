---
deck_id: quiet-grain
template_id: quiet-grain
category: scenario
kind: deck
native_structure_mode: structured
summary: "건축 사진과 가는 선으로 제안의 핵심과 조건에 집중합니다."
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
page_count: 10
primary_color: "#52293E"
keywords: ["전면 건축 사진", "가는 기준선", "짙은 자두색"]
defaults:
  mode: pyramid
  visual_style: swiss-minimal
  delivery_purpose: text
colors:
  canvas: "#FAF8F4"
  ink: "#251E26"
  body: "#544A52"
  accent: "#52293E"
  light: "#FFFFFF"
  wash: "#F0ECE6"
  rule: "#B7AEB3"
typography:
  family: Pretendard
  display: 76
  title: 42
  body: 25
  caption: 21
placeholders:
  01_cover: ["{{KICKER}}", "{{TITLE}}", "{{SUBTITLE}}"]
  02_agenda: ["{{TITLE}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_1_DESC}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_2_DESC}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_3_DESC}}"]
  03_section: ["{{CHAPTER_NUM}}", "{{KICKER}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}"]
  04_statement: ["{{KEY_MESSAGE}}"]
  05_two_column: ["{{TITLE}}", "{{SUBTITLE}}", "{{COLUMN_1_INDEX}}", "{{COLUMN_1_TITLE}}", "{{COLUMN_1_BODY}}", "{{COLUMN_2_INDEX}}", "{{COLUMN_2_TITLE}}", "{{COLUMN_2_BODY}}"]
  06_card_grid: ["{{TITLE}}", "{{CARD_1_TITLE}}", "{{CARD_1_BODY}}", "{{CARD_2_TITLE}}", "{{CARD_2_BODY}}", "{{CARD_3_TITLE}}", "{{CARD_3_BODY}}"]
  07_chart_bar: ["{{TITLE}}", "{{SUBTITLE}}", "{{CHART_AREA}}"]
  08_table: ["{{TITLE}}", "{{SUBTITLE}}", "{{TABLE_AREA}}"]
  09_roadmap: ["{{TITLE}}", "{{STEP_1_DATE}}", "{{STEP_1_TITLE}}", "{{STEP_1_NOTE}}", "{{STEP_2_DATE}}", "{{STEP_2_TITLE}}", "{{STEP_2_NOTE}}", "{{STEP_3_DATE}}", "{{STEP_3_TITLE}}", "{{STEP_3_NOTE}}"]
  10_closing: ["{{KICKER}}", "{{TITLE}}", "{{SUBTITLE}}"]
---

# 정원의 결

## I. Template Overview · 사용 장면

제안서나 파트너 미팅에서 장소의 인상과 협업 조건을 함께 보여 줄 때.

## II. Color Scheme · 색상과 명암비

| 역할 | 색상 |
| --- | --- |
| canvas | `#FAF8F4` |
| ink | `#251E26` |
| body | `#544A52` |
| accent | `#52293E` |
| light | `#FFFFFF` |
| wash | `#F0ECE6` |
| rule | `#B7AEB3` |

WCAG 상대 휘도 공식으로 측정했습니다. 일반 본문 기준은 4.5:1입니다.

| 전경 | 바탕 | 측정 명암비 |
| --- | --- | ---: |
| ink | canvas | 15.32:1 |
| body | canvas | 7.99:1 |
| accent | canvas | 11.34:1 |
| accent | wash | 10.22:1 |
| light | accent | 12.03:1 |

## III. Typography · 글자 크기

Pretendard를 사용합니다. 대표 크기는 표지 76px, 본문 제목 42px, 본문 25px, 보조 설명 21px입니다. 표지와 장 구분은 제목을 최대 두 줄로 배치합니다.

| 굵기 | 서체 |
|---|---|
| 300�750 | `Pretendard` |

## IV. Signature Design Elements · 조형과 배치

빛과 재료의 결이 보이는 독서 정원 사진을 표지와 마무리에 전면으로 쓴다. 차분한 본문은 얇은 선으로 읽기 순서를 잡고 짙은 자두색으로 결론과 조건을 짚는다.

100px 좌우 여백과 48px 간격을 기본으로 둔다. 분석 장은 폭 270px의 표제 열과 약 760px의 자료 열로 나눈다. 전면 사진 위에는 단색 제목판을 올려 사진의 밝기와 무관하게 읽을 수 있게 한다.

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
