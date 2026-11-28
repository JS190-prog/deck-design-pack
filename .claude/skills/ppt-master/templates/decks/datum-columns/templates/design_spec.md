---
template_id: datum-columns
deck_id: datum-columns
kind: deck
category: scenario
native_structure_mode: structured
summary: "목표와 실적이 한눈에 비교되는 차분한 수치 보고"
keywords: ["세로 기준선","수치 정렬","절제된 청록"]
primary_color: "#256254"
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
  mode: pyramid
  visual_style: swiss-minimal
  delivery_purpose: presentation
placeholders:
  01_cover: ["{{TITLE}}","{{SUBTITLE}}"]
  02_agenda: ["{{TITLE}}","{{SUBTITLE}}","{{ITEM_1}}","{{ITEM_2}}","{{ITEM_3}}"]
  03_section: ["{{TITLE}}","{{SUBTITLE}}"]
  04_statement: ["{{TITLE}}","{{SUBTITLE}}"]
  05_two_column: ["{{TITLE}}","{{SUBTITLE}}","{{LEFT_HEAD}}","{{LEFT_ONE}}","{{LEFT_TWO}}"]
  06_card_grid: ["{{TITLE}}","{{SUBTITLE}}","{{METRIC_1}}","{{METRIC_2}}","{{METRIC_3}}"]
  07_chart: ["{{TITLE}}","{{SUBTITLE}}"]
  08_table: ["{{TITLE}}","{{SUBTITLE}}"]
  09_timeline: ["{{TITLE}}","{{SUBTITLE}}","{{STEP_1}}","{{STEP_2}}","{{STEP_3}}"]
  10_closing: ["{{TITLE}}","{{SUBTITLE}}"]
---

# 기준선 — 디자인 사양

## I. Template Overview

경영 보고와 성과 보고를 위한 밝은 덱이다. 핵심 수치는 우측 끝에 맞추고 그 왼쪽에 단위와 판단 근거를 배치한다. 표지와 장 구분의 엷은 면은 숫자를 담는 독립 열로 쓰인다. 예시는 가상의 정기배송 운영 보고다.

## II. Color Scheme

| 역할 | HEX | 쓰임 |
|---|---|---|
| `canvas` | `#F8FAF8` | 기본 지면 |
| `surface` | `#EAF0ED` | 표지 수치 열과 기준 행 |
| `ink` | `#192B28` | 제목과 주요 수치 |
| `body` | `#394E49` | 설명과 표 본문 |
| `muted` | `#516862` | 단위, 축과 하단 표시 |
| `rule` | `#CCD8D3` | 격자와 경계 |
| `accent` | `#256254` | 현재 값과 결론 |
| `data` | `#A7BDB5` | 비교 막대 |

### 본문 및 데이터 글자 대비

sRGB 상대 명도를 기준으로 측정했다. 아래 조합은 일반 크기 텍스트의 WCAG AA 기준인 4.5:1 이상이다.

| 쓰임 | 전경 | 배경 | 대비 |
|---|---|---|---:|
| 제목 | `#192B28` | `#F8FAF8` | 14.12:1 |
| 본문 | `#394E49` | `#F8FAF8` | 8.48:1 |
| 수치 열·강조 행 본문 | `#394E49` | `#EAF0ED` | 7.71:1 |
| 단위·축 | `#516862` | `#F8FAF8` | 5.71:1 |
| 수치 열 보조 문구 | `#516862` | `#EAF0ED` | 5.19:1 |
| 강조 수치 | `#256254` | `#F8FAF8` | 6.78:1 |
| 수치 열 강조 | `#256254` | `#EAF0ED` | 6.16:1 |

## III. Typography

설치된 Pretendard를 서체 이름으로 지정한다. 글자 크기의 단위는 1280 × 720 SVG의 px다.

| 굵기 | 서체 |
|---|---|
| 500�700 | `Pretendard` |

| 역할 | 크기 | 굵기 |
|---|---:|---:|
| 표지·장 제목 | 66–72 | 700 |
| 주요 수치 | 74–142 | 700 |
| 본문 제목 | 44 | 700 |
| 본문·리드 | 24–27 | 500–600 |
| 표 값·차트 레이블 | 20–25 | 500–700 |
| 단위·하단 | 16–18 | 600–700 |

## IV. Signature Design Elements

- 콘텐츠 가로 기준은 x=72–1208, 142px 간격의 8열이다. 표지와 장 구분에서 다섯째 열의 오른쪽 x=782를 숫자 면의 시작으로 쓴다.
- 제목 기준선은 본문형 y=150, 리드는 y=198, 표와 차트는 y=242부터 배치한다. 마스터 하단선은 y=650이다.
- 같은 단위의 숫자는 오른쪽 끝을 맞춘다. 청록 강조는 최신 실적이나 의사결정 수치에 집중한다. 막대 길이는 0부터 같은 축으로 읽는다.

## V. Page Roster

공용 Master는 기준선 (`datum-columns-master`)이다.

| SVG | Layout 키 | 선택기 표시명 | 구성과 쓰임 |
|---|---|---|---|
| `01_cover.svg` | `datum-cover` | 기준선 · 표지 | 수치 한 개와 표제를 기준 열 양쪽에 놓는다. |
| `02_agenda.svg` | `datum-agenda` | 기준선 · 목차 | 세 개의 보고 항목과 해당 쪽을 행 단위로 정렬한다. |
| `03_section.svg` | `datum-section` | 기준선 · 장 구분 | 좌측 장 제목과 우측 장 번호를 넉넉한 간격으로 배치한다. |
| `04_statement.svg` | `datum-statement` | 기준선 · 한 문장 | 개선 폭을 왼쪽에, 이어지는 한 문장과 맥락을 오른쪽에 놓는다. |
| `05_two_column.svg` | `datum-columns` | 기준선 · 두 열 본문 | 정성 설명과 두 개의 수치를 같은 기준선으로 연결한다. |
| `06_card_grid.svg` | `datum-cards` | 기준선 · 지표 카드 | 세 지표의 본값과 비교 기준을 나란히 읽는다. |
| `07_chart.svg` | `datum-bars` | 기준선 · 가로 막대 | 가로 막대와 우측 결과 열에서 기준월과 3분기를 비교한다. |
| `08_table.svg` | `datum-table` | 기준선 · 계획 대비 표 | 표의 우측 숫자 열을 맞추고 개선 폭을 표시한다. |
| `09_timeline.svg` | `datum-roadmap` | 기준선 · 실행 일정 | 세 달의 실행 계획을 동일한 폭의 열로 묶는다. |
| `10_closing.svg` | `datum-closing` | 기준선 · 목표와 마무리 | 다음 행동과 목표 수치를 마지막 두 열에 고정한다. |

## VII. Placeholder Overrides

제목·부제·핵심 본문과 독립 문구는 프런트매터에 정의한 슬롯에 입력한다. 차트의 눈금과 수치, 표의 행 데이터는 가상 예시다. 새 데이터를 넣을 때 도형의 크기·위치와 레이블을 함께 갱신한다.
