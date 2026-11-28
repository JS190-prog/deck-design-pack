---
template_id: figure-register
deck_id: figure-register
kind: deck
category: scenario
native_structure_mode: structured
summary: "좌우 여백과 도판 번호가 근거에 시선을 모으는 연구 발표"
keywords: ["도판", "여백", "자주"]
primary_color: "#613C76"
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
  01_cover: ["{{TITLE}}", "{{SUBTITLE}}"]
  02_agenda: ["{{TITLE}}", "{{SUBTITLE}}"]
  03_section: ["{{TITLE}}", "{{SUBTITLE}}"]
  04_statement: ["{{TITLE}}", "{{SUBTITLE}}"]
  05_two_column: ["{{TITLE}}", "{{SUBTITLE}}"]
  06_card_grid: ["{{TITLE}}", "{{SUBTITLE}}"]
  07_chart: ["{{TITLE}}", "{{SUBTITLE}}"]
  08_table: ["{{TITLE}}", "{{SUBTITLE}}"]
  09_timeline: ["{{TITLE}}", "{{SUBTITLE}}"]
  10_closing: ["{{TITLE}}", "{{SUBTITLE}}"]
---

# 도판첩

## I. Template Overview

좌우 여백과 도판 번호가 근거에 시선을 모으는 연구 발표. 예시 내용과 수치는 가상이다.

## II. Color Scheme

| 역할 | 값 | 쓰임 |
| --- | --- | --- |
| `canvas` | `#FCFAF7` | 기본 지면 |
| `surface` | `#F0EAF5` | 강조 영역 |
| `ink` | `#241C2D` | 제목과 주요 수치 |
| `body` | `#483C53` | 설명과 본문 |
| `muted` | `#66596D` | 보조 설명과 출처 |
| `rule` | `#CFC1D5` | 경계와 눈금 |
| `accent` | `#613C76` | 주요 강조 |
| `mark` | `#987BAB` | 보조 표식 |

### WCAG AA 글자 대비

| 글자 | 지면 | 대비 |
| --- | --- | --- |
| ink | canvas | 15.76:1 |
| body | canvas | 9.85:1 |
| muted | canvas | 6.27:1 |
| accent | canvas | 8.34:1 |
| ink | surface | 13.91:1 |
| body | surface | 8.69:1 |
| muted | surface | 5.53:1 |
| accent | surface | 7.36:1 |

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

제목 좌측 160px, 도판 좌측 180px을 기본으로 한다. 핵심 도판은 폭 920px에 넣고 양쪽에 가는 괄호를 둔다. 도판 번호, 설명, 출처의 기준점을 고정한다. 한 장의 주장은 도판 한 개로 뒷받침한다.

고정 배경은 마스터에서 관리한다. 표제와 부제는 기본 편집 슬롯이며, 도표와 설명은 슬라이드에서 편집한다.

## V. Page Roster

| 파일 | 레이아웃 키 | 선택기 이름 | 용도 |
| --- | --- | --- | --- |
| `01_cover.svg` | `figure-register-chapter` | 도판첩 · 표지와 장 구분 | 연구 표지와 관찰 창 |
| `02_agenda.svg` | `figure-register-agenda` | 도판첩 · 목차 | 주장·근거·시사점 |
| `03_section.svg` | `figure-register-chapter` | 도판첩 · 표지와 장 구분 | 결과 장 구분 |
| `04_statement.svg` | `figure-register-statement` | 도판첩 · 한문장 | 핵심 수치 도판 |
| `05_two_column.svg` | `figure-register-two-column` | 도판첩 · 두열 | 관찰 방법 두 열 |
| `06_card_grid.svg` | `figure-register-card-grid` | 도판첩 · 카드 | 한계 카드 |
| `07_chart.svg` | `figure-register-chart` | 도판첩 · 차트 | 점유율 선 차트 |
| `08_table.svg` | `figure-register-table` | 도판첩 · 표 | 측정값 표 |
| `09_timeline.svg` | `figure-register-timeline` | 도판첩 · 일정 | 참고자료 순서 |
| `10_closing.svg` | `figure-register-chapter` | 도판첩 · 표지와 장 구분 | 시사점 |

## 예시 구성 참고

[관찰 연구의 측정 방법과 한계 기재 참고](https://equator-network.org/reporting-guidelines/strobe/)
