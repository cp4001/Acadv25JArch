# F-024 RoomAA 실명 클릭 — Poly 중심에 임시 Circle 표시

| 항목 | 값 |
|---|---|
| 상태 | 완료 |
| 규모 | S |
| 요청일 / 완료일 | 2026-12-01 / 2026-12-01 |
| 커밋 | `730c653` · Confluence `131081` v26 |

## 요청 (원문 그대로)

> 실명 칸 클릭하면  화면 중심에 올기는 기능이 있는데   화면 중심에 올기면서 Poly의 Geometry  증심에  임시 그래픽으로 Circle을  Poly 가 완전히 들어가는 원의 지름의 밪 사이즈 정도로 표기해줘.  다른 실명을 클릭하면  기존의   circle의 임시 그래픽은 사라지고 새로 선택된 실에 Circle  을  표시한다.

## 명확화

| 질문 | 답 |
|---|---|
| "밪 사이즈" 해석 | 처음엔 감싸는 원(반지름 = extents 대각선 ÷ 2)으로 구현 → 2026-12-01 사용자 "circle의 지름을 지금의 1/3 로" → **반지름 = 대각선 ÷ 6** |
| 중심 | extents 중심 (F-015 Pan 중심과 동일) |

## 범위

- 포함: 실명 클릭 시 이전 원 제거 → 새 원 표시(TransientManager, 빨강 ACI 1, DirectTopmost), 폼 닫힐 때 제거, Poly 삭제됨 경고 시에도 이전 원 제거
- 제외: 도면 저장 엔티티 생성 없음

## 계획

1. [x] `RoomEquipForm.cs` `_mark`·`ShowMark`·`ClearMark` 추가 → 검증: Release 빌드 오류 0
2. [x] 설치파일 생성 → `JArchitecture_Setup_12_01.exe`
3. [x] 반지름 1/3 축소(대각선/6) 후 재빌드·설치파일 재생성·실행
4. [ ] (실행 결과 기록 없음) 설치 후 `RoomAA` → 실명 클릭 → 원 표시·교체·폼 닫으면 사라짐 확인 (사용자)

## 변경 내역

| 파일 | 변경 |
|---|---|
| `Acadv25JArch/architecture.md` | `RoomAA` 행에 임시 원 설명 추가 (Confluence `131081` v26 반영) |
| `Acadv25JArch/RoomEquip/RoomEquipForm.cs` | (2차) 반지름 대각선/2 → /6. (1차) 필드 `_mark`(Circle), `dgvRoom_CellClick` 시작 시 `ClearMark`·Pan 뒤 `ShowMark(center, extents 대각선/2)`, `FormClosed` 에서 `ClearMark`. GraphicsInterface 는 `Polyline` 모호성 때문에 완전 한정 이름 사용 |

## 검증 결과

- [x] 빌드 (Release, 오류 0, 이 파일 경고 없음)
- [x] 설치파일 `JArchitecture_Setup_12_01.exe` 생성·실행 (반지름 대각선/6 반영본)
- [ ] 실제 실행 확인 — 결과 기록 없음

## 후속 · 남은 일

- 실행 확인(원 크기·교체·폼 닫기 시 제거) 미기록

- 임시 그래픽은 REGEN 시 사라지지 않음(TransientManager) — 폼 닫거나 다른 실 클릭해야 지워짐
