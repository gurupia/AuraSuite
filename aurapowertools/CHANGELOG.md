# AuraPowerTools & AuraTools Suite 변경 이력 (Public Release Notes)

## [0.11.0]
- **자가 복구 센터에 DISM 복구 추가(8종 → 9종)**: `dism /Online /Cleanup-Image /RestoreHealth`로 손상된 구성 요소 저장소를 복구합니다. 관리자 전용 · dry-run 미리보기(소요 5~20분) · 실행 중 UI 비차단.
- **레지스트리 키 검색(읽기 전용)**: Windows 관리 도구 카드에서 HKCU/HKLM의 키 이름을 검색하고 [점프]로 Regedit을 엽니다. 깊이 3·노드 20,000·결과 최대 20건, 쓰기/삭제 없음.
- 계약(25 불변식)·롤백 원장·보안 가드 변경 없음.
## [0.10.1]

### 복구 · 진단 (장시간 가동 PC 점검 및 안전 복구)
- **자가 복구 센터 3종 추가**: UAC 권한 상승 서비스(`Appinfo`) 응답 불능 시 단독 `svchost` 호스트 여부를 검증한 뒤 안전하게 복구하는 항목과, 탐색기(`explorer.exe`) · 오디오 서비스(`Audiosrv`) 안전 재시작을 추가했습니다.
- **건강 점수 엔진 고도화**: `Pending` 상태 고착 서비스 탐지 및 연속 가동 일수(14일 이상 재부팅 권고) 점검을 추가했습니다.

## [0.10.0]
- **로컬 파일 로깅 추가**: `%APPDATA%\AuraSuite\logs\aurapowerTools.log`(2 MiB 롤링, 최대 3개). 기존에는 추적 구독자가 없어 로그가 전혀 남지 않았습니다.
- 기본 WARN, `AURAPOWERTOOLS_LOG=info|debug|trace`로 상세 로그, 네트워크 전송 없음, 시작 시 1줄 헤더 기록
- 진단 수집기(로컬 전용·마스킹)로 로그·설정·롤백 원장 요약을 한 폴더에 수집
## [0.9.0]
- About 화면 GitHub 링크를 비공개 저장소에서 공개 포털(`github.com/gurupia/AuraSuite`)로 정렬
- 버전 SSOT 3중 정합(`Cargo.toml`·`about.slint`·`state.rs`) 유지, 안전·UI 계약 25불변식 통과
## [0.8.0]
- AuraTools Suite 14종 독립 Win32 네이티브 진단 도구 통합 패키징
- 시스템 트윅 원자적 롤백 원장 및 보호 서비스/환경변수 가드 강화
- Slint 네이티브 UI 경량화 및 트레이 상주 유휴 메모리 최적화
