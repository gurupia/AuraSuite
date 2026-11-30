# AuraSearch 변경 이력 (Public Release Notes)

## [3.6.1]
- 증분 재구축 정확성 수정: 인덱스의 MFT **레코드 번호**에 누락된 **시퀀스**를 `FSCTL_GET_NTFS_FILE_RECORD`로 복원해 실제 경로를 해석 (3.6.0은 항상 폴백)
- 고아 감지 순간의 표본(FRN·경로·해석 결과)을 `orphan-report-<epoch>.json`으로 보존 (최신 3개)
- 안전 가드: 복원 ID·레코드 불일치 시 폴백, 재스캔 루트는 실제 디렉터리 확인 후 사용
- 관리자 실측: 레코드→ID 복원 50/50, 경로 동일 파일 50/50
## [3.6.0]
- 증분 재구축: 고아 부모 감지 시 **오염 디렉터리만** 재스캔하고 실패 시 전체 재구축으로 폴백
- 정확성 게이트: 개수 검증 + **표본 32경로** 파일 시스템 대조(불일치 2% 초과 시 폴백)
- `mode=incremental|fallback` 로그로 재구축 경로 확인 가능, flush 소요(ms) 계측 포함
## [3.5.1]
- USN 저널이 없는 볼륨(비NTFS·네트워크·이동식)의 조회 실패 경고를 **볼륨당 1회**만 남기고 이후 조용히 처리 — 로그 노이즈 144건 → 4건
- 인덱스 자동 재구축 로그에 **소요 시간(ms)과 항목 수**를 기록해 재구축 비용을 측정 가능하게 함
## [3.5.0]
- 프로덕션 크래시 경로 제거: 락 독성(poison) 시에도 배치 이름변경·롤백이 패닉하지 않도록 복구 처리, 스레드 스폰 실패는 로그 후 기능만 비활성
- 대시보드 훅 4종 분리(`useDashboardNetworkTools`·`useDashboardTuning`·`useDashboardStartup`·`useIndexMaintenance`)와 모듈 예산 하향(`AuraSearch.tsx` ≤ 4,620줄, `SystemDashboardModal.tsx` ≤ 1,450줄)
- 스크립트 24종 BOM 보강(PowerShell 5.1 한글 깨짐 방지), 하네스에 Poison-safe lock 계약 추가
- About 화면 링크를 공개 포털과 오픈소스 고지로 정렬
## [3.4.0]
- 대용량 인덱스 메모리 예산 최적화(CompactFileEntry + HybridStringArena MMap)
- 유휴 EcoQoS 및 WebView2 메모리 안정화, 정상 종료 USN 드레인 강화
- 제외 경로 비트맵($O(1)$) 및 OS 노이즈 경로 프루닝 고도화
- 멀티 볼륨 검색 성능 및 런처 가상 스크롤 UX 개선
