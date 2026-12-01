# F-025 RoomAA — 겹친 Poly 의 Spec Text 를 가장 작은 실 하나에만 귀속

| 항목 | 값 |
|---|---|
| 상태 | 완료 |
| 규모 | S |
| 요청일 / 완료일 | 2026-12-01 / 2026-12-01 |
| 커밋 | `b49dd6d` · Confluence `131081` v27 |

## 요청 (원문 그대로)

> 기존 분석에서 나온 4번 이슈 수정해줘

(4번 = STATE 「RoomAA 분석에서 나온 점」 #4: Poly 가 겹치면 같은 Spec Text 가 두 실에 표시·쌓기 기준에 포함)

## 명확화

| 질문 | 답 |
|---|---|
| 겹친 곳 Spec Text 귀속 규칙 | **가장 작은 실** (포함하는 선택 Poly 중 면적 최소 — 큰 실 안 작은 실이면 안쪽 실) |
| 실명(RoomText)에도 적용? | 아니오 — Spec Text 만 |

## 범위

- 포함: `LoadEquip`(장비 그리드 불러오기), `AddSpecText`(+ADD 쌓기 기준) 귀속 판정
- 제외: 실명 결정(`RoomAACommand`), `Insert_Diffuser_Bypoly`·`Diffuser_Summary`(같은 겹침 문제 있음, 별도)
- 비교 대상은 RoomAA 에서 **선택한** 실 Poly 만

## 계획

1. [x] `RoomPolys`·`OwnerHandle` 헬퍼 + 두 곳 필터 교체 → 검증: 컴파일 오류 0
2. [ ] Release 빌드·설치파일 — 미실시 (마감 시점 AutoCAD 실행 중, 설치된 DLL 은 F-024 18:54 빌드본)
3. [ ] (실행 결과 기록 없음) 큰 실 안 작은 실 도면에서 `RoomAA` → 장비 탭에 Spec Text 가 작은 실에만 나오는지, +ADD 위치 확인 (사용자)

## 변경 내역

| 파일 | 변경 |
|---|---|
| `Acadv25JArch/architecture.md` | `RoomAA` 행에 귀속 규칙 추가 (Confluence `131081` v27 반영) |
| `Acadv25JArch/RoomEquip/RoomEquipForm.cs` | `RoomPolys`(선택 실 Poly 목록)·`OwnerHandle`(점 포함 Poly 중 `Area` 최소의 Handle) 추가. `LoadEquip`: `IsInsidePoly(pl)` → `OwnerHandle == room.Handle`. `AddSpecText`: 쌓기 기준 `stack` 을 이 실 소유 Spec Text 로 한정 |

## 검증 결과

- [x] 컴파일 (Release, 임시 출력 폴더, 오류 0) — `C:\Jarch25\Release` 빌드·설치파일은 미실시
- [ ] 실제 실행 확인 — 결과 기록 없음

## 후속 · 남은 일

- 다음 Release 빌드·설치 때 F-025 포함 확인 후 실행 확인

- `Insert_Diffuser_Bypoly`·`Diffuser_Summary` 도 겹친 Poly 에서 중복 처리 (같은 규칙 적용 여부 미정)
