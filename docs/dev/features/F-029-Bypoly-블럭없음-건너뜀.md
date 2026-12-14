# F-029 Insert_Diffuser_Bypoly — 블럭 없는 항목만 건너뛰고 계속

| 항목 | 값 |
|---|---|
| 상태 | 완료 |
| 규모 | S |
| 요청일 / 완료일 | 2026-12-09 / 2026-12-09 |
| 커밋 | `2c72bd0` (코드·문서), `698b3fe` (블럭 도면) |
| Confluence | `131081` v31 (Bypoly 행), InsertDiffuser `66025` v8 (§8 ③) |

## 요청 (원문 그대로)

> INsert_diffuser_byPoly 에서 해당 블럭이 없으면 해당블럭 없음을 command line에 표시 하고 하음 대상을 실행

## 범위

- 전: 블럭 정의를 `JArch_Blocks.dwg` 에서 가져오다 하나라도 실패하면 명령 전체 종료 (블럭이 있는 Type 도 배치 안 됨)
- 후: 실패한 블럭은 `JArchBlockLibrary.Import` 가 이유 출력(`[오류] 참조 도면에 'JArch_NZC_ST' 블럭이 없습니다`) → 그 블럭을 쓰는 Spec 항목마다 `[건너뜀] 2600,NZC,SA,3 — 블럭 'JArch_NZC_ST' 없음` 출력 후 다음 항목 배치. 끝에 `N개 항목 배치 완료, M개 건너뜀 (블럭 없음).`
- 참조 도면 파일 자체가 없을 때도 같은 경로(모든 항목 건너뜀)

## 계획

1. [x] `Cmd_InsertDiffuserByPoly` 3·4단계 수정 → 검증: 컴파일 오류 0
2. [x] Release 빌드(20:37)·설치파일 `JArchitecture_Setup_12_09.exe` 생성 (블럭 도면 `JArch_Blocks.dwg` 20:34 수정본 포함 — 사용자가 NZC~BLD 블럭 추가)
3. [x] 실행: 블럭 없는 Type 이 섞인 실 → 있는 Type 만 배치, 건너뜀 메시지 (사용자)

## 변경 내역

| 파일 | 변경 |
|---|---|
| `Acadv25JArch/PipeDiaCalc/InsertDiffuser.md` | §8 실행 순서 ③ — 블럭 없으면 해당 항목만 건너뜀 |
| `Acadv25JArch/architecture.md` | `Insert_Diffuser_Bypoly` 행에 F-029 |
| `Acadv25JArch/PipeDiaCalc/DiffuserInsertCommand.cs` | Import 실패 블럭을 `missing` 에 모으고 계속, 배치 루프에서 해당 항목 `[건너뜀]` 출력·`skipped` 집계, 완료 메시지에 건너뜀 개수 |

## 검증 결과

- [x] 컴파일 (Release, 임시 출력 폴더, 오류 0)
- [x] Release 빌드 (오류 0) · 설치파일 `JArchitecture_Setup_12_09.exe` 생성·실행
- [x] 실제 실행 확인 — 사용자 보고 "잘 되었어" (2026-12-09, 블럭 추가한 도면으로 확인 — 건너뜀 경로를 따로 확인했는지는 받지 않음)

## 후속 · 남은 일

- `InsertDiffuser.md` §8 「실행 순서」 ③ 갱신 — 완료
- 블럭 도면 `JArch_Blocks.dwg` 에 `JArch_NZC_ST`~`JArch_BLD_ST` 추가 (사용자, 2026-12-09) — 별도 커밋
