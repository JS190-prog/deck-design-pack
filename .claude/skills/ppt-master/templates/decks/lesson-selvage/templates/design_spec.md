---
template_id: lesson-selvage
deck_id: lesson-selvage
kind: deck
category: scenario
native_structure_mode: structured
summary: "28px 하단 진행선의 매듭으로 현재 단계를 알려 주는 강의 테마"
keywords: ["매듭", "풀이", "남보라"]
primary_color: "#3A4591"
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
  01_cover: ["{{TITLE}}", "{{TITLE_LINE}}", "{{SUBTITLE}}"]
  02_agenda: ["{{TITLE}}", "{{SUBTITLE}}"]
  03_section: ["{{TITLE}}", "{{TITLE_LINE}}", "{{SUBTITLE}}"]
  04_statement: ["{{TITLE}}", "{{SUBTITLE}}"]
  05_two_column: ["{{TITLE}}", "{{SUBTITLE}}", "{{STEP_1}}", "{{STEP_2}}", "{{STEP_3}}", "{{RESULT}}"]
  06_card_grid: ["{{TITLE}}", "{{SUBTITLE}}"]
  07_chart: ["{{TITLE}}", "{{SUBTITLE}}"]
  08_table: ["{{TITLE}}", "{{SUBTITLE}}"]
  09_timeline: ["{{TITLE}}", "{{SUBTITLE}}"]
  10_closing: ["{{TITLE}}", "{{TITLE_LINE}}", "{{SUBTITLE}}"]
---

# 배움매듭

## I. Template Overview

28px 하단 진행선의 매듭으로 현재 단계를 알려 주는 강의 테마. 예시 내용과 수치는 가상이다.

## II. Color Scheme

| 역할 | 값 | 쓰임 |
| --- | --- | --- |
| `canvas` | `#F1F2FF` | 기본 지면 |
| `surface` | `#E1E6FC` | 강조 영역 |
| `ink` | `#202443` | 제목과 주요 수치 |
| `body` | `#333D60` | 설명과 본문 |
| `muted` | `#4E5774` | 보조 설명과 출처 |
| `rule` | `#BCC6E5` | 경계와 눈금 |
| `accent` | `#3A4591` | 주요 강조 |
| `mark` | `#A7B681` | 보조 표식 |

### WCAG AA 글자 대비

| 글자 | 지면 | 대비 |
| --- | --- | --- |
| ink | canvas | 13.54:1 |
| body | canvas | 9.55:1 |
| muted | canvas | 6.42:1 |
| accent | canvas | 7.74:1 |
| ink | surface | 12.13:1 |
| body | surface | 8.56:1 |
| muted | surface | 5.76:1 |
| accent | surface | 6.94:1 |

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

좌우 80px을 기본으로 사용한다. 657–685px의 28px 진행 띠를 280px 간격으로 나누고, 현재 단계에만 솟은 매듭과 굵은 글자를 쓴다. 단계는 개념·풀이·확인·정리 순서다. 답안란은 질문 직후 생각을 적는 용도다.

고정 배경은 마스터에서 관리한다. 표제와 부제는 기본 편집 슬롯이며, 도표와 설명은 슬라이드에서 편집한다.

## V. Page Roster

| 파일 | 레이아웃 키 | 선택기 이름 | 용도 |
| --- | --- | --- | --- |
| `01_cover.svg` | `lesson-selvage-chapter` | 배움매듭 · 표지와 장 구분 | 강의 표지 |
| `02_agenda.svg` | `lesson-selvage-body` | 배움매듭 · 일반 본문 | 오늘 배울 것 |
| `03_section.svg` | `lesson-selvage-chapter` | 배움매듭 · 표지와 장 구분 | 풀이 장 구분 |
| `04_statement.svg` | `lesson-selvage-body` | 배움매듭 · 일반 본문 | 완료율의 구성 |
| `05_two_column.svg` | `lesson-selvage-two-column` | 배움매듭 · 두열 | 세 단계 풀이 예제 |
| `06_card_grid.svg` | `lesson-selvage-body` | 배움매듭 · 일반 본문 | 이해도 확인 질문과 답안란 |
| `07_chart.svg` | `lesson-selvage-body` | 배움매듭 · 일반 본문 | 가상 응답 막대 차트 |
| `08_table.svg` | `lesson-selvage-body` | 배움매듭 · 일반 본문 | 정답 기준 표 |
| `09_timeline.svg` | `lesson-selvage-body` | 배움매듭 · 일반 본문 | 실습 순서 |
| `10_closing.svg` | `lesson-selvage-chapter` | 배움매듭 · 표지와 장 구분 | 핵심 복습 |

## 예시 구성 참고

[단계별 예제와 인출 연습 구성 참고](https://ies.ed.gov/ncee/wwc/Docs/PracticeGuide/20072004.pdf)
