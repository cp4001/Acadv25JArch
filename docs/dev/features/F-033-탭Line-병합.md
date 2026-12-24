# F-033 DuctTree DuctOutLine — 탭 Line 을 덕트 Line 과 1개로 병합

| 항목 | 값 |
|---|---|
| 상태 | 완료 |
| 규모 | S |
| 요청일 / 완료일 | 2026-12-24 / 2026-12-24 |
| 브랜치 | `DuctOutline` |
| 커밋 | `e43fd2d` |

## 요청 (원문 그대로)

> 이제  한가지만 더 하면 될것 같어.   Duct Outline  전체 생성후  tap Duct Line 은  이 Duct Tap line 과 연결된 Duct Line과 연결해서 1개로 line으로 변경하고  Xdata  값은  Duct lione 값으로 설정한다.  tap line은 여러개가 나오니까 전체 Ducttree Outline 에서 찾아서 전부 수정한다.    현재까지의 내용을 일단 커밋 한다음 이 내용 수행해줘

## 범위

- 포함: `DuctTreeOutlineCommand.ApplyTree` — 모든 접합부 외곽선 생성 후, 이번 실행에서 생긴 탭 Line(XData `Tap`)마다 끝점이 닿은 분기 덕트 Line(`Duct_C11` 의 bb·cc, `Duct_C22` 의 cc)의 그 끝점을 탭 반대쪽 끝점(b1/c1)으로 옮기고 탭 삭제. XData 는 덕트 Line 것 그대로
- 제외: 실행 전부터 도면에 있던 탭(대화형 `Duct_C11`/`Duct_C22` 결과 등), 대화형 명령 동작

## 계획

1. [x] `ApplyTree` 전후 탭 Line 목록 비교 → `MergeTapLines`·`TryJoin` → 검증: 빌드 오류 0
2. [x] 설치파일 생성·설치 → 검증: 사용자가 DuctOutLine 실행, 로그 `탭 Line N개 → 덕트 Line 과 병합`, 도면에 `Tap` Line 없음

## 변경 내역

| 파일 | 변경 |
|---|---|
| `Acadv25JArch/PipeDiaCalc/DuctTreeOutlineCommand.cs` | `ApplyTree` 끝에 `MergeTapLines` — `CollectTapLines`(현재 공간 `Tap` Line) 전후 차이, 분기 Line 끝점 이동(`TryJoin`, tol 1e-3) + 탭 Erase, 결과 메시지에 병합 개수 |

## 검증 결과

- [x] Release 빌드 오류 0 (scratch 출력, 2026-12-24)
- [x] Release 빌드 오류 0 · 설치파일 `JArchitecture_Setup_12_24.exe` 16:41 생성·실행 (남은 `acad.exe` 사용자 승인 후 WMI Terminate)
- [x] 설치파일 `JArchitecture_Setup_12_24.exe` 16:41·17:04 생성·실행
- [x] 실제 실행 확인 — 17:04 설치본으로 DuctOutLine 확인 후 사용자 보고 "잘 되었어" (2026-12-24)

## 후속 · 남은 일

- 탭 XData `Tap` 이 기록 안 되면(라이선스 차단) 병합 대상으로 안 잡힘 — 그 경우 탭 Line 이 남음
