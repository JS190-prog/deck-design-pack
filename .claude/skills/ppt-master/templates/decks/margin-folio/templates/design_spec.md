---
template_id: margin-folio
deck_id: margin-folio
kind: deck
category: scenario
native_structure_mode: structured
summary: "넓은 여백에 인용과 그림 설명을 담는 편집형 테마"
keywords: ["크림색 지면","바깥쪽 주석","인용 지면"]
primary_color: "#933F31"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
page_count: 10
defaults:
  mode: instructional
  visual_style: editorial
  delivery_purpose: presentation
placeholders:
  01_cover: ["{{TITLE}}","{{TITLE_LINE_2}}","{{SUBTITLE}}"]
  02_agenda: ["{{TITLE}}","{{SUBTITLE}}","{{ITEM_1}}","{{ITEM_2}}","{{ITEM_3}}"]
  03_section: ["{{TITLE}}","{{SUBTITLE}}"]
  04_statement: ["{{TITLE}}","{{QUOTE_LINE}}"]
  05_two_column: ["{{TITLE}}","{{SUBTITLE}}","{{BODY_ONE}}","{{BODY_TWO}}"]
  06_card_grid: ["{{TITLE}}","{{SUBTITLE}}","{{PROMPT_1}}","{{PROMPT_2}}","{{PROMPT_3}}"]
  07_chart: ["{{TITLE}}","{{SUBTITLE}}"]
  08_table: ["{{TITLE}}","{{SUBTITLE}}"]
  09_timeline: ["{{TITLE}}","{{SUBTITLE}}","{{ACT_1}}","{{ACT_2}}","{{ACT_3}}"]
  10_closing: ["{{TITLE}}","{{TITLE_LINE_2}}","{{SUBTITLE}}"]
---

# 여백의 주석 — 디자인 사양

## I. Template Overview

리서치와 교육을 위한 따뜻한 편집형 덱이다. 큰 표제는 왼쪽에 두고, 관찰 문장과 그림의 맥락은 바깥쪽 여백에서 이어 읽도록 했다. 예시는 가상의 보행로에서 잰 바닥 표면 온도다.

## II. Color Scheme

| 역할 | HEX | 쓰임 |
|---|---|---|
| `canvas` | `#F8EEE0` | 크림색 기본 지면과 인용 면의 글자 |
| `surface` | `#EFE0CC` | 그림 바탕과 강조 행 |
| `ink` | `#30251D` | 표제와 주요 수치 |
| `body` | `#4F3C2D` | 본문·표·캡션 |
| `muted` | `#6B5545` | 하단 표시와 보조 수치 |
| `rule` | `#D4BFAA` | 지면 분할선과 눈금 |
| `accent` | `#933F31` | 글 단위·측정 계열·그림 번호 |
| `block` | `#71372C` | 인용과 실습 면 |
| `detail` | `#B2876C` | 그림의 음영과 보조선 |

### 본문 및 데이터 글자 대비

sRGB 상대 명도를 기준으로 측정했다. 아래 조합은 일반 크기 텍스트의 WCAG AA 기준인 4.5:1 이상이다.

| 쓰임 | 전경 | 배경 | 대비 |
|---|---|---|---:|
| 제목 | `#30251D` | `#F8EEE0` | 12.99:1 |
| 본문·그림 설명 | `#4F3C2D` | `#F8EEE0` | 9.07:1 |
| 그림과 강조 행 본문 | `#4F3C2D` | `#EFE0CC` | 8.04:1 |
| 쪽 표시·눈금 | `#6B5545` | `#F8EEE0` | 6.08:1 |
| 삽화 주석 | `#6B5545` | `#EFE0CC` | 5.38:1 |
| 그림 번호·출판 레이블 | `#933F31` | `#F8EEE0` | 6.11:1 |
| 표의 강조 수치 | `#933F31` | `#EFE0CC` | 5.41:1 |
| 인용·실습 면 글자 | `#F8EEE0` | `#71372C` | 8.01:1 |

## III. Typography

설치된 Pretendard를 서체 이름으로 지정한다. 글자 크기의 단위는 1280 × 720 SVG의 px다.

| 굵기 | 서체 |
|---|---|
| 500–700 | `Pretendard` |

| 역할 | 크기 | 굵기 |
|---|---:|---:|
| 표지 제목 | 73 | 700 |
| 장·마무리 제목 | 62–69 | 700 |
| 표준 제목 | 46 | 700 |
| 본문·리드 | 23–28 | 500–600 |
| 강조 인용문 | 28–52 | 600–700 |
| 그림·데이터 레이블 | 18–23 | 500–700 |
| 하단 쪽 표시 | 16 | 600 |

## IV. Signature Design Elements

- 좌우 지면은 x=112–1168이다. 본문과 주석을 함께 배치할 때 x=112–772, x=832–1168로 나눠 60px 이상의 사이 여백을 남긴다.
- 상단선 y=76과 하단선 y=650을 고정한다. 표준 본문 제목 기준선은 y=187, 리드는 y=234다. 장 제목은 y=330 전후에서 읽게 한다.
- 인용문은 어두운 흙빛 면에 크림색 문자로 1–2행을 배치한다. 그림 아래에 번호를 붙이고 바깥쪽 주석에서 관찰 조건이나 축의 단위를 설명한다.

## V. Page Roster

공용 Master는 여백의 주석 (`margin-folio-master`)이다.

| SVG | Layout 키 | 선택기 표시명 | 구성과 쓰임 |
|---|---|---|---|
| `01_cover.svg` | `folio-cover` | 여백의 주석 · 표지 | 왼쪽에 큰 두 줄 표제, 오른쪽에 그림과 캡션을 둔다. |
| `02_agenda.svg` | `folio-agenda` | 여백의 주석 · 글의 차례 | 왼쪽 세 행에는 관찰 순서, 오른쪽에는 수업 질문을 둔다. |
| `03_section.svg` | `folio-section` | 여백의 주석 · 장 구분 | 장 제목 아래 설명을 두고 바깥쪽에 관찰 원칙을 붙인다. |
| `04_statement.svg` | `folio-statement` | 여백의 주석 · 인용과 한 문장 | 본문 판단을 넓은 인용 면으로 보여 주고 근거를 덧붙인다. |
| `05_two_column.svg` | `folio-columns` | 여백의 주석 · 본문과 인용 | 관찰 절차와 짧은 인용을 나란히 읽는다. |
| `06_card_grid.svg` | `folio-cards` | 여백의 주석 · 관찰 카드 | 수업에 쓰는 세 가지 관찰 질문을 작은 지면으로 나눈다. |
| `07_chart.svg` | `folio-chart` | 여백의 주석 · 그림과 선 차트 | 온도 추이 옆에 한낮의 가장 큰 격차를 캡션으로 설명한다. |
| `08_table.svg` | `folio-table` | 여백의 주석 · 기록 표 | 값을 오른쪽 정렬하고 바깥쪽에 측정 조건을 둔다. |
| `09_timeline.svg` | `folio-timeline` | 여백의 주석 · 실습 흐름 | 세 시간대별 활동을 두 쪽의 여백을 남겨 배치한다. |
| `10_closing.svg` | `folio-closing` | 여백의 주석 · 실습 질문 | 여백의 짧은 실습 지시와 함께 다음 관찰을 제안한다. |

## VII. Placeholder Overrides

제목·부제·핵심 본문과 독립 문구는 프런트매터에 정의한 슬롯에 입력한다. 차트의 눈금과 수치, 표의 행 데이터는 가상 예시다. 새 데이터를 넣을 때 도형의 크기·위치와 레이블을 함께 갱신한다.
