# F-032 `Duct_C2E2` 명령 — Duct_C2E 중심선 한 줄 버전

| 항목 | 값 |
|---|---|
| 상태 | 완료 |
| 규모 | S |
| 요청일 / 완료일 | 2026-12-24 / 2026-12-24 |
| 브랜치 | `DuctOutline` |
| 커밋 | `dc02be0` |

## 요청 (원문 그대로)

> Duct_C2E 대체하는 명열어 Duct_C2E2 를 작성해줘

## 범위

- 포함: 대화형 명령 `Duct_C2E2` — `Duct_C2E` 와 선택(aa→bb→cc)·검증·외곽선 10선 동일, 중심선만 F-031 한 줄 방식(aa·bb 끝점 B2, cc 끝점 c1, `Tap` XData 없음). DuctTree 패턴명 `Duct_C2E` → `Duct_C2E2`(로그 표기 일치)
- 제외: 기존 `Duct_C2E` 명령은 그대로 둠 (삭제하지 않음)

## 계획

1. [x] `DuctC2ECommand` 에 `Run(singleLine)` + `[CommandMethod("Duct_C2E2")]` (C11/C22 와 같은 방식) → 검증: 빌드 오류 0
2. [x] 설치파일 생성·설치 → 검증: 사용자가 `Duct_C2E2` 실행, 메시지 `Duct_C2E2 완료 ... (한 줄)`

## 변경 내역

| 파일 | 변경 |
|---|---|
| `Acadv25JArch/PipeDiaCalc/DuctC2ECommand.cs` | `Cmd_DuctC2E` 본문 → `Run(singleLine)`, `Cmd_DuctC2E2` 추가, 한 줄 모드 메시지 `Duct_C2E2 완료` |
| `Acadv25JArch/PipeDiaCalc/DuctTreeOutlineCommand.cs` | `OutlinePattern.Duct_C2E` → `Duct_C2E2`, 사유 문자열·주석 |
| `Acadv25JArch/architecture.md` | `Duct_C2E2` 행 추가, `Duct_C11`·`Duct_C22` 행의 "자동 적용은 C1/C2 유지" → F-031 반영 |

## 검증 결과

- [x] Release 빌드 오류 0 (scratch 출력, 2026-12-24)
- [x] Release 빌드 오류 0 · 설치파일 `JArchitecture_Setup_12_24.exe` 16:14 생성·실행 (남은 `acad.exe` 사용자 승인 후 WMI Terminate)
- [x] 실제 실행 확인 — 사용자 보고 "잘되었어" (2026-12-24)

## 후속 · 남은 일

- 없음 (F-031 후속은 backlog)
