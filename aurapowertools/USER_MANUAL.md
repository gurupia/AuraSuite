# AuraPowerTools & AuraTools Suite v0.12.0 사용자 매뉴얼

> 이 문서는 누적 매뉴얼로, 본문 일부 절차·화면 설명은 이전 버전 기준을 포함합니다. 최신 변경점은 [CHANGELOG](CHANGELOG.md)를 확인하세요.

## 1. 설치 및 실행
- **통합 포터블 (`AuraPowerTools_v0.12.0_win64_portable.zip`)** 또는 **스위트 (`AuraToolsSuite-v0.12.0-win64-portable.zip`)** 압축을 해제한 뒤 `AuraPowerTools.exe` 또는 각 개별 도구를 실행합니다.
- 시스템 서비스 제어, Hosts 편집, BSOD 덤프·이벤트 로그 심층 진단 시 관리자 권한(UAC)이 필요할 수 있습니다.
- 실행 전 `SHA256SUMS.txt`와 `Get-FileHash` 결과를 대조해 파일 무결성을 검증하세요.

## 2. AuraPowerTools 허브 주요 기능
- **원자적 트윅 & 롤백**: 적용한 모든 트윅은 `RollbackManager` 원장에 백업되므로 문제 발생 시 즉시 이전 상태로 복원할 수 있습니다.
- **OS 보호 가드**: Windows 핵심 시스템 서비스(`is_protected_service`)와 필수 환경변수(`is_protected_env_var`)는 실수로 중단/삭제되지 않도록 보호됩니다.
- **시스템 트레이 상주**: 창을 닫으면 트레이로 최소화되어 유휴 RAM을 최소화합니다.

## 3. 15종 독립 Win32 Native 진단 도구 (`AuraTools Suite`)
| 도구명 | 주요 용도 |
|---|---|
| `AuraDeviceView.exe` | 통합 장치 및 드라이버 상태·오류 코드 진단 |
| `AuraProcessView.exe` | 실시간 프로세스 CPU/메모리/핸들 진단 |
| `AuraNetView.exe` | 실시간 TCP/UDP 포트 및 원격 연결 모니터링 |
| `AuraUSBView.exe` | USB·USBSTOR 연결 이력 포렌식 조회 |
| `AuraServiceView.exe` | Windows 서비스 안전 제어(보호 서비스 가드 내장) |
| `AuraHealthMonitor.exe` | 시스템 5대 영역 건강 점수 요약 및 도구 드릴다운 |
| `AuraAutoruns.exe` | 자동 실행·시작프로그램·작업 스케줄러 감사 |
| `AuraDiskInspector.exe` | 고속 디스크 용량 분석 및 휴지통 안전 정리 |
| `AuraPrivacyInspector.exe` | Windows 개인정보·텔레메트리 점검 및 롤백 원복 |
| `AuraEventView.exe` | Windows 이벤트 로그 오류/경고 필터 진단 |
| `AuraTweaksAdvisor.exe` | 컨텍스트 기반 시스템 최적화 추천 & 롤백 원복 |
| `AuraStartupAnalyzer.exe` | 부팅 성능 및 시작프로그램 영향도 분석 |
| `AuraCrashView.exe` | Minidump(`.dmp`) & BSOD 원인 드라이버 진단 |
| `AuraUpdateInspector.exe` | Windows Update 이력 및 재부팅 보류 상태 진단 |
| `AuraHashView.exe` | 단일 패스 다중 해시(SHA-256·BLAKE3·MD5·CRC32) 및 `SHA256SUMS.txt` 무결성 검증 |

- 모든 15종 도구는 공통 단축키(`F5` 새로고침, `Ctrl+F` 검색, `Ctrl+S` BOM CSV 내보내기, 다크/라이트 테마)를 지원합니다.
