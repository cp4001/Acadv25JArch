# 백로그

`/devlog new` 로 착수하면 해당 행을 지운다.

| 날짜 | 내용 | 출처 |
|---|---|---|
| 2026-11-23 | `ZoomToEntities` DCS 변환 후 `FCUTREE`·`LPM`·`CMH`·`SetDuctWidth` 회귀 확인 | F-021 |
| 2026-10-28 | (필요 시) `Insert_UpDn`/`_All` 교차 판정을 XY 투영(`IntersectWith(..., Plane, ...)`)으로 — Z 미세 오차 무시, 삽입 Z=0 | F-003 테스트 (현재는 `ZZERO` 로 대응) |
| 2026-10-29 | `Insert_Duct_Size` 재실행 시 기존 사이즈 Text 중복 검사/갱신 (Text XData `DuctSize` 로 식별) | F-004 |
| 2026-10-29 | (보류 — 현 상태 유지 결정) 라이선스 우회 XData 기록 경로 정리: `XdataCopy`(`jCadExtention.cs:242` — `Duct_C1/C1E/C2/C2E/EE` 분할선·`SCL`·`DuctOutLine` 버튼), `.XData =` 직접 대입(`Duct_E` 중심 Arc, `To_Duct/To_Pipe/To_Group`, `ArchOverrule`, `ChangeXdataName` 등). 막을 땐 `JXdata.SetXdata` 경로로 바꾸거나 명령 입구 `MyPlugin.IsLicenseValid`. `Duct_tag` 는 XData 없어 만료와 무관 | 대화 (보안 점검) |
| 2026-11-07 | `Insert_Duct_Size`·`Duct_tag`·`Insert_UpDn`·`Duct_ToRevit` Poly Leaf 대응 (현재 Line 전용) | F-008 |
| 2026-11-16 | `CSS` 대형 도면 속도 확인 (같은 레이어 후보 N × 체인 M bbox 비교) | F-018 |
| 2026-11-17 | `ss1` Target XData 조건(`Duct,Pipe,MainPipe,FirePipe`) 유지 여부 — CSS 는 F-016 에서 제거 | F-019 (분석 3번) |
| 2026-11-17 | `ss1` 레이어 조건 없음 — 다른 레이어 Pipe 선도 분할·스냅 | F-019 (분석 4번) |
| 2026-11-17 | `ss1` Arc/Polyline Base·Target 지원 | F-019 (분석 9번) |
| 2026-11-17 | `ss1` 대형 도면 속도 (Base M × Target N bbox 비교) | F-019 |
| 2026-11-20 | `Duct_Edit` 후 이미 그려진 외곽선·`Insert_Duct_Size` Text·`Duct_tag` 자동 갱신 (현재는 재실행 필요) | F-020 |
| 2026-11-24 | F-022 AutoCAD 실행 확인 — Apply·`Duct_Edit`·엘보 중심선 Arc 의 `Duct`·`Spec` XData | F-022 |
| 2026-12-01 | F-025 Release 빌드·설치 후 실행 확인 (겹친 실 장비 탭·+ADD 위치) | F-025 |
| 2026-12-01 | `Insert_Diffuser_Bypoly`·`Diffuser_Summary` 겹친 Poly 중복 처리 — F-025 규칙(면적 최소 실) 적용 여부 | F-025 |
| 2026-12-02 | F-026 `Duct_C22` 실행 확인 — 외곽선 10선, aa·bb 가 B2 에서 만남, X–c1 공백, c1–c2 XData `Tap`="Tap" | F-026 |
| 2026-12-02 | `Tap` XData 활용 명령(탭 인식·집계 등) — 필요 시 | F-026 |
| 2026-12-02 | `Diffuser_Summary` `TypeInfo` 에 NZC·NZW·NZP·TLD·BLD 형식·비고 이름 (현재는 Type 코드 그대로) | F-028 |
| 2026-12-02 | RoomAA 장비 종류 팬코일·공조장비 — 팬코일 표(냉수 유량·CMM)와 입력 풍량의 대응 방식 결정 필요 (요청파일 정리본 `D:\Dropbox\서울기연_Data\서울기연자료\2026\12-02\26-12-01 송부파일\*.md`) | F-028 |
| 2026-12-24 | 설계 원본 `건축\Duct-OutLine\DuctTreeOutLine.md` 패턴 표 Duct_C1/C2 → C11/C22·C2E 한 줄 반영 (사용자 유지 문서) | F-031 |
| 2026-12-24 | DuctTree 자동 적용의 `Duct_C1E`·`Duct_EE` 도 한 줄/탭 방식으로 바꿀지 | F-031 |
