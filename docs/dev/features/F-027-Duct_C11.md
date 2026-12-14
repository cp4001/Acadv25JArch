# F-027 Duct_C11 — Duct_C1 외곽선 + aa 를 x1 까지 연장, bb/cc 탭 XData Tap

| 항목 | 값 |
|---|---|
| 상태 | 완료 |
| 규모 | S |
| 요청일 / 완료일 | 2026-12-02 / 2026-12-02 |
| 커밋 | `52e7c35` |
| Confluence | `18415618` (131081 하위), `131081` v29 `Duct_C11` 행 |

## 요청 (원문 그대로)

> [Image #2] Duct_C1  명령어 결과에서 노란색 outline  생성후  c1-x , x-b1 line은 제거하고 원래 Duct line 의  x 지점을 x1 으로 이동하고  c1-c2 b1-b2  line에는 Xdata Tap  속성를 지정하는 명령어 Duct_C11 을 작성한다.

## 명확화 (가정 — F-026 결정을 따름, 질문 없이 진행)

| 항목 | 적용 |
|---|---|
| x1 위치 | 그림대로 하부 마감선(PF–PG) 중앙 = `X − dirAA·yBot` (`yBot = max(Hbb,Hcc) + 200`) |
| "원래 Duct line" | aa — X측 끝점을 x1 로 이동 |
| XData `Tap` 값 | `"Tap"` (RegApp `Tap`, F-026 과 동일) |
| DuctTree 자동 적용 | 명령만 추가 — 자동 적용은 기존 `Duct_C1` 유지 (F-026 과 동일) |

## 범위

- 외곽선 9선·검증(E01–E08)·치수는 `Duct_C1` 과 동일
- 중심선: X–b1·X–c1 신규 없음 → b1–b2·c1–c2 신규(원본 XData 승계 + `Tap`="Tap") + bb/cc 원본 X측 끝점 b2/c2 / aa X측 끝점 x1
- 제외: `Duct_C1E` 변형, 자동 적용, 설계 문서 `건축\Duct-OutLine\DuctOutLine_Case_1.md`(사용자 유지 원본) 수정

## 계획

1. [x] `DuctC1Command` 에 `Duct_C11` 명령 + `tapMode` 분기 → 검증: 컴파일 오류 0
2. [x] Release 빌드(21:14)·설치파일 `JArchitecture_Setup_12_02.exe` 생성·실행
3. [x] `Duct_C11` 실행: 외곽선 9선, aa 가 x1 까지, X–b1·X–c1 공백, b1–b2·c1–c2 에 XData Tap 확인 (사용자)

## 변경 내역

| 파일 | 변경 |
|---|---|
| `Acadv25JArch/PipeDiaCalc/DuctC1Command.cs` | `[CommandMethod("Duct_C11")]` 추가, 공통 `Run(tapMode)`. public `TryApply`(6인자, DuctTree 가 호출)는 그대로 → private `TryApply(..., tapMode, ...)` 로 위임. tapMode: `ChecRegNames("Tap")` → b1–b2·c1–c2 생성 후 `SetXdata(Tap,"Tap")` + 되읽기 확인, `MoveEnd(bb→b2)`·`MoveEnd(cc→c2)`·`MoveEnd(aa→x1)`. `CreateBranchSegment` 가 생성 Line 반환 |
| `Acadv25JArch/CLAUDE.md` | `Duct_C11` 항목 추가 |
| `Acadv25JArch/architecture.md` | 14장 「Tree 분석 메인」 `Duct_C22` 아래 `Duct_C11` 행 추가 |

## 검증 결과

- [x] 컴파일 (Release, 임시 출력 폴더 — AutoCAD 실행 중, 오류 0)
- [x] Release 빌드 (오류 0) · 설치파일 `JArchitecture_Setup_12_02.exe` 생성·실행
- [x] 실제 실행 확인 — 사용자 보고 "Duct_c11 잘되." (2026-12-02, 항목별 확인 내역은 받지 않음)

## 후속 · 남은 일

- 설계 문서 `DuctOutLine_Case_1.md` 에 C11 추가 여부 — 사용자 결정 (사용자 유지 원본, 수정 안 함)
