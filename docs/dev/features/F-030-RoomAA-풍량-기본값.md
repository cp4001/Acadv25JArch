# F-030 RoomAA 장비 탭 — 풍량 기본값 = 선택 실 총풍량

| 항목 | 값 |
|---|---|
| 상태 | 완료 |
| 규모 | S |
| 요청일 / 완료일 | 2026-12-24 / 2026-12-24 |
| 커밋 | `c3bc8c0` |

## 요청 (원문 그대로)

> roomAA  장비탭에서 풍량값을 기본적으로 선택 Room  풍량을 가져다가 넣으주면 좋겠어.

## 범위

- 포함: 장비 탭 실 콤보(`cmbEqRoom`) 선택 시 풍량 칸(`txtEqCfm`)에 실 탭 총풍량(`colRoomQ`) 셀 값 대입. 폼 열 때 첫 실도 동일
- 값 출처: `RoomRow.RoomQ` 가 아니라 실 탭 그리드 셀 → 실 탭에서 고친 값(저장 전 포함)이 반영됨. 콤보 순서 = 그리드 행 순서 전제
- 제외: 실을 바꾸면 직접 입력한 풍량을 덮어씀 (나눠 넣기 등은 요청 시)

## 계획

1. [x] `RoomEquipForm` 생성자에 `cmbEqRoom.SelectedIndexChanged` 추가 (첫 선택 전에 연결) → 검증: Release 빌드 오류 0
2. [x] 설치파일 `JArchitecture_Setup_12_24.exe` 생성·설치 → 검증: 사용자 실행

## 변경 내역

| 파일 | 변경 |
|---|---|
| `Acadv25JArch/RoomEquip/RoomEquipForm.cs` | 생성자 — 실 콤보 선택 → `txtEqCfm.Text` = `dgvRoom` 해당 행 `colRoomQ` 값(Trim) |

## 검증 결과

- [x] Release 빌드 (오류 0)
- [x] 설치파일 `JArchitecture_Setup_12_24.exe` 14:35 생성·실행 (남아 있던 `acad.exe` 를 WMI Terminate 로 종료 후)
- [x] 실제 실행 확인 — 사용자 보고 "풍량 잘 들어가" (2026-12-24)

## 후속 · 남은 일

- 없음
