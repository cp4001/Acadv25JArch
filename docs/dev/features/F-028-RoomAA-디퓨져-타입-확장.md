# F-028 RoomAA 장비 탭 — 디퓨져 타입 확장 (노즐·라인) + 선정표 추가

| 항목 | 값 |
|---|---|
| 상태 | 완료 |
| 규모 | M |
| 요청일 / 완료일 | 2026-12-02 / 2026-12-02 |
| 커밋 | `718a959` |
| Confluence | `18644993` (131081 하위), `131081` v30 (RoomAA·Insert_Diffuser·Bypoly·Diffuser_Spec 행), InsertDiffuser `66025` v7 (F-028 메모 + §3 노즐·라인 표) |

## 요청 (원문 그대로)

> 팬코일은 일단 빼고 디퓨져부터 RoomAA에 적용해줘

근거 자료: `D:\Dropbox\서울기연_Data\서울기연자료\2026\12-02\26-12-01 송부파일\디퓨져,팬코일 장비배치 탭 업데이트 요청파일.xlsx` (정리본: 같은 폴더 `.md`)

## 명확화

| 질문 | 답 |
|---|---|
| 규격 결정 방식 | RoomAA 는 TYPE·풍량·개수만 입력, SIZE·ND 는 표에서 결정 — 원형·사각 표와 같은 방식(대당 풍량 ≤ 표준풍량 첫 행) |
| 노즐 표 두 개 | 두 번째 표(NZC/NZW/NZP·SIZE·ND)를 TYPE 별로 사용, 첫 표는 샘플 |
| 라인 디퓨져 SIZE | 표에 SIZE 열 없음 — **SIZE = W19/W25** (설비타입-4) |
| 라인 Spec Text 형식 | Type 에 합침: `300,TLD-1S-W19,SA,2` (4칸 유지) |
| 화면 | 타입-3(1S/2S)·타입-4(W19/W25) 콤보 + 그리드 열 추가, TLD/BLD 일 때만 활성 |
| 범위 | RoomAA + 선정표(`Insert_Diffuser_Bypoly` 가 SIZE·ND 결정). 팬코일·공조장비 제외 |

## 범위

- 설비타입-1: RPD·SPD·RAD·SAD + **NZC·NZW·NZP·TLD·BLD** (9종)
- 선정표: 노즐 29행, 라인 8조합 × 3행 = 24행 추가 (기존 32행 유지)
- `Insert_Diffuser`(키워드 입력): 라인 제외 7종 — 라인은 RoomAA → Bypoly 경로
- 블럭: `JArch_{Type}_ST`, 라인은 앞부분만(`JArch_TLD_ST`) — **블럭 정의는 사용자가 `JArch_Blocks.dwg` 에 추가해야 함**
- 제외: 팬코일·공조장비, `Diffuser_Summary` 형식·비고 이름(`TypeInfo`) — 새 Type 은 코드 그대로 표시

## 계획

1. [x] `DiffuserInsertCommand` Types 확장·`SpecTypes`·선정표·`BlockName` → 검증: 컴파일 오류 0
2. [x] `RoomEquipForm` 타입-3·4 콤보/열 (Designer Edit 최소 추가, 폼 폭 1120→1260) → 검증: 컴파일 오류 0
3. [x] Release 빌드(23:37)·설치파일 `JArchitecture_Setup_12_02.exe`(23:38) 생성·실행
4. [x] 실행: RoomAA +ADD (노즐·라인), 폼 재실행 시 불러오기, `Insert_Diffuser_Bypoly` 선정 메시지 (사용자)

## 변경 내역

| 파일 | 변경 |
|---|---|
| `Acadv25JArch/PipeDiaCalc/DiffuserInsertCommand.cs` | `Types` 9종 + `LineBases`·`LineSlots`·`LineWidths`·`SpecTypes`(라인 조합 8개)·`IsLine`. 선정표에 노즐·라인 행. `TryParseSpec` 은 `SpecTypes` 로 검증. `Insert_Diffuser` 키워드는 라인 제외. Bypoly 블럭 이름 `BlockName()` |
| `Acadv25JArch/RoomEquip/RoomEquipForm.Designer.cs` | `lblEqSlot`·`cmbEqSlot`·`lblEqWidth`·`cmbEqWidth`(620·720) 추가, 풍량·개수·+ADD 200 오른쪽 이동, 그리드 `colEqSlot`·`colEqWidth`, 폼·탭 폭 1260 |
| `Acadv25JArch/PipeDiaCalc/InsertDiffuser.md` | 머리말 F-028 메모, §3 선정표 85행 — 「2026-12-02 추가」 노즐 29행·라인 24행 표 |
| `Acadv25JArch/RoomEquip/RoomEquipForm.cs` | 타입-3·4 콤보 채움·활성 전환, +ADD 시 라인 Type 조합, `AddEquipRow`(라인 Type 을 열로 분리) |

## 검증 결과

- [x] 컴파일 (Release, 임시 출력 폴더 — AutoCAD 실행 여부 무관, 오류 0)
- [x] Release 빌드 (오류 0) · 설치파일 `JArchitecture_Setup_12_02.exe` 생성·실행
- [x] 실제 실행 확인 — 사용자 보고 "잘 되었어" (2026-12-02, 항목별 확인 내역·새 블럭 존재 여부는 받지 않음)

## 후속 · 남은 일

- `JArch_Blocks.dwg` 에 `JArch_NZC_ST`·`JArch_NZW_ST`·`JArch_NZP_ST`·`JArch_TLD_ST`·`JArch_BLD_ST` 블럭 필요 (없으면 Bypoly 가 블럭 Import 단계에서 중단) — 존재 여부 미확인
- `Diffuser_Summary` 새 Type 형식·비고 이름 → backlog
- 팬코일·공조장비 (결정 방식 미정) → backlog
