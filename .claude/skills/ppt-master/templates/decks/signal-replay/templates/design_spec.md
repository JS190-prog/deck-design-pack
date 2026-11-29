---
template_id: signal-replay
deck_id: signal-replay
kind: deck
category: scenario
native_structure_mode: structured
summary: "자전거 보관소의 잠금 확인 지연을 시간축, 설정 변경, 재현 결과로 설명하는 기술 발표 덱입니다."
keywords: ["재생","눈금","응답"]
primary_color: "#FFA351"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
page_count: 8
defaults:
  mode: pyramid
  delivery_purpose: presentation
placeholders:
  01_cover: ["{{TITLE}}"]
  02_lead: ["{{TITLE}}"]
  03_detail: ["{{TITLE}}"]
  04_figure: ["{{TITLE}}"]
  05_record: ["{{TITLE}}"]
  06_register: ["{{TITLE}}"]
  07_analysis: ["{{TITLE}}"]
  08_closing: ["{{TITLE}}"]
---

# 신호 재생 디자인 사양

## I. Template Overview

자전거 보관소의 잠금 확인 지연을 시간축, 설정 변경, 재현 결과로 설명하는 기술 발표 덱입니다.

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#151419` |
| `surface` | `#24212A` |
| `ink` | `#F4F0F8` |
| `body` | `#DFD8E5` |
| `muted` | `#ABA2B4` |
| `rule` | `#4E4658` |
| `accent` | `#FFA351` |
| `mark` | `#A6D5B2` |

### 본문 대비

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | surface | 14.08:1 |
| ink | canvas | 16.29:1 |
| body | canvas | 13.17:1 |
| muted | canvas | 7.47:1 |
| accent | canvas | 9.26:1 |
| body | surface | 11.38:1 |
| accent | surface | 8.00:1 |
| canvas | accent | 9.26:1 |
| canvas | ink | 16.29:1 |
| mark | canvas | 11.15:1 |
| mark | surface | 9.64:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–900 | `Pretendard` |

본문 / 장 제목 / 전시 제목 크기 · 20–28 / 38–56 / 94–168 px

## IV. Layout & Spacing

재생 위치를 찍는 주황 세로선과 눈금을 각 면에 적용합니다.
미드나이트 패널의 프로젝트 요약과 달리, 요청을 재생하는 세로 커서가 분석 페이지의 위치와 순서를 정합니다.

## V. Page Roster

| 파일 | 장 | 조판 |
|---|---|---|
| `01_cover.svg` | 재생 눈금 표지 | 검은 화면을 관통하는 눈금의 180 ms 위치에서 보관소 지연 분석을 엽니다. |
| `02_lead.svg` | 게이트에서 저장까지 | 세 시스템을 삼각 동선에 두고 잠금 요청과 확인 회신을 구별합니다. |
| `03_detail.svg` | 요청 한 건의 지연 분해 | 48, 132, 180 ms 경계에서 인증·잠금·기록의 누적 시간을 읽습니다. |
| `04_figure.svg` | 기록 처리 설정 전환 | 가운데 경계선의 왼쪽에는 기존 값, 오른쪽에는 변경 값과 분리된 단계를 둡니다. |
| `05_record.svg` | 응답 개선 수치 전면 | 한 건의 기록 대기 48 ms가 응답 경로에서 빠졌음을 큰 숫자와 절단선으로 표현합니다. |
| `06_register.svg` | 재현 부하 곡선 | 편집 가능한 꺾은선 두 개로 같은 부하에서 개선 전후의 상위 5% 경계를 확인합니다. |
| `07_analysis.svg` | 경계 조건 재현표 | 응답 지연뿐 아니라 기록 누락과 밀린 이력의 처리 시간도 함께 판정합니다. |
| `08_closing.svg` | 배포 중지선 | 3개 시간 구간의 관측 행동과 배포를 중지할 응답 기준을 연결합니다. |
