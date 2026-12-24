# F-031 DuctTree DuctOutLine — Duct_C1→Duct_C11, Duct_C2→Duct_C22 방식

| 항목 | 값 |
|---|---|
| 상태 | 완료 |
| 규모 | S |
| 요청일 / 완료일 | 2026-12-24 / 2026-12-24 |
| 브랜치 | `DuctOutline` |
| 커밋 | `dc02be0` |

## 요청 (원문 그대로)

> ducttree 에서  Duct outline   그리는 알고리즘에서 Duct_c1 경우는 Duct_C11 으로 대체하고 
> Duct_c2 경우는 Duct_C22  명령어 기준으로 변경해서 Duct Outline 그리는 로직을 변경해줘.
> Git 에서 DuctOutline  브랜체 만들어서 작업해줘

## 범위

- 포함: `DuctTreeForm` DuctOutLine 버튼(`DuctTreeOutlineCommand.ApplyPlan`) 에서 패턴 `Duct_C1` → `DuctC1Command.TryApply(tapMode: true)`(=Duct_C11), `Duct_C2` → `DuctC2Command.TryApply(tapMode: true)`(=Duct_C22). 판정 조건은 그대로, enum 이름·판정 사유 문자열만 `Duct_C11`/`Duct_C22` 로(명령창 로그에 그대로 출력되므로)
- 추가(2026-12-24 2차 요청): 트리 자동 적용의 `Duct_C2E` 도 aa 를 B2 까지 한 줄(연장 2선 없음), cc 는 분할 없이 끝점만 c1(aa 상단 외곽)로 — 사용자 이미지 기준
- 제외: `Duct_C1E`·`Duct_E`·`Duct_EE` 는 변경 없음. 대화형 `Duct_C1`/`Duct_C2` 명령은 그대로

## 계획

1. [x] `DuctC1Command`/`DuctC2Command` 의 tapMode `TryApply` 를 public 으로(안 쓰이게 된 6인자 래퍼 제거) → 검증: 빌드 오류 0
2. [x] `DuctTreeOutlineCommand` 에서 tapMode: true 호출 + enum `Duct_C11`/`Duct_C22` → 검증: 빌드 오류 0
3. [x] 설치파일 생성·설치 → 검증: 사용자가 DUCTTREE → Apply → DuctOutLine 실행, 로그 `Duct_C11 완료`/`Duct_C22 완료` 확인

## 2차 요청 (원문 그대로)

> 잘되었어. [Image #5] 그런데 Duct_E Case  결과에서 상단이 결과 이미지 한단처럼 초록 하나로 한줄로 되고 마지막 부하단 선도 1개로 나오게 수정해줘

- 이미지 상단 형상 = 직선 축소 + Leaf 분기 컬러 → `Duct_C2E` 로 판단 (요청 문구는 "Duct_E")

## 변경 내역

| 파일 | 변경 |
|---|---|
| `Acadv25JArch/PipeDiaCalc/DuctC1Command.cs` | `TryApply(..., bool tapMode, out message)` private → public, 6인자 래퍼 삭제 |
| `Acadv25JArch/PipeDiaCalc/DuctC2Command.cs` | 동일 |
| `Acadv25JArch/PipeDiaCalc/DuctC2ECommand.cs` | `TryApply` 에 `singleLine` 옵션(기본 false) — aa·bb 끝점 B2, cc 끝점 c1. 대화형 `Duct_C2E` 는 그대로 |
| `Acadv25JArch/PipeDiaCalc/DuctTreeOutlineCommand.cs` | `Duct_C2E` 호출에 `singleLine: true` |
| `Acadv25JArch/PipeDiaCalc/DuctTreeOutlineCommand.cs` | `OutlinePattern.Duct_C1/Duct_C2` → `Duct_C11/Duct_C22`, `ApplyPlan` 이 `tapMode: true` 로 호출, 사유 문자열 |

## 검증 결과

- [x] Release 빌드 오류 0 (AutoCAD 실행 중이라 scratch 출력 경로로 컴파일만 확인, 2026-12-24)
- [x] Release 빌드 오류 0 (`C:\Jarch25\Release\Acadv25JArch.dll` 15:04, 남은 `acad.exe` 를 사용자 승인 후 WMI Terminate)
- [x] 설치파일 `JArchitecture_Setup_12_24.exe` 15:04 생성 (14:35 F-030 판 덮어씀)·실행
- [x] 실제 실행 확인 (사용자, C11·C22 "잘되었어")
- [x] 2차(`Duct_C2E` 한 줄) 빌드 오류 0 (scratch 출력)
- [x] 2차 Release 빌드 오류 0 (15:31, 남은 `acad.exe` PID 65340 사용자 승인 후 WMI Terminate) · 설치파일 `JArchitecture_Setup_12_24.exe` 15:31 생성·실행
- [x] 2차 실제 실행 확인 — 사용자 보고 "잘되네" (2026-12-24)

## 후속 · 남은 일

- 설계 원본 `건축\Duct-OutLine\DuctTreeOutLine.md`(v0.6, 사용자 유지) 의 패턴 표는 아직 Duct_C1/C2 — 갱신 여부 사용자 확인 (backlog)
- `Duct_C1E`·`Duct_EE` 도 한 줄/탭 방식 적용할지 (backlog)
