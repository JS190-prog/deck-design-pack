---
template_id: relay-trace
deck_id: relay-trace
kind: deck
category: scenario
native_structure_mode: structured
summary: "주소와 연결선으로 시스템 흐름을 읽는 다크 테마"
keywords: ["주소 열","직각 연결선","호박색 신호"]
primary_color: "#F0BE73"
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
  mode: briefing
  visual_style: dark-tech
  delivery_purpose: presentation
placeholders:
  01_cover: ["{{TITLE}}","{{SUBTITLE}}"]
  02_agenda: ["{{TITLE}}","{{SUBTITLE}}","{{ITEM_1}}","{{ITEM_2}}","{{ITEM_3}}"]
  03_section: ["{{TITLE}}","{{SUBTITLE}}"]
  04_statement: ["{{TITLE}}","{{SUBTITLE}}"]
  05_two_column: ["{{TITLE}}","{{SUBTITLE}}"]
  06_card_grid: ["{{TITLE}}","{{SUBTITLE}}","{{STAGE_1}}","{{STAGE_2}}","{{STAGE_3}}"]
  07_chart: ["{{TITLE}}","{{SUBTITLE}}"]
  08_table: ["{{TITLE}}","{{SUBTITLE}}"]
  09_timeline: ["{{TITLE}}","{{SUBTITLE}}","{{PHASE_1}}","{{PHASE_2}}","{{PHASE_3}}"]
  10_closing: ["{{TITLE}}","{{SUBTITLE}}"]
---

# 신호 경로 — 디자인 사양

## I. Template Overview

기술 발표와 로드맵을 위한 어두운 덱이다. 왼쪽 주소 열에서 현재 화면의 역할을 확인하고 오른쪽의 직각 배선에서 처리 방향을 읽는다. 중요한 노드와 최신 수치에는 호박색을 쓴다. 예시는 가상의 작업 이벤트 수집 시스템이다.

## II. Color Scheme

| 역할 | HEX | 쓰임 |
|---|---|---|
| `canvas` | `#101A23` | 기본 지면 |
| `surface` | `#162833` | 벡터 도식과 설정 면 |
| `node` | `#1D3541` | 처리 노드와 선택 행 |
| `ink` | `#F0F6F5` | 제목과 주요 숫자 |
| `body` | `#D0DFE3` | 설명과 코드 값 |
| `muted` | `#A1BBC4` | 축·주소·캡션 |
| `rule` | `#304955` | 격자와 구분선 |
| `wire` | `#64818D` | 보조 연결선 |
| `accent` | `#F0BE73` | 활성 노드·경로·실측 강조 |

### 본문 및 데이터 글자 대비

sRGB 상대 명도를 기준으로 측정했다. 아래 조합은 일반 크기 텍스트의 WCAG AA 기준인 4.5:1 이상이다.

| 쓰임 | 전경 | 배경 | 대비 |
|---|---|---|---:|
| 제목 | `#F0F6F5` | `#101A23` | 16.08:1 |
| 일반 본문 | `#D0DFE3` | `#101A23` | 12.85:1 |
| 설정 면 본문 | `#D0DFE3` | `#162833` | 11.08:1 |
| 노드·강조 행 본문 | `#D0DFE3` | `#1D3541` | 9.37:1 |
| 주소·축 | `#A1BBC4` | `#101A23` | 8.73:1 |
| 설정 면 보조 글자 | `#A1BBC4` | `#162833` | 7.52:1 |
| 강조 행 보조 글자 | `#A1BBC4` | `#1D3541` | 6.36:1 |
| 활성 주소 | `#F0BE73` | `#101A23` | 10.32:1 |
| 활성 노드 | `#F0BE73` | `#1D3541` | 7.52:1 |

## III. Typography

설치된 Pretendard를 서체 이름으로 지정한다. 글자 크기의 단위는 1280 × 720 SVG의 px다.

| 굵기 | 서체 |
|---|---|
| 500�700 | `Pretendard` |

| 역할 | 크기 | 굵기 |
|---|---:|---:|
| 표지·장 제목 | 65–70 | 700 |
| 본문 제목 | 44 | 700 |
| 본문·도식 노드 | 22–25 | 500–700 |
| 우측 핵심 숫자 | 62–74 | 700 |
| 설정·표 값 | 20–23 | 500–700 |
| 주소·눈금·캡션 | 16–19 | 600–700 |

## IV. Signature Design Elements

- 주소는 x=49, 경계는 x=170, 본문은 x=224–1200에 둔다. 주소의 숫자와 라틴 문자에는 2.1px 자간을 적용하고 각 레이블의 시작점을 맞춘다.
- 연결선은 수평·수직으로 꺾는다. 원형 접점은 경로의 시작과 끝 또는 분기를 표시한다. 기본 배선은 청회색, 활성 경로는 호박색이다.
- 설정 예시는 키와 값을 서로 다른 고정 열에 놓는다. 모든 문자는 Pretendard를 사용한다. 배경색은 영역 구분에 사용하고 상태는 직접 레이블로도 표기한다.

## V. Page Roster

공용 Master는 신호 경로 (`relay-trace-master`)이다.

| SVG | Layout 키 | 선택기 표시명 | 구성과 쓰임 |
|---|---|---|---|
| `01_cover.svg` | `relay-cover` | 신호 경로 · 표지 | 제목 옆의 배선에서 이벤트 처리 흐름을 예고한다. |
| `02_agenda.svg` | `relay-agenda` | 신호 경로 · 목차 | 진단부터 전환 계획까지 세 개의 주소로 안내한다. |
| `03_section.svg` | `relay-section` | 신호 경로 · 장 구분 | 접점 하나를 크게 보여 주고 이 장에서 설명할 흐름을 연결한다. |
| `04_statement.svg` | `relay-statement` | 신호 경로 · 한 문장 | 작업 방식 변화와 최종 지연 시간을 크게 보여 준다. |
| `05_two_column.svg` | `relay-columns` | 신호 경로 · 구조와 설정 | 왼쪽 경로와 오른쪽 설정의 대응을 한 장에서 설명한다. |
| `06_card_grid.svg` | `relay-cards` | 신호 경로 · 단계 카드 | 세 단계가 맡는 역할을 각각의 처리 면에 적는다. |
| `07_chart.svg` | `relay-line` | 신호 경로 · 지연 추이 | 선 차트로 변경 단계별 95백분위 지연을 보여 준다. |
| `08_table.svg` | `relay-table` | 신호 경로 · 설정 비교 표 | 시험 조건과 처리 수치를 한 눈금으로 비교한다. |
| `09_timeline.svg` | `relay-roadmap` | 신호 경로 · 전환 로드맵 | 경로의 분기를 세 배포 단계와 연결한다. |
| `10_closing.svg` | `relay-closing` | 신호 경로 · 전환 결정 | 전환 승인에 필요한 다음 행동과 기준을 다시 보여 준다. |

## VII. Placeholder Overrides

제목·부제·핵심 본문과 독립 문구는 프런트매터에 정의한 슬롯에 입력한다. 차트의 눈금과 수치, 표의 행 데이터는 가상 예시다. 새 데이터를 넣을 때 도형의 크기·위치와 레이블을 함께 갱신한다.
