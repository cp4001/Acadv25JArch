# 현재 상태 (2026-12-24)

| 항목 | 내용 |
|---|---|
| 진행 중 | [F-007](features/F-007-Duct_ToRevit.md) `Duct_ToRevit` — `master` 병합. 실연동 미확인 |
| 마지막 한 일 | 2026-12-24: F-033 DuctOutLine 탭 Line → 분기 덕트 Line 병합, F-034 `Duct_EE2` + 트리 자동 적용 (설치파일 `JArchitecture_Setup_12_24.exe` 17:04, **실행 확인 완료(사용자)**) → 브랜치 `DuctOutline` 을 `master` 로 병합. 2026-12-24: F-032 `Duct_C2E2` 명령 (`DuctC2ECommand.cs` — Duct_C2E 외곽선 + 중심선 한 줄, 트리 패턴명 `Duct_C2E2`, 설치파일 `JArchitecture_Setup_12_24.exe` 16:14, **실행 확인 완료(사용자)**). 2026-12-24: F-031 DuctTree DuctOutLine — `Duct_C1`→`Duct_C11`, `Duct_C2`→`Duct_C22`, `Duct_C2E` 한 줄(aa·bb B2, cc c1) (`DuctTreeOutlineCommand.cs`·`DuctC1/C2/C2ECommand.cs`, 브랜치 `DuctOutline`, 설치파일 `JArchitecture_Setup_12_24.exe` 15:31, **실행 확인 완료(사용자)**). 2026-12-24: F-030 `RoomAA` 장비 탭 풍량 기본값 = 선택 실 총풍량 (`RoomEquipForm.cs`, 설치파일 `JArchitecture_Setup_12_24.exe` 14:35, **실행 확인 완료(사용자)**). 2026-12-24: 사용자가 `Acadv25JArch/Blocks/JArch_Blocks.dwg` 수정 (14:07 저장 후 14:32 재저장, 최종 75,313 바이트, 변경 내용 미확인 — accoreconsole DXFOUT 응답 없음) → `26f1541` 커밋, 설치파일 12_24 에 포함. 2026-12-14: F-007 재개 — `F-007` 에 `master` 병합(문서 충돌 6개 해결) 후 `master` 로 병합(`a68bc90`), 설치파일 `JArchitecture_Setup_12_14.exe` 20:21 생성·실행 (실연동 미확인). 2026-12-09: F-029 `Insert_Diffuser_Bypoly` 블럭 없는 항목만 건너뛰고 계속 + 사용자가 `JArch_Blocks.dwg` 에 NZC~BLD 블럭 추가 (설치파일 `JArchitecture_Setup_12_09.exe` 20:37, **실행 확인 완료(사용자)**). 2026-12-02: F-028 RoomAA 장비 탭 디퓨져 9종(+NZC·NZW·NZP·TLD·BLD, 라인은 타입-3·4 콤보 → `TLD-1S-W19`) + 선정표 노즐·라인 행 (`DiffuserInsertCommand.cs`·`RoomEquipForm*`, 설치파일 23:38, **실행 확인 완료(사용자)**). 2026-12-02: F-027 `Duct_C11` 완료 (`DuctC1Command.cs` — Duct_C1 외곽선 + aa 를 x1(하부 마감선 중앙)까지, bb/cc 탭 b1–b2·c1–c2 XData `Tap`="Tap", 설치파일 `JArchitecture_Setup_12_02.exe` 21:14, **실행 확인 완료(사용자)**). 2026-12-02: F-026 `Duct_C22` 완료 (`DuctC2Command.cs` — Duct_C2 외곽선 + aa·bb B2 연결, cc 탭 c1–c2 XData `Tap`="Tap", 설치파일 `JArchitecture_Setup_12_02.exe`, 실행 결과 기록 없음). 2026-12-01: F-025 `RoomAA` 겹친 Poly 의 Spec Text 를 면적 최소 실에만 귀속(`LoadEquip`·`AddSpecText`, 설치파일 `JArchitecture_Setup_12_01.exe` 19:19, 실행 결과 기록 없음). 2026-12-01: F-024 `RoomAA` 실명 클릭 시 Poly extents 중심에 임시 Circle(TransientManager, 빨강, 반지름 = extents 대각선/6) 완료 (`RoomEquipForm.cs`, 설치파일 `JArchitecture_Setup_12_01.exe`, 실행 결과 기록 없음). 2026-11-28: F-023 `To_Floor` 정비 완료 (`RoomCalc.cs`, 취소 시 중단·안내문·기록 개수, 설치파일 `JArchitecture_Setup_11_28.exe`, 실행 결과 기록 없음). 2026-11-24: F-022 DUCTTREE XData `Duct`="D"·`Spec`="{a}*{b}" 완료 (Apply·`Duct_Edit`·엘보 중심선 Arc 전체 승계, 설치파일 `JArchitecture_Setup_11_24.exe`, 실행 결과 기록 없음). 2026-11-23: F-021 PLVM 줌 수정 완료 (`ZoomToEntities` DCS 변환 + 노드 클릭 판정, 설치파일 `JArchitecture_Setup_11_23.exe`, 실행 확인 완료). 2026-11-20: F-020 `Duct_Edit` 완료 (`DuctTreeCommand.cs`, 설치파일 `JArchitecture_Setup_11_20.exe`, 실행 결과 기록 없음). 2026-11-17: `ss1` F-019 (SelectAll 전체 탐색 + Editor 선택 Transaction 밖, 설치파일 `JArchitecture_Setup_11_17.exe`). 2026-11-16: `RoomAA` F-014·F-015 (실행 확인 완료), `CSS` F-016~018. F-016~019 는 설치까지, 실행 결과 기록 없음 |
| 다음 할 일 | F-007: 설치본 재설치 → Revit 2024(JRevit `240716New` 수신기) + AutoCAD 2025 에서 `Duct_ToRevit` 실연동 확인. F-025·F-026 실행 확인, `Diffuser_Summary`·팬코일 (backlog). 그 외 사용자 지시 대기. 후보는 아래 「다음 후보」·backlog (`ss1` XData·레이어·Arc/Poly, `CSS`/`ss1` 대형 도면 속도) |
| 막힌 점 | 없음 |
| 커밋 상태 | F-031~F-034 커밋(`dc02be0`·`e43fd2d`·F-034 문서 커밋) 후 `DuctOutline` → `master` 병합, **미푸시**. 이전: (`master` 최신 `cd6b906` = origin). 2026-12-24: F-030 `c3bc8c0`·`2b0498a`, `JArch_Blocks.dwg` 사용자 수정본 `26f1541`(14:32 저장, 75,313 바이트, 변경 내용 미확인), CLAUDE.md `cd6b906`. 이전: F-007 병합 `a68bc90`, F-029 `2c72bd0`·`698b3fe`. Confluence: F-030 `27852801` (131081 하위, 2026-12-24) · `131081` v31 (F-029 Bypoly 행) · InsertDiffuser `66025` v8 · F-026 `18219029` · F-027 `18415618` · F-028 `18644993` · F-016 `13074433` · F-017 `13107201` · F-018 `13139969` · F-019 `13238273` · F-020 `14516226` · F-021 `15237121` · PolyViewManager `66058` v4 |

## 다음 후보

| 후보 | 출처 | 메모 |
|---|---|---|
| `RoomAA` 장비 종류 확장 (디퓨져 외 FCU 등) | F-013 후속 | `txtEqKind` 는 ReadOnly "디퓨져" 고정 |
| `Insert_Diffuser_Bypoly` 로 RoomAA 가 만든 Text 배치 확인 | F-013 | 미확인 — 형식은 `Diffuser_Spec` 과 같아 동작 예상 |
| Poly Leaf 대응 (`Insert_Duct_Size`·`Duct_tag`·`Insert_UpDn`·`Duct_ToRevit`) | F-008 backlog | |

## RoomAA 분석에서 나온 점 (2026-11-16, 미결정 — 사용자가 고르면 F 등록)

코드 읽기로 찾은 것이고 실행 확인은 안 함.

| # | 내용 | 위치 |
|---|---|---|
| 1 | RoomText 가 MiddleCenter 등 정렬이면 Spec Text X 가 어긋날 수 있음 — `Position` 대신 `AlignmentPoint` 기준 필요 | `RoomEquipForm.cs` `AddSpecText` |
| 2 | 명령 실행만으로 XData `" "` 생성 → 도면 수정·Undo 기록 (F-012 요청대로, 의도된 동작) | `RoomAACommand.cs` |
| 3 | Poly 선택(`GetEntityByTpye`)이 Transaction 안 — 프로젝트 규칙(Editor 선택은 밖)과 다름, 현재 문제 없음 | `RoomAACommand.cs` |
| 4 | ~~Poly 가 겹치면 같은 Spec Text 가 두 실에 표시·쌓기 기준에 포함~~ → F-025 (가장 작은 실에 귀속) | `LoadEquip` / `AddSpecText` |
| 5 | 풍량 칸: `LoadEquip` 은 파싱값 `sp.Cfm`, +ADD 는 입력 텍스트 → 표기 차이 가능 | `RoomEquipForm.cs` |
| 6 | 폼 열린 채 도면 닫으면 `_doc` 참조로 예외 가능 (미확인) | `RoomEquipForm` |

## RoomAA 코드 지도

| 위치 | 내용 |
|---|---|
| `RoomEquip/RoomAACommand.cs` | 명령 `RoomAA`, `RoomRow`(No·Name·Floor·Heat·Cool·RoomQ·Etc·Handle), `LoadKeys`(Floor 는 미포함 — 읽기 전용) |
| `RoomEquip/RoomEquipForm.cs` | 생성자(그리드·콤보 채움 → `LoadEquip`, `dgvRoom.CellClick` 연결) · `dgvRoom_CellClick`(실명 열 → Poly extents 중심 `ZoomCenter`) · `btnEqAdd_Click` → `AddSpecText`(LockDocument, Commit 후 `FlushGraphics`+`UpdateScreen`) · `btnSave_Click`(4값 저장, 열 위치 `colHeat.Index + i`) |
| `RoomEquip/RoomEquipForm.Designer.cs` | 사용자가 VS 에서 편집 — 재생성 금지. 실 탭 열: `colNo`·`colName`·`colFloor`·`colHeat`·`colCool`·`colRoomQ`·`colEtc` |
| `PipeDiaCalc/DiffuserInsertCommand.cs` | 공유: `Types`·`SystemTypes`·`SpecText`·`TryParseSpec`·`IsInsidePoly`·`SpecColorIndex`·`SpecObliqueDeg` |
| `CadFunction.cs` `ZoomExtensionMethods` | `ZoomCenter`(배율 유지 Pan)·`Zoom`·`ZoomToEntities` — 재사용 |

## 재개 시 알아둘 것

| 항목 | 내용 |
|---|---|
| RoomEquipForm Designer | 사용자가 VS 에서 배치를 고침 → **재생성 금지, Edit 로 최소 추가**. 이벤트 연결은 생성자에서 |
| 테스트 절차 | AutoCAD 종료 → `dotnet build Acadv25JArch\Acadv25JArch.csproj -c Release` → `ISCC JArchitecture_Setup\JArchitecture_Setup.iss` → 설치 → 실행. **창을 닫아도 `acad.exe` 가 남는 경우**(2026-12-24, 창 제목 없음·~1GB): `Stop-Process -Force`·`taskkill /F` 는 실패/무효, WMI `Invoke-CimMethod -Query "SELECT * FROM Win32_Process WHERE Name='acad.exe'" -MethodName Terminate` 로 종료됨 → `tasklist` 로 확인 |
| Confluence 갱신 | `131081` 은 본문이 커서 html 결과가 파일로 저장됨 → 스크립트로 해당 `data-local-id` 문단 추출·수정 → `replaceNode` → markdown 으로 다시 받아 원본 행과 대조. RoomAA 문단 id `749e001c7fc6` |
| F-012 리셋 이슈 | 재실행 시 값이 `" "` 로 덮이던 현상 — 원인 미확정, 이후 재발 없음. 재발 시 XData 원본 덤프 진단부터 (F-012 「참고」) |
| 설치파일 | 최신 `JArchitecture_Setup_12_24.exe` (2026-12-24 14:35) = F-030 + `JArch_Blocks.dwg` 14:32 수정본 포함, 설치·실행 확인(사용자) |
| F-007 | `master` 에 병합됨(`a68bc90`) — 남은 일은 실연동 확인뿐. 문서 `docs/dev/features/F-007-Duct_ToRevit.md`. JRevit 쪽은 `240716New` 브랜치 |
| 확정 규칙 | DuctTree Poly 는 Leaf 전용, Root 와 같은 레이어만 추적. Root/Mid 는 Line 만. RoomAA 장비 행 삭제 기능은 만들지 않음 |
| AddinManager | XData 쓰는 명령은 실행 전 `(arxload "C:/Jarch25/JArchXData.arx")` 필요 |
| 브랜치 | `master` 가 최신 (`DuctOutline`·`F-007` 브랜치는 병합 완료 상태로 남아 있음) |

**재개 프롬프트:** "/devlog resume" (F-007 은 "F-007 재개")
