---
template_id: paired-imprint
deck_id: paired-imprint
kind: deck
category: scenario
native_structure_mode: structured
summary: "서로 마주 보는 접힌 모서리로 개입 전후를 구분하는 사례 발표"
keywords: ["접힘", "비교", "온기"]
primary_color: "#843E31"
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
  01_cover: ["{{TITLE}}", "{{SUBTITLE}}", "{{PAIR_1}}", "{{PAIR_2}}"]
  02_agenda: ["{{TITLE}}", "{{SUBTITLE}}"]
  03_section: ["{{TITLE}}", "{{SUBTITLE}}", "{{PAIR_1}}", "{{PAIR_2}}"]
  04_statement: ["{{TITLE}}", "{{SUBTITLE}}"]
  05_two_column: ["{{TITLE}}", "{{SUBTITLE}}", "{{PAIR_1}}", "{{PAIR_2}}"]
  06_card_grid: ["{{TITLE}}", "{{SUBTITLE}}"]
  07_chart: ["{{TITLE}}", "{{SUBTITLE}}"]
  08_table: ["{{TITLE}}", "{{SUBTITLE}}"]
  09_timeline: ["{{TITLE}}", "{{SUBTITLE}}"]
  10_closing: ["{{TITLE}}", "{{SUBTITLE}}", "{{PAIR_1}}", "{{PAIR_2}}"]
---

# 맞접이

## I. Template Overview

서로 마주 보는 접힌 모서리로 개입 전후를 구분하는 사례 발표. 예시 내용과 수치는 가상이다.

## II. Color Scheme

| 역할 | 값 | 쓰임 |
| --- | --- | --- |
| `canvas` | `#F8F2E7` | 기본 지면 |
| `surface` | `#F1E3D5` | 강조 영역 |
| `ink` | `#2B2925` | 제목과 주요 수치 |
| `body` | `#49413A` | 설명과 본문 |
| `muted` | `#63594D` | 보조 설명과 출처 |
| `rule` | `#D9CAB9` | 경계와 눈금 |
| `accent` | `#843E31` | 주요 강조 |
| `mark` | `#326052` | 보조 표식 |
| `cool` | `#E4EBE0` | 개입 후 비교판 |

### WCAG AA 글자 대비

| 글자 | 지면 | 대비 |
| --- | --- | --- |
| ink | canvas | 13.03:1 |
| body | canvas | 8.97:1 |
| muted | canvas | 6.15:1 |
| accent | canvas | 6.94:1 |
| mark | canvas | 6.43:1 |
| ink | surface | 11.54:1 |
| body | surface | 7.95:1 |
| muted | surface | 5.44:1 |
| accent | surface | 6.15:1 |
| mark | surface | 5.69:1 |
| ink | cool | 11.93:1 |
| body | cool | 8.22:1 |
| muted | cool | 5.63:1 |
| accent | cool | 6.36:1 |
| mark | cool | 5.89:1 |

## III. Typography

| 굵기 | 서체 |
| --- | --- |
| 500–700 | `Pretendard` |

| 역할 | 크기 (px) | 굵기 |
| --- | --- | --- |
| 표지 및 장 제목 | 48–66 | 700 |
| 본문 제목 | 27–48 | 700 |
| 본문 | 21–26 | 500 |
| 축·출처·진행 표시 | 16–23 | 500–700 |

## IV. Signature Design Elements

좌우 80px, 비교판 폭 550px, 사이 간격 20px을 사용한다. 이전은 오른쪽 위를 적갈색으로 접고 이후는 왼쪽 위를 이끼색으로 접는다. 비교판의 항목 순서와 높이를 맞춘다.

고정 배경은 마스터에서 관리한다. 표제와 부제는 기본 편집 슬롯이며, 도표와 설명은 슬라이드에서 편집한다.

## V. Page Roster

| 파일 | 레이아웃 키 | 선택기 이름 | 용도 |
| --- | --- | --- | --- |
| `01_cover.svg` | `paired-imprint-chapter` | 맞접이 · 표지와 장 구분 | 사례 표지 |
| `02_agenda.svg` | `paired-imprint-body` | 맞접이 · 일반 본문 | 상황과 관찰 |
| `03_section.svg` | `paired-imprint-chapter` | 맞접이 · 표지와 장 구분 | 개입 장 구분 |
| `04_statement.svg` | `paired-imprint-statement` | 맞접이 · 한문장 | 현장 발언 |
| `05_two_column.svg` | `paired-imprint-two-column` | 맞접이 · 두열 | 개입 전후 두 열 |
| `06_card_grid.svg` | `paired-imprint-body` | 맞접이 · 일반 본문 | 교훈 카드 |
| `07_chart.svg` | `paired-imprint-body` | 맞접이 · 일반 본문 | 변화 수치 막대 차트 |
| `08_table.svg` | `paired-imprint-table` | 맞접이 · 표 | 개입 전후 표 |
| `09_timeline.svg` | `paired-imprint-body` | 맞접이 · 일반 본문 | 실행 일정 |
| `10_closing.svg` | `paired-imprint-chapter` | 맞접이 · 표지와 장 구분 | 교훈과 후속 관찰 |

## 예시 구성 참고

[기준선과 동일 지표의 기간별 비교 참고](https://www.gov.uk/service-manual/measuring-success/how-to-set-performance-metrics-for-your-service)
