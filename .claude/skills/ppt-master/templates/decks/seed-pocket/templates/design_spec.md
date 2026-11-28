---
template_id: seed-pocket
deck_id: seed-pocket
kind: deck
category: scenario
native_structure_mode: structured
summary: "문제·힌트·정답을 세 가지 파스텔 포켓으로 구분하는 수업 덱"
keywords: ["주머니","파스텔","탐구"]
primary_color: "#693A72"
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

# 씨앗 주머니 디자인 사양

## I. Template Overview

분홍 문제, 노랑 힌트, 민트 정답을 교실 칠판에 붙인 종이 주머니처럼 사용한다. 같은 자리에 놓인 이름표와 도형으로 유형을 반복해서 알아볼 수 있다. 가상의 교실에서 씨앗을 관찰하는 예시다.

## II. Color Scheme

| 역할 | HEX | 쓰임 |
|---|---|---|
| `canvas` | `#FFF9EF` | 종이 바탕 |
| `surface` | `#FFFFFF` | 관찰 기록 바탕 |
| `ink` | `#302338` | 제목 |
| `body` | `#47394D` | 본문 |
| `muted` | `#67536A` | 단위와 보조 설명 |
| `rule` | `#DFCBD9` | 행 구분선 |
| `accent` | `#693A72` | 탭 문자와 차트 막대 |
| `question` | `#F9D9EA` | 문제 포켓 |
| `hint` | `#FFE7AE` | 힌트 포켓 |
| `answer` | `#CFEDDD` | 정답 포켓 |
| `lilac` | `#E8DAFF` | 활동과 기록 |

### 본문과 강조색 대비

sRGB 상대 명도 기준으로 측정했다. 아래 글자 대비는 WCAG AA의 일반 텍스트 기준인 4.5:1 이상이다.

| 전경 역할 | 배경 역할 | 대비 |
|---|---|---:|
| `ink` | `canvas` | 14.09:1 |
| `body` | `canvas` | 10.23:1 |
| `muted` | `canvas` | 6.63:1 |
| `accent` | `canvas` | 8.19:1 |
| `ink` | `question` | 11.34:1 |
| `body` | `question` | 8.23:1 |
| `body` | `hint` | 8.82:1 |
| `body` | `answer` | 8.58:1 |
| `body` | `lilac` | 8.11:1 |
| `body` | `surface` | 10.71:1 |
| `accent` | `question` | 6.59:1 |
| `accent` | `hint` | 7.06:1 |
| `accent` | `answer` | 6.86:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–800 | `Pretendard` |

| 역할 | 크기(px) | 굵기 |
|---|---:|---:|
| 표지·문제·결론 | 54–80 | 800 |
| 일반 장 제목 | 46–52 | 800 |
| 본문·축·보조 문구 | 21–30 | 500 |
| 활동 시간과 핵심 수치 | 38–124 | 800 |

## IV. Layout & Spacing

좌우 여백은 72px, 본문 간격은 최소 24px로 둔다. 문제·힌트·정답은 1136×450px 포켓의 왼쪽 상단에 유형 이름을 놓고 오른쪽 끝에 도형을 반복한다. 카드 세 장은 360px 내외의 같은 폭으로 구성한다. 활동 타이머는 발표자가 진행 시간을 보여 주는 고정 그래픽이다. 문구는 슬롯별 한 줄 길이를 지키고, 차트 값과 막대는 함께 수정한다.

## V. Page Roster

| 파일 | 페이지 | 쓰임 |
|---|---|---|
| `01_cover.svg` | 표지 | 탐구 주제와 한 줄 질문 |
| `02_agenda.svg` | 수업 순서 | 세 가지 탐구 유형 안내 |
| `03_section.svg` | 문제 | 분홍 포켓에 토론 질문 하나 |
| `04_statement.svg` | 정답 | 민트 포켓에 핵심 정답 한 문장 |
| `05_two_column.svg` | 힌트 | 노랑 포켓에서 두 조건을 나란히 비교 |
| `06_card_grid.svg` | 낱말 카드 | 세 가지 관찰 용어와 뜻 |
| `07_chart.svg` | 관찰 그래프 | 조건별 발아 개수를 비교하는 가로 막대 |
| `08_table.svg` | 관찰 기록표 | 두 컵의 날짜별 누적 발아 개수를 읽는 표 |
| `09_timeline.svg` | 활동 타이머 | 고정 타이머와 순서가 있는 모둠 활동 |
| `10_closing.svg` | 칭찬 스티커 | 관찰 칭찬과 다음 활동 안내 |

## VI. 예시 내용 참고

물·산소·적정 온도와 종별로 다른 빛 조건은 대학 공개 원예 교재의 설명을 참고했다. 실험 수치는 가상의 관찰 예시다. [발아 조건 자료](https://content.ces.ncsu.edu/extension-gardener-handbook/13-propagation)
