# F-026 Duct_C22 — Duct_C2 외곽선 + 중심선 단순화(aa 연장·cc 탭)

| 항목 | 값 |
|---|---|
| 상태 | 완료 |
| 규모 | S |
| 요청일 / 완료일 | 2026-12-02 / 2026-12-02 |
| 커밋 | `ae5b04d` |
| Confluence | `18219029` (131081 하위) |

## 요청 (원문 그대로)

> Duct_c2 에서 [Image #1] 노란색 Outline  생성후 x-b1  b1-b2 2개의 line은 제거하고 원본 Dcut line x 지점을 b2 로 연장한다.   x-c1 line은 제거하고 c1-c2 line(탭용) line에는 Xdata Tap 속성을 설정한다.    이 방식의 명령어를 Duct_c22 로 작성해줘.

## 명확화

| 질문 | 답 |
|---|---|
| XData `Tap` 값 | `"Tap"` (RegApp `Tap`) |
| DuctTree 「DuctOutLine」 자동 적용 | **명령만 추가** — 자동 적용은 기존 `Duct_C2` 유지 |
| "원본 Duct line" | aa(기준선) — X측 끝점을 B2 로 연장 (bb 는 기존대로 B2 에서 시작) |

## 범위

- 외곽선 10선·검증(E01~E10)·치수는 `Duct_C2` 와 동일
- 중심선: X–B1·B1–B2 신규 없음 → aa X측 끝점 B2 로 이동 / cc: X–c1 없음, c1–c2 신규(cc XData 승계 + `Tap`="Tap") + 원본 X측 끝점 c2
- 제외: `Duct_C2E` 변형, 자동 적용, 설계 문서 `건축\Duct-OutLine\Duct_OutLine_Case2.md`(사용자 유지 원본) 수정

## 계획

1. [x] `DuctC2Command` 에 `Duct_C22` 명령 + `tapMode` 분기 → 검증: 컴파일 오류 0
2. [x] Release 빌드(19:40)·설치파일 `JArchitecture_Setup_12_02.exe` 생성·실행
3. [ ] `Duct_C22` 실행: 외곽선 10선, aa–bb 가 B2 에서 만남, X–c1 공백, c1–c2 에 XData Tap 확인 (사용자) — 마감 시점 결과 보고 없음 → backlog

## 변경 내역

| 파일 | 변경 |
|---|---|
| `Acadv25JArch/PipeDiaCalc/DuctC2Command.cs` | `[CommandMethod("Duct_C22")]` 추가, 공통 `Run(tapMode)`. public `TryApply`(6인자, DuctTree 가 호출)는 그대로 → private `TryApply(..., tapMode, ...)` 로 위임. tapMode: `MoveEnd(aa→B2)`·`MoveEnd(bb→B2)`, `ChecRegNames("Tap")` → c1–c2 생성 후 `SetXdata(Tap,"Tap")` + 되읽기 확인, `MoveEnd(cc→c2)`. `CreateBranchSegment` 가 생성 Line 반환 |
| `Acadv25JArch/CLAUDE.md` | `Duct_C22` 항목 추가 |
| `Acadv25JArch/architecture.md` | 14장 「Tree 분석 메인」 `Duct_Edit` 아래 `Duct_C22` 행 추가 (Confluence `131081` v28) |

## 검증 결과

- [x] 컴파일 (Release, 임시 출력 폴더 — AutoCAD 실행 중, 오류 0)
- [x] Release 빌드 (오류 0) · 설치파일 `JArchitecture_Setup_12_02.exe` 생성·실행
- [ ] 실제 실행 확인 — **안 함** (설치파일 실행까지만. AutoCAD 실행 결과 보고 없음)

## 후속 · 남은 일

- `Tap` XData 를 쓰는 후속 명령(탭 인식 등) 미정 → backlog
- AutoCAD 실행 확인 → backlog
- 설계 문서 `건축\Duct-OutLine\Duct_OutLine_Case2.md`(사용자 유지 원본)에 C22 추가 여부 — 사용자 결정 대기
