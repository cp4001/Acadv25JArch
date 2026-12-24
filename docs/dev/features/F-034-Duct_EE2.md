# F-034 `Duct_EE2` 명령 + DuctTree 자동 적용 — Duct_EE 중심선 한 줄

| 항목 | 값 |
|---|---|
| 상태 | 완료 |
| 규모 | S |
| 요청일 / 완료일 | 2026-12-24 / 2026-12-24 |
| 브랜치 | `DuctOutline` |
| 커밋 | |

## 요청 (원문 그대로)

> [Image #7]  왼쪽이 Duct_EE 인데 오른쪽 그림처럼  Duct_EE2 명령어르 따로 만들고  DuctTree outline 에도 적용해줘
> 현재까지 커밋하고 작업 수행해줘

## 범위

- 포함: 대화형 `Duct_EE2` — `Duct_EE` 와 선택(a→b)·검증·외곽선 6선 동일, 중심선만 한 줄(a 끝점 a1 = 말단 마감, b 는 분할 없이 끝점 b1 = a 상단 외곽). DuctTree 자동 적용도 같은 처리, 패턴명 `Duct_EE` → `Duct_EE2`
- 제외: 기존 `Duct_EE` 명령은 그대로 둠

## 계획

1. [x] `DuctEndElbowCommand` `Run(singleLine)` + `Duct_EE2`, `TryApply` `singleLine` 옵션 → 검증: 빌드 오류 0
2. [x] `DuctTreeOutlineCommand` 에서 `singleLine: true`, enum `Duct_EE2` → 검증: 빌드 오류 0
3. [x] 설치파일 생성·설치 → 검증: 사용자가 `Duct_EE2`·DuctOutLine 실행

## 변경 내역

| 파일 | 변경 |
|---|---|
| `Acadv25JArch/PipeDiaCalc/DuctEndElbowCommand.cs` | `Cmd_DuctEE` 본문 → `Run(singleLine)`, `Cmd_DuctEE2` 추가, `TryApply` `singleLine`(a→a1, b→b1), 메시지 `Duct_EE2 완료` |
| `Acadv25JArch/PipeDiaCalc/DuctTreeOutlineCommand.cs` | `OutlinePattern.Duct_EE` → `Duct_EE2`, `singleLine: true` 호출, 사유 문자열·주석 |
| `Acadv25JArch/architecture.md` | `Duct_EE2` 행 |
| `Acadv25JArch/CLAUDE.md` | `Duct_EE` 항목에 `Duct_EE2` |

## 검증 결과

- [x] Release 빌드 오류 0 (scratch 출력, 2026-12-24)
- [x] Release 빌드 오류 0 · 설치파일 `JArchitecture_Setup_12_24.exe` 17:04 생성·실행 (남은 `acad.exe` 사용자 승인 후 WMI Terminate)
- [x] 실제 실행 확인 — 사용자 보고 "잘 되었어" (2026-12-24)

## 후속 · 남은 일

-
