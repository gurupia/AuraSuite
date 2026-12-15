# AuraSearch v3.8.7 사용자 매뉴얼

> 이 문서는 누적 매뉴얼로, 본문 일부 절차·화면 설명은 이전 버전 기준을 포함합니다. 최신 변경점은 [CHANGELOG](CHANGELOG.md)를 확인하세요.

> 전체 인터랙티브 웹 매뉴얼은 **[AuraSearch 웹 매뉴얼](https://gurupia.github.io/AuraSuite/aurasearch/manual/)**에서도 바로 열람할 수 있습니다.

## 1. 설치 및 실행 모드
- **설치본 (`AuraSearch_3.8.7_Setup.exe`)**: 일반 설치 실행 시 `%APPDATA%\com.gurupia.aurasearch\`에 설정과 인덱스를 저장합니다.
- **포터블 (`AuraSearch_3.8.7_portable.zip`)**: 압축 해제 후 실행하면 실행 파일 기준 `.\UserData\`에 설정·북마크·태그·인덱스 캐시(`.\UserData\cache\aura_index.cache`)를 저장해 호스트 PC를 오염시키지 않습니다.
- **SmartScreen 안내**: 코드 서명 상태에 따라 첫 실행 시 Windows SmartScreen 경고가 표시될 수 있으며, `추가 정보 -> 실행`으로 진행할 수 있습니다. (반드시 `SHA256SUMS.txt` 해시를 대조하세요.)

## 2. Everything 호환 검색 문법 & 팁
| 문법 | 설명 | 예시 |
|---|---|---|
| 공백 (`AND`) | 모든 단어 포함 | `report 2026 pdf` |
| `\|` (`OR`) | 둘 중 하나 포함 | `jpg \| png` |
| `!` (`NOT`) | 특정 단어 제외 | `invoice !backup` |
| `ext:` | 확장자 필터 | `ext:rs;toml;md` |
| `size:` | 파일 크기 범위 | `size:10mb..100mb`, `size:>1gb` |
| `dm:` | 수정 날짜 범위 | `dm:2026-01-01..`, `dm:today` |
| `path:` / `attrib:` / `empty:` | 경로·속성·빈 폴더 필터 | `path:repos empty:` |
| `app:` / `win:` / `tag:` | 앱 런처·열린 창·태그 검색 | `win:chrome`, `tag:중요` |
| 한글 초성 | 초성만으로 즉시 매칭 | `ㅇㅅ` → `영수증`, `ㅁㅅ` → `문서` |

## 3. 핵심 단축키
| 단축키 | 동작 |
|---|---|
| `Ctrl+Space` / `Alt+Space` (설정 가능) | 전역 핫키로 AuraSearch 호출/숨김 |
| `Alt+A` | 통합 퀵 런처 & 앱 서랍 모달 |
| `Space` | 0ms QuickLook 플로팅 미리보기 |
| `Ctrl+Shift+D` | 2열 QuickDiff 파일 비교 |
| `Ctrl+F` / `Tab` | 검색창 포커스 / 퀵 액션 서랍 |
| `Enter` / `Ctrl+Enter` | 파일 열기 / 상위 폴더에서 보기 |
| `Esc` | 모달 닫기 또는 창 숨김 (트레이 유휴 RAM 최소화) |

## 4. 포터블 · 메모리 · 보안 팁
- **유휴 메모리 절약**: 창을 트레이로 숨기면 자동으로 Working Set을 트림하고, 숨김 중 변경분은 델타 큐에 적재해 유휴 RAM을 최소화합니다.
- **제외 폴더 & 시스템 노이즈 프루닝**: 설정에서 `$Recycle.Bin`, `Windows\WinSxS` 등 시스템 노이즈 색인 프루닝과 제외 경로를 관리할 수 있습니다.
- **API 키 보안**: Gurupia AI API Key는 호스트별 Windows DPAPI로 암호화되어 평문 노출 없이 보관됩니다.
