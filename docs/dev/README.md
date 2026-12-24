# JArchitecture (Acadv25JArch) 개발 기록

AutoCAD 2025 .NET 플러그인 — 건축 실·면적 집계, 급수/FCU 배관 Tree 관경 결정, Duct Tree·외곽선, 디퓨저·댐퍼 배치. 설치·라이선스·보조 도구 포함.

- 현재 위치: [STATE.md](STATE.md) · 설계 결정: [DECISIONS.md](DECISIONS.md) · 보류: [backlog.md](backlog.md)
- 커밋 규칙: `[F-NNN] 요약` → `git log --grep "F-NNN"` 으로 기능별 조회
- 명령어 상세는 `Acadv25JArch\architecture.md`, 기술 상세는 기능별 md·Obsidian `LineTree` (이 폴더는 진행·이력)

## 기능 이력

| ID | 제목 | 규모 | 요청일 | 완료일 | 상태 |
|---|---|---|---|---|---|
| [F-000](features/F-000-기준선.md) | devlog 이관 기준선 | — | 2026-10-15 | 2026-10-15 | 기준선 |
| [F-001](features/F-001-Insert_UpDn.md) | Insert_UpDn — 덕트 교차점 UpDn 블럭 배치 | S | 2026-10-28 | 2026-10-28 | 완료 |
| [F-002](features/F-002-Insert_Damper-검증순서.md) | Insert_Damper — 검증 후 블럭 Import, Line 길이 검사 | S | 2026-10-28 | 2026-10-28 | 완료 |
| [F-003](features/F-003-Insert_UpDn_All.md) | Insert_UpDn_All — 선택 Line 그룹 교차점 UpDn 일괄 배치 | S | 2026-10-28 | 2026-10-28 | 완료 |
| [F-004](features/F-004-Insert_Duct_Size.md) | Insert_Duct_Size — Tree Line 중앙에 axb 사이즈 Text | S | 2026-10-29 | 2026-10-29 | 완료 |
| [F-005](features/F-005-Duct_tag.md) | Duct_tag — 지시선 + 덕트 사이즈 Text 태그 | S | 2026-10-29 | 2026-10-29 | 완료 |
| [F-006](features/F-006-Duct_tag-크기조정.md) | Duct_tag — 글자 0.8a, 수평 꺾은선 a/2, 글자 앞 공백 | S | 2026-10-29 | 2026-10-29 | 완료 |
| [F-007](features/F-007-Duct_ToRevit.md) | AutoCAD → Revit 덕트 생성 (Duct_ToRevit) | M | 2026-11-06 | | 진행중 (master 병합 2026-12-14, 실연동 미확인) |
| [F-008](features/F-008-DuctTree-Poly-Leaf.md) | DuctTree Leaf 단 Polyline 지원 | M | 2026-11-07 | 2026-11-07 | 완료 |
| [F-009](features/F-009-To_Group-Poly.md) | To_Group — Poly 지원, 미리 선택 반영 | S | 2026-11-07 | 2026-11-07 | 완료 |
| [F-010](features/F-010-Duct-Size-Group.md) | Insert_Duct_Size·Duct_tag — XData Group 표시 | S | 2026-11-07 | 2026-11-07 | 완료 |
| [F-011](features/F-011-To_Group-Tree필터.md) | To_Group — XData Tree 선택 필터 | S | 2026-11-07 | 2026-11-07 | 완료 |
| [F-012](features/F-012-RoomAA.md) | RoomAA — 실/장비 탭 Form (실 탭) | M | 2026-11-07 | 2026-11-07 | 완료 |
| [F-013](features/F-013-RoomAA-장비탭.md) | RoomAA 장비 탭 — +ADD 로 Diffuser Spec Text 생성 | M | 2026-11-13 | 2026-11-13 | 완료 |
| [F-014](features/F-014-RoomAA-층열.md) | RoomAA 실 탭 — 층(colFloor) 열, XData Floor 읽기 전용 | S | 2026-11-16 | 2026-11-16 | 완료 |
| [F-015](features/F-015-RoomAA-실명클릭-Pan.md) | RoomAA 실 탭 — 실명 클릭 시 Poly 화면 중앙 이동(배율 유지) | S | 2026-11-16 | 2026-11-16 | 완료 |
| [F-016](features/F-016-CSS-XData필터제거.md) | CSS — XData 필터 제거, 1개 선택 후 바로 진행 | S | 2026-11-16 | 2026-11-16 | 완료 |
| [F-017](features/F-017-CSS-레이어제한.md) | CSS — 시작 Entity 와 같은 레이어만 추적 | S | 2026-11-16 | 2026-11-16 | 완료 |
| [F-018](features/F-018-CSS-전체탐색-양방향T분기.md) | CSS — 화면 밖 체인 추적(SelectAll) + T분기 양방향 | S | 2026-11-16 | 2026-11-16 | 완료 |
| [F-019](features/F-019-ss1-전체탐색-Transaction밖선택.md) | ss1 — 화면 밖 Base 처리(SelectAll) + Editor 선택 Transaction 밖 | S | 2026-11-17 | 2026-11-17 | 완료 |
| [F-020](features/F-020-Duct_Edit.md) | Duct_Edit — 덕트 Line 1개 선택 후 a·b 수정 | S | 2026-11-20 | 2026-11-20 | 완료 |
| [F-021](features/F-021-PLVM-줌-수정.md) | PLVM 줌 수정 — ZoomToEntities DCS 변환 + 노드 클릭 판정 확대 | S | 2026-11-23 | 2026-11-23 | 완료 |
| [F-022](features/F-022-DuctTree-Duct-Spec-XData.md) | DUCTTREE Apply — XData `Duct`="D"·`Spec`="{a}*{b}" 추가 | S | 2026-11-23 | 2026-11-24 | 완료 |
| [F-023](features/F-023-To_Floor-정비.md) | To_Floor 정비 — 취소 시 중단, 안내문, 기록 개수 | S | 2026-11-28 | 2026-11-28 | 완료 |
| [F-024](features/F-024-RoomAA-실명클릭-임시원.md) | RoomAA 실명 클릭 — Poly 중심에 임시 Circle 표시 | S | 2026-12-01 | 2026-12-01 | 완료 |
| [F-025](features/F-025-RoomAA-겹친-Poly-Spec-귀속.md) | RoomAA — 겹친 Poly 의 Spec Text 를 가장 작은 실에만 귀속 | S | 2026-12-01 | 2026-12-01 | 완료 |
| [F-026](features/F-026-Duct_C22.md) | Duct_C22 — Duct_C2 외곽선 + aa 를 B2 까지 연장, cc 탭(c1–c2) XData Tap | S | 2026-12-02 | 2026-12-02 | 완료 |
| [F-027](features/F-027-Duct_C11.md) | Duct_C11 — Duct_C1 외곽선 + aa 를 x1 까지 연장, bb/cc 탭 XData Tap | S | 2026-12-02 | 2026-12-02 | 완료 |
| [F-028](features/F-028-RoomAA-디퓨져-타입-확장.md) | RoomAA 장비 탭 — 디퓨져 타입 확장(노즐·라인) + 선정표 추가 | M | 2026-12-02 | 2026-12-02 | 완료 |
| [F-029](features/F-029-Bypoly-블럭없음-건너뜀.md) | Insert_Diffuser_Bypoly — 블럭 없는 항목만 건너뛰고 계속 | S | 2026-12-09 | 2026-12-09 | 완료 |
| [F-030](features/F-030-RoomAA-풍량-기본값.md) | RoomAA 장비 탭 — 풍량 기본값 = 선택 실 총풍량 | S | 2026-12-24 | 2026-12-24 | 완료 |
| [F-031](features/F-031-DuctOutLine-C11-C22.md) | DuctTree DuctOutLine — Duct_C1→Duct_C11, Duct_C2→Duct_C22 | S | 2026-12-24 | 2026-12-24 | 완료 |
| [F-032](features/F-032-Duct_C2E2.md) | `Duct_C2E2` 명령 — Duct_C2E 중심선 한 줄 버전 | S | 2026-12-24 | 2026-12-24 | 완료 |
| [F-033](features/F-033-탭Line-병합.md) | DuctTree DuctOutLine — 탭 Line 을 덕트 Line 과 1개로 병합 | S | 2026-12-24 | 2026-12-24 | 완료 |
| [F-034](features/F-034-Duct_EE2.md) | `Duct_EE2` 명령 + DuctTree 자동 적용 — Duct_EE 중심선 한 줄 | S | 2026-12-24 | 2026-12-24 | 완료 |

## 이관 전 이력

git log (2025-08-26 ~ 2026-10-13, 402 커밋) 주제별 요약. 기준선: [F-000](features/F-000-기준선.md)

| 기간 | 주제 | 대표 커밋 |
|---|---|---|
| 2025-08 | 저장소 생성, 레이어 상태 저장, 면적 복제(CloneToAreaCalc), 블럭 카운트·Entity 복사 | `2d8ed02` `afb4bfc` `cf069be` |
| 2025-09 | 경계 추적(TB/TB1/TB_rr), 라인 그룹핑·센터라인, 벽 라인 정리, 룸폴리 계산, 방향 분석, 블럭 Explode | `7b450d1` `24a27d2` `faabe7f` `7736a4e` |
| 2025-10 | 방위각·교차 판정 정비, Polyline Boolean, 라인선택→폴리 | `5e1308c` `725ba57` `eeadbe0` |
| 2025-11 | 가시성·거리 연산 확장, 클릭 선택, 내부 경계 추적, 층고·외벽·북쪽 벡터 기반 실 집계 | `9149cd9` `3a0d519` `e7fc673` `859ac68` |
| 2025-12 | ConvexHull, 실별 창·문·외벽 집계(RoomPart), Excel 출력(CLTD·영문), 급수관경 WinForm 도구 | `004b380` `bd2a6b8` `d73dad6` `f25c6c3` |
| 2026-01 ~ 02 | LineTree 를 PipeLoad 에 병합, 라이선스 날짜 체크(C++), Excel 시트 정비 | `031e47f` `a45b351` `8ced385` |
| 2026-04 | DiaTree·DiaNote, LineTree 개선, 급수 관경 결정 로직, FcuLineTree, SusDia, Overrule 폴더 정리 | `8386b40` `a0f44ca` `6bca262` `ece078a` |
| 2026-05 | LineTree Root/Mid/Leaf·총부하 기록, DuctSizing·DuctTree, CMHT·PWD, 리본·팔레트, Ainit | `a7332cd` `6066399` `31d3120` |
| 2026-06 ~ 07 | Duct 외곽선 Case1/2·Elbow, Duct_C1/C2/E/EE, DuctTree Outline Form, CommandUtil(CSS·SCL·T3·EC·ss1) | `c451b40` `79be1fd` `93fe758` `bc5976f` `39a717c` |
| 2026-08 | LPMT, Duct_Etv, DuctTree Leaf Fence 선택, XData·라이선스 C++ arx 전환, DuctOutline 버튼 | `8e99d30` `2f3951e` `2892f96` `8ce9480` |
| 2026-09 | Supabase 라이선스, Duct_C1E/C2E, To_RoomCFM·TTG CFM, Insert_Diffuser/Spec, JArch_Blocks.dwg, PolyView | `5e534d8` `26b6105` `d2174c0` `8f9f9eb` `767dacf` |
| 2026-10 | Diffuser_Summary, PolyView 정비, 인스톨러 블럭 도면 원본 패키징, Insert_Damper 속성 | `1f9bad2` `e43ff28` `f61e4c5` `c06af58` |
