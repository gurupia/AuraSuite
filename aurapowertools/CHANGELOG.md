# AuraPowerTools & AuraTools Suite 변경 이력 (Public Release Notes)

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
