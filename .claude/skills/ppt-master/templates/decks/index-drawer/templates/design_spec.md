---
template_id: index-drawer
deck_id: index-drawer
kind: deck
category: scenario
native_structure_mode: structured
summary: "기증 사진을 분류 탭과 접수 봉투에 배치하고 등록·열람 기준을 인계하는 기록물 덱입니다."
keywords: ["색인","탭","목록"]
primary_color: "#3D6748"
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

# 색인 서랍 디자인 사양

## I. Template Overview

기증 사진을 분류 탭과 접수 봉투에 배치하고 등록·열람 기준을 인계하는 기록물 덱입니다.

## II. Color Scheme

| 역할 | HEX |
|---|---|
| `canvas` | `#F7F2E3` |
| `surface` | `#E5E1D3` |
| `ink` | `#303B33` |
| `body` | `#415046` |
| `muted` | `#536354` |
| `rule` | `#B9BDA8` |
| `accent` | `#3D6748` |
| `mark` | `#A6BC86` |

### 본문 대비

| 전경 | 배경 | 대비 |
|---|---|---:|
| ink | surface | 8.92:1 |
| ink | canvas | 10.43:1 |
| body | canvas | 7.63:1 |
| muted | canvas | 5.72:1 |
| accent | canvas | 5.81:1 |
| body | surface | 6.52:1 |
| accent | surface | 4.96:1 |
| canvas | accent | 5.81:1 |
| canvas | ink | 10.43:1 |
| ink | mark | 5.65:1 |

## III. Typography

| 굵기 | 서체 |
|---|---|
| 500–900 | `Pretendard` |

본문 / 장 제목 / 전시 제목 크기 · 21–30 / 49–57 / 72–126 px

## IV. Layout & Spacing

분류 코드가 꽂히는 측면 탭과 펼쳐진 사진 접수 봉투을 각 면에 적용합니다.
여백을 두른 폴리오와 달리 사진 봉투의 탭과 접수 번호를 분류, 결손 확인, 열람 판단에 재사용합니다.

## V. Page Roster

| 파일 | 장 | 조판 |
|---|---|---|
| `01_cover.svg` | 겹친 접수 봉투 표지 | 겹친 분류 봉투에서 기록 사진과 접수 탭이 각각 드러난다. |
| `02_lead.svg` | 분류 탭과 등록번호 | 코드의 시작·중간·끝을 접수 표본 위에 크게 벌려 놓는다. |
| `03_detail.svg` | 거리 기록 표본 확대 | 한 장의 확대 사진과 촬영 단서, 등록 상태를 비대칭으로 놓는다. |
| `04_figure.svg` | 나란한 세 접수 띠 | 서랍의 분류 탭에 편집형 막대와 원본 수량을 붙인다. |
| `05_record.svg` | 접수부 펼침과 필수 칸 | 책등의 선을 가운데 접어 두고 접수 목록을 편집형 표로 펼친다. |
| `06_register.svg` | 결손 메모와 재확인 경로 | 접수 표본에서 결손 사유를 빼어 확인할 사람과 서로 다른 경로로 잇는다. |
| `07_analysis.svg` | 열람 가능 수량 스탬프 | 공개 가능한 수량을 도장처럼 크게 두고 보류 사유 두 가지를 아래에 봉인한다. |
| `08_closing.svg` | 닫는 서랍과 다음 작업 | 한 줄 손잡이 아래 다음 조회에 필요한 책임자와 날짜를 남긴다. |
