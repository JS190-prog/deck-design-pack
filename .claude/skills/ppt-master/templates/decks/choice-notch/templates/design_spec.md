---
template_id: choice-notch
deck_id: choice-notch
kind: deck
category: scenario
native_structure_mode: structured
summary: "세 대안의 비용·일정·충족도를 비교하고 위원회 결정을 요청하는 덱"
keywords: ["권고","비교","결정"]
primary_color: "#592594"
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
  delivery_purpose: presentation
placeholders:
  01_cover: ["{{TITLE}}","{{SUBTITLE}}"]
  02_agenda: ["{{TITLE}}","{{SUBTITLE}}"]
  03_section: ["{{TITLE}}","{{SUBTITLE}}"]
  04_statement: ["{{TITLE}}","{{SUBTITLE}}"]
  05_two_column: ["{{TITLE}}","{{SUBTITLE}}"]
  06_card_grid: ["{{TITLE}}","{{SUBTITLE}}"]
  07_chart: ["{{TITLE}}","{{SUBTITLE}}"]
  08_table: ["{{TITLE}}","{{SUBTITLE}}"]
  09_timeline: ["{{TITLE}}","{{SUBTITLE}}"]
  10_closing: ["{{TITLE}}","{{SUBTITLE}}"]
---

# 선택의 표식 디자인 사양

## I. Template Overview

나란한 대안 중 권고안을 가리키는 아래쪽 돌출 탭이 표지, 비교표, 결론까지 기준을 유지한다. 원 기호는 충족도의 세 상태를 표시한다. 예시는 가상의 공동 작업실 예약 방식 개편 안건이다.

## II. Color Scheme

| 역할 | HEX | 쓰임 |
|---|---|---|
| `canvas` | `#FAF8FF` | 기본 지면 |
| `surface` | `#FFFFFF` | 비교 표와 개별 대안 |
| `ink` | `#23193B` | 제목과 수치 |
| `body` | `#443954` | 본문 |
| `muted` | `#625675` | 단위와 판정 설명 |
| `rule` | `#D9CFE9` | 비교 행 경계 |
| `accent` | `#592594` | 권고 표식과 기호 |
| `tint` | `#EEE2FF` | 권고안의 비교 면 |
| `strong` | `#D6B9FF` | 주요 결정 면 |
| `neutral` | `#EAE5F1` | 대안 막대와 보조 면 |

### 본문과 강조색 대비

sRGB 상대 명도 기준으로 측정했다. 아래 글자 대비는 WCAG AA의 일반 텍스트 기준인 4.5:1 이상이다.

| 전경 역할 | 배경 역할 | 대비 |
|---|---|---:|
| `ink` | `canvas` | 15.65:1 |
| `body` | `canvas` | 10.18:1 |
| `muted` | `canvas` | 6.42:1 |
| `accent` | `canvas` | 9.42:1 |
| `body` | `surface` | 10.72:1 |
| `body` | `tint` | 8.66:1 |
| `body` | `strong` | 6.25:1 |
| `body` | `neutral` | 8.67:1 |
| `accent` | `tint` | 8.01:1 |
| `accent` | `strong` | 5.78:1 |
| `surface` | `accent` | 9.92:1 |
| `muted` | `tint` | 5.46:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–800 | `Pretendard` |

| 역할 | 크기(px) | 굵기 |
|---|---:|---:|
| 표지·결정·결론 | 54–78 | 800 |
| 일반 장 제목 | 48–52 | 800 |
| 본문·축·보조 문구 | 20–27 | 500 |
| 대안 제목과 수치 | 26–38 | 800 |

## IV. Layout & Spacing

좌우 여백 72px, 세 대안 개요의 열 폭 360px과 간격 28px을 사용한다. A·B·C의 순서를 유지하고 권고 탭, 강조 면, 비용 및 일정, 결론을 함께 수정한다. 행렬은 왼쪽 기준 열과 세 대안 열로 정렬하고 기준별 임계값과 판정 범례를 함께 적는다. 빈 원·반원·채운 원은 선과 면으로 그린 도형이다. 판정 기호를 변경할 때 채움 면과 범례가 일치하는지 확인한다.

## V. Page Roster

| 파일 | 페이지 | 쓰임 |
|---|---|---|
| `01_cover.svg` | 표지 | 개편 안건과 권고 표시의 시각 언어 |
| `02_agenda.svg` | 검토 순서 | 대안, 근거, 승인 순서 |
| `03_section.svg` | 결정 질문 | 동일 기준으로 비교할 의사결정 질문 |
| `04_statement.svg` | 핵심 권고 | 권고안과 조건을 한 문장으로 제시 |
| `05_two_column.svg` | 위험과 대응 | 두 개의 위험을 대응·확인 조건과 연결 |
| `06_card_grid.svg` | 대안 개요 | 동일 폭의 세 대안과 권고 탭 |
| `07_chart.svg` | 비용·일정 비교 | 비용 막대와 준비 기간 열 |
| `08_table.svg` | 기준 충족도 행렬 | 기준과 대안을 교차 배치하고 세 종류의 원으로 표시 |
| `09_timeline.svg` | 시범 운영 로드맵 | 준비부터 재심의까지의 일정 |
| `10_closing.svg` | 오늘의 의결 요청 | 권고안, 금액, 범위와 재심의 시점 |

## VI. 예시 내용 참고

대안 간 기준을 일정하게 두고 평가 기준을 관찰 가능한 조건으로 표현하는 원칙을 공개 지침에서 참고했다. 여기서는 가상 수치와 정성 판정을 예시로 제시하며 기준별 점수를 합산하지 않는다. [대안 평가 지침](https://www.gov.uk/government/publications/libraries-alternative-delivery-models-toolkit/stage-5-options-appraisal)
